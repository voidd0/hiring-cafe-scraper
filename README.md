# Hiring.Cafe Jobs Scraper: export to CSV or JSON with Python, Node.js or curl

Hiring Cafe scraper for job listings from Hiring.Cafe: title, company, location, workplace type, seniority, job category, technical tools, requirements summary, visa sponsorship, and apply link. Filter by keyword, location, workplace type, or seniority.

This repository has ready scripts for the [Hiring.Cafe Jobs Scraper](https://apify.com/v0iddo/hiring-cafe-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/hiring-cafe-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keyword": "software engineer",
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keyword` | string | Job title or keyword to search for, e.g. |
| `location` | string | City, state, or country to filter by, e.g. |
| `workplaceType` | string | Keep only listings of this workplace type. |
| `seniorityLevel` | string | Keep only listings at this seniority level. |
| `seniorityLevels` | array | Optional. Keep listings at any of these levels; empty or every level means all. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobTitle": "Teacher Aide - Gambrills",
  "companyName": "Bambini Montessori Academy",
  "location": "Gambrills, Maryland, United States",
  "workplaceType": "Onsite",
  "seniorityLevel": "Entry Level",
  "employmentType": "Full Time, Part Time",
  "yearlySalaryMin": null,
  "yearlySalaryMax": null,
  "jobCategory": "Education services",
  "technicalTools": [],
  "requirementsSummary": "High school diploma or equivalent required; minimum 1 year related experience; must be at least 18 years old.",
  "visaSponsorship": false,
  "applyUrl": "https://careers.hireology.com/bambinimontessoriacademy/2943482/description",
  "indexedAt": null,
  "url": "https://hiringcafe.com/jobs/r15rjfmg53khvlcj",
  "source": "hireology",
  "requisitionId": "r15rjfmg53khvlcj"
}
```

Fields: `jobTitle`, `companyName`, `location`, `workplaceType`, `seniorityLevel`, `employmentType`, `yearlySalaryMin`, `yearlySalaryMax`, `jobCategory`, `technicalTools`, `requirementsSummary`, `visaSponsorship`, `applyUrl`, `indexedAt`, `url`, `source`, `requisitionId`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/hiring-cafe-scraper').call({"keyword": "software engineer", "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~hiring-cafe-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keyword": "software engineer", "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$1.00 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
