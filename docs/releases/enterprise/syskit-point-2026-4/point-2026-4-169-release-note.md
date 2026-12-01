---
description: This article lists new features, improvements, and bug fixes in Syskit Point version 2026.4.169
---

# Syskit Point 2026.4.169

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think.](https://www.syskit.com/company/contact-us/)

**Product version:** 2026.4.169

**Build number:** 1

**Release date:** December 1, 2026

## Get the Latest Version

* **New to Syskit Point?** Get the latest Syskit Point version from [Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/syskitltd.syskit\_point).\
 Find all steps described in detail in the [deployment article](../../../set-up-point-enterprise/deployment/deploy-syskit-point.md).
* **Already using Syskit Point?** Upgrade to the latest Syskit Point version.\
 [![](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fsyskitassetsstorage.blob.core.windows.net%2Fpoint%2FARMTemplates%2FPointUpdateDeploy%2FPointUpdateTemplate.json)
* **Need this specific version?**\
[Deploy Syskit Point version 2026.4.169](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fsyskitdownloadsstorage.blob.core.windows.net%2Fpoint%2Fdeployment-packages%2Fv2026-4-169-1%2FPointUpdateTemplate.json)

For detailed step-by-step instructions on how to upgrade Syskit Point, refer to the [upgrade article](../../../set-up-point-enterprise/deployment/upgrade-syskit-point.md).

## New Feature

* **New Permissions and Consent report is available.**
  * The report shows the **granted permissions, resource APIs, privilege levels, and consent scope** for the selected apps and agents.
  * Use it to see what each app or agent can access, which permissions are highly privileged, and which ones grant access to Microsoft 365 data.
  * For more details, [please take a look at the Permissions and Consent Report article.](../../../ai-agents-and-apps/reports/permissions-and-consent-report.md)

## Improvements & Bug Fixes

### Security & Compliance

* **Access to the Swagger API documentation now requires signing in.**
  * Users who aren't signed in are redirected to the sign-in page, and only Syskit Point admins can open the documentation.

* **Fixed an issue** where the option to restrict content discoverability was shown on sites where the user can't manage it.
  * The option is now shown only to Syskit Point admins and to site admins of that site.

### AI Agents & Apps

* **Improvements made to AI Agents.**
  * **All reports available from the Agents Inventory and Apps Inventory reports** can now also be generated from the **Report Center**.
  * **A new Active users column has been added** to the **Agents Inventory** report.
    * The column shows how many users have used the agent, and it can be sorted and filtered.
    * The column is hidden by default but can be selected from the column chooser.

* **The `Directory.AccessAsUser.All` permission is now classified as high privilege.**
  * This Microsoft Graph permission lets an app perform any directory operation the signed-in user can perform, such as creating users, resetting passwords, or assigning admin roles.
  * Apps and agents with this permission are now marked with the **High Privileged** insight.

### Governance

* **Improvements made to Workspace Review.**
  * **The Overview step now shows when an inactive workspace had activity after it was detected as inactive.**
    * Instead of only stating that the workspace is inactive, the step now explains that activity was detected afterward.
    * The **Archive** and **Delete** dialogs in the Overview step also show the date of the latest activity, so you can check whether the workspace is still needed before you continue.
  * **Bulk actions are now hidden for Point collaborators with read-only access** in Workspace Review tasks.
    * When **Give users read-only access (disable actions)** is enabled, actions are now hidden when selecting multiple shadow users, the same as when selecting a single user.
    * The **Remove All** buttons and the **Archive**, **Delete**, **Keep**, and **Change Admins** buttons in the Overview step are also hidden.
  * **The Group owners and Members groups are now collapsed by default** in the Shadow Users step, making each user's access easier to review.
  * **Fixed an issue** where a recurring Workspace Review could fail to start at its scheduled time, for example, after the policy's schedule was changed.

* **Improvements made to Stale Files policies.**
  * **New operators are available for the Sensitivity label and Retention label conditions.**
    * For example, use **is not set** to exclude files that have a retention label from being marked as stale.
    * The **is not one of** operator also matches files that have no label.
  * For more details, [please take a look at the Stale Files article.](../../../governance-and-automation/stale-files/stale-files-admin.md#step-1---conditions)

* **Fixed issues in provisioning.**
  * Fixed an issue where SharePoint sites provisioned through the Syskit Point API didn't have the requested user set as the primary site admin.
  * Fixed an issue where provisioning a team based on an existing team could fail if the source team had no photo.
    * The team is now provisioned, and a warning shows that the source team's photo couldn't be copied.

### Access Management

* **Improvements made to sharing link management.**
  * **File and folder details screens now show the main link setting** in the **General Info** tile.
    * If the main link setting is inherited from a parent folder, this is also shown.
  * **Site details screens now show the Default Main Link Setting** in the **General Info** tile.
    * A new **Default Main Link Setting** column has also been added to the **All Sites** report. The column is hidden by default but can be selected from the column chooser.
  * **The Restrict Link Access action is now available on file and folder details screens** in the **Manage** menu.
    * The action is available when the file or folder has its own main link set to **Anyone** or **People in your organization**.
  * **The Restrict Link Access action is now logged under its own name** in action logs, for example, in the **Actions Performed** list of the Workspace Review summary.
    * Previously, the action was logged as **Remove Organization Link** or **Remove Anonymous Link**, even though the link wasn't removed.
  * **Main links are now easier to recognize** in the permissions shown on details screens.
    * Main links have a new icon and are named **Main Link (Anyone)** or **Main Link (People in your org)**.
  * **The Main link setting column is now shown by default** on the **Permissions Matrix** and **Externally Shared Content** reports.
  * **A new Main link setting column has been added** to the **Unique Permissions** and **Site Structure** reports.
    * The column is hidden by default but can be selected from the column chooser.
  * **Main link audit events now show what changed** in the **Additional Info** column of audit reports, such as **Audit Overview**, **User Activity**, and **Permission Changes**.
    * This includes events for when a main link is used, created, or updated, and when its permission scope changes.
  * For more details, [please take a look at the Hero Links article.](../../../reporting/hero-links.md)

### Reporting

* **Reports based on site structure now load faster** on sites with a large number of items.
  * This includes the **Permissions Matrix**, **Unique Permissions**, **Site Structure**, and **User Access** reports.

* **Reports now keep your layout when you open the results of an action.**
  * After you run an action from a report, clicking **See the result** in the notification takes you back to the report as you left it.
  * Added or hidden columns, column width and order, sorting, grouping, search, and filters are kept.

* **Fixed an issue** where the **Actions Overview** report could fail to load in environments with a large number of actions.

### Storage

* **Fixed an issue** where archiving a site in place could fail if the site contained very large lists or libraries.
  * SharePoint doesn't allow resetting permissions on lists and libraries with more than 100,000 items.
  * Syskit Point now skips these lists and libraries and completes the archive action with a warning.

### Sync & Performance

* **Fixed an issue** where app sign-in data could stop updating when Microsoft returned invalid sign-in dates.
  * Valid sign-in dates are now saved without interruption, and previously collected valid dates are kept.
  * For tenants without Microsoft Entra ID P1 or P2 licenses, Syskit Point now skips sign-in logs that require these licenses instead of repeatedly trying to collect them.

* **Various improvements, including UX and UI fixes, have been implemented.**
