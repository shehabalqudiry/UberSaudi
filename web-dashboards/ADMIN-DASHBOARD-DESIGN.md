# Web Dashboards - Screen Designs & Specifications

## Admin Dashboard

### Design Principles
- Modern SaaS aesthetic
- Dark mode support (recommended for this product)
- Responsive grid layouts
- Real-time data updates
- Professional data visualization

### Layout Structure
```
Viewport:
├─ Top Bar (60px)
│  ├─ Logo/Title (left)
│  ├─ Search (center)
│  └─ Notifications + User menu (right)
│
├─ Sidebar (280px, collapsible)
│  ├─ Navigation menu
│  ├─ Quick access
│  └─ Settings
│
└─ Main Content Area
   ├─ Breadcrumbs (top)
   ├─ Page content
   └─ Scrollable
```

### Color Scheme (Dark Mode Recommended)
```
Background: #0F172A (very dark blue)
Surface: #1F2937 (dark gray)
Text Primary: #F8FAFC (light)
Text Secondary: #D1D5DB (gray)
Accent: #0EA5E9 (bright blue)
Borders: #374151 (subtle gray)
```

---

## 1. Admin Dashboard - Overview

### Top Metrics Section

#### KPI Cards (Grid: 4 columns, responsive)

**Card 1: Total Rides (24h)**
```
Background: Gradient (blue to cyan)
Icon: Car icon (top right, semi-transparent)
├─ Metric: "2,847" (32px, bold, white)
├─ Label: "إجمالي الرحلات" (16px, gray)
├─ Trend: "+12% vs yesterday" (14px, green)
└─ Sparkline chart (optional, 40px height)
```

**Card 2: Total Revenue (24h)**
```
Background: Gradient (green to teal)
├─ Metric: "75,420 ر.س" (32px, bold)
├─ Label: "إجمالي الإيرادات"
├─ Trend: "+8% vs yesterday"
└─ Sparkline chart
```

**Card 3: Active Drivers**
```
Background: Gradient (amber to orange)
├─ Metric: "523" (32px, bold)
├─ Label: "سائقين نشطين"
├─ Online: "367" | Offline: "156"
└─ Status pie chart (small, 60px)
```

**Card 4: Active Passengers**
```
Background: Gradient (purple to pink)
├─ Metric: "1,247" (32px, bold)
├─ Label: "مستخدمين نشطين الآن"
├─ New today: "+89"
└─ Trend upward
```

### Live Map Section

#### Full-width Map Container
```
Height: 400px (desktop), 300px (tablet)
├─ Live map showing:
│  ├─ Driver pins (colored by status)
│  │  ├─ Online: Green dot
│  │  ├─ Offline: Gray dot
│  │  ├─ On ride: Blue dot with car icon
│  │  └─ Hover: Show driver name + vehicle
│  │
│  ├─ Active rides (animated lines)
│  │  ├─ From pickup (green) to destination (red)
│  │  ├─ Line thickness: Active rides
│  │  └─ Color intensity: Surge pricing
│  │
│  ├─ Demand zones (optional)
│  │  ├─ Heatmap overlay
│  │  ├─ Red: High demand
│  │  ├─ Yellow: Medium
│  │  └─ Green: Low
│  │
│  └─ Controls:
│     ├─ Zoom +/- (top right)
│     ├─ Center map (crosshair)
│     ├─ Layer toggle (satellite view, etc.)
│     └─ Filter (show only online, etc.)

└─ Realtime updates: Driver locations update every 2-3s
```

### Recent Rides Table

