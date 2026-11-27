# STM32F407VET6 Development Board

Board phát triển dùng vi điều khiển **STM32F407VET6** (ARM Cortex‑M4F, 168 MHz, 512 KB Flash, 192 KB RAM, LQFP‑100). Trên board có sẵn nguồn 12 V, mạch nạp ST‑LINK, cổng USB‑C để giao tiếp UART và các khối ngoại vi để thực hành: GPIO, I2C, SPI, ADC, UART và điều khiển động cơ DC bằng PWM.

Board được thiết kế bằng **KiCad 10**.

| Thông số | Giá trị |
|---|---|
| Kích thước | 100 × 100 mm |
| Số lớp | 4 lớp, dày 1,6 mm |
| Số linh kiện | 152 |
| Nguồn vào | 12 VDC (jack DC 5,5 × 2,5 mm, cực dương ở giữa), adapter ≥ 3 A |
| Nguồn trên board | 5 V (buck 2 A) và 3,3 V (LDO 800 mA) |
| Nạp và debug | ST‑LINK‑V3MODS có sẵn trên board, hoặc header SWD ngoài |

---

## Sơ đồ khối

```
 12 V DC ──► F1 1A ──► D1 (chống ngược cực) ──► Buck AP63205 ──► 5 V ──► LDO TLV1117 ──► 3,3 V
   │                                                              │                     │
   │                                                              └► MQ‑2 (heater)      └► MCU + ngoại vi
   └──► F2 3A ──► D9 ──► VM ──► DRV8874 (cầu H) ──► Động cơ DC 12 V + encoder

                          ┌──────────── STM32F407VET6 ─────────────┐
 ST‑LINK‑V3MODS ◄─SWD─────┤                                        ├── I2C1 ──► MPU‑6050 (IMU 6 trục)
 Header SWD ngoài ◄─SWD───┤                                        ├── SPI2 ──► Khe thẻ microSD
 USB‑C ◄─ CP2102N ◄─UART──┤                                        ├── ADC  ──► Cảm biến khí MQ‑2
 6 LED + 6 nút nhấn ◄─────┤                                        ├── TIM  ──► PWM + encoder động cơ
 4 header GPIO ◄──────────┤                                        │
                          └────────────────────────────────────────┘
```

---

## Các khối chức năng

Schematic gồm 7 trang, mỗi trang là một khối chức năng.

### 1. Nguồn, MCU và debug (`STM32F407VE_Power_Debug.kicad_sch`)

**Nguồn vào và bảo vệ**
- Jack DC **J1** (Same Sky PJ‑102BH) nhận 12 V. Cầu chì **F1** 1 A bảo vệ nhánh logic.
- Diode Schottky **D1** (B340A, 3 A / 40 V) mắc nối tiếp để **chống cắm ngược cực**.

**Buck 12 V → 5 V**
- **U1 – AP63205WU** là bộ buck đồng bộ, ngõ ra cố định 5 V, dòng 2 A, tần số 1,1 MHz, đóng gói TSOT‑23‑6.
- Cuộn cảm **L1** 4,7 µH có bọc chắn (Bourns SRP6060FA, Isat ≥ 3,5 A). Tụ ngõ ra 2 × 22 µF X7R.

**LDO 5 V → 3,3 V**
- **U2 – TLV1117LV33** ổn áp 3,3 V, tối đa 800 mA. Thiết kế dự trù tải 3,3 V tối đa 500 mA, khi đó LDO toả nhiệt P = (5 − 3,3) × 0,5 ≈ 0,85 W.
- LED **D2** báo nguồn. Header **J2** đưa 5 V / 3,3 V / GND ra ngoài. Có test point cho VIN, GND, 5 V và 3,3 V.

