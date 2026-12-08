# OpenCode 2.4.5: khôi phục MCP sau mất kết nối

Story ID: opencode-2-4-5-mcp-recovery-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-04 · Digest: 2026-12-08 · UTC: 2026-12-08T00:24:11Z (mốc bắt đầu biên tập)

## Cái mới
Giữ danh sách tool khi mất kết nối, kết nối lại khi gọi tiếp và dùng danh sách đã lưu khi bắt đầu session.

## Cơ chế kỹ thuật
Runtime giữ metadata tool tách khỏi trạng thái transport; khi gọi tiếp, client thử kết nối lại. Release cũng sửa OAuth và pooling.

## Ứng dụng
Hữu ích cho coding agent dài hạn và MCP qua mạng không ổn định. Nên phân biệt tool được khai báo với tool đang sẵn sàng, kiểm tra lại schema và quyền sau reconnect, dùng idempotency cho thao tác ghi.

## Giới hạn
Release notes của nhà phát triển, chưa kiểm thử độc lập; không bảo đảm exactly-once hoặc phục hồi state server.

## Nguồn chính thức
https://github.com/anomalyco/opencode/releases/tag/v2.4.5
