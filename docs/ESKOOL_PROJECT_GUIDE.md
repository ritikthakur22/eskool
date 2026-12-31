# eSkool — Simple Project Guide

A plain-language guide to **eSkool**: what it is, who uses it, how it works, every feature inside it, and how it replaces slow paper work in schools.

---

## 1. The 30-Second Summary

> **eSkool** is an all-in-one digital school system made for schools in Nepal. Instead of using paper registers, hand-calculated marksheets, loose fee receipts, and endless phone calls, **everyone connects in one place** — principals, office staff, teachers, students, parents, and bus drivers — using a **mobile app** or a **website**.

---

## 2. What Is This Project?

Every school runs dozens of daily tasks: taking attendance, assigning homework, conducting exams, preparing report cards, tracking bus routes, collecting fees, sending notices, and issuing certificates.

Normally, these tasks are scattered across paper registers, notebooks, spreadsheets, chat groups, and phone calls. Papers get lost, calculations take days, and parents often do not know what is happening at school until it is too late.

**eSkool brings the whole school into one simple digital platform**, built with Nepal's school system in mind:
- **Bikram Sambat (BS) calendar** alongside English (AD) dates.
- **Nepal Letter Grading (Directive 2078)** defaults built in (A+ down to D and NG), with customizable weights and grade bands.
- **Class 1 to 3 outcome-based CAS ratings** as well as **Class 4+ marks-based CAS**.
- **Support for higher secondary streams** (like Class 11 Science, Management, Arts).
- **Nepali Rupees (NPR)** fee billing, receipts, and bank-transfer review.
- **One private copy per school** — each school gets its own separate setup and database, so one school's data is never mixed with another school's.

---

## 3. Applications & Who Uses What

eSkool has **three parts** working together:

| Part | What it is | Who uses it |
|---|---|---|
| **Android Mobile App** | Installed on phones from the Play Store / APK | Students, Parents, Teachers, Admins, and Bus Drivers |
| **Website (also installable like an app)** | Opened in any browser on a laptop, tablet, or phone — plus a public school welcome page | Admins, Teachers, Students, and Parents |
| **Central Server (the "Brain")** | Runs quietly in the background to save data, check permissions, create documents, and send alerts | Nobody opens it directly — it powers both the app and the website |

### The 6 User Roles

| Role | Simple description | Best used on |
|---|---|---|
| **Super Admin** | System owners/developers with full access to setup and settings | Website & App |
| **Admin (School Office)** | Runs daily school operations: accounts, classes, fees, report cards, transport, certificates, notices, and reports | Website & App |
| **Teacher** | Takes attendance, sets & grades homework, enters marks, tracks syllabus, writes remarks/CAS ratings, and chats with students | App & Website |
| **Student** | Sees routine, homework, results, attendance, fees, notices, library, online class links, bus location, and class chat | App & Website |
| **Parent** | Sees everything for **each linked child** (easy child switcher), pays/checks fees, tracks the school bus, and files leave requests | App & Website |
| **Bus Driver** | Starts pickup/drop trips and shares the bus's live location so parents and office can track it | Mobile App only |

> **Built-in safety:** Bus drivers only see their bus trip tools and calendar — they cannot access student grades, fees, or private school records. Parents can only see their own linked children. Teachers can only edit the classes and subjects they are assigned to.

---

## 4. Old Way (Paper) vs. eSkool

