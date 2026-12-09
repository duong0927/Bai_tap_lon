# Bài tập lớn: Lập trình Phương pháp toán cho Máy học bằng Python với Vibe Coding

**Học phần:** Phương pháp toán cho Máy học  
**Nhóm:** [Điền số nhóm]  
**Kho mã nguồn (Git):** [Dán link GitHub của nhóm]

---

## 1. Danh sách thành viên & Tỷ lệ đóng góp

| STT | Họ và tên | MSSV | Vai trò & Phần phụ trách | Tỷ lệ đóng góp (%) |
| :-: | :--- | :--- | :--- | :-: |
| 1 | [Thành viên 1] | [MSSV] | Nhóm trưởng, Phần A (Flow), Chương 1, Tích hợp (`integration/`) | [100%] |
| 2 | [Thành viên 2] | [MSSV] | Chương 2 (Không gian vector & Ánh xạ tuyến tính) | [100%] |
| 3 | [Thành viên 3] | [MSSV] | Chương 3 (Giải tích ma trận) & Chương 5 (Tối ưu không ràng buộc) | [100%] |
| 4 | [Thành viên 4] | [MSSV] | Chương 4 (Tự học & Xác suất) & Chương 6 (MLE, MAP) | [100%] |
| 5 | [Thành viên 5] | [MSSV] | Chương 5 (Quy hoạch), Chương 6 (Thống kê, OLS), Báo cáo & Phản tư | [100%] |

---

## 2. Khai báo công cụ AI sử dụng

| Công cụ AI | Phiên bản / Mô hình | Mục đích sử dụng |
| :--- | :--- | :--- |
| [VD: Cursor / ChatGPT / Claude / Gemini] | [VD: Claude 3.5 Sonnet / GPT-4o] | Sinh mã theo đặc tả, giải thích thuật toán, gợi ý test case, gỡ lỗi |

---

## 3. Cấu trúc dự án

```text
bai-tap-lon/
├── .gitignore                 # Loại trừ file tạm, cache, môi trường ảo
├── pytest.ini                 # Cấu hình đường dẫn chạy kiểm thử tự động
├── requirements.txt           # Danh sách thư viện Python cần thiết
├── README.md                  # Tài liệu hướng dẫn dự án
├── PROMPT_LOG.md              # Nhật ký tổng hợp toàn bộ prompt của 6 chương
├── reflection.pdf             # Báo cáo phản tư quy trình Vibe Coding (Phần C2)
├── flow/                      # Phần A: Sơ đồ flow, RULES.md, prompt templates, checklist, risks
├── chapters/                  # Phần B: Mã nguồn, đặc tả, test, prompt và phân tích cho 6 chương
│   ├── ch1_linear_algebra/    # Chương 1: Ma trận – Định thức
│   ├── ch2_vector_spaces/     # Chương 2: Không gian vector & Ánh xạ tuyến tính
│   ├── ch3_matrix_calculus/   # Chương 3: Giải tích ma trận
│   ├── ch4_probability/       # Chương 4: Tổ hợp & Xác suất (kèm selfstudy.md)
│   ├── ch5_optimization/      # Chương 5: Các bài toán tối ưu
│   └── ch6_estimation/        # Chương 6: Đặc trưng mẫu & Phương pháp ước lượng
└── integration/               # Phần C1: Mini-pipeline ML tích hợp 6 chương
```

---

## 4. Hướng dẫn cài đặt và chạy kiểm thử

### Bước 1: Cài đặt thư viện
Mở Terminal tại thư mục gốc `bai-tap-lon/` và chạy lệnh:
```bash
pip install -r requirements.txt
```

### Bước 2: Chạy kiểm thử tự động (1 lệnh duy nhất)
Chạy toàn bộ bộ test của cả 6 chương và phần tích hợp:
```bash
python -m pytest
```

Chạy kiểm thử riêng cho từng chương (ví dụ Chương 1):
```bash
python -m pytest chapters/ch1_linear_algebra/tests/
```

---

## 5. Tổng quan nội dung 6 chương & Tích hợp

1. **Chương 1 (`ch1_linear_algebra`):** Phép toán ma trận cơ bản, nhận dạng ma trận, định thức (Laplace & khử Gauss), hạng ma trận, nghịch đảo (Gauss–Jordan & phụ hợp), bài toán Hồi quy tuyến tính bằng phương trình chuẩn.
2. **Chương 2 (`ch2_vector_spaces`):** Chuẩn vector/ma trận, đổi cơ sở, trực chuẩn hóa Gram–Schmidt, ánh xạ tuyến tính ($\text{Im } f, \text{Ker } f$), trị riêng/vector riêng, chéo hóa trực giao, tiêu chuẩn Sylvester, khai triển Cholesky và PCA.
3. **Chương 3 (`ch3_matrix_calculus`):** Gradient/Jacobian/Hessian tính bằng số, bảng 8 công thức đạo hàm ma trận giải tích, quy tắc tích/chuỗi, khai triển Taylor bậc 1 & 2.
4. **Chương 4 (`ch4_probability`):** Tài liệu tự học (`selfstudy.md`), công thức đếm an toàn số học, định lý Bayes, các phân phối xác suất, mô phỏng Monte Carlo, bất đẳng thức Markov/Chebyshev, luật số lớn và sinh mẫu chuẩn nhiều chiều.
5. **Chương 5 (`ch5_optimization`):** Kiểm tra tính lồi, Gradient Descent (Momentum, Backtracking), phương pháp Newton, quy hoạch tuyến tính, nhân tử Lagrange và quy hoạch toàn phương.
6. **Chương 6 (`ch6_estimation`):** Đặc trưng mẫu ($S^2$ vs $S'^2$), khoảng tin cậy (mô phỏng độ phủ 10.000 mẫu), hồi quy OLS, ước lượng MLE và MAP (Beta–Bernoulli).
7. **Tích hợp (`integration`):** Luồng ML hoàn chỉnh kết nối các hàm tự cài từ Chương 1 đến Chương 6.