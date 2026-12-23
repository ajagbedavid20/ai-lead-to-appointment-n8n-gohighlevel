# AI Lead-to-Appointment System: n8n + GoHighLevel

Proof of work by David Ajagbe, CRM and Marketing Automation Specialist.

## Problem
New leads from forms, ads, calls or outreach tools can wait too long for follow-up, enter the CRM with duplicate contacts, miss pipeline stages, or fail to receive a clear appointment booking path.

## Solution
This self-hosted n8n automation receives new lead data, cleans and validates it, checks whether the contact already exists in GoHighLevel, creates or updates the contact and opportunity, runs AI lead qualification, prepares qualified or unqualified follow-up, sends booking links/messages, and logs booked appointments back to the correct GoHighLevel pipeline stage.

## Workflow architecture
1. Receive new lead through webhook/intake.
2. Clean, standardize and validate lead data.
3. Search GoHighLevel for existing contact.
4. Create new contact or update existing contact.
5. Prepare lead data for AI qualification.
6. Parse AI qualification result and route by qualification status.
7. Search/create/update GoHighLevel opportunity.
8. Prepare and send qualified follow-up, booking message and booking link.
9. Handle unqualified leads with tags, logs and appropriate follow-up.
10. Receive appointment-booked webhook.
11. Search appointment opportunity, update pipeline stage to booked, send confirmation and log appointment.
12. Log invalid, missing or unqualified leads for human review where needed.

## Additional webhook workflow
The second screenshot shows webhook-based lead intake, lead qualification, availability checking and appointment booking flows connected to GoHighLevel through HTTP/API nodes, with success and error responses for missing phone/email, missing contact ID, GHL errors and booking failures.

## Tools used
- n8n self-hosted workflows
- GoHighLevel CRM, pipelines, opportunities, tags and calendars
- Webhooks and HTTP/API requests
- AI lead qualification
- Conditional routing, validation, logging and error handling

## Screenshots
![AI Lead-to-Appointment n8n + GoHighLevel workflow](screenshots/ai-lead-to-appointment-n8n-ghl-workflow.jpg)

![n8n GoHighLevel webhook lead intake and booking workflow](screenshots/n8n-ghl-webhook-lead-intake-booking-workflow.jpg)

## Privacy note
This repository contains sanitized screenshots and architecture notes only. Client credentials, API keys, webhook secrets, private contact data and live account access are intentionally excluded.
