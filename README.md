# VIVOTEK VS8801 — Custom DVR Firmware

**Release:** `0406CFW_3`  
**Internal firmware version:** `0406CFW_3`  
**Base:** VIVOTEK `0300c2_5`  
**supported Hardware:** `VIVOTEK VS8801`

Unofficial custom firmware for the eight-channel VIVOTEK VS8801 analog video server. Designed to extend the useful life of legacy CCTV hardware with a classic, browser-based DVR/VMS interface, contemporary browser usability and retained RTSP/ONVIF services. The original hardware and embedded operating system are retained. This is not a security modernization or an **official** VIVOTEK release.


## Live view and recording

- Classic DVR layout, single-channel, Quad 1–4, Quad 5–8 and eight-channel views.
- Native MJPEG streaming in compatible configurations, up to four concurrent streams. Other channels and H.264 use refreshed JPEG snapshots; browser-native H.264 live playback is not implemented.
- Encoder target rates: 5, 10, 15, 20 and 25 FPS. Default selection: 25 FPS. Actual performance depends on encoder settings and hardware. Apply FPS writes to visible channels only, after confirmation and recording status checks.
- Per-channel manual start/stop, recorder-derived recording indicators, JPEG snapshot downloads and native OSD camera name/date/time controls.
- Experimental video-only H.264/MP4 recording through the original recorder FIFO. 3GP is not offered as an output or playback format. Only MP4 files with recognized MP4 brands appear in the archive. Native output must still be verified.
- SD recording modes per channel: Off, Motion (stop/overwrite), Continuous (stop/overwrite). Mode settings are saved on the device, with continuous-mode startup requested when writable SD storage is available. The mode is not merely a browser preference.
- Motion detection: three rectangular regions per channel, drawn on the camera snapshot; sensitivity and minimum object size sliders, with advanced numerical coordinates available. Motion clips are configured for 20 seconds per trigger. Native event execution and motion recording are experimental.

## Playback

The archive automatically selects the latest available recording date on entry, or today's date when empty. A calendar date picker, channel selector and recording type selector allow navigation. Motion recordings stored by the motion-triggered path are marked separately and counted for the selected date. This is not a motion-event index for continuous recordings.

The HTML5 player offers play/pause, stop, skip controls, playback speed and downloads. Playback depends on valid finalized MP4 files and browser support.

## Device settings

Settings are grouped by System, Camera, Recording & events, Network and Maintenance. Forms display descriptive choices for recognized enumerations (for example Enabled/Disabled instead of 0/1) while preserving the original native parameter values. Unsupported device parameters are disabled. The motion editor includes a preview and editable detection rectangles. System log display uses the native log endpoint.

The independent interface uses the original authenticated parameter APIs. Some advanced original configuration workflows are not reproduced, including full user management, individual IP rules, all event/server configuration and specialized PTZ controls.

## SD storage

- SD card status, capacity and free/used space, near-full/full warnings.
- Stop recording or request cyclic overwrite.
- Experimental insertion/removal detection; stop recording before removing a card.
- FAT32 format action under Storage / recording and accessible from Maintenance. Formatting permanently erases the SD partition and requires explicit confirmation. This beta only formats a verified mounted FAT SD partition; raw/unmounted cards are not supported by this workflow. Active recordings, enabled automatic profiles, unknown recorder status and busy media are intended to block formatting.

### SD card compatibility

An 8 GB card has been detected on a physical VS8801 running an earlier CFW. Recommended trial range: 8–32 GB SDHC High Endurance, Class 10, FAT32. The 32 GB maximum is a recommendation, not a verified device limit; SDXC (64 GB and above) is unverified. Use a blank test card.

**USB mass storage is disabled and unsupported.** USB sticks, disks and SSDs cannot be recording destinations.

## Languages

English is the default. The interface offers the following nine languages; newer labels and device messages may fall back to English.

| Language | Locale |
|---|---|
| English (default) | `en` |
| Deutsch | `de` |
| Español | `es` |
| Français | `fr` |
| Italiano | `it` |
| 日本語 | `ja` |
| Português | `pt` |
| 简体中文 | `zh-Hans` |
| 繁體中文 | `zh-Hant` |

## Hardware and compatibility

The VS8801 is a standard-definition analog PAL/NTSC composite video encoder (PAL D1 720 × 576; NTSC D1 720 × 480). It does not gain native AHD, HD-TVI, HD-CVI, 720p or 1080p input support through software. The existing RTSP/ONVIF implementation remains available for external VMS/NVR clients; current third-party interoperability is not certified or physically tested. Modern browser support applies to the new interface, MJPEG and compatible MP4 playback, not all original plugins or modern TLS capabilities. Keep this legacy device on an isolated trusted network.

## Screenshots

*All screenshots are real Chromium captures using simulated device data, not physical video recordings.*

### Live view 8CH with OSD

![Configuration](screenshots/live-view-8ch.png)

### Configuration
![Configuration](screenshots/config.png)

### Motion detection
![Motion detection](screenshots/motion.png)

### Playback
![Playback](screenshots/playback.png)

### Storage and automatic recording
![Storage](screenshots/storage.png)

### SHA-256

```text
a2988f535a0dd825ad285a3f6bf0bf5d88e1a2d9982861e658aba10139308630
```

```powershell
Get-FileHash .\VS8801-VVTK-0406CFW_3.flash.pkg -Algorithm SHA256
```

## Installation and first test

1. Back up the configuration, check a working recovery method and verify the SHA-256. Only install on a VS8801.
2. Use the normal authenticated firmware upgrade page. Do not bypass validation, disconnect power, or reset the device during the upgrade. The original installer may still rewrite bootloader/recovery partitions even though their contents are unchanged.
3. After successful restart, clear browser cache (Ctrl+F5). Confirm the header says `0415CFW_BETA` and native firmware reports `0415CFW_2`.
4. Test with one known-good CVBS camera and a blank FAT32 SDHC card. Disable automatic modes and stop recording before testing formatting. Confirm capacity is detected again afterwards.
5. Set the test channel to H.264 before recording. Start a manual recording; wait for recorder-derived status. Stop and verify a finalized MP4 opens, downloads and contains the correct channel and OSD.
6. Configure a detection region and verify a real movement creates a separately marked clip. Enable the desired automatic profile, reboot, and confirm the setting and actual recording state. Do not assume a stored profile proves video is being written.
7. If recording is not confirmed, inspect Configuration → Encoder diagnostics and System log. Report the exact message and channel with the firmware version. Do not share administrator credentials or private camera footage in issues.

## Legal notice

Unofficial, independent project by [lx-dxb](https://github.com/lx-dxb). Not affiliated with or endorsed by VIVOTEK. Original proprietary firmware components and trademarks remain the property of their respective owners.
the original firmware is not relicensed by this project.

