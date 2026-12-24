# Thí nghiệm mật độ giao thông (density)

Tài liệu mô tả tham số mật độ, kết quả đo ảnh hưởng của mật độ lên ADAS (off/base/vn) và lên mô hình ML dự báo va chạm,
cùng giới hạn của thí nghiệm. Mọi số liệu lấy từ `docs/reports/density-results.json` và `docs/reports/density-ml.json`.

## 1. Tham số mật độ

`build(kịch_bản, seed, { density })` nhận `density` = `null` (mặc định, hành vi cũ) hoặc một mức:

| Mức | `density` | Xe nền thêm vào | Ghi chú |
|---|---|---|---|
| Thưa | `sparse` / 0 | 0 | **Trùng hoàn toàn dataset v1** (đã kiểm: 4.200 lượt khớp collision, duration, FCW, AEB, blocked) |
| Vừa | `medium` / 1 | 4 | |
| Dày | `dense` / 2 | 8 | |
| Rất dày | `very_dense` / 3 | 14 | Trung bình khoảng 17 xe/lượt kể cả ego |

Quy tắc đặt xe nền (hàm `addDensityTraffic` trong `src/adas/sim.js`):
- 80% xe máy, 20% ô tô; vị trí ngang 1,2–7,0 m, dọc −12…70 m so với ego.
- Dùng bộ random riêng (`seed ^ 0xD3A51`), nên xe của kịch bản gốc giữ nguyên vị trí/vận tốc và xe nền chỉ được thêm vào cuối danh sách.
- Không chồng lên xe nào tại t = 0. Trong làn ego chỉ đặt xe ở xa phía trước (≥ 28 m) với tốc độ 13,0–14,5 m/s (gần bằng ego), nên **xe nền không tạo xung đột bắt buộc**.
- Xe làn bên chạy 8–14 m/s (phía sau ego chậm hơn ego nên không đâm vào ego). Xe máy dập dờn trong khoảng ±0,5 m quanh vị trí đặt.
- Xe nền **không tương tác với nhau** và không phản ứng với ego.

> Mức mật độ là **giả định thiết kế**, chưa hiệu chỉnh theo số đo giao thông Việt Nam. Không nên viết "giống đường phố Việt Nam"; hãy viết "tăng độ rối (số mục tiêu quanh xe) theo 4 mức giả định".

## 2. Ảnh hưởng của mật độ lên ADAS

200 seed × 7 kịch bản × 3 mode × 4 mức = 16.800 lượt, ghép cặp theo seed. Tỷ lệ va chạm gộp 7 kịch bản, kèm khoảng tin cậy Wilson 95%.

| Mật độ | Xe/lượt (TB) | off | base | vn | passby AEB base (s) | passby AEB vn (s) | AEB TB vn (s) |
|---|---|---|---|---|---|---|---|
| Thưa | 3.1 | 70.9% [68.4; 73.2] | 36.2% [33.7; 38.8] | 1.1% [0.7; 1.8] | 0.000 | 0.468 | 2.20 |
| Vừa | 7.1 | 70.9% [68.4; 73.2] | 36.1% [33.6; 38.6] | 2.6% [1.9; 3.5] | 0.012 | 0.617 | 2.26 |
| Dày | 11.1 | 70.9% [68.4; 73.2] | 36.0% [33.5; 38.5] | 3.4% [2.5; 4.4] | 0.012 | 0.773 | 2.31 |
| Rất dày | 17.1 | 70.9% [68.4; 73.2] | 35.9% [33.5; 38.5] | 3.2% [2.4; 4.3] | 0.030 | 0.984 | 2.38 |

Va chạm theo kịch bản (số lượt/200), hai kịch bản có thay đổi:

| Kịch bản | Mật độ | off | base | vn |
|---|---|---|---|---|
| blind | Thưa | 200/200 | 200/200 | 0/200 |
| blind | Vừa | 200/200 | 198/200 | 23/200 |
| blind | Dày | 200/200 | 197/200 | 35/200 |
| blind | Rất dày | 200/200 | 196/200 | 35/200 |
| weave | Thưa | 178/200 | 45/200 | 14/200 |
| weave | Vừa | 178/200 | 45/200 | 12/200 |
| weave | Dày | 178/200 | 45/200 | 11/200 |
| weave | Rất dày | 178/200 | 45/200 | 9/200 |

Nhận xét (mô tả, chưa phải kiểm định):
1. Va chạm của `off` và `base` **không đổi** theo mật độ, vì thiết kế xe nền không tạo xung đột bắt buộc. Chỉ `blind` thay đổi do ego đổi làn vào làn trái có xe nền.
2. `vn` vẫn giảm va chạm mạnh so với `base` ở mọi mức, nhưng **không còn gần 0**: từ 1,1% (thưa) lên khoảng 3% (vừa → rất dày). Phần tăng đến từ `blind` (0 → 23–35/200). Nguyên nhân khả dĩ: vùng BSW trong `sim.js` chỉ xét đến 1 m phía trước tâm ego nên không bao phủ xe ở trước-bên khi ego chen vào làn trái (chưa kiểm chứng riêng).
3. **Phanh không cần thiết tăng rõ**: AEB ở `passby` (không có nguy hiểm thật) của `vn` tăng từ 0,468 lên khoảng 0,98 s/lượt, gấp hơn 2 lần; `base` từ 0 lên 0,03 s/lượt. Đây là chỉ báo can thiệp không mong muốn, chưa phải tỷ lệ báo động nhầm theo sự kiện.
4. `weave` của `vn` giảm nhẹ (14 → 9/200) khi dày hơn; chưa giải thích được, cần kiểm tra thêm trước khi kết luận.

