Phân tích lỗi: chia lô đơn hàng cho kho

1. Kiểu dữ liệu của batch / 2 và biểu thức chia đôi làm tròn lên
- Phép batch / 2 trong Python là phép chia thực, trả về kiểu float (ví dụ 625 / 2 = 312.5) nên bị lẻ đơn.
- Biểu thức chia đôi làm tròn lên chỉ dùng số nguyên: (batch + 1) // 2.
- Kiểm tra với 625 đơn: (625 + 1) // 2 = 313, nửa còn lại là 312 (313 + 312 = 625), không mất đơn nào.

2. Chạy tay 1.000 đơn, sức chứa 500
- Lượt 1: batch trước = 1000, điều kiện 1000 >= 500 (Đúng), batch sau = 500.
- Lượt 2: batch trước = 500, điều kiện 500 >= 500 (Đúng), batch sau = 250.
- Lượt 3: batch trước = 250, điều kiện 250 >= 500 (Sai, dừng).
Vì sau lượt 1 lô đã bằng đúng 500 (đạt sức chứa) nhưng điều kiện batch >= capacity vẫn đúng nên bị chia thêm một lần thành 250.
Cách sửa: đổi điều kiện thành while batch > capacity:.

3. Vì sao capacity = 0 làm vòng lặp không dừng
Thử với n_orders = 100, capacity = 0:
- Dùng batch / 2: lượt 1 = 50.0, lượt 2 = 25.0, lượt 3 = 12.5, lượt 4 = 6.25... giảm mãi không âm nên batch >= 0 luôn đúng (kể cả khi về 0.0).
- Dùng (batch + 1) // 2: lượt 1 = 50, lượt 2 = 25, lượt 3 = 13, lượt 4 = 7... đến khi batch = 1 thì (1 + 1) // 2 = 1, kẹt vĩnh viễn ở 1 nên điều kiện batch > 0 hay batch >= 0 đều không dừng.
Kiểm tra cần thêm trước vòng lặp: if capacity <= 0: return None.

4. Số lần chia đôi theo n (capacity = 500)
- n = 1.000: 1 lần
- n = 10.000: 5 lần
- n = 100.000: 8 lần
- n = 1.000.000: 11 lần
Khi n tăng 10 lần, số lần chia tăng thêm khoảng 3 đến 4 lần (xấp xỉ log2(10) ~ 3,32).

5. Vì sao là O(log n)
- Sau mỗi bước, batch giảm đi một nửa nên số bước lặp chỉ tỉ lệ với log2(n) chứ không duyệt qua từng đơn (n bước), do đó độ phức tạp là O(log n).
- Không cần ghi cơ số vì theo công thức đổi cơ số log_a(n) = log_b(n) / log_b(a), các logarit khác cơ số chỉ khác nhau một hệ số hằng và bị lược bỏ trong ký hiệu Big-O.

6. Ước lượng với 8.000.000 đơn
- Ước lượng: 1.000.000 đơn cần 11 lần chia; 8.000.000 gấp 1.000.000 đúng 8 = 2^3 lần nên cần thêm 3 lần chia nữa, tổng là 11 + 3 = 14 lần.
- Kiểm chứng: chạy split_batches(8000000, 500) ra (14, 489), đúng 14 lần chia.
