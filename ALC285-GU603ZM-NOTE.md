# ALC285 four-speaker fix — ASUS ROG Zephyrus M16 (2022), GU603ZM

Short technical note for the per-machine change in this driver. All of it is gated to
vendor `0x10ec0285` / subsystem `0x10431c62`. No other codec or machine is affected.

## Problem

This laptop has four internal speakers, but its firmware declares only one speaker pair.
The generic HDA parser powers the bass pair on pin `0x17` and leaves the tweeters on pin
`0x14` silent.

## Root cause

The tweeters sit behind an external amplifier that is switched on by a Realtek GPIO
coefficient on vendor widget `0x20` — not by a separate audio stream. IOAudioHDA's generic
parser never sends that coefficient, so the tweeter amp stays disabled while the bass works.
The board also loses its amplifier verbs while the codec is idle, so verbs sent once at
probe time are not enough.

## The fix

| Item | What is done |
| :--- | :--- |
| Speaker path | Kept as `DAC 0x02 -> pin 0x14` (tweeter, with EAPD). If the planner picks the bass pin, the DAC is handed back to `0x14`. |
| Bass partner | Pin `0x17` joins the speaker path on the same DAC `0x02`; follows speaker on/off, mutes behind headphones, no separate device. |
| Amp gate | Pin `0x1e` enables the tweeter amp; on only while internal speakers play, excluded from the unused-pins-off sweep. |
| Missing verb | Vendor widget `0x20`: `SET_COEF_INDEX 0x10` then `SET_PROC_COEF 0x20` (AppleALC layout 93 ConfigData tail `02050010` / `02040020`, validated on this board). |
| Timing | Full sequence replayed when the speaker stream starts. Pin amps unmuted per channel (`0x9000` right, `0xa000 left`) as in the working Linux trace. |
| Power | DAC, both speaker pins and the gate powered to D0; spare pins `0x16` and `0x1b` left off. |
| Diagnostics | `IOAudioHDATweeterRegs` reads the real registers back from the codec. |

Source: `IOAudioHDAController.cpp` (`kALC285*` constants, `findSpeakerPartner`,
`findTweeterGate`, `applyALC285SpeakerSequence`, `readBackALC285Registers`),
`IOAudioHDAController.hpp`, `HDARegisters.hpp`.

## Verification

```sh
kmutil showloaded | grep IOAudioHDA
ioreg -a -l -r -c IOAudioHDAController | grep -iE 'TweeterRegs|TweeterGate|SpeakerPartner|SpeakerPath'
```

Healthy `TweeterRegs` read-back:

```
0x14 ctl=0x40 eapd=0x02 amp=0x00; 0x17 ctl=0x40 amp=0x00; 0x1e ctl=0x40; coef idx=0x10 val=0x0020
```

`coef idx=0x10 val=0x0020` confirms the amp-enable coefficient reached the hardware. All four
speakers then produce sound. Analog outputs run 24-bit at 48 kHz (the DAC supports 24-bit);
HDMI stays 16-bit at 48 kHz.

## For the upstream maintainer

This is a self-contained, per-machine fix that can be merged as-is. It follows the approach
the project README already describes: "when a codec like that shows up, IOAudioHDA can add a
small fix for that codec, instead of a full layout for every machine." It adds no codec-ID
entry, no `alcid`, no `layout-id`, and no extra audio device or stream descriptor.

**Why the generic parser cannot handle it.** The tweeter amplifier is not a separate widget
path: it is a Realtek GPIO coefficient on vendor widget `0x20`, written after
`SET_COEF_INDEX 0x10`. That coefficient is not described by the widget graph or the pin
configuration defaults IOAudioHDA reads at boot. The board also drops its amplifier verbs
while the codec is idle, so they must be re-applied when the speaker stream starts.

**Scope and safety.** Every write is behind a runtime check of
`vendorID == 0x10ec0285 && subsystemID == 0x10431c62`, evaluated on the codec that owns the
speaker path. The gate pin `0x1e` is tracked with its own flag and excluded from the
unused-pins-off sweep only when that check passes. On any other machine the new functions
return immediately and execution is identical to the upstream code.

**Files changed.**
- `HDARegisters.hpp`: four coefficient verbs (`SET/GET_COEF_INDEX`, `SET/GET_PROC_COEF`).
- `IOAudioHDAController.hpp`: `kALC285*` state and four method declarations.
- `IOAudioHDAController.cpp`: the constants, `findSpeakerPartner` (bass partner and
  speaker-pin safeguard), `findTweeterGate`, `applyALC285SpeakerSequence`,
  `readBackALC285Registers`, and hooks at probe, stream start, routing, the unused-pin sweep
  and sleep.
- `Info.plist`: version bumped to 1.0.12.
- `README.md`: tested-hardware row, the ALC285 section, and three IORegistry key descriptions.

**Verb provenance.** The coefficient pair and the per-channel amp writes come from this
board's verified AppleALC layout 93 ConfigData and the machine's own Linux HD-audio trace;
the G733ZW fix for the same ALC285 ASUS speaker layout was used as a cross-check.

**Verification.** On macOS Tahoe 26 with OpenCore, all four speakers produce sound after the
fix, and `IOAudioHDATweeterRegs` reads back `coef idx=0x10 val=0x0020`. No other audio device
or codec behaviour on the machine changed.

## References

- This machine's Linux HD-audio verb trace (`hda-trace.txt`).
- The hardware-validated fix for the same ALC285 ASUS speaker layout on the G733ZW.
- The board's own verified AppleALC layout 93 fix (five added verbs, two of them the GPIO
  coefficient above).
