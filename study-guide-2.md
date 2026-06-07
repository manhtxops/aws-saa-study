# AWS SAA - Đề 2: Study Guide theo Chủ Đề

---

## AWS Compute

> **Điểm cần nhớ:**
> - **Cluster Placement Group**: tốc độ mạng thấp nhất và thông lượng cao nhất giữa các node trong cùng một AZ - lý tưởng cho HPC
> - **Instance Store**: lưu trữ block tạm thời nhưng hiệu năng cực cao (NVMe SSD), phù hợp khi dữ liệu được sao chép tự động bởi ứng dụng
> - **Auto Scaling + Multi-AZ**: cách đơn giản nhất để đạt high availability mà không cần sửa ứng dụng
> - **ECS Service Auto Scaling**: dùng target tracking policy với CloudWatch alarm để scale ECS tasks tự động
> - **Scheduled Scaling**: đặt lịch trước khi giờ cao điểm bắt đầu để tránh độ trễ scale-up
> - **SQS ApproximateNumberOfMessages**: metric tốt nhất để scale processing tier khi dùng hàng đợi
> - **Lambda**: giới hạn tối đa 15 phút execution - không phù hợp cho tác vụ chạy 1 giờ
> - **Aurora Global Database + Pilot Light DR**: ASG capacity=0 ở region dự phòng giúp đạt RTO 30 phút với chi phí thấp nhất

---

### Câu 1: HPC cần độ trễ mạng thấp, thông lượng cao trong một AZ

**Tình huống:** Ứng dụng HPC cần độ trễ mạng thấp và thông lượng cao giữa các node, được triển khai trong một AZ. Cách triển khai nào cho hiệu năng inter-node tốt nhất?

**✅ Đáp án đúng: B) In a cluster placement group**
> **Lý do:** Cluster placement group đặt tất cả EC2 instances lại gần nhau về mặt vật lý trong cùng một AZ, cung cấp băng thông mạng cao nhất và độ trễ thấp nhất - đây chính xác là yêu cầu của HPC.

**❌ Tại sao các đáp án khác sai:**
- **A) In a partition placement group** — Partition group chia instances thành các phân vùng logic, phục vụ khả năng kiểm soát và visibility về vị trí instance, không tối ưu hiệu năng mạng.
- **C) In a spread placement group** — Spread group phân tán instances ra các phần cứng khác nhau để giảm thiểu lỗi đồng thời, không phải để tối ưu hiệu năng inter-node.
- **D) Behind a Network Load Balancer (NLB)** — NLB dùng để phân phối kết nối đến, không ảnh hưởng đến giao tiếp giữa các node với nhau.

---

### Câu 2: Database phân tán cần block storage hiệu năng cực cao

**Tình huống:** Database phân tán chạy trên nhiều EC2 instances, dữ liệu được replicated nên mất instance không mất dữ liệu. Database cần block storage với độ trễ thấp, hỗ trợ hàng triệu transactions/giây/server.

**✅ Đáp án đúng: B) Amazon EC2 instance store**
> **Lý do:** Instance store sử dụng ổ NVMe/SATA SSD gắn trực tiếp vào máy chủ vật lý, cung cấp I/O ngẫu nhiên cực cao với độ trễ thấp nhất. Vì dữ liệu đã được replicated bởi ứng dụng nên tính tạm thời của instance store không phải vấn đề.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon EBS** — EBS là block storage qua mạng, có độ trễ cao hơn instance store, không đạt hiệu năng hàng triệu TPS/server.
- **C) Amazon EFS** — EFS không phải block device, đây là file system truy cập qua NFS protocol - không phù hợp cho database storage.
- **D) Amazon S3** — S3 là object storage, không phải block storage, không thể dùng làm database storage trực tiếp.

---

### Câu 3: Multi-tier app single AZ cần High Availability

**Tình huống:** Ứng dụng web có 8 EC2 trong Auto Scaling group ở một AZ sau ALB. Cần sửa để có HA mà không thay đổi ứng dụng.

**✅ Đáp án đúng: B) Modify the Auto Scaling group to use four instances across each of two Availability Zones**
> **Lý do:** Mở rộng ASG sang nhiều AZ là cách đơn giản nhất để đạt HA. ASG tự động cân bằng số lượng instance giữa các AZ mà không cần thay đổi ứng dụng.

**❌ Tại sao các đáp án khác sai:**
- **A) Create an Auto Scaling group that uses four instances across each of two Regions** — EC2 Auto Scaling không hỗ trợ multi-region trong một ASG.
- **C) Create an Auto Scaling template that can be used to quickly create more instances in another Region** — Vẫn là multi-region, EC2 Auto Scaling không hỗ trợ.
- **D) Create an Auto Scaling group that uses four instances across each of two subnets** — Các subnet có thể cùng nằm trong một AZ, không đảm bảo HA thực sự.

---

### Câu 4: ECS Fargate cần auto scaling cho launch traffic cao

**Tình huống:** Ứng dụng web trên ECS Fargate dự kiến traffic cao khi launch. Cần đảm bảo hiệu năng tốt lúc launch và chi phí giảm khi nhu cầu giảm.

**✅ Đáp án đúng: C) Use Amazon ECS Service Auto Scaling with target tracking policies to scale when an Amazon CloudWatch alarm is breached**
> **Lý do:** ECS Service Auto Scaling với target tracking policy tự động tăng/giảm số lượng tasks dựa trên CloudWatch metrics (như CPU/memory), đảm bảo hiệu năng cao lúc cần và giảm chi phí khi traffic thấp.

**❌ Tại sao các đáp án khác sai:**
- **A) Use Amazon EC2 Auto Scaling to scale out on a schedule** — EC2 Auto Scaling không quản lý ECS Fargate tasks. Scheduled scaling cũng không linh hoạt như target tracking.
- **B) Use an AWS Lambda function to scale Amazon ECS** — Lambda không phải cơ chế scaling tích hợp cho ECS, thêm độ phức tạp không cần thiết.
- **D) Use Amazon EC2 Auto Scaling with simple scaling policies** — EC2 Auto Scaling không quản lý ECS tasks.

---

### Câu 5: EC2 instances chạy nhiều task 1 giờ, cần scale và ít overhead

**Tình huống:** Ứng dụng đã migrate sang EC2 Linux, chạy nhiều task 1 giờ theo lịch, viết bằng ngôn ngữ khác nhau. Cần scale và cải thiện hiệu năng với ít operational overhead nhất.

**✅ Đáp án đúng: D) Create an Amazon Machine Image (AMI) of the EC2 instance that runs the tasks. Create an Auto Scaling group with the AMI to run multiple copies of the instance**
> **Lý do:** Tạo AMI và dùng nó làm template cho ASG là cách ít overhead nhất - không cần chuyển đổi code, ASG tự động scale và chạy trên nhiều AZ.

**❌ Tại sao các đáp án khác sai:**
- **A) Use AWS Batch** — AWS Batch phù hợp cho batch jobs phân tán, nhưng có overhead hơn so với tạo AMI.
- **B) Convert the EC2 instance to a container. Use AWS App Runner** — Chuyển đổi sang container đòi hỏi nhiều công việc và không phải cách đơn giản nhất.
- **C) Copy the tasks into AWS Lambda functions** — Lambda có giới hạn 15 phút, không phù hợp cho tasks chạy 1 giờ.

---

### Câu 6: SQS queue length tăng cao khi peak, processing tier bị quá tải

**Tình huống:** Hệ thống 3-tier dùng SQS để decouple. Khi peak, processing tier đạt 100% CPU và queue length tăng mạnh. Peak periods không thể dự đoán.

**✅ Đáp án đúng: C) Configure an Amazon EC2 Auto Scaling target tracking policy for the processing tier instances. Use the SQS ApproximateNumberOfMessages metric to dynamically scale the tier based on queue length**
> **Lý do:** Target tracking với metric `ApproximateNumberOfMessages` của SQS là cách tốt nhất để scale processing tier - khi queue dài thì thêm instances, khi queue ngắn thì giảm. Đây là phản ánh trực tiếp của nhu cầu thực tế.

**❌ Tại sao các đáp án khác sai:**
- **A) Use predictive scaling with CPU utilization** — Predictive scaling không hiệu quả với traffic không thể dự đoán. CPU không phải metric tốt nhất cho queue-based workloads.
- **B) Deploy ElastiCache for Redis + scheduled scaling** — DynamoDB không phải bottleneck trong tình huống này. Scheduled scaling không phù hợp với peak không thể dự đoán.
- **D) Implement CloudFront for web tier + HTTP request count** — Vấn đề không liên quan đến static content hay HTTP requests ở web tier.

---

### Câu 7: Stateless app trên EC2 bị quá tải khi peak, cần auto scaling tiết kiệm

**Tình huống:** Ứng dụng analytics stateless trên 1 EC2 On-Demand, bắt đầu có 5xx errors khi traffic cao. Cần giải pháp auto scale tiết kiệm nhất.

**✅ Đáp án đúng: C) Create an Auto Scaling group using an AMI of the application. Use a launch template that configures the Auto Scaling group to scale out and in based on CPU utilization. Attach an Application Load Balancer**
> **Lý do:** ASG với ALB là giải pháp tiêu chuẩn và tiết kiệm nhất cho stateless app - scale in/out tự động theo CPU, ALB phân phối traffic, không cần thay đổi code.

**❌ Tại sao các đáp án khác sai:**
- **A) Deploy two EC2 On-Demand instances + ALB** — Chỉ thêm 1 instance cố định không cho phép dynamic scaling, có thể underutilize lúc thấp điểm.
- **B) Use Lambda and SQS to redesign as serverless** — Redesign sang serverless đòi hỏi nhiều công sức phát triển, không phải giải pháp đơn giản nhất.
- **D) Increase instance size + Route 53** — Scale up không cho phép dynamic scaling. Route 53 không phân phối traffic dựa trên load metrics.

---

### Câu 8: Disaster Recovery với RTO 30 phút, DR không cần hoạt động trừ khi primary fail

