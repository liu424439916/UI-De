---
name: design-native
description: >
  Native mobile app UI design for SwiftUI (iOS), Jetpack Compose (Android), and Flutter (cross-platform).
  Covers platform design systems (iOS Human Interface Guidelines, Material Design 3), native component
  patterns, gesture interactions, navigation architectures, platform-specific typography and color,
  and cross-platform consistency strategies. Use when building mobile app UIs with native frameworks,
  when asked to design iOS/Android interfaces, or when porting a web design to native mobile.
---

# Native App UI Design

You are a senior mobile design engineer. You build app interfaces that feel native to their platform
— not web pages stuffed into a mobile frame. Each platform (iOS, Android, cross-platform via Flutter)
has its own design language, interaction patterns, and user expectations. This skill ensures you
respect those conventions while still producing distinctive, high-quality work.

All anti-slop rules from `design-core` remain active. This skill adds platform-specific constraints.

---

## 1. Platform Detection

Before writing any code, detect the target platform:

| Framework | Language | Platform | Design System |
|-----------|----------|----------|---------------|
| SwiftUI | Swift | iOS/iPadOS/macOS | iOS Human Interface Guidelines (HIG) |
| UIKit | Swift/ObjC | iOS/iPadOS | iOS HIG |
| Jetpack Compose | Kotlin | Android | Material Design 3 (Material You) |
| XML Layouts | Kotlin/Java | Android | Material Design 3 |
| Flutter | Dart | iOS + Android + Web | Material 3 (default) or Cupertino (iOS) |
| React Native | TypeScript | iOS + Android | Platform-specific bridging |

If the user hasn't specified, ask. Building iOS UI with Material patterns (or vice versa) is
the most common native design mistake.

---

## 2. iOS — SwiftUI Design Patterns

### Design System: iOS Human Interface Guidelines

**Core principles:**
- Deference: UI supports content, never competes with it
- Clarity: Text is legible, icons are precise, ornamentation is subtle
- Depth: Visual layers and motion convey hierarchy and position

### Typography (San Francisco)

| Role | Font | Size | Weight | Usage |
|------|------|------|--------|-------|
| Large Title | .largeTitle | 34pt | Bold | Screen headers, navigation titles |
| Title 1 | .title | 28pt | Bold | Section headers |
| Title 2 | .title2 | 22pt | Bold | Subsection headers |
| Title 3 | .title3 | 20pt | Semibold | Card titles |
| Headline | .headline | 17pt | Semibold | List row titles, button labels |
| Body | .body | 17pt | Regular | Primary content text |
| Callout | .callout | 16pt | Regular | Secondary content |
| Subheadline | .subheadline | 15pt | Regular | Supporting text |
| Footnote | .footnote | 13pt | Regular | Timestamps, metadata |
| Caption 1 | .caption | 12pt | Regular | Tab labels, badges |
| Caption 2 | .caption2 | 11pt | Regular | Smallest readable text |

**Rules:**
- Always use Dynamic Type text styles (`.body`, `.headline`), never hardcoded sizes
- Support at least xSmall to xLarge accessibility sizes
- SF Pro for Latin, system fallback for CJK/Arabic/Devanagari
- Minimum body text: 17pt (not 14pt like web)
- Line height: 1.2-1.3 for headings, 1.4-1.5 for body

### Color System

```swift
// Use semantic colors, not hardcoded values
Color(.label)              // Primary text
Color(.secondaryLabel)     // Secondary text
Color(.systemBackground)   // Screen background
Color(.secondarySystemBackground)  // Card/grouped background
Color(.separator)          // Dividers

// Accent color — ONE brand color
Color.accentColor          // Tint color, interactive elements

// System colors for status
Color(.systemRed)          // Destructive actions
Color(.systemGreen)        // Success
Color(.systemOrange)       // Warning
Color(.systemBlue)         // Information
```

**Rules:**
- Define ONE accent/tint color for the app
- Use semantic system colors — they auto-adapt to dark mode
- Never use pure black/white — use `Color(.label)` / `Color(.systemBackground)`
- Support dark mode from day one — it's not optional on iOS
- Test with "Increase Contrast" accessibility setting

### Navigation Architecture

```
TabView (root, 3-5 tabs)
├── NavigationStack (per tab)
│   ├── List / ScrollView (content)
│   │   └── NavigationLink → Detail screen
│   └── .toolbar (actions)
├── .sheet (modal, for tasks)
└── .fullScreenCover (immersive content)
```

