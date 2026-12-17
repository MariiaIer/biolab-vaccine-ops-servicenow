# BioLab & Vaccine Ops — Viral Sample / Vaccine Batch Release & Shopify Integration (ServiceNow)

A custom ServiceNow scoped application module implementing an end-to-end **Service Catalog** request and conditional multi-stage approval workflow for releasing viral strain samples and vaccine batches based on biosafety level (`BSL-2` vs. `BSL-3`), extended with an inbound **Shopify Webhook → Scripted REST API** integration for order intake.

---

## 1. Overview & Architecture

* **Application Scope:** `BioLab & Vaccine Ops`
* **Custom Data Table:** `x_2330075_biolab_0_virus_strain_batch` (stores viral strain/vaccine batches, release status, available vial quantities, and biosafety levels).
* **Service Catalog Item:** `Request Viral Sample / Vaccine Batch Release`
* **Automation Engine:** Flow Designer (`Viral Sample / Vaccine Batch Release Approval`)

---

## 2. Catalog Item Variables & Validation

| Variable Name | Label | Type | Mandatory | Configuration / Qualifier |
| :--- | :--- | :--- | :--- | :--- |
| `requested_batch` | Requested Strain / Batch | Reference (`x_2330075_biolab_0_virus_strain_batch`) | Yes | Reference Qualifier filters active batches (`status=Released`). |
| `department` | Department / Owning Group | Reference (`sys_user_group`) | Yes | Target group whose `Manager` acts as the first-level approver. |
| `quantity` | Requested Quantity / Vials | Integer / Single Line Text | Yes | Validated via Catalog Client Script to ensure positive numeric input within stock limits. |
| `justification` | Purpose / Biosafety Justification | Multi Line Text | Yes | Captures research purpose and biosafety handling notes. |

---

## 3. Approval Workflow Logic (Flow Designer)

1. **Trigger:** `Service Catalog` (runs when `Request Viral Sample / Vaccine Batch Release` is submitted).
2. **Get Catalog Variables:** Extracts `requested_batch`, `department`, `quantity`, and `justification` from the submitted `Requested Item [sc_req_item]`.
3. **Stage 1 Approval (`Ask For Approval`):**
   * **Approver:** `1 - Get Catalog Variables > department > Manager`
   * **Rule:** `Anyone approves`
4. **Conditional Biosafety Check (`If`):**
   * **Condition:** `2 - Ask For Approval > Approval State` **is** `Approved` **AND** `1 - Get Catalog Variables > requested_batch > Biosafety Level` **is** `BSL-3`.
   * **Stage 2 Approval (inside `then` branch):** Sends a second `Ask For Approval` to the **`Biosafety & QA Compliance`** group (or `biosafety_officer` role).
   * For `BSL-2` batches, this branch evaluates to `false` and skips directly to final status resolution.
5. **Final Status Update (`If / Else` + `Update Record`):**
   * **Approved (`Approval is Approved`):** Updates `Requested Item Record` `State` to `Closed Complete` (or `Work in Progress` for fulfillment).
   * **Rejected (`Else`):** Updates `Requested Item Record` `State` to `Closed Incomplete` and `Approval` to `Rejected`.

---

## 4. Record Producer (`Report Biosafety / Cold Chain Incident`)

A portal-facing **Record Producer** published under the **Can We Help You?** catalog category that allows lab personnel to report temperature excursions and automatically create or log quarantine/hold records in `x_2330075_biolab_0_virus_strain_batch`:

* **Target Table:** `Virus Strain / Batch` (`x_2330075_biolab_0_virus_strain_batch`)
* **Catalog Category:** `Can We Help You?` (accessible from Service Portal)
* **Variables:**
  * `virus_strain_batch` (*Virus Strain / Batch*, Reference) — selects the affected batch and pulls `batch_strain_id`, `storage_unit_ci`, and fallback `owning_group` via `getRefRecord()`.
  * `department` (*Department*, Reference) — maps directly to `current.owning_group`.
  * `temp_deviation` (*Temperature Deviation*, Select Box) — severity trigger (`critical_excursion` vs. `minor_excursion`).
  * `incident_notes` (*Incident Notes*, Single Line Text) — appends operator details to `biosafety_notes`.
* **Server-Side Processing Script:**
  * Automatically sets `current.status = 'Quarantined'` when `temp_deviation == 'critical_excursion'` or `'QC Hold'` when `temp_deviation == 'minor_excursion'`.
  * Prepends standardized `AUTO-ALERT` audit messages to `current.biosafety_notes` alongside the submitted incident notes.
  
---