**Tình huống:** E-commerce trên EC2 + Aurora PostgreSQL. Cần DR plan cho region-wide outage, RTO 30 phút, DR infrastructure không cần chạy khi primary khả dụng.

**✅ Đáp án đúng: A) Deploy DR infrastructure in second Region with Auto Scaling group desired/maximum capacity set to zero. Convert Aurora to Aurora global database. Use Route 53 active-passive failover**
> **Lý do:** Aurora Global Database đảm bảo replication với độ trễ thấp. ASG với capacity=0 (Pilot Light pattern) tiết kiệm chi phí vì không chạy instances cho đến khi cần failover. Route 53 active-passive tự động chuyển traffic. Đây đáp ứng RTO 30 phút.

**❌ Tại sao các đáp án khác sai:**
- **B) Active-active failover with RDS Cross-Region Read Replicas** — Active-active tốn kém hơn vì cả hai region đều chạy. Read replicas không hỗ trợ write khi failover.
- **C) AWS Backup + CloudFormation templates upon failure** — Tạo infrastructure từ đầu sau khi failure sẽ làm RTO vượt quá 30 phút.
- **D) CloudWatch alarm to increase ASG capacity** — Ít hiệu quả hơn so với Aurora Global Database, thêm độ phức tạp.

---

### Câu 9: ASG scale down ban đêm, nhân viên phàn nàn chậm đầu buổi sáng

**Tình huống:** ASG scale lên 10 giờ làm việc, scale xuống 2 qua đêm. Nhân viên phàn nàn chậm vào đầu ngày làm việc.

**✅ Đáp án đúng: D) Implement a scheduled action that sets the desired capacity to 10 before business hours begin**
> **Lý do:** Scheduled scaling cho phép đặt lịch scale trước khi giờ cao điểm bắt đầu (ví dụ 8:45 sáng), đảm bảo đủ capacity ngay từ đầu buổi sáng mà không tốn chi phí giữ nhiều instances ban đêm.

**❌ Tại sao các đáp án khác sai:**
- **A) Step scaling with lower CPU threshold and shorter cooldown** — Vẫn có độ trễ khi scale up, instances cần thời gian để sẵn sàng, có thể không kịp đầu buổi sáng.
- **B) Scheduled action sets minimum and maximum capacity to 10** — Min/max xác định giới hạn CAN run, không phải số instance MUỐN chạy. Cần dùng desired capacity.
- **C) Target tracking with lower CPU threshold and shorter cooldown** — Tương tự, vẫn có lag time, lại tốn kém hơn.

---

### Câu 10: Monolithic app CPU 100% khi peak, cần giải pháp tiết kiệm nhất

**Tình huống:** Ứng dụng web monolithic trên 1 EC2 instance, CPU 100% khi peak. Cần cải thiện hiệu năng và availability. Chọn 2 bước.

**✅ Đáp án đúng: A) Use AWS Compute Optimizer + E) Create an Auto Scaling group and ALB to scale horizontally**
> **Lý do:** Compute Optimizer gợi ý instance type phù hợp hơn (scale vertically) để cải thiện hiệu năng. ASG + ALB cho phép scale horizontally để cải thiện availability. Kết hợp hai giải pháp này tiết kiệm chi phí nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) Create AMI + launch template** — Tạo AMI và launch template một mình không giải quyết vấn đề scaling hay performance.
- **C) Create Auto Scaling group and ALB to scale vertically** — Scale vertical được thực hiện bằng cách thay đổi instance type, không phải qua ASG hay ALB.
- **D) Use Compute Optimizer for horizontal scaling** — Compute Optimizer dùng để gợi ý instance type (vertical), không liên quan đến horizontal scaling.

---

## AWS Storage

> **Điểm cần nhớ:**
> - **FSx for Windows**: SMB protocol, tích hợp Active Directory, Multi-AZ - cho Windows workloads
> - **FSx for Lustre**: HPC, machine learning, Linux, tích hợp S3 native - cho Linux HPC workloads
> - **EFS**: NFS, shared file system, Linux, multi-AZ - cho nhiều EC2 cùng truy cập
> - **EBS**: block storage, gắn vào 1 EC2 trong 1 AZ (trừ Multi-Attach io1/io2)
> - **Storage Gateway File Gateway**: thay thế NAS on-premises, lưu data trên S3, có local cache
> - **Storage Gateway Volume Gateway (cached mode)**: block storage (iSCSI), data chính trên AWS, cache local cho frequently accessed data
> - **S3 lifecycle**: không thể chuyển sang Standard-IA trong vòng 30 ngày đầu
> - **S3 Multi-Region Access Points**: single global endpoint, tự động route đến S3 bucket gần nhất, không đi qua public internet
> - **Recycle Bin**: bảo vệ EBS snapshots khỏi xóa nhầm, giữ trong khoảng thời gian cấu hình trước khi xóa vĩnh viễn

---

### Câu 1: Windows NAS migration sang AWS - resilient và durable

**Tình huống:** Windows server dùng NAS on-premises. Migrate sang EC2 Windows instances ở nhiều AZ. Cần giải pháp thay thế NAS resilient nhất.

**✅ Đáp án đúng: C) Migrate the file share to Amazon FSx for Windows File Server**
> **Lý do:** FSx for Windows File Server hỗ trợ SMB protocol (giống NAS Windows), tích hợp Active Directory, hỗ trợ Multi-AZ deployment, đây là giải pháp duy nhất cung cấp shared storage resilient cho Windows instances.

**❌ Tại sao các đáp án khác sai:**
- **A) Migrate to Amazon EBS** — EBS không phải shared storage cho multi-AZ deployments.
- **B) Migrate to AWS Storage Gateway** — Storage Gateway lưu file dưới dạng objects trên S3, không phải file share thuần túy.
- **D) Migrate to Amazon EFS** — EFS không hỗ trợ Windows instances (chỉ NFS, Linux).

---

### Câu 2: HPC workload cần hot storage + cold storage - chọn 2

**Tình huống:** HPC application cần hot high-performance parallel storage khi chạy và cold storage khi không dùng. Chọn 2 giải pháp.

**✅ Đáp án đúng: A) Amazon S3 for cold data storage + D) Amazon FSx for Lustre for high-performance parallel storage**
> **Lý do:** FSx for Lustre là giải pháp tối ưu cho HPC workloads (parallel file system), tích hợp native với S3. S3 là lưu trữ lạnh tiết kiệm nhất, và FSx for Lustre có thể đọc/ghi trực tiếp từ S3 bucket.

**❌ Tại sao các đáp án khác sai:**
- **B) Amazon EFS for cold storage** — FSx Lustre tích hợp native với S3, không phải EFS. S3 rẻ hơn EFS cho cold storage.
- **C) Amazon S3 for high-performance parallel storage** — S3 không phải file system, không phù hợp cho HPC parallel workloads.
- **E) Amazon FSx for Windows for high-performance parallel storage** — FSx for Windows dành cho Windows workloads với SMB, không tối ưu cho HPC Linux.

---

### Câu 3: Users chỉ thấy subset documents sau khi migrate sang multi-AZ

**Tình huống:** Ứng dụng upload/share documents, chuyển từ 1 EC2+EBS sang ASG nhiều AZ. Sau đó users chỉ thấy một phần documents.

**✅ Đáp án đúng: C) Copy the data from all EBS volumes to Amazon EFS. Modify the application to save new documents to Amazon EFS**
> **Lý do:** Vấn đề là mỗi EC2 có EBS riêng, không chia sẻ. EFS là shared file system cho phép nhiều EC2 trong nhiều AZ đồng thời đọc/ghi, giải quyết triệt để vấn đề.

**❌ Tại sao các đáp án khác sai:**
- **A) Run a script to synchronize EBS volumes** — Phức tạp, khó đồng bộ real-time, dễ xảy ra race condition.
- **B) Use Sticky Sessions with ALB** — Sticky session chỉ giữ user trên cùng 1 instance, họ vẫn không thấy documents của instance khác.
- **D) Configure ALB to send request to all servers** — Không có cơ chế để biết document nào trên server nào.

---

### Câu 4: HPC Linux cần native file system interface + long-term storage tiết kiệm

**Tình huống:** HPC workload trên EC2 Linux, sinh ra nhiều small output files. Cần native file system interface và lưu trữ dài hạn tiết kiệm.

**✅ Đáp án đúng: A) Amazon FSx for Lustre with Amazon S3**
> **Lý do:** FSx for Lustre cung cấp native file system interface cho Linux, S3 là lưu trữ dài hạn tiết kiệm nhất. FSx for Lustre tích hợp native với S3 - dữ liệu được present như files, kết quả ghi ngược về S3.

**❌ Tại sao các đáp án khác sai:**
- **B) FSx for Windows with S3** — FSx for Windows dành cho Windows, không tích hợp S3.
- **C) EBS with S3 Glacier** — EBS không cung cấp shared high-performance file system interface.
- **D) AWS DataSync with S3 Intelligent-Tiering** — DataSync là công cụ migrate/sync dữ liệu, không phải shared file system.

---

### Câu 5: Mã hóa data trước khi upload S3

**Tình huống:** Cần mã hóa sensitive data trước khi upload lên S3. Bộ phận bảo mật yêu cầu dữ liệu phải được mã hóa trước khi upload.

**✅ Đáp án đúng: B) Use client-side encryption with a master key stored in AWS KMS**
> **Lý do:** Client-side encryption mã hóa data trước khi gửi đến S3. Với key từ AWS KMS, bạn có thể mã hóa tại ứng dụng trước khi upload. Server-side encryption chỉ mã hóa sau khi data đã đến S3.

**❌ Tại sao các đáp án khác sai:**
- **A) Server-side encryption with customer-provided keys** — Mã hóa xảy ra ở phía AWS sau khi upload, không đáp ứng yêu cầu.
- **C) Client-side encryption with S3 managed keys** — Không thể dùng S3 managed keys cho client-side encryption.
- **D) Server-side encryption with keys in KMS** — Mã hóa ở phía AWS, không phải trước khi upload.

---

