# AI Keyword Research Agent (n8n)

An n8n workflow I built to crawl pages from a target website, filter and clean up links, generate/group keywords using AI nodes with structured outputs, and send the results to Google Sheets.

> **Heads up:** I destroyed the droplet I was hosting this on, so I don't have the live instance or exported JSON backup anymore—this is just documented from a saved screenshot of the workflow canvas.

## Screenshot
![Workflow Canvas](n8nworkflow.png)

## What It Does
- **Start & URL Input:** Kicks off manually and sets the website URL to start from.
- **Crawling & Link Cleanup:** Pulls pages with HTTP Request and HTML nodes, filters/deduplicates homepage, category, and product links using Code nodes, and merges the data.
- **Keyword Generation & Grouping:** Runs keyword generation, keyword grouping, and an AI agent step with Ollama chat models and structured output parsers so the output stays organized.
- **Logging:** Appends rows into a Google Sheet.

## Files Here
- `n8nworkflow.png` — Screenshot of the n8n workflow
- `README.md` — Quick notes on how the flow works