#### Scrollable Table (10 rows visible)
```
Columns (responsive):
├─ Ride ID (code-like format)
├─ Driver Name (sortable)
├─ Passenger Name (sortable)
├─ Pickup → Destination (full address)
├─ Distance + Duration
├─ Amount (sortable)
├─ Status badge (Completed, Cancelled, etc.)
└─ Time (sortable by date)

Row styling:
├─ Hover: Background highlight
├─ Completed: Green checkmark
├─ Cancelled: Gray strikethrough
├─ In progress: Blue with spinner

Actions (on row hover):
├─ View details (arrow icon)
└─ More options (3-dot menu)

Pagination:
├─ Show 10/25/50 per page
├─ "Next" / "Previous" buttons
└─ Current page indicator
```

### Quick Stats Section

#### Stats Grid (3 columns)
```
Average Rating:
├─ Large number: "4.82" (24px)
├─ Stars: ★★★★★ (4.8 filled)
├─ Description: "Based on 847 rides"
└─ Trend: "↑ from 4.79 last week"

Cancellation Rate:
├─ Percentage: "3.2%"
├─ Benchmark: "Industry avg: 4.5%"
├─ Status: Good (green text)
└─ Details: "234 cancellations out of 7,312 rides"

Completion Rate:
├─ Percentage: "96.8%"
├─ Chart: Circular progress (96.8% filled, blue)
├─ Benchmark: "Your best: 97.2%"
└─ Details: "6,847 completed, 223 cancelled, 242 no-shows"
```

---

## 2. Driver Management

### Drivers Table/List View

#### Layout
```
Header:
├─ Title: "إدارة السائقين"
├─ Filter/Search bar:
│  ├─ Search by name/phone/ID
│  ├─ Filter dropdowns:
│  │  ├─ Status (Verified, Pending, Suspended, Banned)
│  │  ├─ Rating (4+, 3+, 2+, All)
│  │  ├─ City/Zone
│  │  └─ Online status
│  └─ Export button (CSV/Excel)
│
└─ View toggle: Table | Grid | Map
```

#### Table View (Default)
```
Columns:
├─ Checkbox (select multiple)
├─ Name + Photo (circular 40px avatar)
├─ Phone + Driver ID
├─ Vehicle (Type, Plate, Color)
├─ Trips Completed (sortable)
├─ Rating (stars + count)
├─ Status Badge (Verified/Pending/Suspended)
├─ Current Status (Online/Offline)
└─ Actions Menu (View, Edit, Suspend, Ban, Message)

Row actions on hover:
├─ View details → Driver profile modal
├─ Edit information
├─ Suspend driver (with reason)
├─ Ban driver (permanent)
└─ Send message
```

#### Driver Profile Modal (on View/Edit)
```
Modal size: 600px width
├─ Header:
│  ├─ Driver name (24px, bold)
│  ├─ Verification badge (if verified)
│  └─ Close button (X)
│
├─ Tabs:
│  ├─ Profile
│  ├─ Documents
│  ├─ Vehicle
│  ├─ Ratings & Reviews
│  ├─ Trip History
│  └─ Actions
│
├─ Profile Tab:
│  ├─ Large avatar (120px)
│  ├─ Personal info: Name, Phone, Email, ID number
│  ├─ Joined date
│  ├─ Status: Online/Offline
│  ├─ Total trips, average rating
│  ├─ Account balance
│  └─ Edit button
│
├─ Documents Tab:
│  ├─ National ID (photo, verified checkmark, expiry date)
│  ├─ Driver License (photo, verified, expiry)
│  ├─ Vehicle Registration (verified, expiry)
│  ├─ Insurance (verified, expiry)
│  ├─ Background Check (status, date, pass/fail)
│  ├─ Each document has:
│  │  ├─ Download button
│  │  ├─ View button (enlarged)
│  │  └─ Status badge
│  └─ Request new documents (for expired ones)
│
├─ Vehicle Tab:
│  ├─ Vehicle photos (4 photos: front, side, back, interior)
│  ├─ Type, brand, model, year
│  ├─ Color, license plate, VIN
│  ├─ Inspection report status
│  ├─ Insurance info
│  └─ Maintenance notes (if any)
│
├─ Ratings & Reviews Tab:
│  ├─ Overall rating: 4.8 ★
│  ├─ Total reviews: 247
│  ├─ Distribution bar chart:
│  │  ├─ 5 stars: ████████ 60%
│  │  ├─ 4 stars: ████ 25%
│  │  ├─ 3 stars: ██ 10%
│  │  ├─ 2 stars: █ 3%
│  │  └─ 1 star: 2%
│  └─ Recent reviews list (show 5 most recent)
│
├─ Trip History Tab:
│  ├─ List of last 20 trips
│  ├─ Each trip shows: Date, Time, Passenger, Route, Fare, Rating
│  └─ Pagination + Load more
│
└─ Actions Tab:
   ├─ Current status badge
   ├─ Action buttons:
   │  ├─ Suspend (yellow) - with reason input
   │  ├─ Reactivate (green) - if suspended
   │  ├─ Ban (red) - permanent removal
   │  ├─ Verify documents (if pending)
   │  ├─ Request additional documents
   │  └─ Send notification/message
   └─ Action history (log of all actions)
```

