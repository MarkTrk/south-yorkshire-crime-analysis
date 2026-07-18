# South Yorkshire Crime Analysis

3-page interactive Power BI dashboard analysing 424,000+ police-recorded 
crimes in South Yorkshire. The goal was to answer a personal question: 
where is it safest to live in and around Sheffield?

## Project Overview

I built this dashboard as a decision-support tool for my own relocation. 
It analyses 36 months of street-level crime data (June 2023 - May 2026) 
recorded by South Yorkshire Police in four boroughs: Sheffield, Doncaster, 
Rotherham and Barnsley.

Each page answers one question:
1. Overview - what does crime look like in the region?
2. City Comparison - how do the four boroughs compare?
3. Per Capita - where exactly is it safest to live?

Tools: Power BI Desktop, DAX, Power Query (Folder connector, 36 monthly CSV files)

## Dashboard Pages

### Page 1 - Overview
![Overview](images/overview.png)

Around 424K recorded crimes over 36 months. The monthly trend is slowly 
declining. Violence and sexual offences is the largest category with about 
40% of all records. The page is interactive through a city slicer.

### Page 2 - City Comparison
![City Comparison](images/city-comparison.png)

The small multiples chart shows that the four boroughs have almost identical 
crime type profiles, and their monthly trends move together. This suggests 
that crime levels are driven by regional factors, not local ones. The 
LSOA-level bubble map shows where crime concentrates within each borough.

### Page 3 - Per Capita
![Per Capita](images/per-capita.png)

Raw counts are not a fair comparison because Sheffield is much bigger than 
the other boroughs, so this page normalises by population (crimes per 1,000 
residents) and lists the three safest areas in the region. Clicking an area 
shows its location on the map:

![Cross-filtering demo](images/per-capita-cross-filter.png)

## Key Insights

**1. Crime is slowly declining, with strong seasonality.**
The monthly trend shows a slow decrease over the 36 months. There are clear 
dips every February - partly real seasonality (less street activity in 
winter), partly a calendar effect, since February simply has fewer days.

**2. The four boroughs have almost the same crime profile.**
The crime type mix is nearly identical everywhere (violence ~40-47%, then 
shoplifting, criminal damage, public order). The monthly trends also move 
together. So the useful question is not "which borough is safer" but "which 
area within a borough".

**3. Raw counts hide the real picture.**
By raw numbers Sheffield looks the worst with 167K cases. But adjusted for 
population, the ranking flips: Doncaster has the highest rate (362 crimes 
per 1,000 residents over 36 months) and Rotherham the lowest (280). 
Sheffield drops to third place.

**4. The three safest areas are all suburban residential neighbourhoods.**
The lowest-crime LSOAs in the region are Brinsworth (Rotherham), Fulwood 
and Stannington (both Sheffield) - all of them quiet residential areas on 
the edge of the cities. This confirmed my starting assumption that smaller 
suburban areas further from the city centre are the safer choice.

## Technical Details

**Data preparation**
- 36 monthly street-level CSV files loaded with the Folder connector
- Removed unused columns and rows with no location
- Anti-social behaviour excluded (not a crime under UK law, and these rows 
  have no Crime ID)
- City names extracted from LSOA names with a calculated column

**Data quality decisions**
- A whitelist filter keeps only the four boroughs. I chose a whitelist over 
  a blacklist so that unknown "stray" values can never leak into the report.
- Chesterfield and North East Derbyshire were originally included as 
  possible relocation targets, but the data showed only ~20 records for 
  them - mostly cross-border cases handed over to Derbyshire Constabulary. 
  These records do not represent actual crime levels in those towns, so I 
  excluded them. Presence in the data does not equal representativeness.

**Data model**
- Fact table: police (~424K rows after filters)
- Dimension tables: Population 2024 (manual DATATABLE, ONS mid-year 
  estimates) and lsoa_summary (calculated table with SUMMARIZE - one row 
  per LSOA with average coordinates and crime count, used for the bubble map)
- Both connected with many-to-one relationships

**DAX measures include**
- Crimes per 1,000 residents (population-adjusted rate)
- Crime Share % (share within selected crime types, using ALLSELECTED)
- City crime share (share of total, using CALCULATE + ALL)
- Monthly average and average crimes per day (date range calculated 
  dynamically with DATEDIFF, so it stays correct when new data is loaded)

**Design**
- Custom dark theme (JSON included in this repo)
- Page navigation buttons, cross-filtering between the safest-areas chart 
  and the map, Edit interactions used to keep city-level KPIs independent 
  of LSOA-level selections

  ## Limitations

- The data contains crimes recorded by the police, which is not the same as 
  actual crime levels - reporting willingness also affects the numbers.
- Population figures are manually entered mid-year estimates and need to be 
  updated when new estimates are published.
- The data has no time-of-day information, only month-level dates.
- LSOA-level comparison is reasonably fair because LSOAs are designed to 
  have roughly similar population sizes (~1,500-1,700 residents).

## Future Improvements

- Add Derbyshire Constabulary data to properly cover Chesterfield and 
  Dronfield as relocation options
- Seasonality chart (month-of-year view across the three years)
- Outcome analysis: what share of cases end with a charge vs. closed with 
  no suspect identified
- Move the LSOA aggregation into a SQL view if the data is migrated from 
  CSV files to a database

## Data Sources

- Crime data: [data.police.uk](https://data.police.uk/) - South Yorkshire 
  Police, street-level crime, June 2023 - May 2026
- Population: ONS mid-year population estimates
