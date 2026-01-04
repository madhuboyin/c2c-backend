# Backend Architecture Analysis
## Contract to Cozy - Backend System

**Generated:** $(date)  
**Version:** 1.3.0  
**Tech Stack:** Node.js, TypeScript, Express.js, Prisma ORM, PostgreSQL

---

## Executive Summary

The Contract to Cozy backend is a comprehensive home management platform built with a modern, layered architecture. It serves two primary user segments (Home Buyers and Existing Owners) with a unified API that provides property management, risk assessment, maintenance orchestration, financial efficiency tracking, and community integration features.

---

## 1. Technology Stack

### Core Technologies
- **Runtime:** Node.js with TypeScript
- **Framework:** Express.js 4.18
- **ORM:** Prisma 5.22 (PostgreSQL)
- **Authentication:** JWT (jsonwebtoken)
- **Validation:** Zod 4.1
- **Queue System:** BullMQ 5.65
- **AI Integration:** Google Generative AI (@google/genai, @google/generative-ai)
- **Document Processing:** pdf-lib, pdf-parse
- **API Documentation:** Swagger/OpenAPI (swagger-jsdoc, swagger-ui-express)

### Infrastructure & Security
- **Security:** Helmet, CORS, bcrypt for password hashing
- **Rate Limiting:** express-rate-limit
- **File Upload:** Multer
- **Environment:** dotenv

---

## 2. High-Level Architecture

### 2.1 Architectural Pattern
**Layered Architecture (MVC-like)**
```
┌─────────────────────────────────────┐
│         Express Routes              │  (API Layer)
├─────────────────────────────────────┤
│         Controllers                  │  (Request Handling)
├─────────────────────────────────────┤
│         Services                     │  (Business Logic)
├─────────────────────────────────────┤
│         Middleware                   │  (Cross-cutting Concerns)
├─────────────────────────────────────┤
│         Prisma ORM                   │  (Data Access)
├─────────────────────────────────────┤
│         PostgreSQL Database          │  (Data Persistence)
└─────────────────────────────────────┘
```

### 2.2 Directory Structure
```
apps/backend/
├── src/
│   ├── index.ts                    # Application entry point
│   ├── controllers/                # Request handlers (20+ controllers)
│   ├── services/                   # Business logic (40+ services)
│   ├── routes/                     # Route definitions (30+ route files)
│   ├── middleware/                 # Auth, validation, error handling
│   ├── types/                       # TypeScript type definitions
│   ├── utils/                      # Utility functions
│   ├── validators/                 # Zod validation schemas
│   ├── config/                     # Configuration files
│   ├── lib/                        # Shared libraries (Prisma client)
│   ├── community/                  # Community features module
│   ├── sellerPrep/                 # Seller preparation module
│   └── localUpdates/               # Local updates module
├── prisma/
│   ├── schema.prisma               # Database schema (2000+ lines)
│   └── migrations/                 # Database migrations
└── tests/                          # Test suites (e2e, integration, unit)
```

---

## 3. Core Modules & Features

### 3.1 Authentication & Authorization
**Location:** `controllers/auth.controller.ts`, `services/auth.service.ts`

**Features:**
- JWT-based authentication (access + refresh tokens)
- User registration with role-based profiles (HOMEOWNER, PROVIDER, ADMIN)
- Email verification system
- Password reset flow
- Role-based access control (RBAC)
- Segment-based user management (HOME_BUYER vs EXISTING_OWNER)

**Key Components:**
- `AuthService`: Handles registration, login, token refresh
- `authenticate` middleware: Validates JWT tokens
- `restrictToHomeowner`: Role-based route protection
- `requireRole`: Flexible role checking

### 3.2 Property Management
**Location:** `controllers/property.controller.ts`, `services/property.service.ts`

**Features:**
- Multi-property support per homeowner
- Property details tracking (type, size, systems, appliances)
- Property scoring and risk assessment
- Financial efficiency tracking
- Climate-based seasonal maintenance

**Data Model:**
- Properties linked to HomeownerProfile
- Supports property types: Single Family, Townhome, Condo, etc.
- Tracks systems: HVAC, plumbing, electrical, roofing
- Stores home assets (appliances, systems)

### 3.3 Risk Assessment System
**Location:** `services/RiskAssessment.service.ts`, `services/riskAssessmentIntegration.service.ts`

