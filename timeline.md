# Project Timeline — 4-Week Full-Feature Sprint

> **Start:** Mon Dec 28, 2026 · **Finish:** Sun Jan 24, 2027 (4 weeks)
> Assumes winter-break intensity: **~45–55 h/week (~190–210 h total)**. Every original milestone
> feature is in scope except edge-device validation, which is optional only if non-laptop ARM64
> hardware is actually available.

## What is in scope

**Engine (C++20):**
- RAII 64B-aligned buffers, tensors/views, checked shapes, model format v1 + validated loader
- Scalar FP32 GEMM/bias/ReLU, ExecutionPlan/Workspace/Session, CLI
- Google Benchmark suite, zero-allocation warm path, allocation/timing breakdown
- Cache-blocked GEMM with weight packing + tile sweep (`results/tile-sweep.md`)
- Hand-written NEON microkernel in isolated `-mcpu=apple-m1` target, asm checks, all-backend tests
- Persistent worker pool, output-row partitioning, `--threads` scaling (1/2/4/6/8)
- INT8 path: symmetric per-tensor activation scales, per-channel weight scales, INT32 accumulation,
  FP32 bias/logits, calibration tool, rounding/saturation/overflow tests, accuracy evaluation
- External comparison rung (Accelerate/vecLib or OpenBLAS GEMM) for context

**Data engineering:**
- Redpanda/Kafka via Docker Compose; versioned request/result schemas
- Python replayable MNIST producer with optional corruption injection
- C++ inference consumer (Kafka client or thin decoupled service boundary) with consumer offsets,
  at-least-once delivery, idempotency keys, retries/backpressure, dead-letter topic
- Results → partitioned Parquet; DuckDB curated views and aggregates
- Data quality checks (range, NaN/Inf, schema validation) + replay from stored data
- Mixed FP32/INT8 result labeling in the stream and aggregates

**Visualization:**
- React + Vite + Observable Plot/D3 dashboard over SSE/WebSocket + DuckDB history
- Live digit wall, live throughput/latency telemetry, backend race comparison, confusion matrix,
  confidence histogram, activation heatmap, pipeline health/DLQ/replay controls
- Static snapshot mode viewable without Docker/services

**Publication:**
- Performance report (kernel vs init vs warm end-to-end, FP32 and INT8, thread scaling),
  architecture diagram, demo GIFs/screenshots, runbook, resume bullets
- Edge-device section explicitly marked future work if no edge hardware is available

## Week-by-week

| Week | Dates | Focus | Est. effort |
| --- | --- | --- | --- |
| W1 | Dec 28 – Jan 3 | Reset + complete scalar engine + tools/fixtures/tests | ~48 h |
| W2 | Jan 4 – Jan 10 | Benchmarks, blocked/NEON, threads, external comparison | ~52 h |
| W3 | Jan 11 – Jan 17 | Streaming pipeline + Parquet/DuckDB lake | ~45 h |
| W4 | Jan 18 – Jan 24 | INT8 path + live dashboard + report/demo polish | ~55 h |
| **Total** | **Dec 28 – Jan 24** | | **~200 h** |

### Week 1 — Reset + scalar engine (Dec 28 – Jan 3)
- **Mon:** Purge `plan.md` from git history, force-push clean orphan commit; `/plan.md` ignored;
  scaffold `engine/`, `pipelines/`, `infra/`, `dashboard/`, `docs/`; CMake presets + CTest.
- **Tue–Thu:** `Buffer`/`Shape`/`Tensor`/`TensorView`; model format v1 + full loader validation.
- **Fri–Sun:** Scalar GEMM/bias/ReLU; `ExecutionPlan`/`Workspace`/`Session`; CLI input/output;
  Python train/export/fixtures/compare tools; kernel, loader, and e2e tests; sanitizer pass.
- **Exit:** `cpuinfer` matches PyTorch reference on 256 held-out samples; malformed files fail
  cleanly; ASan/UBSan clean.