**STM32F407VET6 (U3)**
- Mỗi chân VDD (11, 19, 28, 50, 75, 100) có một tụ 100 nF đặt ngay mặt dưới (bottom), sát chân IC.
- VDDA được lọc riêng qua R2 0 Ω cùng tụ 1 µF và 100 nF.
- VCAP1 và VCAP2 dùng tụ 2,2 µF X7R/X5R (ESR < 2 Ω), **không được nối lên 3,3 V**.
- **BOOT0** kéo xuống bằng điện trở 10 k. Cắm jumper **JP1** để vào bootloader (bình thường để hở JP1).
- Nút **SW1** dùng để RESET. Chân NRST nối được với cả ST‑LINK trên board và mạch nạp ngoài.
- Board không gắn thạch anh ngoài: MCU chạy bằng dao động nội HSI (16 MHz, PLL nâng lên 168 MHz). Các chân PH0/PH1 và PC14/PC15 được đưa ra header J6 để dùng làm GPIO.

**Nạp và debug**
- **U4 – STLINK‑V3MODS** là module ST‑LINK chính hãng loại hàn dán (32 pad castellated), có sẵn cổng USB Micro‑B. Cổng USB này chỉ cấp nguồn cho module ST‑LINK.
- 5 jumper **JP2–JP6** ("FIT FOR DEBUG") nối các tín hiệu SWDIO / SWCLK / SWO / NRST / VREF từ ST‑LINK sang MCU. Khi tháo hết 5 jumper, có thể dùng mạch nạp ngoài qua header **J3** (6 chân 2,54 mm: 3V3, GND, NRST, SWO, SWCLK, SWDIO).
- Tốc độ SWD khuyến nghị: 100–400 kHz.

### 2. GPIO (`gpio.kicad_sch`)

| Chức năng | Chân MCU | Ghi chú |
|---|---|---|
| LED1 … LED6 (đỏ) | PE8, PE10, PE12, PE14, PB10, PB12 | Điện trở hạn dòng 1 k. Jumper JP7–JP11, JP17 để bật/tắt từng LED |
| BTN1 … BTN6 | PE7, PE9, PE11, PE13, PE15, PB11 | Điện trở kéo 10 k, tụ 4,7 µF chống dội phím. Jumper JP12–JP16, JP18 để ngắt từng nút |

Mỗi LED và mỗi nút đều có jumper riêng. Tháo jumper ra thì chân đó trở thành GPIO tự do, không bị LED hay nút nhấn kéo tải.

Bốn header 2 hàng 2,54 mm đưa hầu hết các chân còn trống ra ngoài:

| Header | Chân |
|---|---|
| J4 (2×6) | PA8, PC6–PC9, PD10–PD15 |
| J5 (2×5) | PA3–PA7, PC4, PC5, PB0, PB1 |
| J6 (2×4) | PC13–PC15, PH0, PH1, PC1–PC3 |
| J7 (2×9) | PA11, PA12, PA15, PC10–PC12, PD0–PD7, PB4–PB7 |

### 3. I2C – IMU MPU‑6050 (`i2c.kicad_sch`)
- **U5 – MPU‑6050**: cảm biến gia tốc 3 trục và con quay hồi chuyển 3 trục, đóng gói QFN‑24.
- **I2C1**: SCL = **PB8**, SDA = **PB9**, điện trở kéo lên 4,7 k. Chân ngắt INT đưa về **PE0**.
- Các tụ theo datasheet: REGOUT 100 nF, CPOUT 2,2 nF / 50 V, tụ lọc nguồn 100 nF và 10 nF.

### 4. SPI – thẻ microSD (`spi.kicad_sch`)
- **J10**: khe thẻ microSD Molex 104031‑0811, có chân phát hiện thẻ.
- **SPI2**: SCK = **PB13**, MISO = **PB14**, MOSI = **PB15**, CS = **PD8**. Chân phát hiện thẻ (Card Detect) đưa về **PD9**.
- Mọi đường tín hiệu đều có điện trở kéo lên 10 k theo khuyến nghị cho thẻ SD. Nguồn thẻ có tụ 10 µF và 100 nF.

