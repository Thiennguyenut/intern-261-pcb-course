# Thư viện tải từ EasyEDA

Ngày kiểm tra 07/11/2026.

Nguồn của bộ dữ liệu là **JLCEDA/EasyEDA Official Library**. [JLCEDA](https://lceda.cn/) và [EasyEDA](https://easyeda.com/).

Đã tải file JSON gốc qua EasyEDA API và chuyển footprint sang định dạng KiCad bằng easyeda2kicad 1.0.1. Mỗi linh kiện có model STEP và WRL tải từ EasyEDA. Thông tin nguồn và bản quyền gốc được giữ trong EasyEDA_source và sources.json.

| Linh kiện | Mã LCSC | Footprint EasyEDA | Nguồn |
|---|---|---|---|
| DRV8874PWPR | C1855818 | HTSSOP-16_L5.0-W4.4-P0.65-LS6.4-BL-EP | [EasyEDA](https://easyeda.com/component/7384bdd1e05a4b1a8e1bd8e8948bd536) |
| STLINK-V3MODS | C2680635 | COMM-SMD_STLINK-V3MODS_1 | [EasyEDA](https://easyeda.com/component/3fc9145b55e348d7b9396e296975bbc4) |
| PJ-102BH | C3095964 | DC-IN-TH_PJ-102AH | [EasyEDA](https://easyeda.com/component/ea3eefb1b5104a55ac1a029c96d1bef8) |
| 0451001.MRL | C3099 | FUSE-SMD_L6.1-W2.6 | [EasyEDA](https://easyeda.com/component/b0393b6fb33389b198512dd11c6a2639) |
| MQ-2 | C99296 | SENSOR-TH_MQ-2 | [EasyEDA](https://easyeda.com/component/9b598065f76e4e07a3ac8191680813c6) |

## File và cách mở

- library/footprints.pretty chứa 5 footprint EasyEDA này (gộp chung với footprint khác của project).
- library/3dmodels chứa các file STEP và WRL (gộp chung với model 3D khác của project).
- library/easyeda_source (thư mục này) chứa 5 file JSON gốc từ API.
- sources.json ghi mã linh kiện, UUID, nguồn và thông tin bản quyền.

Thư viện footprint đã được khai báo sẵn trong fp-lib-table với tên PCB_Task (chung cho mọi footprint của project). Đường dẫn model dùng ${KIPRJMOD}/library/3dmodels để đi cùng project.

## Kiểm tra sơ bộ trước khi dùng

Đã xác nhận số pad điện là MQ-2 6, DRV8874 17 gồm EP, PJ-102BH 3, STLINK-V3MODS 32 và F1 2. KiCad đọc được cả 5 footprint. Việc tải và chuyển định dạng hoàn tất, review để chế tạo vẫn cần đối chiếu datasheet và linh kiện mua thực tế.

| Linh kiện | Điểm đối chiếu |
|---|---|
| PJ-102BH | Mã C3095964 đúng PJ-102BH nhưng EasyEDA đặt tên footprint dùng chung DC-IN-TH_PJ-102AH. Ba tâm lỗ tương ứng với bản hiện có sau xoay và dời gốc. Đầu cắm đúng mã BH dùng tâm 2,5 mm. |
| STLINK-V3MODS | 32 pad có kích thước 1,90×1,07 mm, pitch khoảng 1,27 mm. Gốc tọa độ khác bản đang dùng, cần xem cạnh USB và số pad trước placement. |
| DRV8874PWPR | Pad 17 của EasyEDA 3,55×2,46 mm. Bản hiện tại dùng pad đồng 3,4×5 mm và cửa mask/paste nhỏ hơn theo TI. Cần review land pattern PWP0016J và thermal vias trước khi đổi. |
| MQ-2 | 6 lỗ khoan khoảng 1,3 mm. Tâm lỗ trong nguồn EasyEDA có độ bất đối xứng nhỏ so với hình học lý tưởng của bản hiện tại. Cần đối chiếu bản vẽ của đúng hãng sensor sẽ mua. |
| 0451001.MRL | Footprint SMD 2 pad, model thân khoảng 6,1×2,6 mm. Review pad với bản vẽ 451/453. |

Trạng thái tích hợp vào schematic vẫn theo các footprint đang gán. Bộ thư viện tải về này được lưu riêng để xem và review.


## Bổ sung 25/11/2026

Model 3D của khay microSD J10 (Molex 104031-0811, LCSC C585350) lấy từ **JLCEDA/EasyEDA Official Library** ([JLCEDA](https://lceda.cn/), [EasyEDA](https://easyeda.com/)). EasyEDA không có bản STEP cho model này, nên đã tải bản OBJ (EasyEDA_source/SIM-SMD_8P-1040310811.obj) và chuyển sang EasyEDA.3dshapes/SIM-SMD_8P-1040310811.wrl. Board vẫn dùng footprint KiCad microSD_HC_Molex_104031-0811; model xoay 180° và lệch (0.033, 0.013) mm cho khớp pad.
