This is a stripped-down and customized copy of Panda381's PicoVGA library: <br>
https://github.com/Panda381/PicoVGA

It corresponds to upstream commit `77aa5ea`, which is also the last commit that changed
the library (2022-04-28). Upstream has not touched the code since and it never builds
against an external pico-sdk - it ships its own pico-sdk 1.0.1 snapshot and is compiled
with Windows batch files - so the pico-sdk compatibility of this copy is maintained here.

Compared to the upstream `picovga` directory, only these files differ (ignoring line
ending differences): `render/vga_ctext.S`, `vga.cpp`, `vga.h`, `vga_util.cpp`,
`vga_vmode.cpp` and `vga_vmode.h`. In addition, `global.h` and `include.h` (which live in
the upstream project root) are stripped down, and `CMakeLists.txt` was added. The `font/`,
`_exe/`, `util/mat2d.*` and `util/pwmsnd.*` files of the upstream library are not used by
VersaTerm and were dropped.

License: the upstream author (Miroslav Nemecek) has placed all of his software under the
Unlicense, see https://spdx.org/licenses/Unlicense.html, so this code may be used,
modified and redistributed for any purpose. Upstream excludes content derived from
third-party sources from that dedication and marks such files in the code; none of the
files in this directory are marked that way.

Customizations: 
- support VT100 character attributes (bold/inverse/underline/blink) using multiple font bitmaps
- support double-width and double-height rows
- include `pico.h` before the other SDK headers in `global.h`, which pico-sdk 2.x requires
  (upstream includes it only after them)
