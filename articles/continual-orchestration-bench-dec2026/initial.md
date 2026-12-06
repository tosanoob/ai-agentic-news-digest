# Continual Orchestration Bench: memory trước thay đổi chính sách

story_id: continual-orchestration-bench-dec2026

update_id: initial

Ngày nguồn: 2026-12-01; ngày digest: 2026-12-06; thời điểm biên tập UTC: 2026-12-06T00:38:30Z.

## Phân tích

Benchmark mở rộng AutomationBench thành 128 yêu cầu thuộc tám nhóm workflow, 226 tools và 18 dịch vụ mô phỏng. Các episode có trạng thái mới; giữa chuỗi, chính sách đổi mà không báo trước. Chấm theo trạng thái cuối và hiệu quả gọi tool. Các phương pháp memory thu hẹp tối đa 30% khoảng cách từ baseline không memory tới reward tối đa; đối chứng được cấp kinh nghiệm phù hợp thu hẹp hơn một nửa nhưng vẫn không phục hồi mức reward trước thay đổi trong số episode khảo sát. Đây không phải tỷ lệ task success. Ứng dụng: lưu workflow pattern riêng khỏi policy hiện hành, kiểm tra phiên bản chính sách trước hành động và vô hiệu hóa memory lỗi thời. Giới hạn: môi trường mô phỏng, kết quả do tác giả báo cáo, chưa xác nhận peer review hoặc tái lập.

## Nguồn chính

https://arxiv.org/abs/2612.00604
