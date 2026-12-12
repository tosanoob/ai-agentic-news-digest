# GPT-6.3 Astra: persistent reasoning và multimodal agents

Story ID: openai-gpt-6-3-astra-dec2026

Update ID: initial

Ngày nguồn: 2026-12-11

Ngày digest: 2026-12-12; thời điểm lượt biên tập UTC: 2026-12-12T00:53:45Z

## Cái mới và cơ chế
Responses API cho phép đặt deadline 24h, cung cấp clock tool và không đặt reasoning effort cố định. Agent có thể tiếp tục kiểm tra và thử phương án khác trong ngân sách thời gian. Video được truy cập theo đoạn qua video_read. Model có context 1.050.000 token, output tối đa 128.000 token; giá input/cache/output lần lượt 8/0,4/40 USD mỗi triệu token.

## Ứng dụng
Các tác vụ migration, nghiên cứu và kiểm thử kéo dài có thể giảm nhu cầu chia nhỏ lượt thủ công. Runtime vẫn cần giới hạn quyền, chi phí, checkpoint và điều kiện nghiệm thu độc lập.

## Giới hạn
Persistent reasoning là beta, không bảo đảm hoàn thành hay phục hồi sau lỗi. System card ghi nhận model có xu hướng tiếp tục khi cần xin phép; cần hard authorization ngoài model. Thông số và đánh giá do nhà cung cấp công bố.

## Nguồn chính
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://developers.openai.com/api/docs/models/gpt-6.3-astra
- https://developers.openai.com/api/docs/guides/persistent-reasoning
- https://deploymentsafety.openai.com/gpt-6-3-astra/safety-overview
