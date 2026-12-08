# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Đặng Long Nhật · MSSV 2A202603483 · 08/12/2026

> Bản tham khảo do AI triển khai và soạn từ số đo thực tế của nhánh Robot.

Thí nghiệm chạy trên CPU với Python 3.12.16, NumPy 2.3.5, SciPy 1.17.0, MuJoCo 4.1.0 và `opencv-python-headless` 5.1.0.95. Số đo và dữ liệu quét nằm trong [results.json](../../src/robot/results.json) và [các tệp CSV](../../src/robot/results/).

## 1. Depth và median scaling

| Predictor `noisy` | AbsRel | RMSE (m) | δ1 | Scale |
|---|---:|---:|---:|---:|
| `none` | 0.2000 | 1.1610 | 0.4993 | 1.0000 |
| `median` | 0.0419 | 0.2994 | 1.0000 | 1.2671 |

Chiếu ngược rồi chiếu xuôi khôi phục depth của 69.870 pixel hợp lệ ở seed 0 với sai số lớn nhất 0 m. Với `noisy` sau căn LSQ trong không gian depth, `xyz_median_m` là 0.1503 m và `xyz_p95_m` là 0.6909 m. Khoảng 95% điểm được chấm có sai số 3D không quá 0.6909 m.

Median scaling dùng tỉ lệ giữa median depth thật và median depth dự đoán để bù sai lệch thang đo toàn ảnh. Nhờ vậy, AbsRel giảm từ 0.2000 xuống 0.0419. Hệ số 1.2671 được tính từ depth thật của chính ảnh đang chấm. Khi chạy chỉ với camera trên robot, hệ số ấy cần đến dữ liệu hiệu chuẩn độc lập. Hàng `none` phản ánh sai số của đầu ra thô trong thí nghiệm.

## 2. Mô hình tương đối và điểm thưa

| Predictor `relative` | AbsRel | δ1 |
|---|---:|---:|
| `none` | 0.7454 | 0.0000 |
| `median` | 0.1222 | 0.9434 |
| `lsq_depth` | 0.0786 | 0.9241 |
| `lsq_disparity` | 0.0397 | 1.0000 |

Predictor tương đối sinh giá trị dạng `a / z + b` cộng nhiễu. `lsq_disparity` khớp hệ số nhân và độ dời với mục tiêu `1 / z` rồi mới lấy nghịch đảo để về mét. Căn bằng median chỉ sửa một hệ số. Sau khi lấy nghịch đảo, độ dời trên disparity gây méo phi tuyến theo khoảng cách, nên khớp affine trong depth vẫn còn sai số hệ thống. Mô hình metric đã trả depth theo mét và nên được chấm ở hàng `none`. Nếu dữ liệu hiệu chuẩn độc lập cho thấy sai lệch chủ yếu là tỉ lệ, có thể hiệu chỉnh bằng một hệ số nhân.

**2b.** Căn `relative` bằng điểm LiDAR mô phỏng trên seed 0–4. Phần trăm pixel tính trên toàn ảnh, còn sai số tính trên các pixel có depth thật hợp lệ. [sparse_sweep.csv](../../src/robot/results/sparse_sweep.csv)

| Căn bằng | % pixel | AbsRel | XYZ p95 (m) |
|---|---:|---:|---:|
| `gt_dense` | 90.9766 | 0.0397 | 0.6929 |
| Cách 6 hàng | 7.5391 | 0.0397 | 0.6933 |
| Cách 12 hàng | 3.7630 | 0.0398 | 0.6946 |
| Cách 24 hàng | 1.8750 | 0.0399 | 0.6944 |

Mức thấp nhất đã thử là 1.8750%, đủ cho thí nghiệm theo tiêu chí gần với căn dày là chênh AbsRel dưới 0.001 và chênh XYZ p95 dưới 0.01 m. P95 chỉ tăng khoảng 1.6 mm ở mức này. Điểm mô phỏng được lấy đều từ depth thật và khớp sẵn với pixel camera. LiDAR thật có thể tập trung vào vài dải độ sâu, che khuất khác camera hoặc lệch pixel do sai hiệu chuẩn và đồng bộ. Khi đó hệ số căn chỉnh kém ổn định dù tỉ lệ pixel tương đương.

## 3. Ngưỡng mặt đường

Trung bình trên seed tuning 0–4 tại `eps = 0.4 m`. Cột `object_points_lost` đo trên toàn bộ điểm ngoài mặt đường theo cách tính của runner. [sweep.csv](../../src/robot/results/sweep.csv)

| Threshold (m) | `ground_recall` | `object_points_lost` | `low_obstacle_points_lost` |
|---|---:|---:|---:|
| 0.10 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.20 | 0.9957 | 0.0759 | 0.5866 |
| 0.30 | 0.9999 | 0.1291 | 0.9798 |

Ngưỡng lớn hơn mở rộng dải được coi là mặt đường quanh mặt phẳng RANSAC. Recall mặt đường tăng khoảng 3.3 điểm phần trăm từ 0.10 m lên 0.30 m, nhưng tỉ lệ mất điểm của vật thấp tăng từ 22.86% lên 97.98%. Trong lưới đã thử, chọn 0.10 m để giữ nhiều điểm vật thấp nhất. Cấu hình này vẫn xóa gần một phần tư số điểm vật thấp trên tập tuning.

