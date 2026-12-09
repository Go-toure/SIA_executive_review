# SIA executive review

Standalone R script that produces the regional SIA performance review of WHO AFRO from the data of the AFRO SIA Dashboard
(administrative coverage, LQAS, independent monitoring and the scope):

- a score for every campaign round and the latest score of each country, its trend and its support group;
- the **Chart_by_round** view: one row per country and round (latest assessable campaign), the four standards (districts that conducted LQAS against the scope, IM districts at 95% or more, LQAS accepted, timely reporting) and the children vaccinated from the admin data;
- the **Summary_by_country** sheet (the "Summary of SIAs in AFRO Region" layout): one row per country, every campaign round of the period in date order (the 5 most recent when there are more) as Round 1 to 5, side by side for target population (coloured NID / sNID, hover a cell for "x of y provinces"), children vaccinated, IM districts at 95% or more and LQAS accepted;
- the **Campaign_geography** sheet: how NID / sNID is decided, per campaign round. A round is a **NID** (nation-wide) when every province of the country took part and an **sNID** (sub-national) when only some did. The provinces in the admin data are compared with the provinces shapefile (`africa_provinces_simplified.rds`); because the admin `Province` column is sometimes a health region or a district, the campaign's districts are also looked up in `africa_districts_simplified.rds`. The sheet lists provinces in the country, provinces that took part, the ones not covered, the share of districts found on the map, and the type named in the campaign code for comparison only. "not verified" = names could not be matched well enough to decide. The threshold is `CFG$nid_min_share` (1 = all provinces).
- the **Virus_by_country** sheet, chart 12 and one slide (shown beside the scores, not scored): for the outbreak countries (a circulating vaccine-derived or wild virus detected in the 12 months before the latest onset of `AFRO_polio_viruses.csv`, found in `AFRO-Dash/input`), the detections, how many were followed by a round of the right vaccine in the district (2 or more rounds, 1 round), how many not yet, and how many whose district is not in the admin data. Covered does not say that the child was reached. Without the virus file the view is left out and the rest runs as before.
- chart 13 and one slide per outbreak country: the provincial timeline of detections (dots) and round starts by province and vaccine (lines), one panel per year from 2023, the layout of the chat agent's chart. A round is drawn only when its admin province name matches the virus province name.
- the **Pending_admin_data** and **Pending_admin_districts** sheets: what is still waiting for admin data. The scope (`Scope.rds`) is compared with the admin file for every round that started in the period. Shown: rounds that started in the last `CFG$pending_days` days (60) and older rounds with nothing received although an LQAS or IM exists. Older rounds with a few districts missing are only counted in a footnote (their share of complete districts is in `Data_completeness`). A round whose records were reported under another campaign code (same country, dates within 3 weeks, districts matching the scope) counts as received. A round whose district names do not match the scope is flagged "cannot tell". `Pending_admin_districts` lists the missing districts of partly received rounds only; a round with nothing received is pending as a whole. Rounds that are **on hold** in the scope (`round_on_hold` / `campaign_on_hold` in `scope_.csv` of the scope repository, folder set in `CFG$scope_status_dirs`) and have no admin data at all were not implemented: they are left out and listed in a footnote. The **Pending_admin_slide** sheet is the summary table (country, response, round number, start date, days since start), also added as the last slide of the deck.
- the **Data_completeness** sheet: for every campaign round, what was found for the target, the vaccinated children, the IM and the LQAS, and how each was linked (campaign code + round, or country + date only). The last columns list IM / LQAS data of the same country dated around the round that were not linked to it, and the "To check" column flags the rounds to verify. The run also prints a one-line count. IM records that do not carry the campaign code or round number (for example Nigeria's generic "SNID" rounds) are linked to the closest campaign by date and flagged "verify". The total vaccinated is rebuilt from the age-group counts when `TotalNbrVaccPolio` is empty.
- what drives the score, data quality as an operational risk, and a decision table;
- outputs: an Excel workbook, the charts (PNG), a PowerPoint deck and an HTML / Markdown narrative.

No data is stored in this repository: inputs are read from `AFRO-Dash/input` (newest file wins), outputs go to the output folder only.

## Run

From the agent (recommended, one command, output in `SIA_feedbacks/refresh_<date>`):

```
cd SIA_data_operations_and_analytics
python tools/job_runner.py                      # keep it open
python tools/submit_job.py run sia_review --wait 900
```

or directly:

```
Rscript sia_executive_review.R --out "C:/Users/TOURE/Documents/SIA_feedbacks/refresh_20261128" --from 2026-04-01 --to 2026-11-28
```

Options: `--from`, `--to`, `--out`, `--admin`, `--lqas`, `--zoom "Togo,Mali"`, `--title`. Without `--from/--to` the last 6 months of the data are used.

Packages: dplyr, tidyr, stringr, lubridate, ggplot2, scales, purrr, tibble, forcats, readxl, openxlsx, officer, flextable, ragg.

The standards (thresholds) are working defaults in the `CFG` block at the top of the script, to be confirmed by the technical team.
Report dates that fall before the campaign ("date error") are corrected when the cause is a wrong year and the campaign calendar (`lookup.xlsx`) confirms the campaign date.

## Single views (8 Dec 2026): pending only, one chart, Data_as_of

- `--only pending` (job `sia_pending`, about 30 s): reads the current inputs and writes only `SIA_pending_admin.xlsx` (`Data_as_of`, `Data_completeness`, `Pending_admin_data`, `Pending_admin_districts`, `Pending_admin_slide`, `Pending_name_matches`, `Not_conducted_rounds`) and chart 11 (the "Admin data pending" table). Same functions as the full review, so the same figures. Default period: 1 January of this year up to today (not up to the last admin date, so a round that started after it shows as pending).
- `--only charts [--chart 11,06]` (job `sia_chart`): the charts 01 to 13 only (04 = the three heat maps, 12 = virus detections, 13 = one provincial timeline per outbreak country), no workbook, narrative or deck. Without `--chart` all charts.
- Chart 11: each orange bar is the share of the round's districts still without an admin record (pending / districts in scope); a full bar = nothing received yet; the grey track is the whole round.
- The sheet `Data_as_of` (in the full workbook and in the pending workbook) lists the run date, the period, the files used and the end date of the admin records and of the LQAS results. The chat reads it to say how old the figures are.
- The chat reads any sheet with the tool `review_sheet` and any chart with `review_chart`; the standards and their confirmation status are in `catalog/review_standards.json` of the agent repository (`python tools/review_tools.py --check` compares them with `CFG`).

## Data-only mode and the AFRO-Dash tab (9 Dec 2026)

- `run_sia_review(only = "data")` computes everything (scores, geography, pending admin data, completeness, virus view) and returns the results list with `vir` and `adm` for the timelines; it writes no file and draws no chart.
- The AFRO-Dash app has a copy of this script (`AFRO-Dash/sia_review_engine.R`) and an Executive Review page that runs this mode on a button. After editing this script run `python tools/sync_to_dash.py` in the agent repository and commit the copy.
- `country_summary_table()` and `geography_table()` are shared by the workbook and the app.
- When `scope_.csv` is not found, the status of rounds on hold is read from `Scope.rds`.
