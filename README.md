# ShyFox (mshnwq fork)

A personal fork of [Naezr/ShyFox](https://github.com/Naezr/ShyFox) 3.8.1. Upstream is
unmaintained, and stock 3.8.1 breaks on current Firefox. This fork keeps it working on
**Firefox 162** (Linux, Wayland). Only the theme files are kept: the upstream wallpapers,
Sidebery settings and `user.js` were removed.

The repository root is the profile's `chrome/` directory:

```
userChrome.css     entry point, @imports ShyFox/*.css
userContent.css    entry point for content pages (new tab, about: pages)
ShyFox/            the theme
icons/             icons used by the theme
```

Link or copy it to `<profile>/chrome`. My dotfiles do this with Home Manager
(`pkgs/shyfox.nix` fetches this repo by rev).

## Changes from upstream for current Firefox

- **Layout gate (Firefox >= 156).** Firefox no longer sets `chromehidden=""` on a normal
  window; the attribute is just absent. ShyFox gated its whole layout on `[chromehidden=""]`,
  so the margins went to 0 and the navbar disappeared. Every gate now reads
  `:not([chromehidden]:not([chromehidden=""]))`, which matches both forms.
- **Renamed colour variables (Firefox 162).** `--toolbar-bgcolor` became
  `--toolbar-background-color` and `--arrowpanel-background` became `--panel-background-color`.
  `--tb-col` and `--pp-col` read the new names, with the old ones as fallbacks. Without this
  every surface using `--tb-col` (status panel, findbar, floating bars) fell back to `tomato`.
- **Frame colour.** Firefox's own `content-area.css` paints `#browser` with
  `--toolbar-background-color` and beats a plain userChrome rule, so the frame was lighter than
  the sidebar. `#browser` now uses `--bg-col` with `!important`.
- **Menus (Firefox 162).** Firefox now gives every menu the GTK system colours
  (`--panel-background-color: Menu`) and no longer reads `--panel-background`,
  `--panel-color` or `--panel-item-hover-bgcolor`. The upstream page-menu rule was also gated
  on `[showservicesmenu="true"]`, which only macOS sets. All menus (page context menu,
  toolbar, tab and bookmark menus, submenus) now take the theme's `popup`, `popup_text` and
  `popup_highlight` colours. Page `<select>` dropdowns keep the page's colours.
- **Not changed:** `--outline` still reads the dropped `--arrowpanel-background`, so it
  draws nothing on Firefox 162. Fixing it would add new 1px borders around the page and bars.

## Requirements

`about:config` (from the upstream `user.js`):

| Pref | Value | Why |
|---|---|---|
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` | load `userChrome.css` / `userContent.css` |
| `sidebar.revamp` | `false` | the theme targets the old sidebar |
| `layout.css.has-selector.enabled` | `true` | `:has()` |
| `svg.context-properties.content.enabled` | `true` | icon fill colours |
| `widget.gtk.rounded-bottom-corners.enabled` | `true` | rounded window corners (GTK) |
| `widget.gtk.ignore-bogus-leave-notify` | `1` | fixes Sidebery tab dragging on Linux |

Upstream also set the urlbar calculator, unit conversion and URL trimming; those are taste,
not needed by the theme.

Extensions:

- [Sidebery](https://addons.mozilla.org/firefox/addon/sidebery/): vertical tabs in the sidebar.
- [Userchrome Toggle Extended](https://addons.mozilla.org/firefox/addon/userchrome-toggle-extended/):
  shows and hides the bars by writing invisible characters into the window title. Turn on
  "allow multiple toggles".

  | Toggle | Character | Shows |
  |---|---|---|
  | Style 1 | U+180E | sidebar |
  | Style 2 | U+200B | toolbar |
  | Style 3 | U+200C | navbar |
  | Style 4 | U+200D | everything |

  Style 5 (U+200E) and Style 6 (U+200F) are unused by the theme; my dotfiles use Style 5 for a
  transparency toggle.

Optional `about:config` switches (boolean, read by the theme): `shyfox.larger.context.menu`,
`shyfox.enable.context.menu.icons`, `shyfox.enable.ext.mono.context.icons`,
`shyfox.enable.ext.mono.toolbar.icons`, `shyfox.fill.accent.with.icons.fill.color`,
`shyfox.disable.floating.search`, `shyfox.disable.compact.unified.extensions`,
`shyfox.force.native.controls`, `shyfox.remove.window.controls`.

Colours come from the active Firefox theme (`--lwt-accent-color`, toolbar and popup colours);
I use [Pywalfox](https://github.com/Frewacom/pywalfox) to follow pywal.

## Not in this repo

Transparency (glass page area with a tint, new tab always, other pages by toggle) and
transparent websites are personal additions. They live in my dotfiles
(`programs/firefox/chrome/*.css`), appended after this theme's entry files.

## License

ShyFox is by [Naezr](https://github.com/Naezr) and licensed under the Mozilla Public License 2.0.
