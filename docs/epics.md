# Vins Trans Demo - Epic Breakdown

**Author:** Pras
**Date:** 2025-11-09
**Project Level:** N/A
**Target Scale:** MVP Phase 1 & 2

---

## Overview

This document provides the complete epic and story breakdown for Vins Trans Demo, decomposing the requirements from the [PRD](./PRD.md) into implementable stories.

**Epic Structure:**
1. **Foundation & Infrastructure** - Establish project foundation and basic vehicle catalog display
2. **Price Visibility & Simplified Cards** - MVP Phase 1 quick wins for price visibility and card design
3. **Booking & Contact Integration** - Enable seamless booking flow via WhatsApp
4. **Filter System** - Enable users to filter vehicles by brand, price, and capacity
5. **Enhanced Detail Viewing** - Improve vehicle detail viewing experience

**Coverage:**
- All 18 functional requirements from PRD covered
- MVP Phase 1: Epics 1, 2, 3
- MVP Phase 2: Epics 4, 5
- Sequential ordering with no forward dependencies
- Vertically sliced stories for complete functionality delivery

---

## Epic 1: Foundation & Infrastructure

**Goal:** Establish project foundation and basic vehicle catalog display. This epic creates the foundation that enables all subsequent features, including project setup, data structure, and basic catalog functionality.

**Covers FRs:** FR-1.1 (Vehicle Catalog Display), FR-5.1 (Vehicle Data Management), Foundation requirements

---

### Story 1.1: Project Setup & Infrastructure

As a **developer**,
I want **project infrastructure and build system configured**,
So that **all subsequent development work has a solid foundation**.

**Acceptance Criteria:**

**Given** the project uses Better-T-Stack monorepo structure
**When** I run the development setup
**Then** the project should have:
- Next.js frontend configured (`apps/web/`)
- Hono backend server configured (`apps/server/`)
- tRPC API layer configured (`packages/api/`)
- Database schema setup with Drizzle ORM (`packages/db/`)
- Authentication configured with Better Auth (`packages/auth/`)
- Turborepo build system working
- Development server starts successfully
- Hot reload working for both frontend and backend

**And** the project structure follows Better-T-Stack conventions
**And** all dependencies are installed and working
**And** TypeScript configuration is properly set up across workspaces

**Prerequisites:** None (this is the first story)

**Technical Notes:**
- Verify existing Better-T-Stack setup is complete
- Ensure all workspaces are properly configured
- Test that `bun run dev` starts all services
- Verify tRPC connection between frontend and backend works
- Check that database connection is configured

---

### Story 1.2: Vehicle Data Model & Schema

As a **developer**,
I want **vehicle data model and database schema defined**,
So that **vehicle information can be stored and retrieved for the catalog**.

**Acceptance Criteria:**

**Given** the database is configured
**When** I create the vehicle schema
**Then** the schema should include:
- Vehicle ID (primary key)
- Name (string, required)
- Brand (string, required)
- Price (number, required)
- Capacity (number, required - passenger count)
- Category (enum: Economy, Premium, Luxury)
- Description (text, optional)
- Images (array of image URLs)
- Features (array of strings, optional)
- Specifications (JSON object, optional)
- Created/updated timestamps

**And** the schema supports filtering by:
- Brand
- Price range (min/max)
- Capacity range
- Category

**And** indexes are created for efficient filtering queries
**And** the schema is migrated to the database successfully

**Prerequisites:** Story 1.1 (Project Setup)

**Technical Notes:**
- Use Drizzle ORM schema definition
- Define proper types in TypeScript
- Create indexes on brand, price, capacity, category fields
- Consider future filter requirements (FR-3.1, FR-3.2, FR-3.3)
- Ensure schema supports SEO metadata (FR-5.1)

---

### Story 1.3: Vehicle Data Import & Seeding

As a **developer**,
I want **vehicle data imported from existing website**,
So that **the catalog has initial vehicle data to display**.

**Acceptance Criteria:**

**Given** the vehicle schema is created
**When** I run the data import script
**Then** the script should:
- Extract vehicle data from https://vinstransindonesia.com/
- Transform data to match schema structure
- Import all vehicles (15+ vehicles expected)
- Handle image URLs properly
- Categorize vehicles (Economy, Premium, Luxury) based on price
- Validate data (price ranges, capacity limits)

**And** all vehicles are successfully imported
**And** data validation passes (no invalid records)
**And** images are accessible and properly formatted
**And** price ranges are correct (Rp 450K - Rp 1.5M+)

**Prerequisites:** Story 1.2 (Vehicle Data Model)

