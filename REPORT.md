# Báo cáo Day 18

Mã số: 2A202603143
Link fork GitHub: https://github.com/borisbrjch/K5-L2-Day18-HoangThuHuong-2A202603143-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Cloud, GPU

## 1. Dữ liệu và rà nhãn

Kết quả lệnh `labels`: tập test giữ 117, chỉnh 3, thêm 5, xóa 23 box (còn 100 car, 25 person); tập train giữ 136, chỉnh 3, thêm 2, xóa 38 box (còn 130 car, 11 person). Các box bị xóa chủ yếu là box thừa trên vật nhỏ hoặc bị che, box gộp nhiều xe; ngoài ra có box person gán nhầm cho người đang đi xe, theo quy tắc phải bỏ. Ở ảnh r028, tôi xóa 5 box thừa hoặc lệch quanh các xe nhỏ; ở ảnh r056, một xe ở xa bị bỏ sót nên tôi thêm 1 box và xóa 3 box lệch. Ca khó là r050: hai box rất lớn ở đáy ảnh (29,269–295,300 và 171,269–438,300) phủ lên nắp capo và mặt đường chứ không phải xe, tôi quyết định xóa cả hai.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 57.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 40.6 | 65.0 | 16.3 | 84.9 |
| synth_only | 42.5 | 55.9 | 29.1 | 100.0 |

Hàng synth_only cho thấy model học rất tốt trên ảnh mô phỏng nhưng tụt mạnh khi sang ảnh thật. Ở ảnh r028, model bỏ sót 10/12 vật, chủ yếu là xe nhỏ ở xa và sát mép trái, chỉ giữ được hai xe lớn gần camera. Ảnh mô phỏng CARLA có xe to, màu sắc và bóng đổ rõ, nền đường đơn giản; ảnh thật nhiều chi tiết, tương phản thấp và vật bị che nên đặc trưng học từ synth không chuyển được.

## 3. Quá trình thử nghiệm

Tôi không lọc ảnh mô phỏng: không đặt night, rain, fog, min_car, min_person hay synth.exclude; các lượt lấy 200 hoặc 100 ảnh theo seed 0. Ở thu1, giả thuyết thêm 200 ảnh mô phỏng sẽ tăng AP50 trên ảnh thật, kết quả 53.9 (+13.3 so với real_only); tôi quyết định giảm còn 100 ảnh cho thu2. thu2 đạt 51.7 (−2.2 so với thu1), vẫn cao hơn real_only, nên tôi giữ 100 ảnh và thử augmentation. thu3 bật fliplr đạt 55.2 (+3.5 so với thu2): trong results/thu3_batch.jpg, các ô r059 và r046 vẫn giữ đúng box sau khi lật, xe và người còn nhận ra. thu4 bật mosaic đạt 55.8 (+4.1 so với thu2, +0.6 so với thu3); trong results/thu4_batch.jpg vật bị thu nhỏ và cắt ở mép ô ghép, một số box sát đường nối bị cắt nhưng vẫn nhận ra xe và người.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| synth_only | 0+448+0 | 400 | 480 | 10 | 42.5 | 55.9 | 29.1 | 37.6 | 85.5 | 100.0 |
| real_only | 30+0+0 | 400 | 480 | 10 | 40.6 | 65.0 | 16.3 | 52.0 | 79.3 | 84.9 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 55.8 | 69.7 | 41.9 | 64.0 | 74.1 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 55.2 | 69.5 | 40.9 | 58.4 | 73.7 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 53.9 | 73.5 | 34.2 | 59.2 | 76.3 | 100.0 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 51.7 | 69.5 | 33.9 | 56.8 | 75.5 | 99.8 |

Tôi chọn thu4 vì có AP50 trên ảnh thật cao nhất (55.8), tăng 15.2 điểm so với real_only (40.6). Giới hạn: cả sáu lượt đều được chọn và so trên cùng 24 ảnh thật, chỉ có 125 box chuẩn, nên dễ chọn nhầm theo nhiễu; chênh lệch vài điểm giữa các lượt chưa chắc có ý nghĩa thống kê và không có tập validation độc lập để xác nhận.
