# Microsoft cảnh báo tấn công agentic ARTEX: vá lỗi chưa đủ

- Story ID: artex-aspnet-iis-agentic-attacks-dec2026
- Update ID: initial
- Ngày nguồn: 2026-12-11
- Ngày digest: 2026-12-14
- UTC biên tập (mốc lượt chạy): 2026-12-14T00:42:06Z

## Cái mới

Microsoft báo quan sát khai thác thực tế ASP.NET và IIS, nhấn mạnh kiểm tra compromise và thay khóa bị lộ sau khi vá.

## Cơ chế kỹ thuật

Agentic offensive frameworks tự điều chỉnh hành vi theo môi trường; Microsoft ghi nhận hoạt động ARTEX trong các vụ khai thác ASP.NET. Khóa ứng dụng bị lộ có thể duy trì rủi ro sau khi vá.

## Ứng dụng

SecOps nên ưu tiên tài sản internet-facing, xác minh bản vá CVE-2026-142748 và CVE-2026-105519, bảo toàn log, điều tra compromise và thay secrets khi cần dưới quy trình ứng phó.

## Giới hạn

Quan sát từ Microsoft, không phải benchmark độc lập hay bằng chứng mọi vụ khai thác đều dùng agent.

## Nguồn gốc

- https://www.microsoft.com/en-us/security/blog/2026/12/11/beyond-patching-protecting-your-business-against-ai-enabled-attacks-like-artex/
- https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/