**Technical Notes:**
- Create data extraction script (web scraping or manual import)
- Implement data transformation logic
- Add validation for price ranges and capacity
- Handle image optimization (can be deferred to later story)
- Create seed script for development/testing
- Consider bulk import capability (FR-5.1)

---

### Story 1.4: Basic Vehicle Catalog API Endpoint

As a **developer**,
I want **tRPC endpoint to fetch vehicle catalog**,
So that **the frontend can display vehicle listings**.

**Acceptance Criteria:**

**Given** vehicle data exists in database
**When** I call the vehicle catalog endpoint
**Then** the endpoint should:
- Return list of all vehicles
- Include: id, name, brand, price, capacity, category, primary image
- Support pagination (optional for MVP)
- Return data in consistent format
- Handle errors gracefully

**And** the endpoint is type-safe (tRPC)
**And** response time is acceptable (< 500ms)
**And** the endpoint is accessible from frontend

**Prerequisites:** Story 1.3 (Vehicle Data Import)

**Technical Notes:**
- Create tRPC router for vehicles
- Define input/output types
- Implement basic query (get all vehicles)
- Add error handling
- Consider future filtering needs (will extend in Epic 4)
- Ensure type safety throughout

---

### Story 1.5: Vehicle Catalog Display (Grid Layout)

As a **user**,
I want **to see vehicles displayed in a grid layout**,
So that **I can browse available vehicles easily**.

**Acceptance Criteria:**

**Given** I visit the vehicle catalog page
**When** the page loads
**Then** I should see:
- Grid layout displaying vehicles
- Responsive design (mobile, tablet, desktop)
- Each card shows: image, name, brand, price, capacity
- Consistent card spacing and aspect ratio
- Lazy loading for cards below the fold
- Loading state while data fetches

**And** the layout adapts to screen size:
- Mobile: 1 column
- Tablet: 2 columns
- Desktop: 3-4 columns

**And** cards are clickable (navigate to detail view)
**And** images load progressively with placeholder
**And** the page meets Core Web Vitals (LCP < 2.5s)

**Prerequisites:** Story 1.4 (Vehicle Catalog API)

**Technical Notes:**
- Use Next.js Image component for optimization
- Implement responsive grid (CSS Grid or Flexbox)
- Add lazy loading with Intersection Observer
- Create VehicleCard component
- Ensure accessibility (keyboard navigation, screen reader support)
- Test on multiple screen sizes
- Covers FR-1.1 (Vehicle Catalog Display)

---

## Epic 2: Price Visibility & Simplified Cards

**Goal:** Implement MVP Phase 1 quick wins for price visibility and simplified card design. This epic addresses the core UX problems of price visibility and visual clutter.

**Covers FRs:** FR-2.1 (Hero Price Display), FR-2.2 (Card Price Display), FR-2.3 (Category Price Ranges), FR-1.2 (Vehicle Card Design), FR-6.1 (Progressive Disclosure)

---

### Story 2.1: Hero Section Price Display

As a **user**,
I want **to see the starting price range in the hero section**,
So that **I know immediately what budget I need**.

**Acceptance Criteria:**

**Given** I visit the homepage
**When** the page loads
**Then** I should see in the hero section:
- "Mulai dari Rp 450,000" prominently displayed
- Price range visible without scrolling
- Clear, readable typography
- Consistent with brand design

**And** the price is dynamically calculated from actual vehicle data
**And** the price updates if vehicle data changes
**And** the hero section is responsive (mobile and desktop)

**Prerequisites:** Story 1.4 (Vehicle Catalog API)

**Technical Notes:**
- Create Hero component
- Calculate minimum price from vehicle data
- Ensure price is formatted consistently (Rp XXX,XXX)
- Make price prominent but not overwhelming
- Test on mobile devices
- Covers FR-2.1 (Hero Section Price Display)

---

### Story 2.2: Vehicle Card Price Display

As a **user**,
I want **to see price prominently on each vehicle card**,
So that **I don't need to click to see pricing information**.

**Acceptance Criteria:**

**Given** I'm viewing the vehicle catalog
**When** I see vehicle cards
**Then** each card should display:
- Price prominently (large, bold text)
- Format: "Rp XXX,XXX" (consistent formatting)
- "Budget-friendly" badge for vehicles under Rp 500K
- Price visible without hovering or clicking

**And** price is the most prominent text element after vehicle name
**And** price color contrasts well with background
**And** price is readable on mobile devices
**And** price updates dynamically if data changes

**Prerequisites:** Story 1.5 (Vehicle Catalog Display)

