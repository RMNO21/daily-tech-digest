# 📰 Daily Tech & AI Digest

[![Daily Tech Digest](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml/badge.svg)](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.x](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)

Keeping up with fast-moving tech and AI news means constantly checking feeds and losing track of past discussions—**daily-tech-digest** solves this by automatically curating the top Hacker News stories into a clean, GitHub-native daily briefing with a permanent Markdown archive.

- **Automated Daily Sync:** Runs on a scheduled GitHub Actions workflow (`daily-digest.yml`) so the front page stays fresh with zero manual effort.
- **Zero-Dependency Engine:** Built with the pure Python standard library (`scraper.py`)—no `pip install`, no API keys, and no external databases.
- **Permanent Markdown Archive:** Saves dated snapshots in `archive/YYYY-MM-DD.md` so you can search, link, or revisit past trends anytime.
- **Direct Discussion Context:** Pairs every story with live points, comment counts, and one-click access to the Hacker News thread.
- **Fork-and-Customize Ready:** Fork the repo, adjust `TOP_STORIES_COUNT` or the cron schedule, and run your own personal digest in minutes.

---

## 👀 Preview

![Daily Tech Digest Preview](assets/demo-preview.png)

---

## 🚀 Latest News

| # | Story | Points | Comments | Discussion |
|:---:|:---|:---:|:---:|:---:|
| **1** | [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) | ⭐ 727 | 💬 210 | [HN Thread](https://news.ycombinator.com/item?id=50940325) |
| **2** | [Keycloak authentication bypass/account takeover vulnerability (CVE-2026-127227)](https://nvd.nist.gov/vuln/detail/cve-2026-127227) | ⭐ 175 | 💬 39 | [HN Thread](https://news.ycombinator.com/item?id=50942394) |
| **3** | [Bill C-22's passage is a generational mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) | ⭐ 1135 | 💬 317 | [HN Thread](https://news.ycombinator.com/item?id=50936183) |
| **4** | [Google Search now forcing login after 30 results](https://www.seroundtable.com/google-search-login-30-results-42783.html) | ⭐ 254 | 💬 152 | [HN Thread](https://news.ycombinator.com/item?id=50928360) |
| **5** | [Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0) | ⭐ 740 | 💬 417 | [HN Thread](https://news.ycombinator.com/item?id=50936753) |
| **6** | [1Password autofill leaked name, email and partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) | ⭐ 232 | 💬 112 | [HN Thread](https://news.ycombinator.com/item?id=50939439) |
| **7** | [Claude Conjectures](https://www.anthropic.com/conjectures) | ⭐ 410 | 💬 233 | [HN Thread](https://news.ycombinator.com/item?id=50938868) |
| **8** | [Internet Friends](https://xkcd.com/3338/) | ⭐ 1437 | 💬 301 | [HN Thread](https://news.ycombinator.com/item?id=50924121) |
| **9** | [Superconductivity in high-pressure hydrides confirmed near the ice point](https://www.mpic.de/6132695/superconductivity-in-high-pressure-hydrides) | ⭐ 78 | 💬 76 | [HN Thread](https://news.ycombinator.com/item?id=50927911) |
| **10** | [Sprites (YC W22) is hiring an AI harness engineer in San Francisco](https://www.workatastartup.com/jobs/131519) | ⭐ 1 | 💬 0 | [HN Thread](https://news.ycombinator.com/item?id=50942629) |

---

## 🗄️ News Archive

- 📅 [2026-12-17](archive/2026-12-17.md)
- 📅 [2026-12-16](archive/2026-12-16.md)
- 📅 [2026-12-14](archive/2026-12-14.md)
- 📅 [2026-12-13](archive/2026-12-13.md)
- 📅 [2026-12-12](archive/2026-12-12.md)
- 📅 [2026-12-10](archive/2026-12-10.md)
- 📅 [2026-12-09](archive/2026-12-09.md)
- 📅 [2026-12-08](archive/2026-12-08.md)
- 📅 [2026-12-07](archive/2026-12-07.md)
- 📅 [2026-12-06](archive/2026-12-06.md)
- 📅 [2026-12-05](archive/2026-12-05.md)
- 📅 [2026-12-03](archive/2026-12-03.md)
- 📅 [2026-12-01](archive/2026-12-01.md)
- 📅 [2026-11-29](archive/2026-11-29.md)

*... and [95 older editions in the archive folder](archive/)*

---

## ✨ Why Daily Tech Digest?

| | **daily-tech-digest** | Typical Newsletters & Aggregators |
|:---|:---|:---|
| **Format** | 100% GitHub-native Markdown | Inbox clutter, web apps, or paywalls |
| **Dependencies** | Pure Python stdlib (zero packages) | Heavy scrapers, DBs, or paid APIs |
| **History** | Version-controlled `archive/` in Git | Ephemeral feeds that disappear |
| **Customization** | Single ~270-line script (`scraper.py`) | Locked-in SaaS algorithms |

---

## 🧭 Quick Start (First-Time Visitors)

### Option A: Just Reading?
- Browse **Latest News** above for today's top 10 stories, or explore historical snapshots in [`archive/`](archive/).
- **Star** or **Watch** the repository to follow daily updates directly from your GitHub feed.

### Option B: Host Your Own Digest (2 Minutes)
1. **Fork** this repository to your GitHub account.
2. Open the **Actions** tab in your fork and enable workflows (so `daily-digest.yml` runs on schedule).
3. *(Optional)* Customize `TOP_STORIES_COUNT` or `ARCHIVE_DIR` in `scraper.py`.

### Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/RMNO21/daily-tech-digest.git
cd daily-tech-digest

# 2. Run the scraper (Zero dependencies, pure Python 3.x)
python scraper.py --force
```

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[GitHub Actions Cron<br/>daily-digest.yml] --> B[scraper.py<br/>Hacker News API]
    B --> C[Markdown Generator<br/>archive/ &amp; README.md]
    C --> D[Auto-Commit &amp; Sync]
```

1. **Workflow Trigger:** Automated GitHub Actions workflow executes on schedule and supports manual triggers.
2. **Data Aggregation:** `scraper.py` queries the official Hacker News API to retrieve top tech and AI stories.
3. **Archive Storage:** Archives historical snapshots in the `archive/` directory.
4. **Dashboard Generation:** Dynamically updates `README.md` with the latest stories and archive index.

---

## 🤝 Contributing & Feedback

Contributions, ideas, and feedback are always welcome!

- **Found a bug?** [Open a Bug Report](https://github.com/RMNO21/daily-tech-digest/issues/new?template=bug_report.yml)
- **Have an idea?** [Request a Feature or New Source](https://github.com/RMNO21/daily-tech-digest/issues/new?template=feature_request.yml)
- **Want to contribute code?** Check out [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
- **Good first ideas:** Add topic/AI keyword filtering, support additional feeds (e.g., Lobste.rs, arXiv), or export an RSS/JSON feed alongside Markdown.

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/RMNO21">RMNO21</a> • Powered by GitHub Actions & Hacker News API</sub>
</div>
