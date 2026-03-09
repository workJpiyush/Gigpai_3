# DESIGN-SYSTEM.md - Gigpai Design System

**Project:** Gigpai  
**Version:** 2.0 (Locked-in: March 2026)  
**Design Style:** Corporate Memphis / Flat Editorial with Vibrant Accents

---

## 1. Design Philosophy

The Gigpai design system embraces a **vibrant, clean, and approachable** aesthetic perfect for an AI platform connecting energetic gig workers, interns, and employers. It balances a professional hiring environment with a modern, dynamic, and user-friendly energy.

### Key Principles
- **Corporate Memphis / Flat Editorial Style**: Flat 2D characters with playful proportions, vibrant colors, and distinct black outlines
- **Visual Hierarchy**: Size and weight guide the eye from massive bold headlines → colorful illustrations → solid purple CTAs
- **Generous Whitespace**: "Room to breathe" makes the UI feel organized and lightweight
- **Soft Geometry**: Fully rounded corners on buttons (pill-shaped), soft border radiuses on cards/filters

---

## 2. Color Palette

### Primary Colors

| Color Name | HEX | RGB | Usage |
|------------|-----|-----|-------|
| **Electric Purple (Primary Brand)** | `#6366F1` | (99, 102, 241) | Primary CTAs, highlights, key text |
| **Pure White** | `#FFFFFF` | (255, 255, 255) | Backgrounds, negative space |
| **Deep Black** | `#1A1A1A` | (26, 26, 26) | Primary text, maximum contrast |
| **Dark Slate** | `#374151` | (55, 65, 81) | Secondary text |

### Accent Colors (Illustrations & Quick Filters)

| Color Name | HEX | RGB | Usage |
|------------|-----|-----|-------|
| Sky Blue | `#38BDF8` | (56, 189, 248) | Illustrations, backgrounds |
| Sunny Yellow | `#FACC15` | (250, 204, 21) | Highlights, accents |
| Mint Green | `#4ADE80` | (74, 222, 128) | Success states, illustrations |
| Soft Pink | `#F472B6` | (244, 114, 182) | Accents, feminine touches |

### Semantic Colors

| Purpose | HEX | Usage |
|---------|-----|-------|
| Success | `#10B981` | Confirmations, approvals |
| Warning | `#F59E0B` | Alerts, pending states |
| Error | `#F43F5E` | Errors, destructive actions |

### Neutral Scale

| Name | HEX |
|------|-----|
| White | `#FFFFFF` |
| Gray-50 | `#F9FAFB` |
| Gray-100 | `#F3F4F6` |
| Gray-200 | `#E5E7EB` |
| Gray-300 | `#D1D5DB` |
| Gray-400 | `#9CA3AF` |
| Gray-500 | `#6B7280` |
| Gray-600 | `#4B5563` |
| Gray-700 | `#374151` |
| Gray-800 | `#1F2937` |
| Gray-900 | `#111827` |

### Component Color Mapping

```
┌────────────────────────────────────────┐
│         Component Mapping              │
├────────────────────────────────────────┤
│ Primary CTA Button → Purple (#6366F1) │
│ Secondary CTA → Light Lavender        │
│ Backgrounds      → White (#FFFFFF)    │
│ Primary Text     → Deep Black (#1A1A1A)│
│ Secondary Text   → Dark Slate (#374151)│
│ Success          → Mint (#4ADE80)     │
│ Warning          → Yellow (#FACC15)    │
│ Error            → Rose (#F43F5E)      │
│ Quick Filters    → Pastel Accents     │
│ Illustrations    → All Accent Colors  │
│ Outlines         → Black (#000000)     │
└────────────────────────────────────────┘
```

---

## 3. Typography System

### Font Families

```
Primary Font:   Inter (Bold, Modern Sans-Serif)
  - Weights:  300 (Light), 400 (Regular), 500 (Medium), 600 (Semibold), 700 (Bold), 800 (Extra Bold)
  - Usage:    Headings, body text, UI elements

Accent Font:    Pacifico or similar handwritten style
  - Usage:     Styling accents (e.g., "in" from "Gigpai in")

Monospace:      JetBrains Mono
  - Usage:      Code snippets, technical content
```

### Type Scale

| Style | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| Display | 48px | 800 (Extra Bold) | 1.1 | Hero headlines ("Discover Local Talent") |
| H1 | 36px | 700 (Bold) | 1.2 | Page titles |
| H2 | 28px | 600 (Semibold) | 1.3 | Section headers |
| H3 | 22px | 600 (Semibold) | 1.4 | Card titles |
| Body Large | 18px | 400 (Regular) | 1.6 | Primary body text |
| Body | 16px | 400 (Regular) | 1.5 | Standard text |
| Small | 14px | 400 (Regular) | 1.5 | Captions, metadata |
| Caption | 12px | 500 (Medium) | 1.4 | Labels, tags |