**Technical Notes:**
- Update VehicleCard component
- Add price formatting utility function
- Implement badge logic for "Budget-friendly"
- Ensure visual hierarchy (price prominence)
- Test price display on all screen sizes
- Covers FR-2.2 (Vehicle Card Price Display)

---

### Story 2.3: Category-Based Price Ranges

As a **user**,
I want **to see price ranges by vehicle category**,
So that **I understand the pricing structure quickly**.

**Acceptance Criteria:**

**Given** I'm viewing the catalog
**When** I see category sections or filter area
**Then** I should see price ranges displayed:
- Economy: Rp 450K - Rp 600K
- Premium: Rp 600K - Rp 1M
- Luxury: Rp 1M+

**And** price ranges are calculated from actual vehicle data
**And** ranges update if vehicle prices change
**And** ranges are clearly labeled and easy to understand
**And** ranges help me understand which category fits my budget

**Prerequisites:** Story 2.2 (Vehicle Card Price Display)

**Technical Notes:**
- Calculate price ranges from vehicle data by category
- Display ranges in category section or filter area
- Create utility function for range calculation
- Ensure ranges are accurate and update dynamically
- Consider where to display (category section vs filter area)
- Covers FR-2.3 (Category-Based Price Ranges)

---

### Story 2.4: Simplified Vehicle Card Design

As a **user**,
I want **vehicle cards to show only essential information**,
So that **I can quickly scan and compare vehicles without visual clutter**.

**Acceptance Criteria:**

**Given** I'm viewing vehicle cards
**When** I see the card design
**Then** each card should show only:
- Vehicle image (no text overlay)
- Vehicle name
- Price (prominent)
- Capacity (passenger count)
- CTA button ("Pesan Sekarang")

**And** detailed information is moved to detail view/modal
**And** cards have increased spacing and white space
**And** images have standardized aspect ratio
**And** cards have hover states for progressive disclosure
**And** visual hierarchy guides my attention

**Prerequisites:** Story 2.2 (Vehicle Card Price Display)

**Technical Notes:**
- Redesign VehicleCard component
- Remove clutter (move details to detail view)
- Implement standardized image aspect ratio
- Add hover states for additional info
- Improve spacing and white space
- Ensure cards are scannable and not overwhelming
- Test visual hierarchy and readability
- Covers FR-1.2 (Vehicle Card Design) and FR-6.1 (Progressive Disclosure)

---

## Epic 3: Booking & Contact Integration

**Goal:** Enable seamless booking flow via WhatsApp while improving transparency about booking process and policies.

**Covers FRs:** FR-4.1 (WhatsApp Integration), FR-4.2 (Booking Information Display)

---

### Story 3.1: WhatsApp CTA Integration

As a **user**,
I want **to contact admin via WhatsApp directly from vehicle cards**,
So that **I can inquire about booking without leaving the website**.

**Acceptance Criteria:**

**Given** I'm viewing a vehicle card or detail page
**When** I click the WhatsApp CTA button
**Then** WhatsApp should open with:
- Pre-filled message: "Halo, saya tertarik dengan [Vehicle Name]"
- Deep link works for WhatsApp Web and mobile app
- Fallback for browsers that don't support deep linking
- Error handling if WhatsApp is not installed

**And** the CTA button is prominent and clear
**And** the button works on both mobile and desktop
**And** the message template includes vehicle details
**And** the integration is secure (URL validation, sanitized messages)

**Prerequisites:** Story 2.4 (Simplified Vehicle Card Design)

**Technical Notes:**
- Create WhatsApp deep link utility
- Implement pre-filled message template
- Add fallback for unsupported browsers
- Handle error cases (WhatsApp not installed)
- Ensure security (URL validation, message sanitization)
- Test on mobile and desktop
- Test with WhatsApp Web and mobile app
- Covers FR-4.1 (WhatsApp Integration)

---

### Story 3.2: Booking Information Display

As a **user**,
I want **to understand how booking works and what policies apply**,
So that **I know what to expect before contacting admin**.

**Acceptance Criteria:**

**Given** I visit the website
**When** I look for booking information
**Then** I should find:
- "Cara Kerja" section with step-by-step booking process
- Policy page with clear terms and conditions
- FAQ section answering common questions
- Contact information prominently displayed

**And** the information is easy to find and navigate
**And** the content is clear and understandable
**And** the information addresses common user questions
**And** the pages are mobile-friendly

**Prerequisites:** Story 3.1 (WhatsApp CTA Integration)

