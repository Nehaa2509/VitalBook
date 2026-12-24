# ⭐ STAR Method — VitalBook (Hospital Appointment Management System)

> **Project:** VitalBook — Full-Stack Hospital Appointment Management System  
> **Stack:** Python 3.13 · Django 6.0 · Django REST Framework · SQLite / PostgreSQL · Cashfree UPI & Razorpay · Brevo HTTP API · `xhtml2pdf` · `qrcode` · Gunicorn & WhiteNoise  
> **Developer:** Sneha Rudani

---

## 📊 At a Glance

| Part | Summary |
| :--- | :--- |
| **Situation** | Manual hospital scheduling caused double-bookings, missed appointments, fragmented records, and no unified portal for payments or digital prescriptions. |
| **Task** | Design, build, test, and deploy a role-based web platform covering the full appointment lifecycle with a REST API and automated notifications. |
| **Action** | Built 12 relational models with DB-level integrity rules, dynamic 30-min slot loading, Cashfree UPI payment verification, OTP onboarding, Brevo HTTP API emails, PDF prescriptions, QR codes, 5 DRF API viewsets, and a custom KPI admin dashboard. |
| **Result** | 12 models, 29 templates, 5 REST API viewsets, 61 Git commits, DB-enforced zero double-booking, reliable HTTP email delivery, and production-ready cloud deployment config. |

---

## 🟡 S — Situation

During my internship, the goal was to build a centralized platform where patients could **discover doctors, book appointments, pay online, and access prescriptions** without relying on manual calls, paper slips, or spreadsheets. The manual workflow led to several key problems:

- **Double-booking risk** — multiple patients requesting the same doctor's time slot with no database-level enforcement.
- **No unified scheduling & cancellation policy** — no automated way to calculate live 30-minute availability or enforce a 24-hour free cancellation window.
- **Fragmented records & prescriptions** — medical reports, bills, and prescriptions were scattered across email chains and physical copies.
- **Unreliable notifications** — manual confirmations and standard SMTP emails were prone to failures on cloud hosting platforms, leading to missed appointments.

The project needed a **production-grade full-stack web platform** serving patients, doctors, and administrators, complete with a **programmatic REST API** and cloud deployment configuration.

---

## 🟢 T — Task

I was responsible as the **full-stack developer** for designing, building, testing, and preparing **VitalBook** for production deployment end-to-end. My specific deliverables were:

1. **Relational database schema & business rules** enforcing zero double-booking, valid prescription issuance, and cancellation billing.
2. **Role-based portals** for **Patients**, **Doctors**, and **Administrators** (including a custom KPI admin dashboard).
3. **Dynamic slot booking & AJAX UI** based on each doctor's weekly availability and existing bookings.
4. **Online payments & digital documents** — UPI payment order creation, webhook verification, downloadable PDF prescriptions, and QR-coded appointments.
5. **Account security & automated messaging** — 6-digit OTP verification and transactional email delivery for every lifecycle event.
6. **RESTful API & deployment setup** using Django REST Framework, Gunicorn, WhiteNoise, and environment-based database switching.

---

## 🔵 A — Action

### 1. Database Modeling & Business Integrity
- Designed **12 interconnected models** in [`appointment/models.py`](appointment/models.py): `Specialization`, `Doctor`, `Availability`, `Patient`, `Appointment`, `Billing`, `Payment`, `Prescription`, `Review`, `ContactMessage`, `MedicalRecord`, and `OTPVerification`.
- **Prevented double-booking** at the database level with `unique_together = ['doctor', 'date', 'time']` on `Appointment` and `unique_together = ('doctor', 'day')` on `Availability`.
- **Enforced prescription integrity** via `Prescription.clean()` / `save()` so prescriptions can only be issued for `Completed` appointments with a `Completed` payment.
- **Implemented cancellation policy** via `Appointment.can_cancel_free()` (24-hour free window) paired with `Billing` tracking for consultation and cancellation fees.
- Validated phone formats with `RegexValidator` and restricted uploaded medical reports to `.pdf` files via `FileExtensionValidator`.

### 2. Dynamic Slot Engine & Role-Based Workflows
- Built [`appointment/slot_utils.py`](appointment/slot_utils.py) to dynamically generate **30-minute appointment slots** from each doctor's shift schedule, excluding non-cancelled bookings and filtering out past times for the current day.
- Implemented **Patient, Doctor, and Admin views** across [`appointment/views.py`](appointment/views.py) and **29 templates** under `appointment/templates/appointment/` — supporting search, AJAX slot loading, rescheduling, medical record uploads, and appointment reviews.
- Built a custom **`VitalBookAdminSite`** in [`appointment/admin.py`](appointment/admin.py) showing real-time daily KPIs (today's appointments, pending/confirmed counts, today's & total revenue) and a pending approval queue.

### 3. Security, Payments & Digital Documents
- Added **6-digit email/mobile OTP verification** with a 10-minute expiration window via `OTPVerification`.
- Integrated **Cashfree UPI payments** in [`appointment/upi_utils.py`](appointment/upi_utils.py) covering order creation, payment verification, and HMAC webhook signature validation (with Razorpay fields and SDK also supported in [`models.py`](appointment/models.py) and [`requirements.txt`](requirements.txt)).
- Added **PDF prescription downloads** using `xhtml2pdf` and **QR codes** on appointments using `qrcode`.

