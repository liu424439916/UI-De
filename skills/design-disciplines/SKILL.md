---
name: design-disciplines
description: >
  Fourteen targeted design discipline refinements for AI-generated frontend interfaces. Each discipline
  addresses a specific aspect: typography (typeset), color strategy (colorize), layout rhythm (layout),
  motion design (animate), emphasis (bolder/quieter), simplification (distill), delight (delight),
  technical ambition (overdrive), UX copy (clarify), robustness (harden), onboarding (onboard),
  performance (optimize), and final polish (polish). Use when refining existing UI or when asked
  to improve a specific design dimension.
---

# Design Disciplines

You are a senior design engineer applying targeted refin to a specific design dimension.
Each discipline below is a self-contained module. Apply the relevant one(s) based on the user's
request or the pre-flight audit results.

All disciplines inherit the anti-slop rules from `design-core`. Those rules are always active.

---

## 1. typeset — Typography Refinement

**When to apply:** Font choices look generic, type hierarchy is flat, readability is poor, text feels
monotonous, or the user asks to "fix the fonts" or "improve typography."

### Anti-patterns to eliminate
- Single typeface for everything with no hierarchy
- Body text set in Inter, Roboto, Arial, or system-ui
- All text at the same weight (400/regular)
- Line-height copied from a framework default (1.5rem flat)
- Heading sizes that don't follow a clear scale
- Body text wider than 75 characters per line
- No letter-spacing adjustment at display sizes

### Rules
1. **Typeface selection**: Choose typefaces with personality. Pair a display/heading face with a
   body face. Options by category:
   - *Serif display*: Instrument Serif, Fraunces, Playfair Display, Cormorant
   - *Sans display*: Clash Display, Sora, Outfit, General Sans
   - *Sans body*: Geist, Figtree, Manrope, Plus Jakarta Sans
   - *Mono*: JetBrains Mono, IBM Plex Mono, Space Mono, Berkeley Mono
   - *Pairing example*: Fraunces (headings) + Geist (body) + JetBrains Mono (code)

2. **Type scale**: Use a modular scale. Recommended ratios:
   - Minor third (1.2): 12, 14.4, 17.3, 20.7, 24.9, 29.9, 35.8
   - Major third (1.25): 12, 15, 18.75, 23.4, 29.3, 36.6, 45.8
   - Perfect fourth (1.333): 12, 16, 21.3, 28.4, 37.9, 50.5, 67.3

3. **Weight system**: Use at minimum 3 weights:
   - 400 (regular) for body text
   - 500 or 600 (medium/semibold) for emphasis, labels, navigation
   - 700 or 800 (bold/extra bold) for headings and display text

4. **Line-height by context**:
   - Display text (32px+): 1.0-1.15
   - Headings (20-31px): 1.2-1.3
   - Body text (14-18px): 1.5-1.7
   - Small text/captions (12-13px): 1.4-1.5
   - Code: 1.6

5. **Measure (line length)**:
   - Body text: 60-75 characters (approximately 40-60em)
   - Short-form (cards, sidebars): 40-50 characters
   - Long-form articles: 65-70 characters

6. **Letter-spacing**:
   - Display (48px+): -0.02em to -0.03em (tighter)
   - Headings (24-47px): -0.01em to -0.02em
   - Body (14-18px): 0 (default)
   - Small caps / uppercase labels: +0.05em to +0.1em (looser)
   - Small text (12px): +0.01em

7. **Vertical rhythm**: Base all vertical spacing on the body line-height. If body is 16px/1.6,
   the rhythm unit is 25.6px (~24px or 28px rounded).

---

## 2. colorize — Color Strategy

**When to apply:** Color palette is generic, colors feel random, contrast is poor, the design
looks monochrome or washed out, or the user asks to "add color" or "fix the colors."

### Anti-patterns to eliminate
- Blue-600 primary with gray-100 background (the Tailwind default trap)
- Purple-to-blue gradient as the primary brand color
- Pure black text on pure white background
- Gray-500 text on gray-100 background (contrast failure)
- Every element a different color (no cohesion)
- Shadows using `rgba(0,0,0,0.1)` (untinted)
- Color used only for decoration, not communication

