# Status

<!-- ENGMODEL-OWNER-UNIT: FU-FAM-GOVERNANCE -->
<!-- TRLC-LINKS: REQ-FAM-004 -->

## SDS1000CML+ (`open-sds1000cml`)

[Released firmware](https://github.com/labeth/open-sds1000cml/releases/latest) for the Siglent
SDS1102CML+, built on `open-dso-core` and `open-sds1000-board` and verified on a real SDS1102CML+.
One channel alone samples at 1 GS/s (500 MS/s per channel with both), with its own FPGA images,
52 protocol decoders with hardware protocol triggers, eye and jitter analysis, mask testing, Bode
plots, spectrum and spectrogram, sound analysis, super-resolution stacking, SCPI over VXI-11, A/B
over-the-air updates and a diagnostics stick. The current major version has a reworked user
interface on the scope's screen (five workspaces: Scope, Bus, Spectrum, Measure, Compare), in the
web page and on a phone remote; the look can be chosen from 5 colour schemes, 4 modes (night, day,
high contrast, dark room) and 5 typefaces. User calibration covers zero, gain, offset and the
measured frequency response of the user's own probe.

## SDS1000DL+ (`open-sds1000dl`) — prereleases for testers

A port of the SDS1000CML+ firmware to the SDS1000DL+, whose board is the CML+ board with two of its
five converters and no external SRAM. It builds on `open-dso-core` and `open-sds1000-board`, has the
CML+'s features except those that need the SRAM (the gap-free roll stream, the BUS stream view,
SOUND, stacking), which it refuses with the reason, and has a one-channel mode that samples one
channel on all four converter cores. Its own FPGA images build reproducibly, and it applies the
unit's own calibration file (gain trims, trigger calibration, serial number). An early prerelease
has run on one real DL+: it started, showed the screen, took the keys and captured. The newest
[prereleases](https://github.com/labeth/open-sds1000dl/releases) carry the same reworked interface
and have been run in the simulator only; more testers with a DL+ are wanted, with the bring-up
checks of its `specs/14-bring-up.md` (the release notes say what to check and how to report). Its
model is held to the product tier and composed by the family model (subsystem `SUB-FAM-SDS1000DL`).

## SDS800X HD (`open-sds800xhd`) — verified in simulation only

The board layer implements the whole HAL and passes its simulator parity harness: trigger
programming for every trigger type, readout (windows, zoom, compression, segments, roll, peak
detect), the front end and its calibration including self-calibration, display and input, storage,
the frequency counter, census, installer and A/B slots. It runs the core's engine loop, instrument
state and SCPI engine. No unit has been on a bench yet: everything above is verified in simulation
only, and the arrival plan stages first contact. Its model is held to the product tier and composed
by the family model (subsystem `SUB-FAM-SDS800XHD`).
Its parity with the SDS1000CML+ regression checklist, row by row with results and the ranked gaps, is
in [`docs/parity.md`](https://github.com/labeth/open-sds800xhd/blob/main/docs/parity.md) of that repository.

## DHO1000 (`open-dho1000`) — specifications

The specifications are public: the hardware and its interfaces in our own words, every fact marked
UNVERIFIED. There is no firmware yet and nothing has been checked on a unit. Someone with a DHO1000
who wants to port open-dso to it can start from its README.

## Next

- The rest of the product on the core for every scope: the shared web scope, the UI model, and one
  composition entry point, so a scope's `main` is its board plus one call.
- Parity runs: the SDS1000CML+ on its bench and the SDS800X HD in its simulator, against the same
  regression checklist.
