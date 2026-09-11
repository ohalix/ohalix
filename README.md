# Hi, I'm Olamide (Halix) 👋

Backend-focused Python developer building APIs, automation, and data-collection systems — aspiring toward full-stack development.

## About me

- I like problems where reliability matters more than novelty — retries, rate limits, concurrency, data integrity.
- Currently deepening my testing, deployment, and database design skills.
- Open to junior backend developer roles, internships, and collaborations.

## Currently working on

- Preparing a second backend project for public release.
- Strengthening test coverage and deployment practices.
- Building on machine learning fundamentals (Coursera-certified, January 2026).

## Selected project

### LeadFinder — Lead Generation & Outreach Pipeline

A backend system for scraping, filtering, and contacting business leads — built to survive the realities of scraping at scale: blocking, rate limits, and inconsistent data.

- Parallelized independent searches with `ThreadPoolExecutor`, using a config-snapshot pattern to keep shared state thread-safe.
- Abstracted scraping methods (SerpAPI, direct requests, Playwright) behind a common interface, with `tenacity`-based retries and a Playwright fallback for anti-bot defenses — instead of relying on user-agent spoofing.
- Respected site crawl rules with `protego` (robots.txt parsing) and validated contact numbers with `phonenumbers`.
- Stored results in SQLite (WAL mode) for safe concurrent access, layering in local-pack search after the main scrape loop completes.
- Automated outreach over SMTP with reusable templates, backed by a pytest suite and a full architecture write-up.

**Stack:** Python, Flask, httpx, tenacity, BeautifulSoup4, lxml, Playwright, SQLite (WAL mode), SerpAPI

[Source code](https://github.com/ohalix/leadfinder)

## Technologies

**Languages:** Python, SQL

**Backend:** Flask, httpx, ThreadPoolExecutor, SMTP & email templating

**Scraping & resilience:** BeautifulSoup4, lxml, Playwright, tenacity, protego, phonenumbers

**Data & storage:** SQLite (WAL mode)

**APIs:** SerpAPI

**Tools:** Git, GitHub, pytest, python-dotenv, Linux

## Connect

- Resume: [Google Docs](https://docs.google.com/document/d/1aT85QzoLBWzHaa13lwd_H9m6Gw7NoUcaivSW6AyM-sA/edit?usp=sharing)
- Email: [ola.halix@gmail.com](mailto:ola.halix@gmail.com)
- Discord: halix
- X: [@olamidde_](https://x.com/olamidde_)

Open to junior backend roles, internships, and collaboration — reach out through any of the above.
