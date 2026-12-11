<p align="center">
  <img src="docs/icon.png" width="112" alt="Singularity icon">
</p>

<h1 align="center">Singularity</h1>
<p align="center"><b>Zero-Bloat Thermal Control</b> · CPU/GPU temperatures and motherboard fan control for Windows</p>

<p align="center">
  <a href="https://github.com/ItsBlankSpace/Singularity/releases/latest"><b>Download the latest version</b></a>
</p>

![Singularity main window](docs/main.png)

## What it does

- **Live temperatures** for your CPU and GPU, with a 60-second chart.
- **Fan control** for the fans plugged into your motherboard:
  - **Auto** leaves the fan to your BIOS.
  - **Fixed** holds it at a speed you choose.
  - **Curve** follows the CPU, the GPU, whichever is hotter, or a motherboard sensor, along a curve you drag into shape.
- **Profiles:** Quiet, Balanced and Performance, each with its own fan settings, switchable from the tray.
- **Fan names and calibration:** rename your fans, and let Singularity find the lowest speed each one keeps spinning at.
- **All temperatures:** every sensor Singularity finds, including motherboard and NVMe drives.
- **Advanced mode** (optional): graphics card fan control (experimental), fan groups, a lower or zero minimum speed for fans that can handle it, per-fan reaction speed, curves with up to 8 points and any sensor as their source, and adjustable emergency limits.
- **English and Spanish**, following Windows' language.
- **Restore Auto** hands every fan back to the BIOS with one click.
- **Tray icon** showing the current temperature, colored when things get hot.
- **Starts with Windows** in the tray, without a UAC prompt each time.
- **Update notice:** once a day, Singularity asks GitHub whether a newer version exists and tells you if so. It sends nothing about you or your PC, and you can turn it off in the menu.
- **Small and quiet:** no ads, no accounts, no telemetry, no background services.

![Fan curve editor](docs/curve.png)

![Advanced settings](docs/advanced.png)

## Safety

- When Singularity closes or is uninstalled, the fans go back to BIOS control. If it's ever killed abruptly, it hands them back the next time it starts.
- A controlled fan never goes below 20 %, or below its calibrated minimum, unless you choose a lower minimum in advanced mode.
- If the CPU reaches **90 °C** (adjustable in advanced mode), every fan Singularity controls goes to 100 % until it drops 5 °C.
- If a temperature sensor stops responding, or the board refuses a speed change, the affected fans go back to the BIOS.
- GPU fans are only shown unless you turn on graphics card fan control in advanced mode. While it's on, the GPU temperature has its own emergency limit (85 °C), and the fan goes back to the driver when Singularity closes.

## Requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit.
- A motherboard whose fan controller is supported by [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor). Most boards from ASRock, ASUS, Gigabyte and MSI are; some laptops and prebuilt PCs lock their fans.
- Administrator rights. Reading the fan controller needs them.

The installer downloads anything missing from its official source:
- [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0), about 60 MB, installed silently.
- [PawnIO](https://github.com/namazso/PawnIO.Setup), the signed driver Singularity uses to talk to the fan controller. Its own installer opens so you can accept its terms.

## Installing

1. Download `Singularity-Setup-x.y.z.exe` from [Releases](https://github.com/ItsBlankSpace/Singularity/releases/latest).
2. Run it. The installer isn't code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Pick whether Singularity starts with Windows, and you're done.

To uninstall, use **Settings → Apps**. The fans go back to the BIOS, and you're asked whether to keep your fan settings.

## Problems or ideas

Open the Singularity menu (the **⋯** button, or right-click the tray icon) and choose **Report a problem…**. It copies a diagnostics report and opens a new [issue](https://github.com/ItsBlankSpace/Singularity/issues) on GitHub: paste the report with Ctrl+V and describe what happened.

The report lists Singularity's version, Windows' version, the hardware and sensors Singularity found, your fans' settings and recent errors. It doesn't include your name, your PC's name or your files, and nothing is sent until you post the issue yourself.

## License

Singularity is free to download and use, but it isn't open source. See [LICENSE](LICENSE). It uses open-source libraries under their own licenses; the list is installed with the app as `THIRD-PARTY-NOTICES.txt`.

Changing fan speeds is at your own risk. Singularity comes with no warranty.
