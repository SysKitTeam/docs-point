---
description: This article lists new features, improvements, and bug fixes in the Syskit Point Cloud version 2026.4.170.12
---

# December 1, 2026

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think](https://www.syskit.com/company/contact-us/).

## About Syskit Point Cloud

* **New to Syskit Point Cloud?** Explore Syskit Point Cloud with a 21-day [free trial](https://www.syskit.com/products/point/free-trial/) for an easy and effective way to manage and secure your environment.

* **Already using Syskit Point Cloud?** Syskit Point Cloud is automatically upgraded to the latest version when available. The automatic update occurs outside working hours to ensure minimal interference with your day-to-day business. The new version will begin rolling out with this announcement and is expected to reach all customers within the next few days.

## New Feature

* **New Main Link Setting Changes report is available.**
  * You can find the report in the **Report Center**, under **Audit** reports.
  * The report shows the history of main link setting changes on files and folders: who changed the main link, when it was changed, and what it was changed from and to.
    * The **Broadened** column shows a checkmark when a change made the item available to a wider audience.
    * The **Changed in** column shows whether the change was made through Syskit Point or directly in Microsoft 365.
  * Use the **Show by** toggle to group changes under each file or folder (**File / Folder**) or to show one row per change (**Event**).
    * Filter the report by site and date range, expand a row to see the audit event details, export the report to Excel or CSV, or schedule it with **Schedule Report**.
  * For more details, [please take a look at the Hero Links article.](../../reporting/hero-links.md)

## Improvements & Bug Fixes

* **Improvements made to Rules.**
  * **New operators are available for rule conditions** to help you exclude workspaces from a rule.
    * Use the **Not contains**, **Is not set to**, and **Does not equal** operators.
  * **Rules can now use conditions based on workspace owners' Microsoft Entra ID attributes.**
    * The new conditions are **Owner department**, **Owner job title**, **Owner company name**, and **Owner country or region**.
    * For example, apply a policy to all workspaces owned by people in a specific department.
  * For more details, [please take a look at the Rules article.](../../governance-and-automation/automated-workflows/policy-automation.md#conditions)

* **Improvements made to Workspace Review.**
  * **The Recommendation column is now shown only when needed** in Workspace Review task steps, such as the Members, Shadow Users, and Sharing steps.
    * The column is shown when at least one item in the step has a recommendation, and it appears next to the **Action** column.
    * Items with recommendations, such as **Remove Blocked Member**, **Remove Inactive Guest**, **Expired Link**, or **Unused Link**, are listed first, so they're easier to find and act on.
  * **The Link Type and Company-Wide Link Type columns have been renamed to Access** in the **Review Anyone Links** and **Review Links Shared with People in Your Organization** steps.
    * In these steps, as well as in the **Remove Unused Links** and **Remove Expired Links** steps, the **Access** column now uses the same values as the **Access level** column in the **Sharing Links** report, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`.
    * Password-protected Anyone links show `(password protected)` after the value, for example, `can view (password protected)`.

* **Syskit Point collaborators who also have the Global Viewer role can now run actions within their own tasks.**
  * For example, they can run actions in Workspace Review tasks assigned to them, while keeping read-only access as Global Viewers everywhere else in Syskit Point.

* **AI agents are now considered inactive after 90 days without activity by default**, instead of 30 days.
  * This affects the **Inactive** insight and view in the **Agents Inventory** report.

* **Fixed several issues with custom metadata** in reports, such as **Sites Overview**, and in Rules.
  * Filtering a report by more than one metadata column now shows only sites that match every selected column, including sites with several values for the same column.
  * Sorting by a metadata column no longer lists the same site more than once.
  * Selecting or clearing **(Blanks)** in a metadata column's header filter now works correctly, including for sites whose content hasn't been collected yet.
  * Rules with several metadata conditions now apply policies only to sites that meet all of the conditions.
  * Filtering by a date metadata column now returns the correct sites in every time zone.
  * Excluding a value when it's the only filter on a report no longer causes an error.

* **Fixed an issue** where the **Applied To** list in Rules showed a workspace under the wrong rule when two rules applied the same policy.
  * This happened when a workspace's metadata changed so that it matched the other rule. The workspace always had the correct policy, but the rule shown in **Applied To** and the rule counts were wrong.
  * The workspace is now shown under the rule that actually applies the policy.

* **Fixed an issue** where file sensitivity labels could be missing from the knowledge sources of AI agents, or the site's label could be shown instead of the file's label.
  * Agent views now show the same file sensitivity labels as the **Sensitivity Labels** report.

* **Various improvements, including UX and UI fixes, have been implemented.**
