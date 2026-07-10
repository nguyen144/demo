# HƯỚNG DẪN CHI TIẾT CẤU TRÚC VÀ CHỨC NĂNG FIRMWARE
## Thiết Bị IoT Giám Sát Khí Gas (LPG) & Bụi Mịn PM2.5 (ESP32-C3 SuperMini)

Tài liệu này giải thích chi tiết cấu trúc thư mục, chức năng của từng file mã nguồn, sơ đồ kết nối phần cứng và luồng vận hành của hệ thống firmware.

---

## 1. GIỚI THIỆU VỀ PLATFORMIO & HƯỚNG DẪN BẮT ĐẦU

### PlatformIO là gì?
**PlatformIO** là một hệ sinh thái mã nguồn mở thế hệ mới dành cho phát triển các ứng dụng nhúng và IoT (thay thế cho Arduino IDE truyền thống). Nó được tích hợp trực tiếp dưới dạng một tiện ích mở rộng (extension) trên trình soạn thảo mã nguồn **Visual Studio Code (VS Code)**. 

Những ưu điểm vượt trội khi sử dụng PlatformIO cho dự án này:
* **Quản lý thư viện tự động**: Các thư viện phụ thuộc như `Adafruit SSD1306` hay `Adafruit GFX` được khai báo trực tiếp trong file cấu hình [platformio.ini](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/platformio.ini). PlatformIO sẽ tự động tải xuống các thư viện này từ internet về máy khi bạn mở dự án, giúp loại bỏ hoàn toàn việc tìm kiếm và cài đặt thủ công.
* **Hỗ trợ gợi ý code thông minh (IntelliSense)**: Tự động hoàn thành mã nguồn, gợi ý hàm và tham số, hiển thị lỗi cú pháp thời gian thực giúp lập trình viên viết code nhanh hơn và giảm thiểu sai sót.
* **Cấu hình bo mạch rõ ràng**: Các thông số nạp, tốc độ baud, thư viện đi kèm của chip **ESP32-C3 SuperMini** đều được định nghĩa gọn gàng trong file `platformio.ini`.

### Hướng dẫn cài đặt để sử dụng các file code:
Để mở, chỉnh sửa, biên dịch và nạp code cho thiết bị này, bạn cần cài đặt các công cụ sau:

