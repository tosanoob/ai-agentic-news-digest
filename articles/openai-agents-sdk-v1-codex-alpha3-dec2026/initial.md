# OpenAI Agents SDK 1.0 alpha.3 đưa Codex harness vào Python

- story_id: openai-agents-sdk-v1-codex-alpha3-dec2026
- update_id: initial
- Ngày nguồn: 2026-12-02
- Ngày digest: 2026-12-04
- Biên tập UTC: 2026-12-04T00:07:47.999Z

## Tổng quan và điểm mới
Codex trở thành loop mặc định trong namespace openai_agents; Classic vẫn tồn tại, checkpoint có thể tiếp tục trên worker khác. Bản alpha chỉ phát hành qua GitHub.

## Cơ chế kỹ thuật
Bản alpha.3 thay đổi API gốc so với alpha.2: không còn alias agents hay công tắc provider ở root. Engine biên dịch được đóng gói trong wheel; ứng dụng vẫn chịu trách nhiệm tools, kiểm tra quyền, approval và storage. Loop hỗ trợ phản ứng với kết quả tool, nén hội thoại dài và tiếp tục checkpoint trên worker khác.

## Ứng dụng kỹ thuật (phân tích biên tập)
Tách orchestration khỏi business tools có thể giúp xây dựng dịch vụ agent Python với runtime tương tự Codex CLI. Nên kiểm thử migration riêng, giữ phiên cũ trên loop cũ; Classic dùng openai_agents.classic, Realtime có namespace riêng. Codex trả output_text thay vì final_output của Classic.

## Giới hạn và khả dụng
Pre-release, chưa có PyPI; bốn wheel cho Linux x64/ARM64, macOS Apple Silicon và Windows x64, CPython 3.10–3.14. Không có benchmark độc lập hoặc cam kết tương thích checkpoint giữa hai loop.

## Nguồn chính
https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3
