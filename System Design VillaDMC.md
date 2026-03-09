# Villa DMC - Technical Components & Flows

## 1. Authentication & Authorization System

### Overview

Multi-role authentication system supporting Agents, Listers, and Admins with dual authentication methods: Phone OTP and Google OAuth. JWT-based session management with role-based access control.

### Services Used

- **OTP Service**: Twilio for SMS delivery
- **OAuth Provider**: Google OAuth 2.0
- **Session Storage**: Redis for active sessions and token blacklisting
- **JWT Library**: jsonwebtoken (Node.js)

### Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant AuthAPI
    participant OTPService
    participant GoogleOAuth
    participant Database
    participant JWTService
    participant Redis

    Note over User,Redis: Authentication Flow - Two Options

    alt Phone OTP Login
        User->>Frontend: Enter Phone Number
        Frontend->>AuthAPI: POST /auth/phone/send-otp
        AuthAPI->>Database: Check if user exists
        AuthAPI->>OTPService: Generate 6-digit OTP
        OTPService->>User: Send OTP via SMS (Twilio)

        User->>Frontend: Enter OTP
        Frontend->>AuthAPI: POST /auth/phone/verify-otp
        AuthAPI->>Database: Validate OTP (5 min expiry)
        AuthAPI->>Database: Get/Create user profile
    else Google Login
        User->>Frontend: Click "Continue with Google"
        Frontend->>GoogleOAuth: Redirect to Google consent screen
        GoogleOAuth->>User: Request permissions
        User->>GoogleOAuth: Grant permissions
        GoogleOAuth->>Frontend: Return authorization code
        Frontend->>AuthAPI: POST /auth/google/callback
        AuthAPI->>GoogleOAuth: Exchange code for tokens
        GoogleOAuth-->>AuthAPI: Return user profile & email
        AuthAPI->>Database: Get/Create user by email
    end

    AuthAPI->>JWTService: Generate Access + Refresh Token
    JWTService->>Redis: Store refresh token (7 days TTL)
    JWTService-->>AuthAPI: Return Tokens
    AuthAPI-->>Frontend: Return Tokens + User Data
    Frontend->>Frontend: Store tokens (Authorization: Bearer header for access token)

    Note over Frontend,AuthAPI: Subsequent Requests
    Frontend->>AuthAPI: API Request with JWT (Bearer token)
    AuthAPI->>JWTService: Validate Access Token
    JWTService->>Redis: Check if token is blacklisted
    JWTService->>Database: Check user permissions (RBAC)
    JWTService-->>AuthAPI: Authorization result
    AuthAPI-->>Frontend: Protected resource

    Note over Frontend,AuthAPI: Token Refresh Flow
    Frontend->>AuthAPI: POST /auth/refresh-token
    AuthAPI->>JWTService: Validate Refresh Token
    JWTService->>Redis: Verify refresh token exists
    JWTService->>JWTService: Generate new Access Token
    JWTService-->>AuthAPI: Return new Access Token
    AuthAPI-->>Frontend: New Access Token
```



### Key Components

- **Phone OTP Authentication**: 6-digit OTP with 5-minute expiration via Twilio (routes: `POST /auth/phone/send-otp`, `POST /auth/phone/verify-otp`)
- **Google OAuth 2.0**: Social login with email and profile access (`POST /auth/google/callback`)
- **JWT Tokens**: Access token (15 min) + Refresh token (30 days), stored in Redis
- **Role-Based Access Control**: Permissions checked on every protected route
- **Session Management**: Redis-based refresh token storage
- **Token Blacklisting**: Redis-based blacklist for logout/revocation

---

## 2. User Management Module

### Overview

Comprehensive user lifecycle management from registration to profile updates, supporting multiple roles (Agent, Lister, Admin) with dual authentication methods (Phone OTP & Google OAuth) and organizational structures.

### Services Used

- **OTP Service**: Twilio for phone verification
- **OAuth Provider**: Google OAuth 2.0 for social registration
- **File Storage**: Cloudinary for document uploads (KYC, licenses, media)
- **Database**: PostgreSQL for user profiles and relational data
- **Cache**: Redis for session management

### Flow Diagram

```mermaid
flowchart TD
    A[User Registration] --> B{Authentication Method}

    B -->|Phone OTP| C[Enter Phone Number]
    B -->|Google OAuth| D[Google Sign-In]

    C --> E[Receive & Verify OTP - Twilio]
    D --> F[Google Returns Profile Email & Name]

    E --> G[Phone Verified]
    F --> G

    G --> H{Role Selection}
    H -->|Agent| I[Agent Onboarding]
    H -->|Lister| J[Lister Onboarding]
    H -->|Admin| K[Admin Creation - Internal Only]

    I --> L[Basic Info: Name, Email if missing]
    J --> L

    L --> M[Create User Account in PostgreSQL]
    M --> N[Generate JWT Tokens]
    N --> O[Store Session in Redis]

    O --> P{Role-Specific Data Collection}
    P -->|Agent| Q[Agency Details<br/>Business License Upload Cloudinary<br/>Commission Preferences]
    P -->|Lister| R[Business Details<br/>GST Certificate Cloudinary<br/>Bank Account Info]

    Q --> S[Upload Documents to Cloudinary]
    R --> S

    S --> T[Status: PENDING]
    T --> U[Admin Review Queue]

    U --> V[Admin Verifies Documents]
    V --> W{Approved?}
    W -->|Yes| X[Status: ACTIVE\nUser can log in and operate]
    W -->|No| Y[Status: REJECTED - Request Updates\nAdmin can also SUSPEND or DEACTIVATE]

    Y --> Z[User Receives Notification]
    Z --> AA[User Updates Info & Re-uploads]
    AA --> U

    X --> AB[Profile Management Dashboard]
    AB --> AC[Update Personal Info]
    AB --> AD[Update Business Info]
    AB --> AE[Team Member Management]
    AB --> AF[Notification Preferences]
    AB --> AG[View Verification Status]
