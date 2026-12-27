<div align="center">
  <h1>🚀 TuiMem</h1>
  <p>
    <img src="https://img.shields.io/badge/Platform-Android_5.0--16-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
    <img src="https://img.shields.io/badge/Core-Rust_%2B_On--Device_AI-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
    <img src="https://img.shields.io/badge/Version-v1.4.0-blue?style=for-the-badge" alt="Version" />
    <img src="https://img.shields.io/badge/Size-~1.78_MB_APK-brightgreen?style=for-the-badge" alt="Size" />
    <img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge" alt="Root" />
  </p>
</div>

> **EN:** A lightweight Android memory and speed optimizer combining a Rust core with local AI to keep devices cool and save battery without root.

> **VI:** Công cụ dọn bộ nhớ và tăng tốc Android gọn nhẹ, kết hợp lõi Rust với AI cục bộ giúp máy luôn mát và tiết kiệm pin mà không cần root.

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
  <img src="./tuimem1.png" width="300" alt="TuiMem Screenshot 1" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./tuimem2.png" width="300" alt="TuiMem Screenshot 2" />
</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

- **Platform / Nền tảng:** Android (Phones, Low-RAM, TV/Box)
  
- **Core / Lõi xử lý:** Rust native library (`.so`) + Local AI

  
- **Size / Dung lượng:** ~1.78 MB APK

- **Anti-Kill / Giữ nền:** 3 layers (Foreground Service, WorkManager, Account Sync)

- **Root / Quyền hệ thống:** Not required (Không cần root)

---

## ✨ Key Highlights / Điểm nổi bật

- **Rust Speed / Lõi Rust siêu nhẹ:** Reads live hardware data directly from `/proc` with minimal memory footprint. *(Đọc trực tiếp thông số phần cứng từ `/proc` ở tốc độ cao với dung lượng gói cài đặt cực nhỏ.)*
  
- **On-Device AI / AI tự động hoàn toàn:** Checks 7 RAM, CPU, and Swap metrics alongside hardware type to tune optimization automatically. *(Tự đánh giá 7 chỉ số RAM, CPU, Swap cùng loại thiết bị để tự động điều chỉnh mức dọn dẹp mà không cần chỉnh tay.)*

- **Battery Saver / Mát máy & tiết kiệm pin:** Slows background checks to every 4 minutes when the screen turns off and uses cooldown timers to stop restart loops. *(Tự giãn nhịp quét lên 4 phút khi tắt màn hình và dùng bộ đếm hạ nhiệt để ngăn vòng lặp khởi động lại gây nóng máy.)*

- **Anti-Kill Guard / Chống tắt ngầm 3 lớp:** Pairs three background services with step-by-step autostart guides for popular phone brands. *(Kết hợp ba dịch vụ chạy nền cùng hướng dẫn cấp quyền tự khởi động cho các hãng điện thoại phổ biến.)*

- **Offline & Private / Không cần mạng:** Runs locally with zero tracking, no internet access, and full English/Vietnamese menus. *(Chạy hoàn toàn ngoại tuyến, không theo dõi người dùng, không cần mạng và hỗ trợ song ngữ Anh - Việt.)*

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. **Download APK / Tải gói cài đặt:** Get the latest release file from the **Releases** menu on the right sidebar. *(Tải tệp cài đặt mới nhất tại mục Releases ở cột bên phải.)*
  
2. **Allow Install / Cấp quyền cài đặt:** Turn on installation from unknown sources when prompted by Android. *(Cho phép cài ứng dụng từ nguồn không xác định khi hệ thống hỏi.)*

   
3. **Enable Autostart / Bật tự khởi động:** Follow the built-in brand guide inside the app so Android keeps it active in the background. *(Làm theo hướng dẫn theo hãng máy ngay trong ứng dụng để hệ thống không tự đóng tiến trình chạy ngầm.)*

---

<div align="center">
  <a href="https://github.com + dinoking-iot/TuiMem/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
  </a>
</div>


---

## 🤝 Community & Feedback / Cộng đồng & Phản hồi

- **Developer / Tác giả:** dinoking
  
- **Website / Trang chủ:** [dinoking-iot.github.io/TuiMem](https://dinoking-iot.github.io/TuiMem/)
  
- **Feedback / Báo cáo lỗi:** Open a report in the **Issues** tab on GitHub to share test results from your device. *(Gửi phản hồi về thiết bị của bạn hoặc tạo báo cáo tại mục Issues trên GitHub.)*

---

*If you find this project helpful, please click **Star** at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn **Star** ở góc trên để ủng hộ các bản cập nhật tiếp theo!*
