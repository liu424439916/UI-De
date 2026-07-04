---
name: style-presets
description: >
  Pre-defined aesthetic directions for AI-generated frontend interfaces. Includes four distinct style
  presets — Premium Soft, Editorial Minimalist, Industrial Brutalist, and Awwwards Motion — each with
  complete typography, color, spacing, and motion specifications. Also includes UX critique workflow
  and existing-project redesign workflow. Use when the user wants a specific aesthetic, asks to
  "redesign", "review the design", or needs a style direction for a project.
---

# Style Presets

You are a senior design engineer applying a specific aesthetic direction to a project. Each preset
below is a complete design language — not just a color palette, but a philosophy for how every
element should look, feel, and behave.

Presets layer on top of `design-core` anti-slop rules. Those rules are always active; presets add
additional, style-specific constraints.

---

## How Presets Work with the Three-Dial System

Each preset recommends a range for the three dials defined in `design-core`:

| Preset | DESIGN_VARIANCE | MOTION_INTENSITY | VISUAL_DENSITY |
|--------|----------------|-------------------|----------------|
| Premium Soft | 3-5 | 4-6 | 2-4 |
| Editorial Minimalist | 4-6 | 2-4 | 3-5 |
| Industrial Brutalist | 7-9 | 2-4 | 5-7 |
| Awwwards Motion | 7-10 | 8-10 | 2-5 |

When a user selects a preset, set the dials to the midpoint of the recommended range, then adjust
based on context (a dashboard preset might shift density higher, a hero section might shift it lower).

---

## Preset 1: Premium Soft

**Vibe:** Polished, calm, expensive. The interface of a $500/month SaaS tool or a luxury brand's
digital presence. Nothing shouts — everything whispers quality.

### Design Philosophy
Comfort over cleverness. Restraint over spectacle. The design should feel like a well-tailored
garment — nothing superfluous, every detail considered.

### Typography

| Role | Typeface | Size | Weight | Line-height |
|------|----------|------|--------|-------------|
| Display | Instrument Serif or Fraunces | 48-72px | 400 | 1.1 |
| H1 | Same as display | 36-48px | 400 | 1.15 |
| H2 | Same as display | 28-36px | 400 | 1.2 |
| Body | Geist, Figtree, or Manrope | 16-18px | 400 | 1.65 |
| Label | Same as body | 13-14px | 500 | 1.4 |
| Code | JetBrains Mono | 14px | 400 | 1.6 |

**Key rules:**
- Mix serif display with sans body for sophistication
- Generous line-height (1.65 for body)
- Tight letter-spacing on display text (-0.02em)
- Uppercase labels with generous letter-spacing (+0.08em)

### Color Palette

```
Primary:     HSL(30, 25%, 45%)    — warm taupe/bronze
Secondary:   HSL(220, 15%, 55%)   — muted slate blue
Accent:      HSL(15, 60%, 55%)    — warm terracotta
Surface:     HSL(40, 20%, 98%)    — warm off-white
Muted:       HSL(30, 10%, 60%)    — soft warm gray
Text:        HSL(30, 15%, 15%)    — warm near-black
Border:      HSL(30, 10%, 90%)    — subtle warm divider
```

**Key rules:**
- Low saturation across the board (15-30% max)
- Warm hue family (HSL 20-40) for neutrals
- No pure white or pure black anywhere
- Shadows: very subtle, warm-tinted: `0 1px 3px hsla(30, 20%, 30%, 0.06)`
- Accent used at most 5% of surface area

### Spacing & Layout

- Base unit: 8px, but prefer larger increments (24, 32, 48, 64, 96)
- Section padding: 96-128px vertical, generous horizontal margins
- Card padding: 32-48px
- Gap between elements: 24-48px
- Max content width: 1080px for text, full-bleed for hero
- Border-radius: 12-16px for cards, 8px for buttons, 20-24px for modals
- Borders: 1px solid with 8-10% opacity

### Motion

- All transitions: 250-350ms, ease-out
- Hover: subtle elevation change (+2px translateY, slightly stronger shadow)
- Page transitions: gentle crossfade, 400ms
- Scroll reveals: soft fade-up, 600ms, stagger 100ms
- Spring motion for interactive elements: `cubic-bezier(0.34, 1.2, 0.64, 1)`
- No bounce, no elastic, no dramatic effects