### 4. Transactional Email Migration & Reminders
- Built [`appointment/otp_email.py`](appointment/otp_email.py) and [`appointment/email_utils.py`](appointment/email_utils.py) to send HTML emails for OTPs, booking confirmations, cancellations (to both patient and doctor), payment receipts, review thank-yous, and reminders.
- **Migrated from SMTP to the Brevo v3 HTTP API** (`sib-api-v3-sdk` / `https://api.brevo.com/v3/smtp/email`) so transactional emails remain reliable in cloud environments without blocking on SMTP ports.
- Added management commands (`send_appointment_reminders`, `send_hourly_reminders`) to automate reminder delivery while tracking `last_reminder_hour` on each appointment.

### 5. REST API & Cloud Deployment
- Exposed **5 Django REST Framework viewsets** in [`appointment/api_views.py`](appointment/api_views.py) (`specializations`, `doctors`, `patients`, `appointments`, `reviews`) with filtering, search, ordering, and custom actions (`reviews`, `available_slots`, `cancel`, `confirm`, `complete`).
- Automatically recalculated each doctor's average rating whenever a verified review is submitted for a completed appointment.
- Configured production deployment with [`Procfile`](Procfile) (Gunicorn), [`build.sh`](build.sh) (dependency install, `collectstatic`, migrations), WhiteNoise static serving, and dual SQLite/PostgreSQL support via `dj-database-url` and `psycopg2-binary`.
- Wrote verification scripts covering properties, dashboards, doctor search, and email delivery (`test_*.py`).

---

## 🟣 R — Result

| Metric / Outcome | Verified Impact |
| :--- | :--- |
| **Data Model** | **12 relational Django models** with DB-level uniqueness and model-level prescription validation |
| **UI & Templates** | **29 templates** powering Patient, Doctor, and Admin workflows plus custom KPI dashboard |
| **REST API** | **5 DRF viewsets** with search, filtering, role-scoped querysets, and 5 custom actions |
| **Reliability** | Zero double-booking enforced via `unique_together`; graceful HTTP email delivery via **Brevo API** |
| **Automation** | Automated HTML emails for bookings, cancellations, receipts, OTPs, and hourly reminders |
| **Engineering History** | **61 Git commits** with Gunicorn + WhiteNoise deployment scripts and **5 test scripts** |

- Delivered a complete, end-to-end hospital booking system covering authentication, live slot discovery, payments, billing, prescriptions, medical records, reviews, and notifications.
- Replaced fragile SMTP delivery with non-blocking **Brevo HTTP API** transactional emails across the entire application.
- *(Tip: Add any personal metrics you measured during your demo/testing — e.g., number of seeded/demo bookings, live uptime link, or reduction in manual scheduling time.)*

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    U["Patient / Doctor / Admin"] --> W["Django Views & Templates (29)"]
    U --> API["DRF REST API (5 ViewSets)"]
    W --> S["Slot Engine & Business Rules"]
    API --> S
    S --> DB[("SQLite / PostgreSQL (12 Models)")]
    W --> PAY["Cashfree UPI / Razorpay"]
    W --> DOC["xhtml2pdf & QR Code"]
    W --> MAIL["Brevo HTTP API (v3)"]
    CMD["Reminder Commands"] --> MAIL
    MAIL --> U
```

---

## 💡 Key Talking Point for Interviews

> *"One of the most practical engineering challenges was ensuring **reliable transactional email delivery in production**. Initially, SMTP-based email sending was unreliable on cloud hosting, so I refactored the notification layer to use the **Brevo v3 HTTP API** with graceful error handling and generalized it across OTP verification, booking confirmations, cancellations, receipts, and hourly reminders. On the data integrity side, I paired a dynamic 30-minute slot engine with **database-level `unique_together` constraints** and **model-level `clean()` checks** so neither double-bookings nor unpaid prescriptions could slip through."*

---

## 📁 File Reference

| Component | File | Purpose |
| :--- | :--- | :--- |
| **Database Models** | [`appointment/models.py`](appointment/models.py) | 12 models, uniqueness constraints, cancellation & prescription rules |
| **URL Routing** | [`appointment/urls.py`](appointment/urls.py) | Web routes, payment webhooks, PDF downloads, and DRF router |
| **Web Views** | [`appointment/views.py`](appointment/views.py) | Patient, doctor, admin, payment, OTP, and medical record handlers |
| **REST API** | [`appointment/api_views.py`](appointment/api_views.py) | 5 DRF viewsets with permissions, filters, and custom actions |
| **Custom Admin** | [`appointment/admin.py`](appointment/admin.py) | `VitalBookAdminSite` with live daily KPIs and approval queue |
| **Slot Engine** | [`appointment/slot_utils.py`](appointment/slot_utils.py) | Dynamic 30-minute slot generation from doctor availability |
| **Payments** | [`appointment/upi_utils.py`](appointment/upi_utils.py) | Cashfree UPI order creation, verification, and webhook HMAC check |
| **Email (Brevo)** | [`appointment/otp_email.py`](appointment/otp_email.py) | Brevo v3 HTTP API client and styled OTP email template |
| **Email Events** | [`appointment/email_utils.py`](appointment/email_utils.py) | Booking, cancellation, reminder, and receipt HTML emails |
| **Deployment** | [`Procfile`](Procfile) · [`build.sh`](build.sh) | Gunicorn entrypoint, static collection, and DB migration script |
| **Dependencies** | [`requirements.txt`](requirements.txt) | Pinned Python packages (Django 6.0, DRF, Brevo, Cashfree/Razorpay, PDF) |
| **Project Docs** | [`README.md`](README.md) | Setup guide, demo credentials, and application flow overview |
