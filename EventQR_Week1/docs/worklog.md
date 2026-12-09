# Nhật ký công việc EventQR - Week 1

> Nhật ký chỉ ghi ngày và thành viên khi có thông tin xác nhận trong notes/evidence. Thời lượng không có dữ liệu được ghi là `Chưa ghi nhận`; không ước lượng số giờ.

## Nhật ký

| STT | Ngày thực hiện | Thành viên | Công việc | Kết quả | Thời gian | Trạng thái |
|---:|---|---|---|---|---|---|
| 1 | 2026-12-08 | Vạn Thành Phát | Tài khoản và môi trường AWS: khởi tạo AWS Academy VocLabs, xác nhận truy cập AWS CLI/CloudShell và Region. | Ghi chú và ảnh xác nhận môi trường cùng Region `us-east-1`. Không đưa định danh tài khoản vào nhật ký. | Chưa ghi nhận | Hoàn thành |
| 2 | Chưa có thông tin xác nhận | Chưa xác định | Amazon S3: tạo bucket, cấu hình quyền truy cập/mã hóa; kiểm tra upload/download và Presigned URL. | Bucket, Block all public access, SSE-S3 và kiểm thử tệp mẫu có ảnh. Tags đã được bổ sung theo evidence/ghi nhận cập nhật; không đồng nghĩa đã tích hợp lưu QR. | Chưa ghi nhận | Hoàn thành |
| 3 | Chưa có thông tin xác nhận | Chưa xác định | Amazon DynamoDB: tạo ba bảng; cấu hình GSI, TTL, PITR; truy vấn dữ liệu kiểm thử. | Bảng, khóa, GSI, TTL, PITR bảng Tickets (35 ngày), các truy vấn cơ bản và Tags cho cả ba bảng được ghi nhận. | Chưa ghi nhận | Hoàn thành |
| 4 | Chưa có thông tin xác nhận | Chưa xác định | Amazon SNS: tạo Topic, Email Subscription và gửi thử thông báo. | Subscription hiện `Confirmed`; publish thủ công và email thử nhận được có bằng chứng. Tags được ghi nhận; chưa xác nhận Lambda tự gửi. | Chưa ghi nhận | Hoàn thành |
| 5 | Chưa có thông tin xác nhận | Chưa xác định | AWS Secrets Manager: tạo Secret, thử truy xuất bằng Console, kiểm tra trạng thái Rotation. | Truy xuất bằng Console thành công; Automatic Rotation `Disabled`. Tên field trong notes và ảnh chưa thống nhất; ảnh truy xuất lộ giá trị nên không được liên kết. | Chưa ghi nhận | Hoàn thành |
| 6 | Chưa có thông tin xác nhận | Chưa xác định | AWS Lambda: tạo và kiểm thử `eventqr-hello-fn`. | Lambda test thành công với phản hồi mẫu; chưa có nghiệp vụ EventQR. | Chưa ghi nhận | Hoàn thành |
| 7 | Chưa có thông tin xác nhận | Chưa xác định | Amazon API Gateway: tạo `eventqr-http-api`, cấu hình và kiểm tra `GET /hello`. | Endpoint trả HTTP 200 với JSON mẫu; đây là route kiểm thử Lambda, không phải API nghiệp vụ. | Chưa ghi nhận | Hoàn thành |
| 8 | Chưa có thông tin xác nhận | Chưa xác định | Kiểm thử dịch vụ: DynamoDB, S3, SNS, Secrets Manager, Lambda/API và Presigned URL. | Các kiểm thử cơ bản có ảnh; Secrets Manager chỉ kiểm tra truy xuất Console; Rotation chỉ xác nhận `Disabled`. | Chưa ghi nhận | Hoàn thành |
| 9 | Chưa có thông tin xác nhận | Chưa xác định | Nghiệp vụ EventQR: quản lý sự kiện, phát hành vé, QR/HMAC và check-in. | Ghi chú kiểm thử cho biết các chức năng nghiệp vụ này chưa được triển khai. | Chưa ghi nhận | Chưa thực hiện |

## Tổng kết

| Thành viên | Tổng thời gian |
|---|---|
| Vạn Thành Phát | Chưa ghi nhận |
| Ân | Chưa ghi nhận |

- Chỉ công việc xác nhận được từ ghi chú hoặc ảnh mới được đưa vào nhật ký.
- Thành viên và ngày của các mục ngoài kiểm tra AWS Account/Environment chưa có thông tin xác nhận; không tự phân công cho Ân hoặc thành viên khác.
- Công việc chuẩn hóa tài liệu trong phiên hỗ trợ này không được tính là giờ làm việc của nhóm.
- Các trạng thái `Hoàn thành` chỉ áp dụng cho phạm vi công việc nêu ở cột Công việc/Kết quả; không có nghĩa nghiệp vụ EventQR đã hoàn tất.
