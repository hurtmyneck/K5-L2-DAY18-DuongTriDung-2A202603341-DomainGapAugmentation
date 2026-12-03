# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603341
Link fork GitHub: https://github.com/hurtmyneck/K5-L2-DAY18-DuongTriDung-2A202603341-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU: Nvidia T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real (24 ảnh) | 136 | 0 | 0 | 7 |
| real_train (30 ảnh) | 161 | 0 | 1 | 16 |

Các trường hợp khó đa phần là các trường hợp box bị lẫn trong bóng, khó xác định. VD: ảnh r075.jpg và r079.jpg

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 64.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.6 | 61.4 | 35.8 | 75.1 |
| synth_only | 30.6 | 38.3 | 23.0 | 95.5 |

Model ở cả 6 ảnh đều miss tương đối nhiều. Ảnh thật khác ảnh ảo ở chỗ có đổ bóng, ánh sáng, ảnh thật cũng có nhiều chi tiết hơn rất nhiều 

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

| Lượt | Thay đổi | So với | AP50 thật | Chênh lệch | car | person |
|---|---|---|---:|---:|---:|---:|
| thu1 | thêm 200 ảnh synthetic | real_only | 55.1 | +6.5 | 65.4 | 44.7 |
| thu2 | giảm còn 100 ảnh synthetic | thu1 | 56.8 | +1.7 | 67.2 | 46.3 |
| thu3 | thêm fliplr 0.5 | thu2 | 51.5 | -5.3 | 65.0 | 38.0 |
| thu4 | thêm mosaic 1.0 | thu3 | 51.4 | -0.1 | 64.2 | 38.6 |
| thu5 | thêm 30 bản sao ảnh thật có dán người (paste_person 2) | thu3 | 53.8 | +2.3 | 66.3 | 41.4 |

Ảnh synthetic không lọc theo điều kiện, lấy theo seed 0.

thu1. AP50 tăng từ 48.6 lên 55.1, chủ yếu ở person (35.8 → 44.7). Tiếp theo thử giảm số ảnh mô phỏng.
thu2. AP50 đạt 56.8, hơn thu1 1.7 điểm. Chênh lệch này nhỏ.
thu3. AP50 giảm còn 51.5, person giảm từ 46.3 xuống 38.0.
thu4. AP50 51.4, gần như không đổi so với thu3, còn recall giảm từ 54.4 xuống 49.3.
thu5. So với thu3, person tăng từ 38.0 lên 41.4 và recall đạt 56.6, nhưng precision giảm từ 77.1 xuống 70.0. Lượt này còn thêm 30 bản sao ảnh thật, nên không tách riêng được tác động của việc dán người.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.6 | 61.4 | 35.8 | 52.9 | 72.0 | 75.1 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 30.6 | 38.3 | 23.0 | 24.3 | 78.6 | 95.5 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 56.8 | 67.2 | 46.3 | 52.9 | 80.0 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 55.1 | 65.4 | 44.7 | 52.2 | 78.0 | 99.8 |
| thu5 | 30+100+30 | 400 | 480 | 10 | 53.8 | 66.3 | 41.4 | 56.6 | 70.0 | 100.0 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 51.5 | 65.0 | 38.0 | 54.4 | 77.1 | 98.0 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 51.4 | 64.2 | 38.6 | 49.3 | 73.6 | 99.8 |

Cấu hình đã chọn: thu2 (AP50 thật 56.8, hơn real_only 8.2 điểm).

 Chọn thu2 vì AP50 trên 24 ảnh thật cao nhất: 56.8, hơn real_only 8.2 điểm. car tăng từ 61.4 lên 67.2, person từ 35.8 lên 46.3. Các augmentation đã thử không vượt được thu2.
