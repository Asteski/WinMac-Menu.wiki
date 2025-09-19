Used when PointerRelative = 0.

- HPlacement = Left | Center | Right
- HOffset   = integer (pixels; for Left/Right a negative value flips edge padding semantics; for Center it shifts relative to the screen center)
- VPlacement = Top | Center | Bottom
- VOffset   = integer (same rules as HOffset; for Center it shifts relative to the screen center)
 - IgnoreOffsetWhenCentered = false|true|hoffset|voffset
   - false: offsets apply normally even when centered
   - true (or both): ignore both HOffset and VOffset when the corresponding axis is centered
   - hoffset: ignore only HOffset when Horizontal=center
   - voffset: ignore only VOffset when Vertical=center

When PointerRelative = 1 (anchor near cursor):

- IgnoreOffsetWhenRelative = false|true|hoffset|voffset
  - false: apply both offsets relative to the cursor (default)
  - true (or both): ignore both offsets; anchor exactly at the cursor
  - hoffset: ignore only HOffset; apply VOffset
  - voffset: ignore only VOffset; apply HOffset