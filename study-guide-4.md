# AWS SAA - Đề 4: Study Guide theo Chủ Đề

---

## AWS Application Integration

> **Điểm cần nhớ:**
> - **Amazon MQ** dùng khi migrate message broker có sẵn (MQTT, AMQP, STOMP, JMS) mà không cần rewrite code
> - **SQS FIFO** đảm bảo thứ tự tin nhắn, hỗ trợ tối đa 3,000 msg/s với batching
> - **SNS** dùng để decouple dịch vụ theo mô hình pub/sub và kích hoạt Lambda bất đồng bộ
> - **SQS** là pull-based (polling), không phải push-based; dùng để loosely couple các ECS task
> - **Kinesis Data Streams** dùng cho real-time streaming có thứ tự; **Kinesis Firehose** để load dữ liệu vào S3/Redshift

---

### Câu 1: Migrate message broker dùng giao thức MQTT

**Tình huống:** Công ty đang migrate ứng dụng dùng message broker dựa trên giao thức MQTT lên AWS với EC2. Yêu cầu không cần viết lại code ứng dụng.

**Đáp án đúng: C) Amazon MQ**

> **Lý do:** Amazon MQ là dịch vụ message broker được quản lý cho Apache ActiveMQ, hỗ trợ các giao thức tiêu chuẩn ngành như JMS, NMS, AMQP, STOMP, **MQTT**, và WebSocket. Vì dùng giao thức chuẩn, hầu hết không cần viết lại code messaging khi migrate lên AWS.

**Tại sao các đáp án khác sai:**
- **A) Amazon SQS** — Đây là dịch vụ độc quyền của Amazon, không hỗ trợ các API và giao thức messaging tiêu chuẩn ngành như MQTT.
- **B) Amazon SNS** — Đây là dịch vụ thông báo (notification), không phải message bus. Không phù hợp để thay thế message broker.
- **D) AWS Step Functions** — Đây là dịch vụ điều phối workflow, không phải message bus.

---

### Câu 2: Gửi batch tin nhắn theo thứ tự với 1000 msg/s

**Tình huống:** Ứng dụng gửi batch tối đa 1000 tin nhắn/giây và người tiêu dùng phải nhận đúng thứ tự.

**Đáp án đúng: C) Create an Amazon SQS FIFO queue**

> **Lý do:** Chỉ có FIFO queue mới đảm bảo thứ tự tin nhắn (standard queue không đảm bảo). SQS FIFO hỗ trợ tới 3,000 tin nhắn/giây với batching, đáp ứng yêu cầu 1000 msg/s.

**Tại sao các đáp án khác sai:**
- **A) Amazon SQS Standard queue** — Không đảm bảo thứ tự tin nhắn (best-effort ordering).
- **B) Amazon SNS topic** — Là dịch vụ pub/sub thông báo, không đảm bảo thứ tự.
- **D) AWS Step Functions state machine** — Dùng để điều phối workflow, không phải hàng đợi tin nhắn.

---

### Câu 3: Decouple EC2 với Lambda để xử lý CSV bất đồng bộ

**Tình huống:** Ứng dụng trên EC2 cần gọi Lambda bất đồng bộ để phân tích hàng nghìn file .CSV. Hai dịch vụ cần được decouple.

**Đáp án đúng: B) Amazon SNS**

> **Lý do:** Lambda function có thể xử lý các thông báo từ Amazon SNS. SNS hỗ trợ Lambda function là target cho các tin nhắn gửi tới topic. Điều này giúp decouple EC2 và Lambda, đồng thời đảm bảo Lambda được kích hoạt.

**Tại sao các đáp án khác sai:**
- **A) Amazon SWF** — Dịch vụ điều phối workflow cũ, không phải giải pháp tối ưu cho bài toán này.
- **C) Amazon Kinesis** — Dùng cho streaming data, không phải cho bài toán gọi Lambda bất đồng bộ đơn giản.
- **D) Amazon OpsWorks** — Dịch vụ configuration management, không liên quan đến application integration.

---

### Câu 4: GuardDuty gửi email thông báo sự kiện mức medium-high

**Tình huống:** Cần nhận thông báo email cho các sự kiện mức độ medium đến high từ Amazon GuardDuty.

**Đáp án đúng: B) Create an Amazon CloudWatch events rule that triggers an Amazon SNS topic**

> **Lý do:** Một CloudWatch Events rule có thể được thiết lập để tự động gửi email thông báo cho các findings mức Medium đến High. Tạo một SNS topic và liên kết với CloudWatch Events rule để gửi email.

**Tại sao các đáp án khác sai:**
- **A) Configure an Amazon CloudWatch alarm** — CloudWatch Alarm dùng cho metrics cụ thể, không phải cho GuardDuty findings.
- **C) CloudWatch Logs rule triggers Lambda** — Phức tạp hơn cần thiết và không phải cách tốt nhất.
- **D) CloudTrail alarm based on GuardDuty API** — CloudTrail không trực tiếp trigger email notifications từ GuardDuty.

---

### Câu 5: Kiến trúc high availability cho ActiveMQ + EC2 + MySQL

**Tình huống:** Re-deploy ứng dụng với ActiveMQ trên EC2 + consumer EC2 + MySQL trên EC2, yêu cầu high availability và ít operational overhead.

**Đáp án đúng: D) Amazon MQ active/standby across 2 AZs + Auto Scaling group + Amazon RDS MySQL Multi-AZ**

> **Lý do:** Giải pháp tốt nhất bao gồm: Amazon MQ với active/standby brokers trên 2 AZ (HA cho message broker), Auto Scaling group cho consumer EC2 trên 2 AZ (HA + tự động scaling), và Amazon RDS MySQL Multi-AZ (HA cho database với managed service ít overhead nhất).

**Tại sao các đáp án khác sai:**
- **A)** Dùng MySQL replication thủ công thay vì RDS Multi-AZ, phức tạp hơn và kém tin cậy hơn.
- **B)** Chỉ thêm 1 EC2 consumer instance thay vì dùng Auto Scaling group, không tự động scale.
- **C)** Gần đúng nhưng không dùng Auto Scaling group cho consumer, ít resilient hơn khi tải tăng.

---

### Câu 6: Decouple EC2 và Lambda để xử lý dữ liệu (câu thứ hai tương tự)

**Tình huống:** Ứng dụng trên EC2 cần gọi Lambda bất đồng bộ để xử lý dữ liệu. Dịch vụ cần được decouple.

**Đáp án đúng: B) Amazon SNS**

> **Lý do:** Amazon SNS hỗ trợ Lambda function như là target cho messages gửi tới topic, cho phép EC2 và Lambda hoạt động độc lập (decoupled).

**Tại sao các đáp án khác sai:**
- **A) AWS Config** — Dịch vụ theo dõi cấu hình tài nguyên, không phải integration service.
- **C) Amazon MQ** — Phù hợp khi cần migrate message broker có sẵn, không phải bài toán decouple EC2-Lambda.
- **D) AWS Step Functions** — Dùng để điều phối workflow, không phải message bus.

---

### Câu 7: SQS để decouple ECS front-end và back-end

**Tình huống:** Ứng dụng chạy trên nhiều ECS task. Front-end xử lý data rồi truyền cho back-end. Cần giảm phụ thuộc lẫn nhau.

**Đáp án đúng: D) Create an Amazon SQS queue and configure the front-end to add messages to the queue and the back-end to poll the queue for messages**

> **Lý do:** SQS là dịch vụ lý tưởng để decouple ứng dụng, giảm phụ thuộc lẫn nhau qua message bus. Front-end đặt messages vào queue, back-end poll queue để lấy messages. Lưu ý: SQS là pull-based (polling), không phải push-based.

**Tại sao các đáp án khác sai:**
- **A) Kinesis Firehose** — Dùng cho streaming data, không phải decoupling giữa các microservice. Data được load thẳng vào S3/Redshift/Elasticsearch.
- **B) Kinesis Firehose với S3** — Tương tự lý do trên, phức tạp hơn cần thiết.
- **C) SQS queue that pushes messages** — SQS là pull-based, không phải push-based. Back-end phải tự poll queue.

---

### Câu 8: Tính toán song song với SQS, scale dựa trên số lượng jobs

**Tình huống:** Compute layer chạy song song trên EC2, scale dựa trên số jobs cần xử lý. Stateless. Cần loosely coupled và durable.

**Đáp án đúng: C) SQS queue + EC2 Auto Scaling group + scaling policy dựa trên số items trong SQS**

> **Lý do:** Amazon SQS lý tưởng cho use case này. Có thể cấu hình dynamic scaling dựa trên số jobs trong queue bằng metric "backlog per instance". Điều này đảm bảo scale đúng với tải thực tế.

**Tại sao các đáp án khác sai:**
- **A) SNS + scale theo CPU** — SNS không lưu trữ messages lâu dài (durable), không phù hợp. Scale theo CPU không phản ánh số lượng jobs.
- **B) SQS + scale theo network usage** — Scale theo network không phản ánh số lượng jobs cần xử lý.
- **D) SNS + scale theo số messages SNS** — SNS không durable và không lưu trữ messages để xử lý sau.

---

### Câu 9: IoT sensors - dữ liệu có thứ tự, lưu trữ để xử lý sau

