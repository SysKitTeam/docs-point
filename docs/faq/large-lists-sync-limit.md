---
description: This article explains why Syskit Point doesn't sync SharePoint lists and subsites with more than 1 million items, and where you can see which sites and teams are partially synced.
---

# Large Lists and Subsites Sync Limit

**Syskit Point doesn't sync SharePoint lists or subsites with more than 1 million items.** Microsoft doesn't recommend lists or subsites of this size, and excluding them from sync keeps syncing fast and stable. The rest of the site is synced as usual, but the data Syskit Point shows for that site or team is incomplete. Such sites and teams are **partially synced**.

The lists and subsites that aren't synced are still shown in Syskit Point, together with their type and number of items, so you always know what exists, why it isn't synced, and where data may be incomplete. You can't drill into them, though, because Syskit Point doesn't collect their data.

To include these lists and subsites in sync, [please contact Syskit support](https://support.syskit.com/hc/en-us/requests/new?ticket_form_id=21891417027473).

## Where to Find Partially Synced Sites and Teams

### Storage Metrics Report

When one or more sites are partially synced, the **Storage Metrics** report shows an **info message (1)** above the grid with the number of affected sites, and marks each partially synced site with a warning icon. Click **Show sites** in the message to apply the **Partially Synced Sites** view, which shows only the partially synced sites.

![Large Lists Sync Limit - Storage Metrics](../../static/img/large-lists-sync-limit-view-details-storage.png)

To see which lists and subsites aren't synced for a site:

* **Select the Partially Synced Sites view (1)** to see only the partially synced sites
  * The view is also available after you dismiss the info message
* **Select a site** to open the **Not synced section (2)** in the side panel, which lists the lists and subsites that aren't synced, with their type and number of items

![Large Lists Sync Limit - Storage Metrics - Not Synced](../../static/img/large-lists-sync-limit-view-details-storage-selected.png)

### Sites and Teams & Groups Overviews

On the [Sites](../microsoft365-inventory/sites.md) and [Teams & Groups](../microsoft365-inventory/microsoft-teams-and-groups.md) overviews, partially synced sites and teams are marked with a warning icon next to their name. Hover over the icon to see why the data for the site or team is incomplete.

To see which lists and subsites aren't synced:

* **Hover over the Sync button** on the Sites or Teams & Groups overview and **click View Details**
  * The **Sync Status** screen opens, with a message at the top when any lists or subsites are excluded from sync
* **Click View Details (1)** in the message to open the [Items Excluded from Sync report](#items-excluded-from-sync-report)

![Large Lists Sync Limit - Sync Status](../../static/img/large-lists-sync-limit-view-details.png)

### Site and Team Details

On the details screen of a partially synced site or team:

* **The General Info tile shows Sync status: Partial**, with a warning icon
* **The Content tile shows an info message** with the number of lists and subsites that aren't synced
  * **Click View Details (1)** to open the [Items Excluded from Sync report](#items-excluded-from-sync-report) filtered to that site or team
* **The lists and subsites that aren't synced are listed in the Content tile** with a warning icon, and the **Items** column shows how many items each one contains
  * The same information is shown when you click **Explore** on the Content tile

![Large Lists Sync Limit - Content Tile](../../static/img/large-lists-sync-limit-view-details-content.png)

### Items Excluded from Sync Report

The **Items Excluded from Sync** report lists all lists and subsites that are excluded from sync across your tenant, including the ones with more than 1 million items. You can open the report:

* By clicking **View Details** in the message on the **Sync Status** screen, as described [above](#sites-and-teams--groups-overviews)
* By clicking **View Details** in the Content tile on the site or team details screen, as described [above](#site-and-team-details); the report is then filtered to that site or team

The report shows the following columns:

* **Name** of the list or subsite
* **Connected Site** - where the list or subsite is located
* **Object Type** - for example, List
* **Items** - the number of items the list or subsite contains
* **Reason** - why the list or subsite is excluded from sync
* **Last Seen On** - when Syskit Point last found the list or subsite during sync
* **Url** of the list or subsite

The Items Excluded from Sync report can be **exported as PDF, CSV and XLSX files**. There is also the **option to schedule the report**.

:::info
**Please note!**  
For lists and subsites that were excluded from sync before Syskit Point started collecting the number of items, the **Items** column stays empty until the site is synced again.
:::

## Related Articles

* [Collect Microsoft 365 Data](../get-to-know-syskit-point/collect-office-365-data.md)
* [Storage Reports](../storage-management/storage-reports.md#partially-synced-sites)
* [Sites](../microsoft365-inventory/sites.md)
* [Microsoft Teams & Groups](../microsoft365-inventory/microsoft-teams-and-groups.md)
