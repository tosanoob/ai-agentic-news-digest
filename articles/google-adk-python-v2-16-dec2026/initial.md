# Google ADK 2.16: grounding, tối ưu agent và A2A task isolation

Story ID: google-adk-python-v2-16-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-03 · Digest: 2026-12-05 · UTC: 2026-12-05T00:12:19Z

## Tổng quan
Thêm GroundingPlugin thử nghiệm, grid search đa mục tiêu, Markdown skills; thay đổi retry workflow và giới hạn A2A task store.

## Cái mới và cơ chế kỹ thuật
GroundingPlugin đối chiếu phản hồi với facts theo session hoặc turn. GridSearchAgentOptimizer thử các cấu hình trên cây agent theo nhiều mục tiêu. Workflow retry có thể chạy lại child lỗi mà không hủy sibling đang chạy; retry_config không còn sửa được sau khởi tạo. A2A store mặc định giới hạn 10.000 task, xóa task hoàn tất sau một giờ và phân phạm vi task xác thực theo người tạo. Remote sandbox kiểm tra đường dẫn thoát workspace.

## Ứng dụng và giới hạn
Có thể dùng optimizer để đo trade-off chi phí và chất lượng; grounding không phải bảo đảm tuyệt đối về tính đúng. Cần cấu hình store riêng nếu cần retention dài. Chỉ xác minh release notes, chưa chạy thử.

## Nguồn chính
[Thông tin gốc](https://github.com/google/adk-python/releases/tag/v2.16.0)
