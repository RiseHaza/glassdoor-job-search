[Glassdoor Job Search](https://apify.com/burbn/glassdoor-job-search?fpr=data)

# Glassdoor Job Search Scraper | Search Glassdoor Jobs API

Search Glassdoor jobs by keyword and location across all companies. Extract Glassdoor job data including job titles, salaries, company ratings, easy apply status, location details, salary ranges with min/median/max, and more. Filter by remote jobs, easy apply, and minimum company rating. The best Glassdoor job search scraper for job hunting, salary research, and job market analysis.

## ❓ What is Glassdoor Job Search Scraper?

**Glassdoor Job Search Scraper** is a powerful Apify actor that lets you search and extract job listings from **Glassdoor** by keyword and location — across all companies. Unlike the Company Jobs scraper that targets a specific company, this actor searches the entire Glassdoor job marketplace. Perfect for job seekers, recruiters, and market researchers.

With this Glassdoor job search tool, you can:

- 🔍 **Search jobs by keyword** — Enter any job title or keyword (e.g., "front end developer", "data scientist")
- 📍 **Search by location** — Target any city, state, or country (e.g., "new york", "san francisco", "london")
- ✅ **Easy Apply filter** — Only show jobs with Glassdoor Easy Apply
- 🏠 **Remote only filter** — Only show remote job opportunities
- ⭐ **Minimum company rating** — Filter by minimum employer rating (1-5 stars)
- 💰 **Salary data** — Get min, median, and max salary with currency and period
- 📄 **Automatic pagination** — Scrape thousands of jobs with cursor-based pagination

## 🎯 What Data Can You Extract from Glassdoor Job Search?

| Field | Description |
| --- | --- |
| `jobId` | Unique Glassdoor job identifier |
| `jobTitle` | Job title |
| `companyId` | Company ID on Glassdoor |
| `companyName` | Company name |
| `companyLogo` | Company logo URL |
| `locationName` | Job location (city, state) |
| `locationId` | Glassdoor location identifier |
| `locationType` | Location type (CITY, STATE, COUNTRY) |
| `jobLink` | Direct link to Glassdoor job listing |
| `easyApply` | Whether Easy Apply is available |
| `ageInDays` | Days since the job was posted |
| `isSponsored` | Whether the listing is sponsored |
| `rating` | Company rating on Glassdoor |
| `salaryCurrency` | Salary currency (USD, EUR, etc.) |
| `salaryPeriod` | Salary period (ANNUAL, HOURLY) |
| `salaryMin` | Minimum salary |
| `salaryMedian` | Median salary |
| `salaryMax` | Maximum salary |
| `salarySource` | Salary data source (EMPLOYER_PROVIDED, ESTIMATED) |

## 🚀 How to Use Glassdoor Job Search Scraper

### Step 1: Enter Search Query

Enter the job title or keyword you want to search for and the target location.

### Step 2: Set Filters (Optional)

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `query` | String | ✅ Yes | `developer` | Job title or keyword to search |
| `location` | String | ✅ Yes | `new york` | Location to search |
| `location_type` | Enum | ❌ No | `ANY` | Location type: CITY, STATE, COUNTRY |
| `easy_apply_only` | Boolean | ❌ No | `false` | Only Easy Apply jobs |
| `remote_only` | Boolean | ❌ No | `false` | Only remote jobs |
| `min_company_rating` | Enum | ❌ No | `ANY` | Minimum company rating (1-5) |
| `limit` | Integer | ❌ No | `10` | Results per API page (1-100) |
| `domain` | String | ❌ No | `www.glassdoor.com` | Glassdoor domain |
| `maxResults` | Integer | ❌ No | `100` | Maximum total results (1-10000) |

### Step 3: Run and Download Results

Click **Start** to run the scraper. Results are available in JSON, CSV, Excel, XML, and RSS formats.

## 📋 Example Input

```
{
  "query": "front end developer",
  "location": "new york",
  "easy_apply_only": false,
  "remote_only": false,
  "min_company_rating": "ANY",
  "maxResults": 100
}
```

## 📋 Example Output

```
{
  "jobId": 1009880541411,
  "jobTitle": "Front End Developer",
  "companyId": 1950127,
  "companyName": "Sumitomo Group",
  "companyLogo": "https://media.glassdoor.com/sql/1950127/sumitomo-group-squarelogo-1603119057507.png",
  "locationName": "New York, NY",
  "locationId": 1132348,
  "locationType": "CITY",
  "jobLink": "https://www.glassdoor.com/job-listing/front-end-developer-sumitomo-mitsui-banking-corporation-JV_IC1132348_KO0,19_KE20,55.htm?jl=1009880541411",
  "easyApply": false,
  "ageInDays": 7,
  "isSponsored": false,
  "rating": 4.1,
  "salaryCurrency": "USD",
  "salaryPeriod": "ANNUAL",
  "salaryMin": 85000,
  "salaryMedian": 127500,
  "salaryMax": 170000,
  "salarySource": "EMPLOYER_PROVIDED"
}
```

## 🎨 Dataset Views

| View | Description |
| --- | --- |
| 📊 **Jobs Overview** | Job title, company, location, rating, easy apply, posting age |
| 💰 **Salary Details** | Currency, period, min/median/max salary, source |
| 🏢 **By Company** | Jobs grouped by company with logo and rating |

## 💡 Use Cases

- **Job Hunting** — Find and compare job opportunities across companies and locations
- **Salary Research** — Analyze salary ranges for specific roles and locations
- **Job Market Analysis** — Study job market trends, demand for specific skills, and hiring patterns
- **Recruitment** — Source job listings and salary benchmarks for recruiting
- **Career Planning** — Research career paths and salary expectations in different cities
- **Remote Job Research** — Find remote opportunities with salary data

## 🔧 Tips for Best Results

1. **Be specific** — Use specific job titles for more relevant results
2. **Try different locations** — Search across multiple cities to compare opportunities
3. **Use Easy Apply filter** — Find jobs you can apply to quickly
4. **Set company rating filter** — Focus on highly-rated employers
5. **Increase maxResults** — Set to 1000+ for comprehensive market analysis

## 🔗 Related Actors

If you're looking for more Glassdoor data, check out our other scrapers:

- [**Glassdoor Reviews Scraper**](https://apify.com/burbn/glassdoor-reviews-scraper) 📝 — Extract detailed company reviews, ratings, pros, and cons.
- [**Glassdoor Company Search**](https://apify.com/burbn/glassdoor-company-search) 🏢 — Find Glassdoor company IDs, ratings, sizes, and industry info.
- [**Glassdoor Company Jobs Scraper**](https://apify.com/burbn/glassdoor-jobs-scraper) 🏢 — Find Glassdoor company IDs, ratings, sizes, and industry info.

## 🏷️ Tags

`glassdoor` `glassdoor scraper` `glassdoor job search` `glassdoor jobs` `job search scraper` `glassdoor api` `job listings` `salary data` `glassdoor crawler` `glassdoor extractor` `job market research` `job hunting` `salary research` `remote jobs` `easy apply` `job search` `glassdoor data` `career research`

## 🎁 Get $5 Free Apify Credits

New to Apify? [Sign up using this link](https://apify.com/?fpr=free-credits) and get **$5 free credits** to start scraping Glassdoor right away! No credit card required.

## 📞 Support

For questions, feedback, or issues, please contact us through Apify or open an issue.

---

**Happy searching Glassdoor jobs! 🔍✨**