**Features:**
- Automated risk scoring (0-100 scale)
- System component lifecycle tracking
- Financial exposure calculation
- Risk categorization (STRUCTURE, SYSTEMS, SAFETY, FINANCIAL_GAP)
- Risk level classification (LOW → CRITICAL)

**Architecture:**
- `SystemComponentConfig`: Stores component lifespans and replacement costs
- `RiskAssessmentReport`: Caches calculated risk scores per property
- Risk calculator utilities for age-based and condition-based scoring

### 3.4 Financial Efficiency System
**Location:** `services/FinancialReport.service.ts`, `controllers/financialEfficiency.controller.ts`

**Features:**
- Financial Efficiency Score (FES) calculation
- Benchmark comparison (insurance, utilities, warranties)
- Cost tracking and optimization recommendations
- Market average comparisons by zip code and property type

**Data Model:**
- `FinancialEfficiencyConfig`: Market benchmark data
- `FinancialEfficiencyReport`: Cached FES scores per property

### 3.5 Orchestration System (Action Center)
**Location:** `services/orchestration.service.ts`, `services/orchestrationIntegration.service.ts`

**Purpose:** Unified task management system that aggregates actions from multiple sources

**Features:**
- Aggregates tasks from Risk Assessment and Checklist systems
- Deduplication via `actionKey` system
- Suppression logic (hides tasks covered by warranties/bookings)
- Snooze functionality
- Segment-aware routing (HOME_BUYER vs EXISTING_OWNER)
- Coverage-aware CTAs (shows if warranty covers action)

**Key Components:**
- `OrchestrationService`: Main orchestration logic
- `OrchestrationSuppressionService`: Handles task suppression
- `OrchestrationSnoozeService`: Manages task snoozing
- `OrchestrationEventService`: Tracks user actions
- `OrchestrationIntegrationService`: Routes tasks to segment-specific services

**Integration Points:**
- Risk Assessment → Orchestrated Actions
- Checklist Items → Orchestrated Actions
- User Actions → Task Creation (routes to HomeBuyerTask or PropertyMaintenanceTask)

### 3.6 Task Management (Dual System)
**Location:** `services/HomeBuyerTask.service.ts`, `services/PropertyMaintenanceTask.service.ts`

**Architecture:**
The system uses **segment-specific task services**:

1. **HomeBuyerTaskService** (HOME_BUYER segment)
   - Manages pre-closing tasks
   - Links to bookings
   - Tracks closing-related activities

2. **PropertyMaintenanceTaskService** (EXISTING_OWNER segment)
   - Manages ongoing maintenance tasks
   - Supports recurring tasks
   - Links to warranties, assets, seasonal checklists
   - Risk-based task generation

**Task Sources:**
- USER_CREATED: Manual task creation
- ACTION_CENTER: From orchestration system
- SEASONAL: From seasonal checklist system
- RISK_ASSESSMENT: Generated from risk reports
- WARRANTY_RENEWAL: Warranty expiration reminders
- TEMPLATE: From maintenance templates

### 3.7 Seasonal Maintenance System
**Location:** `services/seasonalChecklist.service.ts`, `services/seasonalChecklistIntegration.service.ts`

**Features:**
- Climate-region-based task recommendations
- Seasonal checklist generation (Spring, Summer, Fall, Winter)
- Task templates with cost estimates, DIY difficulty
- Integration with property maintenance tasks
- Notification timing preferences

**Data Model:**
- `SeasonalTaskTemplate`: Reusable task templates
- `SeasonalChecklist`: Property-specific seasonal checklists
- `PropertyClimateSetting`: User preferences for seasonal notifications

### 3.8 Booking & Provider Management
**Location:** `services/booking.service.ts`, `services/provider.service.ts`

**Features:**
- Service provider marketplace
- Booking management (DRAFT → COMPLETED)
- Payment processing (Stripe integration ready)
- Review and rating system
- Provider availability management
- Service category filtering

**Service Categories:**
- Inspection, Handyman, Plumbing, Electrical, HVAC
- Landscaping, Cleaning, Moving, Pest Control
- Insurance, Attorney, Finance, Warranty

### 3.9 Community Features
**Location:** `community/community.service.ts`

**Features:**
- City event aggregation (Ticketmaster integration)
- Trash schedule tracking
- Emergency alerts (NYC Open Data integration)
- RSS feed aggregation
- City-specific data sources

**Architecture:**
- Provider pattern for different data sources
- Caching layer for performance
- On-the-fly city detection and data fetching

### 3.10 Seller Preparation Module
**Location:** `sellerPrep/sellerPrep.service.ts`

