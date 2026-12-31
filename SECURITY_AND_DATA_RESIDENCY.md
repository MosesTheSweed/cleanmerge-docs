# CleanMerge Security & Data Residency

**Vendor:** Gary Wolff, doing business as Wolff Labs
**Product:** CleanMerge: Duplicate Ticket Merger for Jira & JSM
**Last updated:** December 31, 2026

This document helps Jira administrators and security reviewers evaluate CleanMerge. It describes where the app runs, what it can access, where data is stored, and how activity can be audited.

## 1. Architecture at a glance

| Property | CleanMerge |
| --- | --- |
| Platform | Atlassian Forge (Node.js 22 runtime, Custom UI) for Jira Cloud and Jira Service Management |
| Hosting | Entirely within Atlassian Cloud / Forge |
| External egress URLs | **None declared** in the app manifest |
| External servers or databases operated by Wolff Labs | **None** |
| Third-party services, analytics, trackers, or AI in the app | **None** |
| Public web triggers or Forge remote backends | **None** |
| Data storage | Jira (tickets and changes made to them) and Atlassian Forge hosted storage (settings, merge records, job progress, outage state, review prompt state) |
| Runs on Atlassian | **Eligible** (no external egress; data stored in Forge hosted storage) |

## 2. Permissions (scopes)

| Scope | Why CleanMerge needs it |
| --- | --- |
| `storage:app` | Store project defaults, merge and undo records, job progress, outage state, and review prompt state in Forge hosted storage |
| `read:jira-work` | Read issues, comments, attachments, links, watchers, work logs, permissions, and workflows |
| `write:jira-work` | Copy comments, attachments, links, watchers, work logs, and fields; transition and restore issues |
| `read:jira-user` | Resolve the current user, display names, and time zone |
| `read:servicedesk-request` | Read JSM request participants and the open requests a portal customer can see |
| `write:servicedesk-request` | Post JSM public replies and internal notes |
| `write:app-data:jira` | Write the app-owned **Possible Duplicates** custom field |
| `report:personal-data` | Report stored account IDs to Atlassian for privacy compliance |

CleanMerge does not ask for passwords, API tokens, or shared secrets.

## 3. User and app access

- Interactive searches, merge previews, merges, undo, and outage actions call Jira **as the signed-in user** (`asUser()`). Jira enforces that user's permissions on those requests.
- The merge preview checks permissions and lists copy steps that will be skipped. Skipped items remain on the original duplicate and can be copied later.
- Automatic checks for new issues and new comments run **as the app** (`asApp()`) because no user is signed in for those events. CleanMerge also uses app access to clean up its own duplicate notes and to restore or remove comments during undo when needed. The arrival check and late-reply forwarding can each be turned off per project.
- Jira administrators have a separate **CleanMerge merge history** page in Jira settings, which lists merges across the site.
- Project Merge History, CSV export, and project defaults are available from each project's CleanMerge page. Project defaults are shared by everyone working in that project. In Merge History and CSV exports, the who column is resolved at view time, and closed or unresolved users appear as "Former user".
- CleanMerge validates issue and project keys, limits each merge to 20 duplicates, limits the length of saved settings, and escapes CSV cells that could be interpreted as spreadsheet formulas.

## 4. Customer portal and comment privacy

The customer portal returns up to five similar open requests. It looks up requests as the signed-in customer and then filters them to requests where that customer is the reporter or a participant, or that are shared with one of the customer's organizations. Only the request key, summary, status, and creation date are returned.

During JSM merges, copied comments are internal by default, and internal comments never become public through copying. The default JSM closing reply does not name the kept ticket; that ticket's key goes into an internal note. Late public replies forwarded from a merged duplicate are posted as public comments on the kept ticket. See the [Privacy Policy](PRIVACY_POLICY.md) for details.

## 5. Data handled

CleanMerge reads issue and request content, comments, attachments, links, work logs, and related user information. Its Forge storage holds:

- Project defaults
- Merge history and undo records, including the merging user's Atlassian account ID and a snapshot of the kept ticket's previous description, labels, and components. CleanMerge stores Atlassian account IDs only. Display names are looked up live when history or CSV exports are viewed and are not retained.
- Pointers from merged duplicates to the kept ticket
- Background job progress and errors
- Outage mode state and broadcast messages
- Per-user review prompt state

CleanMerge does not store attachment files, passwords, payment details, or credentials in its own storage. Attachment data passes through the Forge function only to upload it to the kept ticket.

## 6. Data residency

CleanMerge stores its app data exclusively in Atlassian Forge hosted storage (the Forge Key-Value Store):

- If an admin installs CleanMerge on a Jira site pinned to a supported location, CleanMerge's stored data is located there too.
- If an admin migrates a pinned Jira site to another location, CleanMerge's stored data migrates with it.
- Because CleanMerge declares no external egress and uses no remote backend, its in-scope end-user data stays within Jira and Forge hosted storage.

Reference: [Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/)

## 7. Retention and deletion

- Data is kept in the site's Forge hosted storage while CleanMerge is installed. Ending the 7-day undo period does not delete the merge record, and records that fall outside the 100 shown per project remain stored.
- The app has no control for deleting individual stored records. To delete all stored app data, uninstall CleanMerge.
- On uninstall, Atlassian soft-deletes the app's Forge hosted storage. Atlassian's current documentation gives a storage retention period of 28 days after uninstallation.
- Content written to Jira remains in Jira until the customer changes or deletes it.
- CleanMerge reports the Atlassian account IDs it stores to Atlassian on a weekly cycle using Atlassian's Personal Data Reporting API, and anonymizes stored references for accounts that Atlassian reports as closed. Merge and job records keep an "anonymized" marker, and per-user review-prompt state is deleted.

Reference: [Data lifecycle for Forge-hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

## 8. Auditability

Each merge record shows who performed the merge, when, which tickets were involved, which items were copied or skipped, and whether the merge was undone. Project **Merge History** offers Undo and CSV export. The who column is resolved at view time, and closed or unresolved users appear as "Former user". Jira administrators can review merges from every project and the steps of each merge on the admin **CleanMerge merge history** page.

## 9. Platform security and other providers

CleanMerge inherits the security controls of Atlassian Cloud and Forge, including Atlassian's infrastructure security, encryption, and tenant isolation. See the [Atlassian Trust Center](https://www.atlassian.com/trust) for Atlassian's certifications. Wolff Labs does not hold its own SOC 2 or ISO certification.

Support email is handled through Google (Gmail) and the Wolff Labs support portal on Atlassian. This documentation site is hosted on GitHub Pages. These services do not receive data from the app.

## 10. Vulnerability reporting and support

To report a security concern or ask a security question, email <wolfflabssupport@gmail.com> with "CleanMerge security" in the subject, or use the support portal: <https://wolfflabs.atlassian.net/helpcenter/DEV>. Please do not include passwords or API tokens.
