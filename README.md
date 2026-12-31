A portfolio of hands-on Salesforce declarative automation demos showcasing **Sales Cloud**, **Experience Cloud**, and **Agentforce-ready Screen Flow** logic:

1. **Speed-to-Lead Hub** — Public Experience Cloud lead intake, automated hot-lead routing, instant bell notifications, guided selling, dynamic Opportunity pages, and real-time executive analytics.
2. **Interactive B2B Deal Simulator** — A Screen Flow using toggles, picklists, and decision gates to evaluate escalation and renewal-blocker scenarios.

---

## 🏗️ Architecture Overview

| Component | Type | Purpose |
| :--- | :--- | :--- |
| `Hot Lead Intake Form` | Screen Flow (API v68) | Public/simplified lead intake on Experience Cloud. Sets default required fields (`Company`, `LastName`, `Rating = Hot`), creates the Lead, and displays a confirmation screen stamped with `{!$Flow.CurrentDate}`. |
| `Hot Lead Automation` | Record-Triggered Flow | Fires silently on Lead creation (`Rating = Hot`): creates a **Follow Up Task**, queries the **Hot Lead Alert** Custom Notification, assigns the Lead Owner to `varRecipientIds`, and sends a desktop/mobile **Bell Notification**. |
| `Hot Lead Alert` | Custom Notification | Desktop & Mobile push alert delivered to the Lead Owner. |
| `Speed-to-Lead Hub` | Experience Cloud Site | Hosts the embedded `Hot Lead Intake Form` Screen Flow for Guest Users. |
| `Executive Sales Pulse` | Dashboard | Gauge chart tracking live Closed Won revenue, embedded on the **Sales Home Page** (`Max Height: 350`). |
| `B2B Deal Simulator` | Screen Flow (API v68) | Interactive simulator using `Deal_Scenario_Picklist`, `Account_Segment_Picklist`, `High_Discount`, `Open_Critical_Case` (`flowruntime:toggle`), and `Evaluate_Deal_Gate`. |

---

## 📋 Prerequisites

* A Salesforce **Developer Edition** org or **Trailhead Playground** (System Administrator profile).
* **Sales** app enabled.

---

## 🚀 Setup Guide (Step-by-Step)

### Part 1: Build the Speed-to-Lead Automation (Background Flow)

1. **Create the Custom Notification**
   * Go to **Setup** > **Custom Notifications** > **New**.
   * **Name:** `Hot Lead Alert` | **API Name:** `Hot_Lead_Alert`.
   * Check **Desktop** and **Mobile** > **Save**.

2. **Create the Record-Triggered Flow**
   * Go to **Setup** > **Flows** > **New Flow** > **Record-Triggered Flow**.
   * **Object:** `Lead`
   * **Trigger:** A record is created
   * **Entry Conditions:** All Conditions Are Met (AND) → `Rating` **Equals** `Hot`.
   * **Optimize for:** Actions and Related Records.

3. **Add the Flow Elements**
   * **Create Records (`Create_Follow_Up_Task`):**
     * Object: `Task`
     * `Subject` = `Call Hot Lead Immediately`
     * `WhoId` = `{!$Record.Id}`
     * `OwnerId` = `{!$Record.OwnerId}`
     * `Status` = `Not Started`
   * **Get Records (`Get_Hot_Lead_Notification`):**
     * Object: `Custom Notification Type`
     * Condition: `DeveloperName` **Equals** `Hot_Lead_Alert` (Store only the first record).
   * **Assignment (`Add_Owner_to_Recipients`):**
     * Create a Text Collection variable named `varRecipientIds` (*Allow multiple values (collection)* checked).
     * `{!varRecipientIds}` **Add** `{!$Record.OwnerId}`.
   * **Action (`Send_Custom_Notification`):**
     * Select **Send Custom Notification**.
     * **Custom Notification Type ID:** `{!Get_Hot_Lead_Notification.Id}`
     * **Notification Title:** `Speed-to-Lead Alert!`
     * **Notification Body:** `New Hot Lead assigned: {!$Record.Company}`
     * **Recipient IDs:** `{!varRecipientIds}`
     * **Target ID:** `{!$Record.Id}`
   * Click **Save** (Label: `Hot Lead Automation`) > **Activate**.

---

### Part 2: Build the Lead Intake Screen Flow & Experience Site

1. **Create the Screen Flow (`Hot Lead Intake Form`)**
   * Go to **Setup** > **Flows** > **New Flow** > **Screen Flow**.
   * **Screen 1 (`Lead_Form`):** Add a **Display Text** component (e.g., *"The Lead is set to Hot"* + `{!$Flow.CurrentDate}`) or minimal input fields.
   * **Create Records (`Create_Hot_Lead`):**
     * Object: `Lead`
     * `Company` = `abc` (or map to a screen input)
     * `LastName` = `last` (or map to a screen input — required by Salesforce)
     * `Rating` = `Hot`
     * `LeadSource` = `Web`
   * **Screen 2 (`Confirmation_Screen`):** Add a **Display Text** component:
     ```text
     Thanks! A rep has been notified and will reach out shortly
     {!$Flow.CurrentDate}
     ```
   * Click **Save** > **Activate**.

