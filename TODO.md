# sdlcoco to-do

## Roadmap (2026-12-30)

- [ ] Add Multi-Pak Interface (ROM cartridge and disk controller together).
- [ ] Add `.DMK` and `.VDK` floppy image support.
- [ ] Add DriveWire / RS-232 support.
- [x] Add Orchestra-90 stereo sound support. (Done 2026-12-30: dual 8-bit stereo DACs at `$FF7A` right / `$FF7B` left in `esp32coco` mixed into true stereo output in `sound.c`, with Orchestra-90 status indicator in `sdlcoco`.)
