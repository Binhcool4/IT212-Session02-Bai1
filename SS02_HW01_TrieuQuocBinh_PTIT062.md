# BÀI 1: Phân tích & Lựa chọn Công Cụ Tối Ưu

## Đáp án: Phương án C

### Lý do lựa chọn

Phương án C là tối ưu nhất vì sử dụng đúng công cụ cho từng loại công việc:

* **Web Chat** để viết tài liệu API vì có khả năng xử lý ngôn ngữ và tạo nội dung Markdown tốt.
* **Agentic/Repository-wide Assistant** để refactor lớp `Book` trên nhiều file (`Book.java`, `BookService.java`, `BookController.java`, `BookRepository.java`) vì có thể phân tích toàn bộ dự án và cập nhật đồng bộ.
* **Inline Code Assistant** để sửa lỗi cú pháp nhỏ vì có thể sửa trực tiếp trong IDE nhanh chóng.

### Ưu điểm

* Tận dụng hiệu quả **Context Window** của từng công cụ.
* Giảm **Context Switching** (chuyển đổi qua lại giữa IDE và trình duyệt).
* Tăng năng suất và giảm nguy cơ bỏ sót khi chỉnh sửa nhiều file.

---

## Nhược điểm của phương án A

* Phải liên tục copy/paste mã nguồn giữa IDE và Web Chat.
* Tốn thời gian và dễ mất ngữ cảnh dự án.
* Khó thực hiện refactor trên nhiều file vì AI không nhìn thấy toàn bộ repository.

---

## Nhược điểm của phương án B

* Phù hợp cho gợi ý và sửa code nhỏ, nhưng không mạnh về viết tài liệu API.
* Khả năng quan sát toàn bộ dự án bị hạn chế.
* Dễ bỏ sót các phụ thuộc khi refactor nhiều file.

---

## Kết luận

**Phương án C** là lựa chọn tốt nhất vì kết hợp thế mạnh của từng công cụ, giúp quản lý ngữ cảnh hiệu quả, giảm chuyển đổi ngữ cảnh và nâng cao năng suất lập trình.
