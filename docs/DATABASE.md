# Database Schema (PostgreSQL via Supabase)

## Tables

### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  user_type VARCHAR(20) NOT NULL CHECK (user_type IN ('supplier', 'buyer')),
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_user_type ON users(user_type);
```

### Company Profiles Table
```sql
CREATE TABLE company_profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  company_name VARCHAR(255) NOT NULL,
  postcode VARCHAR(8) NOT NULL,
  latitude DECIMAL(9, 6),
  longitude DECIMAL(9, 6),
  phone VARCHAR(20),
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_company_profiles_user_id ON company_profiles(user_id);
CREATE INDEX idx_company_profiles_postcode ON company_profiles(postcode);
```

### Pallet Catalogue Items Table
```sql
CREATE TABLE pallet_catalogue_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  default_image_url VARCHAR(500),
  pallet_type VARCHAR(50) NOT NULL CHECK (pallet_type IN ('euro', 'uk_standard', 'cp', 'us_standard', 'other')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_catalogue_pallet_type ON pallet_catalogue_items(pallet_type);
```

### Listings Table
```sql
CREATE TABLE listings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  supplier_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  catalogue_item_id UUID NOT NULL REFERENCES pallet_catalogue_items(id),
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  price_per_pallet DECIMAL(10, 2) NOT NULL CHECK (price_per_pallet >= 0),
  condition VARCHAR(20) NOT NULL CHECK (condition IN ('new', 'good', 'fair')),
  postcode VARCHAR(8) NOT NULL,
  latitude DECIMAL(9, 6) NOT NULL,
  longitude DECIMAL(9, 6) NOT NULL,
  collection_available BOOLEAN DEFAULT FALSE,
  delivery_available BOOLEAN DEFAULT FALSE,
  delivery_radius_miles INTEGER DEFAULT 0,
  status VARCHAR(20) DEFAULT 'active' CHECK (status IN ('active', 'sold', 'expired', 'removed')),
  expires_at TIMESTAMP,
  images JSONB,  -- Array of image URLs, max 5
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_listings_supplier_id ON listings(supplier_id);
CREATE INDEX idx_listings_status ON listings(status);
CREATE INDEX idx_listings_expires_at ON listings(expires_at);
CREATE INDEX idx_listings_coordinates ON listings(latitude, longitude);
```

### Purchase Requests Table
```sql
CREATE TABLE purchase_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  listing_id UUID NOT NULL REFERENCES listings(id) ON DELETE CASCADE,
  buyer_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  quantity_requested INTEGER NOT NULL CHECK (quantity_requested > 0),
  status VARCHAR(20) DEFAULT 'sent' CHECK (status IN ('sent', 'accepted', 'rejected', 'cancelled')),
  supplier_notes TEXT,
  buyer_notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_purchase_requests_listing_id ON purchase_requests(listing_id);
CREATE INDEX idx_purchase_requests_buyer_id ON purchase_requests(buyer_id);
CREATE INDEX idx_purchase_requests_status ON purchase_requests(status);
```

### Deals Table
```sql
CREATE TABLE deals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  deal_reference VARCHAR(30) UNIQUE NOT NULL,  -- PMX-2026-000123 format
  purchase_request_id UUID NOT NULL UNIQUE REFERENCES purchase_requests(id) ON DELETE CASCADE,
  supplier_id UUID NOT NULL REFERENCES users(id),
  buyer_id UUID NOT NULL REFERENCES users(id),
  status VARCHAR(20) DEFAULT 'pending' CHECK (status IN ('pending', 'completed', 'cancelled')),
  supplier_confirmed_at TIMESTAMP,
  buyer_confirmed_at TIMESTAMP,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_deals_deal_reference ON deals(deal_reference);
CREATE INDEX idx_deals_supplier_id ON deals(supplier_id);
CREATE INDEX idx_deals_buyer_id ON deals(buyer_id);
CREATE INDEX idx_deals_status ON deals(status);
```

## Views (Optional but Useful)

### User-Friendly Deal Status View
```sql
CREATE VIEW deals_with_details AS
SELECT
  d.id,
  d.deal_reference,
  d.status,
  d.created_at,
  u_supplier.email as supplier_email,
  u_supplier.first_name as supplier_first_name,
  cp.company_name,
  u_buyer.email as buyer_email,
  u_buyer.first_name as buyer_first_name,
  l.quantity,
  l.price_per_pallet,
  pci.name as pallet_type
FROM deals d
JOIN users u_supplier ON d.supplier_id = u_supplier.id
JOIN users u_buyer ON d.buyer_id = u_buyer.id
JOIN company_profiles cp ON u_supplier.id = cp.user_id
JOIN purchase_requests pr ON d.purchase_request_id = pr.id
JOIN listings l ON pr.listing_id = l.id
JOIN pallet_catalogue_items pci ON l.catalogue_item_id = pci.id;
```

## Seed Data (Initial Catalogue)

The pallet_catalogue_items table should be pre-populated with standard pallet types:

```sql
INSERT INTO pallet_catalogue_items (name, description, pallet_type, default_image_url) VALUES
('Euro EPAL', '1200 x 800mm, 15kg, European standard', 'euro', 'https://...'),
('UK Standard', '1200 x 1000mm, 20kg, UK standard', 'uk_standard', 'https://...'),
('CP Pallet', '1200 x 1000mm, 22kg, closed platform', 'cp', 'https://...'),
('US Standard', '1219 x 1016mm, 45lb, US standard', 'us_standard', 'https://...'),
('Half Euro', '600 x 800mm, 8kg, Euro half pallet', 'euro', 'https://...');
```

## Triggers & Constraints

### Auto-Update Updated_At
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_listings_updated_at BEFORE UPDATE ON listings
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Repeat for all tables with updated_at
```

### Auto-Expire Listings (Scheduled Job)
Run daily via cron or backend task:
```sql
UPDATE listings
SET status = 'expired'
WHERE status = 'active'
AND expires_at < CURRENT_TIMESTAMP;
```

### Generate Deal Reference
When a purchase request is accepted and a deal is created, generate reference:
```
Format: PMX-YYYY-XXXXXX
Example: PMX-2026-000123
```

## Query Patterns (For Backend)

### Search Listings by Location & Distance
```sql
SELECT *,
  SQRT(POWER(69.1 * (latitude - ?), 2) + POWER(69.1 * (? - longitude) * COS(RADIANS(latitude)), 2)) as distance
FROM listings
WHERE status = 'active'
AND expires_at > CURRENT_TIMESTAMP
AND SQRT(POWER(69.1 * (latitude - ?), 2) + POWER(69.1 * (? - longitude) * COS(RADIANS(latitude)), 2)) <= ?
ORDER BY distance;
```
(Note: Use PostGIS extension if available for better performance)

### Get Supplier's Requests
```sql
SELECT pr.*, u.first_name, u.email, l.quantity as listing_quantity, pci.name as pallet_type
FROM purchase_requests pr
JOIN listings l ON pr.listing_id = l.id
JOIN users u ON pr.buyer_id = u.id
JOIN pallet_catalogue_items pci ON l.catalogue_item_id = pci.id
WHERE l.supplier_id = ?
ORDER BY pr.created_at DESC;
```

### Get Buyer's Deals (With Contact Info Only Post-Acceptance)
```sql
SELECT d.*, cp.company_name, u.email as supplier_email, u.phone
FROM deals d
JOIN users u ON d.supplier_id = u.id
JOIN company_profiles cp ON u.id = cp.user_id
WHERE d.buyer_id = ?
AND d.status IN ('pending', 'completed');
```

## Performance Optimization

1. **Indexes on frequent queries:**
   - listings(status, expires_at)
   - purchase_requests(listing_id, buyer_id)
   - deals(supplier_id, buyer_id)

2. **Consider PostGIS extension** for geographic queries if scalability becomes an issue

3. **Periodic cleanup:**
   - Archive old completed deals (>6 months)
   - Delete expired listings

4. **Caching:**
   - Cache catalogue items (rarely changes)
   - Cache user's own listings (invalidate on update)
