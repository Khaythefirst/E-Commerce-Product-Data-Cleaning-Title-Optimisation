# E-Commerce Product Data Cleaning & Title Optimisation

> **Role:** Data Analyst (Intern)
> **Task:** Data Cleaning, Preparation & Title Optimisation  
> **Tool:** Microsoft Excel (Power Query / M Language)  
> **Dataset:** 3,847 rows. 6 columns  

---

## Project Overview

Raw e-commerce product data rarely arrives clean. This project takes a 3,847-row product dataset with inconsistent column names, thousands of missing values, and bloated, unreadable product titles, and transforms it into a structured, analysis-ready file.

The core deliverable beyond cleaning is a new engineered column: `short_title`. Built entirely inside Excel's Power Query Editor using M language, the pipeline strips stop words, reconstructs keyword-only titles, and truncates to 50 characters, producing SEO-friendly titles without writing Python or SQL.

---

## Files

```
├── cleaned_product_data.xlsx # Final cleaned dataset with short_title column
├── Data_Cleaning_Title_Optimization_Report.pdf # Full process report
└── README.md
```

---

## Dataset Overview

**Source:** HNG Internship: [Product Dataset](https://docs.google.com/spreadsheets/d/1z3Io4xtC2FMif2lskLbDDcRe5OTjoi4l/)

| Column | Type | Description |
|---|---|---|
| `product_id` | Integer | Unique product identifier |
| `title` | Text | Full original product title |
| `short_title` | Text | **Engineered column** — SEO-optimised title (≤50 characters) |
| `bullet_points` | Text | Product feature highlights |
| `description` | Text | Full product description |
| `product_type_id` | Integer | Product category identifier |
| `product_length` | Numeric | Product length measurement |

---

## Data Quality Summary

| Metric | Raw Data | Cleaned Data |
|---|---|---|
| Rows | 3,847 | 3,541 |
| Columns | 6 | 7 |
| Missing values | 4,091 | 0 |
| Duplicate records | 306 | 0 |
| Column naming | ALLCAPS inconsistent | snake_case uniform |

> The total missing value count (4,091) exceeds the row count because some rows had missing values in more than one column simultaneously. `description` was 55.75% missing; `bullet_points` was 41.37% missing.

---

## Cleaning Process

### Step 1: Column Name Standardisation
All column names were reformatted to `snake_case` for consistency and downstream compatibility.

| Before | After |
|---|---|
| `PRODUCTID` | `product_id` |
| `TITLE` | `title` |
| `BULLET_POINTS` | `bullet_points` |
| `DESCRIPTION` | `description` |
| `PRODUCTTYPEID` | `product_type_id` |
| `Product_Length` | `product_length` |

### Step 2: Duplicate Removal
`product_id` was used as the unique identifier. 306 duplicate records were identified and removed, reducing the dataset from 3,847 to 3,541 rows.

### Step 3: Missing Value Handling
A column-specific strategy was applied rather than dropping rows, to preserve as many records as possible:

| Column | Missing % | Strategy |
|---|---|---|
| `description` | 55.75% | Filled with `"No description available"` |
| `bullet_points` | 41.37% | Filled with `"No bullet points available"` |

Dropping rows with missing `description` values alone would have removed over half the dataset. Placeholder fills keep all 3,541 records intact for analysis while making the absence of data explicit and queryable.

### Step 4: Numeric Range Validation
`sentiment` and `product_length` fields were checked for out-of-range or negative values. No anomalies were found.

---

## short_title Engineering (Power Query Pipeline)

The `short_title` column was built entirely inside Power Query Editor using a 13-step M language pipeline. No Python, no macros, no external tools.

### Goal
Strip non-informative words from the full product title and reconstruct a concise, keyword-focused version capped at 50 characters, suitable for SEO and display contexts where full titles are too long.

### Pipeline Steps

| Step | Action | Purpose |
|---|---|---|
| 1 | Import dataset into Power Query Editor | Load source data |
| 2 | Add Index column | Preserve original row identity through transformations |
| 3 | Duplicate `title` column → rename to `short_title` | Transform without touching original data |
| 4 | Apply `Text.Clean()` + `Text.Trim()` | Remove non-printable characters and leading/trailing spaces |
| 5 | Split `short_title` by space delimiter | Break title into individual word columns |
| 6 | Unpivot all word columns | Convert to one-word-per-row format for filtering |
| 7 | Filter `Value` column | Remove stop words and non-informative tokens (e.g. "of", "for", "the", "set", "includes", "features", "&") |
| 8 | Group by Index column | Re-associate filtered words with their original product |
| 9 | Merge words using `Text.Combine([Value], " ")` | Reconstruct a clean title string from filtered words |
| 10 | Truncate to first 50 characters | Enforce SEO-friendly length limit |
| 11 | Apply `Text.Trim()` + `Text.Proper()` | Clean trailing spaces and capitalise each word |
| 12 | Close and load to new worksheet | Output the transformed column |
| 13 | Copy `short_title` into cleaned dataset | Merge back into the final deliverable |

### Before & After Examples

| Original Title | short_title |
|---|---|
| ArtzFolio Tulip Flowers Blackout Curtain for Door, Window & Room \| Eyelets & Tie Back \| Canvas Fabric \| Width 4.5feet (54inch) Height 5 feet (60 inch); Set of 2 PCS | `Artzfolio Tulip Flowers Blackout Curtain Door, Win` |
| Marks & Spencer Girls' Pyjama Sets T86_2561C_Navy Mix_9-10Y | `Marks Spencer Girls' Pyjama Sets Mix_9-10Y` |
| PRIKNIK Horn Red Electric Air Horn Compressor Interior Dual Tone Trumpet Loud Compatible with SX4 | `Priknik Horn Red Electric Air Horn Compressor Inte` |
| ALISHAH Women's Cotton Ankle Length Leggings Combo of 2, Plus 12 Colors_L | `Alishah Women'S Cotton Ankle Length Leggings Combo` |

The `short_title` retains the brand name, product type, and key attributes while discarding filler words, pipe-separated marketing copy, and size/SKU suffixes that add length without adding searchability.

---

## Key Design Decisions

**Why fill missing values instead of dropping rows?**
`description` was missing for 55.75% of records. Dropping those rows would have reduced the dataset by more than half, making it unrepresentative. Placeholder strings (`"No description available"`) make the gap explicit and keep every record available for analysis, a downstream analyst can filter on the placeholder if needed.

**Why use an Index column in Power Query?**
The unpivot step converts each title into one-word-per-row format, destroying the link between a word and its original product. The Index column, added before the split, acts as a join key that survives the unpivot and allows grouped reconstruction in Step 8.

**Why 50 characters for short_title?**
The task brief specified 30–50 characters. 50 was chosen as the upper bound to retain more keywords per title while staying within typical display and SEO constraints for product listing pages.

---

## Tools

- **Microsoft Excel** (full pipeline): data profiling, cleaning, deduplication, column engineering
- **Power Query Editor (M Language)**: `short_title` pipeline: split, unpivot, filter, group, `Text.Combine()`, truncate, format
- No Python, SQL, or external libraries used

---

## Report

The full process report (PDF) documents every cleaning step with before/after screenshots, the complete Power Query methodology, and a data dictionary for the final dataset.

[Download Report →](./Data_Cleaning_Title_Optimization_Report_by_KB.pdf)
