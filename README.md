<div align="center">
  <img src="assets/feature_graphic_1024x500.png" alt="eSkool by CRDYO Banner" width="100%" />

  <h1>eSkool <sub style="font-size:0.45em;font-weight:600;">by CRDYO</sub></h1>
  <p><strong>One simple digital platform to run your entire school — built for schools in Nepal.</strong></p>

  <p>
    <a href="https://eskool.crdyo.com/"><img src="https://img.shields.io/badge/Live%20Website-eskool.crdyo.com-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Website" /></a>
    <a href="https://github.com/ritikthakur22/eskool/releases/latest"><img src="https://img.shields.io/badge/Download%20APK-Latest%20Release-16A34A?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-DC2626?style=for-the-badge" alt="Proprietary License" /></a>
  </p>

  <p>
    Android App &nbsp;·&nbsp; Installable Web Portal &nbsp;·&nbsp; Bikram Sambat (BS) &amp; AD Calendar &nbsp;·&nbsp; Directive 2078 Grading &nbsp;·&nbsp; Live Bus Tracking
  </p>
</div>

---

## Quick Links

| Resource | Link |
|---|---|
| **Website & ERP Portal** | [https://eskool.crdyo.com/](https://eskool.crdyo.com/) |
| **Android APK Download** | [GitHub Releases (`v1.0.9`)](https://github.com/ritikthakur22/eskool/releases/latest) |
| **Product Overview (Word `.docx`)** | [docs/eSkool_Product_Overview.docx](docs/eSkool_Product_Overview.docx) |
| **Simple Project Guide (Markdown)** | [docs/ESKOOL_PROJECT_GUIDE.md](docs/ESKOOL_PROJECT_GUIDE.md) |
| **License** | [Proprietary — All Rights Reserved](LICENSE) |

---

## What Is eSkool?

**eSkool** (a product by **CRDYO**) replaces paper attendance registers, hand-calculated marksheets, loose fee bills, lost circulars, and repeated phone calls with **one clean app and website** used by everyone in the school:

- **Principal & School Office** — manage accounts, classes, attendance, fees, voided invoices, profile change approvals, report cards, certificates, ID cards, notices, bus routes, failed-login audits, and global search.
- **Teachers** — take attendance, assign and grade homework, enter marks (online or via Excel), build MCQ quizzes (JSON / AI prompt / CSV import), track syllabus progress, write remarks & CAS ratings, chat on web & mobile, and request leave.
- **Students** — view routine, homework, results, attendance (BS & AD calendar with quick year/month jump), fees, notices, library resources (instant search/filter), online class links, live school bus, MCQ exams, and class chat; request profile edits for admin approval.
- **Parents** — track **each linked child** from one account (simple child switcher), check fees and results, watch the live bus map, and file leave requests.
- **Bus Drivers** — start pickup/drop trips and share live GPS location on the route (strictly limited to trip tools only).

> **Private by design:** Each school runs its own separate copy and database — school records are never shared or mixed across schools.

---

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/React%20Native-Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo / React Native" />
  <img src="https://img.shields.io/badge/Web-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/API-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/ORM-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Push-Firebase%20FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase Cloud Messaging" />
  <img src="https://img.shields.io/badge/Maps-OpenStreetMap%20%2F%20Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet" />
</p>

| Layer | Technology |
|---|---|
| **Mobile App** | React Native, Expo, TypeScript, Firebase Cloud Messaging (FCM v1), Biometric Auth |
| **Web Portal / ERP** | Next.js (App Router), React, TypeScript, Tailwind CSS, TanStack Query, PWA |
| **Backend API** | NestJS, TypeScript, Prisma ORM, JWT + Refresh Token Sessions, RBAC |
| **Database** | PostgreSQL |
| **Media & Alerts** | Cloudinary / S3-compatible object storage, Discord webhook feedback, SMS outbox |

---

## App Preview

<div align="center">
<table>
<tr>
  <td align="center"><img src="assets/screenshots/01_01_Home_Dashboard_Android_Phone-Portrait_1080x1920.png" width="220" alt="Home Dashboard"/><br/><sub><b>Home Dashboard</b></sub></td>
  <td align="center"><img src="assets/screenshots/02_02_Live_Bus_GPS_Android_Phone-Portrait_1080x1920.png" width="220" alt="Live Bus GPS"/><br/><sub><b>Live Bus Tracking</b></sub></td>
  <td align="center"><img src="assets/screenshots/03_03_Daily_Attendance_Android_Phone-Portrait_1080x1920.png" width="220" alt="BS Attendance Calendar"/><br/><sub><b>Attendance &amp; BS/AD Calendar</b></sub></td>
</tr>
<tr>
  <td align="center"><img src="assets/screenshots/04_04_Fee_Management_Android_Phone-Portrait_1080x1920.png" width="220" alt="Fees & Invoices"/><br/><sub><b>Fees &amp; Invoices</b></sub></td>
  <td align="center"><img src="assets/screenshots/05_05_Learning_Hub_Android_Phone-Portrait_1080x1920.png" width="220" alt="Learning Hub"/><br/><sub><b>Learning &amp; Academic Hub</b></sub></td>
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
    H --> A["Attendance & BS/AD Calendar"]
    H --> E["Exams, MCQ, CAS & Report Cards"]
    H --> F["Fees & Certificates"]
    H --> B["Live Bus Map & Alerts"]
    H --> N["Notices, Homework & Chat"]
```

---

## Key Features

| Area | Highlights |
|---|---|
| **Public School Page** | Editable welcome page with school logo, photo, about text, upcoming holidays/exams/events, contact details, map pin, and app QR code |
| **Academics & Setup** | Academic years, classes (including Class 11 & 12 streams), sections, subjects, teacher assignments, timetable, syllabus tracking, bulk Excel/CSV student import & promotion |
| **Attendance & Leave** | Quick daily register (past-date edits require a reason), BS/AD calendar with year/month picker, Excel register export, student/parent/staff leave, and biometric CSV/Excel import |
| **Homework & Learning** | Assignments with attachments, online submissions & grading, instant-filter subject library, and safe online class links (Google Meet, Zoom, Jitsi, Teams) |
| **Exams, MCQ & Report Cards** | Term & annual report cards, A4 tabulation sheets, fast marks entry grid, Excel marks ledger import/export, MCQ builder (AI JSON prompt + CSV/Excel import + auto-check), Directive 2078 defaults, CAS ratings, publish control & revision alerts |
| **Fees & Payments** | Bulk section invoicing, void unpaid invoice (audited), collection dashboard, bank transfer proof upload & review, and online payment flow *(sandbox/demo ready for Khalti/eSewa/Fonepay)* |
| **Transport & Safety** | Routes, stops, rider assignments, driver live GPS trip screen, OpenStreetMap live view, trip-start & stop-reached alerts, and one-tap driver call |
| **Communication & Control** | Targeted notices with Android push alerts, shared calendar, class chat (web + mobile) with admin mute/monitoring, profile edit approval queue, failed-login audits, and global search |
| **Certificates & Docs** | Print-ready Transfer, Character, and Bonafide certificates, ID-1 student photo cards, and private admin-only document vault |

---

## Old Paper-Based Way vs. eSkool

| Task | Paper Registers | eSkool |
|---|---|---|
| Attendance | Marked & counted slowly by hand | Tap in seconds; BS/AD calendar & Excel registers automatic |
| Report Cards | Re-typed & checked with calculators | Enter once; GPA, grades, ranks & PDFs automatic |
| Fees | Loose bill books & manual ledgers | Bulk invoices, void/audit trail, clear dashboard & digital receipts |
| Bus Location | Repeat calls to office & driver | Live street map, stop alerts & one-tap driver call |
| Notices | Paper slips lost in school bags | Targeted circulars + instant phone notifications |

---

## Proprietary License — All Rights Reserved

This is the **public showcase repository** for **eSkool by CRDYO** (product overview, screenshots, documentation, and official APK releases only). The private source code is maintained separately.

**No copying, editing, modifying, redistributing, reverse engineering, or commercial use is permitted without prior written permission from CRDYO.** See [LICENSE](LICENSE) for full terms.

**© 2027 CRDYO — eSkool. All Rights Reserved.** · [https://eskool.crdyo.com/](https://eskool.crdyo.com/)
