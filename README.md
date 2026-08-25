# Google Maps Leads & Website Audit

> Extract business leads from Google Maps with automated website audits for contacts, reviews, and site health

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C7B7?style=for-the-badge&logo=apify)](https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh)
[![GitHub](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/the-ai-entrepreneur-ai-hub/google-maps-leads-scraper)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

---

## Overview

Google Maps Leads & Website Audit combines Google Maps business data extraction with automated website analysis. Get business names, addresses, phone numbers, reviews, ratings, plus website performance scores, tech stack detection, and SEO metrics. Everything you need for qualified B2B lead generation in one actor.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white) ![Crawlee](https://img.shields.io/badge/Crawlee-00C7B7?style=flat&logo=apify&logoColor=white) ![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat&logo=puppeteer&logoColor=white) ![Apify](https://img.shields.io/badge/Apify_SDK-00C7B7?style=flat&logo=apify&logoColor=white)

---

## Architecture

```mermaid
graph LR
    A["Input: Search Query / Location"] --> B["Crawlee Engine"]
    B --> C["Google Maps"]
    C --> D["Data Extraction"]
    D --> E["Clean & Structure"]
    E --> F["Output: JSON/CSV"]

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style B fill:#6366f1,stroke:#4338ca,color:#ffffff
    style C fill:#f97316,stroke:#c2410c,color:#ffffff
    style D fill:#8b5cf6,stroke:#6d28d9,color:#ffffff
    style E fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style F fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## How It Works

```mermaid
sequenceDiagram
    participant U as User
    participant A as Google Maps Leads & Website Audit
    participant T as Google Maps
    participant D as Apify Dataset

    U->>A: Provide input (Search Query / Location)
    A->>A: Validate & configure
    A->>T: Navigate & extract data
    T-->>A: Raw HTML / JSON
    A->>A: Parse, clean & deduplicate
    A->>D: Store structured results
    D-->>U: Download JSON / CSV / Excel
```

**Step-by-step:**

1. **Input Validation** — Your configuration is validated and the scraping session is initialized with optimal proxy settings
2. **Smart Crawling** — Crawlee manages request queues, retries, and proxy rotation automatically for maximum reliability
3. **Data Extraction** — Structured data is parsed from each page using optimized selectors and anti-detection measures
4. **Deduplication** — Results are deduplicated and cleaned to ensure high data quality with no duplicates
5. **Output Delivery** — Clean, structured data is saved to your Apify dataset for download or API access

---

## Input Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `searchQuery` | `String` | Business query (e.g., "dentists in Miami") |
| `location` | `String` | Geographic location to search |
| `maxResults` | `Number` | Maximum businesses to extract |
| `auditWebsite` | `Boolean` | Run website audit on each business |
| `includeReviews` | `Boolean` | Extract Google reviews |

### Input Example

```json
{
  "searchQuery": "dentists",
  "location": "Miami, FL",
  "maxResults": 50,
  "auditWebsite": true,
  "includeReviews": true
}
```

---

## Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `businessName` | `String` | Business name |
| `address` | `String` | Full street address |
| `phone` | `String` | Phone number |
| `website` | `String` | Website URL |
| `rating` | `Number` | Google star rating (1-5) |
| `reviewCount` | `Number` | Total Google reviews |
| `category` | `String` | Business category |
| `siteScore` | `Number` | Website health score (0-100) |
| `techStack` | `Array` | Detected website technologies |
| `seoScore` | `Number` | SEO optimization score |

### Output Example

```json
{
  "businessName": "Miami Dental Studio",
  "address": "123 Brickell Ave, Miami, FL 33131",
  "phone": "+1-305-555-0142",
  "website": "https://miamidentalstudio.com",
  "rating": 4.7,
  "reviewCount": 342,
  "category": "Dentist",
  "siteScore": 45,
  "techStack": [
    "WordPress",
    "jQuery"
  ],
  "seoScore": 38
}
```

---

## Use Cases

- **B2B Lead Generation** — Build targeted lead lists with contact info and website quality data
- **Agency Prospecting** — Find businesses with poor websites needing web design or SEO services
- **Market Research** — Analyze competitive landscape and review sentiment by geography
- **Sales Intelligence** — Prioritize leads by website quality score for targeted outreach
- **Local SEO Auditing** — Batch-audit local business websites for optimization opportunities

---

## Data Flow

```mermaid
flowchart TD
    subgraph Input
        A["Search Query / Location"] --> B[Proxy Configuration]
        B --> C[Max Results & Filters]
    end
    subgraph Processing
        D[Smart Request Queue] --> E[Anti-Bot Handling]
        E --> F[Data Extraction]
        F --> G[Deduplication & Cleaning]
    end
    subgraph Output
        H[JSON Dataset] --> I[CSV Export]
        I --> J[API Access]
    end
    Input --> Processing --> Output

    style A fill:#F5C542,stroke:#D4A017,color:#1a1a2e
    style G fill:#06b6d4,stroke:#0891b2,color:#ffffff
    style J fill:#34d399,stroke:#065f46,color:#1a1a2e
```

---

## Pricing

This actor uses Apify's **Pay-Per-Event** pricing. You only pay for what you use.

| Event | Price | Description |
|-------|-------|-------------|
| `lead-extracted` | $0.005 | Per business lead extracted from Maps |
| `site-audited` | $0.008 | Per website audit performed |

> Free tier available on Apify. No credit card required to start.

---

## Getting Started

### Run on Apify Console

1. Go to [Google Maps Leads & Website Audit on Apify Store](https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh)
2. Click **"Try for free"**
3. Configure your input parameters
4. Click **"Start"** and wait for results
5. Download your data as JSON, CSV, or Excel

### Run via API

```bash
curl -X POST "https://api.apify.com/v2/acts/george.the.developer~google-maps-leads-website-audit/runs" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -d '{"searchQuery":"dentists","location":"Miami, FL","maxResults":50,"auditWebsite":true,"includeReviews":true}'
```

### Run with Python

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("george.the.developer/google-maps-leads-website-audit").call(
    run_input={
    "searchQuery": "dentists",
    "location": "Miami, FL",
    "maxResults": 50,
    "auditWebsite": true,
    "includeReviews": true
}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime environment |
| **Crawlee** | Web scraping and crawling framework |
| **Puppeteer** | Browser automation for JavaScript-rendered pages |
| **Apify SDK** | Actor lifecycle, storage, and proxy management |

---

## Related Actors

More data extraction tools by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh):

- [Reddit Scraper Pro](https://apify.com/george.the.developer/reddit-scraper-pro?fpr=bbquoh) — Extract posts, comments, user profiles, and subreddit data from Reddit at scale 
- [AI Training Data Scraper](https://apify.com/george.the.developer/ai-training-data-scraper?fpr=bbquoh) — Collect structured, clean datasets from the web purpose-built for training machi
- [Influencer Marketing Intel](https://apify.com/george.the.developer/influencer-marketing-intel?fpr=bbquoh) — Discover and analyze social media influencers with engagement metrics, audience 
- [App Review Pain Miner](https://apify.com/george.the.developer/app-review-pain-miner?fpr=bbquoh) — Extract and analyze app store reviews to discover user pain points, feature requ
- [TikTok Shop Affiliate Sales Scraper](https://apify.com/george.the.developer/tiktok-shop-affiliate-sales-scraper?fpr=bbquoh) — Extract TikTok Shop products, affiliate commissions, sales volumes, and trending

[View all actors on Apify Store >>>](https://apify.com/george.the.developer?fpr=bbquoh)

---

## Support

- **Apify Store**: [https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh](https://apify.com/george.the.developer/google-maps-leads-website-audit?fpr=bbquoh)
- **GitHub Issues**: [Report a bug](https://github.com/the-ai-entrepreneur-ai-hub/google-maps-leads-scraper/issues)
- **Author**: [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*Built with Crawlee and the Apify SDK by [George The Developer](https://apify.com/george.the.developer?fpr=bbquoh). Star this repo if you find it useful!*
