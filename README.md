# Mac Monitor

A tiny, read-only system monitor for the macOS menu bar.
*Ứng dụng theo dõi hệ thống siêu nhẹ trên thanh menu macOS.*

```
CPU 12%
RAM 63%   TEMP 54°
```

- **Menu bar:** CPU, RAM and CPU temperature in a compact two-line layout (network and fan optional).
- **Click for details:** per-core CPU with history, memory and swap, temperatures by group,
  fans, disks and I/O, network, battery (cycle count, capacity, condition, power, time left)
  and system info.
- **Light:** under 1 MB, ~14 MB of memory and about 0.5 % CPU at idle; sampling stops when
  the Mac sleeps or the screen is locked.
- **Read-only and private:** no telemetry, nothing stored on disk. The only network request
  is the update check against this repository's releases (can be turned off).
- English and Tiếng Việt.

## Download

Get the latest `MacMonitor-x.y.z.zip` from **[Releases](../../releases/latest)**.

Requirements: Apple Silicon Mac (M1 or later), macOS 14 Sonoma or newer.

## Install

1. Unzip and move **MacMonitor.app** to **Applications** (required for automatic updates).
2. Open it. The icon appears in the menu bar; there is no Dock icon.
3. Optional: right-click the menu bar item → **Settings…** → *Launch at login*.

If macOS says the app cannot be opened (older builds without notarization): System Settings →
Privacy & Security → **Open Anyway**, once.

## Updates

The app checks this repository once a day (or right-click → **Check for Updates…**), verifies
the download and replaces itself, then relaunches.

## Uninstall

Quit from the menu bar item (right-click → Quit) and delete the app from Applications.

---

### Tiếng Việt

1. Tải `MacMonitor-x.y.z.zip` ở mục **[Releases](../../releases/latest)**, giải nén, kéo
   **MacMonitor.app** vào **Applications**.
2. Mở app — biểu tượng hiện trên thanh menu. Click trái xem chi tiết, click phải để vào
   Settings / Kiểm tra cập nhật / Thoát.
3. App tự kiểm tra bản mới mỗi ngày và tự cập nhật.

Yêu cầu: Mac chip Apple (M1 trở lên), macOS 14 trở lên.