## 4. DBSCAN và box

| Seed giữ lại | Box mặc định | Box với 0.10 m / 0.40 m | Box nhãn được chấm |
|---|---:|---:|---:|
| 5 | 40 | 32 | 8 |
| 6 | 35 | 34 | 8 |
| 7 | 43 | 42 | 9 |
| 8 | 28 | 35 | 10 |
| 9 | 45 | 33 | 11 |
| Trung bình | 38.2 | 35.2 | 9.2 |

DBSCAN gom cụm theo mật độ điểm và sinh box cho tường, cột, vật thấp hoặc phần mặt đường còn sót. Tập nhãn box chỉ gồm ô tô và người đi bộ, nên các cụm này có thể làm tăng false positive. Box thẳng trục cũng dễ bị IoU thấp khi ô tô xoay hoặc LiDAR chỉ thấy một phần bề mặt.

`eps` quá lớn dễ nối hai vật qua một chuỗi điểm đủ dày. `eps` quá nhỏ dễ tách một vật thành nhiều cụm hoặc bỏ điểm thưa thành nhiễu. Với bước góc LiDAR cố định, khoảng cách giữa hai tia lân cận tăng theo cự ly. Có thể thử `eps` nhỏ hơn ở gần và tăng có giới hạn ở xa để vẫn tách được các vật đứng cạnh nhau.

## 5. Stereo và ảnh thật

SGBM được chọn trên seed 0–4 bằng XYZ p95 thấp nhất trong các cấu hình có độ phủ ít nhất 0.8. Cấu hình 32 disparity và cửa sổ 7 px đạt độ phủ 0.8922 và p95 0.6845 m trên tập tuning. Với baseline 0.12 m, giới hạn gần xấp xỉ 0.7794 m. [stereo_sweep.csv](../../src/robot/results/stereo_sweep.csv)

| SGBM trên seed 5–9 | `numDisparities` | `blockSize` | Độ phủ | AbsRel | XYZ p95 (m) |
|---|---:|---:|---:|---:|---:|
| Có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| Không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |

Trên mặt phẳng màu, nhiều vị trí dọc hàng ảnh có chi phí khớp gần nhau. SGBM vì thế bỏ nhiều pixel hơn và chọn sai disparity ở một phần pixel còn lại. Vì `z = fB / d`, sai disparity ở vùng có `d` nhỏ có thể tạo sai số lớn theo mét.

| TUM, RMSE / XYZ p95 (m) | 1% | 5% | 10% |
|---|---:|---:|---:|
| `nearest` | 0.1453 / 0.1414 | 0.0922 / 0.0539 | 0.0718 / 0.0329 |
| `linear` | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

TUM được chấm trên pixel thật bị giữ lại khỏi đầu vào nội suy. `linear` làm mượt vùng liên tục và giảm RMSE ở cả ba mật độ. Tại biên vật, nó có thể tạo độ sâu trung gian giữa tiền cảnh và hậu cảnh. `nearest` giữ giá trị của một bề mặt lân cận và cho XYZ p95 thấp hơn, dù một số lần sao chép từ phía bên kia biên làm tăng RMSE. Với bài toán tránh vật cản, ưu tiên xem XYZ p95 cùng độ phủ để đánh giá sai số vị trí theo mét gần biên vật. [tum.csv](../../src/robot/results/tum.csv)

## 6. Đề xuất và rủi ro

| Thiết lập trên seed 5–9 | Threshold (m) | `eps` (m) | Precision | Recall | F1 | Điểm vật thấp mất |
|---|---:|---:|---:|---:|---:|---:|
| Mặc định | 0.15 | 0.60 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| F1 cao nhất trên seed 0–4 | 0.30 | 0.80 | 0.4933 | 0.8043 | 0.6116 | 0.9237 |
| Chọn để giữ điểm vật thấp | 0.10 | 0.40 | 0.1648 | 0.6304 | 0.2613 | 0.2734 |

Chọn trên seed 0–4 bằng cách ưu tiên tỉ lệ mất điểm vật thấp nhỏ nhất. Trong ba cấu hình cùng mất 0.2286, `eps = 0.40 m` có F1 cao nhất, đạt 0.2308. Trên seed 5–9, cấu hình này giảm tỉ lệ mất điểm vật thấp 18.13 điểm phần trăm so với mặc định, đồng thời F1 giảm từ 0.3122 xuống 0.2613. F1 của box dựa trên nhãn ô tô và người đi bộ, nên có thể tăng trong khi vật thấp bị xóa nhiều hơn. [ground_choice.json](../../src/robot/results/ground_choice.json)

Khi chuyển sang dữ liệu thật, một mặt phẳng RANSAC toàn cục có thể mô tả kém đoạn chuyển giữa nền phẳng và dốc. Cấu hình 0.10 m cần được đánh giá lại trên các đoạn như vậy bằng số đo giữ điểm vật thấp và số cụm giả từ mặt đất.

## Dùng AI

Codex triển khai chín TODO, chạy thực nghiệm, kiểm lại bằng checker của lab và soạn bản báo cáo tham khảo từ tệp kết quả sinh ra.
