# 🚀 TuiMem — AI-Powered Android Performance & Memory Optimizer (Rust Core)
### Ứng dụng giám sát & tối ưu hiệu năng Android | Lõi Rust | AI On-Device | Chống bị OEM Kill

> **Lightweight, root-free performance guardian inspired by Samsung Memory Guardian, rebuilt from scratch with a native Rust core, on-device AI scoring, and multi-OEM anti-kill protection.**
>
> *Trình giám sát & tối ưu hiệu năng siêu nhẹ, không cần root, lấy cảm hứng từ Samsung Memory Guardian nhưng được tái tạo với lõi Rust thuần túy, AI chấm điểm trực tiếp trên máy và cơ chế chống tắt ngầm đa hãng.*

---

## ✨ Key Highlights / Điểm nổi bật chính

* 🦀 **Native Rust Core (`libtuimem_core.so`) / Lõi Rust hiệu năng cao:**
  Reads `/proc/meminfo`, `/proc/stat`, and `/proc/<pid>/stat` directly via JNI for ultra-fast scanning with minimal battery drain (~420KB binary).
  *Đọc trực tiếp thông số hệ thống từ `/proc` qua JNI giúp quét cực nhanh, siêu nhẹ và tiết kiệm pin tối đa (~420KB).*

* 🧠 **100% On-Device AI / AI chạy hoàn toàn ngoại tuyến:**
  Extracts 7 real-time system features (RAM usage, RAM rising trend, CPU, swap, load, process count, top RSS) to compute a `0–100` pressure score and dynamically adjust optimization levels (`8%–95%`) without manual sliders.
  *Trích xuất 7 đặc trưng hệ thống theo thời gian thực để chấm điểm áp lực `0–100` và tự động quyết định mức tối ưu (`8%–95%`) mà không cần thanh trượt thủ công.*

* 🛡️ **3-Layer Anti-Kill Architecture / Cơ chế giữ sống 3 lớp:**
  Combines Foreground Service (`START_STICKY`), WorkManager (15-min watchdog), and Account Sync Adapter, paired with one-tap OEM autostart & battery optimization guides (Xiaomi, Samsung, OPPO, realme, vivo, Huawei).
  *Kết hợp 3 kênh giữ sống độc lập cùng hướng dẫn mở quyền tự khởi động/bỏ tối ưu pin trực tiếp cho từng hãng OEM.*

* 🔋 **Smart Thermal & Battery Guard / Bảo vệ pin & chống nóng thông minh:**
  Adapts scan intervals by screen state (`20s–60s` screen-on, `240s` screen-off), enforces kill cooldowns, pauses during active gaming (`GameDetector`) or hotspot usage, and skips unnecessary `System.gc()` bursts.
  *Tự giãn nhịp quét khi tắt màn hình, giới hạn tần suất dọn nền, tạm dừng khi chơi game hoặc phát Wi-Fi để tránh nóng máy và hao pin.*

* 📊 **24h Self-Diagnostic Ops Log & Home Widget / Nhật ký tự chẩn đoán 24h & Widget:**
  Tracks unexpected reboots (`boot_id`), battery voltage drops, thermal spikes, and top foreground apps locally for 24 hours with one-tap clipboard copy, plus a clean Home Screen Widget and AI Score History chart.
  *Ghi nhận sự cố khởi động lại, sụt áp pin, quá nhiệt trong 24h để sao chép chẩn đoán nhanh, đi kèm Widget màn hình chính và biểu đồ lịch sử điểm AI.*

* 📺 **Android TV, TV Box & Samsung Tizen Companion / Hỗ trợ đa thiết bị:**
  Auto-detects phones, Android TVs, and TV boxes to tune thresholds, and includes a dedicated Tizen Web Widget (`tuimem-samsung-tv.wgt`) for Samsung Smart TVs.
  *Tự nhận diện điện thoại, Android TV/Box để điều chỉnh ngưỡng phù hợp, kèm gói widget Tizen riêng cho Samsung Smart TV.*

---


📋 Release Info & Privacy / Thông tin bản dựng & Quyền riêng tư

• Latest Version / Phiên bản mới nhất:(minSdk 26 / Android 8.0+ → targetSdk 34 / Android 14)
• No Root Required / Không cần Root: Uses standard ActivityManager.killBackgroundProcesses() APIs only.
• Privacy First / Bảo mật tuyệt đối: No READ_LOGS, no user data collection; INTERNET permission is used strictly to check GitHub Releases for app updates.
💡 Author / Tác giả: Design by dinoking — facebook.com/biglinuxviet
