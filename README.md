# Site Exposure Report

Proposed RapidAPI listing, BETA. Review configuration evidence you collected from your own site. Findings separate observed settings, items to review, missing evidence and informational notes. This is not a site scan, a compliance check, or proof that a system is secure. The service never contacts a website, opens URLs, resolves DNS, or independently verifies TLS. No LLM or persistent storage of requests in the app. Hosting and gateway logs are separate. The proposed free host may sleep after idle time, so the first call can take about a minute.

- `POST /v1/report`: JSON with an `evidence` object. Optional fields: `headers` (name-to-value map, null for a confirmed absent header), `spf`, `dmarc`, `robots_txt` (strings or null), and `tls_valid`, `dkim_record_present`, `llms_txt_present` (booleans). Omit unknowns. Only provide public configuration evidence; do not send credentials, cookies, authorization headers or private logs.
- `GET /health`: process health.

Checks look for selected HTTPS response headers, SPF and DMARC markers, caller-reported DKIM and TLS, and selected crawler declarations. Crawler declarations are not proof of access restriction. SPF/DKIM/DMARC evidence does not show mail alignment or delivery.

Local test: `npm ci && npm test`. Local preview: `npm start`. Production requires a proxy secret or API key configured outside the repo. Proposed Basic $0, Pro $5, Ultra $15 per month. No gateway call, payment or publication has been made for this product.