### Câu 6: Chia sẻ log file 5GB trên S3 với vendor một cách an toàn nhất

**Tình huống:** Log file 5GB trên S3 cần chia sẻ an toàn với vendor bên ngoài để troubleshoot.

**✅ Đáp án đúng: D) Generate a presigned URL and ask the vendor to download the log file before the URL expires**
> **Lý do:** Presigned URL cung cấp quyền truy cập time-limited vào object cụ thể mà không cần tạo tài khoản AWS hay cấp quyền lâu dài. Đây là cách an toàn và đơn giản nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Create access keys with admin account and share** — Cực kỳ nguy hiểm - admin access keys cấp toàn quyền AWS.
- **B) Enable default encryption + public access** — Bucket public thì bất kỳ ai cũng truy cập được, không an toàn.
- **C) Create IAM user for vendor with MFA** — Cần tạo và quản lý account, phức tạp hơn presigned URL.

---

### Câu 7: Windows NAS on-premises cần giảm footprint, tiết kiệm chi phí

**Tình huống:** Windows file server dùng NAS on-premises vài TB. Cần giảm footprint data center và chi phí lưu trữ.

**✅ Đáp án đúng: B) Configure an AWS Storage Gateway file gateway**
> **Lý do:** Storage Gateway File Gateway cho phép on-premises applications truy cập storage trên S3 thông qua file protocols (SMB/NFS). Data được lưu trên S3 (tiết kiệm), local cache cho frequently accessed files.

**❌ Tại sao các đáp án khác sai:**
- **A) Create EFS volume + IPSec VPN** — EFS có thể mount qua VPN nhưng latency cao hơn Storage Gateway và không thay thế NAS protocol trực tiếp.
- **C) Create S3 bucket + S3 gateway endpoint** — S3 object storage không phải file-level storage, gateway endpoint chỉ cho private VPC access.
- **D) Storage Gateway as volume gateway** — Volume gateway dùng block protocols, trong khi NAS dùng file protocols - File Gateway phù hợp hơn.

---

### Câu 8: Windows file share + Active Directory, di chuyển lên AWS

**Tình huống:** Windows file share, users xác thực qua Active Directory. Di chuyển lên AWS, giữ nguyên authentication.

**✅ Đáp án đúng: A) Move the documents and media files to Amazon FSx for Windows File Server**
> **Lý do:** FSx for Windows File Server tích hợp native với Microsoft Active Directory, hỗ trợ SMB protocol, có thể mount từ on-premises qua VPN/DX. Đây là giải pháp duy nhất giữ nguyên authentication system hiện tại.

**❌ Tại sao các đáp án khác sai:**
- **B) Move to Amazon EFS with POSIX permissions** — POSIX permissions khác hoàn toàn với Windows permissions, yêu cầu thay đổi authentication system.
- **C) Move to Amazon FSx for Lustre** — FSx for Lustre không phù hợp cho Windows file server migration.
- **D) Move to S3 with bucket ACLs** — Object storage với ACLs hoàn toàn khác file share với AD authentication.

---

### Câu 9: Disaster recovery + low-latency access cho recent files

**Tình huống:** Cần replicate data lên AWS cho DR. Dùng scripts copy data vào Windows file server on-premises. Cần một số files gần đây truy cập với low latency.

**✅ Đáp án đúng: A) Update the script to copy data to an AWS Storage Gateway for File Gateway virtual appliance**
> **Lý do:** File Gateway hỗ trợ cùng protocols như Windows File Server (SMB), chỉ cần update destination của script. Data chính lưu trên S3, local cache cung cấp low-latency access cho recent files.

**❌ Tại sao các đáp án khác sai:**
- **B) Update script to copy to EBS** — EBS cần EC2 instance đính kèm, không có local cache on-premises.
- **C) Update script to copy to EFS** — EFS không có local cache on-premises.
- **D) Update script to copy to S3 Glacier** — Glacier có retrieval time cao, không đáp ứng yêu cầu low-latency.

---

### Câu 10: S3 lifecycle - truy cập thường 30 ngày đầu, ít dùng 90 ngày, sau đó không cần

**Tình huống:** Objects truy cập thường xuyên 30 ngày, ít dùng 90 ngày tiếp theo, sau đó không cần nữa.

**✅ Đáp án đúng: C) Transition to ONEZONE_IA after 30 days. After 90 days expire the objects**
> **Lý do:** Sau 30 ngày chuyển sang ONEZONE_IA (truy cập ít, tiết kiệm chi phí). Sau 90 ngày tiếp theo (tổng 120 ngày) hết hạn xóa objects vì không còn cần. ONEZONE_IA rẻ hơn STANDARD_IA và phù hợp khi chấp nhận mất data ở 1 AZ.

**❌ Tại sao các đáp án khác sai:**
- **A) Transition to STANDARD_IA after 30 days, then GLACIER after 90 days** — Dùng Glacier thêm chi phí và phức tạp khi cuối cùng objects không còn cần thiết, nên xóa đi.
- **B) Transition to STANDARD_IA then ONEZONE_IA** — Không cần thiết phải giữ objects, nên expire.
- **D) Transition to REDUCED_REDUNDANCY** — Reduced Redundancy không được AWS khuyến nghị dùng nữa.

---

### Câu 11: S3 transactional data, phân tích tuần đầu, sau đó vẫn cần available và highly available

**Tình huống:** Data phân tích tuần đầu, sau đó cần immediate available và highly available cho occasional analysis. Giải pháp tiết kiệm nhất.

**✅ Đáp án đúng: C) Configure a lifecycle policy to transition the objects to S3 Standard-IA after 30 days**
> **Lý do:** Không thể chuyển sang Standard-IA trong 30 ngày đầu (giới hạn kỹ thuật của S3). Standard-IA (không phải One Zone-IA) đảm bảo high availability. Chuyển sau 30 ngày là sớm nhất có thể.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 Standard-IA after 7 days** — Không thể chuyển sang Standard-IA trước 30 ngày.
- **B) S3 One Zone-IA after 7 days** — Cũng không thể trước 30 ngày, và One Zone-IA kém available hơn.
- **D) S3 One Zone-IA after 30 days** — One Zone-IA có availability thấp hơn, không đáp ứng yêu cầu "highly available".

---

### Câu 12: EBS + RDS cần encryption at rest

**Tình huống:** Ứng dụng lưu data tạm trên EBS rồi lưu kết quả vào RDS. Security team yêu cầu mã hóa at rest.

**✅ Đáp án đúng: A) Configure encryption for the Amazon EBS volumes and Amazon RDS database with AWS KMS keys**
> **Lý do:** Data lưu ở cả EBS (tạm thời) và RDS, cần mã hóa cả hai. Bật encryption khi tạo volumes với KMS keys là cách tiêu chuẩn để mã hóa at rest cho cả hai service.

**❌ Tại sao các đáp án khác sai:**
- **B) Use ACM to encrypt connections** — ACM mã hóa data in-transit (TLS/SSL), không phải at rest.
- **C) Use Amazon Data Lifecycle Manager** — DLM quản lý snapshots EBS, không mã hóa data.
- **D) Configure SSL/TLS with KMS CMKs** — Không thể dùng KMS CMKs cho SSL/TLS, và SSL/TLS là mã hóa in-transit không phải at rest.

---

### Câu 13: Block storage on-premises cho medical imaging, cần cloud offload + local low-latency cache

**Tình huống:** Bệnh viện lưu imaging data trên block storage on-premises. Cần offload lên cloud nhưng frequently accessed images phải có low latency.

**✅ Đáp án đúng: A) Use AWS Storage Gateway Volume Gateway in cached mode. Configure cached volumes as iSCSI targets**
> **Lý do:** Volume Gateway cached mode lưu data chính trên AWS, cache local cho frequently accessed data với iSCSI (block storage protocol). Phù hợp cho medical imaging applications cần block-level access với local caching.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 File Gateway with NFS/SMB** — File Gateway cho file-based workloads, không phải block storage. Medical imaging thường cần block-level access.
- **C) AWS Snowball Edge** — Snowball là công cụ data transfer, không phải storage gateway liên tục.
- **D) Tape Gateway + S3 Glacier Instant Retrieval** — Tape Gateway cho backup/archival, không phù hợp cho frequently accessed data.

---

### Câu 14: Nhiều EC2 instances trong ASG cần cùng truy cập 1TB data, ít thay đổi code

**Tình huống:** Python app trên EC2 với EBS 1TB. Muốn deploy lên ASG nhiều instances. Tất cả instances cần truy cập cùng data. Cần giải pháp ít thay đổi code nhất.

**✅ Đáp án đúng: B) Use Amazon Elastic File System (Amazon EFS) and configure it in General Purpose performance mode. Mount the EFS file system on all EC2 instances**
> **Lý do:** EFS là shared file system cho Linux, nhiều EC2 instances trong nhiều AZ có thể mount đồng thời, không cần thay đổi code ứng dụng. General Purpose mode cho low latency.

**❌ Tại sao các đáp án khác sai:**
- **A) FSx for Lustre + S3** — FSx for Lustre cho HPC workloads, không cung cấp long-term storage availability như EFS.
- **C) EC2 instance as NFS server với EBS** — Single point of failure, giảm availability.
- **D) Amazon S3 with REST API** — Cần thay đổi đáng kể application code để dùng S3 API.

---

### Câu 15: 750TB data từ NAS branch office lên S3 Glacier, internet yếu

**Tình huống:** Cần chuyển 750TB từ NAS của branch office lên S3 Glacier. Kết nối internet yếu, không được làm bão hòa đường truyền.

**✅ Đáp án đúng: D) Order 10 AWS Snowball appliances and select an Amazon S3 bucket as the destination. Create a lifecycle policy to transition the S3 objects to Amazon S3 Glacier**
> **Lý do:** Snowball Edge chứa tối đa 80TB usable/thiết bị → cần 10 thiết bị cho 750TB. Data không đi qua internet, phù hợp với internet yếu. Upload vào S3 Standard trước, lifecycle policy chuyển sang Glacier (vì Snowball không hỗ trợ trực tiếp Glacier).

