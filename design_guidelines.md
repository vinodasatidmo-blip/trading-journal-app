# Design Guidelines: Indian Trading Journal Web App

## Design Approach

**Selected Approach:** Design System + Fintech Reference Hybrid

Drawing inspiration from:
- **Notion** for quick, frictionless data entry forms
- **Zerodha Kite/Coin** for Indian trader familiarity and trust
- **Robinhood** for clean data visualization
- **Instagram** for social card aesthetics

**Core Principles:**
1. Mobile-first efficiency - every tap counts
2. Data clarity over decoration
3. Motivational visual feedback
4. Indian market context (₹ symbol, Nifty/Sensex branding)

## Typography System

**Font Families:**
- Primary: Inter (clean, modern, excellent at small sizes)
- Monospace: JetBrains Mono (for numbers, prices, P&L)

**Hierarchy:**
- Hero/Dashboard Title: text-3xl font-bold (mobile), text-5xl (desktop)
- Section Headers: text-xl font-semibold
- Card Titles: text-lg font-medium
- Body Text: text-base font-normal
- Labels/Captions: text-sm font-medium
- Numbers/Data: text-lg font-mono (for prices/P&L), text-2xl font-mono font-bold (for key metrics)

## Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, and 8 consistently
- Tight spacing: p-2, gap-2 (form fields)
- Standard spacing: p-4, gap-4 (cards, sections)
- Generous spacing: p-6, gap-6 (between major sections)
- Extra generous: p-8, gap-8 (dashboard sections on desktop)

**Container Strategy:**
- Mobile: Full-width with px-4 side padding
- Desktop: max-w-6xl mx-auto with px-6
- Forms: max-w-2xl mx-auto (optimal input width)
- Analytics cards: Grid system adapting to screen size

## Component Library

### Trade Entry Form
**Structure:**
- Single-column mobile layout with clear field grouping
- Sticky header with "Quick Add Trade" title and save buttons
- Required fields section with visual priority
- Expandable "Advanced Options" accordion (collapsed by default)
- Auto-calculating P&L display prominent above save buttons

**Field Design:**
- Large touch targets: min-h-12 for all inputs
- Clear labels above inputs (not placeholders)
- Autocomplete dropdown with ticker symbols in monospace
- Date picker with "Today" quick button and backdate warning badge
- Dropdown selectors with icons (Cash/Futures/Options/Intraday)
- Numeric inputs right-aligned with ₹ prefix
- Note field: multi-line textarea (3-4 rows) with character counter

**P&L Display:**
- Fixed position card above action buttons
- Large monospace number with profit (green) or loss (red) styling
- Percentage gain/loss beside absolute value
- Subtle animated update on field change

### Analytics Dashboard
**Layout:**
- Hero metric cards row (3-4 cards on desktop, 2 on mobile)
- Main equity curve chart (full-width)
- Two-column grid for comparison charts (mobile stacks)
- Strategy performance cards grid (2-3 columns)
- AI insight panels interspersed between chart sections

**Chart Cards:**
- Rounded corners with subtle elevation (shadow-sm)
- Title bar with chart name and time period selector
- Chart area with adequate padding
- AI insight banner below each chart (accent background)
- Grid pattern: grid-cols-1 md:grid-cols-2 lg:grid-cols-3

### Navigation
**Mobile:**
- Bottom tab bar (fixed position) with 3 tabs: Add Trade, Dashboard, Profile
- Large icons with labels (h-16)
- Active state with accent color indicator

**Desktop:**
- Left sidebar navigation (w-64) with app logo at top
- Same 3 main sections with expanded descriptions
- Persistent, always visible

### Hero Metrics Cards
**Structure:**
- Compact card (p-4)
- Metric label (text-sm, muted)
- Large number (text-2xl md:text-3xl, font-mono, font-bold)
- Trend indicator (↑/↓ with percentage in smaller text)
- Icon representing metric type (top-right corner)

