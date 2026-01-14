# 🌳 Complete File Tree - Tabsy Restaurant Template

Visual representation of the entire project structure with descriptions.

---

## 📂 Project Root

```
tabsy-restaurant-template/
│
├── 📄 App.tsx                          # Main application component with routing
├── 📄 README.md                        # Project overview and introduction
├── 📄 QUICKSTART.md                    # 15-minute setup guide
├── 📄 CUSTOMIZATION.md                 # Complete customization reference
├── 📄 DEPLOYMENT.md                    # Production deployment guide
├── 📄 COMPONENTS.md                    # Component library documentation
├── 📄 ARCHITECTURE.md                  # Technical architecture guide
├── 📄 CHANGELOG.md                     # Version history
├── 📄 PROJECT_SUMMARY.md               # High-level project summary
├── 📄 FILE_TREE.md                     # This file
│
├── 📁 components/                      # All React components
│   │
│   ├── 📁 ui/                          # shadcn/ui base components (40+)
│   │   ├── 📄 accordion.tsx            # Collapsible content sections
│   │   ├── 📄 alert-dialog.tsx         # Modal confirmation dialogs
│   │   ├── 📄 alert.tsx                # Notification messages
│   │   ├── 📄 aspect-ratio.tsx         # Aspect ratio container
│   │   ├── 📄 avatar.tsx               # User avatar display
│   │   ├── 📄 badge.tsx                # Small status indicators
│   │   ├── 📄 breadcrumb.tsx           # Navigation breadcrumbs
│   │   ├── 📄 button.tsx               # Button component (primary UI element)
│   │   ├── 📄 calendar.tsx             # Date picker
│   │   ├── 📄 card.tsx                 # Content container cards
│   │   ├── 📄 carousel.tsx             # Image/content carousel
│   │   ├── 📄 chart.tsx                # Data visualization
│   │   ├── 📄 checkbox.tsx             # Checkbox input
│   │   ├── 📄 collapsible.tsx          # Expandable sections
│   │   ├── 📄 command.tsx              # Command palette
│   │   ├── 📄 context-menu.tsx         # Right-click menu
│   │   ├── 📄 dialog.tsx               # Modal dialogs
│   │   ├── 📄 drawer.tsx               # Slide-in panels
│   │   ├── 📄 dropdown-menu.tsx        # Dropdown menus
│   │   ├── 📄 form.tsx                 # Form components
│   │   ├── 📄 hover-card.tsx           # Hover preview card
│   │   ├── 📄 input-otp.tsx            # OTP input field
│   │   ├── 📄 input.tsx                # Text input field
│   │   ├── 📄 label.tsx                # Form labels
│   │   ├── 📄 menubar.tsx              # Menu bar navigation
│   │   ├── 📄 navigation-menu.tsx      # Navigation menu
│   │   ├── 📄 pagination.tsx           # Page navigation
│   │   ├── 📄 popover.tsx              # Popover content
│   │   ├── 📄 progress.tsx             # Progress bar
│   │   ├── 📄 radio-group.tsx          # Radio button group
│   │   ├── 📄 resizable.tsx            # Resizable panels
│   │   ├── 📄 scroll-area.tsx          # Scrollable area
│   │   ├── 📄 select.tsx               # Select dropdown
│   │   ├── 📄 separator.tsx            # Visual divider
│   │   ├── 📄 sheet.tsx                # Side sheet panel
│   │   ├── 📄 sidebar.tsx              # Sidebar navigation
│   │   ├── 📄 skeleton.tsx             # Loading skeleton
│   │   ├── 📄 slider.tsx               # Slider input
│   │   ├── 📄 sonner.tsx               # Toast notifications
│   │   ├── 📄 switch.tsx               # Toggle switch
│   │   ├── 📄 table.tsx                # Data table
│   │   ├── 📄 tabs.tsx                 # Tabbed content
│   │   ├── 📄 textarea.tsx             # Multiline text input
│   │   ├── 📄 toggle-group.tsx         # Toggle button group
│   │   ├── 📄 toggle.tsx               # Toggle button
│   │   ├── 📄 tooltip.tsx              # Hover tooltips
│   │   ├── 📄 use-mobile.ts            # Mobile detection hook
│   │   └── 📄 utils.ts                 # Utility functions
│   │
│   ├── 📁 figma/                       # System components (protected)
│   │   └── 📄 ImageWithFallback.tsx    # Image with error handling
│   │
│   ├── 📄 AnnouncementBar.tsx          # Dismissible promo banner
│   ├── 📄 Navigation.tsx               # Main site navigation
│   ├── 📄 HeroSection.tsx              # Landing page hero
│   ├── 📄 HoursBadge.tsx               # Open/closed status indicator
│   ├── 📄 MenuGrid.tsx                 # Menu display with filters
│   ├── 📄 MenuItemModal.tsx            # Menu item detail modal
│   ├── 📄 ReviewCarousel.tsx           # Customer testimonials slider
│   ├── 📄 StickyActionBar.tsx          # Mobile bottom navigation
│   ├── 📄 MapCard.tsx                  # Location map display
│   ├── 📄 SocialGrid.tsx               # Instagram-style photo grid
│   ├── 📄 NewsletterForm.tsx           # Email signup form
│   └── 📄 FooterCompact.tsx            # Site footer
│
├── 📁 pages/                           # Page-level components
│   ├── 📄 Home.tsx                     # Homepage with all sections
│   ├── 📄 Menu.tsx                     # Full menu page
│   ├── 📄 Order.tsx                    # Online ordering page
│   ├── 📄 About.tsx                    # About us page
│   ├── 📄 Events.tsx                   # Events & catering page
│   └── 📄 Contact.tsx                  # Contact page
│
├── 📁 hooks/                           # Custom React hooks
│   └── 📄 useConfig.ts                 # Configuration loader hook
│
├── 📁 utils/                           # Utility functions
│   └── 📄 hours.ts                     # Time & formatting utilities
│
├── 📁 data/                            # Configuration data
│   └── 📁 sample/                      # Sample restaurant tenant
│       ├── 📄 config.json              # Main configuration
│       ├── 📄 hours.json               # Operating hours
│       ├── 📄 menu.json                # Menu data
│       └── 📄 logo.svg                 # Restaurant logo
│
├── 📁 styles/                          # Global styles
│   └── 📄 globals.css                  # Tailwind config & design tokens
│
└── 📁 guidelines/                      # Development guidelines
    └── 📄 Guidelines.md                # Coding guidelines

```

