# AI-Powered Calendly to HubSpot Lead Intake with Enrichment and ICP Scoring

**Sales Operations | Revenue Automation | AI Enrichment | CRM Integration**

## Project Overview

An end-to-end inbound sales automation workflow designed to transform discovery call bookings into structured, qualified and actionable sales opportunities.
Built using n8n, the workflow integrates Calendly, Gmail, HubSpot, Google Sheets and AI-powered company research to streamline lead intake, qualification and meeting preparation.

## Workflow at a glance

A booking can reach the sales team without a new AI search. A valid company cache entry skips research, while a personal address skips company scoring altogether.

```mermaid
flowchart TD
    A["1 · Screen the Calendly email and validate the booking"] --> B["2 · Check for duplicates and approved retries"]
    B --> C["3 · Update the HubSpot contact and log the meeting"]
    C -->|Business email| D{"Valid company cache?"}
    C -->|Personal email| P["Log for follow-up and alert sales"]
    D -->|No| E["4 · Research the company and verify its identity"]
    D -->|Yes| F["5 · Score company fit and update HubSpot"]
    E -->|Verified| F
    E -->|Insufficient evidence| R["Request manual review"]
    F --> G["6 · Email the discovery briefing and record completion"]
    classDef main fill:#12314b,color:#fff,stroke:#12314b
    classDef decision fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7
    classDef review fill:#fff7ed,color:#92400e,stroke:#d97706
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a
    class A,B,C,E,F main
    class D decision
    class P,R review
    class G success
```

