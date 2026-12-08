---
description: This article lists improvements and bug fixes in the Syskit Point Cloud version 2026.4.171.3
---

# December 8, 2026

[Start a free trial](https://www.syskit.com/products/point/free-trial/) and [tell us what you think](https://www.syskit.com/company/contact-us/).

## About Syskit Point Cloud

* **New to Syskit Point Cloud?** Explore Syskit Point Cloud with a 21-day [free trial](https://www.syskit.com/products/point/free-trial/) for an easy and effective way to manage and secure your environment.

* **Already using Syskit Point Cloud?** Syskit Point Cloud is automatically upgraded to the latest version when available. The automatic update occurs outside working hours to ensure minimal interference with your day-to-day business. The new version will begin rolling out with this announcement and is expected to reach all customers within the next few days.

## Improvements & Bug Fixes

* **Improvements made to Workspace Review.**
  * **Each Workspace Review sharing step now has a single remove action** that works for all link types, instead of separate **Remove Sharing Link** and **Restrict Link Access** actions.
    * The actions are named after the step: **Remove Expired Link**, **Remove Unused Link**, **Remove Anyone Access**, **Remove Organization Access**, and **Remove Access**.
    * One action can include people added through links, people with direct access, and both classic and main links. Main links are changed to `Only people added`, and other links are deleted.
    * The confirmation dialog shows how many people and groups lose access, how many links are deleted, and how many main links are changed to `Only people added`. Owners and people added directly keep their access.
    * For more details, [please take a look at the Workspace Review Sharing article.](../../point-collaborators/workspace-review/sharing-step.md)
  * **Fixed an issue** where selecting multiple rows in a sharing step could hide the action buttons on other rows.
  * **Fixed an issue** where scheduled Workspace Reviews didn't always start on every planned date.
    * Previously, if a review started later than planned, for example, on Monday instead of on a weekend, or if a review was started manually, the next planned review could be skipped, and manual reviews could shift the review schedule.
    * Previously, a manual review started and canceled on the planned day before the planned time could also prevent the planned review from starting.
    * Now, planned reviews start on every planned date, regardless of late or manual reviews. If a review is still in progress on the next planned date, only that date is skipped.

* **Improvements made to Agents.**
  * **New Add sponsor, Remove sponsor, and Change sponsors actions are available** on the **Agents Inventory** report and the agent details screen for Copilot Studio agents that have an agent identity.
    * You can add users or groups as sponsors.
    * **Change sponsors** is available when a single agent is selected.
    * The actions run with the permissions of the signed-in user.
    * Sponsors in the action logs are shown as links you can click to drill down.
  * **Agent sponsors are now updated during the agents sync**, so the **Sponsors** shown on the agent details screen are up to date.
  * For more details, [please take a look at the AI Agents Actions article.](../../ai-agents-and-apps/ai-agents-and-apps-actions.md#sponsor-actions)

* **Entra app details now show who an enterprise app is available to.**
  * In the **General info** section, under **Enterprise app in your tenant**, the new **Available to** row shows **All users and apps** or **Assigned users and apps**, based on the app's **Assignment required** setting in Microsoft Entra ID.
  * The value appears after the next **App Registration Sync**.

* **Improvements made to Point AI.**
  * **The Point Assistant now recognizes a user you select** on a report or screen, so you can ask about that user without entering their name or email.
  * **Point admins now see the What's new tooltip for the AI Assistant** even when Point AI is turned off, so they can learn about the latest Point AI capabilities.
  * **Fixed an issue** where links returned to MCP clients, such as Claude or Microsoft Copilot, opened a "page not found" error.
  * **Fixed an issue** where connecting Copilot Studio to the Syskit Point MCP server could fail because of a long client ID.

* **Main links and other sharing links are now easier to tell apart** on the **Permissions Matrix** report and other permission trees.
  * Main links and other links now use different icons, and their tooltips show **Main link** and **Other link**.
  * SharePoint object screens now show the object name as the header.

* **Fixed an issue** where users who got a Syskit Point role through a security group membership couldn't access Syskit Point until the next full sync.
  * Changes to the membership of security groups assigned to Syskit Point roles are now picked up by the regular admin sync, within a few minutes.

* **Fixed an issue** where custom metadata entered in a provisioning request was sometimes not applied to the provisioned workspace.

* **Fixed an issue** where the alerts count in the top-right corner of the screen could show no alerts after a page refresh.

* **Fixed a bug** in the **Report Center** where search highlighting made report names look as if the words were joined, for example, in **Site Permissions Changes**.

* **Fixed a bug** on the **Security & Compliance** screen where the more actions dropdown in the bulk actions toolbar opened in the wrong place.

* **Fixed an issue** where not all columns of grids in **Settings**, such as the **Stale Files** grid, could be reached on smaller screens, such as laptops.

* **Fixed an issue** where stale files classification could fail on tenants with a very large number of SharePoint objects.

* **Various improvements, including UX and UI fixes, have been implemented.**
