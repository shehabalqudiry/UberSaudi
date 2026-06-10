# Passenger App - Screen Designs & Specifications

## 1. Splash Screen

### Design
- Full viewport background: Linear gradient from `#0EA5E9` to `#0284C7`
- Animated logo (centered, 120px)
- Car animation: Drives across the bottom of screen (left to right) with motion blur
- Duration: 2.5 seconds then navigate to Onboarding

### Animation Sequence
```
0-500ms: Logo fade in + scale (0 → 1)
500-1500ms: Car drives across (easing: ease-in-out)
1500-2000ms: Logo pulses subtly
2000-2500ms: Fade out all elements
2500ms: Navigate to Onboarding
```

### Assets Needed
- Logo SVG (premium, minimalist)
- Car illustration (3D-style or flat, moving)
- Background gradient

---

## 2. Onboarding Screens

### Layout (All 3 Screens Same Structure)
```
Top: 60% - Large illustration
Middle: 30% - Text content
Bottom: 10% - Navigation
```

### Screen 1: "Book Instantly"
**Illustration:** Person in car with map

**Text:**
- Heading: "احجز راحلتك فوراً"
- Subheading: "اطلب سيارة في ثانية واحدة"
- Supporting text: "احصل على سيارة موثوقة في أي وقت وأي مكان"

**Navigation:**
- Skip button (outline, top right)
- Dot indicators (3 dots, 1st highlighted)
- Next button (primary blue)

### Screen 2: "Track Drivers Live"
**Illustration:** Live tracking map with driver location

**Text:**
- Heading: "تابع السائق مباشرة"
- Subheading: "معرفة موقع سيارتك في كل لحظة"
- Supporting text: "شوف أين الراحلة وكم تحتاج من الوقت"

### Screen 3: "Pay Safely"
**Illustration:** Payment methods icons

**Text:**
- Heading: "ادفع بأمان وسهولة"
- Subheading: "طرق دفع متعددة وآمنة"
- Supporting text: "مدى، تحويل بنكي، المحفظة الرقمية، وأكثر"

### Navigation
- Previous button (if not first)
- Skip button (if not last)
- Next/Get Started button

---

## 3. Login / Signup Screen

### Design
- Background: `#F8FAFC` with subtle radial gradient
- Status bar: Dark text on light background

### Layout
```
Top 30%: Logo + Title
Middle 60%: Form
Bottom 10%: Terms link
```

### Content

#### Header
- Logo (60px, centered)
- Heading: "أهلاً بك"
- Subheading: "ادخل رقم هاتفك للبدء"

#### Phone Input Form
- Label: "رقم الجوال" (RTL aligned)
- Input field with country code selector (+966)
- Placeholder: "50X XXX XXXX"
- Validation on blur
- Error state: Red border + error message

#### Action Button
- "التالي" (Next) button (primary, full width, height 56px)
- Disabled until valid phone entered
- Loading state with spinner

#### Alternative Sign In
- Divider text: "أو"
- Apple button (full width, 48px height)
- Google button (full width, 48px height)
- Buttons: Light gray background, center text

#### Footer
- Terms text (12px, gray): "بالمتابعة، أنت توافق على الشروط والأحكام"
- Link in accent color

---

## 4. OTP Verification Screen

### Design
- Same as login screen styling
- Status bar: Dark

### Layout
```
Top 30%: Title + Phone confirmation
Middle 50%: OTP input
Bottom 20%: Resend + Back button
```

### Content

#### Header
- Heading: "تحقق من رقمك"
- Phone confirmation: "+966 50X XXX XXXX" (change button)
- Subheading: "أدخل الرمز المرسل لـ"

#### OTP Input
- 6 input boxes (48px × 48px each)
- Auto-focus next box on number input
- Auto-submit when all 6 digits entered
- Alternatively: Manual "Verify" button below