**Tình huống:** IoT sensors từ thiết bị sản xuất gửi dữ liệu real-time. Cần nhận events theo thứ tự từ mỗi thiết bị và lưu trữ để xử lý sau.

**Đáp án đúng: A) Kinesis Data Streams với partition cho mỗi thiết bị + Kinesis Firehose lưu vào S3**

> **Lý do:** Amazon Kinesis Data Streams lý tưởng cho streaming data real-time. KCL (Kinesis Client Library) đảm bảo tất cả records với cùng partition key được xử lý bởi cùng một processor - dùng **partition** (không phải shard) cho mỗi thiết bị để đảm bảo thứ tự. Kinesis Firehose load data vào S3 để xử lý sau.

**Tại sao các đáp án khác sai:**
- **B)** Dùng shard cho mỗi thiết bị (sai) và lưu vào EBS (không phù hợp cho analytics).
- **C) SQS FIFO + Lambda + EFS** — SQS không thể dùng cho real-time use cases. EFS không phù hợp cho lưu trữ IoT data.
- **D) SQS Standard** — SQS không phù hợp cho real-time và không đảm bảo thứ tự.

---

### Câu 10: IoT streaming - near-real time, millisecond responsiveness

**Tình huống:** IoT sensors stream dữ liệu lớn mỗi giây. Cần ingest, lưu trữ cho analytics với near-real time performance và millisecond responsiveness.

**Đáp án đúng: B) Kinesis Data Stream + Lambda + DynamoDB**

> **Lý do:** Kinesis Data Stream cho phép ingest real-time data. Lambda xử lý data từ stream. DynamoDB là lựa chọn tốt nhất vì hỗ trợ near-real time performance và millisecond responsiveness.

**Tại sao các đáp án khác sai:**
- **A) SQS + Lambda + Redshift** — SQS không cung cấp near-real time performance. Redshift không có millisecond responsiveness.
- **C) SQS + Lambda + DynamoDB** — SQS không phù hợp cho near-real time.
- **D) Kinesis + Lambda + Redshift** — Redshift không cung cấp millisecond responsiveness.

---

## AWS Storage

> **Điểm cần nhớ:**
> - **S3 Standard-IA** cho data ít truy cập nhưng cần available ngay; **S3 Glacier** cho lưu trữ lâu dài giá rẻ với retrieval time 1-5 phút (Expedited)
> - **S3 Intelligent-Tiering** khi không biết access pattern; **S3 Standard** khi data chỉ tồn tại ngắn hạn và không biết size
> - **Versioning + MFA Delete** bảo vệ khỏi xóa nhầm; dữ liệu vẫn accessible và user vẫn có thể xóa có chủ đích
> - **Storage Gateway File Gateway** thay thế NFS; **Volume Gateway** thay thế block storage (iSCSI); cả hai hỗ trợ local caching
> - **AWS DataSync** tự động hóa migration từ NFS/SMB on-premises lên S3/EFS qua Direct Connect

---

### Câu 11: HR records - lưu 7 năm, ít truy cập 3 tháng đầu, available trong 10 phút

**Tình huống:** Employment records lưu 7 năm. 3 tháng đầu ít truy cập; sau đó phải available trong 10 phút. Cần minimize cost.

**Đáp án đúng: B) S3 Standard-IA 3 tháng, sau đó chuyển sang S3 Glacier**

> **Lý do:** S3 Standard-IA phù hợp cho data ít truy cập nhưng cần available ngay (3 tháng đầu). Sau 3 tháng, chuyển sang S3 Glacier giảm chi phí lưu trữ phần còn lại trong 7 năm. Glacier Expedited retrieval có thể lấy data trong 1-5 phút, đáp ứng yêu cầu "available trong 10 phút".

**Tại sao các đáp án khác sai:**
- **A) S3 Standard 3 tháng rồi Glacier** — S3 Standard đắt hơn Standard-IA cho data ít truy cập, không tối ưu chi phí.
- **C) S3 Standard 3 tháng rồi Standard-IA** — Không tận dụng Glacier để giảm chi phí trong 6.75 năm còn lại.
- **D) S3 Intelligent-Tiering 3 tháng rồi Standard-IA** — Intelligent-Tiering có phí monitoring. Standard-IA cho 6.75 năm đắt hơn Glacier.

---

### Câu 12: Critical data - bảo vệ khỏi xóa nhầm, vẫn accessible, user vẫn xóa được

**Tình huống:** Data quan trọng trên S3. Cần bảo vệ khỏi xóa nhầm. Data vẫn accessible và user vẫn có thể xóa có chủ ý.

**Đáp án đúng: A) Enable versioning + B) Enable MFA Delete**

> **Lý do:** Versioning giữ lại bản sao của tất cả phiên bản (không mất data khi xóa nhầm). MFA Delete yêu cầu xác thực đa yếu tố trước khi xóa object trong bucket có versioning, ngăn xóa nhầm nhưng vẫn cho phép user xóa có chủ đích khi có MFA device.

**Tại sao các đáp án khác sai:**
- **C) Bucket policy** — Policy có thể kiểm soát quyền nhưng không ngăn admin xóa nhầm và không lưu lịch sử phiên bản.
- **D) Default encryption** — Mã hóa bảo vệ confidentiality, không bảo vệ khỏi deletion.
- **E) Lifecycle policy** — Quản lý vòng đời data, không bảo vệ khỏi deletion.

---

### Câu 13: Document submission - chống xóa nhầm, lưu tất cả phiên bản

**Tình huống:** Ứng dụng nộp tài liệu cho trường học, dùng S3. Cần ngăn xóa nhầm và đảm bảo tất cả phiên bản đều available. User vẫn upload và chỉnh sửa được.

**Đáp án đúng: B) Enable versioning + D) Enable MFA Delete**

> **Lý do:** Versioning giữ lại bản sao từng phiên bản tài liệu. MFA Delete ngăn xóa nhầm bằng cách yêu cầu xác thực 2 yếu tố. Kết hợp cả hai đảm bảo đầy đủ yêu cầu.

**Tại sao các đáp án khác sai:**
- **A) Set read-only permissions** — Sẽ ngăn cả việc upload và chỉnh sửa tài liệu, vi phạm yêu cầu.
- **C) Attach IAM policy** — Không trực tiếp giải quyết vấn đề bảo vệ khỏi xóa nhầm.
- **E) SSE-S3 encryption** — Bảo vệ encryption at rest, không ngăn deletion.

---

### Câu 14: On-premises block storage + NFS - cần local caching, không rewrite app

**Tình huống:** On-premises server dùng cả block storage lẫn NFS. Cần giải pháp hỗ trợ local caching mà không rewrite application.

**Đáp án đúng: A) Storage Gateway File Gateway (cho NFS) + D) Storage Gateway Volume Gateway (cho block storage)**

> **Lý do:** File Gateway thay thế NFS (dùng giao thức NFS) với local caching. Volume Gateway thay thế block storage (mount qua iSCSI) với local caching. Cả hai không yêu cầu thay đổi ứng dụng.

**Tại sao các đáp án khác sai:**
- **B) Mount S3 buckets using NFS** — S3 không hỗ trợ mount trực tiếp qua NFS command chuẩn.
- **C) FSx for Windows via iSCSI over Direct Connect** — FSx for Windows không hỗ trợ iSCSI; Direct Connect tốn chi phí cao.
- **E) Amazon EFS** — EFS là cloud-only, không hỗ trợ local caching on-premises.

---

### Câu 15: Log analytics 24 giờ - không biết size/số lượng

**Tình huống:** Chạy analytics jobs trên log files hàng ngày, data chỉ lưu 24 giờ. Không biết size và số lượng logs.

**Đáp án đúng: B) Amazon S3 Standard**

> **Lý do:** S3 Standard là lựa chọn tốt nhất cho lưu trữ ngắn hạn khi không biết access pattern. Không có retrieval fees, không có minimum capacity charge per object, cho phép truy cập ngay lập tức. Với thời gian lưu chỉ 24 giờ, các tiers rẻ hơn không thể tiết kiệm vì có minimum storage duration.

**Tại sao các đáp án khác sai:**
- **A) S3 Glacier Deep Archive** — Minimum storage duration 180 ngày, retrieval mất nhiều giờ. Hoàn toàn không phù hợp.
- **C) S3 Intelligent-Tiering** — Có monitoring fee per object. Không tiết kiệm cho data chỉ 24 giờ.
- **D) S3 One Zone-IA** — Minimum storage duration 30 ngày, có retrieval fee. Không phù hợp cho data 24 giờ.

---

### Câu 16: Log files từ NFS on-premises - backup định kỳ lên S3

**Tình huống:** Nhiều NFS file server on-premises cần chạy backup định kỳ lên S3, tự động đồng bộ với lượng data nhỏ. Cần giải pháp cost-effective nhất.

**Đáp án đúng: B) AWS DataSync agent on-premises, sync to S3**

> **Lý do:** AWS DataSync là dịch vụ transfer data online, đơn giản hóa và tự động hóa việc copy data giữa NFS on-premises và S3. Hỗ trợ lập lịch, giám sát transfers, xác thực data và tối ưu băng thông mạng.

