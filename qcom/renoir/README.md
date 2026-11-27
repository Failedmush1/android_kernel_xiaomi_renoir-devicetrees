# Renoir / Shima device trees

Build the Shima host from `renoir-shima.dts` and the Renoir overlay from
`renoir-board-overlay.dts`. Private DT bindings include two relative links
to the matching UAPI constants. The bootloader selects host slot 10 and
overlay slot 36 in the v3 image layout.