### Font Contrast Principle
> **Extreme contrast**: Use heavily bolded text for massive headlines paired with much lighter, smaller fonts for paragraph text.

---

## 4. Illustration Style

### Corporate Memphis / Flat Editorial
- **Flat Vector Art with Outlines**: Vibrant solid colors heavily grounded by thick, consistent black outlines
- **Character Design**: Diverse, expressive characters shown in action (holding cameras, tablets, laptops)
- **Floating Elements**: Accents like floating icons (video, brain, lightning bolt) surrounding characters

### Usage in Gigpai
- Empty states
- Onboarding screens
- Hero sections
- Loading screens (calm blue palette for "AI matching" states)

---

## 5. UI Components & Shapes

### Buttons

```
┌────────────────────────────────────────────────────────┐
│  PRIMARY CTA (Pill-shaped)                             │
│  Background: #6366F1 (Purple)                          │
│  Text: White                                           │
│  Border Radius: 9999px (Fully rounded)                 │
│  Padding: 12px 24px                                   │
│  Font Weight: 600                                       │
│  Example: "Find Talent", "Hire Now"                    │
├────────────────────────────────────────────────────────┤
│  SECONDARY CTA                                          │
│  Background: Light Lavender (#EDE9FE)                 │
│  Text: #6366F1                                         │
│  Border Radius: 9999px                                 │
│  Example: "Join as Pro", "Learn More"                 │
├────────────────────────────────────────────────────────┤
│  OUTLINE CTA                                            │
│  Background: Transparent                               │
│  Border: 2px solid #E5E7EB                            │
│  Text: #374151                                         │
│  Border Radius: 9999px                                 │
└────────────────────────────────────────────────────────┘
```

### Cards & Containers
```
Border Radius: 16px (soft rounded corners)
Shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1)
Padding: 24px
Background: White (#FFFFFF)
Border: None (or 1px solid #E5E7EB for subtle separation)
```

### Quick Filters / Chips / Pills
```
Background: Accent pastels (Sky Blue, Mint Green, Soft Pink, Sunny Yellow)
Border Radius: 9999px
Padding: 8px 16px
Font Size: 14px
Font Weight: 500
Examples: "Design", "Writing", "Coding", "Video"
```

### Bottom Navigation Bar
```
Style: Line-art (outlined icons)
Active State: Solid fill with Purple (#6366F1)
Tabs: Explore, Messages, My Gigs, Profile
Icon Size: 24px
```

### Hero Section Layout
```
1. Massive bold headline (Display, 48px, Extra Bold)
2. Descriptive subheadline (Body Large, 18px)
3. Primary Purple CTA button
4. Main illustration with floating elements
5. Generous white/negative space background
```

---

## 6. Spacing System

```
Base Unit: 4px

xs:   4px   (tight spacing)
sm:   8px   (component internal)
md:   16px  (between elements)
lg:   24px  (section padding)
xl:   32px  (card padding)
2xl:  48px  (section gaps)
3xl:  64px  (hero sections)
4xl:  96px  (page margins)
```

---

## 7. Responsive Breakpoints

```
Mobile:    < 640px
Tablet:    640px - 1024px
Desktop:   > 1024px
Wide:      > 1280px
```

---

## 8. Accessibility Guidelines

- **Contrast Ratio**: Minimum 4.5:1 for body text, 3:1 for large text
- **Focus States**: Visible 2px purple outline on interactive elements
- **Touch Targets**: Minimum 44px x 44px for mobile
- **Motion**: Respect `prefers-reduced-motion`
- **Icons**: Always pair with text labels or aria-labels

---

## Document Control

**Version:** 2.0  
**Last Updated:** March 2026  
**Design Style:** Corporate Memphis / Flat Editorial

### Primary Colors

#### Color 1: Indigo (Primary Brand Color)
```
HEX:    #6366F1
RGB:    (99, 102, 241)
CMYK:   (59, 58, 0, 5)
Shade:  Primary action, headers, CTAs
```

#### Color 2: Emerald (Success/Positive)
```
HEX:    #10B981
RGB:    (16, 185, 129)
CMYK:   (91, 0, 30, 27)
Shade:  Success states, confirmations, approvals
```

#### Color 3: Amber (Warning/Alert)
```
HEX:    #F59E0B
RGB:    (245, 158, 11)
CMYK:   (0, 36, 96, 4)
Shade:  Warnings, alerts, pending states
```

