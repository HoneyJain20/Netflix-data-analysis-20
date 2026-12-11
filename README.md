# Netflix-data-analysis-20

## Project Overview :-

This project turns the raw Netflix titles dataset into a five-page interactive report. It covers catalog size and mix (movies vs TV shows), growth over time, genres, countries, audience ratings, movie length, TV seasons, and the people behind the content (directors and actors). Every page shares the same slicers, so a filter set on one page carries across the whole report.

## Objectives :-
- Clean and model the Netflix titles dataset for analysis in Power BI.
- Measure the size and mix of the catalog with clear KPIs.
- Show how content additions changed year by year.
- Compare countries and genres by number of titles and by content type.
- Understand the audience split (Kids, Teens, Adults) and typical movie length and season count.
- Identify the most frequent directors and actors.
- Build an interactive report with slicers, drill-through and tooltips.

## Tools Used :-
- Power BI Desktop	
- Power Query	
- DAX
- CSV (Netflix titles)

 ## Dataset Description :-

The source is the Netflix titles dataset, with one row per movie or TV show.

Columns :-	
- type
- title	
- director, cast	
- country	
- date_added	
- release_year	
- rating
- duration
- listed_in
- description

## Data Model :-

The report uses a main fact table linked to supporting tables.

Table :- 
- netflix	
- Date	
- Country	
- Genre	
- Cast	
- Director	
- Measures

## Data Cleaning Steps :-

Done in Power Query before loading the model:

- Loaded the Netflix titles CSV and checked column types.
- Converted date_added to a Date type and built a Date table with Year and Month No.
- Labeled missing country values as Unknown and excluded them from the country pages.
- Split duration into movie minutes and TV show seasons.
- Grouped raw ratings into a Rating Group column (Kids, Teens, Adults, Unrated).
- Created Duration Bucket (movie length ranges) and Seasons Group (number of seasons) for charts.
- Split the multi-value columns (country, listed_in, cast, director) into separate Country, Genre, Cast and Director tables, so each country, genre and person is counted on its own.

## Power BI Concepts Used :-
- Data modeling: a main table connected to supporting dimension tables and a dedicated Date table.
- DAX measures and calculated columns: KPIs, grouped ratings, duration buckets and seasons groups.
- Slicers with sync: Type, Year, Country, Genre and Rating Group slicers synced across pages.
- Top N and page-level filters: Top 8 and Top 10 charts, and an Unknown filter on country pages.
- Cross-filtering: clicking a visual filters the others on the page.
- Drill-through: jump from other pages to the Titles Details page.
- Report page tooltips: hidden tooltip pages for yearly trend and title description.
- Navigation: page navigator buttons and a back button.
- Visual variety: area, donut, column, bar, 100% stacked column, treemap, filled map, matrix, table and card visuals.

##  Dashboard Pages :-

- Overview	KPI cards, titles added per year (area), movies vs TV shows (donut), titles by audience group (donut), top 10 countries (bar), top 8 countries by type (column)
- Content Analysis	Genre treemap, movie length (column), TV show seasons (column), rating group by type (100% stacked), month by year matrix
- Geography	Titles by country (filled map), top 10 countries, average movie duration by country, movies vs TV shows by country, country by genre matrix, KPI cards
- People	Top 10 directors, top 10 actors, directors and actors cards, titles table
- Titles Details	Searchable title table, titles shown card, drill-through target

## Conclusion:-

The dashboard gives a clear, filterable view of the Netflix catalog. It lets a viewer see the balance between movies and TV shows, how additions changed across years, which countries and genres lead, how the catalog splits across Kids, Teens and Adult audiences, and which directors and actors appear most often. Slicers, drill-through and tooltips make it easy to move from the big picture down to a single title.
