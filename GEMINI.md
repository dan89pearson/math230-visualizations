# Math 230 Narrative Visualizations — Engineering & Shell Standards

All interactive lecture visualizations in this repository must follow these invariant rules unless a task prompt explicitly overrides a specific item.

## 1. Architecture & Compatibility
- **Single-file delivery:** Each topic lives in its own subfolder as a single self-contained `index.html` that opens cleanly via both local `file://` and GitHub Pages HTTPS with zero build steps or external local files.
- **Classic scripts only:** Load libraries and fonts via standard `<script>` and `<link>` CDN tags. Never use `type="module"`, `import`, or `export`.
- **Internal code organization:** Structure JavaScript cleanly into five logical sections: `SharedState`, `MathEngine`, `NarrativeStoryboard`, `Renderer`, and `UIController`.
- **Typography hygiene:** Format all visible math with clean Unicode symbols and HTML `<sub>`/`<sup>` tags styled in `STIX Two Text`. Never render raw `$...$` or `$$...$$` LaTeX strings in the DOM or canvas labels.

## 2. Rendering Engines & Numerical Rigor
- **2D `<canvas>`:** Scale by `Math.min(window.devicePixelRatio || 1, 2)` for crisp axes, curves, and overlays.
- **3D `Three.js`:** Use classic global `Three.js` + `OrbitControls.js` in a right-handed coordinate system with `camera.up.set(0, 0, 1)` set *before* constructing `OrbitControls` so `+z` points straight up. Cap pixel ratio at `2` (or `1` on software WebGL) and include WebGL context-loss handling.
- **Render loop & resize stability:** Use coalesced on-demand rendering with zero idle `requestAnimationFrame` loops. Attach `requestAnimationFrame`-throttled `ResizeObserver` listeners to every primary and coupled canvas container so canvas dimensions and `camera.aspect` update immediately on sheet collapse/expand, tab switch, or rotation.
- **Numerical methods:** Use boundary-safe 2nd-order finite differences (central interior, 2nd-order one-sided at boundaries), 4th-order Runge-Kutta (RK4) for ODEs/flows (never Euler), and 1:1 vector/displacement scaling with no artificial minimum-length clamping floor. Handle singularities/NaNs gracefully and surface them via `.singular-badge`. If parsing user formulas, use a safe recursive-descent parser (never `eval`).

## 3. Visual Theme & Palette Tokens
- **Fonts:** Load `Plus Jakarta Sans` (UI), `STIX Two Text` (serif math), and `IBM Plex Mono` (`font-variant-numeric: tabular-nums` for readouts) with system fallbacks.
- **Dark Theme Default (`html[data-theme="dark"]`):**
  - App `#0f172a`, card/header `#1e293b`, elevated `#253349`, inset `#0f172a`, canvas `#0b0f19`.
  - Borders `#334155` (hairline), `#475569` (strong); text `#f8fafc` (primary), `#cbd5e1` (secondary), `#94a3b8` (muted).
- **Light Theme (`html[data-theme="light"]`):**
  - App `#f1f5f9`, card/header `#ffffff`, elevated `#f8fafc`, inset `#f1f5f9`, canvas `#f4f7fb`.
  - Borders `#cbd5e1` (hairline), `#94a3b8` (strong); text `#0f172a` (primary), `#334155` (secondary), `#64748b` (muted).
- **Accents:** Red (`#ff3b3b` / `#e60000`), Blue (`#1d6bff` / `#0044dd`), Green (`#16c64f` / `#008a1e`), Amber (`#fbbf24` / `#d97706`), Indigo (`#6366f1` / `#4338ca`), Primary Action Button `#2563eb` (hover `#1d4ed8`).
- **Full theme sync:** Toggling Light/Dark must update CSS variables and all 2D/3D canvas backgrounds, lighting, grid lines, and label contrast immediately.

## 4. Fixed Responsive Shell (Single-DOM, 900px Breakpoint)
- **Viewport & root:** Include `<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />`. `.app-shell` is a full-viewport flex column (`height: 100vh; overflow: hidden;` desktop; `100dvh` mobile) honoring `env(safe-area-inset-bottom, 0px)`.
- **Single-DOM rule:** Never duplicate sliders, buttons, readouts, or narrative blocks for mobile vs. desktop. Reuse exact IDs via CSS layout rules and `data-mobile-tab` attributes on `.panel-section` cards inside `#leftPanel`.
- **Slim single-row header (`.topbar`):**
  - Desktop (`>= 900px`): `40px` height; left `.topbar-brand` (`15px` bold) + `.topbar-subtitle` (`12.5px` muted); right compact buttons for Light/Dark toggle, `Reset View`, and `Restart Narrative` (primary blue).
  - Mobile (`< 900px`): `36px` height, `flex-wrap: nowrap`; hide `.topbar-subtitle` and `.desktop-only-label` so theme toggle is `28x28px` icon-only and actions compact to `Reset` and `Restart` (`28px` height).
