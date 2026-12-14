# LangBot 4.12.2: tiến độ tool calls và trao đổi file với coding agents

- Story ID: langbot-v4-12-2-dec2026
- Update ID: initial
- Ngày nguồn: 2026-12-12
- Ngày digest: 2026-12-14
- UTC biên tập (mốc lượt chạy): 2026-12-14T00:42:06Z

## Cái mới

Release bổ sung hiển thị tiến độ tool/retrieval, trao đổi file giữa Runners và coding agents, webhook tương thích Feishu.

## Cơ chế kỹ thuật

Runner kết nối Codex, Claude Code, ACP và remote services để trao đổi file; giao diện chat hiển thị tiến độ truy xuất và gọi công cụ.

## Ứng dụng

Có thể dùng làm lớp tích hợp messaging cho agent nội bộ; cần phân quyền file, kiểm soát webhook và tách session.

## Giới hạn

Release notes không chứng minh tương thích mọi client, hiệu năng hoặc mức bảo mật production.

## Nguồn gốc

- https://github.com/langbot-app/LangBot/releases