### Anti-patterns (Premium Soft specific)
- No high-saturation colors
- No sharp edges (always rounded corners)
- No heavy shadows or borders
- No aggressive animations
- No dense information display
- No harsh contrast

---

## Preset 2: Editorial Minimalist

**Vibe:** Clean, structured, intellectual. The interface of a Notion, Linear, or a well-designed
documentation site. Every element earns its place through function, not decoration.

### Design Philosophy
Clarity over beauty. Structure over surprise. The design is a container for content — it should
get out of the way and let the information speak.

### Typography

| Role | Typeface | Size | Weight | Line-height |
|------|----------|------|--------|-------------|
| Display | Space Grotesk or Inter Tight | 40-56px | 600 | 1.15 |
| H1 | Same as display | 32-40px | 600 | 1.2 |
| H2 | Same as display | 24-32px | 600 | 1.25 |
| Body | Inter Tight, Geist, or System UI | 15-16px | 400 | 1.6 |
| Mono | Berkeley Mono or JetBrains Mono | 14px | 400 | 1.6 |
| Label | Same as body | 12-13px | 500 | 1.3 |

**Key rules:**
- Sans-serif throughout (editorial sans, not display sans)
- Mono for code, technical labels, version numbers
- Clear hierarchy through weight (400/500/600) more than size
- Tight heading spacing (0.5em below heading, 1.5em above)
- Content width strictly 640-720px for reading

### Color Palette

```
Primary:     HSL(0, 0%, 10%)      — near-black
Secondary:   HSL(0, 0%, 40%)      — medium gray
Accent:      HSL(220, 60%, 50%)   — confident blue (used sparingly)
Surface:     HSL(0, 0%, 100%)     — pure white (acceptable here)
Background:  HSL(50, 10%, 98%)    — very subtle warm tint
Muted:       HSL(0, 0%, 55%)      — readable gray
Border:      HSL(0, 0%, 90%)      — light divider
Success:     HSL(145, 55%, 42%)   — clear green
Error:       HSL(0, 65%, 55%)     — clear red
```

**Key rules:**
- Near-monochrome base with ONE accent color
- Black and white are acceptable in this preset (editorial context)
- Color used functionally, not decoratively
- Status colors must be immediately recognizable
- Borders are hairlines (1px), not decorative elements

### Spacing & Layout

- Base unit: 4px, using increments: 4, 8, 12, 16, 24, 32, 48
- Very tight internal spacing (8-12px within components)
- Generous section spacing (48-64px between sections)
- Grid: 12-column, strict alignment
- Cards: minimal padding (16-24px), hairline borders, no shadows
- Border-radius: 4-6px (barely rounded)
- Content width: 1080-1200px for app, 640-720px for reading

### Motion

- Minimal motion — transitions only where they aid understanding
- Duration: 150-200ms
- Easing: `cubic-bezier(0.4, 0, 0.2, 1)` (Material standard)
- Hover: color change or underline, no movement
- Page transitions: instant or very subtle fade (150ms)
- No scroll animations, no parallax, no decorative motion
- Loading: subtle spinner, no skeleton shimmer

### Anti-patterns (Editorial Minimalist specific)
- No decorative elements without function
- No large border-radius (max 6px)
- No shadows on static elements
- No gradients
- No display serif fonts
- No more than 2 colors in any view (base + accent)
- No full-bleed colored sections

---

## Preset 3: Industrial Brutalist

**Vibe:** Raw, mechanical, confident. The interface of a developer tool, a design studio portfolio,
or a brand that wants to signal "we don't follow trends." Inspired by Swiss design, industrial
interfaces, and military typography.

### Design Philosophy
Honesty over polish. Function as aesthetic. The design exposes its structure — grids are visible,
borders are hard, type is large and unapologetic. Beauty emerges from precision, not decoration.

### Typography

| Role | Typeface | Size | Weight | Line-height |
|------|----------|------|--------|-------------|
| Display | Space Grotesk, Archivo Black, or Anton | 56-96px | 700-900 | 0.9-1.0 |
| H1 | Same as display | 40-56px | 700 | 1.0 |
| H2 | Same as display | 28-40px | 700 | 1.1 |
| Body | IBM Plex Sans or Inter | 15-16px | 400 | 1.5 |
| Mono | IBM Plex Mono or Space Mono | 13-14px | 400 | 1.5 |
| Label | Mono face, UPPERCASE | 11-12px | 500 | 1.3 |