[Open the importable n8n workflow](workflows/booking-intake-calendar-to-hubspot.json) · [Setup instructions](#technical-documentation)

## Business Context

This project was inspired by an industry conversation around inbound sales operations and lead qualification. When a prospect books a discovery call through a company website, the sales team often needs to manually:
- Create or update CRM records.
- Research the prospect's company.
- Assess alignment with the Ideal Customer Profile (ICP).
- Prioritize inbound opportunities.
- Prepare relevant context before the discovery call.

These repetitive activities can create operational inefficiencies, inconsistent qualification and incomplete CRM data.

## Proposed Solution

An automated inbound sales workflow that connects meeting bookings with CRM management, AI-assisted company research, rule-based ICP scoring and pre-meeting intelligence. The objective is to reduce manual operational work while enabling sales teams to focus on higher-value activities and prospect conversations.

## Solution Architecture

<img width="2172" height="724" alt="Inbound Meeting Workflow Infographic" src="https://github.com/user-attachments/assets/6149d7f8-239a-447b-9650-ce4dfc56a2dd" />

The solution follows an Input → Process → Output model:
- **Input:** An inbound discovery call booking.
- **Process:** Data validation, CRM integration,
  company enrichment and lead qualification.
- **Output:** An updated CRM contact, ICP assessment
  and actionable pre-meeting briefing.

## Expected Business Value

| Business Area | Expected Outcome |
|---|---|
| Operational efficiency | Reduced manual data entry and company research |
| CRM data quality | More structured and consistent contact records |
| Lead qualification | Standardized ICP scoring and prioritization |
| Sales productivity | Better preparation before discovery calls |
| Cost efficiency | Reduced redundant AI research through company-level caching |
| Exception management | Manual review of incomplete or unqualified data |

## Technology Stack

| Tool | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Calendly | Inbound meeting booking |
| Gmail | Booking notifications and sales briefings |
| HubSpot | CRM management and ICP score storage |
| Google Sheets | Company enrichment cache and review tracking |
| LLM | AI-assisted company research |
| SerpAPI | Public web research |
| JavaScript | Data transformation, validation and scoring |

## Workflow Implementation

The workflow is organized into five functional stages.

### 1. Inbound Lead Intake

- Capture Calendly booking notifications through Gmail.
- Extract and structure prospect and meeting information.
- Validate required booking fields.
- Route incomplete bookings to manual review.

### 2. CRM Integration

- Create or update HubSpot contacts using email as the unique identifier.
- Record inbound lead source and meeting information.
- Support associated booking notes when available.

### 3. AI-Powered Company Enrichment

- Identify company domains from business email addresses.
- Check existing company profiles in Google Sheets.
- Reuse cached enrichment data when available.
- Research new companies using an AI agent and web search.
- Normalize research results into a structured format.
- Store enrichment results for future reuse.

Personal-email bookings are designed to bypass company enrichment and enter a separate review process.

### 4. ICP Scoring and Lead Qualification (Configurable)

The workflow applies a deterministic, rule-based scoring model to assess company fit against a sample B2B Ideal Customer Profile.

| Qualification Signal | Maximum Points |
|---|---:|
| Company size | 25 |
| Industry alignment | 25 |
| Enterprise sales motion | 25 |
| Geographic alignment | 10 |
| Funding and growth signals | 15 |
| **Total** | **100** |

Leads are classified into three ICP tiers:

| ICP Score | Fit Tier |
|---|---|
| 70–100 | High |
| 40–69 | Medium |
| 0–39 | Low |

The calculated score is written back to HubSpot. The scoring rationale is included in the meeting briefing to support transparent qualification. The scoring criteria are illustrative and can be adapted to different business models, target markets and sales strategies.

### 5. Sales Meeting Intelligence

The workflow generates a structured pre-meeting briefing containing:

- Prospect and meeting details.
- Company profile and industry.
- Company size, geography and funding information.
- ICP score and qualification tier.
- Scoring rationale.
- Meeting preparation checklist.

The briefing is designed to provide the sales team with relevant context before the discovery call.

## n8n Workflow

### Workflow Screenshots

<img width="926" alt="Inbound booking workflow"
src="https://github.com/user-attachments/assets/283adfe0-95bf-452e-82df-f19950fca7b9" />

<img width="1099" alt="Workflow implementation"
src="https://github.com/user-attachments/assets/a353d7b4-19d9-4e47-851f-871c6e3c5f70" />

<img width="877" alt="Workflow details"
src="https://github.com/user-attachments/assets/d6b0e262-9da9-4fd1-8c93-493bddc517fe" />

## Design and Reliability Considerations

The workflow incorporates several design decisions to support operational reliability and maintainability.

| Design Decision | Rationale |
|---|---|
| Company-domain caching | Avoid repeated company research |
| Sequential processing | Reduce API rate-limit pressure |
| Structured AI output | Maintain consistent downstream data |
| Email-based CRM upsert | Reduce duplicate contact creation |
| Rule-based ICP scoring | Ensure transparent qualification logic |
| Manual review paths | Support human oversight of exceptions |
| Personal-email handling | Avoid unreliable company identification |

## Success Metrics

The following KPIs could be used to evaluate the workflow in a live sales environment:

- Average lead processing time.
- Manual research time per inbound booking.
- CRM data completeness.
- Company enrichment success rate.
- Cache hit rate.
- Cost per enriched lead.
- Percentage of bookings requiring manual review.
- Discovery-to-qualified-opportunity conversion rate.

These are proposed evaluation metrics rather than measured production results.

## Technical Documentation

### Workflow File

Import the following file into n8n: `workflows/booking-intake-calendar-to-hubspot.json`
The workflow export has been sanitized for public sharing.

### Required Credentials

Import the inactive workflow and select your own Gmail, HubSpot, Google Sheets, OpenAI and SerpAPI credentials in n8n. The independent verification request uses a separate HTTP Query Auth credential for SerpAPI. Keep secret values in the credential manager.

### Configuration

| Setting | Where to configure it |
|---|---|
| `sales@example.invalid` | Choose an internal test recipient in all four Gmail send nodes. |
| `YOUR_HUBSPOT_PORTAL_ID` | Set the portal ID in both HTML templates and check the regional HubSpot host. |
| `YOUR_SPREADSHEET_ID` | Select the spreadsheet in all three Google Sheets nodes. |
| `YOUR_CACHE_TAB_ID` | Select the same company research tab for lookup and save. |
| `YOUR_PRIVATE_BOOKINGS_TAB_ID` | Select the personal booking log. Keep only the eight mappings listed below. |
| `YOUR_BOOKING_REGISTRY_ID` | Select the same n8n Data Table in all six registry nodes. |

Set your display timezone if it differs from Europe/Paris. Connect your own central error workflow before live use. The export excludes the original error workflow reference, instance identifiers and pinned email.

### Booking registry

Create a Data Table named `booking_registry`. Use the following columns in addition to the system-managed fields.

| Type | Columns |
|---|---|
| string | `deduplication_key`, `calendly_event_id`, `gmail_message_id`, `deduplication_source`, `processing_status`, `execution_id`, `hubspot_contact_id`, `error_message`, `failed_node`, `booking_outcome`, `company_domain`, `icp_tier`, `cache_write_status` |
| dateTime | `started_at`, `completed_at`, `last_failed_at`, `last_retry_at` |
| number | `icp_score`, `processing_duration_seconds` |
| boolean | `cache_hit` |

For the personal booking log, map `logged_at`, `booking_event_id`, `hubspot_contact_id`, `meeting_start`, `enrichment_status`, `skip_reason`, `review_status` and `reported_in_digest`. Remove any unused mappings after selecting the tab.

## Google Sheets Cache

Use `company_domain` as the dedupe key.
Recommended columns:

```text
company_domain
enrichment_status
enriched_company_name
website
industry
employee_count
employee_range
country
city
business_model
sells_to_enterprise
funding_stage
company_linkedin_url
technologies
source_urls
confidence
enrichment_source
enrichment_error
last_enriched_at
enrichment_snapshot
```
Array-like values such as `technologies` and `source_urls` are saved as readable text in Google Sheets.


### HubSpot Configuration

Create a numeric **company** property named `icp_score`. The contact holds booking details and enrichment status.

Confirm that the required booking-related contact properties are also available.
Update the relevant HTTP Request nodes if your HubSpot property names differ.


### Installation

1. Open n8n and create a new workflow.
2. Import the workflow JSON file.
3. Reconnect all required credentials.
4. Replace configuration placeholders.
5. Configure Google Sheets and HubSpot properties.
6. Test with sample Calendly booking notifications.
7. Validate CRM updates and enrichment results.
8. Verify ICP scoring and meeting briefing delivery.
9. Test exception-handling paths before activation.

## Future Improvements

- Configurable ICP scoring criteria.
- Scheduled refresh for stale cache entries.
- Centralized error monitoring and retry mechanisms.
- Sales performance and automation reporting.
- Automated lead routing based on ICP fit.
- Integration with downstream sales follow-up workflows.

## Privacy and Data Security

The repository is intended to contain sanitized workflow configuration only. Live credentials, API keys, OAuth tokens, private customer information and production execution data should not be committed to the repository.
