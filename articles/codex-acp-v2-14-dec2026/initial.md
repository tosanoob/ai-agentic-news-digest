# Codex ACP 2.14: session cursor, quota và background work

Story ID: codex-acp-v2-14-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-11 · Digest: 2026-12-13 · Mốc biên tập UTC: 2026-12-13T00:22:44Z

## Cái mới
Adapter ACP bổ sung cursor cuối session, quota cấp kết nối, tìm transcript và báo background work.

## Cơ chế, ứng dụng và giới hạn
Adapter công bố cursor cuối phiên, danh sách model, quota tài khoản cấp kết nối và transcript phục vụ tìm kiếm. Bản sửa giữ snapshot transcript ổn định khi đọc chậm, báo công việc nền trong lượt đang chạy và tôn trọng yêu cầu approval được quản lý. Ứng dụng: IDE hoặc custom client có thể đồng bộ lịch sử, hiển thị trạng thái và quản lý quota tốt hơn. Hỗ trợ Ultrafast ở adapter không có nghĩa mọi model đều hỗ trợ chế độ đó. Release notes không chứng minh hiệu năng hay bảo mật toàn hệ thống.

Nguồn chính: https://github.com/agentclientprotocol/codex-acp/releases/tag/v2.14.0
