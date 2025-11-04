# EventInsight - Technical Architecture

## Overview

This document outlines the technical architecture, technology stack, and implementation approach for the EventInsight platform.

**Last Updated**: 2025-11-04
**Version**: 1.0

---

## Architecture Principles

### Core Principles
1. **Scalability First**: Design for 10x growth from day one
2. **Security by Design**: Implement security at every layer
3. **API-Driven**: Backend exposes RESTful APIs consumed by all clients
4. **Real-Time Capable**: WebSocket support for live updates
5. **Cloud-Native**: Leverage managed services to reduce operational overhead
6. **Cost-Effective**: Optimize for MVP budget while maintaining scalability path

---

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Clients Layer                         │
├──────────────────┬──────────────────┬──────────────────────┤
│   iOS App        │   Web Admin      │   Android App        │
│   (React Native) │   (React.js)     │ (React Native) - P2  │
└────────┬─────────┴────────┬─────────┴──────────┬───────────┘
         │                  │                     │
         └──────────────────┼─────────────────────┘
                            │
                   ┌────────▼────────┐
                   │   API Gateway   │
                   │  (Load Balancer)│
                   └────────┬────────┘
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
┌────────▼────────┐ ┌──────▼──────┐ ┌────────▼────────┐
│  REST API       │ │  WebSocket  │ │  Background     │
│  Servers        │ │  Server     │ │  Workers        │
│  (Node.js/      │ │  (Socket.io)│ │  (Async Jobs)   │
│   Express)      │ │             │ │                 │
└────────┬────────┘ └──────┬──────┘ └────────┬────────┘
         │                  │                  │
         └──────────────────┼──────────────────┘
                            │
         ┌──────────────────┼──────────────────┬──────────────┐
         │                  │                  │              │
┌────────▼────────┐ ┌──────▼──────┐ ┌────────▼────────┐ ┌───▼────┐
│  PostgreSQL     │ │   Redis     │ │   S3/CDN        │ │ Message│
│  (PostGIS)      │ │   Cache     │ │   (Media)       │ │ Queue  │
│  Primary DB     │ │             │ │                 │ │(RabbitMQ)│
└─────────────────┘ └─────────────┘ └─────────────────┘ └────────┘

┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
├──────────────┬──────────────┬──────────────┬────────────────┤
│ Google Maps  │   Stripe     │  SendGrid    │  Apple/Google  │
│   API        │  Payments    │  Email       │  Auth          │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

---

## Technology Stack

### Frontend - Mobile Application (React Native)

#### Framework & Language
- **Framework**: React Native 0.74+
- **Language**: TypeScript
- **Minimum iOS Version**: iOS 15.0
- **Minimum Android Version**: Android 8.0 (API 26) - Phase 2

#### Key Libraries
- **Navigation**: React Navigation 6.x
- **State Management**:
  - Redux Toolkit or Zustand
  - React Query for server state
- **Networking**: Axios + React Query
- **Image Loading**: React Native Fast Image
- **Maps**: react-native-maps (Google Maps for iOS, MapView for Android)
- **Authentication**: @react-native-async-storage + JWT
- **Local Storage**:
  - React Native Async Storage (key-value)
  - WatermelonDB or Realm (if complex offline data needed)
- **Push Notifications**:
  - @react-native-firebase/messaging or
  - react-native-push-notification
- **Camera/Photos**:
  - react-native-image-picker
  - react-native-vision-camera (advanced)
- **QR Code**:
  - react-native-qrcode-scanner
  - react-native-camera
- **Analytics**:
  - @react-native-firebase/analytics or
  - @segment/analytics-react-native

#### UI Components
- **Component Library**:
  - React Native Paper (Material Design)
  - React Native Elements
  - Custom components with styled-components or Tailwind (NativeWind)

#### Architecture Pattern
- **Component-Based Architecture**
- **Feature-Sliced Design** or folder-by-feature structure
- **Custom Hooks** for business logic reuse
- **Context API** + **useReducer** or Redux Toolkit for complex state

#### Code Sharing
- **Shared Components**: 95%+ code reuse between iOS and Android
- **Platform-Specific Code**: Use `.ios.tsx` and `.android.tsx` suffixes when needed
- **Shared Business Logic**: 100% shared across platforms