| Daily Task | Old Paper-Based Way | With eSkool |
|---|---|---|
| **Attendance** | Paper register filled in every morning; someone counts totals by hand at month end | Tap to mark Present / Absent / Late / Half-day in seconds; monthly BS calendar, totals, percentages, and Excel register are automatic |
| **Marks & Report Cards** | Teachers write marks on sheets; office re-types, adds totals, checks ranks, and prints one by one | Enter marks once (online or via Excel); totals, GPA, grades, highest/average, ranks, term & annual cards, and tabulation sheets are calculated automatically |
| **Fees & Receipts** | Paper bill books, manual ledgers, hard to track who paid and who is overdue | Generate bills for an entire section at once; students/parents view dues, upload bank transfer proof, and office approves or rejects with full history |
| **School Notices** | Paper circulars in bags that get lost or forgotten, or unorganized chat groups | Post once (whole school or selected classes) and phones receive an instant notification |
| **Homework** | Written on board or notebook; parents don't know what is due or already done | Teachers post homework with dates and attachments; students submit online; teachers grade and give feedback in one place |
| **Bus Tracking** | Parents call the driver or school office asking "Where is the bus?" | Live map shows the bus moving, estimates arrival, alerts when a trip starts and stops are reached, and offers one-tap call to the driver |
| **Leave & Complaints** | Loose handwritten letters passed around desks | Submit in-app or online; office approves or rejects; decision is sent straight back as a notification |
| **Certificates & ID Cards** | Re-typed manually in Word every time a student asks | One click generates print-ready Transfer, Character, and Bonafide certificates and ID cards with the school logo and student photo |
| **Student Admission & Promotion** | Re-writing hundreds of student names every new academic year | Import students/teachers from Excel in bulk; promote an entire class to the next grade in minutes while keeping past history |
| **Safety & Backups** | Registers can be torn, soaked, lost, or viewed by anyone | Stored securely in a cloud database with login protection and an activity log showing who changed what and when |

---

## 5. Simple System Architecture

Think of eSkool like a **well-organized school office**:

- **Front Desk (Website & Public Page)** — Where the public checks school info, and where office staff, teachers, students, and parents work from a browser.
- **Mobile Counter (Android App)** — The pocket version people carry every day, plus the bus driver's live GPS sender and instant phone alerts.
- **Office Manager (Central Server / API)** — Every request goes here first. It checks *"Who are you?"*, *"Which school do you belong to?"*, and *"Are you allowed to do this?"* before doing anything.
- **Main Filing Cabinet (Database)** — Safely holds students, classes, attendance, marks, fees, notices, and logs.
- **Photo & File Room (Cloud Storage)** — Stores student photos, homework files, proof screenshots, and private identity documents.
- **Notice Runner (Push Alerts)** — Delivers instant alerts to Android phones when notices, homework, results, bus updates, or messages arrive.

### Simple note on how the technology fits together (optional reading)
- **Website:** Next.js (React) — keeps sign-in tokens safely on the server side (never exposed in the browser)
- **Mobile App:** React Native + Expo (Android)
- **Central Server:** NestJS API with role checks and strict input validation
- **Database:** PostgreSQL (via Prisma)
- **Files:** Cloudinary (private signed links for sensitive student documents)
- **Notifications:** Expo Push Service + Firebase Cloud Messaging (FCM)
- **Maps:** OpenStreetMap + Leaflet (free, no paid map key needed)
- **Hosting:** Website on Vercel, Server on Render, Database on Neon

---

## 6. Simple Diagrams (Easy for Non-Tech Readers)

### Diagram 1: How Everything Connects

```mermaid
flowchart LR
    subgraph People["Who Uses eSkool"]
        A["Admins & Office"]
        T["Teachers"]
        F["Students & Parents"]
        D["Bus Drivers"]
    end

    subgraph Screens["How They Open It"]
        W["Website\n(Phone or Computer)"]
        M["Android Mobile App"]
    end

    S["eSkool Central Server\n(Checks Login & Permissions)"]

    subgraph Behind["Behind the Scenes"]
        DB[("School Database\n(Records & Marks)")]
        FS["File Storage\n(Photos & Documents)"]
        PN["Phone Alert Service\n(Push Notifications)"]
        MP["OpenStreetMap\n(Live Bus Map)"]
    end

    A --> W
    A --> M
    T --> W
    T --> M
    F --> W
    F --> M
    D --> M

    W --> S
    M --> S

    S --> DB
    S --> FS
    S --> PN
    PN -.->|"Alerts"| M
    M -.->|"Map view"| MP
    W -.->|"Map view"| MP
```

### Diagram 2: A Normal School Day with eSkool

```mermaid
flowchart TD
    Step1["1. Morning Bus\nDriver starts trip -> Parents see live map & stop alerts"]
    Step2["2. Morning Attendance\nTeacher marks class -> Parents see updates & low-attendance flags"]
    Step3["3. Classes & Homework\nRoutine, syllabus progress, online class link & homework posted"]
    Step4["4. After School\nStudents submit homework -> Teachers grade & send remarks"]
    Step5["5. Exams & Results\nMarks entered -> Office publishes -> Report cards & PDFs ready"]
    Step6["6. Notices & Fees\nHoliday circulars, leave approvals & fee receipts in one place"]

    Step1 --> Step2 --> Step3 --> Step4 --> Step5 --> Step6
```

