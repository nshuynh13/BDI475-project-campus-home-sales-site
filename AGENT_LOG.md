# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-10: Median sale price chart and table

- **Asked:** "Read AGENTS.md and docs/descriptions_sheet.md first. Then add a horizontal bar chart of the median sale price for each city above the table on index.html. Keep the table and the $10000 rule as they are."
- **Agent produced:** The agent first found that the file is named `docs/data_description_sheet.md`, and that `index.html` had no table or $10,000 rule. It asked how to proceed. After the answers, it added `scripts/make_city_medians.py`, which writes `data/city_median_sale_price.json` from the CSV with a $10,000 floor. It then rewrote `index.html` with a horizontal bar chart above a table, and added a rebuild note to the README.
- **Checked or changed:** The script's counts match the data sheet: 40 sales under $10,000 are left out, and 35,402 of 35,442 rows are used. In a headless browser at phone width, the page showed 18 bars and 18 table rows, with no script errors and no horizontal scroll. The agent had first hard-coded city and row counts on the page; it changed them to read from the JSON file.

## 2026-12-07: Light and dark mode toggle

- **Asked:** "I merged that pull request. Next, add a light and dark mode toggle at the top of the page. Make sure the charts stay readable in both modes. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** A "Dark mode / Light mode" button at the top right of `index.html`. With no choice saved, the page follows the device setting; a click switches modes and the choice is remembered in the browser. All chart colors come from the same color variables, so the bars, dots, lines, legend and tooltip switch with the page.
- **Checked or changed:** In a headless browser, it checked that the button switches the page, that the choice is kept after a reload, and that all 18 bars and dot rows draw with no script errors in both modes. It measured color contrast and found the orange "mean" dots were 2.88:1 against white in light mode, under the 3:1 guideline for chart marks, so it darkened that orange to 3.5:1.

## 2026-12-07: Report questions Q3 to Q6

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. You have my approval to go ahead without waiting for a plan review. Turn index.html into a report page for the college-town home sales data. ... Q3. Rank the cities by mean sale price twice ... Q4. For each campus area, what was the percent change in median sale price from 2024 to 2025? ... Q5. For each campus area, what is the median days on market? ... Q6. For each campus area, what is the total annual property tax as a percent of the total sale price? ... When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Four new sections on `index.html` (Q3 to Q6), each with a written answer computed in the browser, a chart and a table. Q1 and Q2 stay as they were. Q4 to Q6 group rows by the `university` column (campus area). Q4 uses sales from $10,000 to $5,000,000 by year of `sale_date`; Q5 uses rows with both dates and no price rule; Q6 uses the price rule and drops tax amounts that are $0 or below, or 10% or more of the sale price (98 rows).
- **Checked or changed:** The prompt said "these two questions" but listed four, so all four were built. The agent first computed every answer in Python from the CSV and compared the browser's text to those results: Q3 3 of 18 cities change rank, Q4 Urbana-Champaign +7.6% (largest increase), Davis and UNC decreased, Q5 Georgia slowest at 27 days and four campuses tied at 7 days for fastest, Q6 Urbana-Champaign highest at 1.93% and Purdue lowest at 0.63%. Both modes showed no script errors and readable charts. A `sed` edit briefly broke the page, which the browser test caught and the agent fixed.

## 2026-12-07: Interactive questions Q7 to Q10

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. ... Q7. For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? ... Q8. For a selected price range, which city has the shortest median days on market? ... Q9. For a selected city and year, how many sales were recorded in each month, January to December? ... Q10. For a selected campus area, maximum budget, and minimum number of bedrooms, what is the median distance to campus (miles_to_campus), and how many sales meet the conditions? ... When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Four sections on `index.html` with their own controls: a bedroom number (Q7), a lowest and highest price (Q8), a city and year drop-down (Q9), and a campus area drop-down with a maximum budget and minimum bedrooms (Q10). Each answer and chart recalculate when a setting changes. Price ranges and budgets include their end values, and the valid scope of $10,000 to $5,000,000 always applies.
- **Checked or changed:** The agent compared the browser's results with a separate Python calculation for the default settings and for four other settings, including a budget above $5,000,000 and a price range that extends beyond the valid scope. All matched. Ties were checked too: Q8's default range has three cities tied at 6 days. Reversed ranges and fractional bedroom counts show a message instead of an answer.

