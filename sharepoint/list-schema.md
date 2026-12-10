# SharePoint List Schema — Client Document Tracker

## Overview

| Setting | Value |
| --- | --- |
| List name | `Doc Tracker` |
| Platform | SharePoint Online (Microsoft 365) |
| Site type | Communication site |
| Purpose | Track incoming client documents, review assignments, deadlines, and completion status |
| Data source consumers | Power Apps, Power Automate, Power BI |
| Data classification | Fictional demonstration data only |

Each list item represents one document tracking record. The list stores document metadata, not actual client documents.

## Column definitions

The following table describes the intended configuration. Verify the required-field settings, defaults, and column types against the actual SharePoint list before deployment.

| Display name | SharePoint column type | Required | Default | Configuration / purpose |
| --- | --- | --- | --- | --- |
| Title | Single line of text | Yes | None | Document name; use SharePoint's built-in Title column. |
| Client | Single line of text | Yes | None | Fictional client or organization name. |
| Doc-Type | Choice | Yes | None | Single selection; Invoice, Tax Form, Contract, Other; disable fill-in choices. |
| Received | Date and time | Yes | None | Date only; date the document was received. |
| Status | Choice | Yes | Received | Single selection; Received, In review, Missing info, Done; disable fill-in choices. |
| Assigned to | Person or Group | No | None | People only; single selection; responsible reviewer. Use an authorized test account for demonstration emails. |
| Due | Date and time | No | None | Date only; deadline for reviewing the document. |
| Notes | Multiple lines of text | No | None | Plain text; non-sensitive review notes. |
| Completed | Date and time | No | None | Date only; populated when Status becomes Done. Leave blank for new records. |

## Choice values

### Doc-Type

| Value | Meaning |
| --- | --- |
| Invoice | Billing or payment document |
| Tax Form | Tax-related form |
| Contract | Agreement or contractual document |
| Other | Any document that does not fit the other categories |

### Status

| Value | Meaning |
| --- | --- |
| Received | Document has been logged and is awaiting review. |
| In review | A reviewer is processing the document. |
| Missing info | Additional information is needed to continue. |
| Done | Review is complete. |

Default status: `Received`.

## Business rules

- A new record must include Title, Client, Doc-Type, Received, and Status.
- When provided, Due must not be earlier than Received.
- An item is overdue when Due is populated, Due is earlier than today's date in the configured business time zone, and Status is not Done.
- When Status becomes Done and Completed is blank, the planned completion flow sets Completed to the current business date. A completed date must not precede Received.
- Completed is blank for active records. If reopening completed records is supported later, define how the completion date is reset or retained before implementing that transition.
- New-item and overdue notifications use the assigned reviewer's email. If no reviewer is assigned, use an approved fallback address or skip the notification and log the missing assignment.

These are intended business rules; cross-field validation and completion logic must be implemented and tested in the app, list validation, or automation as appropriate. They are not enforced merely by creating the columns.

## Integration mapping

| Component | Fields / behavior |
| --- | --- |
| Power Apps | Browse, search by Client or Title, filter by Status, create and edit records. |
| Power Automate | New-item notification: Title, Client, Doc-Type, Assigned to, Due. |
| Power Automate | Daily overdue reminder: Due, Status, Assigned to. |
| Power Automate | Completion tracking: Status and Completed. |
| Power BI | Document counts by Status, weekly intake by Received, overdue count by Due and Status, and average completion time using Received and Completed. |

## Built-in SharePoint fields

SharePoint also provides system-managed fields such as `ID`, `Created`, `Created By`, `Modified`, and `Modified By`. Use ID to identify records uniquely; document titles and client names may repeat. The business Received date is separate from the system Created timestamp.

Display names in this document match the project design. SharePoint internal column names can differ, particularly for fields with spaces or punctuation. Verify actual internal names before writing OData filters or Power Automate trigger conditions; do not infer them from display names.

## Security and test data

- Use only synthetic client names and fictional document metadata in the portfolio dataset.
- Do not include real tax records, personal identifiers, credentials, email addresses, or tenant URLs in public repository exports or screenshots.
- Restrict list access to authorized users through SharePoint permissions. Hiding a field in Power Apps is not an access control.
- Keep sanitized sample records in `sharepoint/sample-data.csv`; reassign Person fields to valid test users after importing or recreating the records.

## Deployment notes

Create the list and configure the columns before connecting the canvas app, flows, and Power BI report. The Power Platform Solution does not automatically provision this SharePoint list or its records, so recreate the schema in each target environment and configure the connections accordingly.

