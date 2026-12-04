# Agent Control as Code: chính sách khai báo xuyên các lớp runtime

- story_id: agent-control-as-code-dec2026
- update_id: initial
- Ngày nguồn: 2026-12-02
- Ngày digest: 2026-12-04
- Biên tập UTC: 2026-12-04T00:07:48.004Z

## Tổng quan và điểm mới
Preprint đề xuất hợp đồng chính sách gồm hard policies, mandates, tenets và obligations; kiểm chứng bounded states và thử nghiệm preflight có cấu trúc.

## Cơ chế kỹ thuật
Jun He và Deying Yu mô hình hóa bốn nhóm quy tắc H, M, T, O nhằm đồng bộ reasoning, authorization, coordination và execution. Tác giả báo cáo Cedar khớp oracle trên 6.144 trạng thái hữu hạn, TLC kiểm tra 11.114 trạng thái không vi phạm trong mô hình. Trong thử nghiệm LLM từ log lưu lại, preflight có cấu trúc giảm escalation không cần thiết xuống 0/25 so với 19/25 GPT-5.6 và 6/25 claude-fable-5 khi chỉ dùng văn bản.

## Ứng dụng kỹ thuật (phân tích biên tập)
Có thể thiết kế policy contract dùng chung cho orchestrator và tool gateway, kiểm tra trước khi thực hiện side effect, ghi nghĩa vụ sau hành động và kiểm thử revocation. Không nên giao toàn bộ quyết định quyền cho prompt.

## Giới hạn và khả dụng
Preprint chưa xác nhận peer review; số liệu do tác giả báo cáo từ abstract, kiểm chứng hữu hạn và replay không chứng minh an toàn tuyệt đối trong production.

## Nguồn chính
https://arxiv.org/abs/2612.03493
