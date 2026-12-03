# Audit Terminal-Bench và SWE-bench: chưa tách được lợi thế harness theo model

story_id: coding-agent-harness-leaderboard-audit-dec2026

update_id: initial

Ngày nộp nguồn: 2026-12-01; ngày digest: 2026-12-03; biên tập UTC: 2026-12-03T00:49:44Z.

## Tổng quan
Audit preprint không tìm thấy so sánh model–harness 2×2 đủ điều kiện trong top 20 của hai leaderboard; đề xuất thiết kế thực nghiệm đồng nhất.

## Cơ chế và kết quả
Nhóm Yuanyuan Tan kiểm toán hai leaderboard bằng thiết kế 2×2: hai model chạy trên hai harness, đo chênh lệch của hai chênh lệch. Terminal-Bench 2.0 có 9/17 mục single-model top 20 nằm trong một hình vuông đầy đủ; SWE-bench Verified có 8/13. Không hình vuông nào có cả bốn submission trong 30 ngày và ghi nhận phiên bản harness phù hợp. Tác giả ước tính cần ít nhất 28 và 20 lượt model–harness tương ứng để so sánh sạch theo một protocol.

## Ứng dụng
Khi chọn harness, giữ nguyên model, task, quyền tool và ngân sách; chạy cả bốn tổ hợp và báo uncertainty theo task. Không suy ra harness tốt hơn chỉ từ thứ hạng tổng hợp.

## Giới hạn
Đây là preprint audit dữ liệu công khai, không phải benchmark chạy lại độc lập. Chưa xác nhận peer review; abstract không đủ để kiểm tra mọi chi tiết thống kê.

## Nguồn gốc
[arXiv](https://arxiv.org/abs/2612.00693)
