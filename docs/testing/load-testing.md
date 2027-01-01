# Load Testing and Performance

🇬🇧 English | [🇹🇷 Türkçe](load-testing.tr.md)

How to measure what an API can handle, find the bottleneck, and fix it in the right order. Functional tests are covered in [backend-testing.md](backend-testing.md), [api-testing-postman.md](api-testing-postman.md) and [e2e-testing-playwright.md](e2e-testing-playwright.md); this doc deals only with load and performance.

## 1. Goals first

A load test has no natural end. Without a target you can keep scaling forever, so write the target down before the first run.

- **Current traffic:** find today's real peak, in requests per second, from your logs or monitoring.
- **Safety margin:** handling **2x to 3x** the expected peak is usually enough.
- **Breaking point:** push up to about **10x**, or until it breaks, to learn *how* it fails.
- **Write it as a sentence you can check:**

> At 1000 requests per second, for 10 minutes, p95 is under 50 ms and fewer than 1% of requests fail.

50 ms is an example, not a rule. It suits a simple read inside one network. A report or a payment call needs its own number.

## 2. Words you need

| Word | Meaning |
| --- | --- |
| **Latency** | How long one request takes |
| **Throughput** | How many requests finish per second |
| **RPS** | Requests per second |
| **TPS** | Transactions per second. One transaction can contain several requests, so say which one you mean |
| **VU** | Virtual user: one simulated user that runs the script in a loop |
| **Error rate** | Share of requests that failed |
| **Saturation** | How full a resource is: CPU, connection pool, queue |
| **Knee** | The load where latency suddenly starts to climb |

**Little's Law** connects them:

```
requests in progress = requests per second x average latency in seconds
```

At 1000 RPS and 50 ms, about 50 requests are in progress at any moment. If latency grows to 2 s, that becomes 2000. This is why one slow query can fill a whole connection pool.

## 3. Percentiles

Sort all response times from fastest to slowest.

| Metric | Meaning | Use it for |
| --- | --- | --- |
| **p50** (median) | Half of the requests were faster | The typical request |
| **p90** | 90% were faster | Early signs of trouble |
| **p95** | 95% were faster | The usual target |
| **p99** | 99% were faster | Payments, banking, large traffic |
| **Max** | The slowest single request | Spotting freezes and timeouts. One network glitch can cause it, so don't set targets on it |

- p95 = 50 ms means 95 of every 100 **requests** took 50 ms or less. It does not mean 95 of 100 *users*. One page can send 30 requests, so most users will meet the slow 5% sooner or later.
- p99 is not the worst case. At 1000 RPS, 10 requests every second are slower than p99.
- Don't use the **average** as a target. A few very slow requests disappear inside it.
- You can't average percentiles. The p95 of four pods is not the average of their four p95 values.

## 4. Test types

| Type | Load | Duration | Question it answers |
| --- | --- | --- | --- |
| **Smoke** | A few users | Seconds to minutes | Does the script work at all? |
| **Load** | Normal peak | 5 to 60 minutes | Do we meet the target? |
| **Stress** | Above peak | 5 to 60 minutes | What happens when we get more than planned? |
| **Spike** | Sudden jump | A few minutes | Do we survive a campaign or a push notification? |
| **Soak** | Normal | Hours | Do we leak memory, connections or disk? |
| **Breakpoint** | Rises until failure | As long as needed | Where is the limit? |

Always start with a smoke test. After a stress or spike test, also check that the system **recovers**.

## 5. Test order: isolate the bottleneck

Go from simple to complex. Each step adds one layer, so when the numbers get worse you know which layer did it.

1. **Baseline:** `/healthcheck`. Shows network and framework overhead. Use a health check that does *not* query the database.
2. **No I/O:** endpoints that only compute or return static data. Shows the raw CPU and memory capacity of the app.
3. **Database reads:** `/get` and `/list`. Shows query performance. Use realistic table sizes and different IDs, or you only measure the database's cache.
4. **Database writes:** `create` and `update`. These grow the tables and can cause lock contention, so watch them closely. Clean up the data afterwards.
5. **Complex flows:** endpoints with heavy business logic, or a full user journey.
6. **Mixed traffic:** all of them together in the same proportions as production, for example 90% reads and 10% writes. Endpoints compete for the same pool and CPU, so separate results never tell the whole story.

## 6. Users or requests: closed and open models

This is the most common way to get a wrong result.

