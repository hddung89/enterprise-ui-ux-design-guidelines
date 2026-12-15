# Enterprise UI/UX Design Guidelines — Agent Skill

[English](README.md) | **Tiếng Việt**

Bộ Agent Skill dựa trên bằng chứng dành cho thiết kế, đánh giá và triển khai giao diện phần mềm doanh nghiệp — xoay quanh thứ tự ưu tiên cốt lõi: **hoàn thành đúng nghiệp vụ trước, tránh mất dữ liệu thứ hai, rồi mới rút ngắn thời gian**.

## Các phiên bản hiện có

| Thư mục | Ngôn ngữ | Tên Skill | Mô tả |
|---|---|---|---|
| [`enterprise-ui-ux-design-guidelines/`](enterprise-ui-ux-design-guidelines/SKILL.md) | Tiếng Việt | `enterprise-ui-ux-design-guidelines` | Phiên bản tiếng Việt đầy đủ (kèm từ khóa kích hoạt song ngữ EN/VI) |
| [`enterprise-ui-ux-design-guidelines-en/`](enterprise-ui-ux-design-guidelines-en/SKILL.md) | Tiếng Anh | `enterprise-ui-ux-design-guidelines-en` | Phiên bản tiếng Anh đồng bộ đầy đủ cấu trúc và quy chuẩn |

