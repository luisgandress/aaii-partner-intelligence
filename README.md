# AAII Partner Intelligence – static site

Two connected pages, plain HTML/CSS/JavaScript. No build step, no dependencies.

| Path | Page |
|---|---|
| `/` | AAII Partner Intelligence: ranking by intent, partner briefings, organizations, pipeline and how the model works |
| `/explorer` | AAII Partner Explorer: regional atlas of 300 organizations, map, industries and data quality |

Each page links to the other in its top bar.

## Files
```
aaii-partner-intelligence/
├── index.html          # Partner Intelligence (reads data.json)
├── data.json           # 300 organizations, 2,392 scores, 40 playbooks
├── explorer/
│   └── index.html      # Partner Explorer (data embedded in the page)
├── vercel.json         # clean URLs, cache for data.json
└── README.md
```

## Update the data
Replace `data.json` with a new export (same structure) and push; Vercel redeploys automatically.

## Run locally
```
python3 -m http.server 8000
# open http://localhost:8000 and http://localhost:8000/explorer
```
