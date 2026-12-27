---
name: llm-load-testing
description: >-
  Load testing LLM APIs for streaming performance — TTFT, inter-token latency, throughput SLOs.
  Use when you need to verify an AI chatbot or LLM API can handle concurrent users within latency
  targets, or before production launch of a streaming AI feature. Triggers on: "LLM load test",
  "chatbot performance test", "TTFT benchmark", "streaming API load", "time to first token", "LLM
  throughput", "SSE load test", "concurrent LLM users", "k6 LLM", "locust LLM", "LLM performance
  SLO", "gatling sse", "gatling LLM", "gatling slos".
---

# LLM Load Testing

LLM API performance differs from standard REST APIs: the response streams token-by-token. TTFT (Time to First Token) dominates perceived responsiveness; total latency is secondary. Standard load tools need adaptation for SSE/streaming endpoints.

## Key Metrics

| Metric | Abbrev | Meaning | Chat SLO | RAG SLO |
|--------|--------|---------|----------|---------|
| Time to First Token | TTFT | Latency from request → first byte of response | < 500 ms | < 50 ms |
| Inter-Token Latency | ITL | Time between consecutive tokens | < 200 ms | < 50 ms |
| Tokens per Second | TPS | Output throughput per request | — | — |
| End-to-End Latency | E2E | Total time from request to last token | — | — |
| Concurrent Requests | — | Users actively streaming simultaneously | — | — |

> A TTFT > 1 s under load = users perceive the app as broken. Add network distance: a "300 ms TTFT" measured us-east-1 to us-east-1 becomes 600–900 ms from Southeast Asia.

## Tool Selection for Streaming Endpoints

| Tool | SSE Support | Best For |
|------|-------------|----------|
| **Gatling** | Native | Best choice — built-in SSE, Java/Kotlin/Scala/JS/TS SDKs, precise percentile reporting |
| **Locust** | Custom (geventhttpclient) | ML teams in Python; cap at ~500 concurrent for SSE |
| **k6** | Via `xk6-sse` community extension | Go-based, very efficient; recent k6 resolves `k6/x/sse` automatically, no custom build |

## Locust — LLM Streaming Load Test

```python
# locustfile.py
import json
import os
import random
import time
from locust import HttpUser, task, between

API_KEY = os.environ["API_KEY"]
MODEL = os.environ.get("LLM_MODEL", "gpt-4o")

class LLMStreamingUser(HttpUser):
    wait_time = between(1, 3)

    @task
    def chat_completion(self):
        start = time.perf_counter()
        ttft_ms = None
        done = False
        stream_error = None

        with self.client.post(
            "/v1/chat/completions",
            json={"model": MODEL, "messages": [{"role": "user", "content": self._sample_prompt()}], "stream": True},
            headers={"Authorization": f"Bearer {API_KEY}"},
            stream=True,
            catch_response=True,
        ) as response:
            # An explicit success() overrides Locust's own status check, so check first.
            if response.status_code != 200:
                response.failure(f"HTTP {response.status_code}")
                return

            # Default chunk_size=512 holds back small events when the server doesn't use chunked encoding.
            for line in response.iter_lines(chunk_size=1):
                if not line.startswith(b"data:"):
                    continue
                data = line[5:].strip()
                if data == b"[DONE]":
                    done = True
                    break
                event = json.loads(data)
                if event.get("error"):            # errors can arrive after a 200
                    stream_error = event["error"]
                    break
                choices = event.get("choices") or []   # usage chunks have no choices
                # The first chunk is usually role-only. Only real content counts as a token.
                if ttft_ms is None and choices and choices[0].get("delta", {}).get("content"):
                    ttft_ms = (time.perf_counter() - start) * 1000

            e2e_ms = (time.perf_counter() - start) * 1000
            # With stream=True Locust stops its clock at the headers. Report the full stream instead.
            response.request_meta["response_time"] = e2e_ms

            if stream_error:
                response.failure(f"error event in stream: {stream_error}")
            elif not done:
                response.failure("stream ended without [DONE]")
            elif ttft_ms is None:
                response.failure("stream had no content")
            elif e2e_ms > 30_000:
                response.failure("E2E latency exceeds 30s")   # no number: it would split the failure stats
            else:
                response.success()

        if ttft_ms is not None:
            self.environment.events.request.fire(
                request_type="SSE", name="TTFT", response_time=ttft_ms, response_length=0
            )

    def _sample_prompt(self):
        # Replace with prompts sampled from production logs
        return " ".join(["test"] * random.choice([50, 80, 120, 200, 350]))
```

Run:
```bash
locust -f locustfile.py --headless -u 50 -r 5 -t 10m --host https://api.example.com \
  --html report.html --csv results
```

