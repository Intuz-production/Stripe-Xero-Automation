# Sync Stripe refunds to Xero and send dispute alerts with Slack

An n8n workflow that syncs successful Stripe refunds to Xero as manual journals using country-based mappings and sends Slack alerts for duplicates, disputes, and sync failures.

**Import this workflow:** [n8n.io template](https://n8n.io/workflows/22206-sync-stripe-refunds-to-xero-and-send-dispute-alerts-with-slack/) · [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Sync Stripe refunds to Xero and send dispute alerts with Slack workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow listens for Stripe refund and dispute events, posts succeeded refunds to Xero as manual journals using a country-based mapping table, and sends Slack alerts for duplicates, disputes, and refund-sync failures.

## How it works

1. Triggers when Stripe sends a `charge.refunded` event and extracts the refund details from the webhook payload.
2. Stops processing unless the refund status is `succeeded`, then fetches the related Stripe charge and invoice.
3. Looks up the customer’s invoice country in an n8n Data Table and maps it to the correct Xero tenant ID plus clearing and revenue account codes.
4. Retrieves recent Xero manual journals and checks whether a journal narration already contains the Stripe refund ID.
5. If a duplicate is detected, posts a Slack message and skips posting anything to Xero.
6. If no duplicate is found, creates and posts a POSTED Xero manual journal that debits the revenue account and credits the clearing account for the refund amount.
7. Separately, triggers on Stripe `charge.dispute.created`, fetches the disputed charge details, and posts a Slack alert containing the dispute amount, customer, reason, evidence deadline, and Stripe dashboard link.
8. If any step in the refund sync path fails, posts the failing step and error details to Slack via an error workflow trigger.

## Setup

1. Create and connect credentials for Stripe (API key), Xero (OAuth2 connection to your organisation), and Slack (access to your target channel).
2. Replace `REPLACE_WITH_YOUR_N8N_DATA_TABLE_ID` with your n8n Data Table ID and populate the table with columns `country`, `xero_tenant_id`, `revenue_account`, and `clearing_account` (one row per country code you sell to).
3. Update the Slack channel in the Slack steps (for duplicate refund alerts, dispute alerts, and failure alerts) to the channel you want to notify.

## FAQ

**What triggers the workflow?**  
The workflow triggers on Stripe refund (`charge.refunded`) and dispute (`charge.dispute.created`) events.

**How does the workflow handle duplicate refunds?**  
It checks recent Xero manual journals for existing refund IDs and sends a Slack alert if a duplicate is detected, skipping posting to Xero.

**What integrations are required to set up this workflow?**  
You need credentials for Stripe (API key), Xero (OAuth2), and Slack (channel access), plus an n8n Data Table for country-based mappings.

## Related n8n templates from Intuz

- [Collect Xero invoice payments with Stripe Payment Links via WhatsApp](https://github.com/Intuz-production/Xero-Invoice-Payment-Automation)
- [Send tiered overdue invoice reminders with Xero, Gmail, Slack, and Google Sheets](https://github.com/Intuz-production/Automate-Overdue-Payments)
- [Automate QuickBooks sales receipts & customer creation from Stripe payments](https://github.com/Intuz-production/Stripe-to-QuickBooks-automation)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
