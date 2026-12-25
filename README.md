# AUDIO LAB

**Professional audio tools for your browser.** One HTML file, no install, no account, no ads, no tracking. Everything runs on your own device.

**Open it: https://mikeiem.github.io/Audio-Lab/**

## Features

| Tool | What it does |
|---|---|
| **Audio Analyzer** | Live spectrum and scrolling spectrogram, FFT size 256 to 32768, peak hold and peak labels, dominant frequency and nearest note, linear or logarithmic scale |
| **Oscilloscope** | Triggered, dual-trace, XY and persistence modes, time cursors, auto set, peak-to-peak, RMS, frequency and period readings |
| **Signal Generator** | Sine, square, triangle, sawtooth, white, pink and brown noise, 1 Hz to 20 kHz, sweeps, AM and FM, left / right / stereo / inverted, favorites |
| **Music Visualizer** | Seven styles, seven color themes, full screen |
| **Audio Meters** | VU needles, LED and stereo meters, sample peak, estimated true peak, RMS, crest factor, clip counter |
| **Stereo & Phase** | Goniometer, XY plot, correlation, balance, width, mono compatibility |
| **Voice Recorder** | Records your microphone as WAV with a live waveform, pause, playback, rename, save, share on phones, and a warning when the mic is silent, too quiet or clipping |
| **File Player** | Plays local files, waveform overview, clipping scan, speed, loop, file details |
| **Effects Lab** | 9-band EQ, high-pass, low-pass, band-pass, notch, distortion, compressor, delay, reverb, pan, live response curve, save a file or recording with the effects applied |
| **Speaker Test** | Sweeps, single tones, left / right check, in-phase and out-of-phase noise |
| **Hearing Range** | Informal upper-limit finder and frequency quiz. Not a medical test |
| **Utilities** | Tuner, metronome, note / wavelength / decibel converters, latency, sample rate and bit depth, clipping detector |
| **Presets** | Save, rename, delete, export and import as JSON |

There is a built-in demo track, so you can try everything without a file or a microphone. Press `?` for keyboard shortcuts and `Esc` to stop all sound.

**Privacy:** the microphone is only requested when you press Microphone or Record, and is released when you leave a page that uses it. A recording in progress keeps going until you stop it, with a red button on screen the whole time. Nothing is recorded unless you press Record, and nothing is ever uploaded. Settings, presets and recordings stay in your browser on your device.

**Safety:** test tones can damage speakers and hearing. Start quiet. The app warns before a loud tone starts.

## Browser requirements

- A current version of Chrome, Edge, Safari or Firefox, on Windows, Mac, iPad, iPhone or Android
- JavaScript and the Web Audio API. AudioWorklet is used when available, with a simpler fallback when it isn't
- HTTPS or `localhost` for the microphone. GitHub Pages provides HTTPS

## Deployment

It is one file with no build step.

**GitHub Pages**

1. Put `index.html` and `README.md` in the root of a repository.
2. Open **Settings › Pages**, choose **Deploy from a branch**, then the `main` branch and the `/ (root)` folder.
3. After a minute or two it is live at `https://<your-name>.github.io/<repository>/`.

**On your computer:** double-click `index.html`. If your browser refuses the microphone on a local file, run `python -m http.server` in the folder and open `http://localhost:8000`.

After the page has loaded it makes no network requests, so it keeps working offline. Reloading it needs a connection, unless you use a local copy.

## Known browser limitations

- **Room loudness (dB SPL) and real voltage** can't be measured without calibrated hardware. Levels are digital (dBFS) and the oscilloscope shows normalized amplitude.
- **System audio** works only in Chrome and Edge on a computer. You must tick "Share audio" each time, and on a Mac it may be limited to a browser tab.
- **Choosing the output device** works only in Chrome and Edge. Other browsers use the system output.
- **Microphones:** phones and Bluetooth headsets may filter the sound or lower the sample rate, even with processing turned off.
- **Remote Desktop:** the microphone of the computer in front of you is only available if the remote connection shares it. It is simpler to open the page on that computer.
- **Voice recordings** are WAV files of up to 60 minutes, 30 on phones and tablets, and half that in stereo. Browsers can't make MP3 files by themselves. Save the ones you want to keep: clearing site data removes them, and Safari may clear them after a week without a visit. On phones, keep the page open, because switching apps or locking the screen can stop the microphone.
- **True peak** is an estimate (4× oversampling, ITU-R BS.1770 filter), not a certified measurement.
- **Latency** figures come from the browser and are estimates. The loopback test is good to about ±10 ms and includes the time through the air.
- **File formats** depend on the browser. MP3, WAV and AAC/M4A are the safest. Apple Lossless generally plays only in Safari, and Ogg or Opus need a recent Safari.
- **Bit depth** is shown only for WAV, AIFF, FLAC and Apple Lossless. MP3, AAC, Ogg and Opus don't have one.
- **FFT window:** browsers always use a Blackman window. A tone that falls between two bins can read slightly low, and larger FFT sizes react more slowly.
- **iPhone:** full screen fills the page but can't hide Safari's bars. Sound stops if another app takes over the audio.
- **Background tabs:** displays pause while the page is hidden. Sound keeps playing on computers, but phones may stop it.
- **Private browsing** may discard settings and presets. Export them to keep a copy.
