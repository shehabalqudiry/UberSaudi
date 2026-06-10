# UberSaudi - Premium Ride-Hailing Platform

**A comprehensive, enterprise-grade ride-hailing solution designed for Saudi Arabia**

---

## 📋 Project Overview

UberSaudi is a premium, modern ride-hailing platform designed to compete directly with Uber, Careem, and Jeeny in the Saudi Arabian market. The platform emphasizes luxury, trust, simplicity, and exceptional user experience with full Arabic-first support and RTL optimization.

### Core Values
- **Modern & Elegant**: Contemporary design with premium aesthetics
- **Intuitive & Friendly**: Easy-to-use interface for all users
- **Trustworthy & Secure**: Focus on user safety and data privacy
- **Fast & Reliable**: Optimized performance and uptime
- **Arabic-First**: Native Arabic experience, not English translated
- **Accessible**: Large touch targets, WCAG compliance, inclusive design

---

## 📁 Project Structure

```
UberSaudi/
├── design-system/                    # Core design system
│   ├── DESIGN-TOKENS.md              # Color palette, typography, spacing
│   ├── CSS-VARIABLES.css             # CSS custom properties
│   ├── COMPONENT-LIBRARY.md          # Component specs & guidelines
│   └── components/                   # Reusable components (code)
│
├── mobile-apps/
│   ├── PASSENGER-APP-SCREENS.md      # Passenger app design specs
│   ├── DRIVER-APP-SCREENS.md         # Driver app design specs
│   ├── passenger-app/                # Passenger app source code
│   │   ├── src/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── navigation/
│   │   ├── services/
│   │   ├── store/
│   │   ├── theme/
│   │   └── assets/
│   │
│   └── driver-app/                   # Driver app source code
│       └── (similar structure)
│
├── web-dashboards/
│   ├── ADMIN-DASHBOARD-DESIGN.md     # Admin dashboard specs
│   ├── SUPPORT-FLEET-DASHBOARD-DESIGN.md
│   ├── admin-dashboard/              # Admin dashboard code
│   ├── support-dashboard/            # Support dashboard code
│   └── fleet-dashboard/              # Fleet management code
│
├── docs/
│   ├── USER-FLOWS.md                 # Complete user flows & journeys
│   ├── MICRO-INTERACTIONS.md         # Animation & micro-interaction specs
│   ├── IMPLEMENTATION-GUIDE.md       # Code examples & best practices
│   ├── ARCHITECTURE.md               # System architecture
│   ├── API-SPECIFICATION.md          # REST API endpoints
│   └── DEPLOYMENT.md                 # Deployment & DevOps
│
├── backend/                          # Backend services
│   ├── api/
│   ├── services/
│   ├── models/
│   ├── database/
│   └── ...
│
└── README.md                         # This file
```

---

## 🎨 Design System Overview

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary Blue | `#0EA5E9` | Main actions, primary elements |
| Primary Dark | `#0284C7` | Hover states, darker accents |
| Success Green | `#10B981` | Success states, confirmations |
| Accent Amber | `#F59E0B` | Warnings, highlights |
| Error Red | `#EF4444` | Errors, cancellations |
| Background | `#F8FAFC` | Main background |
| Dark Background | `#0F172A` | Dark mode background |

### Typography

- **Font Family**: Cairo, IBM Plex Sans Arabic, DIN Next Arabic
- **Font Sizes**: 11px - 48px (7 scales)
- **Font Weights**: 300 (Light) - 700 (Bold)
- **Line Heights**: Optimized for Arabic text

### Spacing Scale (8px base)
- xs: 4px
- sm: 8px
- md: 12px
- lg: 16px
- xl: 20px
- 2xl: 24px
- 3xl: 32px
- 4xl: 40px
- 5xl: 48px
- 6xl: 56px

### Border Radius
- xs: 4px | sm: 8px | md: 12px | lg: 16px | xl: 20px | 2xl: 24px | full: 50%

### Shadows
- Standard shadows (sm, base, md, lg, xl, 2xl)
- Premium soft shadows (soft-md, soft-lg, soft-xl)
- All optimized for premium aesthetic

