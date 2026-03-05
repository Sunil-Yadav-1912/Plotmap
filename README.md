# PlotMap -- Map Based Land Ownership Discovery Platform

PlotMap is a **map‑driven land discovery platform** where landowners can
mark their plots on a map, upload ownership documents, and allow buyers,
builders, and investors to discover land opportunities visually.

The platform focuses on solving a major real estate problem: **finding
raw land quickly and transparently**.

------------------------------------------------------------------------

# Vision

Create a **"Google Maps for Land Ownership"** where users can:

-   Discover land parcels visually
-   Contact landowners directly
-   Verify land documents
-   Analyze strategic land opportunities

------------------------------------------------------------------------

# Core Stakeholders

-   Land Owners
-   Builders & Developers
-   Land Investors
-   Brokers
-   Surveyors

------------------------------------------------------------------------

# System Overview

``` mermaid
graph TD

A[Land Owner] --> B[Upload Land Details]
B --> C[Draw Plot Boundary on Map]
C --> D[Upload Ownership Documents]
D --> E[Admin Verification]

F[Buyer / Builder] --> G[Search Map]
G --> H[Apply Filters]
H --> I[View Plot Details]
I --> J[Contact Owner]

E --> I
```

------------------------------------------------------------------------

# Marketplace Problem (Cold Start)

The platform must balance supply and demand.

``` mermaid
flowchart LR

A[Land Owners] --> B[Platform]
C[Buyers] --> B
D[Builders] --> B

B --> E[Transactions]
B --> F[Lead Generation]

style B fill:#f2f2f2,stroke:#333
```

If either side is missing: - No listings → buyers leave - No buyers →
owners don't list

------------------------------------------------------------------------

# Major Blockers

## 1. Land Data Availability

``` mermaid
flowchart TD

A[State Land Records] --> B[Different Formats]
B --> C[Incomplete Data]
C --> D[Hard to Integrate]

A --> E[No Standard APIs]
```

Challenges:

-   Each Indian state has different systems
-   Many records are not digitized
-   Survey data is inconsistent

------------------------------------------------------------------------

## 2. Land Boundary Accuracy

``` mermaid
flowchart LR

A[Owner draws boundary] --> B[GPS Accuracy Issues]
B --> C[Incorrect Plot Shape]
C --> D[Data Reliability Problem]
```

Many landowners don't know exact boundaries.

------------------------------------------------------------------------

## 3. Ownership Verification

``` mermaid
flowchart TD

A[Upload Documents] --> B[Admin Review]
B --> C{Valid?}
C -->|Yes| D[Verified Listing]
C -->|No| E[Rejected Listing]
```

Problems:

-   Fake sale deeds
-   Litigation
-   Multiple claimants

------------------------------------------------------------------------

# Product Development Workflow

## Phase 1 -- Problem Validation

``` mermaid
flowchart LR

A[Interview Builders] --> D[Validate Problem]
B[Interview Brokers] --> D
C[Interview Investors] --> D
```

Goal: Understand real pain points.

------------------------------------------------------------------------

## Phase 2 -- MVP Development

``` mermaid
flowchart TD

A[Map Interface] --> B[Draw Land Boundary]
B --> C[Save Plot]
C --> D[Create Listing]
D --> E[Search & Filters]
E --> F[Contact Owner]
```

MVP Features:

-   Map based plot drawing
-   Land listings
-   Search filters
-   Owner contact

------------------------------------------------------------------------

# System Architecture

``` mermaid
flowchart TD

A[Frontend React App] --> B[API Layer]

B --> C[Laravel Backend]

C --> D[(PostgreSQL + PostGIS)]
C --> E[Document Storage]
C --> F[Search Engine]

B --> G[Mapbox / Google Maps API]
```

Key Components:

Frontend - React - Mapbox GL

Backend - Laravel - REST API

Database - PostgreSQL + PostGIS

------------------------------------------------------------------------

# Data Model

``` mermaid
erDiagram

USER {
int id
string name
string email
string role
}

LAND_PLOT {
int id
float area
string location
geojson boundary
int owner_id
}

DOCUMENT {
int id
int plot_id
string document_type
string file_path
}

USER ||--o{ LAND_PLOT : owns
LAND_PLOT ||--o{ DOCUMENT : has
```

------------------------------------------------------------------------

# Competitor Landscape

``` mermaid
quadrantChart
    title Property Platform Landscape
    x-axis Traditional Listings --> Map Based Platforms
    y-axis Low Data Intelligence --> High Data Intelligence

    MagicBricks: [0.3, 0.4]
    99acres: [0.35, 0.45]
    NoBroker: [0.4, 0.5]
    PlotMap Vision: [0.8, 0.9]
```

Current Platforms: - MagicBricks - 99acres - NoBroker

But none provide a **map based land ownership layer**.

------------------------------------------------------------------------

# Growth Strategy

``` mermaid
flowchart TD

A[Start With One City] --> B[Acquire Brokers]
B --> C[Upload Bulk Land Data]
C --> D[Attract Builders]
D --> E[Increase Transactions]
E --> F[Monetization]
```

Initial markets: - Pune - Gurgaon - Hyderabad outskirts

------------------------------------------------------------------------

# Revenue Model

``` mermaid
flowchart LR

A[Premium Listings] --> D[Revenue]
B[Builder Subscriptions] --> D
C[Lead Generation Fees] --> D
E[Legal Services Commission] --> D
```

Revenue streams:

-   Featured listings
-   Builder subscriptions
-   Lead fees
-   Legal services

------------------------------------------------------------------------

# Long Term Vision

PlotMap could evolve into:

-   Land intelligence platform
-   Builder acquisition tool
-   Urban planning dataset
-   Government land integration layer

Goal:

**Become the central map layer for land discovery.**