2. **Host on Experience Cloud**
   * Go to **Setup** > **Digital Experiences** > **All Sites** > **New** (*Build Your Own (LWR)* or *Customer Service*) and name it `Speed-to-Lead Hub`.
   * Open **Builder**, drag the **Flow** component onto the page, and select **`Hot Lead Intake Form`**.
   * Configure **Guest User Profile** permissions via **Settings** (gear icon) > **General** > **Guest User Profile**:
     * **Flow Access:** Click **Edit**, move `Hot Lead Intake Form` to **Enabled Flows** > **Save**.
     * **Object Settings → Leads:** Click **Edit**, check **Create**, and give **Edit Access** to `Company`, `Last Name`, and `Rating` > **Save**.
   * Return to **Experience Builder** and click **Publish**.

---

### Part 3: Guided Selling, Dynamic UI & Analytics

1. **Sales Path & Celebrations**
   * Go to **Setup** > **Path Settings** > **Enable** > **New Path**.
   * Object: `Opportunity` | Record Type: `Master` | Picklist: `Stage`.
   * Add Key Fields & Guidance for Success on **Qualification** and **Negotiation/Review**.
   * Turn **Celebrations** ON for **Closed Won**, set frequency to **Always**, and click **Finish**.

2. **Dynamic Lightning Record Page (Opportunity)**
   * Open any Opportunity > **Gear Icon** > **Edit Page**.
   * Drag a **Rich Text** component to the top of the page (e.g., `⚠️ Executive Warning: High-value deal > £50k requires VP review`).
   * Under **Set Component Visibility**, add two filters:
     * `Amount` **Greater Than** `50000`
     * `Stage` **Not Equal** `Closed Won`
   * Click **Save** > **Activate** > **Assign as Org Default**.

3. **Executive Sales Pulse Dashboard**
   * **Report:** Go to **Reports** > **New Report** > **Opportunities**. Filter: `Stage` = `Closed Won`, `Close Date` = `Current FY`. Summarize by **Amount (Sum)**. Save to a **Public Reports** folder as `Closed Won Revenue`.
   * **Dashboard:** Go to **Dashboards** > **New Dashboard** > name it `Executive Sales Pulse` (Public folder). Add a **Gauge** component using `Closed Won Revenue`, size the segments for your current FY total + `£75,000`, and click **Save** > **Done**.
   * **Embed on Home Page:** Open the **Sales** app Home tab > **Gear Icon** > **Edit Page** > drag the **Dashboard** component onto the canvas > select `Executive Sales Pulse` > set **Max Height** to `350` > **Save** > **Activate as Org Default**.

---

### Part 4: Build the Interactive B2B Deal Simulator (Screen Flow)

1. Go to **Setup** > **Flows** > **New Flow** > **Screen Flow**.
2. **Input Screen:** Add the following components:
   * **Picklist:** `Deal_Scenario_Picklist`
   * **Picklist:** `Account_Segment_Picklist`
   * **Checkbox:** `High_Discount`
   * **Toggle (`flowruntime:toggle`):** `Open_Critical_Case`
3. **Decision Element (`Evaluate_Deal_Gate`):**
   * Create condition/formula outcomes for:
     * **`Escalated_Discount`** (e.g., when `High_Discount` is `True`)
     * **`Blocked_Renewal`** (e.g., when `Open_Critical_Case` is `True`)
4. Add result **Screens** to each outcome branch to display the recommendation, then **Save** and **Activate**.

---

## 🎬 Running the 3-Minute Demo

1. **Trigger Lead Intake:** Open the published Experience Site URL (in Incognito) or run `Hot Lead Intake Form` and submit.
2. **Verify Automation:** Refresh the **Sales** app → check the **Bell Icon** for the `Speed-to-Lead Alert` and open the new Lead's **Activity** timeline for the Follow Up Task.
3. **Convert & Guide:** Convert the Lead into an Opportunity with **Amount = `£75,000`** → confirm the **Executive Warning Banner** appears.
4. **Close the Deal:** Move the Opportunity through the **Sales Path** to **Closed Won** → confirm **Celebrations** confetti fires.
5. **Refresh Analytics:** Open the **Sales Home** tab → refresh the **Executive Sales Pulse** gauge chart to confirm the total increases by `£75,000`.

---

## 🛠️ Troubleshooting & Lessons Learned

* **Required Lead Fields:** Both `LastName` and `Company` are mandatory on the `Lead` object. If hidden from the Screen Flow UI, they must be defaulted inside the `Create Records` element to avoid `REQUIRED_FIELD_MISSING` faults.
* **Flow Separation:** UI elements (Screens) cannot be added to Record-Triggered Flows. Keep the **Screen Flow** for user interaction and the **Record-Triggered Flow** for background automation.
* **Picklist Choice Values:** When using manual choices (e.g., `Web`, `Phone`), ensure the **Choice Value** field is explicitly populated—otherwise the flow passes `null` at runtime.
* **Activation & Publishing:** Always click **Activate** after saving a new Flow version, confirm **Guest User Profile → Flow Access** includes the flow, and **Publish** inside Experience Builder before testing in Incognito.
