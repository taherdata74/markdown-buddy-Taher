**AI Assistance Declaration:** I used ChatGPT for documentation planning, drafting and Markdown formatting. Prompts used: see Appendix; insert final prompts here before submission. Verification methods: actual manual review and preview. All final calculations are done by myself. I am responsible for the accuracy and originality of this work.

# Technical Analysis of Stock Market Data Using R

## 1. Overview

This project is intended to fulfill the requirements of BDA400 Assignment 2, *Technical Analysis using R, Preliminary Stage*, the first stage of a three-stage technical analysis project.

The project aims to develop an R-based solution for importing, processing, analyzing and visualizing stock market data. Its objectives are to:

- Import and organize stock market data.
- Develop reusable R functions for data processing and statistical analysis.
- Calculate descriptive statistics and moving averages.
- Present results through tables and visualizations.
- Maintain clear and reproducible documentation.

This README is initially developed as part of Assignment 1, *Markdown Buddy: Use AI to Draft and Format R Docs*, to establish the documentation framework before technical implementation. The following sections are subject to revision and expansion as the project progresses.

## 2. Installation

### Prerequisites

- [R](https://cran.r-project.org/)
- [RStudio](https://posit.co/download/rstudio-desktop/)
- [Git](https://git-scm.com/) and a [GitHub](https://github.com/) account for version control.

### R packages

| Package | Purpose |
| --- | --- |
| `quantmod` | Planned financial data acquisition in Assignment 2. |
| `TTR` | Planned technical indicators and moving averages. |
| `rmarkdown` | Rendering R Markdown documentation. |

The initial synthetic CSV import can use base R. Install additional packages as needed using the RStudio Packages pane or the `install.packages()` function.

## 3. Project Structure

The following is a proposed structure for the future `TechnicalAnalysis` repository. Assignment 1 documentation will be submitted separately in the required `markdown-buddy-[yourname]` repository.

```text
TechnicalAnalysis/
└── Assignment2/
    ├── README.md
    ├── portfolio.txt
    ├── data/
    ├── scripts/
    │   ├── load_stock_data.R
    │   ├── calculate_statistics.R
    │   └── display_results.R
    ├── documentation/
    └── outputs/
```

## 4. Data and Configuration

Assignment 1 uses synthetic stock market data only. A proposed CSV input contains `Date`, `Symbol`, `Open`, `High`, `Low`, `Close` and `Volume` columns representing trading dates, fictional stock identifiers, prices and trading volume.

In Assignment 2, `portfolio.txt` will list stock ticker symbols, one per line, for historical market data acquisition using `quantmod`.

An illustrative synthetic configuration is:

```text
STOCK_A
STOCK_B
```

These fictional identifiers are not valid ticker symbols for live market data retrieval.

## 5. Example Usage

1. Open the project in RStudio.
2. Prepare the synthetic CSV file for Assignment 1.
3. Run the data import script and inspect its output.
4. In later stages, configure the portfolio and run the statistical analysis and reporting scripts.

### Example Code

The following non-executable R comments illustrate the intended import workflow. Replace them with a verified excerpt from your own script before submission.

```r
# Import the synthetic stock data.
# Inspect the imported data frame.
# Verify the expected columns and missing values.
```

## 6. Methodology

The planned analysis includes data acquisition, preparation, statistical analysis, verification and reporting.

| Measure | Purpose |
| --- | --- |
| Mean | Average of observations. |
| Median | Middle value of ordered observations. |
| Mode | Most frequently occurring value, where applicable. |
| Standard deviation | Variability of observations. |
| Moving average | Smooths fluctuations to help identify trends. |

## 7. Results and Visualizations

Expected outputs include stock data tables, descriptive statistics, stock price charts and moving average charts. Actual results will be added after implementation and verification. No analytical results are claimed at this stage.

## 8. License

This project is developed for educational purposes as part of BDA400 – Data Science Tools and Techniques. A formal software license has not yet been selected.

## 9. AI Assistance Disclosure

- **Tool:** ChatGPT.
- **Main prompts:** Identify relevant README sections for a stock market project; draft the README; revise the Overview to connect Assignments 1 and 2; prepare the README and R Markdown deliverables.
- **Human-directed changes:** Consolidated the proposed sections, clarified the academic context and removed the redundant Project Status section.
- **Verification:** [Record actual GitHub preview, corrections and independent checks before submission.]

See the accompanying Appendix for the exact prompts and key responses.
