---
description: This article provides an overview of the Workspace Review Wizard Sharing step from a workspace owner's perspective.
---

# Workspace Review Sharing

The first screen on the Sharing step is the task overview. This step heavily depends on what [sections were selected during the setup process of the Workspace Review policy.](../../governance-and-automation/workspace-review/setup-workspace-review.md) 

If a **checkbox isn't selected, this section does not appear during the Sharing step**.

On the task overview screen, you can find information on what is expected of you for this step:

* You'll be asked to **review what's been shared from your workspace**. 
  * Carefully going through and removing unnecessary access helps keep your data safe. 

* Explanation of how many sections this step has: 
  * [**Expired Links (1)**](#remove-expired-links) 
  * [**Unused Links (2)** ](#remove-unused-links) 
  * [**Shared with Anyone (3)**](#review-anyone-links) 
  * [**Shared with People in Your Organization (4)**](#review-links-shared-with-people-in-your-organization) 
  * [**Review All Sharing Links (5)** ](#review-all-shared-files)
    * Please note, if a section was not selected during setup, it will not appear here

* The **Review button (5)**, which you can click when you're ready to start your review.

![Workspace Review - Sharing Step - Overview](../../../static/img/workspace-review-sharing-step-overview.png)

:::warning

**Please note the following:**
* If there are no Sharing Links to report, this step in the review is automatically skipped. Each section that does not have data to report is automatically skipped. 
 
* Each section has **one remove action** that works for all link types, including main links, classic links, and people with direct access.
  * Since SharePoint does not allow deleting a hero/main link, the remove action changes main links to `Only people added`, so only the people you shared the file or folder with directly keep access. Other links are deleted.
  * [For more details, take a look at the Hero Links article.](../../reporting/hero-links.md)
  * The progress notification and the **Actions** page show the name of the action you ran, for example, **Remove Anyone Access**.

:::


## Remove Expired Links

After **clicking the Review button**, the Remove Expired Links section opens where you can review and remove **expired sharing links that are no longer valid**. 

On this screen, you can find the following:

* **Remove Expired Links (1)** action button next to the name of the workspace, which removes all expired links in this section

The columns available are: 

* **Name (2)** of the content shared 
* **Accessible to (3)** - shows who can use the link
* **Access (4)** - the level of access given through the link, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`; these are the same values as in the **Access level** column on the [Sharing Links report](../../reporting/external-sharing-reports.md#sharing-links)
  * For password-protected Anyone links, `(password protected)` is added after the value, for example, `can view (password protected)`
* **Expiration Date (5)** - shows when the link is set to expire
* **Last Used (6)** - the date the content was last used
* **Sensitivity label (7)** - shows if there is a sensitivity label assigned to the content
* **Link Created On (8)** - shows when the link was created
* **Recommendation (9)** - provides a recommendation from Syskit Point on what actions should be taken. The column is shown next to the actions only when at least one item in the section has a recommendation, and items with a recommendation are listed first by default. The following recommendation could be suggested:
   * **Expired Links** - expired sharing links are no longer valid. You can safely remove them to reduce clutter and keep your workspace clean and secure 
* The **Remove Expired Link (10)** action
  * Clicking this action opens the **Remove Expired Link** confirmation dialog, where you need to confirm the removal of the expired link
  * Since expired links already stopped working, no one loses access when you remove them

The **Sharing link type** column, which shows whether a link is the main link of a file or folder or another type of link, is hidden by default but can be selected from the column chooser.
  
![Workspace Review - Sharing Step - Expired Links](../../../static/img/workspace-review-sharing-step-expired.png)

Once you've completed the actions you want to take, clicking Next takes you to the next section of this step.

## Remove Unused Links

In the **Remove Unused Links** section, you can identify and remove **unused sharing links to ensure links are cleaned up and the workspace remains secure**. 

On this screen, you can find the following:

* **Remove Unused Links (1)** action button next to the name of the workspace, which removes access through all unused links in this section, including main links

The columns available are: 

* **Name (2)** - the name of the content
* **Accessible to (3)** - shows who can use the link
* **Access (4)** - the level of access given through the link, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`; these are the same values as in the **Access level** column on the [Sharing Links report](../../reporting/external-sharing-reports.md#sharing-links)
  * For password-protected Anyone links, `(password protected)` is added after the value, for example, `can view (password protected)`
* **Expiration Date (5)** - shows when the link is set to expire
* **Last Used (6)** - the date the content was last used
  * If a link has no usage date, a tooltip in this column explains why the date is missing
* **Sensitivity Label (7)** - shows if there is a sensitivity label assigned to the content
* **Link Created On (8)** - shows when the link was created
* **Recommendation (9)** - provides a recommendation from Syskit Point on what actions should be taken. The column is shown next to the actions only when at least one item in the section has a recommendation, and items with a recommendation are listed first by default. The following recommendation could be suggested:
   * **Unused Link** - unused links are links that haven't been used in the last 30 days
* The **Remove Unused Link (10)** action
  * Clicking this action opens the **Remove Unused Link** confirmation dialog, where you need to confirm the removal of access through the unused link
  * Before you confirm, the dialog shows how many people and members of how many groups lose access, how many links are deleted, and how many main links change to `Only people added`
  * Owners and people added directly keep their access

:::info

**Please note!**  
Since SharePoint does not allow deleting a hero/main link, the **Remove Unused Link** and **Remove Unused Links** actions change main links to `Only people added` instead of deleting them. Only the people you shared the file or folder with directly keep access.

:::

![Workspace Review - Sharing Step - Unused Links](../../../static/img/workspace-review-sharing-step-unused.png)


Once you've completed the actions you want to take, clicking Next takes you to the next section of this step.

## Review Anyone Links

In the **Review Anyone Links** section, you can review **anyone links to ensure you're not sharing sensitive information with people who shouldn't have access**.

On this screen, you can find the following:

* **Remove Anyone Access (1)** action button next to the name of the workspace, which removes access to all links shared with anyone

The columns available are: 
* **Name (2)** - the name of the content
* **Access (3)** - the level of access given through the link, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`; these are the same values as in the **Access level** column on the [Sharing Links report](../../reporting/external-sharing-reports.md#sharing-links)
  * For password-protected Anyone links, `(password protected)` is added after the value, for example, `can view (password protected)`
* **Expiration Date (4)** - shows when the link is set to expire
* **Last Used (5)** - the date the content was last used
* **Sensitivity Label (6)** - shows if there is a sensitivity label assigned to the content
* **Link Created On (7)** - shows when the link was created
* **Recommendation (8)** - provides a recommendation from Syskit Point on what actions should be taken. The column is shown next to the actions only when at least one item in the section has a recommendation, and items with a recommendation are listed first by default. The following recommendations could be suggested:
   * **Expired Link** - expired sharing links are no longer valid, so you can remove them to reduce clutter and keep your workspace clean and secure
   * **Unused Link** - unused links are links that haven't been used in the last 30 days
* The **Remove Anyone Access (9)** action
  * Clicking this action opens the **Remove Anyone Access** confirmation dialog, where you need to confirm the removal of access for anyone using the link
  * Before you confirm, the dialog shows how many people and members of how many groups lose access, how many links are deleted, and how many main links change to `Only people added`
  * Owners and people added directly keep their access

:::info

**Please note!**  
Since SharePoint does not allow deleting a hero/main link, the **Remove Anyone Access** action changes Anyone main links to `Only people added` instead of deleting them. Only the people you shared the file or folder with directly keep access.

:::

![Workspace Review - Sharing Step - Shared with Anyone](../../../static/img/workspace-review-sharing-step-anyone.png)

Once you've completed the actions you want to take, clicking Next takes you to the next section of this step.

## Review Links Shared with People in Your Organization

In the **Review Links Shared with People in Your Organization** section, you can review **links to ensure you're only sharing information that everyone in your organization should see**.

On this screen, you can find the following:

* **Remove Organization Access (1)** action button next to the name of the workspace, which removes access to all links shared with people in your organization

The columns available are: 

* **Name (2)** - the name of the content
* **Access (3)** - the level of access given through the link, for example, `can view`, `can view, but not download`, `can edit`, or `can upload files to the folder`; these are the same values as in the **Access level** column on the [Sharing Links report](../../reporting/external-sharing-reports.md#sharing-links)
* **Expiration Date (4)** - shows when the link is set to expire
* **Last Used (5)** - shows when the link was last used
* **Sensitivity Label (6)** - shows if there is a sensitivity label assigned to the content
* **Link Created On (7)** - shows when the link was created
* **Recommendation** - provides a recommendation from Syskit Point on what actions should be taken. The column is shown next to the actions only when at least one item in the section has a recommendation, and items with a recommendation are listed first by default. The following recommendations could be suggested:
   * **Expired Link** - expired sharing links are no longer valid, so you can remove them to reduce clutter and keep your workspace clean and secure
   * **Unused Link** - unused links are links that haven't been used in the last 30 days
* The **Remove Organization Access (8)** action
  * Clicking this action opens the **Remove Organization Access** confirmation dialog, where you need to confirm the removal of access for people in your organization using the link
  * Before you confirm, the dialog shows how many people and members of how many groups lose access, how many links are deleted, and how many main links change to `Only people added`
  * Owners and people added directly keep their access


:::info

**Please note!**  
Since SharePoint does not allow deleting a hero/main link, the **Remove Organization Access** action changes organization-wide main links to `Only people added` instead of deleting them. Only the people you shared the file or folder with directly keep access.

:::

![Workspace Review - Sharing Step - Shared with Your Organization](../../../static/img/workspace-review-sharing-step-organization.png)

Once you've taken all the necessary actions, clicking Next takes you to the last step, [Summary](summary-step.md).

:::warning
**Please note!**\
If you are unsure of what to do at any point and want to **consult your co-reviewers, you can start a chat with them by clicking the Microsoft Teams icon at the top right corner** of the Syskit Point app. 
:::

## Review All Shared Files

If the Review All Shared Files option was selected for this policy, after clicking Next, the section opens where you can review all shared content to ensure only the correct people have access. 

Here, you can: 

* **Remove Access (1)** for all shared files by clicking the button next to the name of the workspace

* Use the **filters (2)** on the left to view **All** files or only **Externally Shared** files

The columns available are: 

* **Name (3)** - the name of the file or folder
* **Access (4)** - the level of access given for that file
* **Given Through (5)** - shows how the file was shared
* **Sensitivity Label (6)** - shows if there is a sensitivity label assigned to the file
* The **Remove Access (7)** action, which removes access to the selected items for people and groups with direct access, people added through links, and the links themselves
  * Clicking this action opens the **Remove Access** confirmation dialog, where you need to confirm the removal of access
  * Before you confirm, the dialog shows how many people and members of how many groups lose access, how many links are deleted, and how many main links change to `Only people added`

Main links are marked in this section and are always listed first under their file or folder. [For more details, take a look at the Hero Links article.](../../reporting/hero-links.md)

:::info

**Please note!**  
Since SharePoint does not allow deleting a hero/main link, the **Remove Access** action changes main links to `Only people added` instead of deleting them. Only the people you shared the file or folder with directly keep access.

:::

![Workspace Review - Sharing Step - Review All Shared Files](../../../static/img/workspace-review-sharing-step-all.png)