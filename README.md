# 🚀 Windows Cleanup & Optimizer v6.3.5 (WCaO) <a href="https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat"><img src="https://img.shields.io/badge/Download-brightgreen?style=flat&logo=download&logoColor=white" alt="Latest Release" width="85"></a>

![Version](https://img.shields.io/badge/version-v6.3.5-blue?style=plastic) ![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=plastic&logo=windows&logoColor=white) ![Language](https://img.shields.io/badge/language-Batch_%26_PowerShell-4D4D4D?style=plastic&logo=gnubash&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=plastic&logo=opensource&logoColor=white)

Single-file, open-source Windows maintenance and optimization toolkit with an **interactive interface** - no installation required.

**🇻🇳 Tiếng Việt:** [Điểm Nổi Bật](#vi-diem-noi-bat) | [Tính Năng Chính](#vi-tinh-nang-chinh) | [Cách Sử Dụng](#vi-cach-su-dung) | [Miễn Trừ Trách Nhiệm](#vi-mien-tru-trach-nhiem)

**🇬🇧 English:** [Key Highlights](#en-key-highlights) | [Features](#en-features) | [How to Use](#en-how-to-use) | [Disclaimer](#en-disclaimer)

---

<a id="en-key-highlights"></a>
## 🌟 Key Highlights

* **Full Mouse & Keyboard Control:** Click menus, toggle buttons, scroll lists, and drag the log scrollbar in Windows Terminal or Command Prompt.
* **Dual-Pane Live Console:** Interactive controls and status indicators on the left; real-time color-coded logs on the right.
* **Instant Bilingual UI:** Switch between **English** and **Vietnamese** anytime without restarting.
* **Smooth Launch:** Opens straight into Windows Terminal with UTF-8 support and blocks duplicate windows automatically.
* **Built-In Safety:** Sensitive tweaks are protected behind **Expert Mode** and Administrator checks.

---

<a id="en-features"></a>
## ⚙️ Features

### Cleanup & Optimization
| Group | Included Tools | Admin / Expert |
| :--- | :--- | :--- |
| **Quick Cleanup** | Clear user/system temp files, Recent shortcuts, Prefetch, DNS cache, and Recycle Bin. | Optional (deeper with Admin) |
| **Deep Cleanup** | Run `DISM /RestoreHealth`, `sfc /scannow`, and automated system disk cleanup. | **Admin** |
| **System Optimization** | Check disk (`chkdsk /scan`), Defrag / SSD TRIM, Rebuild Icon/Thumbnail/Search caches, Power Plans, Visual Effects, **Win 11 Classic Context Menu** (including 26H2), and **Edge Rounded Corners Fix** (Edge v159+). | Varies by tool |
| **Auto Maintenance** | 1-click pipeline: Quick Cleanup → Deep Cleanup → Clear Windows Update Cache. | **Admin** |

### Advanced & Utilities
| Tool | What It Does | Notes |
| :--- | :--- | :--- |
| **Clear Update Cache** | Reset stuck Windows Update downloads. | Admin |
| **Create Restore Point** | Back up system state before making changes. | Admin |
| **Pagefile & Hibernation** | Adjust virtual memory or turn off hibernation to save disk space. | **Expert** |
| **Remove Windows.old** | Delete leftover files from previous Windows upgrades. | **Expert** |
| **Quick Rename** | Batch rename files and folders with rules, numbering, and undo. | - |
| **Winget Power Tools** | Scan updates, track per-app update status live, retry user-scoped apps smoothly, and install essential software packs. | - |
| **System & License Info** | View OS/CPU/RAM/GPU/BIOS specs, Windows & Office activation status, and generate Battery Reports. | - |
| **Network & Wi-Fi Center** | Monitor IP/WAN/DNS/Wi-Fi, toggle IPv6, view current Wi-Fi password, and run 1-click network resets. | Reset needs Admin |
| **Quick Utilities** | Kill frozen apps, restart Windows Explorer, turn off screen / create shortcut. | - |

### Toolkit Options
* Toggle **Expert Mode**, switch **EN / VI**, export logs (`WCaO_Log_*.txt`). Session logs and rename undo history are saved in `%LOCALAPPDATA%\WCaO\` with 7-day auto-cleanup.

---

<a id="en-how-to-use"></a>
## 🛠 How to Use

1. Download [`WCaO.bat`](https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat).
2. Double-click to open (or right-click → **Run as administrator** for all features).
3. Navigate with your mouse or keyboard (`Up`/`Down`/`Enter`/`Esc` or number keys).

---

<a id="en-disclaimer"></a>
## ⚠️ Disclaimer & Terms of Use
Intended for personal Windows maintenance and learning. The author is **not responsible** for data loss, software issues, or system instability caused by misuse. **Always create a Restore Point** before applying advanced tweaks. Use at your own risk.

---

# 🇻🇳 Tiếng Việt (Vietnamese)

Bộ công cụ mã nguồn mở dọn dẹp và tối ưu Windows gọn nhẹ trong **một tệp duy nhất**, có **giao diện tương tác** - không cần cài đặt.

<a id="vi-diem-noi-bat"></a>
## 🌟 Điểm Nổi Bật

* **Dùng mượt bằng chuột & bàn phím:** Nhấp menu, bật/tắt nút trạng thái, cuộn danh sách và kéo thanh cuộn nhật ký ngay trong Windows Terminal hoặc Command Prompt.
* **Giao diện 2 cột trực quan:** Cột trái để thao tác và xem trạng thái; cột phải hiện nhật ký hoạt động theo thời gian thực.
* **Song ngữ tức thì:** Đổi giữa **Tiếng Việt** và **English** ngay khi đang dùng, không cần mở lại.
* **Khởi chạy gọn gàng:** Tự mở vào Windows Terminal, hỗ trợ UTF-8 chuẩn và tự chặn mở trùng nhiều cửa sổ.
* **An toàn nhiều lớp:** Các mục can thiệp sâu được bảo vệ bởi **Chế độ Chuyên gia** và bước kiểm tra quyền Quản trị viên.

---

<a id="vi-tinh-nang-chinh"></a>
## ⚙️ Tính Năng Chính

### Dọn Dẹp & Tối Ưu
| Nhóm | Chức năng gồm có | Yêu cầu |
| :--- | :--- | :--- |
| **Dọn Dẹp Nhanh** | Xóa tệp tạm người dùng/hệ thống, lối tắt Recent, Prefetch, bộ nhớ DNS và Thùng rác. | Tùy chọn (sâu hơn khi có Admin) |
| **Dọn Dẹp Chuyên Sâu** | Chạy `DISM /RestoreHealth`, `sfc /scannow` và dọn tệp hệ thống tự động. | **Admin** |
| **Tối Ưu Hệ Thống** | Kiểm tra ổ đĩa (`chkdsk /scan`), chống phân mảnh / TRIM SSD, làm mới Icon/Thumbnail/Search, gói nguồn điện, hiệu ứng hình ảnh, **Menu chuột phải Win 11 cổ điển** (hỗ trợ cả 26H2), và **vá góc bo tròn Edge** (Edge v159+). | Tùy từng mục |
| **Bảo Trì Tự Động** | Chạy 1 lần: Dọn dẹp nhanh → Dọn dẹp chuyên sâu → Xóa bộ đệm Windows Update. | **Admin** |

### Công Cụ Nâng Cao & Tiện Ích
| Công cụ | Công dụng | Ghi chú |
| :--- | :--- | :--- |
| **Xóa bộ đệm cập nhật** | Khắc phục lỗi Windows Update bị kẹt hoặc tải lỗi. | Admin |
| **Tạo điểm khôi phục** | Sao lưu nhanh trạng thái Windows trước khi chỉnh sửa. | Admin |
| **RAM ảo & Ngủ đông** | Chỉnh Pagefile hoặc tắt ngủ đông để giải phóng dung lượng ổ C. | **Chuyên gia** |
| **Xóa Windows.old** | Dọn thư mục bản Windows cũ sau khi nâng cấp. | **Chuyên gia** |
| **Đổi tên hàng loạt (Quick Rename)** | Đổi tên tệp và thư mục theo quy tắc, đánh số thứ tự và hỗ trợ hoàn tác. | - |
| **Quản lý Winget** | Quét cập nhật, theo dõi trạng thái từng ứng dụng trực tiếp, tự xử lý ứng dụng cài theo tài khoản người dùng và cài nhanh gói phần mềm cần thiết. | - |
| **Thông tin máy & Bản quyền** | Xem cấu hình OS/CPU/RAM/GPU/BIOS, trạng thái kích hoạt Windows/Office và xuất báo cáo pin. | - |
| **Trung tâm Mạng & Wi-Fi** | Theo dõi IP/WAN/DNS/Wi-Fi, bật/tắt IPv6, xem mật khẩu Wi-Fi đang kết nối và đặt lại mạng 1 chạm. | Đặt lại mạng cần Admin |
| **Tiện ích nhanh** | Đóng ứng dụng bị treo, khởi động lại Explorer, tắt màn hình / tạo lối tắt ngoài Desktop. | - |

### Cài Đặt Bộ Công Cụ
* Bật/tắt **Chế độ Chuyên gia**, đổi ngôn ngữ **VI / EN**, xuất báo cáo (`WCaO_Log_*.txt`). Nhật ký phiên và lịch sử hoàn tác đổi tên lưu tại `%LOCALAPPDATA%\WCaO\`, tự dọn sau 7 ngày.

---

<a id="vi-cach-su-dung"></a>
## 🛠 Cách Sử Dụng

1. Tải tệp [`WCaO.bat`](https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat).
2. Nhấp đúp để mở (hoặc chuột phải → **Run as administrator** để dùng đủ tính năng).
3. Thao tác trực tiếp bằng chuột hoặc bàn phím (mũi tên / `Enter` / `Esc` / phím số).

---

<a id="vi-mien-tru-trach-nhiem"></a>
## ⚠️ Miễn Trừ Trách Nhiệm & Điều Khoản
Công cụ phục vụ bảo trì Windows cá nhân và học tập. Tác giả **không chịu trách nhiệm** cho mọi rủi ro mất dữ liệu hoặc sự cố hệ thống do dùng sai mục đích. **Nên tạo Điểm khôi phục** trước khi bật các mục nâng cao. Tự cân nhắc khi sử dụng.