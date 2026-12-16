# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8403
First observation: 2026-11-17T00:01:21.370000+00:00
Latest observation: 2026-12-16T05:21:31.822000+00:00
5-minute slots captured: 8403 of 8417 expected (99.83% coverage); missing: 14
Trigger sources: schedule=25, workflow_dispatch=8378

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8403 | 8397 | 5 | 8402 | 0 | 0 | 0 | 0.5176 |
| ETHUSDT | 8403 | 8398 | 5 | 8403 | 0 | 0 | 0 | 0.8486 |
| SOLUSDT | 8403 | 8398 | 5 | 8403 | 0 | 1 | 1 | 2.1494 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
