# Week 3 stress notes
## 1. Bad requests
- What I sent:
   curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "hi"'
- What happened:
{"detail":[{"type":"json_invalid","loc":["body",17],"msg":"JSON decode error","input":{},"ctx":{"error":"Expecting ',' delimiter"}}]}
- What I'd change:
curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "hi"}'
## 2. A 5,000-character question
- What I sent:
python scripts/stress_test.py --requests 50 --concurrent 50
- What happened (status, seconds, cost, compared with a one-line question):
Stress test: 50 requests, up to 50 concurrent
────────────────────────────────────────────────────────────
Total wall time:   60.18s
Successes:         49 / 50
Effective req/s:   0.83

Latency (successful requests):
  min:   3.06s
  p50:   14.88s
  p95:   29.74s
  max:   37.08s

Failures (1):
  idx=37  ReadTimeout: 
- What I'd change:
## 3. A disconnect mid-stream
- What I sent:
- What happened (curl, terminal 1, /health afterwards):
- What I'd change:
## 4. 20 requests, 5 at a time
- What I sent:
python scripts/stress_test.py --requests 5 --concurrent 5
- What happened (succeeded, p50, p95, anything else):
Stress test: 5 requests, up to 5 concurrent
────────────────────────────────────────────────────────────
Total wall time:   38.33s
Successes:         5 / 5
Effective req/s:   0.13

Latency (successful requests):
  min:   8.91s
  p50:   15.59s
  p95:   38.33s
  max:   38.33s
- What I'd change:
