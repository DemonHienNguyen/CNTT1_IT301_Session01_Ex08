# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
| --------- | ---------------- | ---------------- |
| 6         | 2                | 3                |
| 7         | 2                | 3                |
| 0         | 0                | 0                |

Công thức làm tròn lên: `(n_orders + size - 1) // size`

## 2. start của trang 1 và công thức đúng

+ Start của trang thứ nhất đang lấy nhầm danh sách của trang sau khi lấy chỉ số bắt đầu đáng lẽ ra phải là từ 0 đến 2 thì lại lấy từ 3 đến 5
+ Cách sửa: Hãy lấy page trừ đi 1 trước khi lấy lại chỉ mục của danh sách

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

+ Trang 0 ở đây vẫn hiện đơn là vì ở đây không có điều kiện kiểm tra có trang số 0 hay có trang nhỏ hơn trang 1 nên khi người dùng nhấn 0 thì vẫn sẽ hiện đơn trước khi sửa bài ở trên thì vẫn hiện đơn vì sai về chỉ số trong danh sách
+ Ta sẽ thêm điều kiện kiểm tra khi page có nhỏ hơn 1 hay không nếu có thì trả về None hoặc rỗng

## 4. Bộ nhớ phụ của orders[::-1]

+ Bộ nhớ phụ của orders ở đây sẽ là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả       |
| ------ | - | -------------------------------- |
| 1      | 0 | `"DH8001", "DH8002", "DH8003"` |
| 2      | 3 | `"DH8004", "DH8005", "DH8006"` |

## 6. Bảng độ phức tạp

|                  | Thời gian | Bộ nhớ phụ |
| ---------------- | ---------- | ------------- |
| Trước khi sửa | O(n)       | O(n)          |
| Sau khi sửa     | O(K)       | O(k)          |