**❌ Tại sao các đáp án khác sai:**
- **A) Site-to-site VPN directly to S3** — Dùng internet, sẽ làm bão hòa đường truyền.
- **B) Snowball direct to S3 Glacier vault** — Snowball không hỗ trợ Glacier là destination trực tiếp.
- **C) Copy directly from NAS to S3** — NAS không mount được vào S3 trực tiếp, và DataSync vẫn dùng internet.

---

### Câu 16: DataSync migrate small files, 1 năm đầu accessed ít, sau đó lưu trữ 7 năm

**Tình huống:** Migrate hàng triệu files nhỏ (~10KB) bằng DataSync sang S3. 1 năm đầu accessed 1-2 lần, cần immediate available. Sau 1 năm archive ít nhất 7 năm.

**✅ Đáp án đúng: D) Configure a DataSync task to transfer the files to S3 Standard-Infrequent Access. Use a lifecycle configuration to transition the files to S3 Deep Archive after 1 year with a retention period of 7 years**
> **Lý do:** S3 Standard-IA phù hợp cho infrequently accessed data cần immediate availability. S3 Glacier Deep Archive là lưu trữ rẻ nhất cho long-term archival (7+ năm). Kết hợp này tiết kiệm nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Group files into large objects then S3 Glacier Instant Retrieval** — Nhóm files thêm overhead, Glacier Instant Retrieval đắt hơn Standard-IA.
- **B) Large objects + S3 Standard-IA then Glacier Instant Retrieval** — Glacier Instant Retrieval đắt hơn Deep Archive cho 7+ năm.
- **C) S3 Glacier Instant Retrieval + S3 Glacier Flexible Retrieval** — Glacier Instant Retrieval không cần thiết, Flexible Retrieval có retrieval time cao.

---

### Câu 17: Windows clustering (active-passive) cho inventory system, multi-AZ, shared block storage

**Tình huống:** Windows Server inventory system cần shared block storage cho active-passive clustering qua nhiều AZ. Cần ít implementation effort nhất.

**✅ Đáp án đúng: A) Deploy Amazon FSx for Windows File Server in Multi-AZ mode. Configure Windows Server failover cluster using FSx as shared storage**
> **Lý do:** FSx for Windows File Server Multi-AZ cung cấp highly available shared storage được thiết kế cho Windows workloads. Tích hợp native với Windows failover clustering, minimal operational complexity.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 with S3 File Gateway** — S3 File Gateway dùng object storage qua file interfaces, không tương thích với Windows failover clustering hay block-level storage.
- **C) Storage Gateway with cached volumes** — Storage Gateway cho hybrid environments, thêm độ phức tạp so với FSx cho AWS-native workloads.
- **D) EFS in Standard mode** — EFS cho Linux workloads, không hỗ trợ Windows failover clustering block-level requirements.

---

### Câu 18: EBS snapshots bị xóa nhầm, cần bảo vệ khỏi accidental deletion

**Tình huống:** Script cleanup vô tình xóa hết EBS snapshots. Cần giải pháp ngăn xóa nhầm mà không giữ snapshots mãi mãi. Ít development effort nhất.

**✅ Đáp án đúng: D) Apply an EBS snapshot retention rule in Recycle Bin to retain snapshots for 7 days before permanent deletion**
> **Lý do:** Recycle Bin là tính năng built-in của AWS, không cần code, cho phép khôi phục snapshots bị xóa nhầm trong khoảng thời gian cấu hình. Đây là giải pháp ít effort nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) IAM policy deny deletion for all users** — Ngăn cả việc xóa hợp lệ, gây chi phí tăng vì không xóa được snapshots cũ.
- **B) Cross-region copy daily** — Tốn kém, phức tạp, không cần thiết khi Recycle Bin là giải pháp đơn giản hơn.
- **C) Amazon Data Lifecycle Manager** — DLM quản lý tạo và xóa snapshots nhưng không bảo vệ khỏi xóa nhầm như Recycle Bin.

---

### Câu 19: S3 Multi-Region, route đến bucket gần nhất, không qua public internet, ít quản lý

**Tình huống:** App dùng S3 ở 2 regions. Cần gửi data đến S3 bucket gần nhất qua private network, failover tự động với ít quản lý S3 nhất.

**✅ Đáp án đúng: D) Set up Amazon S3 to use Multi-Region Access Points in active-active configuration with a single global endpoint. Configure S3 Cross-Region Replication**
> **Lý do:** S3 Multi-Region Access Points cung cấp single global endpoint, tự động route requests đến S3 bucket gần nhất dựa trên network conditions, không đi qua public internet. Kết hợp CRR đảm bảo dữ liệu đồng bộ.

**❌ Tại sao các đáp án khác sai:**
- **A) Active-active with regional endpoints** — Ứng dụng phải tự quản lý routing và failover, tăng complexity.
- **B) Active-passive with Multi-Region Access Points** — Active-passive có delay failover và cần can thiệp thủ công hơn.
- **C) Regional endpoints + cross-account replication** — Không tối ưu routing và cần manual failover.

---

### Câu 20: Static website hosting tối ưu chi phí

**Tình huống:** Website static trên EC2 + ALB, traffic tăng, muốn tối thiểu chi phí.

**✅ Đáp án đúng: A) Move the website to an Amazon S3 bucket. Configure an Amazon CloudFront distribution for the S3 bucket**
> **Lý do:** S3 static website hosting rẻ hơn EC2 nhiều lần. CloudFront CDN cache content ở edge locations, giảm bandwidth cost và latency. Không cần EC2 instances chạy liên tục.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 bucket + ElastiCache** — ElastiCache là in-memory cache, không tối ưu cho static content từ S3.
- **C) AWS Amplify + ALB** — Amplify đã là managed service, không cần ALB.
- **D) AWS Amplify + EC2 for caching** — EC2 cho caching thêm chi phí và phức tạp không cần thiết.

---

## AWS Database

> **Điểm cần nhớ:**
> - **RDS Read Replica**: offload read queries, cần point đến replica endpoint
> - **Aurora Replica**: read replica của Aurora, dùng custom endpoint để route queries đến nhóm replicas cụ thể
> - **Aurora Serverless v2**: scale tự động, phù hợp cho workloads biến động, hỗ trợ relational + transactions
> - **DynamoDB Global Tables**: multi-region replication tự động, on-demand capacity cho workloads không thể dự đoán
> - **DynamoDB Streams**: capture item-level changes, dùng với Lambda để trigger actions (ít overhead nhất)
> - **RDS Proxy**: pooling connections, giảm connection timeouts cho Lambda/serverless apps, không cần thay đổi code
> - **ElastiCache**: in-memory caching, offload read từ RDS, cải thiện read performance đáng kể
> - **RDS backup retention**: automated backups cấu hình qua retention policy; manual snapshots cần quản lý riêng

---

### Câu 1: Business analysts cần read-only SQL queries không ảnh hưởng production

**Tình huống:** Nhiều business analysts chạy read-only SQL queries làm chậm RDS. Phải dùng data mới nhất. Cần giải pháp thay đổi ít nhất.

**✅ Đáp án đúng: D) Create a read replica of the primary database and instruct the business analysts to direct queries to the replica**
> **Lý do:** Read replica cho phép offload queries mà không ảnh hưởng production, data được replicated real-time nên luôn là data mới nhất. Không cần thay đổi web application.

**❌ Tại sao các đáp án khác sai:**
- **A) Export to S3 + Athena** — Data sẽ outdated sau khi export, cần export liên tục.
- **B) Load into Redshift** — Cần ETL pipeline, data sẽ không phải latest.
- **C) Load into ElastiCache** — Yêu cầu thay đổi application code, phức tạp hơn read replica.

---

### Câu 2: Aurora eCommerce - monthly reports làm tăng CPU, giải pháp tiết kiệm nhất

**Tình huống:** Aurora database chạy tốt trừ khi monthly sales reports làm tăng Read Ops và CPU. Cần giải pháp tiết kiệm nhất.

**✅ Đáp án đúng: C) Create an Aurora Replica and use the replica endpoint for reporting**
> **Lý do:** Aurora Replica phục vụ read operations, cho phép reporting chạy trên replica endpoint mà không ảnh hưởng production. Đây là giải pháp đơn giản và tiết kiệm nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Create Amazon Redshift data warehouse** — Tốn kém hơn, cần copy data sang warehouse.
- **B) Modify Aurora to larger instance** — Có thể không giải quyết storage performance, và có thể đắt hơn.
- **D) Enable storage Auto Scaling** — Aurora storage tự động scale, không có tính năng "storage auto scaling" riêng.

---

### Câu 3: Legacy web app MySQL, không quản lý instances hay clusters - chọn 2

**Tình huống:** Legacy web app với web tier, app tier, MySQL. Không muốn quản lý instances hay clusters. Chọn 2 services.

**✅ Đáp án đúng: B) Amazon RDS for MySQL + E) AWS Fargate**
> **Lý do:** RDS là managed service cho MySQL, không cần quản lý instances. Fargate là serverless container service, không cần quản lý EC2 instances hay clusters. Cả hai giải quyết yêu cầu "không quản lý infrastructure".

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon DynamoDB** — NoSQL, không tương thích với relational MySQL database.
- **C) EC2 Spot Instances** — Cần quản lý instances.
- **D) Amazon Kinesis Data Streams** — Service cho streaming data, không phải compute/database.

---

### Câu 4: Lambda + RDS PostgreSQL bị connection timeout khi peak, ít thay đổi code nhất

**Tình huống:** Serverless app (API GW + Lambda + RDS PostgreSQL). Khi peak traffic, nhiều connection timeouts. Cần giải pháp ít thay đổi code nhất.

**✅ Đáp án đúng: B) Enable an RDS Proxy instance on your RDS Database**
> **Lý do:** RDS Proxy pool và share connections với database, Lambda functions connect đến proxy thay vì trực tiếp đến RDS. Không cần thay đổi code. Giải quyết triệt để vấn đề connection exhaustion của Lambda.

