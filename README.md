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
| **1** | [Memory safe C and C++, checked at compile time](https://safe-c-project.github.io/) | ⭐ 101 | 💬 38 | [HN Thread](https://news.ycombinator.com/item?id=50873078) |
| **2** | [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) | ⭐ 499 | 💬 227 | [HN Thread](https://news.ycombinator.com/item?id=50870018) |
| **3** | [The extended Riemann hypothesis](https://math.mit.edu/~drew/erh/) | ⭐ 347 | 💬 181 | [HN Thread](https://news.ycombinator.com/item?id=50870672) |
| **4** | [Extracting Smart Home Device Firmware with Electromagnetic Fault Injection](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) | ⭐ 74 | 💬 3 | [HN Thread](https://news.ycombinator.com/item?id=50872883) |
| **5** | [The abc conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) | ⭐ 549 | 💬 515 | [HN Thread](https://news.ycombinator.com/item?id=50867875) |
| **6** | [Oxford Handbooks – OUP](https://global.oup.com/academic/content/series/o/oxford-handbooks-ohbk) | ⭐ 16 | 💬 4 | [HN Thread](https://news.ycombinator.com/item?id=50873458) |
| **7** | [Ask HN: What are you optimistic about?](https://news.ycombinator.com/item?id=50872798) | ⭐ 34 | 💬 51 | [HN Thread](https://news.ycombinator.com/item?id=50872798) |
| **8** | [Installing PWA just became way easier](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) | ⭐ 175 | 💬 62 | [HN Thread](https://news.ycombinator.com/item?id=50871407) |
| **9** | [S-Transistors Reports 99.86% Pilot-Line Wafer Yield for Graphene Transistors](https://quantumcomputingreport.com/s-transistors-reports-99-86-pilot-line-wafer-yield-for-graphene-based-superconducting-transistors/) | ⭐ 74 | 💬 12 | [HN Thread](https://news.ycombinator.com/item?id=50871717) |
| **10** | [Cat Petting Simulator](https://pet-the-cat.pages.dev/) | ⭐ 271 | 💬 88 | [HN Thread](https://news.ycombinator.com/item?id=50869171) |

---

## 🗄️ News Archive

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
- 📅 [2026-11-28](archive/2026-11-28.md)
- 📅 [2026-11-27](archive/2026-11-27.md)
- 📅 [2026-11-26](archive/2026-11-26.md)

*... and [92 older editions in the archive folder](archive/)*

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