**Tại sao các đáp án khác sai:**
- **A) AWS Glue** — Dịch vụ ETL cho data transformation, không phải copy files từ NFS.
- **C) AWS Transfer for SFTP** — Không cung cấp scheduled synchronization như DataSync và đắt hơn.
- **D) AWS Direct Connect** — Giải pháp đắt tiền và không cung cấp automatic synchronization.

---

### Câu 17: Access pattern không biết - log files ecommerce

**Tình huống:** Backup log files từ ecommerce. Không biết tần suất truy cập hoặc log nào được truy cập nhiều nhất. Cần minimize cost.

**Đáp án đúng: B) S3 Intelligent-Tiering**

> **Lý do:** S3 Intelligent-Tiering tự động di chuyển data đến tier cost-effective nhất mà không ảnh hưởng performance. Khi access pattern không xác định được, Intelligent-Tiering là lựa chọn tối ưu vì tự động tối ưu chi phí.

**Tại sao các đáp án khác sai:**
- **A) S3 Glacier** — Chỉ phù hợp khi biết data ít hoặc không được truy cập. Nếu thực ra được truy cập thường xuyên thì retrieval fee sẽ đắt.
- **C) S3 Standard-IA** — Phù hợp khi biết data ít được truy cập. Nếu access pattern không rõ, có thể bị retrieval fee cao.
- **D) S3 One Zone-IA** — Chỉ lưu ở 1 AZ (kém durability), không phù hợp cho data quan trọng.

---

## AWS Compute

> **Điểm cần nhớ:**
> - **AWS Batch multi-node** dùng cho HPC workloads dùng MPI protocol
> - **Hibernate** lưu RAM vào EBS; **Stop** mất RAM; **Terminate** mất instance
> - **On-demand Capacity Reservations** cho dev environment ngắt quãng; **Reserved Instances** cho production 24/7
> - **Elastic Fabric Adapter (EFA)** cho tightly-coupled HPC/MPI; **ENA** cho enhanced networking thông thường
> - **ECS IAM Roles for Tasks** dùng tham số `taskRoleArn` để gán quyền cụ thể cho task
> - **EC2 Detailed Monitoring** cho CloudWatch metrics với granularity 1 phút (mặc định là 5 phút)

---

### Câu 18: HPC workload MPI protocol - service-managed deployment

**Tình huống:** HPC workload dùng MPI protocol, chạy trên nhiều nodes. Cần service-managed deployment để minimize operational overhead.

**Đáp án đúng: C) AWS Batch multi-node parallel job**

> **Lý do:** AWS Batch Multi-node parallel jobs cho phép chạy single jobs trên nhiều EC2 instances. Tương thích với bất kỳ framework nào hỗ trợ IP-based internode communication như MPI. Là managed service, giảm operational overhead.

**Tại sao các đáp án khác sai:**
- **A) EC2 Auto Scaling** — Không phải managed service cho HPC, thiếu tính năng MPI-specific.
- **B) CloudFormation Cluster Placement Group** — CloudFormation là IaC tool, không managed service cho HPC.
- **D) Elastic Beanstalk** — Dành cho web applications, không phù hợp cho HPC workloads.

---

### Câu 19: Lưu credentials Lambda cho Aurora MySQL không trong code

**Tình huống:** Lambda cần database credentials để authenticate MySQL. Security policy yêu cầu không lưu credentials trong function code.

**Đáp án đúng: B) Systems Manager Parameter Store + cập nhật function code và execution role**

> **Lý do:** AWS Systems Manager Parameter Store cung cấp secure hierarchical storage cho configuration data và secrets management. Lambda có thể đọc credentials từ Parameter Store khi cần, không lưu trong code.

**Tại sao các đáp án khác sai:**
- **A) AWS KMS + environment variables trỏ đến KMS** — KMS dùng để mã hóa, không lưu trữ credentials. Credentials vẫn cần được lưu đâu đó.
- **C) AWSAuthenticationPlugin + IAM user** — Đây là phương pháp cho RDS IAM authentication, nhưng không áp dụng trực tiếp cho Aurora MySQL với Lambda theo cách này.
- **D) IAM policy lưu credentials** — IAM policies không lưu trữ credentials như passwords.

---

### Câu 20: S3 Object Lambda - transform images khi GET request

**Tìnhhuống:** Lưu images trong S3, cần transform/process images khi được retrieve. Cần managed service, highly available, scalable, global low latency.

**Đáp án đúng: C) S3 + CloudFront + S3 Object Lambda khi GET request**

> **Lý do:** S3 Object Lambda cho phép thêm code vào S3 GET requests để modify và process data khi trả về cho ứng dụng. Kết hợp với CloudFront distribution giúp phục vụ users globally với low latency và high availability.

**Tại sao các đáp án khác sai:**
- **A) DynamoDB Global Tables + Lambda** — DynamoDB không phù hợp để lưu images. DynamoDB Global Tables quá phức tạp cho bài toán này.
- **B) S3 Event Notifications + Lambda** — Event Notifications kích hoạt Lambda khi có event (upload), không phải khi GET request.
- **D) DynamoDB DAX + EventBridge + Lambda** — DynamoDB không phù hợp lưu images, kiến trúc quá phức tạp.

---

### Câu 21: Compute Optimizer để giảm chi phí cloud

**Tình huống:** CFO cần giảm cloud spend, cần insights về chi tiêu compute để quyết định nơi cắt giảm.

**Đáp án đúng: C) AWS Compute Optimizer**

> **Lý do:** AWS Compute Optimizer dùng machine learning để phân tích historical utilization metrics và xác định cấu hình AWS resource tối ưu, giúp giảm chi phí compute.

**Tại sao các đáp án khác sai:**
- **A) AWS Trusted Advisor** — Cung cấp recommendations chung, không chuyên sâu về compute optimization như Compute Optimizer.
- **B) Cost and Usage Reports** — Báo cáo chi tiêu, không cung cấp recommendations tối ưu resource.
- **D) AWS Cost Explorer** — Visualize và hiểu chi phí, nhưng không cung cấp ML-powered recommendations như Compute Optimizer.

---

### Câu 22: CloudFront Functions - routing động theo vị trí user, low latency, low cost

**Tình huống:** CloudFront distribution cho website global. Cần route user đến URL mới tùy theo vị trí bằng script, xảy ra mỗi request. Yêu cầu extremely low latency và low cost.

**Đáp án đúng: B) CloudFront Functions tại Edge Location**

> **Lý do:** CloudFront Functions cho phép viết lightweight JavaScript functions cho CDN customizations với high-scale và low latency. Chi phí khoảng 1/6 so với Lambda@Edge. Chạy tại edge locations nên latency cực thấp, phù hợp cho logic đơn giản như URL routing.

**Tại sao các đáp án khác sai:**
- **A) Lambda@Edge** — Đắt hơn khoảng 6 lần so với CloudFront Functions cho cùng chức năng đơn giản.
- **C) ALB Path Based Routing** — Routing tại load balancer, không chạy tại edge location, không có "extremely low latency" toàn cầu.
- **D) Route 53 Geo Proximity Routing** — Route đến resource gần nhất, không thể chạy custom script logic để route đến URL mới.

---

### Câu 23: EC2 Capacity Reservations + Savings Plans cho surge traffic

**Tình huống:** Retail organization gửi coupon 2 lần/tuần, dẫn đến surge traffic có thể đoán trước. Cần lower costs trong khi đảm bảo capacity.

**Đáp án đúng: A) Capacity reservations với savings plans**

> **Lý do:** On-Demand Capacity Reservations đảm bảo compute capacity có sẵn trong AZ cụ thể khi cần. Kết hợp với Savings Plans giúp giảm chi phí. Phù hợp cho workload có surge có thể đoán trước.

**Tại sao các đáp án khác sai:**
- **B) Spot + On-Demand** — Spot instances có thể bị interrupt, không đảm bảo capacity cho surge traffic quan trọng.
- **C) Tăng instance size** — Không tối ưu chi phí khi không có surge.
- **D) Dedicated Hosts** — Đắt nhất, không phù hợp cho bài toán tối ưu chi phí.

---

### Câu 24: Batch processing job theo quý - 5 ngày, 5 giờ/ngày

**Tình huống:** Batch processing job cuối mỗi quý, chạy 5 ngày, 5 giờ/ngày, 15 EC2 instances. Không được interrupt. Cần giảm chi phí.

**Đáp án đúng: C) On-Demand Instances**

> **Lý do:** Mỗi EC2 instance chạy 5 giờ/ngày x 5 ngày/quý = 25 giờ/quý = 100 giờ/năm. Quá ít để justify Reserved Instances. Không thể dùng Spot vì không được interrupt. On-Demand là lựa chọn hợp lý duy nhất.

**Tại sao các đáp án khác sai:**
- **A) Reserved Instances** — Cần commit 1-3 năm. Chỉ dùng 100 giờ/năm thì Reserved không tiết kiệm so với On-Demand.
- **B) Spot Instances** — Có thể bị interrupt. Bài toán yêu cầu "không được interrupt".
- **D) Dedicated Instances** — Đắt hơn On-Demand, không có lý do dùng dedicated cho batch job này.

---

### Câu 25: Layer 4 game - HA và cost-effective

**Tình huống:** Multiplayer game trên EC2 trong 1 AZ, kết nối Layer 4. Cần high availability và cost-effective hơn.

**Đáp án đúng: C) Network Load Balancer + E) Auto Scaling group đa AZ**

