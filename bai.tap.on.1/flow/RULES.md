# Quy tắc Vibecode (AI Coding Rules)

1. **Không dùng thư viện giải sẵn cho lõi thuật toán:** Các file trong `src/` phải tự cài đặt logic toán học (vòng lặp, biến đổi sơ cấp), KHÔNG gọi `numpy.linalg.det`, `numpy.linalg.inv`, `numpy.linalg.matrix_rank`.
2. **Định dạng dữ liệu thống nhất:** Mọi ma trận đầu vào/đầu ra dùng `list[list[float]]` (hoặc `complex` khi tính chuyển vị liên hợp $A^H$). Không làm biến đổi (mutate) ma trận đầu vào của người gọi.
3. **Ổn định số học (Numerical Stability):** Luôn dùng ngưỡng sai số `tol = 1e-10` khi kiểm tra phần tử bằng 0 và dùng chọn phần tử trụ từng phần (partial pivoting) trong khử Gauss / Gauss-Jordan.
4. **Xử lý ngoại lệ rõ ràng:** Ném `ValueError` kèm thông báo cụ thể khi sai kích thước ma trận, ma trận không vuông, hoặc ma trận suy biến (không khả nghịch).
5. **Kiểm thử bắt buộc:** Mọi hàm mới phải có unit test tương ứng trong `tests/`, đối chiếu cả ví dụ giáo trình lẫn `numpy.linalg`.