### Verification Queue (New Drivers)

#### Verification Status Cards (Grid)
```
Each card (3 columns layout):
├─ Driver photo (80px)
├─ Name + Phone
├─ Documents submitted (with checkmarks):
│  ├─ ✓ National ID (verified)
│  ├─ ✓ Driver License (verified)
│  ├─ ✓ Insurance (verified)
│  ├─ ⚠ Background check (in progress)
│  └─ ? Vehicle inspection (pending)
│
├─ Status bar (visual progress):
│  └─ 80% complete
│
└─ Action buttons:
   ├─ Review documents (blue)
   ├─ Approve (green)
   ├─ Request more docs (orange)
   └─ Reject (red)

Color coded:
├─ Verified: Green checkmark
├─ In progress: Yellow/orange
├─ Rejected: Red X
└─ Missing: Gray question mark
```

---

## 3. Passenger Management

### Passengers Table/List

#### Similar to Drivers but different fields:
```
Columns:
├─ Name + Avatar
├─ Phone + User ID
├─ Email
├─ Rides Completed
├─ Total Spent
├─ Rating (passenger ratings by drivers)
├─ Status (Active, Suspended, Deleted)
├─ Last Ride (date)
└─ Actions (View, Edit, Suspend, Refund, Contact)
```

#### Passenger Profile Modal
```
├─ Profile section: Name, photo, phone, email, ID, address
├─ Ride History: Scrollable list of all rides
├─ Payment Methods: Saved cards, wallet, other methods
├─ Promotions: Active codes, redemption history
├─ Account Actions:
│  ├─ Suspend account (temporary)
│  ├─ Delete account (with confirmation)
│  ├─ Refund (select ride, enter amount)
│  ├─ Issue credit (add to wallet)
│  └─ Send notification
└─ Complaints/Disputes: List of issues raised
```

---

## 4. Ride Monitoring

### Live Ride Dashboard

```
Layout:
├─ Left panel (30%): Ride list (scrollable)
├─ Right panel (70%): Live map (full height)
└─ Top bar: Filters + stats
```

#### Live Rides List (Left)
```
Each ride card:
├─ Ride ID (highlight with color)
├─ Driver + Passenger avatars
├─ Status badge: "In Progress" (blue)
├─ Route: From → To
├─ ETA to destination
├─ Fare so far
├─ Click to show on map and expand

Status colors:
├─ Blue: In progress
├─ Yellow: About to arrive
├─ Green: Completed
├─ Red: Issue/Complaint
└─ Gray: Cancelled

List options:
├─ Filter by status
├─ Sort by time remaining
├─ Show specific zone/area
└─ Hide completed rides
```

