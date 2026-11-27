# Amazon Athena – Cấu hình và truy vấn dữ liệu trên S3

## 1. Amazon Athena là gì?

Amazon Athena là dịch vụ interactive query serverless cho phép truy vấn dữ liệu được lưu trên Amazon S3 bằng SQL.

Athena không phải database server truyền thống:
- Data files vẫn nằm trên S3.
- Schema và table metadata thường được quản lý bởi AWS Glue Data Catalog.
- Athena thực thi query trên dữ liệu tại S3.
- Query results được ghi ra một S3 location do người dùng cấu hình.

## 2. Kiến trúc S3 → Glue → Athena

```text
DB2 / SQL Server
      |
      | Export CSV / Parquet
      v
Amazon S3 (data files)
      |
      v
AWS Glue Data Catalog
  Database / Table / Schema
      |
      v
Amazon Athena
  SQL query
      |
      v
S3 (query results)
```

Phân biệt:
- **S3**: lưu file dữ liệu.
- **Glue Data Catalog**: lưu metadata.
- **Athena**: query dữ liệu bằng SQL.
- **S3 query result location**: lưu output của query, khác với source data location.

## 3. Chuẩn bị S3 prefix

Ví dụ:

```text
s3://<bucket-name>/
  raw/
    customer/
      CUSTOMER.csv
  curated/
    customer/
  athena-results/
    risk-team/
```

Nên tách source data và query results. Không đặt query results bên trong prefix mà Table nguồn đang scan.

## 4. Cấu hình Athena lần đầu

1. Mở **Amazon Athena → Query Editor**.
2. Chọn Workgroup phù hợp (ví dụ `primary` trong sandbox; môi trường dùng chung nên có Workgroup riêng).
3. Mở **Settings → Manage** hoặc phần Query result configuration theo giao diện hiện tại.
4. Đặt Query result location, ví dụ:

```text
s3://<bucket-name>/athena-results/risk-team/
```

5. Chọn encryption phù hợp với yêu cầu tổ chức (SSE-S3 hoặc SSE-KMS theo chuẩn đã phê duyệt).
6. Lưu cấu hình.

Athena cần quyền ghi kết quả vào prefix output. Nếu dùng SSE-KMS, principal thực thi còn cần quyền KMS phù hợp.

## 5. Tạo Glue Database

Có thể tạo database qua Athena:

```sql
CREATE DATABASE IF NOT EXISTS rdm_database;
```

Database này được lưu trong Glue Data Catalog.

## 6. Đưa CSV vào Data Catalog

Có hai cách phổ biến:

### Cách A – Glue Crawler

1. Tạo Glue Database.
2. Tạo Crawler trỏ đúng S3 prefix của dataset.
3. Chọn service role đã được phê duyệt.
4. Chạy Crawler.
5. Kiểm tra Table/schema trong Data Catalog.

Cách này thuận tiện khi mới bắt đầu, nhưng cần validate schema crawler suy luận.

### Cách B – Tạo External Table bằng Athena DDL

Ví dụ minh họa cho CSV có header, delimiter dấu phẩy và ba cột:

```sql
CREATE EXTERNAL TABLE rdm_database.customer_odr_lra_irb (
    customer_id STRING,
    process_date DATE,
    odr DOUBLE
)
ROW FORMAT SERDE
'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
    'separatorChar' = ',',
    'quoteChar' = '"',
    'escapeChar' = '\\'
)
STORED AS TEXTFILE
LOCATION 's3://<bucket-name>/raw/customer/'
TBLPROPERTIES (
    'skip.header.line.count' = '1'
);
```

Thay column names, data types, S3 path và CSV properties theo file thực tế. Ví dụ trên không phải schema đã xác nhận của dataset nào.

**Quan trọng:** LOCATION nên trỏ vào prefix chỉ chứa file của đúng Table. Nếu prefix có nhiều file khác schema, Athena có thể đọc nhầm hoặc báo lỗi.

## 7. Truy vấn dữ liệu

```sql
-- Lấy một số dòng kiểm tra
SELECT *
FROM rdm_database.customer_odr_lra_irb
LIMIT 10;
```

```sql
-- Đếm số bản ghi
SELECT COUNT(*)
FROM rdm_database.customer_odr_lra_irb;
```

```sql
-- Thống kê theo ngày
SELECT
    process_date,
    COUNT(*) AS record_count,
    AVG(odr) AS avg_odr
FROM rdm_database.customer_odr_lra_irb
GROUP BY process_date
ORDER BY process_date;
```

Cần kiểm tra kiểu dữ liệu thực tế, đặc biệt date, decimal, NULL và cách parse CSV.

## 8. JOIN Table nằm ở nhiều S3 Bucket

Một Table trong Glue Data Catalog có thể trỏ đến một S3 location. Các Table trong cùng Catalog có thể trỏ đến các bucket/prefix khác nhau.

Ví dụ:
- `rdm_database.customer` → `s3://<customer-bucket>/retail/`
- `rdm_database.loan` → `s3://<loan-bucket>/mortgage/`
- `rdm_database.pd` → `s3://<risk-bucket>/pd/`

Có thể JOIN:

```sql
SELECT
    c.customer_id,
    l.account_number,
    l.ead,
    p.pd
FROM rdm_database.customer c
LEFT JOIN rdm_database.loan l
    ON c.customer_id = l.customer_id
LEFT JOIN rdm_database.pd p
    ON c.customer_id = p.customer_id;
```

Athena dùng metadata để xác định location của từng Table rồi đọc dữ liệu tương ứng. Không cần copy các file về một bucket chỉ để JOIN.

