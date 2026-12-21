---
description: >-
  This article describes how to navigate Syskit Point when starting the
  application for the first time.
---

# Navigate Through Syskit Point

This article explains how to navigate through Syskit Point, from signing in to drilling down for more details about your workspaces.

In this article, you can find information on the following:

* [Sign In Screen](#sign-in-screen)
* [Home Screen](#home-screen)
* [Navigation](#navigation)
* [Built-in Views](#built-in-views)
* [Custom Views](#custom-views)
* [Drill for Details](#drill-for-details)
* [External Links](#external-links)
* [Contextual Actions & Reports](#contextual-actions--reports)
* [What Can a Site Owner See?](#what-can-a-site-owner-see)

## Sign In Screen

Once opened in your browser, Syskit Point shows the Welcome screen. Click the **Sign in** button.

![Syskit Point - Welcome screen](../../static/img/syskit-point-quick-start-guide-welcome-screen.png)

This action redirects you to the well-known Microsoft Sign-in screen.

![Microsoft Sign-in screen](../../static/img/syskit-point-quick-start-guide-microsoft-sign-in-screen.png)

Here, you have to enter your existing Microsoft 365 credentials.

:::warning
**Please note!** When signing in for the first time, using Global Administrator credentials and proceeding with [Role-based Access configuration](../configuration/enable-role-based-access.md) is advisable.
:::

After the sign-in, the Syskit Point Home screen opens.

## Home Screen

The home screen, also called the Dashboard, is where everything in Syskit Point starts.

The Dashboard consists of tiles that show summary information about your Microsoft 365 environment. You can **reorder the tiles with a simple drag-and-drop action**.

Syskit Point Admins and Syskit Point Global Viewers can see the following tiles; click a tile name to learn more about it:

* [**Inventory**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#inventory) - shows the number of each type of workspace in your tenant; clicking View All opens the [Sites Overview](../microsoft365-inventory/sites.md) screen
* [**Users**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#users) - shows the number of users in your environment; clicking View All opens the [Users Overview](../microsoft365-inventory/users.md) screen
* [**Storage**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#storage) - shows the amount of your used tenant's storage, as well as how much storage you saved or could save; clicking View All opens the [Storage Metrics report](../storage-management/storage-reports.md#storage-metrics)
* [**Security & Compliance**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#security--compliance) - shows the vulnerabilities in your environment through security and compliance checks; clicking View All opens the [Security & Compliance checks dashboard](../governance-and-automation/security-compliance-checks/overview.md)
* [**Copilot Readiness**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#copilot-readiness) - shows policy vulnerabilities and overshared workspaces that could pose a security risk; find more details in the [Copilot Readiness article](../microsoft365-inventory/copilot-readiness.md)
* [**External Collaboration**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#external-collaboration) - shows summary numbers related to external collaboration in your environment; clicking the numbers opens reports which provide detailed information
* [**Access Review**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#access-review) - shows the progress of your active Access Review tasks; clicking View All opens the Govern screen with additional information about the active Access Review
* [**Inactive Workspaces**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#inactive-workspaces) - shows the number of inactive workspaces and the progress of your Inactive Workspaces tasks; clicking View All opens the Vulnerabilities History Details screen in the Govern section; find more details in the [Inactive Workspaces article](../governance-and-automation/automated-workflows/inactive-workspaces-admin.md)
* [**License Optimization**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#license-optimization) - shows an overview of your Microsoft 365 licenses and their costs; clicking View All opens the [Licenses Overview report](../reporting/licenses-reports.md#licenses-overview-report)
* [**Power Platform**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#power-platform) - provides an overview of your Power Platform environment and easy access links to relevant [Power Platform reports](../power-platform/power-platform-reports/README.md)
* [**Workspace Sensitivity**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#workspace-sensitivity) - shows an overview of workspaces without a sensitivity label applied to them; find more details in the [Workspaces Without a Sensitivity Label article](../governance-and-automation/security-compliance-checks/workspaces-without-sensitivity.md)
* [**AI & app governance**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#ai--app-governance) - shows an overview of the Microsoft agents and connected apps active in your tenant; find more details in the [AI & app governance Dashboard tile article](../ai-agents-and-apps/ai-agents-and-apps-dashboard-tile.md)
* [**Workspace Review**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#workspace-review) - shows the progress of your Workspace Review tasks; find more details in the [Configure Workspace Review article](../governance-and-automation/workspace-review/setup-workspace-review.md)
* [**Cleanup Opportunities**](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md#cleanup-opportunities) - shows permission issues that build up over time, such as redundant unique permissions and leftover Anyone links; find more details in the [Cleanup Opportunities article](../governance-and-automation/cleanup-opportunities.md)

Syskit Point collaborators can see the **Inventory**, **Users**, and **External Collaboration** tiles. Syskit Point Power Platform Admins can also see the **Power Platform** tile.

[For a detailed overview of each tile, take a look at the Explore Your Microsoft 365 Dashboard article.](../microsoft365-inventory/explore-your-microsoft-365-dashboard.md)

On the left side of the screen, you will find buttons to access the following features:

* [**Sites**](../microsoft365-inventory/sites.md) – complete overview and inventory of all sites and ownerships. Full list of classic sites, sites connected to MS Teams and Microsoft 365 Groups, and OneDrive as well.
* [**Microsoft Teams & Microsoft 365 Groups**](../microsoft365-inventory/microsoft-teams-and-groups.md) – a complete overview of all Teams and Microsoft 365 Groups detected in your environment.
* [**Users**](../microsoft365-inventory/users.md) – explore all users and see more details about their memberships and the permissions they hold across the sites.
* [**Report**](../reporting/overview.md) – create security and audit activities across your workspaces.
* [**Tasks**](../governance-and-automation/syskit-point-tasks.md) - resolve current tasks and keep your environment secure and organized
* [**Govern**](../governance-and-automation/README.md) - stay up to date with governance in your environment

To view a specific section, click the appropriate tile or button.

![Syskit Point - Welcome Home screen](../../static/img/syskit-point-quick-start-guide-syskit-point-home-screen.png)

The top right corner contains the following buttons:

* **Notifications** - shows alerts and actions that occurred recently in your Syskit Point environment
* [**Settings**](../configuration/how-to-configure-point.md) - set up & configure your Syskit Point preferences; this is available and visible only to Syskit Point Administrators
* **Help** - quick access to Syskit Point documentation, contact us form, and what's new dialog
* **Profile** - includes your profile details and contains buttons that lead to **Scheduled Reports** and [**Alerts**](../governance-and-automation/configure-alerts.md) as well as the **Sign Out** button
* [**AI Assistant**](../ai-in-syskit-point/features/point-assistant.md) - opens Point Assistant, where you can ask questions about your Microsoft 365 environment; this button is available once Point AI is [enabled](../ai-in-syskit-point/enable-ai-features.md)

## Navigation

There are multiple ways of navigating through the application.

* **Main Navigation (1)** – click the Home orange circle to access the main sections of the application.
* **Back Button (2)** – takes you to the previous screen, the one that you were at before jumping to a different report.
* **Breadcrumbs (3)** – easily detect where you are currently located and, by clicking them, return to the previous screen
* **Drill (4)** – clicking on the objects takes you to a more detailed report about that workspace.

![Syskit Point Navigation Introduction](../../static/img/syskit-point-quick-start-guide-navigation-elements.png)

## Built-in Views

Each overview screen comes with a set of predefined views to help you select the most important information for you. On the left-hand side of the report, click the drop-down menu to choose the views you are most interested in.

![Syskit Point - Built-in Views on the Sites screen](../../static/img/syskit-point-quick-start-guide-syskit-point-built-in-views-on-the-sites-screen.png)

## Custom Views

As an easy workaround, you can add additional columns on your own with the help of **column chooser (1)** or **column filter (2)** for each column to get the desired results.

![Syskit Point - Column Chooser and Column Filter](../../static/img/syskit-point-quick-start-guide-syskit-point-column-chooser-and-column-filter.png)

## Drill for Details

The basic principle in the application is - whenever you wish to see more details about a specific workspace, you **click the name to drill (1)** deeper. Workspaces, numbers, and details that can be drilled on will be marked with an underline when hovering over them or displayed in bold.

Everything is connected, and we made it accessible for you to navigate from a specific site to the user details and vice versa.

![Syskit Point - Drill on the Sites screen](../../static/img/syskit-point-quick-start-guide-syskit-point-drill-on-the-sites-screen.png)

## External Links

Whenever possible, Syskit Point shows you an external link so you can, e.g., quickly open a site in SharePoint Online or send an email to a Microsoft 365 Group. **External links (1)** are marked with an icon that suggests you will leave the current context, and to distinguish them from drill links mentioned above, they are colored blue.

![Syskit Point - External link for a site](../../static/img/syskit-point-quick-start-guide-syskit-point-external-link-for-a-site.png)

## Contextual Actions & Reports

On the right-hand side of the screen, you can find suggested actions and reports that are connected to the current selection (site/user) or report on your screen.

There are two types of actions/reports:

* **Global Actions/Reports** - these actions are always visible and will create a report or perform an action for the specific site/user you are currently located at. **Example:** If you are exploring a site called Research and Development in detail, reports on the right-hand side will contain only information about that site.

![Syskit Point - Global actions on site details screen](../../static/img/syskit-point-quick-start-guide-syskit-point-global-actions-on-site-details-screen.png)

* **Contextual Actions/Reports** - when you select something on the screen, additional actions and reports may appear. If you choose to create a report/perform an action, it will impact the currently selected object in one of the tiles. **Example:** If you select the Documents library in the Content tile, reports on the right-hand side will be related to that selection only, meaning that they will present information about that selected folder, not the entire site you are currently exploring.

![Syskit Point - Contextual actions after selection](../../static/img/syskit-point-quick-start-guide-syskit-point-contextual-actions-after-selection.png)

## What Can a Site Owner See?

Syskit Point presents you with the inventory of your workspaces, meaning you are able to see Sites, Teams, and Microsoft 365 Groups you are the owner/administrator of.

Check the [following link](../configuration/enable-role-based-access.md) for more details about **role-based access configuration**.

[For more details on how site owners can use Syskit Point, take a look at the Quick Start Guide for collaborators.](../point-collaborators/quick-start-guide.md)
