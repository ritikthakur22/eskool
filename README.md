<div align="center">
  <img src="assets/feature_graphic_1024x500.png" alt="eSkool Banner" width="100%" />

  <h1>eSkool</h1>
  <p><strong>One simple digital platform to run your entire school — built for schools in Nepal.</strong></p>
  <p>
    Android App &nbsp;·&nbsp; Installable Web Portal &nbsp;·&nbsp; Bikram Sambat (BS) Calendar &nbsp;·&nbsp; Directive 2078 Grading &nbsp;·&nbsp; Live Bus Tracking
  </p>
</div>

---

## What Is eSkool?

**eSkool** replaces paper attendance registers, hand-calculated marksheets, loose fee bills, lost circulars, and repeated phone calls with **one clean app and website** used by everyone in the school:

- **Principal & School Office** — manage accounts, classes, attendance, fees, report cards, certificates, ID cards, notices, bus routes, and activity logs.
- **Teachers** — take attendance, assign and grade homework, enter marks (online or via Excel), track syllabus progress, write remarks & CAS ratings, and request leave.
- **Students** — view routine, homework, results, attendance, fees, notices, library resources, online class links, live school bus, and class chat.
- **Parents** — track **each linked child** from one account (simple child switcher), check fees and results, watch the live bus map, and file leave requests.
- **Bus Drivers** — start pickup/drop trips and share live GPS location on the route (strictly limited to trip tools only).

> **Private by design:** Each school runs its own separate copy and database — school records are never shared or mixed across schools.

---

## App Preview

<div align="center">
<table>
<tr>
  <td align="center"><img src="assets/screenshots/01_01_Home_Dashboard_Android_Phone-Portrait_1080x1920.png" width="220" alt="Home Dashboard"/><br/><sub><b>Home Dashboard</b></sub></td>
  <td align="center"><img src="assets/screenshots/02_02_Live_Bus_GPS_Android_Phone-Portrait_1080x1920.png" width="220" alt="Live Bus GPS"/><br/><sub><b>Live Bus Tracking</b></sub></td>
  <td align="center"><img src="assets/screenshots/03_03_Daily_Attendance_Android_Phone-Portrait_1080x1920.png" width="220" alt="BS Attendance Calendar"/><br/><sub><b>Attendance & BS Calendar</b></sub></td>
</tr>
<tr>
  <td align="center"><img src="assets/screenshots/04_04_Fee_Management_Android_Phone-Portrait_1080x1920.png" width="220" alt="Fees & Invoices"/><br/><sub><b>Fees & Invoices</b></sub></td>
  <td align="center"><img src="assets/screenshots/05_05_Learning_Hub_Android_Phone-Portrait_1080x1920.png" width="220" alt="Learning Hub"/><br/><sub><b>Learning & Academic Hub</b></sub></td>
  <td align="center"><img src="assets/screenshots/06_06_School_Notices_Android_Phone-Portrait_1080x1920.png" width="220" alt="School Notices"/><br/><sub><b>Instant Notices (Dark Mode)</b></sub></td>
</tr>
</table>
</div>

---

## How Everything Connects

```mermaid
flowchart LR
    P["Office, Teachers,\nParents, Students & Drivers"] --> C["Website & Android App"]
    C --> H["eSkool Hub\n(Private Per School)"]
    H --> A["Attendance & BS Calendar"]
    H --> E["Exams, CAS & Report Cards"]
    H --> F["Fees & Certificates"]
    H --> B["Live Bus Map & Alerts"]
    H --> N["Notices, Homework & Chat"]
```

---

## Key Features

| Area | Highlights |
|---|---|
| **Public School Page** | Editable welcome page with school logo, photo, about text, upcoming holidays/exams/events, contact details, map pin, and app QR code |
| **Academics & Setup** | Academic years, classes (including Class 11 & 12 streams), sections, subjects, teacher assignments, timetable, syllabus tracking, bulk Excel import & student promotion |
| **Attendance & Leave** | Quick daily register (past-date edits require a reason), BS/AD calendar, Excel register export, low-attendance watch, student/parent/staff leave, and biometric CSV/Excel import |
| **Homework & Learning** | Assignments with attachments, online submissions & grading, subject library, and safe online class links (Google Meet, Zoom, Jitsi, Teams) |
| **Exams & Report Cards** | Term & annual report cards, A4 tabulation sheets, fast marks entry grid, Excel marks ledger import/export, mobile MCQ quizzes, Directive 2078 defaults, CAS ratings, publish control & revision alerts |
| **Fees & Payments** | Bulk section invoicing, collection dashboard, bank transfer proof upload & review, and online payment flow *(Demo mode ready for eSewa/Khalti/Fonepay)* |
| **Transport & Safety** | Routes, stops, rider assignments, driver live GPS trip screen, OpenStreetMap live view, trip-start & stop-reached alerts, and one-tap driver call |
| **Communication** | Targeted notices with Android push alerts, shared calendar, class chat & admin monitoring, teacher remarks, complaints, and SMS outbox *(ready for Sparrow/Aakash)* |
| **Certificates & Docs** | Print-ready Transfer, Character, and Bonafide certificates, ID-1 student photo cards, and private admin-only document vault with temporary links |

---

## Old Paper-Based Way vs. eSkool

| Task | Paper Registers | eSkool |
|---|---|---|
| Attendance | Marked & counted slowly by hand | Tap in seconds; BS calendar & Excel registers automatic |
| Report Cards | Re-typed & checked with calculators | Enter once; GPA, grades, ranks & PDFs automatic |
| Fees | Loose bill books & manual ledgers | Bulk invoices, clear dashboard & digital receipts |
| Bus Location | Repeat calls to office & driver | Live street map, stop alerts & one-tap driver call |
| Notices | Paper slips lost in school bags | Targeted circulars + instant phone notifications |

---

## Documentation

- **[Product & Value Guide (Word `.docx`)](docs/eSkool_Product_Overview.docx)** — non-technical 11-page guide with visual diagrams, real app screenshots, comparison tables, and FAQ.
- **[Simple Project Guide (Markdown)](docs/ESKOOL_PROJECT_GUIDE.md)** — quick text version of the same overview.

---

## Current Integration Notes

- **Online fee payments (eSewa / Khalti / Fonepay):** built in Demo mode until merchant credentials are added.
- **SMS absence alerts (Sparrow / Aakash):** queued in the SMS Outbox until an SMS vendor key is connected.
- **Staff payroll slips:** calculation exists behind the scenes; web payroll tab is paused as *"Payroll · soon"* while staff biometric import & attendance run today.
- **Mobile & Web:** Android app delivers native push alerts, fingerprint unlock, and MCQ quizzes. iPhone users can install the web app to their home screen.

---

## Repository Notice

This is the **public showcase repository** for eSkool (product overview, screenshots, and documentation only). The private source code is maintained separately.

**© 2026 eSkool. All rights reserved.**
