# MioSalon – In-App Release Notes: New Module & Enhancement Image Prompt

## Objective
Generate a crisp, ultra-sharp, **high-resolution 16:9 wide landscape** announcement graphic in **lossless PNG (`.png`) format only** (`2752×1536` 2x Retina or higher) for **MioSalon (Salon Management Software)**, designed to appear inside the application's **In-App Release Notes** to clearly introduce a **New Module** or **Enhancement**.

- **Core Goal:** Help salon owners and staff understand **"What's new and how does it help me?"** in under 3 seconds—pairing a clear value summary (headline, concise description, and 2–3 scannable highlights) with a clean, spotlighted MioSalon UI preview.
- **Simplicity & Sharpness First:** Keep the graphic **clean, simple, and user-friendly**. Avoid complex infographics, busy 3D props/characters, decorative stickers, or tiny unreadable full-screen dumps. Never blur, fade, or soften any text, icons, or UI design elements.
- **Required Output Format:** Deliver the final image **strictly as high-resolution lossless `.png`** (`2752×1536` or `3840×2160` 16:9; do not deliver compressed `.webp` or `.jpg`).

---

## Reference Image Rules
- **Style & Brand Anchor:** Follow the official [MioSalon Design System (Figma)](https://www.figma.com/design/iF2ikYzdi9n6TJRxy3VcMz/MioSalon-Design-System?node-id=46-550&p=f) for MioSalon's blue-and-white visual identity, typography hierarchy, rounded card styling, and clean SaaS aesthetic.
- **Feature UI Screenshot(s) (`Screenshotes/[feature-screenshot]`):** Functional source of truth for the new module or enhanced screen layout, real MioSalon labels, tabs, controls, and hierarchy.
- **Focused UI Cropping:** Zoom in cleanly on the relevant module workspace, settings block, modal, table, or control group from each screenshot rather than shrinking an entire crowded screen. Strip out unrelated noise (alert banners, floating chat widgets, dense repetitive rows) while keeping real MioSalon labels 100% accurate.
- **If Screenshots Are Not Attached Yet (Fallback Rule):** Render simplified, clean MioSalon-style UI cards using the exact `Module / Feature Name`, `Navigation Path`, and `Key Highlights` text inputs (deep royal blue left icon rail, crisp white secondary navigation/content panel, clean geometric UI controls) without inventing unrelated fake metrics or features.

---

## 1. Visual Design System
- **Color Palette (MioSalon Tokens):**
  - **Primary Brand Blue (`#0065FF`):** Release pill badge accent, active navigation highlight, primary action buttons, feature benefit icons, and focus ring/border around the newly introduced or enhanced UI area.
  - **Soft Blue Tint (`#EAF2FF`):** Pill badge background, icon container fills, and subtle callout or info box highlights.
  - **Card Surfaces (`#FFFFFF`):** Crisp white rounded cards with thin, clean borders (`#CBD5E1` / `#E2E8F0`, or `#0065FF` for highlighted UI cards).
  - **Ambient Canvas:** Ultra-light soft sky-blue to white gradient (`#F4F8FF` → `#FFFFFF`) for clean contrast without distraction.
  - **Typography Ink:** Primary charcoal `#343434` for headlines, benefit titles, and menu/control labels; muted slate `#64748B` for subtitles, descriptions, and breadcrumb context.
- **Surfaces & Depth:** Smooth rounded corners, soft crisp shadows, and generous internal padding.
- **Typography:** Modern geometric sans-serif with clear visual hierarchy (bold short headline, concise subtitle, scannable 2–3 highlight rows, razor-sharp UI labels—zero anti-aliasing smear or blur).
- **Zero Visual Clutter:** Do not add heavy 3D characters, floating stickers, or decorative charts that compete with the feature summary and MioSalon interface preview.

---

## 2. Layout & Composition (16:9 Landscape — Copy + Spotlighted UI)

### Left Section — Feature Summary & Key Highlights (~40–44% width)
- **Release Pill Badge:** Subtle, refined top pill badge (e.g., `New Module`, `Enhancement`, or `New Feature`) in soft MioSalon blue (`#EAF2FF` fill, `#0065FF` text).
- **Headline:** Short, plain-language, high-contrast title announcing the new module or enhancement (e.g., `Introducing [Module Name]` or `Smarter [Feature Name]`).
- **Subtitle (1–2 concise lines):** Clear explanation telling salon teams what they can now accomplish.
- **Key Highlights (2–3 scannable rows):** Show 2–3 brief benefit points, each pairing a crisp minimal MioSalon Blue (`#0065FF`) icon inside a soft `#EAF2FF` container with a bold short label and a concise 1-line description. Keep copy short and effortless to scan.

### Right Section — Spotlighted MioSalon UI Preview (~56–60% width)
- **Focused MioSalon UI Container:** Crisp, structured application interface card representing the attached **Feature Screenshot(s)** (preserving MioSalon's royal blue left icon rail, clean breadcrumb/title bar, and authentic white SaaS layout where applicable).
- **Spotlight What's New:** Clearly highlight the newly added module, tab, button, toggle, permission, or enhanced section with a **MioSalon Blue (`#0065FF`) border accent, active highlight bar, or elevated inset callout card** so the eye lands directly on the new capability.
- **Clean Simplification:** Show only 3–5 representative rows, fields, or controls at comfortable reading size so every word in the UI stays 100% sharp inside an in-app Release Notes viewer.

### Bottom Section — Quick Access Strip & Whitespace (~10–12% height)
- **Quick Access Path / Callout (Optional):** If helpful, add a clean single-line pill strip at the bottom showing where to find or enable the feature (e.g., `Available under: Settings › [Module Name]`), or preserve clean open whitespace for visual balance.
- **Breathing Room:** Keep generous margins around all cards and edges so nothing looks cramped or clipped.

---

## 3. Release Pattern Adaptation
Adapt the UI spotlight cleanly depending on the type of release specified in the input:
- **Brand-New Module (`New Module`):** Show the module's entry point or main workspace screen with a clean `New` / `New Module` pill indicator and spotlight the core capability area.
- **Single Enhancement (`Enhancement`):** Focus tightly on the upgraded screen, tab, setting, or workflow inside the existing module; use a crisp `#0065FF` border or elevated sub-card to highlight exactly what was added or improved.
- **Multi-Module / Suite Update (`Multi-Module`):** Show a clean primary MioSalon window paired with 2–3 neatly layered or stacked mini-cards (clearly titled, comfortably spaced, zero overlapping text) representing each connected module or workflow.
- **Permissions / Settings / Reports Addition (`Settings / Reports`):** Spotlight the specific permission toggles, configuration controls, or new report tabs cleanly so administrators immediately see what changed and what it controls.

---

## 4. Strict Quality & Fidelity Guardrails
- **Functional Accuracy:** Strictly match the attached screenshot(s) and provided release details. Never invent nonexistent menus, buttons, prices, metrics, or workflows.
- **User-Friendly Simplicity:** Prioritize immediate readability over detail density. A salon staff member should grasp the new feature or improvement at a single glance without reading fine print.
- **Text Legibility, Sharpness & Grammar:** Use exact MioSalon spelling and clean English grammar. Every word, badge, icon, path breadcrumb, and visible UI card must render razor-sharp at high-DPI resolution—never blur, fade, or obscure any words or design elements.
- **Clean High-Resolution Export:** No clipped cards, overlapping layers, muddy shadows, compression artifacts, or watermarks. Export the final image **strictly in high-resolution lossless `.png` format only** (`2752×1536` 16:9 or higher).

---

## 5. New Module / Enhancement Details (Fill Before Generating)
- **Release Type:** `[New Module | Enhancement | Multi-Module | Settings / Reports]`
- **Release Badge Label:** `[e.g., New Module / Enhancement / What's New]`
- **Module / Feature Name:** `[Exact name of the new module or enhanced feature]`
- **Headline:** `[Short clear title — e.g., "Introducing <Module Name>" or "<Feature Name> Enhancements"]`
- **Short Summary (1–2 lines):** `[e.g., "Easily manage <workflow> from a dedicated <Module Name> workspace with faster controls and clearer insights."]`
- **Key Highlights (2–3 short points):**
  1. `[Icon idea] <Short Benefit Title> — <Concise 1-line explanation>`
  2. `[Icon idea] <Short Benefit Title> — <Concise 1-line explanation>`
  3. `[Icon idea] <Short Benefit Title> — <Concise 1-line explanation>`
- **UI Focus & Spotlight Area:**
  - **Navigation Path / Where It Lives:** `[e.g., Settings > Modules Apps > Product Inventory]`
  - **Primary Screen / View to Show:** `[e.g., "Stock Control workspace with category filter and real-time stock table"]`
  - **What to Spotlight in UI:** `[e.g., "Highlight the new Stock Control view / newly added permission toggles in MioSalon Blue"]`
- **Optional Bottom Callout / Path Strip:** `[e.g., "Available under Settings › Modules Apps" — leave blank if not needed]`
- **Attached References:**
  - **Style Reference / Design Tokens:** `MioSalon Design System Figma (node-id=46-550: https://www.figma.com/design/iF2ikYzdi9n6TJRxy3VcMz/MioSalon-Design-System?node-id=46-550&p=f) — brand blue #0065FF, primary text #343434, crisp white SaaS cards`
  - **Feature Screenshot 1:** `Screenshotes/[screenshot-1-filename.png]` *(Add primary UI screenshot when available)*
  - **Feature Screenshot 2 (Optional):** `Screenshotes/[screenshot-2-filename.png]` *(Add secondary UI screenshot if showing multiple modules/tabs)*
