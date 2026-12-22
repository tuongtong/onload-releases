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
- Before you copy, a scan can open each clip and report damaged clips, zero-byte clips and missing Sony sidecars.
- Folder and file names can use the card label, project, date and a counter. You can save the rules as a preset.
- Onload shows a different icon for CF and SD cards. If it picks the wrong one, right-click the card to change it.
- A macOS notification or a Telegram message can tell you when a copy finishes or fails.

## Clip library

![Clip library with thumbnails, drives, reels and timecode](images/library-en.png)

- Every copied clip is listed with its thumbnail, reel, timecode and the drives that hold it. Clips stay in the list when you unplug a drive.
- Flag clips, rate them, and log scene, shot and take for many clips at once.
- Export a client report with thumbnails as a PDF, or a clip list as ALE, FCPXML or CSV.

## Proxies and LUTs

![Proxy export with a LUT preview](images/proxy-en.png)

- Export proxies in H.264, H.265 or ProRes Proxy, at 720p, 1080p or the original size.
- Apply a 3D `.cube` LUT and see a preview frame before you export.
- Burn in the clip name and timecode.
- Proxies keep the clip name, timecode and audio channels for relinking in your editing software.

## Verify and seal a drive

![A drive with no damaged or missing files](images/verify-en.png)

- Check a backup against its ASC MHL or MHL files. Onload lists files that match, are damaged, are missing, or are not in the MHL.
- Repair a damaged or missing file from another good copy.
- Seal a drive before delivery. Onload writes an ASC MHL for the whole drive so the recipient can check it.
- Each card has a PDF and HTML report that lists every file with its checksum.

## Install

Onload needs a Mac with Apple silicon and macOS 14 or later. It does not need ffmpeg or any other software.

1. Download the `.dmg` file from the [latest release](https://github.com/tuongtong/onload-releases/releases/latest).
2. Open it and drag Onload into Applications.
3. Open Onload. Apple has not notarized the app, so macOS may block it the first time. If it does, open **System Settings**, go to **Privacy & Security**, and click **Open Anyway**.
4. On first launch, Onload lists any permissions it still needs. You can return to this list in Settings.

Onload checks for a new version each time you open it. The app is in English and Vietnamese.

## Limits

- Proxies from MXF files need Apple's free [Pro Video Formats](https://support.apple.com/106396) package.
- Onload copies and verifies RAW files from ARRI, RED and Blackmagic cameras, but it cannot make proxies from them.
- The clip library reads camera metadata from Sony files. Other cameras show less information.

## Report a bug

In Onload, choose **Help**, then **Report a bug…**. You can also [open an issue](https://github.com/tuongtong/onload-releases/issues).

The footage in these screenshots is generated sample video.