- **Desktop (`>= 900px`):** `452px` fixed `#leftPanel` accordion sidebar (`.left-panel-body { display: contents; }`, `10px` gaps) + flexible `.right-panel` primary viewport. Default open: `Lecture Narrative` and primary interactive card (if present). Default collapsed (`.is-collapsed`): Regime Selector, Visual Overlay Overrides, Live Readout. Optional collapsible `.bottom-dock-wrap` / `.bottom-dock` (solid/RGBA background, no `backdrop-filter`).
- **Mobile (`< 900px`):** Vertical 50/50 split:
  - Top 50%: `.right-panel` primary canvas; hide `.bottom-dock-wrap` (`display: none !important;`).
  - Bottom 50%: `#leftPanel` docked, collapsible tabbed bottom sheet.
  - `.mobile-sheet-bar`: `min-height: 32px`, `padding: 3px 6px`, CSS Grid `repeat(N + 1, 1fr)` (`.mobile-tab-list { display: contents; }`) with tabs (`Narrative | [<Topic Tab>] | Controls`) and rightmost inline `Collapse`/`Expand` (`#sheetCollapseBtn`, `26px` height).
  - Clicking `Collapse` toggles `.is-sheet-collapsed` (`flex: 0 0 auto; height: auto;`, hiding `.left-panel-body`) while pinning `.mobile-sheet-bar` at the bottom. Clicking `Expand` or any tab while collapsed restores the 50% sheet and activates that tab.
  - Control tab visibility strictly via `#leftPanel[data-active-tab="..."] .panel-section[data-mobile-tab="..."]`. Auto-expand active tab cards, hide desktop `.collapse-btn` chevrons, hide redundant `"Lecture Narrative"` `.section-title` so `#stepCounterBadge` sits inline with compact `26px` `Back`/`Next` buttons, and trigger canvas resize/redraw when switching to a tab with a 2D `<canvas>` (`~176px` height, 1-column sliders).
- **Overlays & touch ergonomics:**
  - `.viewport-legend` (top-left of `.right-panel`): dim inactive items (`.is-dimmed`) on desktop; on mobile constrain to `max-width: 46%`, `10px` labels, and hide `.is-dimmed` items.
  - `.singular-badge`: high-contrast amber warning pill shown only on singularities/NaNs (top-right desktop, bottom banner in `.right-panel` mobile).
  - Use unified Pointer Events (`setPointerCapture`) on 2D canvases, preserve `OrbitControls` touch (`ONE: ROTATE`, `TWO: DOLLY_PAN`), and set `touch-action: none; overscroll-behavior: none;` on canvas containers.
  - On mobile, keep in-sheet buttons `>= 44x44px`, slider thumbs `26x26px` inside a `44px` hit zone, and `<input>`/`<select>` at `font-size: 16px`.

## 5. Narrative Choreography & Override Persistence
- Represent the narrative as a deterministic step array (`id`, `title`, regime-adaptive prose + `Visual check:`, default parameter/camera values, explicit `overlays` boolean map, optional `autoPlay` flags that yield immediately to manual pause, slider scrubbing, or stepping).
- Support `Step X of N` + `Back`/`Next` buttons and clicker keys (`ArrowRight`/`PageDown`, `ArrowLeft`/`PageUp`, ignored when typing in inputs).
- Provide per-overlay `Auto` / `Force On` / `Force Off` overrides plus `Reset Overrides to Auto`. Stepping `Back` or `Next` updates `Auto` overlays for the new step while preserving explicit `Force On` and `Force Off` overrides until changed or reset.

## 6. Strict Layout Exclusions
- Never add clickable step-indicator dots (`stepDots`) inside Lecture Narrative.
- Never create a duplicate `#mobileNarrativeBar`, a hidden modal slide-up drawer, or a drag-handle bar above the mobile tab strip.
- Never render a redundant step or regime banner above `.mobile-sheet-bar`.
- Never render a floating viewport dock or a `View` tab on mobile (`< 900px`).
- Never use `backdrop-filter` on floating docks or badges.