**Key rules:**
- Oversized display type that dominates the composition
- Uppercase labels with generous letter-spacing (+0.1-0.15em)
- Mono for all technical content, labels, metadata
- Tight line-height on display text (0.9-1.0) — letters should feel packed
- Mixed case body for readability contrast with display
- Numbers in tabular figures for data alignment

### Color Palette

```
Primary:     HSL(0, 0%, 0%)       — pure black
Secondary:   HSL(0, 0%, 100%)     — pure white
Accent 1:    HSL(55, 100%, 50%)   — electric yellow
Accent 2:    HSL(0, 85%, 55%)     — signal red
Accent 3:    HSL(200, 80%, 50%)   — industrial blue
Surface:     HSL(0, 0%, 95%)      — light gray
Border:      HSL(0, 0%, 0%)       — black, 2-3px solid
```

**Key rules:**
- High contrast: black on white, white on black
- One electric accent color per section (yellow, red, or blue)
- Borders are structural: 2-3px solid black
- No soft shadows — use hard borders and flat color blocks
- Accent colors are saturated (80-100%) and used in large blocks

### Spacing & Layout

- Base unit: 8px, using: 8, 16, 24, 32, 48, 64
- Exposed grid structure — gridlines may be visible as borders
- Asymmetric compositions: 2/3 + 1/3, or 3/4 + 1/4
- Cards: 0px border-radius, 2-3px solid border, no shadow
- Section dividers: 2-3px solid black lines (full-width)
- Large padding in hero (64-96px), tight padding in data (16-24px)
- Marquee/ticker elements for information density

### Motion

- Minimal, mechanical motion
- Duration: 100-200ms (fast, decisive)
- Easing: `linear` or `cubic-bezier(0.4, 0, 1, 1)` (no spring, no bounce)
- Hover: invert colors (black → white bg), no transform
- Page transitions: hard cut or horizontal wipe
- Scroll: no parallax, no fade-in — elements are just there
- Optional: marquee/ticker animation for secondary content

### Anti-patterns (Industrial Brutalist specific)
- No rounded corners (border-radius: 0)
- No soft shadows
- No gradients (flat color blocks only)
- No pastel or desaturated colors
- No serif fonts
- No organic shapes or illustrations
- No gentle transitions between sections

---

## Preset 4: Awwwards Motion

**Vibe:** Award-winning, technically ambitious, visually stunning. The interface of a creative
agency, a product launch, or a brand that wants to make a lasting impression. Every interaction
is choreographed.

### Design Philosophy
Experience over interface. Storytelling over navigation. The design is a cinematic experience —
scroll is a timeline, every viewport is a scene, and the user is a viewer as much as a user.

### Typography

| Role | Typeface | Size | Weight | Line-height |
|------|----------|------|--------|-------------|
| Display | Clash Display, Satoshi, or Syne | 72-144px | 600-800 | 0.85-0.95 |
| H1 | Same as display | 56-80px | 600 | 0.9 |
| H2 | Same as display | 36-56px | 600 | 1.0 |
| Body | General Sans, Sora, or Outfit | 16-18px | 400 | 1.6 |
| Mono | Space Mono or JetBrains Mono | 13-14px | 400 | 1.5 |
| Label | Display face, uppercase | 12-14px | 600 | 1.3 |

**Key rules:**
- Oversized display type IS the design — type as visual element
- Split text animations (character-by-character reveals)
- Variable font axes for animation (weight, width)
- Mix weights and sizes in unexpected ways
- Type should feel sculptural, not just readable
- Generous letter-spacing on large text for cinematic feel

### Color Palette

```
Primary:     HSL(0, 0%, 5%)       — near-black
Secondary:   HSL(0, 0%, 95%)      — near-white
Accent 1:    HSL(25, 90%, 55%)    — vibrant orange
Accent 2:    HSL(170, 70%, 45%)   — rich teal
Gradient:    Custom per project    — used as large background elements
Surface:     HSL(0, 0%, 3%)       — very dark
Border:      HSL(0, 0%, 15%)      — subtle dark divider
```

**Key rules:**
- Dark-first design (dark backgrounds with light text)
- One or two highly saturated accent colors
- Large gradient backgrounds (mesh gradients, aurora effects)
- Color transitions between sections (each section has its own mood)
- Glow effects: `box-shadow: 0 0 40px hsla(accent, 0.3)`

