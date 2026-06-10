# Driver App - Screen Designs & Specifications

## 1. Driver Onboarding Flow (Detailed)

### Stage 1: Phone Verification
```
Screen: Phone Input (same as Passenger)
├─ Logo + Title: "حساب السائق"
├─ Phone input with +966 code
├─ Next button
└─ Already have account? Sign in link
```

### Stage 2: OTP Verification
```
Same as Passenger app OTP screen
```

### Stage 3: Driver Type Selection
```
Layout:
├─ Title: "نوع السيارة"
├─ Subheading: "اختر نوع سيارتك"
└─ Two option cards:

Card 1: "سيارتي الخاصة"
├─ Icon: Car
├─ Description: "استخدم سيارتك الخاصة"
├─ Border: 2px, unselected gray
└─ Tap to select (blue border)

Card 2: "سيارة مستأجرة"
├─ Icon: Rental car
├─ Description: "استأجر سيارة من أسطول"
├─ Requires special documentation
└─ Tap to select

Next button (enabled after selection)
```

### Stage 4: Vehicle Details
```
Form with fields:
├─ Vehicle type (dropdown):
│  ├─ Sedan
│  ├─ SUV
│  ├─ Van
│  └─ etc.
│
├─ Brand (text input)
├─ Model (text input)
├─ Year (year picker)
├─ Color (color picker or list)
├─ License plate (text input, format: XXX 1234)
└─ Photos:
   ├─ Front of car
   ├─ Side of car
   ├─ Back of car
   ├─ Interior
   └─ Tap to upload / camera button

Next button (validates all fields)
```

### Stage 5: Document Upload
```
Title: "رفع المستندات"
Subheading: "اكمل التحقق الخاص بك"

Documents to upload:
├─ National ID
│  ├─ Photo of front
│  ├─ Photo of back
│  └─ Upload button / camera
│
├─ Driver License
│  ├─ Photo of license
│  └─ Upload button / camera
│
├─ Vehicle Registration (استمارة المركبة)
│  └─ Upload button / camera
│
├─ Vehicle Insurance (وثيقة التأمين)
│  └─ Upload button / camera
│
└─ Vehicle Inspection Report (تقرير الفحص)
   └─ Upload button / camera

Progress indicator (5/5 documents)
Next button (enabled when all uploaded)
```

### Stage 6: Bank Account Details
```
Form:
├─ IBAN input:
│  ├─ Format validation
│  ├─ Placeholder: "SA00 0000 0000 0000..."
│  └─ Error: "IBAN غير صحيح"
│
├─ Account holder name (must match national ID)
├─ Bank selection dropdown:
│  ├─ Al Rajhi Bank
│  ├─ Saudi National Bank
│  ├─ Al Ahli Bank
│  └─ etc. (all major Saudi banks)
│
└─ Additional info:
   ├─ Mobile number (for bank)
   └─ Email (for receipts)

Next button (validates format)
```

### Stage 7: Background Check
```
Status screen:
├─ Large checkmark animation (500ms)
├─ Title: "تم تقديم طلبك بنجاح"
├─ Subheading: "جاري التحقق من بياناتك"
├─ Expected time: "سيتم التحقق خلال 24-48 ساعة"
├─ What we verify:
│  ├─ Criminal background check
│  ├─ Traffic violations
│  ├─ Vehicle condition
│  └─ Document authenticity
│
├─ Check status button
└─ Meanwhile, you can:
   ├─ View app features
   ├─ Read FAQs
   └─ Contact support
```

### Stage 8: Approval Status
```
If approved:
├─ Success screen:
│  ├─ Large checkmark icon
│  ├─ "مرحباً! تم قبول طلبك"
│  ├─ "يمكنك البدء الآن"
│  └─ "Go to home" button

If rejected:
├─ Rejection screen:
│  ├─ Rejected icon
│  ├─ "للأسف، لم يتم قبول طلبك"
│  ├─ Rejection reason
│  ├─ "Review your documents" button
│  └─ "Contact support" link

If pending:
├─ Show check status button
├─ Refresh option
└─ Support contact info
```

---

## 2. Driver Home Screen

### Design
- Status bar: Dark content on light
- Full viewport usage
- Safe area padding

