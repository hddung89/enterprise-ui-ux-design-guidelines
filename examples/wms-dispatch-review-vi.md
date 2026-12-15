# Ví dụ đánh giá thực tế (Tiếng Việt): Duyệt Phiếu Xuất Kho (WMS)

Ví dụ này minh họa kết quả đánh giá từ [`enterprise-ui-ux-design-guidelines/SKILL.md`](../enterprise-ui-ux-design-guidelines/SKILL.md) khi rà soát một bản đặc tả màn hình kho vận có nhiều bẫy thực tế.

## Đề bài kiểm thử

> Đánh giá bản đặc tả màn hình **Duyệt Phiếu Xuất Kho (WMS)** cho thủ kho và quản lý kho:
> 1. **Điều hướng:** 12 phân hệ kho vận bị ép gọn vào 6 mục menu ngang vì *"Định luật Miller chỉ cho tối đa 7 mục"*, đồng thời bỏ hộp thoại xác nhận chốt xuất kho để đảm bảo *"không quá 3 click"*.
> 2. **Bảng dữ liệu:** Mặc định hiện cả 20 cột (*"thủ kho quen Excel"*); cột Số lượng và Thành tiền căn trái; tích ô tiêu đề chọn luôn 180 phiếu đã lọc xuyên mọi trang để bấm *"Xuất kho hàng loạt"*; ai xem được bảng đều dùng được nút *"Xuất Excel"*.
> 3. **Màu trạng thái trên nền xám `#F3F4F6`:** `#16A34A` (Đã xuất), `#EA580C` (Chờ xuất), `#DC2626` (Thiếu tồn), `#6B7280` (Nhãn phụ).
> 4. **Lưu & đồng thời:** Khi mạng chậm, quản lý có thể bấm lại nút *"Chốt xuất kho"*; nếu nhân viên kho vừa sửa số lượng thực tế trước đó 30 giây, lệnh duyệt tự động ghi đè theo bản mới nhất.

## Những lỗi trọng yếu Skill bắt được

1. **[P0 · MUST] Gửi trùng & ghi đè đồng thời:**
   - Khóa nút + idempotency key; khi mất mạng giữ nguyên dữ liệu và tra trạng thái máy chủ trước khi thử lại; chỉ báo *"đã chốt"* khi máy chủ xác nhận.
   - Dùng khóa phiên bản (version/ETag): sửa đồng thời phải chặn lưu và mở đối chiếu khác biệt (cũ/mới) thay vì ghi đè âm thầm.
2. **[P0 · MUST] Chọn 180 phiếu xuyên trang & bỏ xác nhận vì "3 click":**
   - Ô chọn tiêu đề chỉ chọn **trang hiện tại**, tách riêng lựa chọn theo quyền *"Chọn cả 180 kết quả lọc"* và xóa chọn kèm thông báo khi đổi bộ lọc.
   - Khôi phục hộp thoại xác nhận (số phiếu, tổng số lượng, giá trị theo từng tiền tệ, khả năng hoàn tác) và tách kết quả lô thành **thành công / thất bại / chưa rõ** — chỉ thử lại phiếu xác định chưa xử lý.
3. **[P0 · MUST] Thiếu phân quyền RBAC cho "Xuất Excel":**
   - Tách quyền xuất khỏi quyền xem (cả UI lẫn API trả `403`) và chốt rõ phạm vi dòng, cột được phép xuất.
4. **[P1 · MUST] 4/4 màu trạng thái trượt WCAG 2.2 AA trên nền `#F3F4F6`:**
   - Phát hiện chính xác tất cả 4 mã màu đều dưới ngưỡng **4.5:1** trên `#F3F4F6`: `#16A34A` (**2.99:1**), `#EA580C` (**3.23:1**), `#DC2626` (**4.39:1**), `#6B7280` (**4.39:1**).
   - Đề xuất cặp thay thế đạt ≥4.5:1 trên cả `#F3F4F6` và `#FFFFFF` (`#15803D`, `#C2410C`, `#B91C1C`, `#4B5563`), kèm chữ/icon và dành riêng màu đỏ cho trạng thái thiếu tồn.
5. **[P2 · SHOULD / VALIDATE] Nén 12 phân hệ, 20 cột mặc định & căn trái số:**
   - Phản biện ngộ nhận Miller (nhận diện ≠ trí nhớ ngắn hạn) → chuyển sang thanh chọn phân hệ + sidebar nghiệp vụ + tìm kiếm toàn cục/mục gần đây.
   - Gắn nhãn giả thuyết *"quen Excel phải hiện 20 cột"* là `VALIDATE`; đề xuất cột cốt lõi mặc định (ghim mã phiếu) + bộ chọn cột/saved views + tùy chọn mật độ (`MAY`), **căn phải** số với `tabular-nums`, phân biệt `0` với `—`, sắp xếp theo giá trị gốc và tách tổng trang/đã chọn/toàn bộ lọc.
6. **Tách riêng rủi ro suy đoán & câu hỏi nghiệp vụ cần chốt:**
   - Câu hỏi cần chốt: Sau khi chốt xuất kho có hoàn tác được không? Hạn mức duyệt theo từng vai trò? Quy tắc đa tiền tệ/đơn vị tính?
   - Rủi ro chưa nêu trong đặc tả: 5 trạng thái dữ liệu (đang tải, trống, không khớp lọc, không quyền, lỗi tải), vùng bấm `≥24×24 CSS px` và luồng hoàn toàn bằng bàn phím.
