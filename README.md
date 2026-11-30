# BTL CO3009 - Hệ thống đèn giao thông hai tuyến

## 1. Thông tin dự án
- **Môn học:** Vi xử lý - Vi điều khiển (CO3009).
- **Phần cứng:** Kit XNUCLEO-F103RB (vi điều khiển STM32F103RB) kết hợp mạch mở rộng chuẩn Arduino/GROVE.
- **Ngoại vi sử dụng:** 02 module đèn giao thông 3 màu, 02 module nút nhấn đôi (4 nút), cảm biến nhiệt độ - độ ẩm DHT20 và màn hình LCD 16×2 (giao tiếp I2C1).
- **Công cụ phát triển:** STM32CubeIDE.
- **Link Video Demo:** https://drive.google.com/file/d/1BM3X1GA13JdTik2zo85TBG1KHpX0zt-A/view  

---

## 2. Thành viên và phân công
| Họ tên | MSSV | GitHub | Phần việc phụ trách | % |
|---|---|---|---|---|
| Nguyễn Anh Khoa | 2411613 | [Aquaemnha](https://github.com/Aquaemnha) | Thiết lập repo GitHub, cấu hình `.ioc`, hiện thực `global`, `scheduler`, `software_timer`,  `fsm_automatic`, `fsm_manual`, `fsm_tuning`, kiểm thử phần cứng | 50% |
| Nguyễn Minh Khôi | 2411708 | [minKhoiKhoi](https://github.com/minKhoiKhoi) | Hiện thực  `button`, `lcd`, `dht20`, `traffic_light`, tích hợp `main.c`, thiết kế giao diện LCD 16×2, biên soạn tài liệu & `README.md` | 50% |

---

## 3. Sơ đồ kết nối chân (Pinout)

### 3.1 Bảng ánh xạ chân Arduino sang STM32F103RB
| Thiết bị | Chân Arduino | Chân STM32 | Chế độ GPIO | User Label (`.ioc`) | Ghi chú |
|---|---|---|---|---|---|
| Đèn giao thông 1 | D3 | PB3 | Output Push-Pull | `TL1_A` | Bit A điều khiển cụm đèn 1 |
| Đèn giao thông 1 | D4 | PB5 | Output Push-Pull | `TL1_B` | Bit B điều khiển cụm đèn 1 |
| Đèn giao thông 2 | D5 | PB4 | Output Push-Pull | `TL2_A` | Bit A điều khiển cụm đèn 2 |
| Đèn giao thông 2 | D6 | PB10 | Output Push-Pull | `TL2_B` | Bit B điều khiển cụm đèn 2 |
| Nút nhấn 1 | D7 | PA8 | Input (Pull-up) | `BTN_0` | Tích cực mức thấp (`0`) |
| Nút nhấn 2 | D8 | PA9 | Input (Pull-up) | `BTN_1` | Tích cực mức thấp (`0`) |
| Nút nhấn 3 | D9 | PC7 | Input (Pull-up) | `BTN_2` | Tích cực mức thấp (`0`) |
| Nút nhấn 4 | D10 | PB6 | Input (Pull-up) | `BTN_3` | Tích cực mức thấp (`0`) |
| DHT20 & LCD 16×2 | Khe I2C | PB8 (SCL), PB9 (SDA) | I2C1 | `I2C1_SCL`, `I2C1_SDA` | Địa chỉ: `0x38` (DHT20), `0x21` (LCD) |

### 3.2 Bảng chân trị điều khiển module đèn giao thông
| Tín hiệu 1 (`TLx_A`) | Tín hiệu 2 (`TLx_B`) | Trạng thái đèn |
|---|---|---|
| `0` | `0` | Tắt (`LIGHT_OFF`) |
| `0` | `1` | Vàng (`LIGHT_AMBER`) |
| `1` | `0` | Đỏ (`LIGHT_RED`) |
| `1` | `1` | Xanh (`LIGHT_GREEN`) |

---

## 4. Cấu trúc thư mục
```text
<ten-repo>/
├── Core/
│   ├── Inc/
│   │   ├── main.h
│   │   ├── global.h          # Biến toàn cục, enum trạng thái hệ thống & thông số thời gian
│   │   ├── scheduler.h       # Bộ lập lịch O(1) (Delta Queue) hỗ trợ one-shot task
│   │   ├── software_timer.h  # Bộ định thời mềm (tick 10ms) & đọc thời gian đếm ngược
│   │   ├── button.h          # Đọc và chống dội 4 nút nhấn (nhấn đơn & nhấn giữ)
│   │   ├── traffic_light.h   # Điều khiển 2 cụm đèn giao thông qua tổ hợp 2 bit
│   │   ├── lcd.h             # Giao tiếp màn hình LCD 16x2 qua I2C1
│   │   ├── dht20.h           # Đọc cảm biến nhiệt độ, độ ẩm DHT20 bất đồng bộ qua I2C1
│   │   ├── fsm_automatic.h   # Máy trạng thái chế độ Tự động (AUTO) & chạy nền
│   │   ├── fsm_manual.h      # Máy trạng thái chế độ Bằng tay (MANUAL) & đệm Vàng 2s
│   │   └── fsm_tuning.h      # Máy trạng thái chế độ Chỉnh thời gian (TUNING)
│   └── Src/
│       ├── main.c            # Khởi tạo ngoại vi, đăng ký task vào scheduler & cập nhật LCD
│       ├── global.c
│       ├── scheduler.c
│       ├── software_timer.c
│       ├── button.c
│       ├── traffic_light.c
│       ├── lcd.c
│       ├── dht20.c
│       ├── fsm_automatic.c
│       ├── fsm_manual.c
│       └── fsm_tuning.c
├── <ten-du-an>.ioc           # Cấu hình phần cứng STM32CubeMX
├── .gitignore
└── README.md
```

---

## 5. Hướng dẫn build và nạp chương trình

### 5.1 Mở dự án trên STM32CubeIDE
1. Clone repository về máy:
   ```bash
   git clone https://github.com/Aquaemnha/STM32F103-traffic-light.git
   ```
2. Mở **STM32CubeIDE** $\rightarrow$ **File** $\rightarrow$ **Open Projects from File System...** $\rightarrow$ chọn thư mục dự án vừa clone.

### 5.2 Kiểm tra cấu hình bắt buộc trước khi build
1. **Chống khóa chip khi nạp:** Mở tệp `.ioc`, đảm bảo chọn đúng board **NUCLEO-F103RB** và tại mục **System Core $\rightarrow$ SYS $\rightarrow$ Debug** phải chọn **Serial Wire**.
2. **Timer ngắt 10 ms:** Kiểm tra **TIM2** đã bật ngắt toàn cục trong **NVIC Settings** với thông số $PSC, ARR$ phù hợp tần số $f_{TIM}$ để đạt chu kỳ $T = 10\text{ ms}$.
3. **Bật hỗ trợ in số thực (`%f`) cho LCD:**
   - Vào **Project Properties** (`Alt + Enter`) $\rightarrow$ **C/C++ Build** $\rightarrow$ **Settings** $\rightarrow$ **Tool Settings** $\rightarrow$ **MCU Settings**.
   - Tích chọn **Use float with printf from newlib-nano (`-u _printf_float`)** $\rightarrow$ nhấn **Apply and Close**.

### 5.3 Biên dịch và nạp mạch
1. Nhấn **Build** (`Ctrl + B`) để biên dịch mã nguồn và kiểm tra không có lỗi.
2. Kết nối bo mạch **XNUCLEO-F103RB** với máy tính qua cáp USB ST-LINK.
3. Nhấn **Run** (`F11`) hoặc **Debug** để nạp chương trình xuống vi điều khiển.

---

## 6. Hướng dẫn vận hành & Thao tác nút nhấn
Trên giao diện người dùng, 4 nút nhấn được đánh số từ **1 đến 4** (tương ứng `BTN_0` đến `BTN_3` trong mã nguồn). Khi mới cấp nguồn, hệ thống mặc định chạy chế độ **AUTO** ($T_{\text{Đỏ}} = 5\text{s}, T_{\text{Xanh}} = 3\text{s}, T_{\text{Vàng}} = 2\text{s}$).

| Nút nhấn | Chế độ Tự động (`AUTO`) | Chế độ Bằng tay (`MANUAL`) | Chế độ Chỉnh thời gian (`TUNING`) |
|---|---|---|---|
| **Nút 1**<br>(`D7 / PA8` - `BTN_0`) | Chuyển sang chế độ **Bằng tay** (vào thẳng pha Xanh hiện tại; nếu đang ở pha Vàng sẽ bật đệm Vàng 2 tuyến trong 2s trước khi vào pha ổn định). | Chuyển sang chế độ **Chỉnh thời gian** (bắt đầu tại chỉnh đèn Xanh `TUN_GREEN`; đèn nền vẫn chạy chu kỳ `AUTO` cũ). | Chuyển lần lượt từ chỉnh Xanh (`TUN_GREEN`) $\rightarrow$ chỉnh Vàng (`TUN_AMBER`) $\rightarrow$ thoát về **Tự động** (`AUTO`). |
| **Nút 2**<br>(`D8 / PA9` - `BTN_1`) | *Không tác dụng.* | **Đảo pha đèn** giữa Tuyến 1 và Tuyến 2 (đi qua bước đệm đèn Vàng cả 2 tuyến trong 2 giây và khóa nút tạm thời). | **Tăng thời gian** của đèn đang chọn (`+1s`; nhấn giữ tăng nhanh 20 đơn vị/s, khóa trần tại $T_{\text{Đỏ}} = T_{\text{Xanh}} + T_{\text{Vàng}} \le 99\text{s}$). |
| **Nút 3**<br>(`D9 / PC7` - `BTN_2`) | *Không tác dụng.* | **Quay về chế độ Tự động** (giữ nguyên pha đèn hiện tại và nạp lại bộ đếm thời gian). | **Giảm thời gian** của đèn đang chọn (`-1s`; nhấn giữ giảm nhanh, giảm dưới `01s` tự quay vòng về giá trị trần cho phép). |
| **Nút 4**<br>(`D10 / PB6` - `BTN_3`) | *Không tác dụng.* | *Không tác dụng.* | **Lưu thông số** vừa chỉnh (LCD hiện chữ `SAVED` ở góc phải dưới và cập nhật $T_{\text{Đỏ}} = T_{\text{Xanh}} + T_{\text{Vàng}}$). |

*(Lưu ý: Khi thoát từ `TUNING` về `AUTO`, nếu có xác nhận lưu thông số mới bằng Nút 4, hệ thống sẽ bật đèn Vàng cả 2 tuyến trong 2 giây trước khi bắt đầu chu kỳ mới; nếu không lưu, hệ thống nối tiếp liền mạch nhịp `AUTO` đang chạy nền).*

---

## 7. Quy ước làm việc Git
- `main`: phiên bản ổn định dùng để gắn tag nộp bài (`v1.0-final`).
- `dev`: nhánh tích hợp phần việc của cả nhóm.
- `feature/<ten-chuc-nang>`: nhánh phát triển từng module riêng biệt.
- Quy ước đặt tên: tên tệp và hàm dùng chữ thường nối bằng dấu gạch dưới (`scheduler.c`, `software_timer.c`, `fsm_automatic.c`).
- Commit mô tả rõ thay đổi (ví dụ: `scheduler: add one-shot task support`), mỗi thành viên tự commit bằng tài khoản cá nhân.
