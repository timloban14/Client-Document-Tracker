# Client Document Tracker

A Microsoft Power Platform portfolio project for tracking incoming client documents, assigning responsibility, monitoring deadlines, and automating notifications. The project simulates an internal document intake and review process using fictional client records.

**Status:** In development. The SharePoint site and initial Doc Tracker list have been created; the application, flows, reporting, packaging, and testing are planned or pending verification.

## Architecture

| Component | Purpose |
| --- | --- |
| SharePoint Online | Central source of document tracking records |
| Power Apps (Canvas, Power Fx) | Browse, search, view, create, and edit records |
| Power Automate | New-item notifications, daily overdue reminders, and completion timestamps |
| Office 365 Outlook | Email delivery for notifications and reminders |
| Power BI (DAX) | Document counts by status and received week, overdue records, and average days to completion |
| Power Platform Solution | Package the app, flows, and deployment configuration |

Workflow: Document received → record created → assigned reviewer notified → status updated → reporting refreshed.

## Data model

SharePoint list: `Doc Tracker`

| Column | SharePoint type | Purpose |
| --- | --- | --- |
| Title | Single line of text | Document name |
| Client | Single line of text | Fictional client name |
| Doc-Type | Choice (single) | Invoice, Tax Form, Contract, Other |
| Received | Date and time (date only) | Date the document was received |
| Status | Choice (single) | Received (default), In review, Missing info, Done |
| Assigned to | Person (single) | Responsible reviewer |
| Due | Date and time (date only) | Review deadline |
| Notes | Multiple lines of text | Non-sensitive review notes |
| Completed | Date and time (date only) | Proposed completion date; blank until Done |

## Decisions

The following decisions describe the intended design; implementation and test results will be documented as the project progresses.

### Data and design

