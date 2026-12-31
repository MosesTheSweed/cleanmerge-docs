# Getting started with CleanMerge

**Vendor:** Gary Wolff, doing business as Wolff Labs
**Product:** CleanMerge: Duplicate Ticket Merger for Jira & JSM
**Last updated:** December 31, 2026

CleanMerge finds duplicate tickets and service requests in Jira Cloud and Jira Service Management (JSM), copies their information into the ticket you keep, and closes the duplicates without deleting them.

## 1. Install CleanMerge

1. As a Jira administrator, install CleanMerge from the Atlassian Marketplace on your Jira Cloud site.
2. Review and approve the permissions CleanMerge requests. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md) for what each one does.
3. Open a project and select **CleanMerge** in the project sidebar. The page has four tabs: **Duplicate Queue**, **Merge History**, **Project Defaults**, and **Outage mode**.

There is no separate server, account, or API token to set up.

## 2. Set project defaults

Open **Project Defaults**, adjust the settings for that project, and select **Save defaults**.

| Setting | Default |
| --- | --- |
| Sensitivity | Medium |
| Link type | Duplicate (uses Relates if your site has no Duplicate link type) |
| Closing transition | Automatic: prefers Resolved, then Done, then Closed |
| Resolution | Duplicate |
| Comment copy | One combined comment per duplicate |
| Copy options | All on |
| Check new tickets for duplicates | On |
| Forward late replies | On |
| Customer portal suggestions | On |

Matching compares summaries and descriptions, accounting for common English word endings and a small set of helpdesk terms. Choose **High** to see more possible duplicates, **Medium** for a balance, or **Low** to see only closer matches.

If your site does not have a **Duplicate** resolution, CleanMerge still tries to close the duplicate without setting that resolution. Add a Duplicate resolution or choose another one in Project Defaults if you want merges recorded with a specific resolution.

We recommend a test merge with two sample tickets in each workflow you use, followed by an undo, to confirm that the workflow both closes and reopens tickets.

## 3. Find duplicates

- **Duplicate Queue:** By default, CleanMerge scans the project's open issues and groups likely duplicates. You can enter your own JQL, including a search across projects you can see. Each scan reads up to 300 issues; narrow the JQL if CleanMerge tells you the limit was reached.
- **Issue view:** Open the **CleanMerge** panel on a Jira or JSM issue, or choose **Merge duplicates** from the issue's actions menu, to see suggested duplicates or search for tickets manually.
- **New tickets:** When a ticket is created, CleanMerge compares it with the 50 most recent open tickets in the same project. If it finds matches, it adds a note (an internal note in JSM) and fills in the read-only **Possible Duplicates** field. Add that field to your issue layout if you want to see it, or search with JQL such as `"Possible Duplicates" ~ "SUP-1"`.

## 4. Merge duplicates

1. Open a group from the Duplicate Queue, or start from the issue panel.
2. Review the suggested ticket to keep. CleanMerge prefers a ticket whose status is further along, then the one with the most activity, then the oldest, and shows the reason. Choose a different ticket if you prefer.
3. Select up to 20 duplicates and review the preview.
4. Choose what to copy. You can copy comments, attachments, watchers, descriptions, labels, components, issue links, votes, and work logs.
5. CleanMerge asks you to confirm if missing permissions will cause something to be skipped. Skipped items stay on the original duplicate and can be copied later from Merge History.

Comments are combined into one comment per duplicate by default, with the original author and the time in the merging user's Jira time zone. In JSM, each copied comment is labeled as a public reply or an internal note. Copied JSM comments are posted as internal comments unless you choose to keep public replies public; in that case, CleanMerge keeps internal notes separate in their own internal comment. You can also copy comments one by one or skip copying comments.

Each duplicate is linked to the kept ticket and closed. For JSM, CleanMerge posts a generic public reply to the duplicate and records the kept ticket's key in an internal note. You can change that public reply in **Project Defaults**, or leave it empty to send no public reply.

Larger merges (more than two duplicates or more than 25 comments) run in the background.

Original tickets and their original comments are not deleted. Check the preview before merging tickets with different audiences: copied descriptions and attachments will be visible to people who can see the kept ticket.

## 5. Late replies

If someone adds a public comment to a duplicate after it was merged, CleanMerge forwards that comment as a public comment to the kept ticket. Turn this off in **Project Defaults** if you do not want forwarding.

## 6. Review history and undo a merge

- **Project history:** Open **CleanMerge → Merge History** to see the project's 100 most recent merges, open a merge to see its steps, or select **Export CSV**. The who column is resolved at view time, and closed or unresolved users appear as "Former user".
- **Site-wide history:** Jira administrators can open **CleanMerge merge history** from Jira's admin Apps pages to see merges across all projects. The who column is resolved at view time, and closed or unresolved users appear as "Former user".
- **Undo:** Select **Undo** within 7 days of the merge. CleanMerge removes the items the merge copied, restores the kept ticket's previous description, labels, and components, and returns each duplicate to its previous status when the workflow allows it.

Undo cannot recall notifications or emails already sent, or reverse external automations triggered by closing a ticket. If a workflow cannot return a ticket to its exact previous status, CleanMerge shows a warning. There is no Redo after an undo.

## 7. Use Outage mode

1. Open **Outage mode** and enter the key of the main outage ticket, then select **Mark master**. CleanMerge collects up to 20 matching reports from the 50 most recent open tickets in the project.
2. Remove reports that do not belong, add any missing ones, or use **Link matching reports**. These are "Relates" links; Outage mode does not merge the tickets.
3. Write a **Public update** and broadcast it. The same public update is posted to the master ticket and every report in the group.
4. When the outage is over, resolve the group with an optional public resolution message.

Broadcasts and outage resolutions are not reversed by merge Undo.

## 8. Help customers avoid duplicate requests

In the JSM customer portal, logged-in customers can use **Check for a similar request** at the bottom of the create-request page. They type a short description there, separately from the main request form, and see similar open requests. After submitting, the request page also shows similar open requests.

Customers see only requests they reported or participate in, and requests shared with their organization. To turn this off for a project, disable portal suggestions in **Project Defaults**.

## 9. Troubleshooting

| Problem | What to check |
| --- | --- |
| No duplicates appear | Set sensitivity to High, or widen or narrow the JQL. Closed tickets and tickets already linked as duplicates are left out of the queue. |
| A duplicate did not close | Confirm that you can transition the ticket and that its workflow has a transition to a Done-category status. Set **Default transition** if you use a custom transition name. |
| Some items were not copied | Check your permissions to add comments, attachments, links, watchers, or work logs, then copy the skipped items from Merge History. |
| Undo did not restore the exact status | Add a path back to that status in your Jira workflow, or move the ticket manually. |
| CleanMerge asks for an active license | Check the app's subscription in your Jira app administration or Atlassian Marketplace. |

## 10. Uninstall

Export any Merge History you want to keep, and complete any needed undos, before uninstalling. CSV export resolves the who column at view time, and closed or unresolved users appear as "Former user". See the [Privacy Policy](PRIVACY_POLICY.md) for how stored data is deleted.

## Support

Email <wolfflabssupport@gmail.com> or visit the [Wolff Labs support portal](https://wolfflabs.atlassian.net/helpcenter/DEV).
