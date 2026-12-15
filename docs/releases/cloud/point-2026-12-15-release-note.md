---
description: This article lists improvements and bug fixes in the Syskit Point Cloud version 2026.4.172.1
---

# December 15, 2026

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think](https://www.syskit.com/company/contact-us/).

## About Syskit Point Cloud

* **New to Syskit Point Cloud?** Explore Syskit Point Cloud with a 21-day [free trial](https://www.syskit.com/products/point/free-trial/) for an easy and effective way to manage and secure your environment.

* **Already using Syskit Point Cloud?** Syskit Point Cloud is automatically upgraded to the latest version when available. The automatic update occurs outside working hours to ensure minimal interference with your day-to-day business. The new version will begin rolling out with this announcement and is expected to reach all customers within the next few days.

## Improvements & Bug Fixes

* **Partially synced sites and teams are now clearly marked.**
  * Syskit Point doesn't sync lists or subsites with more than 1 million items, so data for the sites and teams that contain them is incomplete.
  * Such sites and teams are marked with a warning icon on the **Storage Metrics** report and on the **Sites Overview** and **Teams & Groups Overview** screens.
  * Use the new **Partially Synced Sites** view on the **Storage Metrics** report to find them.

* **Improvements made to Agents.**
  * **New Sponsorless insight is available** on the **Agents Inventory** report for Copilot Studio agents that don't have an active sponsor.
    * Use the new **Sponsorless agents** view to find these agents.
    * A new **Sponsors** column has also been added. The column is hidden by default but can be selected from the column chooser.
  * **The actions toolbar on the Agents Inventory report has been redesigned**, and the sponsor actions are now grouped under **Manage sponsors**.
  * **Agent Builder agents are now included** in the **Agent Knowledge Sources** report.
  * **Fixed an issue** where manually blocking an inactive agent restarted the countdown until the agent is deleted.
  * For more details, [please take a look at the AI Agents Reports article.](../../ai-agents-and-apps/reports/ai-agents-reports.md)

* **The default Stale Files policy now classifies files as stale if they haven't been modified for 1 year**, instead of 180 days.
  * If you've already changed the default Stale Files policy, your settings are kept.
  * For more details, [please take a look at the Stale Files article.](../../governance-and-automation/stale-files/stale-files-admin.md)

* **Syskit Point can now check that an orphaned user still exists on a SharePoint site before removing them automatically.**
  * This prevents active accounts from being removed, for example, after a cross-tenant migration.
  * To turn on this check, [please contact Syskit support](https://support.syskit.com/hc/en-us/requests/new?ticket_form_id=21891417027473).

* **The User Access report now loads faster.**

* **Improvements made to** the Action Details screen, which now shows action statuses as badges and error messages in a separate **Error** column.

* **Fixed an issue** where metadata columns were not included when exporting saved views of the **Users with Privileged Access** and **User Access** reports.

* **Fixed an issue** where actions that change unique permissions or permission inheritance were shown as **Completed** even when they failed for some items.

* **Fixed an issue** in Workspace Review where removing a team owner who wasn't also a team member showed an incorrect message.

* **Fixed an issue** where the **Workspace Name** placeholder was not shown correctly in the email template editor.

* **Various improvements, including UX and UI fixes, have been implemented.**