---

### Frontend - Web Admin

#### Framework & Language
- **Language**: TypeScript
- **Framework**: React.js 18+ or Next.js 14+
- **Build Tool**: Vite or Next.js built-in

#### Key Libraries
- **UI Components**:
  - Material-UI (MUI) or
  - Tailwind CSS + shadcn/ui or
  - Ant Design
- **State Management**:
  - React Context API + useReducer or
  - Zustand (lightweight) or
  - Redux Toolkit (if complex)
- **Data Fetching**:
  - TanStack Query (React Query)
  - Axios for HTTP requests
- **Forms**:
  - React Hook Form + Zod validation
- **Maps**:
  - Google Maps React or Mapbox GL JS
- **Charts**:
  - Chart.js or Recharts or Apache ECharts
- **Tables**:
  - TanStack Table (React Table)
- **Authentication**:
  - JWT with HTTP-only cookies
- **Rich Text**:
  - Tiptap or Quill (for event descriptions)

#### Architecture
- **Component-Based Architecture**
- **Feature-Sliced Design** (organize by features)
- **API Layer Abstraction**

---

### Backend - API Server

#### Framework & Language (SELECTED)

**Technology Stack**: Node.js + TypeScript + Express.js

- **Runtime**: Node.js 20 LTS
- **Framework**: Express.js 4.x
- **Language**: TypeScript
- **Why This Choice**:
  - Fast development and rapid prototyping
  - Large ecosystem with extensive npm packages
  - Excellent for real-time features (Socket.io)
  - JavaScript/TypeScript developers can work across full stack (React Native + React + Node.js)
  - Strong async/await support for I/O operations
  - Active community and abundant resources
  - Cost-effective hosting options

---

### Backend - Technology Stack (Node.js)

#### Core Dependencies
```json
{
  "express": "^4.18",
  "typescript": "^5.3",
  "pg": "^8.11",
  "redis": "^4.6",
  "socket.io": "^4.6",
  "jsonwebtoken": "^9.0",
  "bcrypt": "^5.1",
  "multer": "^1.4",
  "joi": "^17.11",
  "winston": "^3.11",
  "dotenv": "^16.3"
}
```

#### Key Libraries
- **Database ORM**:
  - Prisma (modern, type-safe) or
  - TypeORM or
  - Sequelize
- **Validation**: Joi or Zod
- **Authentication**: Passport.js + JWT
- **File Upload**: Multer
- **Image Processing**: Sharp
- **Email**: Nodemailer + SendGrid
- **Cron Jobs**: node-cron or Bull queue
- **Rate Limiting**: express-rate-limit
- **Security**: helmet, cors, express-validator
- **Testing**: Jest + Supertest
- **API Documentation**: Swagger (OpenAPI 3.0)

---

### Database (SELECTED)

#### Primary Database: PostgreSQL

**Version**: PostgreSQL 15+ (or 16+ recommended)

**Why PostgreSQL**:
- ACID compliance for data integrity
- Excellent geospatial support via PostGIS extension (crucial for location-based features)
- Native JSONB support for flexible schemas
- Mature, battle-tested, and production-proven
- Great performance for both read and write-heavy workloads
- Superior scalability with replication and partitioning
- Strong community and extensive documentation
- Cost-effective with managed services (AWS RDS, Google Cloud SQL)
- Best-in-class performance for our use case

#### Extensions
- **PostGIS**: Geospatial queries (events near location)
- **pg_trgm**: Full-text search (event/user search)
- **uuid-ossp**: UUID generation

#### Schema Design Approach
- **Normalized** structure for core entities
- **JSONB** columns for flexible metadata
- **Indexes** on frequently queried fields:
  - User email (unique)
  - Event location (geospatial index)
  - Event date range
  - Post timestamps

---

### Caching Layer: Redis

**Version**: Redis 7+

**Use Cases**:
1. **Session Storage**: User sessions and JWT tokens
2. **API Response Caching**: Cache expensive queries
3. **Rate Limiting**: Track API rate limits per user
4. **Real-Time Features**:
   - Pub/Sub for WebSocket broadcasting
   - Sorted sets for trending events
5. **Temporary Data**:
   - Event import job status
   - Check-in verification codes

