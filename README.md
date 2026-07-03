# OrthoNow Bengaluru - Expert Knee & Back Consultation Landing Page

Welcome to the official repository for the **OrthoNow Bengaluru** landing page. This page is built as a single-file, high-performance web asset designed to convert digital marketing traffic into qualified clinical leads. 

It targets working professionals (aged 28–50) in Bengaluru experiencing chronic knee or back pain and offers them a direct route to schedule an appointment with a senior orthopaedic specialist.

---

## 🎯 Project Core Objectives

1. **High Lead Conversion:** Uses a simple, frictionless 2-field form (Name and Phone) to capture user attention instantly.
2. **Instant Support Visibility:** Features a floating, sticky WhatsApp button using a clean PNG graphic link to let users chat immediately from mobile or desktop viewports.
3. **Data Protection Compliance:** Clearly displays privacy compliance notes to match India's **DPDP Act, 2023** standards.
4. **Data Analytics Readiness:** Includes pre-written Google Tag Manager (GTM) event scripts to monitor user conversion funnels accurately.

---

## 🏗️ Technical Architecture Breakdown

The entire webpage is engineered within a single, optimized file (`index.html`). This structure completely removes extra network request delays, giving the page an ultra-fast loading speed.

### 1. Style Architecture (CSS Variables)
The visual layout uses modern CSS custom properties (`:root`). This makes updating global brand elements—such as colors, fonts, or borders—extremely fast.
* `--navy` (#0d2137): Dominant background and structural typography color to project clinical authority.
* `--teal` (#0fa676): High-contrast accent color used exclusively for primary calls-to-action (CTAs).

### 2. Form Guardrails & Input Validation
To protect database storage from invalid information or random input spam, the embedded JavaScript runtime implements strict validation rules:
* **Full Name Validation:** The form will not submit if the field is empty or contains only blank spaces.
* **Indian Telecom Validation:** The mobile number input utilizes a regular expression pattern to verify that the entry is a valid 10-digit number matching active Indian carrier prefixes.

### 3. Asynchronous Analytics Layer (`dataLayer`)
The script initializes a standard browser `window.dataLayer` array at runtime. It actively tracks two essential customer touchpoints:
* `form_start`: Triggered the moment a visitor selects or clicks inside an input field. It utilizes a state lock to fire exactly once per page load to ensure clean funnel data.
* `consultation_form_submitted`: Triggered automatically after input data clears the validation checks. It exports metadata (such as location parameters) directly to connected marketing dashboards like Meta Pixel or Google Ads.

---

## 🚀 Production Deployment Guide

Follow these simple steps to move this landing page into a live, production state:

### Step 1: Replace Dummy Configuration Values
Open `index.html` in your favorite code editor and replace the placeholder contact paths with your actual clinic routes:

| Placeholder Link | Where It Appears | Action Required |
| :--- | :--- | :--- |
| `tel:+918049100000` | Header Main CTA Button | Change to your active clinic receptionist phone line. |
| `https://wa.me/918049100000` | Floating Action Badge & Thank-You Screen | Update to your active corporate WhatsApp Business phone number. |

### Step 2: Integrate Your Google Tag Manager Container
Go to line 161 (the head `<script>` declaration) and place your actual GTM snippet right above the line reading:
```javascript
window.dataLayer = window.dataLayer || [];