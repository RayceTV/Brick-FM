![Brick FM pixel band](brick-fm.gif)

# Brick FM

Brick FM lets you back up and flash an **M-VAVE FM-1 synthesizer** from a TrimUI Brick or Brick Pro running KNULLI. Browse firmware artwork on the handheld, save a few choices to the SD card over Wi-Fi and switch sounds over USB without bringing a laptop.

**[Get the KNULLI ZIP on GitHub](https://github.com/RayceTV/Brick-FM/releases/latest)** · **[Download on itch.io](https://raycetv.itch.io/brick-fm)** · [Report an issue](https://github.com/RayceTV/Brick-FM/issues) · [FM-1 recovery guide](https://thefirmwarehub.com/tools/rescue/)

Free to download. Donations on itch.io are welcome. No synth firmware is bundled.

| Browse the catalog | Check a release |
| --- | --- |
| ![Firmware artwork in Brick FM](catalog.png) | ![Firmware details in Brick FM](firmware.png) |

## What’s new in 1.6

- **Two catalogs, one list.** Go to **SELECT → Catalog sources → MutantCloud** and press **A**. The included catalog grows from 480 to 720 listings. Auto art checks the index and looks for missing previews in project READMEs.
- **Follow a firmware.** Press **X** on its details page. **SELECT → Firmware updates** compares your downloads, favorites and recorded installs. Daily checks are on by default. Saving newer versions is optional. Flashing always needs your confirmation.
- **Keep track of multiple synths.** Choose a profile under **SELECT → My FM-1s** before flashing. Use **START** on an exact release to record an existing install. Profiles are selected manually.
- **Clean up On Card.** Hold **X** for 1.25 seconds and release. Check the filename, then press **Right → A** to delete that SD copy or **B** to cancel. Tap **X** for USB import.
- **Update Brick FM over Wi-Fi.** After installing 1.6, open **SELECT → Update Brick FM** to check for a signed app update. You can return to the previous version if needed.

## Get started

**Upgrading from 1.5.2?** Close Brick FM and install 1.6 manually once. Merge the folders so your downloads and settings stay in place.

1. Extract the `Brick-FM-1.6-KNULLI.zip` release asset into `SHARE/roms/ports/`. Keep `Brick FM.sh`, `brickfm/` and `images/` side by side.
2. In KNULLI, choose **Start → Game Settings → Update Gamelists**. Open **Ports → Brick FM**.
3. In **Catalog**, press **Start** over Wi-Fi to refresh. Artwork loads while you browse. Use **X** to jump to a letter, **A** for details and **A** again to download a supported release.
4. Press **Y** for **On Card**. To use your own supported `.fwsc` files, copy them to `roms/ports/brickfm/firmware/` or use **X** to import from a mounted USB drive.

## Before flashing

Save your work, charge both devices and connect one normally running FM-1 to the handheld’s USB host port with a data cable. From **On Card**, press **Start → A** to check backup support. Review the device, press **A** to save and wait for **Backup verified**. Follow the restart prompt. Keep a private copy of `SHARE/saves/brickfm/` off the card.

A firmware change can erase presets or prevent startup. Check the maker’s instructions and the release you selected. Keep power and USB connected until the operation ends. If an update fails, avoid repeated flashing and never format a disk presented by the synth.

**Experimental Rescue** uses M-Flasher components. It can attempt a limited restore only in USB download mode with a verified 1.6 USB backup from that same FM-1. It leaves the bootloader and factory data untouched. A restore can overwrite songs and settings. Recovery has been simulated but has not been tested on physical hardware. Older and MIDI backups need desktop M-Flasher.

For a full restore, use [M-Flasher on a computer](https://github.com/jvitkauskas/m-flasher/blob/main/docs/usage.md) with the original unit’s backup. A unit that won’t boot may require a USB_KEY dongle.

## Other KNULLI handhelds

The Brick Pro has completed a physical flash and restart. Other models are experimental. Check the controls first, then try **On Card → Start → A**. **B** cancels from the backup review screen. Detection alone cannot confirm flash compatibility.

For a compatibility report, include your model, KNULLI and Brick FM versions, which controls worked and how far you got. If the app closes at startup, look in `brickfm/launch.log`. Please remove personal details and keep backup files private.

## Credits

A big thank you to [Konsumer](https://github.com/konsumer/mutantcloud) for the Mutant Cloud index and to [u/Kitchen-Owl620](https://www.reddit.com/user/Kitchen-Owl620/) on Reddit for his help with controller remapping.

Independent community project by [RayceTV](https://raycetv.itch.io/). The KNULLI ZIP includes program source and license notices. The app and launcher use GPL-3.0-only. Thanks to John Park and Adafruit for the FM-1 flasher, the M-Flasher contributors and the firmware authors. Catalog data adapted from [The Firmware Hub](https://thefirmwarehub.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with additional projects found through [2bbb’s collection](https://github.com/2bbb/fm1-firmware-collection). Firmware and preview images belong to their creators.
