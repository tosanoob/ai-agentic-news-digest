# LangGraph CLI 0.5.0: bỏ hỗ trợ Python 3.10

Story ID: langgraph-cli-0-5-python-support-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-07 · Digest: 2026-12-08 · UTC: 2026-12-08T00:24:11Z (mốc bắt đầu biên tập)

## Cái mới
CLI bỏ hỗ trợ Python 3.10, dọn compatibility paths và cập nhật dependencies.

## Cơ chế kỹ thuật
Thay đổi nằm ở CLI, không suy rộng sang toàn bộ LangGraph runtime. Release cũng sửa cảnh báo Hadolint cho package Python local.

## Ứng dụng
Kiểm tra interpreter của CI, image build và môi trường phát triển trước khi nâng CLI; pin phiên bản nếu còn Python 3.10.

## Giới hạn
Không có benchmark hiệu năng hoặc bằng chứng thay đổi runtime graph; chỉ xác minh release notes.

## Nguồn chính thức
https://github.com/langchain-ai/langgraph/releases/tag/langgraph-cli%3D%3D0.5.0
