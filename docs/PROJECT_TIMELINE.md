# Pallet Marketplace MVP - Project Timeline

## Overview
- **Total Duration:** 6-8 weeks
- **Goal:** Launch MVP with real users, zero payments processing
- **Team:** Kevin (product + frontend), Coding Agent (backend), Elon (coordination + market)

## Week 1: Design & Foundation

### Week 1 Goals
- ✅ GitHub repo initialized
- ✅ Supabase project created & configured
- ✅ Frontend wireframes/screens built in Lovable
- ✅ Backend architecture finalized
- ✅ Database schema created in Supabase

### Week 1 Tasks

**Kevin (Frontend)**
- [ ] Create GitHub account and join repo
- [ ] Build Home page in Lovable
- [ ] Build Login/Signup pages
- [ ] Build Browse/Search page (with postcode filter UI)
- [ ] Build Listing detail page
- [ ] Review FRONTEND.md for complete spec
- [ ] Share Lovable project link with Elon

**Elon (Coordination)**
- [ ] Create GitHub repo (pallet-marketplace)
- [ ] Set up GitHub as central source of truth
- [ ] Create initial architecture docs ✅ (already done)
- [ ] Prepare Supabase setup guide
- [ ] Research UK postcode API options
- [ ] Reach out to pallet dealers for beta user list

**Coding Agent (Backend)**
- [ ] Review ARCHITECTURE.md and DATABASE.md
- [ ] Set up Express.js project structure
- [ ] Initialize Supabase connection
- [ ] Create database migration scripts
- [ ] Implement user authentication (signup/login/verify email)
- [ ] Commit initial code to GitHub

---

## Week 2: Core API & Frontend

### Week 2 Goals
- ✅ Authentication fully working (signup, login, email verify)
- ✅ API endpoints for listings (create, read, search)
- ✅ Postcode-to-lat/long conversion working
- ✅ Buyer dashboard started
- ✅ Supplier dashboard started

### Week 2 Tasks

**Kevin (Frontend)**
- [ ] Build Buyer Dashboard (My Requests, My Deals tabs)
- [ ] Build Supplier Dashboard (My Listings tab)
- [ ] Build Listing Creation form (in modal or separate page)
- [ ] Wire up API calls for:
  - POST /auth/signup
  - POST /auth/login
  - GET /listings (search)
  - GET /listings/:id
  - POST /listings (create)
- [ ] Test auth flow end-to-end
- [ ] Test listing creation flow

**Elon (Coordination)**
- [ ] Review Kevin's frontend screens
- [ ] Review Coding Agent's auth implementation
- [ ] Start building list of 50-100 UK pallet dealers for beta
- [ ] Set up email service (SendGrid or similar)
- [ ] Create product positioning docs for go-to-market

**Coding Agent (Backend)**
- [ ] Finish auth endpoints (signup, login, verify email, reset password)
- [ ] Implement company profiles endpoint
- [ ] Implement listings CRUD endpoints
- [ ] Add Postcodes.io integration for location lookup
- [ ] Implement listing search with distance calculation
- [ ] Add email notification system (scaffold)
- [ ] Write basic API tests

---

## Week 3: Integration & Feature Complete

### Week 3 Goals
- ✅ Frontend connects to backend API
- ✅ Purchase request flow working (create, accept, reject)
- ✅ Deals creation and tracking working
- ✅ Contact gating working (contacts only visible post-acceptance)
- ✅ Email notifications sending
- ✅ Both frontend and backend deployed to staging

### Week 3 Tasks

**Kevin (Frontend)**
- [ ] Build Request/Offer flow (buyer can request, supplier can accept/reject)
- [ ] Build My Deals page
- [ ] Add contact info reveal (hidden until deal accepted)
- [ ] Handle error states and loading states
- [ ] Test all user flows:
  - Buyer searches → finds listing → requests → gets rejected/accepted
  - Supplier sees request → accepts → both see contact info
- [ ] Deploy to Vercel (staging subdomain, e.g., staging.palletmarketplace.com)

**Elon (Coordination)**
- [ ] Coordinate weekly syncs between Kevin and Coding Agent
- [ ] Test both platforms end-to-end
- [ ] Document any issues or spec changes
- [ ] Continue building beta user list
- [ ] Create simple onboarding flow documentation

**Coding Agent (Backend)**
- [ ] Implement purchase request endpoints
- [ ] Implement deal creation and status flow
- [ ] Implement contact info gating (API returns limited fields until deal accepted)
- [ ] Implement email notifications (signup, request, acceptance, rejection)
- [ ] Add basic admin endpoints (list moderation, user suspension)
- [ ] Deploy to Railway/Render (staging environment)
- [ ] Create postman collection for API testing

---

## Week 4: Beta Recruitment & Testing Setup

### Week 4 Goals
- ✅ MVP live on staging domain
- ✅ Beta user recruit process started
- ✅ Test data loaded
- ✅ All critical paths tested
- ✅ Bug list created

### Week 4 Tasks

**Kevin (Frontend)**
- [ ] Polish UI/UX (consistent spacing, colors, buttons)
- [ ] Add loading states and error messages
- [ ] Test on mobile (responsive design check)
- [ ] Create simple user guide/tutorial
- [ ] Fix any bugs found in QA

