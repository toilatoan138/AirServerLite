# AirServer-LITE

Chiếu màn hình iPhone lên máy tính Windows qua Wi-Fi. Chỉ cần một file exe, không phải cài đặt gì thêm.

## Tải về

### [⬇️ Tải AirServerLite.exe](https://github.com/toilatoan138/AirServerLite/releases/latest/download/AirServerLite.exe)

Khoảng 181 MB, dành cho Windows 10/11 64-bit. File đã có sẵn mọi thứ: .NET, FFmpeg và bộ giải mã AirPlay.

## Cách dùng

1. Mở `AirServerLite.exe`.
2. Bấm **Start receiver**.
3. Trên iPhone, mở **Trung tâm điều khiển → Phản chiếu màn hình** và chọn **AirServer-LITE**.

iPhone và máy tính phải dùng **cùng một mạng Wi-Fi/LAN**.

**Lần mở đầu tiên:**

- Windows có thể hiện *"Windows protected your PC"* vì file chưa có chữ ký số. Bấm **More info → Run anyway**.
- Khi Windows hỏi về tường lửa, bấm **Allow access**. Nếu không, iPhone sẽ không kết nối được.
- Lần đầu mở sẽ lâu hơn vài giây vì ứng dụng phải giải nén thư viện.

Nên đặt file exe trong một thư mục riêng. Ứng dụng tạo thêm `logs` và `device-identity.json` ngay bên cạnh; nếu chuyển
exe đi chỗ khác, hãy chuyển cả `device-identity.json` để iPhone vẫn nhận ra thiết bị cũ.

## Phím tắt và nút bấm

| Thao tác | Chức năng |
|---|---|
| `F11`, `Alt+Enter` hoặc nhấp đúp | Bật/tắt toàn màn hình |
| **▶ Link YouTube** | Phát một video YouTube trên máy tính |
| **📱 Kết nối Android** | Xem hướng dẫn chiếu màn hình từ Android |
| **⚡ RTX Fidelity** | Chỉnh chất lượng hình ảnh |

## Gặp sự cố?

| Hiện tượng | Cách xử lý |
|---|---|
| iPhone không thấy **AirServer-LITE** | Kiểm tra hai máy có cùng mạng không, tắt VPN, và cho phép ứng dụng qua tường lửa Windows |
| Vẫn không thấy, và máy có cài iTunes | Mở PowerShell bằng quyền Administrator, chạy `Stop-Service "Bonjour Service"`, rồi mở lại ứng dụng |
| Hình bị giật hoặc trễ | Dùng Wi-Fi 5 GHz, hoặc cắm dây mạng cho máy tính |
| Lỗi khác | Xem file mới nhất trong thư mục `logs` cạnh file exe |

## Điều khiển iPhone bằng chuột (tuỳ chọn)

Chiếu màn hình không cần phần này. Để điều khiển ngược iPhone từ máy tính, bạn phải cài thêm WebDriverAgent lên iPhone;
xem [hướng dẫn chi tiết](docs/DEVELOPMENT.md#34-webdriveragent-cho-điều-khiển).

## Dành cho lập trình viên

Kiến trúc, cách build từ mã nguồn, cách đóng gói exe và cấu hình nâng cao: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

`playfair.dll` và bản FFmpeg đi kèm dùng giấy phép GPL.
