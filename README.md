# IOAudioHDATweeterRegs

A four-speaker (tweeter + bass) fix for **IOAudioHDA** on the **ASUS ROG Zephyrus M16 (2022), GU603ZM**, whose Realtek ALC285 (`0x10ec0285`, subsystem `0x10431c62`) leaves the tweeters silent because the generic HDA parser never enables the external tweeter amplifier.

The fix is gated to that exact vendor/subsystem ID. It adds no codec ID, no `alcid`, no `layout-id`, and no extra audio device. Other machines are unaffected.

## Files in this repository

| File | What it is |
| :--- | :--- |
| `IOAudioHDA-1.0.13-cn-default-source.zip` | Full, buildable IOAudioHDA 1.0.13 source tree: the ALC285 four-speaker fix plus Simplified-Chinese device names by default. Double-click `build.tool` to rebuild the kext. |
| `ALC285-GU603ZM-NOTE.md` | Short English technical note: problem, root cause, the fix, verification, and a section for the upstream maintainer. |

## Device names in Chinese

This build names the outputs and inputs in **Simplified Chinese** by default (`内建扬声器`,
`内建麦克风`, ...), so the Sound settings show Chinese without touching the boot arguments.
The Chinese words were already built into the driver — only the default language was English.
The `iahda-lang=xx` boot argument still overrides it (`iahda-lang=en` restores English).

## The fix in one line

On vendor widget `0x20`, write `SET_COEF_INDEX 0x10` then `SET_PROC_COEF 0x20` — the GPIO coefficient that switches on the tweeter amp — replayed when the speaker stream starts, with bass pin `0x17` and amp gate `0x1e` handled alongside tweeter pin `0x14`.

## How to verify

```sh
kmutil showloaded | grep IOAudioHDA
ioreg -a -l -r -c IOAudioHDAController | grep -iE 'TweeterRegs|TweeterGate|SpeakerPartner|SpeakerPath'
```

Healthy read-back:

```
0x14 ctl=0x40 eapd=0x02 amp=0x00; 0x17 ctl=0x40 amp=0x00; 0x1e ctl=0x40; coef idx=0x10 val=0x0020
```

`coef idx=0x10 val=0x0020` confirms the amp-enable coefficient reached the hardware. All four speakers then produce sound (24-bit / 48 kHz on the analog outputs).

Full detail is in `ALC285-GU603ZM-NOTE.md`.
