Fingerprinting Tactics with Pyppeteer and Playwright Code Samples
==

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/108-fingerprinting-tactics-webinar.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What the samples cover](#what-the-samples-cover)
- [Setup](#setup)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What the samples cover

Browser fingerprinting is the set of signals a page can read about the client that is visiting it — the `navigator` object, screen geometry, fonts, WebGL and canvas output, time zone, and the ways an automated browser differs from a hand-driven one by default.

These are the code samples from the "Fingerprinting Tactics with Pyppeteer and Playwright" webinar. They read those surfaces from both libraries side by side, so you can see the same measurement in each API, and show how browser parameters are configured when an automated session should present a coherent environment.

Pyppeteer is the Python port of Puppeteer and needs a pinned Chromium revision for some of the samples; [Playwright](https://playwright.dev/python/) is the newer of the two and is the one to reach for in new work.

## Setup

These are the base code samples used during the "Fingerprinting Tactics with Pyppeteer and Playwright Code Samples" webinar by Oxylabs.

Tested with python3.10

Requirements:
```
pip install -r requirements.txt
```

When running pyppeteer samples, headful mode might not work unless this environment variable is set:
```
PYPPETEER_CHROMIUM_REVISION=747023
```

Proxy authentication info is contained in `proxy_auth.py` files:
```python
PROXY_URL = "http://pr.oxylabs.io:7777"
PROXY_USERNAME = "user"
PROXY_PASSWORD = "password"
```
Change these constants to your credentials.

## Practical use cases

| Use case | What the samples show |
| --- | --- |
| Reading the navigator surface | The properties a page queries first, in both libraries |
| Screen and viewport geometry | What a default headless launch reports, and how to set it |
| Time zone and locale | Configuring them so they match the exit node being used |
| Canvas and WebGL output | Where rendering differences between machines come from |
| Pyppeteer vs Playwright | The same measurement expressed in each API |
| Routing through a proxy | Credentials supplied through `proxy_auth.py` |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to run the samples?

Python 3.10 and `pip install -r requirements.txt`. For the headful Pyppeteer samples, also export `PYPPETEER_CHROMIUM_REVISION=747023`.

### Why are both Pyppeteer and Playwright included?

The webinar compared them. Pyppeteer mirrors the Puppeteer API in Python; Playwright has its own, covers more browsers and is actively maintained — seeing the same check in both makes the differences concrete.

### Where do proxy credentials go?

Into `proxy_auth.py`, as the constants shown above. The samples that route traffic through a proxy read them from there.

### Should I use Pyppeteer for new projects?

Generally no. It is useful here because the webinar used it, but Playwright for Python is the better-supported option today.

### How does this relate to Oxylabs products?

The samples are educational. [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877) provides managed browser sessions as a service, and [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877) provide the exit nodes underneath them.

## Learn more

- [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877) — managed browser sessions, and its [documentation](https://developers.oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877) — exit nodes, session control and location targeting
- [oxycon2021-active-fingerprinting-pyppeteer](https://github.com/oxylabs/oxycon2021-active-fingerprinting-pyppeteer) — the earlier OxyCon samples
- [playwright-web-scraping](https://github.com/oxylabs/playwright-web-scraping) — Playwright from the beginning
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=fingerprinting_tactics_webinar&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
