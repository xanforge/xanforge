# Blxkhearted Xvn - XanForge

**Python automation developer since June 2023**

I build practical automation for small businesses and teams: Telegram bots, API integrations, workflow automation, and file/spreadsheet tools in Python. My work is focused on reliable, usable systems that remove repetitive manual work — lead intake, alerts, logging, monitoring, and data handling.

- 🌐 Portfolio: [xanforge.github.io](https://xanforge.github.io)

- 📧 Email: [xandamaestro@gmail.com](mailto:xandamaestro@gmail.com)
- 📱 Phone / WhatsApp: +2347037950212

## Featured projects

### [telegram-lead-alert-bot](https://github.com/xanforge/telegram-lead-alert-bot)
A Python Telegram lead-intake bot for small businesses: lead capture with validation, duplicate filtering, urgent-lead flagging, owner alerts, and a spreadsheet/CSV log with a daily summary. Ships as a single-file executable (`.pyz`) with GitHub Actions CI — test matrix across Python 3.10–3.12, executable build, demo, and release workflows. CI is green.

### [telegram-api-monitor](https://github.com/xanforge/telegram-api-monitor)
Monitoring tooling built around the Telegram Bot API — checking API/service health and surfacing alerts instead of silent failures.

### [client-workflow-automation](https://github.com/xanforge/client-workflow-automation)
Workflow automation patterns for client operations: connecting the steps between intake, processing, notification, and record-keeping so work moves without manual chasing.

### [file-automation-tool](https://github.com/xanforge/file-automation-tool)
File-handling automation in Python — organising, processing, and transforming files and spreadsheet data that would otherwise be done by hand.

### [xanforge.github.io](https://xanforge.github.io)
My portfolio site: services, featured work, and contact details in one place.

### [pentest-lab](https://github.com/xanforge/pentest-lab)
A defensive security learning lab. I use it to study how attacks work so I can build safer systems — security research and education, not offensive tooling for hire.

### [autorevive-ng](https://github.com/xanforge/autorevive-ng)
A demo project exploring automation for Nigerian auto services. Labelled honestly as a demo, not a production client system.

## Build in public — recent devlogs

Small, tested improvements shipped in the open. The pattern behind them: handle input the way people actually send it, fail loudly instead of silently, and back each fix with a test. This week's theme was hostile and oddly-shaped input — a message that wants to become a spreadsheet formula, headers no template predicted, file names Windows refuses, and a reminder time that changes meaning across timezones.

- [10am in Lagos is not 10am everywhere — zoneinfo reminders in Python stdlib](https://xanforge.github.io/blog/zoneinfo-reminders-python-stdlib.html) — store UTC, display `Africa/Lagos`, and never trust a naive datetime
- [A placeholder is not a label (and your customers are on phones)](https://github.com/xanforge/autorevive-ng/issues/2) — real form labels, `aria-labelledby` that resolves, and a `width=device-width` viewport, checked in CI
- [X-Frame-Options: banana is not clickjacking protection](https://github.com/xanforge/pentest-lab/issues/2) — validating header values, and parsing CSP directives instead of substring-matching them
- [CON.txt is not a file name on Windows](https://github.com/xanforge/file-automation-tool/issues/2) — reserved device names, illegal characters and trailing dots rejected before a rename breaks on someone else's machine
- [Nobody's spreadsheet says "customer,email,product,amount"](https://github.com/xanforge/client-workflow-automation/issues/2) — header aliases like `Customer Name` and `Amount (₦)`, with ambiguous columns failing loudly instead of overwriting
- [Retrying instantly three times is just failing three times faster](https://github.com/xanforge/telegram-api-monitor/issues/2) — backoff between connection retries, so one network blip doesn't burn every attempt
- [A customer message starting with "=" should not become a spreadsheet formula](https://github.com/xanforge/telegram-lead-alert-bot/issues/2) — CSV formula injection neutralised on export, validated contacts untouched
- [Your spreadsheet is not a database — a SQLite order log in Python stdlib](https://xanforge.github.io/blog/sqlite-order-log-python-stdlib.html) — integer kobo, parameterised queries, `CHECK` constraints
- [Three silent ways a static site breaks — now caught in CI](https://github.com/xanforge/autorevive-ng/issues/1) — duplicate ids, `target="_blank"` without `noopener`, dangling `label for`
- [A cookie named "secure" is not a Secure cookie](https://github.com/xanforge/pentest-lab/issues/1) — parsing cookie attributes, not flag words in names/values

## Open source

Contributor to **[Argus](https://github.com/argus-code-scanning/argus-codescan-mcp)** — an open-source security scanner (SAST, secrets, malware, IaC) built in Python.

- Added a pre-commit hook example using `argus review --staged` to block high-severity issues before commits.
- 📄 [Pull Request #87](https://github.com/argus-code-scanning/argus-codescan-mcp/pull/87)

## Services & pricing

Indicative starting ranges — final quote depends on scope, integrations, and timeline. No payment is due before we agree the scope in writing.

| Service | Typical range (USD) | What it covers |
| --- | --- | --- |
| Pilot project | $150–$250 | A small, well-scoped first build to prove the workflow — e.g. a single-purpose bot or automation with logging |
| Standard Telegram / automation bot | $250–$750 | Lead intake, alerts, validation, database/CSV logging, deployment guidance, and handover notes |
| Spreadsheet / website automation | $200–$500 | Spreadsheet processing, reporting automation, or a simple business website with contact/lead capture |

What I build:

- 🤖 Telegram bots (lead intake, alerts, order/enquiry handling)
- 🔌 API integrations
- 🗄️ Database-backed applications (SQLite)
- ⚙️ Workflow and file automation
- 📊 Spreadsheet processing and reporting

## Tech stack

**Languages:** `Python` `PHP` `JavaScript` `SQL` `HTML` `CSS`

**Tools & platforms:** `Git` `GitHub` `GitHub Actions` `SQLite` `Telegram Bot API` `Linux` `Termux`

## About, honestly

- Freelance Python automation developer (XanForge) since June 2023.
- Highest formal qualification: SSCE. My portfolio and repositories above are the evidence of my work — I don't claim a degree, and I don't list clients or testimonials I can't point to. Demo projects are labelled as demos.
- Currently developing: advanced Python and software engineering, web security, and automation systems.
- Open to: freelance automation projects, remote software roles, and technical collaboration.

## Contact

- 📧 [xandamaestro@gmail.com](mailto:xandamaestro@gmail.com)
- 📱 +2347037950212

- 🌐 [xanforge.github.io](https://xanforge.github.io)

> Build skills. Build systems. Build relentlessly.