#### Live Map (Right, Full Height)
```
Same as overview map:
├─ Driver locations (animated, real-time)
├─ Ride routes (blue lines)
├─ Selected ride highlighted in yellow
├─ On click: Expand details panel

Overlays:
├─ Zone boundaries (optional)
├─ Traffic conditions (optional)
├─ Surge pricing zones (heat map)
└─ Control panel (top right)
```

---

## 5. Pricing Engine / Dynamic Pricing

### Pricing Configuration

```
Sections:
├─ Base Pricing Settings
├─ Surge Pricing Rules
├─ Peak Hours / Time-based Pricing
└─ Promotional Rates
```

#### Base Pricing
```
Card:
├─ Base Fare: 15 SR (editable)
├─ Per Km Rate: 2.5 SR (editable)
├─ Per Minute Rate: 0.5 SR (editable)
├─ Minimum Fare: 10 SR (editable)
├─ Each with description tooltip
└─ Save button (blue)

Table below showing examples:
├─ Example: 10 km, 20 min ride = 40 SR (calculation shown)
├─ Different ride distances/times = different fares
└─ Help text: "Base fare applies regardless of distance"
```

#### Surge Pricing Settings
```
Toggle: "Enable dynamic pricing" (on/off)

When enabled:
├─ Current demand level: 1.2x (display)
├─ Surge rules (editable table):
│  ├─ Rule 1: When demand 1.5x → Multiplier 1.5x (fare = base × 1.5)
│  ├─ Rule 2: When demand 2x → Multiplier 1.8x
│  ├─ Rule 3: When demand 3x+ → Multiplier 2.5x
│  └─ Add more rules button
│
├─ Surge pricing cap: "2.5x maximum" (editable)
├─ Excluded zones: Map + zone selector (don't apply surge in certain areas)
├─ Minimum rides for surge: "5 active rides" (to trigger surge)
└─ Save rules button

History of surge pricing events (last 30 days):
├─ Date/time
├─ Peak demand: X riders requesting
├─ Multiplier applied: Y
├─ Duration: Z minutes
└─ Revenue impact: +ABC SR
```

#### Peak Hours
```
Grid or selector:
├─ Days of week checkboxes: Sun / Mon / ... / Sat
├─ Time range picker: From HH:MM To HH:MM
├─ Multiplier for peak: 1.2x (editable)
├─ Add more peak windows

Current peak windows table:
├─ Time range | Days | Multiplier | Actions (Edit/Delete)
├─ e.g., "08:00-10:00 | Mon-Fri | 1.2x"
├─ e.g., "12:00-13:00 | Daily | 1.1x"
└─ e.g., "18:00-20:00 | All | 1.3x"

Special dates (holidays, events):
├─ Add date → Override pricing for that day
├─ e.g., "Saudi Day 2024-02-22 → 1.5x all day"
└─ Calendar picker for easy selection
```

---

## 6. Promotions & Coupons

### Promotions Dashboard

```
Tabs:
├─ Active Coupons
├─ Archived Coupons
└─ Referral Program
```

#### Active Coupons Table
```
Columns:
├─ Coupon Code (e.g., "SAVE20")
├─ Discount (e.g., "20% or 50 SR")
├─ Applicable To (e.g., "All rides" / "Specific types")
├─ Valid From - To (dates)
├─ Usage Limit (e.g., "100 total" / "Unlimited")
├─ Used (e.g., "67 / 100")
├─ Status (Active / Expiring soon / Expired)
└─ Actions (View stats, Edit, Deactivate)

"Create New Coupon" button:
│
└─ Modal:
   ├─ Coupon Code (auto-generated or custom)
   ├─ Discount Type: % or Fixed amount
   ├─ Discount Value (20% or 50 SR, etc.)
   ├─ Min ride amount to apply (optional)
   ├─ Max discount cap (optional, e.g., "Max 100 SR")
   ├─ Applicable to ride types: ☐ Economy ☐ Comfort ☐ XL ☐ Premium
   ├─ Valid from date + time
   ├─ Valid until date + time
   ├─ Usage limit (total or per user)
   ├─ Applicable regions (select from map)
   ├─ Target audience (all users / new only / specific segment)
   └─ Create button

Statistics for selected coupon:
├─ Total redeemed
├─ Total savings provided
├─ Revenue impact
├─ Most popular ride type
└─ User breakdown (new vs existing)
```

