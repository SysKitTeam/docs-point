---
description: This article lists new features, improvements, and bug fixes in Syskit Point version 2026.4.171
---

# Syskit Point 2026.4.171

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think.](https://www.syskit.com/company/contact-us/)

**Product version:** 2026.4.171

**Build number:** 77

**Release date:** December 15, 2026

## Get the Latest Version

* **New to Syskit Point?** Get the latest Syskit Point version from [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/syskitltd.syskit\_point).\
 Find all steps described in detail in the [deployment article](../../../set-up-point-enterprise/deployment/deploy-syskit-point.md).
* **Already using Syskit Point?** Upgrade to the latest Syskit Point version.\
 [![](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fsyskitassetsstorage.blob.core.windows.net%2Fpoint%2FARMTemplates%2FPointUpdateDeploy%2FPointUpdateTemplate.json)
* **Need this specific version?**\
[Deploy Syskit Point version 2026.4.171](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fsyskitdownloadsstorage.blob.core.windows.net%2Fpoint%2Fdeployment-packages%2Fv2026-4-171-77%2FPointUpdateTemplate.json)

For detailed step-by-step instructions on how to upgrade Syskit Point, refer to the [upgrade article](../../../set-up-point-enterprise/deployment/upgrade-syskit-point.md).

## New Features

* **New Main Link Setting Changes report is available.**
  * The report shows the history of main link setting changes on files and folders, including who made each change, when it was made, and the previous and new setting.
  * Use it to quickly find changes that made files or folders available to a wider audience, for example, from `People in your org` to `Anyone`.
  * You can find the report in the **Report Center** under the **Audit Logs** category.
  * For more details, [please take a look at the Audit Reports article.](../../../reporting/audit-reports.md#main-link-setting-changes-report)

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
  * For more details, [please take a look at the Entra Apps Reports article.](../../../ai-agents-and-apps/reports/entra-apps-reports.md#app-certificates--secrets-report)

## Improvements & Bug Fixes

### Security & Compliance

* **Fixed a bug** on the **Security & Compliance** screen where the more actions dropdown in the bulk actions toolbar opened in the wrong place.

### AI Agents & Apps

* **Improvements made to Agents.**
  * **New Add sponsor, Remove sponsor, and Change sponsors actions are available** on the **Agents Inventory** report and the agent details screen for Copilot Studio agents that have an agent identity.
    * You can add users or groups as sponsors.
    * **Change sponsors** is available when a single agent is selected.
    * The actions run with the permissions of the signed-in user.
    * Sponsors in the action logs are shown as links you can click to drill down.
  * **Agent sponsors are now updated during the agents sync**, so the **Sponsors** shown on the agent details screen are up to date.
  * **Agents are now considered inactive after 90 days without activity by default**, instead of 30 days.
    * This affects the **Inactive** insight and the **Inactive** view on the **Agents Inventory** report.
  * For more details, [please take a look at the AI Agents Actions article.](../../../ai-agents-and-apps/ai-agents-and-apps-actions.md#sponsor-actions)

* **Entra app details now show who an enterprise app is available to.**
  * In the **General info** section, under **Enterprise app in your tenant**, the new **Available to** row shows **All users and apps** or **Assigned users and apps**, based on the app's **Assignment required** setting in Microsoft Entra ID.
  * The value appears after the next **App Registration Sync**.

* **Files Activity now shows only file content activity.**
  * Sharing and permission changes are no longer counted as file access in the File and Page Activities report and the Files Activity tile on the Entra Apps details screen.
    * Past activity is not recalculated.

* **Fixed an issue** where the sensitivity labels of files used as agent knowledge sources could be missing, or the site's sensitivity label could be shown instead of the file's label.
  * Agent knowledge sources now show the same file sensitivity labels as the **Sensitivity Labels** report.
  * If no sensitivity label is stored for a file, the knowledge source can still show the sensitivity label of the site where the file is located.

### Governance

* **Improvements made to Rules.**
  * **New operators are available for rule conditions**, making it easier to exclude specific workspaces from a rule.
    * The new operators are **Does Not Contain** for text properties, **Is not set to** for properties with predefined values, and **Not Equals** for number properties.
  * **New Hub Site and Last Activity conditions are available.**
    * Use **Hub Site** to apply policies to sites associated with a specific hub site.
    * Use **Last Activity** to apply policies based on when a workspace was last active, for example, to workspaces with no activity in the last 6 months.
  * **Rules can now use conditions based on the Microsoft Entra ID attributes of workspace owners.**
    * The new conditions are **Owner Department**, **Owner Job Title**, **Owner Company Name**, and **Owner Country or Region**.
    * For example, use the **Owner Department** condition to apply a policy to all workspaces whose owners belong to a specific department.
  * **Fixed an issue** where the **Applied To** list in Rules could show a workspace under the wrong rule when two rules applied the same policy.
    * This could happen after a workspace's metadata changed so that it matched the other rule.
    * The correct policy was always applied to the workspace; only the rule shown in the **Applied To** list and the rule counts were incorrect.
    * The workspace is now shown under the rule that actually applies the policy.
    * Workspaces that are already shown under the wrong rule are corrected the next time they are reevaluated.
  * For more details, [please take a look at the Rules article.](../../../governance-and-automation/automated-workflows/policy-automation.md#conditions)

* **Improvements made to Workspace Review.**
  * **The Recommendation column is now shown only when it's relevant** in Workspace Review steps, such as the Members, Shadow Users, and Sharing steps.
    * The column is shown next to the **Action** column when at least one item in the step has a recommendation.
    * Items with a recommendation, such as **Remove Blocked Member**, **Remove Inactive Guest**, **Expired Link**, or **Unused Link**, are now listed first by default, making them easier to find and act on.
  * **The Link Type and Company-Wide Link Type columns have been renamed to Access** in the **Review Anyone Links** and **Review Links Shared with People in Your Organization** steps.
    * The **Access** column in these steps, as well as in the **Remove Unused Links** and **Remove Expired Links** steps, now shows the same values as the **Access level** column on the **Sharing Links** report, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`.
    * For password-protected Anyone links, `(password protected)` is added after the value, for example, `can view (password protected)`.
  * **Each Workspace Review sharing step now has a single remove action** that works for all link types, instead of separate **Remove Sharing Link** and **Restrict Link Access** actions.
    * The actions are named after the step: **Remove Expired Link**, **Remove Unused Link**, **Remove Anyone Access**, **Remove Organization Access**, and **Remove Access**.
    * One action can include people added through links, people with direct access, and both classic and main links. Main links are changed to `Only people added`, and other links are deleted.
    * The confirmation dialog shows how many people and groups lose access, how many links are deleted, and how many main links are changed to `Only people added`. Owners and people added directly keep their access.
    * For more details, [please take a look at the Workspace Review Sharing article.](../../../point-collaborators/workspace-review/sharing-step.md)
  * **Fixed an issue** where selecting multiple rows in a sharing step could hide the action buttons on other rows.
  * **Fixed an issue** where scheduled Workspace Reviews didn't always start on every planned date.
    * Previously, if a review started later than planned, for example, on Monday instead of on a weekend, or if a review was started manually, the next planned review could be skipped, and manual reviews could shift the review schedule.
    * Previously, a manual review started and canceled on the planned day before the planned time could also prevent the planned review from starting.
    * Now, planned reviews start on every planned date, regardless of late or manual reviews. If a review is still in progress on the next planned date, only that date is skipped.

* **Syskit Point collaborators who also have the Global Viewers role can now run actions in tasks assigned to them.**
  * In their **Workspace Review** tasks and policy vulnerability tasks, they can run the actions available to collaborators on the workspaces they own and complete the review.
  * Access Review tasks are not affected by this change.
  * Outside of these tasks, they keep read-only access in Syskit Point.

* **Fixed an issue** where custom metadata entered in a provisioning request was sometimes not applied to the provisioned workspace.

* **Fixed an issue** where the alerts count in the top-right corner of the screen could show no alerts after a page refresh.

### Access Management

* **Main links and other sharing links are now easier to tell apart** on the **Permissions Matrix** report and other permission trees.
  * Main links and other links now use different icons, and their tooltips show **Main link** and **Other link**.
  * SharePoint object screens now show the object name as the header.

* **Fixed an issue** where users who got a Syskit Point role through a security group membership couldn't access Syskit Point until the next full sync.
  * Changes to the membership of security groups assigned to Syskit Point roles are now picked up by the regular admin sync, within a few minutes.

### Reporting

* **Fixed several issues with custom metadata** on reports, such as **Sites Overview**, and in Rules.
  * Filtering by more than one metadata column now shows only the sites that match all selected filters, including sites that have multiple values in the same column.
  * Sorting by a metadata column no longer shows the same site multiple times.
  * Selecting or clearing **(Blanks)** in the column filter of a metadata column now works correctly, including for sites whose content hasn't been collected yet.
  * Rules with multiple metadata conditions now apply policies only to workspaces that meet all of the conditions.
  * Filtering by a date metadata column now returns the correct sites, regardless of your time zone.
  * Excluding a value when it's the only filter applied to a report no longer causes an error.

* **Fixed a bug** in the **Report Center** where search highlighting made report names look as if the words were joined, for example, in **Site Permissions Changes**.

### Configuration

* **Fixed an issue** where not all columns of grids in **Settings**, such as the **Stale Files** grid, could be reached on smaller screens, such as laptops.

### Sync & Performance

* **Fixed an issue** where stale files classification could fail on tenants with a very large number of SharePoint objects.

* **Various improvements, including UX and UI fixes, have been implemented.**
