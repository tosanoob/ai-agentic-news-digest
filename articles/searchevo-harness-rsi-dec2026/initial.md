# SearchEvo: tự cải tiến search harness mà không đổi trọng số

- Story ID: searchevo-harness-rsi-dec2026
- Update ID: initial
- Ngày nguồn: 2026-12-09
- Ngày digest: 2026-12-14
- UTC biên tập (mốc lượt chạy): 2026-12-14T00:42:06Z

## Cái mới

Preprint phân tách lớp đánh giá bất biến và lớp thực thi có thể tiến hóa; tác giả báo tăng tối đa 10,1 điểm DRACO và giảm chi phí tối đa 57%.

## Cơ chế kỹ thuật

SearchEvo khóa sandbox, gateway không cache và judge; cho phép sửa retrieval, evidence memory, loop control và planning. Vòng lặp thử nghiệm trên practice tasks, chẩn đoán từ tín hiệu thực thi và sửa từng lớp trước khi nghiệm thu.

## Ứng dụng

Có thể áp dụng cho research digest bằng cách tối ưu retrieval và dedup trên tập thử riêng, giữ evaluator và nguồn kiểm chứng độc lập.

## Giới hạn

Kết quả do tác giả báo cáo trên các backbone cố định; mức cải thiện tối đa không phải mức trung bình. Chưa tái lập độc lập; lượt này xác minh abstract, chưa kiểm toàn bộ ablation.

## Nguồn gốc

- https://arxiv.org/abs/2612.15230
