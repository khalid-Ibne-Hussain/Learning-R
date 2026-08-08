# R Fast-Track: 7 Days to Contributing on Your Dataset

**Context:** JS/Python background → R for cleaning a 1800+ column baseline dataset in RStudio, with reproducible documentation.

**Strategy:** Skip "learn R broadly." Learn the tidyverse workflow for cleaning + Quarto/R Markdown for documentation. That's the actual job.

---

## Mental model translation (read this once, 10 min)

| You know (Python/JS) | R equivalent |
|---|---|
| `pandas.DataFrame` | data frame / `tibble` |
| `df.method().method()` chaining | `df %>% step() %>% step()` or native `df |> step()` |
| list comprehension | `sapply()`, `purrr::map()` |
| `df.loc[condition]` | `dplyr::filter()` |
| `df[['col1','col2']]` | `dplyr::select()` |
| `df.fillna()` | `tidyr::replace_na()`, `dplyr::coalesce()` |
| `df.isnull().sum()` | `colSums(is.na(df))` |
| `NaN` / `None` | `NA` (R's missing value — one concept, not two) |
| `# comment` docstring | roxygen-style `#'` comments, or prose in Quarto/Rmd |
| Jupyter notebook | **Quarto (.qmd)** or R Markdown (.Rmd) — this IS your documentation |

R's biggest quirk: assignment is `<-` (not `=`), and everything is vector-first (no loops needed for column-wise ops).

---

## Day-by-day plan

### Day 1 — RStudio + R syntax survival kit (3–4 hrs)
- Install R + RStudio. Open a **Project** (`.Rproj`) — this is R's equivalent of a repo root; always work inside one (reproducibility starts here).
- Learn only: `<-` assignment, vectors `c()`, data frames, indexing `df[rows, cols]`, `str()`, `head()`, `summary()`.
- Do **not** touch base R plotting, S4 classes, or statistics yet.
- Resource: *R for Data Science (2e)*, free online — read Ch. 1–3 only: https://r4ds.hadley.nz

### Day 2 — tidyverse core: dplyr (4–5 hrs)
Install once:
```r
install.packages(c("tidyverse", "janitor", "here", "naniar", "visdat"))
```
Learn these 6 verbs — they cover 80% of cleaning:
```r
library(tidyverse)

df |> filter(age > 18)               # like df.loc[df.age > 18]
df |> select(id, starts_with("q_")) # select by pattern — CRUCIAL for 1800 cols
df |> mutate(new_col = old_col * 2) # like df['new'] = ...
df |> rename(new_name = old_name)
df |> arrange(desc(date))
df |> group_by(site) |> summarise(n = n())
```
Read: R4DS Ch. 4 (workflow basics) + Ch. 5 (data transformation).

### Day 3 — Reading data + first contact with your real file (3–4 hrs)
```r
library(readxl)   # if source is Excel
library(readr)    # if source is CSV

df <- read_excel("data/baseline_raw.xlsx", sheet = 1)
df <- janitor::clean_names(df)   # snake_cases 1800 messy column names instantly
```
Spend the rest of the day just loading YOUR actual dataset and exploring:
```r
dim(df)          # rows x cols
glimpse(df)      # like df.info()
visdat::vis_miss(df, warn_large_data = FALSE)  # visualize missingness across all cols
```

### Day 4 — Handling blank/missing cells at scale (this is your core deliverable) (5 hrs)
The key skill for 1800 columns: **never write per-column code**. Use `across()`.

```r
# Count NAs per column, sorted worst-first
na_summary <- df |>
  summarise(across(everything(), ~ sum(is.na(.)))) |>
  pivot_longer(everything(), names_to = "column", values_to = "n_missing") |>
  arrange(desc(n_missing))

# Are blanks "" as well as NA? Standardize first — very common in real datasets:
df <- df |>
  mutate(across(where(is.character), ~ na_if(trimws(.), "")))

# Replace missing with a flag value (numeric example)
df <- df |>
  mutate(across(where(is.numeric), ~ replace_na(., -999)))

# Or flag missingness instead of imputing (often what "proper documentation" means)
df <- df |>
  mutate(across(where(is.numeric), list(missing = ~ is.na(.)), .names = "{.col}_flag_missing"))

# Drop columns that are >90% empty (common baseline-dataset problem)
df_clean <- df |> select(where(~ mean(is.na(.)) < 0.9))
```
Read: `naniar` package docs for missingness patterns (`naniar::miss_var_summary(df)`), R4DS Ch. 18 (missing values).

### Day 5 — Reproducible documentation (this is what your boss actually asked for) (3–4 hrs)
This is the *entire reason* he wants R over Excel: every step is code, not a manual click.

1. Create a **Quarto document** (`File → New → Quarto Document`), `.qmd`. Mix prose + code + output in one file that renders to HTML/PDF/Word.
2. Structure it like a lab notebook:
```
## Step 1: Load raw data
[code chunk]
Explanation of source, date pulled, row/col counts.

## Step 2: Standardize missing values
[code chunk]
Rationale: blanks and "" both treated as NA because...

## Step 3: Missingness audit
[code chunk + vis_miss plot]

## Step 4: Column-level decisions
[table of which columns dropped/imputed/flagged and why]
```
3. Use `here::here()` instead of absolute file paths (makes the project portable/reproducible across machines).
4. Optional but impressive to a boss who said "reproducible": `renv::init()` locks package versions so the script runs identically on any machine, forever.

### Day 6 — Build your actual cleaning script end-to-end (full day)
Take your real dataset through: import → clean names → standardize NA → missingness audit → column-level cleaning rules → export.
```r
write_csv(df_clean, here("data", "baseline_cleaned.csv"))
```
Save the whole thing as a `.R` script AND a `.qmd` report. Script = the pipeline; Quarto = the documentation/output your boss reads.

### Day 7 — Polish, test, and rehearse
- Re-run your script on a fresh R session top-to-bottom (`Ctrl+Shift+Fn+F10` restarts R) to confirm it's reproducible — no leftover variables, no manual steps.
- Render your Quarto doc to HTML or Word and review it as if you were your boss.
- Write a short README: what the script does, input/output paths, how to run it.
- Prep 2–3 talking points: what % of cells were missing, what you did about it, why.

---

## Packages that matter for you (install once, use forever)
- **tidyverse** — dplyr, tidyr, readr, ggplot2, purrr, stringr (the whole workflow)
- **janitor** — instant column-name cleaning, duplicate detection
- **naniar / visdat** — missing-data visualization and summaries (great for a report to your boss)
- **here** — reproducible file paths
- **renv** — reproducible package environments (mention this to your boss; it's exactly what "reproducible" means in a data context)

## What to deliberately skip for now
Base R plotting, `apply` family beyond `sapply`, S4/R6 object systems, statistical modeling, Shiny. None of it is needed to clean data and document it.

## Free resources
- *R for Data Science (2e)* — https://r4ds.hadley.nz (the only book you need)
- RStudio's own Quarto guide — https://quarto.org/docs/get-started/
- `naniar` package vignette for missing-data workflows
