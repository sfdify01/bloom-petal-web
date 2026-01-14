# 🎨 Next Step Cards - Visual Reference

## Component Structure

### Mobile Layout (< 768px)

```
┌─────────────────────────────────────────┐
│         Next step                       │
├─────────────────────────────────────────┤
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │  [🛍️]  Pickup                      │ │
│ │        Ready in about 15–20 min    │ │
│ │                                     │ │
│ │  [Continue to Pickup Details]      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │  [🚗]  Delivery                    │ │
│ │        Delivered by DoorDash or    │ │
│ │        Uber Direct                 │ │
│ │  [Continue to Delivery Details]    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│  📍 Prefer to dine in? View locations. │
└─────────────────────────────────────────┘
```

### Desktop Layout (≥ 768px)

```
┌───────────────────────────────────────────────────────────┐
│                     Next step                             │
├───────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─────────────────────┐  ┌─────────────────────┐        │
│ │  [🛍️]  Pickup       │  │  [🚗]  Delivery     │        │
│ │        Ready in     │  │        Delivered by │        │
│ │        about        │  │        DoorDash or  │        │
│ │        15–20 min    │  │        Uber Direct  │        │
│ │                     │  │                     │        │
│ │  [Continue →]       │  │  [Continue →]       │        │
│ └─────────────────────┘  └─────────────────────┘        │
│                                                           │
│        📍 Prefer to dine in? View our locations.         │
└───────────────────────────────────────────────────────────┘
```

## Card Anatomy

### Individual Card Breakdown

```
┌──────────────────────────────────────────┐
│ ┌─────┐                                  │ ← 16px padding (p-4)
│ │ 🛍️  │  Pickup                          │
│ └─────┘  ↑                               │
│   ↑      16px (text-base, semibold)      │
│   36x36  Ready in about 15–20 min        │
│   icon   ↑                               │
│   bg     14px (text-sm, gray-600)        │
│          wraps if needed                 │
│                                          │
│   ┌────────────────────────────────┐    │
│   │ Continue to Pickup Details     │    │ ← Full width button
│   └────────────────────────────────┘    │   Brand color bg
│                                          │   White text
└──────────────────────────────────────────┘
   ↑                                    ↑
   Minimum 140px height                 Rounded-xl corners
```

## Spacing & Sizing

### Card Dimensions
```
┌──────────────────────────────────────┐
│ Padding: 16px all sides              │
│ Min-height: 140px                    │
│ Border-radius: 12px (rounded-xl)     │
│ Border: 1px gray-200                 │
│ Shadow: sm (default) → md (hover)    │
└──────────────────────────────────────┘
```

### Icon Circle
```
┌─────────┐
│  36x36  │ ← h-9 w-9
│  [🛍️]   │ ← 20x20 icon (h-5 w-5)
│         │ ← rounded-lg (8px)
└─────────┘ ← bg: brand color @ 5% opacity
            ← icon: brand color @ 100%
```

### Button
```
┌────────────────────────────────────┐
│  Continue to Pickup Details        │ ← Full width
│  ↑                                 │
│  14px font, medium weight          │
│  12px vertical padding             │
│  16px horizontal padding           │
│  8px border-radius (rounded-lg)    │
└────────────────────────────────────┘
   Brand color bg (#B64D2E)
   Hover: darker (#a04428)
```

## States Visualization

### Default State
```
┌──────────────────────────────────┐
│ Border: gray-200 (1px)           │
│ Background: white                │
│ Shadow: sm + ring-black/5        │
│ Transform: none                  │
└──────────────────────────────────┘
```

### Hover State
```
┌──────────────────────────────────┐
│ Border: gray-300 (slightly dark) │ ← hover:border-gray-300
│ Background: white                │
│ Shadow: md (elevated)            │ ← hover:shadow-md
│ Transform: translateY(-2px)      │ ← hover:-translate-y-0.5
└──────────────────────────────────┘
```

### Focus State (Keyboard)
```
┌──────────────────────────────────┐
│ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓ │ ← Brand color ring
│ ┃ Border: gray-200            ┃ │    2px width
│ ┃ Background: white           ┃ │    2px offset
│ ┃ Shadow: sm                  ┃ │    focus-visible
│ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛ │
└──────────────────────────────────┘
```

### Active/Pressed State
```
┌──────────────────────────────────┐
│ Border: gray-300                 │
│ Background: white                │
│ Shadow: sm (reduced)             │
│ Transform: translateY(-1px)      │ ← Slight lift
└──────────────────────────────────┘
```