### Diagram 3: How eSkool Keeps Data Safe

```mermaid
flowchart LR
    U["User opens App or Website"] --> L["Signs in with School Account"]
    L --> C{"Server Checks:\n1. Valid account?\n2. Right school?\n3. Right role?"}
    C -->|"No"| X["Blocked\n(Nothing shown or changed)"]
    C -->|"Yes"| OK["Allowed data only\n(e.g. Parent sees only their child,\nTeacher sees only their classes)"]
```

---

## 7. Complete List of Features

### A. Public School Front Page (No Login Needed)
- Shows the **school name, logo, address, photo, and "About" text**.
- Displays the **next 5 upcoming holidays, exams, and events** automatically (private staff meetings are never shown).
- Shows **contact info** (phone, email, office hours), an **interactive map pin**, and a Google Maps directions link.
- Includes a **"Get the Android app" button and scannable QR code**.
- Admins can edit all public page details right inside **Settings**.

### B. Academics & Class Setup
- **Academic years, classes, sections, and subjects** (including streams like *Class 11 Science*, *Management*, *Arts*).
- **Class teacher** assignment per section and **subject teacher** assignment per class/section/year.
- **Class routine / timetable** editor and viewer (with routine file/image support too).
- **Syllabus tracking**: define topics per class & subject; teachers tick off covered topics per section; students and parents see progress.
- **Bulk Excel import**: upload a spreadsheet of students or teachers, preview errors before saving, and generate login sheets with random passwords.
- **Bulk student promotion**: move, retain, or skip whole sections into the next academic year while keeping old years' history intact.

### C. Attendance & Leave Management
- **Daily student attendance** (Present, Absent, Late, Half-day) with quick "Mark all present" option.
- **Smart safeguards**: future dates cannot be marked, and marking/editing a **past date requires a written reason**.
- **Bikram Sambat (BS) + AD monthly calendar** with summary stats and color + text labels.
- **Printable/downloadable Excel attendance register** (paper-style day-by-day grid with Saturdays shaded and totals).
- **Low-attendance overview** (flags students below 75% in Reports).
- **Leave requests** for students, parents (on behalf of a linked child), and teachers/staff — nobody can approve their own request. Approved staff leave automatically counts as paid leave in staff attendance.
- **Staff attendance**: import punch logs directly from biometric devices (CSV / Excel, compatible with common formats like ZKTeco, eSSL, Realtime), plus manual day corrections that future imports never overwrite.

### D. Homework & Learning
- **Homework assignments** with due dates, descriptions, subject/section or whole-class targeting, and file attachments.
- **Online submissions**: students submit text and/or an attachment directly from phone or web.
- **Grading & feedback**: teachers view submitted vs. pending students, give grades and written feedback.
- **Library**: digital study materials organized by subject for all roles.
- **Online classes**: schedule classes with validated meeting links (**Google Meet, Zoom, Jitsi, Microsoft Teams** only, for student safety) with push reminders and join button opening 15 minutes before start.

### E. Exams, Marks & Report Cards
- **Exam setup**: Weekly, Monthly, 1st/2nd/3rd Terminal, Final, CAS, and Other exams, with optional **Theory + Practical** full marks.
- **Fast marks entry grid** on web (keyboard arrow/Enter navigation, highlights invalid marks above full marks or below zero, warns before leaving unsaved work).
- **Online MCQ exams** on the mobile app (create questions, attempt exams, automatic scoring).
- **Excel marks ledger (round-trip)**: download a section's marks sheet as Excel, fill marks offline if preferred, preview cell-by-cell validation errors, and upload it back to save cleanly.
- **Assessment scheme**: configure term weights (e.g., 10 / 10 / 10 / 70) and grade bands (defaults to Nepal Directive 2078).
- **Continuous Assessment System (CAS)**: marks-based CAS for upper grades and **4-level outcome ratings** (*Below Basic, Basic, Proficient, Advanced*) for Classes 1–3.
- **Term & Annual Report Cards + Tabulation Sheet**:
  - Automatic totals, percentage, **GPA**, letter grade, **section rank**, highest & average per subject.
  - School logo, official stamp, principal signature, and class-teacher signature.
  - Flexible remark modes (*default / typed per student / blank box for handwriting*) with fixed-size boxes so the printed layout never shifts.
  - **Publish control**: students and parents only see terminal/final results after an admin publishes them.
  - **Revision tracking**: if marks change after publishing, the card prints *"Revised on..."* and only the affected students get notified.
