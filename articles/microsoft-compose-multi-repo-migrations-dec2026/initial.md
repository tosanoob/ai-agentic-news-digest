# Compose: điều phối coding agents để migrate hàng trăm repository

Story ID: microsoft-compose-multi-repo-migrations-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-03 · Digest: 2026-12-05 · UTC: 2026-12-05T00:12:19Z

## Tổng quan
Preprint Microsoft mô tả migration contract, gom nhóm thay đổi để review; 285/350 repo vượt kiểm tra ở vòng đầu.

## Cái mới và cơ chế kỹ thuật
Compose chuyển yêu cầu thành hợp đồng migration, giao agent sửa theo ngữ cảnh từng repo, thu thập bằng chứng validation và gom các edit tương tự để review. Phản hồi được đưa vào vòng tiếp theo khi người dùng cho phép. Trong 10 migration mã nguồn mở, 6 đạt yêu cầu ngay vòng đầu; 4 còn lại hoàn tất sau feedback. Với migration SDK nội bộ Microsoft, 285/350 repo vượt build và corpus regression ở vòng đầu, hai vòng nữa hoàn tất; 4.036 edit occurrences được gom thành 11 nhóm.

## Ứng dụng và giới hạn
Mô hình review theo nhóm có thể giảm công việc lặp lại, nhưng cần kiểm soát quyền ghi, CI và rollback riêng từng repo. Đây là preprint, số liệu do tác giả báo cáo; chỉ xác minh abstract, chưa có tái lập độc lập hoặc xác nhận khả dụng công khai.

## Nguồn chính
[Thông tin gốc](https://arxiv.org/abs/2612.06202)