### Layout
```
Top 20%: Status + Earnings
Middle 50%: Active requests
Bottom 30%: Quick actions
```

### Content

#### Online/Offline Section (TOP - MOST IMPORTANT)
```
Large visual toggle:
├─ Toggle switch (70px wide, 40px tall)
│  ├─ Background: Green when online, Gray when offline
│  ├─ Circle: White, animates smoothly
│  └─ Haptic feedback on toggle
│
├─ Status text below toggle:
│  ├─ "أنت متصل الآن" (You're online now)
│  ├─ "عدد الطلبات: X" (Pending requests: X)
│  └─ Or "أنت غير متصل" (You're offline)
│
└─ Visual indicator:
   ├─ Green breathing animation when online
   └─ Still gray when offline

When offline:
├─ Entire app functionality disabled except:
│  ├─ View earnings
│  ├─ View profile
│  ├─ Settings
│  └─ Support
```

#### Earnings Summary Card
```
Card style: Gradient blue background
├─ Today's earnings (24px, bold, white)
│  └─ "25 ر.س" or show formatted amount
│
├─ Quick stats (below in smaller text):
│  ├─ Trips: "3"
│  ├─ Online time: "4h 30m"
│  └─ Rating: "4.9 ★"
│
├─ Tap to expand → Go to earnings dashboard
└─ Shadow: soft-lg
```

#### Active Requests Section
```
If requests pending:
├─ Badge: "X طلبات جديدة" (X new requests)
├─ Recent request preview:
│  ├─ Pickup location
│  ├─ Destination (if available)
│  ├─ Estimated fare
│  └─ "View" button → Shows in next section below

If no requests:
├─ Empty state illustration
├─ "لا توجد طلبات الآن" (No requests right now)
├─ Tip: "ابقَ متصلاً لتستقبل طلبات" (Stay online to receive requests)
└─ Estimated wait time: "Wait time: ~2 min for next request"
```

#### Quick Action Buttons (Bottom Section)
```
Grid layout (2 columns):
├─ "الأرباح" (Earnings)
│  ├─ Icon: Chart/Graph
│  ├─ Shows today's total
│  └─ Tap → Earnings screen
│
├─ "المحفظة" (Wallet)
│  ├─ Icon: Wallet
│  ├─ Shows balance
│  └─ Tap → Wallet screen
│
├─ "الرحلات" (Trips)
│  ├─ Icon: Map
│  ├─ Shows total trips
│  └─ Tap → Trip history
│
└─ "الدعم" (Support)
   ├─ Icon: Help circle
   ├─ Badge: "3" if unread messages
   └─ Tap → Support screen

Each button:
├─ Rounded corners: 16px
├─ Shadow: soft-md
├─ Hover: Scale 1.02, shadow: soft-lg
└─ Background: White or light gradient
```

#### Menu / Profile Section (Sticky Bottom or Collapse)
```
├─ Profile icon + Name
├─ Vehicle info badge
├─ Settings
└─ Logout
```

---

## 3. Incoming Ride Request Screen (SIGNATURE EXPERIENCE)

### THIS IS THE MOST IMPORTANT SCREEN - UNIQUE BRANDED EXPERIENCE

### Initial State (Before Animation)
- Screen background: Current app screen, slightly blurred (opacity 60%)
- Overlay: Semi-transparent dark (`rgba(0,0,0, 0.3)`)
- Sound effect: Gentle "beep beep" plays

### Animation Sequence (Total Duration: 1.2s)

#### Phase 1: Setup (0-200ms)
- Blur background effect starts
- Sound effect plays
- Request card appears (starts off-screen, right side RTL)

#### Phase 2: Car Entry (200-800ms)
```
- Realistic 3D car enters from right edge of screen
- Car slides smoothly toward center (RTL direction)
- Easing: cubic-bezier(0.33, 1, 0.68, 1) - ease-out
- Scale: Starts at 0.8, animates to 1.0
- Slight shadow grows as car approaches
```

#### Phase 3: Bounce & Settle (800-1200ms)
```
- Car bounces on arrival (overshoot by 5%)
- Settling animation: 200ms with ease-out-elastic
- Final position: Center-top of request card
- Haptic feedback: Medium vibration
```