| | Closed model | Open model |
| --- | --- | --- |
| You set | Number of users | Requests (iterations) per second |
| Next request starts | When the previous one finishes | On schedule, no matter what |
| If the server slows down | The test slows down too | Requests keep coming |
| k6 executors | `constant-vus`, `ramping-vus`, `stages` | `constant-arrival-rate`, `ramping-arrival-rate` |
| Fits | A fixed number of clients or workers | Public APIs and websites |

Real visitors don't stop arriving because your server is slow. A closed test does, so it sends fewer requests exactly when things go wrong and hides the problem. This is called **coordinated omission**.

Measured on a small local server that was frozen for 3 seconds during a 20 second test:

| Same freeze, two tests | Requests | p95 | p99 |
| --- | --- | --- | --- |
| Closed: 10 users, 0.1 s pause | 1660 | 4 ms | 7 ms |
| Open: 100 requests per second | 2001 | **1994 ms** | **2803 ms** |

**100 users is not 100 RPS.** The formula for a closed test is:

```
RPS = users x requests per iteration / (response times + sleep)
```

A script with 2 requests and `sleep(1)` gave **199 RPS** with 100 users, not 100. It drops as the server gets slower. If your target is written in RPS, use an arrival-rate executor.

## 7. Capacity and scaling

1. **Find the limit of a single pod.** Raise the load in steps until errors rise or latency passes the target. The last good step is the pod's capacity.
2. **Add pods and repeat:** 1, 2, 4. Turn autoscaling off for this part, or you measure the autoscaler.
3. **Compare with perfect scaling.** If 4 pods don't give close to 4x, they share something: the database, a lock, a connection limit, or the machine itself.
4. **Plan with headroom.** Run at about 60 to 70% of the measured limit, and check that you can lose one pod.

Local example, one process with a slow query:

| Load | p95 |
| --- | --- |
| 400 RPS | 2 ms |
| 500 RPS | 2 ms |
| 600 RPS | **643 ms** (only about 550 RPS were served) |

There was no gentle warning. Once requests arrive faster than they are served, the queue only grows.

| Processes | Maximum RPS | Compared with one |
| --- | --- | --- |
| 1 | 549 | 1x |
| 2 | 980 | 1.8x |
| 4 | 1675 | 3.1x |

All of them, and k6 itself, shared one laptop, which is one reason it isn't 4x.

More pods also open more database connections: `pods x pool size` must stay below the database's limit.

## 8. What to watch during a test

k6 tells you *that* it is slow. Monitoring tells you *why*. Watch both on the same timeline.

- **Application:** latency, traffic, errors, saturation (the four golden signals), garbage collection, event loop or thread pool, connection pool wait time.
- **Pod or machine:** CPU, CPU throttling, memory, restarts, network, open files.
- **Database:** active connections, slow queries, lock waits, disk I/O, cache hit rate, replication lag.
- **The load generator:** its own CPU and network. If it is at 100%, you are testing your laptop.

Metrics and dashboards are covered in [../backend/observability.md](../backend/observability.md).

## 9. Database and optimization

Measure, change **one thing**, measure again. Go from cheap to expensive:

1. **Execution plan:** run `EXPLAIN ANALYZE` on the slow query. It really executes the statement, so wrap writes in a transaction and roll back.
2. **Indexes:** add what the plan says is missing. Each index makes writes a little slower, so don't add them blindly.
3. **Query shape:** remove N+1 queries, select only the columns you need, paginate lists.
4. **Connection pool:** too small means waiting, too big means the database fights itself.
5. **Cache:** last, not first.

**Do you need a cache?** Not because of the number alone. In the local example, 1000 RPS with a 50 ms target needed only an index:

| 60,000 rows, one process | Load | p95 |
| --- | --- | --- |
| No index | 600 RPS | 643 ms |
| Index | 1000 RPS | 0.6 ms |
| Index + cache | 1000 RPS | 0.6 ms |

A cache helps when the query is expensive even with a good plan, the same data is read again and again, or the database is the shared limit. It also brings stale data, invalidation and cache stampedes. If you use one, test both **warm** and **cold**.

Query tuning (N+1, indexes, pagination) is covered in [../backend/persistence-and-queries.md](../backend/persistence-and-queries.md), and when and how to use a cache in [../backend/caching-and-otp.md](../backend/caching-and-otp.md).

## 10. Tools

