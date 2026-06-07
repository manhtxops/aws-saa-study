# AWS SAA - Đề 5: Study Guide theo Chủ Đề

---

## AWS Database

> **Điểm cần nhớ:**
> - IAM Database Authentication cho RDS MySQL sử dụng AWSAuthenticationPlugin - cung cấp thông tin xác thực ngắn hạn
> - Không thể mã hóa trực tiếp một RDS instance đang chạy - phải dùng snapshot để chuyển đổi
> - ElastiCache Memcached hỗ trợ multi-thread, multi-core; Redis hỗ trợ persistence và replication
> - Aurora Serverless tự động scale up/down compute capacity
> - Aurora Replicas (tối đa 15) dùng chung storage với primary - lý tưởng để offload read/reporting workloads
> - Không thể tạo encrypted read replica từ unencrypted instance

---

### Câu 1: Bảo mật truy cập RDS MySQL với thông tin xác thực ngắn hạn

**Tình huống:** Solutions Architect quản lý nhiều RDS MySQL databases và muốn cho phép user truy cập bảo mật với short-lived credentials.

**Tình huống:** Solutions Architect muốn bật xác thực bảo mật cho RDS MySQL dùng IAM với thông tin đăng nhập ngắn hạn.

**Đáp án đúng: C) Create the MySQL user accounts to use the AWSAuthenticationPlugin with IAM**

> **Lý do:** AWS cung cấp plugin `AWSAuthenticationPlugin` cho MySQL hoạt động seamlessly với IAM. Bạn tạo MySQL user với câu lệnh `CREATE USER jane_doe IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS'`. Phương thức này sử dụng IAM để tạo token ngắn hạn (thay vì mật khẩu tĩnh), đáp ứng yêu cầu short-lived credentials.

**Tại sao các đáp án khác sai:**
- **A) Configure the MySQL databases to use the AWS Security Token Service (STS)** — Không thể cấu hình MySQL trực tiếp dùng AWS STS.
- **B) Configure the application to use the AUTH command to send a unique password** — Lệnh AUTH dùng cho Redis, không phải RDS MySQL.
- **D) Configure the MySQL databases to use AWS KMS data encryption keys** — KMS dùng để mã hóa dữ liệu, không phải quản lý thông tin xác thực kết nối.

---

### Câu 9: In-memory caching layer hỗ trợ multi-thread

**Tình huống:** Database layer của web application on-premises dùng multi-threaded, in-memory caching layer để cải thiện hiệu suất cho repeated queries. Cần tìm dịch vụ thay thế phù hợp.

**Đáp án đúng: C) Amazon ElastiCache Memcached**

> **Lý do:** ElastiCache với engine Memcached là in-memory database hỗ trợ multiple CPU cores và threads, cũng như large nodes - phù hợp hoàn hảo với yêu cầu multi-threaded caching layer.

**Tại sao các đáp án khác sai:**
- **A) Amazon ElastiCache Redis** — Redis engine không hỗ trợ multiple CPU cores hoặc threads.
- **B) Amazon DynamoDB DAX** — DAX chỉ dùng để cache cho DynamoDB, không phải general-purpose database cache.
- **D) Amazon RDS MySQL** — Đây không phải in-memory database để làm caching layer.

---

### Câu 14: Tối ưu hóa ứng dụng web containerized và database

**Tình huống:** Công ty luật vừa chuyển web application containerized lên AWS, chạy trên EC2 và kết nối PostgreSQL trên EC2 riêng. Muốn tối ưu operational efficiency và performance. (Chọn HAI)

**Đáp án đúng: A) Migrate the PostgreSQL database to Amazon Aurora và E) Migrate the web application to be hosted on AWS Fargate with Amazon ECS**

> **Lý do:** Aurora là fully managed relational database tương thích với PostgreSQL, cung cấp throughput cao hơn đến 3 lần so với PostgreSQL thông thường. ECS Fargate là serverless container orchestration, giảm đáng kể operational overhead so với tự quản lý container platform trên EC2.

**Tại sao các đáp án khác sai:**
- **B) Migrate the web application to the same Amazon EC2 instances as the database** — Có thể giảm chi phí nhưng không mang lại lợi ích hiệu suất hay operational.
- **C) Set up an Amazon CloudFront distribution for the web application content** — CloudFront cải thiện latency nhưng không giảm operational overhead hay performance của solution.
- **D) Set up Amazon ElastiCache between the web application and the PostgreSQL database** — Caching chỉ có ích khi có hot data, không giảm operational overhead.

---

### Câu 21: Visualization và reporting cho data lake

**Tình huống:** Công ty analytics có data lake gồm S3 và RDS PostgreSQL. Cần giải pháp visualization với full access cho management và limited access cho người dùng còn lại.

**Đáp án đúng: B) Create an analysis in Amazon QuickSight. Connect all the data sources and create new datasets. Publish dashboards to visualize the data. Share the dashboards with the appropriate users and groups.**

> **Lý do:** Amazon QuickSight là dịch vụ phù hợp nhất cho data visualization. QuickSight hỗ trợ kết nối cả S3 (qua Athena) và RDS PostgreSQL. Tính năng chia sẻ dashboard theo users và groups cho phép kiểm soát truy cập chi tiết - management nhận full access, nhân viên còn lại nhận limited access.

**Tại sao các đáp án khác sai:**
- **A) Share the dashboards with the appropriate IAM roles** — QuickSight chia sẻ theo users/groups trong QuickSight account, không phải IAM roles.
- **C) Create an AWS Glue ETL job to produce reports. Publish to S3 with bucket policies** — Không có khả năng visualization, S3-based reports không phù hợp cho dashboards.
- **D) Use Athena Federated Query. Generate reports with Athena. Publish to S3** — Athena thiếu khả năng visualization và S3 reports không phù hợp với yêu cầu access control theo role.

---

### Câu 28: Cải thiện hiệu suất DynamoDB-backed web application

**Tình huống:** Công ty tài chính có web application 3-tier với EC2 sau ALB kết nối DynamoDB. Khách hàng phàn nàn về tốc độ tải chậm. Cần cải thiện mà không thay đổi core architecture. (Chọn HAI)

**Đáp án đúng: C) Create a CloudFront distribution and place it in front of the Application Load Balancer và D) Set up an Amazon DynamoDB Accelerator (DAX) cluster in front of the DynamoDB table**

> **Lý do:** CloudFront cache content tại các edge locations toàn cầu, giảm latency cho người dùng cuối. DAX là in-memory cache tích hợp sẵn cho DynamoDB, giảm read latency xuống microseconds. Cả hai giải pháp đều không yêu cầu rearchitect core application.

**Tại sao các đáp án khác sai:**
- **A) Migrate the DynamoDB database to Amazon Aurora** — Chuyển từ NoSQL sang SQL đòi hỏi thay đổi code và architecture đáng kể.
- **B) Migrate the entire application stack to AWS Elastic Beanstalk** — Yêu cầu rearchitect toàn bộ, không phù hợp với constraint "không thay đổi core components".
- **E) Migrate the web application to AWS Fargate** — EC2 hiện tại không dùng container, thay đổi sẽ yêu cầu architectural changes.

---

### Câu 43: Migrating MySQL database với high availability và reporting offload

**Tình huống:** Công ty có MySQL on-premises muốn migrate lên AWS để đạt high availability, cải thiện performance và offload reporting workloads từ primary database.

**Đáp án đúng: C) Use Amazon Aurora with MySQL compatibility. Direct the reporting functions to use one of the Aurora Replicas.**

> **Lý do:** Aurora MySQL tự động phân phối data qua nhiều AZs và cung cấp tối đa 15 Aurora Replicas dùng chung underlying storage với primary. Routing reporting functions sang Aurora Replica là cách hiệu quả nhất để offload reporting workloads mà không ảnh hưởng primary.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon RDS with MySQL in a Single-AZ deployment with read replica** — Single-AZ không cung cấp high availability như Aurora.
- **B) Use AWS DMS to create Aurora DB cluster in multiple Regions** — Quá phức tạp, không cần thiết cho requirements.
- **D) Use Amazon EC2 instances to deploy a self-managed MySQL** — Tăng operational overhead đáng kể, phải tự quản lý backup, patching, HA.

---

### Câu 44: DR cho PostgreSQL on-premises với RPO < 1 phút

**Tình huống:** Công ty tài chính muốn dùng AWS Cloud cho DR của ứng dụng PostgreSQL on-premises (VM). RPO < 1 phút, RTO trong 2 giờ, chi phí tối thiểu.

**Đáp án đúng: B) Set up a warm standby Amazon RDS for PostgreSQL database on AWS. Configure AWS Database Migration Service (AWS DMS) to use change data capture (CDC).**

> **Lý do:** Warm standby RDS PostgreSQL kết hợp với DMS CDC (Change Data Capture) cung cấp near-real-time replication từ on-premises tới AWS. Trong DR scenario, standby instance có thể được promote nhanh chóng để đáp ứng RTO 2 giờ, và CDC replication liên tục đảm bảo RPO < 1 phút.

**Tại sao các đáp án khác sai:**
- **A) Configure an active-active multi-site setup with third-party HA** — Đắt hơn và phức tạp hơn.
- **C) Use AWS Elastic Disaster Recovery with continuous replication** — Pilot light là approach phù hợp hơn cho DR, nhưng RDS + DMS hiệu quả hơn cho database-specific requirements.
- **D) Utilize third-party backup software with daily backups to S3** — Daily backups sẽ có data loss đến 24 giờ, vi phạm RPO < 1 phút.

---

### Câu 46: Scale MySQL databases tự động với minimal operations

**Tình huống:** Công ty tự quản lý MySQL trên EC2, muốn có khả năng thêm/bớt compute capacity và cải thiện performance, scaling, durability với ít effort nhất.

**Đáp án đúng: A) Migrate the databases to Amazon Aurora Serverless (Aurora MySQL)**

> **Lý do:** Aurora Serverless cung cấp automatic scaling, tự động thêm hoặc bớt database capacity dựa trên nhu cầu. Aurora có built-in security, continuous backups, và up to 15 read replicas. Aurora Serverless eliminates the need to provision và manage servers.

