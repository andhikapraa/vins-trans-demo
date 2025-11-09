# Product Brief: Vins Trans Demo

**Date:** 2025-11-09
**Author:** Pras
**Context:** Business Enhancement / UX Improvement Project

---

## Executive Summary

Vins Trans Demo adalah proyek peningkatan pengalaman pengguna untuk website VINS TRANS INDONESIA (https://vinstransindonesia.com/). Proyek ini bertujuan untuk mengeliminasi masalah UX yang telah diidentifikasi melalui heuristic review, dengan fokus pada implementasi cepat dan dampak tinggi. Tujuan utama adalah menciptakan versi website yang lebih intuitif, informatif, dan mudah digunakan untuk membantu pengguna menemukan dan memesan kendaraan rental dengan lebih efisien.

---

## Core Vision

### Problem Statement

Website VINS TRANS INDONESIA saat ini memiliki beberapa masalah UX yang menghambat pengguna dalam menemukan dan memesan kendaraan rental:

1. **Tidak ada fungsi filter** - Brand list tidak dapat diklik, scrolling horizontal tidak intuitif, pengguna kesulitan menemukan kendaraan sesuai kebutuhan
2. **Tidak ada informasi rentang harga** - Pengguna tidak tahu budget yang diperlukan sebelum melihat detail kendaraan
3. **Mekanisme booking/policy tidak jelas** - Tidak ada penjelasan cara booking atau kebijakan yang jelas
4. **Desain visual terlalu ramai** - Informasi terlalu banyak ditampilkan sekaligus, sulit untuk di-scan
5. **Tampilan detail kendaraan tidak efisien** - Perlu zoom manual untuk melihat detail gambar
6. **Tidak ada filter rentang harga** - Pengguna tidak bisa memfilter berdasarkan budget mereka

Masalah-masalah ini menyebabkan frustrasi pengguna, meningkatkan waktu yang dibutuhkan untuk menemukan kendaraan yang sesuai, dan berpotensi mengurangi konversi booking.

### Problem Impact

**Dampak pada Pengguna:**
- Pengguna meninggalkan website karena sulit diinterpretasi, sulit mencari, dan sulit memilih kendaraan yang tepat
- Proses pencarian menjadi membingungkan dan memakan waktu
- Pengguna tidak dapat dengan mudah menemukan kendaraan yang sesuai dengan kebutuhan dan budget mereka

**Dampak pada Bisnis:**
- **Lost bookings** - Pengguna yang meninggalkan website tanpa melakukan booking
- **Increased admin workload** - Lebih banyak waktu admin dihabiskan untuk menjawab pertanyaan via WhatsApp karena informasi tidak jelas di website
- **Lower conversion rates** - Tingkat konversi yang lebih rendah karena friction dalam proses pencarian dan pemilihan kendaraan

**Current User Behavior:**
Pengguna saat ini melakukan scrolling melalui semua kendaraan yang tersedia, kemudian menghubungi admin via WhatsApp untuk mendapatkan informasi lebih lanjut atau melakukan booking. Ini menunjukkan bahwa website tidak berfungsi optimal sebagai self-service tool.

### Proposed Solution

Membangun versi enhanced dari website VINS TRANS INDONESIA yang mengatasi semua masalah UX yang diidentifikasi, dengan pendekatan implementasi cepat melalui:

1. **Sistem Filter Interaktif** - Implementasi filter untuk brand, harga, dan kapasitas dengan update hasil secara real-time
2. **Informasi Harga yang Jelas** - Menampilkan rentang harga di hero section, kategori, dan kartu kendaraan
3. **Penjelasan Booking yang Transparan** - Menambahkan section "Cara Kerja" dan halaman kebijakan yang jelas
4. **Desain Kartu yang Disederhanakan** - Redesign kartu kendaraan dengan informasi esensial, progressive disclosure untuk detail
5. **Galeri Gambar yang Lebih Baik** - Sistem galeri dengan thumbnail dan lightbox untuk viewing detail yang lebih mudah
6. **Filter Harga** - Slider atau predefined ranges untuk memfilter berdasarkan budget

Fokus pada quick wins yang dapat diimplementasikan dengan cepat namun memberikan dampak signifikan pada pengalaman pengguna.

### Key Differentiators

**Fokus pada Quick Wins dengan Dampak Tinggi:**
- Implementasi cepat dengan prioritas pada fitur yang memberikan dampak langsung pada pengalaman pengguna
- Mengurangi dependency pada admin untuk menjawab pertanyaan dasar (harga, ketersediaan)
- Membuat website berfungsi sebagai self-service tool yang efektif

**Pendekatan Progressive Enhancement:**
- Mempertahankan fungsionalitas existing (WhatsApp booking tetap tersedia)
- Menambahkan layer UX improvements tanpa mengganggu operasional saat ini
- Dapat diimplementasikan secara bertahap tanpa downtime

---

## Target Users

### Primary Users

**Keluarga dan Traveler** yang mencari layanan rental mobil untuk:
- Perjalanan keluarga (liburan, acara keluarga)
- Perjalanan bisnis atau pribadi di area Jakarta dan sekitarnya
- Kebutuhan transportasi dengan driver untuk kenyamanan dan keamanan

**Informasi yang Dibutuhkan Pengguna:**
1. **Harga** - Informasi harga adalah prioritas utama sebelum mempertimbangkan booking
2. **Ketersediaan** - Apakah kendaraan tersedia pada tanggal yang diinginkan
3. **Kapasitas** - Berapa banyak penumpang yang dapat ditampung
4. **Preferensi** - Terkadang pilihan kendaraan didasarkan pada preferensi pengguna (brand, jenis, fitur)

**Current User Journey:**
1. Pengguna mengunjungi website
2. Melakukan scrolling melalui katalog kendaraan
3. Kesulitan menemukan kendaraan yang sesuai karena tidak ada filter dan informasi harga tidak jelas
4. Menghubungi admin via WhatsApp untuk menanyakan harga dan ketersediaan
5. Admin menjawab pertanyaan dan memproses booking

**Pain Points dalam Current Journey:**
- Pengguna tidak dapat dengan cepat melihat harga tanpa menghubungi admin
- Tidak ada indikator ketersediaan di website
- Sulit untuk memfilter berdasarkan kapasitas yang dibutuhkan
- Proses pencarian memakan waktu karena harus scroll semua kendaraan

---

## Success Metrics

### User Behavior Changes
- Pengguna menghabiskan lebih sedikit waktu untuk scrolling sebelum menemukan kendaraan yang sesuai
- Pengurangan jumlah pertanyaan via WhatsApp tentang informasi dasar (harga, ketersediaan)
- Peningkatan self-service discovery - pengguna dapat menemukan informasi yang dibutuhkan tanpa harus menghubungi admin

### Business Metrics
- **Peningkatan jumlah bookings** - Lebih banyak konversi dari visitor menjadi booking
- **Pengurangan waktu admin** - Lebih sedikit waktu yang dihabiskan admin untuk menjawab pertanyaan dasar
- **Tingkat konversi yang lebih tinggi** - Peningkatan rasio visitor yang melakukan booking

### Implementation Speed
- **Target timeline:** ASAP (As Soon As Possible)
- **Fokus implementasi:** Perbaikan pada car listing dan filter functionality
- **Pendekatan bertahap:** Mulai dengan price visibility dan simplified cards, kemudian tambahkan filter system

---

## MVP Scope

### Core Features - Phase 1 (Immediate Implementation)

**1. Price Visibility & Information Display**
- Menampilkan harga dengan jelas di hero section: "Mulai dari Rp 450,000"
- Menampilkan harga di setiap kartu kendaraan secara prominent
- Menampilkan rentang harga berdasarkan kategori (Economy, Premium, Luxury)
- Menambahkan badge "Budget-friendly" untuk kendaraan dengan harga terjangkau

**2. Simplified Vehicle Card Design**
- Redesign kartu kendaraan dengan informasi esensial:
  - Gambar kendaraan (tanpa text overlay)
  - Nama kendaraan
  - Harga (prominent display)
  - Kapasitas penumpang
  - CTA "Pesan Sekarang" yang jelas
- Memindahkan informasi detail ke detail view/modal
- Meningkatkan spacing dan white space untuk readability
- Standardisasi aspect ratio gambar
- Hover states untuk progressive disclosure

**Rationale Phase 1:**
- Quick wins yang dapat diimplementasikan dengan cepat
- Menyelesaikan masalah visual clutter dan price visibility secara langsung
- Memberikan foundation yang solid untuk fitur filter di Phase 2
- Dapat di-deploy tanpa mengubah struktur data yang kompleks

### Core Features - Phase 2 (Follow-up Implementation)

**3. Interactive Filter System**
- **Brand Filter** - Membuat brand logos clickable sebagai filter chips
- **Price Range Filter** - Slider atau predefined ranges (Under Rp 500K, Rp 500K-800K, Rp 800K-1.2M, Above Rp 1.2M)
- **Capacity Filter** - Quick select buttons (4-6, 7-10, 11-15, 15+ penumpang)
- Real-time results update saat filter diterapkan
- Active filter chips dengan remove functionality
- "Clear all filters" button
- Empty state messaging ketika tidak ada hasil

**4. Enhanced Vehicle Detail Viewing**
- Image gallery dengan thumbnail navigation
- Lightbox dengan zoom functionality
- Dedicated vehicle detail page atau modal dengan tabs (Overview, Features, Specs)

**Rationale Phase 2:**
- Membangun di atas foundation Phase 1
- Menyelesaikan masalah filter functionality yang kompleks
- Meningkatkan detail viewing experience

### Out of Scope for MVP

- Full online booking system dengan payment integration (tetap via WhatsApp)
- Real-time availability calendar (dapat ditambahkan di Phase 3 jika diperlukan)
- Advanced features seperti comparison tool, recommendations, AI chatbot
- Mobile app development
- AR/VR preview features

### MVP Success Criteria

**Phase 1 Success:**
- Harga terlihat jelas di semua kartu kendaraan
- Kartu kendaraan lebih mudah di-scan dan tidak cluttered
- Pengguna dapat dengan cepat melihat harga tanpa scroll atau klik detail

**Phase 2 Success:**
- Pengguna dapat memfilter kendaraan berdasarkan brand, harga, dan kapasitas
- Pengurangan waktu pencarian kendaraan yang sesuai
- Pengurangan pertanyaan via WhatsApp tentang "ada mobil dengan harga X?"
- Filter system digunakan oleh minimal 30% pengguna yang mengunjungi catalog

### Future Vision Features

- Availability calendar integration
- Advanced filter combinations dengan presets ("Business trip", "Family vacation")
- Full online booking system dengan payment gateway
- Mobile app dengan push notifications
- Comparison tool untuk membandingkan beberapa kendaraan
- Smart recommendations berdasarkan behavior

---

## Technical Preferences

**Architecture:**
- **Separate website** - Proyek ini adalah website terpisah (demo/enhanced version), bukan modifikasi langsung pada website existing
- **Tech Stack (Better-T-Stack):**
  - Frontend: Next.js (`apps/web/`)
  - Backend: Hono (`apps/server/`)
  - API: tRPC (`packages/api/`)
  - Database: Drizzle ORM (`packages/db/`)
  - Authentication: Better Auth (`packages/auth/`)
  - Monorepo: Turborepo dengan bun workspaces

**Data Management:**
- Vehicle data akan di-extract dari website existing (https://vinstransindonesia.com/)
- Struktur data perlu diorganisir untuk mendukung filter functionality
- Data dapat disimpan dalam database untuk dynamic filtering

**Development Approach:**
- Menggunakan arsitektur yang sudah terinstall di project
- Memanfaatkan tRPC untuk type-safe API communication
- Frontend menggunakan Next.js untuk optimal performance dan SEO
- Backend Hono untuk lightweight API server

**Timeline Constraints:**
- **Phase 1 Target:** 1 minggu untuk implementasi price visibility dan simplified cards
- **Phase 2:** Follow-up setelah Phase 1 selesai dan validated

## Timeline

### Phase 1: Price Visibility & Simplified Cards (Week 1)
- **Target:** 1 minggu
- **Deliverables:**
  - Hero section dengan price range display
  - Redesigned vehicle cards dengan prominent pricing
  - Category-based price ranges
  - Clean, simplified card layout
- **Success Criteria:** Harga terlihat jelas, cards mudah di-scan

### Phase 2: Filter System (Follow-up)
- **Timeline:** TBD setelah Phase 1 validated
- **Deliverables:**
  - Interactive filter system (brand, price, capacity)
  - Real-time results update
  - Enhanced detail viewing
- **Success Criteria:** Filter digunakan oleh users, reduction in WhatsApp inquiries

### Implementation Priority
1. **Week 1 Focus:** Quick wins dengan highest impact (price + cards)
2. **Post-Week 1:** Evaluate Phase 1 results, then proceed with filters
3. **Future:** Additional enhancements based on user feedback

## Supporting Materials

### Research & Discovery Documents
- **Brainstorming Session Results** (`docs/bmm-brainstorming-session-2025-11-09.md`)
  - Identifikasi 6 masalah UX utama
  - 50+ ide solusi menggunakan Problem-Solution Mapping, SCAMPER, dan What If Scenarios
  - Prioritas implementasi: Filter System, Simplified Cards, Price Display

### Reference Materials
- **Existing Website:** https://vinstransindonesia.com/
  - Vehicle catalog dengan 15+ kendaraan
  - Price range: Rp 450,000 - Rp 1,500,000+
  - Capacity range: 6-59 penumpang
  - Current booking flow: WhatsApp-based

### Technical Documentation
- **Project Architecture:** Better-T-Stack monorepo structure (see `AGENTS.md`)
- **Tech Stack:** Next.js, Hono, tRPC, Drizzle ORM, Better Auth
- **Development Environment:** Bun workspaces dengan Turborepo

---

_This Product Brief captures the vision and requirements for Vins Trans Demo._

_It was created through collaborative discovery and reflects the unique needs of this Business Enhancement / UX Improvement Project._

_Next: PRD workflow will transform this brief into detailed product requirements and technical specifications for implementation._