### Motion
- **Durations**: 150ms (fast), 250ms (base), 350ms (slow), 500ms (slower)
- **Easing**: Predefined functions (ease-in, ease-out, ease-in-out, ease-out-sine, ease-out-elastic)
- **Philosophy**: Purpose-driven, responsive, performant, accessible

---

## 📱 Mobile Applications

### Passenger App

**Platforms**: iOS (13+) & Android (7+)  
**Framework**: React Native / Flutter  
**Key Features**:

1. **Splash & Onboarding** - Premium launch experience, 3-screen onboarding
2. **Authentication** - Phone OTP, Apple/Google Sign-In
3. **Home Screen** - Full-screen map, smart search, saved places
4. **Ride Booking** - Smart destination search, ride selection (5 types), confirmation
5. **Live Tracking** - Real-time driver location, ETA, route visualization
6. **In-Ride Experience** - Chat, call driver, emergency features
7. **Payment** - Multiple payment methods, tips, receipts
8. **Rating & Feedback** - 5-star ratings, quick feedback chips
9. **Ride History** - Complete trip details, re-book options
10. **Profile & Preferences** - Account settings, saved places, payment methods

**Key Screens**: 14+ screens with detailed specifications

---

### Driver App

**Platforms**: iOS (13+) & Android (7+)  
**Framework**: React Native / Flutter  
**Key Features**:

1. **Onboarding & Verification** - Multi-step registration, document upload, background checks
2. **Driver Home** - Online/Offline toggle (critical), earnings summary
3. **Incoming Request** - ⭐ **Signature Experience**: 3D animated car entry, countdown timer, glowing animations
4. **Navigation** - Integrated turn-by-turn navigation, passenger contact
5. **Trip Management** - Pickup confirmation, trip progress, end trip
6. **Earnings Dashboard** - Daily/Weekly/Monthly analytics, detailed breakdown
7. **Wallet Management** - Balance, withdrawal, bank transfers
8. **Profile & Settings** - Account info, documents, earnings preferences

**Signature Feature - Incoming Request Animation**:
- Screen background blurs
- 3D car animates from right side (RTL) with bounce effect
- Fare amount glows with pulse animation
- 15-second countdown timer with urgency escalation
- Haptic feedback throughout
- Total animation duration: 1.2 seconds
- Sound effect: Double beep

---

## 🖥️ Web Dashboards

### 1. Admin Dashboard

**URL**: `admin.ubersaudi.com`  
**Users**: Platform administrators, operations teams  
**Framework**: React / Next.js  

**Key Sections**:
- **Overview Dashboard** - Real-time KPIs, live map, active rides
- **Driver Management** - Verification, documents, suspension controls
- **Passenger Management** - User profiles, ride history, account actions
- **Ride Monitoring** - Live tracking, route visualization
- **Pricing Engine** - Dynamic pricing, surge rules, peak hours, promotions
- **Support Tickets** - Ticket queue, resolution tracking
- **Analytics & Reports** - Revenue, user metrics, performance data

**Key Features**:
- Real-time data updates
- Live map with driver/ride visualization
- Comprehensive filtering and search
- Bulk actions for efficiency
- Export to CSV/PDF
- Dark mode support

---

### 2. Support Dashboard

**URL**: `support.ubersaudi.com`  
**Users**: Customer support representatives  
**Framework**: React / Next.js  

**Key Sections**:
- **Ticket Queue** - Prioritized by urgency, with smart filters
- **Customer Directory** - Complete customer profiles and history
- **Knowledge Base** - FAQ, help articles, troubleshooting guides
- **Agent Performance** - Stats, metrics, satisfaction ratings
- **Reports** - Support metrics, trends, insights

**Key Features**:
- Real-time ticket notifications
- Template responses for quick replies
- Refund processing tools
- Customer satisfaction tracking
- Multi-language support (Arabic/English)

---

### 3. Fleet Management Dashboard

**URL**: `fleet.ubersaudi.com`  
**Users**: Fleet operators, corporate accounts  
**Framework**: React / Next.js  