**1. SharePoint instead of Excel or Dataverse.** I chose SharePoint because typed list columns, item-level records, version history when enabled, and multi-user collaboration suit this small tracker better than a shared Excel workbook. SharePoint and Excel Online (Business) are standard connectors covered by qualifying Microsoft 365 Power Apps and Power Automate use rights; full Dataverse is generally premium and requires appropriate Power Apps and/or Power Automate licensing (with limited exceptions such as Dataverse for Teams or qualifying app-context rights). Dataverse offers richer relational modeling and granular security, but those features are not necessary for this prototype. [Licensing overview](https://learn.microsoft.com/en-us/power-platform/admin/pricing-billing-skus) · [SharePoint](https://learn.microsoft.com/en-us/connectors/sharepointonline/) · [Excel](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/) · [Dataverse](https://learn.microsoft.com/en-us/connectors/commondataserviceforapps/)

**2. Delegation and reliable gallery searches.** Delegation lets SharePoint evaluate Power Fx queries on the server; otherwise, Power Apps processes only the first 500 records by default (or the configured limit), potentially omitting matching records without a runtime error. The older maximum was 2,000, while current Microsoft documentation describes up to 10,000; I will verify my Studio setting rather than depend on raising it. I plan to use `Filter`, `LookUp`, `StartsWith` on plain text, supported equality and date comparisons, `And`/`Or`, and `Sort`/`SortByColumns` on supported simple columns, avoiding nondelegable SharePoint patterns such as `Search`, `Not`, and `Distinct` in gallery queries. [Delegation overview](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/delegation-overview) · [SharePoint-specific delegation table](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections/connection-sharepoint-online#power-apps-delegable-functions-and-operations-for-sharepoint)

**3. Typed columns instead of storing everything as text.** Choice columns enforce consistent document categories and statuses, while a single Person column identifies an organizational user and provides an email address for routing notifications. Date fields support deadlines and completion metrics, while short text and multiline text are suitable for names and notes. The design keeps fields simple and uses supported subfields when filtering complex columns (for example, `Status.Value` with equality and `Assigned to` email or display name). [SharePoint data type mappings](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/connections/connection-sharepoint-online)

### Power Automate

**4. Choosing the right flow type.** Automated flows react to events, so I plan to use them for new-record notifications and completion-date updates. Scheduled flows run at a fixed interval, making them appropriate for daily overdue reminders; instant flows require a manual action and could support an optional resend-reminder button. [Cloud flow types](https://learn.microsoft.com/en-us/power-automate/overview-cloud)

**5. Preventing recursive flow triggers.** The completion flow will run when an item is created or modified only if its Status is Done and Completed is blank, using a trigger condition rather than merely a condition inside the flow. After the flow fills Completed, its own update no longer satisfies the trigger condition, preventing a self-triggering loop; the separate new-item notification flow will use a create-only trigger. [Trigger conditions](https://learn.microsoft.com/en-us/power-automate/customize-triggers) · [Avoid infinite loops](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/avoid-anti-patterns)

**6. Handling errors and failed actions.** I plan to group primary actions in a Try scope and configure a Catch scope using Configure run after to run if Try fails or times out, so errors can be logged and an administrator notified without exposing sensitive content. Run-after settings can also handle skipped and successful actions, and a Finally scope can perform cleanup; unrecoverable errors should be marked as failed rather than silently treated as success. [Error handling and scopes](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling)

**7. Flow ownership and business continuity.** A flow has an owner, can have co-owners, and uses connector connections whose credentials and permissions may belong to different identities. If an employee leaves, a flow may become orphaned or fail when its SharePoint or Outlook connection is revoked, even if another owner exists. For production, I would assign appropriate co-owners, document and rebind connections during offboarding, and consider a supported service principal or approved service account with the required licenses and permissions. [Flow ownership](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/understand-access-to-flows) · [Orphaned flows](https://learn.microsoft.com/en-us/troubleshoot/power-platform/power-automate/flow-management/manage-orphan-flow-when-owner-leaves-org)

### Government-oriented design

**8. Section 508 accessibility.** The Revised Section 508 Standards incorporate WCAG 2.0 Level A and AA criteria for covered federal ICT, so I plan to set meaningful `AccessibleLabel` values, provide logical keyboard navigation and visible focus, use sufficient contrast, and communicate status through text rather than color alone. I will run the Power Apps Studio Accessibility checker, resolve applicable findings, and manually test the published app with a keyboard and a supported screen reader against the applicable Trusted Tester criteria. Passing the automated checker alone is not proof of Section 508 conformance. [Section 508 requirements](https://www.section508.gov/develop/applicability-conformance/) · [Accessible canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessible-apps) · [Accessibility checker](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/accessibility-checker) · [DHS Trusted Tester](https://www.section508.gov/test/trusted-tester/)

**9. PII and data protection.** Personally identifiable information (PII) is information that can identify an individual by itself or in combination with other data, such as a name linked to a personal email, Social Security number, or tax record. I will use synthetic client records and avoid uploading actual documents, personal identifiers, or real client details to GitHub, including screenshots, exports, and flow logs. A real deployment would require least-privilege access, appropriate retention and data-loss prevention policies, minimal data collection, and actual data-source permissions rather than relying on hidden app controls. [NIST PII definition](https://csrc.nist.gov/glossary/term/personally_identifiable_information)

**10. Government Community Cloud (GCC).** Microsoft GCC provides eligible U.S. government organizations and qualifying contractors with cloud services designed for public-sector security and compliance requirements, including government-specific data handling commitments. Compared with commercial Microsoft 365 and Power Platform, government offerings can have different service endpoints, connector availability, feature availability, and licensing; GCC High and DoD are distinct offerings with additional requirements. This prototype does not claim government-cloud deployment or authorization, and a real agency rollout would need to verify its specific cloud, policies, and approved connectors. [Office 365 GCC](https://learn.microsoft.com/en-us/office365/servicedescriptions/office-365-platform-service-description/office-365-us-government/gcc) · [Power Apps US Government](https://learn.microsoft.com/en-us/power-platform/admin/powerapps-us-government)

**11. Solutions and separate environments.** I plan to build the canvas app and solution-aware flows in one unmanaged Solution so components, dependencies, and versions can be exported and tracked together. In a production lifecycle, Dev is where changes are made, Test is where changes are validated with isolated data, and Prod is the live environment; managed solutions are generally deployed to Test and Prod, with environment variables and connection references providing environment-specific configuration. The SharePoint list must be provisioned separately, and the Power BI report will be stored separately rather than assuming the Solution ZIP packages the entire system. [ALM basics](https://learn.microsoft.com/en-us/power-platform/alm/basics-alm) · [Solution concepts](https://learn.microsoft.com/en-us/power-platform/alm/solution-concepts-alm/) · [SharePoint data source environment variables](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables-data-source-canvas-apps)

## Planned setup and deployment

1. Create the `Doc Tracker` SharePoint list using the data model above and populate it with the 15 fictional sample records; assign only an authorized test account for email testing.
2. In an authorized Power Platform environment with Dataverse provisioned and appropriate maker permissions, create the `ClientDocumentTracker` Solution. The use of a solution environment does not itself mean the app uses Dataverse as its business data source.
3. Create the canvas app and cloud flows inside the Solution; configure SharePoint site/list environment variables and the flow connection references, then publish the app.
4. Build the Power BI report from the SharePoint Online List connector and refresh it to verify the metrics. Sharing the report through the Power BI service may require additional licensing or eligible capacity.
5. Export the Solution, remove sensitive configuration values, and save the report and sanitized list schema/sample records separately. To recreate the project in another environment, provision the list first, import the Solution, bind the target environment settings and connections, and verify permissions and notifications before enabling flows.

## Testing checklist

- [ ] Create and edit a document in the canvas app; verify changes in SharePoint.
- [ ] Verify search and filters against records beyond the configured delegation limit; temporarily set the data row limit to 1 to expose nondelegable queries.
- [ ] Confirm a new record sends one notification to the intended reviewer.
- [ ] Confirm overdue reminders exclude completed items, blank due dates, and items due today (using the configured business time zone).
- [ ] Confirm marking an item Done fills Completed without a recursive flow run; verify error handling with a controlled failure.
- [ ] Confirm Power BI counts, weekly totals, overdue totals, and average calendar days from Received to Completed match source records after refresh.
- [ ] Run the Accessibility checker; manually test keyboard-only operation, screen-reader announcements, focus order, form errors, and contrast; document findings and retest fixes.
- [ ] Verify user permissions and inspect all exports for personal data, real account identifiers, secrets, and internal URLs before committing.

## Planned repository structure

| Path | Contents |
| --- | --- |
| `README.md` | Project overview and design decisions |
| `solution/` | Sanitized Solution export and optionally unpacked source |
| `sharepoint/` | List schema and synthetic sample data |
| `power-bi/` | Sanitized PBIX report or PBIP project |
| `screenshots/` | App, flow, and report screenshots |
| `docs/` | Deployment notes, test results, and accessibility findings |

## Scope and limitations

This is a portfolio prototype for document metadata tracking, not a production document repository or an authorized government system. Section 508 conformance, successful cross-environment deployment, and production security have not yet been verified. Licensing and feature availability must be checked against the target tenant, including any Power BI sharing requirements ([Power BI sharing prerequisites](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-share-dashboards)).

Technical references reviewed December 9, 2026.
