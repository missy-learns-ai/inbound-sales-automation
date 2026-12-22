# Inbound Sales Intelligence

A Calendly booking arrives in Gmail. This n8n workflow updates the HubSpot contact, logs the meeting and prepares a discovery briefing for sales. For business emails, it checks the company domain, reuses recent research when available and calculates a company-level fit score.

[Workflow JSON](workflows/booking-intake-calendar-to-hubspot.json) · [Canvas guide](#canvas-guide) · [Setup](#technical-documentation) · [Test scenarios](#test-scenarios)

## Workflow at a glance

The diagram summarizes six milestones. A business booking with a valid cache entry skips the AI research step.

```mermaid
flowchart TD
    A["1 · Screen and validate the booking"] --> B["2 · Check duplicates and approved retries"]
    A -->|Invalid booking details| R["Manual review"]
    B -->|New or approved| C["3 · Update the contact and log the meeting"]
    C -->|Personal email| P["Log for follow-up and notify sales"]
    C -->|Business email| D{"Valid research cache?"}
    D -->|No| E["4 · Research and verify the company"]
    E -->|Insufficient evidence| R
    E -->|Verified| F["5 · Score fit and enrich the company"]
    D -->|Yes| F
    F --> G["6 · Send the briefing and record completion"]
    classDef core fill:#12314b,color:#fff,stroke:#12314b
    classDef review fill:#fff7ed,color:#92400e,stroke:#d97706
    classDef success fill:#dcfce7,color:#14532d,stroke:#16a34a
    class A,B,C,E,F core
    class P,R review
    class G success
```

Messages that fail sender screening stop before parsing. Existing bookings stop unless a retry is approved.

## Canvas guide

The [n8n export](workflows/booking-intake-calendar-to-hubspot.json) contains **48 functional nodes and 15 sticky notes**. Start with the overview, follow the 13 numbered sections and use the security note to review deployment considerations.

| Canvas notes | What to inspect |
|---|---|
| 01–02 · Intake and retries | Gmail sender checks, Paris time conversion, Calendly event UUID and Gmail message ID fallback |
| 03–04 · Contact and personal email | Contact upsert, meeting note and the personal address follow-up path |
| 05–08 · Research and verification | Google Sheets cache, OpenAI research, separate SerpAPI evidence check and versioned cache writes |
| 09–10 · Qualification | Deterministic JavaScript scoring, company property updates and HubSpot associations |
| 11–12 · Sales handoff | Discovery questions and qualification gaps for sales, or a review alert when evidence is insufficient |
| 13 · Monitoring | Booking outcome, duration, cache usage and execution tracking |

### Why separate bookings from companies?

Two people at the same company can book separate meetings. Each booking needs its own contact context and meeting note. Both can reuse one company research snapshot. The registry tracks booking identity, while the cache uses the business domain and expires after 30 days.

### How the score works

The research agent receives the business domain as its only dynamic booking input. A separate search checks company identity. Fresh research must pass the mandatory checks and reach **80/100 research quality** before scoring. The **ICP score** measures fit against the following configurable sales criteria.

| Criterion | Maximum points |
|---|---:|
| Company size | 25 |
| Industry alignment | 25 |
| Direct enterprise sales | 25 |
| Target geography | 10 |
| Funding stage | 15 |
| **Total** | **100** |

High fit starts at 70, medium at 40 and low covers 0–39. Unverified headcount and enterprise sales earn zero points. The briefing highlights missing information so a rep can qualify it during discovery.

<details>
<summary>Earlier workflow screenshots</summary>

<img width="926" alt="Inbound booking workflow"
src="https://github.com/user-attachments/assets/283adfe0-95bf-452e-82df-f19950fca7b9" />

<img width="1099" alt="Workflow implementation"
src="https://github.com/user-attachments/assets/a353d7b4-19d9-4e47-851f-871c6e3c5f70" />

<img width="877" alt="Workflow details"
src="https://github.com/user-attachments/assets/d6b0e262-9da9-4fd1-8c93-493bddc517fe" />

</details>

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

### Google Sheets Cache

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

Check the contact properties for booking event ID, meeting start, booking notes, email type, qualification status and enrichment status. Match dropdown values to the internal options in your HubSpot account.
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

## Test scenarios

Use synthetic bookings and a test mailbox. These are expected outcomes for a configured import.

| Scenario | Expected outcome |
|---|---|
| New business booking with sufficient evidence | Contact, note, company score and sales briefing |
| Different booking at the same domain within 30 days | Reuse a valid snapshot and keep the new booking details |
| Replayed event without retry approval | Stop before creating another note or briefing |
| Personal email address | Log for follow-up and skip research and scoring |
| Company identity cannot be verified | Send a review alert and skip scoring |
| Cache lookup fails | Attempt fresh research |

## Privacy and operational limits

The public export is inactive. It excludes credentials, pinned Gmail content, live recipients and account-specific resource IDs. Keep connected exports and execution data out of Git.

- Sender screening cannot establish that an invitee owns the submitted address.
- Restrict access to the registry and spreadsheets. Review execution retention before using real booking data.
- The separate error workflow is outside this export. Check existing notes and notifications before approving a retry. Partial failures can cause duplicate writes.
- The registry can support reporting on processing time, cache hits and review rates. No measured performance claims are made here.
