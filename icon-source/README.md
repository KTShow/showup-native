# ShowUp app icon sources (2026-10-20)

Rounded Tip S: cream S, butter gold (#F2C46B, icon-only) fold, fig base, on terracotta (#C4622D).

- `showup-icon-1024.png`: master, square, full bleed, no rounded corners (iOS rounds them)
- `showup-icon-dark-1024.png`: iOS dark-mode icon
- `android/play-store-512.png`: Google Play listing icon
- `android/adaptive-safe-zone-512.png`: S scaled to 78% so Android's circle/squircle crop doesn't clip the arrow

When an Android project exists, build its adaptive icon from the master: background layer = flat #C4622D, foreground = the S inside the 66% safe zone.