**Key Sections**:
- **Fleet Overview** - Fleet size, utilization, profitability
- **Vehicle Management** - Inventory, maintenance tracking, cost analysis
- **Driver Management** - Fleet drivers, performance metrics
- **Maintenance Scheduling** - Preventive maintenance, service history
- **Financial Analytics** - Revenue, costs, ROI calculations
- **Reports** - Fleet utilization, performance trends

**Key Features**:
- Fleet-wide analytics
- Maintenance automation
- Cost optimization insights
- Multi-vehicle tracking
- Financial reporting

---

## 📊 User Flows

The project includes comprehensive user flows for:

### Passenger Journey
- Onboarding → Authentication → Home → Search → Selection → Confirmation → Finding Driver → Live Tracking → Payment → Rating

### Driver Journey
- Onboarding → Verification → Home → Incoming Request (Signature) → Pickup → Navigation → Trip Completion → Earnings

### Admin Operations
- Dashboard Overview → Real-time Monitoring → Issue Management → Analytics

### Support Workflow
- Ticket Reception → Triage → Resolution → Follow-up

Complete flows documented in [USER-FLOWS.md](docs/USER-FLOWS.md)

---

## ✨ Micro-Interactions & Animations

### Button Interactions
- **Press**: Scale 0.96, opacity 95%, 60ms duration
- **Hover**: Shadow increase, color shift, 150ms transition
- **Loading**: Spinner animation, 1s spin cycle
- **Success**: Checkmark appearance, pulse effect, green color

### Bottom Sheet
- **Entrance**: Slide up 300ms, backdrop fade 250ms
- **Swipe Dismiss**: Follow finger, snap close at 30% threshold
- **Expansion**: Smooth height animation with momentum

### Notification Toasts
- **Entrance**: Slide from top 200ms
- **Exit**: Slide out 200ms after 4 second display
- **Swipe to dismiss**: Touch gestures supported

### Map Interactions
- **Driver Location**: Smooth animation (not jump), 3s between updates
- **Zoom**: 300ms per zoom level with ease-out easing
- **Pan**: Momentum-based scrolling with friction

### Skeleton Loading
- **Shimmer Effect**: 2-second animation, left to right
- **Used for**: Text, avatars, cards, maps

### Incoming Request (Driver App)
- **Phase 1**: Blur background (200ms)
- **Phase 2**: Car entry from right (600ms), scale 0.8 → 1.0
- **Phase 3**: Bounce settle (400ms), haptic feedback
- **Phase 4**: Continuous fare pulse and timer countdown

Complete micro-interaction specifications in [MICRO-INTERACTIONS.md](docs/MICRO-INTERACTIONS.md)

---

## 🔑 Key Features

### Passenger Features
✅ One-tap ride booking  
✅ Real-time driver tracking  
✅ Multiple ride types (Economy, Comfort, XL, Premium, Women Drivers)  
✅ Scheduled rides  
✅ Multi-stop rides  
✅ Emergency features  
✅ Ride sharing/Link sharing  
✅ Multiple payment methods (Mada, Visa, Apple Pay, Wallet, Cash)  
✅ Promotions and coupons  
✅ Ride history and receipts  
✅ Dark mode support  
✅ Full Arabic RTL support  

### Driver Features
✅ Easy onboarding with document verification  
✅ Signature incoming request experience  
✅ Optimized navigation  
✅ Real-time earnings tracking  
✅ Flexible scheduling  
✅ Safety tools  
✅ Withdrawal to bank account  
✅ Performance analytics  
✅ In-app support  

### Platform Features
✅ AI-powered driver matching  
✅ Dynamic surge pricing  
✅ Demand-based pricing optimization  
✅ Corporate/B2B accounts  
✅ Subscription plans  
✅ Fleet management tools  
✅ Real-time support ticketing  
✅ Advanced analytics and reporting  
✅ Multi-language support (Arabic/English)  
✅ High-availability architecture  

---

## 🛠️ Technology Stack

