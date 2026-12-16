# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Trịnh Trần Công Huy
- **Lớp:** HCM-KS25-CNTT5
- **Link repository:** *(chưa đẩy lên GitHub)*
- **Hệ điều hành (Windows/macOS):** Windows 11
- **Phiên bản Python (gõ `python --version`):** Python 3.13.15

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach | O(n) | Vòng lặp `for` duyệt tối đa qua toàn bộ `n` phần tử của `ds_khach` khi khách cần tìm ở cuối danh sách hoặc không tồn tại. |
| loc_trung | O(n²) | Vòng lặp `for` chạy `n` lần, bên trong mỗi lần phép kiểm tra `not in ket_qua` phải duyệt tuyến tính trên list `ket_qua` tốn tối đa O(n) khi mọi mã đều khác nhau. |
| goi_het | O(n²) | Vòng lặp `while` chạy `n` lần và mỗi lần gọi `ds_cho.pop(0)` phải dịch toàn bộ các phần tử còn lại sang trái 1 ô tốn O(n). |

## 4.2. Hàng khách chờ cắt tóc

> Chấm trực tiếp trên file glowhair/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch hẹn có nút Hoàn tác

> Chấm trực tiếp trên file glowhair/lich_hen.py.

- [x] huy_hen
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file glowhair/lich_hen.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_hen, huy_hen xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file glowhair/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
"ABBA" (hoặc "GG", "")
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Trường hợp cơ sở cũ chỉ kiểm tra `len(ma) == 1` mà bỏ sót trường hợp chuỗi rỗng (`len(ma) == 0`). Với mã đối xứng có độ dài chẵn như `"ABBA"`, sau các bước cắt hai đầu `ma[1:-1]` chuỗi còn `""`, hàm không dừng mà truy cập `ma[0]` và `ma[-1]` gây ra `IndexError`.
