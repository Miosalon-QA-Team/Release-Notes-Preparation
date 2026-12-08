# MioSalon – In-App Release Notes: Module Rearrangement Image Prompt

## Objective
Generate a crisp, ultra-sharp, **high-resolution 16:9 wide landscape** visual comparison graphic in **lossless PNG (`.png`) format only** (`2752×1536` 2x Retina or higher) for **MioSalon (Salon Management Software)**, designed to appear inside the application's **In-App Release Notes** to clearly announce a **Module / Navigation Rearrangement**.

- **Core Goal:** Help salon owners and staff understand **"Where did this module move?"** in under 2 seconds—showing the **Old Place** and **New Place** side by side, connected by a clean, unmistakable **directional arrow**.
- **Simplicity & Sharpness First:** Keep the graphic **clean, simple, and user-friendly**. Avoid complex infographics, busy 3D props, or tiny unreadable full-screen dumps. Never blur, fade, or soften any text, icons, or UI design elements.
- **Required Output Format:** Deliver the final image **strictly as high-resolution lossless `.png`** (`2752×1536` or `3840×2160` 16:9; do not deliver compressed `.webp` or `.jpg`).

---

## Reference Image Rules
- **Style & Brand Anchor:** Follow the official [MioSalon Design System (Figma)](https://www.figma.com/design/iF2ikYzdi9n6TJRxy3VcMz/MioSalon-Design-System?node-id=46-550&p=f) for MioSalon's blue-and-white visual identity, typography hierarchy, rounded card styling, and clean SaaS aesthetic.
- **Old UI Screenshot (`Screenshotes/[old-screenshot]`):** Functional source of truth for the **Old Place (Before)** layout, menu labels, and hierarchy.
- **New UI Screenshot (`Screenshotes/[new-screenshot]`):** Functional source of truth for the **New Place (After)** layout, menu labels, and hierarchy.
- **Focused UI Cropping:** Zoom in cleanly on the relevant navigation area (sidebar, submenu, tabs, breadcrumb, or settings block) from each screenshot rather than shrinking an entire crowded screen. Strip out unrelated noise (alert banners, floating chat widgets, dense background rows) while keeping real MioSalon labels 100% accurate.
- **If Screenshots Are Not Attached Yet (Fallback Rule):** Render simplified, clean MioSalon-style sidebar/navigation UI cards using the exact `Old Location Path` and `New Location Path` text inputs (deep royal blue left icon rail, crisp white secondary navigation panel, clean geometric text) without inventing unrelated fake items.

---

## 1. Visual Design System
- **Color Palette (MioSalon Tokens):**
  - **Primary Brand Blue (`#0065FF`):** Directional transition arrow, `New Place` badge/border, active navigation highlight, and focus ring around the moved item's new location.
  - **Card Surfaces (`#FFFFFF`):** Crisp white rounded cards with thin, clean borders.
  - **Ambient Canvas:** Ultra-light soft sky-blue to white gradient (`#F4F8FF` → `#FFFFFF`) for clean contrast without distraction.
  - **Typography Ink:** Primary charcoal `#343434` for headings and menu items; muted slate `#64748B` for secondary descriptions and `Old Place` context.
  - **Old vs. New State Contrast:**
    - **Old Place Card:** Clean neutral slate styling (`#F1F5F9` pill badge, `#CBD5E1` subtle card border, and a calm dashed highlight box marking where the item used to be). Keep surrounding context tiles crisp and fully legible (no blurred, dimmed, or washed-out text) and avoid harsh red error styling.
    - **New Place Card:** Elevated crisp white card with a MioSalon Blue (`#0065FF`) border accent, soft blue-tinted shadow, bright `#0065FF` (or soft `#EAF2FF`) `New Place` pill badge, and a clear blue active highlight on the item's new position.
- **Surfaces & Depth:** Smooth rounded corners, soft crisp shadows, and generous internal padding.
- **Typography:** Modern geometric sans-serif with clear visual hierarchy (bold short headline, 1-line subtitle, crisp high-contrast badges and path labels—zero anti-aliasing smear or blur).
- **Zero Visual Clutter:** Do not add heavy 3D characters, floating stickers, or decorative charts that compete with the Before → After movement.

---

## 2. Layout & Composition (16:9 Landscape — Simple Before → Arrow → After)

### Top Section — Release Header (~15–20% height)
- **Update Pill Badge:** Subtle, refined top pill badge (e.g., `Module Rearranged` or `Navigation Update`) in soft MioSalon blue (`#EAF2FF` fill, `#0065FF` text).
- **Headline:** Short, plain-language title stating what moved (e.g., `[Module Name] Moved to [New Section]`).
- **Subtitle (1 concise line):** Clear explanation telling users where to find it now (e.g., `Access [Module Name] under [New Path] instead of [Old Path].`).

### Center Section — Old Place → Arrow → New Place (~65–70% height)
1. **Left Card — Old Place (~42% width):**
   - **Header Tag & Path:** Muted pill label `Old Place` (or `Previous Location`) paired with a clean breadcrumb path (e.g., `Old Parent › [Item Name]`).
   - **Focused Old UI Excerpt:** Clean, legible crop of the attached **Old Screenshot** showing the navigation or module area.
   - **Old Position Marker:** Highlight the previous placement with a clean dashed outline or muted tag so users immediately recognize where they used to click.

2. **Center Connector — Directional Arrow (~16% width):**
   - **Prominent Transition Arrow:** A bold, smooth **MioSalon Blue (`#0065FF`) directional arrow** pointing cleanly from Left (`Old Place`) → Right (`New Place`).
   - **Design Options (Keep Clean):** Use either a sleek thick vector arrow, a circular/pill arrow badge (`→`), or a smooth curved directional arrow linking the old highlight toward the new highlight, with an optional micro-label like `Moved to`.
   - Ensure the arrow remains crisp, bold, and unmistakable even when viewed inside a compact in-app Release Notes card.

3. **Right Card — New Place (~42% width):**
   - **Header Tag & Path:** Prominent MioSalon Blue pill label `New Place` (or `Now Here`) paired with the updated breadcrumb path (e.g., `New Parent › [Item Name]`).
   - **Focused New UI Excerpt:** Clean, legible crop of the attached **New Screenshot** showing the updated MioSalon menu, tab, or module section.
   - **New Position Spotlight:** Highlight the moved item's new location with a crisp **MioSalon Blue (`#0065FF`) active highlight bar, focus ring, or subtle pointer indicator** so the eye lands directly on where to click now.

### Bottom Section — Quick Path Strip & Whitespace (~10–15% height)
- **Quick Navigation Summary (Optional):** If helpful, add a clean single-line summary pill at the bottom (`[Old Path]  →  [New Path]`), or preserve clean open whitespace for visual balance.
- **Breathing Room:** Keep generous margins around all cards and edges so nothing looks cramped or clipped.

---

## 3. Rearrangement Pattern Adaptation
Adapt the arrow and card focus cleanly depending on the type of rearrangement specified in the input:
- **Simple Relocation (1 → 1):** One Old Place card → single clean arrow → one New Place card highlighting the relocated menu/tab/button.
- **Module Split (1 → Multiple):** Left card shows the original combined menu; the arrow transitions cleanly into a single structured New Place card (or compact stacked sub-cards) showing the newly separated modules.
- **Consolidation / Merge (Multiple → 1):** Left card highlights the previous scattered entries; the arrow directs into the single unified New Place card.
- **Renamed + Moved:** Clearly show the old item name in the Old Place card and the updated name in the New Place card so users connect both changes effortlessly.

---

## 4. Strict Quality & Fidelity Guardrails
- **Functional Accuracy:** Strictly match the attached Old and New screenshots and provided paths. Never invent nonexistent menus, buttons, metrics, or workflows.
- **User-Friendly Simplicity:** Prioritize immediate readability over detail density. A salon staff member should grasp the change at a single glance without reading fine print.
- **Text Legibility, Sharpness & Grammar:** Use exact MioSalon spelling and clean English grammar. Every word, badge, icon, path breadcrumb, and visible UI card must render razor-sharp at high-DPI resolution—never blur, fade, or obscure any words or design elements.
- **Clean High-Resolution Export:** No clipped cards, overlapping arrows, muddy shadows, compression artifacts, or watermarks. Export the final image **strictly in high-resolution lossless `.png` format only** (`2752×1536` 16:9 or higher).

---

## 5. Module Rearrangement Details (Fill Before Generating)
- **Release Badge Label:** `[e.g., Navigation Update / Module Rearranged]`
- **Module / Feature Name:** `[Exact name of the moved module, menu item, or report]`
- **Headline:** `[Short clear title — e.g., "<Module Name> Moved to <New Section>"]`
- **Short Summary (1 line):** `[e.g., "You can now find <Module Name> directly under <New Path> instead of <Old Path>."]`
- **Rearrangement Type:** `[1-to-1 Move | Split (1-to-Many) | Merge (Many-to-1) | Rename + Move]`
- **Old Place (Before):**
  - **Old Navigation Path:** `[e.g., Settings > Product Management > Stock Control]`
  - **What to Highlight in Old UI:** `[e.g., "Stock Control item under Product Management sidebar"]`
- **New Place (After):**
  - **New Navigation Path:** `[e.g., Product Inventory > Stock Control]`
  - **What to Highlight in New UI:** `[e.g., "Stock Control inside dedicated Product Inventory module"]`
- **Optional Callout Note:** `[e.g., "All existing data and permissions remain unchanged." — leave blank if not needed]`
- **Attached References:**
  - **Style Reference / Design Tokens:** `MioSalon Design System Figma (node-id=46-550: https://www.figma.com/design/iF2ikYzdi9n6TJRxy3VcMz/MioSalon-Design-System?node-id=46-550&p=f) — brand blue #0065FF, primary text #343434, crisp white SaaS cards`
  - **Old Screenshot:** `Screenshotes/[old-screenshot-filename.png]` *(Add old UI screenshot when available)*
  - **New Screenshot:** `Screenshotes/[new-screenshot-filename.png]` *(Add new UI screenshot when available)*
