# Ultimate Prints Landing Page

> Premium, high-converting, and visually striking commercial printing, branding, and luxury souvenir production press landing page.

🎨 **Motto:** *"We prefer living in colors."*

---

## 🚀 Tech Stack

- **HTML5:** Semantic structure, accessible landmarks, and rich pre-flight SEO metadata.
- **Tailwind CSS:** Fully responsive classes configured with a custom color palette representing the **CMYK Spectrum** (Cyan, Magenta, Yellow, Key) and glassmorphic styling overlays.
- **Vanilla JavaScript:** Fast, lightweight DOM manipulation engine (no jQuery or heavy frameworks).
- **Lucide Icons:** Clean vector iconography loaded via CDN.

---

## ✨ Features

- **Sticky Glass Navbar:** Floating header with backdrop blur effects, a CMYK overlap logo, and a slide-out hamburger menu drawer for mobile devices.
- **Visual Hero Section:** Stunning gradients, action CTAs, and a row of trust badges outlining turnaround speeds, color calibration standards, shipping, and pigments.
- **Core Services Grid:** Responsive cards representing 6 printing capabilities with specifications, lists, and hover glows:
  - Borderless & HD Apparel (Dye sublimation, DTF, DTG)
  - Large Format Flex & SAV (Banners, roll-up stands, vehicle wraps)
  - Bespoke Luxury Souvenirs (Gift bags, custom boxes, diaries)
  - Corporate Branding & Stationery (Spot UV, duplexed business cards)
  - Direct-To-Object UV flatbed prints & Awards (Acrylic plaques, wooden trophies)
  - Custom Rigid Box Packaging (Magnetic retail-ready gift boxes)
- **Interactive Price Estimator:**
  - Real-time cost breakdowns (Base Rate, Quantity, Add-ons, Volume Discounts, Express Surcharges).
  - Context-aware checkboxes (e.g. Matte/Gloss lamination only shows for large format/stationery).
  - Minimum order constraints (e.g. 100 unit limit for stationery/business cards).
  - **Dynamic WhatsApp Lead Link:** Encodes the calculated invoice summary, units, and selected add-ons directly into a click-to-chat WhatsApp link.
- **Filterable Portfolio Gallery:** Quick tabs allowing users to sort production mockups by category (Apparel, Large Format, Souvenirs, Corporate).
- **Artwork Pre-Press Guide:** Visual 4-step checklist (CMYK mode, 300 DPI, 3mm Bleed, Vector PDFs) to prevent client design mistakes.
- **FAQ Accordion:** Interactive drop-down tabs answering shipping, sizing, and pre-flight turnaround queries.
- **Floating Chat Trigger:** Pulsing WhatsApp shortcut button pinned in the bottom-right corner.

---

## 📊 Estimator Pricing Engine

The calculator relies on a custom JavaScript module utilizing the following baseline specs:

| Print Category | Base Price per Unit | Volume Discount Tiers |
| :--- | :--- | :--- |
| **Borderless HD Apparel** | $12.00 | 50+ units: 10% off \| 100+ units: 20% off \| 500+ units: 35% off |
| **Large Format & SAV** | $18.00 | 20+ units: 10% off \| 50+ units: 20% off \| 100+ units: 30% off |
| **Bespoke Souvenirs** | $6.50 | 100+ units: 15% off \| 500+ units: 25% off |
| **Branding & Stationery** | $0.20 *(min 100)* | 250+ units: 10% off \| 500+ units: 20% off \| 1000+ units: 35% off |
| **UV Objects & Awards** | $25.00 | 10+ units: 10% off \| 30+ units: 20% off \| 100+ units: 30% off |

### Add-on Surcharges:
- **Matte/Gloss Lamination:** +$0.50 per unit (large format & stationery only)
- **Premium Spot UV:** +$0.75 per unit (stationery & souvenirs only)
- **Luxury Ribbon handles:** +$1.20 per unit (souvenirs only)
- **Express Delivery:** +25% markup applied to the subtotal

---

## 💻 Local Setup & Deployment

Since the page is built as a single-file, self-contained web structure, no build step or node package installations are required:

1. Clone or download this folder.
2. Locate the root `index.html` file.
3. Open it directly in any modern web browser:
   ```bash
   # Or run a local development server for hot reloading (e.g. with Python)
   python -m http.server 8000
   ```
4. Deploy the files directly to any static web hosting provider (Netlify, Vercel, GitHub Pages, or cPanel file manager).