**Features:**
- ROI-based home improvement recommendations
- Comparable property analysis (comps)
- Agent interview tracking
- Personalized checklist generation
- Budget and value calculations

**Engines:**
- `roiRules.engine.ts`: ROI calculation logic
- `valueCalculator.engine.ts`: Property value estimation
- `personalization.engine.ts`: User preference-based personalization

### 3.11 AI-Powered Features
**Location:** Multiple services using `services/gemini.service.ts`

**Features:**
- Document intelligence (inspection report analysis)
- Energy auditing
- Visual inspection analysis
- Climate risk prediction
- Emergency troubleshooting
- Home modification advisor
- Tax appeal assistance

**AI Services:**
- `documentIntelligence.service.ts`: PDF parsing and analysis
- `inspectionAnalysis.service.ts`: Inspection report AI analysis
- `energyAuditor.service.ts`: Energy efficiency recommendations
- `climateRiskPredictor.service.ts`: Climate-based risk predictions

### 3.12 Notification System
**Location:** `services/notification.service.ts`

**Features:**
- Multi-channel notifications (IN_APP, EMAIL, PUSH, SMS, WHATSAPP)
- Delivery status tracking
- Digest support
- Entity-based notifications (linked to bookings, tasks, etc.)

**Data Model:**
- `Notification`: Core notification record
- `NotificationDelivery`: Per-channel delivery tracking

---

## 4. Data Model Architecture

### 4.1 Core Entities

**User Management:**
- `User`: Base user account
- `HomeownerProfile`: Homeowner-specific data (segment, budget, preferences)
- `ProviderProfile`: Service provider business information
- `Address`: User address information

**Property & Assets:**
- `Property`: Property details (address, type, systems, safety features)
- `HomeAsset`: Individual appliances/systems (HVAC, water heater, etc.)
- `Warranty`: Warranty tracking
- `InsurancePolicy`: Insurance policy management

**Tasks & Checklists:**
- `Checklist`: Legacy checklist system
- `ChecklistItem`: Individual checklist items
- `HomeBuyerChecklist`: Home buyer task list
- `HomeBuyerTask`: Individual home buyer tasks
- `PropertyMaintenanceTask`: Ongoing maintenance tasks
- `SeasonalChecklist`: Seasonal maintenance checklists
- `SeasonalChecklistItem`: Individual seasonal tasks

**Bookings & Services:**
- `Booking`: Service bookings
- `Service`: Provider service offerings
- `Payment`: Payment tracking
- `Review`: Provider reviews

**Risk & Financial:**
- `RiskAssessmentReport`: Cached risk scores
- `SystemComponentConfig`: Component configuration data
- `FinancialEfficiencyReport`: Cached FES scores
- `FinancialEfficiencyConfig`: Market benchmark data

**Orchestration:**
- `OrchestrationActionEvent`: User action events
- `OrchestrationActionSnooze`: Task snooze records
- `OrchestrationActionCompletion`: Task completion records

### 4.2 Key Relationships

```
User
├── HomeownerProfile (1:1)
│   ├── Properties (1:N)
│   │   ├── HomeAssets (1:N)
│   │   ├── RiskAssessmentReport (1:1)
│   │   ├── FinancialEfficiencyReport (1:1)
│   │   ├── PropertyMaintenanceTasks (1:N)
│   │   └── SeasonalChecklists (1:N)
│   ├── HomeBuyerChecklist (1:1)
│   │   └── HomeBuyerTasks (1:N)
│   ├── Warranties (1:N)
│   └── InsurancePolicies (1:N)
└── ProviderProfile (1:1)
    └── Services (1:N)
        └── Bookings (1:N)
```

---

## 5. API Architecture

### 5.1 Route Organization
Routes are organized by feature domain:
- `/api/auth` - Authentication
- `/api/properties` - Property management
- `/api/bookings` - Booking management
- `/api/providers` - Provider marketplace
- `/api/risk` - Risk assessment
- `/api/orchestration` - Action center
- `/api/maintenance-tasks` - Maintenance tasks
- `/api/home-buyer-tasks` - Home buyer tasks
- `/api/community` - Community features
- `/api/seller-prep` - Seller preparation
- `/api/gemini` - AI features
- And 20+ more feature routes

