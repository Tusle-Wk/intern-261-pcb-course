# ESP32-P4 Edge AI Board

Board phát triển tự thiết kế xoay quanh **ESP32-P4**, kèm camera MIPI CSI, micro số I2S, cảm biến môi trường, thẻ nhớ microSD và module **ESP32-C6** để có Wi-Fi 6 / Bluetooth LE. Toàn bộ schematic và PCB được vẽ bằng **KiCad 10**.

<table>
  <tr>
    <td align="center"><img src="docs/project_esp32_front.png" alt="PCB 3D mặt trước" width="100%"><br><sub>Mặt trước</sub></td>
    <td align="center"><img src="docs/project_esp32_back.png" alt="PCB 3D mặt sau" width="100%"><br><sub>Mặt sau</sub></td>
  </tr>
</table>

Đây là project PCB cá nhân của tôi, được thực hiện trong khóa intern thiết kế PCB thuộc MLIoT Lab - Machine Learning & IoT Research tổ chức do ThS. Nguyễn Khánh Lợi chủ nhiệm lab

---

## Mục lục

- [Board dùng để làm gì](#board-dùng-để-làm-gì)
- [Thông số chính](#thông-số-chính)
- [Sơ đồ khối](#sơ-đồ-khối)
- [Nguồn](#nguồn)
- [Ngoại vi và gán chân](#ngoại-vi-và-gán-chân)
- [Cấu trúc schematic](#cấu-trúc-schematic)
- [Hình ảnh PCB](#hình-ảnh-pcb)
- [Nạp firmware](#nạp-firmware)
- [Cấu trúc repo](#cấu-trúc-repo)
- [Mở project](#mở-project)

---

## Board dùng để làm gì

ESP32-P4 là SoC RISC-V hai nhân của Espressif, mạnh về xử lý hình ảnh và đa phương tiện (có giao tiếp MIPI CSI/DSI) nhưng **không tích hợp Wi-Fi/Bluetooth**. Board này ghép P4 với một ESP32-C6 làm bộ phát không dây, tạo thành một node **Edge AI** có thể vừa nhìn, vừa nghe, vừa đo môi trường rồi xử lý tại chỗ và gửi kết quả đi.

Một số ứng dụng board hướng tới:

| Ứng dụng | Ngoại vi sử dụng |
|---|---|
| Camera AI tại biên: phát hiện người/vật thể, đếm, giám sát khu vực | Camera MIPI CSI, ESP32-P4 |
| Nhận diện giọng nói, keyword đánh thức, phát hiện âm thanh bất thường | Micro INMP441 (I2S) |
| Trạm giám sát môi trường: nhiệt độ, độ ẩm, áp suất | BME280 (I2C) |
| Ghi log dữ liệu, lưu ảnh/âm thanh khi mất kết nối | Thẻ microSD (SDIO 4 bit) |
| Node IoT gửi dữ liệu lên server/cloud (MQTT, HTTP) | ESP32-C6 (Wi-Fi 6 / BLE) qua ESP-Hosted |
| Board học tập để làm quen ESP-IDF, MIPI, I2S, SDIO trên ESP32-P4 | Toàn bộ board |

Các ngoại vi được kết hợp để một board có thể chạy trọn một bài toán: thu dữ liệu (ảnh, âm thanh, môi trường) → suy luận model AI ngay trên P4 → lưu thẻ nhớ và/hoặc gửi kết quả qua Wi-Fi.

---

## Thông số chính

| Hạng mục | Chi tiết |
|---|---|
| Vi điều khiển chính | ESP32-P4 |
| Kết nối không dây | ESP32-C6-MINI-1 (Wi-Fi 6, Bluetooth LE), giao tiếp với P4 qua SDIO 4 bit |
| Bộ nhớ chương trình | Flash ngoài W25Q128JVS 16 MB (QSPI) |
| Clock | Thạch anh 40 MHz |
| Nguồn vào | 5 V từ cổng USB-C, có polyfuse và chống ESD |
| Nạp / debug | USB-C (USB Serial/JTAG của ESP32-P4) |
| Camera | Đầu nối FPC 15 chân, MIPI CSI 2 lane (kiểu camera Raspberry Pi) |
| Âm thanh | Micro số MEMS INMP441 (I2S) |
| Cảm biến | BME280: nhiệt độ, độ ẩm, áp suất (I2C, địa chỉ 0x76) |
| Lưu trữ | Khe microSD (SDIO 4 bit) |
| Giao tiếp người dùng | Nút BOOT và RESET của P4, nút BOOT của C6, nút người dùng, LED người dùng |
| PCB | 4 lớp, khoảng 43 × 74 mm, dày 1.6 mm |
| Công cụ thiết kế | KiCad 10 |

---

## Sơ đồ khối

```mermaid
flowchart LR
    USB["USB-C<br/>5 V + USB 2.0 FS"] -->|VBUS| FUSE["Polyfuse<br/>MF-MSMF250/16"]
    FUSE --> BUCK["Buck 5 V → 3.3 V<br/>MT1470"]
    BUCK -->|3V3| DCDC["DC/DC VDD_HP<br/>TLV62569"]
    BUCK -->|3V3| P4
    DCDC -->|"VDD_HP ~1 V"| P4
    USB -->|"D+/D- qua USBLC6"| P4

    P4["ESP32-P4"]

    FLASH["Flash W25Q128JVS"] <-->|QSPI| P4
    XTAL["Thạch anh 40 MHz"] --> P4
    BTN["BOOT / RESET"] --> P4

    P4 <-->|"SDIO 4 bit"| C6["ESP32-C6-MINI-1<br/>Wi-Fi 6 / BLE"]
    P4 <-->|"MIPI CSI 2 lane"| CAM["Camera FPC 15 chân"]
    P4 <-->|I2C| CAM
    P4 <-->|I2C| BME["BME280"]
    P4 <-->|I2S| MIC["Micro INMP441"]
    P4 <-->|"SDIO 4 bit"| SD["Khe microSD"]
    P4 <-->|GPIO| UI["LED + nút người dùng"]
```

---

## Nguồn

| Đường nguồn | Linh kiện | Ghi chú |
|---|---|---|
| +5V | Cổng USB-C J1, polyfuse F1 | Điện trở 5.1 kΩ trên CC1/CC2 để nguồn USB-C cấp 5 V |
| 3V3 | Buck MT1470 (U4), 5 V → 3.3 V | Cấp cho ESP32-P4, ESP32-C6, BME280, INMP441, microSD và các điện trở kéo. Flash được cấp qua chân VDDO_FLASH của P4 |
| VDD_HP | Buck TLV62569 (U3), 3.3 V vào | Nguồn lõi của ESP32-P4, do P4 điều khiển qua chân EN_DCDC và FB_DCDC, kèm cầu hồi tiếp 2 × 499 kΩ và tụ 22 pF |

Các chân nguồn của ESP32-P4 (VDD_LP, VDD_IO, VDD_HP, VDD_LDO, VDDO_FLASH, VDDO_PSRAM, VDD_MIPI_DPHY, ...) đều có tụ lọc riêng đặt sát chân chip. Đường USB D+/D- được bảo vệ ESD bằng USBLC6-2SC6 và có điện trở nối tiếp 22 Ω.

---

## Ngoại vi và gán chân

Số trong ngoặc là số chân vật lý của ESP32-P4.

| Thiết bị | Giao thức | Chân ESP32-P4 |
|---|---|---|
| Cổng USB-C | USB 2.0 Full-Speed (USB Serial/JTAG) | D- GPIO24 (52), D+ GPIO25 (53) |
| Nút BOOT | Chân strapping | GPIO35 (66); GPIO36 (68) kéo lên 3V3 |
| Nút RESET | Enable chip | CHIP_PU (103) |
| ESP32-C6-MINI-1 | SDIO 4 bit, firmware ESP-Hosted | CLK GPIO18 (19), CMD GPIO19 (20), D0–D3 GPIO14–17 (15–18), EN của C6 GPIO54 (98) |
| Camera MIPI | MIPI CSI 2 lane + I2C | CSI chân 42–47, CSI_REXT (48); SDA GPIO22 (24), SCL GPIO23 (25); CAM_EN GPIO49 (92), CAM_IO1 GPIO50 (93) |
| Micro INMP441 | I2S | BCLK GPIO6 (6), WS GPIO7 (7), DATA GPIO8 (8) |
| BME280 | I2C (địa chỉ 0x76), chung bus với camera, kéo lên 4.7 kΩ | SDA GPIO22 (24), SCL GPIO23 (25) |
| Khe microSD | SD/MMC slot 0, 4 bit | D0–D3 GPIO39–42 (80–83), CLK GPIO43 (84), CMD GPIO44 (86) |
| LED người dùng | GPIO | GPIO12 (13) |
| Nút người dùng | GPIO | GPIO13 (14) |

Header J4 (1×6, 2.54 mm) dùng để nạp firmware cho ESP32-C6:

| Chân J4 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Tín hiệu | GND | 3V3 | C6_TX | C6_RX | C6_EN | C6_BOOT |

C6_TX và C6_RX được đặt tên theo phía ESP32-C6, nên mạch USB-UART phải nối chéo: TX của USB-UART vào chân 4 (C6_RX), RX của USB-UART vào chân 3 (C6_TX).

---

## Cấu trúc schematic

Schematic được chia thành 3 sheet phân cấp, nối với nhau bằng global label:

| Sheet | File | Nội dung |
|---|---|---|
| Power/Flash | `Power.kicad_sch` | USB-C, polyfuse, chống ESD, buck 5 V → 3.3 V, DC/DC VDD_HP, thạch anh, flash ngoài, nút BOOT/RESET, tụ lọc các chân nguồn của P4 |
| MCU | `mcu.kicad_sch` | ESP32-P4, điện trở MIPI REXT, pull-up strapping, gán GPIO cho ngoại vi |
| NgoaiVi | `ngoaivi.kicad_sch` | ESP32-C6 và header nạp J4, nút BOOT của C6, đầu nối camera, micro INMP441, BME280, khe microSD, LED và nút người dùng |

---

## Hình ảnh PCB

![Layout PCB mặt trên và mặt dưới](docs/pcb_layout.png)

Bố trí linh kiện:

- Mặt trên chứa các linh kiện lớn: ESP32-P4 ở giữa board, ESP32-C6 phía trên, flash ngay dưới P4, đầu nối camera dọc mép trái, USB-C ở giữa mép dưới, khe microSD ở góc phải dưới.
- Khoảng 20 mm trên cùng của board để trống cho ăng-ten của ESP32-C6 (vùng cấm đi dây trên cả 4 lớp).
- Mặt dưới chứa điện trở, tụ lọc, hai cuộn cảm của mạch buck (nằm ngay dưới U3 và U4), polyfuse và chip chống ESD USB.

---

## Nạp firmware

**ESP32-P4** (qua cổng USB-C):

1. Cắm USB-C vào máy tính.
2. Giữ nút **BOOT**, nhấn rồi thả **RESET**, sau đó thả BOOT để vào chế độ download.
3. Nạp bằng ESP-IDF, ví dụ: `idf.py -p <PORT> flash monitor`.

**ESP32-C6** (qua header J4, cần một mạch USB-UART 3.3 V):

1. Nối GND, TX, RX của USB-UART với J4 theo kiểu nối chéo (TX vào chân 4, RX vào chân 3). Chỉ nối chân 3V3 của J4 khi board chưa được cấp nguồn từ USB-C.
2. Giữ nút **BOOT của C6** trong lúc reset C6 để vào chế độ download.
3. Nạp firmware slave ESP-Hosted để C6 làm bộ Wi-Fi/BLE cho P4 qua SDIO.

---

## Cấu trúc repo

```
.
├── project_esp32.kicad_pro   # File project KiCad
├── project_esp32.kicad_sch   # Sheet gốc, chứa 3 sheet con
├── Power.kicad_sch           # Sheet nguồn, flash, clock, USB-C
├── mcu.kicad_sch             # Sheet ESP32-P4
├── ngoaivi.kicad_sch         # Sheet ngoại vi
├── project_esp32.kicad_pcb   # Layout PCB 4 lớp
├── docs/                     # Ảnh 3D mặt trước, mặt sau và ảnh layout PCB
└── lib/
    ├── kicad-libraries-main/ # Thư viện KiCad của Espressif (symbol, footprint, 3D)
    ├── INMP441ACEZ-R7.*      # Symbol, footprint, 3D của micro INMP441
    └── MIC_INMP441ACEZ-R7.kicad_mod
```

---

## Mở project

1. Cài **KiCad 10** trở lên (file được lưu bằng KiCad 10, phiên bản cũ hơn không mở được).
2. Clone repo:
```bash
   git clone https://github.com/Tusle-Wk/intern-261-pcb-course.git
```
3. Thêm thư viện Espressif: cài qua **Plugin and Content Manager** của KiCad, hoặc thêm thủ công `lib/kicad-libraries-main/symbols/Espressif.kicad_sym` và `lib/kicad-libraries-main/footprints/Espressif.pretty` vào Symbol/Footprint Libraries.
4. Thêm symbol và footprint INMP441 trong thư mục `lib/` theo hướng dẫn ở `lib/how-to-import.htm`.
5. Mở `project_esp32.kicad_pro`.

---

## Tác giả

**Nguyễn Trí Tú** ([Tusle-Wk](https://github.com/Tusle-Wk)) – Khoa Khoa học và Kỹ thuật Máy tính, Trường Đại học Bách khoa – ĐHQG TP.HCM
