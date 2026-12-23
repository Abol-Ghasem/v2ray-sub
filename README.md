# v2ray-sub

Auto-tested free v2ray configs. Pipeline: fetch 4 sources → TCP test → random sample per source → real xray latency → download speed → exit-IP cleanliness → 0–10 score.

**IP cleanliness data by [IPOK](https://ipok.io)** (free batch API) with ip-api.com fallback.

Files: `top10.txt`, `top100.txt` (plain URI list), `top100_sub.txt` (base64), `all.txt` (combined), `top_ir.txt`.
Label format: `{score} - IP clean {rate}% - {speed}mb/s`
