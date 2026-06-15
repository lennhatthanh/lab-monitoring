# EVIDENCE - CẢNH BÁO KHI AWS ROOT ACCOUNT ĐƯỢC SỬ DỤNG

## 1. Mục tiêu

Thiết lập cơ chế giám sát và gửi email cảnh báo khi tài khoản AWS Root được sử dụng.

Hệ thống sử dụng CloudTrail để ghi nhận hoạt động của Root Account, CloudWatch Logs để lọc sự kiện, CloudWatch Alarm để phát hiện vượt ngưỡng và SNS để gửi email cảnh báo.

---

## 2. Thông tin môi trường

* AWS Region: Asia Pacific (Singapore) - `ap-southeast-1`
* AWS Service: AWS CloudTrail
* AWS Service: Amazon CloudWatch
* AWS Service: Amazon SNS
* CloudTrail Trail: `root-login-monitoring-trail`
* CloudWatch Log Group: `aws-cloudtrail-logs-root-login`
* SNS Topic: `thanh-cloudwatch-alarm-test`

---

## 3. Các bước thực hiện

### Bước 1: Cấu hình AWS CloudTrail

Đã tạo CloudTrail Trail với cấu hình:

| Thuộc tính | Giá trị |
| --- | --- |
| Trail name | `root-login-monitoring-trail` |
| Trail logging | Enabled |
| Multi-region trail | Yes |
| Management events | All |
| CloudWatch Log Group | `aws-cloudtrail-logs-root-login` |

CloudTrail được cấu hình gửi các Management Events đến CloudWatch Logs. IAM Role cho CloudTrail được AWS tạo và gắn với Trail.

### Minh chứng

![CloudTrail Logging](images/cloudtrail-logging.png)

---

### Bước 2: Tạo CloudWatch Metric Filter

Đã tạo Metric Filter trên Log Group:

```text
aws-cloudtrail-logs-root-login
```

Filter pattern:

```text
{ $.userIdentity.type = "Root" && $.eventType != "AwsServiceEvent" }
```

Cấu hình Metric Filter:

| Thuộc tính | Giá trị |
| --- | --- |
| Filter name | `RootAccountLoginFilter` |
| Metric namespace | `Security` |
| Metric name | `RootAccountLoginCount` |
| Metric value | `1` |
| Default value | `0` |

Metric Filter phát hiện các sự kiện được thực hiện bởi Root Account và loại trừ sự kiện tự động từ dịch vụ AWS.

### Minh chứng

![Root Account Metric Filter](images/root-account-metric-filter.png)

---

### Bước 3: Tạo CloudWatch Alarm

Đã tạo CloudWatch Alarm với cấu hình:

| Thuộc tính | Giá trị |
| --- | --- |
| Alarm name | `AWS-Root-Account-Login` |
| Namespace | `Security` |
| Metric | `RootAccountLoginCount` |
| Statistic | `Sum` |
| Period | `5 minutes` |
| Threshold | `Greater than or equal to 1` |
| Datapoints to alarm | `1 out of 1` |
| Missing data | `Treat missing data as good` |

Alarm được cấu hình gửi thông báo đến SNS Topic:

```text
thanh-cloudwatch-alarm-test
```

### Minh chứng

![Root Login Alarm Conditions](images/root-login-alarm-conditions.png)

![Root Login Alarm Details](images/root-login-alarm-details.png)

---

### Bước 4: Kiểm thử cảnh báo

Đã đăng nhập AWS Management Console bằng Root Account để tạo sự kiện kiểm thử.

CloudTrail ghi nhận hoạt động của Root Account và gửi log đến CloudWatch Logs. Metric Filter phát hiện sự kiện, cập nhật metric `RootAccountLoginCount` và làm Alarm vượt ngưỡng.

### Minh chứng

AWS Management Console hiển thị phiên đăng nhập bằng Root Account:

![AWS Root Account Login](images/cloudtrail-root-console-login.png)

Metric `RootAccountLoginCount` vượt ngưỡng cảnh báo:

![Root Login Metric](images/root-login-metric.png)

CloudWatch Alarm chuyển sang trạng thái `In alarm`:

![Root Login Alarm State](images/root-login-alarm-state.png)

SNS gửi email cảnh báo từ AWS Notifications:

![Root Login Email Notification](images/root-login-email-notification.png)

---

## 4. Kết quả đạt được

Đã cấu hình thành công hệ thống cảnh báo khi AWS Root Account được sử dụng.

Luồng hoạt động:

```text
AWS Root Account
        ↓
AWS CloudTrail
        ↓
CloudWatch Logs
        ↓
Metric Filter
        ↓
CloudWatch Alarm
        ↓
SNS Topic
        ↓
Email Notification
```

Khi CloudWatch Logs phát hiện hoạt động của Root Account, metric `RootAccountLoginCount` tăng vượt ngưỡng. Alarm chuyển sang trạng thái `ALARM` và SNS gửi email cảnh báo đến người quản trị.

---

## Người thực hiện

* Họ tên: Lê Nguyễn Nhật Thành
* Nội dung: Hands-On Alert on AWS Root Account Login
* Ngày thực hiện: 15/06/2026