### 5. ADC – cảm biến khí MQ‑2 (`adc.kicad_sch`)
- **U6 – MQ‑2**: cảm biến khí gas, khói, LPG. Heater dùng nguồn 5 V.
- Điện trở tải R_L = R33 + R34 = 2 k + 3 k = 5 k. Cầu chia này còn hạ điện áp tín hiệu (tối đa 5 V) xuống còn **3/5 ≈ 3 V** trước khi vào **PA2** (ADC123_IN2), để không vượt ngưỡng 3,3 V của ADC.
- Công thức tính điện trở cảm biến: `Rs = (Vc / V_RL − 1) × R_L`.

### 6. UART – USB‑C (`uart.kicad_sch`)
- **U7 – CP2102N**: chuyển đổi USB sang UART. TX/RX nối với **PA9 / PA10** (USART1 của STM32F407).
- **J11**: cổng USB‑C 16 chân (GCT USB4105). Hai điện trở 5,1 k trên CC1 và CC2 giúp board được nhận là thiết bị USB (sink).
- **U8 – USBLC6‑2SC6** chống tĩnh điện (ESD) cho hai đường D+ và D−.
- Cầu chia R37/R38 (22,1 k / 47,5 k) cho CP2102N biết VBUS có điện hay không. Lưu ý CP2102N lấy nguồn từ 3,3 V của board, nên board phải được cấp nguồn 12 V thì USB‑UART mới chạy.

### 7. PWM – động cơ DC 12 V và encoder (`driver_tải.kicad_sch`)
- **U9 – DRV8874** (TI): driver cầu H, chịu tối đa 37 V / 6 A đỉnh. Có sẵn mạch đo dòng IPROPI và giới hạn dòng.
- Nguồn động cơ lấy thẳng từ 12 V qua cầu chì **F2** 3 A và diode **D9** (B340B), tách riêng khỏi nhánh logic.
- Tín hiệu điều khiển:

| Chân DRV8874 | Chân MCU | Chức năng |
|---|---|---|
| EN/IN1 | PE6 (TIM9_CH2) | PWM |
| PH/IN2 | PE5 (TIM9_CH1) | Chiều quay hoặc PWM |
| nSLEEP | PE4 | Bật/tắt driver |
| nFAULT | PE3 | Báo lỗi (quá dòng, quá nhiệt) |
| IPROPI | PC0 (ADC) | Đo dòng động cơ |

- **Giới hạn dòng**: cầu chia R42/R43 tạo V_REF = 1,204 V, R_IPROPI = 1,5 k, nên ngưỡng ngắt I_trip ≈ **1,78 A** (A_IPROPI = 450 µA/A).
- **Encoder**: header **J13** (3V3, GND, A, B), điện trở kéo lên 10 k và điện trở nối tiếp 1 k, đưa về **PA0 / PA1** (TIM2/TIM5 CH1–CH2, dùng chế độ đọc encoder).
- Động cơ dùng thử: **JGB37‑520, 12 V, 333 rpm, tỉ số truyền 1:30**, nối vào terminal **J12** (bước chân 5,08 mm).

---

## Bảng chân MCU

| Ngoại vi | Chân |
|---|---|
| SWD | PA13 (SWDIO), PA14 (SWCLK), PB3 (SWO), NRST |
| USART1 ↔ CP2102N | PA9 (TX), PA10 (RX) |
| I2C1 ↔ MPU‑6050 | PB8 (SCL), PB9 (SDA), PE0 (INT) |
| SPI2 ↔ microSD | PB13 (SCK), PB14 (MISO), PB15 (MOSI), PD8 (CS), PD9 (CD) |
| ADC ↔ MQ‑2 | PA2 |
| DRV8874 | PE6, PE5 (PWM), PE4 (nSLEEP), PE3 (nFAULT), PC0 (IPROPI) |
| Encoder | PA0, PA1 |
| LED | PE8, PE10, PE12, PE14, PB10, PB12 |
| Nút nhấn | PE7, PE9, PE11, PE13, PE15, PB11 |
| BOOT | BOOT0 (JP1), PB2 (BOOT1) |