**Tại sao các đáp án khác sai:**
- **B) Migrate the databases to Amazon Aurora Serverless (Aurora PostgreSQL)** — Sẽ phải thay đổi database schema để tương thích PostgreSQL.
- **C) Consolidate the databases into a single MySQL database with larger EC2 instances** — Không cải thiện được scaling và durability.
- **D) Create an EC2 Auto Scaling group for database tier** — Vẫn phải quản lý nhiều thứ, không có lợi ích của Aurora Serverless.

---

### Câu 49: Mã hóa RDS MySQL database đang chạy

**Tình huống:** Application dùng EC2 và RDS MySQL hiện chưa mã hóa. Cần apply encryption cho toàn bộ data (cả mới và cũ).

**Đáp án đúng: C) Take a snapshot of the RDS instance. Create an encrypted copy of the snapshot. Restore the RDS instance from the encrypted snapshot.**

> **Lý do:** Không thể modify trực tiếp một RDS instance chưa mã hóa để bật encryption, và không thể tạo encrypted read replica từ unencrypted instance. Cách duy nhất là: snapshot -> tạo encrypted copy của snapshot -> restore RDS instance từ encrypted snapshot.

**Tại sao các đáp án khác sai:**
- **A) Create an Amazon ElastiCache cluster and encrypt data using the cache nodes** — ElastiCache không thể mã hóa RDS database.
- **B) Enable encryption for the database using the API. Take a full snapshot.** — Không thể bật encryption cho existing database.
- **D) Create an RDS read replica with encryption at rest enabled. Promote the read replica to master.** — Không thể tạo encrypted read replica từ unencrypted instance.

---

### Câu 48: Scale ứng dụng web multi-tier với PostgreSQL và session management

**Tình huống:** Health tech company có web application 3-tier trên EC2 với PostgreSQL trên EC2 instance, xử lý session states. Cần scale cho traffic surge và đảm bảo HA qua 3 AZs.

**Đáp án đúng: A) Migrate the PostgreSQL database to Amazon RDS for PostgreSQL with a Multi-AZ DB instance deployment. Use Amazon ElastiCache for Redis with a replication group to manage session data and cache reads. Migrate the application server to an Auto Scaling group across three Availability Zones.**

> **Lý do:** RDS Multi-AZ cung cấp HA và automatic failover. ElastiCache Redis với replication group lý tưởng cho session data (Redis hỗ trợ persistence, atomic operations, complex data structures). Auto Scaling group đảm bảo đủ instances xử lý traffic.

**Tại sao các đáp án khác sai:**
- **B) Aurora single AZ with Memcached** — Single AZ không đáp ứng HA requirement. Memcached không lý tưởng cho session data vì thiếu persistence.
- **C) DynamoDB with DAX for session data** — DynamoDB không phải drop-in replacement cho relational PostgreSQL.
- **D) Keep PostgreSQL on EC2 with ElastiCache Redis** — PostgreSQL trên EC2 thiếu managed service benefits như auto patching, backups, Multi-AZ failover.

---

## AWS Compute

> **Điểm cần nhớ:**
> - EBS là persistent block storage - dùng cho EC2; instance store là ephemeral
> - Data Lifecycle Manager (DLM) tự động hóa EBS snapshots
> - Auto Scaling target tracking được AWS khuyến nghị hơn step scaling
> - Spot Instances tiết kiệm 70-90% so với On-Demand - dùng cho stateless workloads
> - EKS với private endpoint cần VPC endpoints cho EKS và ECR để nodes join cluster
> - Gateway Load Balancer dùng cho virtual network appliances (firewalls, IDS/IPS)

---

### Câu 4: Persistent block storage với mã hóa và automated backup

**Tình huống:** Application cài trên EC2 cần persistent block storage volume, data phải mã hóa at rest, và phải có automated volume-level backups.

**Đáp án đúng: A) Use an encrypted Amazon EBS volume and use Data Lifecycle Manager to automate snapshots**

> **Lý do:** EBS là block storage persistent cho EC2. EBS hỗ trợ encryption at rest. AWS Data Lifecycle Manager (DLM) cho phép tự động hóa EBS snapshots theo lịch trình - đây chính xác là giải pháp cho volume-level automated backup.

**Tại sao các đáp án khác sai:**
- **B) Use an encrypted Amazon EFS filesystem** — EFS là file-level storage, không phải block storage.
- **C) Use server-side encryption on Amazon S3** — S3 là object-based storage, không phải block-based.
- **D) Use an encrypted Amazon EC2 instance store** — Instance store là non-persistent, data mất khi instance dừng.

---

### Câu 11: Xử lý log files với giải pháp serverless cost-effective

**Tình huống:** Solutions Architect thiết kế application xử lý log files từ S3 (1 GB mỗi file, xử lý ~40 giây). Cần giải pháp tiết kiệm chi phí nhất.

**Đáp án đúng: D) Write the log files to an Amazon S3 bucket. Create an event notification to invoke an AWS Lambda function that will process the files.**

> **Lý do:** S3 event notifications có thể trigger Lambda function khi object được tạo. Lambda là serverless - chỉ tính phí khi chạy, không cần quản lý infrastructure. Đây là giải pháp cost-effective và automated nhất.

**Tại sao các đáp án khác sai:**
- **A) Write the log files to an Amazon EC2 instance with EBS** — Không cost-effective vì phải duy trì EC2 instance.
- **B) Write the log files to an Amazon SQS queue** — SQS có giới hạn message size 256 KB, không phù hợp cho file 1 GB.
- **C) Create an event notification to invoke an Amazon ECS task** — Không thể dùng S3 event notifications để trigger ECS tasks.

---

### Câu 23: Phân tích chi phí EC2 theo instance type

**Tình huống:** Công ty nhận thấy chi phí EC2 tăng do vertical scaling của instance types. Cần tạo đồ thị so sánh 2 tháng gần nhất và phân tích in-depth với LEAST operational overhead.

**Đáp án đúng: B) Use Cost Explorer's granular filtering feature to perform an in-depth analysis of EC2 costs based on instance types.**

> **Lý do:** AWS Cost Explorer có tính năng granular filtering cho phép lọc billing data và vẽ đồ thị theo thời gian, dễ dàng phân tích chi phí theo instance type mà không cần setup thêm infrastructure hay viết code.

**Tại sao các đáp án khác sai:**
- **A) Use AWS Budgets to create a budget report** — Budgets dùng để set alerts khi vượt ngưỡng chi phí, không phải phân tích chi tiết.
- **C) Use graphs from the AWS Billing and Cost Management dashboard** — Dashboard không có granularity cần thiết.
- **D) Use AWS Cost and Usage Reports with QuickSight** — Có thể đạt được kết quả nhưng cần nhiều operational overhead hơn.

---

### Câu 31: Stateless workloads với chi phí tối thiểu trên EKS

**Tình huống:** Công ty tài chính muốn deploy end-of-day processing applications trên EC2 fleet. Applications stateless và có thể re-trigger khi failure. Cần minimize cost và operational overhead.

**Đáp án đúng: B) Use Spot Instances in an Amazon Elastic Kubernetes Service (Amazon EKS) managed node group.**

> **Lý do:** Spot Instances tiết kiệm 70-90% so với On-Demand. Application stateless có thể re-trigger khi bị interrupt - phù hợp với Spot. EKS managed node group cung cấp container orchestration tốt hơn EC2 Auto Scaling group đơn thuần, giảm operational overhead.

**Tại sao các đáp án khác sai:**
- **A) Use Spot Instances in an EC2 Auto Scaling group** — EC2 Auto Scaling ít tính năng orchestration hơn EKS cho containerized workloads.
- **C) Use On-Demand Instances in an EC2 Auto Scaling group** — On-Demand đắt hơn nhiều so với Spot cho workloads có thể chịu được interruption.
- **D) Use On-Demand Instances in an Amazon EKS managed node group** — On-Demand không cost-effective cho end-of-day batch workloads.

---

### Câu 36: EKS private cluster nodes không join được cluster

**Tình huống:** Công ty cấu hình Amazon EKS control plane với private endpoint (public disabled), data plane trong private subnets. Nodes không thể join cluster.

**Đáp án đúng: D) Set up VPC endpoints for Amazon EKS and ECR to enable nodes to communicate with the control plane.**

> **Lý do:** Khi EKS control plane có private access và nodes trong private subnet, cần tạo VPC endpoints cho EKS và ECR để nodes có thể giao tiếp với control plane và pull container images từ ECR qua private network.

**Tại sao các đáp án khác sai:**
- **A) Modify the associated IAM role to include permissions to the AmazonEKSClusterPolicy** — IAM permissions không giải quyết vấn đề network connectivity.
- **B) Establish VPC peering connection for nodes to access the control plane** — VPC peering không phải cách khuyến nghị, tăng operational overhead.
- **C) Move nodes to public subnet** — Vi phạm yêu cầu bảo mật ban đầu.

---

### Câu 45: Gateway Load Balancer cho virtual firewall inspection

**Tình huống:** Công ty luật có web application với virtual firewall appliance trong inspection VPC. Cần integrate để inspect toàn bộ traffic trước khi tới web server với LEAST operational overhead.

**Đáp án đúng: D) Deploy a Gateway Load Balancer in the inspection VPC. Create a Gateway Load Balancer endpoint to receive the incoming packets and forward the packets to the appliance.**

> **Lý do:** Gateway Load Balancer (GWLB) được thiết kế đặc biệt để deploy, scale và quản lý virtual appliances như firewalls, IDS/IPS. GWLB là transparent network gateway kết hợp với load balancing cho virtual appliances.

**Tại sao các đáp án khác sai:**
- **A) Create a Network Load Balancer** — NLB hoạt động ở Layer 4 (TCP/UDP), không dùng cho packet inspection.
- **B) Create an Application Load Balancer** — ALB hoạt động ở Layer 7 (HTTP/HTTPS), không dùng cho packet inspection.
- **C) Deploy a transit gateway** — Transit Gateway dùng để routing và kết nối networks/VPCs, không dùng cho packet inspection.

---

### Câu 47: Auto Scaling slow performance khi bắt đầu ngày làm việc

