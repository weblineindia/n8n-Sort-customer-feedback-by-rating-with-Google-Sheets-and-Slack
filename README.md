## Quick Overview

This workflow manually runs to read feedback from a Google Sheets spreadsheet, processes only rows marked as new, routes them by rating, appends positive testimonials to a separate sheet, notifies a Slack support channel for negative reviews, and then marks each handled row as **Processed**.

## How it works

1. Runs when you manually execute the workflow.
2. Reads feedback rows from a Google Sheets worksheet and keeps only entries whose **Status** is set to **"new"**.
3. Routes each entry by rating into positive (≥4), neutral (=3), or negative (≤2) paths.
4. Appends positive feedback (name, email, rating, feedback) to a testimonials worksheet in Google Sheets and then updates the original row’s **Status** to **"Processed"**.
5. For neutral feedback, updates the original Google Sheets row’s **Status** to **"Processed"**.
6. For negative feedback, formats a message and posts the review details to a Slack support channel, then updates the original Google Sheets row’s **Status** to **"Processed"**.

## Requirements to Use This Workflow

- [**n8n account** (Self-hosted or Cloud)](https://n8n.partnerlinks.io/om1efg2qgvwi)
- **Google Sheets** account with read/write access to the feedback and testimonials spreadsheets
- **Slack** workspace with OAuth credentials for support notifications
- A Google Sheets spreadsheet containing feedback records with the required columns
- Basic understanding of **n8n workflows** for customization and deployment

## Setup

1. Create Google Sheets service account credentials in n8n (Google Sheets node) and share the target spreadsheet with the service account email.
2. Ensure your Google Sheets file has a source worksheet (for example, **"feedback"**) with columns **Name**, **Email**, **Feedback**, **Rating**, and **Status**, and a destination testimonials worksheet (for example, **"testimoniels"**).
3. Add Slack OAuth credentials in n8n and select the support channel to receive negative feedback notifications.
4. Update the spreadsheet ID, worksheet names, and channel selection in the Google Sheets and Slack steps to match your environment, and make sure **Status** values use **"new"** for unprocessed rows.

## Need Help?

If you need assistance setting up this workflow, customizing it for your feedback management process, or building advanced automation, our team at **WeblineIndia** is here to help.

We can assist you with:

- Workflow setup and customization
- Google Sheets and Slack integrations
- Customer feedback and testimonial automation
- Business process automation
- Enterprise workflow optimization
- Custom n8n workflow development
- Scalable automation solutions

**Useful Resources:**

- **Contact Us:** https://www.weblineindia.com/contact-us.html
- **n8n Automation Services:** https://www.weblineindia.com/n8n-automation/
- **Process Automation Solutions:** https://www.weblineindia.com/process-automation-solutions.html
- **Hire n8n Developers:** https://www.weblineindia.com/hire-n8n-developers/

Our experts can help you build, customize, and scale intelligent automation workflows tailored to your business requirements.