> **Lý do:** NLB hoạt động ở Layer 4 (TCP/UDP), phù hợp cho game. Auto Scaling group trên nhiều AZ đảm bảo high availability và tự động thêm/bớt instances theo tải (cost-effective).

**Tại sao các đáp án khác sai:**
- **A) Auto Scaling trong 1 AZ** — Không cung cấp HA vì vẫn trong 1 AZ.
- **B) Nhiều instances nhỏ hơn** — Không giải quyết vấn đề HA.
- **D) Application Load Balancer** — ALB hoạt động ở Layer 7 (HTTP/HTTPS), không phù hợp cho Layer 4.
- **E đã chọn** — Auto Scaling group đa AZ là câu trả lời đúng.

---

### Câu 26: EC2 cần lưu RAM khi tắt ngoài giờ làm việc

**Tình huống:** EC2 Linux instance cần tắt ngoài giờ làm việc để tiết kiệm. EBS volume. Cần giữ nội dung RAM khi tắt.

**Đáp án đúng: B) Hibernate instance ngoài giờ làm việc**

> **Lý do:** Khi hibernate, EC2 signals OS thực hiện hibernate (suspend-to-disk). RAM được lưu vào EBS root volume. Khi start lại: EBS volume restore, RAM contents reload, processes resume, data volumes reattach.

**Tại sao các đáp án khác sai:**
- **A) Stop instance** — Khi stop, OS shutdown và nội dung RAM bị mất.
- **C) Auto Scaling scale down** — Auto Scaling terminate instances (mất state), không hibernate.
- **D) Terminate instance** — Terminate là xóa instance, không thể recover state.

---

### Câu 27: Dev EC2 chỉ chạy 9am-5pm, Production 24/7 - pricing tối ưu

**Tình huống:** Dev instances chạy 9am-5pm Thứ Hai đến Thứ Sáu. Production chạy 24/7. Cần tối ưu chi phí và đảm bảo capacity.

**Đáp án đúng: C) On-demand Capacity Reservations cho dev + D) Reserved Instances cho production**

> **Lý do:** Capacity Reservations không có commitment, tạo và hủy linh hoạt - đảm bảo capacity có sẵn cho dev environment. Reserved Instances phù hợp cho production chạy liên tục 24/7 - tiết kiệm đáng kể (lên đến 72% so với On-Demand).

**Tại sao các đáp án khác sai:**
- **A) Spot cho dev** — Spot có thể bị interrupt, không phù hợp cho dev environment cần ổn định.
- **B) Reserved cho dev** — Reserved cần commit 1-3 năm, không linh hoạt cho dev environment chỉ chạy ngắt quãng.
- **E) On-Demand cho production** — Không tối ưu chi phí cho workload 24/7.

---

### Câu 28: HPC tightly-coupled - loại network adapter

**Tình huống:** Legacy tightly-coupled HPC application sẽ migrate lên AWS. Cần loại network adapter nào?

**Đáp án đúng: C) Elastic Fabric Adapter (EFA)**

> **Lý do:** EFA là ENA với các khả năng bổ sung. EFA cho phép áp dụng scale và elasticity của AWS Cloud cho tightly-coupled HPC apps. Lý tưởng cho tightly-coupled apps vì sử dụng MPI (Message Passing Interface).

**Tại sao các đáp án khác sai:**
- **A) Elastic Network Interface (ENI)** — Loại adapter cơ bản, không có tính năng HPC.
- **B) Elastic Network Adapter (ENA)** — Cung cấp Enhanced Networking với high bandwidth và low latency, nhưng không có tính năng tightly-coupled HPC như EFA.
- **D) Elastic IP Address** — Đây là static public IP address, không phải network adapter.

---

### Câu 29: ECS task cần quyền DynamoDB - chỉ task đó

**Tình huống:** ECS container instance (EC2 launch type) cần quyền write DynamoDB. Cần gán quyền chỉ cho ECS task cụ thể.

**Đáp án đúng: B) IAM policy + gán cho task qua taskRoleArn parameter**

> **Lý do:** Để gán quyền cho task cụ thể trên ECS, dùng IAM Roles for Tasks. Permissions policy áp dụng cho task khi tạo task definition hoặc qua IAM task role override dùng AWS CLI/SDKs. Tham số `taskRoleArn` được dùng để chỉ định policy.

**Tại sao các đáp án khác sai:**
- **A) Attach policy cho container instance** — Quyền sẽ áp dụng cho tất cả tasks trên instance, vi phạm nguyên tắc least privilege.
- **C) Security group cho outbound DynamoDB** — Security group kiểm soát network traffic, không phải IAM permissions.
- **D) Modify AmazonECSTaskExecutionRolePolicy** — Đây là Task Execution Role (cho container agent pull images, write logs), không phải task-level permissions.

---

### Câu 30: Disaster recovery - deploy resources sang Region thứ hai

**Tình huống:** EC2 instances chạy ở 1 Region. Khi disaster xảy ra, cần deploy resources sang Region thứ hai.

**Đáp án đúng: B) Launch EC2 từ AMI trong Region thứ hai + D) Copy AMI, specify Region thứ hai làm destination**

> **Lý do:** AMI có thể copy giữa các AWS Regions. Sau khi copy AMI sang Region thứ hai, có thể launch instances từ AMI đó. Đây là cách chuẩn để chuẩn bị disaster recovery multi-region.

**Tại sao các đáp án khác sai:**
- **A) Detach volume, copy to S3** — Không thể copy EBS volume trực tiếp sang S3 và recreate instance từ đó theo cách đơn giản.
- **C) Launch EC2 trong Region 2, copy volume từ S3** — Quy trình phức tạp và không chuẩn.
- **E) Copy EBS từ S3** — EBS volumes không được lưu trực tiếp trong S3.

---

### Câu 31: High availability cho web + database tier trong 1 AZ

**Tình huống:** Web app chạy trong public và private subnets. Web tier và database tier đều trên EC2, trong 1 AZ. Cần cung cấp HA.

**Đáp án đúng: B) EC2 Auto Scaling group + ALB spanning multiple AZs + E) New subnets trong AZ mới + migrate database sang RDS Multi-AZ**

> **Lý do:** Web tier cần Auto Scaling group + ALB trên nhiều AZ để luôn có instances running và distribute traffic. Database tier cần migrate từ EC2 sang RDS Multi-AZ để có managed database với failover tự động.

**Tại sao các đáp án khác sai:**
- **A) Subnets trong cùng AZ** — Không cung cấp HA, vẫn trong 1 AZ.
- **C) Thêm existing instances vào ASG** — Existing instances vẫn trong 1 subnet/1 AZ, không có HA.
- **D) New subnets trong AZ mới + EC2 database** — Vẫn dùng EC2 cho database, không có HA cho database layer.

---

### Câu 32: EC2 monitoring với granularity 1 phút

**Tình huống:** Load testing web application trên EC2. Cần phân tích performance với granularity 1 phút.

**Đáp án đúng: B) Enable detailed monitoring trên EC2 + dùng CloudWatch metrics**

> **Lý do:** Mặc định EC2 dùng basic monitoring (5 phút). Khi enable detailed monitoring, CloudWatch hiển thị monitoring graphs với period 1 phút. Đây là cách đơn giản và chính xác nhất.

**Tại sao các đáp án khác sai:**
- **A) CloudWatch logs to S3 + Athena** — Không cung cấp 1-minute granularity cho EC2 performance metrics.
- **C) Lambda fetch logs + CloudWatch metrics** — Không cần thiết và vẫn cần enable detailed monitoring.
- **D) CloudTrail + Athena** — CloudTrail ghi API calls, không phải performance metrics của EC2.

---

### Câu 33: Serverless image customization - cost-effective, highly available

**Tình huống:** Customers customize images qua API Gateway. Images được tạo on-demand và accessible online. Cần highly available và MOST cost-effective.

**Đáp án đúng: B) Lambda + S3 + CloudFront**

> **Lý do:** Tất cả giải pháp đều highly available. Key là cost-effective: Lambda, S3, CloudFront là fully serverless - chỉ tính tiền khi dùng. EC2 và ELB tính tiền liên tục kể cả khi không có traffic.

**Tại sao các đáp án khác sai:**
- **A) EC2 + ELB + S3** — EC2 và ELB tính phí 24/7 kể cả khi không có request.
- **C) Lambda + S3 + DynamoDB + ELB** — ELB tính phí liên tục. DynamoDB không phù hợp lưu images.
- **D) EC2 + S3 + DynamoDB + CloudFront** — EC2 tính phí liên tục, không cost-effective.

---

## AWS Database

> **Điểm cần nhớ:**
> - **DynamoDB Streams** capture time-ordered sequence of item-level modifications, lưu 24 giờ
> - **Gateway VPC Endpoint** cho DynamoDB và S3 (route table); **Interface VPC Endpoint** cho các service khác (ENI)
> - **Amazon Keyspaces** là managed Cassandra-compatible service (migrate Cassandra không cần schema conversion)
> - **Redis AUTH command** để yêu cầu password cho ElastiCache Redis
> - **RDS Read Replica** có thể tạo dạng Multi-AZ để vừa scale reads vừa HA
> - Không thể tạo encrypted Read Replica từ unencrypted master; phải snapshot -> encrypt -> new master -> read replica

