# CleanMerge Privacy Policy

**Vendor:** Gary Wolff, doing business as Wolff Labs
**Product:** CleanMerge: Duplicate Ticket Merger for Jira & JSM
**Effective date:** December 31, 2026
**Last updated:** December 31, 2026

This Privacy Policy explains how CleanMerge, a Jira Cloud and Jira Service Management (JSM) app built on Atlassian Forge by Wolff Labs, handles data. Read it together with the [Atlassian Privacy Policy](https://www.atlassian.com/legal/privacy-policy) and the [Atlassian Marketplace Terms of Use](https://www.atlassian.com/licensing/marketplace/termsofuse).

## 1. Summary

- CleanMerge is a native Atlassian Forge app (Custom UI) that runs entirely inside Atlassian's cloud.
- It declares no external egress URLs and uses no external servers, databases, or third-party AI services.
- Ticket data stays in your Jira site and in Atlassian Forge hosted storage for your installation.
- Wolff Labs does not receive your Jira or JSM content through the app.
- CleanMerge uses no third-party analytics, tracking, or advertising.

## 2. Who is responsible for your data

Your organization (the Atlassian customer that installs CleanMerge) controls its Jira and JSM content and the CleanMerge settings for its site. Atlassian hosts and processes that data as part of Atlassian Cloud and Forge. Wolff Labs does not receive that content unless you choose to send it in a support request.

## 3. Data CleanMerge accesses

| Data | Purpose |
| --- | --- |
| Issue and request keys, projects, summaries, descriptions, statuses, dates, labels, components, and votes | Find similar tickets, suggest which ticket to keep, preview a merge, and copy the fields you select |
| Comments and their public or internal visibility | Copy comments during a merge and forward new public replies from merged duplicates |
| Attachments, issue links, and work logs | Copy selected items to the ticket you keep |
| Atlassian account IDs, display names, time zone, reporters, watchers, and request participants | Identify who performed a merge, label copied comments, format times, and add watchers to the kept ticket |
| JSM requests and the customer's organizations | Show portal customers similar open requests that they reported, participate in, or share through an organization |
| User permissions and available workflow transitions | Check which copy steps and status changes the user can perform |

## 4. When CleanMerge acts

Interactive requests, including merging and undo, run on behalf of the signed-in user (`asUser()`), so Jira's permission checks apply to those Jira requests.

CleanMerge acts as the app itself (`asApp()`) in these cases:

- When a new issue is created, to compare it with recent open issues and flag possible duplicates in an internal note and the **Possible Duplicates** field.
- When someone adds a comment, to check whether the issue was merged as a duplicate and forward a new public comment to the kept ticket.
- To read, remove, or update CleanMerge's own duplicate notes, and to remove copied comments or restore notes during undo when the app needs to do so.

The arrival check, late-reply forwarding, and portal suggestions are on by default. Each can be turned off per project in **Project Defaults**.

## 5. Data CleanMerge stores

CleanMerge stores app data in **Atlassian Forge hosted storage** (the Forge Key-Value Store) for your installation:

- **Project defaults:** matching sensitivity, copy options, link type, closing transition and resolution, custom closing messages, and the on/off settings for automatic features.
- **Merge and undo records:** issue keys, the Atlassian account ID of the user who merged, timestamps, status, copy options, skipped items, errors, and identifiers of copied comments, attachments, links, watchers, and work logs. These records also include watcher account IDs and attachment file names. CleanMerge stores Atlassian account IDs only. Display names are looked up live when history or CSV exports are viewed and are not retained.
- **Data needed to restore tickets during undo:** the kept ticket's previous description, labels, and components; the previous status and resolution of each duplicate; and the previous text of CleanMerge duplicate notes and **Possible Duplicates** field values.
- **Merged-ticket pointers:** which duplicate was merged into which ticket, used to forward late replies.
- **Background job progress:** the user, issue keys, and progress of larger merges. Forge's asynchronous queue carries the merge plan while the job runs.
- **Outage mode state:** the master ticket, related reports, broadcast message text, posting results, and resolution results.
- **Review prompt state:** each user's account ID, number of successful merges, and whether they dismissed the review prompt.
- **Field cache:** the ID of the **Possible Duplicates** custom field.

Attachments are transferred from one Jira issue to another through Jira's API; CleanMerge does not save attachment files in its own storage. The portal returns request keys, summaries, statuses, and creation dates to the customer and does not save the text a customer types into the portal check.

The app writes error messages to Forge runtime logs, which Atlassian hosts. These may include issue or project keys and error details returned by Jira.

Changes written to Jira, such as copied comments, attachments, links, watchers, status changes, and the **Possible Duplicates** field, are stored by Jira and follow your site's Jira retention settings.

## 6. Public and internal comments

- Internal comments copied during a merge always remain internal.
- In JSM, comments copied during a merge are posted as internal comments by default. The user may choose to keep copied public replies public; if the copied comments include both types, CleanMerge posts one combined comment for each visibility.
- When a JSM duplicate is closed, CleanMerge posts a generic public reply and a separate internal note naming the ticket that was kept. You can customize or disable the public reply in **Project Defaults**. You are responsible for the content of custom messages.
- Descriptions and attachments copied from a duplicate are added directly to the kept ticket, where anyone who can see the kept ticket may see them. Review the preview and turn off any copy options you do not want.
- If late-reply forwarding is on, a new public comment on a merged duplicate is forwarded to the kept ticket as a public comment.
- Outage mode broadcasts are posted as public comments to the master ticket and every ticket in the outage group.

## 7. Data sharing and service providers

- **No external egress.** CleanMerge's Forge manifest declares no external URLs, so the app does not send data to Wolff Labs or any third party.
- **No sale or sharing.** Wolff Labs does not sell or rent personal data.
- **No AI services.** Matching compares ticket text inside Forge using word overlap and keyword weighting.
- **Atlassian** hosts CleanMerge and stores its app data.
- **Google (Gmail)** provides the mail service for Wolff Labs support email. **Atlassian** also hosts the Wolff Labs support portal. If you contact support, Wolff Labs receives your email address and whatever you include in the request. Please do not send passwords, tokens, or unnecessary ticket content.
- **GitHub** hosts this public documentation site. As with any website, GitHub receives standard request information, such as your IP address, when you visit it.
- Atlassian handles Marketplace purchases and payment details. CleanMerge does not collect payment details or passwords.

CSV exports are downloaded by the user who requests them. What happens to an exported file afterwards is controlled by your organization. In Merge History and CSV exports, the who column is resolved at view time, and closed or unresolved users appear as "Former user".

## 8. Data location and residency

CleanMerge stores its app data only in Atlassian Forge hosted storage, which supports Atlassian data residency. If your Jira site is pinned to a supported location, Forge hosted storage for CleanMerge is located there too, and it moves with your site if an admin migrates it. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md). Support email and visits to this documentation site are handled by the providers named above.