#### Color 4: Rose (Error/Danger)
```
HEX:    #F43F5E
RGB:    (244, 63, 94)
CMYK:   (0, 74, 61, 4)
Shade:  Errors, delete actions, destructive
```

### Neutral Colors

```
White:        #FFFFFF
Gray-50:      #F9FAFB
Gray-100:     #F3F4F6
Gray-200:     #E5E7EB
Gray-300:     #D1D5DB
Gray-400:     #9CA3AF
Gray-500:     #6B7280
Gray-600:     #4B5563
Gray-700:     #374151
Gray-800:     #1F2937
Gray-900:     #111827
Black:        #000000
```

### Color Usage Guidelines

```
┌────────────────────────────────────────┐
│         Component Mapping               │
├────────────────────────────────────────┤
│ Primary Buttons     → Indigo (#6366F1) │
│ Secondary Buttons   → Gray-200         │
│ Success Status      → Emerald (#10B981)│
│ Warning Status      → Amber (#F59E0B)  │
│ Error/Danger        → Rose (#F43F5E)   │
│ Text (Light BG)     → Gray-700         │
│ Text (Dark BG)      → Gray-50          │
│ Links               → Indigo (hover)   │
│ Hover States        → Indigo w/ 10%    │
│ Disabled States     → Gray-300         │
│ Borders             → Gray-200         │
│ Input Focus Ring    → Indigo (4px)     │
└────────────────────────────────────────┘
```

---

## 2. Typography System

### Font Family
```
Primary Font:   Inter
  - Weights:  400 (Regular), 500 (Medium), 600 (Semibold), 700 (Bold)
  - Usage:    Body, headings, UI elements

Monospace:      JetBrains Mono
  - Weights:  400, 600
  - Usage:    Code snippets, technical content
```

### Type Scale

```
Heading 1 (H1)
├─ Size:      2.5rem (40px)
├─ Weight:    700 Bold
├─ Line-height: 1.2
├─ Letter-spacing: -0.02em
└─ Example: Page titles, hero headlines

Heading 2 (H2)
├─ Size:      2rem (32px)
├─ Weight:    700 Bold
├─ Line-height: 1.3
└─ Example: Section titles

Heading 3 (H3)
├─ Size:      1.5rem (24px)
├─ Weight:    600 Semibold
└─ Example: Subsection titles

Heading 4 (H4)
├─ Size:      1.25rem (20px)
├─ Weight:    600 Semibold
└─ Example: Card titles

Body - Large
├─ Size:      1.125rem (18px)
├─ Weight:    400 Regular
├─ Line-height: 1.6
└─ Example: Lead paragraphs

Body - Regular
├─ Size:      1rem (16px)
├─ Weight:    400 Regular
├─ Line-height: 1.6
└─ Example: Main body text

Body - Small
├─ Size:      0.875rem (14px)
├─ Weight:    400 Regular
└─ Example: Secondary text, labels

Caption
├─ Size:      0.75rem (12px)
├─ Weight:    500 Medium
└─ Example: Timestamps, hints
```

### CSS/Tailwind Configuration

```tailwind
// tailwind.config.js
module.exports = {
  theme: {
    colors: {
      indigo: {
        500: '#6366F1',
        600: '#4F46E5',
        700: '#4338CA',
      },
      emerald: {
        500: '#10B981',
        600: '#059669',
      },
      amber: {
        500: '#F59E0B',
        600: '#D97706',
      },
      rose: {
        500: '#F43F5E',
        600: '#E11D48',
      },
      gray: {
        50: '#F9FAFB',
        900: '#111827',
        // ... full range
      },
    },
    fontFamily: {
      sans: ['Inter', 'sans-serif'],
      mono: ['JetBrains Mono', 'monospace'],
    },
    fontSize: {
      'display': '2.5rem',  // H1
      'h2': '2rem',
      'h3': '1.5rem',
      'h4': '1.25rem',
      'lg': '1.125rem',
      'base': '1rem',
      'sm': '0.875rem',
      'xs': '0.75rem',
    },
  },
};
```

---

## 3. Component Design Tokens

### Spacing System (4px base unit)

```
4px   → xs
8px   → sm
12px  → md
16px  → lg
24px  → xl
32px  → 2xl
48px  → 3xl
64px  → 4xl
```

### Border Radius

```
0px     → none
4px     → xs (inputs, small components)
6px     → sm
8px     → md (default)
12px    → lg (cards, dropdowns)
16px    → xl (modals)
9999px  → full (pills, round buttons)
```

### Shadow System