---

### Câu 34: DynamoDB - ghi lại mọi thay đổi item cho compliance

**Tình huống:** Mỗi khi item trong DynamoDB table bị modify, phải lưu lại record cho compliance.

**Đáp án đúng: B) Enable DynamoDB Streams + Lambda poll stream + lưu vào S3**

> **Lý do:** DynamoDB Streams capture time-ordered sequence of item-level modifications và lưu trong log tới 24 giờ. Lambda có thể poll stream và lưu modified item data vào S3 để compliance.

**Tại sao các đáp án khác sai:**
- **A) CloudWatch Logs + Lambda** — CloudWatch Logs không tự động capture DynamoDB item changes.
- **C) CloudTrail + EC2 monitor** — CloudTrail ghi API calls, không capture nội dung item changes. EC2 là overhead không cần thiết.
- **D) DynamoDB Global Tables + Streams + S3** — Global Tables là multi-region replication, quá phức tạp và không cần thiết cho bài toán này.

---

### Câu 35: Private subnet cần query DynamoDB - không dùng public endpoint

**Tình huống:** Application trong private subnet cần query DynamoDB. Phải tránh dùng DynamoDB public endpoints.

**Đáp án đúng: B) Gateway VPC endpoint + thêm entry vào route table**

> **Lý do:** Gateway endpoint cho phép traffic đến DynamoDB (và S3) đi qua AWS private network thay vì internet. Cấu hình route table để point đến endpoint. Đây là cách EFFICIENT nhất - không cần NAT Gateway hay internet.

**Tại sao các đáp án khác sai:**
- **A) Interface VPC endpoint với ENI** — Interface endpoints dùng cho nhiều AWS services khác, nhưng DynamoDB và S3 dùng Gateway endpoints (không có ENI, miễn phí).
- **C) Private DynamoDB endpoint + VPN** — Không có "private DynamoDB endpoint" kiểu này, quá phức tạp.
- **D) Software VPN** — Phức tạp và không cần thiết khi có VPC endpoints.

---

### Câu 36: Migrate Cassandra + containerized SUSE Linux + SQL Server

**Tình huống:** Migrate Cassandra NoSQL + containerized SUSE Linux + Microsoft SQL Server lên AWS. Không muốn schema conversion, muốn managed services, HA.

**Đáp án đúng: C) Amazon Keyspaces + ECS Fargate + Amazon RDS for SQL Server**

> **Lý do:** Amazon Keyspaces là managed Cassandra-compatible service, migrate không cần schema conversion. ECS Fargate là serverless container platform không cần quản lý EC2. RDS for SQL Server là managed Microsoft SQL Server service với HA.

**Tại sao các đáp án khác sai:**
- **A) DynamoDB + ECS EC2 + RDS SQL Server** — DynamoDB yêu cầu schema conversion từ Cassandra. ECS EC2 không fully managed.
- **B) DynamoDB + ECS Fargate + RDS SQL Server** — DynamoDB yêu cầu schema conversion.
- **D) Keyspaces + ECS Fargate + Aurora** — Aurora là MySQL/PostgreSQL compatible, không phải SQL Server. Schema conversion cần thiết.

---

### Câu 37: ElastiCache Redis - yêu cầu password

**Tình huống:** Triển khai ElastiCache for Redis cluster. Cần yêu cầu password để truy cập database.

**Đáp án đúng: C) Redis AUTH command**

> **Lý do:** Redis authentication tokens (AUTH) cho phép Redis yêu cầu token (password) trước khi client thực thi commands, cải thiện data security.

**Tại sao các đáp án khác sai:**
- **A) AWS Directory Service** — Dùng cho managed Microsoft Active Directory, không cho Redis authentication.
- **B) AWS IAM Policy** — IAM policies không directly authenticate Redis commands.
- **D) VPC Security Group** — Security Groups kiểm soát network access (IP/port), không phải application-level password.

---

### Câu 38: Phân tích 500TB dữ liệu structured + unstructured với SQL

**Tình huống:** 500TB+ data cần phân tích với SQL BI tools. Gồm structured data và unstructured data nhỏ trên S3.

**Đáp án đúng: D) Amazon Redshift + Amazon Redshift Spectrum**

> **Lý do:** Amazon Redshift là enterprise-level, petabyte scale data warehouse. Redshift Spectrum cho phép query và retrieve cả structured lẫn semi-structured data từ S3 mà không cần load vào Redshift tables. Hỗ trợ standard SQL BI tools.

**Tại sao các đáp án khác sai:**
- **A) RDS MariaDB + Athena** — RDS không scale tốt cho 500TB. Athena cho S3 nhưng không phải data warehouse solution.
- **B) DynamoDB + DAX** — DynamoDB không phải SQL database, không phù hợp cho BI analytics.
- **C) ElastiCache Redis** — Là in-memory cache, không phải analytics platform.

---

### Câu 39: API Gateway + key-value + 0-800+ req/s, 1GB data, growth unknown

**Tình huống:** New service dùng API Gateway frontend. Cần persist data với key-value requests. ~1GB data ban đầu, growth unknown. 0 đến 800+ req/s.

**Đáp án đúng: B) AWS Lambda + C) Amazon DynamoDB**

> **Lý do:** Lambda scale concurrent executions tự động để đáp ứng demand (từ 0 đến hàng nghìn). DynamoDB được thiết kế cho key-value storage, serverless, dễ scale. Cả hai phù hợp với traffic từ 0 đến 800+ req/s và data growth không xác định.

**Tại sao các đáp án khác sai:**
- **A) AWS Fargate** — Container orchestration, không phải serverless function. Cần cấu hình nhiều hơn.
- **D) EC2 Auto Scaling** — Cần cấu hình, có cold start time, không tối ưu cho variable traffic.
- **E) Amazon RDS** — Relational database, không phải key-value. Khó scale tự động cho traffic biến động lớn.

---

### Câu 40: RDS Read Replica với HA cho PostgreSQL Multi-AZ

**Tình huống:** RDS PostgreSQL đã cấu hình Multi-AZ. Cần scale read performance và HA. Cost-effective nhất.

**Đáp án đúng: A) Create read replica as Multi-AZ DB instance**

> **Lý do:** Có thể tạo read replica dạng Multi-AZ DB instance. RDS tạo standby của replica ở AZ khác để failover. Điều này độc lập với việc source database có phải Multi-AZ hay không. Đây là cách tốt nhất vừa scale reads vừa có HA.

**Tại sao các đáp án khác sai:**
- **B) Read replica ở AZ khác** — Chỉ có 1 instance, không có HA cho read replica.
- **C) Read replica dùng ElastiCache** — ElastiCache không tạo RDS read replica, đây là separate cache layer.
- **D) Read replica cùng AZ với master** — Không có HA, và nếu AZ fail thì cả master lẫn replica đều mất.

---

### Câu 41: RDS Read Replica cần encrypt - master không encrypt

**Tình huống:** Deploy RDS Read Replica ở separate Region. Master database không encrypt nhưng data ở Region mới phải encrypt.

**Đáp án đúng: D) Encrypt snapshot từ master -> tạo encrypted master mới -> tạo encrypted cross-region Read Replica**

> **Lý do:** Không thể tạo encrypted Read Replica từ unencrypted master. Không thể enable encryption sau khi launch master. Do đó phải: (1) Snapshot master, (2) encrypt snapshot, (3) tạo new encrypted master từ snapshot, (4) tạo encrypted cross-region Read Replica từ encrypted master.

**Tại sao các đáp án khác sai:**
- **A) Enable KMS khi tạo cross-region Read Replica** — Không thể tạo encrypted Read Replica từ unencrypted master.
- **B) Encrypt snapshot -> cross-region Read Replica từ snapshot** — Không thể tạo Read Replica trực tiếp từ snapshot.
- **C) Enable encryption trên master** — Không thể enable encryption trên existing RDS instance sau khi tạo.

---

### Câu 42: Web application weather updates - resilient to sporadic traffic spikes

**Tình huống:** Web app thời tiết trên EC2 Multi-AZ ASG sau ALB với Aurora database. Cần resilient hơn với sporadic traffic spikes.

**Đáp án đúng: B) Aurora Replicas + E) CloudFront distribution trước ALB**

> **Lý do:** Aurora Read Replicas phục vụ read traffic, giảm tải cho main database. CloudFront distribution trước ALB cache content, cải thiện performance và giảm tải cho backend khi traffic tăng đột biến.

**Tại sao các đáp án khác sai:**
- **A) AWS WAF trước ALB** — WAF bảo vệ security, không cải thiện performance cho traffic spikes.
- **C) AWS Transit Gateway** — Dùng cho network connectivity giữa VPCs/accounts, không liên quan.
- **D) AWS Global Accelerator** — Tốt cho global routing, nhưng không giải quyết database bottleneck.

---

## AWS Networking & Content Delivery

> **Điểm cần nhớ:**
> - **Direct Connect + VPN BGP** là backup cost-effective nhất cho Direct Connect (VPN active khi DX down)
> - **Transit Gateway** để connect nhiều VPCs với Direct Connect gateway trong cùng Region
> - **Route 53 Geolocation** cho distribution rights (chặn/cho phép theo quốc gia); **Geoproximity** cho routing theo vị trí resource
> - **CloudFront geo restriction** là cách EASIEST để block/allow countries
> - **AWS Global Accelerator** dùng static anycast IPs, có thể migrate IPs có sẵn; tốt cho multi-Region endpoints
> - **AWS AppSync** là managed GraphQL service serverless
> - **AWS Private 5G** để build private cellular network