**Technical Notes:**
- Create "Cara Kerja" page/section
- Create policy page
- Create FAQ section
- Add navigation to these pages
- Ensure content is clear and helpful
- Test mobile responsiveness
- Consider SEO for these pages
- Covers FR-4.2 (Booking Information Display)

---

## Epic 4: Filter System

**Goal:** Enable users to filter vehicles by brand, price, and capacity with real-time results update.

**Covers FRs:** FR-3.1 (Brand Filter), FR-3.2 (Price Range Filter), FR-3.3 (Capacity Filter), FR-3.4 (Filter State Management), FR-6.2 (Loading & Feedback States)

---

### Story 4.1: Brand Filter Implementation

As a **user**,
I want **to filter vehicles by brand**,
So that **I can quickly find vehicles from preferred brands**.

**Acceptance Criteria:**

**Given** I'm viewing the vehicle catalog
**When** I click on a brand logo/chip
**Then** the catalog should:
- Filter to show only vehicles from that brand
- Update results in real-time (no page reload)
- Show active filter indicator
- Allow multiple brand selection
- Display empty state if no vehicles match

**And** I can remove individual brand filters
**And** I can clear all brand filters
**And** filter state is visible and clear
**And** loading state shows while filtering

**Prerequisites:** Story 1.5 (Vehicle Catalog Display), Story 2.4 (Simplified Vehicle Card Design)

**Technical Notes:**
- Create brand filter component
- Implement client-side or server-side filtering
- Add filter state management
- Create filter chips UI
- Implement real-time results update
- Add empty state component
- Ensure accessibility (keyboard navigation, screen reader support)
- Test filter performance (< 500ms update)
- Covers FR-3.1 (Brand Filter) and FR-6.2 (Loading States)

---

### Story 4.2: Price Range Filter Implementation

As a **user**,
I want **to filter vehicles by price range**,
So that **I can find vehicles within my budget**.

**Acceptance Criteria:**

**Given** I'm viewing the vehicle catalog
**When** I select a price range filter
**Then** the catalog should:
- Show predefined ranges: Under Rp 500K, Rp 500K-800K, Rp 800K-1.2M, Above Rp 1.2M
- Or allow slider for custom range
- Update results in real-time
- Show active filter indicator
- Display empty state if no vehicles match

**And** I can combine price filter with other filters
**And** I can clear price filter
**And** filter state is clear and visible
**And** loading state shows while filtering

**Prerequisites:** Story 4.1 (Brand Filter Implementation)

**Technical Notes:**
- Create price range filter component
- Implement predefined range buttons
- Consider slider for custom range (optional)
- Add filter state management
- Implement real-time filtering
- Ensure price range logic is correct
- Test with various price combinations
- Covers FR-3.2 (Price Range Filter)

---

### Story 4.3: Capacity Filter Implementation

As a **user**,
I want **to filter vehicles by passenger capacity**,
So that **I can find vehicles that fit my group size**.

**Acceptance Criteria:**

**Given** I'm viewing the vehicle catalog
**When** I select a capacity filter
**Then** the catalog should:
- Show quick select buttons: 4-6, 7-10, 11-15, 15+ penumpang
- Update results in real-time
- Show active filter indicator
- Display empty state if no vehicles match

**And** I can combine capacity filter with other filters
**And** I can clear capacity filter
**And** filter state is clear and visible
**And** loading state shows while filtering

**Prerequisites:** Story 4.2 (Price Range Filter Implementation)

**Technical Notes:**
- Create capacity filter component
- Implement quick select buttons
- Add filter state management
- Implement real-time filtering
- Ensure capacity range logic is correct
- Test with various capacity combinations
- Covers FR-3.3 (Capacity Filter)

---

### Story 4.4: Filter State Management & URL Persistence

As a **user**,
I want **filter state to be preserved in URL**,
So that **I can share filtered views and use browser back/forward**.

**Acceptance Criteria:**

**Given** I apply filters to the catalog
**When** filters are active
**Then** the URL should:
- Reflect current filter state (query parameters)
- Allow sharing filtered view via URL
- Support browser back/forward navigation
- Preserve filter state on page refresh

**And** filter state is clearly visible (active filter chips)
**And** I can see which filters are applied
**And** URL updates without page reload
**And** filter state syncs with URL parameters

**Prerequisites:** Story 4.3 (Capacity Filter Implementation)

**Technical Notes:**
- Implement URL state management (Next.js useSearchParams or similar)
- Sync filter state with URL query parameters
- Handle browser history (back/forward)
- Preserve state on refresh
- Create filter state utility functions
- Test URL sharing functionality
- Ensure URL parameters are clean and readable
- Covers FR-3.4 (Filter State Management)

