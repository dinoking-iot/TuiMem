<div align="center">
<h1>⚡ TuiMem</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android_8.0%2B_(Target_14)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_Native-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/TuiMem?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://img.shields.io/badge/Smart_TV-Tizen_6.0%2B-1428A0?style=for-the-badge&logo=samsung&logoColor=white" alt="Tizen TV" />
<img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge" alt="Root" />
</p>
</div>

> EN: A ~1.88 MB Android RAM and speed tool built with a Rust core and local AI to predict lag and resist background app killers across major phone brands

> VI: Công cụ theo dõi và dọn bộ nhớ Android gọn nhẹ (~1.88 MB) dùng lõi Rust cùng AI cục bộ để dự đoán giật lag và giữ tiến trình sống trên nhiều hãng máy 

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
<img src="./tuimem1.png" width="260" alt="TuiMem Screenshot 1" />
<img src="./tuimem2.png" width="260" alt="TuiMem Screenshot 2" />
<img src="./tuimem3.png" width="260" alt="TuiMem Screenshot 3" />
</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

• OS Support / Hệ điều hành: Android 8.0+ (Target 14) & Tizen TV 6.0+ 

• Package Size / Dung lượng gói: ~1.88 MB 

• Core Engine / Lõi xử lý: Native Rust (`/proc` parser) + Local AI (~100 bytes)

• Root Access / Quyền hệ thống: Not required (Không cần root) 

---

## ✨ Key Highlights / Điểm nổi bật

• Native Rust Engine / Lõi Rust thuần: Reads `/proc` system stats directly to cut system calls in half and save battery. (Đọc thẳng thông số nhân qua `/proc` giúp giảm một nửa lệnh gọi hệ thống và tiết kiệm pin)

• Local AI Scoring / Chấm điểm AI cục bộ: Uses a lightweight 7-factor model to track memory load and auto-adjust cleanup up to 95%. (Dùng mô hình 7 biến số siêu nhẹ để đo áp lực bộ nhớ và tự chỉnh mức tối ưu tối đa 95%.)

• Thermal & Battery Guard / Bảo vệ nhiệt và pin: Stretches scan gaps from 20–60s when active to 240s when idle, with 3–10 minute cooldowns. (Giãn nhịp quét từ 20–60 giây lúc mở màn hình lên 240 giây khi tắt máy, kèm thời gian nghỉ 3–10 phút.)

• Smart Game Mode / Chế độ chơi game: Pauses background cleaning while gaming so frame rates stay smooth. (Tự ngưng dọn nền khi phát hiện đang chơi game để giữ khung hình ổn định.)

• 3-Layer Anti-Kill / Chống tắt ngầm 3 lớp: Combines a persistent service, 15-minute scheduler, and account sync with quick OEM battery shortcuts. (Kết hợp dịch vụ nền, bộ hẹn giờ 15 phút và đồng bộ tài khoản cùng lối tắt mở quyền pin cho từng hãng.)

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. Download Package / Tải gói cài đặt: Grab `tuimem.apk` (or `.wgt` for Samsung TV) from the Releases sidebar. (Tải tệp `tuimem.apk` hoặc `.wgt` cho TV Samsung từ mục Releases bên phải.)

2. Grant Permissions / Cấp quyền hoạt động: Install the file and allow notifications on Android 13+ so monitoring stays active. (Cài đặt tệp và cấp quyền thông báo trên Android 13+ để dịch vụ giám sát chạy ổn định.)

3. Whitelist App / Thêm vào danh sách trắng: Turn on AI auto-tuning and use the built-in shortcuts to disable battery limits on Xiaomi, OPPO, vivo, realme, or Huawei. (Bật tự động tối ưu AI và bấm nút lối tắt trong ứng dụng để tắt giới hạn pin trên các dòng máy Trung Quốc.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/TuiMem/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking 

• Safe API Policy / Chính sách API: Uses standard Android background APIs without touching active apps or system files. (Chỉ dùng API nền chuẩn của Android, không can thiệp ứng dụng đang mở hay tệp hệ thống.)

• Issue Reports / Báo cáo sự cố: Share device feedback with the community at facebook.com/biglinuxviet. (Gửi phản hồi thiết bị cho nhóm hỗ trợ tại facebook.com.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