---

### Câu 43: Direct Connect backup - low-cost, short-term

**Tình huống:** Cần giải pháp backup low-cost, short-term cho AWS Direct Connect connection.

**Đáp án đúng: B) IPSec VPN connection với cùng BGP prefix**

> **Lý do:** Với option này, cả Direct Connect và IPSec VPN đều active và advertised qua BGP. Direct Connect luôn được ưu tiên (lower BGP preference cho VPN). Khi DX không available, VPN tự động takeover. Đây là giải pháp rẻ nhất và ngắn hạn nhất.

**Tại sao các đáp án khác sai:**
- **A) Second Direct Connect** — Đắt nhất, thời gian provision dài (thường > 1 tháng).
- **C) Transit Gateway + VPN backup** — Thêm Transit Gateway tăng chi phí và phức tạp.
- **D) IPSec VPN over Direct Connect link** — Đây là MACsec encryption over DX, không phải backup solution.

---

### Câu 44: 3 VPCs, 2 Direct Connect, chia sẻ kết nối

**Tình huống:** 3 VPCs trong cùng Region. 2 Direct Connect connections đến 2 offices. Muốn chia sẻ với cả 3 VPCs. Đã tạo DX gateway.

**Đáp án đúng: A) Associate Direct Connect gateway với Transit Gateway**

> **Lý do:** Transit Gateway cho phép quản lý single connection cho nhiều VPCs hoặc VPNs trong cùng Region bằng cách associate Direct Connect gateway với Transit Gateway.

**Tại sao các đáp án khác sai:**
- **B) Associate DX gateway với virtual private gateway trong mỗi VPC** — VPC peering không cần thiết; cách này không scale tốt.
- **C) VPC peering + route entries** — VPC peering không transitive, phức tạp với 3+ VPCs.
- **D) Transit virtual interface đến mỗi VPC** — Không đúng cấu hình; transit VIF connect DX gateway với Transit Gateway.

---

### Câu 45: Global Accelerator - giữ 2 IPs sẵn có, route đến endpoint gần nhất

**Tình huống:** Ứng dụng chạy ở nhiều Regions sau NLBs. Dùng 2 public IPs từ /24 address ranges và không muốn thay đổi. Users được route đến endpoint gần nhất.

**Đáp án đúng: B) Create AWS Global Accelerator + attach endpoints mỗi Region + D) Migrate cả 2 IPs vào Global Accelerator**

> **Lý do:** AWS Global Accelerator dùng static IPs làm fixed entry points. Có thể migrate tới 2 /24 IPv4 address ranges và chọn /32 IPs cụ thể khi tạo accelerator. Endpoints ở nhiều Regions giúp route users đến endpoint gần nhất.

**Tại sao các đáp án khác sai:**
- **A) Route 53 geolocation routing** — Không hỗ trợ giữ nguyên 2 IPs hiện tại.
- **C) Gán new static anycast IPs** — Bài toán yêu cầu không thay đổi IPs.
- **E) PTR records** — DNS PTR records là reverse DNS, không giải quyết routing requirements.

---

### Câu 46: Block access cho specific countries - EASIEST method

**Tình huống:** EC2 fleet sau ALB trong private subnet. Cần block access cho specific countries do copyright restrictions.

**Đáp án đúng: C) Amazon CloudFront geo restriction**

> **Lý do:** CloudFront có tính năng geo restriction (geographic restrictions) cho phép block users từ specific countries. Đây là cách EASIEST - chỉ cần enable tính năng trên CloudFront distribution.

**Tại sao các đáp án khác sai:**
- **A) Modify ALB security group** — Security groups không hiểu geographic location của IPs.
- **B) Modify EC2 security groups** — Tương tự, security groups không filter theo country.
- **D) Network ACL với IP ranges** — Phải manually maintain danh sách IP ranges theo country, rất khó và không hiệu quả.

---

### Câu 47: Geolocation routing cho distribution rights

**Tình huống:** EC2 sau ALB ở nhiều Regions. Distribution rights yêu cầu users ở different geographies phải được served từ specific regions.

**Đáp án đúng: A) Route 53 geolocation routing policy**

> **Lý do:** Geolocation routing cho phép chọn resources serve traffic dựa trên geographic location của users. Có thể dùng geolocation routing để hạn chế distribution của content chỉ đến locations có distribution rights.

**Tại sao các đáp án khác sai:**
- **B) Geoproximity routing** — Route traffic dựa trên vị trí resources, không phải để enforce distribution rights theo địa lý.
- **C) CloudFront + WAF** — WAF bảo vệ web exploits, không hỗ trợ directing users đến different content theo geography.
- **D) ALB multi-Region routing** — Không có tính năng multi-Region routing trên ALB.

---

### Câu 48: Static website S3 - large views globally

**Tình huống:** Tổ chức chia sẻ updates trên static webpages từ S3. Nhiều lượt xem toàn cầu. Cần efficient solution.

**Đáp án đúng: D) Amazon CloudFront với S3 bucket làm origin**

> **Lý do:** CloudFront cache files ở edge locations trên toàn thế giới, cải thiện performance cho users toàn cầu bằng cách serve content từ location gần nhất.

**Tại sao các đáp án khác sai:**
- **A) Presigned URLs** — Dùng để restrict access, không cải thiện performance cho large views.
- **B) Cross-Region replication** — Không cung cấp mechanism để direct users đến copy gần nhất.
- **C) Route 53 geoproximity** — Không kèm giải pháp lưu nhiều bản copies ở các geographic locations.

---

### Câu 49: CloudFront Functions - dynamic URL routing

**Tình huống:** CloudFront distribution trước web server global. Cần route user đến URL mới theo vị trí bằng script, mỗi request. Cần extremely low latency và low cost.

**Đáp án đúng: B) CloudFront Functions tại Edge Location**

> **Lý do:** CloudFront Functions chạy lightweight JavaScript tại edge locations với latency cực thấp. Chi phí khoảng 1/6 Lambda@Edge. Phù hợp cho lightweight manipulation như URL routing/rewriting.

**Tại sao các đáp án khác sai:** (xem Câu 22 - câu hỏi tương đương)

---

### Câu 50: Restrict CloudFront - users không bypass qua ELB

**Tình huống:** EC2 sau ELB, content qua CloudFront. Cần ngăn users bypass CloudFront và truy cập thẳng qua ELB.

**Đáp án đúng: D) VPC Security Group cho ELB + Lambda tự động update CloudFront IP ranges**

> **Lý do:** Cách duy nhất là dùng Security Group cho ELB chỉ allow internal service IP ranges của CloudFront. Vì IPs này thay đổi theo thời gian, dùng Lambda để tự động update khi AWS issue SNS topic update khi addresses thay đổi.

**Tại sao các đáp án khác sai:**
- **A) Origin Access Identity (OAI)** — OAI restrict access đến S3, không restrict ELB.
- **B) Signed URLs/cookies** — Limit access đến files nhưng không ngăn bypass CloudFront để access ELB trực tiếp.
- **C) Network ACL** — Không recommended, và không tự động update CloudFront IPs.

---

### Câu 51: AWS Private 5G

**Tình huống:** Telecom company cần build private cellular network với sự hỗ trợ của AWS.

**Đáp án đúng: C) AWS Private 5G**

> **Lý do:** AWS Private 5G là managed service giúp dễ dàng deploy, operate, và scale private cellular network của riêng bạn, với hardware và software do AWS cung cấp.

**Tại sao các đáp án khác sai:**
- **A) AWS Wavelength** — Đưa AWS compute và storage đến 5G networks của carriers, không phải để build private cellular network.
- **B) AWS Outposts** — Đưa AWS infrastructure on-premises, không phải cellular network.
- **D) AWS CloudHSM** — Hardware Security Module cho cryptographic operations.

---

### Câu 52: AWS AppSync cho GraphQL API

**Tình huống:** Serverless microservices web application cần GraphQL API làm single entry point.

**Đáp án đúng: C) AWS AppSync**

> **Lý do:** AWS AppSync là serverless GraphQL và Pub/Sub API service, đơn giản hóa xây dựng modern web và mobile applications.

**Tại sao các đáp án khác sai:**
- **A) API Gateway** — Hỗ trợ REST và HTTP APIs, không native GraphQL.
- **B) Amazon Athena** — Query service cho S3, không phải API gateway.
- **D) AWS Lambda** — Function compute, cần kết hợp với API Gateway/AppSync để tạo API endpoint.

---

### Câu 53: IP restrictions cho CloudFront + S3 origin

**Tình huống:** Website trên EC2 với IP restrictions. Migrate static content lên S3 làm CloudFront origin. Cần giữ nguyên IP restrictions.

**Đáp án đúng: A) OAI + bucket policy chỉ OAI đọc được + D) AWS WAF web ACL với IP restrictions gắn vào CloudFront**

> **Lý do:** OAI ngăn users bypass CloudFront để access S3 trực tiếp. Bucket policy chỉ cho OAI đọc. WAF web ACL với IP restrictions gắn vào CloudFront distribution để control access ở CloudFront layer.