**Data Structures Used**:
- **Strings**: Simple key-value (session data)
- **Hashes**: User sessions
- **Sets**: Active users per event
- **Sorted Sets**: Trending events, leaderboards
- **Pub/Sub**: Real-time notifications

---

### Media Storage & CDN

#### Object Storage
- **AWS S3** or **Google Cloud Storage** or **Cloudflare R2**
- Store user-uploaded photos, event images
- Organized by:
  ```
  /events/{eventId}/cover.jpg
  /posts/{postId}/{imageId}.jpg
  /users/{userId}/profile.jpg
  ```

#### CDN
- **CloudFront** (if AWS S3) or **Cloud CDN** (if GCS) or **Cloudflare CDN**
- Edge caching for global distribution
- Automatic image optimization

#### Image Processing Pipeline
1. User uploads image
2. Backend validates (size, type, content)
3. Compress and resize (Sharp library)
4. Upload to S3
5. Return CDN URL
6. Store URL in database

**Image Variants**:
- Original (max 2048px)
- Thumbnail (300px)
- Medium (800px)

---

### Real-Time Communication

#### WebSocket Server
- **Library**: Socket.io (Node.js) or native WebSocket
- **Use Cases**:
  - Live post updates on event timeline
  - Check-in notifications
  - Real-time attendee count

#### Architecture
- Separate WebSocket server or same process as API server
- Use Redis Pub/Sub for multi-server WebSocket sync
- Room-based approach: Each event = one room

#### Events
```javascript
// Client → Server
socket.emit('join_event', { eventId: '123' })
socket.emit('new_post', { eventId: '123', content: '...' })

// Server → Client
socket.on('post_created', (post) => { /* Update UI */ })
socket.on('user_checked_in', (user) => { /* Update count */ })
```

---

### Background Jobs & Task Queue

#### Message Queue
- **RabbitMQ** or **AWS SQS** or **Bull** (Redis-based)

#### Job Types
1. **Email Sending**: Registration confirmations, event reminders
2. **Image Processing**: Resize, compress uploaded images
3. **Event Import**: Scrape external event URLs
4. **Notifications**: Batch push notifications
5. **Analytics**: Daily/weekly aggregation
6. **Cleanup**: Delete old temporary data

#### Job Processing
- Worker processes pull jobs from queue
- Retry logic for failures
- Dead-letter queue for failed jobs
- Job status tracking (pending, processing, completed, failed)

---

### External Services & APIs

#### 1. Google Maps Platform
**APIs Used**:
- **Maps JavaScript API / SDK**: Display maps in mobile app (via react-native-maps)
- **Geocoding API**: Convert addresses to coordinates
- **Places API**: Autocomplete for venue search
- **Distance Matrix API**: Calculate distances

**Cost Optimization**:
- Cache geocoding results in database
- Use static maps where possible
- Implement client-side caching with AsyncStorage
- Limit API calls with debouncing on search

---

#### 2. Stripe (Post-MVP)
**APIs Used**:
- **Payment Intents**: Process ticket purchases
- **Connect**: Manage payouts to organizers
- **Webhooks**: Payment confirmations, refunds

**Implementation**:
- Client-side Stripe.js for card collection
- Backend creates Payment Intent
- Webhook handler for payment events

---

#### 3. SendGrid (Email)
**APIs Used**:
- **Transactional Email API**: Send automated emails

**Email Types**:
- Welcome email
- Event registration confirmation
- Ticket purchase receipt
- Event reminders (1 day before)
- Password reset

**Templates**:
- Use SendGrid's dynamic templates
- Store template IDs in config

---

#### 4. Apple Push Notification Service (APNS)
**Use Cases**:
- Event starting soon
- New post on followed event
- Check-in reminder

**Implementation**:
- Store device tokens in database
- Send notifications via APNs HTTP/2 API or Firebase Cloud Messaging

---

#### 5. Firebase (Optional)
**Services**:
- **Authentication**: Social login (Google, Apple)
- **Cloud Messaging**: Push notifications (cross-platform)
- **Analytics**: User behavior tracking
- **Crashlytics**: Crash reporting

**Alternative**: Use native implementations

---

## Database Schema (Core Entities)

### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  profile_image_url TEXT,
  role VARCHAR(20) DEFAULT 'attendee', -- attendee, organizer, admin
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP NULL
);

CREATE INDEX idx_users_email ON users(email);
```

---

### Events Table
```sql
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organizer_id UUID REFERENCES users(id),
  title VARCHAR(255) NOT NULL,
  description TEXT,
  category VARCHAR(50), -- creative, beauty, fashion, food
  status VARCHAR(20) DEFAULT 'draft', -- draft, published, cancelled
  start_time TIMESTAMP NOT NULL,
  end_time TIMESTAMP NOT NULL,
  venue_name VARCHAR(255),
  venue_address TEXT,
  location GEOGRAPHY(POINT), -- PostGIS point
  capacity INTEGER,
  cover_image_url TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_events_location ON events USING GIST(location);
CREATE INDEX idx_events_start_time ON events(start_time);
CREATE INDEX idx_events_category ON events(category);
```

---

### Event Registrations Table
```sql
CREATE TABLE event_registrations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID REFERENCES events(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  status VARCHAR(20) DEFAULT 'going', -- going, interested, not_going
  checked_in BOOLEAN DEFAULT FALSE,
  check_in_time TIMESTAMP NULL,
  check_in_location GEOGRAPHY(POINT) NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(event_id, user_id)
);

CREATE INDEX idx_registrations_event ON event_registrations(event_id);
CREATE INDEX idx_registrations_user ON event_registrations(user_id);
```

---

### Posts Table
```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  event_id UUID REFERENCES events(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  content TEXT,
  category VARCHAR(50), -- venue_access, registration, food, event_quality, queue, general
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  location GEOGRAPHY(POINT),
  location_type VARCHAR(20), -- inside_venue, outside_venue
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_posts_event ON posts(event_id, created_at DESC);
CREATE INDEX idx_posts_category ON posts(category);
```

---

### Post Images Table
```sql
CREATE TABLE post_images (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  post_id UUID REFERENCES posts(id) ON DELETE CASCADE,
  image_url TEXT NOT NULL,
  thumbnail_url TEXT,
  display_order INTEGER DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_post_images_post ON post_images(post_id);
```

---

### Post Reactions Table
```sql
CREATE TABLE post_reactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  post_id UUID REFERENCES posts(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  reaction_type VARCHAR(20) DEFAULT 'like', -- like, helpful, etc
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(post_id, user_id)
);

CREATE INDEX idx_reactions_post ON post_reactions(post_id);
```

---

## API Design

### RESTful API Structure

#### Base URL
```
https://api.eventinsight.com/v1
```

#### Authentication
- **JWT Bearer Token** in Authorization header
```
Authorization: Bearer <token>
```

---

### Key API Endpoints

#### Authentication
```
POST   /auth/register          - Register new user
POST   /auth/login             - Login
POST   /auth/logout            - Logout
POST   /auth/refresh           - Refresh token
POST   /auth/forgot-password   - Request password reset
POST   /auth/reset-password    - Reset password
```

#### Users
```
GET    /users/me               - Get current user
PUT    /users/me               - Update profile
GET    /users/:id              - Get user by ID (Post-MVP)
```

#### Events
```
GET    /events                 - List events (with filters)
POST   /events                 - Create event (organizer/admin)
GET    /events/:id             - Get event details
PUT    /events/:id             - Update event (organizer/admin)
DELETE /events/:id             - Delete event (organizer/admin)
GET    /events/nearby          - Get events near location
POST   /events/import          - Import event from URL
```

#### Event Registrations
```
POST   /events/:id/register    - Register for event
DELETE /events/:id/register    - Unregister
GET    /events/:id/attendees   - Get attendee list (organizer)
POST   /events/:id/check-in    - Check in to event
```

#### Posts
```
GET    /events/:id/posts       - Get event timeline
POST   /events/:id/posts       - Create new post
GET    /posts/:id              - Get post details
PUT    /posts/:id              - Update post (owner only)
DELETE /posts/:id              - Delete post (owner/admin)
POST   /posts/:id/react        - Like/react to post
```

#### Admin
```
GET    /admin/dashboard        - Dashboard stats
GET    /admin/events           - All events
GET    /admin/users            - All users
POST   /admin/users/:id/suspend - Suspend user
DELETE /admin/posts/:id        - Delete inappropriate post
```

---

### API Response Format

#### Success Response
```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Event Name"
  },
  "meta": {
    "timestamp": "2025-11-04T12:00:00Z"
  }
}
```

#### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2025-11-04T12:00:00Z"
  }
}
```

