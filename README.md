# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8541
First observation: 2026-11-22T00:01:28.225000+00:00
Latest observation: 2026-12-21T18:06:40.029000+00:00
5-minute slots captured: 8541 of 8570 expected (99.66% coverage); missing: 29
Trigger sources: schedule=31, workflow_dispatch=8510

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8541 | 8533 | 7 | 8540 | 0 | 0 | 0 | 0.6055 |
| ETHUSDT | 8541 | 8534 | 7 | 8541 | 0 | 1 | 0 | 0.9523 |
| SOLUSDT | 8541 | 8534 | 7 | 8541 | 0 | 2 | 2 | 2.1784 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