**Tình huống:** Ứng dụng nội bộ trên EC2 Auto Scaling (scale up 20 instances trong giờ làm việc, scale down 2 qua đêm). Nhân viên phàn nàn chậm khi bắt đầu ngày, tốt vào buổi sáng. Cần giải quyết với chi phí tối thiểu.

**Đáp án đúng: C) Implement a target tracking action triggered at a lower CPU threshold, and decrease the cooldown period.**

> **Lý do:** Target tracking với CPU threshold thấp hơn sẽ bắt đầu scale out sớm hơn trước khi hiệu suất bị ảnh hưởng. Cooldown period ngắn hơn giúp terminate instances không cần thiết nhanh hơn. Đây tiết kiệm chi phí hơn scheduled actions (vốn sẽ luôn chạy 20 instances).

**Tại sao các đáp án khác sai:**
- **A) Implement a scheduled action that sets the desired capacity to 20 before office opens** — Không cost-effective, 20 instances chạy bất kể demand thực tế.
- **B) Implement a step scaling action** — AWS khuyến nghị target tracking thay vì step scaling cho hầu hết use cases.
- **D) Implement a scheduled action that sets min and max to 20** — Không cost-effective, luôn giữ 20 instances.

---

### Câu 55: Tăng resilience ứng dụng web EC2 Linux

**Tình huống:** Web application trên multiple EC2 Linux instances lưu data trên EBS volumes. Cần tăng resilience trong trường hợp failure.

**Đáp án đúng: C) Create an Application Load Balancer with Auto Scaling groups across multiple Availability Zones. Store data on Amazon EFS and mount a target on each instance.**

> **Lý do:** ALB với Auto Scaling group phân phối traffic và tự động thay thế instances khi failure. EFS là shared file system có thể mount trên nhiều EC2 instances từ nhiều AZs đồng thời - đảm bảo data consistency và high availability.

**Tại sao các đáp án khác sai:**
- **A) Launch EC2 instances in each AZ with EBS volumes** — EBS volumes là single point of failure, không chia sẻ được giữa instances.
- **B) Mount an instance store on each EC2 instance** — Instance store là ephemeral (mất khi instance tắt) và không thể share.
- **D) Store data using Amazon S3 One Zone-Infrequent Access** — S3 One Zone-IA có data retrieval charges và không phù hợp cho application files.

---

## AWS Networking & Content Delivery

> **Điểm cần nhớ:**
> - NAT Gateway cần đặt trong public subnet + Internet Gateway gắn vào VPC để private subnet có outbound internet
> - Transit Gateway hỗ trợ transitive routing, chia sẻ qua AWS RAM
> - VPC Peering không hỗ trợ transitive routing
> - Security group không hỗ trợ deny rules và không thể tham chiếu security group từ region khác
> - Virtual Private Gateway (VPG) dùng để thiết lập Site-to-Site VPN nhanh chóng
> - CloudFront signed cookies kiểm soát truy cập cho nhiều files/directories
> - CloudFront geo-restriction dùng deny list để chặn access theo địa lý
> - API Gateway canary release deployment cho phép gradual rollout
> - API Gateway + Lambda là giải pháp serverless tốt nhất để expose Lambda function

---

### Câu 2: Private subnet với outbound internet, không có inbound

**Tình huống:** Application trong private subnet cần outbound internet để download updates. Không muốn expose application với inbound connections.

**Đáp án đúng: D) Create a NAT gateway and attach an internet gateway to the VPC**

> **Lý do:** NAT Gateway trong public subnet cho phép instances trong private subnet có outbound internet. Internet Gateway phải gắn vào VPC để facilitate outbound connections. Instances trong private subnet không thể được reach trực tiếp từ internet nên an toàn với inbound.

**Tại sao các đáp án khác sai:**
- **A) Create a NAT gateway but do not attach an internet gateway** — Internet Gateway bắt buộc để có outbound connections hoạt động.
- **B) Attach an internet gateway to the private subnet** — Internet Gateway gắn vào VPC, không phải subnet.
- **C) Attach an internet gateway to the VPC but do not create a NAT gateway** — Không có NAT gateway, instances trong private subnet không thể download updates.

---

### Câu 3: Migrate API on-premises lên AWS với high availability và scalability

**Tình huống:** Công ty có API chạy trên Linux server on-premises muốn migrate lên AWS. Yêu cầu highly available, scalable và cost-effective.

**Đáp án đúng: C) Migrate the API to Amazon API Gateway and use AWS Lambda as the backend**

> **Lý do:** API Gateway + Lambda là giải pháp fully serverless - đáp ứng cả 3 yêu cầu: high availability (managed service), scalability (tự động scale), cost-effective (pay-per-use). Không cần quản lý servers.

**Tại sao các đáp án khác sai:**
- **A) Migrate to API Gateway and migrate the backend to Amazon EC2** — EC2 backend kém available và cost-effective hơn Lambda.
- **B) Migrate the API server to EC2 instances in Auto Scaling group with ALB** — Khó load balance API, ít cost-effective hơn serverless approach.
- **D) Migrate the API to Amazon CloudFront** — Không thể migrate API lên CloudFront, CloudFront chỉ là CDN.

---

### Câu 5: Transitive routing giữa nhiều AWS accounts và VPCs

**Tình huống:** Công ty có nhiều AWS accounts, mỗi account có nhiều VPCs. Cần thiết lập routing giữa tất cả private subnets. Architecture phải đơn giản và hỗ trợ transitive routing.

**Đáp án đúng: B) Create an AWS Transit Gateway and share it with each account using AWS Resource Access Manager**

> **Lý do:** Transit Gateway hỗ trợ hub-and-spoke topology với transitive routing - đơn giản hóa network topology. AWS Resource Access Manager (RAM) cho phép chia sẻ Transit Gateway với các AWS accounts khác.

**Tại sao các đáp án khác sai:**
- **A) Create a transitive VPC peering connection** — VPC peering không hỗ trợ transitive connections.
- **C) Create an AWS Managed VPN between each VPC** — Phức tạp hơn Transit Gateway nhiều.
- **D) Create a hub-and-spoke topology with AWS App Mesh** — App Mesh dùng cho application-level networking của microservices, không phải network routing.

---

### Câu 27: VPN nhanh chóng cho EC2 communicate với on-premises

**Tình huống:** Application đã migrate lên EC2 nhưng phát hiện dependency cần communicate với on-premises server qua private IP. Cần provision connectivity nhanh chóng.

**Đáp án đúng: B) Configure a Virtual Private Gateway**

> **Lý do:** Virtual Private Gateway (VPG) là thành phần cần thiết để thiết lập AWS Managed Site-to-Site VPN. VPG đặt tại edge của VPC, cho phép kết nối nhanh chóng với on-premises qua private IP.

**Tại sao các đáp án khác sai:**
- **A) Setup an AWS Direct Connect connection** — Direct Connect mất nhiều tuần để provision, không "nhanh chóng".
- **C) Create an Amazon CloudFront distribution** — CloudFront là CDN, không dùng để kết nối private addresses đến on-premises.
- **D) Create an AWS Transit Gateway** — Transit Gateway kết nối VPCs và on-premises qua central hub, phức tạp hơn cần thiết cho use case đơn giản này.

---

### Câu 33: Windows File Server hybrid với Direct Connect

**Tình huống:** Công ty dùng Windows Servers muốn move một số file servers lên cloud, giữ một số on-premises, mounted cùng filesystem. Cần extremely low latency qua private network. Có Direct Connect sẵn.

**Đáp án đúng: C) Install an SMB client on to the on-premises servers and mount an Amazon FSx file system. Mount the same file system to the EC2 instances. Use the existing Direct Connect connection.**

> **Lý do:** Amazon FSx for Windows File Server hỗ trợ SMB protocol - native với Windows. Direct Connect cung cấp low latency private network connection. Cả on-premises servers và EC2 instances đều có thể mount cùng FSx file system.

**Tại sao các đáp án khác sai:**
- **A) Migrate all data to Amazon DynamoDB Local** — DynamoDB là NoSQL database, không phải Windows File Server.
- **B) Use Amazon S3 on Outposts with S3 File Gateway** — S3 dùng Linux-based filesystem, không native với Windows.
- **D) Install an NFS client and mount Amazon EFS** — EFS dùng NFS protocol, chỉ cho Linux clients, không native với Windows.

---

### Câu 40: Inter-region VPC peering với security group rules

**Tình huống:** Công ty logistics có web app ở us-west-2 và database ở eu-central-1 cần communicate securely.

**Đáp án đúng: B) Configure a VPC peering connection. Update the subnet route tables. Create an inbound rule in the eu-central-1 database security group that allows traffic from the us-west-2 application server IP addresses.**

> **Lý do:** VPC peering kết nối hai VPCs cross-region. Quan trọng: security groups không thể tham chiếu security group ID từ region khác - phải dùng IP addresses. Inbound rule cần ở phía database (eu-central-1) cho phép traffic từ application server IPs của us-west-2.

**Tại sao các đáp án khác sai:**
- **A) Create an inbound rule that references the security group ID of application servers in us-west-2** — Không thể tham chiếu security group từ region khác.
- **C) Create an inbound rule in the us-west-2 application security group** — Inbound rule phải ở phía nhận (database), không phải phía gửi.
- **D) Establish a transit gateway and reference security group ID from us-west-2** — Không thể tham chiếu security group từ region khác dù dùng Transit Gateway.

---

### Câu 42: Canary release deployment cho API Gateway

**Tình huống:** Công ty game muốn deploy update lớn cho API Gateway. Cần minimize impact lên existing users với gradual rollout và monitoring.

**Đáp án đúng: A) Use an API Gateway canary release deployment. Initially direct a small percentage of user traffic to the new API version. After API verification, promote the canary stage to the production stage.**

> **Lý do:** API Gateway canary release deployment cho phép route một phần nhỏ traffic đến version mới. Có thể monitor, sau đó tăng dần percentage hoặc rollback nếu có vấn đề. Sau khi verify, promote canary lên production.

**Tại sao các đáp án khác sai:**
- **B) Update the existing API directly and immediately direct all traffic** — Rủi ro cao nếu có bugs ảnh hưởng tất cả users.
- **C) Create a completely new API and redirect half the user traffic** — Không phải gradual rollout, 50% users ngay lập tức exposed.
- **D) Create a new version and use Route 53 to gradually shift DNS queries** — DNS changes có thể mất thời gian propagate, ít efficient hơn canary release.