1. **Cài đặt Visual Studio Code (VS Code)**:
   * Truy cập trang chủ [VS Code](https://code.visualstudio.com/) để tải về và cài đặt phiên bản phù hợp với hệ điều hành của bạn (Windows, macOS, Linux).
2. **Cài đặt Extension PlatformIO IDE**:
   * Mở VS Code lên.
   * Nhấn tổ hợp phím `Ctrl + Shift + X` (hoặc nhấp vào biểu tượng các mảnh ghép ở thanh thanh công cụ bên trái) để mở kho tiện ích mở rộng.
   * Nhập tìm kiếm **"PlatformIO IDE"** và nhấn **Install**. Đợi vài phút để hệ thống tự động tải và cấu hình các công cụ bổ trợ cần thiết. Sau khi cài xong, biểu tượng đầu kiến đặc trưng của PlatformIO sẽ xuất hiện trên thanh công cụ bên trái.
3. **Mở dự án**:
   * Nhấp chọn `File` > `Open Folder...` trên thanh menu của VS Code.
   * Tìm và chọn đúng thư mục `demo` (thư mục chứa file cấu hình [platformio.ini](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/platformio.ini)).
   * PlatformIO sẽ bắt đầu phân tích cấu hình dự án và tự động tải bộ công cụ biên dịch ESP32 cùng các thư viện cần thiết. Tiến trình này chỉ diễn ra trong lần mở đầu tiên.

---

## 2. SƠ ĐỒ KẾT NỐI PHẦN CỨNG (PIN CONFIGURATION)

Các chân GPIO của ESP32-C3 SuperMini được cấu hình trong [include/config.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/include/config.h) như sau:

| Chân ngoại vi | GPIO | Loại tín hiệu | Chức năng |
| :--- | :--- | :--- | :--- |
| **GAS_ADC_PIN** | GPIO4 (ADC1_CH4) | Analog In (0 - 3.1V) | Đọc tín hiệu từ cảm biến khí Gas MQ-2 |
| **DUST_ADC_PIN** | GPIO0 (ADC1_CH0) | Analog In (0 - 3.1V) | Đọc tín hiệu đo nồng độ bụi từ cảm biến GP2Y1010AU0F |
| **DUST_LED_PIN** | GPIO1 | Digital Out | Điều khiển bật/tắt LED hồng ngoại của cảm biến bụi |
| **BUZZER_PIN** | GPIO3 | Digital / LEDC Out | Điều khiển còi báo động (Hỗ trợ cả Active Buzzer & Passive Buzzer) |
| **PGOOD_PIN** | GPIO10 | Digital In | Đọc trạng thái sạc (Power Good) từ khối IC thu hoạch năng lượng LTC3108 |
| **BATTERY_ADC_PIN** | GPIO2 (ADC1_CH2) | Analog In (0 - 3.1V) | Đọc điện áp pin thông qua cầu phân áp để tính phần trăm pin |
| **OLED_SDA_PIN** | GPIO5 | I2C SDA | Chân truyền dữ liệu chuẩn I2C SDA nối màn hình OLED |
| **OLED_SCL_PIN** | GPIO6 | I2C SCL | Chân truyền xung nhịp chuẩn I2C SCL nối màn hình OLED |

---

## 3. BẢN ĐỒ CẤU TRÚC THƯ MỤC FIRMWARE

Thư mục làm việc chính của dự án chứa các file mã nguồn sau:

```
demo/
├── platformio.ini          # File cấu hình môi trường biên dịch của PlatformIO
├── include/
│   └── config.h            # Định nghĩa sơ đồ chân, các ngưỡng cảnh báo, thông số mạng & IoT
└── src/
    ├── main.cpp            # Điểm khởi đầu chương trình, chứa hàm setup() và loop() điều phối chính
    ├── sensors.h / .cpp    # Module đọc dữ liệu và hiệu chuẩn cảm biến (MQ-2, GP2Y1010, sạc, pin)
    ├── display.h / .cpp    # Module khởi tạo, vẽ giao diện OLED SSD1306 & tự động phục hồi kết nối
    ├── alarm.h / .cpp      # Module quản lý nhịp còi báo động (non-blocking) dựa trên mức độ nguy hiểm
    └── iot_client.h / .cpp # Module Wi-Fi, bắt sự kiện mạng và gửi dữ liệu IoT lên ThingSpeak Cloud
```

---

## 4. CHỨC NĂNG CHI TIẾT TỪNG FILE CODE

### 4.1. Cấu hình hệ thống: [include/config.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/include/config.h)
* **Chức năng**: Lưu trữ toàn bộ các hằng số cấu hình hệ thống bao gồm:
  * Bản đồ chân kết nối phần cứng (GPIO).
  * Hệ số phân áp phần cứng (Divider Ratio) để tính toán điện áp thực.
  * Các ngưỡng cảnh báo khí Gas LPG (Mức 1: 900ppm, Mức 2: 3600ppm, Mức 3: 10000ppm).
  * Các ngưỡng cảnh báo bụi mịn PM2.5 theo VN AQI (Mức 1 đến Mức 6 từ 25 - 350 ug/m³).
  * Cấu hình còi báo động (Active/Passive Buzzer, tần số kêu tối ưu `2700Hz`).
  * Thông tin Wi-Fi và các thông số API ghi dữ liệu lên đám mây ThingSpeak.

### 4.2. Chương trình chính: [src/main.cpp](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/main.cpp)
* **Chức năng**: Điều phối toàn bộ hoạt động của thiết bị:
  * `setup()`: Chạy khi khởi động thiết bị. Quản lý luồng làm nóng cảm biến gas trong 20 giây đầu (để tránh dòng điện tăng đột biến gây sụt áp làm reset chip - lỗi Brownout). Sau đó, thực hiện khởi tạo màn hình OLED, kết nối Wi-Fi, chạy quy trình hiệu chuẩn sạch cho các cảm biến, và phục hồi chức năng kiểm tra sụt áp phần cứng (`Brownout Detector`).
  * `loop()`: Chạy tuần hoàn không giới hạn. Lập lịch các tác vụ chạy **phi chặn (non-blocking)** sử dụng hàm `millis()`:
    * Chạy kiểm tra & kết nối lại Wi-Fi ngầm (`runWiFiUpdate`).
    * Chạy cập nhật nhấp nháy còi báo động (`runAlarmUpdate`).
    * Đọc dữ liệu Khí Gas MQ-2 chu kỳ **200ms**.
    * Đọc dữ liệu Bụi mịn PM2.5, Trạng thái sạc PGOOD và Pin chu kỳ **1000ms**.
    * Phân tích các mức độ nguy hiểm, cập nhật chuỗi trạng thái và làm mới màn hình OLED chu kỳ **500ms**.
    * Gửi dữ liệu IoT ThingSpeak với chu kỳ linh hoạt (động): Gửi mỗi **60 giây** ở trạng thái an toàn để tiết kiệm năng lượng, và nâng lên mỗi **15 giây** (tần suất tối đa của ThingSpeak Free) khi phát hiện cảnh báo nguy hiểm.

### 4.3. Module Cảm biến: [src/sensors.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/sensors.h) & [src/sensors.cpp](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/sensors.cpp)
* **Chức năng**: Quản lý phần cứng ADC, thu thập số liệu và tự hiệu chuẩn (Calibration) lúc khởi động:
  * `calibrateVoc()`: Đo liên tiếp 30 mẫu trong không khí sạch để thiết lập điện áp nền `Voc` (điện áp môi trường không bụi) cho cảm biến bụi Sharp GP2Y1010. Nếu cảm biến bị lỗi hoặc chưa cắm, hàm tự động lấy giá trị dự phòng trong `config.h` để tránh chia cho 0.
  * `calibrateR0()`: Đo liên tiếp 30 mẫu trong không khí sạch để tìm điện trở sạch `R0` cho cảm biến khí gas MQ-2 (tính toán dựa trên tỷ lệ `Rs/R0` mặc định trong không khí sạch là `9.83`).
  * `readGas()`: Lấy trung bình 50 mẫu ADC từ chân GPIO4 để lọc nhiễu, nhân hệ số chia áp, tính toán điện trở cảm biến thực tế `Rs`, và áp dụng công thức hàm mũ để quy đổi ra nồng độ khí LPG dạng `ppm`.
  * `readDust()`: Thực hiện quy trình băm xung chính xác theo datasheet của Sharp: bật LED hồng ngoại -> chờ ổn định 280µs -> đọc ADC -> chờ 40µs để hoàn tất lấy mẫu -> tắt LED -> chờ tiếp 9680µs để đảm bảo chu kỳ xung 10ms (100Hz). Kết quả hiệu điện áp được trừ đi `Voc` và nhân hệ số quy đổi ra `ug/m³`.
  * `readBattery()` & `readPgood()`: Đo điện áp pin hiện tại qua ADC chân GPIO2 (quy đổi từ dải 3.0V - 4.2V sang 0% - 100%) và đọc trạng thái chân GPIO10 để xác định nguồn sạc đang hoạt động hay không.

### 4.4. Module Hiển thị: [src/display.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/display.h) & [src/display.cpp](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/display.cpp)
* **Chức năng**: Điều khiển màn hình OLED SSD1306 qua giao tiếp I2C:
  * Hiển thị thông báo tiến trình làm nóng và hiệu chuẩn cảm biến trong quá trình khởi động phần cứng (`showInitMessage`).
  * Vẽ giao diện thông số thời gian thực (`updateDisplay`): phần trăm pin, biểu tượng viên pin động, biểu tượng tia sét sạc pin (khi chân PGOOD được kích hoạt), nồng độ khí LPG (ppm), nồng độ bụi PM2.5 (ug/m³).
  * **Tính năng tự phục hồi kết nối (Hot-plug protection)**: Hệ thống định kỳ quét giao tiếp I2C mỗi 5 giây ngầm. Nếu phát hiện màn hình bị ngắt kết nối vật lý (ví dụ: lỏng dây), hệ thống sẽ ngắt chức năng gửi dữ liệu I2C để tránh treo chip. Khi phát hiện màn hình được cắm trở lại, nó sẽ tự động chạy lại quy trình `display.begin()` để hiển thị tiếp tục bình thường.

### 4.5. Module Cảnh báo: [src/alarm.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/alarm.h) & [src/alarm.cpp](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/alarm.cpp)
* **Chức năng**: Điều khiển còi buzzer phát tín hiệu âm thanh cảnh báo:
  * Hỗ trợ hai loại còi thông qua thiết lập `BUZZER_PASSIVE`:
    * *Còi chủ động (Active Buzzer)*: Chỉ cần kéo chân GPIO lên HIGH để phát tiếng kêu.
    * *Còi thụ động (Passive Buzzer)*: Sử dụng bộ băm tần số phần cứng `LEDC` của ESP32 để phát ra xung vuông với tần số `2700Hz` (tự động tương thích cả phiên bản ESP32 Core v2.x và v3.x).
  * **Thuật toán còi leo thang không nghẽn CPU (Non-blocking alarm escalation)**: Thay vì dùng hàm `delay()` làm đơ hệ thống, module này kiểm tra thời gian trôi qua (`millis()`) để lật trạng thái còi. Chu kỳ nhấp nháy còi (Blink Interval) thay đổi động dựa trên nguồn lỗi và mức độ nguy hại:
    * *Khí Gas*: Cấp 1 (nhấp nháy vừa 400ms) -> Cấp 2 (nhấp nháy nhanh 150ms) -> Cấp 3 (kêu liên tục, không tắt nhịp).
    * *Bụi Mịn*: Cấp 1 (1000ms) -> Cấp 2 (700ms) -> Cấp 3 (500ms) -> Cấp 4 (300ms) -> Cấp 5 (150ms) -> Cấp 6 (kêu liên tục).
    * Cảnh báo khí Gas có mức ưu tiên cao nhất so với cảnh báo bụi.

### 4.6. Module Wi-Fi & IoT: [src/iot_client.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/iot_client.h) & [src/iot_client.cpp](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/src/iot_client.cpp)
* **Chức năng**: Xử lý giao thức mạng Wi-Fi và đẩy dữ liệu lên ThingSpeak Cloud:
  * `initWiFi()`: Thiết lập chế độ STA, tắt cấu hình tiết kiệm năng lượng (`WiFi.setSleep(false)`) nhằm ngăn chặn việc chip tự động ngắt kết nối do ngủ sâu. Đồng thời đăng ký bộ bắt sự kiện mạng (`onWiFiEvent`) để in mã lỗi ngắt kết nối (Reason Code) và quét các mạng Wi-Fi 2.4GHz xung quanh để gỡ lỗi sóng.
  * `runWiFiUpdate()`: Tự động phát hiện khi mất kết nối mạng quá 15 giây để gọi lệnh kết nối lại (`WiFi.begin()`) một cách chủ động mà không gây nghẽn còi báo động.
  * `sendDataToThingSpeak()`: Tạo yêu cầu gửi HTTP GET đóng gói dữ liệu của 3 biến: `gas_ppm` (field1), `dust_density_ug` (field2) và trạng thái sạc `pgood` (field3). Hàm cài đặt cơ chế giới hạn thời gian chờ (timeout) tối đa là **3 giây** nhằm tránh việc mạng chậm làm đơ vòng lặp chính.

---

## 5. LUỒNG HOẠT ĐỘNG CỦA FIRMWARE

Dưới đây là sơ đồ luồng hoạt động chính từ lúc cấp nguồn:

```mermaid
flowchart TD
    Start([Cấp nguồn thiết bị]) --> TurnOffBrownout[Tắt tạm thời Brownout Detector]
    TurnOffBrownout --> Warmup1[Làm nóng sợi đốt MQ-2 trong 10 giây đầu]
    Warmup1 --> InitOLED[Khởi tạo màn hình OLED SSD1306]
    InitOLED --> Warmup2[Tiếp tục làm nóng MQ-2 thêm 10 giây & hiện đếm ngược]
    Warmup2 --> StartWiFi[Khởi tạo Wi-Fi bất đồng bộ STA]
    StartWiFi --> CalibSensors[Hiệu chuẩn cảm biến trong không khí sạch tìm Voc và R0]
    CalibSensors --> TurnOnBrownout[Bật lại Brownout Detector bảo vệ chip]
    TurnOnBrownout --> MainLoop[Vào vòng lặp loop]
    
    MainLoop --> Action1[Cập nhật WiFi & Alarm phi chặn]
    MainLoop --> Action2{Chu kỳ đọc Gas 200ms?}
    Action2 -- Yes --> ReadGas[Đọc ADC MQ-2, quy đổi ppm]
    Action2 -- No --> Action3
    
    MainLoop --> Action3{Chu kỳ đọc Bụi 1000ms?}
    Action3 -- Yes --> ReadDust[Băm xung LED hồng ngoại, đọc ADC, tính ug/m3]
    ReadDust --> ReadBattery[Đọc dung lượng pin & sạc PGOOD]
    Action3 -- No --> Action4
    
    MainLoop --> Action4{Chu kỳ cập nhật OLED 500ms?}
    Action4 -- Yes --> AssessAlerts[Phân tích mức độ cảnh báo Gas / Bụi]
    AssessAlerts --> UpdateState[Cập nhật còi báo động & Chuỗi trạng thái OLED]
    UpdateState --> UpdateOLED[Vẽ giao diện & các biểu tượng pin lên OLED]
    Action4 -- No --> Action5
    
    MainLoop --> Action5{Chu kỳ IoT đến hạn?}
    Action5 -- Yes --> SendIoT[Gửi dữ liệu lên ThingSpeak: Gas, Bụi, Trạng thái sạc]
    Action5 -- No --> LoopEnd[Kết thúc lượt lặp]
    
    ReadGas --> MainLoop
    ReadBattery --> MainLoop
    UpdateOLED --> MainLoop
    SendIoT --> MainLoop
    LoopEnd --> MainLoop
```

---

## 6. HƯỚNG DẪN BIÊN DỊCH VÀ NẠP FIRMWARE

Sau khi đã hoàn thành việc cài đặt **VS Code** và **PlatformIO IDE** (theo hướng dẫn tại mục 1):

1. Nhấp đúp chuột để mở dự án trong VS Code.
2. Điều chỉnh thông tin mạng Wi-Fi và API Key của bạn tại [include/config.h](file:///c:/Users/TGS/Downloads/ĐỒ ÁN 1/code/demo/include/config.h):
   ```cpp
   #define WIFI_SSID "Tên_WiFi_Của_Bạn"
   #define WIFI_PASS "Mật_Khẩu_WiFi"
   #define THINGSPEAK_API_KEY "Mã_Write_API_Key"
   ```
3. Nhấp chọn biểu tượng **✓ (PlatformIO: Build)** ở thanh trạng thái dưới cùng để biên dịch dự án.
4. Kết nối mạch ESP32-C3 SuperMini với máy tính bằng cáp USB-C truyền dữ liệu.
5. Nhấp chọn biểu tượng **➜ (PlatformIO: Upload)** ở thanh trạng thái dưới cùng để tiến hành nạp code vào thiết bị.
6. Mở **Serial Monitor** (biểu tượng hình phích cắm ổ cắm) để theo dõi các log gỡ lỗi (debug).
"# demo" 