### AI Insight Panels
**Design:**
- Soft accent background with subtle border
- "AI Suggestion" heading with sparkle icon
- Short, scannable tip text (1-2 sentences)
- Language toggle inline (EN/HI small pills)
- Decorative gradient or pattern background (very subtle)

### Social Share Card Generator
**Preview Card:**
- Instagram story dimensions (1080x1920 ratio)
- Gradient background with subtle grid pattern
- User's month summary: P&L curve miniature
- Key stats in clean card overlays
- Nifty comparison badge
- Streak indicator with fire emoji
- AI tip at bottom
- Branding/watermark (app name/logo small at bottom)

### Buttons & Actions
**Primary Actions:**
- Large (h-12 min, px-6), rounded corners
- "Save & Add Another" and "Save & View Analytics" equal prominence
- Full-width on mobile, side-by-side on desktop

**Secondary Actions:**
- Outlined style, same height as primary
- Used for expandable sections, filters, export

**Icon Buttons:**
- Square (h-10 w-10), centered icon
- Used for edit, delete, share actions

## Visual Treatments

### Data Visualization
**Chart Color Palette:**
- Primary line (user equity): Vibrant blue
- Comparison line (Nifty/Sensex): Muted orange
- Profit zones: Soft green gradient fill
- Loss zones: Soft red gradient fill
- Grid lines: Very subtle gray

**Performance Indicators:**
- Win trades: Green text and background tint
- Loss trades: Red text and background tint
- Neutral/pending: Gray

### Badges & Tags
**Strategy Tags:**
- Pill-shaped (rounded-full)
- Subtle colored backgrounds (unique per tag)
- Small text (text-xs)
- Used in trade list and performance breakdowns

**Streak Badges:**
- Circular with number inside
- Fire emoji or calendar icon
- Gamified feel (gold/silver tiers)

### State Indicators
**Late Entry Flag:**
- Small warning badge next to date
- Amber accent with clock icon

**SL Compliance:**
- Toggle switch with clear on/off states
- Green checkmark when respected, red X when not

## Dashboard Organization

**Top Section:**
- Welcome banner with user's name and daily streak
- Quick stats row (4 hero metric cards)

**Charts Section:**
- Full-width equity curve vs Nifty (primary focus)
- AI insight panel immediately below
- Two-column grid: Win/Loss rate pie chart | Avg gain/loss bar chart
- AI insights after each row
- Strategy performance breakdown (full-width table or card grid)
- Emotion/behavior word cloud or frequency chart
- Risk management compliance chart (SL tracking)

**Bottom Section:**
- Export options (CSV/PDF buttons)
- Course upsell CTA placeholder (simple banner, non-intrusive)

## Accessibility & UX

**Touch Targets:** All interactive elements minimum 44x44px
**Forms:** Clear validation messages inline, not intrusive alerts
**Auto-save:** Subtle confirmation toast (bottom of screen, 2-second fade)
**Loading States:** Skeleton screens for charts, spinner for form submission
**Error Recovery:** Friendly Hindi/Hinglish error messages with suggested fixes

## Responsive Breakpoints

- Mobile: Base styles (320px+)
- Tablet: md: (768px+) - 2-column grids emerge
- Desktop: lg: (1024px+) - 3-column grids, sidebar navigation

## Images

**Hero/Header:** No large hero image needed - this is a utility-first app. Focus on quick access to forms and data.

**Decorative Elements:**
- Small illustrations for empty states (e.g., "No trades yet - add your first trade!")
- Icon set for trade types, emotions, strategy tags (use Heroicons)
- Chart background subtle patterns (grid, gradient overlays)

**Social Cards:** Generated dynamic preview images (canvas-based or server-side generation) with user's data visualized

## Language Toggle

- Compact pill toggle (EN/HI) in top-right of dashboard
- Affects AI tips, error messages, and labels
- Persistent selection (saved to user preferences)

This design creates a professional, efficient, and motivational trading journal that Indian traders will want to use daily, combining the speed of Notion with the trust of established fintech platforms.