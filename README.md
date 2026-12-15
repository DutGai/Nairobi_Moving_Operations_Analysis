# Nairobi Moving Operations: Why Jobs Run Longer Than Planned

An end-to-end analysis of 22,000 moving jobs across five linked tables. It covers cleaning, combining the tables and exploring why jobs overrun their planned time, whether crew and vehicle plans fit, and how duration and staffing relate to cost.

**Tools:** Python · Pandas · NumPy · Plotly · Jupyter Notebook
**Data:** 22,000 jobs in a five-table Excel workbook (jobs, property details, household items, timing, costs)

> **Note:** The dataset is **synthetic**. The project demonstrates an analysis process. The findings should not be read as the measured performance of a real moving company.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Limitations and Assumptions](#limitations-and-assumptions)
8. [Skills Demonstrated](#skills-demonstrated)
9. [Repository Structure](#repository-structure)

---

## Executive Summary

Across 20,308 completed moves with planned and actual duration recorded, jobs took **0.46 hours (about 27 minutes) longer than planned on average**, and **65.9% ran over plan**. Time estimates are slightly optimistic for roughly two in three moves.

The job description already contains useful signals for better estimates. Service type, property size, lift and parking access, and estimated item count are all linked to duration. Duration and crew size are strongly linked to operating cost.

| # | Finding |
|---|---------|
| 1 | **65.9% of moves exceeded planned duration**, 33.7% finished sooner, and 0.4% finished exactly on plan. |
| 2 | **Service type and property size set a baseline.** Full-Service Moves average 9.20 hours vs 5.68 for Transport Only. 4+ bedroom moves average 10.31 hours vs 4.56 for bedsitters. |
| 3 | **Access conditions add time.** Unavailable or restricted lifts and long carries or restricted parking are linked to moves about an hour longer. |
| 4 | **Estimated item count is a useful signal (r = 0.60), but recorded item volume is not (r = 0.00).** |
| 5 | **Crew and vehicle plans mostly hold.** The actual crew matched the plan in 64.6% of jobs. |
| 6 | **Duration (r = 0.87) and crew size (r = 0.76) track operating cost.** |

---

## Business Problem

Some moving jobs take longer than planned, which strains crew scheduling and costs. The analysis investigates:

1. Why some jobs take longer than planned, and how accurate the current duration estimates are.
2. Which job characteristics (service type, property, access conditions, item workload) are linked to longer moves.
3. Whether crew and vehicle arrangements are appropriate.
4. How duration, crew and vehicle choices relate to operating costs.

---

## Dataset

| Table | Contents | Rows after cleaning |
|-------|----------|--------------------:|
| `Jobs` | Dates, service type, property type, distance, item count, packing complexity, job status | 22,000 |
| `Property_Details` | Floors, lift access, parking access, estate access rules | 22,000 |
| `Household_Items` | Item-level records (category, quantity, estimated volume) | 77,102 |
| `Job_Timing` | Planned and actual start, duration, crew size and vehicle type | 22,000 |
| `Job_Costs` | Quoted amount, labour, fuel, packing material and total actual cost | 22,000 |

The workbook also contains `READ_ME_FIRST` and `Data_Dictionary` sheets. After combining the tables there are **22,000 unique jobs**, of which **20,483 are completed**.

### Data quality issues found

| Issue | Scale |
|-------|-------|
| Duplicate rows in `Jobs` | 22 |
| Service type spelled in mixed case (`packing & moving`) | 90 |
| Destination parking labelled in mixed case (`unknown`) | 100 |
| Quoted amount stored with text entries such as `TBC` | converted to missing |
| Negative estimated distance | 100 |
| Estimated item count of zero | 80 |
| Negative actual duration | 60 |
| Missing actual timing and cost fields | about 1,517 (jobs not completed) |

---

## Methodology

The work is split into two notebooks.

### 1. Clean (`02_Data_Cleaning_and_Preparation.ipynb`)
- Loaded all five sheets and worked on **copies**, leaving the original tables unchanged.
- Removed 22 duplicate rows from `Jobs`, and confirmed no other table had complete duplicates.
- Standardised text labels (service type and destination parking access).
- Converted quoted amounts to numbers. Entries such as `TBC` became missing values.
- Set impossible values (negative distance, zero item count, negative duration) to **missing instead of estimating them**.
- Kept remaining missing values where no reliable replacement exists. Actual timing and cost fields are not expected for jobs that were not completed.
- Verified shapes and duplicates, then saved `nairobi_moving_operations_cleaned.xlsx`.

### 2. Explore (`03_Exploratory_Data_Analysis_Nairobi_Moving_Operations.ipynb`)
- Summarised household items per job (item lines, total quantity, total volume) and **merged all five tables into one 22,000-row, 37-column dataset**.
- Filtered to **completed jobs** and measured estimation accuracy as actual minus planned duration.
- Compared duration across service type, property type, packing complexity, lift access, parking access and estate rules, using `groupby` summaries and box plots.
- Tested how item count, item lines, quantity and volume relate to duration with a correlation matrix and scatter plots.
- Compared planned and actual crew size and vehicle type with cross-tabulations.
- Related duration, crew size and vehicle type to actual cost, then compared quoted amounts with actual costs.
- Built visualisations with Plotly (histograms, scatter plots, box plots, bar charts).

---

## Key Findings

### 1. Duration estimates are optimistic
| Measure | Value |
|---------|------:|
| Moves analysed | 20,308 |
| Average planned duration | 6.93 hours |
| Average actual duration | 7.39 hours |
| Average difference | +0.46 hours (median +0.45) |
| Ran over plan | 65.9% |
| Finished sooner | 33.7% |
| Exactly on plan | 0.4% |

### 2. Job characteristics and duration
| Service type | Avg actual duration |
|--------------|--------------------:|
| Full-Service Move | 9.20 hours |
| Packing & Moving | 7.41 hours |
| Transport Only | 5.68 hours |

| Property type | Avg actual duration |
|---------------|--------------------:|
| 4+ Bedroom | 10.31 hours |
| 3 Bedroom | 8.88 hours |
| Townhouse | 8.88 hours |
| 2 Bedroom | 7.37 hours |
| 1 Bedroom | 5.97 hours |
| Bedsitter | 4.56 hours |

High packing complexity averages 7.85 hours, compared with about 7.24 to 7.27 hours for low and medium complexity.

### 3. Access conditions
| Condition | Avg duration (origin / destination) |
|-----------|------------------------------------:|
| Lift available | 7.13 / 7.18 hours |
| Lift unavailable | 8.38 / 8.41 hours |
| Lift restricted | 8.46 / 8.35 hours |
| Parking near entrance | 7.15 / 7.14 hours |
| Long carry | 8.14 / 8.18 hours |
| Parking restricted | 8.25 / 8.13 hours |

Estate rules matter less: 7.25 hours with no restriction vs 7.53 to 7.61 hours with a rule.

### 4. Item workload
- Estimated item count has a moderate positive correlation with duration (**r = 0.60**).
- Item lines, total quantity and total item volume show almost no relationship (**r about 0.00**), so the volume field needs review before planning use.

### 5. Crew and vehicle
- Actual crew matched plan in **64.6%** of jobs, was larger in **23.1%** and smaller in **12.4%**.
- Average duration rises from 5.47 hours (1-person crew) to 11.30 hours (7-person crew). Larger crews are likely assigned to harder jobs, so this is not proof that larger crews are slower.
- The planned vs actual vehicle table shows no changes, but the planned **5-Tonne** category maps to the actual **7-Tonne** category. This is a category difference that needs clarifying.
- Average duration by actual vehicle: 1.5-Tonne 6.42 hours, 3-Tonne 8.39 hours, 7-Tonne 9.61 hours.

### 6. Duration, crew and cost
- Actual duration and actual total cost correlate at **r = 0.87**. Crew size and cost correlate at **r = 0.76**.
- Average actual cost rises from KES 4,126 (1-person crew) to KES 22,855 (7-person crew).
- By service type, average cost is KES 13,395 (Full-Service), KES 10,263 (Packing & Moving) and KES 7,212 (Transport Only).

---

## Recommendations

1. **Improve the booking estimate** by using service type, property size, estimated item count, lift access and parking or carrying conditions together.
2. **Review the item-volume calculation and clarify the vehicle-category mapping** before using either field as a planning rule.
3. **Track planned and actual duration, crew and vehicle choices consistently** so future estimates can be calibrated against completed jobs.

---

## Limitations and Assumptions

- **Synthetic data:** results describe patterns in a generated dataset, not a real business.
- **Association, not causation:** larger crews and vehicles are assigned to bigger moves, so duration and cost patterns do not prove cause. Group averages are also not adjusted for other factors.
- **Quote vs cost is not a margin:** the average quote (KES 18,247) is a customer amount and the average actual cost (KES 10,224) is an internal job cost. The quote was higher than cost in 98.1% of records, but a proper margin analysis would need to confirm that all cost components are included.
- **Completed jobs only:** duration and cost comparisons use completed jobs with the needed fields recorded (20,308 for duration, 20,387 for quote vs cost).
- **Missing values kept:** invalid values were set to missing and not estimated, so some fields have fewer records.
- **No fleet analysis:** the data has no vehicle availability schedules, so it cannot support conclusions about fleet utilisation.

---

## Skills Demonstrated

| Area | Detail |
|------|--------|
| **Data cleaning** | Deduplication, label standardisation, type conversion, handling invalid values, working on copies to protect raw data |
| **Data preparation** | Aggregating item-level data, merging five tables on a key, validating join results (22,000 unique jobs) |
| **Exploratory analysis** | `groupby` summaries, correlation analysis, cross-tabulations, estimation-accuracy measurement |
| **Data visualisation** | Plotly histograms, scatter plots, box plots and bar charts with reference lines |
| **Analytical thinking** | Separating correlation from causation, spotting confounders, questioning whether two measures are comparable |
| **Data integrity** | Not imputing unreliable values, documenting assumptions and limitations |
| **Business communication** | Turning results into operational implications for estimating and planning |
| **Tools** | Python, Pandas, NumPy, Plotly, Excel (openpyxl), Jupyter Notebook |


