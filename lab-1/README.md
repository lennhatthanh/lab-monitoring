# EVIDENCE - CẤU HÌNH CLOUDWATCH ALARM GỬI EMAIL QUA SNS

## Người thực hiện

- Họ tên: Lê Nguyễn Nhật Thành
- Ngày thực hiện: 12/06/2026
- Nội dung: Hands-On CPU Alarm → Email Alert via SNS

## 1. Mục tiêu

Thiết lập cảnh báo trên AWS để gửi email khi mức sử dụng CPU của EC2 vượt quá 80%.

---

## 2. Thông tin môi trường

* Dịch vụ AWS: CloudWatch
* Dịch vụ AWS: SNS (Simple Notification Service)
* EC2 Instance: `traveon-be`
* Instance ID: `i-0dbfa107242b0e7ed`

---

## 3. Các bước thực hiện

### Bước 1: Tạo SNS Topic

Đã tạo SNS Topic với tên:

```text
thanh-cloudwatch-alarm-test
```

Thực hiện tạo Email Subscription và xác nhận email thông qua liên kết AWS gửi đến hộp thư.

**Minh chứng:**
* Screenshot SNS Topic
![Screenshot SNS Topic](images/sns-topic.png)
* Screenshot Subscription có trạng thái `Confirmed`.
![Screenshot SNS Topic](images/sns-subscription-confirmed.png)
---

### Bước 2: Tạo CloudWatch Alarm

Đã tạo CloudWatch Alarm với cấu hình như sau:

| Thuộc tính          | Giá trị        |
| ------------------- | -------------- |
| Alarm Name          | EC2-CPU-High   |
| Namespace           | AWS/EC2        |
| Metric              | CPUUtilization |
| Instance            | traveon-be     |
| Statistic           | Average        |
| Period              | 5 Minutes      |
| Threshold           | CPU > 80%      |
| Evaluation Periods  | 1              |
| Datapoints to Alarm | 1              |

**Minh chứng:**

* Screenshot màn hình cấu hình Alarm.
![Screenshot màn hình cấu hình Alarm](images/cloudwatch-alarm-config.png)
* Screenshot phần Preview and Create.
![Screenshot phần Preview and Create](images/alarm-preview.png)

---

### Bước 3: Cấu hình hành động cảnh báo

Cấu hình Alarm gửi thông báo đến SNS Topic:

```text
thanh-cloudwatch-alarm-test
```

Khi Alarm chuyển sang trạng thái:

```text
ALARM
```

CloudWatch sẽ gửi email thông qua SNS.

**Minh chứng:**

* Screenshot phần Configure Actions.
![Screenshot phần Configure Actions](images/alarm-action.png)
---

### Bước 4: Kiểm thử cảnh báo

Tạo tải CPU trên EC2 bằng lệnh:

```bash
stress --cpu 4 --timeout 300
```

Hoặc:

```bash
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
```

Theo dõi mức sử dụng CPU bằng:

```bash
top
```

**Minh chứng:**

* Screenshot Terminal đang chạy stress test.
![Screenshot Terminal đang chạy stress test](images/stress-test.png)
* Screenshot biểu đồ CPUUtilization trên CloudWatch.
![Screenshot biểu đồ CPUUtilization trên CloudWatch](images/cpu-metric-grap.png)

---

### Bước 5: Xác nhận kết quả

Sau khi CPU vượt ngưỡng 80%, trạng thái Alarm chuyển từ:

```text
OK → ALARM
```

CloudWatch kích hoạt SNS và gửi email thông báo thành công.

**Minh chứng:**

* Screenshot Alarm State = ALARM.
![Screenshot Alarm State = ALARM](images/alarm-state-alarm.png)
* Screenshot email nhận được từ AWS SNS.
![Screenshot email nhận được từ AWS SNS](images/sns-email-notification.png)

---

## 4. Kết quả đạt được

Đã cấu hình thành công hệ thống giám sát và cảnh báo CPU cho EC2 bằng CloudWatch và SNS.

Luồng hoạt động:

```text
EC2
 ↓
CloudWatch Metrics
 ↓
CloudWatch Alarm
 ↓
SNS Topic
 ↓
Email Notification
```

Khi CPU của EC2 vượt quá 80%, hệ thống tự động gửi email cảnh báo đến người quản trị.
