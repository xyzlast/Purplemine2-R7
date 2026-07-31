# Changes

## 2026-07-31 — Redmine 7 compatibility fixes

This theme is a fork of PurpleMine2 (Redmine 6 edition, `PurpleMine2-R6`) adapted
for Redmine 7 and shipped under the name `Purplemine2-R7`. After upgrading
to Redmine 7, the logged-in account dropdown (top-right avatar menu) was broken.
The fix is contained in `stylesheets/application.css` and requires no changes to
Redmine core or plugins.

### Problem

Redmine 7 changed the logged-in account menu markup from the `.drdn` classes to a
new Stimulus-driven dropdown using `.dropdown`, `.dropdown-trigger`,
`.dropdown-content`, `.user-info`, `.dropdown-divider` and related classes.

Because a theme replaces the core `application.css` (it is served instead of the
core one), the theme is expected to import the core stylesheet with an
`@import` placed at the **top** of the file. In this theme the import was located
at the **end** of the file, which is an invalid CSS position — browsers ignore 
`@import` rules that come after other rules. As a result, the core Redmine 7 
stylesheet was never loaded, and all the new dropdown classes, Open Color 
CSS variables (`--oc-*`) and other Redmine 7 markup remained unstyled.

Additionally, the theme's `#top-menu::after` clearfix pseudo-element (from the
old float-based layout) turned into a zero-width flex item once `#top-menu`
became a flex container, consuming the space reserved by
`justify-content: space-between` and pushing the avatar menu away from the right
edge.

### What was added

- `@import url(../../../stylesheets/application.css);` moved to the very top of
  `stylesheets/application.css`, so the core Redmine 7 stylesheet is loaded and
  its base styles are applied before the theme overrides them.
- Redmine 7 top menu layout:
  - `#top-menu { display:flex; justify-content:space-between; align-items:center; }`
  - `#top-menu::after { content:none; }` — removes the obsolete clearfix
    pseudo-element that interfered with the flex layout.
- Redmine 7 logged-in account dropdown styles:
  - `#account.dropdown { float:none; }` — overrides the old `#account { float:right; }`
    rule.
  - `.dropdown-content` panel: white background, border, radius, shadow and
    positioning that match the theme's original `.drdn-content` look.
  - `.user-info`, `.user-name`, `.user-login` and `.dropdown-divider` styling.
  - Dropdown list reset (`li` no longer floated) and link styling (block links,
    dark text on white, theme-consistent hover state).

### Verification

Verified in the live container (`redmine:7.0-alpine3.24`):

- The compiled theme asset now starts with the core `@import`, and the core
  stylesheet is actually loaded by the browser.
- The avatar/profile menu sits at the right edge of the top bar.
- The account dropdown opens as a white panel with readable links
  (Profile / My account / Sign out) and proper user info header.
- Redmine 7 responsive behaviour is preserved (top menu is hidden below 900px
  and replaced by the flyout menu).
- Anonymous (logged out) top menu layout is unaffected.

> Note: the container recompiles theme assets automatically on startup
> (`config.assets.redmine_detect_update`), so restart `rdm-app` after editing
> this file and hard-refresh the browser page to clear the cache.
