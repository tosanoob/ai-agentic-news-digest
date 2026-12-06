# Backfill: kiểm toán SkillsBench và độ tin cậy của skill lift

story_id: skillsbench-source-audit-nov2026

update_id: initial

Ngày nguồn: 2026-11-25; ngày digest: 2026-12-06; thời điểm biên tập UTC: 2026-12-06T00:38:30Z.

## Phân tích

Bản v2 phân tích 8.769 trials và 1.531 ô configuration-task. Loại các vấn đề đo lường được xác định làm mean lift giảm từ 17,6 xuống 15,3 điểm phần trăm. Có 30/83 task cải thiện có ý nghĩa ở FDR 10%; không phát hiện task giảm có ý nghĩa, nhưng điều đó không loại trừ tác động âm. Skill gating không cải thiện có ý nghĩa trên held-out trials. Nên cố định harness, kiểm soát built-in skills, tăng số lần chạy và dùng grader độc lập. Đây là preprint đã gửi IEEE, chưa xác nhận chấp nhận. Không phải tin mới hôm nay; bổ sung archive lần đầu, không tạo update giả.

## Nguồn chính

https://arxiv.org/abs/2611.33943
