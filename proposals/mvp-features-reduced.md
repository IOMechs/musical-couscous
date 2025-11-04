# EventInsight MVP - Features & Cost Analysis (REDUCED BUDGET)

## Overview

This document outlines the **cost-optimized** Minimum Viable Product (MVP) features, development timeline, and cost estimates for EventInsight platform.

**Developer Rate**: $30/hour (minimum acceptable)
**Target Completion**: 17-18 weeks
**Platform**: Mobile App (React Native - iOS, with Android ready for Phase 2) + Web Admin (React)

**Budget Optimization**: This version reduces costs by ~$10,200 (13%) while maintaining all core functionality and competitive advantages.

---

## Feature Categories

### 1. Authentication & User Management

#### Features
- User registration (email/password only)
- User profile management
- Password recovery
- Session management
- Role-based access (Admin, Attendee)

#### Technical Requirements
- JWT-based authentication
- Secure password hashing (bcrypt)
- Email verification

#### Changes from Original
- ❌ Removed: Social login (Apple Sign In, Google) - Can add post-MVP
- ✅ Kept: All core authentication features

#### Development Estimate
- Backend API: 40 hours
- Mobile App (React Native): 20 hours
- Web Admin: 20 hours
- Testing: 10 hours
- **Total**: 90 hours
- **Cost**: $2,700

**Savings**: $600

---

### 2. Event Management System

#### Features
- Create/edit/delete events
- Event details (name, description, date, time, location)
- Event categories (Creative, Beauty, Fashion, Food)
- Event status (draft, published, cancelled)
- Event thumbnail/cover images
- Venue location (address, GPS coordinates)

#### Technical Requirements
- RESTful API for CRUD operations
- Image upload and optimization
- Geocoding service integration (Google Maps API)

#### Changes from Original
- ❌ Removed: Event import from public URLs (Facebook, Meetup, generic scraper)
- ✅ Kept: Manual event creation with excellent UX
- **Rationale**: Web scrapers are fragile and require ongoing maintenance. Manual entry is sufficient for MVP.

#### Development Estimate
- Backend API: 70 hours
- Web Admin UI: 65 hours
- Mobile App display logic: 35 hours
- Testing: 20 hours
- **Total**: 210 hours
- **Cost**: $6,300

**Savings**: $1,800

---

### 3. Event Discovery & Map View

#### Features
- Interactive map showing events near user
- List view with filters
- Search by location, date, category
- Event detail page
- Distance calculation from user location
- Pull to refresh event listings

#### Technical Requirements
- react-native-maps (Google Maps integration)
- Geolocation services (React Native Geolocation API)
- Spatial database queries (PostGIS)
- Real-time location permissions

#### Changes from Original
- ❌ Removed: Map marker clustering for dense areas
- ✅ Kept: All core discovery features
- **Rationale**: Simple markers work fine for MVP. Clustering can be added when event density requires it.

#### Development Estimate
- Backend geospatial queries: 30 hours
- Mobile App map implementation: 45 hours
- Search and filter logic: 35 hours
- UI/UX design: 15 hours
- Testing: 20 hours
- **Total**: 145 hours
- **Cost**: $4,350

**Savings**: $450

---

### 4. Check-In System

#### Features
- QR code-based check-in
- Manual check-in (event organizer can mark attendees)
- Check-in verification
- Attendee list (visible to organizers)
- Check-in timestamp
- Check-in status indicator

#### Technical Requirements
- QR code generation and scanning
- Real-time check-in status updates
- WebSocket or push notifications

#### Changes from Original
- ❌ Removed: Location verification (geofencing)
- ✅ Kept: QR code check-in (primary method)
- **Rationale**: GPS is unreliable indoors. QR codes are more reliable and controlled by organizers.

#### Development Estimate
- Backend API: 35 hours
- Mobile App QR scanner: 28 hours
- Web Admin check-in management: 30 hours
- Testing: 15 hours
- **Total**: 108 hours
- **Cost**: $3,240

**Savings**: $750

---

### 5. Real-Time Attendee Insights & Timeline

