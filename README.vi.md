# Enterprise UI/UX Design Guidelines — Agent Skill

[English](README.md) | **Tiếng Việt**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Spec%20Compliant-15803D.svg)](https://agentskills.io/specification)
[![WCAG 2.2 AA](https://img.shields.io/badge/Accessibility-WCAG%202.2%20AA-1D4ED8.svg)](https://www.w3.org/TR/WCAG22/)

Bộ Agent Skill dựa trên bằng chứng dành cho thiết kế, đánh giá và triển khai giao diện phần mềm doanh nghiệp — xoay quanh thứ tự ưu tiên cốt lõi: **hoàn thành đúng nghiệp vụ trước, tránh mất dữ liệu thứ hai, rồi mới rút ngắn thời gian**.

Tương thích với **Claude Code**, **Antigravity**, **Codex**, **Gemini CLI**, **Cursor** và mọi nền tảng hỗ trợ [Agent Skills Specification](https://agentskills.io/specification).

## Tại sao nên dùng Skill này? (Không skill vs. Có skill)

AI mặc định thường tạo ra giao diện trông gọn mắt nhưng dễ gãy trong vận hành ERP, kế toán hoặc kho vận thực tế. Dưới đây là khác biệt thực đo trên cùng một đề bài rà soát đặc tả **Duyệt Hoàn Ứng Chi Phí** ([xem đối chiếu đầy đủ →](examples/expense-approval-review-comparison.md)):

| Lỗi vận hành doanh nghiệp | Agent mặc định (Không skill) | Khi dùng Skill này |
|---|---|---|
| **Đổi bộ lọc khi đang chọn hàng loạt** | Bỏ sót | Bắt buộc xóa chọn có thông báo hoặc xác nhận lại phạm vi (*trang hiện tại* vs. *toàn bộ lọc*) |
| **Lỗi cục bộ khi duyệt hàng loạt** | Bỏ sót | Tách **thành công / thất bại / chưa rõ**; chỉ thử lại dòng xác định chưa xử lý |
| **Mất phản hồi mạng khi đang gửi** | Chỉ khuyên thử lại khi lỗi | Giữ nguyên bản nhập và **tra trạng thái giao dịch trước khi gửi lại** |
| **Đa tiền tệ & 3 loại tổng** | Chỉ ghi chung "tổng tiền" | Tách bạch **tổng trang**, **tổng đã chọn**, **tổng toàn bộ lọc** theo từng tiền tệ |
| **WCAG 2.2 AA trên nền xám `#F3F4F6`** | Bỏ sót kích thước vùng bấm & thao tác bàn phím | Bắt đủ lỗi `#16A34A` (2.99:1), `#EA580C` (3.23:1), `#DC2626`/`#6B7280` (4.39:1) trên `#F3F4F6`, vùng bấm ≥24×24 px & luồng bàn phím |
| **Ngộ nhận & định kiến UX** | Coi đặc tả là ràng buộc cứng | Phân loại **`MUST / SHOULD / MAY / VALIDATE`**, phản biện Miller 7±2 & 3-Click, hỏi rõ quy tắc nghiệp vụ còn mở trước khi thiết kế |

> Xem thêm ví dụ đánh giá tiếng Việt cho màn hình kho vận tại [`examples/wms-dispatch-review-vi.md`](examples/wms-dispatch-review-vi.md).

## Cài đặt nhanh

Chỉ nên cài **một** phiên bản ngôn ngữ vào thư mục skill của agent để tránh trùng ngữ cảnh và tiết kiệm token.

### Cách 1: Cài 1 dòng với `npx skills`

```bash
# Cài tương tác (chọn bản Tiếng Việt hoặc Tiếng Anh)
npx skills add hddung89/enterprise-ui-ux-design-guidelines
```

### Cách 2: Cài theo workspace (dùng chung cho cả nhóm)

```bash
# Bản Tiếng Việt
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines .agents/skills/

# HOẶC Bản Tiếng Anh
mkdir -p .agents/skills
cp -r enterprise-ui-ux-design-guidelines-en .agents/skills/
```

### Cách 3: Cài ở mức người dùng (áp dụng cho mọi dự án)

- **Antigravity / Codex / Gemini CLI (đa nền tảng):** sao chép thư mục skill đã chọn vào `~/.agents/skills/` (hoặc `~/.gemini/config/skills/` với Antigravity).
- **Claude Code:** sao chép thư mục skill đã chọn vào `~/.claude/skills/`.

## Các phiên bản hiện có

| Thư mục | Ngôn ngữ | Tên Skill | Mô tả |
|---|---|---|---|
| [`enterprise-ui-ux-design-guidelines/`](enterprise-ui-ux-design-guidelines/SKILL.md) | Tiếng Việt | `enterprise-ui-ux-design-guidelines` | Phiên bản tiếng Việt đầy đủ (kèm từ khóa kích hoạt song ngữ EN/VI) |
| [`enterprise-ui-ux-design-guidelines-en/`](enterprise-ui-ux-design-guidelines-en/SKILL.md) | Tiếng Anh | `enterprise-ui-ux-design-guidelines-en` | Phiên bản tiếng Anh đồng bộ đầy đủ cấu trúc và quy chuẩn |

> Cả hai phiên bản có cấu trúc tương đương nhau (102 dòng).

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

## Ví dụ câu lệnh (Prompt)

- **Thiết kế:** *"Thiết kế màn hình Danh sách & Duyệt Hóa đơn đầu vào cho ERP kế toán (25 dòng/trang, đa tiền tệ, duyệt hàng loạt, cảnh báo sai lệch)."*
- **Đánh giá:** *"Đánh giá đặc tả màn hình Duyệt Phiếu Xuất Kho này về rủi ro sai giao dịch, thao tác hàng loạt và tương phản WCAG 2.2 AA."*
- **Triển khai:** *"Triển khai bảng danh sách chứng từ có chọn hàng loạt theo trang, banner đối soát lỗi cục bộ và drawer chi tiết điều khiển được hoàn toàn bằng bàn phím."*

## Tài liệu đối chiếu & Giấy phép

- Nielsen Norman Group — [Short-Term Memory and Web Usability](https://www.nngroup.com/articles/short-term-memory-and-web-usability/), [The 3-Click Rule](https://www.nngroup.com/articles/3-click-rule/), [Vertical Navigation](https://www.nngroup.com/articles/vertical-nav/)
- W3C — [WCAG 2.2 Specification](https://www.w3.org/TR/WCAG22/), [Contrast (Minimum) 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Target Size (Minimum) 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- Agent Skills — [Open Specification](https://agentskills.io/specification)

Phát hành theo giấy phép [MIT License](LICENSE). Hoan nghênh mọi góp ý, Issue và tình huống UX doanh nghiệp thực tế!
