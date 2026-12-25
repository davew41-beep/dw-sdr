# DW SDR

**A Windows receiver for RTL-SDR USB radios** · Windows 10 and 11 x64 · Receive only

[**Download DW SDR 1.4.15 for Windows (.zip)**](https://github.com/davew41-beep/dw-sdr/releases/download/v1.4.15/DW_SDR_Setup_1.4.15.zip) · [Release notes](https://github.com/davew41-beep/dw-sdr/releases/latest) · [USB setup](#usb-setup)

Watch 1.2 MHz of spectrum at once. Click a peak to listen, or follow the waterfall to see when a signal came on the air. **Snap** centers the receiver on a nearby signal.

![DW SDR showing three signals around 100.100 MHz in wide FM](screenshots/fm.png)

*Broadcast FM at 100.100 MHz. All three screenshots use the built-in Demo Band with simulated signals.*

## Try it in a minute

1. Extract the ZIP and run **DW SDR Setup.exe**. The .NET runtime is included.
2. Open **DW SDR**, check **Demo Band** and press **Start**. No radio is required for this step.
3. Choose **FM 100** or type **100.100** in MHz, select **WFM** and press **Tune**. Click a different peak to hear the tone change.
4. For live reception, press **Stop**, connect your receiver and antenna, clear **Demo Band** and press **Start**. Tune to a local station and check for **DONGLE LIVE**.

## What you can hear

| Mode | Examples | Filter width in kHz |
| --- | --- | --- |
| WFM | Broadcast FM | 200 |
| NFM | NOAA weather, marine VHF, analog amateur repeaters | 8, 12.5, 16 |
| AM | Civil aviation, CB and shortwave broadcasts | 4, 6, 8, 10 |
| USB / LSB | Amateur radio and single-sideband CB | 1.8, 2.4, 3.0 |

| CB channel 19 · 27.185 MHz AM | Weather radio · 162.550 MHz NFM |
| --- | --- |
| [![CB signal with a 6 kHz AM filter](screenshots/cb.png)](screenshots/cb.png) | [![Weather signal with a 12.5 kHz NFM filter](screenshots/weather.png)](screenshots/weather.png) |

Select either image for a full-size view. Actual reception depends on your antenna, tuner, location and local activity. Audio is mono. Version 1.4.15 does not record or decode digital traffic. The ADS-B preset tunes to 1090 MHz without decoding aircraft messages.

## USB setup

Use an **RTL2832U-based RTL-SDR USB receiver** supported by the bundled RTL-SDR library and an antenna for the band you want to hear.

- **Included in DW SDR** — `rtlsdr.dll`, `libusb-1.0.dll` and `libwinpthread-1.dll`. No separate DLL download is needed.
- **Windows USB driver** — If your dongle already works with WinUSB, leave it alone. If Windows sees it as a TV tuner, follow the [RTL-SDR Windows setup guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) to install WinUSB with [Zadig](https://zadig.akeo.ie/). Verify the receiver’s USB ID and select its **Interface 0** before replacing a driver. Leave unrelated devices alone.
- **Tuning range** — The normal dial covers 24–1700 MHz. Entering a frequency below 24 MHz selects **HF Direct**. Its 0.5–30 MHz range requires Q-branch direct sampling hardware such as the RTL-SDR Blog V3. Check your model before relying on HF Direct. Dial limits do not guarantee reception across the full range.

If the display says **DEMO**, you’re hearing the simulator. If the dongle opens but shows **no data**, close other SDR software, check the USB connection and verify the driver.

## Tuning tips

- **Move around the band** — Drag the large digits vertically or roll the wheel over them. Hold Shift while scrolling for 10 kHz steps.
- **Fine tune** — Use the left and right arrow keys for 1 kHz steps. Hold a key to speed up.
- **Adjust reception** — Start with automatic RF gain. Use manual gain for strong local signals and PPM correction for a consistent frequency offset.