## 2026-12-08: Design round 1 (fonts, palette, spacing)

- **Asked:** "Part 1 ... Part 5" rubric pasted, then "go ahead" after the plan was described. Design round 1 is the first step of that plan.
- **Agent produced:** Inter for body text and Source Serif 4 for headings, both free Google Fonts. A quieter bar color, with the accent blue reserved for the top answer in each chart. Slightly more spacing between sections and a wider line height.
- **Checked or changed:** The page was rendered in light and dark mode with no script errors. The font link is blocked in the test browser, so the screenshots show a fallback serif; the live site should load the fonts.

## 2026-12-08: Explore section with shared filters and sortable table

- **Asked:** "go ahead" to the plan for step 2 of the rubric work: a shared explore section with filters, key numbers and a sortable table.
- **Agent produced:** An "Explore the sales" section after the intro, with filters for campus area, city, sale year, bedrooms, and lowest and highest price. Four key numbers (sales, median price, mean price, median days on market) and a results table by city. Each column heading sorts the table, with icons showing the sorted column and direction. A friendly message appears when no sales match.
- **Checked or changed:** The page was tested in a headless browser: the default view matches the data sheet (35,371 valid sales, median $410,000); a 2025, 3-bedroom, up-to-$400,000 filter gives 3,384 sales, median $294,000 and mean $283,650, which matches a separate Python calculation. Sorting works in both directions, a reversed price range shows a message, and a filter with no matches shows the empty message. No script errors.

## 2026-12-09: Map, range sliders, feature filters and comparison

- **Asked:** "go ahead" to step 3 of the rubric plan: a map filter, a range filter with a slider and number inputs, garage, basement and fireplace filters, and a side-by-side comparison.
- **Agent produced:** A Leaflet map in the explore section. Each city is a dot placed at the median latitude and longitude of its sales. Clicking a dot filters the explore section to that city; a "Show all cities" button clears it. Two range filters (living area and distance to campus) each have a slider and number inputs that stay in sync. Garage, basement and fireplace filters offer Any, Yes, No and Unknown, and blanks count as Unknown. A "Compare two places" section shows two cities or campus areas side by side, using the explore filters.
- **Checked or changed:** The first version of the living-area slider rounded its top value down, which silently dropped the largest homes, so the default count was 34,998 instead of 35,371. The agent caught this when the default count didn't match the earlier figure, and fixed it by rounding the slider limits to the step. After the fix, filtered counts and medians matched a separate Python calculation for five settings: the default, garage yes with basement unknown (7,365 sales, $520,000), living area 1,000 to 2,000 sq ft (16,523 sales, $331,000), that range with distance up to 2 miles (3,636 sales, $375,000), and Urbana, IL alone. Map tiles could not load in the test browser, so the dark-mode map colors were not checked visually.

## 2026-12-09: Shareable filters in the page address

- **Asked:** "go ahead" to step 4 of the rubric plan: the current filter settings are saved in the page address, so a copied link shows the same view.
- **Agent produced:** Every explore filter, the comparison choices, the Q7 to Q10 settings and the table sort are written to the address as they change, but only when they differ from the defaults. Opening that address restores the same settings and results. A "Copy link to this view" button copies the address.
- **Checked or changed:** In a headless browser, the agent set five explore filters, a comparison place, a Q10 budget and a sort, then opened the resulting address in a new page. The key numbers, the results table, its sort order, the comparison and the Q10 answer all matched. No script errors. Clipboard copying is blocked in the test browser, so the button shows its fallback message there.

## 2026-12-09: Box plot, line chart and data and methods section

