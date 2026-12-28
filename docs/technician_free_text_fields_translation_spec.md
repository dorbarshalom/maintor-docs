# Technician Free-Text Fields for Translation

A simplified reference of all fields in Maintor where technicians input free text that are equipped with on-demand automatic translation across multilingual teams (**Hebrew, Arabic, Russian, English**).

---

## 1. Free-Text Fields Map

| # | Field Name (UI) | API / Database Field | Where in App (Mobile & Desktop) | When / What It Contains | Example Input | Translation Status |
|---|----------------|----------------------|---------------------------------|-------------------------|---------------|--------------------|
| **1** | **Ticket Title**<br/>*(כותרת)* | `tickets.title` | • **Mobile:** `TicketFormPage.vue`<br/>• **Desktop:** `TicketForm.vue`, `TicketPage.vue` | Entered when creating or editing a breakdown ticket. Short summary of the issue. | *"נזילת שמן מהמשאבה"*<br/>*(Oil leak from pump)* | ✅ Implemented |
| **2** | **Breakdown Description**<br/>*(תיאור תקלה)* | `tickets.description` | • **Mobile:** `TicketFormPage.vue`<br/>• **Desktop:** `TicketForm.vue`, `TicketPage.vue` | Entered when reporting a fault. Symptoms, sounds, error codes, and conditions. | *"רעש מתכתי חזק מכיוון הממסרה, הלחץ ירד מתחת ל-2.5 בר"* | ✅ Implemented |
| **3** | **Solution Description**<br/>*(תיאור הפתרון)* | `tickets.breakdown.solution_description` | • **Mobile:** `TicketFormPage.vue`<br/>• **Desktop:** `TicketForm.vue` | Filled when resolving or completing a breakdown ticket. Corrective actions taken. | *"הוחלף אטם O-ring שנשחק, שסתום ויסות נוקה וכוחלל מחדש"* | ✅ Implemented |
| **4** | **Operator / Additional Notes**<br/>*(הערות נוספות / מפעיל)* | `tickets.operator_notes` | • **Mobile:** `TicketFormPage.vue`<br/>• **Desktop:** `TicketForm.vue`, `PlannedTicketForm.vue` | Shift handovers, warnings, temporary workarounds, or general remarks on any ticket. | *"שים לב: כבל הפיקוד שחוק מעט, להחליף במשמרת הבאה"* | ✅ Implemented |
| **5** | **Part Issue Reason / Notes**<br/>*(סיבה לניפוק חלק)* | `part_transactions.notes`<br/>*(via `issuePart` API)* | • **Mobile:** `IssuePartModal.vue`<br/>• **Desktop:** `PartsPage.vue`, `AssetDetailPage.vue` | Reason entered when checking out a spare part from inventory for an asset. | *"שבירת שן בגלגל שיניים עקב עומס יתר"* | ✅ Implemented |
| **6** | **Asset Checklist Values**<br/>*(ערכי שדות נכס בטיפול)* | `tickets.assetInfo[].fields[].value` | • **Mobile:** `TicketFormPage.vue`<br/>• **Desktop:** `PlannedTicketForm.vue` | Qualitative text readings or conditions entered during planned maintenance checklists. | *"תקין"*, *"רופף"*, *"נשחק"*, *"דורש החלפה"* | ✅ Implemented |
| **7** | **Photo Captions**<br/>*(כתוביות תמונות)* | `tickets.photos[].caption` | Supported in API schema (`createTicket` / `updateTicket`) | Optional caption attached to a photo. | *"מבט מקרוב על הסדק בתושבת"* | ⚪ Optional |

---

## 2. Fields Excluded from Translation (Not Free Text)

These fields are structured or predefined and should **not** be run through translation:

| Field Name | API Property | Reason Excluded |
|------------|--------------|-----------------|
| **Root Cause** | `breakdown.root_cause` | Picked from a predefined dropdown configured in account settings. |
| **Checklist Task Descriptions** | `tasks[].description` | Pre-authored by management in recurring task templates (technicians only check them off). |
| **Labor Entries** | `timeline.labor_entries` | Contains user IDs and datetime timestamps only. |
| **External ID** | `external_id` | Alphanumeric reference code / ERP number (read-only for technicians in mobile). |
| **Downtime Values** | `downtime_hours`, `downtime_minutes` | Numeric pickers and hours counters. |

---

## 3. Translation Architecture (Option A: On-Demand)

### 3.1. Conditional Icon Visibility (`shouldShowTranslate`)
The translate icon (🌐 `sym_r_translate`) **only appears when the technician's text language differs from the active user's app language**:
- **Character Script Detection**: Synchronously analyzes the Unicode character ranges:
  - Hebrew (`\u0590-\u05FF`)
  - Cyrillic / Russian (`\u0400-\u04FF`)
  - Arabic (`\u0600-\u06FF\u0750-\u077F`)
  - Latin / English (`a-zA-Z`)
- **Zero Latency**: Executes on the client without API calls or layout shifts.
- If the viewer's app language matches the dominant text language, the button is **hidden**.
- If the text is purely numeric, codes, or symbols (e.g., `"12.5 BAR"`, `"12345"`), the button is **hidden**.

### 3.2. Non-Destructive Display (`FieldTranslationBox.vue`)
- The translated text appears in a dedicated preview box (`#E3F2FD`, `border-radius: 8px`) directly beneath the field.
- **Safety**: The original `v-model` is never mutated, ensuring subsequent form saves never overwrite the author's original words with automated translations.
- **Directionality (RTL / LTR)**:
  - Hebrew (`he`) & Arabic (`ar`): Rendered with `dir="rtl"` and right alignment.
  - English (`en`) & Russian (`ru`): Rendered with `dir="ltr"` and left alignment.

---

## 4. Key Files & Reusable Components

| File | Purpose |
|------|---------|
| `src/composables/useFieldTranslation.js` | Reusable composable providing `detectTextLanguage`, `shouldShowTranslate`, session caching, and translation dispatch. |
| `src/components/common/FieldTranslationBox.vue` | Reusable presentation component displaying the translated text with source attribution, target language label, RTL/LTR support, and close button. |
| `src/i18n/{en,he,ru,ar}/index.js` | Localized translation UI labels across all 4 supported languages. |
