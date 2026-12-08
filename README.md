# Weekly E10 petrol station comparison

## How to run

1. Download [e10_weekly_search.html](e10_weekly_search.html).
2. Open the downloaded file in your browser.

The CSV data is embedded in the HTML, so the search works without a separate CSV download or a running notebook. Search for a petrol station by name or postcode and choose a two- or five-mile radius. The page shows which nearby station was cheapest most often, a weekly price chart and the saving on a 50-litre fill.

## Files

| File | Purpose |
|---|---|
| `e10_weekly_cheapest.ipynb` | Cleans the data, calculates weekly prices and produces the outcode analysis |
| `e10_weekly_results/stations_output.csv` | Data embedded in the html page |
| `e10_weekly_search.html` | Standalone browser search tool |

## Analysis steps

1. **Join the data.** Match petrol stations to E10 quotes by `site_id`. 
2. **Calculate weekly prices.** Carry each station’s last usable quote forward to next day(s) until its next update. Average the 7 daily prices in each Monday–Sunday week. A station has no weekly average until all seven days have a price. The analysis covers 34 complete weeks from 2 February to 27 September 2026.
3. **Compare nearby stations.** The browser parses the embedded CSV and uses latitude and longitude to calculate straight-line distance. It compares stations within the selected radius, including the starting station. The chart compares the starting station’s weekly price with the lowest nearby price. 
4. **Summarise by outcode.** A starting station has a "consistently cheaper" option when one specific nearby station (within 2 or 5 mile radius) was strictly cheaper in at least 80% of the starting station’s priced weeks.