#### Referral Program
```
Program settings:
├─ Referral bonus: "20 SR per successful referral"
├─ Referrer incentive: "20 SR for each friend"
├─ Referee incentive: "20 SR on first ride"
├─ Min ride amount for referral: "20 SR"
├─ Referral expiry: "30 days"
├─ Budget cap: "Monthly budget 500,000 SR"

Statistics:
├─ Total referrals this month
├─ Total bonuses distributed
├─ Success rate (referrals that converted to rides)
└─ Top referrers (list of users who referred most)
```

---

## 7. Support Tickets / Customer Support

### Tickets Dashboard

```
Layout:
├─ Left panel: Ticket queue (25% width)
├─ Right panel: Ticket details (75% width)
```

#### Ticket Queue (Left)
```
Status tabs:
├─ "Open" (badge with count)
├─ "In Progress" (badge with count)
├─ "Resolved" (badge with count)
└─ "All" (badge with total)

Filters:
├─ Priority: Low / Medium / High / Urgent
├─ Type: Driver / Passenger / Technical / Billing
├─ Assigned to: Unassigned / Me / Team member
├─ Sort: Newest / Oldest / Most urgent / By wait time

Ticket list (scrollable):
├─ Each ticket shows:
│  ├─ Type icon (driver, passenger, etc.)
│  ├─ Subject (truncated)
│  ├─ Priority badge (color coded)
│  ├─ Status badge
│  ├─ Time open (e.g., "2h ago")
│  ├─ Number of messages
│  ├─ Assigned to (avatar or "Unassigned")
│  └─ Click to select/expand in right panel

Visual indicators:
├─ Red: Urgent / High priority
├─ Orange: Medium priority
├─ Yellow: Low priority
├─ Green: Resolved
└─ Gray: Closed
```

#### Ticket Details (Right, Expandable)
```
Header:
├─ Ticket ID: "#12847"
├─ Status dropdown (Open / In Progress / Resolved / Closed)
├─ Priority dropdown (Low / Medium / High / Urgent)
├─ Assign to (team member selector)
└─ Close button (X)

Ticket Info Section:
├─ Customer name + photo (avatar 40px)
├─ Phone number + User ID
├─ Ticket type badge
├─ Category (if applicable)
├─ Created: Date + time
├─ Last updated: Date + time
└─ Ride info (if related to specific ride):
   ├─ Ride ID, driver, date, amount
   └─ Link to ride details

Conversation Section (scrollable):
├─ Message history (chronological)
├─ Each message shows:
│  ├─ Sender name + photo
│  ├─ Timestamp
│  ├─ Message text
│  ├─ Attachments (if any)
│  └─ Time badge ("2m ago", "1h ago", etc.)
│
└─ New message input (bottom):
   ├─ Text area (multiline)
   ├─ Attachment button (paperclip icon)
   ├─ Send button (blue)
   └─ Optional: Quick reply templates

Action Buttons (if ticket is related to refund/issue):
├─ Issue Refund
│  └─ Amount selector
│
├─ Add Credit to Account
│  └─ Amount input
│
└─ Send to Manager
   └─ Message field (optional)
```

---

## Support Hub Layout (Alternative Simpler View)

```
Dashboard showing:
├─ Open tickets: X
├─ Avg response time: Y min
├─ Resolution rate: Z%
├─ Your team's stats

Three tabs:
├─ My Tickets (assigned to me)
├─ Queue (unassigned)
└─ All Tickets

Bulk actions:
├─ Assign multiple tickets
├─ Change priority batch
├─ Send template response
└─ Close bulk issues
```
