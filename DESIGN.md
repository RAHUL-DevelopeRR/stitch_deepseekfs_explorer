---
name: Vital Assurance
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#5c3f41'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#906f70'
  outline-variant: '#e5bdbe'
  surface-tint: '#be003a'
  primary: '#a60031'
  on-primary: '#ffffff'
  primary-container: '#d20a42'
  on-primary-container: '#ffe5e5'
  inverse-primary: '#ffb2b7'
  secondary: '#4c56af'
  on-secondary: '#ffffff'
  secondary-container: '#959efd'
  on-secondary-container: '#27308a'
  tertiary: '#005d4d'
  on-tertiary: '#ffffff'
  tertiary-container: '#007864'
  on-tertiary-container: '#a0fde3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdadb'
  primary-fixed-dim: '#ffb2b7'
  on-primary-fixed: '#40000d'
  on-primary-fixed-variant: '#92002a'
  secondary-fixed: '#e0e0ff'
  secondary-fixed-dim: '#bdc2ff'
  on-secondary-fixed: '#000767'
  on-secondary-fixed-variant: '#343d96'
  tertiary-fixed: '#97f4db'
  tertiary-fixed-dim: '#7bd7bf'
  on-tertiary-fixed: '#002019'
  on-tertiary-fixed-variant: '#005143'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
  deep-crimson: '#D20A42'
  soft-red-bg: '#FFF5F7'
  clinical-blue: '#0D47A1'
  success-green: '#2E7D32'
  warning-amber: '#ED6C02'
  text-primary: '#1A1C1E'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin: 24px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 64px
---

## Brand & Style

The design system is centered on the principles of **Trust, Precision, and Vitality**. Designed for "Dhanyaa Heart and Diabetes Centre," the system speaks to patients and healthcare providers through a lens of professional empathy. The visual narrative balances the urgency of cardiac care with the meticulous management required for diabetes.

The chosen style is **Corporate / Modern** with a focus on high legibility and calming UI patterns. It utilizes a clean, card-based architecture to organize complex medical information into digestible chunks. Large amounts of whitespace are used to reduce cognitive load, ensuring that patients—who may be under stress—can find information with ease and clarity.

## Colors

The palette is anchored by a **Deep Crimson (#D20A42)**, derived from the brand's logo. This color represents both the heart and the vitality of life. To ensure the design remains grounded and professional, it is paired with a secondary **Clinical Blue**, which evokes stability and medical expertise.

The background is predominantly white and near-white neutrals to maintain a "sterile but welcoming" environment. Named colors are strictly utility-focused: `soft-red-bg` is used for subtle highlights or alerts, while the success and warning colors are standardized for medical status updates and laboratory results.

## Typography

This design system utilizes **Inter** for all typographic roles. Inter’s tall x-height and geometric clarity make it an industry standard for accessibility and readability, especially in data-heavy medical interfaces.

- **Headlines:** Use Bold or Semi-Bold weights with slight negative letter-spacing for a modern, compact look.
- **Body Text:** Standard weight (400) is used with generous line height (1.5x - 1.6x) to ensure patients can read long-form medical advice or reports without strain.
- **Labels:** Used for navigation, tags, and small metadata. CAPS are reserved for `label-sm` to denote category headers or status tags (e.g., "CARDIOLOGY").

## Layout & Spacing

The layout follows a **Fluid 12-Column Grid** for desktop and tablet, transitioning to a single-column layout on mobile.

- **Margins:** 24px on mobile, scaling up to 40px or fixed centered containers (1200px max) on desktop.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **Density:** The "Clinical Comfort" model uses generous padding within cards (24px to 32px) to prevent the UI from feeling cramped, which can increase patient anxiety.

## Elevation & Depth

To create a sense of trust and approachability, the system uses **Ambient Shadows** and **Tonal Layers** rather than harsh borders.

- **Level 1 (Cards):** Subsurface elevation with a very soft, diffused shadow (0px 4px 20px rgba(0, 0, 0, 0.05)).
- **Level 2 (Active/Hover):** Increased spread and slightly higher opacity to indicate interactivity.
- **Surface Tinting:** Backgrounds use a light neutral (`#F8F9FA`) to allow pure white cards to "pop" without the need for high-contrast borders.

## Shapes

The shape language is **Rounded**, signaling friendliness and care. 
- **Standard UI elements** (Buttons, Inputs) use a 0.5rem (8px) radius.
- **Cards and Containers** use a 1rem (16px) radius to create a soft, modern containerized look.
- **Interaction Feedback:** Hover states on list items use a 4px radius to feel precise yet integrated.

## Components

### Buttons
- **Primary:** Solid Deep Crimson (`#D20A42`) with white text. High-contrast and clear for CTAs like "Book Appointment."
- **Secondary:** Outlined Crimson or Clinical Blue. Used for secondary actions like "Download Report."

### Cards
- Pure white background with Level 1 shadows. Cards should have a vertical stack: Header (Title + Icon), Body (Content/Details), Footer (Actions).

### Input Fields
- Soft grey borders (`#E0E0E0`) that transition to Clinical Blue on focus. Labels always sit above the field for maximum accessibility.

### Chips & Tags
- Used for medical categories (e.g., "Diabetes", "Heart Checkup"). These should have low-saturation background tints of the brand colors with darker text to maintain legibility without competing with primary buttons.

### Medical Lists
- Used for appointment schedules or test results. Items should be separated by thin dividers (`#F1F1F1`) with ample vertical padding (16px) and a chevron icon to indicate drill-down capability.