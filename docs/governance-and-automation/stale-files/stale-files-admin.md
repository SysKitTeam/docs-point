---
description: This article explains how to configure Stale Files policies in Syskit Point.
---

# Stale Files

:::info

**Stale Files policies** are available in the Governance plan and higher tiers. See the [pricing page](https://www.syskit.com/products/point/pricing/) for more details.

:::

Stale files affect your tenant in two ways: 
 * They **consume active SharePoint storage quota** until they are archived. If your tenant is over its licensed quota, archiving stale files moves that excess to the cheaper archive rate. If you are under quota, archiving doesn't change your bill, and
 * They **hurt Copilot readiness**, since Microsoft 365 Copilot bases its answers on your tenant's content, and outdated files used in AI responses can mislead users.

The **Stale Files policies** let you define what "stale" means for different parts of your Microsoft 365 tenant, making it easier to archive unnecessary files. Instead of one broad rule, admins can set up policies with varying criteria to detect the right content for cleanup. These policies show you how much stale content exists across the tenant and where it can be found before you take action.

To use Stale Files policies, you need to [Configure Storage Management](../../configuration/configure-storage-management.md) with **Collect storage data** enabled.

To archive stale files with the **Archive Stale Files** action, **Microsoft 365 Archive** must be enabled in your tenant. See the [Set up Microsoft 365 Archive](https://learn.microsoft.com/en-us/microsoft-365/archive/archive-setup?view=o365-worldwide) article.

:::info
**We recommend switching to pay-as-you-go storage** so that archiving saves you money right away.

* **With pay-as-you-go storage** (Microsoft 365 SharePoint Storage), you are billed monthly only for the storage you use above your included amount. Archiving stale files reduces your active storage, which **lowers your next bill**. Archived files are still billed, but at the cheaper archive rate.
* **With prepaid storage packs**, archiving frees up active storage, but **your cost stays the same** because the packs are already paid for. You start saving only when you renew and buy fewer packs.

See the [Add Microsoft 365 SharePoint Storage](https://learn.microsoft.com/en-us/microsoft-365/commerce/add-storage-space?view=o365-worldwide#add-microsoft-365-sharepoint-storage) article.
:::

Microsoft only tracks when files were last modified, not when they were last accessed. Files that are read often but rarely edited can look stale even if they are not, which leaves you with inaccurate information for cleanup.

By combining certain properties in a single rule, you can get an accurate view of what is actually stale, instead of finding files that have just not been modified but are still actively used.

## Stale Files Settings

To open the Stale Files settings screen, navigate to **Settings** > **Governance** > **Stale Files (1)**. The section is located directly above Policies.

Here, you can:

* **Create a new Stale Files policy (2)**
* **Recalculate (3)** - files are automatically reevaluated daily, but clicking this manually triggers the assessment of your files against the current policy rules
  * If this action is currently running, the button is gray and cannot be clicked
* **View the last time stale files were recalculated (4)** - shows the last time your files were assessed based on your existing stale files policies
* **View all existing policies by name (5)**, including the default policy
  * There is a **default Stale Files policy (6)** that cannot be deleted, only edited 
* **View the following additional information about each policy**:
  * **Policy Name (7)** - shows the name of the stale files policy
  * **Description (8)** - shows the description entered for the stale files policy
  * **Created By (9)** - shows who the policy was created by
  * **Resolution Method (10)** - shows what the resolution method for the policy is
  * **Applied to (11)** - shows how many workspaces the policy is applied to
  * **Manage (12)** - shows the edit and delete actions
    * Clicking Edit opens the edit module, as described in the Create New Policy section below
    * Clicking Delete removes the policy from the list. This action is not available for the default policy, as it cannot be deleted.

![Stale Files Policy](../../../static/img/stale-files-settings-list.png)

The default Stale Files policy classifies files as stale when their **Last modified date is older than 1 year**. To ensure files are being classified as stale accurately, and based on your organization's requirements, edit the default policy or create an additional one that, for example, combines **Last modified** with **Last activity**.

:::info
**Please note!**  
The default policy previously used 180 days.
* **If you haven't edited the default policy**, it is updated to 1 year automatically.
* **If you've edited and saved the default policy**, your settings are kept, even if you saved it without changing anything.
* **Stale file counts and potential savings are updated** after the next daily recalculation, or when you click **Recalculate**.
:::

* **Last modified** is a native Microsoft property. It updates whenever anything about a file changes, including changes that don't touch the content itself, such as metadata updates.
* **Last activity** is calculated by Syskit Point based on audit data. It tracks actual activity on the file: whether it was viewed, edited, or downloaded.

We recommend setting **Last activity and Last modified** together, so you cover all bases. For example, a file's Last activity can be in 2024 while its Last modified date is in 2026, because its metadata was changed without anyone opening it.

:::warning
**Please note!**  
**Last activity is monitored from the Syskit Point deployment onward**. Files that existed before deployment will **only accumulate Last activity data from the moment Syskit Point was connected** to your tenant.
:::


## Create New Stale Files Policy

To create a new Stale Files policy, click **Create New** on the Stale Files settings screen. This opens the Create New Stale Content policy screen where there are two steps: **Conditions** and **Overview**.

### Step 1 - Conditions

On the first step, you can use the condition builder to define what makes a file stale. 

You can combine multiple conditions using **AND / OR** groups so a single rule captures the exact activities you want to recognize.

* Each condition consists of a **Property (1)**, an **Operator (2)**, and a **Value (3)**
   * At least one condition must be created for a stale content policy to be valid
* When you've selected the initial condition, **Click Add Condition (4)** button to add another condition
* To add another group of conditions that should apply, **click the Add Group (5)** button
* When more than one group is created, you have the **Remove group (6)** action available
  * At least one group has to be created for a stale content policy to be valid

![Stale Files Policy - Create New](../../../static/img/stale-files-settings-list-new-policy.png)

The following properties are available:

| Property | Operators | Example |
|---|---|---|
| **Last modified on** | is older than, is in the last, is before, is after, is between | `is older than 365 days` |
| **Last activity** | is older than, is in the last, is before, is after, is between | `is older than 90 days` |
| **File size** | is more than, is less than, is between | `is more than 100 MB` |
| **Total size** (all versions combined) | is more than, is less than, is between | `is between 1 GB and 5 GB` |
| **File extension** | is one of | `is one of mp4, mov, avi` |
| **Sensitivity label** | is one of, is not one of, is not set | `is not set` |
| **Retention label** | is one of, is not one of, is not set | `is not one of General` |

When you add a new condition, **Last modified on** is set to `is older than 1 year` and **Last activity** is set to `is older than 180 days` by default. You can change both values.

For sensitivity and retention labels:

* **is not set** matches files that don't have a sensitivity or retention label.
* **is not one of** matches files whose label isn't among the labels you selected, including files with no label. Files with a selected label don't match.

Label conditions rely on collected metadata. Missing or outdated label data can cause files to be incorrectly classified, so review the results before archiving.

Once you've made your selection, a **summary panel** provides you with a summary of your policy as you add conditions, so you can verify the logic before saving.

Click **Next** to continue to the Overview step.

### Step 2 - Overview

On the Overview screen, you will be asked to:

* Enter a **Policy Name (1)**
* Enter a policy description in the **Description (2)** field
  * The description is auto-filled with the rule summary text. 
  * Any manual edits to the description are saved even if you go back and change conditions
* Review the **Summary (3)** panel one more time
* Click **Save (4)** to save your New Stale Files Policy

![Stale Files Policy - Create New - Overview](../../../static/img/stale-files-settings-list-new-policy-overview.png)

After saving, the **Apply Policy** dialog opens. You can apply the policy individually to workspaces by clicking Manually Apply Policies, or you can apply the policy automatically via [Rules](../automated-workflows/policy-automation.md) by selecting the **Apply Automatically with Rules** option. 

## Edit a Stale Files Policy

To edit an existing policy, open the Stale Files settings screen and click the **Edit** icon on the row you want to modify. When editing a policy, the same options are available as when creating a new policy, as described in the section above. 

However, when editing an active policy, the Overview step includes a **More Details** tile that shows the following:

* **Applied To** - the number of workspaces the policy is applied to
* **Created By** - the name of the user who created the policy

## Where to Find Stale Files and What to Do with Them

Once your Stale Files policies are configured and your files have been assessed against the applied policies, stale content information can be found in the following ways: 

* On the **Dashboard**, the **Storage tile** has the **Archive Opportunities** section, which shows how much storage across your tenant is currently classified as stale and can be moved out of active storage if stale files are archived.
  * Clicking the Optimize Storage button on the Storage tile, opens the [Storage Metrics report](../../storage-management/storage-reports.md).
    * On the **Potential Savings** tile, clicking Stale Files opens the **Stale Files - Potential Savings** view for the report where you can see which workspaces hold the most stale content and how much storage archiving stale files could move out of active storage on each.
* **Selecting a specific workspace in the [Site Storage Metrics report](../../storage-management/storage-reports.md#site-storage-metrics)** and selecting the **Stale Files** view for the report. 
  * This lists the individual files classified as stale on that workspace, and the **Archive up to X GB** section of the Storage Optimization Opportunities tile shows the total that can be moved out of active storage.

From there, you have two options for what to do with the stale files you found:

* **Archive them in bulk** using the [Archive Stale Files action](../../storage-management/free-up-storage.md#archive-stale-files) - available on both the Storage Metrics and Site Storage Metrics reports. 
  * This archives every file currently classified as stale on the selected workspace(s) in a single operation.
* **Review or clean up individual files** directly from the Site Storage Metrics view by using the standard [Archive Files](../../storage-management/free-up-storage.md#archive-files), [Delete Files](../../storage-management/free-up-storage.md#delete-files), or [Clean Up File Versions](../../storage-management/free-up-storage.md#clean-up-action-on-site-storage-metrics-report) actions on the files you select.

:::tip
**Archiving is reversible.** Archived files stay in the same location in SharePoint and keep their permissions and metadata. Anyone with access can reactivate a file without admin approval or a reactivation fee. Files archived in the last 7 days reactivate instantly; older files can take up to 24 hours. See [Reactivate Archived Files](../../storage-management/free-up-storage.md#reactivate-archived-files).
:::

## Related Articles

* [Set Up Policies](../automated-workflows/set-up-policies.md)
* [Rules](../automated-workflows/policy-automation.md)
* [Storage Management Overview](../../storage-management/storage-management-overview.md)
* [Free Up Storage](../../storage-management/free-up-storage.md)
* [Configure Storage Management](../../configuration/configure-storage-management.md)
* [Storage Reports](../../storage-management/storage-reports.md)

