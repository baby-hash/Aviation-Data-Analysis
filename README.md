Aviation Accident Analysis

 Project purpose

This project investigates fatal/serious injury outcomes and aircraft destruction of aviation accidents in airplane Makes and Models. It also looks at the relationship between weather and engine counts and the outcomes for an airline or aircraft insurer.

 Data files

- Raw source: data/AviationData.csv
The aviation_cleaned_data.csv file was used in the analysis notebook and was cleaned.

With the provided clean CSV file, there are 24,399 rows and 29 columns. It does not contain 2023 events as the newest event date in this file is 2022-12-26.

 Cleaning and filtering

These eligibility filters will be used in the analysis:

The event has taken place from 1983 to 2023.
2. Amateur.In-built is No, keeping pro builds.
3. Aircraft.Category is Airplane.

Do not drop any row in which there is a missing value. Many irrelevant columns in the file contain missing values, and if you dropna on the table, you will lose all the rows. Rather, remove missing data for only the fields used for a specific operation.

Cleaning steps:

- Parse Event.Date as a date.
- Apply conversion to injury count and number of.Extracts values from the engines; unparseable values are omitted.
- Remove spaces and make Make and Model consistent.
- Use a combined Make/Model label (Plane) to distinguish a model label shared by different manufacturers.
- Use Weather.Condition.Wind categorized in groups, mostly VMC and IMC. Weather comparison is not provided for missing weather data.
- Count the number of engines into 1 engine, 2 engines, and 3+ engines. Those comparisons will not include missing or zero counts; zero is considered invalid or unknown for this powered-airplane analysis.
- The label "Destroyed" should be used for Aircraft.damage. The non-destroyed labels are known labels: Substantial, Minor, None. Any damage that is not covered or identified is not known and will not be considered in calculations of destruction rate.
Make comparisons using at least 50 records of accidents for each Make. Maintain Make/Model types that have 10 or more records for model-level plots. These are screening levels and not a statistical significance.

There are no missing values in the injury-count columns in the processed file. Reaffirm with the previous notebook a rule for imputing values before using them as counts. If blank is filled with zero, record this as an assumption as zero could be an unknown value.

 Derived measures

 The number of people on board and their size group.

People_onboard is equal to:

Total.Fatal.Injuries + Total.Serious.Injuries + Total.Minor.Injuries + Total.Uninjured

This figures in all the passengers and crew aboard, not just passengers. Small - 20 or less people on board; Large - Over 20 people on board. This is an occupancy threshold, NOT aircraft seating capacity.

 Fatal/serious injury fraction

On each accident record:

(Total.Fatal.Injuries + Total.Serious.Injuries) / People_onboard

Group means are calculated averages of the fractions of accidents. The current Fatal_injuries_fraction field reflects only fatal injuries, the formula above reflects both fatal and serious injuries.

 Aircraft destruction fraction

Of all known accident records, number of records destroyed / number of records with known damage

If There are any damage records that are unknown, it is not considered as Non-Destroyed.

 Analysis and visualizations

The notebook will show comparisons by: Make, Make/Model, Weather Condition, Number of Engines.

- Mean injury fractions and destruction fractions for the bar plots. Seaborn's 95% confidence intervals are shown as error bars.
- Violin plots show the distribution of accident-level injury fractions for selected Makes.
- Strip plots display fractions of an accident at the individual accident level by selected Make and Make/Model type.
Accident numbers and counts of accidents with known damage are provided in summary tables. These counts are needed for comparisons of rates.

 Observed factor results

Average injury and destruction fractions were higher in the filtered cleaned data for IMC than VMC records in both occupancy groups:

- Small: IMC about 65.9% injury fraction and 38.0% destruction; VMC about 24.7% and 7.7%.
- Large: IMC about 11.3% injury fraction and 22.0% destruction; VMC about 3.3% and 4.4%.
The large-group IMC destruction estimate is not accurate, based on 41 known-damage records.

The results of the engine-count was different for each occupancy group:

- Small: 1 engine had approximately 26.6% fatal/serious injury and 8.1% destruction, whereas 2 engines had approximately 34.0% and 19.3% respectively, and 3+ engines had approximately 18.2% and 16.7% respectively.
Large: 2 engines, average of approximately 4.1% fatal/serious injury and 6.5% destruction. For the 3+ group the average was approximately 7.8% and 11.5% respectively, based on 37 accidents and 26 known damage outcomes. The 4 records of the 1-engine large group are not a good comparison to make.

Make and Model rankings can be used to narrow down candidates for further consideration, but cannot be considered final recommendations. A few small Makes have relatively low injury and destruction fractions. Comparisons of the large airplanes have fewer Makes and incompleteness of damage information. Very few accidents (10-20) can lead to uncertain model rankings.

 Interpretation and limitations

Accident-only data: The file includes only accident data, and no data on total flights, flight hours, departures or fleet types. Can provide the results for an accident that has been recorded but cannot estimate the probability of an accident or overall operational safety based on the number of flights.
Association does not imply causation: Any relationship that exists between weather and engine count could be a function of aircraft size, purpose, phase of flight, operator, or severity of the accident. No differences are noted that indicate that one factor, alone, led to an outcome.
3. Occupancy proxy: The 20 person figure does not reflect on aircraft capacity. Crews are on standby and large aircraft with minimal passenger numbers can go into the ‘small group'.
Missingness and imputation: Missing injury and weather and damage data may not be missing at random. Record any assumptions made during the imputation process and do not mix any missing values with zeros or False.
The 50-record Make and 10-record Model thresholds are screening rules (Sample size). Discuss sample means and confidence intervals; just because one group has lower sample mean, that doesn't mean it is safer.
Labels are not merged into one, and spaces and case are not normalized with the 6th generation of the model. For instance, there are a variety of labels for Boeing 737 variants. Mix them not before verifying that they are the same aircraft type.
The brief covers the years 1948 to 2023, but the cleaned file only covers up to 2022 and the analysis looks at the years 1983 onwards.

