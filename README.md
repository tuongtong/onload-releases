# Onload

**Fast, checksum-verified camera card offloading for macOS** — built natively for Apple Silicon by **Space Gray Production**.

> **Latest Release:** [**Onload 0.2.5**](https://github.com/tuongtong/onload-releases/releases/latest) (`Onload-0.2.5.dmg` for new installs · `Onload-0.2.5.zip` for in-app auto-updates)  
> **Requirements:** Apple Silicon Mac (`M1 / M2 / M3 / M4`) · **macOS 14 Sonoma** or later

---

## Key Features (v0.2.5)

| Feature | What it does |
| --- | --- |
| **Full-Speed Multi-Destination Offload** | Reads each camera card once and writes simultaneously to multiple SSDs using POSIX `F_NOCACHE` + `F_FULLFSYNC`, running at hardware SSD limits. |
| **True Checksum Verification & ASC MHL** | Computes **XXH64** hashes during copy, reads back directly from destination drives (bypassing OS RAM cache), and writes industry-standard **ASC MHL v2.0** (`ascmhl/`) histories. |
| **Smart 2-Tier Buffer for Slow Drives** | Dedicated per-destination queues (RAM capped at `min(16 GB, 25% system RAM)` + optional sequential internal disk spill reserving ≥ 20 GB free space). A throttling drive never slows down your card or fast SSD; per-chunk XXH64 verification protects every spilled block, and the card shows **"Safe to eject — do not format"** once read. |
| **Clip Library & NLE Export** | Automatically groups clips + Sony `M01.XML` sidecars + thumbnails (`⇧⌘L`), supports flags, ratings, color labels, scene/shot/take bulk editing, bins, and exports to **ALE**, **FCPXML 1.10**, and **CSV**. |
| **Seal Delivery Drive** | Verifies all existing `ASC MHL` histories on a handover drive, hashes newly added files with XXH64, and writes a root `in-place` ASC MHL manifest before client/post delivery. |
| **Clean Destination Layout** | Keeps every card folder tidy with `ascmhl/` plus one merged `<label>_Onload.json` and `<label>_Onload.txt` across all runs (HTML/PDF reports on destination are optional). |
| **Bilingual UI (English & Vietnamese)** | Defaults to **English**; switch between **English**, **Tiếng Việt**, or **System Default** anytime in **Settings (`⌘,`) › Language**. |
| **Built-in Auto-Updates & Bug Reporting** | Checks this repository automatically for new releases; report bugs via **Help › Report a Bug…** (packages diagnostic logs with zero footage and opens a prefilled [GitHub Issue](https://github.com/tuongtong/onload-releases/issues)). |

---

## Installation

1. Download **`Onload-0.2.5.dmg`** from the [Latest Release](https://github.com/tuongtong/onload-releases/releases/latest).
2. Open the DMG and drag **Onload.app** into **Applications**.
3. *(First launch on unsigned internal builds)* If macOS shows an unidentified developer warning, go to **System Settings › Privacy & Security** and click **Open Anyway**.
4. To update later: open Onload and choose **Onload › Check for Updates…**.

---

## Giới thiệu nhanh (Tiếng Việt)

**Onload** là ứng dụng chép thẻ nhớ máy quay native cho macOS (tối ưu 100% Apple Silicon dòng chip M, macOS 14+), phát triển bởi **Space Gray Production**.

- **Chép 1 lần ra nhiều ổ & kiểm tra checksum thật:** Đọc thẻ 1 lần ghi đồng thời ra nhiều SSD, đọc lại trực tiếp từ ổ đích không qua cache RAM, so khớp **XXH64** và ghi lịch sử chuẩn **ASC MHL v2.0**.
- **Bộ đệm 2 tầng cho ổ chậm (mới ở v0.2.5):** Hàng chờ riêng cho từng ổ đích (RAM tối đa `min(16 GB, 25% RAM)` + tràn tuần tự sang ổ trong máy, luôn chừa trống ≥ 20 GB), kiểm tra XXH64 từng khối tràn, báo **"Rút thẻ được — chưa format"** ngay khi đọc xong thẻ. Thẻ chỉ báo **An toàn để format** khi mọi ổ đã ghi và kiểm tra xong.
- **Thư viện clip (`⇧⌘L`):** Tự gom clip, đọc metadata Sony XML, tạo thumbnail, gắn cờ/sao/cảnh và xuất sang **ALE, FCPXML, CSV**.
- **Niêm phong ổ bàn giao:** Kiểm tra toàn bộ ổ trước khi giao cho khách/hậu kỳ và ghi bảng ASC MHL tổng ở gốc ổ.
- **Song ngữ Anh + Việt:** Mặc định tiếng Anh, đổi sang Tiếng Việt gọn trong **Settings (`⌘,`) › Language**.
- **Báo lỗi & góp ý:** Mở trực tiếp tại mục [**Issues**](https://github.com/tuongtong/onload-releases/issues) hoặc dùng menu **Help › Report a Bug…** trong ứng dụng.
