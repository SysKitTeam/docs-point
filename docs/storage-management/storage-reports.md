---
description: Storage Reports provide information on your tenant-wide storage consumption.
---

# Storage Reports

In this article, you can locate information on:

* [Storage Metrics](storage-reports.md#storage-metrics)
* [Site Storage Metrics](storage-reports.md#site-storage-metrics)
* [File Storage Details](storage-reports.md#file-storage-details)

Use the Storage Metrics report to view your **tenant-wide storage consumption** and **determine if you're at risk of running out of storage**, the Site Storage Metrics report to gain **insight into the storage used by a particular site** and identify any potentially unusual spikes, and the File Storage Details report to view all of the versions of your selected file with the most important information about each version.

:::info
**Please note!**  
You can save custom views for your reports based on your needs and preferences. [For more details on this, take a look at the Save Custom Views article.](../configuration/custom-views.md)
:::

## Storage Metrics

The Storage Metrics report displays your tenant-wide storage consumption over time. &#x20;

This report lets you check if you are at risk of running out of storage. You can then decrease clutter by optimizing or expanding your storage capability.

### Generate Storage Metrics Report

* **Click the Reports button** located on the left side of the screen.
* **Select Storage in the filter**; you can find it in the upper left corner.
* **Click the Storage Metrics report** to generate the report.

### Report Data

Once the report is generated successfully, the following information is available:

* **The SharePoint Storage tile** on the left side shows:
  * **The percentage of active storage** out of your active storage quota.
  * **The version limit** for the workspace, if one is applied.
  * If activated, **the size of your Microsoft 365 Archive storage**, with details on how much is spent of archived sites compared to archived files 
    * Sites archived via In-place Archival (Read-only) are not included in this figure; they still count towards your active storage. For the differences between the two methods, see the [SharePoint site archival options](../governance-and-automation/automated-workflows/inactive-workspaces-admin.md#sharepoint-site-archival-options).
    * The size reported for an archived site is not fixed; it can decrease over time even without reactivation, for example as items in its recycle bin expire or retention policies remove content.

* **The Potential Savings tile shows how much storage you can save** by:
  * Archiving **Inactive Workspaces**
  * Archiving **Stale Files** 
    * The number shown is he total size of tenant-wide files currently classified as stale by your [Stale Files policies](../governance-and-automation/stale-files/stale-files-admin.md) 
      * Clicking **Stale Files** opens the **Stale Files - Potential Savings** view for the report, where you can see which workspaces have the most stale content
  * Cleaning up **file versions older than** X months 
  * Cleaning up **everything but the last** X number of file versions
  * You can **set your values for X** through Settings > Storage Management, which you can quickly access by **clicking the Settings button in the top right corner of the tile**

* **The Storage Trend chart** shows a graph that depicts your active storage, archived files and archived sites usage across time, with the ability to select your own time frame to view storage in the last: 
  * 180 days
  * 1 year
  * 2 years
  * Custom period
  * The division into active storage, archived files, and archived sites is shown only for dates after Syskit Point started collecting archive data in your environment; for earlier dates, the chart shows your total storage

The following data will be displayed in the columns:

* **Name**; the name of the site.
  * Clicking the name opens the Site Storage report for the selected workspaces.
* **Size**; shows the size of the site.
* **Last 180 Days**; shows the storage trend for a site during this period along with an arrow that signifies the growth or reduction. Hovering above it gives you a percentage of how much.
  * By default, the Last 180 Days column is shown on the report, but the following views are also available: **Largest Growth in last 7 days, Largest Growth in last 30 days, Largest Growth in last 90 days**, **Stale Files - Potential Savings**, and **Partially Synced Sites**.
* **State**; show the state of the site, whether it is active, archived, or other.
  * Keep in mind that sites archived via In-place Archive still count towards your active storage usage. Sites archived via Microsoft 365 Archive no longer consume your active storage quota; this archived data incurs costs only if your total storage (active and archived) exceeds your licensed quota.
* **Storage Limit**; show the storage limit for the site.
* **% of Limit**; shows the percentage of how close to the storage limit your site is.
  * Files archived within a site via Microsoft 365 Archive still count towards the site's Size and % of Limit, even though they no longer count towards your tenant's active storage quota.
* **Alert on % of Limit**; shows the percentage at which you are alerted of being close to your storage limit.
* **Last Activity**; shows the date the last activity on the site happened.
* **Version Limit**; shows the version limit applied to the workspace.
  * [For more details, take a look at the Storage Versioning Limits article.](../storage-management/versioning-limits.md)
* **Last Storage Sync**; shows when the last storage sync for the workspace was performed.
* **Storage Sync Status**; shows the current status of the storage sync for the workspace.

:::info
**Please note:** If the **Last Activity column is empty** for a workspace, it means that the last activity for that workspace was performed before Syskit Point was deployed. Additionally, the activity is older than the retention period for the Microsoft 365 audit logs and can no longer be collected and processed by Syskit Point.

Storage data for workspaces is collected from the **date of your initial Syskit Point deployment**.

**If your Point was deployed before the Storage Management feature** integration, the data is collected from the date you **update your Syskit Point version** to the one that contains the Storage Management feature.
:::

### Partially Synced Sites

Syskit Point doesn't sync SharePoint lists or subsites with more than 1 million items, so data for the sites that contain them is incomplete. When one or more sites are partially synced, the following is available on the Storage Metrics report:

* **An info message above the grid** shows how many sites are partially synced
  * **Clicking Show sites** applies the **Partially Synced Sites** view, which shows only the partially synced sites
  * The **Partially Synced Sites** view is also available in the views dropdown, even after you dismiss the message
  * **Clicking Learn about large lists** opens the [Large Lists and Subsites Sync Limit article](../faq/large-lists-sync-limit.md)
* **Partially synced sites are marked with a warning icon** next to the site name; hover over the icon to see why the data is incomplete
* **Selecting a partially synced site** shows the **Not synced** section in the side panel, which lists the lists and subsites that aren't synced, with their type and number of items

## Site Storage Metrics

The Site Storage Metrics report displays your storage consumption across your sites over time. 

The report lets you check the amount of storage used by sites in your tenant. This makes it easier to maintain and organize your sites to optimize storage per site.

### Generate Site Storage Report

* **Click the Reports button** located on the left side of the screen.
* **Select Storage in the filter**; it can be found in the upper left corner.
* **Click the Site Storage Metrics report** to proceed.

### Selection & Filters

Once the Site Storage Metrics report is clicked, the Selection step opens, with the following information available:

* **Name**; shows the name of the workspace
* **URL**; shows the URL for the workspace
* **Primary Admin**; shows who the primary admin is of the workspace
* **Last Modified**; shows when the workspace was last modified
* **Storage Used**; shows the current used storage of the workspace
* **Storage Limit**; shows the storage limit for the workspace
* **Storage Warning Level**; shows the storage level at which you are warned that you are approaching the limit

**Clicking on a workspace** generates the Site Storage Metrics report for that specific workspace.

### Report Data

On the Site Storage Metrics report for the individual workspace, the following information can be found:

* **The Site Storage Usage tile** with the **name of the workspace** shows: 
  * **The amount of used storage** shown as active, archived and available storage (if you have Microsoft 365 Archive), out of the total amount of available storage for your workspace.
  * **The version limit** for the workspace, if one is applied.

* **The File Type tile** shows a chart and list of the types of files on your site and the amount of storage each file takes up.
  * The File types tracked are the following:
    * **Videos**: mp4, mov, wmv, avi, avchd, webm
    * **Images**: jpeg, jpg, png, gif, raw, psd
    * **Office**: doc, docx, rtf, xls, xlsx, ppt, pptx, pdf, txt, one
    * **Other**: any extensions not categorized in one of the above groups

* **The Storage Optimization Opportunities tile** shows the amount of space you can free up by cleaning up the outdated versions of the site, including a Stale Files section that shows you can **Archive up to X GB** based on the files classified as stale by your [Stale Files policies](../governance-and-automation/stale-files/stale-files-admin.md). 
  * Clicking **Archive** lets you archive all the stale files on the workspace. [For more details on archiving stale files, take a look at this article.](../storage-management/free-up-storage.md#archive-stale-files)

* **The Site Trend chart** shows a graph that depicts your active and archived site storage usage across time, with the ability to select your own time frame to view site storage in the last: 
  * 180 days
  * 1 year
  * 2 years
  * Custom period

The Largest Files & Folders section of the report is, by default, set as a **Files Only view**, which means it shows a list of all files on the site. You can change the report to be seen as the **Site Structure view** by clicking the **Show by:** button located on the top right side of the Largest Files & Folders part of the report.

The following additional views are available from the view dropdown:

* **Archived Files**
* **Images**
* **Office files**
* **Other files**
* **Stale Files**
* **Videos**
* **Without Activity in the last 180 Days**
* **Without Activity in the last 365 Days**
* **Without Activity in the last 90 Days**


The following data will be displayed in the columns:

* **Name**; the name of the site.
  * Clicking the name opens the Site Details page of the selected workspaces.
  * Clicking the arrow symbol next to the name expands the site details to show all content included on the site.
* **Type**; shows what type of site or content it is.
* **Extension**; shows any extensions to the site or content.
* **Size**; shows the size of the site or content.
* **Size (All Versions)**; shows the amount of storage taken by the site or specific content within the workspace.
* **Size (% of the site storage)**; shows the percentage of storage used by the site or content.
* **File Versions**; shows the versions of the files.
* **Author**; shows the author of the content.
* **Storage Limit**; shows the storage limit for the site.
* **Last Activity**; shows the date the last activity on the site or content happened.

**Selecting the site** or one or more of the files included in the site provides the following actions in the **Manage section** on the right side of the screen:

* **Clean Up File Versions**
* **Delete Files** 
* **Archive Files** 
* **Archive Stale Files** 
* **Reactivate Files**
* **Open Recycle Bin**

 [For more details on all the storage management actions, please take a look at the Free Up Storage article.](../storage-management/free-up-storage.md)

:::info
**Please note!** The Clean Up File Versions action is only available in the Governance plan or above. See the [pricing page](https://www.syskit.com/products/point/pricing/) for more details.
:::

## File Storage Details

:::info
**The File Storage Details Report** is only available in the Governance plan or above. See the [pricing page](https://www.syskit.com/products/point/pricing/) for more details.
:::

The File Storage Details report displays all of the versions of the selected file, with the most important information about each of the versions.

The report lets you check on the amount of storage used by files in your tenant. This makes it easier to track and organize your content on specific sites to optimize storage.

### Generate File Storage Details Report

* **Click the Reports button** located on the left side of the screen.
* **Select Cleanup & Health Check in the filter**; it can be found in the upper left corner.
* **Click the Site Storage Metrics report** to generate the report.
* Under the Largest Files & Folders section, **click the arrow next to the folders** to expand them until you reach the list of files within the folder.
* **Click the name of the file** for which you want to generate the report.

### Report Data

Once the site report is successfully generated, the following information is available at the top of the report:

* **The amount of storage** used by all versions of this file expressed in bytes.
* **The amount of storage used** that is older than 30 days.
* **The size of all versions of the files** except the newest 20 versions.

Above the columns of the report, you can find:

* The file name
* The author of the file
* The URL to the site and file
* The date of the last activity on the file

The following data will be displayed in the columns:

* **Version Number** of the file.
  * The version number can be a Major version, which is represented by whole numbers (e.g., 1.0), or a Minor version, which is represented by decimal numbers (e.g., 1.3). If your document library is configured to use Check In/Check Out, every change made by a user with a checked-out document will create a minor version. On the other hand, lists usually only have Major versions.
* **Created on**; the date the version of the file was created.
* **Created by**; the person by whom this file version was created.
* **Size**; shows the size of the file version.

You can also **export this report as a PDF or Excel file**, or **schedule it**, to have it regularly delivered to your email.

**Selecting one or more of the file versions** provides the **action to Delete Version**, located on the right side of the screen under the **Manage section**.