---

### Câu 50: CloudFront signed cookies cho authenticated access

**Tình huống:** Online education platform dùng CloudFront để distribute course materials từ S3. Chỉ enrolled students được truy cập. Đôi khi cung cấp exclusive resources cho một số students.

**Đáp án đúng: D) Implement CloudFront signed cookies for authenticated students.**

> **Lý do:** CloudFront signed cookies kiểm soát access cho nhiều files/directories cùng lúc. Khi student xác thực thành công, set cookie trong browser. Cookie áp dụng cho tất cả files trong một hay nhiều directories - phù hợp khi cần grant access cho toàn bộ course materials.

**Tại sao các đáp án khác sai:**
- **A) Create and provide S3 pre-signed URLs to authenticated students** — S3 pre-signed URLs chỉ cho individual file access, không efficient cho nhiều files.
- **B) Utilize Amazon S3 object-level encryption** — Encryption bảo vệ data at rest, không kiểm soát ai có thể truy cập.
- **C) Implement CloudFront Field-Level Encryption** — FLE xử lý sensitive information trong POST requests, không dùng để kiểm soát access.

---

### Câu 51: Game platform serverless với user authentication (Chọn BA)

**Tình huống:** Công ty game muốn build cloud-based platform. Player activity unpredictable, có thể idle lâu. Chỉ players đã mua game được login. Cần cost-effective nhất. (Chọn BA)

**Đáp án đúng: A) Lambda + DynamoDB + API Gateway, C) AWS Cognito User Pools, và E) AWS Amplify với CloudFront**

> **Lý do:** Lambda + DynamoDB phù hợp cho unpredictable traffic (pay-per-use, scale-to-zero). Cognito User Pools cung cấp user directory với sign-up/sign-in cho game authentication. AWS Amplify với integrated CloudFront là cách hiệu quả nhất để serve frontend với global distribution.

**Tại sao các đáp án khác sai:**
- **B) ECS behind ALB with RDS** — ECS + RDS là overkill cho unpredictable, possibly idle traffic.
- **D) Use AWS Cognito Identity Pools to handle user authentication** — Identity Pools dùng để grant access to AWS resources, không phải user authentication.
- **F) Use Amazon S3 static web hosting with CloudFront** — Có thể hoạt động nhưng Amplify cung cấp thêm capabilities cho modern web apps và automated deployment.

---

### Câu 53: CloudFront geo-restriction theo region

**Tình huống:** Công ty podcast dùng CloudFront, muốn gradually introduce content theo regions. Listeners ngoài các region đã release không được truy cập.

**Đáp án đúng: A) Implement geographical restrictions on CloudFront content using a deny list and create a custom error message.**

> **Lý do:** CloudFront geo-restriction với deny list cho phép block access từ specific countries/regions. Khi user từ blocked region cố truy cập, họ nhận custom error message. Đây là cách trực tiếp nhất để kiểm soát geographic access.

**Tại sao các đáp án khác sai:**
- **B) Control access with signed URLs and cookies** — Signed URLs/cookies không xét vị trí địa lý của users.
- **C) Encrypt the company's distributed content data** — Mã hóa không kiểm soát geographic access.
- **D) Create a new URL with expiration date-based access policy** — Time-based policy không kiểm soát geographic location.

---

### Câu 58: Expose Lambda function cho third-party webhook

**Tình huống:** Music streaming company cần expose Lambda function để third-party song feed có thể invoke qua webhook với LEAST operational complexity.

**Đáp án đúng: A) Generate an API Gateway endpoint for the Lambda function. Provide the API Gateway endpoint to the third party for the webhook.**

> **Lý do:** API Gateway tạo RESTful API endpoint để expose Lambda function ra internet. Chỉ cần cung cấp API Gateway endpoint URL cho third party là xong - giải pháp đơn giản nhất, không cần thêm infrastructure.

**Tại sao các đáp án khác sai:**
- **B) Deploy a Network Load Balancer to distribute requests to Lambda** — ALB có thể trigger Lambda nhưng NLB thì không. Thêm vào đó, NLB/ALB làm phức tạp hóa solution.
- **C) Create an Amazon SNS topic and link to Lambda. Provide SNS topic ARN** — SNS không expose public-facing endpoint cho third-party webhooks qua internet.
- **D) Create an SQS queue and connect to Lambda. Provide ARN** — SQS không thể được invoke trực tiếp từ internet.

---

## AWS Security, Identity, & Compliance

> **Điểm cần nhớ:**
> - KMS + Athena là giải pháp serverless để encrypt và query S3 data
> - AWS WAF bảo vệ chống SQL injection, XSS - chỉ hoạt động với ALB, không phải Classic LB hay NLB
> - Firewall Manager quản lý WAF rules tập trung qua nhiều accounts và regions
> - aws:PrincipalOrgID trong bucket policy giới hạn access chỉ cho accounts trong Organizations
> - IAM roles tốt hơn access keys để grant EC2 access đến S3
> - EventBridge + SNS để alert khi CloudTrail API call được detect
> - Amazon Macie phát hiện sensitive data (PHI, PII) trong S3 buckets
> - EKS KMS secrets encryption bảo vệ Kubernetes Secrets trong etcd

---

### Câu 7: Encrypt và query serverless S3 data

**Tình huống:** Application phân tích ảnh, lưu demographic data vào CSV file trên S3 bucket. Data phải mã hóa at rest và có thể query bằng SQL. Giải pháp phải fully serverless.

**Đáp án đúng: B) Use AWS KMS encryption keys for the S3 bucket and use Amazon Athena to query the data.**

> **Lý do:** AWS KMS cung cấp encryption at rest cho S3. Amazon Athena là serverless query service cho phép analyze data trong S3 bằng standard SQL. Athena hỗ trợ encrypted data sử dụng KMS. Cả hai đều serverless - không cần quản lý infrastructure.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon S3 server-side encryption and use Amazon RedShift Spectrum** — RedShift Spectrum yêu cầu RedShift cluster (EC2-based), không phải serverless.
- **C) Use AWS KMS and use Amazon Managed Service for Apache Flink** — Flink dùng để analyze real-time streaming data trong Kinesis, không phải S3 data.
- **D) Use Amazon S3 server-side encryption and Amazon QuickSight** — QuickSight là interactive dashboard, không phải query service.

---

### Câu 13: Compliance: tracking config changes và API calls

**Tình huống:** Công ty media lo về compliance, governance, auditing, security. Cần track configuration changes và record API call history.

**Đáp án đúng: B) Use AWS Config to track configuration changes and AWS CloudTrail to record API calls.**

> **Lý do:** AWS Config tracks changes trong configuration của AWS resources. AWS CloudTrail records API calls bao gồm user identity, source IP, request parameters và response - đây chính xác là "who logged in and which API calls they made".

**Tại sao các đáp án khác sai:**
- **A) Use AWS CloudTrail to track configuration changes and AWS Config to record API calls** — Ngược lại hoàn toàn - Config theo dõi configuration, CloudTrail theo dõi API calls.
- **C) Use AWS Config to track changes and Amazon CloudWatch to record API calls** — CloudWatch dùng cho performance monitoring, không track API calls.
- **D) Use AWS CloudTrail to track configuration changes and CloudWatch to record API calls** — CloudTrail không track configuration changes.

---

### Câu 14: Restricting S3 bucket access to AWS Organizations

**Tình huống:** Solutions Architect cần restrict S3 bucket chỉ cho users trong accounts thuộc organization trong AWS Organizations. Cần LEAST operational overhead.

**Đáp án đúng: A) Add the aws:PrincipalOrgID global condition key with a reference to the organization ID to the S3 bucket policy.**

> **Lý do:** `aws:PrincipalOrgID` là condition key trong resource-based policy cho phép chỉ định Organization ID. Khi accounts được thêm/xóa khỏi organization, policy tự động áp dụng đúng mà không cần manual update.

**Tại sao các đáp án khác sai:**
- **B) Create an OU for each department and add aws:PrincipalOrgPaths** — `aws:PrincipalOrgPaths` đảm bảo requester thuộc specific OU/root, phức tạp hơn cần thiết.
- **C) Use AWS CloudTrail to monitor events and update S3 bucket policy accordingly** — CloudTrail monitor events nhưng solution này yêu cầu workflow phức tạp để update bucket policy.
- **D) Tag each user and add aws:PrincipalTag** — Tag-based access không hoạt động cho cross-account scenario.

---

### Câu 24: WAF multi-region với least administrative effort

**Tình huống:** Công ty tài chính có API Gateway serverless ở us-east-1 và eu-west-1. Cần bảo vệ chống SQL injection và XSS với LEAST administrative effort.

**Đáp án đúng: B) Set up AWS Firewall Manager in both Regions. Centrally configure AWS WAF rules.**

> **Lý do:** AWS Firewall Manager quản lý centralized các protection (WAF, Shield, Network Firewall) qua nhiều accounts và resources. Cấu hình một lần, tự động apply cho tất cả accounts và resources. AWS WAF bảo vệ chống SQL injection và XSS.

**Tại sao các đáp án khác sai:**
- **A) Set up AWS WAF in both Regions and associate Regional web ACLs** — Cần quản lý rules riêng cho mỗi region, administrative effort cao hơn.
- **C) Set up AWS Shield in both Regions** — Shield bảo vệ chống DDoS (Layer 3/4), không phải SQL injection hay XSS.
- **D) Set up AWS Shield in one of the Regions** — Shield không phù hợp cho SQL injection và XSS, thiếu coverage.

---

### Câu 28: Security group cho database layer trong 3-tier app

**Tình huống:** 3-tier web app với frontend ở public subnet, application middleware và database ở private subnets. Database chỉ được access từ application layer.

**Đáp án đúng: C) Create a security group that allows inbound traffic from the security group that is assigned to instances in the private subnets. Attach the security group to the DB instances.**

> **Lý do:** Security groups stateful, cho phép reference security group ID khác. Cho phép inbound từ security group của application layer đảm bảo chỉ application layer (không phải frontend hay internet) có thể kết nối database.

