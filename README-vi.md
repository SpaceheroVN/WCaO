*Đọc tài liệu bằng ngôn ngữ khác: [English](README.md) | [Tiếng Việt](README-vi.md)*

# 🚀 Windows Cleanup & Optimizer v6.3.5 (WCaO) <a href="https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat"><img src="https://img.shields.io/badge/Download-brightgreen?style=flat&logo=download&logoColor=white" alt="Tải về bản mới nhất" width="85"></a>

![Phiên bản](https://img.shields.io/badge/version-v6.3.5-blue?style=plastic) ![Nền tảng](https://img.shields.io/badge/platform-Windows-0078D6?style=plastic&logo=windows&logoColor=white) ![Giao diện](https://img.shields.io/badge/interface-TUI_%C4%90i%E1%BB%81u_khi%E1%BB%83n_chu%E1%BB%99t-06b6d4?style=plastic&logo=windows-terminal&logoColor=white) ![Ngôn ngữ](https://img.shields.io/badge/language-Batch_%26_PowerShell-4D4D4D?style=plastic&logo=gnubash&logoColor=white) ![Giấy phép](https://img.shields.io/badge/license-Open%20Source-brightgreen?style=plastic&logo=opensource&logoColor=white) ![Quyền hạn](https://img.shields.io/badge/requires_Admin-T%C3%B9y_ch%E1%BB%8Dn-yellow?style=plastic&logo=powershell&logoColor=white) ![Trạng thái](https://img.shields.io/badge/status-Ho%E1%BA%A1t_%C4%91%E1%BB%99ng-success?style=plastic&logo=rocket&logoColor=white)

Bộ công cụ mã nguồn mở dọn dẹp và tối ưu Windows gọn nhẹ trong **một tệp duy nhất**, có **giao diện tương tác** - không cần cài đặt.

---

## 🌟 Điểm Nổi Bật

* **Dùng mượt bằng chuột & bàn phím:** Nhấp menu, bật/tắt nút trạng thái, cuộn danh sách và kéo thanh cuộn nhật ký ngay trong Windows Terminal hoặc Command Prompt.
* **Giao diện 2 cột trực quan:** Cột trái để thao tác và xem trạng thái; cột phải hiện nhật ký hoạt động theo thời gian thực.
* **Song ngữ tức thì:** Đổi giữa **Tiếng Việt** và **English** ngay khi đang dùng, không cần mở lại.
* **Khởi chạy gọn gàng:** Tự mở vào Windows Terminal, hỗ trợ UTF-8 chuẩn và tự chặn mở trùng nhiều cửa sổ.
* **An toàn nhiều lớp:** Các mục can thiệp sâu được bảo vệ bởi **Chế độ Chuyên gia** và bước kiểm tra quyền Quản trị viên.

---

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

## 🛠 Cách Sử Dụng

1. Tải tệp [`WCaO.bat`](https://github.com/SpaceheroVN/WCaO/releases/download/6.3.5/WCaO.bat).
2. Nhấp đúp để mở (hoặc chuột phải → **Run as administrator** để dùng đủ tính năng).
3. Thao tác trực tiếp bằng chuột hoặc bàn phím (mũi tên / `Enter` / `Esc` / phím số).

---

## ⚠️ Miễn Trừ Trách Nhiệm & Điều Khoản
Công cụ phục vụ bảo trì Windows cá nhân và học tập. Tác giả **không chịu trách nhiệm** cho mọi rủi ro mất dữ liệu hoặc sự cố hệ thống do dùng sai mục đích. **Nên tạo Điểm khôi phục** trước khi bật các mục nâng cao. Tự cân nhắc khi sử dụng.
