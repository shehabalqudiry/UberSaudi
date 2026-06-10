# Customer Support Dashboard & Fleet Management Dashboard

## Customer Support Dashboard

### Overview

#### Purpose
- Centralized support ticket management
- Quick issue resolution
- Customer satisfaction tracking
- Performance analytics for support team

### Layout Structure
```
Sidebar (collapsible):
├─ Dashboard (overview)
├─ Tickets
├─ Customers
├─ Knowledge Base
├─ Reports
└─ Settings

Main content:
├─ Top bar: Search, filters, view toggles
├─ Content area: Dynamic based on selection
└─ Sidebar can be toggled to fullscreen
```

---

## 1. Support Dashboard - Overview

### KPI Section
```
4-column grid (responsive):
├─ Open Tickets: 24
│  ├─ Red alert if > 20
│  └─ Trend: +3 vs last week
│
├─ Avg Response Time: 4.2 min
│  ├─ Green if < 5min
│  └─ Target: 5 minutes
│
├─ Resolution Rate: 94%
│  ├─ Green if > 90%
│  └─ Trend: +2% vs last week
│
└─ Customer Satisfaction: 4.6/5
   ├─ Stars display
   └─ Based on 389 ratings
```

### Active Tickets by Category (Pie/Donut Chart)
```
├─ Driver Issues: 35% (colored)
├─ Passenger Issues: 40% (colored)
├─ Payment Issues: 15% (colored)
├─ Technical: 10% (colored)

On hover: Show exact count and % change
```

### Ticket Resolution Trend (Line Chart)
```
X-axis: Last 7 days
Y-axis: Number of tickets resolved
Line chart showing:
├─ Daily resolved ticket count
├─ Moving average (dashed line)
└─ Comparison with previous week
```

### Support Team Performance Table
```
Columns:
├─ Agent name + avatar
├─ Tickets assigned
├─ Avg response time
├─ Avg resolution time
├─ Customer satisfaction rating
├─ Status (Online/Offline)

Sortable by any column
Click agent row → See agent's ticket details
```

---

## 2. Ticket Queue Management

### Advanced Ticket Filters/Search
```
Top section:
├─ Search bar (by ticket ID, customer name, phone)
├─ Priority filter (dropdowns): Low / Medium / High / Urgent
├─ Status filter: Open / In Progress / Waiting / Resolved / Closed
├─ Category filter:
│  ├─ Driver Issues
│  ├─ Passenger Issues
│  ├─ Payment
│  ├─ Technical
│  └─ Other
├─ Date range picker (created date)
├─ Assigned to (agent selector)
└─ Save filter preset button
```

### Ticket List View (Primary)
```
Scrollable table:
├─ Columns:
│  ├─ Checkbox (select multiple)
│  ├─ Ticket ID (sortable, highlighted if high priority)
│  ├─ Customer name + avatar (40px)
│  ├─ Subject (truncated, expandable)
│  ├─ Category badge (color coded)
│  ├─ Priority badge (color coded)
│  ├─ Status (with icon)
│  ├─ Time open (sortable, e.g., "2h 15m")
│  ├─ Assigned to (agent avatar or "Unassigned")
│  └─ Action menu (...)

Highlight rules:
├─ Red background if priority=Urgent
├─ Orange if priority=High
├─ Yellow if > 30 min without response
├─ Striped if resolved/closed

On row click:
  → Expand ticket details in right panel

Batch actions (when items selected):
├─ Assign to (select agent)
├─ Change priority
├─ Change status
├─ Bulk close
└─ Send template response
```

### Ticket Details Panel (Right, 40% width)