**Tại sao các đáp án khác sai:**
- **A) Create a new route table that excludes route to public subnets** — Sẽ phá vỡ routing trong VPC.
- **B) Create a security group that denies inbound traffic from public subnet security group** — Security groups không hỗ trợ deny rules (dùng NACLs cho deny).
- **D) Create VPC peering connections between subnets** — VPC peering dùng để kết nối nhiều VPCs, không phải các subnets trong cùng VPC.

---

### Câu 29: Grant EC2 access to S3 securely

**Tình huống:** Công ty lưu small files trên S3. Application trên EC2 cần permissions để access và process files. Cách nào MOST securely grant access?

**Đáp án đúng: B) Create an IAM role with least privilege permissions and attach it to the EC2 instance profile.**

> **Lý do:** IAM roles sử dụng short-lived credentials (AWS STS), không lưu trữ access keys trên instance. IAM role gắn vào instance profile là best practice bảo mật. Principle of least privilege đảm bảo chỉ cấp quyền tối thiểu cần thiết.

**Tại sao các đáp án khác sai:**
- **A) Create a bucket ACL with the EC2 instance ID as a grantee** — Không thể cấu hình EC2 instance ID trên bucket ACL.
- **C) Create an IAM user for the application with specific permissions** — Instances nên dùng IAM Roles, không phải user accounts.
- **D) Generate access keys and store the credentials on the EC2 instance** — Lưu credentials trên EC2 là bad practice bảo mật.

---

### Câu 46: Alert khi EC2 CreateImage API được gọi

**Tình huống:** Công ty tài chính cần capture AWS API calls và send alerts khi Amazon EC2 CreateImage API operation được gọi. LEAST operational overhead.

**Đáp án đúng: C) Create an Amazon EventBridge rule for the CreateImage API call. Configure the target as an Amazon SNS topic to send an alert when a CreateImage API call is detected.**

> **Lý do:** EventBridge có thể trigger dựa trên CloudTrail API calls. Tạo rule cho CreateImage API call, target là SNS topic để gửi alert. Giải pháp này không cần viết code, minimal setup.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda function to query CloudTrail logs** — Cần viết và maintain custom code, more operational overhead.
- **B) Configure AWS CloudTrail with SNS notification, use Athena to query** — Athena là query analysis tool, không phù hợp để real-time alert.
- **D) Configure SQS FIFO queue as target for CloudTrail logs** — Không thể cấu hình CloudTrail logs gửi trực tiếp tới SQS queue.

---

### Câu 54: PHI detection trong S3 với HIPAA compliance

**Tình huống:** Healthcare company lưu patient records trên S3. Cần tự động detect PHI trong S3 và notify compliance team.

**Đáp án đúng: C) Use Amazon Macie. Create an Amazon EventBridge rule to filter the 'SensitiveData:S3Object/Health' event type from Macie findings and trigger an Amazon Simple Email Service (Amazon SES) notification to the compliance team.**

> **Lý do:** Amazon Macie dùng machine learning để tự động discover và classify sensitive data như PHI. EventBridge rule filter specific event types từ Macie findings. Khi Macie detect PHI, rule trigger notification đến compliance team.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon Macie with Lambda to filter 'SensitiveData:S3Object/Personal'** — Đúng service nhưng EventBridge ít operational overhead hơn Lambda custom code.
- **B) Use AWS Security Hub with EventBridge** — Security Hub không offer data-specific detection như PHI trong S3 objects.
- **D) Use AWS Security Hub with Lambda** — Sai service và cần custom code.

---

### Câu 57: Bảo vệ Kubernetes Secrets trong EKS bằng KMS

**Tình huống:** Công ty phát triển microservices trên EKS. Cần encrypt sensitive configuration data (database credentials, API keys) stored in Kubernetes ConfigMaps và Secrets.

**Đáp án đúng: B) Create a new AWS Key Management Service (AWS KMS) key. Enable Amazon EKS KMS secrets encryption on the Amazon EKS cluster.**

> **Lý do:** Amazon EKS hỗ trợ envelope encryption của Kubernetes secrets sử dụng AWS KMS customer managed keys. Đây là cách trực tiếp nhất để encrypt data trong etcd key-value store của Kubernetes.

**Tại sao các đáp án khác sai:**
- **A) Implement AWS Secrets Manager and integrate with EKS** — Secrets Manager lưu và quản lý secrets nhưng không trực tiếp encrypt Kubernetes Secrets trong etcd.
- **C) Create EKS cluster with default options and use EFS CSI driver** — EFS CSI driver dùng để mount EFS volumes, không encrypt Kubernetes secrets.
- **D) Use Amazon S3 to store all sensitive data with KMS encryption** — S3 không có cách để trực tiếp encrypt Kubernetes ConfigMaps và Secrets trong etcd.

---

### Câu 60: XSS protection cho web application

**Tình huống:** Web application 2-tier vừa launch. Web server layer có thể vulnerable to cross-site scripting (XSS) attacks. Cần remediate.

**Đáp án đúng: C) Create an Application Load Balancer. Put the web layer behind the load balancer and enable AWS WAF.**

> **Lý do:** AWS WAF có thể được enable trực tiếp trên Application Load Balancer. WAF tạo cross-site scripting match conditions để inspect các phần của web requests (URI, query string) để phát hiện malicious scripts.

**Tại sao các đáp án khác sai:**
- **A) Create a Classic Load Balancer and enable AWS WAF** — AWS WAF không hoạt động với Classic Load Balancer.
- **B) Create a Network Load Balancer and enable AWS WAF** — AWS WAF không hoạt động với Network Load Balancer.
- **D) Create an Application Load Balancer and use AWS Shield Standard** — Shield bảo vệ chống DDoS attacks (Layer 3/4), không phải XSS attacks.

---

## AWS Storage

> **Điểm cần nhớ:**
> - Amazon FSx for Windows File Server: hỗ trợ SMB, DFSN - dùng cho Windows workloads
> - Amazon EFS: hỗ trợ NFS, dùng cho Linux, có thể mount từ nhiều AZs, hỗ trợ cross-region replication
> - EBS Fast Snapshot Restore (FSR): volume khởi tạo đầy đủ từ snapshot ngay lập tức, không có I/O latency
> - Blobs lớn trong database nên được move sang S3 để giảm database size
> - EFS Standard storage class hỗ trợ cross-region replication với RPO 15 phút

---

### Câu 8: NAS SMB data migration lên AWS managed service

**Tình huống:** Lượng lớn data lưu trên NAS on-premises, accessed qua SMB protocol. Cần managed service để host filesystem và tool tự động hóa migration.

**Đáp án đúng: C) Migrate the data to Amazon FSx for Windows File Server using AWS DataSync.**

> **Lý do:** FSx for Windows File Server là fully managed service hỗ trợ SMB protocol - phù hợp nhất cho use case này. AWS DataSync có thể di chuyển large amounts of data từ on-premises SMB file servers lên FSx for Windows.

**Tại sao các đáp án khác sai:**
- **A) Migrate the data to Amazon EFS using the AWS Server Migration Service** — EFS dùng NFS protocol cho Linux, không SMB. SMS dùng để migrate VMs, không data.
- **B) Migrate to Amazon FSx for Lustre** — FSx for Lustre dùng cho HPC và Linux workloads, không phải Windows SMB.
- **D) Migrate to Amazon S3 using Snowball Edge** — S3 là object store, không phù hợp để host SMB filesystem.

---

### Câu 16: Shared filesystem cho Windows workloads trên EC2

**Tình huống:** Công ty có .NET application servers và SQL Server databases trên EC2 Windows Server 2016. Cần shared file system highly available, durable, với high throughput và IOPS.

**Đáp án đúng: C) Extend the file share environment to Amazon FSx for Windows File Server with a Multi-AZ configuration. Migrate all the data to FSx for Windows File Server.**

> **Lý do:** FSx for Windows File Server là fully managed Windows-native file system. Multi-AZ deployment cung cấp high availability. FSx tích hợp sâu với Active Directory, IAM, KMS và cung cấp performance cao cho Windows workloads.

**Tại sao các đáp án khác sai:**
- **A) Migrate all the data to Amazon S3** — S3 không phải native file system cho Windows workloads.
- **B) Set up an Amazon S3 File Gateway** — S3 File Gateway được thiết kế cho on-premises servers, không EC2.
- **D) Extend to Amazon EFS with Multi-AZ** — EFS chỉ hỗ trợ NFS (Linux), không hỗ trợ SMB cho Windows.

---

### Câu 29: EBS Fast Snapshot Restore cho clone production data

**Tình huống:** Công ty muốn clone large amounts of production data (EBS volumes) vào test environment trong cùng region. Cần high I/O performance, không ảnh hưởng production. Cần minimize clone time.

**Đáp án đúng: D) Take EBS snapshots. Turn on the EBS fast snapshot restore feature on the EBS snapshots. Restore the snapshots into new EBS volumes. Attach the new EBS volumes to EC2 instances in the test environment.**

> **Lý do:** EBS Fast Snapshot Restore (FSR) tạo volume từ snapshot được fully initialized ngay khi tạo. Không có I/O latency khi truy cập blocks lần đầu. Volumes khởi tạo với FSR cung cấp full provisioned performance ngay lập tức.

**Tại sao các đáp án khác sai:**
- **A) Restore snapshots onto EC2 instance store volumes** — Không thể restore EBS snapshots sang instance store volumes.
- **B) Configure EBS Multi-Attach** — Multi-Attach cho phép nhiều instances dùng cùng volume (cùng AZ), không giúp với cloning requirement.
- **C) Create and initialize new EBS volumes before restoring** — Cách này lâu hơn và không đảm bảo consistent performance như FSR.

---

### Câu 38: EFS cho microservices ECS với cross-region replication

**Tình huống:** Microservices trên ECS cần resilient shared filesystem, có thể restore sang different region với RPO 2 giờ. Cần mount target trong mỗi AZ. Dùng AWS Backup cho cross-region replication.

**Đáp án đúng: C) Amazon Elastic File System (Amazon EFS) with the Standard storage class.**

