# Cole Wilson, AI projects

Three AI systems I've built and tested. Their models run on a single PC (RTX 5070, 12 GB),
so no company data has to go to an AI service.

**See the site: [cwilson-111.github.io](https://cwilson-111.github.io)** · [LinkedIn](https://www.linkedin.com/in/cole-wilson-1a3874251)

| Project | What it does | Main result |
|---|---|---|
| [Atlas AI](#atlas-ai) | Answers questions from a company's documents, with the source | 38 of 40 answers right, 1.4 s median |
| [Sales call analysis](#sales-call-analysis) | Turns a recorded call into a summary, objections, next steps and a score | AUC up from 0.72 to 0.83 |
| [Sentinel AI](#sentinel-ai) | Spots accounts that behave strangely in Windows logs, and says why | 43% of never-seen attack types found, against 10% for fixed rules |

## Atlas AI

[![Atlas answers a question and shows the handbook page it used](img/atlas.webp)](https://cwilson-111.github.io/#atlas)

Ask a question, get a short answer, and open the exact passage it came from. People only
get answers from documents they're allowed to read: that rule is part of the search
itself, so the language model never sees anything else.

- **Search:** the right passage came first for 75% of 40 held-out questions, against 43% for search by meaning only
- **Answers:** 38 of 40 right, and all 16 questions the documents don't cover were declined
- **Known limit:** when search finds a similar but wrong page, the answer can be confident and wrong
- **Built with:** Python, PyTorch, BGE-M3, Qdrant, llama.cpp, Qwen3.5 9B, FastAPI

[Screenshots and results](https://cwilson-111.github.io/#atlas). The code is private for now.

## Sales call analysis

[![A made-up call with its score, summary and mood](img/sales.webp)](https://cwilson-111.github.io/#sales)

Know what happened on a sales call without listening to it again: who said what, what held
the customer back and what to do next.

- **Ranking:** won calls rank above lost ones with an AUC of 0.83, up from 0.72 (100 made-up calls, starting from audio)
- **Steady score:** the same call once scored 70, then 85. Now it moves by 1 point at most
- **Known limit:** the score hasn't been checked against real deals, and the HubSpot part hasn't run with a live account
- **Built with:** Python, faster-whisper, sherpa-onnx, Ollama, Qwen2.5 14B, SQLite, GitHub Actions

[Read the code](https://github.com/cwilson-111/AI-Sales-Analysis) · [Screenshots and results](https://cwilson-111.github.io/#sales)

## Sentinel AI

[![The most unusual accounts in a made-up company, with the reasons](img/sentinel.webp)](https://cwilson-111.github.io/#sentinel)

A break-in often looks like an ordinary login. Sentinel learns what's normal for each
account and points out what isn't. It only watches and reports; it never blocks anything.

- **New attacks:** found 43% of attacks of kinds no detector had seen before, against 10% for fixed rules, at about 3 false alarms per company a week
- **Test:** 100 simulated companies and 3.6 million events, with the detector frozen before the new attacks were written
- **Known limit:** these are simulated companies, not real-world accuracy
- **Built with:** Python, scikit-learn, NumPy, Isolation Forest, PCA, gradient boosting

[Screenshots and results](https://cwilson-111.github.io/#sentinel). The code is private for now.

## About this repo

The site is plain HTML and CSS: no scripts, no trackers, nothing loaded from other sites.
I built these three projects together with Claude Code, an AI coding assistant. Every
company, call and log shown is made up. Results are from December 2026.
