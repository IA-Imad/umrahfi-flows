# Umrah Package Detail Page Specification

## 1. Page Layout & Structure
The page uses a dual-column layout (70/30 split) with a prioritized visual hierarchy.

### 1.1 Hero Section (Full Width)
- **Title:** Large typography, full Arabic (RTL) support.
- **Ratings:** 0-5 star dynamic component.
- **Metrics:** Total review count + "X% Recommendation" calculated from verified reviews.
- **Unrated State:** Displays "No ratings yet" for new packages.
- **Gallery:** Visual carousel/lightbox for hotel and site images.

---

## 2. Main Content Area (Left Column - 70%)

### 2.1 Package Description
- **Rich Text:** Support for HTML/Markdown (Bold, Italics, Lists).
- **RTL Support:** Global RTL toggle for Arabic descriptions.
- **Quick Highlights:** Icons for primary included services (Visa, Food, Transport).

### 2.2 Specifications Grid (The "Package DNA")
| Feature | Data Type | Options / Visualization |
| :--- | :--- | :--- |
| **Makkah Hotel** | Classification | 3★ / 4★ / 5★ with icons |
| **Madinah Hotel** | Classification | 3★ / 4★ / 5★ with icons |
| **Haram Distance (Makkah)** | Range | 0-500m, 500-1000m, 1000m+ |
| **Haram Distance (Madinah)** | Range | 0-500m, 500-1000m, 1000m+ |
| **Guide Languages** | Array | List with dynamic Flag Icons |
| **Madinah Visit** | Boolean | Included / Not Included toggle |
| **Age Groups** | Array | 18-29, 30-49, 50+ (with age-specific icons) |
| **Airline** | Object | Name + Logo (e.g., EgyptAir) |

### 2.3 Reviews & Social Proof
- **Detailed Breakdown:** Histogram of 5-star to 1-star reviews.
- **Empty State:** Professional "No reviews yet" illustration.
- **Interaction:** "Write a Review" button (Gated by Auth + Journey Completion).

---

## 3. Booking Sidebar (Right Column - 30%) - *Sticky on Scroll*

### 3.1 Financials & CTA
- **Price:** Prominent display in selected currency.
- **Currency Selector:** Real-time conversion (EUR, USD, SAR, GBP).
- **Primary Action:** `Book Now` (Direct flow).
- **Secondary Action:** `Inquiry` (Lead generation form).

### 3.2 Dynamic Booking Form
- **Min Notice:** Logic prevents selections < 7 days from today.
- **Gender Counters:** Separate inputs for Men and Women (affects room allocation logic).
- **Airport Selection:** Dropdown for departure cities (Hamburg, Berlin, etc.).
- **Add-ons:** Checkboxes for Extra Services (Side-trips, VIP transport, special meals).
- **Live Calculator:** `Total = (Base * Travelers) + Extras`.
- **Deposit Info:** Clear "Pay Now" deposit amount vs "Remaining Balance".
- **Real-time Availability:** "X places available" badge connected to `available_slots`.

---

## 4. Agency Info & Related Content

### 4.1 Agency Card
- **Identity:** Verifid badge for trusted partners.
- **History:** "Member since [Year]" to build trust.
- **Location:** City/Country of operation.

### 4.2 Related Packages
- **Semantic Matching:** Horizontal scroll of 3-4 cards based on destination or price range.

---

## 5. Technical Requirements
- **Responsive:** Mobile-first (Sidebar moves to bottom on mobile).
- **Language Support:** Global `AR/EN/DE` switcher.
- **Interactive:** Lightbox for images, sticky sidebar, print functionality.
- **Social:** WhatsApp/Facebook sharing triggers.

## 6. Sample Data Record (Reference)
- **Title:** Ramadan Umrah 2025 - Last 10 Days
- **Duration:** 10 Days
- **Base Price:** €2,400
- **Airports:** Hamburg, Berlin, Frankfurt, Munich
- **Airline:** EgyptAir
- **Hotel Makkah:** 5★ (0-500m)
- **Hotel Madinah:** 4★ (500-1000m)
- **Guide:** Arabic, German, English