```



### Features

- **Multi-Step Registration**: Progressive profile completion
- **Document Upload**: KYC documents, business licenses (stored on Cloudinary)
- **User Status Lifecycle**: `PENDING` → `ACTIVE` / `REJECTED`; admin can also `SUSPEND` or `DEACTIVATE`
- **Team Management**: Fully implemented — invite members, assign roles & granular permissions, suspend/activate members, activity logs per team
- **Profile Verification**: Multi-stage verification workflow
- **Organization Linking**: Agents can belong to agencies

---

## 3. Property Management System

### Overview

Complete property lifecycle management with multi-stage approval workflow and media support.

### Flow Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Lister creates property

    DRAFT --> DRAFT: Lister edits details
    DRAFT --> PENDING_REVIEW: Lister submits for review
    DRAFT --> [*]: Lister deletes

    PENDING_REVIEW --> APPROVED: Admin approves
    PENDING_REVIEW --> REJECTED: Admin rejects
    PENDING_REVIEW --> DRAFT: Admin requests changes (lister edits & resubmits)

    REJECTED --> DRAFT: Lister fixes and resubmits

    APPROVED --> SUSPENDED: Admin suspends
    SUSPENDED --> APPROVED: Admin reinstates

    APPROVED --> ARCHIVED: Lister archives / soft delete

    note right of DRAFT
        - Basic details
        - Amenities
        - Images/Videos (Cloudinary)
        - Location
        - Pricing
    end note

    note right of PENDING_REVIEW
        Admin checks:
        - Verify photos
        - Check details
        - Validate pricing
        - Phone verification
    end note
```



### Property Creation Workflow

```mermaid
sequenceDiagram
    participant Lister
    participant Frontend
    participant PropertyAPI
    participant MediaService
    participant Database
    participant AdminDashboard

    Lister->>Frontend: Start property creation
    Frontend->>PropertyAPI: POST /properties (Draft)
    PropertyAPI->>Database: Create property (DRAFT status)

    Lister->>Frontend: Upload images/videos
    Frontend->>MediaService: Upload media files
    MediaService->>MediaService: Compress & optimize
    MediaService->>Database: Store media URLs

    Lister->>Frontend: Add amenities, details
    Frontend->>PropertyAPI: PATCH /properties/:id
    PropertyAPI->>Database: Update property

    Lister->>Frontend: Submit for review
    Frontend->>PropertyAPI: POST /properties/:id/submit
    PropertyAPI->>Database: Update status to PENDING_REVIEW
    PropertyAPI->>AdminDashboard: Notify admin of new submission

    AdminDashboard->>PropertyAPI: GET /admin/properties/pending
    PropertyAPI-->>AdminDashboard: Property details
    AdminDashboard->>PropertyAPI: POST /admin/properties/:id/approve
    PropertyAPI->>Database: Update status to APPROVED
    PropertyAPI->>Lister: Notification: Property approved
```



### Key Features

- **Media Management**: Multiple images, videos (stored on Cloudinary)
- **Amenity Management**: Categorized amenities (basic, premium, entertainment)
- **Location Services**: Geocoding, nearby attractions
- **Property Categories**: Villas, apartments, penthouses, etc.
- **Featured Listings**: Admin can mark properties as featured
- **Property Status**: `DRAFT` → `PENDING_REVIEW` → `APPROVED` / `REJECTED`; admin can `SUSPEND` or `ARCHIVE`

---

## 4. Pricing & Availability Engine

### Overview

Dynamic pricing system with seasonal rates, custom date pricing, and real-time availability management.

### Flow Diagram

```mermaid
flowchart TD
    A[Guest Selects Dates] --> B[Check Availability API]
    B --> C{Are dates available?}
    C -->|No| D[Show unavailable message]
    C -->|Yes| E[Calculate Price]

    E --> F[Get Base Price]
    F --> G[Check Custom Date Pricing]
    G --> H{Custom pricing exists?}
    H -->|Yes| I[Use Custom Price]
    H -->|No| J[Check Seasonal Pricing]

    J --> K{Seasonal pricing exists?}
    K -->|Yes| L[Use Seasonal Price]
    K -->|No| M[Use Base Price]

    I --> N[Apply Weekend/Holiday Markup]
    L --> N
    M --> N

    N --> O{Is Weekend/Holiday?}
    O -->|Yes| P[Add Weekend Multiplier]
    O -->|No| Q[Keep Price]

    P --> R[Calculate Total for Date Range]
    Q --> R

    R --> S{Booking Role}
    S -->|Agent| T[Add Agent Commission]
    S -->|Direct Guest| U[No Commission]

    T --> V[Apply Discounts if any]
    U --> V

    V --> W[Calculate Taxes]
    W --> X[Final Total Price]
    X --> Y[Return to Frontend]
```



### Availability Management

```mermaid
sequenceDiagram
    participant Lister
    participant Calendar
    participant AvailabilityAPI
    participant Database
    participant BookingSystem

    Lister->>Calendar: Block dates
    Calendar->>AvailabilityAPI: POST /availability/block
    AvailabilityAPI->>Database: Create blocked_dates entry

    Lister->>Calendar: Set custom pricing
    Calendar->>AvailabilityAPI: POST /pricing/custom
    AvailabilityAPI->>Database: Create custom_pricing entry

    Note over BookingSystem: When guest searches
    BookingSystem->>AvailabilityAPI: GET /availability/check
    AvailabilityAPI->>Database: Check blocked dates
    AvailabilityAPI->>Database: Check existing bookings
    AvailabilityAPI-->>BookingSystem: Available dates

    BookingSystem->>AvailabilityAPI: GET /pricing/calculate
    AvailabilityAPI->>Database: Fetch all pricing rules
    AvailabilityAPI-->>BookingSystem: Calculated pricing
```



### Key Features

- **Base Pricing**: Default nightly rate
- **Seasonal Pricing**: Peak/Off-peak season rates
- **Custom Date Pricing**: Specific date overrides (holidays, events)
- **Weekend Premium**: Friday-Sunday markup
- **Dynamic Discounts**: Early bird, last minute, long stay
- **Agent Commission**: Configurable per-property rate (`Property.agentCommissionRate`) set by admin; lister-level bulk rate (`User.defaultCommissionRate`) auto-propagates to all their properties
- **Minimum Stay Rules**: Different for weekdays/weekends/seasons

