# Quick Start Guide

## For Kevin (Product + Frontend)

1. **Create a GitHub account** (if you don't have one): [github.com](https://github.com)
2. **Your username:** `kevc0310-bit`
3. **Clone the repo:**
   ```bash
   git clone https://github.com/kevc0310-bit/pallet-marketplace.git
   ```

4. **Start building frontend in Lovable/V0**
   - Open Lovable/V0
   - Create new project: "Pallet Marketplace"
   - Follow the screens in `docs/FRONTEND.md`
   - Week 1 focus: Home, Login, Browse, Listing Detail, Dashboards

5. **Review these docs first:**
   - `docs/FRONTEND.md` — Screens you need to build
   - `docs/ARCHITECTURE.md` — Tech design & data flow
   - `docs/PROJECT_TIMELINE.md` — What happens each week

6. **Key milestones this week:**
   - [ ] GitHub account created
   - [ ] Home page built
   - [ ] Login/Signup pages built
   - [ ] Browse/Search page built
   - [ ] Listing detail page built

---

## For Elon (Me, Coordination)

1. **Set up GitHub repo** (using kevc0310-bit account)
2. **Create Supabase project**
3. **Start recruiting beta users** (50-100 UK pallet dealers)
4. **Coordinate with Coding Agent** (backend development)
5. **Weekly syncs:** Monday 10am PST

---

## For Coding Agent (Backend)

1. **Review these docs:**
   - `docs/ARCHITECTURE.md` — API design & data model
   - `docs/DATABASE.md` — PostgreSQL schema
   - `docs/PROJECT_TIMELINE.md` — Timeline & deliverables

2. **Set up:**
   - Node.js + Express project
   - Supabase connection
   - Database migrations
   - Authentication (signup/login/verify)

3. **Week 1 focus:**
   - Auth endpoints working
   - Database schema created
   - Listings CRUD endpoints

---

## Critical Path (First 3 Weeks)

```
Week 1:
├─ Kevin: Frontend wireframes (5 main screens)
├─ Agent: Auth + listings API
└─ Elon: Repo setup + beta recruiting

Week 2:
├─ Kevin: Dashboard screens + API integration
├─ Agent: Purchase requests + deals flow
└─ Elon: Deploy to staging + user testing

Week 3:
├─ Kevin: Bug fixes + launch to staging
├─ Agent: Full feature set + email notifications
└─ Elon: Beta user wave 1 recruitment

Beta Testing (Weeks 4-6):
└─ Real users, real feedback, rapid fixes
```

---

## Key Files to Read

| File | For Whom | Why |
|------|----------|-----|
| `ARCHITECTURE.md` | Everyone | Tech design & API spec |
| `FRONTEND.md` | Kevin | Screens to build |
| `DATABASE.md` | Agent | Schema to implement |
| `PROJECT_TIMELINE.md` | Everyone | Weekly breakdown |
| `SETUP.md` | Agent | How to set up locally |

---

## Decisions Made (No Changes Unless Critical)

✅ **Tech Stack:**
- Frontend: Lovable/V0
- Backend: Node.js + Express
- Database: Supabase (PostgreSQL)
- Hosting: Vercel + Railway
- Auth: Email/password via Supabase

✅ **Scope (MVP Only):**
- No payments (Phase 2)
- No mobile app (web only)
- No ratings/reviews (Phase 2)
- Contact info hidden until deal accepted

✅ **Timeline:**
- 6-8 weeks total
- 2 weeks design, 2 weeks build, 2 weeks beta, 1-2 weeks launch

---

## Weekly Sync (Every Monday 10am PST)

- Kevin: Frontend progress + blockers
- Agent: Backend progress + blockers
- Elon: Beta user progress + market insights
- Group: Decisions on any issues

**Duration:** 30 min
**Format:** Video call (Slack/Zoom)
**Notes:** Shared doc updated after each call

---

## Emergency Contacts

- **Product Decisions:** Kevin
- **Tech Decisions:** Coding Agent
- **Market/Operations:** Elon
- **Blocker Escalation:** Anyone → Elon (immediate)

---

## Getting Unstuck

1. **Unclear requirements?** → Read the spec docs
2. **Technical blocker?** → Ask in GitHub issues
3. **Need a decision?** → Post in Slack, don't wait for sync
4. **Need to pivot scope?** → Talk to Kevin first, document decision

---

## Next Steps (Today)

**Kevin:**
- [ ] Create GitHub account (kevc0310-bit)
- [ ] Read FRONTEND.md
- [ ] Start building home page in Lovable

**Elon:**
- [ ] Create GitHub repo
- [ ] Invite Kevin and Agent to repo
- [ ] Set up Supabase project
- [ ] Send this doc to Kevin + Agent

**Agent:**
- [ ] Read ARCHITECTURE.md
- [ ] Read DATABASE.md
- [ ] Clone repo locally
- [ ] Set up Node.js environment

---

**Let's build something great. 🚀**

Questions? Ask in Slack or open a GitHub issue.
