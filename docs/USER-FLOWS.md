# UberSaudi - User Flows & Journey Maps

## Passenger App Flows

### 1. Onboarding Flow
```
Entry → Welcome Screen 
  ↓
Onboarding Screen 1 (Book instantly)
  ↓
Onboarding Screen 2 (Track drivers)
  ↓
Onboarding Screen 3 (Payment methods)
  ↓
Skip/Next buttons throughout
  ↓
Sign Up Entry
```

### 2. Authentication Flow
```
Sign Up Screen
  ├─ Phone Input (validated)
  └─ Next Button
    ↓
OTP Verification
  ├─ 6-digit OTP
  ├─ Resend timer (60s)
  └─ Edit phone option
    ↓
Profile Setup
  ├─ Name input
  ├─ Email input (optional)
  └─ Create Account
    ↓
Enable Notifications
  └─ Home Screen
```

Alternative: Apple/Google Login
```
Apple/Google Button → Select Account → Home Screen
```

### 3. Home Screen Flow
```
Home Screen
├─ Current Location Pin
├─ Search Destination Box
├─ Recent Destinations List
├─ Shortcuts (Home, Work)
├─ Quick Actions (Schedule, Multi-stop)
└─ Map (full background)

User Action:
- Tap Destination Box → Destination Search
- Tap Recent Destination → Ride Selection
- Tap Home/Work → Ride Selection
- Drag map marker → Set custom location
```

### 4. Ride Booking Flow
```
Enter Destination (Search)
  ↓
Select from suggestions
  ↓
Ride Selection Screen
  ├─ Economy
  ├─ Comfort
  ├─ XL
  ├─ Premium
  └─ Women Drivers
    ↓
Ride Confirmation
  ├─ Pickup location
  ├─ Destination
  ├─ Fare estimate
  ├─ Select payment method
  ├─ Apply promo code (optional)
  └─ Add ride notes (optional)
    ↓
Confirm Booking
  ↓
Searching Driver (Loading state)
  ↓
Driver Found
  ├─ Driver photo/rating
  ├─ Vehicle details
  ├─ Live tracking
  ├─ Call/Chat driver
  └─ Share trip
    ↓
Driver Arrived
  ├─ Pickup confirmation
  ├─ Call driver
  └─ Cancel option
    ↓
Trip in Progress
  ├─ Live map tracking
  ├─ ETA updates
  ├─ Driver location
  └─ Call/Chat/Emergency
    ↓
Arrived at Destination
  ├─ Trip Summary
  ├─ Fare display
  └─ End Trip
    ↓
Payment Screen
  ├─ Fare amount
  ├─ Payment method confirmation
  ├─ Add tip
  └─ Apply cashback offer
    ↓
Rating Screen
  ├─ 5-star rating
  ├─ Quick feedback (Great/Good/Okay/Bad)
  ├─ Optional review text
  ├─ Tip driver option
  └─ Submit
    ↓
Trip Completed
  └─ Back to Home
```

### 5. Payment Flow
```
Before Ride:
- Preferred payment method pre-selected
- Options: Mada, Visa, Apple Pay, Wallet, Cash
- Change method before confirmation
- Add promo code

After Ride:
- Payment amount shown
- Method used displayed
- Tip option (preset amounts or custom)
- Receipt available
- Refund/Issue option if needed
```

### 6. Saved Places Flow
```
Home Screen → Menu
  ↓
Saved Places
  ├─ Home (with address)
  ├─ Work (with address)
  └─ Add New Place
    ↓
Add Place:
- Search location
- Set label
- Pin on map
- Save

Edit/Delete:
- Long press card
- Delete confirmation
```

### 7. Ride History Flow
```
Profile → Ride History
  ├─ List of past rides (newest first)
  ├─ Trip summary card:
  │  ├─ Date/time
  │  ├─ From → To
  │  ├─ Amount paid
  │  ├─ Driver name + rating
  │  └─ Status badge
  └─ Tap card → Trip Details
       ├─ Full route on map
       ├─ Exact pickup/dropoff
       ├─ Distance/duration
       ├─ Breakdown (base + surge + promo)
       ├─ Receipt download
       └─ Dispute/Report option
```