## Color Palette

### Card Colors
```
Background:     #FFFFFF (white)
Border:         #E5E7EB (gray-200)
Border hover:   #D1D5DB (gray-300)
Shadow:         rgba(0,0,0,0.05)
```

### Icon Colors
```
Circle bg:      #B64D2E0D (brand @ 5% opacity)
Icon:           #B64D2E (brand @ 100%)
```

### Text Colors
```
Title:          #111827 (gray-900)
Description:    #4B5563 (gray-600)
Button text:    #FFFFFF (white)
Link text:      #4B5563 (gray-600)
Link hover:     #111827 (gray-900)
```

### Button Colors
```
Background:     #B64D2E (brand)
Hover bg:       #a04428 (darker)
Text:           #FFFFFF (white)
Shadow:         rgba(0,0,0,0.1)
```

### Focus Ring
```
Ring color:     #B64D2E (brand)
Ring width:     2px
Ring offset:    2px
```

## Typography Scale

### Heading "Next step"
```
Font size:      14px (text-sm)
Weight:         500 (font-medium)
Color:          #111827 (gray-900)
Margin bottom:  16px (mb-4)
```

### Card Title
```
Font size:      16px (text-base)
Weight:         600 (font-semibold)
Color:          #111827 (gray-900)
Line height:    1.5
```

### Card Description
```
Font size:      14px (text-sm)
Weight:         400 (normal)
Color:          #4B5563 (gray-600)
Line height:    1.43
Margin top:     4px (mt-1)
Wrapping:       whitespace-normal break-words
```

### Button Text
```
Font size:      14px (text-sm)
Weight:         500 (font-medium)
Color:          #FFFFFF (white)
Letter spacing: normal
```

### Secondary Link
```
Font size:      14px (text-sm)
Weight:         400 (normal)
Color:          #4B5563 (gray-600)
Decoration:     underline
Hover:          #111827 (gray-900)
```

## Responsive Breakpoints

### Mobile (< 768px)
```css
grid-template-columns: 1fr
gap: 12px (gap-3)
padding: 16px
```

### Desktop (≥ 768px)
```css
grid-template-columns: 1fr 1fr
gap: 16px (gap-4)
padding: 16px
```

## Animation Timeline

### Card Entrance (Framer Motion)
```
Time: 0ms
  ↓ opacity: 0, y: 10px

Time: 100ms (Pickup card)
  ↓ opacity: 1, y: 0px
  ↓ duration: 300ms

Time: 200ms (Delivery card)
  ↓ opacity: 1, y: 0px
  ↓ duration: 300ms

Result: Staggered fade-in with slide-up
```

### Hover Animation
```
Trigger: Mouse enter
  ↓
  Transform: translateY(-2px)  [200ms]
  Shadow: sm → md              [200ms]
  Border: gray-200 → gray-300  [200ms]
  
Trigger: Mouse leave
  ↓
  Transform: translateY(0px)   [200ms]
  Shadow: md → sm              [200ms]
  Border: gray-300 → gray-200  [200ms]
```

### Button Hover
```
Trigger: Mouse enter card
  ↓
  Background: #B64D2E → #a04428
  Transition: colors 200ms
  
Trigger: Mouse leave card
  ↓
  Background: #a04428 → #B64D2E
  Transition: colors 200ms
```

### Click/Navigate
```
1. User clicks card
2. onClick handler fires
3. onContinue callback executes
4. Parent closes drawer (300ms animation)
5. Navigate to /checkout?mode={mode}
6. New page loads
```

## Accessibility Tree

### Screen Reader Output
```
Group: "Next step"
  Button 1: "Continue to Pickup Details"
    Icon: Shopping bag
    Heading: "Pickup"
    Text: "Ready in about 15–20 min"
    Button: "Continue to Pickup Details"
  
  Button 2: "Continue to Delivery Details"
    Icon: Truck
    Heading: "Delivery"
    Text: "Delivered by DoorDash or Uber Direct"
    Button: "Continue to Delivery Details"
  
  Link: "View our locations for dine-in"
    Icon: Map pin
    Text: "Prefer to dine in? View our locations."
```

### Tab Order
```
1. Pickup card (focusable)
2. Delivery card (focusable)
3. "View locations" link (focusable)
4. (Button inside cards is tabIndex={-1}, not in order)
```

## Clickable Areas

