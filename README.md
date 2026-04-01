# MQ2HA
Mang data từ mppt MQ vào homeassitant

# 1. Ý Tưởng

ESP32 sẽ kết nối vào dường kết nối giữa stm32 và ESP01 để lấy data và đẩy về homeassitant.

**Ưu điểm:**
- Lấy dữ liệu local không phụ thuộc vào cloud server.
- Thời gian update dữ liệu nhanh.
- Có thể chủ động thiết kế giao diện.
- Tích hợp vào hệ thống có sẵn, quản lý tất cả trên 1 app.

**Nhược điểm:**
- Cần thêm phần cứng.
- Cần phải mở sạc để cắm thêm hardware.

# 2. Schematic

![Schematic](/pics/schematic.png)

# 3. Phần cứng

## 3.1 Phần cứng cần có

- esp32 c3 supper mini
- dây nối mạch hoặc adpater pcb
- tay hàn, chì

## 3.2 Bản hàn thủ công

![prototype1](/pics/prototype1.png)

**Cẩn thận kẻo tạch con IC Wi-Fi nhé các bạn.**

## 3.3 Bản PCB

![prototype2](/pics/prototype2.png)

![demo](/pics/demo.png)

# 4. Nạp firmware

1. Tải firmware tại [firmware.factory.bin](https://raw.githubusercontent.com/TThanhXuan/mq2ha/refs/heads/main/firmware/firmware.factory.bin)
2. Truy cập [https://web.esphome.io/](https://web.esphome.io/)
3. Kết nối ESP32 với máy tính qua cáp USB
4. Nhấn **Connect** và chọn cổng COM tương ứng
5. Nhấn **Install** và chọn file firmware `firmware.factory.bin` để nạp

# 5. Thêm device trên HA

## 5.1 Cài đặt WiFi

Sau khi nạp firmware, ESP32 sẽ phát ra một WiFi AP với tên `solarbox.uk`.

1. Kết nối điện thoại hoặc máy tính vào WiFi AP đó
2. Trình duyệt sẽ tự động mở trang cấu hình, nếu không hãy truy cập [http://192.168.4.1](http://192.168.4.1)
3. Nhập thông tin WiFi nhà bạn và nhấn **Save**
4. ESP32 sẽ tự động kết nối vào WiFi và khởi động lại

## 5.2 Thêm vào Home Assistant

Sau khi ESP32 kết nối WiFi thành công, Home Assistant sẽ tự động phát hiện thiết bị mới.

1. Trên Home Assistant, vào **Settings** → **Devices & Services**
2. Sẽ có thông báo phát hiện thiết bị ESPHome mới, nhấn **Configure**
3. Nhấn **Submit** và thiết bị sẽ được thêm vào Home Assistant
4. Tận hưởng thành quả

![sensor](/pics/sensors.png)