---

## Kỹ thuật thiết kế PCB

- **4 lớp**:

  | Lớp | Vai trò |
  |---|---|
  | F.Cu | Tín hiệu và linh kiện |
  | In1.Cu | Mặt phẳng **GND** liền |
  | In2.Cu | Mặt phẳng **+3V3** |
  | B.Cu | Tín hiệu và tụ decoupling |

  Có mặt phẳng GND liền ngay dưới lớp tín hiệu, nên đường dòng hồi (return path) ngắn, ít nhiễu (EMI) và trở kháng nguồn thấp.
- **Độ rộng đường mạch**: tín hiệu 0,2 mm, nguồn 0,3–0,4 mm, nguồn dòng lớn (12 V, động cơ) 0,6–1,2 mm.
- **Via**: đường kính 0,6 mm, lỗ khoan 0,3 mm (69 via).
- **Decoupling**: tụ 100 nF dạng 0402 đặt mặt dưới, ngay dưới từng cặp VDD/VSS của MCU, để vòng dòng (loop) ngắn nhất.
- **Tách nguồn động cơ và nguồn logic**: mỗi nhánh có cầu chì và diode riêng, tụ bulk riêng. Cách này hạn chế nhiễu từ động cơ lan sang MCU.
- **Bảo vệ**: chống ngược cực, cầu chì ở cả hai nhánh, ESD cho USB, driver động cơ tự giới hạn dòng.
- **Dễ debug**: có test point cho các đường nguồn, jumper để ngắt từng ngoại vi, và hai cách nạp (ST‑LINK trên board hoặc SWD ngoài).
- **Luật DRC riêng**: file `STM32F407VE_Power_Debug.kicad_dru` cho phép hole clearance 0,19 mm bên trong footprint USB‑C J11. Lý do là pad vỏ (shell) của chính footprint này nằm cách lỗ định vị NPTH 0,194 mm.

---

## Cấu trúc thư mục

```
STM32F407VET6/
├─ STM32F407VE_Power_Debug.kicad_pro   File project (mở file này bằng KiCad 10)
├─ STM32F407VE_Power_Debug.kicad_sch   Trang chính: nguồn, MCU, debug
├─ STM32F407VE_Power_Debug.kicad_pcb   Layout PCB
├─ STM32F407VE_Power_Debug.kicad_dru   Luật DRC riêng
├─ gpio / i2c / spi / adc / uart / driver_tải .kicad_sch   Các trang ngoại vi
├─ BOM.csv                              Danh sách linh kiện
├─ fp-lib-table, sym-lib-table          Khai báo thư viện của project
└─ library/
   ├─ symbols/            Thư viện symbol (Reference.kicad_sym)
   ├─ footprints.pretty/  Footprint tự vẽ và footprint từ EasyEDA (thư viện PCB_Task)
   ├─ 3dmodels/           Model 3D (.wrl, .step)
   └─ easyeda_source/     Dữ liệu gốc từ EasyEDA và thông tin nguồn
```

## Cách mở project
1. Cài **KiCad 10** trở lên.
2. Clone repo, rồi mở file `STM32F407VE_Power_Debug.kicad_pro`.
3. Mọi thư viện đều dùng đường dẫn `${KIPRJMOD}`, nên không cần cài thêm thư viện nào.

## Nguồn thư viện
Một số footprint và model 3D (DRV8874, STLINK‑V3MODS, PJ‑102BH, cầu chì, MQ‑2, khe microSD) lấy từ **JLCEDA/EasyEDA Official Library** ([lceda.cn](https://lceda.cn/), [easyeda.com](https://easyeda.com)) và được chuyển sang KiCad bằng easyeda2kicad. Chi tiết xem [library/easyeda_source/README.md](library/easyeda_source/README.md).