> **Lý do:** EFS cung cấp shared file system accessible qua NFS. EFS Standard class có mount targets trong mỗi AZ. EFS hỗ trợ replication sang region khác với AWS Backup, và most changes được replicate trong vòng 1 phút (RPO thực tế 15 phút cho hầu hết filesystems - tốt hơn yêu cầu 2 giờ).

**Tại sao các đáp án khác sai:**
- **A) Amazon FSx for Windows File Server** — FSx for Windows không hỗ trợ cross-region data replication.
- **B) Amazon FSx for NetApp ONTAP** — Phù hợp khi migrate từ NetApp ONTAP, không phải use case tốt nhất ở đây.
- **D) Amazon FSx for OpenZFS** — Phù hợp nếu có yêu cầu cụ thể cho OpenZFS. EFS vẫn là lựa chọn tốt hơn.

---

### Câu 61: Offload large blobs từ RDS sang S3

**Tình huống:** Công ty có 2-tier app với RDS Oracle Multi-AZ, 12 TB EBS storage. Documents lưu dưới dạng blobs (avg 6 MB) trong database. Database size tăng làm giảm performance và tăng cost. Cần highly available và cost-effective.

**Đáp án đúng: C) Set up an Amazon S3 bucket. The application should be updated to use S3 buckets to store documents. Store the object metadata in the existing database.**

> **Lý do:** S3 là ideal cho Write Once Read Many (WORM) applications và blob storage. Lưu blobs trong database làm database phình to và giảm performance. Di chuyển blobs sang S3 và chỉ giữ metadata trong database sẽ giảm database size, cải thiện performance và giảm storage cost đáng kể.

**Tại sao các đáp án khác sai:**
- **A) Reduce the size of the RDS DB instance with Magnetic storage** — Giảm instance size chỉ giảm performance, Magnetic storage cũ kỹ.
- **B) Increase the RDS DB instance size with Provisioned IOPS** — Tăng cost mà không giảm database size.
- **D) Create a table in Amazon DynamoDB** — DynamoDB đắt hơn S3 cho blob storage.

---

### Câu 64: Shared storage cho EC2 Auto Scaling group với strong consistency

**Tình huống:** Web application chạy trên EC2 Auto Scaling group qua nhiều AZs. Cần shared storage với strong consistency. Content được update thường xuyên. LEAST amount of effort.

**Đáp án đúng: B) Create an Amazon Elastic File System (Amazon EFS) file system and mount it on the individual Amazon EC2 instances.**

> **Lý do:** EFS là fully-managed file system cho EC2. Supports file system access semantics bao gồm strong consistency và file locking. Có thể mount trên nhiều EC2 instances từ nhiều AZs đồng thời - giải pháp shared storage lý tưởng.

**Tại sao các đáp án khác sai:**
- **A) Create an Amazon S3 bucket and use CloudFront** — Cần reprogramming để dùng S3 API thay vì file system API, more effort.
- **C) Create a shared Amazon EBS volume** — EBS Multi-Attach chỉ cho instances trong cùng AZ, không phù hợp cho multi-AZ requirement.
- **D) Create a volume gateway using AWS Storage Gateway** — Storage Gateway dùng on-premises, không phải cho EC2 instances.

---

## AWS Migration & Transfer

> **Điểm cần nhớ:**
> - Snowball Edge (80 TB/device) dùng khi bandwidth thấp, không thể upload trực tiếp lên S3
> - Snowball destination phải là S3 bucket, không phải S3 Glacier vault (dùng lifecycle policy để transition sang Glacier)
> - AWS DataSync dùng để migrate qua network (cần đủ bandwidth)
> - AWS DataSync + FSx for Windows: migrate DFSN filesystem
> - Snowball Edge Storage Optimized + AWS Glue: physical transfer + data transformation
> - Server Migration Service (SMS) dùng để migrate VMs, không phải data

---

### Câu 12: Migration filesystem Windows DFSN

**Tình huống:** Công ty đang migrate lên AWS Cloud. Dùng shared Microsoft filesystem với Distributed File System Namespaces (DFSN). Cần migration strategy phù hợp nhất.

**Đáp án đúng: D) Use AWS DataSync to migrate to Amazon FSx for Windows File Server.**

> **Lý do:** FSx for Windows File Server hỗ trợ DFSN và là destination phù hợp nhất cho Microsoft filesystems. AWS DataSync hỗ trợ migrate lên FSx và tự động hóa quá trình migration từ SMB file servers.

**Tại sao các đáp án khác sai:**
- **A) Use AWS Server Migration Service to migrate to Amazon S3** — SMS dùng để migrate VMs, không phải data. S3 không phù hợp cho Microsoft filesystem.
- **B) Use AWS Server Migration Service to migrate to Amazon FSx for Lustre** — SMS dùng để migrate VMs. FSx for Lustre không hỗ trợ Windows filesystems.
- **C) Use AWS DataSync to migrate to Amazon EFS** — EFS chỉ cho Linux/NFS, không phù hợp cho Windows filesystem.

---

### Câu 50: 500 TB data migration với low-bandwidth internet

**Tình huống:** Công ty có 500 TB data on-premises cần move lên Amazon S3 Glacier. Migration không được saturate low-bandwidth internet connection, phải hoàn thành trong vài tuần.

**Đáp án đúng: D) Order 7 AWS Snowball appliances and select an Amazon S3 bucket as the destination. Create a lifecycle policy to transition the S3 objects to Amazon S3 Glacier.**

> **Lý do:** Với low-bandwidth internet, upload trực tiếp sẽ saturate link. Snowball Edge chứa đến 80 TB/device, cần 7 thiết bị cho 500 TB. Snowball không cần internet để transfer data. Destination phải là S3 bucket (không phải Glacier vault trực tiếp), sau đó dùng lifecycle policy để transition sang Glacier.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Direct Connect connection** — Direct Connect tốn thời gian setup và chi phí cao, không cost-effective nhất.
- **B) Order 7 Snowball appliances and select S3 Glacier vault as destination** — Không thể set Glacier vault làm destination trực tiếp từ Snowball.
- **C) Use AWS Global Accelerator** — Global Accelerator không dùng để accelerate upload data từ on-premises networks.

---

### Câu 63: 45 TB migration với saturated bandwidth và data transformation

**Tình huống:** Công ty cần move 45 TB data lên AWS (data center bandwidth saturated). Custom application chạy weekly data transformation job sẽ pause trong quá trình transfer. Cần transfer ngay và transformation job phải tiếp tục chạy trên AWS cloud. LEAST operational overhead.

**Đáp án đúng: C) Order an AWS Snowball Edge Storage Optimized device. Copy the data to the device. Create a custom transformation job by using AWS Glue.**

> **Lý do:** Vì bandwidth saturated, cần physical transfer (Snowball). AWS Glue là managed data transformation service - không cần manage servers. Kết hợp Snowball (physical transfer) + Glue (data transformation trên cloud) là giải pháp least operational overhead.

**Tại sao các đáp án khác sai:**
- **A) Use AWS DataSync with AWS Glue** — DataSync là online transfer service, không hoạt động khi bandwidth saturated.
- **B) Use Snowcone device, deploy the transformation application to the device** — Snowcone không tối ưu cho compute operations và không thể deploy transformation service.
- **D) Order Snowball Edge Storage Optimized with EC2 compute. Launch EC2 for transformation** — EC2 instance tốn operational overhead hơn managed service AWS Glue.

---

## AWS Cloud Architecture & Design

> **Điểm cần nhớ:**
> - Warm Standby: scaled-down version của fully functional environment - recovery time minimized
> - Pilot Light: chỉ core minimum services chạy, phần còn lại chỉ bật khi DR event
> - Backup and Restore: lowest cost, highest RTO/RPO
> - Multi-site: active-active, lowest RTO/RPO nhưng đắt nhất
> - AMI + CloudFormation: DR cross-region cost-effective với RTO vài giờ

---

### Câu 6: Chiến lược DR cho scaled-down functional environment

**Tình huống:** Công ty lập kế hoạch DR. Muốn chạy scaled-down version của fully functional environment. Trong DR situation, recovery time phải được minimized.

**Đáp án đúng: C) Warm standby**

> **Lý do:** Warm standby là DR strategy trong đó scaled-down version của fully functional environment luôn chạy. Khi DR event xảy ra, scale up để handle production traffic - minimizes recovery time vì services đã sẵn sàng.

**Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Lowest cost nhưng highest recovery time, chỉ có backups không có running instances.
- **B) Pilot light** — Chỉ core minimum services chạy, phần còn lại cần bật lên khi DR - recovery time dài hơn warm standby.
- **D) Multi-site** — Active-active trên cả AWS và on-premises, thừa và tốn kém cho use case này.

---

### Câu 13: DR cross-region cho EC2 instances với RTO 4 giờ

**Tình huống:** Công ty media cần DR solution cho business-critical application. RTO ≤ 4 giờ. Application trên EC2 với fewest possible resources trong normal operations. Cần cost-effective cross-region DR.

**Đáp án đúng: B) Create Amazon Machine Images (AMIs) to back up the EC2 instances. Copy the AMIs to a secondary AWS Region. Automate infrastructure deployment in the secondary Region by using AWS CloudFormation.**

> **Lý do:** Copy AMIs sang secondary region và dùng CloudFormation để tự động spin up instances khi DR event - đủ nhanh cho RTO 4 giờ. Cost-effective vì chỉ active site có running instances. CloudFormation phù hợp hơn Lambda để deploy infrastructure.

**Tại sao các đáp án khác sai:**
- **A) Copy AMIs and use AWS Lambda with custom scripts** — CloudFormation phù hợp hơn để deploy infrastructure.
- **C) Launch EC2 instances in a secondary Region, keep them active** — Không cost-effective, luôn pay cho 2 bộ instances.
- **D) Launch EC2 instances in a secondary Availability Zone, keep them active** — Không cost-effective và chỉ trong cùng region (không cross-region).

---

## AWS Management & Governance

> **Điểm cần nhớ:**
> - AWS Config: track configuration changes của AWS resources
> - AWS CloudTrail: record API calls (who, what, when, where)
> - aws:PrincipalOrgID trong S3 bucket policy: giới hạn access theo AWS Organizations
> - AWS Systems Manager Patch Manager: tự động patch EC2 instances
> - AWS Systems Manager Run Command: chạy commands trên nhiều instances không cần SSH
> - CloudWatch dashboard sharing: chia sẻ dashboard không cần IAM credentials
> - Cost Explorer: granular filtering để phân tích chi phí
> - AWS Config + AWS Backup: identify untagged resources và backup tự động

