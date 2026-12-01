# Utility Energy KPI Dashboard

A responsive, static dashboard for the public CSV at `Utility Energy KPI_Jatuporn.csv`.

## Dashboard features

- KPI cards for total energy, electricity, water, energy intensity, and production.
- Daily, weekly, and monthly aggregation, with all-data, 90-day, 30-day, and year-to-date filters.
- Trend, energy-source mix, production/intensity, and water-efficiency charts.
- Latest daily readings table.
- Automatically loads the CSV from this repository's `main` branch.

The CSV has no department field, so the dashboard compares energy sources instead of departments. Measurements that are blank or shown as dashes are omitted from totals; dates with no readings are excluded.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then click **Save**.
4. After GitHub finishes publishing, open the Pages URL shown in that settings panel (typically `https://jw7925-ctrl.github.io/Dashboard/`).

The page uses Chart.js, Papa Parse, and Google Fonts from their public CDNs, so visitors need an internet connection for the charts and typography.
