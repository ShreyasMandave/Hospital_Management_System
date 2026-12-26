# HealSphere

AI-powered modular monolith hospital management platform that turns patient intake, scheduling, clinical encounters, billing, and pharmacy operations into structured, auditable workflows.

**From Registration → Queue & Consultation → Validated Records → Billing & Audit Trail**

## Overview

HealSphere is a full-stack Hospital Management System built with a **React JS (Vite)** frontend, a **FastAPI (Uvicorn)** backend, and **PostgreSQL**, designed for zero-cost hosting without sacrificing clean domain boundaries. Rather than acting as a standalone register or spreadsheet tracker, HealSphere connects authentication, patient records, conflict-safe appointments, consultation notes, snapshotted invoicing, and pharmacy stock deductions in one codebase.

Our long-term vision is to provide a maintainable operational core for clinics and hospitals while keeping modules clear enough to extract services later.

## The Problem

Front-desk, clinical, and billing teams often lose time stitching together disconnected tools before care or settlement can move forward:

```text
Patient Arrives
      │
      ▼
Manual Intake & ID Check
      │
      ▼
Verify Doctor Slot
      │
      ▼
Update Waiting Queue
      │
      ▼
Record Vitals & Prescription
      │
      ▼
Reconcile Charges & Stock
      │
      ▼
Print Receipt / Export Summary

This process is:

Repetitive across shifts

Prone to double-booking and stale balances

Hard to audit when records change

Slow to scale across departments

Costly when relying on paid enterprise licenses

Our Solution
HealSphere automates the end-to-end operational pipeline inside a modular monolith:
Sign In (JWT + RBAC)
        │
        ▼
Patient & Doctor Lookup
        │
        ▼
Conflict-Safe Slot Booking
        │
        ▼
OPD Check-In & Queue
        │
        ▼
Consultation & Prescriptions
        │
        ▼
Transactional Billing & Stock
        │
        ▼
Audit Trail & Print Views
Sign In (JWT + RBAC)
        │
        ▼
Patient & Doctor Lookup
        │
        ▼
Conflict-Safe Slot Booking
        │
        ▼
OPD Check-In & Queue
        │
        ▼
Consultation & Prescriptions
        │
        ▼
Transactional Billing & Stock
        │
        ▼
Audit Trail & Print Views



Development Philosophy
Every feature is evaluated against three questions:

Does it cut manual front-desk or clinical effort?

Does it prevent invalid states (double bookings, stale prices, stock drift)?

Does it keep code easy to read, test, and deploy on free tiers?

Environment Variables
Backend (.env / Render): DATABASE_URL, JWT_SECRET, CORS_ORIGINS

Frontend (.env / Vercel): VITE_API_BASE_URL

Contributing
Contributions are welcome across modular domain design, schema constraints, RBAC and audit-logging hardening, frontend accessibility, CSS consistency, test coverage, and documentation.

Disclaimer
HealSphere is under active design and implementation; schemas, endpoints, and free-tier quotas may evolve as requirements mature. Built with a documentation-first mindset for zero-cost hospital operations.