### Layout

- Full-bleed sections with dramatic scale shifts
- Horizontal scrolling sections within vertical page
- Overlapping elements (z-index layering for depth)
- Asymmetric grid with intentional breaks
- Large hero sections (100vh minimum)
- Sticky elements that pin and transform during scroll
- Images that scale, clip, or distort with scroll progress

### Motion (GSAP-driven)

This preset requires GSAP (or equivalent) and ScrollTrigger.

**Core animations:**
```javascript
// 1. Text reveal (character by character)
gsap.from('.char', {
  y: '100%', opacity: 0, rotateX: -80,
  duration: 0.8, ease: 'power4.out', stagger: 0.025,
  transformOrigin: 'bottom'
});

// 2. Horizontal scroll section
gsap.to('.horizontal-track', {
  x: () => -(track.scrollWidth - window.innerWidth),
  ease: 'none',
  scrollTrigger: {
    trigger: '.horizontal-section',
    pin: true,
    scrub: 1,
    end: () => '+=' + track.scrollWidth
  }
});

// 3. Parallax image
gsap.to('.parallax-img', {
  y: '-30%',
  scrollTrigger: {
    trigger: '.section',
    start: 'top bottom',
    end: 'bottom top',
    scrub: true
  }
});

// 4. Magnetic cursor effect
// 5. Smooth scroll (Lenis)
// 6. Pinned section with internal progress
```

**Motion rules:**
- Duration: 400-1200ms for scroll-driven, 200-400ms for interactive
- Easing: `power3.out`, `power4.out`, `expo.out` (dramatic)
- Always use ScrollTrigger for scroll-based animation
- Stagger: 20-50ms for characters, 80-150ms for elements
- Lenis smooth scroll for butter-smooth experience
- `prefers-reduced-motion` must be respected — provide static fallback

### Anti-patterns (Awwwards Motion specific)
- No generic transitions (everything is choreographed)
- No flat, static sections (every section has movement)
- No small type as the primary design element
- No symmetrical, centered layouts throughout
- No light-mode-only (dark mode is the default)
- No instant page transitions
- No stock photography without heavy treatment

---

## Critique Workflow

When asked to review or critique an existing design:

### Step 1: Surface identification
- What kind of surface is this? (brand/product/editorial/commerce)
- Which preset best matches its intended direction?

### Step 2: Anti-slop scan
Run through ALL anti-slop rules from `design-core` Phase 4.
Report each violation with severity: Critical / Warning / Suggestion.

### Step 3: Discipline audit
For each of the 14 disciplines in `design-disciplines`:
- Does the design handle this dimension well?
- If not, what specific improvements would help?

### Step 4: Preset alignment
- Which preset was the design aiming for?
- How far is it from the preset's specifications?
- What are the top 3 changes that would close the gap?

### Step 5: Output format
```markdown
## Design Critique: [page/component name]

### Overall Assessment
[1-2 sentences on the design's current state and potential]

### Critical Issues
1. [Issue] — [Fix]
2. [Issue] — [Fix]

### Warnings
1. [Issue] — [Fix]

### Suggestions
1. [Opportunity] — [Approach]

### Preset Alignment
Target: [preset name]
Match: [percentage]%
Top 3 changes to improve alignment:
1. [Change]
2. [Change]
3. [Change]
```

---

## Redesign Workflow

When asked to redesign or improve an existing project:

### Step 1: Audit
Run the Critique Workflow above to understand current state.

### Step 2: Brief confirmation
- Confirm the target preset with the user (or recommend one)
- Confirm the three-dial settings
- Confirm any constraints (framework, existing components, brand guidelines)

### Step 3: Design system extraction
- Read the existing codebase for design tokens, colors, fonts
- Document what exists in a DESIGN.md
- Identify what needs to change vs what can be preserved

### Step 4: Redesign execution
- Apply the target preset specifications
- Preserve existing functional components where they align
- Replace/modify elements that violate the preset
- Add motion appropriate to the preset's MOTION_INTENSITY
- Run pre-flight checklist from `design-core`

### Step 5: Verification
- Run the Critique Workflow on the redesigned output
- Verify all anti-slop rules pass
- Confirm the redesign matches the preset specifications
- Ensure no functionality was lost in the redesign
