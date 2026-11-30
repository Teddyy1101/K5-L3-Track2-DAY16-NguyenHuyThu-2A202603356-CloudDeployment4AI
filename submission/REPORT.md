# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Huy Thứ · `2A202603356` |
| Cloud và cách triển khai | AWS CLI với CloudFormation, ECR và ECS Fargate |
| Tên lab và Region | `day16-2a202603356` · Seoul (`ap-northeast-2`) |
| Release, provider và model | `v1` · `openai` · `gpt-4o-mini` |
| Image digest | `sha256:a06af3db58eb4b853c2feeb60fd82aac74843d18ec2a32b119e76c8844f69dc6` |

## Deploy và kiểm chứng API

Chạy `aws/lab.sh deploy v1`. CloudFormation cập nhật stack thành công và ECS dùng image theo digest sau.

```text
Successfully created/updated stack - day16-2a202603356
Deployed v1 (sha256:a06af3db58eb4b853c2feeb60fd82aac74843d18ec2a32b119e76c8844f69dc6).
```

Lệnh `aws/lab.sh verify` gọi `/healthz`, `/version` và `/chat` trên AWS. Health trả về `ok` và chatbot trả lời câu hỏi mẫu.

```text
DAY16_SMOKE {"status":"ok","version":"v1","model":"gpt-4o-mini","provider":"openai","request_id":"3ca7219ad8814a24b7a50df34c18bfa4","reply":"Để triển khai chatbot trên cloud theo ghi chú Day 16:\n\n### Trên AWS:\n1. **Lưu trữ Hình ảnh:** Sử dụng ECR để lưu trữ hình ảnh của chatbot.\n2. **Lập lịch Dịch vụ:** ECS lập lịch cho dịch vụ chatbot.\n3. **Cung cấp Tính toán:** Fargate sẽ cung cấp tài nguyên tính toán cho dịch vụ.\n4. **Nhận Nhật ký:** CloudWatch nhận nhật ký hoạt động của chatbot.\n\n### Xử lý bí mật:\n- Cung cấp thông tin xác thực khi container khởi động và đảm bảo rằng giá trị của chúng không được lưu trong hình ảnh và nhật ký ứng dụng. \n\nNếu bạn muốn biết thêm thông tin về GCP, hãy cho tôi biết!"}
```

## Đối chiếu log

Chạy `aws/lab.sh logs` và đối chiếu trong CloudWatch log group `/ecs/day16-2a202603356`.

```text
chat_ok request_id=3ca7219ad8814a24b7a50df34c18bfa4 version=v1 latency_ms=9603 tool_calls=4
```

`request_id` và release `v1` khớp với kết quả API. Log ghi 4 tool calls và độ trễ 9603 ms.

## Danh tính, đường request và secret

- **Deploy.** IAM user `day16-2A202603356` dùng profile CLI `day16` để tạo secret, triển khai stack CloudFormation và đẩy image lên ECR.
- **Runtime.** ECS task execution role kéo image từ ECR, gửi log đến CloudWatch và đọc secret được tham chiếu trong task definition. Khi khởi động container, ECS nạp giá trị từ AWS Secrets Manager vào biến `LLM_API_KEY`.
- **Đường request.** Lệnh `verify` trên máy học viên gửi HTTP tới địa chỉ IPv4 công cộng của Fargate task ở cổng 8080. Security group giới hạn kết nối đến theo `STUDENT_CIDR`. Container xử lý `/chat`, gọi OpenAI qua HTTPS và ghi `request_id` vào CloudWatch.

## Dọn tài nguyên

**Stack và tài nguyên lab.** Chạy lệnh dọn nhánh AWS CLI từ checkout của lượt chạy.

```powershell
wsl.exe -d Ubuntu --exec env AWS_PROFILE=day16 AWS_REGION=ap-northeast-2 LAB_NAME=day16-2a202603356 bash ./aws/lab.sh destroy
```

```text
cleanup_ok lab=day16-2a202603356
```

Kiểm tra sau cleanup xác nhận ECS cluster đã dừng, ECR repo và CloudWatch log group của lượt chạy đã được xóa.

**Secret do học viên tạo.** Sau khi dọn stack, lên lịch xóa secret trong cùng tài khoản và Region.

```powershell
wsl.exe -d Ubuntu --exec aws secretsmanager delete-secret --secret-id day16/day16-2a202603356/llm-api-key/openai --profile day16 --region ap-northeast-2 --query '{Name:Name,DeletionDate:DeletionDate}' --output json --no-cli-pager
```

```json
{
  "Name": "day16/day16-2a202603356/llm-api-key/openai",
  "DeletionDate": "2026-12-30T10:44:00.758000+00:00"
}
```

Đã kiểm tra lại trong Secrets Manager và xác nhận secret đang chờ xóa.

**Access key của lab.** Đã vô hiệu hóa và xóa access key dùng cho lượt chạy. Kiểm tra sau đó xác nhận IAM user `day16-2A202603356` có 0 access key.

## Phần tự chọn hoặc lỗi còn gặp

Lần kiểm tra đầu trả HTTP 502 tại `/chat` và CloudWatch ghi `OpenAIAuthenticationError`. Sau khi cập nhật secret bằng API key hợp lệ và cho ECS khởi động task mới, `verify` trả `status: ok` như trên.
