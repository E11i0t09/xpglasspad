# Changelog

## v1.2.0
- New: support for the 4th generation iPad and other devices with iOS 10. Safari 10 has no Pointer Events, so keys, knobs, rocker, MENU key and menu now fall back to touch events. Contributed by [ausskim](https://github.com/ausskim) (pull request #1).
- New: option "Hide bezel" shows only the display, filling the tablet screen. Tap the screen three times to open the menu. Contributed by ausskim.
- Hide bezel also works with GNS 530 + 430 together: in portrait the two displays are stacked, in landscape side by side.
- Fix: the mouse wheel fix from v1.1.1 used syntax that Safari 10 cannot read, so the app stayed black on iOS 10. Rewritten.
- Fix: blocking page scroll on touch no longer affects the menu, so the lighting slider can be dragged again.
- README: Hide bezel, iPad 4 note, Contributors section, terms for contributions. THIRD_PARTY_NOTICES now names the correct license (CC BY-NC-SA 4.0).

## v1.1.1
- Fix: mouse wheel on the dual knobs (GNS 530/430, G1000) now turns the knob under the pointer – small knob = inner, ring = outer. Before, the wheel always turned the outer knob (inner only with Shift). Touch input was not affected.
- README: MENU key position, mouse wheel

## v1.1.0
- New: GNS 530 + GNS 430 shown together (landscape side by side, portrait stacked like in the panel)
- New: option "Real display pixels" for the GNS (native 320x234 / 240x128 look)
- New: key lighting / night look – key legends and bezel lettering glow with the aircraft's panel/instrument dimmer, the housing darkens; unlit without avionics power; manual slider in the menu
- New: MENU key on every unit (the menu no longer opens by accident); pinch / double-tap zoom blocked in Safari
- Clearer key press feedback: keys travel deeper, stay down while held and show a small light ring; knob PUSH sinks in
- Fine plastic grain on the bezels
- App ignores units the aircraft registers but never draws (e.g. a hidden GNS in add-ons)
- Plugin: lighting values added to the status API
- MCDU / CDU support (Laminar A330, 737, MD-82, ToLiss) is in development and not enabled in this release

## v1.0.1
- Free community project – not for sale
- License changed to CC BY-NC-SA 4.0 with an additional permission: free use for everyone, including companies and flight schools
- Not allowed: selling, bundling with paid products, paid downloads, commercial distribution of modified versions
- No functional changes

## v1.0.0
First public release.
- Plugin streams the built-in G1000 PFD 1/2 + MFD and GNS 430/530 (#1/#2) screens to a tablet
- Automatic device detection per aircraft
- Bezels for G1000 GDU 1040 (optional AP keys), GNS 530, GNS 430
- Windows, macOS and Linux builds via GitHub Actions
