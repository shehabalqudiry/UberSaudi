# UberSaudi Component Library

## Core Components

### 1. Buttons

#### Primary Button
- Background: `#0EA5E9`
- Text Color: `#FFFFFF`
- Height: 48-56px
- Border Radius: 16px
- Font: 16px, Medium weight
- Padding: 0 24px
- Shadow: Soft MD
- Hover: Background to `#0284C7` with +15% brightness
- Active: Scale 0.98
- Disabled: Opacity 50%, cursor not-allowed

```tsx
<Button variant="primary" size="lg">
  Book a Ride
</Button>
```

#### Secondary Button
- Background: `#E0F2FE` (Primary Light)
- Text Color: `#0284C7`
- Border: 1px solid `#7DD3FC`
- Same sizing as Primary

#### Tertiary Button
- Background: Transparent
- Text Color: `#0EA5E9`
- Border: 1px solid `#0EA5E9`
- No shadow

#### Outline Button
- Background: Transparent
- Border: 2px solid `#D1D5DB`
- Text Color: `#374151`

#### Icon Button
- Size: 48px × 48px minimum
- Background: Transparent or `#F9FAFB`
- Icon Color: `#0EA5E9`

### 2. Input Fields

#### Text Input
- Height: 44px
- Border Radius: 12px
- Border: 1px solid `#E5E7EB`
- Padding: 12px 16px
- Font: 16px
- Background: `#FFFFFF`
- Focus: Border color `#0EA5E9`, shadow-md
- Placeholder: `#9CA3AF`

```tsx
<Input 
  placeholder="Destination" 
  type="text" 
  icon={MapPin}
/>
```

#### Search Input
- Same as Text Input but with search icon
- Auto-focus on mount
- Real-time suggestions below

#### Phone Input
- Country code selector
- Format automatically: +966 XX XXX XXXX
- Validation on blur

### 3. Cards

#### Ride Selection Card
- Border Radius: 16px
- Shadow: Soft MD
- Padding: 16px
- Border: 2px solid transparent
- Selected: Border color `#0EA5E9`, shadow-lg
- Hover: Shadow lg, transform translateY(-2px)

**Content:**
- Vehicle image (top)
- Ride type name (16px, bold)
- ETA badge (`#10B981`)
- Estimated fare (`#0EA5E9`, 18px, bold)
- Capacity indicator
- Transition: smooth 200ms

#### Driver Info Card
- Circular avatar (80px)
- Driver name (18px, bold)
- Rating (stars + number)
- Vehicle type, plate, color
- Call/Chat buttons
- Emergency button (red, outlined)

#### Saved Place Card
- Icon (home/briefcase)
- Place name
- Address truncated (2 lines)
- Delete action
- Tap to navigate

### 4. Modals & Sheets

#### Bottom Sheet
- Border Radius: 24px 24px 0 0
- Background: `#FFFFFF`
- Shadow: xl
- Handle bar: `#D1D5DB`, 4px × 40px
- Padding top: 16px
- Swipe to close animation
- Backdrop: `rgba(0, 0, 0, 0.4)`

#### Modal
- Border Radius: 20px
- Background: `#FFFFFF`
- Max width: 480px
- Centered on screen
- Padding: 24px
- Shadow: 2xl

### 5. Badges

#### Success Badge
- Background: `#D1FAE5`
- Text: `#059669`
- Border Radius: 8px
- Padding: 6px 12px
- Font: 12px, medium

#### Status Badges
- **Arriving**: Blue (`#0EA5E9`)
- **Arrived**: Green (`#10B981`)
- **In Progress**: Blue (`#0EA5E9`)
- **Completed**: Green (`#10B981`)
- **Cancelled**: Red (`#EF4444`)

### 6. Bottom Navigation

#### Mobile Bottom Nav
- Height: 64px (including safe area)
- Background: `#FFFFFF`
- Shadow: xl, top only
- Icons: 24px
- Labels: 12px, below icon
- Active: Color `#0EA5E9`
- Inactive: Color `#9CA3AF`
- Position: Fixed, z-index 50

### 7. Floating Action Button (FAB)

