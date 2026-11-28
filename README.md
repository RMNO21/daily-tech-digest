# 📰 Daily Tech & AI Digest

[![Daily Tech Digest](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml/badge.svg)](https://github.com/RMNO21/daily-tech-digest/actions/workflows/daily-digest.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.x](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)

An automated **Tech & AI News Digest** that aggregates top trending discussions and articles from the developer community and maintains an organized history archive.

---

## 🚀 Latest News

| # | Story | Points | Comments | Discussion |
|:---:|:---|:---:|:---:|:---:|
| **1** | [Donald Knuth suspends error bounties due to an influx of AI-generated reports](https://cs.stanford.edu/~knuth/moratorium.html) | ⭐ 351 | 💬 78 | [HN Thread](https://news.ycombinator.com/item?id=50680168) |
| **2** | [Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) | ⭐ 73 | 💬 35 | [HN Thread](https://news.ycombinator.com/item?id=50681509) |
| **3** | [Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) | ⭐ 804 | 💬 349 | [HN Thread](https://news.ycombinator.com/item?id=50676723) |
| **4** | [Computer Disease](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/) | ⭐ 143 | 💬 49 | [HN Thread](https://news.ycombinator.com/item?id=50679708) |
| **5** | [Claude Code sabotage: preliminary benchmarking](https://xinyadu.github.io/blog/claude-code-sabotage.html) | ⭐ 818 | 💬 277 | [HN Thread](https://news.ycombinator.com/item?id=50676390) |
| **6** | [5.0 Earthquake West of LA](https://earthquake.usgs.gov/earthquakes/eventpage/ci41581136/executive) | ⭐ 81 | 💬 33 | [HN Thread](https://news.ycombinator.com/item?id=50680175) |
| **7** | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | ⭐ 19 | 💬 2 | [HN Thread](https://news.ycombinator.com/item?id=50681616) |
| **8** | [Rez Dreamcast, Its Prototypes: When Psychedelic Gaming Came to Consoles](https://www.sega-dreamcast-info.com/en/rez-dreamcast-development-history-prototypes-minidv-archive) | ⭐ 27 | 💬 7 | [HN Thread](https://news.ycombinator.com/item?id=50637487) |
| **9** | [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) | ⭐ 217 | 💬 61 | [HN Thread](https://news.ycombinator.com/item?id=50676752) |
| **10** | [Silently degrading the model's capabilities IS sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) | ⭐ 385 | 💬 138 | [HN Thread](https://news.ycombinator.com/item?id=50678901) |

---

## 🗄️ News Archive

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
- 📅 [2026-11-11](archive/2026-11-11.md)
- 📅 [2026-11-10](archive/2026-11-10.md)

*... and [81 older editions in the archive folder](archive/)*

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
