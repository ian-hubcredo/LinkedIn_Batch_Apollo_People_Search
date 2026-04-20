# LinkedIn Scrapper 2

## Overview

This is an enhanced version of the LinkedIn Scrapper that aggregates organization IDs from multiple job listings and performs a batch Apollo people search using a dynamically constructed Apollo URL. After scraping LinkedIn jobs, finding company domains, and enriching organizations, it collects all qualifying organization IDs, builds a single Apollo search URL targeting sales leaders across all companies at once, then scrapes contacts from that combined search. Verified leads are saved to Google Sheets and can optionally be pushed to Instantly and Aimfox campaigns. It also generates personalized outreach messages using GPT-4.1-mini.

## How It Works

```
Form (job title, location, count) -> Apify LinkedIn Scraper -> Clean data -> AI Agent finds domain (Tavily + GPT) -> Apollo Organization Enrichment -> Filter 50-200 employees -> Extract org IDs -> Build combined Apollo search URL -> Apify Apollo People Scraper -> Reoon Email Verification -> Filter valid -> Save to Google Sheets -> GPT-4.1-mini generates personalized outreach -> (Optional) Instantly + Aimfox campaigns
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Trigger\nJob Title, Location, Count"] --> B["Apify\nLinkedIn Job Scraper"]
    B --> C["Code\nClean Job Data"]
    C --> D["AI Agent\nFind Company Domain"]
    D --> E["Apollo\nOrg Enrichment"]
    E --> F{"50-200\nEmployees?"}
    F -- Yes --> G["Extract\nOrganization IDs"]
    G --> H["Build Combined\nApollo Search URL"]
    H --> I["Apify\nApollo People Scraper"]
    I --> J["Reoon\nEmail Verification"]
    J --> K{"Valid\nEmail?"}
    K -- Yes --> L["Google Sheets\nSave Lead"]
    L --> M["GPT-4.1-mini\nPersonalized Outreach"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style D fill:#3D5A80,color:#fff
    style I fill:#4A6D7C,color:#fff
    style L fill:#274C36,color:#fff
    style M fill:#2C5F7C,color:#fff
```

## Integrations

- **Apify** - LinkedIn job scraping and Apollo people scraping
- **OpenAI (GPT-5 / GPT-4.1-mini)** - Domain research and personalized outreach generation
- **Tavily** - Web search for domain lookup
- **Apollo** - Organization enrichment
- **Reoon** - Email verification
- **Google Sheets** - Lead storage
- **Instantly** - Email campaign (optional, currently disabled)
- **Aimfox** - LinkedIn campaign (optional, currently disabled)

## Setup

1. Import `LinkedIn_Scrapper_2.json` into your n8n instance.
2. Configure credentials for OpenAI, Tavily, and Google Sheets.
3. Update the Apify API token, Apollo API key, and Reoon API key.
4. Update the Google Sheet document ID.
5. Optionally enable and configure Instantly and Aimfox campaign nodes.
6. Activate the workflow and submit the form.