---

## 📊 File Statistics

### By Type
```
TypeScript/TSX Files:  67
JSON Files:            3
CSS Files:             1
SVG Files:             1
Markdown Files:        10
─────────────────────────
Total Files:           82
```

### By Category
```
Components:            53 (13 custom + 40 shadcn/ui)
Pages:                 6
Hooks:                 1
Utils:                 1
Config Files:          3
Documentation:         10
Styles:                1
Assets:                1
System:                6
```

### Lines of Code (Approximate)
```
React Components:      ~3,500 lines
Pages:                 ~1,200 lines
Configuration:         ~400 lines
Documentation:         ~5,000 lines
Styles:                ~190 lines
────────────────────────────────
Total:                 ~10,290 lines
```

---

## 🎯 File Purposes

### Core Application Files

**App.tsx** (120 lines)
- Main application entry point
- Client-side routing logic
- Configuration loading
- Page rendering
- SEO management

### Custom Components (13 files, ~1,800 lines)

**AnnouncementBar.tsx** (~35 lines)
- Promotional banner
- Dismissible functionality
- Brand color theming

**Navigation.tsx** (~100 lines)
- Desktop navigation
- Mobile hamburger menu
- Active page indicator
- CTA buttons

**HeroSection.tsx** (~75 lines)
- Full-screen hero
- Background image overlay
- Dual CTAs
- Entrance animations

