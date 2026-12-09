# ATAK Imagery

ATAK Imagery helps prepare an Android device for offline use. It combines two desktop
programs: **ATAK Device Installer** installs ATAK and TAK-UV-CORE, and **ATAK Imagery
Downloader** downloads map data and transfers imagery, elevation, plugins, and import
files to the phone over USB.

The tools automate the downloads, ADB installs, and file transfers. They are **not fully
unattended or zero-touch**: Android requires you to approve USB debugging and complete
ATAK's first-run permissions, and the wizards ask you to confirm choices and some
on-device plugin prompts.

## Windows 11

Download and run [ATAKSetup-v1.3.58.exe](https://github.com/Opzet/atak-imagery/releases/latest/download/ATAKSetup-v1.3.58.exe)
to install the desktop programs. The installer creates launchers for **ATAK Device
Installer** and **ATAK Imagery Downloader**.

## Before connecting your phone

- Use ATAK 5.6 or newer. The Device Installer checks the ATAK build version.
- On the phone, enable **Developer options** and **USB debugging**.
- Connect the phone with a data-capable USB cable, unlock it, and select **File Transfer**
  as the USB mode.
- When Android asks whether to allow USB debugging from this computer, approve it. Keep
  the phone unlocked during installation and transfers.
- Keep an internet connection available so the tools can retrieve APKs, plugins, map
  tiles, and elevation data.

## Install ATAK and TAK-UV-CORE

1. Start **ATAK Device Installer**, connect the phone, then choose what to install:
   **ATAK + TAK-UV-CORE**, **ATAK only**, or **TAK-UV-CORE only**.
2. The installer downloads the configured ATAK APK and installs it over USB. It then
   pushes any bundled map-source XML files and KML/KMZ/ZIP import files.
3. If ATAK was installed, complete its first-run setup on the phone. This includes the
   EULA, Android permissions (including location and file access), and ATAK's device
   setup screens. Follow the installer prompts and leave ATAK open.
4. If selected, the installer downloads the TAK-UV-CORE APK for the ATAK version and
   installs it. Approve the plugin installation prompt on the phone, then finish the
   wizard and restart ATAK as prompted.

The installer does not start the imagery download automatically. Exit it and start
**ATAK Imagery Downloader** separately.

## Download and transfer maps and add-ons

1. In **ATAK Imagery Downloader**, choose **Download and install maps**, **Refresh plugins
   and add-ons**, or both.
2. For maps, select a complete state or a radius, choose the map zoom levels, and select
   an output folder. The downloader fetches imagery tiles to the computer; existing
   tiles are reused on later runs. It also prepares the relevant elevation (DTED) data
   when available and checks the phone for elevation data it already has.
3. With the phone connected and authorized for ADB, the downloader transfers the
   generated ATAK SQLite map database and DTED archive to the phone. It also transfers
   configured map-source XML and import files. XML map sources go into ATAK's map-source
   folder; KML/KMZ/ZIP overlays go into the phone's Download folder for import in ATAK.
4. For plugin refresh, review the plugin list. Missing plugins are selected for
   installation by default; you can choose plugins to remove as well. The downloader
   retrieves selected add-on plugin APKs from the configured release and installs them
   over ADB. Installed plugins may still need to be enabled from ATAK's **Plugins**
   screen. Import overlays from ATAK using **Import**.
5. If the build includes password-protected import files, enter their password when
   prompted. The downloader skips import files that are already present on the phone.

The downloader can install map and plugin add-ons even if you skip the imagery download.
Keep the phone connected when the wizard asks for it. If ADB loses authorization or a
transfer fails, unlock the phone, approve the USB debugging prompt, reconnect, and retry
the relevant step.

## What is transferred

- **ATAK and TAK-UV-CORE:** installed by the Device Installer using configured APK
  sources; TAK-UV-CORE is selected to match the ATAK version.
- **Imagery:** downloaded to the computer for the selected area and zoom levels, then
  packaged as an ATAK-compatible SQLite map database and transferred to the phone.
- **Elevation:** relevant DTED state data is prepared and transferred when available;
  data already on the device is not downloaded again.
- **Plugins and map sources:** configured add-on APKs and XML map-source files are
  transferred/installed through ADB.
- **Overlays and import packages:** KML, KMZ, and ZIP files are copied to the phone for
  manual import in ATAK. Password-protected import assets require the password at
  download time.

The device installer offers ATAK and TAK-UV-CORE only. Other add-on plugins and imagery
are handled by the separate downloader.
