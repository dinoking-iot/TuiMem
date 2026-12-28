# ⚡ TuiMem

> **Lightweight Android Performance Monitor & AI Optimizer • Powered by Rust • Multi-OEM Anti-Kill**

> **Trình giám sát & tối ưu hiệu năng Android siêu nhẹ • Lõi Rust • AI cục bộ • Chống bị OEM đóng ngầm**

[![Version](https://img.shields.io/badge/Version-v1.4.2-00C853?style=for-the-badge&logo=github)](https://github.com/dinoking-iot/TuiMem/releases)
[![Core](https://img.shields.io/badge/Core-Rust_1.100-DEA584?style=for-the-badge&logo=rust)](#architecture--kiến-trúc-hệ-thống)
[![Android](https://img.shields.io/badge/Android-8.0+_(Target_14)-3DDC84?style=for-the-badge&logo=android)](#installation--cài-đặt)
[![Tizen TV](https://img.shields.io/badge/Samsung_TV-Tizen_6.0+-1428A0?style=for-the-badge&logo=samsung)](#samsung-tizen-tv-widget)
[![No Root](https://img.shields.io/badge/Root-Not_Required-FF6D00?style=for-the-badge&logo=shield)](#)

[📥 **Download Latest APK **](https://github.com/dinoking-iot/TuiMem/releases/latest) 

---

## 🌟 Overview / Tổng quan

🇬🇧 **TuiMem** is an ultra-lightweight (~1.88 MB) Android memory and performance optimizer inspired by Samsung Memory Guardian, rebuilt from the ground up with a **Rust native core** and **on-device AI**. Unlike traditional cleaners that drain battery with aggressive kill loops, TuiMem reads kernel stats directly via `/proc`, predicts RAM spikes before lag happens, and survives aggressive background killers on Xiaomi, OPPO, vivo, Samsung, and Huawei without requiring Root.

🇻🇳 **TuiMem** là ứng dụng giám sát và tối ưu hiệu năng Android siêu nhẹ (~1.88 MB), lấy cảm hứng từ Samsung Memory Guardian nhưng được tái thiết kế hoàn toàn với **lõi xử lý Rust** và **AI chạy cục bộ (on-device)**. Thay vì dọn dẹp thô bạo gây nóng máy và hao pin, TuiMem đọc trực tiếp thông số nhân qua `/proc`, dự đoán xu hướng tràn RAM trước khi giật lag và bám trụ bền bỉ trước trình quản lý pin khắc nghiệt của Xiaomi, OPPO, vivo, Samsung, Huawei mà **không cần Root**.

---

## ✨ Key Features / Tính năng nổi bật

| Feature / Tính năng | 🇬🇧 English Description | 🇻🇳 Mô tả Tiếng Việt |
| :--- | :--- | :--- |
| **🦀 Native Rust Core** | Directly parses `/proc/meminfo`, `/proc/stat`, and `/proc/<pid>/stat` with zero bloat, minimal syscalls, and ultra-low battery footprint. | Đọc trực tiếp `/proc/meminfo`, `/proc/stat` và `/proc/<pid>/stat` bằng Rust thuần, giảm một nửa số lần gọi hệ thống, cực kỳ nhẹ và mát máy. |
| **🧠 Hands-Free On-Device AI** | 7-feature linear regression model (~100 bytes of weights) calculates system pressure, auto-tunes optimization levels (capped at 95%), and visualizes a 40-point score history chart. | Mô hình hồi quy tuyến tính 7 đặc trưng (~100 byte) tự tính toán áp lực hệ thống, tự động điều chỉnh mức tối ưu (tối đa 95%) và vẽ biểu đồ lịch sử 40 lần quét. |
| **🔋 Thermal & Battery Guard** | Adaptive polling intervals (20s–60s screen-on; 240s screen-off emergency-only mode) with strict cooldowns (3–10 mins) and zero `System.gc()` abuse. | Tự giãn nhịp quét theo trạng thái màn hình (20–60s khi sáng; 240s khi tắt màn hình), có thời gian nghỉ (cooldown 3–10 phút) để chống vòng lặp kill gây nóng máy. |
| **🎮 Smart Game Mode** | Automatically detects foreground games via `GameDetector` and pauses background cleanup so your gaming session never stutters. | Tự động nhận diện game đang chạy (`GameDetector`) và tạm ngưng dọn nền để giữ FPS ổn định, hiển thị huy hiệu **GAME** trên UI và Widget. |
| **🛡️ 3-Layer Anti-Kill Survival** | Combines Foreground Service (`START_STICKY`), 15-min `WorkManager` watchdog, and hidden `Account Sync` + 1-tap OEM Autostart/Battery whitelist shortcuts. | Kết hợp 3 lớp giữ sống độc lập (Foreground Service + WorkManager 15 phút + Account Sync) kèm nút mở nhanh cài đặt Tự khởi động/Bỏ tối ưu pin cho từng hãng. |
| **📱 Home Widget & Whitelist** | Live home screen widget showing RAM %, AI score, and level; interactive modal to customize protected apps; full EN/VI bilingual UI. | Widget màn hình chính hiển thị trực quan % RAM và điểm AI; danh sách loại trừ (Whitelist) tùy chỉnh dễ dàng; hỗ trợ song ngữ Anh – Việt. |
| **🔄 Built-in Update Checker** | Quietly checks GitHub Releases (`dinoking-iot/TuiMem`) and notifies you only when a newer version is available. | Tự động kiểm tra bản phát hành mới từ GitHub Releases và chỉ hiển thị nút cập nhật khi có phiên bản mới hơn. |

---

## 🏗️ Architecture / Kiến trúc hệ thống

```text
┌───────────────────────────────────────────────────────────────────┐
│                      Android Layer (Kotlin)                       │
│  • MainActivity (Jetpack Compose UI, AI Score Chart, Whitelist)   │
│  • TuimemService (Adaptive ForegroundService, GameDetector)       │
│  • Survival Watchdogs: BootReceiver + WorkManager + AccountSync   │
│  • AntiKillManager (OEM Autostart & Battery Whitelist Intents)    │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │ JNI Bridge (libtuimem_core.so)
                                  ▼
┌───────────────────────────────────────────────────────────────────┐
│                    Rust Core (arm64-v8a / armv7)                  │
│  • monitor.rs   ─► Zero-bloat /proc kernel metrics reader         │
│  • ai.rs        ─► 7-feature extraction + linear scoring (0-100)  │
│  • optimizer.rs ─► Smart action planner (TRIM / KILL / AGGRESSIVE)│
└───────────────────────────────────────────────────────────────────┘
```

🚀 Installation / Cài đặt


📱 Android Phones & Android TV / TV Box

1. Download tuimem.apk from the Releases page (Android 8.0+, Target SDK 34).
2. Install the APK and grant Notification permission (required on Android 13+ to keep the monitoring service alive).
3. Open TuiMem, toggle AI Auto Optimization ON, and tap the Battery Optimization & Autostart buttons once to whitelist the app on your device (especially on Xiaomi, OPPO, vivo, realme, and Huawei)


📄 Disclaimer & Credits / Lưu ý & Tác giả

• Safe & Standard APIs Only: TuiMem only uses Android's official ActivityManager.killBackgroundProcesses() API. It never touches foreground apps, system processes, or requires root access.
• Author: Designed & developed by dinoking • facebook.+com/biglinuxviet
