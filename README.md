# CareTrack: patient health monitoring for clinics

A web app for nurses and doctors in Guyana's health centres: patient records, vital-sign alerts, appointments, reminders and health analytics. It grew out of my BCA final-year project, *Digital Patient Health Monitoring System for Nurses and Doctors throughout Guyana Healthcare Facilities* (JAIN University, 2024).

> **Showcase repo.** The full source is private. This repo has screenshots and an overview. All patients, staff and readings are **fake demo data**, and phone numbers are masked.

![Today screen with patients who need attention](screenshots/1-dashboard.png)

## What it does

| Area | Features |
|---|---|
| Patient records | Auto-numbered patients with allergies (red banner), conditions, medicines, vital signs, lab results, immunizations, clinical notes and private documents |
| Vital-sign alerts | Out-of-range readings flagged **Watch** or **Urgent**; children are only checked on the readings where adult ranges don't apply |
| Trends | Blood pressure and blood sugar charts, drawn on the server as SVG so they work on slow connections |
| Appointments | Day schedule per facility, clash checks for patient and provider, Arrived / Seen / No-show / Cancel |
| Reminders | Tomorrow's appointments, vaccines due, medicines running out within 7 days, chronic patients with no check-up in 90 days |
| Analytics | No-show rate, blood pressure and sugar control, chronic disease register, weekly fever cases (outbreak watch), patients by region; counts only, no names |
| Security | Roles, an audit log of every sign-in, record view, download and change, idle sign-out after 30 minutes, sign-in lockout, private files served only after a permission check |

## Roles

| Role | Can do |
|---|---|
| Doctor | Everything clinical, including diagnosing and prescribing; analytics |
| Nurse | Vitals, allergies, labs, vaccines, notes and documents; booking |
| Records clerk | Register patients, booking, reminders; **cannot see medical records** |
| Facility manager | Analytics, audit log, setup |

## Screenshots

| | |
|---|---|
| ![Patients](screenshots/2-patients.png) | ![Patient record](screenshots/3-patient-record.png) |
| Patient list with latest alert status | Patient record with vitals and trend chart |
| ![Reminders](screenshots/4-reminders.png) | ![Analytics](screenshots/5-analytics.png) |
| Reminders to send | Health analytics (no names) |

## How it's built

- **Backend:** Python 3.12, Django 5.2, server-rendered pages
- **Charts:** plain SVG generated on the server (no chart library, no internet needed)
- **Database:** SQLite for the demo
- **Tests:** 64 automated tests (Django test runner), covering alert ranges, role access, reminders and appointment clashes

## Before real use

This is a demo. Before it holds real patient data it needs hosting that meets Guyana's Data Protection Act, HTTPS, backups, a signed agreement with the clinic, and the clinic's doctors confirming the alert ranges.

## Author

Built by **Amarnauth Ramdihol** (Guyana). More work: [github.com/aramdihol](https://github.com/aramdihol)

---

© 2026 Amarnauth Ramdihol. All rights reserved.
