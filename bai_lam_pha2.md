# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Trịnh Trần Công Huy
- **Lớp:** HCM-KS25-CNTT5
- **Link repository:** *(chưa đẩy lên GitHub)*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini (Antigravity AI)
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
  *(điền link chia sẻ khi nộp bài)*

## 4.6. Khách rời hàng chờ

> Chấm trực tiếp trên file glowhair/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file glowhair/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                       [100%]
2 passed in 0.02s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("KH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có KH-111, khách đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng KH-111, KH-222, KH-333; khách cuối rời hàng, sau đó thêm KH-444
   roi_hang trả True; to_list() = ['KH-111', 'KH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm KH-444: to_list() = ['KH-111', 'KH-222', 'KH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng KH-111, KH-222; gọi roi_hang("KH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['KH-111', 'KH-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | — |
| TH2. Hàng chỉ có 1 khách, khách đó rời hàng | Đúng | — |
| TH3. Khách cuối rời hàng, sau đó thêm 1 khách mới | Đúng | — |
| TH4. Mã khách không có trong hàng | Đúng | — |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trong trường hợp xấu nhất phải duyệt tuần tự từ `head` đến nút cuối hoặc hết cả `n` nút khi không có trong hàng. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cập nhật trực tiếp các con trỏ `prev.next`, `head`, `tail` và giảm `_size` mà không cần duyệt thêm. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

**Không giảm**, độ phức tạp xấu nhất của cả `roi_hang` vẫn là **O(n)**. Vì dù danh sách liên kết đôi có con trỏ `prev` giúp bước gỡ node vẫn là O(1), thuật toán vẫn bắt buộc phải duyệt tìm tuần tự qua tối đa `n` phần tử (O(n)) để tìm ra vị trí của node chứa `value`.