| Tool | You write | Good for | Watch out |
| --- | --- | --- | --- |
| [k6](https://grafana.com/docs/k6/latest/) | JavaScript | Tests kept in Git and run in CI, thresholds | Scripts don't run on Node.js, so not every npm package works |
| [JMeter](https://jmeter.apache.org/) | GUI, saved as XML | Many protocols, teams that prefer a GUI | Use the GUI to build the test, run the load from the command line |
| [Gatling](https://docs.gatling.io/) | Java, Kotlin, Scala, JavaScript, TypeScript | JVM teams, detailed HTML reports | More setup than a single binary |
| [Locust](https://docs.locust.io/) | Python | Python teams, custom user behavior | One process uses about one CPU core; add workers for more |
| [Artillery](https://www.artillery.io/docs) | YAML + JavaScript | Node.js teams, quick scenarios | Big loads need several workers |
| [Vegeta](https://github.com/tsenart/vegeta) | Command line | A constant request rate in one line | No multi-step user flows |
| [hey](https://github.com/rakyll/hey), [oha](https://github.com/hatoo/oha), [wrk](https://github.com/wg/wrk) | Command line | A quick first number | Closed model by default |

If you have no preference, start with **k6**. For a 10 second check, use **hey** or **oha**:

```bash
hey -z 10s -c 50 http://localhost:8080/healthcheck
```

## 11. Example k6 script

It fixes the load in requests per second and sets a separate target for each endpoint.

```js
import http from 'k6/http';
import { check } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  scenarios: {
    api: {
      executor: 'ramping-arrival-rate', // open model: load does not drop when the server is slow
      startRate: 10,
      timeUnit: '1s',
      preAllocatedVUs: 50,
      maxVUs: 500,
      stages: [
        { duration: '30s', target: 10 },  // warm-up
        { duration: '1m', target: 50 },   // ramp up
        { duration: '2m', target: 100 },  // ramp up to the target: 100 iterations per second
        { duration: '2m', target: 100 },  // hold: the part that counts
        { duration: '30s', target: 0 },   // cool down
      ],
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],                    // under 1% errors
    checks: ['rate>0.99'],                             // checks alone never fail a run
    dropped_iterations: ['count==0'],                  // k6 could not keep up: add VUs
    'http_req_duration{name:health}': ['p(95)<20'],
    'http_req_duration{name:products}': ['p(95)<50'],
  },
};

export default function () {
  // one iteration = 2 requests, so 100 iterations per second = 200 RPS
  const health = http.get(`${BASE_URL}/healthcheck`, { tags: { name: 'health' } });
  check(health, { 'health: status is 200': (r) => r.status === 200 });

  // a different page each time, so we don't only hit one cached row
  const page = Math.floor(Math.random() * 100) + 1;
  const list = http.get(`${BASE_URL}/api/v1/products?page=${page}`, { tags: { name: 'products' } });
  check(list, {
    'products: status is 200': (r) => r.status === 200,
    'products: body is not empty': (r) => r.body && r.body.length > 0,
  });
}
```

```bash
k6 run load_test.js
k6 run -e BASE_URL=https://staging.example.com load_test.js
```

For a steady load without ramping, swap the scenario for `constant-arrival-rate`:

```js
api: {
  executor: 'constant-arrival-rate',
  rate: 100,           // iterations started per timeUnit
  timeUnit: '1s',
  duration: '2m',
  preAllocatedVUs: 50, // VUs prepared up front
  maxVUs: 200,         // k6 opens at most this many if responses slow down
},
```

If a threshold fails, k6 exits with a non-zero code (99), so the same command works as a CI gate. Run a short smoke version on every pull request and the full test on a schedule.

## 12. Common mistakes

- **Testing production or someone else's service without permission.** To them, it looks like an attack. Mock payment, email and SMS providers.
- **Running k6 on the same machine as the API.** They fight for the same CPU. Fine for learning, not for real numbers.
- **An empty database.** Every query is fast on 100 rows.
- **One user, one product ID.** You measure the cache.
- **A tiny staging server.** The result can't simply be multiplied up to production size.
- **No warm-up.** Cold caches, JIT and empty pools make the first seconds look bad.
- **Measuring only successful requests.** A fast 500 error looks like great latency.
- **Forgetting limits in the middle:** rate limiter, WAF, load balancer, CDN.
- **Changing three things at once.** Then you don't know which one helped.
- **Running it once.** Repeat it; if results differ a lot, find out why.

## 13. Checklist

- Target written down: load, duration, p95, error rate
- Permission, and a safe environment
- Realistic data, traffic mix and pod size
- Monitoring open on the same timeline
- Smoke test passes
- Baseline, no I/O, reads, writes, complex, mixed
- Limit of one pod, then 2 and 4
- One change at a time, measured again
- Recovery checked
- Smoke test in CI, test data cleaned up

*The measured numbers come from a small local lab: Node.js and SQLite with 60,000 rows, k6 0.57, all on one 8-core laptop. Use them to see the pattern, not as a benchmark.*