#### Pagination
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

---

## Security Architecture

### Authentication & Authorization

#### JWT Structure
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "role": "attendee",
  "iat": 1234567890,
  "exp": 1234571490
}
```

#### Token Storage
- **Mobile (React Native)**:
  - Secure storage using react-native-keychain or @react-native-async-storage/async-storage with encryption
  - Expo SecureStore (if using Expo)
- **Web Admin**: HTTP-only cookies (XSS protection)

#### Refresh Token Flow
1. Access token expires after 15 minutes
2. Refresh token valid for 7 days
3. Use refresh token to get new access token
4. Rotate refresh tokens on use

---

### Data Security

#### Encryption
- **In Transit**: TLS 1.3 (HTTPS)
- **At Rest**:
  - Database encryption (AWS RDS encryption)
  - S3 server-side encryption

#### Password Security
- **Hashing**: bcrypt with salt rounds = 12
- **Password Requirements**:
  - Minimum 8 characters
  - Mix of uppercase, lowercase, numbers
- **Rate Limiting**: Max 5 login attempts per 15 minutes

#### Input Validation
- Validate all user input on backend
- Sanitize HTML content
- Use parameterized queries (prevent SQL injection)
- Validate file uploads (type, size, content)

---

### API Security

#### Rate Limiting
```
Anonymous: 100 requests/hour
Authenticated: 1000 requests/hour
Admin: 5000 requests/hour
```

#### CORS Policy
```javascript
{
  origin: ['https://app.eventinsight.com', 'https://admin.eventinsight.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE']
}
```

#### Security Headers
```
Strict-Transport-Security: max-age=31536000
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'self'
```

---

### Content Moderation

#### Automated Filters (MVP)
- Profanity filter (basic keyword list)
- Spam detection (rate limiting on posts)
- Image size/format validation

#### Post-MVP Enhancements
- AWS Rekognition for inappropriate images
- AWS Comprehend for toxic text detection
- User reporting system
- Admin moderation dashboard

---

## Infrastructure Architecture

### Deployment Environment

#### MVP Architecture
```
┌─────────────────────────────────────┐
│         AWS Cloud / GCP             │
│                                     │
│  ┌───────────────────────────────┐ │
│  │  Application Load Balancer    │ │
│  └──────────┬────────────────────┘ │
│             │                       │
│  ┌──────────▼────────┐             │
│  │  EC2 Instance     │             │
│  │  (API + WebSocket)│             │
│  └──────────┬────────┘             │
│             │                       │
│  ┌──────────▼────────┐             │
│  │  RDS PostgreSQL   │             │
│  │  (with PostGIS)   │             │
│  └───────────────────┘             │
│                                     │
│  ┌───────────────────┐             │
│  │  ElastiCache      │             │
│  │  (Redis)          │             │
│  └───────────────────┘             │
│                                     │
│  ┌───────────────────┐             │
│  │  S3 + CloudFront  │             │
│  └───────────────────┘             │
└─────────────────────────────────────┘
```

---

### Scaled Architecture (Post-MVP)

```
┌──────────────────────────────────────────────────────────┐
│                    AWS Cloud                             │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │         CloudFront CDN (Global)                    │ │
│  └──────────────────────┬─────────────────────────────┘ │
│                         │                                │
│  ┌──────────────────────▼─────────────────────────────┐ │
│  │     Application Load Balancer (Multi-AZ)          │ │
│  └──────┬────────────────────────────────────┬────────┘ │
│         │                                    │           │
│  ┌──────▼──────┐  ┌──────────────┐  ┌──────▼──────┐   │
│  │ Auto Scaling│  │  WebSocket   │  │   Worker    │   │
│  │ Group       │  │   Servers    │  │   Instances │   │
│  │ (API)       │  │  (Socket.io) │  │   (Jobs)    │   │
│  │ 2-8 instances│ │              │  │             │   │
│  └──────┬──────┘  └──────┬───────┘  └──────┬──────┘   │
│         │                │                  │           │
│         └────────────────┼──────────────────┘           │
│                          │                              │
│  ┌───────────────────────▼───────────────────────────┐ │
│  │         Amazon RDS PostgreSQL                     │ │
│  │    Primary (Multi-AZ) + 2 Read Replicas          │ │
│  └───────────────────────────────────────────────────┘ │
│                                                          │
│  ┌───────────────────────────────────────────────────┐ │
│  │      ElastiCache Redis Cluster (3 nodes)         │ │
│  └───────────────────────────────────────────────────┘ │
│                                                          │
│  ┌───────────────────────────────────────────────────┐ │
│  │           S3 (Multi-region replication)          │ │
│  └───────────────────────────────────────────────────┘ │
│                                                          │
│  ┌───────────────────────────────────────────────────┐ │
│  │         Message Queue (SQS or RabbitMQ)          │ │
│  └───────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