#### Primary FAB
- Size: 56px × 56px
- Background: `#0EA5E9`
- Shadow: lg
- Border Radius: 50%
- Icon: 24px, centered
- Ripple effect on press
- Safe area padding: 16px

#### FAB Variants
- **Primary**: Blue
- **Secondary**: Green
- **Accent**: Amber
- **Danger**: Red

### 8. Tabs

#### Tab Bar
- Background: `#F8FAFC`
- Height: 48px
- Active indicator: Bottom border, 3px, `#0EA5E9`
- Text: 14px, medium
- Active text: `#0284C7`
- Inactive text: `#6B7280`
- Indicator animation: smooth 250ms

### 9. Skeleton Loaders

#### Skeleton Element
- Background: `#E5E7EB`
- Animation: Shimmer effect (left to right)
- Duration: 2 seconds
- Border Radius: Same as target element

**Types:**
- Text line (full width, 12px height)
- Avatar (circular, 48px)
- Card (full width, 120px height)
- Map placeholder (full height)

### 10. Rating Component

#### Star Rating
- Star size: 40px
- Color active: `#F59E0B` (amber)
- Color inactive: `#D1D5DB`
- Tap targets: Minimum 48px
- Animation: Scale up on select (1.1x)

#### Quick Feedback Chips
- Options: "Great", "Good", "Okay", "Bad"
- Style: Rounded, outlined
- Selected: Filled, blue background
- Multi-select: No

### 11. Spinners & Loading

#### Loading Spinner
- Size: 40px × 40px
- Color: `#0EA5E9`
- Stroke width: 3px
- Duration: 1 second
- Opacity: 80%

#### Pulse Loading
- Background circle: `#0EA5E9` with 20% opacity
- Inner circle: `#0EA5E9`
- Multiple rings with staggered animation

### 12. Divider
- Color: `#E5E7EB`
- Height: 1px
- Margin: 16px 0
- Optional label centered

## Micro-interactions

### Button Press
- Scale: 0.96
- Duration: 100ms
- Easing: ease-out

### Card Hover
- Shadow: Increase to lg
- Transform: translateY(-4px)
- Duration: 250ms

### Input Focus
- Border color animation: 150ms
- Shadow glow effect
- Background: Slight white wash

### Bottom Sheet Entrance
- Slide up animation: 300ms
- Backdrop fade in: 250ms
- Easing: ease-out-sine

### Carousel Swipe
- Momentum scrolling
- Snap to item center
- Duration: 300ms
- Haptic feedback on snap

### Notification Toast
- Slide in from top: 200ms
- Auto-dismiss: 4 seconds
- Slide out: 200ms
- Swipe up to dismiss

## Accessibility

### Touch Targets
- Minimum: 48px × 48px
- Standard: 56px × 56px
- Padding between: 8px

### Focus States
- Visible outline: 2px solid `#0EA5E9`
- Outline offset: 2px
- Always visible, never hidden

### Color Contrast
- Text on primary: ≥ 4.5:1 ratio
- Text on backgrounds: ≥ 7:1 ratio
- Interactive elements: ≥ 3:1 ratio

### Labels & Descriptions
- All inputs have associated labels
- Error messages clearly linked to inputs
- Placeholder text is not a substitute for labels

### Keyboard Navigation
- Tab order logical and intuitive
- Tab focus trap in modals
- Escape closes modals
- Enter confirms actions

## Responsive Behavior

### Mobile (320px - 767px)
- Full-width components
- Bottom sheets preferred over modals
- Large touch targets
- Vertical scrolling
- Single column layouts

### Tablet (768px - 1023px)
- 70-90% viewport width
- Side navigation drawer
- 2-column grids
- Larger touch targets maintained

### Desktop (1024px+)
- Max width: 1280px
- Centered layouts
- Multi-column grids
- Standard cursor interactions
- Hover states

## Dark Mode

All components support dark mode with `[data-theme="dark"]` selector:
- Backgrounds: Inverted
- Text: High contrast on dark
- Shadows: More visible on dark
- Colors: Adjusted for WCAG compliance
