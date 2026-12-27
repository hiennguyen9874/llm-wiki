# Pi Roam

**Pi Roam là nền tảng agent tự host, nhiều người dùng chung, của Earendil**, ra mắt public alpha ngày 21/12/2026. Bạn chạy một server trên máy của mình rồi truy cập bằng desktop app hoặc trình duyệt. Nó đi kèm sẵn một coding agent, và gần như mọi thứ, kể cả app coding, đều là plugin nên có thể sửa hoặc thay. ([Pi Roam](wiki/pi-roam.md))

> ⚠️ **Chưa có sandbox:** agent có toàn quyền trên máy nó làm việc. Phân quyền chỉ áp dụng cho các đối tượng trong Roam, không giới hạn lệnh shell. Nên chạy trên VM hoặc máy phụ, và chỉ mời người bạn tin tưởng giao cả máy.

## Cách hoạt động
- **Server** chạy lâu dài và mở một **worker** riêng cho mỗi session đang hoạt động.
- Lệnh shell chạy trên **máy làm việc**, có thể là máy khác qua SSH. Đóng tab không tự làm dừng việc đang chạy.
- **Pi Durable** lo phục hồi sau crash, còn **Chord** đồng bộ trạng thái giữa các tiến trình.

Chi tiết: [Runtime Architecture](wiki/pi-roam-runtime-architecture.md), [Crash Recovery](wiki/pi-roam-terminal-recovery.md)

## Cách sử dụng
1. **Chọn nơi chạy:** app Mac, app Windows (còn thử nghiệm), hoặc server Linux dùng qua web.
2. **Kết nối model:** Radius, OpenRouter, Anthropic, OpenAI, GitHub Copilot, Google hoặc endpoint tương thích.
3. **Mở "Coding"**, rồi chat ngay hoặc tạo project gắn với một thư mục.
4. **Yêu cầu agent** viết code, hoặc tạo widget/plugin.
5. **Chia sẻ session** bằng link. Khách không cần tài khoản, nhưng dùng model trên quota của bạn.
6. **Truy cập từ xa** qua [Pi Radius](wiki/pi-radius.md) (cloud relay tùy chọn), Tailscale hoặc reverse proxy.

Wiki chưa có lệnh cài đặt và yêu cầu hệ thống. ([Self-Hosting](wiki/pi-roam-self-hosting.md))

## Làm được gì
- **Coding:** đọc, sửa file, chạy bash, dùng terminal chung với agent.
- **Tự tạo giao diện:** *widget* là trang HTML nhỏ trong một session, *plugin* dùng lại được trên toàn instance. ([Plugins and Widgets](wiki/pi-roam-plugins-and-widgets.md))
- **Cộng tác trực tiếp:** nhiều người cùng thao tác trên chat, bảng vẽ và app.
- **Điều phối nhiều agent:** qua bảng Kanban, hoặc sub-agent tự cập nhật tiến độ. ([Agent Orchestration](wiki/pi-roam-agent-orchestration.md))
- **Ngoài coding:** các demo có điều khiển máy in 3D, quản lý cây trồng, dọn ổ đĩa và soạn nhạc.

## So sánh

| Công cụ | So với Pi Roam | Bằng chứng |
| --- | --- | --- |
| **Pi CLI** | Agent tối giản trong terminal. Roam có GUI, multiplayer và plugin, nhưng chưa có giao diện terminal tốt và không thay thế CLI | Thông báo của Earendil |
| **T3 Code** | Khách chat được nhưng không truy cập được mọi thứ. Ở Roam, khách dùng được cả những thứ chủ máy đã tạo | Một demo ngắn, không rõ phiên bản |
| **Orca** | Có trong tiêu đề video nhưng không có nội dung so sánh cụ thể | Chưa đủ |
| **Claude Code, Codex, Cursor** | Wiki chưa có nguồn so sánh | Chưa có |

## Có nên dùng? (nhận định tổng hợp)
- **Hợp** nếu bạn muốn tự host, làm việc nhóm trực tiếp với agent, hoặc tự xây công cụ riêng.
- **Chưa hợp** nếu bạn cần sandbox, sự ổn định hoặc UI trau chuốt. Lập lịch và sao lưu cũng mới nằm trong kế hoạch lúc ra mắt.

**Độ tin cậy:** phần lớn thông tin đến từ nhà phát triển, video và bài đăng trên X, chưa được kiểm chứng độc lập. Tôi chỉ dùng wiki đã biên soạn, không mở lại nguồn gốc và không sửa gì trong wiki.

Nếu bạn muốn so sánh kỹ với Claude Code, Codex hay Cursor, hãy thêm tài liệu của chúng vào `raw/` để tôi ingest.