### Week 2 — Performance engine (Jan 4 – Jan 10)
- **Mon–Tue:** Google Benchmark harness; workspace reuse + zero-alloc warm path instrumentation;
  load/pack/warm timing split; baseline `results/kernels.json`.
- **Wed–Thu:** Backend dispatch + force override; cache-blocked GEMM with init-time weight packing;
  tile sweep `{MC} × {NC} × {KC}` → `results/tile-sweep.md`; `docs/cache-notes.md` decisions.
- **Fri–Sat:** Hand-written NEON microkernel (`vfmaq_f32`, register blocked), vec4 + scalar tails,
  isolated `-mcpu=apple-m1` target; odd widths 1,2,3,4,5,7,17,63,65; `clang -S` `fmla` check;
  all-backend numerical tests + before/after benchmarks.
- **Sun:** Persistent worker pool + disjoint row/tile partitioning; small-matrix threshold;
  thread-scaling runs at 1/2/4/6/8; TSan-clean concurrency tests; FP32 milestone report draft.
- **Exit:** scalar/blocked/NEON all pass; no OOB tails; scaling + kernel numbers recorded.

### Week 3 — Streaming data platform (Jan 11 – Jan 17)
- **Mon–Tue:** Compose stack (Redpanda KRaft, topic initializer, producer, consumer, dashboard,
  optional MinIO); versioned schemas for `inference.requests` / `inference.results`; DLQ topic.
- **Wed–Thu:** Python replayable producer + corruption injection; C++ consumer/service wrapper
  around the engine (librdkafka or thin decoupled boundary); manual offsets, idempotency by
  sample id, retry/backpressure, consumer-lag observability; restart/crash recovery proof.
- **Fri–Sat:** Partitioned Parquet sink; DuckDB views/aggregates (throughput, p50/p95 latency,
  accuracy over time, per-backend stats, validation failures); replay command; data-quality metrics.
- **Sun:** Runbook in `docs/`; end-to-end soak/replay test.
- **Exit:** `docker compose up` streams end-to-end; killing/restarting consumer resumes without
  duplicate side effects; malformed records hit DLQ and are queryable.

### Week 4 — INT8 + dashboard + publication (Jan 18 – Jan 24)
- **Mon–Tue:** INT8 calibration tool (train/val only, static per-tensor activation scales, positive
  fallback for zero-range), scalar symmetric INT8 kernel (zero point 0, per-output-channel weight
  scales, INT32 accumulation, `act_scale * weight_scale[c]` dequant, FP32 bias/ReLU/requantize,
  FP32 logits), saturation/rounding-tie/overflow tests, wide-integer oracle, held-out accuracy vs
  FP32, model-size + latency reporting; stream results tagged FP32 vs INT8.
- **Wed–Fri:** Dashboard service (SSE + DuckDB) and views: live digit wall, throughput/latency
  telemetry, backend race (FP32 backends + INT8), confusion matrix, confidence histogram,
  activation heatmap, pipeline health/DLQ/replay controls; static snapshot mode.
- **Sat:** External comparison rung (Accelerate/OpenBLAS GEMM) numbers; full `docs/performance-report.md`
  with reproducible commands and honest limitations/regressions.
- **Sun:** README with diagram/GIFs/quickstart; clean-checkout verification of build, tests,
  compose stack, static demo; resume bullets with measured numbers; tag `v0.1.0-fp32` + data release tag.
- **Exit:** new viewer understands and runs everything from README in under 10 minutes.

## Optional / if time allows
- Non-laptop ARM64 edge run (Raspberry Pi 5 / cloud aarch64): batch-1 latency, workspace bytes,
  peak RSS, sustained behavior; otherwise state explicitly that edge validation is future work.
- Extra dashboard views or richer explainability beyond the six listed.

## Cut order if slipping
1. Optional edge-device run / external comparison (keep the report honest about what was not run).
2. Activation heatmap + secondary dashboard views (keep digit wall, telemetry, pipeline health).
3. Reduce tile-sweep grid (keep a small documented sweep).
4. Thread pool can ship with smaller scaling study, but keep single-thread correctness intact.
