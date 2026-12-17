# KingshotBot-data

Private snapshot and growth-history data for [KingshotBotbyYashh](https://github.com/CodeSlavve/KingshotBotbyYashh).

## Snapshot layout

- `snapshots/daily/YYYY-MM-DD.csv`
- `snapshots/weekly/YYYY-Www.csv`
- `snapshots/monthly/YYYY-MM.csv`

CSV rows contain capture time, kingdom/alliance identity, member count, and the
Governor-ID keyed roster fields used by growth reports.

This repository is runtime data storage, not application source. Do not place
Discord, MightPulse, or GitHub credentials in tracked files.

## Initial mid-period seed convention

The initial MVF data captured on 2026-12-17 was intentionally relabeled to
the preceding available period keys for bootstrapping:

- 2026-12-16 for daily;
- 2026-W50 for weekly;
- 2026-11 for monthly.

This preserves a usable baseline while starting in the middle of a day/week/month.
The source capture timestamp remains unchanged inside the CSV.
