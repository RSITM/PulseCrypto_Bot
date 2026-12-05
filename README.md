# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8365
First observation: 2026-11-06T00:01:21.051000+00:00
Latest observation: 2026-12-05T03:21:31.638000+00:00
5-minute slots captured: 8365 of 8393 expected (99.67% coverage); missing: 28
Trigger sources: schedule=34, workflow_dispatch=8331

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8365 | 8357 | 7 | 8364 | 0 | 0 | 0 | 0.2496 |
| ETHUSDT | 8365 | 8358 | 7 | 8365 | 0 | 0 | 0 | 0.6045 |
| SOLUSDT | 8365 | 8358 | 7 | 8365 | 0 | 1 | 1 | 1.9592 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
