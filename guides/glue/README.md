# AWS Glue – Data Catalog và Crawler

## 1. AWS Glue là gì?

AWS Glue là dịch vụ serverless phục vụ data integration. Trong use case S3 + Athena, phần thường dùng đầu tiên là **AWS Glue Data Catalog** và **Crawler**.

- **Data Catalog** lưu metadata như Database, Table, column name, data type và S3 location.
- **Crawler** đọc dữ liệu tại một location, suy luận schema và tạo/cập nhật Table trong Data Catalog.
- **ETL job** thực hiện transform dữ liệu; không bắt buộc phải dùng chỉ để Athena đọc CSV/Parquet đã có trên S3.

Lưu ý: Glue Catalog lưu metadata, không phải nơi lưu các file dữ liệu.

## 2. Luồng hoạt động

```text
Source file (CSV / Parquet)
        |
        v
Amazon S3
        |
        v
AWS Glue Crawler
        |
        v
Glue Data Catalog
  Database / Table / Schema
        |
        v
Amazon Athena
        |
        v
SQL query
```

## 3. Chuẩn bị S3

Ví dụ bucket và prefix:

```text
s3://<bucket-name>/
  raw/
    customer/
      CUSTOMER.csv
  curated/
    customer/
  athena-results/
```

Nên để dữ liệu của mỗi Table trong prefix riêng. Không trỏ Crawler vào một prefix chứa lẫn nhiều dataset không liên quan, vì crawler có thể tạo schema/table không như mong muốn.

Ví dụ location cho dataset:

```text
s3://<bucket-name>/raw/customer/
```

## 4. Tạo Glue Database

1. Mở **AWS Glue**.
2. Chọn **Data Catalog → Databases**.
3. Chọn **Add database**.
4. Nhập tên, ví dụ `rdm_database`.
5. Tạo Database.

Có thể kiểm tra hoặc tạo Database bằng Athena SQL:

```sql
CREATE DATABASE IF NOT EXISTS rdm_database;
```

Database trong Glue Data Catalog là namespace metadata, không phải database engine chứa dữ liệu.

## 5. IAM: phân biệt quyền của người tạo Crawler và quyền của Crawler

Đây là phần dễ gặp lỗi nhất.

Có hai principal khác nhau:

### 5.1. Người dùng tạo và quản lý Crawler

Người dùng đăng nhập qua IAM Identity Center/SSO và được gán Permission Set. Họ cần quyền thực hiện các thao tác Glue tương ứng, ví dụ tạo/xem/chạy Crawler, cùng quyền `iam:PassRole` trên đúng service role mà họ được phép chọn.

**Không nên cấp rộng `iam:CreateRole` hoặc AdministratorAccess chỉ để tạo một Crawler.**

Trong môi trường doanh nghiệp, nên nhờ AWS Administrator tạo trước service role theo chuẩn tổ chức, rồi cấp quyền `iam:PassRole` giới hạn cho Permission Set cần dùng.

### 5.2. Glue Crawler service role

Crawler assume IAM Role thông qua trust relationship. Role này cần các quyền runtime:
- Đọc và liệt kê đúng S3 bucket/prefix nguồn.
- Tạo/cập nhật metadata trong Glue Data Catalog.
- Ghi log vào CloudWatch Logs.
- Quyền KMS decrypt nếu object nguồn dùng SSE-KMS và policy yêu cầu.

Trust relationship cơ bản:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "glue.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

AWS managed policy thường dùng làm nền tảng cho Glue service role là `AWSGlueServiceRole`. Tuy nhiên, quyền đọc S3 cần được bổ sung/giới hạn theo bucket và prefix thực tế. Không mặc định cấp quyền truy cập toàn bộ bucket.

Ví dụ policy S3 minh họa cho crawler chỉ đọc prefix `raw/customer/`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListCustomerRawPrefix",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<bucket-name>",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "raw/customer",
            "raw/customer/*"
          ]
        }
      }
    },
    {
      "Sid": "ReadCustomerRawObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<bucket-name>/raw/customer/*"
    }
  ]
}
```

Đây chỉ là phần S3 access minh họa, không phải toàn bộ policy cần thiết cho Glue service role. Glue Catalog permissions và CloudWatch Logs permissions vẫn phải được cấu hình.

### 5.3. Quyền iam:PassRole

Người tạo Crawler cần được phép truyền đúng role cho Glue:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassApprovedGlueCrawlerRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::<account-id>:role/service-role/<approved-glue-role>",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "glue.amazonaws.com"
        }
      }
    }
  ]
}
```

