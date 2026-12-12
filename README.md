# Kobe Bryant Shot Analysis

An interactive Power BI report breaking down **24,429 shots** from Kobe Bryant's 20-season career (1996–2016) by distance, court angle, zone, venue and season type.

## Key findings

| Question | Finding |
|---|---|
| Overall | **44.5%** career conversion rate across 24,429 shots with a known outcome |
| Distance | **57.4%** inside 8 ft, falling to 43.5% (8–16 ft), 40.1% (16–24 ft) and **33.2%** beyond 24 ft |
| Court angle | **52.4%** from the centre, against roughly 38–40% from either side |
| Shot selection | Mid-range was his most-used zone, at about 9,500 attempts |
| Home vs away | **45.4%** at home, 43.6% away |
| Pressure | 44.6% in the playoffs against 44.4% in the regular season: his efficiency held up when it mattered |

## The report

The dashboard has a season-type filter (regular season, playoffs, unclassified), and each view is exported to PDF:

| File | What it shows |
|---|---|
| [`kobe_career_data.pdf`](kobe_career_data.pdf) | Full career |
| [`kobe_career_data_regular-season.pdf`](kobe_career_data_regular-season.pdf) | Regular season only |
| [`kobe_career_data_playoffs.pdf`](kobe_career_data_playoffs.pdf) | Playoffs only |
| [`kobe_career_data_unclassified-data.pdf`](kobe_career_data_unclassified-data.pdf) | Shots with no season type recorded |
| [`kobe_career_dataa.pbix`](kobe_career_dataa.pbix) | The Power BI file itself (open in Power BI Desktop) |

Visuals include yearly shot volume against accuracy, conversion by distance band, attempts by court zone, accuracy by shot angle and a home/away split.

## Data

[`yds_data.csv`](yds_data.csv) has 30,697 shot records with location (x/y), distance, zone, angle, time remaining, season, venue and outcome. 6,268 records have no outcome recorded, so the analysis is based on the 24,429 shots where the result is known.

## Tools

Power BI (Power Query, DAX), SQL, Snowflake, Microsoft Excel

## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
