# Changelog

Versions are MAJOR.MINOR.PATCH. Major: breaks saved settings. Minor:
features. Patch: fixes. The patcher shows the version, and the file it makes
is named after it.

## Unreleased

## 0.2.0 — 2026-12-08

### Fixed

- Rhythm Type Stock: a step of either sequencer triggers both envelopes, as
  on Moog's firmware. Sequencer 2 steps triggered nothing. NEXT stops at the
  next step of either sequencer.
- Morph: MIDI routing, glide and released voices.
- Paraphonic stays silent until the first Note On.
- A MIDI transpose ends on its Note Off, MIDI Stop or All Notes Off.

### Added

- Every feature starts off: a first boot behaves as Moog's instrument, with
  Rhythm Type set to Stock.
- CC 84–89 set the RHYTHM and SEQ ASSIGN buttons; CC 114 and CC 116 select
  pitch mode and tuning span.
- MIDI VCF: the VCF EG can be triggered from a MIDI channel of its own.
- Gate Patterns: the VCF EG and VCA EG outputs skip Moog's output smoothing.
- The browser patcher replaces the Python install steps.
- The New Features Guide and the cheat sheet.

## 0.1.0 — 2026-09-06

### Added

- Pitch modes Paraphonic, Harmony and Morph.
- MIDI: six voices in Paraphonic, velocity, glide, CCs for the RHYTHM knobs.
- Rhythm Type Gate Patterns: 32 gate patterns, with RHYTHM 3 and RHYTHM 4
  triggering the VCA EG and VCF EG.