### 5.2 Request Flow
```
Client Request
    ↓
Express Middleware (CORS, Helmet, Body Parser)
    ↓
Route Handler
    ↓
Validation Middleware (Zod schemas)
    ↓
Authentication Middleware (JWT verification)
    ↓
Authorization Middleware (Role checks)
    ↓
Controller Method
    ↓
Service Layer (Business Logic)
    ↓
Prisma ORM (Database Access)
    ↓
PostgreSQL Database
    ↓
Response (JSON)
```

### 5.3 Error Handling
**Centralized Error Handling:**
- `errorHandler` middleware catches all errors
- Custom `APIError` class for structured errors
- Prisma error translation
- JWT error handling
- JSON serialization error handling (BigInt/Decimal)

**Error Response Format:**
```json
{
  "success": false,
  "error": {
    "message": "Error description",
    "code": "ERROR_CODE",
    "details": {}
  }
}
```

### 5.4 API Documentation
- Swagger/OpenAPI integration
- Basic Auth protection for docs in production
- Auto-generated from JSDoc comments
- Available at `/api/docs`

---

## 6. Security Architecture

### 6.1 Authentication
- **JWT Tokens:** Access token (short-lived) + Refresh token (long-lived)
- **Password Hashing:** bcrypt with salt rounds
- **Token Verification:** Middleware validates tokens on protected routes

### 6.2 Authorization
- **Role-Based Access Control (RBAC):** HOMEOWNER, PROVIDER, ADMIN
- **Segment-Based Access:** HOME_BUYER vs EXISTING_OWNER
- **Property-Level Authorization:** Users can only access their own properties
- **Middleware Chain:** `authenticate` → `restrictToHomeowner` → `requireRole`

### 6.3 Security Headers
- **Helmet:** Security headers (CSP, XSS protection, etc.)
- **CORS:** Configured for specific origins
- **Rate Limiting:** Per-route rate limiting (auth routes more strict)

### 6.4 Data Protection
- **Input Validation:** Zod schemas for all inputs
- **SQL Injection:** Protected by Prisma ORM
- **XSS Protection:** Helmet middleware
- **Sensitive Data:** Passwords never returned in responses

---

## 7. Integration Patterns

### 7.1 External Services
- **Google Generative AI:** AI-powered features
- **Stripe:** Payment processing (ready for integration)
- **Ticketmaster API:** Event aggregation
- **City Open Data APIs:** Community data
- **RSS Feeds:** News and alerts

### 7.2 Internal Service Communication
- **Service-to-Service:** Direct imports and method calls
- **Event-Driven:** OrchestrationActionEvent for user actions
- **Queue System:** BullMQ for background jobs (JobQueue.service.ts)

### 7.3 Data Synchronization
- **Caching:** In-memory caching for community data
- **Report Caching:** Risk and financial reports cached in database
- **Background Jobs:** Scheduled tasks for data updates

---

## 8. Code Quality & Patterns

### 8.1 Design Patterns
- **Service Layer Pattern:** Business logic separated from controllers
- **Repository Pattern:** Prisma as data access layer
- **Middleware Pattern:** Cross-cutting concerns (auth, validation, errors)
- **Provider Pattern:** External service abstractions (community features)
- **Factory Pattern:** Service instantiation

### 8.2 Type Safety
- **TypeScript:** Full type coverage
- **Zod Validation:** Runtime type validation
- **Prisma Types:** Auto-generated types from schema
- **Custom Types:** Domain-specific types in `types/` directory

### 8.3 Code Organization
- **Feature-Based:** Routes, controllers, services grouped by feature
- **Separation of Concerns:** Clear boundaries between layers
- **DRY Principle:** Reusable utilities and services
- **Single Responsibility:** Each service/controller has focused purpose

---

## 9. Database Architecture

### 9.1 Database Technology
- **PostgreSQL:** Relational database
- **Prisma ORM:** Type-safe database access
- **Migrations:** Version-controlled schema changes

### 9.2 Schema Design
- **Normalized Design:** Proper foreign key relationships
- **Indexes:** Strategic indexes on frequently queried fields
- **Enums:** Type-safe enums for status fields
- **JSON Fields:** Flexible JSON storage where needed
- **Soft Deletes:** Timestamps for audit trails

### 9.3 Data Integrity
- **Foreign Key Constraints:** Enforced relationships
- **Unique Constraints:** Prevent duplicates
- **Cascade Deletes:** Automatic cleanup of related records
- **Default Values:** Sensible defaults for new records

---

## 10. Performance Considerations