**Elon (Coordination)**
- [ ] Reach out to first 20 beta users (pallet dealers)
- [ ] Create beta testing guidelines
- [ ] Set up feedback form/survey
- [ ] Create admin account for testing moderation features
- [ ] Load test data (sample listings, users)
- [ ] Do a full product walkthrough, document issues

**Coding Agent (Backend)**
- [ ] Implement listing expiry logic (auto-expire after 14 days)
- [ ] Add deal reference generation (PMX-2026-XXXXX)
- [ ] Implement admin dashboard endpoints
- [ ] Create data export for accounting (CSV of deals)
- [ ] Fix any performance issues
- [ ] Load test the API

---

## Week 5-6: Beta Testing with Real Users

### Week 5-6 Goals
- ✅ 20+ beta testers actively using platform
- ✅ Real deals happening (even if small)
- ✅ Feedback collected from users
- ✅ Critical bugs fixed
- ✅ Feature refinements based on user feedback

### Week 5-6 Tasks

**Kevin (Product + Frontend)**
- [ ] Launch to 20 beta users (wave 1)
- [ ] Be available for support questions
- [ ] Gather feedback on UX
- [ ] Fix frontend bugs as they arise
- [ ] Track which features get used most
- [ ] Iterate on screens based on feedback

**Elon (Coordination)**
- [ ] Monitor beta user activity daily
- [ ] Collect feedback from users
- [ ] Prioritize bug fixes
- [ ] Identify features that need redesign
- [ ] Track key metrics:
  - Daily active users
  - Listings created per day
  - Request-to-deal conversion rate
  - Email verification rate
- [ ] Expand to 50 beta users (wave 2) by end of week 6

**Coding Agent (Backend)**
- [ ] Monitor API performance
- [ ] Fix bugs reported by beta testers
- [ ] Add any missing features identified during testing
- [ ] Optimize slow endpoints
- [ ] Ensure email delivery is reliable

---

## Week 7: Polish & Prepare for Public Launch

### Week 7 Goals
- ✅ All critical bugs fixed
- ✅ Platform stable and performant
- ✅ Marketing/launch assets ready
- ✅ Terms of Service and Privacy Policy in place
- ✅ Launch plan documented

### Week 7 Tasks

**Kevin (Product)**
- [ ] Final UX polish pass
- [ ] Write help/FAQ documentation
- [ ] Create tutorial/onboarding video (optional)
- [ ] Review all user-facing copy for tone
- [ ] Test on latest browser versions

**Elon (Marketing & Operations)**
- [ ] Draft Terms of Service and Privacy Policy
- [ ] Create launch announcement (email, social, etc.)
- [ ] Identify influencers/groups in pallet industry
- [ ] Create case study from successful beta user
- [ ] Set up analytics dashboard (signup rate, deal completion, etc.)
- [ ] Prepare 30-day roadmap for post-launch features

**Coding Agent (Backend)**
- [ ] Add rate limiting to prevent abuse
- [ ] Implement analytics tracking
- [ ] Create backup/recovery procedures
- [ ] Document deployment process
- [ ] Set up monitoring/alerting

---

## Week 8: Launch & Monitor

### Week 8 Goals
- ✅ Public launch to UK pallet industry
- ✅ Initial wave of real users
- ✅ Platform stable under real load
- ✅ Customer support processes in place

### Week 8 Tasks

**Kevin (Product)**
- [ ] Be available for user support
- [ ] Monitor for critical bugs
- [ ] Plan next feature wave (if any)

**Elon (Growth & Operations)**
- [ ] Execute launch announcement
- [ ] Monitor key metrics hourly
- [ ] Respond to user feedback
- [ ] Identify issues requiring urgent attention
- [ ] Begin outreach to more dealers

**Coding Agent (Backend)**
- [ ] Monitor API performance under real load
- [ ] Fix any emergent bugs
- [ ] Optimize database queries if needed

---

## Post-Launch (Weeks 9+)

Based on learnings from MVP, plan Phase 2 features:
- Payments and commission collection
- Advanced analytics for suppliers
- Bulk listing tools
- Rating/review system
- Messaging between parties
- Mobile app

---

## Success Metrics by Launch

- ✅ 100+ registered users
- ✅ 50+ active listings
- ✅ 20+ completed deals
- ✅ 0 critical bugs in production
- ✅ <2 sec average response time
- ✅ 95%+ email verification rate
- ✅ 50%+ request-to-deal conversion rate

---

## Key Dependencies

1. **GitHub account** (Kevin) ← ACTION ITEM: Create today
2. **Supabase project** (Elon to set up)
3. **Lovable/V0** (Kevin builds frontend)
4. **Coding Agent ready** (for backend)
5. **Beta user list** (Elon to build)

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Backend delays | Frontend can't test | Start backend early, have mock API |
| No beta users interested | Can't validate product | Start outreach in week 1 |
| Performance issues at scale | Users have bad experience | Load test in week 4 |
| Scope creep | Delays launch | Ruthlessly cut features not in MVP spec |
| Payment issues | Can't collect revenue | Skip payments for MVP (Phase 2) |

---

## Questions & Clarifications Needed

Before kickoff, confirm:
- [ ] Kevin has GitHub account & Lovable/V0 access?
- [ ] Coding agent identified & ready?
- [ ] Supabase project name & credentials ready?
- [ ] Email service set up (SendGrid, Mailgun, etc.)?
- [ ] Initial list of 50+ UK pallet dealers identified?
- [ ] Hosting budget approved (Vercel, Railway, etc.)?
