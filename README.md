# ⚡ Salesforce Speed-to-Lead Demo

An end-to-end Salesforce Sales Cloud & Experience Cloud demo showcasing automated hot-lead intake, instant rep notifications, guided selling, dynamic record pages, and real-time executive analytics.

## 🏗️ Architecture Overview

The demo connects two Salesforce Flows with native Sales Cloud UX and Experience Cloud:

1. **Experience Cloud Site (`Speed-to-Lead Hub`)** — Hosts the public-facing **Hot Lead Intake Form** Screen Flow for simplified lead capture (configured for Guest User access).
2. **Screen Flow (`Hot Lead Intake Form`)** — Minimal intake UI that sets default required fields (`Company`, `LastName`, `Rating = Hot`), creates the Lead record, and displays a confirmation screen stamped with the current date (`{!$Flow.CurrentDate}`).
3. **Record-Triggered Flow (`Hot Lead Automation - V1`)** — Fires silently in the background whenever a Lead is created with `Rating = Hot`:
   - Creates a **Follow Up Task** (`Call Hot Lead Immediately`)
   - Queries the **Hot Lead Alert** Custom Notification
   - Assigns the Lead Owner to a recipient collection (`varRecipientIds`)
   - Sends an instant **Bell Notification** (Desktop & Mobile)
4. **Guided Selling & Dynamic UI**
   - **Standard Sales Path** with Key Fields, Guidance for Success (`Qualification` & `Negotiation/Review`), and **Celebrations** set to *Always* on `Closed Won`.
   - **Dynamic Lightning Record Page** on Opportunity displaying a Rich Text **Executive Warning Banner** using conditional visibility (`Amount > 50000` AND `Stage != Closed Won`).
5. **Real-Time Analytics**
   - **Closed Won Revenue** report and **Executive Sales Pulse** dashboard (Gauge chart) stored in public folders and embedded directly on the **Sales Home Page** (`Max Height: 350`).

## 🔧 Key Configuration & Components

| Component | Type | Purpose |
| :--- | :--- | :--- |
| `Hot Lead Intake Form` | Screen Flow (API v68) | Public/simplified lead intake, sets `Rating = Hot`, displays confirmation date |
| `Hot Lead Automation - V1` | Record-Triggered Flow | Triggers on Lead creation (`Rating = Hot`) to create a task & send bell alert |
| `Hot Lead Alert` | Custom Notification | Desktop & Mobile push alert sent to the Lead Owner |
| `Speed-to-Lead Hub` | Experience Cloud Site | Hosts the embedded Screen Flow component |
| `Executive Sales Pulse` | Dashboard | Gauge chart tracking live Closed Won revenue on the Sales Home page |

## 🔐 Guest User Permissions (Experience Cloud)

For unauthenticated visitors to run the intake form on the Experience Site, the **Guest User Profile** requires:
- **Flow Access:** `Hot Lead Intake Form` added to **Enabled Flows**
- **Object Settings → Leads:** `Create` permission enabled
- **Field-Level Security → Leads:** `Edit Access` on `Company`, `Last Name`, and `Rating`

## 🚀 Running the 3-Minute Demo

1. **Trigger Lead Intake:** Open the published Experience Site URL (or run `Hot Lead Intake Form` directly) and complete the screen.
2. **Verify Automation:** Refresh the **Sales** app and check the **Bell Icon** (top right) for the `Speed-to-Lead Alert`, then open the new Lead to confirm the Follow Up Task is logged in the **Activity** timeline.
3. **Convert & Guide:** Convert the Lead into an Opportunity with an **Amount > 50,000** (e.g., `75,000`) to trigger the **Executive Warning Banner**.
4. **Close the Deal:** Move the Opportunity through the **Sales Path** to **Closed Won** to trigger the **Celebrations** confetti animation.
5. **Refresh Analytics:** Return to the **Sales Home Page** and refresh the **Executive Sales Pulse** gauge chart to reflect the updated Closed Won revenue.

## 🛠️ Lessons & Troubleshooting Notes

- **Required Lead Fields:** Both `LastName` and `Company` are mandatory on the `Lead` object. If hidden from the Screen Flow UI, they must be hardcoded or defaulted inside the `Create Records` element to avoid `REQUIRED_FIELD_MISSING` faults.
- **Flow Separation:** UI elements (Screens) cannot be added to Record-Triggered Flows. Keep the **Screen Flow** for user interaction and the **Record-Triggered Flow** for background automation.
- **Picklist Choice Sets:** When using manual choices (e.g., `Web`, `Phone`), ensure the **Choice Value** field is explicitly populated—otherwise the flow passes `null` at runtime.
- **Activation & Publishing:** Always click **Activate** after saving a new Flow version, and **Publish** inside Experience Builder before testing in an Incognito browser window.
