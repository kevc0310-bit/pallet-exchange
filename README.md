# Pallet Marketplace MVP

A B2B marketplace connecting UK pallet suppliers and buyers. Suppliers list pallets quickly using a pre-loaded catalogue. Buyers find pallets by location and submit purchase requests. Contact details are only revealed after a deal is agreed.

## Timeline
- **Weeks 1-2:** Design & Architecture
- **Weeks 2-4:** Core MVP Build (backend + frontend in parallel)
- **Weeks 4-6:** Beta Testing with real users
- **Weeks 6-8:** Refinement & Launch

## Tech Stack
- **Frontend:** Lovable/V0 (Kevin)
- **Backend:** Node.js + Express (Coding Agent)
- **Database:** Supabase (PostgreSQL + Auth)
- **Hosting:** Vercel (frontend) + Railway/Render (backend)
- **Version Control:** GitHub

## Core Features (MVP)
1. User signup (supplier + buyer)
2. Supplier listing creation (5 min per listing)
3. Location-based search (postcode + radius)
4. Request-to-buy with contact gating
5. Supplier accept/reject workflow
6. Email notifications
7. Admin moderation dashboard

## Key Files
- `ARCHITECTURE.md` — Tech design, data model, API spec
- `DATABASE.md` — PostgreSQL schema
- `API.md` — Backend endpoints
- `FRONTEND.md` — UI flows and screens
- `SETUP.md` — Local development setup

## Getting Started

### Backend Setup
```bash
cd backend
npm install
# See SETUP.md for full instructions
```

### Frontend Setup
Open Lovable/V0 and start building screens from FRONTEND.md

## Repository Structure
```
pallet-marketplace/
├── backend/          (Node.js API)
├── frontend/         (Lovable screens)
├── docs/            (Architecture, API specs)
└── README.md
```

## Contacts
- **Product:** Kevin (kevc0310)
- **Backend Agent:** TBD
- **Frontend:** Kevin (Lovable)
