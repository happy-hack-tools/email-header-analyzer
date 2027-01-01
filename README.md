# Email Header Analyzer — Happy Hack Tools

Analyze email headers in your browser: SPF, DKIM and DMARC results, From vs Reply-To mismatch, and hop count.

## ▶ Use it live

**[https://tools.itsmeeamith.tech/email-header-analyzer.html](https://tools.itsmeeamith.tech/email-header-analyzer.html)**

No sign-up, no install — it runs in your browser.

## Features

- Extracts SPF / DKIM / DMARC authentication results
- Flags From vs Reply-To and Return-Path mismatches (classic spoofing tells)
- Counts Received hops to trace the delivery path
- Load-example button so you can see a worked analysis first

## How to use

In your mail client, view the message source/headers, copy them, paste here and hit **Analyze headers**. Check authentication results and sender mismatches before trusting the message.

## Privacy

Headers are parsed locally — email content is never uploaded, which matters when the headers come from a real incident. The shared design script (`amith-design.js`) loads a public blog-post index from blog.itsmeeamith.tech for the Ctrl+K palette; it sends none of your input. The live site's analytics beacon is removed from this repo copy.

## Run it locally

This repo is the standalone source of the live tool — plain HTML, CSS and
JavaScript, no build step and no dependencies.

```bash
git clone https://github.com/happy-hack-tools/email-header-analyzer.git
cd email-header-analyzer
# then either open index.html in your browser, or serve it:
python3 -m http.server 8000
# → http://localhost:8000
```

Note: a few browser APIs (Web Crypto, clipboard) require a secure context,
so serving over `localhost` works better than opening the file directly.

## Tech stack

- Vanilla HTML / CSS / JavaScript (no framework, no build step)
- Shared Happy Hack design layer (`amith-design.css` / `amith-design.js`):
  animated network background, Ctrl+K palette, glass cards, reduced-motion safe
- Canonical/SEO tags point at the live tool so this copy never competes with it

## Part of Happy Hack Tools

One of 19 free browser tools for SOC analysts, security learners and CTF
players: **[https://tools.itsmeeamith.tech](https://tools.itsmeeamith.tech)**

Built by Amith Sandesh — [https://itsmeeamith.tech](https://itsmeeamith.tech)

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, learn from it.
