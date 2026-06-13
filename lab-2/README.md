# EVIDENCE - CÀI ĐẶT CLOUDWATCH AGENT TRÊN EC2

## 1. Mục tiêu

Cài đặt và cấu hình Amazon CloudWatch Agent trên EC2 để thu thập các metrics hệ điều hành như CPU, Memory, Disk và Network, phục vụ cho việc giám sát hệ thống trên AWS CloudWatch.

---

## 2. Thông tin môi trường

* AWS Service: Amazon CloudWatch
* AWS Service: Amazon EC2
* EC2 Instance: `traveon-be`
* Operating System: Amazon Linux 2023
* CloudWatch Agent Version: Latest

---

## 3. Điều kiện tiên quyết

EC2 Instance được gắn IAM Role có policy:

```text
CloudWatchAgentServerPolicy
```

### Minh chứng

![IAM Role](images/ec2-iam-role.png)

![CloudWatchAgentServerPolicy](images/cloudwatch-agent-policy.png)

---

## 4. Các bước thực hiện

### Bước 1: Cài đặt CloudWatch Agent

Thực hiện cài đặt CloudWatch Agent trên EC2 bằng lệnh:

```bash
sudo dnf install amazon-cloudwatch-agent -y
```

Kiểm tra package đã được cài đặt:

```bash
rpm -qa | grep amazon-cloudwatch-agent
```

### Minh chứng

![Install CloudWatch Agent](images/install-cloudwatch-agent.png)

---

### Bước 2: Chạy CloudWatch Agent Configuration Wizard

Khởi chạy trình cấu hình:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

Lựa chọn cấu hình:

* OS: Linux
* Environment: EC2
* Run as user: root
* Collect Metrics: Yes
* Detailed Metrics: Yes
* Collect StatsD Metrics: No
* Collect CollectD Metrics: No
* Collect Logs: No

Sau khi hoàn tất, CloudWatch Agent tạo file cấu hình JSON.

### Minh chứng

![CloudWatch Agent Config Wizard](images/cloudwatch-agent-config-wizard.png)

---

### Bước 3: Khởi động CloudWatch Agent

Bật và khởi động service:

```bash
sudo systemctl enable amazon-cloudwatch-agent
sudo systemctl start amazon-cloudwatch-agent
```

Kiểm tra trạng thái service:

```bash
sudo systemctl status amazon-cloudwatch-agent
```

### Minh chứng

![CloudWatch Agent Started](images/cloudwatch-agent-started.png)

---

### Bước 4: Kiểm tra trạng thái Agent

Kiểm tra Agent đang hoạt động:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status
```

Kết quả mong đợi:

```json
{
  "status": "running"
}
```

### Minh chứng

![CloudWatch Agent Status](images/cloudwatch-agent-status.png)

---

## 5. Kiểm tra Metrics trên CloudWatch

Truy cập:

```text
CloudWatch
 └── Metrics
      └── CWAgent
```

Xác nhận các metrics đã được gửi lên CloudWatch:

* cpu_usage_idle
* cpu_usage_user
* mem_used_percent
* disk_used_percent
* disk_free
* net_bytes_sent
* net_bytes_recv

### Minh chứng

![CWAgent Metrics](images/cloudwatch-custom-metrics.png)

---

## 6. Kết quả đạt được

Đã cài đặt thành công CloudWatch Agent trên EC2 và gửi các metrics hệ điều hành về Amazon CloudWatch.

Hệ thống hiện có khả năng giám sát:

* CPU Utilization
* Memory Utilization
* Disk Utilization
* Network Traffic

Luồng hoạt động:

```text
EC2 Instance
      ↓
CloudWatch Agent
      ↓
CloudWatch Metrics
      ↓
Dashboard / Alarm
```

---

## Người thực hiện

* Họ tên: Lê Nguyễn Nhật Thành
* Nội dung: Installing the CloudWatch Agent on EC2
* Ngày thực hiện: 13/06/2026