#### Resend Section
- "لم تستقبل الرمز؟" (Didn't receive code?)
- Resend button (disabled with 60s countdown timer)
- Change phone button (tertiary link style)

#### Error Handling
- Invalid code: Shake animation + red border
- Expired code: Message + resend option

---

## 5. Home Screen

### Design
- Full-screen map background
- Status bar: Light content (white icons) on blue
- Safe area handled for notch

### Layout
```
Top 15%: Search bar + quick actions
Center 70%: Full-screen map
Bottom 15%: Bottom navigation
```

### Top Section - Fixed
```
Header Area:
├─ Location icon + current location name (top left)
├─ User avatar + notifications (top right)
└─ Search Destination input
   ├─ Icon: MapPin (left, RTL aligned)
   ├─ Placeholder: "إلى أين؟"
   ├─ Right icon: Star (saved places)
   └─ Border radius: 16px

Quick Actions (carousel below search):
├─ Schedule Ride (icon + text)
├─ Multi-stop (icon + text)
└─ Women Driver (icon + text)
```

### Map Section - Full Screen
```
- Google Maps / Apple Maps integration
- Current location blue dot
- Draggable to set custom location
- Shows pin at selected location

Overlays:
├─ Quick shortcuts (Home, Work) - semi-transparent cards
├─ Floating buttons (right side):
│  ├─ Center location (top)
│  └─ List view toggle (middle)
└─ Recent destinations - bottom sheet (swipeable)
```

### Recent Destinations (Bottom Sheet)
```
- Handle bar (top)
- Title: "الوجهات الأخيرة"
- List of destinations:
  ├─ Destination name
  ├─ Address
  ├─ Icon (shopping, work, etc.)
  ├─ Time of ride
  └─ Tap to select

- Scroll to see more
- Swipe down to collapse
```

### Bottom Navigation
- 5 tabs: Home, Rides, Profile, Wallet, Menu
- Active tab highlighted in blue
- Icons + labels

---

## 6. Destination Search Screen

### Design
- Full-screen modal/bottom sheet
- Safe area padding

### Layout
```
Top 10%: Search input + close
Middle 80%: Suggestions + recent
Bottom 10%: Padding for safe area
```

### Content

#### Search Bar
- Auto-focus on open
- Placeholder: "ابحث عن وجهة"
- Clear button (X) when text entered
- Search icon (left side, RTL)

#### Suggestions Section (Google Places Style)
```
Real-time as user types:
├─ Current location (if search empty)
├─ Recent searches (with clock icon)
├─ Saved places (with pin icon)
├─ Place suggestions (with distance)
├─ Category suggestions (Restaurants, Hotels, etc.)

Each item:
├─ Icon (left, RTL)
├─ Name (16px, bold)
├─ Address/details (14px, gray)
└─ Distance (if available, right aligned)
```

#### Action on Select
- Confirm selection
- Show on map
- Navigate to Ride Selection

---

## 7. Ride Selection Screen

### Design
- Map at top (50% viewport)
- Scrollable ride cards below
- Status bar: Dark content on blue

### Layout
```
Top 50%: Map with route preview
Bottom 50%: Ride cards carousel
```

### Map Section
- From point (pickup)
- To point (destination)
- Route highlighted in blue
- Distance + estimated time

### Ride Cards

#### Card Structure (Vertical)
```
Each card is full-width with padding
├─ Vehicle Image (top, 140px height)
├─ Ride Type Name (18px, bold, primary blue)
├─ ETA Badge (green, small, rounded)
├─ Fare Amount (24px, bold, primary blue)
├─ Capacity Badge (X seats)
├─ "See details" link (optional)
└─ Border radius: 16px, shadow: soft-md

Selected state:
├─ Border: 3px solid #0EA5E9
├─ Shadow: soft-lg
└─ Background: slight blue wash
```

#### Ride Types (Left to Right)
1. **Economy** - Standard car, most affordable
   - Fare: Most affordable
   - Time: 5-8 min
   - Rating: 4.8

2. **Comfort** - Larger car, more comfortable
   - Fare: Moderate
   - Time: 6-9 min
   - Rating: 4.9

3. **XL** - SUV/Larger vehicle
   - Fare: Premium
   - Time: 7-10 min
   - Rating: 4.8

4. **Premium** - Luxury vehicle
   - Fare: High
   - Time: 8-12 min
   - Rating: 4.9

5. **Women Drivers** - Female driver option
   - Same pricing as Economy
   - Time: 8-12 min (usually longer wait)
   - Rating: 4.9

#### Horizontal Scroll
- Snap to center
- Bounce effect at edges
- Show next card partially

### Bottom Section
- Recommended ride highlighted (blue border)
- Safety info: "Licensed drivers verified"

---

## 8. Ride Confirmation Screen

### Design
- Background: `#F8FAFC`
- Header: Blue with white text
- Safe area padding

### Layout
```
Top 15%: Header
Middle 70%: Confirmation details
Bottom 15%: Action buttons
```

### Content

#### Header
- Close button (X) - top left
- Heading: "تأكيد الحجز"
- Selected ride type badge

#### Confirmation Details (Card Format)
```
Trip Summary Card:
├─ From: Pickup address (16px, bold)
├─ To: Destination address (16px, bold)
├─ Distance + Duration (14px, gray)
├─ Map preview (small, 200px height)
└─ Border radius: 16px

Fare Breakdown:
├─ Base fare: X SR (with icon)
├─ Surge multiplier: +Y% (if applicable, red)
├─ Promo discount: -Z SR (if applicable, green)
├─ Total: AMOUNT SR (24px, bold, blue)

Payment Method:
├─ Selected method icon + name
├─ "Change" button (link style)
└─ Last 4 digits (if card)

Optional Sections:
├─ Promo code input (expandable)
├─ Ride notes (expandable, "Add special requests")
└─ Safety features (checkbox, "Share my trip")
```

#### Action Buttons (Bottom)
```
Sticky footer:
├─ Cancel button (outline, full width, 48px)
├─ Confirm button (primary, full width, 56px)
└─ Haptic feedback on press
```

#### Special Fields

##### Promo Code Input
- Collapsed by default
- Expands on tap
- Input field: "رمز ترويجي"
- Apply button
- Shows discount if valid

##### Ride Notes
- Text input (multiline)
- Placeholder: "أخبر السائق بأي طلبات خاصة"
- Max 140 characters

---

## 9. Searching Driver Screen

### Design
- Full-screen modal overlay
- Blurred background of previous screen
- Centered animated content

### Animation Sequence

#### Radar Pulse Effect
```
Concentric circles expanding outward:
├─ Circle 1: Scale 0 → 1 (0-1s, opacity 1 → 0)
├─ Circle 2: Delayed 0.4s
├─ Circle 3: Delayed 0.8s
└─ Loop infinitely until driver found
```

#### Content
```
Centered on screen:
├─ Title: "جاري البحث عن سائق"
├─ Pulse animation (animated circles)
├─ Estimated wait time (updates every 5s)
├─ Cancellation button (outline, below animation)
└─ Optional: "Leave feedback" toggle
```

#### Progress Indicators
- Circular progress ring (50px)
- Rotate animation (360° in 2s)
- Color: `#0EA5E9`
- Inner icon: Car or magnifying glass

#### Timeout Handling
- After 30s: Show message "جاري البحث... احد السائقين سيوافق قريباً"
- After 60s: Option to extend search or cancel

---

## 10. Driver Found Screen

### Design
- Full screen with map at top
- Driver info card at bottom
- Status bar: Light content on blue

### Layout
```
Top 60%: Map with route + driver location
Bottom 40%: Driver info + actions
```

### Map Section
- Shows pickup location (blue pin)
- Shows driver location (car icon, blue)
- Shows route from driver to pickup
- ETA to pickup (badge, top right)

### Driver Info Card (Bottom Sheet)
```
├─ Driver photo (circular, 80px, left side)
├─ Driver name (18px, bold)
├─ Rating (stars + number)
├─ Vehicle info:
│  ├─ Type (e.g., "Toyota Camry")
│  ├─ Color (e.g., "Silver")
│  └─ License plate: "ABC 1234"
│
├─ Actions row:
│  ├─ Call button (green, icon: phone, 48px)
│  ├─ Message button (blue, icon: chat, 48px)
│  └─ Info button (gray, icon: info, 48px)
│
├─ Pickup address (18px, bold)
├─ Destination preview
└─ "Driver is on the way"
```

### Micro-interactions
- New message notification: Badge on chat button
- Driver location updates: Smooth animation
- ETA updates: Fade in/out transition

---

## 11. Live Ride Tracking Screen

### Design
- Full-screen map
- Floating UI elements overlay
- Safe area handling

### Layout
```
Full viewport: Map with overlays
Top section: Floating header info
Bottom section: Floating action buttons + driver info
Sides: Floating emergency button
```

### Map Content
- Driver location (moving car icon, animated)
- Current location (blue dot)
- Destination (pin, red or destination color)
- Route (blue line, updated in real-time)
- Next turn information (optional)

### Top Floating Bar
```
Position: Top-left, below status bar
├─ Destination name (16px, bold)
├─ Distance remaining (14px, gray)
├─ ETA countdown (16px, bold, blue)
└─ Background: White, shadow: md, rounded corners
```

### Driver Info Card (Bottom)
```
Position: Bottom, swipeable up
├─ Driver photo (48px)
├─ Driver name + rating
├─ Vehicle details (color, plate)
├─ Current status: "عائد إليك" / "في الطريق" / "قريباً"
└─ Contact buttons:
   ├─ Call (green)
   └─ Message (blue)
```

### Action Buttons (Top Right)
```
Vertical stack with FAB-like styling:
├─ Center location (blue, transparent background)
├─ Navigation menu (gray, toggle turn-by-turn)
└─ Options (gray, share trip, feedback)
```

### Emergency Button (Right Side)
```
- Position: Middle-right edge
- Style: Red, semi-transparent background, white icon
- Icon: SOS or emergency symbol
- On tap: Emergency menu (call police, emergency contact, etc.)
```

### Safety Features
```
Bottom-left corner:
├─ Share trip button (with number of shares)
├─ Disable notifications toggle
└─ Trip feedback (during ride)
```

### Micro-interactions
- Driver location smooth animation (not jump)
- ETA updates fade in
- Message notification: Toast at top
- Swipe up on driver card: Expand full contact options

---

## 12. Payment Screen

### Design
- Bottom sheet modal overlay
- Background: Blurred previous screen

### Layout
```
Top 15%: Payment method
Middle 70%: Fare breakdown + options
Bottom 15%: Pay button
```

### Content

#### Payment Method Selection
```
Circular selection carousel:
├─ Mada card (icon + text)
├─ Visa/Mastercard (icon + text)
├─ Apple Pay (icon + text)
├─ Wallet balance (icon + text)
└─ Cash (icon + text)

Selected method: Blue border, shadow-md
```

#### Fare Breakdown
```
Styled as receipt:
├─ Base fare: X SR
├─ Surge pricing (if applicable): +Y%
├─ Promotions (if applicable): -Z SR
├─ Discount code: -W SR
├─ ---Divider---
├─ Total: AMOUNT SR (18px, bold, primary blue)
└─ Taxes included notice (12px, gray)
```

#### Additional Options
```
Expand/collapse sections:
├─ Add tip:
│  ├─ Quick amounts: 5%, 10%, 15%
│  ├─ Custom amount input
│  └─ Live total update
│
├─ Promo code:
│  ├─ Apply code button
│  ├─ Show applied code
│  └─ Show savings
│
└─ Payment details:
   ├─ Receipt available
   └─ Estimate download
```

#### Payment Button
```
- Full width, 56px height
- Primary blue
- Text: "ادفع X SR" (Pay X SR)
- Loading state: Spinner + "جاري المعالجة..."
- On success: Confirmation toast
```

---

## 13. Rating Screen

### Design
- Full-screen modal
- Safe area padding
- Subtle animations

### Layout
```
Top 30%: Driver info + star rating
Middle 40%: Quick feedback options
Bottom 30%: Optional fields + submit
```

### Content

#### Header
- Driver photo (48px circular)
- Driver name + "Thanks for riding"
- Heading: "كيف كانت التجربة؟"

#### Star Rating
```
5 stars, 48px each:
├─ Tap to select (1-5)
├─ Selected: Gold (#F59E0B)
├─ Unselected: Gray (#D1D5DB)
├─ Scale animation on select (1 → 1.2 → 1)
└─ Haptic feedback on select
```

#### Quick Feedback Chips
```
Multi-select (optional):
├─ "Great ride" (if rating ≥ 4)
├─ "Good driver" (all ratings)
├─ "Clean car" (all ratings)
├─ "Safe driving" (all ratings)
├─ "Friendly" (all ratings)
├─ "Could improve" (if rating ≤ 3)

Style:
├─ Pill-shaped, 36px height
├─ Selected: Primary blue background, white text
├─ Unselected: Gray border, dark text
└─ Multiple selection allowed
```

#### Optional Text Review
```
Text input (expandable):
├─ Placeholder: "تفاصيل إضافية..." (optional)
├─ Max 280 characters
├─ Counter: "X/280"
└─ Show/hide keyboard smoothly
```

#### Tip Option
```
If rating ≥ 4:
├─ Heading: "أضف بقشيش" (Add tip)
├─ Quick amounts: 2 SR, 5 SR, 10 SR
├─ Custom input
└─ "في المرة القادمة" skip link (blue)
```

#### Submit Section
```
Bottom buttons:
├─ Skip button (outline, left)
├─ Submit button (primary, right)
└─ Both 48px height, equal width

After submit:
├─ "شكراً لتقييمك" toast
├─ Auto-navigate to home after 1.5s
└─ Or tap to go to home
```

---

## 14. Earnings Screen (Driver App)

### Dashboard Overview
```
Top section:
├─ Online/Offline status toggle (large switch)
├─ Current session info:
│  ├─ Time online (HH:MM)
│  ├─ Trips completed
│  └─ Current earning
│
└─ Quick action buttons:
   ├─ Wallet
   ├─ Settings
   └─ Support

Main content:
├─ Tab bar: Today / Weekly / Monthly
└─ Content changes based on selected tab
```

### Today Tab
```
├─ Earnings summary card:
│  ├─ Total earned today: AMOUNT SR (24px, bold, blue)
│  ├─ Trips: X
│  ├─ Average per trip: Y SR
│  └─ Online time: Z hours
│
├─ Chart (optional):
│  └─ Line chart showing hourly earnings
│
└─ Trip history:
   ├─ List of all trips from today (newest first)
   ├─ Each item:
   │  ├─ Time: "14:30"
   │  ├─ Duration: "22 min"
   │  ├─ From → To
   │  ├─ Passenger rating: ★4.9
   │  ├─ Amount: "25 SR"
   │  └─ Tap to expand details
   └─ Swipe to reveal more details
```

### Weekly Tab
```
├─ Summary card:
│  ├─ Total earned this week: AMOUNT SR (24px, bold)
│  ├─ Trips: X
│  ├─ Average per day: Y SR
│  └─ Comparison with last week: +5% or -3%
│
├─ Bar chart:
│  ├─ X-axis: Days (Sun-Sat)
│  ├─ Y-axis: Earnings
│  ├─ Bars colored by day
│  └─ On tap: Show exact amount
│
└─ Best day indicator: "أفضل يوم: السبت (45 ر.س)"
```

### Monthly Tab
```
├─ Summary card:
│  ├─ Total earned this month: AMOUNT SR (24px, bold)
│  ├─ Trips: X
│  ├─ Average per day: Y SR
│  └─ Comparison with last month: +10% or -2%
│
├─ Line chart:
│  ├─ Shows trend across 30 days
│  ├─ Tooltip on hover: Date + amount
│  └─ Smooth animation on load
│
└─ Statistics:
   ├─ Highest earning day: "X SR"
   ├─ Lowest earning day: "Y SR"
   └─ Completion rate: "98%"
```

### Trip Details (Expandable)
```
On tap/expand:
├─ Time: "14:30 - 14:52"
├─ Pickup location (with address)
├─ Destination (with address)
├─ Distance: "15.2 km"
├─ Fare breakdown:
│  ├─ Base: X SR
│  ├─ Distance: Y SR
│  ├─ Time: Z SR
│  ├─ Surge (if applicable): +W SR
│  └─ Total: AMOUNT SR
├─ Passenger rating: (stars + comment if left)
├─ Completion status: "Completed"
└─ View receipt option
```
