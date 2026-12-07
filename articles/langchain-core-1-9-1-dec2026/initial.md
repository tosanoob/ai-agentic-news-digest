# LangChain Core 1.9.1: tracer phân biệt hủy và gián đoạn

Story ID: langchain-core-1-9-1-dec2026

Update ID: initial

Ngày nguồn: 2026-12-04

Ngày digest: 2026-12-07; UTC timestamp lượt biên tập: 2026-12-07T00:39:55Z

## Cái mới
Release bổ sung trạng thái cancelled/interrupted rõ ràng từ tracer và sửa so sánh target ID của RemoveMessage.

## Cơ chế kỹ thuật
Tracer báo trạng thái kết thúc do hủy hoặc gián đoạn thay vì chỉ dựa vào trạng thái chung. Release cũng sửa phép so sánh ID đích khi xóa message.

## Ứng dụng
Phân loại run bị người dùng hủy khỏi lỗi hệ thống trong dashboard; kiểm thử cancellation và message deletion khi nâng cấp.

## Giới hạn
Release notes không chứng minh durable resume hay rollback; chưa kiểm thử tích hợp hoặc tương thích backend tracing.

## Nguồn gốc
- https://github.com/langchain-ai/langchain/releases/tag/langchain-core==1.9.1
