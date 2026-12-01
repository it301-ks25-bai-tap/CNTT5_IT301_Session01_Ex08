# Phân tích lỗi phân trang

| Số đơn (3 đơn/trang) | Chia lấy phần nguyên | Số trang đúng |
|---|---:|---:|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Dùng `(n_orders + size - 1) // size` với `size > 0` để tính thêm trang cuối nếu còn đơn lẻ.

Trang 1 trước đây bắt đầu ở `1 * 3 = 3` trong `newest_first`, trong khi đơn mới nhất ở chỉ số 0. Độ lệch đúng là `(page - 1) * size`. Trang 0 cũ lại bắt đầu ở 0 nên vẫn lấy ba đơn. Cần loại `page < 1` và những trang có độ lệch từ số đơn trở lên.

`orders[::-1]` tạo một list mới gồm 50.000 tham chiếu nếu có 50.000 đơn, nên cần O(n) bộ nhớ.

Trong list gốc, bắt đầu ở `n - 1 - (page - 1) * size` rồi đi lùi. Trang 2, 7 đơn, 3 đơn/trang bắt đầu ở chỉ số 3.

| Lượt | Chỉ số | Đơn |
|---|---:|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

| Cách lấy trang | Thời gian | Bộ nhớ thêm kể cả kết quả |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(min(n, size)), tối đa O(size) | O(min(n, size)), tối đa O(size) |

Trang không hợp lệ trả ngay trong O(1). Cách mới dùng O(1) bộ nhớ phụ nếu bỏ qua danh sách kết quả.
