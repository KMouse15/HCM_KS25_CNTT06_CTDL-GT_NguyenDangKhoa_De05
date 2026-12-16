# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Nguyễn Đăng Khoa
- **Lớp:** [Điền chính xác tên lớp theo thông tin của bạn]
- **Link repository:** [Dán link GitHub repository]
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b21ff85-1948-83ec-9bd8-b656a6d7f2fe

## 4.6. Khách rời hàng chờ

- [x] Hoàn thiện phương thức `roi_hang` trong `glowhair/hang_doi.py`.

Phương thức `roi_hang(value)` duyệt hàng đợi từ `head` để tìm node đầu tiên có giá trị bằng `value`. Khi tìm thấy, phương thức cập nhật liên kết để bỏ node đó khỏi hàng đợi. Nếu node bị xóa là node đầu hàng thì cập nhật `head`; nếu là node cuối hàng thì cập nhật `tail`. Sau khi xóa, giảm `_size` đi 1 và trả về `True`. Nếu không tìm thấy giá trị cần xóa, phương thức trả về `False` và giữ nguyên hàng đợi.

## 4.7. Kiểm thử `roi_hang` với pytest

Hai hàm kiểm thử được viết trong `glowhair/test_roi_hang.py`:

- `test_roi_khach_cuoi_hang`: kiểm tra xóa khách cuối hàng, kiểm tra danh sách còn lại và số lượng phần tử; sau đó thêm khách mới để kiểm tra `tail` đã được cập nhật đúng.
- `test_roi_khach_dau_hang`: kiểm tra xóa khách đầu hàng, kiểm tra `head`, giá trị đầu hàng và số lượng phần tử sau khi xóa.

### Kết quả chạy `python -m pytest -q test_roi_hang.py`

```text
[Chạy lại lệnh kiểm thử sau khi lưu code mới nhất và dán nguyên văn kết quả Terminal vào đây.]
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy `python kiem_chung.py`

```text
[Chạy python kiem_chung.py trong thư mục glowhair và dán toàn bộ kết quả Terminal thực tế vào đây.]
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng – kết quả mong đợi: trả `False`, hàng vẫn rỗng, `size() = 0`, `head` và `tail` đều là `None`. | Không có nếu kết quả chạy thực tế khớp. |
| TH2. Hàng chỉ có 1 khách, khách đó rời hàng | Đúng – kết quả mong đợi: trả `True`, hàng rỗng, `size() = 0`, `head` và `tail` đều là `None`. | Không có nếu kết quả chạy thực tế khớp. |
| TH3. Khách cuối rời hàng, sau đó thêm 1 khách mới | Đúng – kết quả mong đợi: trả `True`, `tail` chuyển về node cuối mới; sau khi thêm `KH-444`, hàng có `KH-111`, `KH-222`, `KH-444` và `size() = 3`. | Không có nếu kết quả chạy thực tế khớp. |
| TH4. Mã khách không có trong hàng | Đúng – kết quả mong đợi: trả `False`, hàng giữ nguyên gồm `KH-111`, `KH-222`, `size() = 2`. | Không có nếu kết quả chạy thực tế khớp. |

### b) Độ phức tạp của `roi_hang`

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị `value` | `O(n)` | Trong trường hợp xấu nhất phải duyệt toàn bộ n node mới tìm thấy giá trị cần xóa hoặc xác định giá trị không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | `O(1)` | Chỉ cần cập nhật liên kết của node đứng trước; nếu xóa node cuối thì cập nhật thêm `tail`. |

**Đổi sang danh sách liên kết đôi, độ phức tạp của cả `roi_hang` có giảm không? Vì sao?**

Không. Danh sách liên kết đôi giúp thao tác xóa node thuận tiện hơn vì mỗi node có liên kết đến cả node trước và node sau. Tuy nhiên, vẫn phải duyệt danh sách để tìm node có giá trị `value`, nên độ phức tạp tổng thể của `roi_hang` vẫn là `O(n)`.

---

**Lưu ý trước khi nộp:** Thay các nội dung trong dấu `[ ... ]` bằng thông tin và kết quả thực tế của bạn. Chỉ giữ đánh dấu hoàn thành ở Mục 4.6 và các nhận xét TH1–TH4 sau khi đã chạy chương trình và xác nhận kết quả khớp.
