# Khôi phục phiên LLM agent sau crash: conversation snapshot và giới hạn

story_id: llm-agent-session-state-recovery-dec2026

update_id: initial

Ngày nộp nguồn: 2026-11-30; ngày digest: 2026-12-03; biên tập UTC: 2026-12-03T00:49:44Z.

## Tổng quan
Preprint trên TauBench và AppWorld cho thấy snapshot hội thoại phục hồi chính xác trong cấu hình deterministic; thiếu snapshot làm tăng token 22–25% ở các lần phục hồi thành công.

## Cơ chế và kết quả
Nhóm Sahil Suneja chèn crash tại ranh giới gọi LLM, dùng inference tự host đã kiểm tra tính deterministic và lưu kết quả tool đã đến platform. Snapshot hội thoại gồm tool results tái tạo outcome, số token và chuỗi gọi LLM của lượt không crash. Không có snapshot, tỷ lệ phục hồi thành công là 78% trên TauBench và 95% trên AppWorld; các lượt thành công tốn thêm 22–25% token.

## Ứng dụng
Nên lưu checkpoint hội thoại cùng kết quả tool và thiết kế idempotency key cho side effects. Với coding agent, trạng thái filesystem hoặc tiến trình chưa được ghi vào tool result có thể cần snapshot môi trường riêng. Đây là suy luận thiết kế, không phải kết quả đo thêm.

## Giới hạn
Preprint chưa xác nhận peer review. Kết quả không bảo đảm cho inference không deterministic, crash giữa tool call hoặc side effect chưa được ghi nhận. Nguồn đã đọc là abstract, chưa kiểm tra toàn bộ cấu hình và sample size.

## Nguồn gốc
[arXiv](https://arxiv.org/abs/2612.00477)
