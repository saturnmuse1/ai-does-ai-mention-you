# Does AI Mention You? （AI 有没有提到你）

A free AI-visibility check for small businesses in China.

When customers look for a local business, many ask an AI first — Doubao, DeepSeek, or Yuanbao. The businesses named in the answer get the calls. This tool tells an owner whether they are one of them.

## How it works

1. The owner submits company name, industry, and city on the landing page.
2. We generate the questions customers actually ask: **8 unnamed questions** (no company name) + **2 named questions**.
3. Each question is asked to all three AIs **by hand** — Chinese consumer AIs expose no public API for this, so results are human-verified and quoted verbatim: mentioned or not, position, exact wording, and which competitors were named instead.
4. Check completed within 24 hours; report delivered within two working days.

## Scoring, kept honest

- **Mention rate** = mentions across the 8 unnamed questions × 3 AIs = **24 cells** only.
- The 2 named questions are reported separately as **brand recognition** (x/6) and never mixed into the mention rate.
- Sample report: 3/24 = 12.5%, the "occasional mention" band; brand recognition 4/6.

## Files

- `index.html` — landing page with the free-check form (Chinese / English toggle).
- `report.html` — report page; `?id=sample` renders the static sample report with demo data, real report IDs load from the backend.

Live demo: https://ai-tidao-ni.surge.sh/
Sample report: https://ai-tidao-ni.surge.sh/report.html?id=sample

Note: the sample report uses clearly-labelled demo data. Real checks are human-run; nothing here scrapes or automates the three AI products.
