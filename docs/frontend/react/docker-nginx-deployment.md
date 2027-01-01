# Docker and Nginx Production Deployment

🇬🇧 English | [🇹🇷 Türkçe](docker-nginx-deployment.tr.md)

The production container builds the Vite application with Node and pnpm, then serves only the generated static files from Nginx.

## Files

```text
.
├── .dockerignore
├── Dockerfile
├── compose.yaml
└── docker/
    └── nginx.conf
```

## Multi-stage image

Use a multi-stage Dockerfile. The first stage installs locked dependencies and runs the production build (for example `pnpm build:production`). The second stage contains Nginx and the copied `dist` directory. Node.js, source files, development dependencies, and pnpm are not copied into the runtime image.

```mermaid
flowchart LR
    subgraph BUILD["Build stage: Node + pnpm"]
        I["pnpm install<br/>--ignore-scripts"] --> P["pnpm build:production"]
        P --> D["dist/"]
    end
    subgraph RUN["Runtime stage: Nginx"]
        N["Nginx + dist/"]
    end
    D -->|"copied"| N
```

The install step copies `pnpm-workspace.yaml` alongside the manifest and lockfile, because pnpm reads its settings from there, and runs with `--ignore-scripts`: a `prepare` hook that installs Git hooks would fail, and `.dockerignore` keeps `.git` out of the build context.

Build the image:

```bash
docker build -t my-app .
```

Run it:

```bash
docker run --rm -p 8080:80 my-app
```

Then open `http://localhost:8080`.

Alternatively:

```bash
docker compose up --build
```

## Build-time environment values

Vite embeds public environment values while building. Passing `-e VITE_API_BASE_URL=...` to an already-built container will not rewrite its JavaScript.

Supply deployment values as build arguments:

```bash
docker build \
  --build-arg VITE_API_BASE_URL=https://api.example.com \
  --build-arg VITE_FEATURE_MOCK_API=false \
  -t my-app .
```

These values are public browser configuration and must never contain private credentials. Production defaults must disable mocking (for example MSW). See [Environment Configuration](environment-configuration.md).

## Nginx behavior

`docker/nginx.conf` provides:

- `try_files $uri $uri/ /index.html` for React Router deep-link fallback;
- a real `404` for missing files under `/assets/`;
- long-lived caching for hashed static assets;
- no-cache behavior for `index.html`;
- gzip compression;
- basic response-hardening headers;
- `/healthz` for container health checks.

Without the SPA fallback, directly opening `/products?q=phone&page=2` would ask Nginx for a physical file and return its own 404 page instead of letting React Router render the route.

```mermaid
flowchart TD
    Q["GET /products?q=phone&page=2"] --> A{"$uri exists?"}
    A -- yes --> F["Serve the file"]
    A -- no --> B{"$uri/ exists?"}
    B -- yes --> F
    B -- no --> I["Serve /index.html"]
    I --> RR["React Router renders the route"]
```

### Missing assets must return 404

The fallback is for application routes, not for build files. If it also covers `/assets/`, a browser that asks for a chunk from the previous release gets `index.html` with status `200`. The browser then refuses to run HTML as JavaScript, and the page breaks with a confusing MIME type error. With a long-lived cache header on that path, the wrong answer can even stay in the browser cache. Give assets their own block without the fallback:

```nginx
location /assets/ {
  try_files $uri =404;
  add_header Cache-Control "public, max-age=31536000, immutable";
}

location = /index.html {
  add_header Cache-Control "no-cache";
}

location / {
  try_files $uri $uri/ /index.html;
}
```

A `404` also gives the client a clear signal to reload once; see [After a new deployment](route-lazy-loading.md#after-a-new-deployment).

nginx inherits `add_header` only when a block defines none of its own, so repeat the security headers in each of these blocks; see [Frontend Security](../../security/frontend-security.md).

## The same fallback on a static host

Nginx is one way to serve the build; dropping `dist/` on a static host is another, and that host has no `try_files`. `public/_redirects` states the same rule in the format Netlify and Cloudflare Pages read:

```text
/*  /index.html  200
```

It ships as a static asset, so it costs nothing on the Nginx path and is simply there if the build is ever deployed that way instead. `200` rather than a redirect matters: a 302 would rewrite the address bar, and list pages keep their filters in the URL (see [URL Search Parameters for List State](url-search-params.md)).

This rule also answers missing assets with `index.html`. On Netlify, put a more specific rule above it and add a `404.html` page:

```text
/assets/*  /404.html    404
/*         /index.html  200
```

Cloudflare Pages does not support rules with status `404`. There, rely on the one-time reload in the client.

## Verification

```bash
curl --fail http://localhost:8080/healthz
curl --fail 'http://localhost:8080/products?q=phone'
curl -o /dev/null -w '%{http_code}\n' http://localhost:8080/assets/missing.js
```

The first response should be `ok`; the second should return the application HTML; the third should print `404`.

## References

- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Nginx `try_files`](https://nginx.org/en/docs/http/ngx_http_core_module.html#try_files)
