# Kod Kalitesi ve CI

[🇬🇧 English](code-quality-and-ci.md) | 🇹🇷 Türkçe

Kimsenin kontrol etmediği kural bir öneridir. Format, lint, tipler, testler, build ve bundle boyutu her pull request'te kontrol edilir; komutlar geliştiricinin kendi bilgisayarında çalıştırdıklarıyla aynıdır.

```bash
pnpm add -D prettier size-limit @size-limit/file
```

## Lint

Vite şablonu `rules-of-hooks` kuralını açar ama `exhaustive-deps` kuralını açmaz; bu yüzden dependency'si eksik bir effect fark edilmez. `.oxlintrc.json` genişletilir:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc", "jsx-a11y"],
  "rules": {
    "react/rules-of-hooks": "error",
    "react/exhaustive-deps": "error",
    "react/no-array-index-key": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

- `exhaustive-deps`, eski değer okuyan effect'leri bulur.
- `no-array-index-key`, sabit olmayan liste key'lerini bulur.
- `jsx-a11y`, eksik `alt` metinlerini, etiketsiz kontrolleri ve benzer sorunları bulur.

Kapatılan her kuralın gerekçesi aynı satırda yorum olarak yazılır. Kuralların nedenleri [Component ve Effect Kuralları](component-rules.tr.md) dokümanındadır.

## Format

Her şeyi Prettier biçimlendirir ve review'da kimse stil tartışmaz. `.prettierrc`:

```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100
}
```

Üretilen dosyalar ve lockfile `.prettierignore`'a yazılır. Editörde kaydederken biçimlendirme açılır.

## Bundle boyutu

Tek bir import, her ziyaretçinin indirdiği boyutu ikiye katlayabilir ve review'da kimse fark etmez. `.size-limit.json` içinde bir sınır konur:

```json
[
  {
    "name": "Initial JavaScript",
    "path": "dist/assets/index-*.js",
    "limit": "80 kB"
  }
]
```

Sınır, mevcut boyutun biraz üstüne konur. Aşılırsa ya yeni kod lazy yüklenir ya da sınır aynı pull request'te yükseltilir; böylece reviewer kararı görür.

## Script'ler

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "size": "size-limit",
    "check": "pnpm format:check && pnpm lint && pnpm typecheck && pnpm test"
  }
}
```

Bunlar [Test](testing.tr.md) dokümanındaki `check` script'inin yerine geçer.

## Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v5
      - uses: pnpm/action-setup@<full-40-char-commit-sha> # v4
      - uses: actions/setup-node@v5
        with:
          node-version-file: .nvmrc
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm check
      - run: pnpm build
      - run: pnpm size
```

- `--frozen-lockfile`, `package.json` ile lockfile uyuşmuyorsa hata verir.
- pnpm sürümünü `package.json` içindeki `packageManager` alanı belirler.
- Üçüncü parti action'lar commit SHA'sına sabitlenir; bkz. [Bağımlılıklar ve Tedarik Zinciri](../../security/dependencies-and-supply-chain.tr.md).
- `check` job'ı `main` için zorunlu status check yapılır. Bu ayar yoksa kırmızı bir pull request yine merge edilebilir.

Pull request başlıkları ve commit mesajları [Versiyonlama ve Commit'ler](../../git/versioning-and-commits.tr.md) dokümanındadır.

## Git hook'ları

Hook'lar isteğe bağlıdır. Pre-commit hook'u yalnızca stage'lenen dosyaları biçimlendirir; yavaş bir hook `--no-verify` ile atlanır. Asıl kontrol CI'dır.

## Kaynaklar

- [Oxlint: Rules](https://oxc.rs/docs/guide/usage/linter/rules)
- [Prettier: Install](https://prettier.io/docs/install)
- [Size Limit](https://github.com/ai/size-limit)
- [pnpm: Continuous Integration](https://pnpm.io/continuous-integration)
