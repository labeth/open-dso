# Status

<!-- ENGMODEL-OWNER-UNIT: FU-FAM-GOVERNANCE -->
<!-- TRLC-LINKS: REQ-FAM-004 -->

## SDS1000CML+ (`open-sds1000cml`)

Released firmware for the Siglent SDS1102CML+: acquisition up to the hardware's rates with its own
FPGA images, 52 protocol decoders with hardware protocol triggers, eye and jitter analysis, mask
testing, Bode plots, spectrum and spectrogram, sound analysis, super-resolution stacking, an LCD
user interface, a web UI and phone remote, SCPI over VXI-11, A/B over-the-air updates and a
diagnostics stick. Its main branch runs on `open-dso-core` and is verified on
a bench unit against the release's regression checklist.

## SDS1000DL+ (`open-sds1000dl`) — release candidate v0.0.1, not yet run on a DL+

A port of the SDS1000CML+ firmware to the SDS1000DL+, whose board is the CML+ board with two of its
five converters and no external SRAM. It has the CML+'s features except those that need the SRAM
(the gap-free roll stream, the BUS stream view, SOUND, stacking), which it refuses with the reason,
and adds a one-channel mode that samples one channel on all four converter cores. Its own FPGA images
build reproducibly. It runs on the core and is tested on the SDS1000CML+ bench unit, whose board
carries the same converters, and applies the unit's own calibration file (gain trims, trigger
calibration, serial number); it has not run on a DL+ yet. The first release candidate,
[v0.0.1](https://github.com/labeth/open-sds1000dl/releases/tag/v0.0.1), is a prerelease for owners of
a DL+ to try, with the bring-up checks of its `specs/14-bring-up.md`; its release notes say what to
check and how to report. Its model is held to the product tier and composed by the family model
(subsystem `SUB-FAM-SDS1000DL`).

## SDS800X HD (`open-sds800xhd`) — verified in simulation only

The board layer implements the whole HAL and passes its simulator parity harness: trigger
programming for every trigger type, readout (windows, zoom, compression, segments, roll, peak
detect), the front end and its calibration including self-calibration, display and input, storage,
the frequency counter, census, installer and A/B slots. It runs the core's engine loop, instrument
state and SCPI engine. No unit has been on a bench yet: everything above is verified in simulation
only, and the arrival plan stages first contact. Its model is held to the product tier and composed
by the family model (subsystem `SUB-FAM-SDS800XHD`).
Its parity with the SDS1000CML+ 1.2 regression checklist, row by row with results and the ranked gaps, is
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
