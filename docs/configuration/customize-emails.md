---
description: This article explains how to customize e-mails within Syskit Point.
---

# Customize E-mails

{/* TODO (PM): Confirm plan availability. The PM brief states there is no pricing influence. */}

:::info
**Customized E-mails** are available in the Security & Compliance plan and higher tiers. See the [pricing page](https://www.syskit.com/products/point/pricing/) for more details.
:::

Syskit Point **provides the option to customize e-mails sent to site owners** as a part of **Workspace Review**, **Inactive Workspaces**, **Access Review tasks** (replaced by Workspace Review), and other policy tasks.

E-mails are also used to receive [scheduled reports](../governance-and-automation/scheduled-reports.md) available in the **Reports** section of Syskit Point. 

You can customize e-mails in a **visual editor**, without editing HTML files. The following aspects of the e-mails can be customized:

* **Header and footer images** shared by all e-mails
* **Subject** of each e-mail template
* **Body** of each e-mail template, including the wording, the order of the content, and links to your internal resources
* **Style** of any element in the e-mail

Each policy has its own set of e-mail templates, so you can use different wording for different policies.

:::warning
**Please note!**  
Only Syskit Point Admin users can customize e-mails.
:::

:::info
**Upgrading from a previous version?**  
Your existing e-mail customizations are safe, and **nothing changes for recipients until you review and save the new templates**. See the [Upgrade from Previous Versions](#upgrade-from-previous-versions) section for details.
:::

{/* TODO (PM): Confirm exact UI labels for the tab, sections, statuses, and buttons. */}

## Customize E-mail Templates

To customize e-mails, navigate to **Settings** > **E-mail** > **Customize e-mail templates**. The tab is located next to the **E-mail delivery** and **Scheduled e-mails** tabs.

Here you can:

* Define the [shared layout](#shared-layout) used in all e-mails
* [Find the template](#e-mail-templates-list) you want to customize
* [Edit the template](#edit-an-e-mail-template) in the visual editor
* [Preview the template and send a test e-mail](#preview-and-send-a-test-e-mail)
* [Save and use the template](#save-and-use-a-template)
* [Reset the template to default](#reset-a-template-to-default)

![Customize E-mail Templates](../../static/img/customize-emails-templates-tab.png)

### Shared Layout

The **Shared layout** contains the **header** and **footer** images. You upload them once, and **they appear in every e-mail Syskit Point sends**.

{/* TODO (PM): Confirm whether the Shared layout replaces the previous logo and banner settings, and confirm supported formats and recommended image sizes. */}

To define the shared layout:

* **Navigate to Settings > E-mail > Customize e-mail templates**
* **Open the Shared layout section**
* **Upload the header image**
* **Upload the footer image**
* **Click Save** to save your changes

![Shared Layout](../../static/img/customize-emails-shared-layout.png)

:::info
**Hint!**  
**Modifying the header and footer is a global action**, meaning that it **will affect all e-mails**.
:::

### E-mail Templates List

The list shows **every e-mail template** Syskit Point sends. To find the template you want to customize, **filter the list by policy**.

The status of each template shows whether it was changed:

* **Customized** - the template was edited and saved
* **Needs review** - the template was imported from a previous version and has to be reviewed before it is used; see the [Upgrade from Previous Versions](#upgrade-from-previous-versions) section for details

Templates without a status use the default Syskit Point version.

For more information on which e-mail each policy sends and who receives it, [take a look at the E-mail Templates Overview article](email-templates-overview.md).

![E-mail Templates List](../../static/img/customize-emails-templates-list.png)

### Edit an E-mail Template

To edit an e-mail template, **click the template** in the list. The template opens in the visual editor, where you can:

* **Edit the subject** of the e-mail
* **Edit the body** of the e-mail, for example, to change the wording, reorder the content, or add links to your internal documentation or training videos
* **Change the style of any element**, for example, fonts, colors, and alignment

No HTML knowledge is needed.

{/* TODO (PM): Document dynamic fields (e.g., workspace name, due date, action links) if they are available in the editor, and whether they can be removed. */}

![Edit an E-mail Template](../../static/img/customize-emails-editor.png)

### Preview and Send a Test E-mail

Before you put a template in use, you can check what the recipients will see:

* Click **Preview** to see what the e-mail looks like when sent
* Click **Send test e-mail** and enter an e-mail address to receive the e-mail in your inbox

Both options **include your unsaved changes**, so you can check the result before anyone receives the e-mail.

### Save and Use a Template

When you are satisfied with your changes, click **Save and use**. A confirmation dialog opens, reminding you that the new version is used for the next e-mail Syskit Point sends. Confirm to save your changes.

The template is then marked as **Customized** in the list.

![Save and Use](../../static/img/customize-emails-save-and-use.png)

:::warning
**Please note!**  
**Saved templates take effect immediately.** The next e-mail Syskit Point sends uses the new version.
:::

### Reset a Template to Default

To bring back the default Syskit Point version of a template, open the template and click **Reset to default**.

{/* TODO (PM): Confirm whether Reset to default is available per template only, or also for all templates and the Shared layout. */}

## Upgrade from Previous Versions

**Your existing e-mail customizations are safe.** Recipients keep getting the same e-mails until you decide otherwise. What happens during the upgrade depends on how you customized e-mails before.

### Customers Without Customized HTML Templates

If you only customized the **logo**, **banner**, **subject**, or **custom message**, or did not customize e-mails at all, **the upgrade is automatic**:

* Your logo, banner, subjects, and custom messages are moved to the new templates
* No approval is needed
* Recipients get the same e-mails as before

The only change is the new interface, which you can use to customize the e-mails further.

### Customers With Customized HTML Templates

If you uploaded customized HTML templates, as described in the [E-mail Templates](#e-mail-templates) section:

* **Your templates are imported automatically** the first time a Syskit Point Admin opens the **Customize e-mail templates** tab
* Imported templates are marked as **Needs review** in the list
* **Recipients keep getting the old e-mail** until you review the template and click **Save and use**

There is no deadline to switch to the new templates.

![Needs Review](../../static/img/customize-emails-needs-review.png)

:::warning
**Please note!**  
Some formatting may not carry over exactly from your customized HTML templates. **Review each imported template** using [Preview](#preview-and-send-a-test-e-mail) and **Send test e-mail** before you click **Save and use**.
:::

## Previous Versions

{/* TODO (PM): Add the Syskit Point Enterprise version that introduces the Customize e-mail templates tab. */}

The steps below apply if the **Customize e-mail templates** tab is not yet available in your Syskit Point environment.

In previous versions, e-mail customization can be performed in two locations within Syskit Point Settings:

* **General Settings &gt; E-mail section** 
* **Governance Settings &gt; Access Review Options** 

The following aspects of the e-mails can be customized:

* **Logo**
* **Banner**
* **Subject**
* **Additional message in the body of the e-mail**

### E-mail Settings

In E-mail settings, you can define:
 * **A global logo** that is used in all e-mails sent by Syskit Point
   * The recommended size for the logo is 512x50px
   * It is best to use a PNG image with a transparent background
 * **A global e-mail banner** that is used in all e-mails sent from Syskit Point
   * The recommended banner size is 600x170px 

To define a logo used in all e-mails:
* **Navigate to the E-mail Settings screen \(1\)**. 
* **Scroll down to see the Customize Logo section**
* **Drag and drop your logo file \(2\)** to define your logo; keep in mind the supported file formats - JPEG and PNG
* **Click Save \(3\)** to save your changes

![Customize Logo](../../static/img/customize-emails-define-logo.png)

To define a banner used in e-mails:
* **Navigate to the E-mail Settings screen \(1\)**. 
* **Scroll down to see the Customize Banner section**
* **Drag and drop your banner file** to define your banner; keep in mind the supported file formats - JPEG and PNG
* **Drag the added image \(2\)** to adjust the position
* **Zoom in or zoom out \(3\)** to adjust the view
* **Click Save \(4\)** to save your changes

![Customize Banner](../../static/img/customize-emails-define-banner.png)

:::info
**Hint!**  
**Modifying the logo and banner** as described here **is a global action**, meaning that it **will affect all e-mails**.
:::

### Customize Workspace Review E-Mail

:::info
**Hint!**  
The customization affects automatic e-mails sent for workspaces with assigned Workspace Review policies. For more information on that topic, visit the [following article](../governance-and-automation/workspace-review/setup-workspace-review.md).
:::

To customize the Workspace Review e-mail, navigate to **Settings** > **General** > **E-mail** > **Customize Workspace Review E-mail (1)**. 

Here you can:
* **Customize the Workspace Review e-mail (2)** by clicking the Customize e-mail button 
* **Preview the Workspace Review e-mail (3)**

![Settings - Workspace Review E-mail](../../static/img/customize-emails-workspace-review-settings.png)

After clicking the Customize e-mail button, you will see the following sections:

* **Subject (1)** -  only applies to the Workspace Review e-mail sent to the owners and administrators
* **Upload new banner image (2)** - only applies to the Workspace Review e-mail sent to the owners or administrators; initially, a default banner image is set up
* **Define custom message (4)** - only applies to the Workspace Review e-mail sent to the owners or administrators

When finished, click the **Confirm button (5)** to save your changes.

![Customize Workspace Review E-mail](../../static/img/customize-emails-workspace-review-dialog.png)

:::warning
**Please note!** 
The custom message can contain **plain text** or **HTML**. A **link has to be defined in the HTML form** `<a href="URL">LinkDisplayText</a>` where `URL` represents a web address to a web resource, and the `LinkDisplayText` is an arbitrary text that will be displayed in the e-mail, and, when clicked, lead to the defined URL.
:::

You can immediately see the e-mail changes by clicking the **Preview e-mail button**, and a preview dialog opens, showing what your e-mail would look like when sent.


### Customize Inactive Workspaces E-Mail

:::info
**Hint!**  
The customization affects automatic e-mails sent for workspaces with assigned Inactive Workspaces policies. For more information on that topic, visit the [following article](../governance-and-automation/automated-workflows/inactive-workspaces-admin.md).
:::

To customize the Inactive Workspace e-mail, navigate to **Settings** > **General** > **E-mail** > **Customize Inactive Workspace E-mail (1)**. 

Here you can:
* **Customize the Inactive Workspace e-mail (2)** by clicking the Customize e-mail button 
* **Preview the Inactive Workspace e-mail (3)**

![Settings - Workspace Review E-mail](../../static/img/customize-emails-inactive-workspace-settings.png)

After clicking the Customize e-mail button, you will see the following sections:

* **Subject (1)** -  only applies to the Inactive Workspace e-mail sent to the owners and administrators
* **Upload new banner image (2)** - only applies to the Inactive Workspace e-mail sent to the owners or administrators; initially, a default banner image is set up
* **Define custom message (4)** - only applies to the Inactive Workspace e-mail sent to the owners or administrators

When finished, click the **Confirm button (5)** to save your changes.

![Customize Workspace Review E-mail](../../static/img/customize-emails-inactive-workspace-dialog.png)

:::warning
**Please note!** 
The custom message can contain **plain text** or **HTML**. A **link has to be defined in the HTML form** `<a href="URL">LinkDisplayText</a>` where `URL` represents a web address to a web resource, and the `LinkDisplayText` is an arbitrary text that will be displayed in the e-mail, and, when clicked, lead to the defined URL.
:::

You can immediately see the e-mail changes by clicking the **Preview e-mail button**, and a preview dialog opens, showing what your e-mail would look like when sent.


### E-mail Templates

The **E-mail Templates** section in E-mail Settings lets you download the Syskit Point built-in templates, edit them to match your organization's requirements, and upload your customized versions. You can also reset all e-mail templates to their default setting.

This is useful when you want to, for example, add organization-specific legal disclaimers or footer content to e-mails or adjust the HTML structure of a template to match your company's branding guidelines.

:::warning
**Please note!**  
**Uploaded templates take effect immediately.** All e-mails sent after the upload will use the new templates.
:::

:::warning
**Please note!**  

E-mail templates apply globally. Some templates are **shared across all policies that use them**:

* `GroupByResolverAndPolicyTypeTemplate`
* `GroupByPolicyTypeWithSeparateReassignemailTemplate`
* `GroupByPolicyTypeRiskAcceptedTemplate`
* `GroupByNewOwnerTemplate`

These templates are used by the **Not Enough Owners**, **Too Many Owners**, **Orphaned Workspaces**, and **Inactive Workspaces** policies. If you edit any of them, the changes apply to **every policy** that uses the template. It is not possible to customize a template for a single policy.

If you want per-policy wording, use the **subject, banner, and custom message** customization available for individual policies, for example **Workspace Review** and **Inactive Workspaces**. For the full list of templates and the policies that use them, [take a look at the E-mail Templates Overview article](email-templates-overview.md).
:::

To manage e-mail templates, navigate to **Settings** > **General** > **E-mail** > **E-mail Templates**.

Here you can:

* **Download Templates (1)** - clicking this downloads a zip file containing all e-mail templates included by default in Point. The zip file you receive contains two folders:
  * **Default** - this folder always contains the original built-in templates.
  * **Custom** - this folder is included only when there are customized templates and contains the modified templates.
* **Upload Templates (2)** - clicking this lets you upload a zip file containing your modified templates to apply them. Two rules apply:
  * HTML files must be in the root of the zip, not in subfolders.
  * The file name must match the original template name exactly. 
    * Files with unrecognized names are ignored.
* **Reset All to Default (3)** - clicking this removes all customized templates and reverts to the default built-in Point templates.
* Clicking **Save (4)** stores any changes you made. 


![Access Review - E-mail Preview](../../static/img/customize-emails-e-mail-templates.png)