<p align="center"><img src="images/icon.png" width="112" alt="Onload icon"></p>
<h1 align="center">Onload</h1>
<p align="center">Copy camera cards to several drives, check every file, and see when each card is safe to format.</p>
<p align="center"><a href="https://github.com/tuongtong/onload-releases/releases/latest"><b>Download for Mac</b></a> · <a href="README.vi.md">Tiếng Việt</a></p>

![Onload copying two camera cards to two SSDs](images/copy-en.png)

Onload is a Mac app for film crews. It reads a card once and writes to all your drives at the same time. It then reads the copies back from each drive and compares their XXH64 checksums with the card. When enough copies match, the card is marked safe to format.

Developed by Tống Tường.

## Copy cards

![Both cards are verified and safe to format](images/done-en.png)

- Copy several cards to several drives in one run.
- A slow drive writes from a buffer, so the card and the faster drives do not wait for it.
- You choose how many verified copies a card needs before Onload marks it safe to format.
- You can resume a copy after you stop it, unplug a drive or quit the app. Onload keeps the files it has already verified.
- Cascade copies from the first drive to the next one, and still compares checksums with the card.
- Cascade can also run clip by clip, so the next drive starts before the first one is finished. It can alternate cards between drives too.
- Set a speed limit for each drive, or move a waiting card to the front of the queue.
- Existing files are never overwritten. If a different file has the same name, the whole card goes into a new folder, such as `A001_2`.
- Watch progress on a phone on the same Wi-Fi. The page is off by default, view-only and not encrypted, so use it on a network you trust.
- Before you copy, a scan can open each clip and report damaged clips, zero-byte clips and missing Sony sidecars.
- Folder and file names can use the card label, project, date and a counter. You can save the rules as a preset.
- Add your own fields, such as location, and require them before copying starts.
- Onload shows a different icon for CF and SD cards. If it picks the wrong one, right-click the card to change it.
- Step-by-step copy lets you set the shoot day info, proxies, reports and drive eject first, then start once. If you quit partway, Onload continues the next time you open it.
- A macOS notification or a Telegram message can tell you when a copy finishes or fails.

## Clip library

![Clip library with a shoot day tree, thumbnails and clip details](images/library-en.png)

- Clips are grouped by shoot day, camera or sound, and reel. They stay in the list when you unplug a drive.
- Make bins and smart folders. Flag clips, rate them, and log scene, shot and take for many clips at once.
- Add an existing folder to the library without copying it again.
- Import metadata from CSV or ALE. Match separate sound to picture by timecode.
- PDF reports: shoot day summary, clip report, clip table, contact sheet and drive report.
- Export clip lists as ALE, FCPXML, FCP7 XML, EDL and CSV.
- Upload originals or proxies to Google Drive, Frame.io or S3. You connect your own account, and uploads continue after a network drop.
- Share the library between Macs through a shared folder. Onload sends clip information only, never footage.

## Viewer and looks

![Viewer with look and crop controls](images/viewer-en.png)

- Play with J, K and L, step frame by frame, and set in/out points and markers.
- False color, clipping warning, focus peaking and waveform.
- Each clip can have its own look with a CDL and a `.cube` LUT. Compare before and after.
- Color wheels for Offset, Power and Slope, with a vectorscope, parade, waveform and histogram.
- A LUT library with common log conversions and looks. It also lists the LUTs already installed with DaVinci Resolve, Adobe apps and Final Cut Pro.
- Desqueeze, crop and frame guides. View 2 to 4 clips side by side.

## Proxies

- H.264, H.265, ProRes Proxy, LT, 422 and HQ, plus DNxHD and DNxHR as MOV or MXF.
- Apply the look and crop, and export only the in/out range.
- Burn in the clip name, timecode, your own text, a QR code, a logo and a watermark.
- Add matched separate sound to the proxy.
- Proxies keep the clip name and timecode for relinking in your editing software.

## Verify and seal a drive

![A drive with no damaged or missing files](images/verify-en.png)

- Check a backup against its ASC MHL or MHL files. Onload lists files that match, are damaged, are missing, or are not in the MHL.
- Repair a damaged or missing file from another good copy.
- Seal a drive before delivery. Onload writes an ASC MHL for the whole drive so the recipient can check it.
- Each card has a PDF and HTML report that lists every file with its checksum.
- Export MD5, SHA-1, SHA-256, XXH3 or XXH128 checksums for the recipient.

## Automation

- Run your own scripts or call a webhook when a copy starts, finishes or fails.
- Open Onload with a saved setup through `onload://` links, for example from Shortcuts or a Stream Deck.
- Copy, verify and make reports from Terminal with `offload-cli`, which is inside the app.
- The Activity screen shows when each drive was writing, reading back or waiting.

## Install

Onload needs a Mac with Apple silicon and macOS 14 or later. It does not need ffmpeg or any other software.

1. Download the `.dmg` file from the [latest release](https://github.com/tuongtong/onload-releases/releases/latest).
2. Open it and drag Onload into Applications.
3. Open Onload. Apple has not notarized the app, so macOS may block it the first time. If it does, open **System Settings**, go to **Privacy & Security**, and click **Open Anyway**.
4. Enter your key. Onload shows a machine code. Send it to Tống Tường to get a key for that Mac.
5. On first launch, Onload lists any permissions it still needs. You can return to this list in Settings.

Onload checks for a new version each time you open it. The app is in English and Vietnamese.

## Limits

- Proxies from MXF files need Apple's free [Pro Video Formats](https://support.apple.com/106396) package.
- Onload copies and verifies RAW files from ARRI and RED cameras, but it cannot show them or make proxies from them.
- Viewing BRAW and making proxies from it needs Blackmagic RAW or DaVinci Resolve installed.
- Looks only affect viewing and proxies. Original files stay as they are.
- The clip library reads camera metadata from Sony files. Other cameras show less information.

## Report a bug

In Onload, choose **Help**, then **Report a bug…**. You can also [open an issue](https://github.com/tuongtong/onload-releases/issues).

The footage in these screenshots is generated sample video.

## Licenses

Onload includes a reduced build of FFmpeg 8.1.2 for DNxHD and DNxHR, under LGPL 2.1. The FFmpeg source and the build script are attached to the release.