### CI/CD Pipeline

#### Tools
- **Version Control**: GitHub
- **CI/CD**: GitHub Actions or GitLab CI or CircleCI
- **Container Registry**: Docker Hub or AWS ECR

#### Pipeline Stages

**1. Code Push**
```yaml
# Backend
- Lint (ESLint)
- Type check (TypeScript)
- Unit tests
- Build

# Mobile (React Native)
- Lint (ESLint)
- Type check (TypeScript)
- Unit tests (Jest)
- Build iOS (via Xcode Cloud or Fastlane)
- Build Android (via Gradle) - Phase 2

# Web Admin
- Lint (ESLint)
- Type check (TypeScript)
- Unit tests
- Build
```

**2. Pull Request**
```yaml
- All above checks
- Integration tests
- Component tests
- Code coverage report (80%+ target)
- Security scan (Snyk, SonarQube)
- Bundle size check
```

**3. Merge to Main**
```yaml
- Deploy backend to staging
- Deploy web admin to staging
- Build and distribute mobile app to TestFlight/App Center
- Run E2E tests (Detox/Maestro)
- Manual approval
- Deploy backend to production
- Deploy web admin to production
- Submit mobile builds to App Store (iOS) / Play Store (Android)
- Smoke tests
```

#### Deployment Strategy
- **Blue-Green Deployment**: Zero-downtime deployments
- **Database Migrations**: Run before deploying new code
- **Rollback Plan**: Keep previous version ready

---

### Monitoring & Observability

#### Application Monitoring
- **Tool**: DataDog or New Relic
- **Metrics**:
  - Response times (p50, p95, p99)
  - Error rates
  - Request volume
  - Database query performance

#### Infrastructure Monitoring
- **Tool**: AWS CloudWatch or Prometheus + Grafana
- **Metrics**:
  - CPU/Memory utilization
  - Disk I/O
  - Network traffic
  - Database connections

#### Error Tracking
- **Tool**: Sentry
- **Track**:
  - Backend exceptions
  - Frontend errors
  - iOS crashes

#### Logging
- **Tool**: ELK Stack (Elasticsearch, Logstash, Kibana) or AWS CloudWatch Logs
- **Log Levels**: ERROR, WARN, INFO, DEBUG
- **Structured Logging**: JSON format

#### Alerts
- **Critical**: API down, database down
- **High**: Error rate > 1%, response time > 2s
- **Medium**: High memory usage, disk space low

---

## Event Import Architecture

### Supported Sources
1. Facebook Events
2. Meetup.com
3. Eventbrite (API if available)
4. Generic event pages

### Import Flow

```
User pastes URL
     │
     ▼
Validate URL format
     │
     ▼
Identify source (Facebook/Meetup/etc)
     │
     ▼
Queue background job
     │
     ▼
Scraper fetches page
     │
     ▼
Parse HTML/JSON (using Cheerio/Puppeteer)
     │
     ▼
Extract: title, date, location, description, image
     │
     ▼
Geocode address → lat/long
     │
     ▼
Create draft event
     │
     ▼
Notify user (success/failure)
```

### Technical Implementation

#### Scraping Library
- **Node.js**: Cheerio (static) + Puppeteer (dynamic JS sites)
- **Rate Limiting**: Respect robots.txt, add delays