### False passes to check for in any streaming locustfile

Each of these was reproduced on Locust 2.48.0 against a local mock SSE server:

| Mistake | Result | Fix |
|---|---|---|
| Calling `response.success()` without checking the status | A server returning only HTTP 500 is reported as **0% failures**, exit code 0 | Check `status_code` before reading the stream |
| Timing the first `data:` line | TTFT reads ~4 ms when the first real token arrives at ~300 ms, because the first chunk only carries the role | Wait for non-empty `delta.content` |
| Trusting the built-in response time with `stream=True` | The clock stops at the headers (~4 ms for a ~560 ms stream) | Set `response.request_meta["response_time"]` |
| `iter_lines()` with its default `chunk_size=512` | TTFT is ~100 ms too high when the server doesn't use chunked encoding | `iter_lines(chunk_size=1)`. It costs more client CPU, so watch for Locust's CPU warning and add workers |
| Not checking for `[DONE]` or in-stream errors | Truncated answers count as successes | Fail unless `[DONE]` arrives. Adjust if your API ends streams differently |

Before trusting a green run, point the locustfile at a stub that always returns 500 and confirm that it fails.

## Gatling — Native SSE Support

Use `sse(...)`, not `http(...)`. A plain `http(...).post()` with `status().is(200)` reports one time for the whole
response, so it has no TTFT, and it **passed** streams that were cut off or carried an error event after the 200.

```java
// src/test/java/LlmStreamingSimulation.java   (Gatling 3.17; run with: mvn gatling:test)
import static io.gatling.javaapi.core.CoreDsl.*;
import static io.gatling.javaapi.http.HttpDsl.*;
import io.gatling.javaapi.core.*;
import io.gatling.javaapi.http.*;
import java.time.Duration;

public class LlmStreamingSimulation extends Simulation {
  static final String TOKEN = "$.data.choices[0].delta.content";

  HttpProtocolBuilder protocol = http.baseUrl(System.getenv("LLM_API_URL"))
    .header("Authorization", "Bearer " + System.getenv("API_KEY"))
    .sseSetCheckBuffer(5000, Duration.ofMinutes(2)); // keeps events that arrive before setCheck

  ScenarioBuilder chat = scenario("LLM chat").exec(
    sse("connect").post("/v1/chat/completions")
      .body(StringBody("{\"model\":\"gpt-4o\",\"stream\":true,\"messages\":[{\"role\":\"user\",\"content\":\"Explain RAG in 3 sentences.\"}]}"))
      .asJson()
      .await(10).on(
        sse.checkMessage("first token")
          .matching(jsonPath(TOKEN).not(""))       // skips the role-only chunk
          .check(jsonPath(TOKEN).exists())),
    sse("wait for done").setCheck().await(60).on(
      sse.checkMessage("done")
        .matching(substring("[DONE]"))
        .check(substring("[DONE]"))),
    sse("close").close()
  );

  {
    setUp(chat.injectOpen(
        rampUsersPerSec(1).to(20).during(60),
        constantUsersPerSec(20).during(600)))
      .protocols(protocol)
      .slos(
        slo.request("connect").responseTime().percentile(95).lt(200),     // request sent -> headers
        slo.request("first token").responseTime().percentile(95).lt(500), // headers -> first token
        slo.request("done").successCount().gt(0), // fails when no stream ever completes
        slo.requests().errorRatio().lt(1)
      );
  }
}
```

- **TTFT = `connect` + `first token`.** Gatling reports them as separate requests. A server that holds back its headers
  until the model starts moves the delay into `connect` and leaves `first token` near 0 ms, so put a limit on both.
- **Do not rely on `slo.group(...).duration()` in CI.** Open-source Gatling prints `[N/A] ... (evaluated by Gatling
  Enterprise only)` and the run still passes. Look for `[N/A]` lines in the output.
- `slos(...)` replaces `assertions(...)`, deprecated in 3.17.0. The old form still works and prints its replacement.
- Event data that is JSON is parsed, so `$.data.choices[0]...` works. `[DONE]` is not JSON: `jsonPath("$.data")` never
  matched it, so use `substring`.
- `sseSetCheckBuffer` needs 3.16.1+. Without it, events that arrive before `setCheck` are not matched.
- One virtual user sends one prompt here. Add a feeder for varied prompts so provider prompt caching does not flatter the result.

## k6 with xk6-sse Extension

