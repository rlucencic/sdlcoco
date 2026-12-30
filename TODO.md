# sdlcoco to-do

## Roadmap (2026-12-30)

- [x] Add Multi-Pak Interface (ROM cartridge and disk controller together). (Done 2026-12-30: `$FF7F` CTS/SCS slot-select register in `esp32coco` with Disk Controller in slot 3 and ROM cartridge in slot 2; `Multi-Pak` Off/On choice in `sdlcoco`.)
- [x] Add `.DMK` and `.VDK` floppy image support. (Done 2026-12-30: `.DMK` already implemented in `esp32coco/fdc.c`; added readable/writable `.VDK` header parsing in `esp32coco/fdc.c` and `.vdk` extension in `sdlcoco`.)
- [x] Add DriveWire / RS-232 support. (Done 2026-12-30: Deluxe RS-232 Pak MOS 6551 ACIA at `$FF68-$FF6B` in `esp32coco`, wired to TCP `127.0.0.1:2330` in `sdlcoco`.)
- [x] Add Orchestra-90 stereo sound support. (Done 2026-12-30: dual 8-bit stereo DACs at `$FF7A` right / `$FF7B` left in `esp32coco` mixed into true stereo output in `sound.c`, with Orchestra-90 status indicator in `sdlcoco`.)
