# Equipo TI — End-to-End ServiceNow Application (CSA Architecture Case Study)

> **Personal Developer Instance (PDI) Architecture & Implementation Showcase**  
> Built as part of a structured 9-module ServiceNow engineering track aligned with **Certified System Administrator (CSA)** best practices. *(Zero client or proprietary data; 100% PDI implementation.)*

## Overview

**Equipo TI** is a modular IT hardware request and lifecycle management application built natively on ServiceNow. It unifies formal approval-driven requests (**Service Catalog + RITM**) and rapid damage reporting (**Record Producer**) into a single `Task`-inherited operational model without duplicating business logic between client and server.

## Key Metrics & Scope

- **9 / 9 CSA Technical Domains** completed (100%)
- **74 Configured & Programmed Artifacts** consolidated into a clean export-ready **Update Set**
- **13 Granular ACL Rules** (table, field, and UI Page levels) verified via `Impersonate` across non-admin personas
- **4 Published Flow Designer Workflows** orchestrating approvals, catalog tracking, and notifications

## Architecture Highlights by Domain

| Module | ServiceNow Domain | Implemented Solution |
| :--- | :--- | :--- |
| **1** | Data Model & Inheritance | Custom table `u_equipment_request` extending `task`; CMDB `cmdb_ci` Reference Qualifier (`install_status!=7`); custom `state` choices isolated from base `task`. |
| **2** | UI Layer & Adaptive Portal | Role-aware UI Page (`eqt_project_home.do`), 3 conditional **UI Policies** + 2 Actions (dynamic urgency & required dates), and server-validated **UI Action** (`Escalar a Nivel 2`) using `GlideRecordSecure`. |
| **3** | Client-Server Logic | Reusable Script Include `EquipmentRequestUtils` (`client_callable = true`) shared across Business Rules, ACLs, and asynchronous `onChange` **Client Scripts** via **GlideAjax** (internal helpers prefixed with `_` to prevent remote invocation). |
| **4** | Security & Governance | **13 ACLs** separating UI presentation from true data security. Sensitive `u_costo_estimado` restricted by ACL (`read: itil`, `write: itil + u_equipo_manager`); custom assignment group `Soporte Equipo TI`. |
| **5** | Event-Driven Notifications | Decoupled event `equipment.request.created` enqueued via `gs.eventQueue()` triggering dynamic HTML notifications to the assigned support group. |
| **6** | Data Import & Sanitization | Historical CSV Data Source, staging table `u_equipment_request_history`, **Transform Map** with coalesce keys, and server-only `EquipmentRequestImportUtils` sanitizing malformed currency strings and CI references. |
| **7** | Service Portal & Orchestration | Dual intake channels on `/sp`: **Catalog Item** (formal approval -> REQ/RITM -> Equipment Request) and **Record Producer** (urgent damage reports), orchestrated by **4 Flow Designer flows**. |
| **8** | Delivery Packaging | Consolidated Update Set (`EQT-Entrega-consolidada`) marked `Complete` with zero transactional test data, ready for XML promotion. |
| **9** | Reporting & Analytics | Native bar/cost aggregation reports integrated into **2 Platform Analytics Dashboards** with role-scoped KPI widgets. |

## Security & Engineering Principles Applied

- **Defense in Depth:** UI Policies handle UX only; all write/read boundaries are enforced server-side via Business Rules and ACLs.
- **Single Source of Truth:** Shared Script Includes prevent logic drift between forms, catalog flows, and CSV imports.
- **Least Privilege:** Every role boundary (requester, ITIL technician, approver, manager) was validated with `Impersonate`.
