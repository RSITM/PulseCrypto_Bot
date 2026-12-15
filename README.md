# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8350
First observation: 2026-11-16T00:01:28.270000+00:00
Latest observation: 2026-12-15T01:31:28.047000+00:00
5-minute slots captured: 8350 of 8371 expected (99.75% coverage); missing: 21
Trigger sources: schedule=24, workflow_dispatch=8326

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8350 | 8343 | 6 | 8349 | 0 | 0 | 0 | 0.4862 |
| ETHUSDT | 8350 | 8344 | 6 | 8350 | 0 | 0 | 0 | 0.8213 |
| SOLUSDT | 8350 | 8344 | 6 | 8350 | 0 | 1 | 1 | 2.1427 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