![ADAS theo mật độ](reports/density_adas.png)

## 3. Ảnh hưởng của mật độ lên ML (dự báo va chạm trong 1 s)

Dataset `datasets/density-v1`: 5.600 lượt, chỉ mode `off`, 200 seed, 4 mức mật độ, chia train/validation/test theo `seed % 10` (như v1). Nhãn, cửa sổ 0,2 s, quy tắc loại cửa sổ bị kiểm duyệt phải, baseline TTC lấy từ `tools/train_collision_ml.py`.
Vì xe nền không gây va chạm ở chế độ `off`, **số cửa sổ dương trên tập test giống nhau ở cả 4 mức (495)**: chỉ có độ rối là thay đổi.

Hai bộ đặc trưng: k = 3 (3 vật thể gần nhất theo khoảng cách Euclid, như bản gốc) và k = 8.
Siêu tham số cố định theo kết quả GridSearch ở bản gốc (RF: depth 12, leaf 8, 100 cây; Logistic: C = 10), ngưỡng chọn trên validation của các mức dùng để huấn luyện.

F1 trên tập test (20 seed) theo mức mật độ của tập test:

| Thí nghiệm | Mô hình | Thưa | Vừa | Dày | Rất dày |
|---|---|---|---|---|---|
| A. Huấn luyện cả 4 mức | TTC (không học) | 0.949 | 0.944 | 0.938 | 0.936 |
|  | Logistic (k=3) | 0.674 | 0.638 | 0.658 | 0.586 |
|  | Random Forest (k=3) | 0.921 | 0.898 | 0.852 | 0.738 |
|  | Random Forest (k=8) | 0.908 | 0.864 | 0.840 | 0.812 |
| B. Chỉ mức thưa → test mọi mức | TTC (không học) | 0.949 | 0.944 | 0.938 | 0.936 |
|  | Logistic (k=3) | 0.799 | 0.350 | 0.370 | 0.323 |
|  | Random Forest (k=3) | 0.927 | 0.452 | 0.511 | 0.435 |
|  | Random Forest (k=8) | 0.918 | 0.151 | 0.284 | 0.322 |
| C. Thưa+vừa → test dày/rất dày | TTC (không học) | – | – | 0.938 | 0.936 |
|  | Logistic (k=3) | – | – | 0.641 | 0.562 |
|  | Random Forest (k=3) | – | – | 0.847 | 0.706 |
|  | Random Forest (k=8) | – | – | 0.211 | 0.298 |

Nhận xét:
1. **TTC gần như không suy giảm** (0,949 → 0,936) vì xét mọi xe và dùng trạng thái chính xác của mô phỏng.
2. Khi huấn luyện trên cả 4 mức (A), RF k=3 giảm từ 0,921 xuống 0,738; k=8 giảm ít hơn (0,908 → 0,812). Ở mật độ cao TTC vẫn tốt hơn mô hình học.
3. Khi chỉ huấn luyện trên mức thưa (B), RF sụp đổ ngoài phân phối: F1 còn 0,44–0,51 (k=3), recall còn khoảng 0,3. Thêm đặc trưng (k=8) **làm tệ hơn** ngoài phân phối (0,15–0,32).
4. Theo kịch bản (RF, A, k=3, thưa → rất dày): recall `lead_brake` 1,00 → 0,49, `oncoming_edge` 1,00 → 0,39, `squeeze` 0,40 → 0 (chỉ 5 mẫu dương). Một nguyên nhân khả dĩ là vật thể gây nguy hiểm không nằm trong k vật thể gần nhất khi đông xe; chưa kiểm chứng trực tiếp.
5. Hướng cải thiện đáng thử: chọn vật thể theo mức nguy cơ (ví dụ TTC nhỏ nhất hoặc chồng lấn ngang) thay vì khoảng cách Euclid, và huấn luyện trên dữ liệu có nhiều mức mật độ.

![ML theo mật độ](reports/density_ml.png)

## 4. Giới hạn

- Mức mật độ là giả định, chưa đối chiếu số đo thực; xe nền không tương tác nhau, không phản ứng với ego, không có xe chậm chắn đường trong làn ego.
- Mỗi tập test chỉ có 20 seed (495 cửa sổ dương mỗi mức); cửa sổ trong một lượt tương quan nhau nên chưa tính khoảng tin cậy cho F1. Kết luận mang tính mô tả.
- Chế độ `off` không có tài xế phản ứng (`reactionTime = null`) nên tỷ lệ va chạm của `off` không đại diện người lái thật.
- ML chỉ chạy ngoại tuyến, chưa điều khiển phanh; nhãn phụ thuộc bộ điều khiển mô phỏng.
- `src/adas/sim.js` đã đổi (thêm `density`) nên `simulator_sha256` ghi trong manifest v1 không còn bằng hash file hiện tại; dữ liệu v1 vẫn tái lập đúng từng lượt khi `density` bỏ trống.

## 5. Chạy lại

```bash
node tools/density_experiment.js 200                       # -> docs/reports/density-results.json (~1 phút)
node tools/export_density_dataset.js datasets/density-v1 200 6   # ~770 MB, xác định (hash lặp lại được)
python tools/train_density_ml.py prepare                    # cache đặc trưng (~20 s)
python tools/train_density_ml.py train --only pooled        # lặp với sparse_only, sparse_medium
python tools/plot_density.py                                # -> docs/reports/density_*.png
node --test tests/density.test.js
```

Hash của `episodes.csv` và `trajectories.jsonl` nằm trong `datasets/density-v1/manifest.json` (sinh lại cho cùng hash).