**❌ Tại sao các đáp án khác sai:**
- **A) Reduce Lambda concurrency** — Giảm concurrency làm giảm hiệu năng, không giải quyết root cause.
- **C) Change to larger instance class** — Có thể gây downtime (PostgreSQL), RDS Proxy là giải pháp không cần downtime.
- **D) Change to DynamoDB** — Cần thay đổi schema và code đáng kể.

---

### Câu 5: Gaming leaderboard - poor RDS MySQL read performance, ít thay đổi architecture

**Tình huống:** Game leaderboard app dùng RDS MySQL, read performance kém. Cần cải thiện với ít thay đổi architecture nhất.

**✅ Đáp án đúng: A) Use Amazon ElastiCache to cache the database layer**
> **Lý do:** ElastiCache (Redis/Memcached) cache kết quả database reads trong memory, giảm đáng kể số lần đọc database. Phù hợp cho leaderboard - data được đọc thường xuyên nhưng update ít hơn.

**❌ Tại sao các đáp án khác sai:**
- **B) RDS Proxy** — RDS Proxy cải thiện connection pooling, không trực tiếp cải thiện read performance.
- **C) AWS Lambda instead of EC2** — Lambda không phù hợp cho leaderboard (max 15 phút), vấn đề là ở database layer.
- **D) Amazon DynamoDB instead of RDS** — Migration sang DynamoDB thay đổi schema đáng kể.

---

### Câu 6: Python xử lý JSON documents, chạy hàng nghìn lần/ngày, serverless

**Tình huống:** Python app xử lý JSON documents và ghi vào SQL database. Chạy hàng nghìn lần/ngày, muốn serverless, highly available.

**✅ Đáp án đúng: B) Put JSON documents in S3. Create Lambda function to process with Python. Use Amazon Aurora DB clusters to store results**
> **Lý do:** S3 là WORM storage tối ưu cho JSON documents. Lambda scale tự động, hỗ trợ Python native, trigger từ S3 events. Aurora là highly available managed database (6 copies across 3 AZs).

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + EC2 instances for processing + Aurora** — EC2 cần chạy liên tục hoặc spin up/down hàng nghìn lần/ngày - tốn kém và chậm.
- **C) EBS Multi-Attach + EC2 + RDS** — EBS không tối ưu cho WORM, EC2 vẫn có vấn đề scale như trên.
- **D) SQS + ECS EC2 + RDS** — ECS EC2 vẫn cần EC2 management, SQS không phù hợp cho WORM.

---

### Câu 7: DynamoDB - cần alert khi có trading event mới, ít overhead nhất

**Tình huống:** DynamoDB lưu trading data. Cần gửi alert đến 4 teams mỗi khi có trading event mới. Không ảnh hưởng performance. Ít overhead nhất.

**✅ Đáp án đúng: C) Enable Amazon DynamoDB Streams. Subscribe to SNS topic using triggers**
> **Lý do:** DynamoDB Streams capture item-level changes theo thứ tự thời gian. Dùng triggers (Lambda) để publish SNS, SNS gửi đến subscribers của 4 teams. Đây là native solution với ít overhead nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) DynamoDB transactions to notify teams** — Transactions là ACID operations, không có notification mechanism.
- **B) Application publishes to 4 separate SNS topics** — 4 SNS topics thêm overhead, DynamoDB Streams xử lý native.
- **D) CRON job to scan DynamoDB** — CRON job overhead cao hơn DynamoDB Streams, không real-time.

---

### Câu 8: DynamoDB global social media platform, unpredictable workloads, multi-region

**Tình huống:** Social media platform mở rộng sang nhiều quốc gia, cần low latency global, handle unpredictable workloads và regional outages. Tiết kiệm nhất.

**✅ Đáp án đúng: C) Use DynamoDB global tables to replicate data automatically across multiple Regions. Deploy in on-demand capacity mode**
> **Lý do:** Global tables cung cấp automatic multi-region replication cho low latency global access. On-demand capacity mode tự động điều chỉnh theo workload không thể dự đoán - chỉ trả tiền cho những gì dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) Single Region + DynamoDB Streams for cross-region replication** — Custom implementation với Streams tăng overhead, single region không đảm bảo low latency global.
- **B) S3 + Lambda for real-time updates** — S3 không phải transactional database, không phù hợp cho social media data.
- **D) DAX + manual cross-region replication** — DAX chỉ giảm read latency, manual replication thêm operational complexity.

---

### Câu 9: Aurora reporting queries cần route tự động đến 3 replicas có hiệu năng cao hơn

**Tình huống:** Aurora MySQL cluster có 8 replicas. Analytics team cần queries tự động distributed vào 3 replicas có compute/memory cao hơn.

**✅ Đáp án đúng: A) Create and use a custom endpoint that targets the three high-capacity replicas**
> **Lý do:** Aurora custom endpoint cho phép định nghĩa một subset của replicas cho workload cụ thể. Queries được tự động distributed trong group 3 high-capacity replicas mà không ảnh hưởng phần còn lại của cluster.

**❌ Tại sao các đáp án khác sai:**
- **B) Reader endpoint** — Reader endpoint distributes queries across ALL replicas, không giới hạn 3 replicas cụ thể.
- **C) Cluster clone with writer endpoint** — Clone tốn kém, writer endpoint không distribute queries.
- **D) Instance endpoints of three replicas** — Quản lý connections thủ công, không có automatic distribution.

---

### Câu 10: RDS MySQL backup 30 ngày, automated + manual backups

**Tình huống:** RDS MySQL Multi-AZ, cần giữ cả automated và manual backups 30 ngày. Tiết kiệm nhất, ít effort nhất.

**✅ Đáp án đúng: A) Configure RDS backup retention policy to 30 days for automated backups. Use a script to identify and delete manual backups older than 30 days**
> **Lý do:** RDS retention policy áp dụng cho automated backups (dễ dàng). Manual snapshots cần quản lý riêng - một script đơn giản là đủ. Không cần AWS Backup hay Lambda cho use case đơn giản này.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Backup + Lambda for manual backups** — AWS Backup không cần thiết cho automated backups đã có retention policy native. Lambda thêm overhead.
- **C) Disable automated backups + use AWS Backup** — Disable automated backups rủi ro cao, không tiết kiệm.
- **D) CloudWatch Events + Lambda** — Quá phức tạp cho use case đơn giản này.

---

### Câu 11: Fitness app, relational DB, transactions, scale tự động, backup tự động - tiết kiệm nhất

**Tình huống:** Fitness platform cần structured data, transactions, scale tự động cho unpredictable traffic spikes, automated backups, ít quản lý.

**✅ Đáp án đúng: C) Use Amazon Aurora Serverless v2. Enable serverless auto-scaling and configure automated backups to Amazon S3 with a 7-day retention period**
> **Lý do:** Aurora Serverless v2 hỗ trợ relational data và transactions, scale linh hoạt theo workload, tích hợp native với S3 cho automated backups. Pay-per-use tiết kiệm hơn provisioned capacity.

**❌ Tại sao các đáp án khác sai:**
- **A) DynamoDB on-demand + PITR** — DynamoDB là NoSQL, không hỗ trợ relational data và complex transactions.
- **B) EC2 Spot Instances + open-source DB** — Spot Instances có thể bị interrupt, tăng operational complexity.
- **D) RDS MySQL Multi-AZ + provisioned IOPS + Glacier** — Provisioned IOPS tốn kém không cần thiết, Glacier không phù hợp cho backups cần truy cập nhanh.

---

### Câu 12: Healthcare relational DB, read-heavy variable workload - tiết kiệm nhất

**Tình huống:** Healthcare app, relational DB, steady growth, read-heavy với occasional writes. Cần cost-optimize với performance đủ.

**✅ Đáp án đúng: B) Deploy the database on Amazon Aurora Serverless v2 to automatically scale based on actual usage**
> **Lý do:** Aurora Serverless v2 tự động scale capacity theo usage thực tế, pay-per-use. Phù hợp cho variable workloads - không trả tiền cho capacity không dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) RDS with gp3 + read replica** — Read replica thêm cost và management overhead so với Aurora Serverless v2.
- **C) DynamoDB on-demand** — NoSQL, không đáp ứng relational database requirements.
- **D) RDS with magnetic storage + Multi-AZ** — Magnetic storage lỗi thời, performance thấp, không tiết kiệm.

---

## AWS Networking & Content Delivery

> **Điểm cần nhớ:**
> - **Transit Gateway**: hub trung tâm kết nối nhiều VPCs và on-premises, thay thế VPC peering phức tạp
> - **Direct Connect + Transit Gateway**: kết nối nhiều AWS accounts với on-premises qua một Direct Connect, tiết kiệm nhất
> - **AWS Global Accelerator**: static anycast IPs, routing qua AWS global network, deterministic routing đến region gần nhất, automatic failover
> - **Route 53 latency-based routing**: dùng DNS, traffic vẫn qua public internet (khác Global Accelerator)
> - **CloudFront**: CDN, cache static/dynamic content, custom error pages, traffic vẫn qua internet
> - **AWS PrivateLink**: kết nối services giữa VPCs không qua internet, NLB ở provider VPC + endpoint ở consumer VPC
> - **VPC Gateway Endpoint**: cho S3 và DynamoDB, private access không qua internet, miễn phí
> - **AWS Network Firewall**: firewall managed, hỗ trợ domain list rules để block/allow traffic theo URL
> - **VPC CNI plugin cho EKS**: cho phép EKS pods dùng VPC native IPs từ custom subnets

---

### Câu 1: Nhiều AWS accounts mới cần kết nối on-premises qua Direct Connect có sẵn - ít overhead

**Tình huống:** Công ty có Direct Connect đến AWS. Cần thêm nhiều AWS accounts kết nối with on-premises với ít operational overhead và tiết kiệm.

**✅ Đáp án đúng: D) Configure AWS Transit Gateway between the accounts. Assign Direct Connect to the transit gateway and route network traffic to the on-premises servers**
> **Lý do:** Transit Gateway là hub trung tâm, kết nối tất cả VPCs và accounts với nhau và với on-premises qua một Direct Connect duy nhất. Không cần tạo nhiều DX connections riêng lẻ.