---

## 5. Booking Management System

### Overview

Agent booking system where travel agents create bookings on behalf of guests. Includes enquiry flow, instant booking, commission tracking, and flexible modification options. Guests cannot book directly - all bookings must be made through verified agents.

### Services Used

- **Payment Gateway**: Razorpay for payment processing
- **Database**: PostgreSQL for booking records and transactions
- **Cache**: Redis for real-time availability locking
- **Notification**: Twilio (SMS) + Email
- **Storage**: Cloudinary for booking documents and invoices

### Flow Diagram

```mermaid
stateDiagram-v2
    [*] --> ENQUIRY: Agent submits enquiry on behalf of guest
    [*] --> PENDING: Agent instant books (Book Now)

    ENQUIRY --> QUOTED: Lister reviews and sends custom quote
    ENQUIRY --> REJECTED: Lister rejects enquiry
    QUOTED --> PENDING: Agent accepts quote and proceeds to payment

    PENDING --> PARTIALLY_PAID: Agent makes partial payment (wallet/Razorpay)
    PENDING --> CONFIRMED: Agent makes full payment
    PARTIALLY_PAID --> CONFIRMED: Agent completes remaining payment

    CONFIRMED --> CHECKED_IN: Guest arrives at property
    CHECKED_IN --> CHECKED_OUT: Guest departs
    CHECKED_OUT --> COMPLETED: Review period ends

    ENQUIRY --> CANCELLED: Agent/Lister cancels
    QUOTED --> CANCELLED: Agent declines quote
    PENDING --> CANCELLED: Agent cancels
    PARTIALLY_PAID --> CANCELLED: Agent cancels (refund per policy)
    CONFIRMED --> CANCELLED: Agent cancels (refund per policy)
    CANCELLED --> REFUNDED: Refund processed

    CONFIRMED --> POSTPONED: Agent requests date change
    POSTPONED --> CONFIRMED: New dates confirmed (repriced if needed)
    POSTPONED --> CANCELLED: Cannot accommodate changes

    COMPLETED --> [*]
    CANCELLED --> [*]
    REFUNDED --> [*]
    REJECTED --> [*]

    note right of ENQUIRY
        Agent fills:
        - Guest details
        - Travel dates
        - Number of guests
        - Special requests
    end note

    note right of QUOTED
        Lister can:
        - Adjust price
        - Add custom notes
        - Accept/Decline enquiry
        - Suggest alternate dates
    end note

    note right of CONFIRMED
        Triggers:
        - Calendar dates blocked (Redis)
        - Notifications to agent and lister
        - ListerPayout record created (PENDING_CHECKIN)
        - AgentCommission credited immediately
        - Invoice PDF generated
    end note

    note left of PENDING
        Only VERIFIED agents
        can create bookings.
        Guests cannot book directly.

        Payment options:
        - Wallet balance
        - Razorpay (UPI/Card/Net Banking)
        - Partial payment supported
    end note
```



### Booking Creation Flow (Agent)

```mermaid
sequenceDiagram
    participant Agent
    participant AgentPortal
    participant BookingAPI
    participant PricingEngine
    participant Redis
    participant WalletService
    participant Razorpay
    participant NotificationService
    participant Lister

    Agent->>AgentPortal: Login & search properties
    AgentPortal->>BookingAPI: GET /properties/search (with filters)
    BookingAPI-->>AgentPortal: Available properties

    Agent->>AgentPortal: Click on property
    AgentPortal->>AgentPortal: View property details, amenities, gallery

    Agent->>AgentPortal: Fill "Agent Booking Details" form
    Note over AgentPortal: Form includes:<br/>- Guest Full Name<br/>- Guest Email<br/>- Guest Phone<br/>- Travel Date<br/>- Traveller Count<br/>- Message/Special Requests

    Agent->>AgentPortal: Select dates from calendar
    AgentPortal->>BookingAPI: GET /pricing/calculate
    BookingAPI->>PricingEngine: Calculate base price for selected dates
    PricingEngine->>PricingEngine: Apply seasonal/custom/weekend pricing
    PricingEngine-->>AgentPortal: Show nightly rates & total

    alt Enquiry Flow
        Agent->>AgentPortal: Click "Enquiry" button
        AgentPortal->>BookingAPI: POST /enquiry
        BookingAPI->>BookingAPI: Create enquiry record (ENQUIRY status)
        BookingAPI->>NotificationService: Notify lister
        NotificationService->>Lister: New enquiry received
        BookingAPI-->>AgentPortal: Enquiry submitted

        Lister->>BookingAPI: Review enquiry
        Lister->>BookingAPI: Send custom quote with pricing
        BookingAPI->>BookingAPI: Update status to QUOTED
        BookingAPI->>NotificationService: Notify agent
        NotificationService->>Agent: Quote received

        Agent->>AgentPortal: Review quote & accept
    end

    alt Instant Book from Enquiry
        Agent->>AgentPortal: Accept quote
        AgentPortal->>BookingAPI: POST /booking/from-enquiry/:enquiryId
        BookingAPI->>BookingAPI: Create booking (PENDING status)\nCopy agentCommissionRate from Property
    end

    BookingAPI->>AgentPortal: Show payment options
    Note over AgentPortal: Payment options:<br/>1. Pay with Wallet<br/>2. Pay with Razorpay (UPI/Card/Net Banking)<br/>3. Partial Payment option

    alt Payment via Wallet
        Agent->>AgentPortal: Select "Pay with Wallet"
        AgentPortal->>WalletService: Check balance
        WalletService-->>AgentPortal: Balance sufficient
        Agent->>AgentPortal: Choose full or partial payment amount
        AgentPortal->>WalletService: Debit wallet
        WalletService->>BookingAPI: Payment successful
    else Payment via Razorpay
        Agent->>AgentPortal: Select "Pay with Razorpay"
        AgentPortal->>Razorpay: Initialize payment
        Razorpay-->>Agent: Payment interface
        Agent->>Razorpay: Complete payment (UPI/Card/Net Banking)
        Razorpay->>BookingAPI: Payment webhook (success)
    end

    BookingAPI->>Redis: Confirm date lock permanently
    BookingAPI->>BookingAPI: Update status (CONFIRMED or PARTIALLY_PAID)
    BookingAPI->>WalletService: Credit lister wallet (base amount - platform fee - held)
    BookingAPI->>WalletService: Credit agent wallet (commission - available immediately)

    BookingAPI->>NotificationService: Send confirmations
    NotificationService->>Agent: SMS + Email (booking confirmation + invoice)
    NotificationService->>Lister: SMS + Email (new booking alert)

    BookingAPI->>BookingAPI: Generate invoice PDF
    BookingAPI-->>AgentPortal: Booking confirmed with invoice

    Note over AgentPortal: Agent can:<br/>- View Receipt<br/>- Download Invoice<br/>- Contact Customer<br/>- Pay Outstanding (if partial)
```