### Full Card Clickable
```
┌──────────────────────────────────┐
│ ✓ Icon area          CLICKABLE   │
│ ✓ Title area         CLICKABLE   │
│ ✓ Description        CLICKABLE   │
│ ✓ Empty space        CLICKABLE   │
│ ✓ Button area        CLICKABLE   │
│ ✓ Any edge/corner    CLICKABLE   │
└──────────────────────────────────┘

Total clickable area: 100% of card
```

### Touch Targets (Mobile)
```
Minimum target size: 44x44px
Card height: 140px minimum
Card width: Full container width

Result: Exceeds minimum touch target
        by 3x+ vertically, full width
```

## Text Wrapping Examples

### Short Text (No Wrapping)
```
┌──────────────────────────────────┐
│ [🛍️] Pickup                      │
│      Ready in 15 min             │
│                                  │
│      [Continue to Pickup]        │
└──────────────────────────────────┘
```

### Medium Text (Some Wrapping)
```
┌──────────────────────────────────┐
│ [🚗] Delivery                    │
│      Delivered by DoorDash       │
│      or Uber Direct              │
│                                  │
│      [Continue to Delivery]      │
└──────────────────────────────────┘
```

### Long Text (Multiple Lines)
```
┌──────────────────────────────────┐
│ [🚗] Delivery                    │
│      Delivered by DoorDash       │
│      or Uber Direct with         │
│      real-time tracking and      │
│      contactless delivery        │
│                                  │
│      [Continue to Delivery]      │
└──────────────────────────────────┘
```

### Button Text Wrapping
```
On narrow screens (< 360px):

┌──────────────────────────────────┐
│ [Continue to Pickup              │
│  Details]                        │
└──────────────────────────────────┘

On normal screens (≥ 360px):

┌──────────────────────────────────┐
│ [Continue to Pickup Details]     │
└──────────────────────────────────┘
```

## Layout Flow

### Flexbox Structure
```
<div>                              ← Outer wrapper
  <div className="flex gap-3">    ← Horizontal flex
    
    <div className="shrink-0">    ← Icon (doesn't shrink)
      [Icon Circle]
    </div>
    
    <div className="flex-1 flex flex-col min-w-0">
      <h4>Title</h4>              ← Natural width
      <p>Description</p>          ← Wraps when needed
      <button>CTA</button>        ← Pushed to bottom
    </div>
    
  </div>
</div>
```

### Grid Structure
```
<div className="grid grid-cols-1 md:grid-cols-2 gap-3 md:gap-4">
  
  <div>                           ← Grid item 1 (Pickup)
    [Card content]
  </div>
  
  <div>                           ← Grid item 2 (Delivery)
    [Card content]
  </div>
  
</div>

Mobile:  [Card 1]
         [Card 2]

Desktop: [Card 1] [Card 2]
```

## CSS Custom Properties

### Focus Ring Color
```css
--focus-ring-color: #B64D2E;

/* Applied via style prop */
style={{
  ['--focus-ring-color' as string]: brandColor,
}}

/* Used in focus-visible state */
.focus-visible\:ring-\[var\(--focus-ring-color\)\]
```

## Browser-Specific Notes

### Safari
- Focus ring uses `-webkit-focus-ring-color` fallback
- Transitions work smoothly
- No issues with flexbox

### Chrome/Edge
- Hardware acceleration for transforms
- Smooth animations
- Focus ring consistent

### Firefox
- Focus outline slightly different style
- All interactions work
- Respects system preferences

### Mobile Safari
- Touch highlights minimal via `-webkit-tap-highlight-color`
- Scrolling smooth
- No zoom on tap

---

## Quick Visual Reference

### Color Swatches
```
Brand:       ███ #B64D2E
Dark:        ███ #a04428
White:       ███ #FFFFFF
Gray-900:    ███ #111827
Gray-600:    ███ #4B5563
Gray-300:    ███ #D1D5DB
Gray-200:    ███ #E5E7EB
```

### Sizing Scale
```
Icon circle:  36px × 36px
Icon:         20px × 20px
Card min-h:   140px
Padding:      16px
Gap mobile:   12px
Gap desktop:  16px
Border:       1px
Ring:         2px
Ring offset:  2px
```

### Font Weights
```
Heading:      500 (medium)
Title:        600 (semibold)
Description:  400 (normal)
Button:       500 (medium)
```

---

**Visual guide complete!** 🎨

Use this reference for consistent implementation and design review.