- **Section progress reports & one-click bulk class marksheets** (all students' report cards ready to print/PDF at once).

### F. Fees & Payments
- **Bulk invoice creation**: bill an entire section at once (auto-numbered, marks overdue automatically).
- **Collection dashboard**: see total collected, due, overdue, outstanding balance, and pending payment proofs.
- **Student & parent fee view**: clear statements, unpaid/paid tabs, receipts, and due dates.
- **Manual bank transfer proof**: students upload transfer screenshots; admins approve or reject with review history.
- **Online payments** *(currently in Demo mode — see Section 9)*: built to plug in Nepali gateways like **eSewa, Khalti, or Fonepay** without changing the rest of the app.

### G. Transport & Live Bus Tracking
- **Route & stop manager**: create bus routes, vehicle numbers, drivers, stops, map coordinates, and pickup times.
- **Rider assignments**: assign students to routes and stops.
- **Driver trip screen (mobile)**: start Pickup or Drop trip; keeps screen awake and sends live GPS location automatically (foreground only — no invasive background tracking).
- **Live map for parents, students & admins**: watch the bus move on OpenStreetMap, see estimated arrival, get automatic notifications when the bus starts and reaches your stop, and call the driver in one tap.

### H. Communication & School Community
- **Notices**: post school-wide or targeted to specific classes, with categories (Exam, Holiday, Academic, Important, General) and instant push notifications.
- **Academic calendar**: manage holidays, exams, events, and meetings (visible in BS and AD).
- **Class chat & direct messages**: built-in messaging between classes/users, plus **Admin Chat Monitoring** for safety.
- **Teacher remarks (digital diary)**: praise, notes, or concerns written per student, visible to the student and linked parents (push alert hides sensitive text).
- **Complaints / feedback**: submit issues with optional attachments; office reviews and resolves them with status alerts.
- **SMS Outbox** *(ready to connect — see Section 9)*: automatically queues absence alerts for parents with duplicate prevention (records what would be sent until an SMS provider is connected).

### I. Certificates, ID Cards & Records
- **Transfer, Character, and Bonafide certificates**: generated as print-ready A4 sheets with school header, logo, and entered details (reason, conduct, reference number, leaving date).
- **Printable Student ID cards**: sized to standard ID-1 card format (86×54 mm) on an A4 sheet, complete with student photo.
- **Private student document vault (Admins only)**: store birth certificates, transfer papers, etc. privately in cloud storage. Each view creates a temporary **5-minute signed link** and records an audit entry.
- **Child profile for parents**: read-only summary with photo, roll number, admission number, EMIS, DOB, blood group, address, and class.

### J. Security, Ease of Use & Settings
- **Sign in** with school account ID/email + password, or **Google Sign-In**.
- **Fingerprint / biometric unlock** on the mobile app.
- **Dark mode & light mode** support.
- **Installable web app (PWA)**: add the website straight to a phone or laptop home screen, with a phone-friendly bottom navigation bar.
- **Audit logs**: records important actions (creating notices, issuing certificates, viewing private documents, login activity, and real IP addresses).
- **School settings**: upload school logo, official stamp, principal signature, class-teacher signature (on teacher's profile), and default report card remarks.
- **Built-in protection**: login rate limiting (blocks repeated failed password guesses without locking out normal school labs), strict role checks on every server route, and school data strictly isolated.

---

## 8. Where eSkool Makes Real Workload Super Simple

These are the biggest everyday headaches eSkool removes immediately:

1. **Result & Report Card Season (Days -> Minutes)**
   - Teachers enter marks straight into a clean grid **or** fill the downloaded Excel sheet and upload it back.
   - eSkool handles theory + practical totals, GPA, grades, averages, highest marks, ranks, and prints the whole class's report cards and tabulation sheet together.
2. **Monthly Attendance & Registers (Hours -> Seconds)**
   - Marking a whole class takes a few taps on a phone or laptop.
   - Month-end summaries, BS calendar views, low-attendance lists, and the formatted Excel attendance register are ready instantly.
3. **Fee Billing & Tracking (Paper Books -> Clear Dashboard)**
   - Instead of writing individual bills for every student in a section, admins issue them in one batch.
   - Everyone can see exact paid/unpaid status without searching through drawers.
4. **Fewer Repetitive Phone Calls to the Office**
   - *"Where is the bus?"* -> Check **My Bus**.
   - *"Is tomorrow a holiday?"* -> Check **Notices** or the **Public Website**.
   - *"What was the homework?"* -> Check **Homework**.
   - *"How much fee is due?"* -> Check **Fees**.
   - *"Are results out?"* -> Automatic alert when published.
5. **New Year Setup & Promotions**
   - Upload a whole list of new students or teachers from Excel instead of typing accounts one by one.
   - Promote an entire class to the next grade in one guided screen while keeping old records safe.
6. **Instant Office Paperwork**
   - Transfer, Character, and Bonafide certificates and student ID cards are ready to print in seconds with consistent school branding.
7. **One Place for Parents with Multiple Children**
   - Parents with two or more kids in the same school switch between them in one tap — no separate logins needed.

---

## 9. Honest Notes: What Is Ready to Connect vs. Optional Later

To keep expectations completely clear when presenting eSkool:

| Item | Current Status |
|---|---|
| **Online fee payment (eSewa / Khalti / Fonepay)** | Built in **Demo mode**. Connecting a real gateway only requires adding the provider adapter and merchant keys. |
| **Bank transfer details on Fees page** | Ready — school enters its real bank name, account number, and QR code in server settings (until then, a "DEMO" warning is displayed so no one transfers to fake info). |
| **SMS text messages (Sparrow / Aakash)** | Built as an **SMS Outbox** that logs absence alerts safely without spending money until a real SMS account is connected. |
| **Staff payroll payslips** | Backend and calculations are built, while the website currently marks the payroll tab as **"Payroll · soon"** (paused by choice; biometric import & staff attendance work now). |
| **Online MCQ exams** | Available on the **Android mobile app** (not yet on the website). |
| **Push notifications** | Delivered to the **Android app** (the website updates automatically while open). |
| **Forgot password** | Intentionally handled by the **school office/admin** resetting the password for security. |
| **iOS app & Nepali UI language** | iPhone users can install the **website to their home screen**; full Nepali language translation is planned for a future update. |

### Intentionally Left Out (To Keep It Simple & Reliable)
eSkool avoids bloat that makes school software hard to learn: **no auto timetable solver, no canteen/hostel/inventory accounting, no heavy offline sync engine, and no video-hosting servers** (it safely connects to Zoom/Meet/Teams/Jitsi instead).

---

## 10. Quick Questions People Often Ask (FAQ)

**Do parents and students have to install an app?**
No. They can use the **Android app** or simply open the **website** on any phone or computer (and add it to their home screen).

**Can a school run eSkool alongside other schools without mixing data?**
Yes. Every school gets its own separate copy and database, so student, staff, and fee data are completely isolated.

**Does it work with Nepali dates and grading?**
Yes. Attendance, routines, and calendars support **Bikram Sambat (BS)** alongside AD dates, and results default to Nepal's **Directive 2078** letter grading bands.

**What if a teacher is more comfortable using Excel?**
Teachers can download the class **marks ledger in Excel**, type marks offline, and upload it back — eSkool checks every cell for mistakes before saving anything.

**What if a parent has two children at the school?**
One parent account links to all their children. A simple child switcher lets them view each child's attendance, homework, results, fees, leave, and bus separately.

**Is sensitive student paperwork safe?**
Yes. Admin-only documents (like birth certificates or transfer records) are stored privately and opened only with a temporary 5-minute link, and every view is recorded in the audit log.

**Can parents call the bus driver directly?**
Yes. Inside **My Bus**, parents can view the route, live map, and tap once to call the assigned driver.

---

*Built to make school life calmer, clearer, and lighter for everyone.*
