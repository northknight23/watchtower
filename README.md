# WatchTower

WatchTower theo dõi website và API, lưu lịch sử phản hồi và cảnh báo qua Telegram khi dịch vụ gặp sự cố hoặc phục hồi.

Đây là bản thiết kế. Dự án đang ở ngày đầu, chưa có chương trình chạy được.

## Ngày 1

Mở thư mục E:\AI\WatchTower trong VS Code. Tạo main.py ngay cạnh README.md và chạy bằng lệnh `python main.py`.

```text
WatchTower/
├── README.md        Hướng dẫn và thiết kế dự án
├── main.py          Điểm bắt đầu của chương trình
├── .gitignore       Danh sách tệp Git cần bỏ qua
└── .venv/           Môi trường Python riêng, tạo bằng công cụ venv
```

Chỉ README.md có sẵn. Khi học Git, thêm .venv/, .env và __pycache__/ vào .gitignore. Giữ token Telegram ngoài mã nguồn.

## Phiên bản đầu tiên

Chạy thủ công một lần để kiểm tra một URL cố định. Đo thời gian phản hồi, in mã HTTP nếu nhận được phản hồi và báo lỗi riêng nếu hết thời gian chờ hoặc không kết nối được.

```text
python main.py → gửi yêu cầu HTTP → nhận phản hồi hoặc lỗi → in kết quả
```

## Kiến trúc dự kiến

```mermaid
flowchart TD
    User[Người dùng] --> Proxy[Nginx]
    Proxy --> API[FastAPI]
    API -->|Quản lý website, đọc lịch sử| DB[(PostgreSQL)]
    Timer[Celery Beat] -->|Mỗi 60 giây| Queue[(Redis)]
    Queue -->|Chuyển tác vụ| Worker[Celery Worker]
    Worker -->|Đọc danh sách, lưu kết quả| DB
    Worker -->|Kiểm tra HTTP| Site[Website hoặc API đã được phép]
    Worker -->|Cảnh báo và báo phục hồi| Telegram[Telegram]
    Prom[Prometheus] -->|Thu thập số liệu| API
    Grafana[Grafana] -->|Truy vấn| Prom
```

API và worker dùng chung mã Python. API xử lý yêu cầu của người dùng. Worker chạy độc lập nên vẫn kiểm tra website khi người dùng đóng trình duyệt.

## Cấu trúc mã nguồn khi mở rộng

```text
WatchTower/
├── app/
│   ├── main.py             Khởi tạo FastAPI
│   ├── api/                Các đường dẫn API
│   ├── core/               Cấu hình và xác thực
│   ├── models/             Cấu trúc bảng dữ liệu
│   ├── schemas/            Dữ liệu vào và ra của API
│   ├── services/
│   │   ├── checker.py      Kiểm tra HTTP
│   │   └── alerts.py       Xử lý cảnh báo
│   └── workers/            Tác vụ chạy nền
├── migrations/             Lịch sử thay đổi cấu trúc database
├── tests/                  Kiểm thử tự động
├── infra/
│   ├── nginx/
│   ├── prometheus/
│   └── grafana/
├── .github/workflows/      Kiểm thử, quét bảo mật và triển khai
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── .env.example            Tên biến cấu hình, không chứa khóa thật
├── .gitignore
└── README.md
```

Khi chuyển sang FastAPI, tách hàm kiểm tra từ main.py vào app/services/checker.py. Chuyển điểm khởi động vào app/main.py. Không cần duy trì hai tệp main.py.

## Dữ liệu và quy tắc cảnh báo

- Một người dùng (users) có thể quản lý nhiều địa chỉ (monitors).
- Mỗi địa chỉ có nhiều kết quả kiểm tra (checks) gồm thời điểm, mã HTTP nếu có, thời gian phản hồi và lỗi nếu có.
- Mỗi lần gián đoạn (incidents) lưu thời điểm phát hiện và thời điểm phục hồi.
- Quy tắc đề xuất cho bản tự động là mở một sự cố sau 3 lần lỗi liên tiếp. Không gửi lại cảnh báo cho cùng sự cố. Khi lần kiểm tra tiếp theo thành công, đóng sự cố và gửi một thông báo phục hồi.

Ví dụ kiểm thử với một địa chỉ đang hoạt động

| Lần kiểm tra | Kết quả | Hành động |
| --- | --- | --- |
| 1 | HTTP 503 | Ghi nhận lỗi thứ nhất |
| 2 | Hết thời gian chờ | Ghi nhận lỗi thứ hai |
| 3 | HTTP 503 | Mở sự cố và gửi cảnh báo |
| 4 | HTTP 503 | Ghi kết quả, không nhắn lại |
| 5 | HTTP 200 | Đóng sự cố và báo phục hồi |
