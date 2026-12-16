# Mexico foreclosed real estate, seller C (July 2026): sample and aggregates

**This sample: 456 rows of 5,069 (9.00 %). The aggregates cover all 5,069 rows.**

5,069 offers from a foreclosed-asset seller in Mexico (3,702 rights assignments and 1,367 adjudicated properties), collected July 10 to 11, 2026, with INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 456-row sample, listing counts by state, operation and property type, a coverage map in 0.1° cells, price statistics, and the data dictionary.

73% of the rows are rights assignments: what is offered is a legal position over a debt or an adjudication, not title to the property.

**Full dataset:** 5,069 rows in 62 columns; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-foreclosed-property-seller-c-sample) or write to contacto@noctivel.com

**Buy the full file online:** [https://noctivel.gumroad.com/l/foreclosures-adj-c](https://noctivel.gumroad.com/l/foreclosures-adj-c)

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 456 records drawn for this copy from a common 507-row group stratified by state; not representative of the file |
| `sample.parquet` | The same 456 rows as `sample.csv`, typed (Parquet) |
| `aggregates/listings_by_state_and_operation.csv` | Records per state (with INEGI state keys) and operation, counted on the full file |
| `aggregates/listings_by_state_and_type.csv` | Records per state (with INEGI state keys) and property type, counted on the full file |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 records or more, named by its centre: a size class for all records, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 records; 0 means fewer than 25). No counts, prices or exact coordinates; records without coordinates and cells that are almost a single point are left out |
| `aggregates/prices_by_state_municipality_type_operation.csv` | Listings, and 25th percentile, median and 75th percentile of the asking price, by state, municipality, property type, operation, sale instrument and currency, plus the median price per square meter where the area is reliable, computed on all 5,069 rows of the file; cells with fewer than 10 rows are left out |
| `aggregates/omitted_cells_summary.csv` | Cells published and cells left out (fewer than 10 rows), and the rows they hold, for each of the price and coverage files above |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## How the sample was drawn

- A common group of 507 rows is drawn once from the 5,069 eligible rows. Its size is 10 % of the 5,069 rows of the file.
- Stratified by state (33 strata in the file, 33 of them in the group): half of the rows follow each stratum's share of the file and half are split equally across strata, so small strata are over-represented (the smallest stratum with rows holds 1 in the group). Within a stratum rows are drawn at random with the fixed seed 2612147.
- Each channel publishes a different 456 of the 507 rows of the group (90 %), with a row identifier of its own. No row was invented or altered.
- `sample.parquet` holds the same rows as `sample.csv`, typed (numbers as numbers; codes, dates and identifiers as text).

## Aggregates computed on all rows

The files in `aggregates/` are computed on all 5,069 rows of the file, not on the sample. Cells with fewer than 10 rows are left out of the tables listed below, because a median over so few rows is not reliable. `omitted_cells_summary.csv` gives the number of cells and rows left out of each file.

- `prices_by_state_municipality_type_operation.csv`: state x municipality x property type x operation x sale instrument x currency, with the number of listings, the number with a usable price, the 25th percentile, median and 75th percentile of the asking price and the median price per square meter. The municipality is taken from `location_municipality_code / location_municipality`; "Not stated" is the group without one.
- `sale_instrument` says what is offered: `property` is the property itself and `rights_assignment` is an assignment of rights. A rights assignment is not the property: the buyer takes over a legal position on a debt, a lawsuit or an adjudication, without title to the property. The price of a `rights_assignment` row is the price published for that assignment, not the price of the property.
- In this file 3,702 of the 5,069 rows (73 %) are rights assignments and 1,367 are properties. The price tables keep them apart, in `sale_instrument`, and never mix them in a statistic. 3,269 rows have a usable price: 450 for properties and 2,819 for rights assignments.
- A price is usable when it is above zero and none of these flags is set: `flag_no_price`, `flag_price_low`, `flag_price_high`. The price per square meter also needs an area above zero in `area_built_m2` and none of `flag_area_anomaly`. Flagged values are not corrected in the sample.
- Currency is never mixed: every price statistic is computed per currency. Percentiles use linear interpolation; the median price per square meter is shown only where the area is reliable.
- Amounts are rounded to whole numbers (halves up).
- `prices_by_state_municipality_type_operation.csv`: 98 cells published; 545 cells with fewer than 10 rows are left out, which hold 1,224 of the 5,069 rows counted (24.15 %). Where fewer than 10 rows have a usable price, `priced_listings` and the price statistics of the cell are left blank; likewise `area_priced_listings` and the price per square meter where fewer than 10 rows have a usable area.
- `omitted_cells_summary.csv` repeats these counts. The earlier count and map aggregates are unchanged.

## Coverage of the full file

- 5,069 offers in the 32 states, collected July 10 to 11, 2026.
- Municipality and coordinates on practically every row; price on 76.1% (the seller's promotional price), appraisal value on 80.1% and built area on 75.5%.

## What Noctivel adds

- The same columns as the other files of Noctivel's bank and seller collection, with common vocabularies for property type, legal situation and legal stage.
- State and municipality with their official (INEGI) codes.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on prices, areas, rooms, coordinates, neighborhood names and repeated content; rows are flagged, not removed.
- Its own row identifier; no title, description or contact columns, no names of people or offices, no street and number and none of the source's record or case numbers.

## Provenance

Noctivel collected these data from July 10, 2026 to July 11, 2026 with its own software, automatically and without the source taking part, from the listing and detail pages of a foreclosed-asset seller's website. Getting them requires no account or login. There is no license or agreement with the source, and the source does not endorse this file. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- It was not checked that the inventory is complete or current. What was offered may since have been sold, withdrawn or repriced; the price is the offered one, not a closing price.
- Do not add up rows of different sources: the same property may appear in more than one, and no cross-source matching was done.
- Coordinates were not verified. In rows that may be occupied homes (litigation, rights assignments, without possession) they are rounded to about 100 m or 1 km.
- The seller has no property-type field: type is present on 14.0% of rows and bedrooms on 8.9%, read from fixed wordings of its text.
- The sample has 61 of the 62 columns of the full file: it leaves out a cross-reference to another file of the same collection.
- A fixed-date file: it is not updated and there are no later deliveries.
- The sample is stratified and over-represents small states: it is not representative. Use it to see the data; use the aggregates, computed on all rows, for proportions and prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico foreclosed real estate, seller C: sample and aggregates. Version v2026.12.2.
