# Lead intake workflow in n8n: form to CRM with hot-lead follow-up

An n8n workflow that takes a lead from a web form, cleans and scores it, saves it to a CRM table, and creates a follow-up task when the lead is worth calling today.

![Workflow](screenshots/workflow.png)

## How it works

1. **New lead form**: an n8n form asks for name, email, company, monthly budget and what the person needs.
2. **Clean and score lead**: trims the text, lower-cases the email, converts the budget to a number and sets the priority. A budget of 1,000 USD or more is **Hot**, anything else is **Normal**.
3. **Save lead to CRM**: every lead is written to the `Leads` table.
4. **Hot lead?**: hot leads get a row in the `Follow-up tasks` table ("Call ... today", with the budget and a due time). Normal leads end there.

![Data tables](screenshots/data-tables.png)

## Set it up

1. In n8n, create two data tables:
   - `Leads` with columns `name`, `email`, `company`, `message`, `priority`, `received_at` (text) and `budget` (number).
   - `Follow-up tasks` with columns `lead_name`, `lead_email`, `task`, `due`, `status` (text).
2. Create a new workflow and choose **Import from File**, then pick `lead-intake-workflow.json`.
3. Open the two data table nodes (**Save lead to CRM** and **Create urgent task**) and select the tables you created. The table references are left empty in the file because table IDs differ per n8n instance.
4. Activate the workflow and open the form URL shown on the **New lead form** node.

Built and tested on a self-hosted n8n 1.123.

## About this demo

- The leads in the screenshots are fictional.
- The CRM here is n8n's built-in data tables, so the workflow runs without any external account. For real use the two table nodes are replaced with the CRM in question (HubSpot, Pipedrive, Airtable, Google Sheets).
- The workflow does not send a notification. A hot lead creates a task; an email or Slack message can be added after **Create urgent task**.
- The scoring rule is a single budget threshold, set in **Clean and score lead**.
