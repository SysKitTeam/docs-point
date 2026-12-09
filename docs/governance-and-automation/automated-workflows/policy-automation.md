---
description: This article explains how to set up and utilize the policy rules feature. 

---

# Rules

The Rules feature **lets you create rules for auto-applying policies** based on conditions - be it predefined in Syskit Point or your custom metadata.

:::info
Available conditions are explained in more detail in the [Conditions section](#conditions)
:::

Rules for policies make managing your environment and keeping it secure easier and more efficient. **You can define rules in Syskit Point that will automatically apply policies** (for example, Access review, Maximum or Minimum number of owners, etc.) to your newly created workspaces **without having to apply them manually**. It also means you'll need to create fewer provisioning templates to secure your environment. 

For example, let's say you want to keep an eye on the access given to all the external users included in your Private Microsoft Teams & Groups. You can set this up easily by using the Rules feature in the following way:
  * For conditions, set Privacy to Private for the first condition, and then add a second condition using Workspace Type and select the Microsoft 365 Groups & Teams from the list that will show.
  * Under policies, select Access Review and choose the External Users option.
After that, the policy will be applied across your tenant to all workspaces that fit the rule you set up. 

In this article, you can find information on the following:

* [Default Rule](#default-rule)
* [Creating Rules](#create-rules)
* [Conditions](#conditions)
* [Priority and Priority Overrides](#priority-and-priority-overrides)
* [Managing Rules](#manage-rules)
* [Quick-Start Recipes](#quick-start-recipes)
* [Best Practices for Designing Rules](#best-practices-for-designing-rules)

:::warning 
Please Note!\
To activate rules for auto-applying policies, please make sure you have already set up your policies under the policies section. [Follow this article for more information. ](../automated-workflows/set-up-policies.md)
:::

## Default Rule

**When you acquire Syskit Point, a default rule is created that applies default policies to all workspaces in your environment - Minimum 2 Owners (Default Policy), Maximum 5 Owners (Default Policy), and Orphaned Workspaces (Default Policy)**; these policies serve to give you an overview of workspaces that are potentially not configured according to best practices; 
* Default policies are configured as **detection-only policies**, meaning that **Syskit Point will not create tasks or send emails**.
* If you have already applied Policies to your workspaces, **the default rule is configured to have the lowest priority, meaning that all additional rules that you create will have precedence**.
* **The default rule is hidden from settings and cannot be modified or deleted**.

## Create Rules

To create rules for auto-applying policies, take the following steps:

* Open your Syskit Point and **navigate to Settings** and under **Governance** select **Rules (1)**
* **Click the New Rule button (2)** and a pop-up will appear

![Rules - Create Rule](../../../static/img/policy-automation-policy-settings.png)

To create the rule, fill out the following information, as requested on the pop-up:

* Under the General section, fill out the following:
  * **Rule Name (1)** - in this space, you can write your desired rule name
  * **Description (2)** - use it to describe the rule which you want to create
* Under the **Priority section (3)**, set your desired level of priority for this rule by **selecting a number (4)** from the drop-down menu
  * Priority will be **set as 1 by default** and is the number that signifies the highest priority, with the number furthest from 1 signifying the lowest priority level
  * This change also affects priorities on previously defined rules
  * For more details on this, take a look at the [Priority and Overrides section of this article](../../governance-and-automation/automated-workflows/policy-automation.md#priority-and-priority-overrides)
* When ready, **click Next to continue (5)**

![Rules - New Rule](../../../static/img/policy-automation-new-policy-first.png)

* Under the **Add Conditions (1)** section, **set the conditions for your rule (2)** by using the drop-down menu
  * Once you've set the condition, **click the Save Condition (3)** button
  * Once saved, if you want to make changes **click the edit button** 
  * Once saved, if you want to delete it, **click the delete button**
* When you're ready, **click Next to continue (4)**

:::info
Available conditions are explained in more detail in the [Conditions section](#conditions)
:::

![Rules - New Rule - Add Conditions](../../../static/img/policy-automation-conditions.png)

* Under the **Apply Policies (1)** section, you can select which policies the rule should apply for 
  * In the section **Apply following policies** select the **Add Policy (2)** button and **select your desired policy (3)** from the drop-down menu available
  * Once you've selected the policy or policies, **click the Save Policy (4)** button
  * If you've set a policy but want to change it,  **click the edit button** 
  * If you've set a policy but want to delete it, **click the delete button**
* **Click the Preview button (5)** when your preferences have been set to see how this new rule would affect your workspaces
   * By clicking preview, you can also see if there are **any “Priority Overrides”** on any of your workspace
* **Click the Create Rule button (6)** to finalize your selection

The rule is enabled once you've created it and will start applying defined policies for the workspaces that meet the defined conditions. 

![Rules - New Rule - Select Policy](../../../static/img/policy-automation-new-policy-third.png)

![Rules - New Rule - Apply Policy](../../../static/img/policy-automation-new-policy-fourth.png)


:::warning 
Please Note!
While you can create more than 10 rules for policies, **only 10 rules can be active at once**. If you already have 10 rules active, you will not be able to create new rules without disabling one or [contacting Syskit support](https://www.syskit.com/contact-us/). 
:::


## Conditions

Conditions are one of the key elements in rules, as they enable the filtering of workspaces where Syskit Point will apply the defined governance policies. 

When defining conditions, you need to:
* Select a property that is checked
  * For example, **Privacy**
* Choose an operator (where available)
  * For **Privacy**, the operator is predefined - **is set to**
* Select the value of the property that satisfies the condition
  * **Private** or **Public**

In this example, if you define the condition to state **Privacy is set to Private**, the Rule will apply the defined policies to Private workspaces only. 

There are two types of available properties you can select when setting up conditions:
* **Predefined properties**
  * Such as Privacy or workspace Name
* **Custom metadata**
  * Workspace properties defined in [Custom Metadata in Syskit Point](../../governance-and-automation/metadata/manage-custom-metadata.md) or via third-party tools and synced to Syskit Point
  * Since there is no limitation on how you should name your custom metadata or the number of custom metadata properties you create, Syskit Point focuses on supporting custom metadata types, such as number, boolean, and string
  * For example, if you define custom metadata named **Project End Date**, the data type would be set to Date; for **Project Name**, the data type would be set to Text, etc.

In the following table, you can find all predefined properties and operators currently available in Syskit Point.

  | Workspaces property | Operator(s) | Value |
  | ----- | ----- | ----- | 
  | Created | After, Before, Between | Select date in date picker |
  | Data Location | Equals, Not Equals, Starts With, Contains, Does Not Contain | Enter text |
  | Department | Is set to, Is not set to | Select one or multiple departments from available values | 
  | Hub Site | Equals, Not Equals | Select one or multiple hub sites from available values |
  | Last Activity | After, Before, Between, Within the Last, Not Within the Last | For After, Before, and Between, select date in date picker; for Within the Last and Not Within the Last, enter a number and select `Days`, `Months`, or `Years` |
  | Last Review Date | After, Before, Between, Within the Last, Not Within the Last | For After, Before, and Between, select date in date picker; for Within the Last and Not Within the Last, enter a number and select `Days`, `Months`, or `Years` |
  | Lock State | Is set to, Is not set to | Select one or more of the following values: `Unlocked`, `Read-only`, `Locked` |
  | Name | Equals, Not Equals, Starts With, Contains, Does Not Contain | Enter text |
  | Number of Admins | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Anonymous Links | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Company-Wide Links | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Guest Users | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number | 
  | Number of Inactive Guests | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Items shared externally | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Items shared with Everyone | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Owners | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Sensitive Anonymous Links | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Sensitive Company-Wide Links | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Sensitive Files | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Number of Shadow Users | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal | Enter a number |
  | Owner Company Name | Includes Any Of, Are All Within, Includes None Of | Select one or multiple values from available values |
  | Owner Country or Region | Includes Any Of, Are All Within, Includes None Of | Select one or multiple values from available values |
  | Owner Department | Includes Any Of, Are All Within, Includes None Of | Select one or multiple values from available values |
  | Owner Job Title | Includes Any Of, Are All Within, Includes None Of | Select one or multiple values from available values |
  | Owners | Includes Any Of, Includes None Of, Includes All Of | Search and select one or multiple users |
  | Privacy | Is set to, Is not set to | Select from the available values: `Private`, `Public` |
  | Primary Contact | Includes Any Of, Includes None Of | Search and select one or multiple users |
  | Project | Equals, Not Equals, Starts With, Contains, Does Not Contain | Enter text |
  | Secondary Contact | Includes Any Of, Includes None Of | Search and select one or multiple users |
  | Sensitivity Label | Is set to, Is not set to | Select one or multiple sensitivity labels from available values |
  | Sharing Settings | Is set to, Is not set to | Select one or more of the available values: `Only people in your organization`, `New and existing guests`, `Anyone`, `Existing guest only` |
  | URL | Equals, Not Equals, Starts With, Contains, Does Not Contain | Enter text |
  | Workspace Type | Is set to, Is not set to | Select one or more of the available values: `Security Group`, `Distribution List`, `Mail-Enabled Security Group`, `Microsoft 365 Group`, `Microsoft Teams`, `SharePoint Site`, `OneDrive`, `Microsoft 365 Group with Viva Engage`, `Private Channel` |

:::info
**The Does Not Contain and Is not set to operators** also match workspaces that don't have a value set for the property. For example, **Department Is not set to Finance** also applies to workspaces without a department.
:::

When using the **Hub Site** condition, note the following:
* Only sites directly associated with the selected hub site match the condition
* The hub site itself also matches the condition

When using the **Last Activity** condition, note the following:
* The last activity is the later of the site activity and the Microsoft 365 group activity of the workspace
* **Not Within the Last** also matches workspaces with no recorded activity

When using the **Owner Department**, **Owner Job Title**, **Owner Company Name**, and **Owner Country or Region** conditions, note the following:
* The values are taken from the Microsoft Entra ID attributes of the workspace owners
* **Includes Any Of** - the condition is met if at least one workspace owner has one of the selected values
* **Are All Within** - the condition is met if all workspace owners have one of the selected values
* **Includes None Of** - the condition is met if none of the workspace owners have any of the selected values
* Owners without a value for the attribute are not counted as matching any of the selected values


:::warning 
When using the **Owners** condition, note the following:
* **Includes Any Of** - the condition is met if at least one of the selected users is a workspace owner
* **Includes None Of** - the condition is met if none of the selected users are workspace owners
* **Includes All Of** - the condition is met if all selected users are workspace owners
* Workspace owners are determined the same way as on the [Inactive Workspaces report](../../reporting/analytics-reports.md#inactive-workspaces-report), with the following exceptions:
  * For **OneDrive**, the primary admin is considered the owner
  * For **Private Channels**, channel owners are considered owners
:::


Additionally, the following custom metadata types and related operators are supported:

  | Custom Metadata Type | Operator(s) |
  |-----|-----|
  | Text | Equals, Not Equals, Starts With, Contains, Does Not Contain |
  | Date | After, Before, Between |
  | Boolean (Yes/No) | Is set to, Is not set to |
  | Number | Equal, Not Equal, Greater Than, Greater Than or Equal, Less Than, Less Than or Equal |
  | Dropdown  | Is set to, Is not set to; select one or multiple options |
  | People | Includes Any Of, Includes None Of; search and select one or multiple users |

## Priority and Priority Overrides

When it comes to setting the priority for your rules and how an override is applied to them, there are a few key things to keep in mind. 

* **Manually applied policies always have the highest priority**
  * This means that even if a rule's priority is set as 1 if there is a policy that was manually applied, the rule will not apply a policy of the same type to that workspace
  * It also means that **if you have provisioning set up** and policies defined in your templates, they will **have precedence over the rules you create** for them within the Rules settings

* When considering **priority levels** for your rules, note that the **lower the number the higher the priority**
  * This means that the **highest priority rule should be set as 1** and the lowest priority rule should be set as the highest number available

* If there are **two rules that apply policies of the same type**, the rule with the **highest priority level** applies the policy
  * **Clicking Preview shows you the Priority Override** for the workspaces where the rule with the higher priority number will apply policies over the rule with a lower priority 

* If **two rules contain different policy types** that apply to the same workspace, **both rules apply the policies**

## Manage Rules

Once you save a rule, it is enabled by default, but you can still edit or remove it. 

To manage your rules, complete the following:

* **Navigate to Settings > Governance > Rules (1)**
* Under the **All Rules (1)** section, you can see a list of all rules created for your environment as well as a number that shows the number of currently active rules out of the 10 active spots available
* To **disable a rule** in order to place another rule as active, **click the Disable button (2)** located under the Manage column
   * This can be done if you fill all 10 spots open for active rules and want to replace one or in case a rule should be temporarily deactivated
* To **edit a rule** and make changes, **click the Edit button (3)** located under the Manage column
* To delete a rule and remove it from the list completely, **click the Delete button (4)** located under the Manage column

![Rules - Manage Rule](../../../static/img/policy-automation-manage-policy.png)

:::warning
If you **disable, delete, or update a rule with policies assigned to it**, any tasks related to those policies will be set as Canceled.

Additionally, by clicking on the resolve task email you received, the site in Syskit Point will show the task as canceled due to the policy having been removed from the workspace.
::: 

When the rule is **enabled again**, the **old tasks will remain as canceled**, but when triggered, a **new task will be assigned**. 

**Access Review is the only policy** where the task will **not be canceled if the rule is disabled, deleted, or updated**. 

## Quick-Start Recipes

Below, you can find some of the most common ways to use rules. **Use them as a starting point** and adapt the conditions and policies to fit your environment instead of building your rules from scratch.

:::info
Before creating a rule from a recipe, make sure the policies it uses are already set up. [Follow this article for more information.](../automated-workflows/set-up-policies.md)
:::

### Review External Access on Private Teams and Groups

Ask owners of private Microsoft Teams and Microsoft 365 Groups that have guest users to regularly review who has external access.

* **Conditions**
  * **Privacy** - Is set to - `Private`
  * **Workspace Type** - Is set to - `Microsoft Teams` and `Microsoft 365 Group`
  * **Number of Guest Users** - Greater Than - `0`
* **Policies**
  * A **Workspace Review** policy created from the **External Sharing** template
  * [For details on how to create Workspace Review policies, take a look at this article.](../workspace-review/setup-workspace-review.md)

:::info
Access Review will be retired in January 2027, so we recommend using Workspace Review policies in your rules. [For more details, take a look at the Migrate from Access Review to Workspace Review article.](../permissions-review/migrate-from-access-review-to-workspace-review.md)
:::

### Require Two Owners on New Microsoft 365 Groups

Make sure all Microsoft 365 Groups created after a specific date, for example, the date you introduced your governance process, have at least two owners, and **let Syskit Point ask owners to resolve the issue** when they don't.

* **Conditions**
  * **Workspace Type** - Is set to - `Microsoft 365 Group`
  * **Created** - After - select the date in the date picker
* **Policies**
  * A **Minimum Number of Owners** policy with the minimum number of owners set to 2 and **task delegation enabled**
  * [For details on how to create Minimum Number of Owners policies, take a look at this article.](minimum-number-of-owners-admin.md)

The [default rule](#default-rule) already applies the detection-only **Minimum 2 Owners (Default Policy)** to all workspaces. Since the default rule has the lowest priority, the policy from your new rule takes precedence on the matching groups, and Syskit Point creates tasks and sends emails as defined in the policy settings.

### Apply a Custom Inactivity Policy to SharePoint Sites

Detect inactive SharePoint sites with settings that differ from those you use for other workspaces, for example, a different inactivity period or type of archival.

* **Conditions**
  * **Workspace Type** - Is set to - `SharePoint Site`
* **Policies**
  * A custom **Inactive Workspaces** policy with your preferred settings
  * [For details on how to create Inactive Workspaces policies, take a look at this article.](inactive-workspaces-admin.md)

### Open Public Teams to Access Requests

Let end users request access to your public Microsoft Teams.

* **Conditions**
  * **Privacy** - Is set to - `Public`
  * **Workspace Type** - Is set to - `Microsoft Teams`
* **Policies**
  * An **Access Requests** policy
  * [For details on how to create Access Requests policies, take a look at this article.](../access-requests/README.md)

### Limit File Versions on Sites in a Hub

Apply the same storage versioning limit to all sites associated with a specific hub site.

* **Conditions**
  * **Hub Site** - Equals - select the hub site from the available values
* **Policies**
  * The **Storage Versioning Limit** you want to apply
  * [For details on how to create Storage Versioning Limits, take a look at this article.](../../storage-management/versioning-limits.md)

:::warning
**Please note!**\
A service account must be connected to Syskit Point to apply Storage Versioning Limits via rules. Additionally, only sites directly associated with the selected hub site, and the hub site itself, match the **Hub Site** condition.
:::

## Best Practices for Designing Rules

Keep the following in mind when planning your rules to **avoid common configuration mistakes**.

### Set Priorities for Exceptions

* **Give your most specific rules the highest priority**
  * When two rules apply policies of the same type to a workspace, only the policy from the higher priority rule is applied
  * This means a narrow rule set as 1 can apply stricter settings to a subset of workspaces, while a broader rule with a lower priority covers all other workspaces
  * For example, a rule that applies a stricter Minimum Number of Owners policy to workspaces where **Department** is set to Finance should have a higher priority than a rule that applies a general Minimum Number of Owners policy to all Microsoft 365 Groups
* **You don't need to plan around the default rule**, since it always has the lowest priority, and all rules you create take precedence over it
* **A workspace can have only one active Workspace Review policy**; if multiple rules apply Workspace Review policies to the same workspace, the rule priority determines which policy is applied
* **Click Preview before creating a rule** to check which workspaces the rule affects and whether there are any Priority Overrides

### Choose Between Rules and Manually Applied Policies

* **Use rules wherever possible**
  * Rules cover both existing workspaces and new ones created in the future without any manual intervention
* **Apply policies manually only for exceptions**, such as individual workspaces that need different settings than the ones your rules apply
  * Manually applied policies always have the highest priority and replace a policy of the same type applied by a rule
  * Keep track of these exceptions, since changes to your rules won't affect a workspace with a manually applied policy of the same type
* **If you're moving from manually applied policies to rules**, remove the manually applied policies first so your rules can apply policies to all workspaces
  * [For details, take a look at the Upgrade to Rules article.](upgrade-to-policy-automation.md)
* To check where a policy is applied and **whether it was applied by a rule or manually**, use the [Policy Impact report](policy-impact-report.md)

### Plan for the 10 Active Rules Limit

* **Apply multiple policies with a single rule** when they target the same workspaces, instead of creating a separate rule for each policy
* **Select multiple values within one condition** instead of creating a rule for each value
  * For example, select several departments in the **Department** condition, or several workspace types in the **Workspace Type** condition
* **Rely on the default rule** for a baseline overview of workspaces that are potentially not configured according to best practices; you don't need to create your own rule for that
* **Be careful when disabling a rule to free up a spot**, since disabling, deleting, or updating a rule cancels tasks related to its policies, except for Access Review
  * [For more details, take a look at the Manage Rules section.](#manage-rules)

### Combine Rules with Provisioning Templates

* **Policies defined in provisioning templates have precedence over rules**
  * A workspace created from a template with governance policies keeps the template's policies, even if a rule applies a policy of the same type to it
* **Use rules for policies that should apply across many templates**
  * Instead of adding the same policies to each template, let a rule apply them based on conditions such as **Workspace Type** or **Department**
  * This way, you'll need fewer provisioning templates, and you can change your policies in one place
* **Define policies in a template only when workspaces created from it should always have specific policies**, regardless of your rules
* **Use rules for policy types not available in templates**
  * Templates currently support Access Review, Maximum Number of Owners, Minimum Number of Owners, and Orphaned Workspaces policies
  * [For more details on templates, take a look at this article.](../provisioning/templates.md)