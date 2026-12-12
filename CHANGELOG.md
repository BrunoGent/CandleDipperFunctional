# Changelog

All notable changes to the Bee Mine Candle Dipper firmware and its documents.

## v2.1.0-factory-test (12 December 2026)

**This is the version going to the first factory test on the real dipper.**

Status: starts and runs on the machine's own power (24 V supply through the buck converter). Homing,
jogging, dipping and the safety features still need to be checked on the machine. Test with no jig and
no wax first, at reduced speeds.

### Wiring (hardware change, matches `src/PinConfig.h`)
- Wax sensor signal (optocoupler output, drag chain pin 4) moved from GPIO 6 to **GPIO 10**.
- HX711 clock (SCK, drag chain pin 6) moved from GPIO 13 to **GPIO 6**. GPIO 13 is the CoreS3 speaker
  data line and must stay unused; with the scale clock on it, the scale stops reading as soon as the
  speaker starts.
- "Wiring diagram.docx" updated to match (previous copy kept as
  "Wiring diagram (before Dec 2026 pin change).docx").

### Fixed
- **CoreS3 SE did not start on machine power.** With M5Unified 0.1.16 the screen stayed dark and the
  CoreS3 kept resetting when powered from the machine (it worked on USB). Now built with
  **M5Unified 0.1.17** and **espressif32 6.11.0**. Keep M5Unified at 0.1.17 or newer.
- Pause screen made the carriage twitch up and down; it now retracts once.
- Time-based timeouts (which carried on as if the wax or the top had been reached) replaced by distance
  limits that stop with a fault screen.
- False collision alerts from buoyancy when candles enter molten wax.
- Pressing OK on an empty numpad saved 0 (which could switch off the Soft Limit); it now cancels.
- The finger that pauses a run could land on a button when lifted.
- Clock only synced if Wi-Fi connected within 3 seconds of power-up.

### Added
- Ramped motion: step pulses from hardware timers (FastAccelStepper) with acceleration, instead of
  timing loops that started and stopped at full speed.
- Automatic homing before a dip, Dip Bot, Melt Bases or Clean Jig whenever the position is not known.
- Fault screens: top switch not found, homing failed, wax sensor already on at the top.
- **Max Dips** safety limit for Weight mode (default 60).
- **Full Tank Level** setting and Wax Level page (SETUP > Machine Setup > Wax Level): enter by hand or
  measure with the wax sensor.
- Wi-Fi setup page opens automatically on phones (captive portal redirect).

### Changed
- Descent slow-down: the first dip of a run slows 15 mm before the candle bottoms reach the Full Tank
  Level (or the saved wax level if that is shallower); later dips use the level measured on the previous
  dip.
- Upward moves are capped at 25 mm/s until the top switch has been found.
- The scale is zeroed at the start of a run only after the jig has stopped swinging.
- Weight shown in whole grams on screen, changing only when the reading moves by 1.5 g or more (the
  measurement itself is unchanged).
- Full-screen numpad with larger keys; pause screen buttons now read RESUME / ABORT; the Manual screen
  banner no longer overlaps.
- Motor Power card shows the real coil state.
- Sensors must read active for 2-3 ms before a move reacts, so electrical noise cannot stop a move.

### Documents
- New User Manual and Project Explanation (Word, A4, in `docs/`), with `USER_MANUAL.md` as the text copy.
- README, `PROJECT_HANDOVER.md` and the web companion updated to the current pins and behaviour.

## v2.0 (7-10 November 2026)

The "v2.0 firmware overhaul": sound and tunes (SoundManager), 4-tab screen layout with the 2-bucket
SETUP menu, Melt Bases, Clean Jig, drip pause, tapered cooling, Wi-Fi portal. Never ran on the machine's
own power (see the M5Unified fix above). Note: the existing git tag `v1.0.0` points at a commit from this
period.

## Before v2.0 (August - November 2026)

The simpler firmware (separate Weight and Dips pages, manual control, settings, TMC2209 setup, homing,
capacitive sensor fixes). Last version: commit `3cc9f18`. It runs on the machine's own power.
