---
description: This article lists new features, improvements, and bug fixes in the Syskit Point Cloud version 2026.4.170.12
---

# December 1, 2026

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think](https://www.syskit.com/company/contact-us/).

## About Syskit Point Cloud

* **New to Syskit Point Cloud?** Explore Syskit Point Cloud with a 21-day [free trial](https://www.syskit.com/products/point/free-trial/) for an easy and effective way to manage and secure your environment.

* **Already using Syskit Point Cloud?** Syskit Point Cloud is automatically upgraded to the latest version when available. The automatic update occurs outside working hours to ensure minimal interference with your day-to-day business. The new version will begin rolling out with this announcement and is expected to reach all customers within the next few days.

## New Features

* **New Main Link Setting Changes report is available.**
  * The report shows the history of main link setting changes on files and folders, including who made each change, when it was made, and the previous and new setting.
  * Use it to quickly find changes that made files or folders available to a wider audience, for example, from `People in your org` to `Anyone`.
  * You can find the report in the **Report Center** under the **Audit Logs** category.
  * For more details, [please take a look at the Audit Reports article.](../../reporting/audit-reports.md#main-link-setting-changes-report)

* **New App Certificates & Secrets report is available.**
  * The report lists the client secrets and certificates configured on your Entra app registrations, with one row per credential, grouped by app.
  * Each credential shows its type, expiration date, days until expiry, and any of the following insights:
    * **Expired** - the secret or certificate has already expired.
    * **Expiring** - the secret or certificate expires within the next 30 days.
    * **Long-lived** - a still-valid secret or certificate was issued for longer than 365 days.
  * The same insights are also shown on the **Apps Inventory** report and on the app details screen.
  * You can find the report in the **Report Center** under the **Entra Apps** category, or open it for a single app from the **Apps Inventory** report or the app details screen.
  * Credential data appears after the **App Registration Sync** runs. Until then, apps show no certificates or secrets.
  * Syskit Point collects only credential metadata, never secret values or private keys.
  * For more details, [please take a look at the Entra Apps Reports article.](../../ai-agents-and-apps/reports/entra-apps-reports.md#app-certificates--secrets-report)

## Improvements & Bug Fixes

* **Improvements made to Rules.**
  * **New operators are available for rule conditions**, making it easier to exclude specific workspaces from a rule.
    * The new operators are **Does Not Contain** for text properties, **Is not set to** for properties with predefined values, and **Not Equals** for number properties.
  * **New Hub Site and Last Activity conditions are available.**
    * Use **Hub Site** to apply policies to sites associated with a specific hub site.
    * Use **Last Activity** to apply policies based on when a workspace was last active, for example, to workspaces with no activity in the last 6 months.
  * **Rules can now use conditions based on the Microsoft Entra ID attributes of workspace owners.**
    * The new conditions are **Owner Department**, **Owner Job Title**, **Owner Company Name**, and **Owner Country or Region**.
    * For example, use the **Owner Department** condition to apply a policy to all workspaces whose owners belong to a specific department.
  * For more details, [please take a look at the Rules article.](../../governance-and-automation/automated-workflows/policy-automation.md#conditions)

* **Improvements made to Workspace Review.**
  * **The Recommendation column is now shown only when it's relevant** in Workspace Review steps, such as the Members, Shadow Users, and Sharing steps.
    * The column is shown next to the **Action** column when at least one item in the step has a recommendation.
    * Items with a recommendation, such as **Remove Blocked Member**, **Remove Inactive Guest**, **Expired Link**, or **Unused Link**, are now listed first by default, making them easier to find and act on.
  * **The Link Type and Company-Wide Link Type columns have been renamed to Access** in the **Review Anyone Links** and **Review Links Shared with People in Your Organization** steps.
    * The **Access** column in these steps, as well as in the **Remove Unused Links** and **Remove Expired Links** steps, now shows the same values as the **Access level** column on the **Sharing Links** report, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`.
    * For password-protected Anyone links, `(password protected)` is added after the value, for example, `can view (password protected)`.

* **Syskit Point collaborators who also have the Global Viewers role can now run actions in tasks assigned to them.**
  * In their **Workspace Review** tasks and policy vulnerability tasks, they can run the actions available to collaborators on the workspaces they own, and complete the review.
  * Access Review tasks are not affected by this change.
  * Outside of these tasks, they keep read-only access in Syskit Point.

* **Files Activity now shows only file content activity.**
  * Sharing and permission changes are no longer counted as file access in the File and Page Activities report and the Files Activity tile on the Entra Apps details screen.
    * Past activity is not recalculated.

* **Agents are now considered inactive after 90 days without activity by default**, instead of 30 days.
  * This affects the **Inactive** insight and the **Inactive** view on the **Agents Inventory** report.

* **Fixed several issues with custom metadata** on reports, such as **Sites Overview**, and in Rules.
  * Filtering by more than one metadata column now shows only the sites that match all selected filters, including sites that have multiple values in the same column.
  * Sorting by a metadata column no longer shows the same site multiple times.
  * Selecting or clearing **(Blanks)** in the column filter of a metadata column now works correctly, including for sites whose content hasn't been collected yet.
  * Rules with multiple metadata conditions now apply policies only to workspaces that meet all of the conditions.
  * Filtering by a date metadata column now returns the correct sites, regardless of your time zone.
  * Excluding a value when it's the only filter applied to a report no longer causes an error.

* **Fixed an issue** where the **Applied To** list in Rules could show a workspace under the wrong rule when two rules applied the same policy.
  * This could happen after a workspace's metadata changed so that it matched the other rule.
  * The correct policy was always applied to the workspace; only the rule shown in the **Applied To** list and the rule counts were incorrect.
  * The workspace is now shown under the rule that actually applies the policy.
  * Workspaces that are already shown under the wrong rule are corrected the next time they are reevaluated.

* **Fixed an issue** where the sensitivity labels of files used as agent knowledge sources could be missing, or the site's sensitivity label could be shown instead of the file's label.
  * Agent knowledge sources now show the same file sensitivity labels as the **Sensitivity Labels** report.
  * If no sensitivity label is stored for a file, the knowledge source can still show the sensitivity label of the site where the file is located.

* **Various improvements, including UX and UI fixes, have been implemented.**
