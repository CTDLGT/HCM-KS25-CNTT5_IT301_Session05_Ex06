# Bài 6 · Chèn điểm dừng GrabCar

Bản tham khảo có hỗ trợ AI dành cho việc ôn tập. Đề yêu cầu bài nộp ở mức AI-0.

## 1. Chạy tay vòng dịch của mã cũ

Ban đầu `_data` là `['Đón khách', 'Bến Thành', 'Sân bay', None]`.

| Vòng | Lệnh gán | Vùng lưu trữ sau vòng |
|---|---|---|
| j = 1 | `data[2] = data[1]` | Đón khách, Bến Thành, Bến Thành, None |
| j = 2 | `data[3] = data[2]` | Đón khách, Bến Thành, Bến Thành, Bến Thành |
| Ghi điểm mới | `data[1] = 'Chợ Lớn'` | Đón khách, Chợ Lớn, Bến Thành, Bến Thành |

Vòng `j = 1` ghi đè Sân bay trước khi điểm này được dịch.

## 2. Dịch từ phải sang trái

| Ô đích | Lệnh gán | Vùng lưu trữ sau vòng |
|---|---|---|
| 3 | `data[3] = data[2]` | Đón khách, Bến Thành, Sân bay, Sân bay |
| 2 | `data[2] = data[1]` | Đón khách, Bến Thành, Bến Thành, Sân bay |
| 1 | `data[1] = 'Chợ Lớn'` | Đón khách, Chợ Lớn, Bến Thành, Sân bay |

Hai lượt đầu tính vào `moves`. Ghi điểm mới vào ô 1 không tính vào số lượt dịch.

## 3. Lỗi khi vùng lưu trữ đầy

Sau lần chèn đầu, `_size = _capacity = 4`. Chỉ số ô hợp lệ là 0 đến 3. Mã cũ không mở rộng nên ở lượt `j = 3` cố ghi `data[4]` và báo `IndexError`. Bản sửa mở rộng trước khi dịch. Số lượt sao chép do mở rộng ghi riêng vào `copies`.

## 4. Chỉ số âm và chỉ số vượt

Với bốn điểm, mã cũ dùng trực tiếp `-1` trong vòng dịch và phép gán, tức ô cuối vùng lưu trữ, đồng thời vòng dịch đi từ `j = -1` đến `j = 3`. Theo đặc tả, `-1 + 4 = 3` để chèn trước điểm cuối. Mã cũ với `-99` truy cập ngoài vùng lưu trữ. Bản sửa cộng độ dài cho chỉ số âm, rồi giới hạn vị trí vào khoảng 0 đến `_size`, nên `-99` chèn đầu và `99` chèn cuối trong ví dụ.

## 5. Số tham chiếu dịch với lộ trình 6 điểm

| Vị trí | Số tham chiếu dịch |
|---|---:|
| 0 | 6 |
| 2 | 4 |
| 6 | 0 |

Với `n` điểm và vị trí hợp lệ `i`, cần dịch `n - i` tham chiếu. Trường hợp tốt nhất là chèn cuối khi còn chỗ, O(1). Trường hợp xấu nhất là chèn đầu hoặc mở rộng lúc đầy, O(n). Bộ nhớ tạm của phép dịch là O(1), còn mở rộng tạo một vùng mới O(n).

## 6. Kiểm thử

Mỗi ca tạo lộ trình mới. Số chép là mức tăng của `copies` riêng trong lần chèn.

| Dữ liệu | Mong đợi | Chạy thực tế |
|---|---|---|
| Rỗng, chèn X tại 0 | X, dịch 0, chép 0 | X, dịch 0, chép 0 |
| A, B đang đầy, chèn X tại 0 | X, A, B, dịch 2, chép 2, sức chứa 4 | X, A, B, dịch 2, chép 2, sức chứa 4 |
| A, B, C, chèn X tại -1 | A, B, X, C, dịch 1 | A, B, X, C, dịch 1 |
| A, B, C, chèn X tại -99 | X, A, B, C, dịch 3 | X, A, B, C, dịch 3 |
| A, B, C, chèn X tại 99 | A, B, C, X, dịch 0 | A, B, C, X, dịch 0 |

- `python -B lo_trinh.py` in đúng bốn dòng mẫu. Lần chèn đầu dịch hai điểm và lộ trình cuối có bảy điểm.
- `python -B -m pytest -q -p no:cacheprovider` đạt 4/4 test của giảng viên.
- Đối chiếu với `list.insert` ở 697 tổ hợp độ dài 0–16 và chỉ số -20 đến 20. Kết quả trùng ở cả 697 tổ hợp.