#### Data Extraction
```javascript
// Facebook Events example
{
  title: Extract from <h1> or meta og:title
  date: Parse from event_time element
  location: Extract venue name and address
  description: Get from event description div
  image: og:image meta tag
}
```

#### Error Handling
- Invalid URL → Return error immediately
- Scraping failed → Retry up to 3 times
- Data incomplete → Create partial draft, flag for manual review

---

## Geospatial Features

### Location-Based Queries

#### Find Events Nearby
```sql
-- Using PostGIS
SELECT id, title,
  ST_Distance(location, ST_MakePoint(:lng, :lat)::geography) AS distance
FROM events
WHERE ST_DWithin(
  location,
  ST_MakePoint(:lng, :lat)::geography,
  :radius_meters
)
AND start_time > NOW()
ORDER BY distance
LIMIT 50;
```

#### Check if User is at Venue
```javascript
// Calculate distance between user and venue
const distance = calculateDistance(
  userLocation,
  venueLocation
)

// Allow check-in if within 100 meters
const canCheckIn = distance <= 100
```

### Map Clustering
- Use Supercluster.js library
- Cluster events when zoomed out
- Show individual markers when zoomed in

---

## Performance Optimization

### API Performance

#### Caching Strategy
1. **Cache Event List**: 5 minutes
2. **Cache Event Details**: 1 hour (invalidate on update)
3. **Cache User Profile**: 30 minutes
4. **Don't Cache**: Timeline posts (real-time)

#### Database Optimization
- **Indexes** on foreign keys, frequently queried fields
- **Connection Pooling**: Max 20 connections
- **Query Optimization**: Use EXPLAIN ANALYZE
- **Avoid N+1 Queries**: Use eager loading

#### Pagination
- Limit: Max 100 items per page
- Default: 20 items
- Use cursor-based pagination for timelines (better than offset)

---

### Mobile App Performance (React Native)

#### Image Loading
- Use react-native-fast-image for optimized caching
- Lazy loading with placeholder components
- Cache images locally with disk persistence
- Load appropriate image sizes (thumbnails vs. full resolution)
- Progressive image loading

#### Network Requests
- Implement React Query for intelligent caching and background refetching
- Batch requests where possible
- Cancel requests when component unmounts
- Use background fetch for data updates (iOS/Android)
- Offline-first architecture with local cache

#### Performance Optimization
- Use React.memo and useMemo for expensive computations
- Implement FlatList with proper optimization (getItemLayout, keyExtractor)
- Avoid unnecessary re-renders with useCallback
- Use Hermes JavaScript engine (enabled by default in RN 0.70+)
- Enable RAM bundles for faster startup
- Profile with React DevTools and Flipper

#### Memory Management
- Dispose of event listeners and subscriptions in cleanup
- Monitor memory usage with Flipper
- Use PureComponent or React.memo for list items
- Implement proper cleanup in useEffect hooks

---

## Testing Strategy

### Backend Testing

#### Unit Tests
- Test individual functions
- Mock external dependencies
- Target: 80% code coverage

#### Integration Tests
- Test API endpoints
- Use test database
- Test authentication flows

#### Load Testing
- Tool: k6 or Apache JMeter
- Simulate 1,000 concurrent users
- Test before major launches

---

### Mobile App Testing (React Native)

#### Unit Tests
- **Framework**: Jest (built-in with React Native)
- Test components, hooks, and business logic
- Mock API responses with MSW (Mock Service Worker)
- Test utilities with @testing-library/react-native
- Target: 80%+ code coverage

#### Integration Tests
- Test API integration with real endpoints (staging)
- Test navigation flows
- Test state management (Redux/Zustand)

#### Component Tests
- **Framework**: React Native Testing Library
- Test user interactions
- Test component rendering
- Mock native modules where needed

#### E2E Tests
- **Framework**: Detox or Maestro
- Test critical user flows:
  - Registration → Login → Event discovery → Check-in
  - Post creation with photos
  - QR code scanning
- Run on simulators and real devices

#### Manual Testing
- **iOS**: Test on iPhone 13, 14, 15 (different screen sizes)
- **iOS Versions**: 15, 16, 17
- **Android** (Phase 2): Multiple devices and Android versions
- Test performance on lower-end devices
- Test on different network conditions (slow 3G, offline)