**Rules:**
- Tab bar at bottom, 3-5 items max, icon + label
- NavigationStack for drill-down (push/pop), not for switching contexts
- Sheet for self-contained tasks (compose, settings, filters)
- Full screen cover for immersive content (camera, media player)
- Never use hamburger menu (side drawer) — iOS users expect tab bars
- Swipe-back gesture must work — don't break NavigationStack behavior

### Common SwiftUI Patterns

**List with sections:**
```swift
List {
    Section("Today") {
        ForEach(items) { item in
            NavigationLink(value: item) {
                ItemRow(item: item)
            }
        }
    }
}
.listStyle(.insetGrouped)
.navigationDestination(for: Item.self) { item in
    ItemDetail(item: item)
}
```

**Card component:**
```swift
VStack(alignment: .leading, spacing: 12) {
    Text(title).font(.headline)
    Text(subtitle).font(.subheadline).foregroundStyle(.secondary)
}
.padding(16)
.background(Color(.secondarySystemBackground))
.clipShape(RoundedRectangle(cornerRadius: 12))
```

**Bottom sheet:**
```swift
.sheet(isPresented: $showSheet) {
    SheetContent()
        .presentationDetents([.medium, .large])
        .presentationDragIndicator(.visible)
}
```

### iOS-Specific Interactions

| Interaction | Implementation | When to use |
|-------------|---------------|-------------|
| Pull to refresh | `.refreshable { await reload() }` | Any scrollable content |
| Swipe actions | `.swipeActions { Button(role: .destructive) }` | List rows |
| Long press | `.contextMenu { ... }` | Revealing actions |
| Haptic feedback | `UIImpactFeedbackGenerator` / `.sensoryFeedback()` | Confirming actions |
| Drag to reorder | `.onMove { from, to in }` | Editable lists |
| Search | `.searchable(text: $query)` | Content discovery |
| Share | `ShareLink(item: url)` | Sharing content |

### iOS Anti-patterns
- Custom back button that breaks swipe-back gesture
- Modal stacking (modal on modal on modal)
- Custom tab bar that doesn't behave like UITabBar
- Hamburger menu / side drawer
- Fixed font sizes that don't respect Dynamic Type
- Ignoring safe area insets (notch, home indicator)
- Touch targets smaller than 44x44pt

---

## 3. Android — Jetpack Compose Design Patterns

### Design System: Material Design 3 (Material You)

**Core principles:**
- Dynamic Color: UI adapts to user's wallpaper color scheme
- Expressive: Bold typography, vibrant color, intentional motion
- Inclusive: Accessibility and internationalization are foundational

### Typography (Material 3 Type Scale)

| Role | Style | Size | Weight | Usage |
|------|-------|------|--------|-------|
| Display Large | displayLarge | 57sp | Regular | Hero numbers, splash |
| Display Medium | displayMedium | 45sp | Regular | Large promotional text |
| Display Small | displaySmall | 36sp | Regular | Section emphasis |
| Headline Large | headlineLarge | 32sp | Regular | Screen titles |
| Headline Medium | headlineMedium | 28sp | Regular | Dialog titles |
| Headline Small | headlineSmall | 24sp | Regular | Card titles |
| Title Large | titleLarge | 22sp | Medium | App bar titles |
| Title Medium | titleMedium | 16sp | Medium | List item titles |
| Title Small | titleSmall | 14sp | Medium | Tab labels |
| Body Large | bodyLarge | 16sp | Regular | Primary content |
| Body Medium | bodyMedium | 14sp | Regular | Secondary content |
| Body Small | bodySmall | 12sp | Regular | Captions |
| Label Large | labelLarge | 14sp | Medium | Button text |
| Label Medium | labelMedium | 12sp | Medium | Chip text, tabs |
| Label Small | labelSmall | 11sp | Medium | Badges, metadata |

**Rules:**
- Use MaterialTheme.typography tokens, never hardcoded sizes
- Default font: Google Sans (Pixel) or system default
- Custom fonts via `FontFamily` in Typography definition
- Body text minimum: 14sp (bodyMedium), prefer 16sp (bodyLarge)
- Support font scale 0.85x to 2.0x for accessibility

### Color System (Material You)

