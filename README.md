# From Calendly booking to sales discovery

**Sales operations case study · Personal portfolio project · n8n and HubSpot**

I built a workflow to answer a question a sales rep faces before every inbound call. **What do we already know about this account, and what should I ask the person who booked?**

[View the workflow diagram](assets/booking-to-discovery.svg) · [Explore the n8n export](workflows/booking-intake-calendar-to-hubspot.json) · [Setup](#technical-documentation) · [Limitations](#existing-limitations)

## The business problem

A prospect books 30 minutes and writes “We’d like to learn more.” The rep still has to look up the company, check HubSpot for prior activity and decide how to open the call. If a colleague at the same company books next week, another rep may repeat the research. A sparse public profile can also make a promising account look like a poor fit.

I designed the workflow around two decisions. **What can the team reuse across an account?** Company research and fit criteria. **What needs to stay specific to each meeting?** The prospect’s words, the meeting note and the questions the rep wants to ask.

## Workflow at a glance

![A booking goes through screening and duplicate checks before CRM entry. Personal addresses go to follow-up, uncertain company matches go to human review, and verified accounts receive a score and a sales briefing.](assets/booking-to-discovery.svg)

## What changes for the team

| Team | Decision | What the workflow provides |
|---|---|---|
| Sales development | Who needs a follow-up? | Personal email bookings stay visible for follow-up. The rep can ask for a company name without assigning a speculative score. |
| Account executives | How should I open discovery? | One email brings together the prospect’s note, meeting time, company context, qualification gaps and a link to the CRM record. |
| Revenue operations | Which information belongs to the account? | HubSpot holds the ICP score on the company. Individual contacts and booking notes preserve each conversation. |
| GTM leadership | Are the qualification rules excluding a segment? | The scoring breakdown and review outcomes give the team a starting point for auditing assumptions about company size, geography and funding. |

## A worked example

*Illustrative scenario using a fictional B2B software company.*

A prospect at a French software vendor asks about compliance support. Research confirms the company sells to enterprises and raised a Series A. The team cannot verify headcount.

| Scoring signal | Points |
|---|---:|
| Software industry | 25 |
| Verified enterprise customers | 25 |
| France is a target market | 10 |
| Series A funding | 15 |
| Unconfirmed headcount | 0 |
| **Provisional fit** | **75/100 · High** |

The rep has a reason to prepare for an enterprise sales conversation. Buying urgency remains unknown. I would open with **“What prompted you to look at compliance support now?”** If a customer request is driving the conversation, I would ask who handles those requests today, how large the team is and whether a deadline is approaching.

When a second contact books from the same domain within 30 days, a valid cache entry lets the workflow reuse company research. The second rep still gets the new prospect’s own booking note.

## What I learned from testing

During a demo, an earlier manual-review email made a successful booking look like a failed company match. I traced the run through the quality check and briefing branch and found that pinned test data had confused the comparison. I now check the booking ID and execution path together when investigating a notification.

I also confirmed that HubSpot returned a formatted note with the meeting converted to Paris time. In isolated checks, a valid research snapshot passed, while an expired snapshot and a mismatched website were rejected. These checks cover selected paths. A clean import and full production run remain unverified.

## Existing limitations

| Limitation | Business consequence | How I would manage it |
|---|---|---|
| The booking email gives limited evidence of intent and identity. | A valid Calendly message can contain an unverified invitee address. | Confirm stakeholder identity and buying context during discovery. |
| Public information varies across companies. | Private or early-stage firms can lose points because data is missing. | Show gaps to reps and sample low-scoring accounts before using the score for routing. |
| The model uses fixed weights and target countries. | A high fit score does not predict conversion. | Compare scores with qualified opportunities by segment before changing priorities. |
| Cached research can be up to 30 days old. | Hiring or funding changes can take time to appear. | Refresh time-sensitive facts before a strategic call. |
| A run can fail after writing a note or sending an email. | A retry can repeat an action. | Check HubSpot and sent mail before approving a retry. Add per-action checkpoints before scaling. |

## How I would measure impact

I would pilot this with one sales team and compare similar bookings before and after rollout. The project has no measured time savings or conversion uplift yet.

| Question | Measure | Evidence needed |
|---|---|---|
| Do reps spend less time preparing? | Median minutes of active preparation per meeting | Rep time samples before and after rollout. Workflow runtime measures a different activity. |
| How often can the team reuse research? | Cache hits divided by business bookings with a recorded cache decision | Booking registry |
| Where does research need human help? | Business bookings routed to review divided by completed business bookings | Registry outcomes and a sample of review reasons |
| Does fit align with pipeline quality? | Share of held discovery calls that become qualified opportunities within 30 days, by fit tier | Meeting attendance and opportunity outcomes joined to CRM accounts |

---

## Implementation guide

### Canvas guide

The [n8n export](workflows/booking-intake-calendar-to-hubspot.json) contains **48 functional nodes and 15 sticky notes**. Start with the overview, follow the 13 numbered sections and use the security note to review deployment considerations.

| Canvas notes | What to inspect |
|---|---|
| 01–02 · Intake and retries | Gmail sender checks, Paris time conversion, Calendly event UUID and Gmail message ID fallback |
| 03–04 · Contact and personal email | Contact upsert, meeting note and the personal address follow-up path |
| 05–08 · Research and verification | Google Sheets cache, OpenAI research, separate SerpAPI evidence check and versioned cache writes |
| 09–10 · Qualification | Deterministic JavaScript scoring, company property updates and HubSpot associations |
| 11–12 · Sales handoff | Discovery questions and qualification gaps for sales, or a review alert when evidence is insufficient |
| 13 · Monitoring | Booking outcome, duration, cache usage and execution tracking |

### Booking and account data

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

## Deployment and privacy

The public export is inactive. It excludes credentials, pinned Gmail content, live recipients and account-specific resource IDs. Keep connected exports and execution data out of Git.

- Sender screening cannot establish that an invitee owns the submitted address.
- Restrict access to the registry and spreadsheets. Review execution retention before using real booking data.
- The separate error workflow is outside this export. Check existing notes and notifications before approving a retry. Partial failures can cause duplicate writes.
- Use synthetic data when sharing screenshots or test results.