### Cancellation & Refund Flow

```mermaid
flowchart TD
    A[Agent requests cancellation on behalf of guest] --> B[Verify agent owns this booking]
    B --> C[Check cancellation policy]
    C --> D{Days until check-in}

    D -->|>30 days| E[90% refund to guest]
    D -->|15-30 days| F[50% refund to guest]
    D -->|7-15 days| G[25% refund to guest]
    D -->|<7 days| H[No refund - Non-refundable]

    E --> I[Calculate refund amount]
    F --> I
    G --> I
    H --> I

    I --> J{Payment method}
    J -->|Agent Wallet| K[Refund to agent wallet immediately]
    J -->|Card/UPI| L[Initiate Razorpay refund]

    K --> M[Update booking status to CANCELLED]
    L --> N[Razorpay processes refund in 5-7 days]
    N --> M

    M --> O[Release calendar dates in Redis]
    O --> P[Deduct refund amount from lister wallet]
    P --> Q[Release agent commission hold]

    Q --> R[Send cancellation notifications]
    R --> S[Agent receives SMS + Email]
    R --> T[Guest receives refund confirmation]
    R --> U[Lister receives cancellation notice]

    U --> V[Update analytics dashboard]
```



### Postponement (Date Change) Flow

```mermaid
sequenceDiagram
    participant Agent
    participant AgentPortal
    participant BookingAPI
    participant Calendar
    participant PricingEngine
    participant WalletService
    participant NotificationService
    participant Lister

    Agent->>AgentPortal: Navigate to booking details
    Agent->>AgentPortal: Click "Postpone Booking"
    AgentPortal->>Calendar: Open calendar with availability

    Agent->>Calendar: Select new dates
    Calendar->>BookingAPI: POST /bookings/:id/check-availability
    BookingAPI-->>Calendar: New dates available

    Calendar->>PricingEngine: Calculate new pricing
    PricingEngine->>PricingEngine: Apply pricing rules for new dates
    PricingEngine-->>Calendar: Show new price breakdown

    Note over Calendar: Compare old vs new pricing:<br/>- Old Total: ₹75,000<br/>- New Total: ₹68,000<br/>- Difference: -₹7,000 (refund)

    alt New price is lower
        Agent->>AgentPortal: Confirm date change
        AgentPortal->>BookingAPI: POST /bookings/:id/postpone
        BookingAPI->>BookingAPI: Update booking dates
        BookingAPI->>BookingAPI: Status = POSTPONED → CONFIRMED
        BookingAPI->>WalletService: Process refund (₹7,000)
        WalletService->>WalletService: Credit agent wallet
        BookingAPI-->>AgentPortal: Date changed, refund processed
    else New price is higher
        Agent->>AgentPortal: Confirm date change
        AgentPortal->>AgentPortal: Show additional payment required
        Note over AgentPortal: Additional amount: ₹10,000<br/>Payment via Wallet/Razorpay

        Agent->>AgentPortal: Make additional payment
        AgentPortal->>WalletService: Process payment
        WalletService->>BookingAPI: Payment successful
        BookingAPI->>BookingAPI: Update booking dates & pricing
        BookingAPI->>BookingAPI: Status = POSTPONED → CONFIRMED
        BookingAPI-->>AgentPortal: Date changed, new invoice generated
    else Same price
        Agent->>AgentPortal: Confirm date change
        AgentPortal->>BookingAPI: POST /bookings/:id/postpone
        BookingAPI->>BookingAPI: Update booking dates (no payment change)
        BookingAPI->>BookingAPI: Status = POSTPONED → CONFIRMED
        BookingAPI-->>AgentPortal: Date changed successfully
    end

    BookingAPI->>NotificationService: Send notifications
    NotificationService->>Agent: Date change confirmation
    NotificationService->>Lister: Booking dates updated
    NotificationService->>Guest: New booking dates

    BookingAPI->>BookingAPI: Generate updated invoice PDF
    BookingAPI-->>AgentPortal: Show updated booking details
```



### Key Features

- **Agent-Only Booking**: Only verified agents can create bookings (guests cannot book directly)
- **Agent Commission**: Per-property rate set by admin (stored on `Property.agentCommissionRate`); copied onto `Booking.agentCommissionRate` at booking creation time; commission amount = `totalPrice × rate / 100`
- **Enquiry-Based Flow**: Agents can request custom quotes from listers before booking
- **Instant Booking**: Auto-calculated pricing for immediate confirmation with "Book Now"
- **Dual Payment Options**: Wallet balance or Razorpay (UPI/Card/Net Banking)
- **Partial Payments**: Support for advance + balance payment collection (track outstanding)
- **Flexible Cancellation**: Policy-based refund calculation (90%/50%/25%/0% based on days)
- **Date Postponement**: Agents can change booking dates with automatic repricing and refund/payment
- **Real-time Availability**: Redis-based date locking to prevent double bookings
- **Agent-Guest Communication**: Agents manage all guest communication via platform
- **Booking Status Flow**: `ENQUIRY` → `QUOTED` → `PENDING` → `PARTIALLY_PAID` / `CONFIRMED` → `CHECKED_IN` → `CHECKED_OUT` → `COMPLETED`; also `REJECTED`, `CANCELLED`, `REFUNDED`, `POSTPONED`
- **All Bookings Dashboard**: Search, filter by status, date range, sort by latest/oldest
- **Booking Management**: View receipt, download invoice, contact customer, pay outstanding

