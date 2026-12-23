# Redesign bằng Claude Design từ screenshot và bản mô tả

Wiki chưa có quy trình redesign từ bộ screenshot theo folder. Các bước dưới đây là **tổng hợp của tôi** từ các concept liên quan. Tính năng được dẫn nguồn đều lấy từ video hướng dẫn, chưa được kiểm chứng. Tôi không mở `raw/`.

**Nguyên tắc chính:** screenshot cho biết *hiện có gì*, bản mô tả cho biết *cần làm gì*, còn design system quyết định *giao diện mới trông ra sao*. Nếu không nói rõ, Claude dễ sao chép lại giao diện cũ.

## 1. Chuẩn bị tài liệu

Với mỗi page, giữ screenshot và mô tả cùng một chỗ:

```text
redesign/
  00-brief.md          # sản phẩm, người dùng, mục tiêu, điều không được đổi
  brand/               # logo, font, icon
  references/          # 4–5 mẫu thích, ghi rõ lấy gì từ mỗi mẫu
  01-login/   screenshots + page.md
  02-dashboard/ ...
```

Mỗi `page.md` nên có:
- Mục đích và hành động chính
- Nội dung, dữ liệu bắt buộc
- Các trạng thái: empty, error, loading
- **Giữ lại**, **vấn đề hiện tại** và **mong muốn**

Nên ghi cả điểm tốt lẫn điểm xấu, vì nếu không Claude có thể làm lại hết và mất phần đang ổn ([iteration](wiki/claude-design-iteration.md)). Hãy che dữ liệu khách hàng thật trong ảnh trước khi upload.

## 2. Tạo design system trước

Vào claude.ai/design → menu design system → tạo mới ([design system](wiki/claude-design-system.md)).

- **Giữ brand, chỉ làm mới UI:** upload logo, font và 3–5 screenshot tiêu biểu nhất.
- **Đổi hẳn phong cách:** upload logo và references, **không đưa screenshot cũ vào đây**, vì mọi thứ upload đều được coi là chuẩn của brand.

```text
Tạo design system cho [sản phẩm], dành cho [người dùng], cảm giác [tính từ cụ thể].
Gồm: color palette, type scale, spacing tokens, và các component
button, form field, card, table, navigation, modal.
Dùng một bộ icon duy nhất: Lucide.
Không dùng nền kem, headline serif có chữ in nghiêng, accent cam nâu.
```

Kiểm tra kỹ và sửa ở bước này, trước khi dựng màn hình.

## 3. Audit giao diện cũ

Tạo project dùng design system vừa rồi, đính kèm brief và tài liệu của các page chính:

```text
Đây là screenshot giao diện HIỆN TẠI và mô tả từng page.
Chưa thiết kế gì. Hãy:
1. Liệt kê vấn đề UX/UI của từng page, xếp theo mức độ nghiêm trọng.
2. Chỉ ra các pattern không nhất quán giữa các page.
3. Đề xuất layout và navigation chung.
4. Hỏi tôi những điểm chưa rõ.
```

## 4. Làm thử một page

Chọn page đại diện, thường là dashboard hoặc page nhiều component nhất:

```text
Redesign page Dashboard bằng design system hiện có.
- Screenshot chỉ để hiểu nội dung và chức năng, KHÔNG sao chép layout hay style.
- Giữ đủ các chức năng trong page.md, không tự thêm số liệu hay tính năng.
- Tạo 3 phương án: (A) gần layout cũ, (B) tối ưu cho tác vụ chính, (C) táo bạo hơn.
- Hiển thị desktop và mobile cạnh nhau.
```

## 5. Chỉnh sửa và chốt hướng

| Chế độ | Dùng khi |
| --- | --- |
| **Chat** | Đổi cấu trúc, layout |
| **Comment** | Sửa một phần tử cụ thể |
| **Edit** | Tự chỉnh size, màu, spacing, không cần prompt |

## 6. Làm các page còn lại

Làm theo từng luồng, mỗi lần khoảng 2–4 page:

```text
Áp dụng layout và component của Dashboard đã duyệt cho page [X], [Y].
Không tạo style hay component mới nếu design system đã có.
Nội dung và chức năng theo page.md đính kèm.
```

Lưu các góp ý lặp lại vào `designfeedback.md` để đính kèm lần sau, vì các nguồn không thống nhất về việc Claude có nhớ góp ý cũ hay không.

## 7. Kiểm tra và bàn giao

- Đối chiếu từng page với `page.md`: thiếu chức năng nào, có nội dung bịa không?
- Yêu cầu **"create a working prototype"** để bấm thử luồng ([prototypes](wiki/claude-design-prototypes.md)).
- Export → handoff sang Claude Code, yêu cầu giữ nguyên style. Routing, backend và dữ liệu thật phải làm thêm ([code handoff](wiki/claude-design-code-handoff.md)).

## Giới hạn cần biết

- Wiki không ghi Claude Design có nhận nguyên folder hay giới hạn số file không. Cách an toàn là đính kèm theo từng page.
- Claude Design dùng chung hạn mức với Claude chat, nên tránh đưa tất cả page vào một lần.
- Đừng kỳ vọng file export có layer để tách ra trong phần mềm thiết kế khác ([deliverables](wiki/claude-design-deliverables.md)).

Nếu bạn cho tôi đường dẫn folder, tôi có thể đọc ảnh và mô tả, rồi viết sẵn `00-brief.md`, chuẩn hóa các `page.md` và soạn prompt cho từng page. Bạn muốn **giữ brand hiện tại** hay **đổi hẳn phong cách**?