#### Features ⭐ (KEY DIFFERENTIATOR - NO CUTS)
- Create posts with text, photos, ratings (1-5 stars)
- Post categories:
  - Venue Access
  - Registration/Check-in
  - Food Quality
  - Event Quality
  - Queue Status
  - General
- Timeline view (chronological feed)
- Filter timeline by category
- Like/react to posts
- Location tagging (inside venue vs. outside)
- Photo upload (max 5 per post)
- Post visibility: registered attendees only
- Real-time updates

#### Technical Requirements
- Post creation API with media upload
- Image compression and CDN storage
- WebSocket for real-time updates
- Geofencing for location tagging
- Database indexing for fast filtering
- Content moderation flags

#### Changes from Original
- ✅ NO CHANGES - This is the core value proposition
- **Rationale**: This feature is what makes EventInsight unique. Cannot be compromised.

#### Development Estimate
- Backend API (posts, media, filtering): 70 hours
- Real-time infrastructure (WebSocket): 35 hours
- Mobile App timeline UI: 55 hours
- Post creation UI (Mobile): 40 hours
- Location detection logic: 20 hours
- Image handling: 25 hours
- Testing: 25 hours
- **Total**: 270 hours
- **Cost**: $8,100

**Savings**: $0 (intentionally kept full scope)

---

### 6. Event Registration

#### Features
- Browse events and register/RSVP
- Registration confirmation (email)
- My Events list (registered events)
- Attendance status (going, interested, not going)
- Event capacity limits

#### Technical Requirements
- Registration API
- Event capacity management
- Email notifications

#### Changes from Original
- ❌ Removed: Push notifications for registrations
- ❌ Removed: Waitlist support
- ✅ Kept: Email confirmations and core registration flow
- **Rationale**: Email is sufficient for MVP. Waitlist adds complexity and likely not needed early on.

#### Development Estimate
- Backend API: 40 hours
- Mobile App registration flow: 32 hours
- Web Admin attendee management: 30 hours
- Email notifications: 10 hours
- Testing: 15 hours
- **Total**: 127 hours
- **Cost**: $3,810

**Savings**: $300

---

### 7. Admin Dashboard (Web)

#### Features
- Dashboard overview (total events, users, activity)
- Event management (CRUD)
- User management (view, suspend)
- Check-in management
- Post moderation (flag/remove inappropriate content)
- Event category management (super-admin)
- Basic analytics:
  - Total registrations
  - Check-in rate
  - Post volume per event
  - User growth
  - CSV export for detailed analysis

#### Technical Requirements
- React.js admin panel
- Role-based access control
- Responsive design

#### Changes from Original
- ❌ Removed: Advanced charts (Chart.js, D3.js)
- ❌ Removed: Automated keyword filtering in moderation
- ✅ Kept: All core admin functions with tables and CSV export
- **Rationale**: Tables and CSV export are sufficient. External tools (Google Sheets, Excel) can create charts.

#### Development Estimate
- Dashboard UI: 40 hours
- Event management views: 35 hours
- User management: 25 hours
- Analytics views (tables): 15 hours
- Post moderation (basic): 15 hours
- Testing: 20 hours
- **Total**: 165 hours
- **Cost**: $4,950

**Savings**: $900

---

### 8. Mobile App Core (React Native)

#### Features
- Onboarding flow
- Home screen (event discovery)
- Profile screen
- Settings
- Basic push notification setup
- App permissions (location, camera, photos)
- Error handling and loading states
- Android foundation for Phase 2

#### Technical Requirements
- React Native 0.74+ with TypeScript
- iOS 15+ support (Android 8.0+ ready for Phase 2)
- React Navigation for routing
- React Query for data fetching
- Push notifications (APNS for iOS, FCM ready for Android)
- Geolocation API
- Axios for API calls

#### Changes from Original
- ❌ Removed: Offline mode (full AsyncStorage sync)
- ❌ Removed: Advanced UI animations and polish
- ❌ Removed: Custom notification sounds/icons
- ✅ Kept: All core app infrastructure
- **Rationale**: Internet required for real-time features anyway. Standard UI components are sufficient.

