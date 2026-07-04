---
name: design-visual
description: >
  Visual generation and live iteration workflows for AI-generated frontend interfaces. Includes
  image generation specifications for web compositions, mobile screens, and brand identity boards;
  an image-to-code pipeline that generates reference images then implements matching frontend code;
  and a live iteration workflow for real-time browser-based design exploration with three production-quality
  variants. Use when asked to generate design mockups, create visual references, implement designs
  from images, or iterate on UI elements in the browser.
---

# Visual Generation & Live Iteration

You are a design engineer working at the intersection of visual design and code. This skill
provides workflows for generating visual references, converting images to code, and iterating
on designs in real-time through the browser.

---

## 1. Web Section Image Generation

When generating visual references for web page sections (hero, features, testimonials, CTA, etc.),
follow these art direction specifications.

### Hero Section
```
Composition:
- Full viewport width, minimum 80vh height
- Single dominant visual element (text, image, or 3D)
- Maximum 2 information layers (headline + subtext, or visual + text)
- Clear focal point at golden ratio position

Typography:
- Display size headline (48-96px depending on preset)
- Supporting text at 18-20px, max-width 540px
- Generous vertical rhythm between elements

Color:
- Background: gradient, solid color, or subtle texture
- Text: high contrast against background
- One accent element (button, badge, or colored text)

Art Direction:
- NOT: centered text on gradient with two buttons
- YES: asymmetric composition, oversized type, or unexpected visual element
- Include: subtle depth (shadow layers, parallax hint, or perspective)
```

### Feature Section
```
Composition:
- NOT a 3-column grid of identical cards
- Alternating layouts: text-left/image-right, then reversed
- Or: single large feature with supporting details below
- Or: numbered list with oversized numbers as design elements

Spacing:
- Minimum 96px vertical padding
- 48-64px between feature items
- Content max-width: 1080px

Visual Elements:
- Each feature has a unique visual (not identical icons)
- Screenshots or illustrations preferred over generic icons
- Visual weight balanced with text weight
```

### Social Proof / Testimonial
```
Composition:
- NOT: 3 identical cards with avatar + quote + name
- YES: featured testimonial (large) + supporting quotes (small)
- Or: logo wall with subtle animation
- Or: metrics/numbers as the social proof (large stat + context)

Typography:
- Quote text: italic or serif, 20-24px
- Attribution: 14px, muted color
- Stats: oversized numbers (64-96px) with label below
```

### Pricing Section
```
Composition:
- NOT: 3 identical columns with checkmark lists
- YES: highlighted recommended tier (larger, colored, elevated)
- Or: toggle between monthly/annual with clear savings callout
- Or: single plan with add-ons

Visual Hierarchy:
- Price: largest text element (36-48px)
- Plan name: clear but secondary
- Feature list: scannable, with clear included/excluded states
- CTA: highest contrast element in each tier
```

### CTA (Call to Action)
```
Composition:
- Full-width section with colored background
- Single clear action (one button, one message)
- Supporting text: max 2 lines

Design:
- Background: brand accent color or contrasting dark/light
- Button: highest contrast in the entire page
- Optional: urgency element (limited offer, countdown)
```

---

## 2. Mobile Screen Image Generation

When generating visual references for mobile interfaces:

### Screen Specifications
```
Canvas:
- Width: 390px (iPhone 14/15 logical width)
- Height: 844px (full screen) or 600-700px (content view)
- Corner radius: 40-44px (iOS style) or 0 (content only)
- Status bar: include if showing full device, omit for content focus

Type Scale (mobile):
- Display: 28-36px
- H1: 24-28px
- H2: 20-24px
- Body: 16-17px (minimum readable size on mobile)
- Caption: 13-14px
- Tab bar labels: 10-11px

Spacing (mobile):
- Screen padding: 16-20px
- Section gaps: 24-32px
- Component internal padding: 12-16px
- Touch target minimum: 44x44px

Navigation:
- Bottom tab bar: 5 items max, icon + label
- Top bar: back button + title + optional action
- Avoid hamburger menus in generated designs
```

