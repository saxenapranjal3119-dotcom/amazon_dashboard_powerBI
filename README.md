# Amazon Sales Dashboard (Power BI, Dark Theme)

A Power BI dashboard project for Amazon-style sales analytics with a modern dark aesthetic.

## Project Overview

This repository contains:

- A Power BI dark theme JSON
- Starter data model and DAX guidance
- Sample dataset for quick prototyping
- Deployment steps for GitHub and optional GitHub Pages embedding

## Suggested Dashboard Pages

1. Executive Overview
2. Sales Trends
3. Product Performance
4. Geography Analysis
5. Category / Customer Insights

## Folder Structure

```text
amazon-powerbi-dashboard/
  README.md
  report/
    (Place your .pbix file here)
  data/
    sample_amazon_sales.csv
  assets/
    (Screenshots and previews)
  theme/
    dark-theme.json
  docs/
    dax-measures.md
    data-dictionary.md
```

## Dark Theme Usage (Power BI Desktop)

1. Open Power BI Desktop.
2. Go to `View` -> `Themes` -> `Browse for themes`.
3. Select `theme/dark-theme.json`.
4. Apply and customize visuals as needed.

## Starter Measures

See `docs/dax-measures.md` for ready-to-use DAX formulas.

## GitHub Deployment Steps

### 1) Initialize and commit

```bash
git init
git add .
git commit -m "Initialize Amazon Power BI dashboard scaffold"
```

### 2) Create remote repository and push

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/amazon-powerbi-dashboard.git
git push -u origin main
```

## Publish the Dashboard

Power BI reports are published via Power BI Service, not rendered directly by GitHub.

Typical flow:

1. Build report in Power BI Desktop (`report/Amazon_Dashboard.pbix`).
2. Publish to Power BI Service.
3. Copy the share/embed link.
4. Add the link to this README and optionally GitHub Pages.

## Optional: Add Embed Section

After publishing, add:

```md
## Live Dashboard

[Open Dashboard](https://app.powerbi.com/...)
```

## Notes

- Avoid exposing sensitive sales data in public repos.
- Use sample/anonymized data for public sharing.