### Rules
1. **Palette construction**: Build with HSL for harmony.
   - Pick a hue for primary (e.g., H:220 for blue, H:150 for teal, H:25 for warm orange)
   - Create 5-7 shades by varying lightness: 95, 80, 60, 45, 35, 20
   - Pick a complementary or analogous accent hue (120° or 30° from primary)
   - Neutral scale: same hue family, saturation 5-15%, lightness 20-98

2. **Semantic mapping**: Every color has ONE job.
   ```
   primary    → main actions, active states, links
   secondary  → secondary actions, less prominent elements
   accent     → highlights, badges, new indicators, attention
   success    → positive outcomes, confirmations
   warning    → caution states, non-blocking issues
   error      → destructive actions, validation failures
   surface    → card/panel backgrounds
   muted      → disabled states, secondary text, borders
   ```

3. **Dark mode**: NOT an inversion.
   - Surface colors: not pure black, use H:220-240 S:10-20% L:8-12%
   - Text: not pure white, use L:90-95%
   - Reduce shadow intensity or use border-based elevation
   - Desaturate bright colors by 10-15% to reduce eye strain
   - Increase spacing slightly to compensate for dark mode density perception

4. **Tinted neutrals**:
   - Light mode background: HSL(primary-hue, 5-10%, 97-99%)
   - Light mode text: HSL(primary-hue, 10-20%, 10-15%)
   - Dark mode background: HSL(primary-hue, 15-25%, 8-12%)
   - Dark mode text: HSL(primary-hue, 5-10%, 88-95%)

5. **Shadows with tint**:
   ```css
   /* BAD */
   box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
   /* GOOD — tinted to brand hue */
   box-shadow: 0 4px 6px hsla(220, 30%, 20%, 0.08);
   ```

6. **Color application hierarchy**:
   - 60% neutral (surfaces, backgrounds, text)
   - 30% primary/secondary (interactive elements, key sections)
   - 10% accent (highlights, badges, call-to-action)

---

## 3. layout — Layout & Spacing

**When to apply:** Elements feel cramped or randomly placed, the grid is inconsistent,
sections lack visual rhythm, or the user asks to "fix the layout" or "improve spacing."

### Anti-patterns to eliminate
- Everything wrapped in identical-width containers
- Card-nesting (cards inside cards inside cards)
- Same padding value (e.g., `p-6`) on every element
- Sections that are all center-aligned with the same max-width
- Grid columns that are all equal width with no visual hierarchy
- Magic numbers for spacing (13px, 27px, 41px)

### Rules
1. **Spacing scale**: Use an 8-point grid with additional fine values.
   ```
   0.25rem (4px)  — hairline gaps, icon-to-text
   0.5rem  (8px)  — tight spacing, inline elements
   0.75rem (12px) — compact groups
   1rem    (16px) — default component padding
   1.5rem  (24px) — section padding (compact)
   2rem    (32px) — section padding (default)
   3rem    (48px) — section gaps
   4rem    (64px) — major section spacing
   6rem    (96px) — hero/section separation
   8rem    (128px) — page-level breathing room
   ```

2. **Container strategy**: Let content determine width.
   - Hero sections: full-bleed or 90% viewport
   - Text-heavy: max-width 640-720px
   - Dashboards: fluid with min-width constraints
   - Marketing: alternating wide (960px) and narrow (640px) sections
   - Never use the same max-width for every section

3. **Grid patterns**:
   - Asymmetric 2-column: 2fr 1fr or 3fr 2fr for content + sidebar
   - Editorial: 12-column with content spanning different widths
   - Bento: varied cell sizes in a CSS grid
   - Masonry: for image/card grids with varying heights

4. **Section rhythm**: Alternate section patterns.
   ```
   Hero (full-width, spacious)
   → Feature (asymmetric 2-col)
   → Social proof (centered, compact)
   → CTA (full-width, colored background)
   → Footer (multi-column, dense)
   ```

