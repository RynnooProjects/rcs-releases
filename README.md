# RCS — Rynnoo's Controller Software

The PC app and firmware updates for the RCS N64 controller switcher and remapper.

## Get the app

[Download RCS for Windows (RCS_Windows.zip)](https://github.com/Rynnoo/rcs-releases/releases/latest/download/RCS_Windows.zip). Unzip the whole folder and run `RCS.exe`, keeping the `skins` folder next to it. Windows may say it protected your PC because the app isn't signed: click **More info**, then **Run anyway**.

## Firmware updates

You don't need to download anything from here by hand. Open **RCS** and go to the **Updates** page: it checks this page, shows what's new, and installs the right file for your build. A green dot on **Updates** means a new version is out.

[See the latest release](https://github.com/Rynnoo/rcs-releases/releases/latest)

Flashing by hand (first install, or if the app can't reach your board): unplug the switcher from the N64, open the lid, hold the board's BOOTSEL button while plugging in its USB, and copy the matching `.uf2` from the release to the drive that appears.
