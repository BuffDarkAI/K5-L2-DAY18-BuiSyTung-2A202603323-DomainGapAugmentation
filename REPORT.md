# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603323
Link fork GitHub: https://github.com/BuffDarkAI/K5-L2-DAY18-BuiSyTung-2A202603323-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | car | person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|
| test_real (24 ảnh) | 100 | 25 | 117 | 4 | 4 | 22 |
| real_train (30 ảnh) | 133 | 15 | 139 | 1 | 8 | 37 |

Sau khi rà, số box test_real là 100 xe con và 25 người; real_train là 133 xe con và 15 người. Các lỗi gán sẵn chủ yếu là xe buýt bị gán thành `car`, người đi xe đạp hoặc xe máy bị gán thành `person`, cùng những vật nhỏ dưới ngưỡng 12×12 pixel bị giữ thừa. Ví dụ ở r015.jpg có nhiều người đứng nhỏ và xe ở viền xa nên dễ nhầm; r024.jpg có hai người đứng gần nhau, box dễ bị lệch lớp hoặc dính nhau. Ở r026.jpg, một số người che khuất nhau và nằm sát mép ảnh là trường hợp khó quyết định: tôi chỉ giữ box phần thân nhìn thấy rõ và bỏ các vật quá nhỏ. Tương tự ở r045.jpg tôi sát box theo phần xe nhìn thấy, không lấy toàn vùng bị che.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 65.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 41.0 | 61.8 | 20.2 | 75.9 |
| synth_only | 29.6 | 39.1 | 20.1 | 95.5 |

Ở synth_only, AP50 trên ảnh mô phỏng là 95.5 nhưng trên ảnh thật chỉ 29.6, nên domain gap là 65.9 điểm. Tập thật có ánh sáng và bóng, bề mặt đường, xe, người với độ phân giải tự nhiên khác biệt; ảnh mô phỏng dùng mô hình đô thị đồng nhất, cảnh tối giản hơn và box vật thể rõ ràng hơn. Trong `synth_only_misses.jpg`, khung đỏ cho thấy nhiều vật bị bỏ sót, tiêu biểu r028.jpg bị bỏ sót cả 14/14 box, gồm nhiều xe và người nhỏ hoặc che khuất nhau. Ngoài ảnh tổng hợp này, r014.jpg cũng bị bỏ sót chiếc xe duy nhất, chỉ ló một phần ở mép trái. Điều này cho thấy baseline chỉ học synthetic khó nhận ra vật nhỏ, bị che hoặc đặt ở góc trong ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

| Lượt | Thay đổi | Ảnh train (thật+synth+bản sao) | AP50 thật | car | person |
|---|---|---:|---:|---:|---:|
| thu1 | real_only + 200 synth | 30+200+0 | 49.0 | 69.8 | 28.3 |
| thu2 | thu1, giảm còn 100 synth | 30+100+0 | 43.8 | 68.2 | 19.4 |
| thu3 | thu1 + fliplr 0.5 | 30+200+0 | 51.8 | 73.1 | 30.4 |
| thu4 | thu1 + 1 bản sao ảnh thật có dán tối đa 3 người | 30+200+30 | 47.1 | 64.8 | 29.5 |
| thu5 | thu3, chỉ lấy synth ban ngày (night: 0) | 30+200+0 | 48.7 | 70.6 | 26.8 |

Lượt thu1 giả định thêm 200 ảnh synthetic sẽ cung cấp nhiều mẫu xe và người, kết quả AP50 thật tăng từ 41.0 lên 49.0 nên quyết định giữ cách trộn này làm cơ sở cho các lượt sau. Với thu2, giả thuyết giảm synthetic còn 100 để tránh lệch miền; AP50 thật giảm xuống 43.8 và không cải thiện hai lớp cân bằng, nên số lượng 200 vẫn tốt hơn cho dữ liệu hiện tại. Lượt thu3 thêm `fliplr: 0.5` làm tăng AP50 thật lên 51.8 và cả car lẫn person đều tăng, cho thấy lật ngang đơn giản hữu ích; tôi giữ biến đổi này cho cấu hình lọc tiếp theo. Lượt thu4 dán tối đa 3 người lên 30 bản sao ảnh thật với giả thuyết bổ sung mẫu person, nhưng kết quả chỉ là 47.1 và person chưa tăng vượt thu3, nên vật dán chưa bù cho rủi ro trên car. Trong `thu4_augmented.jpg`, người dán ở bản sao của r045.jpg và r065.jpg nhìn thấy được; box còn đúng nhưng có thể tạo nền-ghép không tự nhiên. Lượt thu5 giữ thu3 nhưng chỉ lấy 200 ảnh synthetic ban ngày bằng `night: 0`, kết quả 48.7 thấp hơn thu3, nên nhiễu ban đêm không đơn giản là nguyên nhân làm giảm và tôi không chọn lọc này.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 41.0 | 61.8 | 20.2 | 52.0 | 71.4 | 75.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 29.6 | 39.1 | 20.1 | 25.6 | 76.2 | 95.5 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 51.8 | 73.1 | 30.4 | 54.4 | 70.8 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 49.0 | 69.8 | 28.3 | 52.0 | 79.3 | 99.8 |
| thu5 | 30+200+0 | 400 | 480 | 10 | 48.7 | 70.6 | 26.8 | 52.8 | 71.0 | 100.0 |
| thu4 | 30+200+30 | 400 | 480 | 10 | 47.1 | 64.8 | 29.5 | 57.6 | 67.3 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 43.8 | 68.2 | 19.4 | 53.6 | 72.8 | 100.0 |

Cấu hình đã chọn: thu3

Cấu hình thu3 đạt AP50 thật 51.8, cao hơn 10.8 điểm so với real_only là 41.0; AP50 car tăng từ 61.8 lên 73.1, person tăng từ 20.2 lên 30.4. Recall đạt 54.4 và precision 70.8, nghĩa là tăng phát hiện tốt mà không làm precision giảm mạnh. Tôi chọn thu3 vì nó là cấu hình đơn giản, nhất quán: 30 ảnh thật cộng 200 synthetic, lật ngang xác suất 0,5, 400 bước, `imgsz 480` và freeze 10. Tuy kết quả có thể do seed và mẫu 24 ảnh thật, giới hạn là chưa có tập riêng ngoài 24 ảnh để kiểm tổng quát hóa. Chưa thử đánh giá trên điều kiện thời tiết, đêm, vật che khuất hoặc phân bố camera khác, nên thu3 vẫn chỉ được xem là tốt trên tập chấm hiện có.
