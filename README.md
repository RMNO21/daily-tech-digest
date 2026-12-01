# 📰 Daily Tech & AI Digest

[![Daily Tech Digest](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml/badge.svg)](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.x](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)

An automated **Tech & AI News Digest** that aggregates top trending discussions and articles from the developer community and maintains an organized history archive.

---

```mermaid
flowchart LR
    A[GitHub Actions Cron<br/>daily-digest.yml] --> B[scraper.py<br/>Hacker News API]
    B --> C[Markdown Generator<br/>archive/ &amp; README.md]
    C --> D[Auto-Commit &amp; Sync]
```

## 🚀 Latest News

| # | Story | Points | Comments | Discussion |
|:---:|:---|:---:|:---:|:---:|
| **1** | [Advent of Code 2026](https://adventofcode.com/) | ⭐ 199 | 💬 440 | [HN Thread](https://news.ycombinator.com/item?id=50698717) |
| **2** | [Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo) | ⭐ 416 | 💬 194 | [HN Thread](https://news.ycombinator.com/item?id=50718402) |
| **3** | [Michael Caine has died](https://deadline.com/2026/12/michael-caine-dead-2-1237237066/) | ⭐ 263 | 💬 118 | [HN Thread](https://news.ycombinator.com/item?id=50717648) |
| **4** | [ATProto's private data protocol is now in beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live) | ⭐ 96 | 💬 34 | [HN Thread](https://news.ycombinator.com/item?id=50719485) |
| **5** | [Ty 1.0: Fast Python type checker and language server](https://astral.sh/blog/ty-1.0) | ⭐ 280 | 💬 64 | [HN Thread](https://news.ycombinator.com/item?id=50717444) |
| **6** | [Cryptopocalypse](https://www.argmin.net/p/cryptopocalypse) | ⭐ 357 | 💬 199 | [HN Thread](https://news.ycombinator.com/item?id=50716305) |
| **7** | [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) | ⭐ 265 | 💬 113 | [HN Thread](https://news.ycombinator.com/item?id=50717029) |
| **8** | [CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) | ⭐ 122 | 💬 25 | [HN Thread](https://news.ycombinator.com/item?id=50717614) |
| **9** | [TCP/IP over the air with LinHT](https://m17project.org/2026/11/27/tcp-ip-over-the-air-with-linht/) | ⭐ 60 | 💬 9 | [HN Thread](https://news.ycombinator.com/item?id=50687515) |
| **10** | [Micromorts – visualizing your chances of dying doing everyday activities](https://hugo0.com/micromorts) | ⭐ 250 | 💬 136 | [HN Thread](https://news.ycombinator.com/item?id=50715275) |

---

## 🗄️ News Archive

- 📅 [2026-12-01](archive/2026-12-01.md)
- 📅 [2026-11-29](archive/2026-11-29.md)
- 📅 [2026-11-28](archive/2026-11-28.md)
- 📅 [2026-11-27](archive/2026-11-27.md)
- 📅 [2026-11-26](archive/2026-11-26.md)
- 📅 [2026-11-23](archive/2026-11-23.md)
- 📅 [2026-11-22](archive/2026-11-22.md)
- 📅 [2026-11-21](archive/2026-11-21.md)
- 📅 [2026-11-19](archive/2026-11-19.md)
- 📅 [2026-11-18](archive/2026-11-18.md)
- 📅 [2026-11-17](archive/2026-11-17.md)
- 📅 [2026-11-16](archive/2026-11-16.md)
- 📅 [2026-11-15](archive/2026-11-15.md)
- 📅 [2026-11-14](archive/2026-11-14.md)

*... and [83 older editions in the archive folder](archive/)*

---

## ⚙️ How It Works

```
┌───────────────────────────────┐
│ GitHub Actions Automation     │
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│ scraper.py (Hacker News API)  │ Fetches Top Tech & AI Stories
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│ Markdown Generator            │ Updates archive/ & README.md
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│ Repository Sync               │ Preserves news records
└───────────────────────────────┘
```

1. **Workflow Trigger:** Automated GitHub Actions workflow executes on schedule and supports manual triggers.
2. **Data Aggregation:** `scraper.py` queries the official Hacker News API to retrieve top tech and AI stories.
3. **Archive Storage:** Archives historical snapshots in the `archive/` directory.
4. **Dashboard Generation:** Dynamically updates `README.md` with the latest stories and archive index.

---

## 🛠️ Local Development & Testing

```bash
# 1. Clone repository
git clone https://github.com/RMNO21/daily-tech-digest.git
cd daily-tech-digest

# 2. Run scraper (Zero dependencies, pure Python standard library)
python scraper.py --force
```

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/RMNO21">RMNO21</a> • Powered by GitHub Actions & Hacker News API</sub>
</div>