#### Phase 4: Highlight Animation (Continuous)
```
- Fare amount glows: Subtle pulse effect
- Duration: 1s, repeating
- Color: Amber (#F59E0B) glow
- Opacity: 40% → 100% → 40%
```

### Layout During Request

```
Full screen overlay:
├─ Blurred background (entire previous screen)
├─ Centered modal card:
│  └─ Request Container
│     ├─ TOP SECTION (40%):
│     │  ├─ Car 3D model / illustration (animated, centered)
│     │  └─ Glowing fare highlight below
│     │
│     ├─ MIDDLE SECTION (40%):
│     │  ├─ Pickup Location:
│     │  │  ├─ Icon: MapPin
│     │  │  ├─ Address (18px, bold)
│     │  │  └─ Distance from current location
│     │  │
│     │  ├─ Destination (if available):
│     │  │  ├─ Icon: Flag
│     │  │  ├─ Address (18px, bold)
│     │  │  └─ Distance from pickup
│     │  │
│     │  ├─ Trip Details:
│     │  │  ├─ Estimated distance: "12 km"
│     │  │  ├─ Estimated trip duration: "18 min"
│     │  │  └─ Passenger info: Rating, number of passengers
│     │  │
│     │  └─ FARE HIGHLIGHT:
│     │     ├─ Amount: "35 ر.س" (32px, bold, amber glow)
│     │     ├─ Brief description: "Economy"
│     │     └─ Pulsing glow effect
│     │
│     └─ BOTTOM SECTION (20%):
│        ├─ Timer Display:
│        │  ├─ Circular countdown (60px diameter)
│        │  ├─ Number: "15" → "14" → ... → "0"
│        │  ├─ Size: 32px, bold
│        │  ├─ Colors: Green (15-10s) → Yellow (10-5s) → Red (5-0s)
│        │  └─ Border animation: Rotates as time passes
│        │
│        └─ Action Buttons (below timer):
│           ├─ ACCEPT Button:
│           │  ├─ Size: 56px height, 60% screen width
│           │  ├─ Background: Green (#10B981)
│           │  ├─ Text: "اقبل الطلب" (white, 18px, bold)
│           │  ├─ Border radius: 16px
│           │  ├─ Shadow: soft-lg
│           │  ├─ Ripple effect on press
│           │  └─ Scale animation: 1 → 0.96 → 1 (on press)
│           │
│           ├─ DECLINE Button:
│           │  ├─ Size: 48px height, 30% screen width
│           │  ├─ Background: White with gray border
│           │  ├─ Text: "X" or "رفض" (gray, 16px)
│           │  ├─ Border radius: 12px
│           │  └─ Position: Right side (RTL)
│           │
│           └─ Padding: 16px between buttons
```

### Timer Behavior (Critical)

#### Countdown Indicator
- Visual countdown: Circular timer (countdown from 15 to 0)
- Color changes: 
  - Green (15-10s): Normal urgency
  - Yellow (10-5s): Increasing urgency
  - Red (5-0s): High urgency

#### At 10 Seconds
- Border of request card turns yellow
- Card border animation: Pulse effect
- Subtle vibration (haptic feedback)

#### At 5 Seconds
- Border turns red
- Car animation: Gentle pulse (scale 1 → 1.05 → 1)
- Vibration increases (strong)
- Sound effect: Faster beep

#### At 0 Seconds
- Auto-decline: Request disappears
- "Request declined" toast message
- Haptic feedback: 3 quick taps
- Return to home screen or next request

### Accepted State (Animation)
```
On Accept button press:
├─ Button visual feedback: Scale down + up
├─ Car animation: Zooms in smoothly
├─ Entire card animates up and fades out
├─ Navigation to "Navigation to Pickup" screen
└─ Duration: 400ms
```

### Declined State (Animation)
```
On Decline button press:
├─ Button: Scale animation
├─ Card fades out to bottom
├─ Return to Home screen
└─ Duration: 250ms
```

### Card Design Details
```
Request Card Container:
├─ Background: White (#FFFFFF)
├─ Border radius: 24px (top corners), 0 (bottom - in modal style)
├─ Shadow: 2xl (elevated)
├─ Padding: 24px
├─ Max width: 90% of screen
├─ Centered on screen
├─ Safe area respected

Card States:
├─ Normal: Soft shadow
├─ Normal+5s: Red glowing border (2px solid #EF4444)
├─ Accepted: Glow animation, scale down
└─ Declined: Fade out
```

