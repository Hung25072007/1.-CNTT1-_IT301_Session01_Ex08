# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---:|---:|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

**Công thức làm tròn lên:**

`(n_orders + size - 1) // size`

## 2. start của trang 1 và công thức đúng

Code cũ: `start = page * size`

Với trang 1: `start = 1 * 3 = 3`.

Đơn mới nhất nằm ở vị trí `0` trong `newest_first`.

**Công thức đúng:**

`start = (page - 1) * size`

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trang 0 hiện 3 đơn vì code cũ không kiểm tra số trang hợp lệ, khiến `start = 0`.

Cần kiểm tra:
- `page >= 1`.
- `page <= total_pages(len(orders), size)`.
- `size > 0`.

Nếu không hợp lệ, trả về `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

`orders[::-1]` tạo một list mới chứa toàn bộ đơn hàng.

Với 50.000 đơn, tạo thêm 50.000 phần tử.

Bộ nhớ phụ của `get_page` cũ là **O(n)**.

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Công thức:

`start = len(orders) - (page - 1) * size - 1`

Với 7 đơn, trang 2, mỗi trang 3 đơn:

`start = 7 - (2 - 1) * 3 - 1 = 3`

| Lượt | i | Đơn thêm vào kết quả |
|---|---:|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả: `['DH8004', 'DH8003', 'DH8002']`

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Trong đó:
- `n`: Tổng số đơn hàng.
- `size`: Số đơn hàng mỗi trang.
