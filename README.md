<div align="center">
<h1>🧠 TuiMem</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android_8.0--16-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_1.100_%2B_Kotlin-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/TuiMem?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://img.shields.io/badge/Arch-arm64--v8a_%7C_armeabi--v7a-brightgreen?style=for-the-badge" alt="Arch" />
<img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge" alt="Root" />
</p>
</div>

> EN: A lightweight Android performance monitoring and memory optimization app powered by a Rust core, on-device AI scoring, and multi-layer anti-kill protection—no root required.

> VI: Ứng dụng giám sát hiệu năng và tối ưu bộ nhớ gọn nhẹ cho Android, sử dụng lõi Rust đọc trực tiếp `/proc`, AI chấm điểm on-device và 3 lớp chống bị hệ thống đóng ngầm—không cần root.

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
<img src="./1.png" width="300" alt="TuiMem Main Interface" />

<img src="./2.png" width="300" alt="TuiMem Stats & Profile" />

<img src="./3.png" width="300" alt="TuiMem Stats & Profile" />

<img src="./4.png" width="300" alt="TuiMem Stats & Profile" />
</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

• OS Support / Hệ điều hành: Android 8.0+ (minSdk 26, targetSdk 34)

• Architecture / Kiến trúc: arm64-v8a & armeabi-v7a (`libtuimem_core.so` ~420KB / ~320KB)

• Current Version / Phiên bản hiện tại: v1.6.2 (versionCode 24) | Core: `tuimem-core 1.4.1 (rust)`

• Package Size / Dung lượng: ~1.9 MB

• Companion Widget / Tiện ích TV: Samsung Tizen TV 6.0+ (`tuimem-samsung-tv.wgt`)

• Root Access / Quyền hệ thống: Not required (Không cần root)

---

## ✨ Key Highlights / Điểm nổi bật

• Rust `/proc` Core / Lõi Rust đọc trực tiếp `/proc`: Reads `/proc/meminfo`, `/proc/stat`, `/proc/loadavg`, and `/proc/<pid>/stat` directly for fast monitoring with minimal battery overhead. (Đọc trực tiếp từ hệ thống giúp quét nhanh, ít tốn pin và giảm số lần gọi syscall.)

• On-Device AI Auto Level / AI tự động điều phối on-device: Uses a 7-feature linear model (`ram_used`, `ram_trend`, `cpu`, `swap_used`, `load_norm`, `proc_count_norm`, `top_rss_norm`) to calculate a 0–100 score and auto-adjust the optimization level (capped at 95%) without manual sliders. (Tự tính điểm 0–100 và điều chỉnh mức tối ưu tối đa 95% dựa trên áp lực thực tế và hồ sơ phần cứng.)

• 3-Layer Anti-Kill / Chống bị OEM đóng 3 lớp: Combines Foreground Service (`START_STICKY`), WorkManager (15-min backup), and Account Sync Adapter, plus direct shortcuts for OEM autostart and battery whitelist settings. (Kết hợp Foreground Service, WorkManager và Account Sync cùng hướng dẫn bật tự khởi động cho Xiaomi, Samsung, OPPO, vivo, Huawei.)

• Battery & Thermal Guard / Bảo vệ pin & chống nóng: Adjusts scan intervals by screen state (20–60s screen on, 240s screen off on phones, 30s/180s on TV/box), enforces kill cooldowns, pauses during games or high heat (≥38°C / severe thermal), and logs 24h diagnostics (`OpsLogger`) for copy-paste reporting. (Giãn chu kỳ khi tắt màn hình, tạm dừng khi chơi game hoặc máy nóng, và ghi nhật ký tự chẩn đoán 24 giờ.)

• Screen Keep-Awake & Extras / Giữ màn hình sáng & Tiện ích: Includes a quick notification toggle to keep the screen on (via `WRITE_SETTINGS` temporary timeout, up to 60 minutes), a home screen widget (`TuimemWidget`), manual app whitelist, 40-point AI score chart, EN/VI switcher, and GitHub Release update checker. (Hỗ trợ giữ sáng màn hình khi xem video, widget màn hình chính, danh sách loại trừ thủ công, biểu đồ điểm AI và tự kiểm tra bản mới.)

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. Download Package / Tải gói cài đặt: Grab the latest `tuimem.apk` from the Releases section on the right sidebar (or install via `adb install -r tuimem.apk`). (Tải tệp `tuimem.apk` mới nhất ở mục Releases phía cột bên phải.)

2. Allow Permissions / Cấp quyền cho phép: Enable installation from unknown sources, grant notification permission (Android 13+), and optionally grant Usage Access (for 24h foreground logs) or `WRITE_SETTINGS` (for the screen keep-awake toggle). (Bật cài từ nguồn không xác định, cấp quyền thông báo và các quyền tùy chọn nếu dùng nhật ký/giữ sáng.)

3. Anti-Kill Setup / Thiết lập chống đóng ngầm: Open the app, turn on "AI auto optimization", and use the two built-in buttons to disable battery optimization and enable OEM autostart. (Mở ứng dụng, bật tối ưu tự động và bấm 2 nút "Bỏ tối ưu pin" + "Bật tự khởi động" theo hãng máy.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/TuiMem/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

---

## 🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Use the **Copy log / Sao chép log** button inside the app (24h local diagnostics, no root required) and share it with the community at https://facebook.com/biglinuxviet. (Bấm nút Sao chép log trong ứng dụng và gửi cho nhóm hỗ trợ trên Facebook.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!