---

### Câu 15: Patch Manager cho bảo mật EC2 instances

**Tình huống:** Công ty media có production workload trên hàng nghìn EC2 instances. Third-party software cần patch gấp để remediate security exposure. Cần patch nhanh nhất.

**Đáp án đúng: B) Configure AWS Systems Manager Patch Manager to apply the patch to all EC2 instances.**

> **Lý do:** AWS Systems Manager Patch Manager tự động hóa patching cho Windows và Linux instances. Có thể scan instances và install patches với Amazon EC2 tags. Đây là giải pháp out-of-the-box không cần custom code.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda function to apply the patch** — Cần viết và maintain custom code, không phải giải pháp nhanh nhất.
- **C) Schedule an AWS Systems Manager maintenance window** — Maintenance window dùng để schedule patches trong specific downtime, không phải để patch nhanh.
- **D) Use AWS Systems Manager Run Command** — Run Command dùng để chạy custom commands, không tối ưu cho patching so với Patch Manager.

---

### Câu 16: CloudWatch logs streaming sang OpenSearch với least overhead

**Tình huống:** Công ty lưu application logs trên CloudWatch Logs. Cần store tất cả logs trong Amazon OpenSearch Service trong near-real time. LEAST operational overhead.

**Đáp án đúng: A) Configure a CloudWatch Logs subscription to stream the logs to Amazon OpenSearch Service (Amazon Elasticsearch Service).**

> **Lý do:** CloudWatch Logs subscription filter có thể stream data trực tiếp tới OpenSearch cluster trong near real-time. Không cần thêm services hay infrastructure, minimal setup.

**Tại sao các đáp án khác sai:**
- **B) Create an Amazon Kinesis Data Firehose delivery stream** — Có thể hoạt động nhưng cần configure và manage thêm một service.
- **C) Create an AWS Lambda function to write logs to OpenSearch** — Cần viết và maintain custom code.
- **D) Install Amazon Kinesis Agent on each application server** — Cần install và configure agent trên từng server, operational overhead cao.

---

### Câu 18: Restrict S3 bucket cho AWS Organizations members

**Tình huống:** Công ty finance có nhiều AWS accounts trong AWS Organizations. Cần restrict S3 bucket chỉ cho users trong organization. Không muốn list nhiều account IDs. LEAST effort.

**Đáp án đúng: B) Use the global key of AWS Organizations within a bucket policy using the aws:PrincipalOrgID key to allow access only to accounts which are part of the Organization.**

> **Lý do:** `aws:PrincipalOrgID` cho phép reference toàn bộ organization bằng một ID duy nhất. Khi accounts thêm/xóa khỏi organization, bucket policy tự động apply đúng mà không cần update thủ công.

**Tại sao các đáp án khác sai:**
- **A) Use Attribute Based Access Control with Tags** — Maintain accurate tagging policy khó hơn nhiều so với PrincipalOrgID.
- **C) Use AWS Config and Lambda to update bucket policy dynamically** — Cần build và maintain workflow phức tạp.
- **D) Add non-organizational accounts to an OU with SCP to deny access** — SCPs chỉ hoạt động với accounts trong Organizations, không apply cho accounts ngoài.

---

### Câu 20: CloudWatch dashboard sharing không cần IAM

**Tình huống:** Product manager cần xem CloudWatch logs để trace production incident. Không có AWS account access (managed by third-party). Cần provide access theo principle of least privilege.

**Đáp án đúng: A) Share the dashboard from the CloudWatch console. Enter the client's email address and complete the sharing steps. Provide a shareable link for the dashboard to the product manager.**

> **Lý do:** CloudWatch dashboard sharing cho phép chia sẻ dashboards với người không có AWS account access, qua email và shareable link. Đây là least privilege - chỉ access dashboard cụ thể, không phải toàn bộ AWS console.

**Tại sao các đáp án khác sai:**
- **B) Create an IAM user with CloudWatchReadOnlyAccess** — Tốn manual effort mỗi khi cần share với user mới.
- **C) Create an IAM user with ViewOnly Access** — Manual steps nhiều, không optimal khi số lượng recipients tăng.
- **D) Deploy a bastion server** — Exposing bastion server không cần thiết chỉ để share dashboard.

---

### Câu 25: Multi-account management với corporate directory integration (Chọn HAI)

**Tình huống:** Công ty multinational muốn chuyển từ independent AWS accounts sang structured multi-account AWS setup. Cần authenticate access sử dụng centralized corporate directory service. (Chọn HAI)

**Đáp án đúng: A) Create a new AWS Organizations entity with all features enabled và C) Deploy AWS Directory Service and integrate it with the corporate directory service. Set up AWS Identity Center for authentication across accounts.**

> **Lý do:** AWS Organizations với all features enabled cho phép centralized management của multiple accounts. AWS Directory Service tích hợp với on-premises Active Directory, và AWS Identity Center (IAM Identity Center) cung cấp single sign-on access qua tất cả accounts.

**Tại sao các đáp án khác sai:**
- **B) Install AWS Control Tower for centralized account management** — Control Tower không trực tiếp tích hợp corporate directory service.
- **D) Set up Amazon Cognito identity pool and configure IAM Identity Center** — Cognito dùng cho web/mobile app users, không phải multi-account corporate SSO.
- **E) Establish AWS Transit Gateway for centralized network management** — Transit Gateway là network transit hub, không phải authentication service.

---

### Câu 26: Chia sẻ Reserved Instance qua nhiều accounts (Chọn HAI)

**Tình huống:** Công ty có nhiều AWS accounts. Purchased EC2 Reserved Instance cho project đã hoàn thành. Muốn sử dụng benefits của unused RI cho các accounts khác. (Chọn HAI)

**Đáp án đúng: A) Enable Reserved Instance sharing in the billing preferences section cho account đã mua RI và B) Establish an AWS Organization trong account đã mua RI. Invite other AWS accounts to join.**

> **Lý do:** RI sharing cần được enable trong billing preferences của account đã purchase RI (không phải management account). Để share benefits, các accounts phải là một phần của cùng AWS Organization. Setup Organization từ account đã purchase RI và invite accounts còn lại.

**Tại sao các đáp án khác sai:**
- **C) Use AWS Resource Access Manager (AWS RAM) to share the Reserved Instance** — AWS RAM không apply cho Reserved Instances.
- **D) Enable Reserved Instance sharing trong management account** — RI sharing cần enable trong account đã purchase RI, không phải management account.
- **E) Use AWS Organizations to establish a new payer account** — Không cần tạo payer account mới, phức tạp và không cần thiết.

---

### Câu 34: Run Command để install tool trên 500 EC2 instances

**Tình huống:** Công ty cần install third-party tool trên 500 EC2 instances nhanh nhất có thể, và sẽ cần làm tương tự trong tương lai. Solution phải scale khi thêm instances.

**Đáp án đúng: D) Use AWS Systems Manager Run Command to run a custom command that installs the tool on all the EC2 instances.**

> **Lý do:** AWS Systems Manager Run Command cho phép chạy commands trên large groups of instances không cần SSH. Có thể target instances bằng tags, scales tự động khi có instances mới. Không cần maintain access keys hay individual access cho từng instance.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda Function to make configuration changes** — Cần develop và test custom code phức tạp.
- **B) Use AWS Systems Manager Patch Manager** — Patch Manager dùng để apply OS patches, không phải để run custom commands.
- **C) Use AWS Systems Manager Maintenance Windows** — Maintenance Windows dùng để schedule specific time window, không phải run commands ngay lập tức.

---

### Câu 37: Backup untagged resources với AWS Config và AWS Backup

**Tình huống:** Digital marketing agency muốn đảm bảo tất cả AWS resources (kể cả untagged ones) được backup đúng cách. LEAST operational overhead.

**Đáp án đúng: A) Use AWS Config to identify all untagged resources and tag them programmatically. Then, use AWS Backup to automate the backup of all AWS resources based on tags.**

> **Lý do:** AWS Config continuously monitors và records AWS resource configurations - có thể identify untagged resources. Sau khi tag resources với AWS Config, AWS Backup (fully managed backup service) tự động backup dựa trên tags. Kết hợp này minimize operational overhead.

**Tại sao các đáp án khác sai:**
- **B) Manually search for all untagged resources in each service** — Manual effort cao đáng kể.
- **C) Rely on each account owner to identify their untagged resources** — Không consistent, tăng risk bỏ sót.
- **D) Use AWS Lambda to periodically scan for untagged resources** — Cần develop và maintain custom Lambda script, more overhead hơn AWS Config.

---

### Câu 39: CloudTrail + Config cho financial company security audit

**Tình huống:** Công ty financial services large multi-Region footprint. Audit phát hiện vấn đề. Cần track configuration changes và have detailed records of who logged in và which API calls.

**Đáp án đúng: B) Use AWS Config to track configuration changes and AWS CloudTrail to record API calls and track access patterns in the AWS Cloud.**

> **Lý do:** AWS Config theo dõi configuration changes của AWS resources. AWS CloudTrail record API calls chi tiết (identity, source IP, request parameters) - đây chính là "who logged in and which API calls they made".

**Tại sao các đáp án khác sai:**
- **A) Use Amazon CloudWatch to track configuration changes and AWS Config to record API calls** — Ngược lại - CloudWatch theo dõi performance metrics, không track configuration changes.
- **C) Use AWS Config to track changes and Amazon EventBridge to record API calls** — EventBridge là serverless event bus cho event-driven architectures, không track API calls.
- **D) Use Amazon Macie to track configuration changes** — Macie dùng để detect sensitive PII data trong S3, không track configuration changes.

---

## AWS Application Integration

> **Điểm cần nhớ:**
> - SQS dùng để decouple components, buffer traffic, và xử lý asynchronously
> - SNS dùng cho fan-out (1 message đến nhiều subscribers)
> - Lambda + SQS: Lambda poll SQS queue và process messages
> - SQS giúp scale ứng dụng bằng cách tách biệt ingest và processing components