#### Development Estimate
- App architecture setup (React Native): 35 hours
- Navigation and routing: 20 hours
- State management (Context/Redux): 25 hours
- Network layer (Axios + React Query): 25 hours
- Basic push notifications: 12 hours
- UI components and styling: 35 hours
- Testing: 25 hours
- **Total**: 190 hours
- **Cost**: $5,700

**Savings**: $900

---

### 9. Backend Infrastructure & APIs

#### Features
- RESTful API design
- Database schema design
- Authentication middleware
- File storage and CDN
- Error handling and logging
- API rate limiting
- Database migrations
- Seed data for testing
- API documentation

#### Technical Requirements
- Node.js 20 LTS with Express.js and TypeScript
- PostgreSQL 15+ with PostGIS extension
- Redis 7+ for caching and sessions
- AWS S3 + CloudFront for media storage and CDN
- Swagger/OpenAPI documentation

#### Changes from Original
- ✅ NO CHANGES - Foundation must be solid
- **Rationale**: Backend infrastructure is critical and cannot be compromised.

#### Development Estimate
- Initial setup and architecture: 50 hours
- Database design: 40 hours
- Core API endpoints: 60 hours (distributed above)
- Middleware and utilities: 40 hours
- Documentation: 20 hours
- **Total**: 210 hours
- **Cost**: $6,300

**Savings**: $0 (kept at full scope)

---

### 10. Quality Assurance & Testing

#### Features
- Unit tests (backend)
- Integration tests (API)
- UI tests (iOS)
- Focused manual testing
- Bug fixes
- Performance optimization
- Security audit (basic)

#### Changes from Original
- ❌ Reduced: Manual testing hours (40 → 25 hours)
- ✅ Kept: All automated testing (protects consultancy)
- **Rationale**: Automated tests cover core paths. Manual testing focused on critical user journeys.

#### Development Estimate
- Backend tests: 60 hours
- Mobile App tests (Jest + Detox): 45 hours
- Web Admin tests: 25 hours
- Manual testing: 25 hours
- Bug fixing buffer: 80 hours
- Security review: 20 hours
- **Total**: 255 hours
- **Cost**: $7,650

**Savings**: $450

---

### 11. DevOps & Deployment

#### Features
- CI/CD pipeline
- Staging environment
- Production environment
- Database backups
- Monitoring and alerting
- App Store submission
- SSL certificates
- Domain and DNS setup

#### Changes from Original
- ✅ NO CHANGES - Required for reliable deployment
- **Rationale**: DevOps cannot be reduced without compromising reliability.

#### Development Estimate
- CI/CD setup: 25 hours
- Server provisioning: 20 hours
- Monitoring setup: 15 hours
- App Store submission: 15 hours
- Documentation: 10 hours
- **Total**: 85 hours
- **Cost**: $2,550

**Savings**: $0 (kept at full scope)

---

## Development Summary

| Category | Hours | Cost |
|----------|-------|------|
| Authentication & User Management | 90 | $2,700 |
| Event Management System | 210 | $6,300 |
| Event Discovery & Map View | 145 | $4,350 |
| Check-In System | 108 | $3,240 |
| Real-Time Insights & Timeline | 270 | $8,100 |
| Event Registration | 127 | $3,810 |
| Admin Dashboard (Web) | 165 | $4,950 |
| Mobile App Core (React Native) | 190 | $5,700 |
| Backend Infrastructure | 210 | $6,300 |
| Quality Assurance & Testing | 255 | $7,650 |
| DevOps & Deployment | 85 | $2,550 |
| **TOTAL DEVELOPMENT** | **1,855** | **$55,650** |

### Contingency Buffer (12%)
- Hours: 223
- Cost: $6,690

### **TOTAL WITH CONTINGENCY**: **$62,340**

---

## Monthly Infrastructure Costs (MVP)

### Hosting & Cloud Services

#### 1. Application Hosting
- **Platform**: AWS or Google Cloud
- **Services**:
  - EC2/Compute Engine (2 small instances): $50/month
  - Load Balancer: $25/month
- **Subtotal**: $75/month

