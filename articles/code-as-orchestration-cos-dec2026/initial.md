# COS: điều phối multi-agent bằng script có thể sửa đổi

story_id: code-as-orchestration-cos-dec2026

update_id: initial

Ngày nguồn: 2026-12-02; ngày digest: 2026-12-06; thời điểm biên tập UTC: 2026-12-06T00:38:30Z.

## Phân tích

Thay vì graph cố định hoặc delegation khó kiểm tra, COS sinh script mô tả lời gọi agent, điều kiện và trao đổi dữ liệu. Khi bằng chứng chưa đủ, hệ thống phân tích trace và sinh lại script; kho facts giữ kết quả đã rà soát. Tác giả so sánh cùng base model trên bốn benchmark với ReAct, Frontier Agent và DeepSeek Harness. BrowseComp đạt 89,65%, FrontierScience-Research đạt 53,33%, hơn baseline mạnh nhất tương ứng 2,37 và 21,67 điểm phần trăm. Đây là kết quả tác giả, chưa tái lập độc lập; chỉ xác minh abstract, chưa kiểm tra chi phí hoặc toàn bộ cấu hình. Trong production, nên giới hạn quyền script, kiểm tra schema và lưu phiên bản orchestration trước khi chạy.

## Nguồn chính

https://arxiv.org/abs/2612.03504