### Accessibility
- Screen reader: "Incoming ride request for X distance to Y address, estimated fare Z SR, expires in 15 seconds"
- Keyboard: Accept (Enter), Decline (Escape)
- High contrast: Border visible in all modes
- Focus: Accept button has focus by default (haptic feedback)

### Sound Effects
- Beep beep: 200ms delay after modal appears, 100ms duration per beep, 2 beeps
- Continues to beep every 3 seconds until action taken (max 5 beeps)
- Mute if driver has muted notifications

---

## 4. Navigation to Pickup Screen

### Design
- Full-screen map primary content
- Floating UI elements
- Safe area handling

### Layout
```
Full viewport: Google Maps / Apple Maps
├─ Top section: Floating trip info
├─ Center: Map with route
├─ Right side: Floating action button
└─ Bottom: Passenger info card
```

### Content

#### Top Info Bar (Floating, Top-Right Area)
```
Rounded rectangle card:
├─ ETA to pickup: "4 min" (20px, bold, blue)
├─ Distance to pickup: "2.1 km" (14px, gray)
├─ Button: "Call passenger" (small, blue text)
└─ Shadow: soft-md

Position: Top-right with safe area padding
```

#### Map Content
- Current driver location (animated car icon)
- Pickup location (blue pin)
- Route from driver to pickup (blue polyline)
- Passenger location indicator
- Pan/zoom controls (standard Google Maps)

#### Passenger Info Card (Bottom Sheet)
```
Height: 160px (expandable)
├─ Handle bar (top, 4px × 40px)
├─ Passenger photo (48px circular, left side)
├─ Name + rating (right of photo)
├─ Passenger phone number (clickable)
├─ Pickup address (18px, bold, left)
├─ Pickup details (address, apt number, etc.)
├─ Action buttons:
│  ├─ Call button (green, 48px)
│  └─ Message button (blue, 48px)
└─ Swipe up to expand full info

Background: White, radius 24px (top corners)
Shadow: xl, positioned below map
```

#### Floating Action Buttons (Right Side)
```
Vertical stack, positioned middle-right:
├─ Center map on driver (pin icon)
├─ Navigation options (menu icon)
└─ Show turn-by-turn guidance (arrow icon)

Each: 56px FAB, shadow-md, blue background
```

#### Top Action Bar (Top-Left)
```
Horizontal stack:
├─ Call button (phone icon, white on green, 48px)
├─ Message button (chat icon, white on blue, 48px)
└─ More options (3-dot menu, outlined, 48px)
```

#### Safe Navigation Mode
- Large touch targets only (minimum 56px)
- Simplified interface (hide unnecessary UI)
- Auto-hide status bar after 3s inactivity
- Emergency button always visible

---

## 5. Trip Flow Screens

### 5A. Arrived at Pickup Screen

```
Same map layout as navigation:
├─ Status badge: "تم الوصول" (Arrived) - top left
├─ Passenger notification: "السائق وصل"
├─ Start Trip button enabled (bottom)
└─ Auto-cancel timer: 5 minutes (warning at 2 min)

Bottom sheet content:
├─ "السائق وصل" (Driver has arrived)
├─ Address confirmation
├─ Call/Message buttons
├─ "ابدأ الرحلة" (Start Trip) button - 56px, green
└─ "إلغاء الرحلة" (Cancel Trip) - red outline
```

### 5B. Trip Started / In Progress

```
Map layout:
├─ Pickup and destination both shown
├─ Route highlighted
├─ Real-time updates on movement
└─ Turn-by-turn navigation (if enabled)

Top Status Bar:
├─ Current street name
├─ Distance to next turn
├─ ETA to destination
└─ Current speed (optional)

Bottom Sheet:
├─ "الرحلة جاري انجازها" (Trip in progress)
├─ Destination address
├─ ETA countdown
├─ Call/Message buttons
├─ Share trip link
└─ Emergency button (red, always accessible)

Safe Driving Mode:
├─ Simplified controls
├─ Large touch targets
├─ Auto-minimize UI during navigation
└─ One-tap emergency access
```