```javascript
// k6-llm-test.js  (recent k6 fetches k6/x/sse itself; older versions need an xk6 build)
import sse from 'k6/x/sse';
import { check } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const ttft = new Trend('ttft', true);          // a threshold needs a metric that is declared and fed
const streamOk = new Rate('stream_ok');

export const options = {
  vus: 50,
  duration: '10m',
  thresholds: {
    ttft: ['p(95)<500'],
    stream_ok: ['rate>0.99'],
  },
};

export default function () {
  const start = Date.now();
  let gotToken = false;
  let done = false;

  const response = sse.open('https://api.example.com/v1/chat/completions', {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${__ENV.API_KEY}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ model: 'gpt-4o', messages: [{ role: 'user', content: 'Ping' }], stream: true }),
  }, function (client) {
    client.on('event', (event) => {
      if (!event.data) return;
      if (event.data.trim() === '[DONE]') { done = true; return; }
      const choice = (JSON.parse(event.data).choices || [])[0];
      if (!gotToken && choice && choice.delta && choice.delta.content) {
        gotToken = true;
        ttft.add(Date.now() - start);
      }
    });
    client.on('error', (e) => console.error(e.error()));
  });

  streamOk.add(check(response, {
    'status 200': (r) => r && r.status === 200,
    'complete stream': () => gotToken && done,
  }));
}
```

## Load Test Protocol

```
1. Warm-up run    — 10 users, 2 minutes (fills cache, JIT, connection pools)
2. Ramp test      — ramp from 1 → target concurrency over 60s
3. Sustained load — hold target concurrency for 10 minutes
4. Soak test      — hold target concurrency for 60 minutes (catches memory leaks)

Concurrency targets (typical):
  MVP launch:      20–50 concurrent
  Growth phase:    100–200 concurrent
  Enterprise:      500+ (use Gatling)

Sample prompt distribution: pull from production logs, not synthetic.
Run 3× across different times of day (provider rate limits vary).
```

## Interpreting Results

| Observation | Diagnosis |
|-------------|-----------|
| TTFT high, ITL fine | Slow prompt processing / token-classification overhead |
| ITL spikes at p99 | Provider throttling or memory-bandwidth pressure in decode |
| TTFT grows linearly with concurrency | Queuing at the inference server — need horizontal scaling |
| TTFT fine, E2E high | Long output sequences draining throughput |
| High error rate > 5 users | Rate limit hit — add request queue / backpressure |

## CI Gate Integration

```yaml
# .github/workflows/llm-perf.yml
name: LLM Performance Gate
on:
  push:
    paths: ['prompts/**', 'system_prompt.txt']  # run when prompt/model changes

jobs:
  load-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Locust
        run: pip install locust
      - name: Run 2-min load test
        env:
          API_KEY: ${{ secrets.LLM_API_KEY }}
        run: |
          locust -f locustfile.py --headless -u 20 -r 2 -t 2m \
            --host ${{ vars.LLM_API_URL }} --csv ci_results
      - name: Assert TTFT p95 < 500ms
        run: python assert_slos.py ci_results_stats.csv
```

```python
# assert_slos.py
import csv, sys
with open(sys.argv[1]) as f:
    rows = {row["Name"]: row for row in csv.DictReader(f)}

if "TTFT" not in rows:
    sys.exit("No TTFT samples: every request failed or none ran")
p95 = float(rows["TTFT"]["95%"])
if p95 >= 500:
    sys.exit(f"TTFT p95={p95:.0f}ms exceeds 500ms SLO")
print(f"TTFT p95={p95:.0f}ms OK")
```

## Key Principles

- Always measure **TTFT separately** from E2E — they diagnose different failure modes
- Use real prompt-length distributions, not "Hello" — short prompts hide prefill latency
- Account for geographic distance — test from a node close to your users' region
- Streaming endpoints need SSE-aware tools; total-time-only metrics are misleading for UX
- A clean perf baseline before launch makes degradation regressions detectable later

## Sources

- https://gatling.io/blog/load-testing-an-llm-api
- https://latitude.so/blog/ultimate-guide-llm-load-testing
- https://medium.com/@hiteshpara762/how-i-load-tested-a-conversational-ai-chatbot-agent-with-a-streaming-endpoint-c8e26e7a091b
- https://blog.premai.io/load-testing-llms-tools-metrics-realistic-traffic-simulation-2026/
- https://github.com/phymbert/xk6-sse (README and `examples/llm.js`; the k6 script above follows them but has not been executed here)
- https://pypi.org/project/locust/2.48.0/ (the Locust script and CI gate were executed on this version against a local mock server)
- https://raw.githubusercontent.com/gatling/gatling.io-doc/main/content/reference/script/sse/index.md (SSE checks and `sseSetCheckBuffer`)
- https://repo1.maven.org/maven2/io/gatling/highcharts/gatling-charts-highcharts/3.17.0/ (the Gatling simulation was executed on this version, with a shorter load profile, against a local mock server: healthy, HTTP 500, truncated, in-stream error, late headers, slow first token)