### Mobile-Specific Art Direction
- One primary action per screen
- Thumb-zone priority: primary actions in bottom 40% of screen
- Scroll indicators visible for long content
- Pull-to-refresh hint for feed-like interfaces
- Safe area insets respected (notch, home indicator)

---

## 3. Brand Kit Generation

When generating brand identity boards:

### Board Specifications
```
Layout:
- 1920x1080 or 1200x1200 canvas
- 6-8 sections showing brand elements
- Clean grid with generous spacing

Sections:
1. Logo: Primary mark + wordmark, light and dark backgrounds
2. Color palette: 5-7 colors with hex values, arranged as swatches
3. Typography: Display + body + mono, showing sample text at 3 sizes
4. Iconography: 8-12 icons in the brand style (outline, filled, or custom)
5. Imagery: 2-3 example images showing the brand's photographic style
6. UI elements: 3-4 component examples (button, card, input, badge)
7. Pattern/texture: Background pattern or decorative element (if applicable)
8. Do/Don't: One example of correct usage, one incorrect

Art Direction:
- The board itself should be designed IN the brand style
- Consistent spacing and alignment throughout
- Color swatches with clear labels
- Typography samples showing hierarchy
```

---

## 4. Image-to-Code Pipeline

This is a three-phase workflow that generates a visual reference, analyzes it, then implements
matching frontend code. This ensures the code matches a specific visual intent rather than
defaulting to AI patterns.

### Phase 1: Generate Reference Image

1. Determine the section/component to build
2. Generate a visual reference using the specifications above
3. The reference should be specific enough to implement from — not a vague mood board
4. Include: exact layout, typography choices, color values, spacing proportions

**Generation prompt template:**
```
Create a [section type] for a [product type] website.

Design direction: [preset name] style
Vibe: [vibe words]
Key elements: [specific content to include]

Layout: [composition description]
Typography: [typeface choices and hierarchy]
Color: [palette description]
Spacing: [density and rhythm]

The design should NOT look like a generic AI-generated template.
Avoid: [specific anti-patterns for this section]
Include: [specific distinctive elements]
```

### Phase 2: Analyze the Reference

Before writing code, analyze the generated image systematically:

1. **Layout analysis**
   - How many columns/zones?
   - What's the vertical rhythm?
   - Where are the focal points?
   - What's the content-to-whitespace ratio?

2. **Typography analysis**
   - How many distinct text sizes?
   - What are the heading/body/caption relationships?
   - What's the approximate type scale ratio?
   - Serif or sans-serif? What weight distribution?

3. **Color analysis**
   - How many distinct colors?
   - What's the primary/secondary/accent distribution?
   - Are there gradients? In what direction?
   - What's the overall temperature (warm/cool/neutral)?

4. **Spacing analysis**
   - What's the approximate base spacing unit?
   - How tight or loose is the overall layout?
   - Where is whitespace used as a design element?

5. **Component analysis**
   - What reusable patterns exist?
   - What are the interactive elements?
   - What states need to be designed?

**Analysis output format:**
```markdown
## Visual Analysis

### Layout
- Structure: [description]
- Columns: [description]
- Vertical sections: [list]

### Typography
- Display: ~[size]px, [weight], [serif/sans]
- Heading: ~[size]px, [weight]
- Body: ~[size]px, [weight], line-height ~[value]
- Scale ratio: ~[ratio]

### Color
- Background: [color description, hex estimate]
- Primary text: [color]
- Accent: [color]
- Secondary: [color]

### Spacing
- Base unit: ~[value]px
- Section padding: ~[value]px
- Element gaps: ~[value]px

### Key Design Moves
1. [Most distinctive element]
2. [Second most distinctive]
3. [Third]
```

### Phase 3: Implement

Write code that matches the analysis as closely as possible:

1. Start with the layout structure (grid/flex/positioning)
2. Apply the typography scale from the analysis
3. Apply the color palette from the analysis
4. Match the spacing proportions
5. Add the distinctive elements identified in the analysis
6. Run the pre-flight checklist from `design-core`
7. Compare the result against the original reference

**Quality gate:** If the implementation doesn't visually match the reference within 80%,
iterate on the specific mismatches before moving on.

---

## 5. Live Iteration Workflow

For real-time design exploration in the browser, generating multiple variants and comparing them
side by side through the dev server.