## Driver App Flows

### 1. Driver Onboarding
```
Phone Verification
  ↓
Driver Type Selection (Lease/Own vehicle)
  ↓
Vehicle Details
  ├─ Vehicle type
  ├─ License plate
  ├─ Color
  └─ Model year
    ↓
Document Upload
  ├─ National ID
  ├─ Driver License
  ├─ Vehicle Registration
  ├─ Insurance
  └─ Vehicle Inspection
    ↓
Bank Account Details
  ├─ IBAN
  ├─ Account holder name
  └─ Bank selection
    ↓
Background Check Status
  └─ Pending approval (24-48 hours)
    ↓
Approval → Driver Home (Offline mode by default)
```

### 2. Driver Home Flow
```
Home Screen
├─ Online/Offline Toggle (MOST IMPORTANT)
├─ Current Status Indicator
├─ Earnings Summary
│  ├─ Today's earnings
│  ├─ Trips completed
│  └─ Rating
├─ Active Requests Counter
├─ Quick Actions
│  ├─ View Earnings
│  ├─ Wallet
│  └─ Support
└─ Settings
```

### 3. Incoming Ride Request (SIGNATURE EXPERIENCE)
```
WHEN REQUEST ARRIVES:
├─ Screen background blurs
├─ Device haptic feedback (double vibrate)
├─ Beep sound effect plays

ANIMATION SEQUENCE:
├─ 3D car enters from right
├─ Slides to center with bounce
├─ Car settles with subtle pulse
└─ Glow effect around request card

DISPLAY:
├─ Pickup address
├─ Destination address (if available)
├─ Estimated distance
├─ Estimated trip duration
├─ Fare amount (highlighted)
└─ 15-second countdown timer

ACTION BUTTONS:
├─ Accept (large, green, prominent)
└─ Decline (smaller, outlined)

TIMER BEHAVIOR:
├─ At 10s: Yellow border
├─ At 5s: Red border, vehicle pulses
├─ At 0s: Auto-decline, request moves to next driver

ACCEPTED:
└─ Navigate to Pickup Screen
```

### 4. Navigation to Pickup
```
Navigation Screen
├─ Full-screen map with route
├─ Current location
├─ Pickup location marker (blue)
├─ Route highlighted
├─ ETA to pickup (top)
├─ Distance to pickup
├─ Driver controls (top right)
│  ├─ Call passenger
│  ├─ Chat/Message
│  └─ Cancel trip
└─ Bottom Sheet
   ├─ Passenger name + rating
   ├─ Pickup details
   ├─ Arrived button
   └─ Cancel trip
```

### 5. Trip Navigation Flow
```
Arrived at Pickup
├─ Notify passenger
├─ Show "Driver is here" status
├─ Start Trip button enabled
├─ Timer to auto-cancel (5 min)
└─ Call/Chat passenger

Start Trip:
├─ Route to destination shown
├─ ETA to destination
├─ Distance remaining
├─ Live navigation guidance
└─ Bottom Sheet: Passenger, destination, controls

Trip in Progress:
├─ Real-time location tracking
├─ ETA updates
├─ Navigation UI showing:
│  ├─ Current road name
│  ├─ Distance to turn
│  ├─ ETA countdown
│  └─ Speed indicator
└─ Safe driving mode (large touch targets only)

Arrived at Destination:
├─ End Trip button
├─ Trip summary preview
└─ Passenger notification
```