---

## 6. Payment & Wallet System

### Overview

**Only agents have wallet accounts** on the platform. Listers receive direct bank transfers via Razorpay Payouts after check-in. The agent wallet is a digital ledger tracking:

- **Agent Wallet**: Booking payments, commission earnings, refunds, withdrawals, top-ups
- **Lister Payment**: Direct bank transfer (no wallet) via Razorpay Payout API on check-in date (`ListerPayout` record, `PENDING_CHECKIN → COMPLETED`)

### Price Tiers
Villa DMC operates a **3-tier pricing model**. Each tier adds a 10% markup on top of the previous level:

| Price Tier | Formula | Example (base = ₹10,000) | Description |
|------------|---------|--------------------------|-------------|
| `listerPrice` | Base | ₹10,000 | What the lister sets per night |
| `listingPrice` | `listerPrice × 110%` | ₹11,000 | After Villa DMC's 10% commission markup |
| `customerPrice` | `listingPrice × 110%` | ₹12,100 | Final end-customer price (agent's 10% commission added) |

```mermaid
flowchart LR
    A["🏠 Lister Price\n₹10,000\n(base)"]
    B["🏢 Listing Price\n₹11,000\n(Villa DMC +10%)"]
    C["👤 Customer Price\n₹12,100\n(Agent +10%)\nEnd customer pays this"]

    A -->|"× 110%\nVilla DMC earns ₹1,000"| B
    B -->|"× 110%\nAgent earns ₹1,100"| C

    style A fill:#FFE4B5
    style B fill:#87CEEB
    style C fill:#90EE90
```

- **Villa DMC earns**: `listingPrice − listerPrice` (10% of lister price)
- **Agent earns**: `customerPrice − listingPrice` (10% of listing price)
- **Lister receives**: `listerPrice` paid out directly on check-in date

Money flows: **Agent collects `customerPrice` → Razorpay or Wallet debit → `AgentCommission` credited immediately → `ListerPayout` (listerPrice) scheduled for check-in date**

---

### Complete Wallet Money Flow

```mermaid
flowchart TD
    Start([Guest wants to book]) --> A["Agent creates booking\nquotedPrice = customerPrice\n(listerPrice × 110% × 110%)\nVilla DMC + Agent commission baked in"]
    A --> B{Payment Method?}

    B -->|Option 1:<br/>Razorpay| C[Agent pays totalAmount<br/>via Razorpay UPI/Card/Net Banking]
    B -->|Option 2:<br/>Agent Wallet| D[Agent pays from<br/>wallet balance]

    C --> E[Razorpay Gateway processes payment]
    E --> F[Razorpay webhook: payment.success]
    F --> G[PaymentTransaction record: COMPLETED\nBooking status updated]

    D --> H{wallet.balance >= totalAmount?}
    H -->|YES| I[Debit agent wallet\nWalletTransaction DEBIT created]
    H -->|NO| J[❌ Insufficient funds]
    J --> K[Agent adds money or uses Razorpay]
    K --> C

    I --> G

    G --> L[Booking CONFIRMED\nCalculate commission]
    L --> M["listerPrice = base price\nlistingPrice = listerPrice × 110% (Villa DMC margin)\ncustomerPrice = listingPrice × 110% (agent commission)\nLister payout = listerPrice × nights"]

    M --> O2[AgentCommission record created\nStatus: AVAILABLE ✅\nAgent wallet credited immediately]
    M --> O3[ListerPayout record created\nStatus: PENDING_CHECKIN ⏳\nScheduledPayoutDate: checkInDate]

    O2 --> P1[Agent can withdraw commission\nimmediately to bank account]
    O3 --> P2{On check-in date}

    P2 --> Q[Daily cron job at 00:05 AM]
    Q --> R[Razorpay Payout API call\nto lister's saved bank account]
    R --> S[ListerPayout status: PROCESSING\n→ COMPLETED in 2-3 business days]

    P1 --> AB[Agent requests withdrawal\n⚠ Route disabled — planned feature]

    style G fill:#FFE4B5
    style O2 fill:#87CEEB
    style O3 fill:#FFB6C1
    style S fill:#90EE90
```

---

### Detailed Wallet Flow Stages

#### **Stage 1: Payment Collection**

**Scenario A: Payment via Razorpay**
```
1. Agent selects payment method (UPI/Card/Net Banking)
2. Agent completes payment: totalAmount
3. Razorpay webhook triggers: payment.success
4. System creates PaymentTransaction record:
   - amount: totalAmount
   - status: COMPLETED
   - paymentMethod: RAZORPAY_UPI / RAZORPAY_CARD / RAZORPAY_NETBANKING
   - gatewayPaymentId: "pay_xyz123"
5. Booking status updated: PENDING → CONFIRMED (or PARTIALLY_PAID)
```

**Scenario B: Payment via Agent Wallet**
```
1. Agent selects "Pay with Wallet"
2. System checks: SELECT balance FROM wallet_accounts WHERE user_id = agent_id
3. If balance >= totalAmount:
   a. Create DEBIT WalletTransaction
   b. Decrease agent wallet balance
4. If balance < totalAmount:
   - Error: "Insufficient balance. Current: ₹75,000, Required: ₹1,00,000"
   - Options: "Add money to wallet" or "Use Razorpay"
```

#### **Stage 2: Commission Split**

**How pricing tiers translate to the split:**
```javascript
// 3-tier pricing model (per night):
const listerPrice   = 10000;                      // ₹10,000 — lister's base price
const listingPrice  = listerPrice  * 1.10;        // ₹11,000 — after Villa DMC 10% commission
const customerPrice = listingPrice * 1.10;        // ₹12,100 — end customer price (agent 10% added)

// Who earns what (per night):
// Villa DMC earns: listingPrice - listerPrice  = ₹1,000
// Agent earns:     customerPrice - listingPrice = ₹1,100
// Lister receives: listerPrice                  = ₹10,000

// At booking creation (booking.controller.ts):
const totalPrice  = customerPrice * numberOfNights; // e.g. ₹12,100 × 3 = ₹36,300
const serviceFee  = totalPrice * 0.05;              // 5% service fee
const taxAmount   = (totalPrice + serviceFee) * 0.18; // 18% GST
const totalAmount = totalPrice + cleaningFee + serviceFee + taxAmount;

// Lister payout (via ListerPayout on check-in):
const listerPayoutAmount = listerPrice * numberOfNights; // ₹30,000
// Villa DMC's profit = (listingPrice - listerPrice) × nights + serviceFee
// Agent commission   = (customerPrice - listingPrice) × nights
```

**Key Point**: Agent commission is **immediately available** for withdrawal to their bank account, but lister payment is **held** (`PENDING_CHECKIN`) and will be **automatically sent to their bank account** via Razorpay Payout on check-in date.

---

#### **Stage 3: Agent Commission - Immediate Availability**

```mermaid
sequenceDiagram
    participant Booking
    participant PaymentSplit
    participant AgentWallet
    participant AgentCommission
    participant AgentPortal

    Booking->>PaymentSplit: Payment confirmed ₹100,000
    PaymentSplit->>PaymentSplit: Calculate commission: 10% = ₹10,000

    PaymentSplit->>AgentCommission: Create commission record
    AgentCommission->>AgentCommission: status = AVAILABLE<br/>availableAt = NOW()

    PaymentSplit->>AgentWallet: Credit ₹10,000
    AgentWallet->>AgentWallet: balance: ₹20,000 → ₹30,000
    AgentWallet->>AgentWallet: status = COMPLETED

    AgentPortal->>AgentWallet: Check balance
    AgentWallet-->>AgentPortal: ₹30,000 available

    Note over AgentPortal: Agent can withdraw<br/>₹30,000 immediately<br/>without waiting for check-in
```



**Why Immediate?**

- Agent has done their job (created booking, collected payment)
- Commission is their earning, not subject to booking completion
- Encourages agents to use the platform more actively

---

#### **Stage 4: Lister Payment - Direct Bank Transfer on Check-in**

**Payout Schedule:**

```
Booking Created: 2025-11-01 10:00 AM
Check-in Date: 2025-11-20
Check-out Date: 2025-11-23

Lister Payout Record:
- Created: 2025-11-01 10:00 AM
- Amount: ₹88,000
- Status: PENDING_CHECKIN
- Scheduled Payout Date: 2025-11-20
- Bank Account: HDFC Bank ****5678 (lister's saved bank account)
- Description: "Auto-payout on check-in date"

Daily Cron Job (runs at 00:05 AM):
- Date: 2025-11-20 00:05 AM
- Finds all bookings with checkInDate = 2025-11-20
- Initiates Razorpay Payout to lister's bank account
- Updates payout status to PROCESSING

After Razorpay Processes (2-3 business days):
- Status: COMPLETED
- Lister receives ₹88,000 directly in their bank account
- No wallet involved for lister
```

#### **Stage 6: Wallet Top-Up (Adding Money)**

```mermaid
sequenceDiagram
    participant Agent
    participant AgentPortal
    participant WalletAPI
    participant Razorpay
    participant AgentWallet

    Agent->>AgentPortal: View wallet: ₹10,000
    Agent->>AgentPortal: Click "Add Money to Wallet"

    AgentPortal->>AgentPortal: Show amount input
    Agent->>AgentPortal: Enter ₹50,000

    AgentPortal->>WalletAPI: POST /wallet-payment/topup/initiate {amount: 50000}
    WalletAPI->>Razorpay: Create order via Razorpay Orders API
    Razorpay-->>WalletAPI: order_id: "order_abc123"

    WalletAPI-->>AgentPortal: Return payment interface
    AgentPortal->>Agent: Show Razorpay payment modal

    Agent->>Razorpay: Complete payment (UPI/Card)
    Razorpay->>Razorpay: Process payment
    Agent->>WalletAPI: POST /wallet-payment/topup/verify {razorpayPaymentId, razorpayOrderId, razorpaySignature}

    WalletAPI->>AgentWallet: Create CREDIT transaction
    AgentWallet->>AgentWallet: balance: ₹10,000 → ₹60,000

    WalletAPI->>Agent: Push notification: "₹50,000 added successfully"
    WalletAPI->>Agent: Email: "Wallet top-up confirmation"
```



## 7. Admin Verification & Moderation

### Overview

Multi-level verification and moderation system for users, properties, and transactions with comprehensive admin controls.

### Flow Diagram

```mermaid
flowchart TD
    A[Verification Request] --> B{Entity Type}

    B -->|User - Lister| C[Lister Verification Queue]
    B -->|User - Agent| D[Agent Verification Queue]
    B -->|Property| E[Property Review Queue]

    C --> F[Admin Reviews]
    D --> F
    E --> F

    F --> G[Document Verification]
    G --> H[Business License Check]
    H --> I[Tax Registration Check]
    I --> J[Bank Details Validation]
    J --> K[Phone Verification Call]

    K --> L{All Checks Passed?}
    L -->|No| M[Request Additional Info]
    M --> N[User Submits Updates]
    N --> F

    L -->|Yes| O[Admin Approval]
    O --> P{Final Decision}

    P -->|Approve| Q[Activate Account/Property]
    P -->|Reject| R[Rejection with Reason]
    P -->|Suspend| S[Temporary Suspension]

    Q --> T[Send Approval Notification]
    R --> U[Send Rejection Email]
    S --> V[Send Suspension Notice]

    T --> W[Log Admin Action]
    U --> W
    V --> W
```



---

## 8. Commission Management System

### Overview

Two-level commission configuration system allowing admins to set agent commission rates at individual property level or bulk lister level. Commission is stored on the booking at creation time and split immediately after payment.

### Commission Hierarchy

```
User.defaultCommissionRate (Lister-level bulk rate)
         │
         ▼  (auto-propagates to all lister's properties)
Property.agentCommissionRate (per-property override)
         │
         ▼  (copied at booking creation)
Booking.agentCommissionRate + Booking.agentCommissionAmount
         │
         ▼  (split after payment confirmed)
AgentCommission record (AVAILABLE immediately)
```

### Flow Diagram

```mermaid
flowchart TD
    A[Admin sets commission] --> B{Level}

    B -->|Per-Property| C["PUT /admin/properties/:id/commission\n{ commissionRate: 10 }"]
    B -->|Per-Lister Bulk| D["PUT /admin/listers/:id/commission\n{ commissionRate: 8 }"]

    C --> E[Update Property.agentCommissionRate only]
    D --> F[Update User.defaultCommissionRate]
    D --> G[Bulk-update ALL lister's Property.agentCommissionRate in transaction]

    E --> H[Admin Action Log created]
    F --> H
    G --> H

    H --> I[Agent creates booking on this property]
    I --> J[Copy Property.agentCommissionRate → Booking.agentCommissionRate]
    J --> K["agentCommissionAmount = totalPrice × rate / 100"]

    K --> L[Agent pays]
    L --> M[Payment confirmed]
    M --> N["Credit Agent Wallet (+commission)\nStatus: AVAILABLE immediately"]
    M --> O["Lister Payout = totalPrice − commission − platformFee\nStatus: PENDING_CHECKIN (released on check-in)"]
```



### Admin Endpoints


| Method | Path                               | Description                                               |
| ------ | ---------------------------------- | --------------------------------------------------------- |
| `GET`  | `/admin/properties/:id/commission` | Get property's current commission rate                    |
| `PUT`  | `/admin/properties/:id/commission` | Set single property commission rate                       |
| `GET`  | `/admin/listers/:id/commission`    | Get lister's default rate + all property rates            |
| `PUT`  | `/admin/listers/:id/commission`    | Set lister-level rate (bulk updates all their properties) |


### Key Features

- **Per-Property Rate**: Fine-grained control for individual properties
- **Lister Bulk Rate**: `PUT /admin/listers/:id/commission` atomically sets `User.defaultCommissionRate` and updates every `Property.agentCommissionRate` for that lister in a single DB transaction
- **Immutable on Booking**: Commission rate is snapshot onto `Booking` at creation — future rate changes don't affect existing bookings
- **Immediate Commission**: Agent commission credited to wallet immediately on payment (not held until check-in)
- **Audit Log**: Every commission change creates an admin action log entry

---

## 9. Pre-Booking System

### Overview

Direct negotiation channel between Admins and Listers for reserving properties outside the normal agent-booking flow. Admin proposes a price for a date range; lister can accept, reject, or counter-offer. Once agreed, admin records the payment (deposit or full), and dates are blocked on the property calendar.

### Services Used

- **Database**: PostgreSQL — `PreBooking`, `PreBookingNegotiation` tables
- **Notifications**: IN_APP notifications to lister at each stage
- **System Settings**: `PREBOOKING_DEPOSIT_PERCENTAGE` controls deposit split

### Pre-Booking Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: Admin creates pre-booking (initial offer)

    PENDING --> ACCEPTED: Lister accepts offer
    PENDING --> REJECTED: Lister rejects
    PENDING --> NEGOTIATING: Lister sends counter-offer
    PENDING --> CANCELLED: Admin cancels before response
    PENDING --> EXPIRED: 7-day deadline passes

    NEGOTIATING --> ADMIN_ACCEPTED: Admin accepts lister's counter
    NEGOTIATING --> ADMIN_REJECTED: Admin rejects counter
    NEGOTIATING --> NEGOTIATING: Admin sends own counter (lister must re-respond)
    NEGOTIATING --> CANCELLED: Admin cancels
    NEGOTIATING --> EXPIRED: 3-day counter deadline passes

    ADMIN_ACCEPTED --> ACCEPTED: Lister accepts admin's counter
    ADMIN_ACCEPTED --> NEGOTIATING: Lister re-counters
    ADMIN_ACCEPTED --> CANCELLED: Admin cancels

    ACCEPTED --> COMPLETED: Full payment recorded (paymentStatus = COMPLETED)

    note right of ACCEPTED
        paymentStatus transitions:
        PENDING → PARTIALLY_PAID (deposit) → COMPLETED
        PENDING → COMPLETED (full upfront)
    end note
```



### Payment Split Logic

```mermaid
flowchart TD
    A[Pre-booking created with offeredPrice & startDate] --> B[Calculate daysUntilStart]

    B --> C{daysUntilStart >= 15?}

    C -->|YES - Split Payment| D[Read PREBOOKING_DEPOSIT_PERCENTAGE\nfrom System Settings default 25%]
    C -->|NO - Full Upfront| E[isFullPaymentUpfront = true\ninitialPaymentAmount = offeredPrice]

    D --> F["initialPaymentAmount = offeredPrice × depositPct / 100\nremainingPaymentAmount = offeredPrice − initialPaymentAmount\nremainingPaymentDueDate = startDate − 14 days"]

    F --> G[Admin calls POST /pre-bookings/:id/complete-payment]
    E --> G

    G --> H{isFullPaymentUpfront?}
    H -->|YES| I[paymentStatus = COMPLETED\nPre-booking done]
    H -->|NO| J[paymentStatus = PARTIALLY_PAID\nremainingPaymentDueDate set]

    J --> K[Admin calls POST /pre-bookings/:id/pay-remaining before due date]
    K --> L[paymentStatus = COMPLETED\nPre-booking done]
```



### Negotiation Flow

```mermaid
sequenceDiagram
    participant Admin
    participant AdminPortal
    participant PreBookingAPI
    participant Lister
    participant NotificationService

    Admin->>AdminPortal: Create pre-booking (propertyId, dates, offeredPrice)
    AdminPortal->>PreBookingAPI: POST /api/pre-bookings
    PreBookingAPI->>PreBookingAPI: Validate dates & availability
    PreBookingAPI->>PreBookingAPI: Calculate payment split (deposit vs full)
    PreBookingAPI->>PreBookingAPI: Create PENDING pre-booking + INITIAL_OFFER history
    PreBookingAPI->>NotificationService: Notify lister (IN_APP)
    NotificationService->>Lister: New pre-booking request

    alt Lister Accepts
        Lister->>PreBookingAPI: POST /api/pre-bookings/:id/respond { action: "accept" }
        PreBookingAPI->>PreBookingAPI: status = ACCEPTED, paymentStatus = PENDING
        PreBookingAPI->>PreBookingAPI: Block property dates in calendar
        PreBookingAPI->>NotificationService: Notify admin
    else Lister Rejects
        Lister->>PreBookingAPI: POST /api/pre-bookings/:id/respond { action: "reject" }
        PreBookingAPI->>PreBookingAPI: status = REJECTED
    else Lister Counter-offers
        Lister->>PreBookingAPI: POST /api/pre-bookings/:id/respond { action: "negotiate", negotiatedPrice: 90000 }
        PreBookingAPI->>PreBookingAPI: status = NEGOTIATING, expiry reset to 3 days
        PreBookingAPI->>NotificationService: Notify admin of counter-offer

        Admin->>PreBookingAPI: POST /api/pre-bookings/:id/admin-respond
        Note over Admin,PreBookingAPI: { action: "accept" | "reject" | "counter", counterPrice?, note? }
        PreBookingAPI->>PreBookingAPI: Update status (ADMIN_ACCEPTED / ADMIN_REJECTED / NEGOTIATING)
        PreBookingAPI->>NotificationService: Notify lister
    end

    Note over Admin,NotificationService: Once ACCEPTED
    Admin->>PreBookingAPI: POST /api/pre-bookings/:id/complete-payment { paymentTransactionId }
    PreBookingAPI->>PreBookingAPI: Update paymentStatus (PARTIALLY_PAID or COMPLETED)
    PreBookingAPI->>NotificationService: Payment notification to lister

    opt Split payment — remaining balance
        Admin->>PreBookingAPI: POST /api/pre-bookings/:id/pay-remaining { paymentTransactionId }
        PreBookingAPI->>PreBookingAPI: paymentStatus = COMPLETED
        PreBookingAPI->>NotificationService: Remaining payment notification to lister
    end
```



### Endpoints


| Method | Path                                     | Role           | Description                                                    |
| ------ | ---------------------------------------- | -------------- | -------------------------------------------------------------- |
| `POST` | `/api/pre-bookings`                      | Admin          | Create pre-booking request with initial offer                  |
| `POST` | `/api/pre-bookings/:id/respond`          | Lister         | Accept / reject / counter-offer                                |
| `POST` | `/api/pre-bookings/:id/admin-respond`    | Admin          | Accept / reject / counter lister's negotiation                 |
| `POST` | `/api/pre-bookings/:id/complete-payment` | Admin          | Record initial payment (deposit or full)                       |
| `POST` | `/api/pre-bookings/:id/pay-remaining`    | Admin          | Record remaining 75% payment                                   |
| `POST` | `/api/pre-bookings/:id/cancel`           | Admin          | Cancel before lister payment                                   |
| `GET`  | `/api/pre-bookings/all`                  | Admin          | List all pre-bookings (filterable by status, property, lister) |
| `GET`  | `/api/pre-bookings/my`                   | Lister         | List own pre-bookings                                          |
| `GET`  | `/api/pre-bookings/:id`                  | Admin / Lister | Get pre-booking details with negotiation history               |
| `GET`  | `/api/pre-bookings/property/:propertyId` | Admin / Lister | Get pre-bookings for a property                                |


### Key Features

- **Negotiation History**: Every offer/counter/accept/reject stored in `PreBookingNegotiation` table for full audit trail
- **Automatic Payment Split**: System auto-calculates deposit vs full-upfront based on days until check-in (threshold: 15 days)
- **Configurable Deposit %**: Admin can change deposit percentage via System Settings (`PREBOOKING_DEPOSIT_PERCENTAGE`)
- **Expiry Enforcement**: 7-day expiry on initial offers, 3-day expiry on counter-offers (auto-expires to `EXPIRED`)
- **Date Locking**: Dates blocked on lister acceptance, released on rejection/cancellation/expiry
- **IN_APP Notifications**: Lister notified at every stage (new request, payment received, etc.)

---

## 10. System Settings

### Overview

Admin-managed key-value configuration store for platform-wide tuneable parameters. Settings persist in the `system_settings` database table and are read at runtime — no redeployment needed.

### Model


| Field         | Type            | Description                    |
| ------------- | --------------- | ------------------------------ |
| `key`         | String (unique) | Setting identifier             |
| `value`       | String          | Current value                  |
| `description` | String?         | Human-readable explanation     |
| `updatedAt`   | DateTime        | Last update timestamp          |
| `updatedBy`   | Int?            | Admin user ID who last updated |


### Known Setting Keys


| Key                             | Default | Description                                                                                                    |
| ------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| `PREBOOKING_DEPOSIT_PERCENTAGE` | `"25"`  | Percentage of offered price charged as deposit for pre-bookings when check-in is ≥ 15 days away (range: 0–100) |


### Admin Endpoints


| Method | Path                          | Description                                                       |
| ------ | ----------------------------- | ----------------------------------------------------------------- |
| `GET`  | `/admin/system-settings`      | List all settings (merges DB values with defaults for known keys) |
| `PUT`  | `/admin/system-settings/:key` | Update a setting value; body `{ value, description? }`            |


### Key Features

- **Runtime Configuration**: Changes take effect immediately without restart
- **Default Fallback**: If a key is missing from DB, service returns its hardcoded default
- **Audit Log**: Every `PUT` creates an admin action log (who changed what, when)
- **Extensible**: New keys can be added by registering them in `system-setting.service.ts` defaults map

