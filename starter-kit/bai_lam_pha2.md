# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Trịnh Huy Đại
- **Lớp:** CNTT5
- **Link repository:** https://github.com/tdat207/HN-KS25-CNTT5_CTGL_GT_H09
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://chatgpt.com/share/6b236fcd-9724-83ec-b992-5dcaa12bf078

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
hang_doi.py:55: AttributeError
FAILED test_roi_hang.py::test_roi_khach_tiem_dau_hang - AttributeError: 'LinkedQueue' object has no attribute 'is_emqty'. Did you mean: 'is_empty'?
1 failed, 1 passed, 1 warning in 0.09s