Điều kiện:
- Principal chạy query có quyền đọc tất cả source locations.
- Bucket policy/resource policy cho phép truy cập nếu cần.
- Có KMS decrypt permission nếu object được mã hóa bằng customer-managed KMS key.
- Nếu dùng Lake Formation, cần được cấp quyền data access phù hợp trên các Table.
- Cross-account access cần cấu hình resource sharing và quyền tương ứng.

## 9. IAM permissions cần hiểu

Một Athena query thường cần các nhóm quyền:
- Athena: start/get query execution và lấy query results.
- Glue Data Catalog: đọc database/table metadata; quyền ghi metadata nếu tạo/sửa Table.
- S3 source: list bucket và get object trong đúng locations.
- S3 query output: ghi object và các quyền cần thiết để quản lý output.
- KMS: encrypt/decrypt/data key permissions tùy key policy và cách mã hóa.

Không nên chỉ cấp `athena:*` rồi cho rằng đã đủ quyền đọc dữ liệu. Cần kiểm soát từng resource và data location.

Nếu dùng Lake Formation để quản trị quyền dữ liệu, phải phối hợp IAM permissions với Lake Formation grants; IAM Allow không tự động thay thế Lake Formation permissions.

## 10. Workgroup – quản lý workload và chi phí

Nên dùng Workgroup riêng theo team hoặc workload, ví dụ:
- `risk-modelling`
- `data-engineering`
- `sandbox-learning`

Cấu hình nên xem xét:
- Enforce workgroup configuration.
- Query result location và encryption.
- Bytes scanned per query limit hoặc workgroup data usage controls phù hợp.
- Quyền tham gia Workgroup.
- CloudWatch metrics và audit.

Workgroup giúp quản lý cấu hình và workload, nhưng không tự thay thế S3/IAM/Lake Formation data permissions.

## 11. CSV hay Parquet?

| Tiêu chí | CSV | Parquet |
|---|---|---|
| Dạng lưu trữ | Row/text | Columnar |
| Human-readable | Dễ | Không thuận tiện |
| Compression | Có thể, nhưng không tối ưu cho analytics | Hiệu quả cho analytics |
| Column pruning | Hạn chế | Hỗ trợ |
| Phù hợp | Landing/raw, trao đổi dữ liệu | Curated/analytics |

Với file CSV lớn, có thể giữ bản raw để traceability rồi chuyển sang Parquet ở curated layer. Athena không tự chuyển đổi định dạng chỉ bằng việc tạo Crawler.

Các cách chuyển đổi phổ biến:
- AWS Glue ETL.
- Athena CTAS (`CREATE TABLE AS SELECT`).
- Spark/Python job phù hợp.

Ví dụ CTAS minh họa (cần điều chỉnh schema và format theo bảng thực tế):

```sql
CREATE TABLE rdm_database.customer_parquet
WITH (
    format = 'PARQUET',
    external_location = 's3://<bucket-name>/curated/customer/',
    write_compression = 'SNAPPY'
) AS
SELECT
    customer_id,
    process_date,
    odr
FROM rdm_database.customer_odr_lra_irb;
```

Đảm bảo target location chưa chứa dữ liệu không liên quan và phù hợp quy tắc quản trị dữ liệu.

## 12. Tính chi phí và hiệu năng

Athena thường tính phí theo lượng dữ liệu scan (tùy engine/region/pricing model). Để giảm scan:
- Chỉ SELECT cột cần thiết, tránh `SELECT *`.
- Chuyển dữ liệu analytics sang Parquet/ORC và compression.
- Partition theo cột lọc thường xuyên (ví dụ process date) khi phù hợp.
- Dùng predicate filter để giảm dữ liệu đọc.
- Tránh tạo quá nhiều file nhỏ.
- Dùng Workgroup controls để hạn chế query scan ngoài dự kiến.

Partition phải được thiết kế dựa trên query pattern và data volume; không partition tùy tiện theo cardinality rất cao.

## 13. Lỗi thường gặp

| Lỗi | Nội dung cần kiểm tra |
|---|---|
| Query result location not configured | Workgroup/user chưa cấu hình output S3 |
| AccessDenied khi đọc source | S3 IAM/bucket policy/Lake Formation/KMS |
| AccessDenied khi ghi output | S3 output prefix và KMS permissions |
| Table not found | Glue Database/Table/region/catalog |
| HIVE_BAD_DATA hoặc parse error | CSV format, delimiter, quote, schema, malformed rows |
| Query chạy chậm/scan lớn | CSV, thiếu filter, thiếu partition, file layout |
| Cross-account access lỗi | IAM role, bucket policy, Glue sharing/Lake Formation, KMS |

## 14. Checklist thực hành với file CSV

- [ ] Upload file vào prefix riêng, ví dụ `raw/customer/`.
- [ ] Xác nhận upload hoàn tất và dung lượng object.
- [ ] Tạo Glue Database.
- [ ] Chuẩn bị Glue service role và quyền `iam:PassRole` qua AWS Administrator.
- [ ] Tạo và chạy Crawler.
- [ ] Kiểm tra Table schema và S3 location.
- [ ] Cấu hình Athena Workgroup và query result location.
- [ ] Chạy `SELECT ... LIMIT 10`.
- [ ] Đối chiếu `COUNT(*)` với source system.
- [ ] Kiểm tra bytes scanned và query execution details.
- [ ] Thử chuyển sang Parquet ở curated prefix.

## 15. Tài liệu AWS chính thức

- [Amazon Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [Configure query results](https://docs.aws.amazon.com/athena/latest/ug/query-results-specify-location.html)
- [Athena Workgroups](https://docs.aws.amazon.com/athena/latest/ug/workgroups.html)
- [Use Athena with Glue Data Catalog](https://docs.aws.amazon.com/athena/latest/ug/data-sources-glue.html)
- [Athena pricing](https://aws.amazon.com/athena/pricing/)
