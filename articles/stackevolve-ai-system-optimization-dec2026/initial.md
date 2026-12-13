# StackEvolve: coding agents tối ưu toàn bộ AI stack với kiểm chứng độc lập

Story ID: stackevolve-ai-system-optimization-dec2026 · Update ID: initial

Ngày nguồn: 2026-12-10 · Digest: 2026-12-13 · Mốc biên tập UTC: 2026-12-13T00:22:44Z

## Cái mới
Coding agents phối hợp qua worktree riêng, kiểm chứng benchmark ghép cặp và rollback; tác giả báo tăng tốc 2,32 lần whole-step trên verl.

## Cơ chế, ứng dụng và giới hạn
Các agent làm việc bất đồng bộ trên worktree riêng, giữ quyền sửa theo phạm vi file và dùng profiling để chọn thử nghiệm. Bộ nghiệm thu cố định gồm kiểm tra tĩnh, đo AB/BA xen kẽ trên cùng node, review dựa trên bằng chứng và rollback toàn bước. Tác giả thử trên ba stack 8 GPU: verl, Slime và vLLM; báo cáo verl tăng tốc whole-step 2,32 lần, chuẩn hóa token 2,18 lần. Ứng dụng: tối ưu serving hoặc training bằng agent nhưng giữ evaluator ngoài quyền sửa của agent. Đây là preprint, chưa tái lập độc lập; không suy rộng tốc độ sang GPU hoặc workload khác.

Nguồn chính: https://arxiv.org/abs/2612.16914
