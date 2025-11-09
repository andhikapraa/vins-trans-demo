# Vins Trans Demo - UX Design Specification

_Created on 2025-11-09 by Pras_
_Generated using BMad Method - Create UX Design Workflow v1.0_

---

## Executive Summary

Vins Trans Demo adalah proyek peningkatan pengalaman pengguna untuk website VINS TRANS INDONESIA. Proyek ini bertujuan untuk mengeliminasi masalah UX yang telah diidentifikasi melalui heuristic review, dengan fokus pada implementasi cepat dan dampak tinggi. Transformasi dari website yang membutuhkan intervensi admin menjadi self-service tool yang efektif.

**Design Inspiration:** Website existing (https://vinstransindonesia.com/) dengan perbaikan UX yang signifikan.

---

## 1. Project Understanding & Context

### 1.1 Project Vision

**Vision:** Transformasi website VINS TRANS INDONESIA dari katalog statis menjadi self-service tool yang efektif, mengurangi dependency pada admin dan meningkatkan conversion rate melalui quick wins dengan dampak tinggi.

**Core Experience:** Quick vehicle discovery dengan filtering - pengguna dapat menemukan kendaraan yang sesuai dengan kebutuhan dan budget dalam hitungan detik.

**Desired Emotional Response:** 
- **Empowered** - Pengguna merasa mampu menemukan kendaraan sendiri tanpa bantuan admin
- **Efficient** - Proses pencarian cepat dan tidak membuang waktu
- **Confident** - Informasi jelas memungkinkan keputusan yang tepat
- **Relieved** - Tidak ada frustrasi dari informasi yang tidak jelas

### 1.2 Target Users

**Primary Users:** Keluarga dan Traveler yang mencari layanan rental mobil untuk:
- Perjalanan keluarga (liburan, acara keluarga)
- Perjalanan bisnis atau pribadi di area Jakarta dan sekitarnya
- Kebutuhan transportasi dengan driver untuk kenyamanan dan keamanan

**User Needs:**
1. **Harga** - Prioritas utama sebelum mempertimbangkan booking
2. **Ketersediaan** - Apakah kendaraan tersedia pada tanggal yang diinginkan
3. **Kapasitas** - Berapa banyak penumpang yang dapat ditampung
4. **Preferensi** - Brand, jenis, fitur kendaraan

### 1.3 Platform Requirements

**Platform:** Web Application (Next.js)
- Browser-based (desktop dan mobile responsive)
- Mobile-first approach (banyak pengguna mobile)
- Responsive breakpoints: Mobile (< 768px), Tablet (768px - 1024px), Desktop (> 1024px)

### 1.4 Existing Website Analysis

**Current Design Elements (from https://vinstransindonesia.com/):**
- Hero section dengan carousel/slider
- Vehicle cards dengan informasi: gambar, harga (Rp 450K - Rp 1.5M), package info, kapasitas
- WhatsApp integration prominent (orange buttons #F28504)
- Navigation: Beranda, Tentang Kami, Galeri Kami, Kontak Kami
- Brand logos carousel (horizontal scrolling, not clickable)
- Testimonials section
- Trust indicators (BUMN & SWASTA company logos)

**Current UX Issues Identified:**
1. Tidak ada fungsi filter - brand logos tidak clickable
2. Tidak ada informasi rentang harga di hero
3. Harga tidak selalu visible (beberapa show "Contact for price")
4. Desain visual terlalu ramai - informasi terlalu banyak di kartu
5. Tampilan detail tidak efisien
6. Tidak ada filter rentang harga

**Design Elements to Preserve:**
- Professional, trustworthy feel
- WhatsApp integration prominence
- Brand trust elements (testimonials, company logos)
- Clean card-based layout foundation

**Design Elements to Improve:**
- Add filter functionality
- Simplify vehicle cards
- Make price always visible
- Improve visual hierarchy
- Add price range information

---

## 2. Design System Foundation

### 2.1 Design System Choice

**Selected Design System:** shadcn/ui

**Rationale:**
- Modern, customizable component library built on Radix UI primitives
- Tailwind CSS-based (aligns with Next.js best practices)
- Fully accessible (WCAG compliant out of the box)
- Copy-paste components (not npm dependency) - full control over customization
- Perfect for customizing to match existing brand while maintaining modern UX patterns
- Excellent TypeScript support
- Active community and documentation

**Provides:**
- Button components (primary, secondary, variants)
- Form components (inputs, selects, checkboxes)
- Card components (perfect for vehicle cards)
- Dialog/Modal components
- Badge components (for price badges)
- Dropdown menus (for filters)
- Accordion components (for progressive disclosure)
- Skeleton loaders (for loading states)

**Customization Needs:**
- Vehicle card component (custom design)
- Filter chips component (custom)
- Image gallery component (custom)
- Price display components (custom styling)

---

## 3. Core User Experience

### 3.1 Defining Experience

**The ONE Experience:** "Quick vehicle discovery with instant filtering - find your perfect rental car in seconds"

**Core Mechanics:**
- **User Goal:** Find vehicle matching budget, capacity, and brand preference
- **Trigger:** Visit catalog page → see vehicles → apply filters
- **Feedback:** Real-time results update as filters change
- **Success:** See filtered results matching criteria, price visible, ready to book
- **Errors:** Empty state with helpful message, clear filter options

**Standard Pattern:** E-commerce filtering pattern (similar to Traveloka, Booking.com, Tokopedia)
- Filter sidebar/bar with multiple criteria
- Real-time results update
- Active filter indicators
- Clear all filters option

**No Novel Patterns Required:** Standard e-commerce filtering patterns apply perfectly.

### 3.2 Core Experience Principles

**Speed:** Key actions should feel instant - filter results update in < 500ms, page loads in < 2.5s

**Guidance:** Minimal hand-holding - clear visual hierarchy guides attention, but users can explore freely

**Flexibility:** Balance between simplicity and control - simple defaults with option to refine (progressive disclosure)

**Feedback:** Immediate and clear - loading states, filter updates, empty states all communicate clearly

---

## 4. Visual Foundation

### 4.1 Color System

**Brand Colors (Inspired by Existing Site):**

**Primary Color:** Orange #F28504 (rgb(242, 133, 4))
- Used for: Primary CTAs, WhatsApp buttons, active filter states, price highlights
- Rationale: Matches existing website, creates trust and action-oriented feel
- Psychology: Energy, friendliness, approachability

**Secondary Color:** Deep Blue #1E3A5F (professional, trustworthy)
- Used for: Headers, navigation, important information
- Rationale: Complements orange, adds professional credibility
- Psychology: Trust, reliability, professionalism

**Semantic Colors:**
- **Success:** Green #10B981 (confirmations, success states)
- **Warning:** Amber #F59E0B (important notices)
- **Error:** Red #EF4444 (errors, destructive actions)
- **Info:** Blue #3B82F6 (informational messages)

**Neutral Palette:**
- **Background:** White #FFFFFF (primary), Light Gray #F9FAFB (secondary)
- **Text:** Dark Gray #111827 (primary), Medium Gray #6B7280 (secondary)
- **Borders:** Light Gray #E5E7EB
- **Cards:** White with subtle shadow

**Color Usage:**
- **Price Display:** Orange (#F28504) for prominent price display
- **Budget Badge:** Green (#10B981) for "Budget-friendly" vehicles
- **Filter Active State:** Orange (#F28504) background
- **WhatsApp CTA:** Orange (#F28504) with white text

### 4.2 Typography

**Font Families:**
- **Headings:** Inter (or system sans-serif) - Modern, readable
- **Body:** Inter (or system sans-serif) - Consistent with headings
- **Monospace:** JetBrains Mono (for technical info if needed)

**Type Scale:**
- **H1:** 2.5rem (40px) - Hero headings
- **H2:** 2rem (32px) - Section headings
- **H3:** 1.5rem (24px) - Subsection headings
- **H4:** 1.25rem (20px) - Card titles
- **Body:** 1rem (16px) - Default text
- **Small:** 0.875rem (14px) - Secondary information
- **Tiny:** 0.75rem (12px) - Labels, captions

**Font Weights:**
- **Bold (700):** Headings, Price display, CTAs
- **Semibold (600):** Subheadings, Important labels
- **Regular (400):** Body text
- **Medium (500):** Emphasis within body

**Line Heights:**
- Headings: 1.2
- Body: 1.6
- Small text: 1.5

### 4.3 Spacing & Layout

**Base Unit:** 4px system

**Spacing Scale:**
- xs: 4px
- sm: 8px
- md: 16px
- lg: 24px
- xl: 32px
- 2xl: 48px
- 3xl: 64px

**Layout Grid:**
- **Desktop:** 12-column grid, max-width 1280px container
- **Tablet:** 8-column grid
- **Mobile:** 4-column grid (single column for cards)

**Container Widths:**
- Mobile: Full width with 16px padding
- Tablet: Max-width 768px with 24px padding
- Desktop: Max-width 1280px with 32px padding

---

## 5. Design Direction

### 5.1 Chosen Design Approach

**Direction:** "Spacious Explorer" - Clean, scannable, filter-first

**Layout Decisions:**
- **Navigation:** Top navigation bar (desktop), hamburger menu (mobile)
- **Content Structure:** Single-column main content with filter sidebar (desktop), filter bar above content (mobile)
- **Content Organization:** Card-based grid layout
- **Filter Placement:** Sticky sidebar (desktop), collapsible bar above content (mobile)

**Hierarchy Decisions:**
- **Visual Density:** Balanced - enough white space for scanning, but information-rich
- **Header Emphasis:** Bold, clear section headers
- **Content Focus:** Imagery + Price prominent, details progressive

**Interaction Decisions:**
- **Primary Action Pattern:** Inline CTAs on cards, modal for detail view
- **Information Disclosure:** Progressive - cards show essentials, detail modal shows full info
- **User Control:** Flexible - users can filter freely, clear all easily

**Visual Style Decisions:**
- **Weight:** Balanced - clean but not minimal, professional but approachable
- **Depth Cues:** Subtle elevation - cards have light shadow, hover states lift slightly
- **Border Style:** Subtle - light borders on cards, no heavy outlines

**Rationale:**
- Maintains professional feel of existing site
- Improves scannability (less clutter)
- Makes filters prominent and accessible
- Price visibility addresses core UX problem
- Mobile-first ensures great mobile experience

---

## 6. User Journey Flows

### 6.1 Primary User Journey: Vehicle Discovery & Booking

**Journey:** Find and book rental vehicle

**Flow Approach:** Filter-first discovery with progressive detail disclosure

**Flow Steps:**

**Step 1: Landing / Catalog Page**
- **User sees:**
  - Hero section with "Mulai dari Rp 450,000" prominently displayed
  - Filter section (brand, price range, capacity) - prominent and accessible
  - Vehicle grid with simplified cards showing: image, name, price, capacity, CTA
- **User does:** Applies filters (brand, price, capacity)
- **System responds:** Real-time results update, active filters shown, results count displayed

**Step 2: Filtered Results**
- **User sees:** Filtered vehicle cards matching criteria
- **User does:** Scrolls through results, clicks on vehicle card
- **System responds:** Opens detail modal/page

**Step 3: Vehicle Detail View**
- **User sees:** 
  - Image gallery with thumbnails
  - Full vehicle information (Overview, Features, Specs tabs)
  - Prominent price display
  - WhatsApp CTA button
- **User does:** Reviews details, clicks WhatsApp CTA
- **System responds:** Opens WhatsApp with pre-filled message

**Step 4: Booking (External - WhatsApp)**
- **User sees:** WhatsApp conversation with admin
- **User does:** Confirms booking details via chat
- **System responds:** Admin processes booking

**Decision Points:**
- Filter selection → Results update
- Card click → Detail view opens
- WhatsApp click → External app opens

**Error States:**
- **No results:** Empty state with message "Tidak ada kendaraan yang sesuai dengan filter Anda. Coba ubah filter atau lihat semua kendaraan."
- **Filter error:** Clear error message, suggest alternatives

**Success State:**
- User finds vehicle matching criteria
- Price visible and clear
- Easy path to booking via WhatsApp

---

## 7. Component Library Strategy

### 7.1 Design System Components (shadcn/ui)

**From shadcn/ui:**
- Button (primary, secondary, ghost variants)
- Card (base card component)
- Badge (for price badges, filter chips)
- Input (for search if added later)
- Select (for dropdown filters if needed)
- Dialog/Modal (for vehicle detail view)
- Accordion (for filter sections)
- Skeleton (for loading states)
- Separator (for visual division)

### 7.2 Custom Components Needed

**VehicleCard Component:**
- **Purpose:** Display vehicle information in scannable format
- **Content:** Image, name, price (prominent), capacity, CTA button
- **States:** Default, hover (shows additional info), loading, error
- **Variants:** Standard, featured (if needed)
- **Behavior:** Click opens detail modal, hover shows quick preview

**FilterChip Component:**
- **Purpose:** Display active filters with remove functionality
- **Content:** Filter label, remove icon
- **States:** Default, hover, active
- **Behavior:** Click removes filter, updates results

**FilterSection Component:**
- **Purpose:** Group filter options (brand, price, capacity)
- **Content:** Filter title, filter options (chips/buttons)
- **States:** Expanded, collapsed (mobile)
- **Behavior:** Toggle expand/collapse, apply filters

**PriceDisplay Component:**
- **Purpose:** Show price prominently with consistent formatting
- **Content:** Price value, currency symbol, optional badge
- **States:** Default, highlighted
- **Variants:** Large (hero), Medium (cards), Small (lists)

**ImageGallery Component:**
- **Purpose:** Display multiple vehicle images with navigation
- **Content:** Main image, thumbnail strip, navigation arrows
- **States:** Loading, loaded, error
- **Behavior:** Click thumbnail changes main image, click main image opens lightbox

---

## 8. UX Pattern Decisions

### 8.1 Button Hierarchy

**Primary Action:** Orange button (#F28504), bold, prominent
- Usage: "Pesan Sekarang" CTAs, Submit actions
- Style: Solid background, white text, rounded corners

**Secondary Action:** Outline button, gray border
- Usage: "Lihat Detail", "Clear Filters"
- Style: Transparent background, gray border, gray text

**Tertiary Action:** Text button, minimal styling
- Usage: "Learn more", "Cancel"
- Style: Text only, no border, subtle hover

**Destructive Action:** Red button (#EF4444)
- Usage: Delete, remove (if needed)
- Style: Red background, white text

### 8.2 Feedback Patterns

**Success:** Green toast notification (top-right), auto-dismiss after 3 seconds
- Usage: Filter applied, action completed

**Error:** Red inline message below affected element
- Usage: Filter error, validation errors

**Warning:** Amber banner (top of page)
- Usage: Important notices, warnings

**Info:** Blue banner or inline message
- Usage: Helpful tips, information

**Loading:** Skeleton loaders for cards, spinner for buttons
- Usage: Data fetching, filter processing

### 8.3 Form Patterns

**Label Position:** Above input (clear, accessible)
**Required Field Indicator:** Asterisk (*) + "Required" text
**Validation Timing:** On blur (after user leaves field)
**Error Display:** Inline below field + summary at top if multiple errors
**Help Text:** Caption below field (small gray text)

### 8.4 Modal Patterns

**Size Variants:**
- Small: Vehicle detail quick view (60% width desktop)
- Medium: Full vehicle detail modal (80% width desktop)
- Full-screen: Mobile (100% width, full height)

**Dismiss Behavior:** Click outside OR escape key OR close button
**Focus Management:** Auto-focus first interactive element, trap focus inside modal
**Stacking:** Single modal at a time (close current before opening new)

### 8.5 Navigation Patterns

**Active State Indication:** Orange underline + bold text
**Breadcrumb Usage:** Not needed (single-level navigation)
**Back Button Behavior:** Browser back (standard web behavior)
**Deep Linking:** Supported for filtered views (URL parameters)

### 8.6 Empty State Patterns

**First Use:** Welcome message + "Mulai jelajahi kendaraan kami"
**No Results:** "Tidak ada kendaraan yang sesuai" + suggestion to adjust filters
**Cleared Content:** Not applicable (no user-generated content)

### 8.7 Confirmation Patterns

**Delete:** Not applicable (no delete actions)
**Leave Unsaved:** Not applicable (no forms with unsaved state)
**Irreversible Actions:** Not applicable for MVP

### 8.8 Notification Patterns

**Placement:** Top-right corner (toast notifications)
**Duration:** Auto-dismiss after 3-5 seconds
**Stacking:** Up to 3 notifications visible, newest on top
**Priority Levels:** Success (green), Error (red), Info (blue)

### 8.9 Search Patterns

**Trigger:** Manual (search bar if added in future)
**Results Display:** Instant as user types (debounced)
**Filters:** Sidebar (desktop), collapsible bar (mobile)
**No Results:** "Tidak ada hasil" + suggestions

### 8.10 Date/Time Patterns

**Format:** Relative for "last updated", absolute for booking dates
**Timezone:** Local (Jakarta timezone)
**Pickers:** Calendar picker if date selection added (future feature)

---

## 9. Responsive Design & Accessibility

### 9.1 Responsive Strategy

**Breakpoints:**
- **Mobile:** < 768px (1-column layout, hamburger menu, filter bar above content)
- **Tablet:** 768px - 1024px (2-column grid, top navigation, filter sidebar)
- **Desktop:** > 1024px (3-4 column grid, top navigation, sticky filter sidebar)

**Adaptation Patterns:**

**Navigation:**
- Desktop: Top horizontal navigation bar
- Mobile: Hamburger menu, slide-out drawer

**Sidebar (Filters):**
- Desktop: Sticky left sidebar (25% width)
- Tablet: Collapsible sidebar
- Mobile: Collapsible bar above content (full width when expanded)

**Cards/Lists:**
- Desktop: 3-4 column grid
- Tablet: 2 column grid
- Mobile: Single column, full width

**Modals:**
- Desktop: Centered modal (60-80% width)
- Mobile: Full-screen modal

**Forms:**
- Desktop: Multi-column layout where appropriate
- Mobile: Single column, full width inputs

### 9.2 Accessibility Strategy

**WCAG Compliance Target:** Level AA (Recommended standard)

**Key Requirements:**
- **Color Contrast:** Minimum 4.5:1 for text, 3:1 for UI components
- **Keyboard Navigation:** All interactive elements accessible via keyboard
- **Focus Indicators:** Visible focus states (orange outline, 2px)
- **ARIA Labels:** Meaningful labels for screen readers
- **Alt Text:** Descriptive alt text for all vehicle images
- **Form Labels:** Proper label associations
- **Error Identification:** Clear, descriptive error messages
- **Touch Target Size:** Minimum 44x44px for mobile

**Testing Strategy:**
- Automated: Lighthouse accessibility audit, axe DevTools
- Manual: Keyboard-only navigation testing
- Screen Reader: NVDA/JAWS testing

---

## 10. Implementation Guidance

### 10.1 Design Tokens

**Colors:**
```css
--color-primary: #F28504;
--color-secondary: #1E3A5F;
--color-success: #10B981;
--color-warning: #F59E0B;
--color-error: #EF4444;
--color-info: #3B82F6;
--color-background: #FFFFFF;
--color-surface: #F9FAFB;
--color-text-primary: #111827;
--color-text-secondary: #6B7280;
```

**Spacing:**
```css
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 16px;
--spacing-lg: 24px;
--spacing-xl: 32px;
--spacing-2xl: 48px;
--spacing-3xl: 64px;
```

**Typography:**
```css
--font-family: 'Inter', system-ui, sans-serif;
--font-size-xs: 0.75rem;
--font-size-sm: 0.875rem;
--font-size-base: 1rem;
--font-size-lg: 1.25rem;
--font-size-xl: 1.5rem;
--font-size-2xl: 2rem;
--font-size-3xl: 2.5rem;
```

### 10.2 Component Specifications

**VehicleCard Specifications:**
- Width: 100% (responsive grid)
- Aspect Ratio: 16:9 for images
- Padding: 16px
- Border Radius: 8px
- Shadow: 0 1px 3px rgba(0,0,0,0.1)
- Hover: Shadow 0 4px 6px rgba(0,0,0,0.1), transform translateY(-2px)

**FilterChip Specifications:**
- Height: 32px
- Padding: 8px 12px
- Border Radius: 16px
- Background: Orange (#F28504) when active, gray when inactive
- Font Size: 14px

**PriceDisplay Specifications:**
- Font Size: 1.5rem (cards), 2rem (hero)
- Font Weight: 700 (bold)
- Color: Orange (#F28504)
- Format: "Rp XXX,XXX"

---

## 11. Completion Summary

**Design System:** shadcn/ui dengan custom components untuk vehicle cards dan filters

**Visual Foundation:** Orange (#F28504) primary color inspired by existing site, dengan professional blue accent

**Design Direction:** "Spacious Explorer" - clean, scannable, filter-first approach

**User Journeys:** Filter-first discovery flow dengan progressive detail disclosure

**UX Patterns:** 10 pattern categories defined untuk consistency

**Responsive Strategy:** Mobile-first dengan 3 breakpoints dan adaptation patterns

**Accessibility:** WCAG 2.1 Level AA compliance target

**Next Steps:**
- Designers dapat membuat high-fidelity mockups dari foundation ini
- Developers dapat implement dengan clear UX guidance
- Semua design decisions documented dengan rationale

---

## Appendix

### Related Documents

- Product Requirements: `docs/PRD.md`
- Product Brief: `docs/product-brief-Vins Trans Demo-2025-11-09.md`
- Epic Breakdown: `docs/epics.md`
- Existing Website: https://vinstransindonesia.com/

### Design Inspiration

**Existing Website Analysis:**
- Current color scheme: Orange (#F28504) for CTAs
- Professional, trustworthy feel
- Card-based layout (needs simplification)
- WhatsApp integration prominent

**Improvements Made:**
- Added filter functionality (missing in current site)
- Simplified vehicle cards (reduced clutter)
- Made price always visible (addresses core UX problem)
- Improved visual hierarchy
- Added price range information in hero

---

_This UX Design Specification was created through collaborative design facilitation, incorporating insights from the existing website while addressing identified UX problems._