#### Info Section (Top)
```
├─ Ticket ID: #47821
├─ Status selector (dropdown)
├─ Priority selector (dropdown)
├─ Category badge (read-only or editable)
├─ Customer info:
│  ├─ Name (link to customer profile)
│  ├─ Phone (clickable)
│  ├─ Email (if passenger email exists)
│  ├─ Customer since (date)
│  ├─ Previous issues (count)
│  └─ Satisfaction rating
│
└─ Ticket history timeline:
   ├─ Created: Date + time + by
   ├─ First response: Time
   ├─ Last updated: Time
   └─ Expected resolution: Time (if SLA set)
```

#### Conversation (Main)
```
Scrollable message thread:
├─ Each message shows:
│  ├─ Sender name + role + avatar
│  ├─ Timestamp
│  ├─ Message content
│  ├─ Attachments (if any, as thumbnails)
│  └─ Read status (for agent messages)
│
└─ Auto-scroll to newest message
```

#### Related Ride (If Applicable)
```
Card showing:
├─ Ride ID
├─ Date + time
├─ Driver info
├─ Passenger info
├─ Route
├─ Amount
├─ Rating
└─ View ride details button (opens separate modal)
```

#### Quick Actions Bar (Bottom)
```
├─ Template responses dropdown
│  ├─ "Refund issued - please check account"
│  ├─ "Contact driver via app"
│  ├─ "Please provide more details"
│  └─ Add custom template (admin only)
│
├─ Message input (multiline textarea)
├─ Attach files button (paperclip)
├─ Send message button
└─ Resolve ticket button (changes status to resolved)

Special actions (if refund-related):
├─ Issue Refund button
│  └─ Amount selector + confirm
│
├─ Add wallet credit button
│  └─ Amount input + confirm
│
└─ Escalate to Manager button
   └─ Reason field
```

---

## 3. Customer Directory

### Customers List View
```
Columns:
├─ Name + Avatar
├─ Phone
├─ Email
├─ Ride count
├─ Total spent
├─ Last ride (date)
├─ Account status (Active/Suspended/Deleted)
├─ Issues count (number of support tickets)
└─ Actions (View, Contact, Suspend, etc.)

Filters:
├─ Account status
├─ Date range (joined, last ride)
├─ Ride count range
└─ Search by name/phone

Click customer row → Customer profile modal
```

### Customer Profile Modal
```
Sections:
├─ Basic info:
│  ├─ Name, phone, email
│  ├─ ID number, date joined
│  ├─ Profile photo
│  └─ Account status
│
├─ Ride history:
│  ├─ Total rides, total spent
│  ├─ Avg rating given to drivers
│  ├─ Recent rides list (last 10)
│  └─ Trip details expandable
│
├─ Payments:
│  ├─ Saved payment methods
│  ├─ Payment history
│  └─ Wallet balance (if applicable)
│
├─ Issues/Tickets:
│  ├─ Count of open tickets
│  ├─ Count of closed tickets
│  ├─ Recent tickets list
│  └─ Click to view full ticket
│
├─ Quick actions:
│  ├─ Send message (in-app notification)
│  ├─ Issue refund (select ride or amount)
│  ├─ Add wallet credit
│  ├─ Suspend account (temporary)
│  ├─ Delete account (permanent)
│  └─ Reset password (support action)
│
└─ Notes:
   ├─ Internal notes (support team only)
   ├─ Edit notes field
   └─ Notes history
```

---

## 4. Knowledge Base

### Article Management
```
Sections:
├─ All Articles (list view)
├─ Create new article
├─ Categories (sidebar)
└─ Search

Article list:
├─ Title (click to view/edit)
├─ Category
├─ Date created
├─ Last updated
├─ Views count
├─ Published status
├─ Edit button

Article editor (on create/edit):
├─ Title
├─ Category selector
├─ Content area (rich text editor)
├─ FAQ-style Q&A format
├─ Related articles (links)
├─ Images/media upload
├─ Publish toggle (draft/published)
├─ Schedule publish date/time (optional)
├─ Preview button
└─ Save/Publish buttons
```