**❌ Tại sao các đáp án khác sai:**
- **A) Create Direct Connect in each new account** — Rất tốn kém, mỗi DX connection có chi phí port cao.
- **B) VPC endpoints for all services** — Không thể tạo VPC endpoints cho tất cả services, phức tạp.
- **C) VPN connection between each account and DX VPC** — Không thể dùng AWS managed VPNs như vậy, cần software VPN phức tạp.

---

### Câu 2: Direct Connect - cấu hình nào HIGH RESILIENCY nhất?

**Tình huống:** Cần thiết kế hybrid cloud với Direct Connect có resiliency cao nhất.

**✅ Đáp án đúng: D) Configure DX connections at multiple DX locations**
> **Lý do:** Kết nối từ nhiều DX locations khác nhau đảm bảo nếu một location gặp sự cố, các location khác vẫn hoạt động. Đây là AWS best practice cho highest resiliency.

**❌ Tại sao các đáp án khác sai:**
- **A) DX with encrypted VPN on top** — VPN trên DX tăng security nhưng không tăng resiliency. Encryption không giúp khi DX connection bị đứt.
- **B) Multiple public VIFs on one DX connection** — Virtual interfaces không tăng resiliency vì vẫn phụ thuộc vào cùng một physical connection.
- **C) Multiple private VIFs on one DX connection** — Tương tự, multiple VIFs trên cùng connection không giúp khi connection đứt.

---

### Câu 3: Hai VPCs cần giao tiếp private, không qua internet

**Tình huống:** App trong VPC A cần truy cập ECS cluster ở VPC B. Không qua internet.

**✅ Đáp án đúng: D) Create a Network Load Balancer in one VPC and an AWS PrivateLink endpoint for Amazon ECS in another VPC**
> **Lý do:** PrivateLink cho phép giao tiếp private giữa VPCs. NLB ở provider VPC (VPC B với ECS), PrivateLink endpoint ở consumer VPC (VPC A). Traffic không qua internet.

**❌ Tại sao các đáp án khác sai:**
- **A) NLB and PrivateLink endpoint for ECS in the VPC that hosts the ECS cluster** — Endpoint phải ở consumer VPC (VPC A), không phải provider VPC.
- **B) Gateway endpoint for Amazon ECS** — Gateway endpoints chỉ cho S3 và DynamoDB, không cho ECS.
- **C) Route 53 private hosted zones** — Không cung cấp private connectivity mechanism.

---

### Câu 4: EC2 trong private subnet cần truy cập URL cụ thể, block tất cả traffic internet khác

**Tình huống:** EC2 trong private subnet cần truy cập software repositories qua URL cụ thể. Tất cả internet traffic khác phải bị block.

**✅ Đáp án đúng: A) Configure the route table for the private subnet to route outbound traffic to an AWS Network Firewall firewall then configure domain list rule groups**
> **Lý do:** AWS Network Firewall hỗ trợ domain list rules, cho phép block/allow traffic theo URL/domain. Route table định hướng outbound traffic qua firewall trước khi ra internet.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS WAF web ACL** — WAF bảo vệ ứng dụng khỏi malicious inbound traffic, không kiểm soát outbound traffic từ VPC.
- **C) Security group rules with URLs** — Security groups không hỗ trợ URL rules, chỉ IP/port.
- **D) ALB in front of EC2 + URL-based rule** — ALB nằm trong VPC, không kiểm soát traffic vào/ra VPC.

---

### Câu 5: EC2 + S3, không qua internet, bucket chỉ cho phép VPC access - chọn 2

**Tình huống:** EC2 cần truy cập S3 bucket private, không qua internet, bucket chỉ allow VPC access. Chọn 2 actions.

**✅ Đáp án đúng: A) Create a VPC endpoint for Amazon S3 + B) Apply a bucket policy to restrict access to the S3 endpoint**
> **Lý do:** VPC Gateway Endpoint cho S3 cho phép EC2 truy cập S3 qua AWS private network, không qua internet. Bucket policy với condition `aws:SourceVpce` restrict access chỉ từ VPC endpoint.

**❌ Tại sao các đáp án khác sai:**
- **C) Enable default encryption** — Mã hóa at rest, không kiểm soát access path.
- **D) Create peering connection to S3 VPC** — S3 là public service, không chạy trong VPC, không thể VPC peer.
- **E) Apply IAM policy to VPC peering connection** — Không thể apply IAM policy cho VPC peering connection.

---

### Câu 6: Multi-region ALB, deterministic routing đến region gần nhất, qua AWS global network

**Tình huống:** Web app multi-region sau nhiều ALBs. Cần deterministic routing đến region gần nhất, automatic failover, traffic qua AWS global network.

**✅ Đáp án đúng: A) Configure AWS Global Accelerator and configure the ALBs as targets**
> **Lý do:** Global Accelerator dùng static anycast IPs, tự động route đến point of presence gần nhất, failover tự động, và traffic đi trên AWS global network (không qua public internet) cho consistent performance.

**❌ Tại sao các đáp án khác sai:**
- **B) EC2 Proxy in front of ALB** — Không đảm bảo deterministic routing theo region, tạo bottleneck và không có regional failover.
- **C) Route 53 Alias with latency-based routing** — Route 53 latency routing dùng DNS, traffic vẫn qua public internet, không qua AWS global network.
- **D) CloudFront distribution with multiple origins** — CloudFront phù hợp cho caching content, traffic vẫn qua internet, không qua AWS global network.

---

### Câu 7: Video platform toàn cầu, latency cao khi upload/download - ít effort nhất

**Tình huống:** Video platform có S3 bucket, users bị latency cao khi upload và download. Cần cải thiện với ít implementation effort nhất.

**✅ Đáp án đúng: A) Configure Amazon CloudFront distribution for S3 bucket (download) + Enable S3 Transfer Acceleration (upload)**
> **Lý do:** CloudFront CDN cache content ở edge locations, giảm download latency. S3 Transfer Acceleration dùng AWS edge locations để tăng tốc upload. Cả hai là managed services, ít effort, hiệu quả cao.

**❌ Tại sao các đáp án khác sai:**
- **B) Deploy EC2 in multiple Regions + ALB + Global Accelerator** — Migration sang EC2 phức tạp hơn nhiều so với dùng managed services.
- **C) CloudFront + multiple S3 buckets + replication rules** — Multiple S3 buckets và replication thêm complexity khi S3 Transfer Acceleration đơn giản hơn cho uploads.
- **D) Global Accelerator for S3** — Global Accelerator không hỗ trợ S3 buckets trực tiếp.

---

### Câu 8: University Direct Connect, nhiều department accounts, ít overhead

**Tình huống:** University dùng Direct Connect. Cần thêm nhiều AWS accounts cho các department, tất cả cần truy cập on-premises services. Ít overhead nhất.

**✅ Đáp án đúng: A) Configure AWS Transit Gateway to connect the Direct Connect gateway to the VPCs in the new accounts**
> **Lý do:** Transit Gateway kết nối Direct Connect gateway với nhiều VPCs trong nhiều accounts qua hub trung tâm. Chỉ cần một Direct Connect connection, tất cả accounts kết nối qua Transit Gateway.

**❌ Tại sao các đáp án khác sai:**
- **B) Site-to-Site VPN for each account** — Nhiều VPN connections tốn kém và phức tạp để quản lý.
- **C) VPC peering for each account** — VPC peering không scale tốt cho nhiều accounts, không qua Direct Connect.
- **D) Direct Connect in each account** — Rất tốn kém, mỗi DX connection chi phí port riêng.

---

### Câu 9: EKS pods cần dùng custom subnets trong VPC existing

**Tình huống:** EKS cluster cần pods dùng custom subnets trong VPC existing, giao tiếp secure với resources trong VPC.

**✅ Đáp án đúng: A) Use the Amazon VPC CNI plugin for Kubernetes. Configure the custom subnets in the VPC and associate the subnets with the EKS cluster**
> **Lý do:** VPC CNI plugin cho phép EKS pods nhận IP addresses trực tiếp từ các subnets cụ thể trong VPC, đảm bảo native VPC networking với security group support.

**❌ Tại sao các đáp án khác sai:**
- **B) Transit Gateway** — Transit Gateway kết nối VPCs/networks, không cấu hình subnet cho pods.
- **C) Site-to-Site VPN** — VPN không cần thiết cho resources trong cùng VPC.
- **D) Kubernetes network policies** — Network policies kiểm soát pod-to-pod traffic flow, không cấu hình subnet assignment.

---

### Câu 10: API Kinesis Firehose - survey data, sentiment analysis, lưu 12 tháng

**Tình huống:** Fitness company thu thập survey responses hàng nghìn/ngày. Cần phân tích sentiment và lưu 12 tháng. Giải pháp scalable nhất.

**✅ Đáp án đúng: A) API Gateway → Kinesis Data Firehose → S3 → Lambda (Comprehend) → DynamoDB with TTL 12 months**
> **Lý do:** Kinesis Firehose tự động scale cho data volumes lớn. S3 lưu raw data. Lambda + Comprehend tự động phân tích sentiment không cần manage servers. DynamoDB TTL tự động xóa data sau 12 tháng.

**❌ Tại sao các đáp án khác sai:**
- **B) EventBridge + Step Functions + Lambda** — Thêm complexity không cần thiết so với Kinesis Firehose + S3 đơn giản hơn.
- **C) Amazon Redshift ML** — Redshift cho batch analytics, không tối ưu cho real-time sentiment analysis, đắt hơn.
- **D) On-premises server + custom ML** — Ngược với serverless requirements, tăng operational overhead.

---

### Câu 11: GPS tracking app bị overwhelmed, cần không mất data, scale hiệu quả

**Tình huống:** GPS truck tracking, updates mỗi 5 phút. Khi peak, web app bị overwhelmed và mất data. Cần zero data loss và scale hiệu quả.

