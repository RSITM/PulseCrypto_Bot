# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8450
First observation: 2026-11-25T00:01:24.784000+00:00
Latest observation: 2026-12-24T10:31:42.961000+00:00
5-minute slots captured: 8450 of 8479 expected (99.66% coverage); missing: 29
Trigger sources: schedule=29, workflow_dispatch=8421

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8450 | 8442 | 7 | 8449 | 0 | 0 | 0 | 0.6275 |
| ETHUSDT | 8450 | 8443 | 7 | 8450 | 0 | 2 | 1 | 0.9769 |
| SOLUSDT | 8450 | 8443 | 7 | 8450 | 0 | 2 | 2 | 2.1525 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