**HoursBadge.tsx** (~50 lines)
- Real-time open/closed status
- Today's hours display
- Card and inline variants

**MenuGrid.tsx** (~150 lines)
- Menu category tabs
- Search functionality
- Dietary filters
- Item grid display
- Modal triggering

**MenuItemModal.tsx** (~80 lines)
- Item detail view
- Large image display
- Dietary badges
- Add-ons list
- Price display

**ReviewCarousel.tsx** (~120 lines)
- Customer testimonials
- Auto-rotation
- Manual navigation
- Star ratings

**StickyActionBar.tsx** (~70 lines)
- Mobile-only bottom bar
- Quick action buttons
- Brand color accents

**MapCard.tsx** (~70 lines)
- Location display
- Map preview/embed
- Directions button

**SocialGrid.tsx** (~80 lines)
- Photo grid
- Social links
- Hover effects

**NewsletterForm.tsx** (~70 lines)
- Email input
- Submit handler
- Success state

**FooterCompact.tsx** (~120 lines)
- Multi-column layout
- Quick links
- Contact info
- Social media

### Pages (6 files, ~1,200 lines)

**Home.tsx** (~220 lines)
- Hero section
- Hours widget
- Featured menu
- Reviews
- Map
- Social grid
- Newsletter

**Menu.tsx** (~60 lines)
- Header
- MenuGrid integration
- Brand color theming

**Order.tsx** (~100 lines)
- Features display
- Order CTA
- Reservation link
- Integration info

**About.tsx** (~220 lines)
- Brand story
- Team grid
- Core values
- Sustainability section

**Events.tsx** (~260 lines)
- Event listings
- Catering options
- Inquiry form

**Contact.tsx** (~180 lines)
- Contact cards
- Hours display
- Map
- FAQ section

### Configuration Files (3 files, ~400 lines)

**config.json** (~50 lines)
- Restaurant info
- Branding
- Contact details
- Integrations
- SEO settings

**hours.json** (~20 lines)
- Weekly schedule
- Special hours
- Timezone

**menu.json** (~330 lines)
- Categories
- Menu items
- Dietary filters
- Pricing

### Hooks & Utils (2 files, ~150 lines)

**useConfig.ts** (~90 lines)
- Configuration loader
- Type definitions
- State management

**hours.ts** (~60 lines)
- isOpenNow()
- getTodayHours()
- getFormattedPhone()

### Documentation (10 files, ~5,000 lines)

**README.md** (~250 lines)
- Project overview
- Features
- Tech stack
- Quick start

**QUICKSTART.md** (~300 lines)
- 15-minute setup
- Checklist
- Common tasks
- Testing

**CUSTOMIZATION.md** (~600 lines)
- Complete guide
- All customization levels
- Code examples
- Best practices

**DEPLOYMENT.md** (~400 lines)
- Platform guides
- Integration setup
- Performance optimization
- Production checklist

**COMPONENTS.md** (~700 lines)
- All components
- Props documentation
- Usage examples
- Best practices

**ARCHITECTURE.md** (~800 lines)
- Technical architecture
- Design patterns
- Data flow
- Performance

**CHANGELOG.md** (~250 lines)
- Version history
- Feature list
- Roadmap

**PROJECT_SUMMARY.md** (~500 lines)
- High-level overview
- Statistics
- Use cases
- Business value

**FILE_TREE.md** (This file, ~500 lines)
- Complete file tree
- File descriptions
- Statistics

**Guidelines.md** (~700 lines)
- Coding standards
- Development guidelines

---

## 🔍 File Relationships

### Dependency Graph

