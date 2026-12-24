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
| **1** | [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) | ⭐ 803 | 💬 292 | [HN Thread](https://news.ycombinator.com/item?id=51027595) |
| **2** | [Getting Started with Open Models](https://gist.github.com/abalashov/8d0dcc9f036381b235c0e229541b78c0) | ⭐ 513 | 💬 62 | [HN Thread](https://news.ycombinator.com/item?id=50991550) |
| **3** | [Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) | ⭐ 184 | 💬 32 | [HN Thread](https://news.ycombinator.com/item?id=51041924) |
| **4** | [A full 0-click AirDrop chain from a TLS bug](https://calif.io/research/airdrop) | ⭐ 56 | 💬 5 | [HN Thread](https://news.ycombinator.com/item?id=51043148) |
| **5** | [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) | ⭐ 377 | 💬 182 | [HN Thread](https://news.ycombinator.com/item?id=51039008) |
| **6** | [Roc is sans-io](https://arjunbajaj.com/roc-is-sans-io/) | ⭐ 66 | 💬 14 | [HN Thread](https://news.ycombinator.com/item?id=51042528) |
| **7** | [The CIA Station in Mexico: The Last JFK Assassination Records Secrets](https://nsarchive.gwu.edu/briefing-book/intelligence-mexico/2026-10-01/cia-station-mexico-last-jfk-assassination-records) | ⭐ 165 | 💬 66 | [HN Thread](https://news.ycombinator.com/item?id=51040075) |
| **8** | [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) | ⭐ 612 | 💬 974 | [HN Thread](https://news.ycombinator.com/item?id=51036098) |
| **9** | [The hard problem of consciousness doesn't correlate with anything](https://www.astralcodexten.com/p/the-hard-problem-of-consciousness) | ⭐ 134 | 💬 218 | [HN Thread](https://news.ycombinator.com/item?id=51030842) |
| **10** | [Show HN: Say Sans – see how English sounds](https://adam.am/saysans/) | ⭐ 139 | 💬 80 | [HN Thread](https://news.ycombinator.com/item?id=51028540) |

---

## 🗄️ News Archive

- 📅 [2026-12-24](archive/2026-12-24.md)
- 📅 [2026-12-23](archive/2026-12-23.md)
- 📅 [2026-12-21](archive/2026-12-21.md)
- 📅 [2026-12-19](archive/2026-12-19.md)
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

*... and [99 older editions in the archive folder](archive/)*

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
