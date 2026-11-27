# Amazon S3 – Tổ chức dữ liệu và thao tác cơ bản

## 1. S3 là gì?

Amazon Simple Storage Service (S3) là object storage. Dữ liệu được lưu dưới dạng objects trong buckets.

- **Bucket**: container cấp cao nhất.
- **Object**: file và metadata.
- **Key**: định danh object, thường nhìn giống đường dẫn.
- **Prefix**: phần đầu của key dùng để nhóm object; không phải filesystem folder thực sự.

## 2. Ví dụ tổ chức dữ liệu

```text
s3://<bucket-name>/
  raw/
    source_system/
      table_name/
  curated/
    domain/
      table_name/
  athena-results/
    <workgroup>/
```

Ví dụ:
- `raw/db2/customer/`
- `raw/sqlserver/loan/`
- `curated/risk/pd/`

Tổ chức theo Data Domain, security boundary, lifecycle và access pattern. Không nhất thiết tạo một bucket cho từng bảng hoặc từng người dùng.

## 3. Upload file qua AWS Console

1. Mở Amazon S3.
2. Chọn bucket.
3. Mở hoặc tạo prefix mục tiêu.
4. Chọn Upload, thêm file và bắt đầu upload.
5. Chờ trạng thái hoàn tất; kiểm tra object size và timestamp.

Với file lớn hoặc upload thường xuyên, có thể benchmark AWS CLI `aws s3 cp` hoặc SDK multipart upload. Tốc độ thực tế phụ thuộc network, endpoint, concurrency, client và cấu hình môi trường.

## 4. Bảo mật cơ bản

- Bật S3 Block Public Access.
- Bật encryption theo chuẩn tổ chức.
- IAM permissions giới hạn bucket/prefix.
- Bucket policy kiểm soát truy cập ở resource level.
- Dùng versioning khi phù hợp với yêu cầu recovery.
- Cấu hình lifecycle cho dữ liệu theo retention policy.
- Dùng CloudTrail data events khi cần audit object-level access và đã đánh giá chi phí.
- Không lưu Access Key/Secret Key hoặc dữ liệu khách hàng trong Git.

## 5. Dùng S3 với Glue và Athena

- S3 lưu file vật lý.
- Glue Data Catalog lưu metadata của Table.
- Athena query dữ liệu trên S3 bằng SQL.
- Athena query results cũng được ghi lên S3, nên cần prefix riêng.

Xem thêm:
- [AWS Glue – Data Catalog và Crawler](../glue/README.md)
- [Amazon Athena – Cấu hình và truy vấn](../athena/README.md)

## 6. Tài liệu AWS chính thức

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