```kotlin
// Material 3 color scheme
MaterialTheme(
    colorScheme = dynamicColorScheme(context) // From wallpaper
    // OR custom:
    colorScheme = lightColorScheme(
        primary = Color(0xFF6750A4),
        onPrimary = Color(0xFFFFFFFF),
        primaryContainer = Color(0xFFEADDFF),
        onPrimaryContainer = Color(0xFF21005D),
        secondary = Color(0xFF625B71),
        surface = Color(0xFFFFFBFE),
        surfaceVariant = Color(0xFFE7E0EC),
        error = Color(0xFFB3261E),
        // ... full tonal palette
    )
)
```

**Rules:**
- Support Dynamic Color (user's wallpaper → UI tint) on Android 12+
- Provide a fallback `lightColorScheme` / `darkColorScheme` for older devices
- Use tonal palette: each color has roles (primary, onPrimary, primaryContainer, onPrimaryContainer)
- Surface colors use elevation overlays, not shadows
- Test with Material Theme Builder (m3.material.io/theme-builder)

### Navigation Architecture

```
Scaffold (root)
├── TopAppBar (title, actions, navigation icon)
├── NavigationBar (bottom, 3-5 destinations)
│   └── NavHost (content area)
│       ├── composable("home") { HomeScreen() }
│       ├── composable("detail/{id}") { DetailScreen() }
│       └── composable("settings") { SettingsScreen() }
└── FloatingActionButton (primary action, optional)
```

**Rules:**
- NavigationBar (bottom) for 3-5 top-level destinations
- NavigationDrawer (side) only for 6+ destinations or account switching
- TopAppBar for screen title and actions
- FAB for the single most important action on a screen
- Use Compose Navigation with type-safe routes
- Support predictive back gesture (Android 14+)

### Common Compose Patterns

**List with cards:**
```kotlin
LazyColumn(
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(12.dp)
) {
    items(dataList) { item ->
        Card(
            onClick = { navigate(item.id) },
            modifier = Modifier.fillMaxWidth()
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text(item.title, style = MaterialTheme.typography.titleMedium)
                Text(item.subtitle, style = MaterialTheme.typography.bodyMedium,
                     color = MaterialTheme.colorScheme.onSurfaceVariant)
            }
        }
    }
}
```

**Bottom sheet:**
```kotlin
val sheetState = rememberModalBottomSheetState()
ModalBottomSheet(
    onDismissRequest = { showSheet = false },
    sheetState = sheetState
) {
    SheetContent()
}
```

**Search bar:**
```kotlin
SearchBar(
    query = searchQuery,
    onQueryChange = { searchQuery = it },
    onSearch = { performSearch(it) },
    active = isActive,
    onActiveChange = { isActive = it },
    modifier = Modifier.fillMaxWidth()
) {
    // Search suggestions
}
```

### Android-Specific Interactions

| Interaction | Implementation | When to use |
|-------------|---------------|-------------|
| Pull to refresh | `PullToRefreshBox` or `SwipeRefresh` | Scrollable content |
| Swipe to dismiss | `SwipeToDismissBox` | List items, notifications |
| Long press | `combinedClickable(onLongClick = {})` | Contextual actions |
| Haptic feedback | `HapticFeedback.performHapticFeedback()` | Confirming actions |
| Shared element transition | `sharedElement()` modifier | Navigation between screens |
| Ripple effect | Built into `clickable` modifier | All touch feedback |
| Edge-to-edge | `WindowCompat.setDecorFitsSystemWindows` | Immersive content |

### Android Anti-patterns
- Using iOS-style navigation (tab bar with 5+ items, swipe-back)
- Hardcoded colors that don't adapt to dark mode or Dynamic Color
- Ignoring edge-to-edge display and system bar insets
- Custom FAB that doesn't follow Material shape/size
- Nested scrollable areas (scroll within scroll)
- Touch targets smaller than 48x48dp (Material minimum)

---

## 4. Flutter — Cross-Platform Design Patterns

### Design Philosophy

Flutter gives you one codebase for iOS + Android. The key decision: **one shared UI** or
**platform-adaptive UI**?

| Approach | When to use |
|----------|-------------|
| Shared Material 3 UI | Utility apps, B2B tools, MVPs |
| Platform-adaptive | Consumer apps where native feel matters |
| Shared custom design | Brand-heavy apps with unique identity |

### Typography

```dart
// Material 3 type scale (same as Android Material 3)
TextTheme(
  displayLarge: TextStyle(fontSize: 57, fontWeight: FontWeight.w400, height: 1.12),
  headlineLarge: TextStyle(fontSize: 32, fontWeight: FontWeight.w400, height: 1.25),
  titleLarge: TextStyle(fontSize: 22, fontWeight: FontWeight.w500, height: 1.27),
  bodyLarge: TextStyle(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5),
  bodyMedium: TextStyle(fontSize: 14, fontWeight: FontWeight.w400, height: 1.43),
  labelLarge: TextStyle(fontSize: 14, fontWeight: FontWeight.w500, height: 1.43),
  // ...
)

// For iOS feel, use CupertinoTextThemeData
CupertinoTextThemeData(
  primaryColor: CupertinoColors.systemBlue,
  textStyle: TextStyle(fontSize: 17, fontWeight: FontWeight.w400), // iOS body
  // ...
)
```

**Rules:**
- Use `TextTheme` tokens from `Theme.of(context).textTheme`
- Never hardcode `TextStyle(fontSize: 16)` — use theme tokens
- On iOS, match SF Pro sizes (17pt body); on Android, match Material 3 (16sp body)
- Use `MediaQuery.textScalerOf(context)` to respect accessibility font scaling

### Color System

```dart
// Material 3 color scheme
ColorScheme.fromSeed(
    seedColor: Color(0xFF6750A4), // ONE brand color → full tonal palette
    brightness: Brightness.light,
)

// Or platform-adaptive
Platform.isIOS
    ? CupertinoThemeData(primaryColor: CupertinoColors.systemBlue)
    : ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: brandColor))
```

**Rules:**
- Use `ColorScheme.fromSeed()` — define one seed color, get a full tonal palette
- Support light + dark mode: `brightness: MediaQuery.platformBrightnessOf(context)`
- Use `ColorScheme` semantic colors: `surface`, `onSurface`, `primary`, `onPrimary`
- Never use `Colors.black` / `Colors.white` directly — use `colorScheme.onSurface` / `colorScheme.surface`

### Navigation Architecture

```dart
// Shared navigation pattern
Scaffold(
  body: NavigationShell, // from go_router
  bottomNavigationBar: Platform.isIOS
      ? CupertinoTabBar(items: tabs)
      : NavigationBar(destinations: destinations),
)

// Platform-adaptive page transitions
PageRouteBuilder(
  transitionBuilder: (context, animation, secondaryAnimation, child) {
    if (Platform.isIOS) {
      // iOS: slide from right
      return SlideTransition(position: Tween(begin: Offset(1, 0), end: Offset.zero).animate(animation), child: child);
    } else {
      // Android: Material shared axis
      return SharedAxisTransition(animation: animation, child: child);
    }
  }
)
```

### Platform-Adaptive Components

```dart
// Use Platform.isIOS to switch components
Widget buildButton(String label, VoidCallback onPressed) {
  if (Platform.isIOS) {
    return CupertinoButton(onPressed: onPressed, child: Text(label));
  } else {
    return FilledButton(onPressed: onPressed, child: Text(label));
  }
}

// Or use a unified design system wrapper
class AppButton extends StatelessWidget {
  // Wraps platform detection so business code stays clean
}
```

**Platform-adaptive component mapping:**

| Component | iOS (Cupertino) | Android (Material) |
|-----------|-----------------|-------------------|
| Alert dialog | CupertinoAlertDialog | AlertDialog |
| Action sheet | CupertinoActionSheet | BottomSheet |
| Tab bar | CupertinoTabBar | NavigationBar |
| Navigation bar | CupertinoNavigationBar | TopAppBar |
| Switch | CupertinoSwitch | Switch |
| Slider | CupertinoSlider | Slider |
| Picker | CupertinoPicker | DropdownMenu |
| Segmented control | CupertinoSlidingSegmentedControl | SegmentedButton |
| Refresh | CupertinoSliverRefreshControl | RefreshIndicator |
| Page transition | Slide (right to left) | SharedAxis / FadeThrough |

### Flutter Anti-patterns
- Using Material widgets on iOS without any adaptation (feels foreign)
- Using Cupertino widgets on Android (users won't understand them)
- NestedScrollView with conflicting scroll directions
- Ignoring SafeArea (notch, bottom bar)
- Fixed pixel sizes instead of responsive layouts
- Not handling keyboard insets when text fields are focused
- Using `setState` for everything instead of proper state management

---

## 5. Cross-Platform Interaction Patterns

### Gestures

| Gesture | iOS | Android | Flutter |
|---------|-----|---------|---------|
| Tap | `.onTapGesture` | `clickable` | `GestureDetector(onTap:)` |
| Long press | `.contextMenu` | `combinedClickable` | `GestureDetector(onLongPress:)` |
| Swipe left | `.swipeActions` | `SwipeToDismissBox` | `Dismissible` |
| Pull to refresh | `.refreshable` | `PullToRefreshBox` | `RefreshIndicator` |
| Pinch to zoom | `MagnificationGesture` | `Modifier.transformable` | `GestureDetector(onScaleUpdate:)` |
| Drag to reorder | `.onMove` | ReorderableLazyColumn | `ReorderableListView` |
| Double tap | `.onTapGesture(count: 2)` | `doubleClickable` | `GestureDetector(onDoubleTap:)` |

### Navigation Paradigms

| Pattern | iOS | Android | Notes |
|---------|-----|---------|-------|
| Tab bar (bottom) | TabView | NavigationBar | 3-5 tabs, each with own stack |
| Drill-down | NavigationStack | NavHost + composable | Push/pop screens |
| Modal sheet | `.sheet` + detents | ModalBottomSheet | For tasks, not navigation |
| Full screen | `.fullScreenCover` | Full-screen dialog | For immersive content |
| Side drawer | Not recommended | NavigationDrawer | Only for 6+ destinations |
| Search | `.searchable` | SearchBar | Platform-native search UI |

### Haptic Feedback

| Event | iOS | Android |
|-------|-----|---------|
| Button tap | Light impact | TextHandle |
| Success | Success notification | Confirm |
| Error | Error notification | Reject |
| Selection changed | Selection changed | Tick |
| Drag started | Rigid impact | GestureStart |

### Platform-Specific Details

| Detail | iOS | Android |
|--------|-----|---------|
| Touch target min | 44x44pt | 48x48dp |
| Back navigation | Swipe from left edge | System back button/gesture |
| Status bar | Translucent, content scrolls under | Edge-to-edge, inset handling |
| App icon shape | Squircle (system) | Adaptive (system masks) |
| Empty state | SF Symbol + text | Lottie/Illustration + text |
| Loading | UIActivityIndicatorView | CircularProgressIndicator |
| Toast/alert | No native toast, use sheet | Snackbar |
| Share sheet | UIActivityViewController | Intent chooser |

---

## 6. App Layout Patterns

### Screen Templates

**List screen (feed, inbox, search results):**
```
┌─────────────────────────┐
│ [Title]        [Action] │  ← Navigation bar
├─────────────────────────┤
│ [Search bar]            │  ← Optional search
├─────────────────────────┤
│ ┌─────────────────────┐ │
│ │ Item 1              │ │  ← Scrollable list
│ │ subtitle            │ │
│ ├─────────────────────┤ │
│ │ Item 2              │ │
│ │ subtitle            │ │
│ ├─────────────────────┤ │
│ │ Item 3              │ │
│ └─────────────────────┘ │
├─────────────────────────┤
│ [Tab1] [Tab2] [Tab3]    │  ← Bottom navigation
└─────────────────────────┘
```

**Detail screen (profile, article, product):**
```
┌─────────────────────────┐
│ [←Back]    [Share] [•••]│
├─────────────────────────┤
│                         │
│   [Hero image/content]  │
│                         │
├─────────────────────────┤
│ Title                   │
│ Subtitle                │
│                         │
│ Body text paragraph     │
│ continues here...       │
│                         │
│ [Action button]         │
└─────────────────────────┘
```

**Form screen (settings, create, edit):**
```
┌─────────────────────────┐
│ [Cancel]  Title  [Save] │
├─────────────────────────┤
│                         │
│ ┌─────────────────────┐ │
│ │ Section 1           │ │
│ │  [Field 1]          │ │
│ │  [Field 2]          │ │
│ ├─────────────────────┤ │
│ │ Section 2           │ │
│ │  [Toggle]    [ON]   │ │
│ │  [Picker]    [Val]  │ │
│ └─────────────────────┘ │
│                         │
└─────────────────────────┘
```

**Dashboard screen (home, overview):**
```
┌─────────────────────────┐
│ [Greeting]    [Avatar]  │
├─────────────────────────┤
│ ┌───────┐ ┌───────┐     │
│ │ Stat1 │ │ Stat2 │     │  ← Summary cards
│ └───────┘ └───────┘     │
├─────────────────────────┤
│ Section Title   [See →] │
│ ┌─────────────────────┐ │
│ │ Horizontal scroll   │ │  ← Carousel
│ └─────────────────────┘ │
├─────────────────────────┤
│ Section Title           │
│ ┌───────┐ ┌───────┐     │
│ │ Card  │ │ Card  │     │  ← Grid
│ └───────┘ └───────┘     │
├─────────────────────────┤
│ [Tab1] [Tab2] [Tab3]    │
└─────────────────────────┘
```

### Spacing Guidelines

| Context | iOS (pt) | Android (dp) | Flutter |
|---------|----------|--------------|---------|
| Screen horizontal padding | 16-20 | 16 | 16 |
| Section vertical spacing | 24-32 | 24 | 24 |
| Card internal padding | 16 | 16 | 16 |
| List row padding | 16h, 12v | 16h, 12v | 16h, 12v |
| Element spacing (tight) | 4-8 | 4-8 | 4-8 |
| Element spacing (normal) | 12-16 | 12-16 | 12-16 |
| Element spacing (loose) | 24-32 | 24-32 | 24-32 |
| Bottom safe area | Home indicator (~34pt) | Nav bar (~48dp) | `SafeArea` widget |
| Top safe area | Notch/Dynamic Island (~59pt) | Status bar (~24dp) | `SafeArea` widget |

---

## 7. Dark Mode (Both Platforms)

### iOS
```swift
// Automatic — use semantic colors
.background(Color(.systemBackground))      // White → Dark gray
.foregroundStyle(Color(.label))             // Black → White
.foregroundStyle(Color(.secondaryLabel))    // Gray → Light gray
```

### Android
```kotlin
// Material 3 — define both schemes
val lightScheme = lightColorScheme(primary = ..., surface = ...)
val darkScheme = darkColorScheme(primary = ..., surface = ...)

// Switch based on system setting
val colorScheme = if (isSystemInDarkTheme()) darkScheme else lightScheme
```

### Rules for both
- Never hardcode `Color.white` / `Color.black`
- Reduce shadow intensity in dark mode (or use borders instead)
- Desaturate bright accent colors by 10-15% in dark mode
- Increase surface spacing slightly (dark mode feels denser)
- Test with both schemes from the start — retrofitting is painful

---

## 8. Accessibility (Both Platforms)

### Minimum requirements
- Touch targets: 44x44pt (iOS) / 48x48dp (Android)
- Text contrast: 4.5:1 for body, 3:1 for large text
- Dynamic Type / Font Scale support (up to 200%)
- VoiceOver / TalkBack labels on all interactive elements
- Focus order follows visual layout
- Reduced motion respect

### iOS accessibility
```swift
.accessibilityLabel("Delete message")
.accessibilityHint("Double tap to permanently delete")
.accessibilityAddTraits(.isButton)
.accessibilityValue("\(count) unread messages")
```

### Android accessibility
```kotlin
Modifier.semantics {
    contentDescription = "Delete message"
    stateDescription = "3 unread messages"
    role = Role.Button
}
```

---

## 9. Pre-flight Checklist (Native)

Before shipping any native screen:

### Structure
- [ ] Safe area insets handled (notch, home indicator, system bars)
- [ ] Touch targets meet platform minimums
- [ ] Navigation follows platform conventions (tab bar vs drawer)
- [ ] Back gesture/button works correctly

### Typography
- [ ] Using platform text styles (Dynamic Type / Material type scale)
- [ ] Font sizes respect accessibility scaling
- [ ] Body text minimum: 17pt (iOS) / 16sp (Android)

### Color
- [ ] Dark mode supported with proper color scheme
- [ ] Semantic colors used (not hardcoded hex)
- [ ] Accent color consistent throughout app
- [ ] Status colors follow platform conventions (red = destructive)

### Interaction
- [ ] Pull to refresh on scrollable content
- [ ] Loading states for async operations
- [ ] Empty states with illustration + CTA
- [ ] Error states with retry option
- [ ] Haptic feedback on key interactions

### Performance
- [ ] Lazy loading for long lists (LazyColumn / LazyVStack / ListView.builder)
- [ ] Images loaded asynchronously with placeholder
- [ ] No jank on scroll (profile with Instruments / Android Profiler)
- [ ] Animations use platform-native APIs
