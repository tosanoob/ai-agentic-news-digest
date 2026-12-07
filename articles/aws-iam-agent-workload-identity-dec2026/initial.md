# AWS IAM: định danh agent bằng SPIFFE và attestation

Story ID: aws-iam-agent-workload-identity-dec2026

Update ID: initial

Ngày nguồn: 2026-12-01

Ngày digest: 2026-12-07; UTC timestamp lượt biên tập: 2026-12-07T00:39:55Z

## Cái mới
Preview ngày 01/12, blog kỹ thuật 04/12: STS xác minh workload trước khi cấp identity và credentials ngắn hạn.

## Cơ chế kỹ thuật
AWS tách danh tính workload khỏi quyền IAM role. STS đối chiếu thuộc tính do nền tảng cung cấp với template; danh tính xuất hiện trong session và CloudTrail. JWT hoặc chứng chỉ X.509 theo SPIFFE hỗ trợ xác thực dịch vụ ngoài AWS.

## Ứng dụng
Với agent SecOps, có thể phân biệt worker điều tra và worker thực thi dù dùng chung role. Áp dụng least privilege và kiểm tra quyền từng tool call.

## Giới hạn
Preview trên EKS, AgentCore Runtime và Gateway; danh tính không tự chứng minh hành động đúng ý người dùng. Chưa kiểm thử độc lập.

## Nguồn gốc
- https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/
- https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/