---

## Disaster Recovery & Backup

### Backup Strategy

#### Database Backups
- **Automated Daily Backups**: Retain 30 days
- **Weekly Backups**: Retain 3 months
- **Point-in-Time Recovery**: 7-day window (AWS RDS feature)

#### Media Backups
- S3 versioning enabled
- Cross-region replication for critical assets

#### Configuration Backups
- Environment variables stored in AWS Secrets Manager
- Infrastructure as Code (Terraform or CloudFormation)

### Disaster Recovery Plan

#### Recovery Time Objective (RTO)
- **Target**: 4 hours

#### Recovery Point Objective (RPO)
- **Target**: 1 hour (max data loss)

#### Recovery Procedures
1. Restore database from latest backup
2. Provision new infrastructure (if needed)
3. Restore application code from Git
4. Update DNS
5. Validate and test

---

## Compliance & Legal

### Data Privacy

#### GDPR Compliance (if expanding to EU)
- User consent for data collection
- Right to access data
- Right to delete account
- Data portability

#### CCPA Compliance (California)
- Disclosure of data collection
- Opt-out option for data sale (not applicable)
- User data deletion requests

### Terms & Policies
- **Terms of Service**: Define usage rules
- **Privacy Policy**: Explain data collection
- **Cookie Policy**: Explain tracking (web)
- **Community Guidelines**: Acceptable post content

---

## Future Technical Considerations

### Scalability Enhancements
- **Microservices Architecture**: Split into event-service, user-service, post-service
- **GraphQL**: Replace REST for more flexible queries
- **Serverless Functions**: Use Lambda for background jobs
- **Edge Computing**: Deploy static assets closer to users

### Advanced Features
- **ML Recommendations**: Use AWS SageMaker or custom model
- **Real-Time Collaboration**: Multiplayer features (see who's typing)
- **Video Streaming**: Live stream from events
- **AR Features**: AR venue navigation

---

## Development Environment Setup

### Local Development

#### Prerequisites
- Node.js 20+
- PostgreSQL 15+
- Redis 7+
- **For Mobile Development**:
  - Xcode 15+ (for iOS builds on macOS)
  - Android Studio (for Android builds - Phase 2)
  - React Native CLI tools
  - Watchman (recommended for macOS)
  - CocoaPods (for iOS dependencies)

#### Backend Setup
```bash
# Clone repo
git clone https://github.com/yourorg/eventinsight-api.git
cd eventinsight-api

# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Run migrations
npm run migrate

# Seed database
npm run seed

# Start dev server
npm run dev
```

#### Mobile App Setup (React Native)
```bash
# Clone repo
git clone https://github.com/yourorg/eventinsight-mobile.git
cd eventinsight-mobile

# Install dependencies
npm install
# or
yarn install

# Install iOS pods (for iOS native modules)
cd ios && pod install && cd ..

# Start Metro bundler
npm start

# Run on iOS simulator (requires Xcode)
npm run ios

# Run on Android emulator (requires Android Studio)
npm run android
```

---

## Technology Decision Summary

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Mobile App (iOS/Android)** | React Native + TypeScript | Cross-platform, 95%+ code reuse, fast development, shared codebase |
| **Web Admin** | React + TypeScript | Popular, large ecosystem, type-safe, shares components with mobile |
| **Backend** | Node.js + Express + TypeScript | Fast development, good for real-time, full-stack JavaScript/TypeScript |
| **Database** | PostgreSQL + PostGIS | Reliable, excellent geospatial support, ACID compliance, performant |
| **Cache** | Redis | Fast, versatile, pub/sub support for real-time features |
| **Storage** | AWS S3 + CloudFront | Scalable, cost-effective, global CDN |
| **Real-Time** | Socket.io | Easy to use, fallback support, works well with Node.js |
| **Payments** | Stripe | Best developer experience, feature-rich, excellent docs |
| **Maps** | Google Maps | Comprehensive, accurate, familiar to users |
| **Email** | SendGrid | Reliable delivery, templates, good API |
| **Hosting** | AWS or GCP | Mature, scalable, managed services, flexible pricing |

---

**Last Updated**: 2025-11-04
**Version**: 1.0
**Status**: Draft for Review
