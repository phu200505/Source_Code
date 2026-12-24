# Source code mô phỏng xe AI kết hợp ADAS

Đây là gói mã nguồn dùng để nộp và chạy lại đồ án. Gói gồm ứng dụng web, thành phố 3D, lõi mô phỏng ADAS, công cụ thực nghiệm, kiểm thử và Notebook huấn luyện ML. Hai bộ dữ liệu `datasets/v1` (khoảng 299 MB) và `datasets/city-v6` (khoảng 186 MB) được nộp riêng trong `Data.zip`.

## Cấu trúc

```text
Source_Code/
├── index.html                 # Phòng mô phỏng kịch bản ADAS
├── city.html                  # Thành phố 3D và điều khiển hành trình
├── compare.html               # So sánh off / base / vn
├── ml.html                    # Báo cáo kết quả ML
├── package.json
├── requirements-ml.txt
├── README.md
├── src/
│   ├── adas/                  # Lõi mô phỏng và giao diện ADAS
│   ├── city/                  # Cảnh 3D, giao thông và bảng điều khiển
│   ├── compare/               # Giao diện so sánh
│   └── ml/                    # Giao diện báo cáo ML
├── assets/
│   ├── city-assets.json
│   ├── models/                # Model và texture 3D cục bộ
│   ├── vendor/                # Three.js cục bộ
│   └── ml/report.json
├── tools/                     # Export data, batch test, train và kiểm tra
├── tests/                     # Kiểm thử Node.js và Python
├── train_model/               # Notebook và kết quả huấn luyện mẫu
├── datasets/                  # Mô tả Data; v1 và city-v6 nộp riêng
└── docs/                      # Giao thức và báo cáo kỹ thuật cần để tái lập
```

## Yêu cầu

- Node.js 22 trở lên.
- Python 3.12 trở lên khi huấn luyện ML.
- Cài thư viện Python bằng `python -m pip install -r requirements-ml.txt`.

Ứng dụng web không cần `npm install` vì thư viện Three.js cần thiết đã nằm trong `assets/vendor`.

## Chạy ứng dụng

Tại thư mục `Source_Code`:

```powershell
npm run dev
```

Mở các địa chỉ:

- `http://127.0.0.1:8765/` — phòng mô phỏng ADAS.
- `http://127.0.0.1:8765/city.html` — thành phố 3D.
- `http://127.0.0.1:8765/compare.html` — so sánh chế độ.
- `http://127.0.0.1:8765/ml.html` — kết quả ML.

## Ghép bộ Data

Giải nén `Data.zip` vào thư mục `Source_Code`. Sau khi ghép, hai tệp sau phải tồn tại:

```text
Source_Code/datasets/v1/manifest.json
Source_Code/datasets/city-v6/manifest.json
```

- `v1`: 4.200 lượt từ 7 kịch bản ADAS, dùng để đánh giá ADAS, dự báo quỹ đạo và dự báo va chạm.
- `city-v6`: 350 lượt từ thành phố 3D, dùng thêm khi huấn luyện ML.
- `density-v1`: gói này chỉ có `episodes.csv` và `manifest.json`; xem `docs/DENSITY.md`.

## Kiểm thử

Kiểm tra cấu trúc ngay cả khi chưa ghép Data:

```powershell
npm run check:structure
```

Sau khi ghép Data:

```powershell
npm test
python -m unittest discover -s tests -p "test_*.py" -v
node tools/batch_test.js
```

## Huấn luyện ML

Mở và chạy lần lượt các ô trong:

```text
train_model/train_collision_model.ipynb
```

Notebook gọi lại pipeline chính `tools/train_collision_ml.py` để tránh tạo logic hoặc số liệu huấn luyện khác. Có thể chạy trực tiếp:

```powershell
python tools/train_collision_ml.py --dataset datasets/v1 --dataset datasets/city-v6 --report train_model/training_report.json
```

Mô hình sinh ra được lưu trong `.local-artifacts/ml/`; thư mục này là đầu ra cục bộ và không nằm trong gói nộp.

## Phạm vi

ADAS hiện dùng bộ điều khiển theo quy tắc. Mô hình ML dự báo va chạm hoạt động ngoại tuyến và chưa trực tiếp phát lệnh phanh. Dataset là dữ liệu tổng hợp từ simulator, không phải dữ liệu giao thông thu ngoài đường hoặc hệ thống đã kiểm chứng trên xe thật.
