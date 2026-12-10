# Client Document Tracker

I'm building this so a small accounting team can see which documents have come in, who's reviewing each one, and what's due next.

I've set up a SharePoint list with 15 sample records. For example, the quarterly tax form from Northstar Logistics is marked `Missing info`. The reviewer can see from the notes that they need to follow up about a missing signature.

[SharePoint screenshot](screenshots/Screenshot%202026-12-09%20161407.png) · [Sample data](sharepoint/sample-data.csv) · [List schema](sharepoint/list-schema.md)

## What's next

- **Power Apps** for adding records, searching by client, and filtering by status.
- **Power Automate** to email reviewers through Outlook, send daily overdue reminders, and record completion dates.
- **Power BI** to show how many documents arrive each week, how many are overdue, and how long reviews take.

## Decisions

### SharePoint and Power Apps

I chose **SharePoint** over Excel because each document gets its own list item and I can assign it to a reviewer. Both use standard connectors included with eligible Microsoft 365 plans. Full Dataverse generally needs [premium licensing][licensing], and one list covers what I need.

I'll use `Filter` and `StartsWith` on the client name to let SharePoint search the whole list. Without [delegation][delegation], the Power Apps gallery can silently miss a match in row 501. Raising the local limit from 500 to 2,000 just moves the problem to row 2,001.

Choice fields keep status and document type consistent, and a Person field gives me the reviewer's email. I use dates to calculate review time and text for names and notes.

### Power Automate

**Automated flows** will handle new records and status changes. A scheduled flow will check for overdue items each morning. I'd use an instant flow if a reviewer wanted a button to resend a reminder.

The [trigger condition][trigger] for the **completion date** will check that the status is `Done` and `Completed` is blank. Once the flow fills in the date, its own update won't start another run.

I'll put the main steps in a `Try` scope and use [Configure run after][errors] to start `Catch` if `Try` fails or times out. `Catch` will log the item ID and alert me without including client details.

A **co-owner** can maintain the flow if I leave the team. Before my account closes, we'd also need to switch any SharePoint and Outlook connections tied to it and test the flow again.

### Accessibility, privacy, and deployment

For **Section 508**, I'll give controls meaningful `AccessibleLabel` values and run the [Accessibility checker][checker] in Power Apps Studio. I'll also test finding and editing a record with just a keyboard, then repeat it with a screen reader.

**Personally identifiable information (PII)** can identify someone on its own or when combined with other details. That's why I use fictional clients and keep actual tax forms out of the repo.

Microsoft's **Government Community Cloud (GCC)** is for eligible government organizations and contractors. Since [features and connectors][gcc] can differ from commercial Microsoft 365, I'd check that the flows work in the agency's environment.

A **Power Platform solution** will let me move the app and flows together. I'd build in Dev, check changes with sample data in Test, and release them to users in Prod. I'd set up a separate SharePoint list in each environment to keep test records out of Prod.

## Try the sample data

Create a SharePoint list using the [schema](sharepoint/list-schema.md). When you copy in the [sample rows](sharepoint/sample-data.csv), match `Document` in the CSV to `Title` in the schema. Choose your own test account for `Assigned to`.

Filter by `Done` and you'll see **5 of the 15 records**. Those reviews took 3, 5, 2, 4, and 5 calendar days, for an average of **3.8 days**.

[licensing]: https://learn.microsoft.com/en-us/power-platform/admin/pricing-billing-skus
[delegation]: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections/connection-sharepoint-online#power-apps-delegable-functions-and-operations-for-sharepoint
[trigger]: https://learn.microsoft.com/en-us/power-automate/customize-triggers
[errors]: https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling
[checker]: https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessibility-checker
[gcc]: https://learn.microsoft.com/en-us/power-platform/admin/powerapps-us-government
