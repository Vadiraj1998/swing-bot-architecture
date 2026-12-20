# Swing bot architecture

**[Open the zoomable map →](https://vadiraj1998.github.io/swing-bot-architecture/)**

![System map](system_map.svg?v=1797765354)

How my automated NSE F&O swing trading bot is put together: the always-on services, the data they share, and every scheduled job across a trading day (times in IST).

- **Orange**: parts that place real orders or move money
- **Green**: paper, shadow and dry-run jobs that only watch and log
- **Pink** (bottom panel): failure cases not covered or not tested yet

Runs on an Oracle Cloud ARM server using Python and the Zerodha Kite Connect API, with a React dashboard and Telegram alerts. Code is private; this repo only documents the design.

*Not investment advice. Last updated: 20 Dec 2026.*
