# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Trịnh Huy Đại
- **Lớp:** CNTT5
- **Link repository:** https://github.com/tdat207/D25TXCN08-B_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):** Windows 11
- **Phiên bản Python (gõ `python --version`):** Python 3.14

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Trong trường hợp xấu nhất khách tiêm nằm ở cuối danh sách hoặc không tồn tại nên vòng lặp phải duyệt qua toàn bộ `n` phần tử. |
| loc_trung | O(n^2) | Vòng lặp ngoài duyệt qua `n` khách tiêm và mỗi lần kiểm tra `in ket_qua` phải quét tuyến tính tối đa `n` phần tử đã lưu. |
| goi_het | O(n^2) | Vòng lặp chạy `n` lần và mỗi lần gọi `ds_cho.pop(0)` đều phải dịch chuyển toàn bộ các phần tử còn lại sang trái mất O(n). |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