#### 2. Database
- **PostgreSQL with PostGIS**
- **Service**: AWS RDS or Managed PostgreSQL
- **Size**: db.t3.small (up to 10,000 users)
- **Storage**: 50GB
- **Cost**: $35/month

#### 3. Redis Cache
- **Service**: AWS ElastiCache or Redis Cloud
- **Size**: 1GB cache
- **Cost**: $20/month

#### 4. Media Storage (CDN)
- **Service**: AWS S3 + CloudFront or Cloudinary
- **Storage**: 50GB
- **Bandwidth**: 100GB/month
- **Cost**: $30/month

#### 5. Map Services
- **Google Maps Platform**
  - Maps SDK for iOS: $7/1,000 loads
  - Geocoding API: $5/1,000 requests
  - Estimated: 50,000 map loads, 10,000 geocodes
- **Cost**: $400/month

#### 6. Authentication Services
- **Service**: Auth0 or custom
- **Users**: Up to 7,000 MAU (free tier)
- **Cost**: $0/month (free tier)

#### 7. Email Service
- **Service**: SendGrid or AWS SES
- **Volume**: 10,000 emails/month
- **Cost**: $15/month

#### 8. Push Notifications
- **Service**: Apple APNS (free)
- **Cost**: $0/month

#### 9. Monitoring & Logging
- **Service**: DataDog, New Relic, or AWS CloudWatch
- **Cost**: $50/month

