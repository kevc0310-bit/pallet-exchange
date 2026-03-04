# Architecture & Technical Design

## Tech Stack

| Component | Technology | Notes |
|-----------|-----------|-------|
| Frontend | Lovable/V0 | No-code/low-code, Kevin builds |
| Backend API | Node.js + Express | REST API, Coding Agent builds |
| Database | Supabase (PostgreSQL) | Managed postgres + auth |
| Auth | Supabase Auth | Email/password, email verification |
| Hosting | Vercel (frontend) + Railway (backend) | Both have free tiers |
| Postcode Service | Postcodes.io API | UK postcode lookup (free tier) |

## Data Model (6 Core Entities)

### 1. User
- `id` (UUID, primary key)
- `email` (unique, lowercase)
- `password_hash` (bcrypt)
- `first_name`, `last_name`
- `user_type` (enum: 'supplier' | 'buyer')
- `email_verified` (boolean)
- `created_at`, `updated_at`

### 2. CompanyProfile
- `id` (UUID, primary key)
- `user_id` (FK to User)
- `company_name`
- `postcode`
- `latitude`, `longitude` (from postcode lookup)
- `phone` (optional)
- `description` (optional)
- `created_at`, `updated_at`

### 3. PalletCatalogueItem
- `id` (UUID, primary key)
- `name` (e.g., "Euro EPAL", "UK Standard")
- `description`
- `default_image_url`
- `pallet_type` (enum: 'euro', 'uk_standard', 'cp', etc.)
- `created_at`, `updated_at`

### 4. Listing
- `id` (UUID, primary key)
- `supplier_id` (FK to User)
- `catalogue_item_id` (FK to PalletCatalogueItem)
- `quantity` (integer)
- `price_per_pallet` (decimal)
- `condition` (enum: 'new' | 'good' | 'fair')
- `postcode`, `latitude`, `longitude`
- `collection_available` (boolean)
- `delivery_available` (boolean)
- `delivery_radius_miles` (integer, if delivery available)
- `status` (enum: 'active' | 'sold' | 'expired' | 'removed')
- `expires_at` (14 days from creation by default)
- `images` (JSON array of URLs, up to 5)
- `created_at`, `updated_at`

### 5. PurchaseRequest
- `id` (UUID, primary key)
- `listing_id` (FK to Listing)
- `buyer_id` (FK to User)
- `quantity_requested` (integer)
- `status` (enum: 'sent' | 'accepted' | 'rejected' | 'cancelled')
- `supplier_notes` (optional, only visible to supplier)
- `buyer_notes` (optional, only visible to buyer)
- `created_at`, `updated_at`

### 6. Deal
- `id` (UUID, primary key)
- `deal_reference` (unique, e.g., "PMX-2026-000123")
- `purchase_request_id` (FK to PurchaseRequest)
- `supplier_id`, `buyer_id` (FKs to User)
- `status` (enum: 'pending' | 'completed' | 'cancelled')
- `supplier_confirmed_at` (timestamp)
- `buyer_confirmed_at` (timestamp)
- `notes` (text)
- `created_at`, `updated_at`

## API Endpoints

### Auth
- `POST /auth/signup` — Register (email, password, user_type)
- `POST /auth/login` — Login (returns JWT)
- `POST /auth/logout` — Logout
- `POST /auth/verify-email` — Confirm email with token
- `POST /auth/reset-password` — Password reset request

### Users
- `GET /users/me` — Current user profile
- `PUT /users/me` — Update profile
- `GET /users/:id` — Public user info (limited fields)

### Company Profiles
- `POST /company-profile` — Create (suppliers)
- `GET /company-profile/me` — Get current supplier's profile
- `PUT /company-profile/me` — Update

### Listings
- `POST /listings` — Create new listing (supplier)
- `GET /listings` — Search/filter (public, with distance calc)
- `GET /listings/:id` — Get listing detail
- `PUT /listings/:id` — Update listing (supplier only)
- `DELETE /listings/:id` — Soft delete (supplier only)
- `GET /listings/supplier/:supplier_id` — Supplier's listings

### Purchase Requests
- `POST /purchase-requests` — Create request (buyer)
- `GET /purchase-requests/me` — My requests (buyer)
- `GET /purchase-requests/listing/:listing_id` — Requests for a listing (supplier)
- `PUT /purchase-requests/:id/accept` — Accept (supplier)
- `PUT /purchase-requests/:id/reject` — Reject (supplier)
- `PUT /purchase-requests/:id/cancel` — Cancel (buyer)

### Deals
- `GET /deals/me` — My deals (both parties)
- `PUT /deals/:id/confirm` — Confirm completed (both parties)
- `GET /deals/:id` — Deal detail with full contact info

### Admin
- `GET /admin/users` — List users
- `PUT /admin/users/:id/suspend` — Suspend user
- `DELETE /admin/listings/:id` — Remove listing
- `GET /admin/stats` — KPIs (live listings, acceptance rate, deals/week)

## Authentication Flow

1. User signs up with email + password
2. System sends verification email
3. User clicks link to verify
4. On verified, can login
5. Login returns JWT token (stored in localStorage on frontend)
6. All subsequent requests include JWT in `Authorization: Bearer` header
7. Backend validates JWT on every protected endpoint

## Search & Distance Calculation

When buyer searches:
1. Input postcode + radius (miles)
2. Convert buyer postcode to lat/long via Postcodes.io
3. Find all active listings
4. Calculate distance from buyer to each listing using Haversine formula
5. Filter by distance, pallet type, condition, price range
6. Return ordered by distance

## Contact Gating Flow

1. Buyer sees listing (supplier name + company hidden)
2. Buyer submits request ("I want X pallets")
3. Supplier receives notification
4. If supplier accepts:
   - Deal reference created (PMX-2026-XXXXX)
   - Both parties can now see contact details
   - Deal moves to "Pending completion" status
5. Either party confirms completion
6. Deal marked complete

## Email Notifications

- New user signup → Welcome email
- Email verification → Verification link
- New listing created → Admin review (if moderation enabled)
- Request received → Supplier notification
- Request accepted → Buyer notification
- Request rejected → Buyer notification
- Deal completed → Both parties receipt

## Deployment Architecture

```
Frontend (Vercel)
  ↓ API calls
Backend API (Railway/Render)
  ↓ Database queries
Supabase (PostgreSQL + Auth)
```

## Security Considerations

- Passwords hashed with bcrypt
- JWT expiry (1 hour) + refresh tokens
- CORS enabled for frontend domain only
- Rate limiting on auth endpoints
- Email verification before full account access
- Contact details only visible after accepted request
- Admin moderation toggle for listings
