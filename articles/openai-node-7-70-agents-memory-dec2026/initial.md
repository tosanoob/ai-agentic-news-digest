# OpenAI Node 7.70.0: memory, history và usage cho beta agents

Story ID: openai-node-7-70-agents-memory-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-05 · Digest: 2026-12-08 · UTC: 2026-12-08T00:24:11Z (mốc bắt đầu biên tập)

## Cái mới
SDK bổ sung memory/history cho beta agents, chờ usage đến muộn theo yêu cầu và phân loại chi phí theo model/token.

## Cơ chế kỹ thuật
SDK hỗ trợ các trường API mới và tối ưu bỏ truy vấn idle khi session đã biết là idle. External storage có thêm custom HTTPS provider; TypeScript phải narrow provider type trước khi đọc region.

## Ứng dụng
Tách usage chưa hoàn tất khỏi usage bằng 0; theo dõi chi phí theo model và loại token, kiểm thử migration external storage.

## Giới hạn
Release notes không mô tả đầy đủ semantics lưu giữ memory hoặc bảo đảm độ trễ; beta agents không đồng nghĩa GA.

## Nguồn chính thức
https://github.com/openai/openai-node/releases/tag/v7.70.0