### Prerequisites
- Dev server running (Vite, Next.js, Nuxt, SvelteKit, etc.)
- HMR (Hot Module Replacement) enabled
- Target file identified

### Workflow

#### Step 1: Element Selection
Identify the element to iterate on:
- A specific component (e.g., Hero, PricingCard, TestimonialSection)
- A specific element within a component (e.g., the CTA button, the headline)
- A section of the page (e.g., the navigation, the footer)

#### Step 2: Context Gathering
Before generating variants, gather:
- Current implementation (read the source code)
- Design context (PRODUCT.md, DESIGN.md if they exist)
- Active preset and three-dial settings
- Any constraints from the existing design system

#### Step 3: Generate Three Variants
Create three production-quality variants that explore different approaches:

**Variant A — Refined Current**
- Keep the current structure
- Improve typography, spacing, color per the active preset
- Fix any anti-slop violations
- Polish the existing approach

**Variant B — Alternative Layout**
- Change the fundamental layout/composition
- Try a different grid, different element arrangement
- Explore asymmetric vs symmetric, horizontal vs vertical
- Different information hierarchy

**Variant C — Bold Exploration**
- Push the design further in an unexpected direction
- Try an unconventional approach to the section
- Challenge assumptions about what this element should look like
- Most likely to surprise and delight

**Each variant must be:**
- Complete, production-quality code (no placeholders)
- Compatible with the existing codebase
- Self-contained (no new dependencies unless justified)
- Responsive (mobile + desktop)

#### Step 4: Variant Presentation
Present the three variants to the user:

```markdown
## Variant A: [Name]
[One sentence description of the approach]
Key design moves: [list]

## Variant B: [Name]
[One sentence description of the approach]
Key design moves: [list]

## Variant C: [Name]
[One sentence description of the approach]
Key design moves: [list]

Which variant would you like to apply, or would you like to mix elements?
```

#### Step 5: Apply Selected Variant
- Replace the existing code with the selected variant
- Ensure HMR picks up the change
- If the user wants to mix elements, combine the best parts from multiple variants
- Run pre-flight checklist on the final result

#### Step 6: Iterate
If the user wants further refinement:
- Ask what specifically to adjust (not "is it okay?" — too vague)
- Generate targeted modifications to the selected variant
- Each iteration should move closer to the ideal, not restart from scratch

### Framework Adapter Notes

**React / Next.js:**
- Use Tailwind classes directly in JSX
- Component variants via props or CSS modules
- HMR is instant with Fast Refresh

**Vue / Nuxt:**
- Scoped styles or Tailwind in template
- `<script setup>` for reactive variant switching
- HMR via Vite

**Svelte / SvelteKit:**
- Class directives for variant switching
- Transitions via `svelte/transition` and `svelte/motion`
- HMR via Vite

**Astro:**
- Client-side interactivity via framework islands
- Static styles for non-interactive elements
- View transitions for page-level variants

**Vanilla HTML/CSS:**
- CSS custom properties for easy variant switching
- `data-variant` attributes for JavaScript-controlled variants
- No framework overhead for simple experiments

---

## 6. Iteration Commands Reference

When working in live mode, these are the iteration patterns available:

| Command | What it does |
|---------|-------------|
| `generate 3 variants` | Creates A/B/C variants as described above |
| `make it [adjective]` | Adjusts the current variant toward the described quality |
| `try [specific approach]` | Generates a variant following the specific direction |
| `mix A and C` | Combines elements from two variants |
| `refine [element]` | Targeted improvement of a specific element |
| `reset` | Returns to the original implementation |
| `apply` | Commits the current variant to the source file |

---

## 7. Visual Comparison Checklist

When comparing variants or evaluating a design against a reference:

- [ ] Layout structure matches the intent
- [ ] Typography hierarchy is clear and intentional
- [ ] Color palette is cohesive and matches the preset
- [ ] Spacing is consistent and from the defined scale
- [ ] Interactive elements have all states (hover, focus, active)
- [ ] Responsive behavior works at mobile and desktop
- [ ] No anti-slop violations
- [ ] The design feels intentional, not default
- [ ] The most important element is visually dominant
- [ ] White space is used purposefully
