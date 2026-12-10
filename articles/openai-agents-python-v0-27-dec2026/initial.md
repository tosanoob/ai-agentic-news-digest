# OpenAI Agents SDK 0.27.0: correlation ID và MCP lifecycle

Story ID: openai-agents-python-v0-27-dec2026
Update ID: initial
Ngày nguồn: 2026-12-09
Ngày digest: 2026-12-10
UTC: 2026-12-10T00:56:36Z

Call ID cho phép ghép sự kiện bắt đầu/kết thúc tool; tracing processors có thể opt in. Bản phát hành sửa thứ tự đóng MCP connections sau retry, xử lý redirect cùng origin và tránh đưa request data vào lỗi transport. Giữ approval riêng cho child call sau partial rejection. Ứng dụng: correlation tracing, kiểm thử cleanup và approval nhiều tool. Không chứng minh exactly-once hay bảo mật tuyệt đối; cần regression test.

Nguồn chính: https://github.com/openai/openai-agents-python/releases/tag/v0.27.0