- **Asked:** "go ahead" to step 5 of the rubric plan: a line chart for Q9, a box plot for Q5, and a data and methods section, so the page uses at least three chart types.
- **Agent produced:** Q5's chart is now a box plot of days on market by campus area, with the median marked and labeled. Q9's chart is a line chart of sales by month, with every point labeled and the peak highlighted. A "Data and methods" section at the end states the price rule, how days on market is computed, how blank values are handled, how cities, campus areas and the map are defined, how statistics are rounded, which chart type each question uses, and cites the dataset.
- **Checked or changed:** The box-plot quartiles and whiskers for Illinois (25th percentile 3 days, median 7, 75th percentile 31) match a separate Python calculation for every campus area, and the Q9 counts for Gainesville, FL in 2024 match the earlier figures. Both charts were checked in dark mode. The first version of the methods section was placed outside the main content; the agent moved it inside before testing.

## 2026-12-09: Design round 2 (phone layout, table stacking, chart captions)

- **Asked:** "go ahead" to step 6 of the rubric plan: design round 2, covering the responsive layout, controls, focus states and chart finish.
- **Agent produced:** On phone-width screens, every table row now stacks, and each value shows its column name, so no table needs sideways scrolling. The explore table keeps its sort buttons visible on a phone. Each bar chart has an axis caption (for example "Median sale price, US dollars"). Long campus names wrap inside their rows.
- **Checked or changed:** A headless browser measured the page at 390, 820 and 1,280 pixels wide. Before this change the phone layout scrolled sideways inside tables by up to 415 pixels; after it, no element overflows at any width. A screenshot of the phone explore section showed the stacked layout working, and the wrapping of campus names was adjusted after that review. No script errors.

## 2026-12-09: Design round 3 and README

- **Asked:** "go ahead" to step 7 of the rubric plan: design round 3, the README rewrite and the final checks.
- **Agent produced:** A short introduction and a row of links to the main sections under the title, and footer links to the dataset, the data description sheet and the source code. The README was rewritten for visitors: what the site answers, what you can do on the page, the data rules, how it is built, how to run it locally, the repository layout and the citation. The template title and "Start here" section were removed.
- **Checked or changed:** A headless browser loaded the page in light and dark mode with no script errors, and the new introduction and links render in both. The README's rules were compared with the rules in the page's data and methods section. The README names no AI model, following the project's rule for files in the repository.

## 2026-12-09: Insights section (P1 and P2)

- **Asked:** "Answer both of the following on your site, in a section titled Insights ... P1. Data quality ... Some prices are impossible ... I apply limit from 10000 to 5000000 ... P2. Working with a coding agent ... tailor my wording and code it in my website."
- **Agent produced:** An "Insights" section with two answers. P1 explains the $10,000 to $5,000,000 rule and measures its effect: the overall mean falls by $8,408, Athens, GA's gap above its median drops from 32.8% to 23.1%, and the top city for the Q2 gap changes from Athens to Charlottesville. A table gives the before-and-after numbers. P2 describes working with the coding agent in the owner's own experience, with project examples: pull-request merge failures, errors that were hard to trace, and the living-area slider count that was caught by comparing with an earlier figure.
- **Checked or changed:** Every number in the P1 table was recomputed from the CSV in Python and matches the rule and the figures on the page. Each answer is within the 150 to 300 word range (194 and 266 words). The page loads with no script errors. The owner should read P2 and change anything that does not match their experience.

## 2026-12-09: Explore chart and dark-mode map check

- **Asked:** "go ahead" to add a chart to the explore section (so the map filter also filters a chart) and to check the dark-mode map.
- **Agent produced:** A bar chart "Median sale price by city, for these filters" in the explore section, which redraws with the same filters as the key numbers and the table. The highest city is highlighted.
- **Checked or changed:** The dark-mode check found a bug in the agent's own CSS: the map tiles were inverted in light mode as well. It was fixed so only dark mode inverts them; the computed style is now "none" in light mode and inverted in dark mode. The chart's top city with garage = Yes and sale year = 2025 (Pittsboro, NC, $1,100,000 from 23 sales) matches a separate Python calculation.