## 9. Data retention and deletion

- CleanMerge data remains in your site's Forge hosted storage while the app is installed. The app has no automatic cleanup schedule for stored merge records. The 7-day undo period limits when a merge can be undone; it does not delete the merge record.
- Merge History shows the 100 most recent merges for each project. Older records drop out of that list but remain stored. The who column is resolved at view time, and closed or unresolved users appear as "Former user".
- CleanMerge reports the Atlassian account IDs it stores to Atlassian on a weekly cycle using Atlassian's Personal Data Reporting API, and anonymizes stored references for accounts that Atlassian reports as closed. Merge and job records keep an "anonymized" marker, and per-user review-prompt state is deleted.
- Undo removes the pointer that forwards late replies from the restored duplicates. The merge record remains in history with an updated status.
- When you replace an outage by marking a new master ticket, the new outage state replaces the project's previous outage state.
- The app does not offer a control to delete individual records. To delete all of CleanMerge's stored app data, a Jira admin can uninstall the app. Export your Merge History to CSV first if you need a copy.
- On uninstall, Atlassian soft-deletes the app's Forge hosted storage. Atlassian's current documentation gives a storage retention period of 28 days after uninstallation, during which recovery may be requested. Wolff Labs cannot restore this data.
- Tickets, comments, attachments, links, and field values that CleanMerge wrote to Jira remain in Jira until your organization changes or deletes them.

## 10. Security

CleanMerge relies on Atlassian Cloud and Forge security controls, including Atlassian's encryption, access controls, and platform certifications. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md) for details.

## 11. Your privacy rights

Depending on where you live, laws such as the EU/UK General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA/CPRA) may give you rights to access, correct, delete, restrict, or export personal data.

Requests about data in your Jira site should be directed to your organization's Jira administrators. For data in a support request, or for help with any privacy request, email <wolfflabssupport@gmail.com>. We will respond as required by applicable law. Support correspondence is kept only as long as needed to resolve the request and to meet legal obligations.

## 12. Children's privacy

CleanMerge is a business productivity app and is not directed to children.

## 13. Changes to this policy

We may update this policy when CleanMerge's features or data handling change. The "Last updated" date above will reflect the latest revision. Material changes will be noted in the app's Marketplace release notes.

## 14. Contact

Wolff Labs
Conway, New Hampshire, USA
Email: <wolfflabssupport@gmail.com>
Support portal: <https://wolfflabs.atlassian.net/helpcenter/DEV>