```
App.tsx
  ├── useConfig.ts
  ├── Navigation.tsx
  ├── AnnouncementBar.tsx
  ├── StickyActionBar.tsx
  ├── FooterCompact.tsx
  └── Pages/
      ├── Home.tsx
      │   ├── HeroSection.tsx
      │   ├── HoursBadge.tsx
      │   ├── ReviewCarousel.tsx
      │   ├── MapCard.tsx
      │   ├── SocialGrid.tsx
      │   └── NewsletterForm.tsx
      ├── Menu.tsx
      │   ├── MenuGrid.tsx
      │   └── MenuItemModal.tsx
      ├── Order.tsx
      ├── About.tsx
      ├── Events.tsx
      └── Contact.tsx
          ├── MapCard.tsx
          └── HoursBadge.tsx

All components use:
  ├── shadcn/ui components
  ├── utils/hours.ts
  └── Motion (framer-motion)
```

### Import Flow

```
High Level:
App.tsx → Pages → Components → UI Components

Configuration:
useConfig.ts → JSON files → Components

Utilities:
hours.ts → Components (HoursBadge, Contact)

Styles:
globals.css → All components (via Tailwind)
```

---

## 📦 Bundle Structure (Production)

```
dist/
├── index.html              # Entry HTML
├── assets/
│   ├── index.[hash].js     # Main bundle (~200KB)
│   ├── index.[hash].css    # Styles (~50KB)
│   └── vendor.[hash].js    # Dependencies (~150KB)
├── data/
│   └── sample/
│       ├── config.json
│       ├── hours.json
│       ├── menu.json
│       └── logo.svg
└── [other assets]
```

---

## 🎨 Component Hierarchy

### Visual Component Tree

```
App
│
├─ AnnouncementBar
├─ Navigation
├─ Page (Dynamic)
│  │
│  ├─ Home
│  │  ├─ HeroSection
│  │  ├─ HoursBadge (card variant)
│  │  ├─ Featured Menu Cards
│  │  ├─ ReviewCarousel
│  │  ├─ MapCard
│  │  ├─ SocialGrid
│  │  └─ NewsletterForm
│  │
│  ├─ Menu
│  │  ├─ Header
│  │  └─ MenuGrid
│  │     ├─ Search Input
│  │     ├─ Dietary Filters
│  │     ├─ Category Tabs
│  │     └─ Menu Item Cards
│  │        └─ MenuItemModal (on click)
│  │
│  ├─ Order
│  │  ├─ Feature Cards
│  │  ├─ Order CTA
│  │  └─ Reservation Card
│  │
│  ├─ About
│  │  ├─ Story Section
│  │  ├─ Values Grid
│  │  ├─ Team Grid
│  │  └─ Sustainability Banner
│  │
│  ├─ Events
│  │  ├─ Event Cards
│  │  ├─ Catering Options
│  │  └─ Inquiry Form
│  │
│  └─ Contact
│     ├─ Contact Info Cards
│     ├─ MapCard
│     ├─ Quick Actions
│     └─ FAQ Section
│
├─ FooterCompact
├─ StickyActionBar (mobile only)
└─ Toaster
```

---

## 🚀 Quick Navigation

### Need to modify...

**Site name/colors:**
→ `/data/sample/config.json`

**Business hours:**
→ `/data/sample/hours.json`

**Menu items:**
→ `/supabase/seed/menu.json`

**Navigation links:**
→ `/components/Navigation.tsx`

**Homepage layout:**
→ `/pages/Home.tsx`

**Add new page:**
1. Create `/pages/NewPage.tsx`
2. Update `/App.tsx` routing
3. Add to Navigation

**Styling:**
→ `/styles/globals.css` (tokens)
→ Component files (Tailwind classes)

**Documentation:**
→ Root `*.md` files

---

## 📝 File Conventions

### Naming
- Components: `PascalCase.tsx`
- Hooks: `useName.ts`
- Utils: `camelCase.ts`
- Pages: `PascalCase.tsx`
- Config: `kebab-case.json`

### Organization
- One component per file
- Co-locate related files
- Group by feature/domain
- Separate UI from logic

### Comments
- JSDoc for complex components
- Inline comments for tricky logic
- README for directory purpose

---

This file tree provides a complete map of the project structure. Use it as a quick reference guide when navigating the codebase.
