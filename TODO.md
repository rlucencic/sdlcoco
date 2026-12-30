# sdlcoco to-do

## Roadmap (2026-12-30)

- [ ] Add Multi-Pak Interface (ROM cartridge and disk controller together).
- [x] Add `.DMK` and `.VDK` floppy image support. (Done 2026-12-30: `.DMK` already implemented in `esp32coco/fdc.c`; added readable/writable `.VDK` header parsing in `esp32coco/fdc.c` and `.vdk` extension in `sdlcoco`.)
- [ ] Add DriveWire / RS-232 support.
- [x] Add Orchestra-90 stereo sound support. (Done 2026-12-30: dual 8-bit stereo DACs at `$FF7A` right / `$FF7B` left in `esp32coco` mixed into true stereo output in `sound.c`, with Orchestra-90 status indicator in `sdlcoco`.)
