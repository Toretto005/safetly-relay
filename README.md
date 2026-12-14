# Safetly Relay

**A parcel logistics platform built around local pickup and drop-off points.**

Safetly Relay connects the teams that manage parcels with the local service locations where people hand them over or collect them. It brings those workflows into one web application, from tracking parcel activity to finding a relay point and viewing a digital receipt.

## What I worked on

| Area | What the application delivers |
| --- | --- |
| **Operations dashboards** | Dedicated workspaces for back-office staff, logistics teams, relay-point operators, and service companies. |
| **Parcel operations** | Interfaces for managing parcel activity, scanning QR codes and barcodes, and generating labels. |
| **Relay-point discovery** | Public listings and interactive maps that help people find service locations. |
| **Digital receipts** | Customer-facing receipt views and tools for generating PDF documents. |
| **Operational reporting** | Charts for parcel volumes, status distribution, and performance metrics. |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Web application | Next.js, React, TypeScript |
| UI and forms | Tailwind CSS, Radix UI, React Hook Form, Zod |
| Data and authentication | Supabase and PostgreSQL |
| Maps | Leaflet and MapLibre GL |
| Reporting | Recharts |
| Scanning and documents | ZXing, React PDF, pdf-lib |
| Runtime and packaging | Node.js and Docker |

## How the pieces fit together

- **Back-office and logistics teams** use dashboards to manage parcel activity and review operating metrics.
- **Relay-point operators** work with parcels at the handoff, where scanning and labels connect the physical parcel to its digital record.
- **Customers** use a public map to locate a relay point and can view their receipt online.

The project gave me experience building for several audiences in one application. The workflows connect geospatial discovery, physical parcel handling, and digital records, with a different interface for each role.