### Mobile Apps
- **Framework**: React Native (Expo) or Flutter
- **State Management**: Redux or Riverpod
- **Maps**: Google Maps / Apple Maps SDK
- **Payment**: Stripe, 2Checkout (for local payment processors)
- **Analytics**: Firebase or Mixpanel
- **Crash Reporting**: Sentry

### Web Dashboards
- **Framework**: Next.js (React)
- **UI Library**: Styled Components or Tailwind CSS
- **State Management**: Redux or Zustand
- **Data Visualization**: Chart.js or Recharts
- **Tables**: TanStack Table (React Table)
- **Real-time**: WebSockets or Pusher

### Backend
- **Language**: Node.js (Express/NestJS) or Python (Django/FastAPI)
- **Database**: PostgreSQL (primary), Redis (caching)
- **Message Queue**: RabbitMQ or Apache Kafka
- **Search**: Elasticsearch
- **Maps API**: Google Maps Platform
- **Payment Gateway**: Stripe API
- **File Storage**: AWS S3 or similar

### Infrastructure
- **Hosting**: AWS / Google Cloud / Azure
- **Containerization**: Docker & Kubernetes
- **CI/CD**: GitHub Actions / GitLab CI
- **Monitoring**: DataDog / New Relic
- **CDN**: CloudFront or similar

---

## 📐 Component Library

Core components documented:

| Component | Variants | States |
|-----------|----------|--------|
| Button | Primary, Secondary, Tertiary, Outline | Hover, Active, Disabled, Loading |
| Input | Text, Search, Phone | Focus, Error, Disabled |
| Card | Standard, Elevated, Interactive | Hover, Selected |
| Bottom Sheet | Expandable, Dismissible | Open, Collapsed, Dismissing |
| Badge | Success, Error, Warning, Info | Various colors |
| Tabs | Horizontal | Active, Inactive |
| FAB | Multiple sizes/colors | Hover, Active |
| Rating | 5-star, Interactive | Rated, Unrated |

See [COMPONENT-LIBRARY.md](design-system/COMPONENT-LIBRARY.md) for complete specs.

---

## 🌍 Localization & RTL

### Language Support
- **Primary**: Arabic (العربية)
- **Secondary**: English
- **Framework**: i18n with RTL support

### RTL Implementation
- CSS RTL variables
- Logical properties (start/end instead of left/right)
- RTL-aware components
- Mirrored icons and imagery
- Right-to-left text direction in HTML

### Cultural Adaptation
- Islamic prayer times integration (optional)
- Saudi-specific holidays
- Local payment methods emphasis
- Saudi Arabic terminology (not Egyptian, etc.)

---

## 📈 Performance Targets

### Mobile App
- **App Size**: < 80MB (passenger), < 70MB (driver)
- **Startup Time**: < 2 seconds
- **Map Loading**: < 3 seconds
- **API Response**: < 500ms (p95)
- **Frame Rate**: 60 FPS (smooth animations)
- **Battery Impact**: < 15% per hour of usage

### Web Dashboard
- **Page Load**: < 2 seconds (FCP)
- **Time to Interactive**: < 3 seconds
- **Lighthouse Score**: > 90
- **Core Web Vitals**: All green
- **API Response**: < 200ms (p95)

### Backend
- **Uptime**: 99.95%
- **API Latency**: < 100ms (p95)
- **Database Query**: < 50ms (p95)
- **Concurrent Users**: 100,000+
- **Transactions Per Second**: 10,000+

---

## 🔐 Security & Compliance

### Data Protection
- ✅ End-to-end encryption for sensitive data
- ✅ HTTPS/TLS everywhere
- ✅ PCI-DSS compliance for payments
- ✅ GDPR-compliant data handling
- ✅ SOC 2 Type II certified backend
- ✅ Regular security audits

### User Safety
- ✅ Background verification for drivers
- ✅ In-trip emergency features
- ✅ Ride sharing/Link sharing safety
- ✅ Driver ratings and reviews
- ✅ Incident reporting system
- ✅ Insurance coverage verification

