# AAII Partner Intelligence – static site

Two pages, plain HTML/CSS/JavaScript. No build step, no dependencies.

| Path | Page |
|---|---|
| `/` | AAII Partner Intelligence: Today, Find partners, Organizations (all 300 with mission and vision), Pipeline, How it works |
| `/desk` | AAII Partnerships Desk: quick demo of the score and playbook for the five sample organizations |

## Files
```
aaii-partner-intelligence/
├── index.html      # main app (reads data.json)
├── data.json       # 300 organizations + scores and playbooks of the 5-organization sample
├── desk/
│   └── index.html  # Partnerships Desk (data embedded in the page)
├── vercel.json     # clean URLs, cache for data.json
└── README.md
```

## Update the data
Replace `data.json` with a new export (same structure) and redeploy. The Desk has its data inside `desk/index.html` (the `const D=` line).

## Run locally
```
cd aaii-partner-intelligence
python3 -m http.server 8000
# open http://localhost:8000  (opening index.html directly will not load data.json)
```

## Notes
- The Pipeline is saved in each viewer's browser (localStorage); it is not shared between people.
- Fonts load from Google Fonts; everything else is in the files.
