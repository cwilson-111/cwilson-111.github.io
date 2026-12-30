# Cole Wilson, AI projects

Four AI systems I've built and tested. Their models run on a single PC (RTX 5070, 12 GB),
so no company data has to go to an AI service.

**See the site: [cwilson-111.github.io](https://cwilson-111.github.io)** · [LinkedIn](https://www.linkedin.com/in/cole-wilson-1a3874251)

| Project | What it does | Main result |
|---|---|---|
| [Atlas AI](#atlas-ai) | Answers questions from a company's documents, with the source | 38 of 40 answers right, in about 2 seconds |
| [Sales call analysis](#sales-call-analysis) | Turns a recorded call into a summary, objections, next steps and a score | AUC up from 0.72 to 0.83 |
| [Sentinel AI](#sentinel-ai) | Spots accounts that behave strangely in Windows logs, and says why | 66% of attacks of new kinds found, against 3% for fixed rules |
| [VisionIQ](#visioniq) | Learns from photos of good products, then marks what looks wrong | 83% of defects caught at 6% false alarms |

## Atlas AI

[![Atlas answers a question and shows the handbook page it used](img/atlas.webp)](https://cwilson-111.github.io/#atlas)

Ask a question, get a short answer, and open the exact passage it came from. People only
get answers from documents they're allowed to read: that rule is part of the search
itself, so the language model never sees anything else.

- **Search:** the right passage came first for 75% of 40 held-out questions, against 43% for search by meaning only
- **Answers:** 38 of 40 right, and all 16 questions the documents don't cover were declined
- **Checks itself:** flagged all 60 sentences altered to be wrong, and 3 of 109 good ones
- **Known limit:** when search finds a similar but wrong page, the answer can be confident and wrong
- **Built with:** Python, PyTorch, BGE-M3, Qdrant, llama.cpp, Qwen3.5 9B, FastAPI

[Screenshots and results](https://cwilson-111.github.io/#atlas). The code is private for now.

## Sales call analysis

[![A made-up call with its score, summary and mood](img/sales.webp)](https://cwilson-111.github.io/#sales)

Know what happened on a sales call without listening to it again: who said what, what held
the customer back and what to do next.

- **Ranking:** won calls rank above lost ones with an AUC of 0.83, up from 0.72 (100 made-up calls, starting from audio)
- **Steady score:** the same call once scored 70, then 85. Now it moves by 1 point at most
- **Trends:** which objections come up most, by week and by rep, with the customer's own words
- **Known limit:** the score hasn't been checked against real deals, and the HubSpot part hasn't run with a live account
- **Built with:** Python, faster-whisper, sherpa-onnx, Ollama, Qwen2.5 14B, SQLite, GitHub Actions

[Read the code](https://github.com/cwilson-111/AI-Sales-Analysis) · [Screenshots and results](https://cwilson-111.github.io/#sales)

## Sentinel AI

[![The most unusual accounts in a made-up company, with the reasons](img/sentinel.webp)](https://cwilson-111.github.io/#sentinel)

A break-in often looks like an ordinary login. Sentinel learns what's normal for each
account and points out what isn't. It only watches and reports; it never blocks anything.

- **New attacks:** found 66% of attacks of kinds no detector had seen before, against 3% for fixed rules, at about 3 false alarms per company a week
- **Test:** 100 simulated companies and 3.7 million events, with the detector frozen before the new attacks were written
- **Known limit:** these are simulated companies, not real-world accuracy, and one account shared by two people is nearly always missed
- **Built with:** Python, scikit-learn, NumPy, Isolation Forest, PCA, gradient boosting

[Screenshots and results](https://cwilson-111.github.io/#sentinel). The code is private for now.

## VisionIQ

[![Three circuit boards with damaged pins marked in red](img/vision.webp)](https://cwilson-111.github.io/#vision)

Show it about 100 photos of good products. It marks what looks different on the next one,
so nobody has to collect and label defects first.

- **Defects:** caught 83% on six products kept for testing, at 6% false alarms. Comparing whole photos caught 43%
- **Few photos needed:** 91% caught with 100 good photos and 92% with all of them, on the products used to choose the settings
- **Known limit:** public photos from a fixed setup, not a real production line
- **Built with:** Python, PyTorch, DINOv2

[Screenshots and results](https://cwilson-111.github.io/#vision). The code is private for now.
Product photos: [VisA](https://github.com/amazon-science/spot-diff), Zou et al., ECCV 2022,
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The red marks are added, and some photos are cropped.

## About this repo

The site is plain HTML and CSS: no scripts, no trackers, nothing loaded from other sites.
I built these four projects together with Claude Code, an AI coding assistant. Every
company, call and log shown is made up. Results are from December 2026.