### 5C. Arrived at Destination

```
Map shows:
├─ Current location (destination)
├─ Route completed
└─ Destination marker highlighted

Status notification:
├─ "وصلت إلى الوجهة" (Arrived at destination)
├─ Time and distance traveled
└─ Fare calculation

Bottom sheet (Expanded):
├─ Destination address confirmation
├─ Trip summary:
│  ├─ Distance: X km
│  ├─ Duration: Y min
│  ├─ Fare: Z SR (calculated)
│  └─ Breakdown (base + distance + time)
│
├─ Action buttons:
│  ├─ "أنهِ الرحلة" (End Trip) - 56px, green, primary
│  ├─ "إلغاء" (Cancel)
│  └─ "انتظر" (Wait) - if passenger needs a moment
│
└─ Message to passenger:
   ├─ "وصلنا إلى الوجهة" notification sent
   └─ "شكراً على الرحلة" (Thank you for the ride)
```

### 5D. End Trip / Completed

```
After tapping "End Trip":
├─ Trip marked as completed
├─ Summary screen shows:
│  ├─ Final fare
│  ├─ Route map (static)
│  ├─ All details (pickup, destination, time, distance)
│  ├─ Passenger info + rating (if already rated)
│  ├─ Receipt generation
│  └─ Earnings added to today's total

Auto-actions:
├─ Notification sent to passenger
├─ Rating request sent to passenger
├─ Trip added to history
├─ Return to Home screen (ready for next request)

Option to:
├─ View receipt
├─ Share trip (with passenger)
├─ Report issue
└─ Contact support
```

---

## 6. Earnings & Analytics Dashboard

### Design
- Tab-based interface
- Charts and data visualization
- Scrollable content

### Layout
```
Top 10%: Tab bar (Today / Weekly / Monthly)
Middle 80%: Content area
Bottom 10%: Padding
```

### Content (See Passenger app for detailed specs)

#### Key Differences for Driver:
- More emphasis on earnings metrics
- Target goals / incentives display
- Comparison with previous periods
- Analytics on trip types and times
- Heat map of best earning zones (optional)

---

## 7. Driver Wallet Screen

### Design
- Scrollable content
- Transactions list

### Layout
```
Top 20%: Balance display
Middle 60%: Withdrawal options + history
Bottom 20%: Padding
```

### Content

#### Balance Section (Top)
```
Card style:
├─ Current balance: "1,250 ر.س" (24px, bold, white)
├─ Last withdrawal: "5 days ago"
├─ Available for withdrawal: "1,250 ر.س" (18px)
├─ On hold: "0 ر.س" (14px, gray)
└─ Background: Blue gradient, shadow-lg
```

#### Withdrawal Section
```
Action buttons:
├─ "سحب" (Withdraw) button - 56px, green
│  └─ On tap: Show withdrawal options:
│     ├─ Amount quick options: 100, 250, 500, 1000
│     ├─ Custom amount input
│     ├─ Bank account selection (pre-filled)
│     ├─ Estimated time: "Within 24 hours"
│     └─ Confirm button

Alternative:
├─ "تحويل بنكي" (Bank Transfer) button
└─ Same as above
```

#### Withdrawal History
```
List of past withdrawals:
├─ Each item shows:
│  ├─ Date + time
│  ├─ Amount: "500 ر.س"
│  ├─ Status badge:
│  │  ├─ "Completed" (green)
│  │  ├─ "Pending" (yellow)
│  │  └─ "Failed" (red)
│  ├─ Bank account (last 4 digits: ****1234)
│  └─ Tap to view details

├─ Details screen on tap:
│  ├─ Full details of transaction
│  ├─ Receipt
│  └─ Support contact if issue
```

---

## 8. Driver Profile & Settings

### Profile Section
```
├─ Profile photo + name
├─ Vehicle information
├─ Rating + reviews
├─ Documents status
├─ Verification badge (if approved)
└─ Edit profile button
```

### Settings
```
├─ Notifications (toggle for each type)
├─ Sound and haptics
├─ Language selection
├─ About app
├─ Terms and conditions
├─ Privacy policy
├─ Support & FAQ
├─ Emergency contacts
└─ Logout
```