**Tại sao các đáp án khác sai:**
- **B) OAI + presigned URLs cho OAI** — Presigned URLs không thể limit access đến OAI.
- **C) WAF ACL gắn vào S3 bucket** — Web ACL phải gắn vào CloudFront, không phải S3.
- **E) Gắn security group vào CloudFront** — Không thể gắn security group vào CloudFront distribution.

---

## AWS Security, Identity, & Compliance

> **Điểm cần nhớ:**
> - **Security Group** reference từ security group khác (không phải IP) khi instances thay đổi liên tục
> - **S3 Access Points** + **SCPs trong AWS Organizations** để quản lý access granular cho nhiều teams
> - **AWS WAF rate-based rules** để chống DDoS; gắn vào ALB
> - **AWS WAF IP match condition** để block specific malicious IPs
> - **OAI (Origin Access Identity)** để protect S3 content qua CloudFront

---

### Câu 54: Database security group - chỉ allow traffic từ application tier

**Tình huống:** Application tier trong Auto Scaling group viết vào RDS MySQL. Cần restrict database tier chỉ nhận traffic từ application tier. Instances launch/terminate liên tục.

**Đáp án đúng: A) Configure database security group chỉ allow traffic từ application security group**

> **Lý do:** Reference một security group khác trong inbound rule của database security group là cách tốt nhất. Khi instances trong application tier được launch/terminate, chúng tự động vào/ra application security group. Database chỉ nhận traffic từ instances thuộc application security group, bất kể IP thay đổi.

**Tại sao các đáp án khác sai:**
- **B) Allow only port 3306** — Không restrict theo source, bất kỳ IP nào cũng có thể kết nối port 3306.
- **C) NACL deny all except 3306** — Không restrict theo source IP cụ thể của application tier.
- **D) NACL allow from application subnet** — Allow toàn bộ subnet, không restrict chỉ application instances.

---

### Câu 55: S3 Access Points cho 20 teams với permissions khác nhau

**Tình huống:** S3 bucket với financial records. 20 teams cần permissions khác nhau. 20 accounts trong AWS Organizations.

**Đáp án đúng: C) S3 Access Points với access policies riêng cho mỗi team + SCPs trong AWS Organizations**

> **Lý do:** S3 Access Points đơn giản hóa data access bằng cách tạo access control policies riêng cho từng access point. SCPs trong Organizations kiểm soát quyền ở account level. Đây là giải pháp đơn giản nhất theo least privilege.

**Tại sao các đáp án khác sai:**
- **A) New Organizations + OU + permissions** — Tạo Organizations mới là không cần thiết khi đã có sẵn.
- **B) Sao chép items sang buckets mới** — Tốn kém chi phí lưu trữ và phức tạp để quản lý.
- **D) IAM Role cho mỗi user** — Quản lý phức tạp với số lượng users lớn.

---

### Câu 56: AWS WAF để chống DDoS trên ALB

**Tình huống:** EC2 sau ALB. Cần improve security posture và minimize DDoS impact.

**Đáp án đúng: A) AWS WAF ACL với rate-based rules gắn vào ALB**

> **Lý do:** Rate-based rule track tốc độ requests cho mỗi originating IP và block IPs có rate vượt quá limit (per 5-minute window). Đây là cách hiệu quả nhất để chặn DDoS attacks tự động.

**Tại sao các đáp án khác sai:**
- **B) Custom Lambda monitors + modifies NACL** — Không có mô tả Lambda monitor traffic như thế nào. NACL có deny rules nhưng không real-time.
- **C) VPC Flow Logs + Athena** — Athena không thể block DDoS attacks, chỉ analyze logs.
- **D) ALB access logs + CloudWatch + Lambda** — Access logs xuất ra S3, không phải CloudWatch. Security groups không support deny rules cho specific IPs.

---

### Câu 57: AWS WAF block malicious IP

**Tình huống:** Website EC2 sau ALB với CloudFront. Đang dùng WAF chống SQL injection. Phát hiện malicious IP cần block.

**Đáp án đúng: B) Modify AWS WAF configuration - thêm IP match condition để block malicious IP**

> **Lý do:** IP match condition (IP set match statement) inspect IP address của web request origin và so với set of IPs/address ranges. Dùng để allow hoặc block web requests dựa trên origin IP.

**Tại sao các đáp án khác sai:**
- **A) Modify NACL trên CloudFront** — CloudFront không có NACL, đây là VPC concept.
- **C) NACL cho EC2 instances** — Cách này kém hiệu quả và phức tạp hơn dùng WAF đang có sẵn.
- **D) Security group cho EC2** — Security groups không support deny rules cho specific IPs từ internet.

---

## AWS Cloud Architecture & Design

> **Điểm cần nhớ:**
> - **Backup and restore**: RPO/RTO cao, chi phí thấp nhất
> - **Pilot light**: Core services replicated, phần còn lại tắt; RTO vài phút đến hàng giờ
> - **Warm standby**: Scaled-down but fully functional; RTO vài phút
> - **Multi-site (Hot)**: Full production ở cả hai site; RTO gần zero, chi phí cao nhất

---

### Câu 58: DR strategy - core services replicated, các service khác tắt

**Tình huống:** Limited set of core services được replicate đến DR site để seamlessly takeover khi disaster. Các service khác tắt.

**Đáp án đúng: B) Pilot light**

> **Lý do:** Pilot light chỉ replicate một phần nhỏ IT infrastructure cho core services. Cloud environment seamlessly takeover khi disaster. Một phần nhỏ infrastructure luôn chạy và sync mutable data, phần còn lại tắt và chỉ dùng khi test.

**Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Không có gì running trước disaster, chỉ restore từ backup. RTO cao nhất.
- **C) Warm standby** — Scaled-down nhưng fully functional system luôn chạy, không chỉ core services.
- **D) Multi-site** — Full production environment chạy ở cả hai sites simultaneously.

---

## AWS Machine Learning

> **Điểm cần nhớ:**
> - **Amazon SageMaker** để build, train, deploy machine learning models (managed service)
> - **AWS Data Exchange** để access third-party datasets
> - **AWS DataSync** là data TRANSFER service, không phải data marketplace

---

### Câu 59: ML application cho weather prediction với third-party data

**Tình huống:** Xây dựng ML application để predict thời tiết dùng telemetry data. Cần managed services và third-party data.

**Đáp án đúng: D) Amazon SageMaker + AWS Data Exchange**

> **Lý do:** Amazon SageMaker cho phép build, train và deploy ML models (managed service). AWS Data Exchange cung cấp access đến third-party datasets (bao gồm telemetry data).

**Tại sao các đáp án khác sai:**
- **A) SageMaker + AWS DataSync** — DataSync là data TRANSFER service (move data between storage), không phải marketplace cho third-party data.
- **B) TensorFlow AMI + DataSync** — TensorFlow AMI không phải managed service. DataSync không đúng purpose.
- **C) TensorFlow AMI + Data Exchange** — TensorFlow AMI không phải managed service, tăng operational overhead.

---

## AWS Management & Governance

> **Điểm cần nhớ:**
> - **AWS Control Tower** tự động setup landing zone dùng best practices blueprints cho identity, federated access, account structure
> - **AWS License Manager** quản lý software licenses từ Microsoft, SAP, Oracle, IBM across AWS và on-premises
> - **AWS Organizations** với SCPs kiểm soát quyền ở account level

---

### Câu 60: Multi-department migration với least privilege per team

**Tình huống:** Tổ chức tài chính nhiều phòng ban muốn migrate lên AWS. Mỗi phòng ban cần AWS account riêng với limited access theo least privilege.

**Đáp án đúng: B) Landing Zone trong AWS Control Tower**

> **Lý do:** AWS Control Tower tự động setup landing zone dùng best practices blueprints cho identity, federated access và account structure. Cho phép department administrators tạo member accounts và networking mới, với AWS power user permissions.

**Tại sao các đáp án khác sai:**
- **A) CloudFormation + IAM roles** — Không cung cấp automated landing zone setup với governance built-in.
- **C) AWS Organizations + SCPs + CloudFormation** — Không có automated onboarding và guardrails như Control Tower.
- **D) Landing Zone trong AWS Organizations** — Landing Zone là tính năng của Control Tower, không phải Organizations.

---

### Câu 61: Software license management - hybrid cloud

**Tình huống:** Công ty đang shift sang AWS cloud, gặp khó khăn quản lý software licenses. Muốn hybrid (cloud + on-premises).

**Đáp án đúng: C) AWS License Manager**

> **Lý do:** AWS License Manager giúp quản lý software licenses từ các vendors như Microsoft, SAP, Oracle, và IBM across AWS và on-premises environments. Hỗ trợ hybrid cloud setup.

**Tại sao các đáp án khác sai:**
- **A) AWS Secrets Manager** — Lưu trữ secrets/credentials, không phải software license management.
- **B) AWS KMS** — Key Management Service cho encryption keys, không phải software licenses.
- **D) S3 với governance lock** — S3 Object Lock bảo vệ data, không phải license management platform.

---

## AWS Migration & Transfer

