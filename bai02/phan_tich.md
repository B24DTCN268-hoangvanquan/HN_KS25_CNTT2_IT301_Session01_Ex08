- Phân tích lỗi - Phân trang lịch sử đơn hàng.

1. Tính tổng số trang 

- Với n_orders = 7 và size = 3, phép chia nguyên 7 // 3 cho kết quả bằng 2, làm tròn xuống nên thiếu mất 1

trang cho đơn dư (DH8001).

- Công thức tính số trang làm tròn lên chỉ dùng phép tính số nguyên (với n_orders > 0 và size > 0):
  
  (n_orders + size - 1) // size