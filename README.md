# AWS Noted

Tài liệu ghi chú và hướng dẫn thực hành các dịch vụ AWS, tập trung vào các use case Data Engineering và Data Analytics trong môi trường doanh nghiệp/ngân hàng.

## Nội dung

### Storage và Data Lake
- [Amazon S3 – Tổ chức dữ liệu và thao tác cơ bản](guides/s3/README.md)

### Data Catalog và Query
- [AWS Glue – Data Catalog và Crawler](guides/glue/README.md)
- [Amazon Athena – Cấu hình và truy vấn dữ liệu trên S3](guides/athena/README.md)

## Lộ trình thực hành S3 → Glue → Athena

1. Tạo S3 bucket và prefix để lưu dữ liệu.
2. Upload file CSV vào prefix riêng, ví dụ `raw/customer/`.
3. Tạo Glue Database trong Data Catalog.
4. Tạo Glue Crawler với một IAM Role do AWS Administrator chuẩn bị.
5. Chạy Crawler để discover schema và tạo Table.
6. Cấu hình Athena Workgroup và query result location.
7. Chạy SQL trên Athena, kiểm tra số dòng và đối soát dữ liệu.
8. Tối ưu dữ liệu sang Parquet và partition khi phù hợp.

## Nguyên tắc

- Hướng dẫn viết bằng tiếng Việt; giữ nguyên tên dịch vụ, AWS API, IAM action, SQL và code bằng tiếng Anh.
- Ưu tiên Least Privilege, encryption, audit và tách biệt môi trường.
- Không đưa credentials, Access Key, Secret Key, dữ liệu khách hàng hoặc thông tin nhạy cảm vào repository.
- Các ARN, account ID, bucket name trong ví dụ chỉ là placeholder; thay bằng giá trị đã được phê duyệt trong môi trường thực tế.
- AWS Console có thể thay đổi giao diện; đối chiếu với tài liệu AWS chính thức khi thao tác.
