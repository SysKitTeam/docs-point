---
description: This article explains how to set up Access Requests in Syskit Point.
---

# Set Up Access Requests

:::warning
**Access Requests** are available in the Governance plan and higher tiers. See the [pricing page](https://www.syskit.com/products/point/pricing/) for more details.
:::

The **Access Requests** feature lets end-users **request access to specific workspaces** through the Syskit Point Teams app.
The following workspace types are supported:
* **Microsoft Teams**
* **Microsoft 365 groups**
* **SharePoint sites**
* **Distribution lists**
* **Mail-enabled security groups**
* **Security groups**

## Which Workspaces Users See

Users find workspaces on the **All Workspaces** screen in the Syskit Point Teams app. What they see depends on the workspace's privacy and on whether an Access Requests policy is applied to it.

| Workspace | Appears on All Workspaces | Members and owners | Action available |
|---|---|---|---|
| Public Microsoft Teams and Microsoft 365 groups | Always, with or without an Access Requests policy | Visible | **Join**: users join right away, without approval |
| Private Microsoft Teams and Microsoft 365 groups, and all other workspace types, including SharePoint sites | Only when an Access Requests policy is applied | Visible when the policy is applied | **Ask To Join**: the request goes through the approval process |

:::info
When you apply an Access Requests policy to a private workspace, its details, including members and owners, become visible to anyone using the Syskit Point Teams app. Keep this in mind if you plan to apply the policy to sensitive workspaces.
:::

## Admins

To completely set up Access Requests, there are a couple of steps that should be completed:

1) **Creating Access Requests policy** – create your Access Requests policy. Click [here](create-access-requests-policy.md) to find out more.

2) **Applying Access Requests policy** – apply the Access Requests policy to selected workspaces. Click [here](apply-access-requests-policy.md) to find out more.

3) **Approval Process** – approve or reject the workspace requests you receive. Click [here](approval-process.md) for more information.

## End-users

Learn how to [Request Access to Workspaces](../../point-collaborators/manage-workspaces/request-workspace-access.md).