Thay placeholder bằng ARN do AWS Administrator cung cấp. Không tự ý dùng ARN ví dụ trên môi trường thật.

## 6. Tạo Glue Crawler trên AWS Console

1. Mở **AWS Glue → Data Catalog → Crawlers**.
2. Chọn **Create crawler**.
3. Đặt tên, ví dụ `crawler_customer_raw`.
4. Chọn Data source là **S3**.
5. Nhập S3 path chính xác, ví dụ `s3://<bucket-name>/raw/customer/`.
6. Chọn IAM Role đã được AWS Administrator tạo và phê duyệt.
7. Chọn Target Database là `rdm_database`.
8. Chọn schedule phù hợp. Khi thực hành ban đầu, có thể chạy On demand.
9. Review và Create.
10. Chọn Crawler → Run.
11. Kiểm tra trạng thái crawler và Table được tạo trong Data Catalog.

Nếu Console báo:

```text
not authorized to perform: iam:CreateRole
```

thì thường wizard đang cố tạo service role mới nhưng Permission Set của người dùng không có quyền đó. Cách xử lý phù hợp là chọn existing role đã được chuẩn bị, đồng thời đảm bảo người dùng có `iam:PassRole` trên role đó. Không nên tự mở rộng quyền tạo role trên toàn account.

## 7. Kiểm tra kết quả

Sau khi crawler chạy thành công:

- Vào **Data Catalog → Databases → rdm_database → Tables**.
- Mở Table vừa tạo.
- Kiểm tra column names, data types, location và classification.
- Đối chiếu schema với file nguồn, đặc biệt delimiter, header, quote/escape, date format và các giá trị NULL.

Crawler suy luận schema; không nên mặc định kết quả suy luận luôn đúng. Với dữ liệu nghiệp vụ quan trọng, cần kiểm tra và quản lý schema có chủ đích.

## 8. CSV và Parquet

- CSV dễ export từ DB2/SQL Server và thuận tiện kiểm tra.
- Parquet là columnar format, thường phù hợp hơn cho analytics vì hỗ trợ column pruning và compression.
- Crawler chỉ catalog dữ liệu; nó không tự động chuyển CSV thành Parquet.
- Muốn chuyển đổi, sử dụng Glue ETL, Athena CTAS hoặc công cụ xử lý khác phù hợp.

## 9. Lỗi thường gặp

| Lỗi | Nguyên nhân cần kiểm tra |
|---|---|
| `iam:CreateRole` AccessDenied | Người tạo crawler không được tạo service role |
| `iam:PassRole` AccessDenied | Thiếu quyền pass đúng service role |
| Crawler không đọc được S3 | Trust/runtime policy, bucket policy, KMS hoặc prefix sai |
| Không tạo được Table | Glue Catalog permissions hoặc database không đúng |
| Schema sai | CSV delimiter/header/quote, file không đồng nhất |
| Crawler tạo nhiều Table ngoài dự kiến | S3 target path quá rộng hoặc folder chứa nhiều dataset |

## 10. Checklist vận hành

- [ ] S3 path chỉ chứa dataset dự kiến.
- [ ] Service role do quản trị viên phê duyệt.
- [ ] Trust relationship chỉ cho dịch vụ cần thiết assume role.
- [ ] S3 permissions giới hạn đúng bucket/prefix.
- [ ] KMS permissions được cấu hình nếu cần.
- [ ] Crawler target đúng Glue Database.
- [ ] Schema và row count được kiểm tra sau crawl.
- [ ] Không lưu credentials hoặc dữ liệu nhạy cảm trong repository.

## 11. Tài liệu AWS chính thức

- [AWS Glue Data Catalog](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [AWS Glue Crawlers](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html)
- [Setting up IAM permissions for AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/set-up-iam.html)
- [AWS Glue service role](https://docs.aws.amazon.com/glue/latest/dg/create-service-policy.html)