### FAQ Section
```
Display commonly asked questions:
├─ "Why is my driver taking a different route?"
├─ "How do I report a driver?"
├─ "Can I get a refund?"
├─ "How do I add a payment method?"
├─ etc.

Searchable and categorized:
├─ Driver issues
├─ Passenger issues
├─ Payment issues
├─ Safety
└─ Other

Admin can:
├─ Add/edit/delete FAQ items
├─ Reorder items (most popular first)
└─ Track views/helpfulness
```

---

## 5. Reports & Analytics

### Support Performance Report
```
Date range selector (top)

Charts:
├─ Ticket volume by day (line chart)
├─ Ticket resolution time histogram
├─ Customer satisfaction over time
├─ Top issues by category (bar chart)

Tables:
├─ Agent performance:
│  ├─ Tickets handled
│  ├─ Avg response time
│  ├─ Avg resolution time
│  ├─ Customer satisfaction rating
│  └─ Export data button
│
└─ Issue trends:
   ├─ Most common issues
   ├─ Average resolution time per issue
   ├─ Percentage of issues resolved first contact
   └─ Escalation rate

Filters:
├─ Date range
├─ Category
├─ Agent (view individual performance)
└─ Status
```

---

## Fleet Management Dashboard

### Purpose
- Corporate/B2B fleet operators' admin panel
- Manage multiple vehicles and drivers
- Track utilization, maintenance, costs
- Analytics and reporting

### Layout
```
Sidebar:
├─ Overview
├─ Fleet
├─ Drivers
├─ Vehicles
├─ Maintenance
├─ Reports
└─ Settings

Main content area (responsive)
```

---

## 1. Fleet Management - Overview

### KPI Cards
```
4-column grid:
├─ Total Fleet Size: 287 vehicles
├─ Active Vehicles: 243 (84% utilization)
├─ Monthly Cost: 847,500 SR
└─ Monthly Revenue: 1,240,000 SR (profit: 392,500 SR)
```

### Fleet Utilization Dashboard
```
Line chart (last 30 days):
├─ X-axis: Days
├─ Y-axis: Active vehicles
├─ Show peak utilization times
└─ Identify underutilized periods

Donut chart - Vehicle Status:
├─ Active/In use: 243
├─ Maintenance: 23
├─ Idle: 18
├─ Out of service: 3
```

### Driver Performance (Top Fleet Drivers)
```
Table showing:
├─ Driver name
├─ Vehicle assigned
├─ Trips completed (last 30 days)
├─ Revenue generated
├─ Customer rating
├─ Earnings (driver's cut)
└─ Rank/Badge (Top driver, etc.)
```

---

## 2. Fleet Management - Vehicle Management

### Fleet Inventory (Table View)
```
Columns:
├─ Vehicle ID
├─ Registration plate
├─ Model (Brand + Model)
├─ Driver assigned
├─ Status (Active, Maintenance, Idle)
├─ Mileage (current)
├─ Last maintenance date
├─ Next maintenance due
├─ Total revenue (lifetime)
├─ Cost per km
└─ Actions (View, Edit, Maintenance, Remove)

Filters:
├─ Status
├─ Brand/Model
├─ Maintenance due (soon/overdue)
├─ Assigned driver
└─ Date range
```

### Vehicle Details Modal
```
├─ Vehicle info:
│  ├─ Make, model, year, color
│  ├─ VIN, license plate
│  ├─ Ownership (company/lease)
│  ├─ Registration expiry
│  └─ Insurance info
│
├─ Current driver assignment
├─ Mileage tracking:
│  ├─ Current odometer
│  ├─ Kilometers this month
│  ├─ Total lifetime km
│  └─ Efficiency (km per trip)
│
├─ Maintenance records:
│  ├─ Last service date + cost
│  ├─ Service history (scrollable)
│  ├─ Schedule next service
│  └─ Alerts (overdue maintenance)
│
├─ Financial info:
│  ├─ Purchase price
│  ├─ Monthly operating costs
│  ├─ Total revenue generated
│  ├─ Net profit
│  └─ ROI calculation
│
└─ Actions:
   ├─ Update mileage
   ├─ Schedule maintenance
   ├─ Reassign driver
   ├─ Set to idle
   └─ Remove from fleet
```

