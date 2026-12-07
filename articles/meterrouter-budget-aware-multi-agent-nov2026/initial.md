# Backfill: MeterRouter điều phối multi-agent theo ngân sách

Story ID: meterrouter-budget-aware-multi-agent-nov2026

Update ID: initial

Ngày nguồn: 2026-11-25

Ngày digest: 2026-12-07; UTC timestamp lượt biên tập: 2026-12-07T00:39:55Z

## Cái mới
Preprint tối ưu đồng thời topology và model assignment theo ngân sách từng query; tác giả báo chi phí thấp hơn 82% so với router MAS mạnh nhất ở mức chính xác tương đương.

## Cơ chế kỹ thuật
Router xây graph từng bước, chọn role, model, cạnh vào hoặc dừng theo ngân sách còn lại. Huấn luyện imitation từ graph thành công rồi GRPO với reward tính độ đúng, chi phí và vượt ngân sách.

## Ứng dụng
Dùng ngân sách theo request để quyết định có gọi verifier hoặc model mạnh hơn hay không; đo quality/cost theo từng workload.

## Giới hạn
Preprint, năm benchmark và pool ba tầng model; 82% là kết quả so sánh của tác giả, không bảo đảm cho production. Cần hard cap bên ngoài vì router vẫn có thể vượt ngân sách. Đây là backfill, không phải breaking news.

## Nguồn gốc
- https://arxiv.org/abs/2611.34327
