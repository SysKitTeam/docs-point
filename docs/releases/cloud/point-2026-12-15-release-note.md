---
description: This article lists improvements and bug fixes in the Syskit Point Cloud version 2026.4.172.1
---

# December 15, 2026

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think](https://www.syskit.com/company/contact-us/).

## About Syskit Point Cloud

* **New to Syskit Point Cloud?** Explore Syskit Point Cloud with a 21-day [free trial](https://www.syskit.com/products/point/free-trial/) for an easy and effective way to manage and secure your environment.

* **Already using Syskit Point Cloud?** Syskit Point Cloud is automatically upgraded to the latest version when available. The automatic update occurs outside working hours to ensure minimal interference with your day-to-day business. The new version will begin rolling out with this announcement and is expected to reach all customers within the next few days.

## Improvements & Bug Fixes

* **Improvements made to Workspace Review.**
  * **Before you start a Workspace Review, Syskit Point now shows a summary of what will happen when the review runs.**
    * The summary shows how many reviewers are included, how many emails will be sent, and whether the emails are sent right away or spread over several work days.
    * For large reviews, where emails are spread over several work days because of daily sending limits, the summary also shows the estimated dates of the first and last email, the daily limit, and the time window in which emails are sent.
    * A timeline shows when the review starts, when emails, reminders, and escalations are sent, and when the review is due. Estimated dates are clearly marked.
    * Warnings are shown if something needs to be set up before the review can start, or if the review doesn't fit the planned timeline, with links to the related settings.
    * If Syskit Point needs to send a large number of emails, consider enabling [High Volume E-mails](../../configuration/high-volume-emails.md).

* **Sites and teams that are only partially synced are now clearly marked.**
  * Syskit Point doesn't sync lists or subsites with more than 1 million items, so data for the sites and teams that contain them is incomplete.
  * On the **Storage Metrics** report, an info message above the grid shows how many sites are partially synced.
    * Click **Show sites** to list them, or select the new **Partially synced** view at any time, even after you dismiss the message.
    * When you select a partially synced site, the side panel lists the lists and subsites that aren't synced, with their type and number of items.
  * Partially synced sites and teams are marked with a warning icon on the **Storage Metrics**, **Sites Overview**, and **Teams & Groups Overview** reports. Hover over the icon to see why the data is incomplete.
  * Site and team details screens show **Sync status: Partial**, and the **Content** section lists the lists and subsites that aren't synced, with a new **Items** column that shows how many items each one contains.

* **Improvements made to Agents.**
  * **New Sponsorless insight is available** on the **Agents Inventory** report and the agent details screen.
    * Sponsors are the people responsible for the business side of an agent, such as why the agent exists and whether it should keep running.
    * An agent is sponsorless when it has no active sponsor, for example, when its only sponsor is a group without active members.
    * The insight applies to Copilot Studio agents that have an agent identity.
    * Use the new **Sponsorless** view and the new **Sponsors** column on the **Agents Inventory** report to find these agents, and then assign new sponsors with the sponsor actions.
  * **The actions toolbar on the Agents Inventory report has been redesigned** to make actions easier to find.
    * When you select agents, the available actions are shown on the left side of the toolbar, and related reports are available under **Go to report** on the right side.
    * The **Add sponsor**, **Change sponsors**, and **Remove sponsor** actions are now grouped under **Manage sponsors**.
    * On smaller screens, actions that don't fit in the toolbar are moved under **More**.
  * For more details, [please take a look at the AI Agents Reports article.](../../ai-agents-and-apps/reports/ai-agents-reports.md)

* **The Security & Compliance screens, including Risky Workspaces, now use the same actions toolbar as the Agents Inventory report.**
  * When you select items, the available actions are shown in the toolbar, and actions that don't fit are moved under **More**.
  * **Export** and, where available, **Schedule Report** are now located in the grid toolbar, next to the column chooser.

* **The default Stale Files policy now classifies files as stale when their Last modified date is older than 1 year**, instead of 180 days.
  * The new default applies to new Syskit Point instances and to existing instances where the default Stale Files policy hasn't been changed.
  * If you've already edited the default Stale Files policy, your settings stay the same.
  * For more details, [please take a look at the Stale Files article.](../../governance-and-automation/stale-files/stale-files-admin.md)

* **Improvements made to the Orphaned Users policy.**
  * **Syskit Point can now check that a user still exists on a SharePoint site before automatically removing them as an orphaned user.**
    * If the user no longer exists on the site, or if the SharePoint site user doesn't match the orphaned user's Microsoft Entra ID account, Syskit Point skips the removal.
    * This prevents active accounts from being removed, for example, on sites where a cross-tenant migration left outdated SharePoint user entries.
    * The check is turned off by default.

* **Fixed an issue** where metadata columns were not included when exporting the **Users with Privileged Access** report.
  * When you export a report view that shows metadata columns, the exported file now includes those columns and their values.

* **Various improvements, including UX and UI fixes, have been implemented.**