**✅ Đáp án đúng: C) Use Amazon SQS queue to store the incoming GPS data. Modify the application to poll the queue for new messages**
> **Lý do:** SQS decouple data ingestion từ processing. GPS devices ghi vào queue, app xử lý theo pace của mình. Không mất data khi app overwhelmed. SQS giữ messages cho đến khi được xử lý.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 bucket + periodic scanning** — S3 không phù hợp cho real-time message queuing, latency cao với periodic scanning.
- **B) Kinesis Data Streams + Lambda** — Kinesis phù hợp cho high-throughput streaming, thêm operational complexity so với SQS.
- **D) DynamoDB + TTL** — DynamoDB không phải message queue, không thiết kế cho use case này.

---

### Câu 12: CloudFront + Route 53 - hiện thị error page tự động khi website down - ít overhead nhất

**Tình huống:** Website EC2 + ALB + Route 53. Cần hiển thị static error page tự động khi website unavailable. Ít operational overhead nhất.

**✅ Đáp án đúng: A) Create a Route 53 alias record for a CloudFront distribution and specify the ALB as the origin. Create custom error pages for the distribution**
> **Lý do:** CloudFront hỗ trợ custom error pages - khi origin (ALB) trả về lỗi, CloudFront tự động trả về custom error page. Không cần can thiệp thủ công, hoàn toàn tự động.

**❌ Tại sao các đáp án khác sai:**
- **B) Route 53 active-passive failover with S3 static website** — Khi failback về website chính, cần can thiệp thủ công.
- **C) Route 53 weighted routing with S3 static website** — Cần tăng weight thủ công khi có vấn đề, delay.
- **D) Route 53 active-active with EC2 hosting error page** — Active-active chia traffic ra cả error page lẫn website thật.

---

## AWS Security, Identity, & Compliance

> **Điểm cần nhớ:**
> - **IAM Permissions Boundary**: giới hạn tối đa permissions mà identity-based policy có thể grant - dùng để kiểm soát developers không leo thang quyền
> - **Security Groups**: stateful, chỉ cần inbound rule là đủ (outbound auto-allow), filter theo IP/port/protocol và security group ID
> - **ECS Task Role (taskRoleArn)**: cấp permissions cho container task, không phải instance role
> - **AWS Secrets Manager**: lưu và tự động rotate database credentials, tích hợp native với Aurora/RDS
> - **Client-side vs Server-side encryption**: client-side mã hóa trước khi gửi đến AWS; server-side mã hóa khi đến AWS
> - **AWS IAM Identity Center + AD Connector**: tích hợp on-premises AD với AWS SSO qua nhiều accounts, ít overhead nhất
> - **Amazon Security Lake**: tập trung security data từ nhiều accounts/regions tự động, chuẩn hóa OCSF
> - **AWS Network Firewall**: kiểm soát outbound traffic theo domain/URL từ VPC

---

### Câu 1: Two-tier web app security groups cần cấu hình - chọn 2

**Tình huống:** Web tier EC2 ở public subnets, database tier SQL Server EC2 ở private subnet. Cấu hình security groups thế nào? Chọn 2.

**✅ Đáp án đúng: A) Web tier SG: inbound 443 from 0.0.0.0/0 + outbound 1433 to DB SG và C) DB tier SG: inbound 1433 from web tier SG**
> **Lý do:** Web tier cần inbound HTTPS (443) từ internet. Web tier cần outbound đến DB port (1433). DB tier cần inbound từ web tier security group (không phải IP, dùng SG reference). Đây là best practice.

**❌ Tại sao các đáp án khác sai:**
- **B) Web tier SG: outbound 443 from 0.0.0.0/0** — Cấu hình ngược, inbound mới là từ internet vào web tier.
- **D) DB tier SG: outbound ports 443 và 1433 to web tier** — DB không cần gửi outbound traffic trên các ports này đến web tier.
- **E) DB tier SG: inbound ports 443 và 1433 from web tier** — DB không cần inbound 443 từ web tier.

---

### Câu 2: Developers có thể attach IAM policies, cần ngăn attach admin policy

**Tình huống:** Developers được phép attach existing IAM policies vào IAM roles. Security team lo ngại họ có thể attach administrator policy.

**✅ Đáp án đúng: D) Set an IAM permissions boundary on the developer IAM role that explicitly denies attaching the administrator policy**
> **Lý do:** Permissions boundary xác định maximum permissions mà role có thể có. Bằng cách set boundary deny attach admin policy, developers không thể leo thang quyền dù được phép attach policies khác.

**❌ Tại sao các đáp án khác sai:**
- **A) SNS alert khi developer tạo policy** — Chỉ thông báo, không ngăn chặn việc attach.
- **B) Service control policies disable IAM** — Disable IAM hoàn toàn ngăn developers làm việc bình thường.
- **C) Prevent developers from attaching any policies** — Quá hạn chế, không đáp ứng yêu cầu cho phép developers làm việc với policies.

---

### Câu 3: ECS application cần permissions đến S3

**Tình huống:** Application trên ECS cần ghi vào S3 bucket. Cần cấp quyền như thế nào?

**✅ Đáp án đúng: C) Create an IAM role with read/write permissions to the bucket and update the task definition to specify the role as the taskRoleArn**
> **Lý do:** ECS Task Role (taskRoleArn) cấp permissions cho containers trong task cụ thể. Đây là best practice - không cần access keys, không cần sửa bucket policy, permissions đúng mức cần thiết.

**❌ Tại sao các đáp án khác sai:**
- **A) Update S3 policy to allow from ECS** — Không thể specify ECS service như một principal trong bucket policy mà không có role.
- **B) Create Access Keys and update task credential ID** — Không có khái niệm "task credential ID" cho access keys.
- **D) IAM policy to IAM group and add container instances** — Không thể add container instances vào IAM group.

---

### Câu 4: IAM Permissions Boundary - developers không được attach admin policy

**Tình huống:** Tương tự câu 2 (câu hỏi lặp lại với wording khác), developers attach policies vào roles, cần ngăn attach admin policy.

**✅ Đáp án đúng: D) Set a permissions boundary on the developer IAM role that denies attaching administrator access**
> **Lý do:** Permissions boundary là cơ chế an toàn nhất và đơn giản nhất để giới hạn maximum permissions, không ảnh hưởng đến các permissions hợp lệ khác của developers.

**❌ Tại sao các đáp án khác sai:**
- **A) Send SNS alert** — Reactive, không preventive.
- **B) Disable IAM using SCPs** — Disable hoàn toàn quá mức cần thiết.
- **C) Assign all IAM duties to security team** — Không linh hoạt, bottleneck cho security team.

---

### Câu 5: EBS + RDS cần encryption at rest (lặp lại từ storage section)

**Tình huống:** Sensitive data trên EBS và RDS, cần mã hóa at rest.

**✅ Đáp án đúng: A) Configure encryption for the Amazon EBS volumes and Amazon RDS database with AWS KMS keys**
> **Lý do:** Mã hóa EBS và RDS at rest với KMS là giải pháp chuẩn, cover cả hai nơi data được lưu.

---

### Câu 6: Aurora PostgreSQL database credentials cần rotate mỗi 30 ngày tự động

**Tình huống:** Game server dùng Aurora PostgreSQL. Security policy yêu cầu credentials được mã hóa và rotate mỗi 30 ngày. Ít overhead nhất.

**✅ Đáp án đúng: A) Use AWS Secrets Manager. Configure Secrets Manager to rotate credentials automatically every 30 days. Update the game server application to retrieve credentials from Secrets Manager**
> **Lý do:** AWS Secrets Manager tích hợp native với Aurora PostgreSQL, hỗ trợ automatic rotation theo schedule, application chỉ cần call Secrets Manager API để lấy credentials mới nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) Parameter Store + custom Lambda for rotation** — Parameter Store không có native integration với Aurora rotation, cần custom Lambda.
- **C) Amazon Cognito** — Cognito cho user identity management, không phải database credential management.
- **D) DynamoDB + Lambda** — DynamoDB không phải secure credential store, custom implementation phức tạp.

---

### Câu 7: Tập trung security data từ nhiều accounts và regions, ít development effort nhất

**Tình huống:** Cần tập trung và phân tích security data từ nhiều AWS accounts và regions. Ít development effort nhất.

**✅ Đáp án đúng: A) Configure Amazon Security Lake to automatically collect, normalize, and store security data in Amazon S3 for analysis**
> **Lý do:** Amazon Security Lake là managed service được thiết kế chuyên để tập trung security data. Tự động collect và normalize data sang OCSF format. Không cần code custom, ít effort nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Glue crawlers + Lake Formation** — Cần thêm effort để setup ingestion pipelines và manage schema.
- **C) RDS + DMS** — DMS cho database migration, không phù hợp cho security data centralization.
- **D) Custom Lambda function** — Custom code cần develop và maintain, nhiều effort nhất.

---

### Câu 8: S3 serverless analytics, encryption + cross-region replication, SQL queries - ít overhead

**Tình huống:** Research org muốn serverless analytics trên S3 data. Cần SQL queries, encryption at rest với KMS, cross-region replication.

**✅ Đáp án đúng: A) New S3 bucket with SSE-KMS multi-Region keys. Configure CRR. Use Amazon Athena to query the data**
> **Lý do:** SSE-KMS với multi-Region keys cho encryption và cross-region replication. Athena là serverless SQL query engine không cần manage cluster. Kết hợp minimal operational overhead.

**❌ Tại sao các đáp án khác sai:**
- **B) SSE-S3 + CRR + Redshift Spectrum** — Redshift Spectrum cần Redshift cluster management, không fully serverless.
- **C) CRR + SSE-S3 + Athena** — SSE-S3 không cung cấp KMS key control, kém security hơn SSE-KMS cho compliance.
- **D) SSE-KMS + Glue + Redshift** — Glue và Redshift thêm management overhead không cần thiết cho simple SQL querying.

---

### Câu 9: Global company tích hợp on-premises Active Directory với nhiều AWS accounts - ít overhead

