# Frontend Specification (Lovable/V0)

## Pages to Build

### 1. Public Pages (No Auth Required)

#### Home Page
- Hero section ("Buy & Sell Pallets Fast")
- CTA buttons (Sign Up as Supplier / Sign Up as Buyer)
- How it works (3 steps: List, Request, Deal)
- Recent activity (last 5 deals)
- Search box (quick access)
- Nav bar with Login / Sign Up

#### Browse/Search Page
- Search filters (left sidebar):
  - Postcode input + radius slider (5-50 miles)
  - Pallet type (dropdown)
  - Condition (checkboxes: new, good, fair)
  - Price range (slider)
  - Delivery/Collection availability
- Results grid showing:
  - Pallet image
  - Type & quantity
  - Price per pallet
  - Distance
  - Supplier company (name only, no contact)
  - "View Details" button
- Pagination or infinite scroll

#### Listing Detail Page
- Full listing info:
  - Pallet images (carousel)
  - Type, quantity, condition
  - Price, postcode, distance
  - Collection/Delivery options
  - Supplier company name + brief description
  - Created date, expires date
- CTA: "Request to Buy" (if logged in) or "Sign Up to Request"
- Comments/notes section (optional for v1)

#### Sign Up Page
- Email input
- Password input (with strength indicator)
- User type selection (Supplier / Buyer radio buttons)
- For Suppliers only: Company name, postcode
- Terms checkbox
- Sign Up button
- Redirect to email verification page after signup

#### Email Verification Page
- Instructions ("Check your email for verification link")
- Resend verification button
- After verified, redirect to dashboard

#### Login Page
- Email input
- Password input
- "Forgot password?" link
- Sign Up link
- Login button
- Redirect to appropriate dashboard on success

### 2. Authenticated Pages

#### Buyer Dashboard
Left sidebar navigation:
- My Requests
- My Deals
- My Saved (optional for v1)

**My Requests Tab:**
- Table/list of all requests:
  - Pallet type
  - Supplier name
  - Quantity requested
  - Status (Sent, Accepted, Rejected, Cancelled)
  - Date created
  - Action buttons (View, Cancel if still Sent)
- Click to expand details

**My Deals Tab:**
- Table/list of accepted requests that became deals:
  - Deal reference (PMX-2026-XXXXX)
  - Supplier name + contact details (visible here)
  - Pallet details
  - Status (Pending, Completed, Cancelled)
  - Action button: "Confirm Completed"

#### Supplier Dashboard
Left sidebar navigation:
- My Listings
- Requests Received
- My Deals

**My Listings Tab:**
- Table of supplier's listings:
  - Pallet type, quantity
  - Price, postcode
  - Status (Active, Sold, Expired, Removed)
  - Expiry date
  - Action buttons (Edit, Delete, Mark Sold)
- "Create New Listing" button (prominent)

**Create/Edit Listing Modal/Page:**
1. Pallet Catalogue dropdown (auto-fills description + default image)
2. Quantity input
3. Price per pallet
4. Condition dropdown
5. Postcode (auto-fill from company profile, editable)
6. Collection available? (checkbox)
7. Delivery available? (checkbox)
   - If yes: Max radius (miles) slider
8. Add images (upload up to 5)
9. Save button

**Requests Received Tab:**
- Table of all incoming requests:
  - Buyer name (hidden/masked)
  - Pallet type
  - Quantity requested
  - Date received
  - Status (Sent, Accepted, Rejected)
  - Action buttons (Accept, Reject, View)
- Expand details to see buyer notes

**My Deals Tab:**
- Similar to buyer's deals
- Buyer contact info only visible for accepted deals
- Confirm completed button

#### Profile Page (Both Roles)
- Personal info (name, email)
- Change password
- For Suppliers: Edit company profile (name, description, postcode)
- Account settings
- Logout button

### 3. Admin Pages (Optional for v1, but structure the backend for it)

#### Admin Dashboard
- Stats overview:
  - Total users (suppliers + buyers)
  - Live listings count
  - Requests this week
  - Deals completed this week
  - Acceptance rate %

**User Management:**
- List of users
- Search/filter
- Suspend user button
- View user details

**Listing Moderation:**
- Pending listings (if moderation enabled)
- Approve/Reject buttons
- Mark as expired or removed

## UI/UX Guidelines

### Design Principles
- Clean, minimal (B2B feel, not consumer app)
- Fast & efficient (suppliers list in <2 min)
- Mobile responsive (but not mobile-first)
- Trustworthy (clear contact info, verified deals)

### Color Palette (Suggest)
- Primary: Professional blue or green
- Accent: Orange/amber for CTAs
- Neutral: Gray for secondary text
- Success: Green for completed deals
- Warning: Orange for expiring listings

### Key Interactions
- Postcode search should show distance in real-time
- Status badges should be clear (green=active, red=rejected, orange=pending)
- Contact info only revealed after deal accepted (use a "Show Contact" button that appears conditionally)
- Form validation on all inputs
- Loading states for API calls
- Error messages clear and actionable

### Navigation
- Top nav bar (logo, Search, User menu)
- Breadcrumbs on detail pages
- Sidebar nav for authenticated pages
- Mobile: hamburger menu instead of sidebar

## Responsive Breakpoints
- Desktop: 1024px+
- Tablet: 768px - 1023px
- Mobile: <768px

## Integration Points with Backend

**Frontend will call these APIs:**
- `POST /auth/signup` (on sign up form)
- `POST /auth/login` (on login form)
- `GET /listings` (on browse page, with filters)
- `GET /listings/:id` (on listing detail)
- `POST /purchase-requests` (on request to buy)
- `GET /purchase-requests/me` (on buyer dashboard)
- `PUT /purchase-requests/:id/accept` (supplier action)
- `POST /listings` (supplier create listing)
- `GET /users/me` (load user profile)
- `GET /deals/me` (on deals page)
- etc.

**Data Structures Frontend Expects:**
- Listings with: id, title, description, images[], price, quantity, postcode, supplier_name, supplier_company, distance, status
- Requests with: id, listing_details, buyer_name, status, created_at
- Deals with: id, deal_reference, buyer_contact, supplier_contact, status

## Nice-to-Have (Post-MVP)
- Search saved searches
- Favorite suppliers
- Message chat between buyer and supplier
- Ratings/reviews
- Bulk operations (list multiple pallets at once)
- CSV export of deals for accounting
