# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: …
Link fork GitHub: …
Nơi train và thiết bị (CPU/GPU): …

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

…

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 57.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.3 | 63.3 | 21.3 | 82.3 |
| synth_only | 42.5 | 55.9 | 29.1 | 100.0 |

Hàng synth_only cho thấy model học rất tốt trên ảnh mô phỏng nhưng tụt mạnh khi sang ảnh thật. Ở ảnh r028, model bỏ sót 10/12 vật, chủ yếu là xe nhỏ ở xa và sát mép trái, chỉ giữ được hai xe lớn gần camera. Ảnh mô phỏng CARLA có xe to, màu sắc và bóng đổ rõ, nền đường đơn giản; ảnh thật nhiều chi tiết, tương phản thấp và vật bị che nên đặc trưng học từ synth không chuyển được.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

…