> Cả hai phiên bản có cấu trúc tương đương nhau (102 dòng), tuân thủ [Agent Skills Specification](https://agentskills.io/specification).

## Khi nào nên dùng

Kích hoạt skill này khi AI agent thiết kế, rà soát hoặc triển khai:

- **Phần mềm quản trị nội bộ:** ERP, CRM, HRM, WMS, kế toán, mua hàng và trang quản trị (admin portal)
- **Màn hình dữ liệu mật độ cao:** bảng nhiều cột, bộ lọc, chế độ xem đã lưu, phân trang, xuất dữ liệu và thao tác hàng loạt
- **Luồng giao dịch nghiệp vụ:** biểu mẫu nhiều bước, nhập chứng từ liên tục, phê duyệt nhiều cấp, đối soát ngoại lệ và dashboard vận hành
- **Đánh giá & triển khai UX doanh nghiệp:** kiểm tra toàn vẹn dữ liệu, chống gửi lặp/xung đột đồng thời, phân quyền RBAC và khả năng tiếp cận WCAG 2.2 AA

**Khi không áp dụng:** Landing page marketing, microsite kể chuyện thương hiệu, trang tin/biên tập hoặc ứng dụng giải trí tiêu dùng.

## Nội dung chính của Skill

1. **Xác định bài toán & phân loại quyết định (`MUST / SHOULD / MAY / VALIDATE`):** Bắt buộc làm rõ các quy tắc nghiệp vụ có tác động lớn (quyền/hạn mức duyệt, khả năng hoàn tác, đa tiền tệ) trước khi thiết kế, đồng thời tách bạch ràng buộc đã chốt với giả thuyết cần kiểm chứng.
2. **Bảng tra nhanh theo nhiệm vụ:** Gợi ý mẫu điều hướng và bố cục khởi điểm (menu ngang, sidebar thu gọn, mô hình lai thanh phân hệ + sidebar theo ngữ cảnh, tìm kiếm toàn cục, panel/drawer chi tiết, nhập liệu liên tục bằng bàn phím) kèm câu hỏi kiểm tra thực tế.
3. **An toàn cho bảng dữ liệu & thao tác hàng loạt:** Ràng buộc phạm vi chọn rõ ràng (*trang hiện tại* vs. *toàn bộ kết quả lọc*), xóa chọn khi đổi lọc, sắp xếp theo giá trị gốc, căn phải `tabular-nums`, phân biệt `0` với thiếu dữ liệu (`—`), tách 3 loại tổng theo từng tiền tệ, xử lý lỗi cục bộ và xuất dữ liệu theo đúng quyền RBAC.
4. **Biểu mẫu, phê duyệt & xử lý đồng thời:** Nhãn cố định, định dạng theo cấu hình đơn vị, tách bạch 5 trạng thái vận hành (*đang tải*, *chưa có dữ liệu*, *không khớp bộ lọc*, *không có quyền*, *lỗi tải*), chống gửi trùng, kiểm tra trạng thái sau mất mạng và hiển thị khác biệt (diff) thay vì ghi đè âm thầm.
5. **Chuẩn tiếp cận web WCAG 2.2 AA:** Đo tương phản thực tế theo từng bề mặt và trạng thái (4.5:1 chữ thường, 3:1 chữ lớn & thành phần UI, không làm tròn lên), vùng bấm tối thiểu 24 × 24 CSS px, hoàn thành trọn luồng chỉ bằng bàn phím và giữ tiêu điểm không bị che.
6. **Phản biện ngộ nhận UX phổ biến:** Xử lý có căn cứ các lập luận hay gây sai lệch (giới hạn 7 mục của Miller, quy tắc 3 click, thiên kiến sidebar tuyệt đối, định kiến tuổi tác/quốc tịch khi dùng Excel).
7. **Hợp đồng đầu ra theo loại yêu cầu:** Chuẩn hóa cấu trúc phản hồi riêng cho **Thiết kế**, **Đánh giá** (`bằng chứng/vị trí → tác động → sửa cụ thể → cách kiểm tra`) và **Triển khai**.

## Quá trình chuẩn hóa thành Agent Skill

Skill được chắt lọc và nâng cấp từ tài liệu đào tạo nội bộ về nguyên tắc thiết kế giao diện phần mềm quản lý (thư mục `docs/` nội bộ, đã loại khỏi git qua `.gitignore`):

- **Thay ngộ nhận bằng tiêu chí đo được:** Chuyển Định luật Miller, Hick, Fitts và quy tắc 3 click từ quy tắc cứng thành đánh đổi cần đo kiểm theo nghiệp vụ.
- **Khắc phục lỗi tương phản WCAG 2.2 AA thực tế:** Phát hiện cặp màu trạng thái thường dùng như `#16A34A` (3.30:1) và `#EA580C` (3.56:1) rớt chuẩn AA trên nền trắng `#FFFFFF`, đề xuất cặp thay thế đạt chuẩn (`#15803D` 5.02:1 và `#C2410C` 5.18:1), đồng thời cảnh báo hiện tượng tụt tương phản trên nền xám `#F3F4F6` (ngay cả `#DC2626` và `#6B7280` tụt từ 4.83:1 xuống 4.39:1).
- **Bổ sung năng lực an toàn sản xuất (production safety):** Mở rộng sang chọn hàng loạt theo phân trang, lỗi cục bộ, chống gửi trùng, xung đột đồng thời, phạm vi quyền xuất dữ liệu và 5 trạng thái vận hành.
- **Chuyển định kiến thành giả thuyết `VALIDATE`:** Khuyến khích kiểm thử theo vai trò với dữ liệu đại diện thay vì suy đoán theo độ tuổi hay quốc tịch.

## Cài đặt

Chỉ nên cài **một** phiên bản ngôn ngữ vào thư mục skill của agent để tránh trùng ngữ cảnh và tiết kiệm token.

### Cài theo workspace (dùng chung cho cả nhóm)

```bash
# Bản Tiếng Việt
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines .agents/skills/

# HOẶC Bản Tiếng Anh
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines-en .agents/skills/
```

### Cài ở mức người dùng (áp dụng cho mọi dự án)

- **Antigravity / Codex / Gemini CLI (đa nền tảng):** sao chép thư mục skill đã chọn vào `~/.agents/skills/` (hoặc `~/.gemini/config/skills/` với Antigravity).
- **Claude Code:** sao chép thư mục skill đã chọn vào `~/.claude/skills/`.

## Ví dụ câu lệnh (Prompt)

- **Thiết kế:** *"Thiết kế màn hình Danh sách & Duyệt Hóa đơn đầu vào cho ERP kế toán (25 dòng/trang, đa tiền tệ, duyệt hàng loạt, cảnh báo sai lệch)."*
- **Đánh giá:** *"Đánh giá đặc tả màn hình Duyệt Phiếu Xuất Kho này về rủi ro sai giao dịch, thao tác hàng loạt và tương phản WCAG 2.2 AA."*
- **Triển khai:** *"Triển khai bảng danh sách chứng từ có chọn hàng loạt theo trang, banner đối soát lỗi cục bộ và drawer chi tiết điều khiển được hoàn toàn bằng bàn phím."*

## Tài liệu đối chiếu

- Nielsen Norman Group — [Short-Term Memory and Web Usability](https://www.nngroup.com/articles/short-term-memory-and-web-usability/), [The 3-Click Rule](https://www.nngroup.com/articles/3-click-rule/), [Vertical Navigation](https://www.nngroup.com/articles/vertical-nav/)
- W3C — [WCAG 2.2 Specification](https://www.w3.org/TR/WCAG22/), [Contrast (Minimum) 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Target Size (Minimum) 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- Agent Skills — [Open Specification](https://agentskills.io/specification)
