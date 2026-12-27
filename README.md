# Haramain Mixer

**A Masjidil Haram-inspired mosque audio simulator for the Yamaha MG10X**

[Open the simulator](https://haramain-mixer.hyrole.workers.dev/) · [MYDS design reference](https://design.digital.gov.my/)

Haramain Mixer is an interactive, browser-based training tool developed by Hyrole to help imams, bilals, mosque committees and audio operators experiment with vocal clarity, equalisation, compression and reverberation before adjusting a physical sound system.

The aim is a warm, dignified and spacious sound inspired by the recitation heard at Masjidil Haram: clear words, controlled low frequencies, natural vocal dynamics and a gentle hall ambience. For outdoor azan, intelligibility takes priority over reverberation.

> This is an independent simulation, not an official Yamaha or Haramain audio product. The presets are suggested starting points, not the actual mixer settings used at Masjidil Haram.

## Reference mosque setup

The project was developed around a mosque of approximately **4,000 sq ft**, with two indoor and two outdoor speakers.

| Mixer input | Intended use | Listening zone |
| --- | --- | --- |
| CH 1 | Imam / solat / Quran recitation | Indoor |
| CH 2 | Bilal / azan | Outdoor |
| CH 3 | Additional azan input | Outdoor |
| CH 4 | Spare microphone | General |
| CH 5/6, 7/8, 9/10 | Stereo line sources | General |

The channels above represent the intended use within the simulator, not confirmed physical speaker wiring. The Yamaha MG10X has input strips and a shared stereo effects bus; it does not provide three independent speaker outputs simply because three input channels are selected.

## Quick start

1. Open [Haramain Mixer](https://haramain-mixer.hyrole.workers.dev/) on your phone or computer, preferably in a modern browser with Web Audio support.
2. Choose **BM / EN** and light or dark mode.
3. Select **Solat (Solah)**, **Azan (Adhan)** or **Azan + FX**.
4. Select the offline synthetic sound check or load your own authorized recording of Quran recitation or azan. Use a clean recording without excessive existing reverb for the best comparison.
5. Select the appropriate input channel and press **Play sound**. Start at low phone media volume.
6. Drag the rotary controls vertically or adjust their sliders. Use the waveform and output meter to monitor the result.
7. Toggle **A/B** to compare the sound with and without the simulated EQ, compression, noise filters and effects. Gain, pan and output level remain active in both modes.
8. Use **Export settings** or **Copy settings** to record the preferred configuration for discussion with your mosque audio operator.

The audio is processed in the browser. Local audio files are decoded on the device and are not uploaded by the simulator. The offline sound check is a synthetic vowel signal, not actual Quran recitation or azan. Links to recording searches are available in the application.

## Recommended channel settings

These are nominal clock-face positions represented by the simulator's knob travel. Use the 12 o'clock position as the neutral reference for EQ and PAN.

| Control | CH 1 — Solat | CH 2 — Azan | CH 3 — Azan |
| --- | --- | --- | --- |
| GAIN | 11 o'clock* | 10 o'clock* | 10 o'clock* |
| COMP | 9 o'clock | 9:30 | Not available |
| HIGH (10 kHz) | 12:30 | 12 o'clock | 12 o'clock |
| MID (2.5 kHz) | 12 o'clock | 12:30 | 12:30 |
| LOW (100 Hz) | 11 o'clock | 10 o'clock | 10 o'clock |
| FX SEND | 9:30 | Minimum | Minimum |
| PAN | Centre in simulator** | Centre in simulator** | Centre in simulator** |
| LEVEL | 12 o'clock* | 12 o'clock* | 12 o'clock* |
| PAD | OFF | OFF | OFF |
| HPF | ON | ON | ON |

\* Starting positions only. Actual gain and level depend on microphone sensitivity, amplifier gain, speaker efficiency and room acoustics.

\** Preserve the existing physical PAN and FX SEND settings until the amplifier routing has been verified. Never assume an input channel is an independent speaker zone.

### SPX-style effects and master settings

| Control | Solat | Azan | Azan + FX |
| --- | --- | --- | --- |
| PROGRAM | 01 REV HALL 1 | 01 REV HALL 1 (inactive) | 01 REV HALL 1 |
| FX ON | ON | OFF | ON |
| PARAMETER | 10 o'clock | 10 o'clock (inactive) | 9 o'clock |
| FX RTN LEVEL | 10 o'clock | 10 o'clock (inactive) | 8 o'clock |
| Active azan channel FX SEND | Minimum | Minimum | 8:30 |
| STEREO LEVEL | 12 o'clock* | 12 o'clock* | 12 o'clock* |
| MONITOR LEVEL | 12 o'clock* | 12 o'clock* | 12 o'clock* |

**FX SEND** determines how much of the individual channel enters the effects processor. **FX RTN LEVEL** controls how much processed sound returns to the mix. **STEREO LEVEL** controls the combined output level. **PARAMETER** changes the simulated reverberation duration or delay timing, depending on the selected program. The effects processor is shared.

When FX ON is disabled, the simulated internal reverb is not returned to the mix. On real hardware, an external FX SEND connection may still carry a signal, so check wiring before changing that control.

## How to achieve a Haramain-inspired sound

### 1. Solat and Quran recitation (indoor)

- Select **Solat**, CH 1 and the indoor zone.
- Load a dry Quran recitation or a recording of your imam.
- Start with the recommended EQ: slightly reduce bass, keep the midrange natural and apply a small high-frequency lift.
- Enable REV HALL 1 and gradually adjust FX SEND, PARAMETER and FX RTN until a gentle tail is audible after each phrase.
- Compare with the dry A/B mode. If syllables or verses overlap, reduce reverb duration or return level.
- Aim for clear recitation, not the longest echo. If the actual hall is already reflective, use less artificial reverb or none.

### 2. Azan (outdoor)

- Select **Azan**, CH 2 or CH 3 and the outdoor zone.
- Load a clean recording of the bilal.
- Start with FX OFF, less bass and a small increase in midrange presence.
- Use **Azan + FX** only if a little ambience improves the sound without obscuring words.
- Keep volume comfortable and avoid clipping, harshness or feedback. Outdoor sound levels must comply with applicable local requirements.

### 3. Reduce noise before adding ambience

| Digital processing | Solat | Azan / Azan + FX |
| --- | --- | --- |
| Simulated HPF cutoff (when enabled) | 90 Hz | 110 Hz |
| Electrical hum filter | 50 / 100 Hz | 50 / 100 Hz |
| Hiss low-pass cutoff | 10 kHz | 8.5 kHz |
| Soft noise gate threshold | -49 dBFS | -46 dBFS |
| Output dynamics limiter | Enabled | Enabled |

These filters are **software simulation features**; the physical MG10X HPF switch has a fixed cutoff and the mixer does not have equivalent adjustable hum and noise-gate controls.

Use the hum filter if electrical buzzing is audible. Lower the hiss cutoff gradually if the voice sounds noisy, but avoid losing consonant detail. Raise the gate threshold cautiously to attenuate quiet background sounds; lower it or disable the gate if soft recitation is affected. Noise reduction cannot fully remove competing voices, room noise or distortion already recorded into a file.

## Fine-tuning and troubleshooting

| Symptom | Try this |
| --- | --- |
| Boomy or muddy voice | Reduce LOW EQ; enable HPF |
| Muffled words | Increase MID slightly; reduce reverb |
| Sharp or harsh consonants | Reduce HIGH EQ or adjust hiss cutoff |
| Excessive echo | Reduce FX SEND, FX RTN or PARAMETER |
| Quiet syllables disappear | Lower noise-gate threshold or disable gate |
| Red peaks / distorted output | Reduce gain and channel or master level |
| Physical microphone feedback | Lower amplification and FX; check microphone and speaker placement |
| No sound in simulator | Press Play, check phone media volume, selected input, zone, channel LEVEL and output level |

## Transferring settings to the real mosque

Before making changes, photograph or record the current mixer and amplifier settings. Confirm microphone type, input routing, amplifier connections and speaker coverage. Do not turn on shared phantom power unless the connected equipment requires it and is compatible.

Test at low volume outside prayer times. Adjust gain using normal and louder recitation while watching the physical peak indicators. Listen from the front, middle and rear of the prayer hall and at appropriate outdoor listening points. Keep the imam's microphone away from direct speaker coverage. A phone speaker cannot reproduce actual hall acoustics, outdoor horn dispersion or feedback conditions.

## Application features

- Seven Yamaha-inspired channel strips with interactive rotary knobs and channel focus mode.
- Solat, Azan and Azan + FX presets; simulated indoor/outdoor monitoring.
- Hall, room, stage, plate, delay and vocal echo effects.
- Real-time Web Audio processing, waveform, output meter, playback seeking and A/B comparison.
- Adjustable hum filtering, hiss reduction, soft noise gate and output peak control.
- Local audio-file playback and JSON settings export.
- Bahasa Melayu / English interface, light/dark themes and mobile-responsive design inspired by MYDS.

## Running and deployment

Open `public/index.html` locally in a modern browser, or use the hosted application. Internet access is needed for external fonts and recording-search links; the synthetic test and locally loaded audio can run without them.

For Cloudflare Workers, connect this repository and its `main` branch, then deploy using:

```sh
npx wrangler deploy
```

The existing `wrangler.jsonc` serves the `public` directory as static assets. No changes to audio settings or the deployment configuration are needed to use this guide.

---

**Haramain Mixer — oleh Hyrole**

Designed to help mosque operators learn, listen, compare and tune with clarity and restraint.
