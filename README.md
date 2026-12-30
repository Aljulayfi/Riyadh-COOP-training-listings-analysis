# Riyadh COOP Market Dashboard

An interactive Power BI dashboard analyzing 30 cooperative training (COOP) listings in Riyadh, built to answer one question: **what does the market ask for, and where does an MIS student fit?**

![Dashboard](Dashboard%20snapshot.png)

## Key findings

| Finding | Result |
|---|---|
| Listings analyzed | 30, across 7 sectors |
| Most requested major | IT & Computing (19 listings), then Engineering (17) |
| Listings open to MIS | 10 of the 24 that specified majors (41.67%) |
| Average required GPA | 3.71 out of 5, from the 12 listings that stated one on that scale |
| Largest sector | Government (6 listings) |
| Status on 28 December 2026 | 6 open, 12 closed, 12 with no confirmed closing date |

## How it was built

1. **Clean:** set data types in Power Query and kept missing values blank.
2. **Reshape:** one listing can accept several majors, so I split the `Majors` column into rows in a separate table, then trimmed the text and removed blanks.
3. **Model:** linked `Listings` to `Majors` on `ID` (one to many), so the sector filter applies to every visual.
4. **Measure:** wrote the calculations in DAX.

```dax
Total Listings = COUNTROWS(Listings)
Avg GPA = AVERAGE(Listings[GPA_out_of_5])
MIS Listings = CALCULATE(COUNTROWS(Majors), Majors[Majors] = "MIS")
MIS % = DIVIDE([MIS Listings], DISTINCTCOUNT(Majors[ID]))
```

`MIS %` divides by the 24 listings that specified majors, not all 30, because the other 6 did not say which majors they accept.

## Files

| File | Contents |
|---|---|
| `Dashboard.pbix` | The dashboard. Open it with Power BI Desktop |
| `RawData.xlsx` | The raw data, with a source link for each listing |
| `Dashboard_snapshot.png` | Screenshot of the dashboard |
| `Modern_Violet_Theme.json` | The color theme used in the report |

To refresh the data, go to **Transform data > Data source settings** and point the file path to your copy of `RawData.xlsx`.

## Limitations

- The sample is small and was not randomly selected, so it does not represent the whole market.
- Listings came from public pages, including job boards, and were collected with AI assistance. Details may have changed since.
- Status is a snapshot from 28 December 2026 and does not update automatically.

## Tools

Power BI Desktop, Power Query, DAX, Microsoft Excel

## AI assistance

I used Claude (AI) to collect the listings, guide me through the build, and help with the visual design and this README. I did the data cleaning, modeling, measures, and visuals in Power BI myself.

## Author

Talal Aljulaifi, MIS student at Prince Sattam bin Abdulaziz University
[LinkedIn](https://www.linkedin.com/in/TalalAljulaifi)