---

## 3. Fleet Management - Maintenance

### Maintenance Calendar
```
Gantt-style view:
├─ Y-axis: Vehicles
├─ X-axis: Timeline
├─ Blocks show maintenance windows (planned/completed)
└─ Color coding: Overdue (red), Due soon (yellow), Completed (green)

Filters:
├─ Date range
├─ Vehicle
├─ Maintenance type
└─ Status
```

### Maintenance Scheduler
```
Form to schedule maintenance:
├─ Vehicle selector
├─ Maintenance type:
│  ├─ Regular service (3-monthly, 6-monthly, annual)
│  ├─ Oil change
│  ├─ Tire rotation
│  ├─ Inspection
│  └─ Repairs
│
├─ Preferred date range
├─ Service center selector (if external)
├─ Estimated cost
└─ Schedule button

Maintenance history:
├─ Date completed
├─ Type of service
├─ Cost
├─ Mileage at service
├─ Next due date (calculated)
└─ Notes/work performed
```

---

## 4. Fleet Management - Drivers

### Fleet Drivers Table
```
Columns (similar to admin driver management):
├─ Driver name
├─ Assigned vehicle
├─ Trips completed
├─ Avg rating
├─ Status (Active/Suspended)
├─ Hire date
└─ Actions

Same features as admin (view, edit, suspend, etc.)
```

---

## 5. Fleet Management - Reports

### Fleet Analytics
```
Reports available:
├─ Utilization Report
├─ Revenue Report
├─ Cost Analysis
├─ Driver Performance
├─ Maintenance Report
└─ Profitability Analysis

Each report:
├─ Date range selector
├─ Visualization (charts/tables)
├─ Export to PDF/CSV
├─ Schedule auto-report (email)
└─ Filters
```

### Utilization Report
```
├─ Total fleet hours available (month)
├─ Total fleet hours in use
├─ Utilization %
├─ Hours idle
├─ Peak utilization hours (time of day)
├─ Per-vehicle utilization breakdown
└─ Recommendations for optimization
```

### Financial Report
```
├─ Total revenue (month)
├─ Operating costs breakdown:
│  ├─ Fuel costs
│  ├─ Maintenance
│  ├─ Insurance
│  ├─ Licenses/registration
│  └─ Driver incentives
│
├─ Net profit
├─ Profit per vehicle
├─ Cost per km
├─ Revenue per trip
└─ ROI on fleet investment
```

---

## Additional Features

### In-App Notifications
```
Notification center (bell icon in top bar):
├─ Unread count badge
├─ Notification list:
│  ├─ Urgent issues (red)
│  ├─ Maintenance alerts (yellow)
│  ├─ Ticket updates (blue)
│  └─ System notifications (gray)
│
├─ Mark as read
├─ Delete notification
└─ Notification settings (what to show)
```

### Bulk Actions
```
For tables where multiple items can be selected:
├─ Checkbox column
├─ Select all / Select none buttons
├─ Bulk action toolbar (appears when items selected):
│  ├─ Assign to agent/driver/vehicle
│  ├─ Change status
│  ├─ Add tag/label
│  ├─ Export selected
│  └─ Delete selected (with confirmation)
```

### Export Functionality
```
For all tables:
├─ Export as CSV (spreadsheet)
├─ Export as PDF (formatted report)
├─ Schedule export (email to address)
└─ Select columns to export
```

### Settings/Configuration
```
Per-dashboard:
├─ Theme (Light/Dark mode)
├─ Notifications preferences
├─ Default view preferences (table/card)
├─ Column visibility (in tables)
├─ Refresh rate for real-time data
└─ User preferences
```
