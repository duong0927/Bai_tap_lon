# Mẫu Prompt Chuẩn (Prompt Templates)

## Template 1: Sinh code từ đặc tả
> Đọc `flow/RULES.md` và `chapters/ch1_linear_algebra/spec.md`.
> Hãy cài đặt file `<tên_file.py>` với các hàm: `<danh_sách_hàm>`.
> Yêu cầu: thuần Python, có type hints, docstring giải thích công thức toán, không mutate input.

## Template 2: Giải bài tập tương tự Chương 1
> Dựa trên các hàm có sẵn trong `chapters/ch1_linear_algebra/src/`, hãy giải bài toán sau theo đúng phương pháp giáo trình (nêu rõ định thức, hạng hoặc biến đổi Gauss-Jordan) và viết đoạn code kiểm chứng kết quả:
> `<Dán đề bài toán vào đây>`

## Template 3: Sinh Unit Test
> Viết file `tests/test_<module>.py` dùng `pytest` kiểm tra:
> (1) Các ví dụ trong giáo trình, (2) Biên (ma trận 1x1, ma trận 0, ma trận suy biến), (3) Đối chiếu ngẫu nhiên với `numpy.linalg`.