---
description: This article provides information about the actions you can take on your AI agents and Entra apps through Syskit Point.
---

# AI Agents Actions

Through Syskit Point, you can get a unified inventory of the Microsoft agents and Entra apps that can access your Microsoft 365 data. 

To help you manage them, the following actions and reports are available in Syskit Point:

* **Agent actions**
  * [Block and Unblock](#block-and-unblock)
  * [Reassign](#reassign)
  * [Add, Remove, and Change sponsors](#sponsor-actions)
  * [Delete](#delete-agent)
* **Agent reports**
  * [Agent Knowledge Sources](reports/ai-agents-reports.md#agent-knowledge-sources-report)
  * [Agent Tools](reports/ai-agents-reports.md#agent-tools-report)
  * [Agent Topics](reports/ai-agents-reports.md#agent-topics-report)
  * [Agent Activity](reports/ai-agents-reports.md#agent-activity-report)
  * [Agent Configuration Changes](reports/ai-agents-reports.md#agent-configuration-changes-report)
* **App actions**
  * [Block sign-in and Allow sign-in](#block-sign-in-and-allow-sign-in)
  * [Delete](#delete-app)
* **App reports**
  * [App Activity](reports/entra-apps-reports.md#app-activity-report)
  * [App Configuration Changes](reports/entra-apps-reports.md#app-configuration-changes-report)

**Actions make changes** to your agents and apps in Microsoft 365, while **reports open a detailed view** of the selected agents or apps without changing anything.

These actions and reports help you stop users from using agents, stop apps from signing in to your tenant, resolve ownerless agents by assigning a new owner, manage agent sponsors, review what your agents and apps use and how they are used, and remove agents and apps that are no longer needed.

* [Take a look at the AI Agents Reports article for more details on the agent reports.](reports/ai-agents-reports.md)
* [Take a look at the Entra Apps Reports article for more details on the app reports.](reports/entra-apps-reports.md)

## Agent Actions

Agent actions can be completed on the **Agents Inventory** report and on the **agent details screen**.

To complete agent actions, **you need permission to manage the agent** in Microsoft 365.

You can access the Agents Inventory report by:

* **Clicking View all agents** on the [AI & app governance Dashboard tile](ai-agents-and-apps-dashboard-tile.md)
* **Clicking the Reports button** located on the left side of the screen, **selecting the AI Agents category** in the filter in the upper left corner, and **clicking the Agents Inventory report tile** to generate the report

To open the agent details screen, **click the agent name** on the Agents Inventory report.

On the Agents Inventory report, **selecting one or more agents** shows the available actions in the actions toolbar above the grid.

* The number next to each action shows how many of the selected agents the action applies to
* You can also **click the ellipsis (⋮) at the end of a row** to complete actions for that agent

![AI Agents - Actions](../../static/img/ai-agents-apps-actions.png)

### Block and Unblock

The Block and Unblock actions can be completed for **Copilot Studio** and **Agent Builder** agents.

* **Block** an agent to stop people from using it.
* **Unblock** an agent to make it available again.

Once you generate the Agents Inventory report:

* **Selecting one or more agents** lets you complete **the Block or Unblock action**
  * The **Block action (1)** is available for agents that are not blocked
  * The **Unblock action (2)** is available for agents that are already blocked
* **Clicking the Block or Unblock action** opens the confirmation dialog
  * When you select multiple agents, the dialog title and the confirmation button show the number of agents the action applies to
* **Confirm the action** to block or unblock the selected agents

On the agent details screen, the Block or Unblock action is available depending on whether the agent is already blocked.

![AI Agents - Block and Unblock](../../static/img/ai-agents-apps-block-unblock.png)

![AI Agents - Block Confirmation Screen](../../static/img/ai-agents-apps-block-action.png)

![AI Agents - Unblock Confirmation Screen](../../static/img/ai-agents-apps-unblock-action.png)

### Reassign

The Reassign owner action can be completed for **Copilot Studio** and **Agent Builder** agents. It lets you assign a new owner to an agent, which can come in handy for ownerless agents.

* To assign new owners to ownerless agents automatically, [take a look at the Ownerless Agents Automation article.](ai-agents-and-apps-automation.md)

Once you generate the Agents Inventory report:

* **Selecting one or more agents** lets you complete **the Reassign owner action**
* **Clicking the Reassign owner action (1)** opens the confirmation dialog where you can **select the new owner(s) (2)**
* **Click the Reassign owner button (3)** to set the new owner(s) of the agent once you've made your choice

Note that the new owner must have access to the Power Platform environment where the agent is located.

![AI Agents - Reassign](../../static/img/ai-agents-apps-reassign.png)

![AI Agents - Reassign Confirmation Screen](../../static/img/ai-agents-apps-reassign-action.png)

### Sponsor Actions

The sponsor actions let you manage who is responsible for an agent. They can be completed for **Copilot Studio** agents that have an agent identity, because sponsors are set on the agent identity in Microsoft Entra ID. They are not available for **Agent Builder** and **SharePoint** agents.

* **Add sponsor** adds one or more users or groups as sponsors of the selected agents.
* **Remove sponsor** removes one or more sponsors from the selected agents.
* **Change sponsors** replaces the complete list of sponsors of a single agent.
  * Removing everyone leaves the agent without a sponsor.

Once you generate the Agents Inventory report:

* **Selecting one or more agents** and **clicking Manage sponsors** in the actions toolbar lets you choose **the Add sponsor (1) or Remove sponsor (2) action**
  * The number next to each action shows how many of the selected agents it applies to
* **Selecting exactly one agent** also shows **the Change sponsors action** under **Manage sponsors**
* **Clicking the action** opens the dialog where you **select the sponsors (3)** in the **Sponsors** field
  * **For Add sponsor and Remove sponsor**, the selected sponsors are added to or removed from each of the selected agents
  * **For Change sponsors**, the selected sponsors replace the agent's current sponsors
* **Click the Add sponsor or Remove sponsor button (4)**, or confirm the Change sponsors dialog, to apply the change

![AI Agents - Manage Sponsors](../../static/img/ai-agents-apps-manage-sponsors.png)

![AI Agents - Add Sponsor](../../static/img/ai-agents-apps-sponsors-add.png)

The sponsor actions are also available under **Manage sponsors** in the ellipsis (⋮) menu at the end of each row, and on the agent details screen.

To find Copilot Studio agents with an agent identity that don't have an active sponsor, use the **Sponsorless agents** view on the [Agents Inventory report](reports/ai-agents-reports.md#report-data).

The actions run with the Microsoft 365 permissions of the signed-in user. In the action logs, each sponsor is shown as a link you can click to drill down.

Agent sponsors are updated during the agents sync, so the **Sponsors** shown on the agent details screen reflect the latest data from Microsoft Entra ID.

### Delete Agent

The Delete action helps you remove agents that are no longer needed. It can be completed for **Copilot Studio**, **Agent Builder**, and **SharePoint** agents.

* For SharePoint agents, the agent file is deleted from the site where it is stored.

Once you generate the Agents Inventory report:

* **Selecting one or more agents** lets you complete **the Delete action (1)**
* **Clicking the Delete action** opens the confirmation dialog
* **Type Delete (2)** in the designated area to confirm your choice
* **Click the Delete agent (3)** button to delete the agent

![AI Agents - Delete](../../static/img/ai-agents-apps-delete-agent.png)

![AI Agents - Delete Confirmation Screen](../../static/img/ai-agents-apps-delete-agent-action.png)

## Agent Reports

Agent reports can be opened from the **Agents Inventory** report by selecting one or more agents and clicking **Go to report**, or from the **Report Center** by selecting the **AI Agents** category. They show more details about the selected agents and don't make any changes to them.

* The number next to each report shows how many of the selected agents it includes
* [Take a look at the AI Agents Reports article for more details on the Agent Knowledge Sources, Agent Tools, Agent Topics, Agent Activity, and Agent Configuration Changes reports.](reports/ai-agents-reports.md)

![AI Agents - Agent Reports](../../static/img/ai-agents-apps-agent-reports.png)

## Entra App Actions

Entra App actions can be completed on the **Apps Inventory** report and on the **app details screen**.

You can access the Apps Inventory report by:

* **Clicking View all apps** in the Apps section of the [AI & app governance Dashboard tile](ai-agents-and-apps-dashboard-tile.md)
* **Clicking the Reports button** located on the left side of the screen, **selecting the AI Agents category** in the filter in the upper left corner, and **clicking the Apps Inventory report tile** to generate the report

To open the app details screen, **click the app name** on the Apps Inventory report.

On the app details screen, any app actions taken apply only to that app.

### Block sign-in and Allow sign-in

* **Block sign-in** stops the app from signing in to your tenant.
* **Allow sign-in** lets the app sign in to your tenant again.

Which of the two actions is available depends on the app's current sign-in state:

* The **Block sign-in action (1)** is available for apps that can currently sign in.
* The **Allow sign-in action** is available for apps whose sign-in is blocked.

Once you generate the Apps Inventory report:

* **Selecting one or more apps** lets you complete **the Block sign-in or Allow sign-in action**.
* **Clicking the Block sign-in or Allow sign-in action** opens the confirmation dialog that lists the selected apps and the sign-in state that will be applied.
  * For multi-tenant apps, the dialog explains that the action affects only the enterprise application in your tenant, not the publisher's app registration or other tenants.
* **Confirm the action** to apply the new sign-in state.

![Entra Apps - Block Sign-in](../../static/img/ai-agents-apps-block-allow.png)

![Entra Apps - Block Sign-in Confirmation Screen](../../static/img/ai-agents-apps-block-app-action.png)


### Delete App

The Delete action helps you remove apps that are no longer needed.

* For **apps registered in your tenant**, both the app registration and its enterprise application are deleted.
* For **multi-tenant apps**, only the enterprise application in your tenant is deleted, as the publisher's app registration is located outside your tenant.

Once you generate the Apps Inventory report:

* **Selecting one or more apps** lets you complete **the Delete action (1)**.
* **Clicking the Delete action** opens the confirmation dialog that describes what will be deleted for the selected apps.
* **Type Delete (2)** to confirm you want to delete the apps.
* **Click the Delete applications (3)** button to finalize your decision.

When you delete an app from the app details screen, you are returned to the Apps Inventory report once the action is completed.


![Entra Apps - Delete](../../static/img/ai-agents-apps-delete.png)

![Entra Apps - Delete Confirmation Screen](../../static/img/ai-agents-apps-delete-app-action.png)

## App Reports

App reports can be opened from the **Apps Inventory** report by selecting one or more apps, or from the **Report Center** by selecting the **AI Agents** category. They show more details about the selected apps and don't make any changes to them.

* [Take a look at the Entra Apps Reports article for more details on the App Activity and App Configuration Changes reports.](reports/entra-apps-reports.md)

## Related Articles

* [AI Agents Overview](ai-agents-and-apps-overview.md)
* [Configure AI Agents](ai-agents-and-apps-settings.md)
* [AI & app governance Dashboard tile](ai-agents-and-apps-dashboard-tile.md)
* [AI Agents Reports](reports/ai-agents-reports.md)
* [Entra Apps Reports](reports/entra-apps-reports.md)
* [Permissions and Consent Report](reports/permissions-and-consent-report.md)
* [Ownerless Agents Automation](ai-agents-and-apps-automation.md)
