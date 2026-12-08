# Rủi ro Kỹ thuật & Toán học (Risks)

1. **Bùng nổ độ phức tạp Laplace ($O(n!)$):** Hàm `det_laplace` chỉ nên dùng cho $n \le 8$; với ma trận lớn phải dùng `det_gauss` ($O(n^3)$).
2. **Sai số dấu phẩy động (Floating-point error):** Một số phần tử lẽ ra bằng `0` có thể thành `1.11e-16`, làm sai hàm đếm hạng (`rank`) hoặc nhận diện ma trận suy biến. **Khắc phục:** So sánh `abs(val) < tol`.
3. **Ma trận điều kiện xấu (Ill-conditioned):** Ma trận Hilbert cấp $n \ge 8$ có định thức cực nhỏ và số điều kiện rất lớn, khiến nghịch đảo bị sai số mạnh dù về lý thuyết vẫn khả nghịch.