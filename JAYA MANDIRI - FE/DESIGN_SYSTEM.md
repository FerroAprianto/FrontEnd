# Jaya Mandiri - Design System

## 🎨 Color Palette

### Primary (Blue)
Digunakan untuk CTA utama, active states, dan brand identity.
- `primary-50`: `#eff6ff`
- `primary-100`: `#dbeafe`
- `primary-200`: `#bfdbfe`
- `primary-300`: `#93c5fd`
- `primary-400`: `#60a5fa`
- `primary-500`: `#3b82f6`
- **`primary-600`: `#2563EB` (Main Primary)**
- `primary-700`: `#1d4ed8`
- `primary-800`: `#1e40af`
- `primary-900`: `#1e3a8a`

### Secondary (Green)
Digunakan untuk elemen sukses, badges, dan secondary actions.
- `secondary-50`: `#ecfdf5`
- `secondary-100`: `#d1fae5`
- `secondary-200`: `#a7f3d0`
- `secondary-300`: `#6ee7b7`
- `secondary-400`: `#34d399`
- **`secondary-500`: `#10B981` (Main Secondary)**
- `secondary-600`: `#059669`
- `secondary-700`: `#047857`
- `secondary-800`: `#065f46`
- `secondary-900`: `#064e3b`

### Status Colors
- **Pending**: `#F59E0B` (Orange)
- **Verified**: `#3B82F6` (Blue)
- **Production**: `#8B5CF6` (Purple)
- **Success**: `#10B981` (Green)
- **Rejected/Expired**: `#EF4444` (Red)

## 📏 Spacing & Sizing Scale
- `xs`: 0.5rem (8px)
- `sm`: 0.75rem (12px)
- `md`: 1rem (16px)
- `lg`: 1.5rem (24px)
- `xl`: 2rem (32px)
- `2xl`: 3rem (48px)

## 🔲 Border Radius
- `sm`: 0.25rem (4px) - Inputs
- `md`: 0.5rem (8px) - Buttons
- `lg`: 0.75rem (12px) - Cards
- `xl`: 1rem (16px) - Modals
- `2xl`: 1.5rem (24px) - Hero Sections
- `full`: 9999px - Pills, Badges

## 🌑 Shadows
- `sm`: 0 1px 2px 0 rgb(0 0 0 / 0.05)
- `DEFAULT`: 0 1px 3px 0 rgb(0 0 0 / 0.1)
- `md`: 0 4px 6px -1px rgb(0 0 0 / 0.1)
- `lg`: 0 10px 15px -3px rgb(0 0 0 / 0.1)
- `xl`: 0 20px 25px -5px rgb(0 0 0 / 0.1)
- `2xl`: 0 25px 50px -12px rgb(0 0 0 / 0.25)
- **`card`**: 0 2px 8px rgba(0, 0, 0, 0.08) - Custom for cards
- **`card-hover`**: 0 8px 24px rgba(0, 0, 0, 0.12) - Custom for cards on hover

## 📝 Typography
**Font Family**: Inter, sans-serif

**Scale**:
- `text-xs`: 12px, lineHeight 16px
- `text-sm`: 14px, lineHeight 20px
- `text-base`: 16px, lineHeight 24px
- `text-lg`: 18px, lineHeight 28px
- `text-xl`: 20px, lineHeight 28px
- `text-2xl`: 24px, lineHeight 32px
- `text-3xl`: 30px, lineHeight 36px
- `text-4xl`: 36px, lineHeight 40px

**Weights**:
- Normal: 400
- Medium: 500
- Semibold: 600
- Bold: 700

## 🪟 Glassmorphism Utilities
Tersedia di `@layer components` pada `index.css`:

```css
/* Standard glassmorphism card: */
.glass-card {
  @apply bg-white/70 backdrop-blur-md
         border border-white/20
         shadow-card;
}

/* Glassmorphism navbar: */
.glass-navbar {
  @apply bg-white/80 backdrop-blur-lg
         border-b border-gray-200/50
         shadow-sm;
}
```