> **Điểm cần nhớ:**
> - **SCT + Snowball Edge + DMS** để migrate large databases khi limited bandwidth: SCT extract -> Snowball -> S3 -> DMS migrate
> - **Snowball** khi data quá lớn cho internet; kết hợp **VPN** cho kết nối ngắn hạn trong khi chờ Direct Connect (thường > 1 tháng)
> - **AWS DataSync** cho SMB/NFS on-premises to S3/EFS qua network; **Snowball** khi offline
> - **AWS Organizations console** để migrate accounts giữa Organizations (không cần tạo account mới)

---

### Câu 62: Migrate 50TB MongoDB - bandwidth hạn chế

**Tình huống:** MongoDB 50TB cần migrate lên DynamoDB trong vài tuần. Database quá lớn cho internet bandwidth.

**Đáp án đúng: B) SCT extract + AWS Snowball Edge + DMS migrate**

> **Lý do:** AWS DMS có thể dùng Snowball Edge và S3 để migrate large databases nhanh hơn. Quy trình: (1) SCT extract data locally load vào Snowball Edge, (2) Ship Snowball về AWS, (3) Snowball tự động load data vào S3, (4) DMS migrate từ S3 đến DynamoDB target.

**Tại sao các đáp án khác sai:**
- **A) Direct Connect** — Lead times thường > 1 tháng, không kịp timeframe "vài tuần".
- **C) Enable compression + DMS** — Bandwidth vẫn là bottleneck ngay cả với compression.
- **D) DMS extract to Snowball** — SCT (Schema Conversion Tool) phải thực hiện extraction, không phải DMS.

---

### Câu 63: 50TB data migration + secure private connection trong 1 tháng

**Tình huống:** Công ty cần migrate 50TB data lên AWS trong 1 tháng. Cần secure, reliable, private connection.

**Đáp án đúng: B) Snowball để migrate data + VPN ngay + order Direct Connect sau**

> **Lý do:** Direct Connect cung cấp kết nối secure, reliable, private nhưng thời gian setup thường > 1 tháng. Dùng Snowball để migrate 50TB nhanh trong 1 tháng. Dùng VPN ngay để có secure private access trong khi chờ Direct Connect.

**Tại sao các đáp án khác sai:**
- **A) Direct Connect ngay** — Lead time thường > 1 tháng, không kịp.
- **C) VPN gateway migrate data** — VPN bandwidth không đủ để migrate 50TB trong 1 tháng reliably.
- **D) VPN CloudHub** — CloudHub là hub-spoke VPN topology cho multiple sites, không phải data migration solution.

---

### Câu 64: Windows SMB data - migrate lên S3 qua Direct Connect

**Tình huống:** Large amount of Windows SMB file share data on-premises. Muốn move vào S3, automate migration qua Direct Connect.

**Đáp án đúng: D) AWS DataSync**

> **Lý do:** AWS DataSync move large amounts of data online giữa on-premises storage và S3. Hỗ trợ SMB file servers làm source. Tự động hóa scripting copy jobs, scheduling, monitoring, validation và tối ưu network.

**Tại sao các đáp án khác sai:**
- **A) AWS Database Migration Service** — DMS dùng cho migrating databases, không phải file shares.
- **B) AWS CloudFormation** — Infrastructure as Code tool, không phải data migration tool.
- **C) AWS Snowball** — Hardware device cho offline migration, không automate migration over Direct Connect.

---

### Câu 65: Di chuyển AWS account sang AWS Organization khác

**Tình huống:** Công ty divest một business unit, cần move AWS account đó sang AWS Organization khác.

**Đáp án đúng: D) Migrate account dùng AWS Organizations console**

> **Lý do:** Accounts có thể migrate giữa organizations. Cần root hoặc IAM access đến cả member và master accounts. Resources vẫn dưới control của migrated account.

**Tại sao các đáp án khác sai:**
- **A) Tạo new account + migrate resources** — Không cần tạo account mới, có thể migrate account hiện tại trực tiếp.
- **B) Tạo new account + AWS Resource Access Manager** — Không cần, có thể migrate trực tiếp.
- **C) Migrate qua AWS CloudFormation** — CloudFormation không cần thiết cho việc này. Dùng Organizations API, CLI, hoặc console.

---

## Bảng Tóm Tắt Nhanh

### So sánh S3 Storage Classes

| Storage Class | Use Case | Availability | Min Duration | Retrieval Fee |
|---|---|---|---|---|
| S3 Standard | Dữ liệu ngắn hạn / không biết access | 99.99% | Không | Không |
| S3 Standard-IA | Ít truy cập nhưng cần ngay | 99.9% | 30 ngày | Có |
| S3 One Zone-IA | Ít truy cập, tolerate loss | 99.5% | 30 ngày | Có |
| S3 Intelligent-Tiering | Access pattern không biết | 99.9% | Không | Không (monitoring fee) |
| S3 Glacier Instant | Archives, retrieval milliseconds | 99.9% | 90 ngày | Có |
| S3 Glacier Flexible | Archives, retrieval 1-5 min (Expedited) | 99.99% | 90 ngày | Có |
| S3 Glacier Deep Archive | Long-term, retrieval 12+ giờ | 99.99% | 180 ngày | Có |

---

### So sánh các Message/Streaming Services

| Service | Protocol | Ordering | Use Case |
|---|---|---|---|
| Amazon SQS Standard | Proprietary | Best-effort | Decoupling, async processing |
| Amazon SQS FIFO | Proprietary | Guaranteed | Ordered processing, 3000 msg/s with batching |
| Amazon SNS | Proprietary | Không | Pub/Sub, fan-out, trigger Lambda |
| Amazon MQ | MQTT, AMQP, STOMP, JMS | Depends | Migrate existing message broker (no rewrite) |
| Kinesis Data Streams | AWS | Per shard/partition | Real-time streaming, ordered per partition key |
| Kinesis Firehose | AWS | N/A | Load streaming data to S3/Redshift/Elasticsearch |

---

### So sánh DR Strategies (chi phí tăng dần, RTO giảm dần)

| Strategy | Mô tả | RTO | Chi phí |
|---|---|---|---|
| Backup & Restore | Chỉ backup data, restore khi cần | Hàng giờ | Thấp nhất |
| Pilot Light | Core services running, phần còn lại tắt | Phút - vài giờ | Thấp |
| Warm Standby | Scaled-down fully functional system | Phút | Trung bình |
| Multi-Site/Hot | Full production ở cả hai sites | Gần zero | Cao nhất |

---

### So sánh Network Adapters cho EC2

| Adapter | Use Case | Key Feature |
|---|---|---|
| ENI (Elastic Network Interface) | General purpose networking | Basic adapter |
| ENA (Elastic Network Adapter) | Enhanced Networking | High bandwidth, low latency |
| EFA (Elastic Fabric Adapter) | Tightly-coupled HPC, MPI | Bypass OS kernel, ultra-low latency |
| Elastic IP | Static public IP | Không phải network adapter |

---

### So sánh EC2 Pricing Models

| Pricing Model | Best For | Can be Interrupted? | Commitment |
|---|---|---|---|
| On-Demand | Short-term, unpredictable | Không | Không |
| Reserved (Standard) | 24/7 workloads, 1-3 năm | Không | 1 hoặc 3 năm |
| Capacity Reservations | Ensure capacity, no commitment | Không | Không |
| Savings Plans | Flexible, continuous workloads | Không | 1 hoặc 3 năm |
| Spot | Fault-tolerant, flexible timing | Có (2 min notice) | Không |
| Dedicated Host | Licensing per-socket/per-core | Không | On-Demand hoặc 1-3 năm |

---

### So sánh VPC Endpoints

| Loại | Services | Mechanism | Chi phí |
|---|---|---|---|
| Gateway Endpoint | S3, DynamoDB | Route table entry | Miễn phí |
| Interface Endpoint (PrivateLink) | Hầu hết AWS services | ENI với private IP | Có phí |

---

### So sánh AWS Storage Gateway Modes

| Gateway Type | Protocol | Replaces | Use Case |
|---|---|---|---|
| File Gateway | NFS, SMB | NFS/SMB file shares | File storage với local cache |
| Volume Gateway (Stored) | iSCSI | Block storage | Primary data on-premises, backup S3 |
| Volume Gateway (Cached) | iSCSI | Block storage | Primary data on S3, cache on-premises |
| Tape Gateway | iSCSI VTL | Physical tape library | Backup to S3/Glacier |

---

### So sánh Migration Services

| Service | Use Case | Network/Offline |
|---|---|---|
| AWS DataSync | NFS/SMB/S3/EFS sync | Network (online) |
| AWS DMS | Database migration | Network |
| AWS SCT | Schema conversion + extract for Snowball | Local |
| AWS Snowball | Large data, limited bandwidth | Offline (ship device) |
| AWS Snowball Edge | Large data + compute at edge | Offline |
| AWS Snowmobile | Petabyte-scale migration | Offline (truck) |

---

### So sánh Route 53 Routing Policies

| Policy | Use Case |
|---|---|
| Simple | Single resource, no health checks |
| Weighted | A/B testing, gradual migration |
| Latency | Route to lowest latency region |
| Failover | Active-passive DR |
| Geolocation | Route based on user location / distribution rights |
| Geoproximity | Route based on resource location, bias adjustment |
| Multivalue Answer | Simple load balancing with health checks |
| IP-based | Route based on client IP CIDR |
