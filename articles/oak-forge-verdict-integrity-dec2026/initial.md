# OAK-Forge: kiểm chứng verdict của AI infrastructure agents

Story ID: oak-forge-verdict-integrity-dec2026

Update ID: initial

Ngày nguồn: 2026-12-06

Ngày digest: 2026-12-12; thời điểm lượt biên tập UTC: 2026-12-12T00:53:45Z

## Cái mới và cơ chế
Tách proposer khỏi evaluator; đo baseline và candidate xen kẽ trong cùng job, giữ tập đánh giá cuối độc lập và kiểm soát integrity runtime. Tác giả báo tỷ lệ false promotion 11–14% dưới tải giảm còn 2,1% với paired timing; held-out gate loại 9/161 false acceptance xuống 0/161 trong thí nghiệm quantization.

## Ứng dụng
Khi agent tối ưu inference, giữ cấu hình phần cứng và workload so sánh nhất quán, khóa tiêu chí accuracy trước khi search và kiểm tra độc lập trước khi deploy.

## Giới hạn
Preprint, kết quả do tác giả báo cáo; 312 lượt live agent chủ yếu là tác vụ ngắn một giai đoạn, chưa chứng minh deployment nhiều giai đoạn.

## Nguồn chính
- https://arxiv.org/html/2612.09760v1