### 10.1 Optimization Strategies
- **Database Indexing:** Indexes on foreign keys and query fields
- **Query Optimization:** Prisma select statements to limit data
- **Caching:** In-memory cache for community data
- **Report Caching:** Risk and financial reports cached
- **Pagination:** Limit/offset for list endpoints

### 10.2 Scalability
- **Stateless Design:** JWT tokens enable horizontal scaling
- **Database Connection Pooling:** Prisma connection management
- **Background Jobs:** BullMQ for async processing
- **Service Separation:** Modular services enable microservice migration

---

## 11. Testing Structure

### 11.1 Test Organization
```
tests/
├── unit/          # Unit tests for services/utilities
├── integration/   # Integration tests for API endpoints
└── e2e/           # End-to-end tests
```

### 11.2 Testing Coverage
- **Unit Tests:** Service layer logic
- **Integration Tests:** API endpoint testing
- **E2E Tests:** Full user flow testing

---

## 12. Deployment & DevOps

### 12.1 Environment Configuration
- **Environment Variables:** dotenv for configuration
- **Database URLs:** Configurable per environment
- **Feature Flags:** `config/featureFlags.ts`

### 12.2 Scripts
- **Development:** `npm run dev` (nodemon)
- **Build:** `npm run build` (TypeScript compilation)
- **Production:** `npm start` (Node.js)
- **Database:** Prisma migrations and seeding

### 12.3 Health Checks
- `/api/health` - Health check endpoint
- `/api/ready` - Readiness check endpoint

---

## 13. Key Strengths

1. **Comprehensive Feature Set:** Covers entire home management lifecycle
2. **Clean Architecture:** Well-organized, maintainable codebase
3. **Type Safety:** Full TypeScript coverage with Prisma types
4. **Scalable Design:** Stateless, modular architecture
5. **Security First:** Proper authentication, authorization, validation
6. **AI Integration:** Modern AI features for document analysis
7. **Segment-Aware:** Handles different user segments elegantly
8. **Orchestration System:** Sophisticated task aggregation and management

---

## 14. Areas for Improvement

1. **Testing Coverage:** Expand test suite (currently minimal)
2. **Documentation:** Add more inline documentation and API examples
3. **Error Logging:** Implement structured logging (e.g., Winston)
4. **Monitoring:** Add APM and error tracking (e.g., Sentry)
5. **Caching:** Expand caching strategy (Redis for distributed caching)
6. **Background Jobs:** More comprehensive job queue implementation
7. **API Versioning:** Consider API versioning strategy
8. **Rate Limiting:** More granular rate limiting per user/endpoint
9. **File Storage:** Implement proper file storage (S3) for documents
10. **Email Service:** Implement actual email sending (currently TODO)

---

## 15. Architecture Decisions

### 15.1 Why Prisma?
- Type-safe database access
- Auto-generated types
- Migration management
- Excellent developer experience

### 15.2 Why Express.js?
- Mature ecosystem
- Flexible middleware system
- Large community
- Easy to understand and maintain

### 15.3 Why Segment-Based Tasks?
- Different user needs (home buyers vs existing owners)
- Cleaner data model
- Better user experience
- Easier to extend

### 15.4 Why Orchestration System?
- Unified view of tasks from multiple sources
- Deduplication and suppression logic
- Better UX (single action center)
- Flexible task routing

---

## 16. Future Considerations

1. **Microservices Migration:** Consider splitting into microservices as scale grows
2. **GraphQL API:** Consider GraphQL for more flexible queries
3. **Real-time Features:** WebSocket support for live updates
4. **Mobile API:** Optimize for mobile app consumption
5. **Analytics:** Add analytics and reporting features
6. **Multi-tenancy:** Support for property management companies
7. **Internationalization:** Support for multiple languages/regions

---

## Conclusion

The Contract to Cozy backend is a well-architected, feature-rich platform that demonstrates solid engineering practices. The codebase is organized, type-safe, and follows modern Node.js/TypeScript best practices. The dual-segment approach (home buyers vs existing owners) is elegantly handled, and the orchestration system provides a sophisticated task management solution.

The architecture is scalable and maintainable, with clear separation of concerns and a comprehensive feature set that covers the entire home management lifecycle. With some improvements in testing, monitoring, and documentation, this could serve as a production-ready platform for a home management SaaS product.

---

**Analysis Date:** $(date)  
**Codebase Version:** 1.3.0  
**Lines of Code:** ~15,000+ (estimated)  
**Database Tables:** 50+ models  
**API Endpoints:** 100+ routes