### 6. Earnings & Wallet Flow
```
Driver Home → Earnings
├─ Today's Tab
│  ├─ Trips completed
│  ├─ Total earned
│  ├─ Timeline of trips
│  ├─ List of individual trips:
│  │  ├─ Time
│  │  ├─ Route
│  │  ├─ Amount
│  │  └─ Rating
│  └─ Session timer (online duration)
│
├─ Weekly Tab
│  ├─ Chart (earnings by day)
│  ├─ Total weekly earnings
│  └─ Comparison with last week
│
└─ Monthly Tab
   ├─ Line chart (earnings trend)
   ├─ Total monthly
   ├─ Average per trip
   └─ Comparison metrics

Wallet:
├─ Current balance display
├─ Last withdrawal date
├─ Withdraw button
└─ Withdrawal history
   └─ Each entry shows:
      ├─ Amount
      ├─ Date/time
      ├─ Status (Completed, Pending, Failed)
      └─ Bank account ending digits
```

## Admin Dashboard Flows

### 1. Dashboard Overview
```
Admin Login
  ↓
Dashboard Home
├─ Key Metrics Cards
│  ├─ Total Rides (24h)
│  ├─ Total Revenue (24h)
│  ├─ Active Drivers
│  └─ Active Passengers
├─ Live Map View
│  ├─ All active drivers (pins with ratings)
│  ├─ Current rides (lines from pickup to destination)
│  ├─ Surge pricing zones (highlighted)
│  └─ Demand heatmap (optional)
├─ Quick Stats
│  ├─ Average rating
│  ├─ Cancellation rate
│  ├─ Completion rate
│  └─ Average fare
└─ Recent Rides List
   ├─ Newest 10 rides
   └─ Status, driver, passenger, amount
```

### 2. Driver Management Flow
```
Admin → Driver Management
├─ All Drivers Table
│  ├─ Name, ID, Phone, Vehicle
│  ├─ Status (Verified, Pending, Suspended)
│  ├─ Rating, Trips completed
│  ├─ Current status (Online/Offline)
│  └─ Actions menu (View, Edit, Suspend, Ban)
│
├─ Verification Queue
│  ├─ Documents submitted
│  ├─ Background check status
│  ├─ Approve/Reject buttons
│  └─ Request additional documents
│
├─ Suspended Drivers
│  ├─ Reason for suspension
│  ├─ Date suspended
│  └─ Reinstate/Ban buttons
│
└─ Driver Details View
   ├─ Personal information
   ├─ Documents (ID, License, Insurance)
   ├─ Vehicle details
   ├─ Rating & review summary
   ├─ Trip history
   ├─ Earnings summary
   └─ Actions (Suspend, Ban, Message)
```

### 3. Pricing Engine Flow
```
Admin → Pricing
├─ Dynamic Pricing Settings
│  ├─ Base fare
│  ├─ Per km rate
│  ├─ Per minute rate
│  └─ Minimum fare
│
├─ Surge Pricing
│  ├─ Enable/Disable toggle
│  ├─ Surge multiplier rules:
│  │  ├─ At 2x demand: multiplier 1.5x
│  │  ├─ At 3x+ demand: multiplier 2x
│  │  └─ Surge cap (e.g., 3x max)
│  └─ Excluded zones
│
├─ Peak Hours
│  ├─ Define peak time windows
│  ├─ Special rate for peaks (e.g., +20%)
│  ├─ By day of week
│  └─ Override specific dates
│
└─ Promotions
   ├─ Create coupon codes
   ├─ Set discount % or fixed amount
   ├─ Usage limits
   ├─ Expiry date
   ├─ Apply to ride types
   └─ Track redemption
```

### 4. Support Tickets Flow
```
Admin → Support
├─ Ticket Queue
│  ├─ Unresolved tickets (sorted by date)
│  ├─ Each ticket shows:
│  │  ├─ Ticket ID
│  │  ├─ Type (Driver, Passenger, Technical)
│  │  ├─ Subject
│  │  ├─ Status (Open, In Progress, Resolved)
│  │  ├─ Priority (Low, Medium, High, Urgent)
│  │  └─ Time open
│  └─ Filter by status/priority
│
└─ Ticket Details
   ├─ User information
   ├─ Conversation history
   ├─ Related ride (if applicable)
   ├─ Attachments
   ├─ Reply text box
   ├─ Assign to agent
   ├─ Change priority/status
   ├─ Refund tools (if refund request)
   └─ Close ticket button
```
