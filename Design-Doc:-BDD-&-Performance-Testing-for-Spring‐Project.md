# Performance Testing with k6
## Goals 
- Integrate load and performance testing into the CI/CD pipeline BDD validation
- Ensure the deployed services (from Docker Compose) can handle expected user traffic 
- Provide observability and metrics visualization through Grafana/Prometheus 
- Keep performance tests separate from functional BDD tests, but within the same pipeline

## Tooling 
- k6: modern, scriptable load-testing tools (JavaScript-based)
- Grafana + Prometheus: for sorting, analyzing, and visualizing k6 results
- Dockerized setup: both k6 and monitoring stack run in containers 

## Workflow 
- Build & push latest spring-project image.
- Start supporting services (MySQL, Redis, Consul, Envoy).
- Run BDD tests against the running container.

### Performance Phase 
- Run docker run -i loadimpact/k6 run - <script.js> with prepared k6 scripts.
- Load test targets the running spring-project container (via docker-compose network).
- Export metrics to Prometheus (via k6 output integration).

### Visualization 
- Grafana dashboards pull from Prometheus.
- Real-time visualization of:
> RPS (Requests per second)
> Latency (p95, p99)
> Failure rate
> Resource usage


## Example k6 Test 
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  vus: 100,         // number of concurrent users
  duration: '30s',  // test duration
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests < 500ms
    http_req_failed: ['rate<0.01'],   // <1% failure
  },
};

export default function () {
  let res = http.get('http://spring-project:8101/api/medium/demo/project/hello/tester');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

## CI/CD Integration 
- Add a separate workflow file (performance-ci.yml) after bdd-ci.yml.
- Steps:
> Pull latest images from Docker Hub.
> Deploy docker-compose stack (same as BDD).
> Run k6 tests (with thresholds to fail pipeline on regressions).
> Push results to Grafana/Prometheus (optional for CI, but recommended for staging).


## Future Enhancements
> Integrate distributed load testing (xk6-distributed).
> Add soak testing (long-running stability tests).
> Use CI matrix builds to run tests with different VU/duration profiles.