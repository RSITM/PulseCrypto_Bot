# PulseCrypto V2-B: public book and order-flow forward observations

**Research-only public exchange market data; zero orders, no portfolio writes.**

Snapshots retained on branch: 8460
First observation: 2026-11-21T00:01:27.749000+00:00
Latest observation: 2026-12-20T10:31:37.491000+00:00
5-minute slots captured: 8460 of 8479 expected (99.78% coverage); missing: 19
Trigger sources: schedule=31, workflow_dispatch=8429

| Symbol | Samples | On-time | Delayed | Candle history verified | Depth unavailable | Price-only candidates | Depth-gated candidates | Mean on-time spread (bps) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| BTCUSDT | 8460 | 8453 | 6 | 8459 | 0 | 0 | 0 | 0.5927 |
| ETHUSDT | 8460 | 8454 | 6 | 8460 | 0 | 1 | 0 | 0.9417 |
| SOLUSDT | 8460 | 8454 | 6 | 8460 | 0 | 2 | 2 | 2.1915 |

Order-book metrics are sampled *only when GitHub runs*; resting depth can be spoofed or canceled and is not a guaranteed fill.
The public last-200-trades REST endpoint is a partial recent sample, not historical tick coverage or verified continuous order flow.
Neither candidates nor observed spread imply a profitable forward strategy.
Scheduled GitHub Actions jobs may run late or be skipped. Delayed data is never backdated to a completed 5m candle.
Retention deletes old files from the current branch tip, but Git commit history may still retain earlier snapshots.