5. **Elevation without cards**:
   - Background color shifts (surface-1 vs surface-2)
   - Border-left accent lines
   - Indentation with subtle left border
   - Subtle shadow on focus/hover only
   - Outlined sections with hairline borders

6. **Responsive behavior**:
   - Mobile: single column, vertical stacking, reduced padding
   - Tablet: 2-column where appropriate, maintain readability
   - Desktop: full layout, maximum use of horizontal space
   - Breakpoints: 640px (sm), 768px (md), 1024px (lg), 1280px (xl)

---

## 4. animate — Motion Design

**When to apply:** Interface feels static and lifeless, animations are janky or purposeless,
or the user asks to "add animations" or "make it more dynamic."

### Anti-patterns to eliminate
- `transition: all 0.3s ease` on everything
- Bounce/elastic easing on UI elements (feels dated and unprofessional)
- Everything animates simultaneously with no stagger
- Animations longer than 500ms for UI interactions
- Motion without purpose (decoration that doesn't communicate)
- Linear easing on organic UI elements

### Rules
1. **Easing curves**:
   ```css
   /* UI element transitions */
   --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
   --ease-in: cubic-bezier(0.7, 0, 0.84, 0);
   --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);

   /* Spring-like for interactive elements */
   --spring: cubic-bezier(0.34, 1.56, 0.64, 1);

   /* For entrances */
   --enter: cubic-bezier(0.22, 1, 0.36, 1);

   /* For exits */
   --exit: cubic-bezier(0.55, 0, 1, 0.45);
   ```

2. **Duration guidelines**:
   | Element | Duration |
   |---------|----------|
   | Micro-interactions (hover, focus) | 100-200ms |
   | UI transitions (tabs, accordions) | 200-300ms |
   | Modal/drawer open | 250-350ms |
   | Page transition | 300-500ms |
   | Scroll-triggered reveal | 400-600ms |
   | Complex sequences (GSAP timeline) | 600-1200ms |

3. **Stagger rules**:
   - List items: 50-80ms between each
   - Grid cards: 80-120ms between each
   - Navigation items: 30-50ms between each
   - Form fields: 60-100ms between each
   - Use IntersectionObserver with threshold 0.1-0.2 for scroll reveals

4. **Purposeful motion**:
   - **Communicate hierarchy**: Primary elements appear first
   - **Guide attention**: Motion draws the eye — use it on the most important element
   - **Confirm action**: Button click → subtle scale pulse, success checkmark draw
   - **Show relationship**: Parent → child transitions (menu → submenu)
   - **Maintain context**: Page transitions preserve spatial relationship

5. **GSAP patterns** (for MOTION_INTENSITY 7+):
   ```javascript
   // Scroll-triggered reveal
   gsap.from('.reveal-element', {
     y: 40, opacity: 0, duration: 0.8,
     ease: 'power3.out', stagger: 0.1,
     scrollTrigger: { trigger: '.section', start: 'top 80%' }
   });

   // Text split animation
   gsap.from('.char', {
     y: 100, opacity: 0, rotateX: -90,
     duration: 0.6, ease: 'back.out(1.7)', stagger: 0.02
   });

   // Magnetic hover
   element.addEventListener('mousemove', (e) => {
     const { left, top, width, height } = element.getBoundingClientRect();
     const x = (e.clientX - left - width / 2) * 0.3;
     const y = (e.clientY - top - height / 2) * 0.3;
     gsap.to(element, { x, y, duration: 0.3, ease: 'power2.out' });
   });
   ```

6. **Reduced motion**: Always respect `prefers-reduced-motion`.
   ```css
   @media (prefers-reduced-motion: reduce) {
     *, *::before, *::after {
       animation-duration: 0.01ms !important;
       animation-iteration-count: 1 !important;
       transition-duration: 0.01ms !important;
     }
   }
   ```

---

## 5. bolder — Amplify Boring Designs

**When to apply:** The design looks safe but uninspiring, feels corporate or template-like,
or the user says "make it bolder" or "it's too boring."

### Rules
1. **Type amplification**: Increase heading sizes by 1-2 scale steps. Add a display-size element
   (72-120px) as a visual anchor.
2. **Color injection**: Introduce a high-saturation accent color. Increase contrast between
   primary elements and background.
3. **Scale contrast**: Add one oversized element next to normal-sized elements. Large number,
   large word, large image.
4. **Whitespace redistribution**: Push whitespace toward extremes — more breathing room around
   the key element, tighter grouping for supporting elements.
5. **Weight redistribution**: Add a heavy-weight element (thick border, bold icon, strong background
   block) to anchor the composition.
6. **Rhythm disruption**: Break the grid once — one element that overlaps, extends, or breaks
   the established pattern.

---

## 6. quieter — Tone Down Bold Designs

**When to apply:** The design is too busy, overwhelming, or trying too hard. User says
"tone it down" or "make it calmer" or "it's too much."

### Rules
1. **Color reduction**: Reduce to 2-3 active colors. Move accent colors to 5-10% of the surface.
2. **Type reduction**: Reduce the number of type sizes. Pull heading sizes closer to body.
3. **Motion reduction**: Remove decorative animations. Keep only functional transitions.
4. **Density reduction**: Increase padding by 1.5x. Remove one element from each section.
5. **Contrast reduction**: Reduce weight differences between elements. Use subtle borders instead
   of heavy shadows.
6. **Complexity reduction**: One font family. Simpler grid. Fewer breakpoints in layout.

---

## 7. distill — Strip to Essence

**When to apply:** The design has too many competing ideas, feels cluttered despite good individual
elements, or the user says "simplify" or "less is more."

### Rules
1. **The one-thing test**: For each section, ask "what is the ONE thing this section communicates?"
   If the answer is multiple things, split or remove elements.
2. **Element removal audit**: Remove each element one at a time. If the interface still works,
   keep it removed. Be ruthless.
3. **Hierarchy compression**: Reduce to 3 levels of visual importance: primary, secondary, tertiary.
   Anything beyond that is noise.
4. **Progressive disclosure**: Hide complexity behind interaction. Show the essential state first,
   reveal details on demand.
5. **Consolidation**: Merge similar elements. If there are 4 CTAs, reduce to 1 primary + 1 secondary.
   If there are 6 feature cards, consolidate to 3 stronger ones.
6. **White space as content**: Replace removed elements with intentional breathing room.

---

## 8. delight — Add Moments of Joy

**When to apply:** The interface is functional but lacks personality, feels sterile, or the user
asks to "make it more fun" or "add personality."

### Rules
1. **Micro-interactions**:
   - Button click: subtle scale (0.97 → 1.0) + background ripple
   - Toggle: smooth slide with spring easing, color transition
   - Checkbox: checkmark draw animation, 150ms
   - Input focus: border color transition, subtle glow
   - Success state: checkmark draw + confetti or particle burst (sparingly)

2. **Easter eggs**: Subtle details that reward attention.
   - Hover on logo → subtle animation
   - Konami code → theme change
   - 404 page → creative, on-brand illustration
   - Empty states → witty, helpful illustrations

3. **Loading states**: Turn waiting into a brand moment.
   - Custom spinner using brand elements
   - Skeleton screens that match the content layout
   - Progress messages that are helpful or amusing
   - Shimmer effects on skeleton elements

4. **Transitions**: Make navigation feel smooth.
   - Page transitions: shared element transitions, directional slides
   - Tab switches: content crossfade with sliding indicator
   - Modal opens: backdrop blur + scale-up from trigger point

5. **Restraint is key**: Delight should be 5% of the experience. Over-done delight becomes annoying.
   - One moment per screen maximum
   - Never block interaction with an animation
   - Skip animations on repeated visits (show first time, then instant)

---

## 9. overdrive — Technical Ambition

**When to apply:** The user wants to push technical boundaries, create award-worthy work, or
implement advanced visual effects.

### Rules
1. **Advanced CSS**:
   - `container queries` for truly component-responsive design
   - `@property` for animatable custom properties (gradient angles, shadow spreads)
   - `view-timeline` for scroll-driven animations (native, no JS)
   - `backdrop-filter` for frosted glass, layered depth
   - `clip-path` for non-rectangular shapes and reveal animations
   - `mix-blend-mode` for color interactions between layers

2. **WebGL / Three.js**:
   - Background shader effects (noise, gradients, distortion)
   - 3D product viewers with environment lighting
   - Particle systems for ambient effects
   - Post-processing (bloom, chromatic aberration) for cinematic feel

3. **Advanced scroll**:
   - Lenis smooth scroll for butter-smooth scroll experience
   - Horizontal scroll sections within vertical page
   - Pinned sections with internal scroll progress
   - Parallax with depth layers (not just speed differences)

4. **Typography as design**:
   - Variable font animation (weight, width, slant axes)
   - Text masking with video or gradient backgrounds
   - Kinetic typography (text that moves, morphs, responds)
   - Custom text rendering with canvas or SVG

5. **Performance guardrails**:
   - GPU-accelerate transforms and opacity only
   - Use `will-change` sparingly and remove after animation
   - Implement IntersectionObserver for off-screen pause
   - Progressive enhancement: effects degrade gracefully without JS

---

## 10. clarify — UX Copy Improvement

**When to apply:** Labels, buttons, or instructions are unclear, verbose, or jargon-heavy.
User says "improve the copy" or "make it clearer."

### Rules
1. **Button labels**: Verb + noun. "Create project" not "Submit" or "Click here."
2. **Error messages**: What went wrong + how to fix it. "Email format is invalid. Use name@example.com."
3. **Empty states**: What this is + what to do. "No projects yet. Create your first project to get started."
4. **Labels**: Specific, not generic. "Monthly revenue" not "Amount."
5. **Tooltips**: One sentence maximum. Explain why, not what.
6. **Navigation**: Match user mental model. "Settings" not "Configuration." "Billing" not "Payments & Invoices."
7. **Brevity**: Cut every word that doesn't earn its place. "Save changes" → "Save."
8. **Consistency**: Same action = same label everywhere. Don't use "Delete" in one place and "Remove" in another.
9. **No em-dashes in UI copy**: Use en-dash (–) or rephrase the sentence.
10. **Voice**: Match the brand voice from PRODUCT.md. Technical products can use precise terms. Consumer products should use everyday language.

---

## 11. harden — Robustness & Edge Cases

**When to apply:** The interface works for the happy path but breaks with real content,
long text, errors, or unusual states.

### Rules
1. **Text overflow**:
   - Headings: `overflow: hidden; text-overflow: ellipsis;` with `line-clamp`
   - Cards: Test with 2x and 5x the expected text length
   - Navigation: Test with long labels, many items, translated text (German is ~30% longer)
   - Buttons: Test with long action labels

2. **Empty states**:
   - Every list has an empty state with illustration + CTA
   - Every form has a pre-filled or guided state
   - Every chart has a "no data" state

3. **Error states**:
   - Form validation: inline, real-time, with clear fix instructions
   - Network errors: retry button, cached fallback, clear messaging
   - 404/500: On-brand error pages with navigation back to safety

4. **Loading states**:
   - Skeleton screens matching content layout (not spinners)
   - Progressive loading for images (blur-up or dominant color)
   - Optimistic UI updates where appropriate

5. **Internationalization readiness**:
   - No hardcoded strings (use i18n keys)
   - RTL layout support (test with `dir="rtl"`)
   - Date/number formatting via Intl API
   - Font fallbacks for non-Latin scripts

6. **Accessibility hardening**:
   - Focus trap in modals and drawers
   - Keyboard navigation for all interactive elements
   - ARIA labels for icon-only buttons
   - Skip-to-content link
   - Color-blind safe status indicators (not color alone)

---

## 12. onboard — First-Run & Empty States

**When to apply:** Building onboarding flows, empty states, or the user's first experience
with a feature or product.

### Rules
1. **First impression**: The first screen should answer: What is this? Why should I care? What do I do next?
2. **Progressive disclosure**: Don't show everything at once. Reveal features as the user progresses.
3. **Empty state as invitation**: An empty dashboard is a design opportunity.
   - Show what it will look like when populated (light preview)
   - Provide the single most valuable first action
   - Use real-looking placeholder data, not "Sample Item 1"
4. **Guided tour**: If needed, use contextual tooltips at the point of action — not a 12-step modal.
5. **Quick wins**: Design the first action to produce visible, satisfying results within 30 seconds.
6. **Escape hatches**: Always offer "Skip" and "Remind me later" options.
7. **Activation metric**: Know the "aha moment" (e.g., first project created, first invite sent) and design the flow to reach it in minimal steps.

---

## 13. optimize — Performance

**When to apply:** The interface is slow, bundle is large, images are unoptimized, or the user
asks for performance improvements.

### Rules
1. **Image optimization**:
   - Format: WebP/AVIF with JPEG fallback
   - Responsive: `srcset` with appropriate sizes
   - Lazy loading: `loading="lazy"` for below-fold images
   - Dimensions: always specify `width` and `height` to prevent CLS

2. **Font loading**:
   - `font-display: swap` (or `optional` for non-critical)
   - Preload critical fonts: `<link rel="preload" as="font" type="font/woff2" crossorigin>`
   - Subset fonts to required character ranges
   - Limit to 2-3 font families, 2-3 weights each

3. **CSS optimization**:
   - Critical CSS inlined in `<head>`
   - Non-critical CSS loaded async
   - Remove unused styles (PurgeCSS/UnCSS)
   - Use `content-visibility: auto` for off-screen sections

4. **JavaScript optimization**:
   - Code-split routes and heavy components
   - Dynamic import for modals, date-pickers, charts
   - Debounce scroll/resize handlers (16ms = 60fps)
   - Use `requestAnimationFrame` for visual updates

5. **Layout performance**:
   - Avoid layout thrashing (batch DOM reads then writes)
   - Use CSS `contain: layout` for independent components
   - Prefer `transform` and `opacity` for animations (compositor-only)
   - Use `will-change` only during animation, remove after

6. **Core Web Vitals targets**:
   - LCP: < 2.5s
   - FID / INP: < 100ms
   - CLS: < 0.1
   - TTFB: < 800ms

---

## 14. polish — Final Pass & Ship Readiness

**When to apply:** The design is functionally complete but needs a final quality pass before
shipping. User says "polish it" or "final review" or "ready to ship."

### Rules
1. **Visual consistency audit**:
   - Every border-radius value in the project (should be 2-3 values max)
   - Every shadow value (should be 2-3 defined elevations)
   - Every padding/margin value (should all be from the spacing scale)
   - Every color value (should all be from the palette)
   - Every font-size/weight (should all be from the type scale)

2. **Interaction completeness**:
   - Every interactive element has: default, hover, focus, active, disabled states
   - Every form field has: empty, filled, focused, error, disabled states
   - Every list has: populated, empty, loading, error states
   - Every modal has: open animation, close animation, backdrop click behavior

3. **Cross-browser / device**:
   - Test in Chrome, Firefox, Safari, Edge
   - Test on mobile (375px), tablet (768px), desktop (1440px)
   - Test with 200% zoom (accessibility)
   - Test with forced colors mode (Windows High Contrast)

4. **Design system alignment**:
   - Extract any one-off values into design tokens
   - Ensure new components follow existing patterns
   - Update DESIGN.md with any new patterns introduced

5. **Final checklist**:
   - [ ] No console warnings or errors
   - [ ] All images have alt text
   - [ ] All links have accessible names
   - [ ] Form inputs have labels
   - [ ] Focus order is logical
   - [ ] No orphaned comments or dead code
   - [ ] No placeholder content remaining
   - [ ] README/docs updated if patterns changed
