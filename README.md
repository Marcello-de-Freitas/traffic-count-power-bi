# Traffic count analysis: how far can we trust the numbers?

A Power BI dashboard that turns raw video-sensor traffic counts into usable information for asphalt maintenance decisions, and is open about how reliable each part is.

**Tools:** Power BI, Power Query (M), DAX, Excel

📄 **[View the full dashboard as a PDF](traffic-count-dashboard.pdf)**

![Start page of the dashboard](start-page.png)

## The problem

Asphalt maintenance decisions depend on knowing how much traffic, and how much heavy traffic, a road carries. Video-based MioVision Scout Plus sensors can count and classify vehicles automatically, but can those counts be trusted? During my Data & Analytics internship at NSI Data, I built a Power BI dashboard that turns raw counts into usable information and is open about how reliable each part is.

## The data

37,944 vehicle records from four count locations in an industrial port area, collected over 435 recorded hours between 24 August and 18 September 2026 (Monday to Friday), with each location surveyed for one week. Each record has date, time, vehicle class, direction, lane and speed. Exports were provided by NSI Data.

## What I did

- **Validated first.** I compared the sensor output with manually counted video for a peak and an off-peak hour, using a 90% accuracy threshold set before I saw the results.
- **Built a reusable Power Query pipeline.** It removes the export's header lines, sets data types, converts invalid speeds to empty values and handles the different date and time formats. One staging query reads every file in a folder, so new surveys load without rebuilding.
- **Mapped vehicle classes** through a lookup table into light (cars, vans, pickups, motorcycles) and heavy (single-unit trucks, articulated trucks, buses, other).
- **Flagged timestamp issues without deleting them.** Timestamps are recorded to the second, so I flagged 6 exact duplicates, 101 same-second records and 880 near-duplicates in separate QA queries. A double detection and two vehicles passing together look identical at that precision, so deleting them risked removing real traffic.
- **Modelled the data** with one main fact table, date, location, direction and vehicle-class tables, and 21 DAX measures, including vehicles per recorded hour, heavy share, 85th percentile speed and median interval between vehicles.
- **Designed an 8-page dashboard:** Start, six analysis pages (Traffic Overview, Time Patterns, Traffic Distribution, Speed & Headways, Heavy Traffic, Location Comparison) and About the data.

![Traffic Overview page](traffic-overview.png)

## What I found

- Weekday traffic has two sharp peaks, at 06:00 and 15:00, and about one in three vehicles (31.4%) is heavy.
- Heavy traffic is mostly a daytime pattern: about two-thirds of heavy vehicles pass between 08:00 and 16:00, split evenly by direction.
- Volume varies a lot between locations, from about 139 vehicles per recorded hour at Location 1 to about 37 at Location 4.
- At a pilot location, counts and the light/heavy split met the 90% threshold in both validation hours. Detailed truck categories reached only 74% off-peak, mainly articulated versus single-unit trucks, so I treat them as indicative.

![Heavy Traffic page (Location 1)](heavy-traffic.png)

## Data quality and limitations

- The video validation was a two-hour check (one peak and one off-peak hour) at a pilot location, not at the four final locations.
- 6.3% of records have no speed (11.5% at Location 2, 14.1% at Location 4), mostly heavy vehicles, so truck speeds are less certain.
- Each location was surveyed in a different week, so locations should be read one at a time. Differences between them may partly reflect week effects.
- Monday data starts at 05:00 and Friday ends at 18:00, so per-day averages are not fully comparable.
- There is no weekend data, and night hours rest on few vehicles.

![Location Comparison page](location-comparison.png)

## Conclusion

At the pilot location, the counts and the light/heavy split were reliable enough, provisionally, to support asphalt maintenance planning. The four survey locations have not been validated yet. Truck sub-categories are indicative only, speed data is incomplete at two locations, and locations are not directly comparable.

## Next steps

Validate at the four final locations, survey all locations in the same week, add weekend and full-day data, and collect axle or weight data, because vehicle counts are only a proxy for actual pavement loading.

## What I learned

Validating first changed how I read every chart: the combined 92.6% accuracy hid a 74% off-peak result for detailed categories, so I reported both. I also learned to agree rules for edge cases (such as a car carried on a flatbed truck) before counting, and that my planning was optimistic, since validation took three weeks instead of one.

## More screenshots

| | |
|---|---|
| ![Time Patterns](time-patterns.png) | ![Traffic Distribution](traffic-distribution.png) |
| ![Speed & Headways](speed-%26-headway.png) | ![About the data](about-the-data.png) |

---

Built by Marcello de Freitas · [LinkedIn](https://www.linkedin.com/in/marcello-de-freitas-8751aa189/)
