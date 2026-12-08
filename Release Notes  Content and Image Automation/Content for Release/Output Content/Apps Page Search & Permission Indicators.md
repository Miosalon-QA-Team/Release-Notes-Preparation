**Title** *(40/45 chars)*
Apps Page Search & Permission Indicators

**Category**
Enhancement

**Summary** *(151/175 chars)*
Settings is now Apps with a new Search Apps bar, permission status indicators, and priority module ordering so staff quickly find what they can access.

**Description**

**Previous Functionality**
- Previously, the page was titled **Settings**, lacked a header search bar, and did not sort modules or display permission indicators for Staff Login users.

**What's New**
- Renamed **Settings** to **Apps** to unify account preferences, business configurations, and integrations in one place.
- Added a **Search Apps** bar in the header so users can quickly search and open modules.
- Added **Partial Access** and **Access Denied** chips on modules to clearly show staff permission levels.
- Sorted Staff Login modules by access priority—full access first, then partial access—and showed restricted submenus as disabled.

**Note**
- Modules with full access—and menus where Staff Login users have the associated permission—do not display a permission chip.
- Within each Staff Login group, full-access modules appear first and partial-access modules next; restricted modules display **Access Denied**, and submenus without access show as **disabled**.
- Module visibility and ordering automatically reflect each staff member's existing assigned permissions.

**Action Required**
- No action required. This update is automatically live across your MioSalon account.

For more information, refer to the Settings & Permissions help documentation or contact support@miosalon.com.

---

### Output Review — Input Coverage Summary

- **Character Limits:** Title `40/45 chars` (Pass) | Summary `151/175 chars` (Pass)

| # | Input Field | Input Provided? | Covered in Generated Content? | Output Location / Status |
|---|---|---|---|---|
| 1 | Task / Feature / Bug Description | Yes *(via pasted notes)* | Covered | Title, Summary, Previous Functionality, What's New, Note |
| 2 | Module / Area | No *(Inferred)* | Auto-inferred | Context (`Settings → Apps` & Staff Permissions) + Help Footer |
| 3 | Category Hint | No *(Blank)* | Auto-detected | Category (`Enhancement`) |
| 4 | Key Business Rules | Yes *(via pasted notes)* | Covered | Note (module/menu chip visibility, Staff Login priority order, disabled submenus) |
| 5 | Edge Cases | No *(User confirmed: No need)* | Skipped (Blank) | Not Provided |
| 6 | Staff Permissions Changes | Yes *(User clarified)* | Covered | Note (no chip shown on menus when Staff Login users have the associated menu permission) |
| 7 | Action / Settings Path | No *(Blank)* | Skipped (Blank) | Action Required (stated as automatically live) |
| 8 | Attached Screenshot(s) | No | Skipped (Not Attached) | Not Attached — relied strictly on text notes and user clarification |
| 9 | Help Documentation (`<Module / Feature Name>`) | No *(User confirmed: No need)* | Auto-matched | Closing Help Footer (`Settings & Permissions`) |
| 10 | Support Articles URL | No *(User confirmed: No need)* | Plain-Text Fallback | Closing Help Footer (plain text without hyperlink) |

**Publish Readiness:** All provided notes from [Release Task Input](../Release%20Task%20Input) and your follow-up clarifications are covered within character limits, with internal technical terms omitted. **[Verify Before Publishing]:** (1) Confirm the exact UI chip label on restricted submenus (e.g., whether it reads `Disabled`) since no screenshot was attached; (2) Confirm the update is automatically live with no manual toggle required.