## 5. Knowledge Base (SOP Documentation)

To support laboratory compliance and emergency response, a dedicated SOP knowledge structure was configured in ServiceNow Knowledge Management:

* **Category:** `Decontamination & Emergency`
* **Published Article:** `SOP-001: Cold Chain Excursion Response` — provides standardized operating procedures accessible directly from the Knowledge portal and linked from the BioLab hub.

---

## 6. Service Portal (`BioLab Operations Hub`)

A custom Service Portal page was built in **Service Portal Designer** (`/sp`) to give lab staff a unified entry point for requests, SOPs, and tracking:

* **Custom Page:** `BioLab Operations Hub`
* **Header Navigation:** Added `BioLab Hub` directly to the top Service Portal menu bar alongside `Knowledge`, `Catalog`, and `Requests`.
* **Quick Action Links:**
  * `Request Viral Batch` (direct link to the Service Catalog item)
  * `SOP Knowledge Base` (direct link to SOP articles)
  * `My Requests & Incidents` (tracking active submissions)
* **Embedded Widgets:**
  * `Requested Items` (displays the user's open/recent `RITM` records and approval statuses)
  * `Most Viewed Articles` (highlights top Knowledge Base articles)

---

## 7. Shopify Order Webhook Integration (Scripted REST API)

* **Shopify Webhook Configuration:**
  * **Trigger Event:** `Order creation` (Format: `JSON`)
  * **Target Endpoint:** `https://<instance>.service-now.com/api/x_2330075_biolab_0/shopify_order_webhook/create`
* **ServiceNow Receiver (`Scripted REST API`):**
  * **API ID / Base Path:** `shopify_order_webhook` (`/api/x_2330075_biolab_0/shopify_order_webhook`)
  * **Resource:** `Order Created` (`POST /create`) with `Requires authentication` disabled for external webhook delivery and `Default ACLs` (`enforce_acl`) configured for endpoint access.
  * **Payload Processing:** Parses incoming JSON fields (`order_number`, `email`, `total_price`, and `line_items`) via `request.body.data`, inserts a record using `GlideRecord`, and returns HTTP `201 Created` with the generated `sys_id`.
* **End-to-End Verification:** Confirmed webhook delivery with test order payload (`Shopify Order #1234 from jon@example.com`), automatically generating Incident `INC0010029`.




## 8. Architecture & Demo Screenshots

> Place the exported screenshots inside `docs/screenshots/` using the filenames below.

| Module / Scenario | Preview | What It Demonstrates |
| :--- | :--- | :--- |
| **Custom Data Table** | ![Custom Table](docs/screenshots/01-custom-table-batches.png) | `x_2330075_biolab_0_virus_strain_batch` records with `BSL-2`/`BSL-3` levels and `Released`/`Quarantined` statuses. |
| **Service Catalog Item** | ![Catalog Item](docs/screenshots/02-catalog-item-variables.png) | `Request Viral Sample / Vaccine Batch Release` form and configured catalog variables. |
| **BSL-2 Approval Flow** | ![BSL-2 Approval](docs/screenshots/03-approval-bsl2-ritm.png) | Single-stage approval on `RITM0010002` resulting in `Closed Complete`. |
| **BSL-3 Escalation Flow** | ![BSL-3 Approval](docs/screenshots/04-approval-bsl3-ritm.png) | Two-stage approval on `RITM0010001` (`System Administrator` + `Test Biosafety`) resulting in `Closed Complete`. |
| **Cold Chain Record Producer** | ![Record Producer](docs/screenshots/05-record-producer-script.png) | `Report Biosafety / Cold Chain Incident` server script setting `Quarantined` / `QC Hold` and `AUTO-ALERT` notes. |
| **Knowledge Base (SOP)** | ![Knowledge Base](docs/screenshots/06-knowledge-sop-article.png) | `Decontamination & Emergency` category and `SOP-001: Cold Chain Excursion Response` article. |
| **Service Portal Hub** | ![BioLab Hub](docs/screenshots/07-service-portal-biolab-hub.png) | Custom `BioLab Operations Hub` page, `BioLab Hub` navigation item, quick links, and portal widgets. |
| **Shopify Webhook** | `![Shopify Webhook](docs/screenshots/08-shopify-webhook-config.png) | Shopify `Order creation` (`JSON`) webhook pointing to the ServiceNow Scripted REST endpoint. |
| **Inbound Incident (`INC0010029`)** | ![Shopify Incident](docs/screenshots/09-shopify-incident-inc0010029.png) | Incident `INC0010029` (`Shopify Order #1234 from jon@example.com`) created via `POST /create`. |
