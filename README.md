NYC Taxi Trips & Revenue Dashboard (2019–2020)
A three-page Power BI report that shows how COVID-19 hit NYC yellow taxi trips and revenue in 2020 compared with 2019, where the losses were biggest, and whether demand recovered by the end of the year.
![Overview page](01-overview-2020.png)
Key findings
Trips in 2020 were 71.1% lower than in 2019, and in December they were still 79.4% below December 2019.
The sharpest drop came in April 2020 (-96.6%). From April on, every month stayed at least 76% below 2019, so there was no real recovery in 2020.
Manhattan is where almost all trips start: 44,524 of 48,791 sampled trips in 2020 (about 91%).
The busiest zones (Upper East Side, Midtown, Penn Station) lost roughly 67–74% of their trips. JFK Airport was among the biggest losers.
Credit card is the most common payment method, and card riders tipped about the same in both years (22.6% in 2019, 23.4% in 2020).
> The data is a **sample of 1 trip in 500**, so absolute numbers are small. The percentage changes are the main message.
Dashboard pages
Page	What it answers
Overview	How many trips and how much revenue? How do riders pay? What do card riders tip? Year slicer: 2019 / 2020
Places	Where do trips start and end? Which pickup zones and airports changed the most? Borough slicer
Story	One headline sentence, which places lost the most trips, and when the drop happened and whether it recovered
![Places page](02-places-2020.png)
![Story page](03-story.png)
What I did
1. Data cleaning in Power Query
Started from 217,911 trips (the 1-in-500 sample). Row counts after each rule: 217,908 after the first rule, then 217,378, then 217,338.
Removed trips with a negative `total_amount` (217,378 left).
Removed trips where the drop-off time was before the pickup time (217,338 left).
Kept trips with 0 miles on purpose: a passenger may cancel right after the meter starts, so the trip really happened.
2. Data model
Star-style model with `trips` as the fact table, plus `dates`, `zones`, and `payment_types` as dimensions.
`dates` marked as a date table, month names sorted by month number, key columns hidden from report view.
Active relationship on pickup location and an inactive one on drop-off location, switched on with `USERELATIONSHIP`.
3. DAX measures
Measure	Formula
Trips	`COUNTROWS(trips)`
Revenue	`SUM(trips[total_amount])`
Average per Trip	`DIVIDE([Revenue], [Trips])`
Trips LY	`CALCULATE([Trips], SAMEPERIODLASTYEAR(dates[date]))`
Trips YoY %	`DIVIDE([Trips] - [Trips LY], [Trips LY])`
Revenue YTD	`TOTALYTD([Revenue], dates[date])`
% of Trips	`DIVIDE([Trips], CALCULATE([Trips], REMOVEFILTERS(zones)))`
Dropoff Trips	`CALCULATE([Trips], USERELATIONSHIP(trips[DOLocationID], zones[LocationID]))`
Card Tip %	`CALCULATE(DIVIDE(SUM(trips[tip_amount]), SUM(trips[fare_amount])), payment_types[payment_name] = "Credit card")`
4. Design choices
Yellow = 2020, grey = 2019, on every page, so the reader learns the colors once.
Red is used only for losses (YoY % and the monthly drop chart).
The Story page opens with one sentence and a number, so the message is read first.
Recommendation from the analysis
Focus cars on the Upper East Side and Midtown, where most trips happen. Before acting, check that the 1-in-500 sample holds on 2021 data.
Tools
Power BI Desktop · Power Query · DAX · Data modeling
Files
`nyc-taxi-dashboard.pbix`: the full Power BI report (open with Power BI Desktop)
`01-overview-2020.png`, `02-places-2020.png`, `03-story.png`: screenshots of the three pages
Data source
Source: NYC Taxi & Limousine Commission (TLC) Trip Record Data: yellow taxi trips, 1 January 2019 to 31 December 2020, plus the Taxi Zone Lookup Table.
Sample: the full record has 109,047,518 trips. This project uses a fixed 1-in-500 sample (217,911 trips), so totals are about 1/500 of the real ones. Shares, averages, and percentage changes (like the 71% drop) stay close to the real values.
Terms: NYC Open Data, public and free to use.
Copy used: monthly CSV copies of the TLC files from the DataTalksClub `nyc-tlc-data` repository.
The raw data is not included in this repository. Download it from the sources above.
Author
Mohammed Alkhalfawi: Computer Science student at Zarqa University, aspiring data analyst.
https://www.linkedin.com/in/mohammedalkhalfawi/