```
Shadow-xs:  0 1px 2px 0 rgba(0,0,0,0.05)
Shadow-sm:  0 1px 3px 0 rgba(0,0,0,0.1)
Shadow-md:  0 4px 6px -1px rgba(0,0,0,0.1)
Shadow-lg:  0 10px 15px -3px rgba(0,0,0,0.1)
Shadow-xl:  0 20px 25px -5px rgba(0,0,0,0.1)
```

### Line Height & Letter Spacing

```
Headings:     1.2 (tight)
Body Text:    1.6 (comfortable)
Code:         1.5 (readable)

Letter Spacing:
Headings:     -0.02em (tighter)
Body:         0 (normal)
Caps:         +0.08em (wider)
```

---

## 4. Component Library

### Button Variants

```
┌──────────────────────────────────────────┐
│ Primary Button (Indigo)                  │
├──────────────────────────────────────────┤
│ Normal:   Indigo-500 text white          │
│ Hover:    Indigo-600, 20% darker         │
│ Active:   Indigo-700, 40% darker         │
│ Disabled: Gray-300 text Gray-500         │
│ Size:     48px height, 16px padding      │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Secondary Button (Gray)                  │
├──────────────────────────────────────────┤
│ Normal:   Gray-100 text Gray-700         │
│ Hover:    Gray-200                       │
│ Border:   Gray-300 1px                   │
│ Size:     48px height, 16px padding      │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Ghost Button (Outline Only)              │
├──────────────────────────────────────────┤
│ Normal:   Transparent, Indigo-500 border │
│ Hover:    Indigo-50 background           │
│ Size:     48px height, 16px padding      │
└──────────────────────────────────────────┘

┌──────────────────────────────────────────┐
│ Danger Button (Rose)                     │
├──────────────────────────────────────────┤
│ Normal:   Rose-500 text white            │
│ Hover:    Rose-600                       │
│ Size:     48px height, 16px padding      │
└──────────────────────────────────────────┘
```

### Input Fields

```
┌──────────────────────────────────────────┐
│ Text Input                               │
├──────────────────────────────────────────┤
│ Background:    Gray-50                   │
│ Border:        Gray-300 (1px)            │
│ Focus:         Indigo-500 (4px ring)     │
│ Padding:       12px horizontal, 10px v   │
│ Border-radius: 6px                       │
│ Font-size:     16px (prevent zoom)       │
└──────────────────────────────────────────┘
```

### Card Component

```
┌──────────────────────────────────────────┐
│ Card                                     │
├──────────────────────────────────────────┤
│ Background:    White                     │
│ Border:        Gray-200 (1px)            │
│ Border-radius: 8px                       │
│ Shadow:        Shadow-sm                 │
│ Padding:       16px (md), 24px (lg)      │
│ Hover:         Shadow-md (lift effect)   │
└──────────────────────────────────────────┘
```

---

## 5. Responsive Design

### Breakpoints

```
Mobile:        0px - 639px      (mobile-first)
Tablet:        640px - 1023px   (iPad, small tablets)
Desktop:       1024px+          (laptops, desktops)
Wide:          1280px+          (large monitors)

Tailwind: sm (640px), md (768px), lg (1024px), xl (1280px)
```

### Layout Grid

```
Mobile (< 640px):    1 column, 16px padding
Tablet (640-1023px): 2 columns, 20px padding
Desktop (1024px+):   3-4 columns, 24px padding
```

---

## 6. Theme Support

### Light Theme (Default)

```
Background:    #FFFFFF
Surface:       #F9FAFB
Text Primary:  #111827
Text Secondary:#4B5563
Border:        #E5E7EB
```

### Dark Theme (Future)

```
Background:    #111827
Surface:       #1F2937
Text Primary:  #F9FAFB
Text Secondary:#D1D5DB
Border:        #374151
```

---

## 7. Accessibility

### Color Contrast

All colors meet WCAG AA standards:
- Normal text: 4.5:1 minimum
- Large text: 3:1 minimum

### Focus States

```
All interactive elements have visible focus rings:
- Ring color: Indigo-500
- Ring width: 4px
- Ring offset: 2px
- Example: input:focus { outline: 2px solid #6366F1; outline-offset: 2px; }
```

---

## 8. Design System Implementation

### Figma Design File
- [Gigpai Design System](https://figma.com/file/xxxxx)
- Components: 50+ pre-built components
- Icons: 200+ icon set
- Prototypes: Interactive flows

### Storybook
```bash
# Run Storybook locally
pnpm run storybook

# Build static Storybook
pnpm run build-storybook
```

### Design System Package
Located in `packages/design-system/`
- Reusable React components
- CSS/Tailwind utilities
- Design tokens
- Icon library

---

## Document Control

**Version:** 1.0  
**Last Updated:** March 2025  
**Design Tools:** Figma, Storybook