### Payment Security
- ✅ PCI-DSS Level 1 compliance
- ✅ Tokenized payment storage
- ✅ Fraud detection system
- ✅ Multi-layer encryption
- ✅ Regular penetration testing

---

## 📱 Accessibility

### WCAG 2.1 AA Compliance
- ✅ Minimum touch target size: 48px × 48px
- ✅ Color contrast ratio: 7:1 for text
- ✅ Keyboard navigation support
- ✅ Screen reader compatibility
- ✅ Focus indicators always visible
- ✅ Respects `prefers-reduced-motion` setting
- ✅ Alternative text for images
- ✅ Captions for video

### Arabic-Specific
- ✅ RTL text direction
- ✅ Arabic numeral support
- ✅ Proper date formatting
- ✅ Currency display (SAR ر.س)
- ✅ Arabic typography optimization

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ or Python 3.9+
- Git
- Docker & Docker Compose
- xcode-select (macOS) or Android Studio (for mobile)

### Installation

```bash
# Clone the repository
git clone https://github.com/ubersaudi/ubersaudi.git
cd ubersaudi

# Install dependencies
npm install  # or your package manager

# Setup environment variables
cp .env.example .env.local

# Start development server
npm run dev
```

### Development

```bash
# Mobile apps
cd mobile-apps/passenger-app
npm start

cd mobile-apps/driver-app
npm start

# Web dashboards
cd web-dashboards/admin-dashboard
npm run dev

# Backend
cd backend
npm run dev
```

### Building

```bash
# Mobile apps
npm run build:ios
npm run build:android

# Web dashboards
npm run build

# Docker
docker-compose build
docker-compose up
```

---

## 📚 Documentation

| Document | Purpose |
|----------|---------|
| [DESIGN-TOKENS.md](design-system/DESIGN-TOKENS.md) | Color, typography, spacing, shadows |
| [COMPONENT-LIBRARY.md](design-system/COMPONENT-LIBRARY.md) | Component specs and guidelines |
| [USER-FLOWS.md](docs/USER-FLOWS.md) | Complete user journeys |
| [MICRO-INTERACTIONS.md](docs/MICRO-INTERACTIONS.md) | Animation and motion design |
| [IMPLEMENTATION-GUIDE.md](docs/IMPLEMENTATION-GUIDE.md) | Code examples and best practices |
| [PASSENGER-APP-SCREENS.md](mobile-apps/PASSENGER-APP-SCREENS.md) | Detailed passenger app design |
| [DRIVER-APP-SCREENS.md](mobile-apps/DRIVER-APP-SCREENS.md) | Detailed driver app design |
| [ADMIN-DASHBOARD-DESIGN.md](web-dashboards/ADMIN-DASHBOARD-DESIGN.md) | Admin dashboard specifications |

---

## 🤝 Contributing

1. Follow the design system guidelines
2. Use the established component library
3. Maintain RTL compatibility
4. Test accessibility (WCAG 2.1 AA)
5. Write meaningful commit messages
6. Submit PRs with detailed descriptions

---

## 📄 License

UberSaudi - Enterprise Ride-Hailing Platform  
© 2024 All rights reserved.

---

## 👥 Team

**Design & Product**: UX Research, Product Management, Design  
**Engineering**: Frontend (Mobile & Web), Backend, DevOps  
**Operations**: Support, Marketing, Legal Compliance  

---

## 📞 Support

- **Documentation**: See `/docs` folder
- **Issues**: GitHub Issues
- **Email**: support@ubersaudi.com
- **Status**: status.ubersaudi.com

---

## 🎯 Roadmap

### Phase 1 (MVP)
- Passenger app (iOS & Android)
- Driver app (iOS & Android)
- Admin dashboard (basic operations)
- Payment integration

### Phase 2
- Support dashboard
- Advanced analytics
- Corporate accounts
- Subscription plans

### Phase 3
- Fleet management dashboard
- AI-powered features
- Advanced safety tools
- Multi-city expansion

### Phase 4
- International expansion
- Advanced features
- Partner ecosystem
- Autonomous ride integration (future)

---

**Made with ❤️ in Saudi Arabia**

*Last Updated: June 2026*