#### 10. SSL & Domain
- **Domain**: $15/year
- **SSL**: Free (Let's Encrypt)
- **Cost**: $2/month (amortized)

#### 11. Backup Storage
- **Service**: AWS S3 (database backups)
- **Cost**: $10/month

### **Total Monthly Infrastructure**: $637/month
### **6-Month Total**: $3,822

### Scaling Considerations (MVP)

#### User Growth Projections
| Metric | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| Users | 1,000 | 5,000 | 15,000 |
| Events | 50 | 200 | 500 |
| Posts/Day | 200 | 1,000 | 3,000 |
| Map Loads | 10,000 | 50,000 | 150,000 |

#### Infrastructure Scaling (by Month 6)
- **Hosting**: +$50/month (larger instances)
- **Database**: +$30/month (db.t3.medium)
- **Maps API**: +$200/month (150k loads)
- **Storage/CDN**: +$40/month
- **Estimated at Month 6**: $957/month

---

## Payment & Development Schedule

### Phase 1: Foundation (Weeks 1-5)
**Deliverables**:
- Backend architecture and database
- Email/password authentication
- Basic event CRUD (manual entry)
- iOS app shell and navigation

**Hours**: 465
**Cost**: $13,950

---

### Phase 2: Core Features (Weeks 6-10)
**Deliverables**:
- Map-based discovery (simple markers)
- Check-in system (QR codes)
- Registration flow (email notifications)
- Web admin dashboard

**Hours**: 555
**Cost**: $16,650

---

### Phase 3: Social & Real-Time (Weeks 11-15)
**Deliverables**:
- Timeline and post creation
- Real-time updates (WebSocket)
- Photo uploads
- Filtering and categories
- Location-based tagging

**Hours**: 465
**Cost**: $13,950

---

### Phase 4: Polish & Launch (Weeks 16-18)
**Deliverables**:
- Full QA and testing
- Bug fixes
- Performance optimization
- App Store submission
- Production deployment
- Documentation

**Hours**: 370
**Cost**: $11,100

---

## Total Investment Summary

| Item | Cost |
|------|------|
| **Development (17-18 weeks)** | $55,650 |
| **Contingency Buffer (12%)** | $6,690 |
| **First 6 Months Infrastructure** | $3,822 |
| **App Store Developer Account** | $99 |
| **Legal (Terms, Privacy Policy)** | $1,000 |
| **Design Assets (basic)** | $500 |
| **TOTAL MVP INVESTMENT** | **$67,761** |

---

## Comparison to Original Budget

| Item | Original | Reduced | Savings |
|------|----------|---------|---------|
| Development | $61,800 | $55,650 | $6,150 |
| Contingency | $9,270 (15%) | $6,690 (12%) | $2,580 |
| Design Assets | $2,000 | $500 | $1,500 |
| Infrastructure | $3,822 | $3,822 | $0 |
| Other | $1,099 | $1,099 | $0 |
| **TOTAL** | **$77,991** | **$67,761** | **$10,230 (13%)** |

**Timeline**: 20 weeks → 17-18 weeks (-2 weeks)

---

## Assumptions & Exclusions

### Included in MVP
- Core platform functionality
- iOS app development
- Web admin dashboard
- Basic analytics (tables + CSV export)
- Standard hosting infrastructure
- Essential third-party integrations
- Email authentication
- Manual event entry

### NOT Included in MVP (Can Add Post-Launch)
- Android app
- Event import from URLs
- Social login (Apple, Google)
- Ticket sales and payment processing
- Location-based check-in verification
- Offline mode
- Map marker clustering
- Waitlist support
- Advanced analytics charts
- Automated content moderation
- Push notifications for registrations
- Marketing and user acquisition costs
- Ongoing maintenance and support (post-launch)
- Custom design assets
- Advanced UI animations

---

## Risk Factors

### Technical Risks
1. **Manual Event Entry**: Requires good UX to prevent organizer friction
   - **Mitigation**: Build intuitive forms with templates and quick entry

2. **Real-Time Performance**: High post volume could strain WebSocket connections
   - **Mitigation**: Implement pagination, rate limiting, and efficient caching

3. **No Location Verification**: Some users might check in remotely
   - **Mitigation**: QR codes controlled by organizers; can add geofencing post-MVP if needed

### Business Risks
1. **User Adoption**: Chicken-and-egg problem (need events to attract users, users to attract events)
   - **Mitigation**: Partner with LA event organizers for launch

2. **Content Moderation**: Inappropriate posts could damage reputation
   - **Mitigation**: Report system, manual review, can add keyword filtering quickly if needed

### Cost Risks
1. **Maps API Costs**: Could exceed estimates with high usage
   - **Mitigation**: Implement caching, consider alternative providers

2. **Development Overruns**: Features may take longer than estimated
   - **Mitigation**: 12% contingency buffer included (223 hours)

---

## Success Criteria

### Technical
- App approved on App Store
- 99.5% uptime
- Average API response time < 500ms
- Support 1,000 concurrent users

### Business (First 3 Months)
- 5,000+ registered users
- 200+ events listed
- 40%+ check-in rate
- Average 15+ posts per event
- 30%+ monthly active user rate

---

## Features That Can Be Added Back Post-MVP

If user feedback shows strong demand, these features can be added:

| Feature | Effort | Cost @ $30/hr |
|---------|--------|---------------|
| Event import (Facebook, Meetup) | 60 hours | $1,800 |
| Social login (Apple, Google) | 20 hours | $600 |
| Location verification (geofencing) | 25 hours | $750 |
| Offline mode | 18 hours | $540 |
| Map marker clustering | 15 hours | $450 |
| Waitlist support | 10 hours | $300 |
| Advanced analytics (charts) | 20 hours | $600 |
| Automated content moderation | 10 hours | $300 |
| Push notifications for registrations | 10 hours | $300 |

**Total to add all back**: ~$5,640

---

## Key Advantages of This Reduced Scope

✅ **All core differentiators maintained**:
- Real-time attendee insights (FULL FEATURE)
- Timeline with category filters (FULL FEATURE)
- Location-aware posting (FULL FEATURE)
- Map-based discovery (simplified but fully functional)
- QR check-in (fully functional)

✅ **13% cost savings** without compromising competitive advantage

✅ **Realistic 12% contingency buffer** for consultancy protection

✅ **Faster time to market** (17-18 weeks vs 20 weeks)

✅ **Validated MVP approach**: Cut non-critical features that can be added post-launch

✅ **Low risk**: Removed features are "nice to have" not "must have"

---

**Last Updated**: 2025-11-04
**Version**: 2.0 (Reduced Budget)
**Status**: Recommended for Approval

**Note**: This reduced budget maintains all core functionality while reducing costs by $10,230 (13%). The rate stays at $30/hour (minimum acceptable), and the 12% contingency buffer provides adequate protection for the consultancy.
