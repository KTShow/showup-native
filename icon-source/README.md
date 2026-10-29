# ShowUp app icon sources (2026-10-29)

Solid S: cream S with a terracotta (#C4622D) shadow, on plum/fig (#6B2D4E).

- `showup-icon-1024.png`: master, square, full bleed, no rounded corners (iOS rounds them)
- `showup-icon-dark-1024.png`: iOS dark-mode icon
- `android/play-store-512.png`: Google Play listing icon
- `android/adaptive-safe-zone-512.png`: S scaled to 78% so Android's circle/squircle crop doesn't clip the arrow

When an Android project exists, build its adaptive icon from the master: background layer = flat #6B2D4E, foreground = the S inside the 66% safe zone.
