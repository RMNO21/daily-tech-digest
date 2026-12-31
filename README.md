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
| **1** | [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) | ⭐ 637 | 💬 260 | [HN Thread](https://news.ycombinator.com/item?id=51133672) |
| **2** | [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) | ⭐ 1128 | 💬 401 | [HN Thread](https://news.ycombinator.com/item?id=51130170) |
| **3** | [Nimony 6.0.0 – The final evolution of Nim](https://nimony.org/version_6_0_0.html) | ⭐ 37 | 💬 1 | [HN Thread](https://news.ycombinator.com/item?id=51135159) |
| **4** | [Most frontier labs are tracking you, and you cannot stop them](https://awfulaitools.com/blog) | ⭐ 13 | 💬 1 | [HN Thread](https://news.ycombinator.com/item?id=51135759) |
| **5** | [Niri 26.12 Released](https://lwn.net/Articles/1117144/) | ⭐ 92 | 💬 41 | [HN Thread](https://news.ycombinator.com/item?id=51133629) |
| **6** | [Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record](https://petapixel.com/2026/12/28/researcher-used-an-iphone-camera-and-ai-to-reconstruct-sound-from-a-vinyl-record/) | ⭐ 54 | 💬 22 | [HN Thread](https://news.ycombinator.com/item?id=51103500) |
| **7** | [Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) | ⭐ 175 | 💬 31 | [HN Thread](https://news.ycombinator.com/item?id=51131787) |
| **8** | [9,502 programming languages in one self-reproducing loop](https://ghuntley.com/quine/) | ⭐ 103 | 💬 67 | [HN Thread](https://news.ycombinator.com/item?id=51132740) |
| **9** | [Tell HN: Happy New Year](https://news.ycombinator.com/item?id=51130763) | ⭐ 473 | 💬 168 | [HN Thread](https://news.ycombinator.com/item?id=51130763) |
| **10** | ["Good Enough" Local Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) | ⭐ 120 | 💬 80 | [HN Thread](https://news.ycombinator.com/item?id=51132881) |

---

## 🗄️ News Archive

- 📅 [2026-12-31](archive/2026-12-31.md)
- 📅 [2026-12-30](archive/2026-12-30.md)
- 📅 [2026-12-29](archive/2026-12-29.md)
- 📅 [2026-12-28](archive/2026-12-28.md)
- 📅 [2026-12-27](archive/2026-12-27.md)
- 📅 [2026-12-25](archive/2026-12-25.md)
- 📅 [2026-12-24](archive/2026-12-24.md)
- 📅 [2026-12-23](archive/2026-12-23.md)
- 📅 [2026-12-21](archive/2026-12-21.md)
- 📅 [2026-12-19](archive/2026-12-19.md)
- 📅 [2026-12-17](archive/2026-12-17.md)
- 📅 [2026-12-16](archive/2026-12-16.md)
- 📅 [2026-12-14](archive/2026-12-14.md)
- 📅 [2026-12-13](archive/2026-12-13.md)

*... and [105 older editions in the archive folder](archive/)*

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
