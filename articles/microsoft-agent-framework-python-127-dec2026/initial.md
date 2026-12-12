# Microsoft Agent Framework 1.27: bảo toàn nhãn luồng thông tin MCP

Story ID: microsoft-agent-framework-python-127-dec2026

Update ID: initial

Ngày nguồn: 2026-12-08

Ngày digest: 2026-12-12; thời điểm lượt biên tập UTC: 2026-12-12T00:53:45Z

## Cái mới và cơ chế
Nhãn luồng thông tin của MCP được giữ trên kết quả tool qua retry, lưu trạng thái và replay. Reload catalog cập nhật schema và mô tả mà giữ cấu hình tool. Nested workflow resume chuyển tiếp kwargs mới. Có sample lấy cảm hứng Freehand.

## Ứng dụng
Kiểm thử việc giữ hạn chế dữ liệu sau checkpoint và khi khôi phục workflow; rà soát migration embedding sang FoundryEmbeddingClient.

## Giới hạn
Release notes không chứng minh non-interference toàn hệ thống hay hiệu năng; cần kiểm thử connector và sink thực tế.

## Nguồn chính
- https://github.com/microsoft/agent-framework/releases/tag/python-1.27.0
