# Job Scraping and Analysis Pipeline

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Selenium](https://img.shields.io/badge/Browser-Selenium-43B02A) ![Scrapy](https://img.shields.io/badge/Crawler-Scrapy-60A839)

An end-to-end hybrid pipeline for collecting public job-posting URLs, extracting job details, cleaning records and generating descriptive hiring-market insights.

## Pipeline components
- **Selenium:** discovers job URLs on supported dynamic job-board pages.
- **Scrapy:** visits collected URLs and extracts job metadata and skills.
- **Analysis scripts:** clean extracted data and generate summary insights.
- **Data folders:** raw URL inputs and final extracted job records.

## Architecture

```mermaid
flowchart TD
 A[Job board pages] --> B[Selenium URL discovery]
 B --> C[data/raw/job_links.csv]
 C --> D[Scrapy job spider]
 D --> E[data/final/jobs.csv]
 E --> F[Data cleaning]
 F --> G[Clean job dataset]
 G --> H[Analysis scripts]
 H --> I[Skills, cities, companies and role insights]
```

## Extracted fields
The documented spider targets job title, company, location, department, employment type, posted date, description, skills, experience level and salary when available.

## Requirements
Python and dependencies in `requirements.txt`; a compatible browser and WebDriver for Selenium. Check the Scrapy project settings before running crawls.

## Installation

```bash
git clone https://github.com/M-Abdullah-Shahzad/ob-Scraping.git
cd ob-Scraping
python -m venv .venv
```

Activate:

```powershell
# Windows
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install:

```bash
pip install -r requirements.txt
```

## Run pipeline

Run from the repository root:

```bash
python selenium/selenium_scrape.py
cd scrapy_project
python -m scrapy crawl job_spider -o ../data/final/jobs.csv
cd ..
python analysis/clean_jobs.py
python analysis/analyze_jobs.py
```

Check the actual paths and spider settings in the repository before running against a new source.

## Validation and test cases

No single automated test command is documented in the current README. Recommended checks:

| Test | Expected result |
|---|---|
| Selenium discovery | Public job URLs are written to raw CSV |
| URL deduplication | Duplicate links are removed or handled |
| Spider extraction | Job records contain available target fields |
| Missing fields | Missing salary/date fields do not crash extraction |
| Cleaning | Output text and columns are normalized |
| Analysis | Summary outputs are generated from cleaned data |

These are validation scenarios, not executed test results.

## Responsible use
Scrape only public pages where permitted. Respect site terms, robots guidance and rate limits. Use reasonable delays and avoid collecting personal or restricted information. Job-board layouts and access rules can change.

## Git workflow
The repository documents feature branches and pull requests rather than direct commits to the main branch. Use the branch conventions already established in the project.

## License
No license is declared.