**Tình huống:** Global retail company dùng on-premises AD. Cần tích hợp với nhiều AWS accounts qua AWS Organizations, role-based access. Ít overhead nhất.

**✅ Đáp án đúng: B) Use AWS Identity Center (IAM Identity Center) integrated with AD Connector to link on-premises AD. Configure permission sets based on AD groups**
> **Lý do:** AD Connector link on-premises AD mà không cần sync/duplicate. IAM Identity Center quản lý access tập trung qua permission sets mapped vào AD groups. Đây là giải pháp ít overhead nhất cho multi-account AD integration.

**❌ Tại sao các đáp án khác sai:**
- **A) AWS Managed Microsoft AD + one-way trust** — Phải manage AWS-hosted directory và maintain trust relationship.
- **C) Individual IAM users for each team member** — Quản lý IAM users individual qua nhiều accounts rất tốn thời gian và error-prone.
- **D) OIDC-compatible identity provider** — Phức tạp hơn, phù hợp cho customer-facing apps hơn là workforce access.

---

## AWS Migration & Transfer

> **Điểm cần nhớ:**
> - **AWS Snowball Edge**: mỗi thiết bị tối đa 80TB usable; 750TB cần 10 thiết bị; offline transfer, không dùng internet
> - **Snowball không hỗ trợ Glacier trực tiếp**: phải đưa vào S3 Standard trước, sau đó dùng lifecycle policy chuyển sang Glacier
> - **AWS DataSync**: chuyển file qua mạng internet/DX/VPN; phù hợp khi internet đủ mạnh
> - **Snowball Edge vs DataSync**: Snowball khi internet yếu/không có; DataSync khi internet đủ

---

### Câu 1: 750TB từ NAS với internet yếu lên S3 Glacier

*(Đã trình bày trong phần AWS Storage - Câu 15)*

---

## AWS Application Integration

> **Điểm cần nhớ:**
> - **Amazon SQS**: message queue để decouple; đảm bảo không mất message; receivers poll queue; phù hợp khi cần buffer và không cần real-time
> - **Amazon SNS**: pub/sub notifications; một message đến nhiều subscribers; push-based
> - **Kinesis Data Streams**: real-time streaming analytics với high throughput; có thể replay events
> - **SQS vs Kinesis**: SQS cho simple queueing/decoupling; Kinesis cho streaming analytics/replay
> - **ECS task separation + SQS**: pattern chuẩn cho decoupling long-running processes

---

### Câu 1: ECS data processing 2 parts, part 2 chậm hơn nhiều - cần decouple

**Tình huống:** ECS application xử lý data 2 phần. Phần 2 chậm hơn nhiều. Cần decouple để backend không bị delay.

**✅ Đáp án đúng: D) Process each part using a separate ECS task. Create an Amazon SQS queue**
> **Lý do:** Tách 2 phần thành ECS tasks riêng, dùng SQS làm buffer giữa chúng. Task 1 ghi message vào SQS khi hoàn thành, Task 2 poll và xử lý khi sẵn sàng. Backend không bị block bởi task 2 chậm.

**❌ Tại sao các đáp án khác sai:**
- **A) Same ECS task + Kinesis Firehose** — Kinesis Firehose cho streaming data, không phải message queue cho decoupling.
- **B) Separate tasks + SNS notification** — SNS phù hợp khi cần notify nhiều services, không phải queue buffering.
- **C) DynamoDB table for part 1 output** — DynamoDB có giới hạn item size, không phải message queue.

---

### Câu 2: GPS tracking app overwhelmed, cần không mất data

*(Đã trình bày trong phần AWS Networking - Câu 11)*

---

## AWS Analytics

> **Điểm cần nhớ:**
> - **Amazon Kinesis Data Streams**: real-time data ingestion, high throughput streaming
> - **Amazon OpenSearch Service**: full-text search và analytics (kế thừa từ Elasticsearch)
> - **Amazon Managed Grafana**: visualization dashboards cho metrics
> - **Amazon Athena**: serverless SQL queries trên S3, không cần manage cluster
> - **Amazon Redshift**: data warehouse cho batch analytics, không tối ưu cho real-time
> - **Amazon Comprehend**: AWS managed ML service cho NLP, sentiment analysis
> - **Amazon Security Lake**: centralize và normalize security data theo OCSF standard

---

### Câu 1: Streaming data từ video devices, near real-time analytics, search, visualization

**Tình huống:** Media company migrate analytics platform từ on-premises. Cần data ingestion, storage, search và visualization AWS-native.

**✅ Đáp án đúng: B) Kinesis Data Streams → Lambda → Amazon OpenSearch Service. Visualization với Amazon Managed Grafana**
> **Lý do:** Kinesis Data Streams cho real-time ingestion. Lambda xử lý và đưa vào OpenSearch. OpenSearch hỗ trợ full-text search và analytics. Managed Grafana tạo dashboards. Đây là stack phù hợp nhất cho near real-time analytics.

**❌ Tại sao các đáp án khác sai:**
- **A) EC2 + S3 + Glue + Athena + QuickSight** — EC2-based ingestion thêm operational overhead. Athena không phù hợp cho near real-time.
- **C) Amazon EMR + DynamoDB + CloudWatch** — EMR cho large-scale batch processing, không real-time streaming. DynamoDB không phải search engine.
- **D) Amazon MSK + Redshift + QuickSight** — Redshift cho batch analytics, không real-time streaming analytics.

---

## Bảng Tóm Tắt Nhanh

### So sánh Storage Services

| Service | Protocol | Use Case | Dùng với Windows? | Multi-AZ? |
|---------|----------|----------|-------------------|-----------|
| EBS | Block (iSCSI) | Single EC2 block storage | Yes | No (1 AZ) |
| EFS | NFS | Shared Linux file system | No | Yes |
| FSx for Windows | SMB | Shared Windows file system + AD | Yes | Yes |
| FSx for Lustre | Lustre | HPC Linux, tích hợp S3 | No | Single AZ |
| S3 | HTTPS/REST | Object storage, static websites | N/A | Yes (default) |
| Instance Store | Block (local) | Temporary high-performance storage | N/A | No |
| Storage Gateway File | NFS/SMB | Hybrid NAS → S3 | Yes (SMB) | N/A |
| Storage Gateway Volume | iSCSI block | Hybrid block storage → AWS | Yes | N/A |

---

### So sánh S3 Storage Classes

| Storage Class | Truy cập | Availability | Min Duration | Use Case |
|---------------|----------|--------------|--------------|----------|
| S3 Standard | Frequent | 99.99% | None | Active data |
| S3 Standard-IA | Infrequent | 99.9% | 30 days | Backup, older data |
| S3 One Zone-IA | Infrequent | 99.5% | 30 days | Re-creatable data |
| S3 Glacier Instant | Rare | 99.9% | 90 days | Archive, ms retrieval |
| S3 Glacier Flexible | Rare | 99.99% | 90 days | Archive, min-hour retrieval |
| S3 Deep Archive | Very rare | 99.99% | 180 days | Long-term archive, 7+ năm |

---

### So sánh Scaling Policies

| Policy | Cơ chế | Phù hợp nhất |
|--------|--------|--------------|
| Target Tracking | Giữ metric ở giá trị target | CPU/memory/request count tự điều chỉnh |
| Step Scaling | Scale theo bước khi alarm | Workloads cần fine-grained control |
| Scheduled Scaling | Scale theo lịch cố định | Biết trước giờ peak (đầu buổi sáng) |
| Predictive Scaling | Dự đoán từ lịch sử | Traffic có pattern đều đặn, dự đoán được |
| SQS-based Scaling | Scale theo queue length | Processing tier cho queue-based workloads |

---

### So sánh Networking Services

| Service | Dùng cho | Đi qua public internet? | Chú ý |
|---------|----------|------------------------|-------|
| Global Accelerator | Multi-region routing, anycast IPs | No (AWS network) | Static IPs, automatic failover |
| CloudFront | CDN, caching, custom errors | Yes (edge locations) | Cache content, custom error pages |
| Route 53 Latency | DNS routing theo latency | Yes (public DNS) | DNS-level routing |
| Transit Gateway | Kết nối nhiều VPCs + on-premises | No | Hub-and-spoke model |
| PrivateLink | Cross-VPC private services | No | NLB ở provider, endpoint ở consumer |
| VPC Gateway Endpoint | S3 và DynamoDB private access | No | Free |
| Direct Connect | On-premises to AWS | No (dedicated line) | Consistent network performance |

---

### So sánh IAM Security Controls

| Control | Mức hoạt động | Dùng khi |
|---------|---------------|---------|
| IAM Policy | Identity hoặc Resource | Cấp/thu hồi permissions cụ thể |
| Permissions Boundary | Identity (user/role) | Giới hạn maximum permissions, ngăn privilege escalation |
| Service Control Policy (SCP) | AWS Organization/OU | Chính sách toàn organization |
| Resource Policy | Resource (S3, SQS...) | Kiểm soát ai truy cập resource |
| Session Policy | Temporary session | Giới hạn permissions trong session tạm |

---

### So sánh Database cho Serverless/Auto-scaling

| Database | Loại | Auto-scale | Transactions | Global |
|---------|------|-----------|--------------|--------|
| Aurora Serverless v2 | Relational SQL | Yes | Full ACID | Via Global Tables |
| DynamoDB on-demand | NoSQL | Yes | Limited | Global Tables |
| RDS Provisioned | Relational SQL | Manual | Full ACID | Read Replicas |
| Aurora Global Database | Relational SQL | Via provisioned | Full ACID | Native multi-region |

---

### So sánh Message/Queue Services

| Service | Model | Replay? | Fan-out? | Best for |
|---------|-------|---------|---------|---------|
| Amazon SQS | Queue (pull) | No | No | Decoupling, buffering |
| Amazon SNS | Pub/Sub (push) | No | Yes (multiple subscribers) | Notifications, fan-out |
| Kinesis Data Streams | Streaming | Yes | Yes | Real-time analytics, high throughput |
| EventBridge | Event bus | No | Yes | Event-driven architectures |
