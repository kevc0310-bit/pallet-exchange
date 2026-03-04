# Local Development Setup

## Prerequisites

- Node.js 18+ and npm
- GitHub account (kevc0310-bit)
- Supabase account (free tier)
- Lovable/V0 account for frontend

## Backend Setup (Node.js + Express)

### 1. Create Supabase Project

1. Go to [supabase.com](https://supabase.com) and sign up/login
2. Create a new project
3. Name it `pallet-marketplace`
4. Choose region closest to UK
5. Wait for database to provision

### 2. Clone and Setup Backend

```bash
# Clone the repo
git clone https://github.com/kevc0310-bit/pallet-marketplace.git
cd pallet-marketplace/backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env
```

### 3. Configure Environment Variables

Edit `.env` with your Supabase credentials:

```
SUPABASE_URL=<your-supabase-url>
SUPABASE_ANON_KEY=<your-anon-key>
SUPABASE_SERVICE_ROLE_KEY=<your-service-key>
POSTCODES_API_KEY=<your-postcodes.io-key>
JWT_SECRET=<random-string>
NODE_ENV=development
PORT=3001
```

**How to get Supabase keys:**
1. In Supabase dashboard → Settings → API
2. Copy SUPABASE_URL and anon/service keys

**Get Postcodes.io key:**
1. Go to [postcodes.io](https://postcodes.io) (free for development)
2. No auth needed for basic usage

### 4. Initialize Database

```bash
npm run db:migrate
npm run db:seed  # Optional: load sample catalogue data
```

### 5. Start Backend

```bash
npm run dev
```

Server runs on `http://localhost:3001`

---

## Frontend Setup (Lovable/V0)

### 1. Open Lovable/V0

1. Go to [lovable.dev](https://lovable.dev) (or your V0 link)
2. Create new project: "Pallet Marketplace"

### 2. Reference the Spec

- Open `docs/FRONTEND.md` in this repo
- Use it as your guide for building screens
- Build in this order:
  1. Home page
  2. Login/Signup pages
  3. Browse/Search page
  4. Listing detail page
  5. Buyer dashboard
  6. Supplier dashboard
  7. Admin (optional for v1)

### 3. API Configuration

In Lovable, when building the frontend:
- API base URL (development): `http://localhost:3001`
- API base URL (production): Will be set when backend is deployed

### 4. Local Testing

If testing locally:
1. Start backend: `npm run dev` (backend folder)
2. Run Lovable locally or use its dev server
3. Test API calls reach the backend

---

## Git Workflow

### Initial Setup

```bash
# Clone repo
git clone https://github.com/kevc0310-bit/pallet-marketplace.git
cd pallet-marketplace

# Create feature branch
git checkout -b feature/auth-setup

# Make changes, commit
git add .
git commit -m "Add auth endpoints"

# Push to GitHub
git push origin feature/auth-setup
```

### Pull Requests
1. Push your branch
2. Open PR on GitHub
3. Describe changes
4. Review before merging to main

---

## Deployment Preparation

### Frontend (Vercel)
- Will be connected to GitHub
- Auto-deploys on main branch push
- Set environment variables in Vercel dashboard

### Backend (Railway or Render)
- Connect GitHub repo
- Set environment variables (Supabase keys, etc.)
- Auto-deploys on main branch push

---

## Testing Locally

### Backend API Testing

Use Postman or curl:

```bash
# Sign up
curl -X POST http://localhost:3001/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com", "password":"Test123!", "user_type":"buyer"}'

# Login
curl -X POST http://localhost:3001/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com", "password":"Test123!"}'

# Get listings (public)
curl http://localhost:3001/listings
```

### Frontend Testing
- Test in Lovable's preview mode
- Verify API calls succeed
- Check error handling
- Test responsive design

---

## Common Issues

### "Supabase connection failed"
- Check SUPABASE_URL and keys are correct
- Verify network connection
- Check Supabase dashboard is up

### "Port 3001 already in use"
```bash
# Kill process on port 3001
lsof -ti:3001 | xargs kill -9
```

### "npm install fails"
```bash
# Clear cache and retry
npm cache clean --force
npm install
```

---

## Next Steps

1. **Week 1:** Set up GitHub repo, Supabase, backend skeleton
2. **Week 1-2:** Kevin builds frontend screens in Lovable
3. **Week 2:** Coding agent builds backend API
4. **Week 2-4:** Integration & testing
5. **Week 4:** Deploy to staging
6. **Week 4-6:** Beta testing with real users
7. **Week 6-8:** Polish & launch

---

## Useful Resources

- Supabase Docs: https://supabase.com/docs
- Express.js: https://expressjs.com
- Postcodes.io: https://postcodes.io
- Lovable Docs: https://lovable.dev/docs
- Vercel Deployment: https://vercel.com/docs
- Railway Deployment: https://railway.app/docs
