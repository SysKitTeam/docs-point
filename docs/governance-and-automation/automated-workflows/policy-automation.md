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
* [Rule Examples](#rule-examples)
* [Best Practices for Setting Up Rules](#best-practices-for-setting-up-rules)

:::warning 
Please Note!\
To activate rules for auto-applying policies, please make sure you have already set up your policies under the policies section. [Follow this article for more information. ](../automated-workflows/set-up-policies.md)
:::

## Default Rule

**When you acquire Syskit Point, a default rule is created that applies default policies to all workspaces in your environment**, including the following:
* Minimum 2 Owners (Default Policy)
* Maximum 5 Owners (Default Policy)
* Orphaned Workspaces (Default Policy)
* Workspaces with Shadow Users (Default Policy)
* Maximum 50 Members (Default Policy)
* Private Workspaces Shared with Everyone (Default Policy)
* Workspaces without a Sensitivity Label (Default Policy)
* Inactive Workspaces

These policies serve to give you an overview of workspaces that are potentially not configured according to best practices.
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
  * Both **Rule Name** and **Description** are required fields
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
  * You need to define at least one condition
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
  * You need to define at least one policy
  * To apply a **Storage Versioning Limit** with a rule, a service account must be connected to Syskit Point; this option is not available during the free trial
* **Click the Preview button (5)** when your preferences have been set to see how this new rule would affect your workspaces
   * By clicking preview, you can also see the **Priority Overrides** - workspaces where higher priority policies are already in place, and the **Manual Overrides** - workspaces where manually applied policies are already in place
* **Click the Create Rule button (6)** to finalize your selection

The rule is enabled once you've created it and will start applying defined policies to all existing and new workspaces that meet the defined conditions. If a policy can't be applied to a certain workspace type, the rule doesn't apply it to workspaces of that type. 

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
  * **Clicking Preview shows you the Priority Overrides** - workspaces where a rule with a higher priority already applies a policy of the same type

* If **two rules contain different policy types** that apply to the same workspace, **both rules apply the policies**

## Manage Rules

Once you save a rule, it is enabled by default, but you can still edit or remove it. 

To manage your rules, complete the following:

* **Navigate to Settings > Governance > Rules (1)**
* Under the **All Rules (1)** section, you can see a list of all rules created for your environment as well as a number that shows the number of currently active rules out of the 10 active spots available
* Under the **Applied To** column, you can see the number of workspaces each rule applies policies to; clicking the number opens a report showing those workspaces
* To **disable a rule** in order to place another rule as active, **click the Disable button (2)** located under the Manage column
   * This can be done if you fill all 10 spots open for active rules and want to replace one or in case a rule should be temporarily deactivated
   * A disabled rule is not deleted; it remains on the list, and you can enable it again by **clicking the Enable button**
* To **edit a rule** and make changes, **click the Edit button (3)** located under the Manage column
* To delete a rule and remove it from the list completely, **click the Delete button (4)** located under the Manage column

![Rules - Manage Rule](../../../static/img/policy-automation-manage-policy.png)

:::warning
If you **disable, delete, or update a rule with policies assigned to it**, any tasks related to those policies will be set as Canceled.

Additionally, by clicking on the resolve task email you received, the site in Syskit Point will show the task as canceled due to the policy having been removed from the workspace.
::: 

When the rule is **enabled again**, the **old tasks will remain as canceled**, but when triggered, a **new task will be assigned**. 

**Access Review is the only policy** where the task will **not be canceled if the rule is disabled, deleted, or updated**. 

## Rule Examples

Below, you can find examples of rules you can set up in Syskit Point. Use them as a starting point and adjust the conditions and policies to fit your needs.

### Review External Access on Private Teams and Groups

To have owners of private Microsoft Teams and Microsoft 365 Groups with guest users regularly review external access, set up the rule in the following way:
* For conditions, set **Privacy** to **Private**, add a second condition using **Workspace Type** and select **Microsoft Teams** and **Microsoft 365 Group**, and add a third condition using **Number of Guest Users** with the **Greater Than** operator and the value **0**
* Under policies, select a **Workspace Review** policy, for example, one created from the **External Sharing** template, which reviews external users, guests, and shared content only
  * [For details on how to create Workspace Review policies, take a look at this article.](../workspace-review/setup-workspace-review.md)

:::info
Access Review will be retired in January 2027. To continue reviewing your workspaces without interruption, use Workspace Review policies in your rules. [For more details, take a look at the Migrate from Access Review to Workspace Review article.](../permissions-review/migrate-from-access-review-to-workspace-review.md)
:::

### Require Two Owners on Microsoft 365 Groups Created After a Specific Date

To have Syskit Point ask owners to add a second owner to Microsoft 365 Groups created after a specific date, set up the rule in the following way:
* For conditions, set **Workspace Type** to **Microsoft 365 Group**, and add a second condition using **Created** with the **After** operator and select the date in the date picker
* Under policies, select a **Minimum Number of Owners** policy that requires 2 owners and has task delegation enabled
  * [For details on how to set up Minimum Number of Owners policies, take a look at this article.](minimum-number-of-owners-admin.md)

The [default rule](#default-rule) already applies the detection-only **Minimum 2 Owners (Default Policy)** to all workspaces. Since the default rule has the lowest priority, the policy applied by your rule takes precedence on the matching groups, and Syskit Point creates tasks and sends emails as defined in the policy settings.

## Best Practices for Setting Up Rules

Keep the following in mind when setting up your rules.

### Set Rule Priorities

* **Set the highest priority for your most specific rules**
  * If two rules apply policies of the same type to a workspace, only the policy from the rule with the higher priority is applied
  * This way, a rule that targets a smaller set of workspaces can apply different policy settings to them, while a broader rule with a lower priority covers all other workspaces
* **The default rule always has the lowest priority**, meaning that all rules you create take precedence over it
* **Click Preview before creating a rule** to check which workspaces the rule applies policies to, and whether there are any Priority Overrides or Manual Overrides

### Choose Between Rules and Manually Applied Policies

* **Use rules wherever possible**
  * Rules cover existing workspaces as well as new ones that will be created in the future without any manual intervention
* **Apply policies manually for exceptions**, such as workspaces that need different policy settings than the ones your rules apply
  * Manually applied policies always have the highest priority and replace a policy of the same type applied by a rule
  * Changes to your rules don't affect workspaces with a manually applied policy of the same type
  * To find these workspaces, check the **Manual Overrides** when you preview a rule
* **Removing policies on the Manage Policies screen removes only manually applied policies**; policies applied by rules are not affected
* **If you're moving from manually applied policies to rules**, remove the manually applied policies first so your rules can apply policies to all workspaces
  * [For details, take a look at the Upgrade to Rules article.](upgrade-to-policy-automation.md)
* To check where a policy is applied and **whether it was applied by a rule or manually**, use the [Policy Impact report](policy-impact-report.md)

### Plan for the 10 Active Rules Limit

* **Apply multiple policies with a single rule** when they should be applied to the same workspaces, instead of creating a separate rule for each policy
* **Select multiple values within one condition** instead of creating a separate rule for each value
  * For example, select several departments in the **Department** condition or several workspace types in the **Workspace Type** condition
* **Keep in mind that disabling, deleting, or updating a rule cancels tasks** related to its policies, except for Access Review
  * [For more details, take a look at the Manage Rules section.](#manage-rules)
* **Disabled rules remain on the list**, so you can enable them again when needed
* If you need more than 10 active rules, [contact Syskit support](https://www.syskit.com/contact-us/)

### Combine Rules with Provisioning Templates

* **Policies selected in provisioning templates have precedence over rules**
  * These policies are directly assigned to workspaces created using the template, so a rule will not apply a policy of the same type to them
* **Use rules for policies that should be applied to workspaces created from multiple templates**
  * Instead of adding the same policies to each template, apply them with a rule; this way, you'll need to create fewer provisioning templates
* **Select policies in a template only when workspaces created using it should always have those policies**, regardless of your rules
* [For more details on provisioning templates, take a look at this article.](../provisioning/templates.md)