---

### Câu 25: Scale e-commerce application với Lambda và SQS

**Tình huống:** E-commerce company có Lambda + Aurora + API Gateway. Gặp performance issues khi nhiều requests. Cần cải thiện scalability với minimal configuration effort.

**Đáp án đúng: D) Set up two Lambda functions. Configure one function to receive the information. Configure the other function to load the information into the database. Integrate the Lambda functions by using an Amazon Simple Queue Service (Amazon SQS) queue.**

> **Lý do:** SQS làm message bus decoupling ingest và database processing. Lambda poll SQS queue và process asynchronously. Khi traffic tăng, messages queue up trong SQS và Lambda scale để process. Điều này ngăn database bị overwhelm và cải thiện scalability.

**Tại sao các đáp án khác sai:**
- **A) Refactor the Lambda function code to Apache Tomcat code on EC2** — Không thể chạy Lambda code trên EC2 instances.
- **B) Change the platform from Aurora to Amazon DynamoDB with DAX** — DAX optimize cho hot/frequently accessed data, không solve general scaling issue.
- **C) Integrate the Lambda functions using Amazon SNS** — SNS là cho fan-out (1 message đến nhiều subscribers), không phải queuing/buffering.

---

## AWS Analytics

> **Điểm cần nhớ:**
> - Kinesis Data Firehose: ingestion và delivery tới S3, Redshift, OpenSearch, Splunk - fully managed, no additional infrastructure
> - Kinesis Data Streams: real-time data streaming, cần consumers
> - Amazon Managed Service for Apache Flink: real-time streaming analytics
> - Athena: serverless SQL queries trên S3 data
> - QuickSight: data visualization và BI dashboards
> - CloudTrail + QuickSight: analyze IAM errors và access patterns

---

### Câu 22: Ingest 1 TB alerts/day với 14-day retention

**Tình huống:** Công ty có thousands of edge devices tạo 1 TB status alerts/day (mỗi entry ~2KB). Cần ingest và store alerts cho future analysis. Highly available, minimize costs, không manage additional infrastructure. Keep 14 ngày dữ liệu, archive sau 14 ngày.

**Đáp án đúng: A) Create an Amazon Kinesis Data Firehose delivery stream to ingest the alerts. Configure the Kinesis Data Firehose stream to deliver the alerts to an Amazon S3 bucket. Set up an S3 Lifecycle configuration to transition data to Amazon S3 Glacier after 14 days.**

> **Lý do:** Kinesis Data Firehose là fully managed service để ingest high-velocity data, không cần manage additional infrastructure. S3 là highly available và cost-effective storage. S3 Lifecycle configuration tự động transition data sang Glacier sau 14 ngày.

**Tại sao các đáp án khác sai:**
- **B) Launch EC2 instances across two AZs** — Provisioning EC2 là managing additional infrastructure, vi phạm yêu cầu.
- **C) Kinesis Firehose to OpenSearch with manual snapshots** — OpenSearch cluster yêu cầu provision servers, data deletion không phải archival.
- **D) Amazon SQS standard queue with 14-day retention** — SQS cần processing components để add/retrieve messages - additional infrastructure cần manage.

---

### Câu 41: Real-time analytics cho shipment tracking với Kinesis Firehose

**Tình huống:** Công ty logistics có shipment tracking data cập nhật mỗi vài giây. Cần real-time analysis và ingest vào S3-based data lake. MOST operational efficiency.

**Đáp án đúng: B) Use Amazon Kinesis Data Firehose for data ingestion and Amazon Managed Service for Apache Flink for real-time analysis.**

> **Lý do:** Kinesis Data Firehose ideal cho high-velocity data ingestion vào AWS (không cần manage infrastructure). Amazon Managed Service for Apache Flink (formerly Kinesis Data Analytics) dùng để real-time analysis của streaming data. Kết hợp này là most operationally efficient.

**Tại sao các đáp án khác sai:**
- **A) Use Kinesis Data Streams and AWS Lambda** — Kinesis Data Streams + Lambda cần manage stream consumers và ensure proper scaling.
- **C) Use AWS Direct Connect and Amazon Athena** — Direct Connect là networking service, không phải data ingestion. Athena phù hợp cho ad-hoc queries, không phải real-time analysis.
- **D) Use Amazon SQS and Amazon EMR** — SQS phù hợp cho decoupling microservices. EMR là managed cluster cho big data frameworks, không phải real-time analysis.

---

### Câu 56: CloudTrail log analysis với least effort

**Tình huống:** Công ty cần analyze và troubleshoot IAM permissions-related Access Denied errors và Unauthorized errors. AWS CloudTrail đã enabled. LEAST effort.

**Đáp án đúng: D) Search CloudTrail logs with Amazon QuickSight. Create a dashboard to identify the errors.**

> **Lý do:** CloudTrail logs được lưu natively trong S3 bucket, có thể dễ dàng tích hợp với Amazon QuickSight. QuickSight là data visualization tool có thể tạo dashboard để identify IAM permission errors mà không cần viết code.

**Tại sao các đáp án khác sai:**
- **A) Create a custom script and execute against CloudTrail logs using AWS Batch** — Custom scripts và AWS Batch cần nhiều setup hơn.
- **B) Search CloudTrail logs with Amazon RedShift** — RedShift không phải cách đơn giản nhất.
- **C) Write custom scripts to query CloudTrail logs using AWS Glue** — Custom scripts tăng effort.

---

## AWS Machine Learning

> **Điểm cần nhớ:**
> - Amazon Transcribe: chuyển đổi audio sang text, hỗ trợ multiple speaker recognition
> - Amazon Athena: serverless SQL queries trên S3 - dùng để query transcript files
> - Amazon Rekognition: detect objects, faces, scenes trong images/videos (không phải audio)
> - Amazon Translate: dịch ngôn ngữ tự động
> - Amazon Textract: extract text và data từ scanned documents

---

### Câu 22: Customer call center với speaker recognition và transcript analysis

**Tình huống:** Công ty telemarketing muốn enable multiple speaker recognition và transcript generation. Muốn query transcript files để analyze business patterns.

**Đáp án đúng: B) Use Amazon Transcribe for multiple speaker recognition. Use Amazon Athena for transcript file analysis.**

> **Lý do:** Amazon Transcribe chuyển đổi audio sang text và hỗ trợ multiple speaker recognition. Amazon Athena là serverless SQL query service để analyze data trong S3 - có thể query transcript files một cách hiệu quả.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon Rekognition for multiple speaker recognition** — Rekognition dùng để detect content trong videos/images, không phải audio recognition.
- **C) Use Amazon Translate for multiple speaker recognition** — Translate dùng để dịch ngôn ngữ, không phải speaker recognition.
- **D) Use Amazon Rekognition and Amazon Textract for analysis** — Rekognition không phù hợp cho audio. Textract extract text từ scanned documents, không phải query/analyze data.

---

---

## Bảng Tóm Tắt Nhanh

### DR Strategies - So sánh

| Strategy | RTO/RPO | Cost | Mô tả |
|----------|---------|------|-------|
| Backup & Restore | Cao nhất | Thấp nhất | Chỉ có backups, không có running instances |
| Pilot Light | Trung bình | Thấp | Core minimum services chạy |
| Warm Standby | Thấp | Trung bình | Scaled-down fully functional environment |
| Multi-site | Thấp nhất | Cao nhất | Active-active, full production ở cả 2 sites |

---

### Storage Types - So sánh

| Service | Protocol | OS | Use Case |
|---------|----------|-----|---------|
| Amazon EBS | Block | Any (single instance) | Persistent block storage cho EC2 |
| Amazon EFS | NFS | Linux | Shared file system, multi-AZ, multi-instance |
| FSx for Windows | SMB | Windows | Windows file sharing, DFSN, Active Directory |
| FSx for Lustre | Lustre | Linux | HPC, ML workloads |
| Amazon S3 | REST API | Any | Object storage, blobs, backups |

---

### ElastiCache Engines - So sánh

| Engine | Multi-thread | Persistence | Use Case |
|--------|-------------|-------------|---------|
| Memcached | Có | Không | In-memory cache, multi-threaded |
| Redis | Không | Có | Session data, pub/sub, complex data structures |

---

### AWS Systems Manager Tools - So sánh

| Tool | Dùng cho |
|------|---------|
| Patch Manager | Tự động patch OS trên EC2 instances |
| Run Command | Chạy commands/scripts trên nhiều instances |
| Maintenance Windows | Schedule maintenance operations trong specific time |
| Session Manager | Secure shell access không cần SSH keys |

---

### Migration Tools - So sánh

| Tool | Dùng cho |
|------|---------|
| AWS Snowball Edge | Physical transfer khi bandwidth không đủ (lên đến 80 TB) |
| AWS DataSync | Online data transfer qua network |
| AWS DMS | Database migration và ongoing replication (CDC) |
| AWS SMS | Virtual machine migration |

---

### VPC Connectivity Options - So sánh

| Option | Transitive | Cross-account | Cross-region | Use Case |
|--------|-----------|---------------|-------------|---------|
| VPC Peering | Không | Có | Có | Kết nối 2 VPCs, security group reference cùng region |
| Transit Gateway | Có | Có (qua RAM) | Có | Hub-and-spoke, nhiều VPCs |
| Site-to-Site VPN | - | - | - | Kết nối on-premises qua VPG nhanh chóng |
| Direct Connect | - | - | - | Private dedicated connection on-premises, low latency |

---

### CloudFront Access Control - So sánh

| Method | Dùng cho |
|--------|---------|
| Signed URLs | Single file access, time-limited |
| Signed Cookies | Multiple files/directories access |
| Geo-restriction (deny list) | Block access từ specific countries/regions |
| Field-Level Encryption | Protect sensitive data trong POST requests |

---

### AWS Config vs CloudTrail vs CloudWatch

| Service | Dùng để |
|---------|---------|
| AWS Config | Track configuration changes của AWS resources |
| AWS CloudTrail | Record API calls (who, what, when, where) |
| Amazon CloudWatch | Performance monitoring, metrics, logs, alarms |
| Amazon EventBridge | Event-driven architectures, rule-based routing |
