# College-Town Home Sales Report

A one-page report on home sales near 11 university campuses, in 18 cities and towns across 11 states. Every number on the page is computed in your browser from the dataset when the page opens.

**Live site:** https://nshuynh13.github.io/BDI475-project-campus-home-sales-site/

## What the site answers

Each question has its own section with a written answer and a chart.

| Question | Answer shown |
|---|---|
| Q1 | Which city has the highest median sale price? |
| Q2 | Which city's mean sale price is furthest above its median? |
| Q3 | Which cities change rank when sales outside the price rule are left out? |
| Q4 | How did each campus area's median sale price change from 2024 to 2025? |
| Q5 | How many days does a home spend on the market in each campus area? |
| Q6 | What share of the sale price goes to annual property tax in each campus area? |
| Q7 | For a chosen number of bedrooms, which city has the lowest median price? |
| Q8 | For a chosen price range, which city has the shortest median days on market? |
| Q9 | For a chosen city and year, how many sales were recorded each month? |
| Q10 | For a chosen campus area, budget and bedroom minimum, what is the median distance to campus? |

Q7 to Q10 have their own settings, and their answers and charts update as you change them.

## What you can do on the page

- **Explore the sales.** Filter by campus area, city, sale year, bedrooms, price range, living area, distance to campus, and whether the home has a garage, basement or fireplace. The key numbers and the table by city update as you change the filters. Click a column heading to sort.
- **Use the map.** Each dot is a city, placed at the median location of its sales. Click a dot to filter the explore section to that city.
- **Compare two places.** Pick two cities or campus areas to compare their sales, median and mean prices, days on market, living area and distance to campus.
- **Share a view.** The filter settings are saved in the page address. Copy the address, or use "Copy link to this view", to open the same view later.
- **Switch themes.** The button at the top right switches between light and dark mode, and the page remembers your choice.

## Data and methods

The full rules are on the page, under "Data and methods". In short:

- **Price rule.** A valid price is a sale price from $10,000 to $5,000,000, inclusive. Medians, means and ranks use valid prices only. Q2 and the Q9 monthly counts use all rows. Ranges and limits include their end values.
- **Days on market** is the contract date minus the list date, for sales with both dates. Blank dates are left out, not counted as zero.
- **Blank values.** Blank features (garage, basement, fireplace) count as Unknown, never as No. Blank bedroom, living area or distance values are left out only when a filter on that field is set.
- **Tax burden (Q6)** uses sales with a valid price and a tax amount above $0 and below 10% of the sale price. This removes obvious errors, such as a $1,000,000,000 tax amount.
- **Cities** are a city and state together, for example "Champaign, IL". **Campus areas** are the `university` column in the data.

The data also has known problems, for example that the street address is not unique and that `home_type` is unreliable. They are described in [docs/data_description_sheet.md](docs/data_description_sheet.md).

## Data

- `data/college_town_home_sales.csv` is the dataset the page reads: 35,442 sales, version 1.0.
- `data/college_town_home_sales.xlsx`, `.sqlite`, `.duckdb` and `.parquet` hold the same values in other formats, so you can check a number a second way. In SQLite and DuckDB the table is named `home_sales`.
- `data/city_median_sale_price.json` and `scripts/make_city_medians.py` come from an earlier version of the page, which counted only sales of $10,000 or more. The current page does not read them. The script rebuilds the file if you want it.

The five dataset files are not edited by this project.

## How it is built

- **No build step.** The site is one HTML file (`index.html`) with its styles and scripts inside it, plus the data folder. GitHub Pages publishes the files as they are.
- **Libraries**, loaded from public CDNs:
  - [PapaParse 5.4.1](https://www.papaparse.com/) reads the CSV in the browser.
  - [Leaflet 1.9.4](https://leafletjs.com/) draws the map, with map tiles from [OpenStreetMap](https://www.openstreetmap.org/copyright).
  - [Inter](https://fonts.google.com/specimen/Inter) and [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4) are free Google Fonts.
- **Built with an AI coding agent.** The site was written with Claude Code, working from the project instructions in `AGENTS.md`. The working log is in [AGENT_LOG.md](AGENT_LOG.md). The coding agent session is at https://claude.ai/code/session_01435ZsDa3tsZuNQHAkxU29z.

## Run it on your own computer

The page loads the CSV file, so it has to be served by a web server rather than opened as a file:

```bash
cd BDI475-project-campus-home-sales-site
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | The whole site: the page, its styles and its scripts |
| `data/` | The dataset in five formats, and one summary file from an earlier version |
| `docs/data_description_sheet.md` | What each column means, and the known problems in the data |
| `scripts/` | Scripts that make smaller data files for the site |
| `AGENTS.md` | Project instructions for the coding agent |
| `AGENT_LOG.md` | Dated log of the work done with the coding agent |
| `.github/workflows/pages.yml` | Publishes the site to GitHub Pages each time `main` is pushed |

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026. Values are as reported by the collection source, not verified against county records.

## Who did what

This project was done by one person, nshuynh13, with the coding agent doing most of the code. The owner chose each question, reviewed each change and checked the results in a browser, as recorded in `AGENT_LOG.md`.
