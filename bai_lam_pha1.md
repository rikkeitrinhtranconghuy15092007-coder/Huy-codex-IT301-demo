
- **Mã đề:** 09
- **Họ tên:*Trịnh Trần Công Huy*
- **Lớp:*CNTT5*
- **Link repository:*https://github.com/rikkeitrinhtranconghuy15092007-coder/HCM-K25-CNTT5-CTDL_GT-H01*
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.15.3

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem | O(n) | Trường hợp xấu nhất vòng lặp `for` phải duyệt qua toàn bộ n phần tử của danh sách để tìm mã tiêm chủng, mỗi bước so sánh tốn O(1). |
| loc_trung | O(n²) | Vòng lặp duyệt n phần tử và mỗi bước kiểm tra `not in ket_qua` trên list tốn O(n) trong trường hợp xấu nhất khi các mã đều khác nhau. |
| goi_het | O(n²) | Vòng lặp chạy n lần và mỗi lần gọi `ds_cho.pop(0)` trên list phải dịch các phần tử còn lại sang trái tốn O(n). |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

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
VXXV
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Hàm chỉ kiểm tra điều kiện dừng `len(ma) == 1` mà bỏ sót trường hợp chuỗi rỗng (`len(ma) == 0`). Khi truyền vào mã đối xứng có độ dài chẵn (như `"VXXV"`), phép cắt đệ quy `ma[1:-1]` thu gọn chuỗi về `""`, vượt qua điều kiện dừng và gây lỗi `IndexError` khi truy cập `ma[0]` và `ma[-1]`.