---

## Epic 5: Enhanced Detail Viewing

**Goal:** Improve vehicle detail viewing experience with image gallery, lightbox, and detailed information display.

**Covers FRs:** FR-1.3 (Vehicle Detail Viewing), FR-6.3 (Mobile Optimization)

---

### Story 5.1: Vehicle Detail Page/Modal

As a **user**,
I want **to see detailed vehicle information in an organized view**,
So that **I can make an informed decision about booking**.

**Acceptance Criteria:**

**Given** I click on a vehicle card
**When** the detail view opens
**Then** I should see:
- Vehicle detail page or modal
- Tabs for: Overview, Features, Specs
- All vehicle information organized clearly
- Easy navigation between tabs
- Close/back button to return to catalog

**And** the detail view is responsive (mobile and desktop)
**And** the view loads quickly
**And** the information is well-organized and readable
**And** I can easily navigate back to catalog

**Prerequisites:** Story 2.4 (Simplified Vehicle Card Design)

**Technical Notes:**
- Create VehicleDetail component (page or modal)
- Implement tab navigation
- Organize information into Overview, Features, Specs
- Ensure responsive design
- Add navigation/close functionality
- Test on mobile and desktop
- Consider modal vs page (modal might be better for MVP)
- Covers FR-1.3 (Vehicle Detail Viewing) partially

---

### Story 5.2: Image Gallery with Thumbnail Navigation

As a **user**,
I want **to browse multiple vehicle images easily**,
So that **I can see the vehicle from different angles**.

**Acceptance Criteria:**

**Given** I'm viewing vehicle details
**When** I see the image gallery
**Then** I should see:
- Main image display
- Thumbnail navigation below main image
- Ability to click thumbnails to change main image
- Smooth transitions between images
- Loading states for images

**And** the gallery works on mobile (touch-friendly)
**And** images load progressively
**And** the gallery is accessible (keyboard navigation)
**And** the gallery performs well (smooth transitions)

**Prerequisites:** Story 5.1 (Vehicle Detail Page/Modal)

**Technical Notes:**
- Create ImageGallery component
- Implement thumbnail navigation
- Add image transition animations
- Ensure mobile touch support
- Add keyboard navigation
- Optimize image loading
- Test on various devices
- Covers FR-1.3 (Vehicle Detail Viewing) partially

---

### Story 5.3: Lightbox with Zoom Functionality

As a **user**,
I want **to view vehicle images in full screen with zoom**,
So that **I can see details clearly without manual browser zoom**.

**Acceptance Criteria:**

**Given** I'm viewing vehicle images
**When** I click on an image
**Then** a lightbox should open showing:
- Full-screen image display
- Zoom functionality (pinch on mobile, scroll on desktop)
- Close button to exit lightbox
- Navigation to next/previous images
- Smooth animations

**And** the lightbox works on mobile (swipe gestures)
**And** zoom is smooth and responsive
**And** the lightbox is accessible (keyboard navigation, ESC to close)
**And** the lightbox performs well

**Prerequisites:** Story 5.2 (Image Gallery with Thumbnail Navigation)

**Technical Notes:**
- Create Lightbox component
- Implement zoom functionality
- Add swipe gestures for mobile
- Add keyboard navigation (arrow keys, ESC)
- Ensure smooth animations
- Test on mobile and desktop
- Consider using a library (react-image-gallery, yet-another-react-lightbox)
- Covers FR-1.3 (Vehicle Detail Viewing) and FR-6.3 (Mobile Optimization)

---

## Epic Breakdown Summary

**Total Epics:** 5
**Total Stories:** 18

**Epic Distribution:**
- Epic 1 (Foundation): 5 stories
- Epic 2 (Price Visibility): 4 stories
- Epic 3 (Booking Integration): 2 stories
- Epic 4 (Filter System): 4 stories
- Epic 5 (Detail Viewing): 3 stories

**Coverage:**
- ✅ All 18 functional requirements covered
- ✅ MVP Phase 1: Epics 1, 2, 3 (11 stories)
- ✅ MVP Phase 2: Epics 4, 5 (7 stories)
- ✅ Sequential ordering with no forward dependencies
- ✅ Vertically sliced stories for complete functionality
- ✅ BDD acceptance criteria for each story
- ✅ Foundation epic establishes infrastructure

**Next Steps:**
1. Architecture workflow will provide technical design details
2. Stories are ready for implementation planning
3. Each story is sized for single-session completion
4. Dependencies are clear and sequential

---

_For implementation: Use the `create-story` workflow to generate individual story implementation plans from this epic breakdown._

