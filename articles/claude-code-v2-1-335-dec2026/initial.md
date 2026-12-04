# Claude Code 2.1.335: MCP connector, harness audit và Interrupt hook

- story_id: claude-code-v2-1-335-dec2026
- update_id: initial
- Ngày nguồn: 2026-12-03
- Ngày digest: 2026-12-04
- Biên tập UTC: 2026-12-04T00:07:48.004Z

## Tổng quan và điểm mới
CLI thêm đăng ký remote MCP thành connector, audit harness cũ và hook phân biệt nguồn ngắt lượt; tăng kiểm soát local MCP trong tổ chức.

## Cơ chế kỹ thuật
Lệnh claude mcp add --web đăng ký remote MCP thành connector claude.ai trên gói trả phí. /claude-api harness-audit đề xuất diff cho loop limits, delegation và context management cũ. Interrupt hook phân biệt người dùng, phiên khác và hệ thống. Enterprise Admin Console có thể chặn local MCP trừ allowlist.

## Ứng dụng kỹ thuật (phân tích biên tập)
Đối với agent dài hạn, hook ngắt lượt có thể dùng để ghi checkpoint hoặc phân loại cancellation; audit diff cần review và regression test trước khi áp dụng. Quản trị viên nên kiểm tra allowlist và quyền connector.

## Giới hạn và khả dụng
Release notes là thông tin nhà cung cấp; chưa chạy thử, chưa có benchmark về hiệu năng hay xác minh mọi gói hỗ trợ.

## Nguồn chính
https://github.com/anthropics/claude-code/releases/tag/v2.1.335
