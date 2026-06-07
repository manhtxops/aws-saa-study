# AWS Solutions Architect Associate - Study Guide

> Tài liệu ôn thi AWS SAA - 65 câu hỏi phân loại theo chủ đề

---

## Mục lục
1. [AWS Networking & Content Delivery](#1-aws-networking--content-delivery)
2. [AWS Management & Governance](#2-aws-management--governance)
3. [AWS Database](#3-aws-database)
4. [AWS Storage](#4-aws-storage)
5. [AWS Compute](#5-aws-compute)
6. [AWS Analytics](#6-aws-analytics)
7. [AWS Application Integration](#7-aws-application-integration)
8. [AWS Migration & Transfer](#8-aws-migration--transfer)
9. [AWS Security, Identity, & Compliance](#9-aws-security-identity--compliance)

---

## 1. AWS Networking & Content Delivery

### Điểm cần nhớ

- **AWS Global Accelerator**: Dùng anycast IP (2 địa chỉ IP cố định), định tuyến qua mạng nội bộ AWS, tối ưu latency và failover tự động. Khác với CloudFront (chỉ cache nội dung tĩnh/động).
- **VPC Gateway Endpoint**: Dành riêng cho DynamoDB và S3. Cần tạo endpoint + cập nhật route table. Không dùng ENI.
- **VPC Peering**: Kết nối trực tiếp giữa 2 VPC (cùng hoặc khác account, khác region). Không single point of failure, không giới hạn bandwidth.
- **CloudFront Price Class**: Có thể giới hạn Edge Locations theo khu vực địa lý để tiết kiệm chi phí.
- **CloudFront Origin Failover**: Tạo origin group với primary + secondary để tăng tính sẵn sàng.
- **AWS PrivateLink**: Kết nối riêng tư giữa VPC và dịch vụ SaaS/AWS khác, không qua internet.
- **Gateway Load Balancer (GWLB)**: Dùng để định tuyến traffic qua security appliance tập trung.
- **Direct Connect + PrivateLink**: Kết hợp để có hiệu năng tối đa khi kết nối on-premises với AWS.
- **Data transfer cost**: Traffic giữa các EC2 trong cùng AZ là miễn phí; cross-AZ có phí.

---

### Câu 1: Multi-region app với 2 IP addresses và low-latency failover

**Câu hỏi:** Ứng dụng cần publish trên nhiều region, chỉ cần whitelist 2 IP, cần định tuyến thông minh cho latency thấp nhất và failover nhanh.

**Các đáp án:**
- A: Launch EC2 behind NLB with static IP address
- B: Launch EC2 behind ALB and use Route 53 failover routing policy
- C: Launch EC2 behind NLB and use AWS Global Accelerator
- D: Launch EC2 behind ALB and use Amazon CloudFront with a pair of static IP addresses

**Đáp án đúng: C - Launch EC2 instances into multiple regions behind an NLB and use AWS Global Accelerator**

> AWS Global Accelerator sử dụng anycast IP (chỉ 2 địa chỉ IP cố định), định tuyến traffic qua mạng toàn cầu của AWS đến endpoint gần nhất. Khi có sự cố ở một region, failover xảy ra tự động mà không cần client cập nhật DNS cache vì IP không thay đổi.

**Tại sao các đáp án khác sai:**
- **A - NLB with static IP**: Có static IP nhưng không định tuyến thông minh để giảm latency - không chọn endpoint gần nhất cho người dùng.
- **B - ALB + Route 53 failover**: Route 53 failover chỉ dạng primary/standby - khi primary down thì mới chuyển sang secondary, không tối ưu latency liên tục.
- **D - ALB + CloudFront với static IP**: CloudFront không thể cấu hình với "một cặp static IP addresses" - điều này không khả thi.

---

### Câu 2: EC2 gọi DynamoDB không qua internet (2 đáp án)

**Câu hỏi:** EC2 trong VPC cần gọi API DynamoDB mà không traverse internet.

**Các đáp án:**
- A: Create a route table entry for the endpoint
- B: Create a gateway endpoint for DynamoDB
- C: Create a new DynamoDB table that uses the endpoint
- D: Create an ENI for the endpoint in each subnet
- E: Create a VPC peering connection between VPC and DynamoDB

**Đáp án đúng: A + B**

> DynamoDB và S3 dùng **gateway endpoint** (không phải interface endpoint). Quy trình: (1) Tạo gateway endpoint cho DynamoDB trong VPC, (2) Cập nhật route table để traffic tới DynamoDB đi qua endpoint này thay vì internet gateway.

**Tại sao các đáp án khác sai:**
- **C**: Không cần tạo DynamoDB table mới - endpoint hoạt động với table hiện có.
- **D**: ENI là của interface endpoint (PrivateLink), không phải gateway endpoint.
- **E**: Không thể tạo VPC peering với DynamoDB vì đây là dịch vụ AWS public, không phải một VPC.

---

### Câu 3: Kết nối an toàn 2 VPC khác account

**Câu hỏi:** Hai VPC (VPC-TEST1, VPC-TEST2) ở 2 account khác nhau cần copy file an toàn, không single point of failure, không giới hạn bandwidth.

**Các đáp án:**
- A: Create VPC gateway endpoint for each EC2 instance
- B: Attach virtual private gateway to both VPCs
- C: Attach Direct Connect gateway to both VPCs
- D: Create a VPC peering connection between VPC-TEST1 and VPC-TEST2

**Đáp án đúng: D - Create a VPC peering connection**

> VPC Peering cho phép kết nối trực tiếp giữa 2 VPC (khác account, khác region) qua private IP. Không có single point of failure, không giới hạn bandwidth đặc biệt.

**Tại sao các đáp án khác sai:**
- **A**: VPC gateway endpoint chỉ dùng cho S3 và DynamoDB, không dùng cho EC2 instances.
- **B**: Virtual private gateway dùng cho VPN connection từ on-premises, không kết nối được 2 VPC.
- **C**: Direct Connect gateway dùng để kết nối Direct Connect với VPC, không có kết nối Direct Connect ở đây.

---

### Câu 4: EC2 private subnet cần expose ra internet

**Câu hỏi:** EC2 ở 3 private subnets cần tiếp cận từ internet với ít effort nhất.

**Các đáp án:**
- A: Tạo AMI và launch instances mới trong public subnets, sau đó tạo ALB
- B: Tạo ALB + associate 3 public subnets cùng AZ với private instances, add private instances vào ALB
- C: Tạo ALB + associate 3 private subnets
- D: Tạo NAT gateway trong public subnet

**Đáp án đúng: B - Tạo ALB với public subnets cùng AZ, add private instances**

> ALB cần được đặt trong public subnets để nhận traffic từ internet. Cách làm: add public subnets (cùng AZ với private subnets) vào ALB, sau đó add private instances làm target. Traffic sẽ đi: Internet -> ALB (public subnet) -> EC2 (private subnet).

**Tại sao các đáp án khác sai:**
- **A**: Không cần tạo AMI mới và launch instances trong public subnet - có thể dùng private instances trực tiếp làm ALB target.
- **C**: ALB phải associate public subnets, không phải private subnets, để nhận traffic từ internet.
- **D**: NAT gateway chỉ cho traffic outbound (EC2 ra internet), không cho traffic inbound từ internet.

---

### Câu 5: Backup website tiết kiệm với Route 53 failover

**Câu hỏi:** Website chính trên EC2 + ALB, cần backup website hiển thị khi website chính down, triển khai tiết kiệm chi phí.

**Các đáp án:**
- A: S3 static website + Route 53 weighted routing
- B: EC2 + ALB ở region khác + Route 53 failover
- C: EC2 + ALB ở region khác + Global Accelerator
- D: S3 static website + Route 53 failover routing policy

**Đáp án đúng: D - S3 static website + Route 53 failover routing**

> Website backup chỉ hiển thị contact details (nội dung tĩnh) nên dùng S3 static website là lựa chọn rẻ nhất. Route 53 failover policy: khi website chính health check fail thì tự động chuyển sang S3 bucket.

**Tại sao các đáp án khác sai:**
- **A**: Weighted routing chia traffic theo tỷ lệ - không phù hợp vì muốn 100% traffic đến primary cho đến khi fail.
- **B**: Dùng EC2 + ALB cho backup rất tốn kém, không cost-effective.
- **C**: Global Accelerator tối ưu performance, không phù hợp cho failover đơn giản và rất đắt.

---

### Câu 6: CloudFront tiết kiệm chi phí cho US/Canada/Mexico

**Câu hỏi:** Static website trên S3, khách hàng chủ yếu ở US/Canada/Mexico, muốn giảm latency tiết kiệm chi phí.

**Các đáp án:**
- A: CloudFront distribution với origins ở US/Canada/Mexico
- B: CloudFront + Lambda@Edge
- C: CloudFront distribution với price class chỉ US/Canada/Mexico
- D: CloudFront distribution với tất cả Edge Locations

**Đáp án đúng: C - CloudFront với price class US/Canada/Mexico**

> CloudFront Price Class cho phép giới hạn Edge Locations được sử dụng theo khu vực địa lý. Chọn "US/Canada/Mexico" sẽ chỉ cache tại các Edge Locations trong khu vực đó, giảm chi phí so với dùng toàn cầu.

**Tại sao các đáp án khác sai:**
- **A**: Origin chỉ cần một nơi; không cần và không thể đặt origins ở nhiều region chỉ để cache.
- **B**: Lambda@Edge dùng để xử lý logic, không cần thiết khi chỉ cần cache nội dung tĩnh.
- **D**: Dùng tất cả Edge Locations sẽ đắt hơn vì cache ở toàn cầu dù người dùng chỉ ở 3 quốc gia.

---

### Câu 7: CloudFront origin failover với S3 cross-region (2 đáp án)

**Câu hỏi:** S3 bucket ở us-east-1 là origin CloudFront, có bản sao ở ap-southeast-1 qua CRR. Cần tăng availability.

**Các đáp án:**
- A: Create an origin for CloudFront for both buckets
- B: Set up failover routing in Route 53
- C: Point Route 53 to the replica bucket
- D: Add an origin for ap-southeast-1 to CloudFront
- E: Create CloudFront origin group (us-east-1 primary, ap-southeast-1 secondary)

**Đáp án đúng: D + E**

> CloudFront Origin Failover: tạo origin group với primary + secondary. Nếu primary (us-east-1) fail hoặc trả về lỗi HTTP, CloudFront tự động chuyển sang secondary (ap-southeast-1). Bước D (add origin) là tiền đề để tạo origin group ở bước E.

**Tại sao các đáp án khác sai:**
- **A**: Chỉ tạo origin riêng lẻ mà không tạo origin group thì không có failover tự động.
- **B**: Route 53 failover routing không phải giải pháp cho CloudFront origin failover.
- **C**: Tương tự B - Route 53 không liên quan đến việc CloudFront chọn origin nào.

---

### Câu 8: Kết nối on-premises với AWS hiệu năng tối đa qua Direct Connect + PrivateLink

**Câu hỏi:** On-premises có 100Mbps internet, cần kết nối VPC và dùng Kinesis Data Firehose, dữ liệu nhiều GB/ngày.

**Các đáp án:**
- A: VPC peering giữa on-premises network và VPC
- B: AWS Snowball Edge (ship thiết bị)
- C: Site-to-Site VPN + BGP routing
- D: Direct Connect 1Gbps + PrivateLink endpoint cho Kinesis

**Đáp án đúng: D - Direct Connect + PrivateLink**

> Direct Connect cung cấp kết nối vật lý 1Gbps ổn định và nhanh hơn nhiều so với internet 100Mbps. PrivateLink tạo interface endpoint cho Kinesis Data Firehose trong VPC, cho phép traffic chạy qua AWS global backbone, bảo mật và hiệu suất cao.

**Tại sao các đáp án khác sai:**
- **A**: VPC peering chỉ tồn tại giữa 2 VPC trong AWS Cloud, không thể dùng cho on-premises.
- **B**: Snowball Edge là giải pháp migration một lần, không phải kết nối thường xuyên.
- **C**: VPN qua internet 100Mbps không đủ bandwidth và độ tin cậy cho multi-GB/day.

---

### Câu 9: Giảm chi phí data transfer giữa EC2 instances

**Câu hỏi:** EC2 instances xử lý genomics data, transfer nhiều data giữa instances. Muốn giảm chi phí transfer.

**Các đáp án:**
- A: Auto Scaling group launch EC2 ở multiple Regions
- B: Dùng Amazon EFA (Elastic Fabric Adapter)
- C: Deploy tất cả EC2 trong cùng AZ
- D: Dùng S3 Transfer Acceleration

**Đáp án đúng: C - Deploy tất cả EC2 trong cùng AZ**

> Data transfer giữa EC2 trong cùng một AZ là **miễn phí**. Cross-AZ transfer có phí ~$0.01/GB. Bằng cách đặt tất cả instances trong cùng AZ, công ty loại bỏ hoàn toàn chi phí cross-AZ transfer.

**Tại sao các đáp án khác sai:**
- **A**: Multi-Region làm tăng chi phí transfer inter-region (đắt hơn cross-AZ nhiều).
- **B**: EFA tối ưu hiệu suất mạng cho HPC, không giảm chi phí transfer.
- **D**: S3 Transfer Acceleration tăng tốc upload/download từ S3, không ảnh hưởng chi phí transfer giữa EC2 instances.

---

### Câu 10: API latency cho khách hàng quốc tế (Global Accelerator)

**Câu hỏi:** API tracking ở eu-west-1, khách hàng ở Asia và South America báo cáo response chậm. Cần cải thiện cost-effectively.

**Các đáp án:**
- A: Direct Connect từ data center khách hàng đến eu-west-1
- B: CloudFront + CachingOptimized managed policy
- C: AWS Global Accelerator với endpoint groups
- D: Deploy EC2 ở Asia và South America + ALB

**Đáp án đúng: C - AWS Global Accelerator**

> Global Accelerator định tuyến traffic từ khách hàng đến AWS edge location gần nhất, sau đó đi qua mạng nội bộ AWS (ổn định, ít congestion) đến eu-west-1. Không cần duplicate infrastructure, chi phí thấp hơn option D.

**Tại sao các đáp án khác sai:**
- **A**: Direct Connect cần cơ sở hạ tầng vật lý đắt tiền, không phù hợp cho nhiều khách hàng phân tán.
- **B**: CloudFront caching chỉ hiệu quả cho nội dung có thể cache. Real-time tracking API trả về dữ liệu khác nhau mỗi lần, caching không giúp ích.
- **D**: Deploy EC2 ở nhiều region tăng chi phí và complexity đáng kể.

---

### Câu 11: Private connectivity đến SaaS provider

**Câu hỏi:** EC2 trong VPC cần communicate với third-party SaaS provider (cũng trên AWS) một cách riêng tư, không qua internet.

**Các đáp án:**
- A: AWS Direct Connect giữa VPC và SaaS provider
- B: AWS PrivateLink để tạo private connection
- C: NAT gateway cho secure outbound communication
- D: AWS VPN connection

**Đáp án đúng: B - AWS PrivateLink**

> PrivateLink tạo interface VPC endpoint cho phép kết nối private đến dịch vụ SaaS/AWS khác mà không cần traffic đi qua internet. Traffic hoàn toàn trong mạng AWS.

**Tại sao các đáp án khác sai:**
- **A**: Direct Connect kết nối on-premises với AWS, không dùng để connect 2 service trong AWS.
- **C**: NAT gateway chỉ cho outbound internet traffic, không private connectivity.
- **D**: VPN thường dùng cho on-premises đến AWS, không optimal cho 2 service trong AWS.

---

### Câu 12: Gateway Load Balancer cho security appliance tập trung

**Câu hỏi:** Nhiều AWS accounts trong Organizations, cần centralized security appliance ở networking account để inspect tất cả inter-service traffic.

**Các đáp án:**
- A: NLB + VPC peering
- B: ALB + PrivateLink
- C: Gateway Load Balancer (GWLB) + GWLB endpoints mỗi service account
- D: Interface VPC endpoints trong networking account

**Đáp án đúng: C - Gateway Load Balancer + GWLB endpoints**

> GWLB được thiết kế đặc biệt để deploy security appliances (firewall, IDS/IPS). GWLB endpoint trong mỗi service account định tuyến traffic qua GWLB -> security appliance -> đích. Transparent với ứng dụng.

**Tại sao các đáp án khác sai:**
- **A**: NLB không được tối ưu cho traffic inspection, VPC peering không có quản lý tập trung.
- **B**: ALB chỉ cho HTTP/HTTPS, không suitable cho routing tất cả loại traffic qua security appliance.
- **D**: Interface endpoints không hỗ trợ routing toàn bộ traffic qua central appliance.

---

### Câu 13: Microservices globally available với serverless

**Câu hỏi:** Non-production app với static frontend + Java backend + MySQL trên EC2. Cần secure, scalable, globally available, ít operational overhead.

**Các đáp án:**
- A: CloudFront + S3 (frontend) + Lambda + API Gateway + Aurora Serverless
- B: Amplify (frontend) + EKS + RDS MySQL với read replica
- C: CloudFront + S3 (frontend) + ECS Fargate + DynamoDB
- D: CloudFront + Amplify (frontend) + Lambda triggered by EventBridge + EC2 Reserved Instance cho DB

**Đáp án đúng: A - CloudFront/S3 + Lambda/API Gateway + Aurora Serverless**

> S3 + CloudFront: globally available, secure, tiết kiệm cho static content. Lambda + API Gateway: serverless, auto-scale, không quản lý server. Aurora Serverless: tự động scale, tương thích MySQL, chi phí theo usage.

**Tại sao các đáp án khác sai:**
- **B**: EKS thêm complexity vận hành. RDS MySQL với read replica không self-scaling như Aurora Serverless.
- **C**: Migrate relational MySQL sang DynamoDB (NoSQL) cần redesign hoàn toàn, không hợp lý.
- **D**: EventBridge để trigger Lambda là không cần thiết, EC2 Reserved Instance cho DB có overhead vận hành cao.

---

## 2. AWS Management & Governance

### Điểm cần nhớ

- **SCP (Service Control Policy)**: Áp dụng cho toàn bộ OU/account trong AWS Organizations. Dùng **deny rule** để chặn (không dùng allow-only vì mặc định đã là implicit deny).
- **Tag Policy**: Bắt buộc tagging standards cho resources trong organization.
- **AWS Control Tower**: Tự động hóa setup multi-account, áp dụng guardrails, dùng AWS RAM để share networking resources.
- **AWS Compute Optimizer**: Cung cấp recommendations tối ưu chi phí cho EC2, Auto Scaling groups, EBS volumes - không cần phân tích thủ công.
- **CloudWatch Detailed Monitoring**: Metrics với granularity 1 phút (mặc định là 5 phút với basic monitoring).

---

### Câu 14: Restrict EC2 instance types trong Organizations

**Câu hỏi:** AWS Organization với OU có nhiều member accounts. Cần restrict chỉ cho phép launch specific EC2 instance types với ít effort nhất.

**Các đáp án:**
- A: SCP với allow rule cho phép specific instance types
- B: SCP với deny rule chặn tất cả trừ specific instance types
- C: IAM policy để deny launching
- D: AWS Resource Access Manager để control launch types

**Đáp án đúng: B - SCP với deny rule**

> SCP áp dụng tập trung cho toàn bộ accounts trong OU - chỉ cần set một lần. Dùng **deny** rule với condition `StringNotEquals` để block tất cả instance types ngoại trừ những type được phép. Allow-only rule không đủ vì cần explicit deny.

**Tại sao các đáp án khác sai:**
- **A**: Allow-only SCP không đủ - cần deny rule vì IAM hoạt động theo mô hình explicit deny overrides allow.
- **C**: IAM policy phải apply trong từng account riêng lẻ - tốn nhiều effort hơn SCP.
- **D**: AWS RAM dùng để share resources giữa accounts, không dùng để restrict permissions.

---

### Câu 15: EC2 tagging compliance trong Organizations (2 đáp án)

**Câu hỏi:** Tất cả EC2 phải có tag `compliance-level` với giá trị `compliant` hoặc `noncompliant`. IAM users không được tạo EC2 thiếu tag hoặc xóa tag sau khi tạo.

**Các đáp án:**
- A: SCP deny tạo EC2 nếu thiếu compliance-level tag
- B: Tag policy enforce compliance-level tag với required values
- C: AWS Config check và auto-remediate
- D: IAM policy deny deletion of tags
- E: Lambda + EventBridge terminate non-compliant instances

**Đáp án đúng: A + B**

> SCP (A) ngăn tạo EC2 khi thiếu tag. Tag Policy (B) enforce tagging standards ở level organization. Kết hợp hai cơ chế này đảm bảo compliance từ lúc tạo resource.

**Tại sao các đáp án khác sai:**
- **C**: AWS Config chỉ detect sau khi tạo, không prevent. Auto-remediation cần Lambda, thêm overhead.
- **D**: IAM policy chỉ áp dụng per-user/role, không enforce organization-wide.
- **E**: Terminate instances là quá mạnh và có thể gây gián đoạn service.

---

### Câu 16: CloudWatch detailed monitoring 1-minute granularity

**Câu hỏi:** Retail company chuẩn bị sales event, cần monitor EC2 và RDS với granularity 1 phút để phát hiện bottleneck nhanh.

**Các đáp án:**
- A: Enable detailed monitoring trên EC2 instances + CloudWatch metrics
- B: CloudWatch Logs Insights + QuickSight
- C: CloudWatch Events rule -> Lambda -> custom metrics
- D: Systems Manager -> logs -> S3 -> Athena

**Đáp án đúng: A - Enable detailed monitoring**

> CloudWatch **Detailed Monitoring** cung cấp metrics với granularity 1 phút (basic monitoring chỉ 5 phút). RDS mặc định đã hỗ trợ 1-minute metrics. Đây là cách đơn giản và trực tiếp nhất.

**Tại sao các đáp án khác sai:**
- **B**: Logs Insights phân tích logs, không cung cấp metrics với 1-minute granularity cho real-time monitoring.
- **C**: Dùng Lambda để collect custom metrics phức tạp và tốn kém hơn việc enable detailed monitoring sẵn có.
- **D**: Athena query logs trong S3 không phải real-time monitoring.

---

### Câu 17: Multi-account với account provisioning tự động

**Câu hỏi:** Mỗi project cần account riêng. Cần tự động tạo account, áp dụng security guardrails, quản lý shared networking (VPN, subnets) tập trung, ít manual effort.

**Các đáp án:**
- A: AWS Control Tower + dedicated networking account + AWS RAM share subnets + Control Tower guardrails
- B: AWS Organizations tạo account thủ công + VPC + AWS RAM + manual security config
- C: AWS Control Tower + VPC mỗi project account + Transit Gateway + AWS Config
- D: AWS Organizations + shared VPC + AWS Firewall Manager + manual routing config

**Đáp án đúng: A - AWS Control Tower + AWS RAM**

> Control Tower tự động hóa account provisioning với guardrails tích hợp sẵn. AWS RAM chia sẻ subnets từ networking account đến project accounts. Đây là solution với ít operational overhead nhất.

**Tại sao các đáp án khác sai:**
- **B**: Manual account setup và security config tốn nhiều effort.
- **C**: Transit Gateway và Config thêm complexity không cần thiết.
- **D**: Firewall Manager + manual routing tốn công hơn Control Tower.

---

### Câu 18: AWS Compute Optimizer cho EC2/ASG/EBS

**Câu hỏi:** EC2 trong Auto Scaling group với EBS volumes. Cần tối ưu chi phí cho EC2, ASG và EBS với minimal manual intervention.

**Các đáp án:**
- A: Configure AWS Compute Optimizer
- B: CloudWatch billing alerts + manual analysis
- C: AWS Cost and Usage Reports -> Athena -> manual queries
- D: Compute Optimizer cho EC2/ASG + Data Lifecycle Manager cho EBS

**Đáp án đúng: A - AWS Compute Optimizer**

> AWS Compute Optimizer phân tích CloudWatch metrics và đưa ra recommendations cho EC2, Auto Scaling groups VÀ EBS volumes - tất cả trong một service, không cần cấu hình riêng lẻ.

**Tại sao các đáp án khác sai:**
- **B**: Yêu cầu manual analysis - không efficient.
- **C**: Cost and Usage Reports cần manual query và analysis.
- **D**: Compute Optimizer + Data Lifecycle Manager là 2 service riêng, phức tạp hơn dùng chỉ Compute Optimizer.

---

## 3. AWS Database

### Điểm cần nhớ

- **Amazon EFS** (trong context database): Cho phép nhiều EC2 truy cập đồng thời qua NFS, scale tự động đến petabytes.
- **Aurora Global Database**: Primary region cho writes, secondary regions cho reads. Latency dưới 1 giây. Dùng khi cần read replica xuyên region.
- **RDS Encryption**: Không thể thay đổi encryption status sau khi tạo. Phải: snapshot -> encrypt copy -> restore to new instance -> dùng DMS để sync data.
- **RDS SSL/TLS**: Download AWS-provided root certificates và dùng khi kết nối. Không thể dùng self-signed cert hoặc enable từ console.
- **RDS Multi-AZ**: High availability trong cùng region, tự động failover. Không improve read performance, không cross-region.
- **RDS Read Replica**: Improve read performance. Chỉ tạo được từ RDS instances (không từ EC2-hosted DB). Không thể tạo encrypted replica từ unencrypted DB.
- **ElastiCache for Redis**: Cache layer tối ưu cho queries vào data ít thay đổi (lazy loading pattern).
- **AWS Backup + RDS**: Combine automated backups (max 35 ngày, point-in-time recovery) với AWS Backup (retention lâu hơn).

---

### Câu 19: Shared storage cho nhiều EC2 (EFS vs EBS)

**Câu hỏi:** EC2 instances tạo và phân tích data. Nhiều instances cần đọc/ghi cùng lúc, dung lượng tăng dần.

**Các đáp án:**
- A: EBS volume mount lên nhiều instances
- B: EFS filesystem mount lên các instances
- C: S3 Glacier
- D: Storage Gateway + Direct Connect

**Đáp án đúng: B - Amazon EFS**

> EFS là NFS-based file system, hỗ trợ **đồng thời nhiều EC2** truy cập, tự động scale không cần provision. Đây là giải pháp lý tưởng cho shared storage.

**Tại sao các đáp án khác sai:**
- **A**: EBS không hỗ trợ multi-attach across instances dễ dàng và có nhiều ràng buộc (Nitro-only, single AZ).
- **C**: S3 Glacier là archival, không dùng cho live access.
- **D**: Storage Gateway dùng cho on-premises, không cần thiết trong này.

---

### Câu 20: Cải thiện read performance cho Australian users (Aurora Global DB)

**Câu hỏi:** MySQL DB ở eu-west-2, web tier ở eu-west-2 và ap-southeast-2. Australian users báo cáo query chậm.

**Các đáp án:**
- A: RDS MySQL + Multi-AZ ở Australian region
- B: DynamoDB global tables
- C: Deploy MySQL mỗi region + ALB
- D: Aurora Global Database + read replicas ở ap-southeast-2

**Đáp án đúng: D - Aurora Global Database + read replicas ap-southeast-2**

> Aurora Global Database: primary (writes) ở UK, secondary read-only regions ở Australia. Replication latency dưới 1 giây. Australian users đọc từ local replica thay vì UK.

**Tại sao các đáp án khác sai:**
- **A**: Multi-AZ chỉ trong cùng region, không cross-region. Không improve performance cho Australian users.
- **B**: DynamoDB global tables là NoSQL, không tương thích với relational MySQL workload.
- **C**: ALB chỉ dùng cho web tier, không thể đặt trước database tier.

---

### Câu 21: SSL/TLS cho RDS MySQL

**Câu hỏi:** RDS MySQL đang encrypt at rest bằng KMS. Cần thêm encryption in transit.

**Các đáp án:**
- A: Enable encryption in transit qua RDS Management Console + KMS key
- B: Add self-signed certificate vào RDS instance
- C: Take snapshot + restore với encryption in transit enabled
- D: Download AWS-provided root certificates, dùng khi connect

**Đáp án đúng: D - Download AWS root certificates**

> RDS tự động tạo SSL certificate khi provision instance. Chỉ cần download root certificate từ AWS (works cho tất cả regions) và cấu hình application để dùng SSL khi kết nối.

**Tại sao các đáp án khác sai:**
- **A**: Không có option enable/disable encryption in transit qua console hoặc dùng KMS key cho SSL.
- **B**: RDS không hỗ trợ self-signed certificates.
- **C**: Không cần tạo instance mới vì SSL certificate đã tự động được tạo.

---

### Câu 22: High availability cho eCommerce (2 đáp án)

**Câu hỏi:** EC2 ở public và private subnets trong 1 AZ duy nhất. Cần HA.

**Các đáp án:**
- A: Tạo subnets trong cùng AZ nhưng VPC khác
- B: EC2 Auto Scaling trong public subnet + ALB
- C: EC2 Auto Scaling + ALB spanning multiple AZs
- D: Subnets mới trong AZ khác + database trên EC2 một AZ
- E: Subnets mới trong AZ khác + migrate DB sang RDS Multi-AZ

**Đáp án đúng: C + E**

> **C**: ASG + ALB trải rộng nhiều AZ đảm bảo web tier HA. **E**: RDS Multi-AZ cung cấp automatic failover cho database tier khi AZ fail.

**Tại sao các đáp án khác sai:**
- **A**: Multiple VPCs không thể load balance giữa nhau.
- **B**: Auto Scaling trong 1 public subnet không HA (vẫn single AZ).
- **D**: Database trên EC2 trong 1 AZ không HA.

---

### Câu 23: Encrypt RDS PostgreSQL đang chạy (không mất data)

**Câu hỏi:** RDS PostgreSQL không mã hóa, cần encrypt toàn bộ data, có nhiều changes, không được mất data.

**Các đáp án:**
- A: Snapshot -> encrypted copy -> new instance từ snapshot -> update app
- B: Tạo encrypted read replica -> promote -> update app
- C: Snapshot -> encrypted copy -> new instance + dùng AWS DMS để sync data
- D: Multi-AZ + enable encryption cho standby -> failover -> delete unencrypted

**Đáp án đúng: C - Snapshot + DMS sync**

> Không thể thay đổi encryption của RDS instance đang chạy. Snapshot -> encrypt copy -> restore. Do có nhiều changes, cần DMS để sync dữ liệu thay đổi từ source (unencrypted) sang destination (encrypted) trong quá trình migration.

**Tại sao các đáp án khác sai:**
- **A**: Thiếu bước sync data - database sẽ bị outdate khi có nhiều changes.
- **B**: Không thể tạo encrypted read replica từ unencrypted DB - replica có cùng encryption status với source.
- **D**: Không thể có encrypted standby của unencrypted primary.

---

### Câu 24: Aurora Global DB cho users ở Europe (tương tự câu 20)

**Câu hỏi:** MySQL trên EC2 ở us-west-1, users ở Europe báo cáo query chậm.

**Đáp án đúng: B - Aurora Global Database + reader endpoint ở Europe**

> Aurora Global DB cho phép đặt read replica ở European region. Application tier ở Europe dùng local reader endpoint thay vì cross-Atlantic query. Lưu ý: không thể tạo RDS Read Replica của database đang chạy trên EC2.

**Tại sao các đáp án khác sai:**
- **A**: Multi-AZ chỉ trong cùng region.
- **C**: RedShift là data warehouse, không phải OLTP database thay thế.
- **D**: Chỉ tạo Read Replica từ RDS managed instances, không từ EC2.

---

### Câu 25: ElastiCache cho movie catalog (ít thay đổi, query nhiều)

**Câu hỏi:** RDS PostgreSQL single-AZ, movie catalog ít thay đổi nhưng query CPU spike. Cần cải thiện performance.

**Đáp án đúng: B - ElastiCache for Redis với lazy loading**

> ElastiCache Redis là in-memory cache, giảm số lần query database cho data ít thay đổi như catalog phim. Lazy loading: cache miss thì query DB và lưu vào cache, lần sau lấy từ cache.

**Tại sao các đáp án khác sai:**
- **A**: DynamoDB + DAX yêu cầu migrate relational data sang NoSQL - quá phức tạp.
- **C**: Read replicas cải thiện throughput nhưng không giảm latency hiệu quả bằng in-memory cache.
- **D**: Aurora Serverless cần thay đổi kiến trúc DB và không optimize cho caching use case này.

---

### Câu 26: RDS backup 120 ngày + point-in-time recovery 10 ngày

**Câu hỏi:** Oracle DB trên RDS, cần backup 120 ngày và point-in-time recovery 10 ngày, ít operational overhead.

**Đáp án đúng: A - RDS automated backups (35 ngày retention + PITR) + AWS Backup (120 ngày)**

> RDS automated backups hỗ trợ point-in-time recovery. Max retention là 35 ngày. AWS Backup có thể extend retention đến 120 ngày. Kết hợp 2 dịch vụ này đáp ứng cả hai yêu cầu.

**Tại sao các đáp án khác sai:**
- **B**: Manual snapshots + Lambda deletion cần nhiều overhead hơn.
- **C**: AWS Backup alone không hỗ trợ PITR - cần native RDS automated backups cho PITR.
- **D**: Export sang S3 + DMS không hỗ trợ PITR.

---

### Câu 27: RDS read replica sizing optimization

**Câu hỏi:** RDS MySQL, peak: primary 60% CPU, read replica 60% CPU. Sau peak: primary vẫn 60%, read replica giảm xuống 25%. Cần tối ưu chi phí.

**Đáp án đúng: B - Resize read replica xuống instance nhỏ hơn, giữ primary như cũ**

> Read replica đang ở 25% CPU sau peak - có thể dùng instance nhỏ hơn. Primary vẫn ở 60% ổn định - không thay đổi để tránh bottleneck.

**Tại sao các đáp án khác sai:**
- **A**: Xóa read replica có thể gây vấn đề khi traffic tăng trở lại.
- **C**: Nâng replica và hạ primary là sai hướng - primary cần giữ nguyên capacity.
- **D**: Xóa replica và nâng primary không cần thiết và tốn kém hơn.

---

## 4. AWS Storage

### Điểm cần nhớ

- **Amazon FSx for Windows**: Thay thế Windows file server farm, hỗ trợ SMB, DFSR, DFS Namespaces, tích hợp Active Directory.
- **Amazon EFS**: NFS protocol, multi-AZ access, Linux only, auto-scale. Tạo mount targets mỗi AZ.
- **EBS Volume Types**:
  - `gp2`: General purpose, burst đến 3,000 IOPS, cost-effective
  - `io1/io2`: Provisioned IOPS, tối đa 64,000 IOPS với Nitro instance, database workloads
  - `st1`: Throughput Optimized HDD, sequential reads
  - `sc1`: Cold HDD, ít access nhất, rẻ nhất
- **Instance Store**: Tốc độ I/O cao nhất, ephemeral (mất khi stop instance), không dùng cho persistent data.
- **S3 Storage Classes**:
  - Standard: Frequent access
  - Intelligent-Tiering: Varying access patterns, tự động di chuyển giữa tiers
  - Glacier Instant Retrieval: Infrequent access, instant retrieval
  - Glacier: Archival
- **Storage Gateway**:
  - File Gateway: NFS/SMB -> S3
  - Volume Gateway: iSCSI block storage
  - Tape Gateway: iSCSI-VTL, thay thế physical tape
- **AWS DataSync**: Sync data từ NAS/NFS/SMB sang S3/EFS/FSx. Dùng qua Direct Connect để đảm bảo performance và security.
- **S3 Intelligent-Tiering**: Tự động optimize chi phí dựa trên access patterns, không cần manual lifecycle rules.
- **CloudFront + S3**: Dùng để distribute file updates globally với latency thấp.

---

### Câu 28: Windows file server DFSR -> AWS

**Câu hỏi:** Windows file server farm dùng DFSR cần migrate lên AWS.

**Đáp án đúng: B - Amazon FSx**

> Amazon FSx for Windows File Server hỗ trợ đầy đủ SMB protocol, DFSR, DFS Namespaces. Đây là thay thế trực tiếp cho Windows file server farm.

**Tại sao các đáp án khác sai:**
- **A - EFS**: Chỉ hỗ trợ Linux, không tương thích Windows DFSR.
- **C - S3**: Object storage, không phải file system, không thay thế Windows file server.
- **D - Storage Gateway**: Dùng để kết nối on-premises với cloud, không thay thế file server hoàn toàn.

---

### Câu 29: Thay thế physical backup tapes (Storage Gateway Tape)

**Câu hỏi:** Cần thay physical backup tapes, giữ nguyên backup applications và workflows.

**Đáp án đúng: A - Storage Gateway iSCSI-VTL (Tape Gateway)**

> Tape Gateway emulate physical tape library qua iSCSI-VTL interface. Backup applications (Veeam, Commvault, etc.) tiếp tục hoạt động bình thường mà không cần thay đổi workflow.

**Tại sao các đáp án khác sai:**
- **B/C - EFS với NFS hoặc iSCSI**: EFS là file system, không phải virtual tape library, không compatible với tape backup workflows.
- **D - Storage Gateway với NFS**: NFS dùng cho File Gateway, không phải Tape Gateway. Không thay thế tape.

---

### Câu 30: Windows DFSR migration (câu tương tự 28)

**Đáp án đúng: D - Amazon FSx** (Lý do tương tự câu 28)

---

### Câu 31: Video processing với I/O cao nhất + lưu trữ lâu dài

**Câu hỏi:** 5TB video processing (I/O tối đa), 400TB lưu trữ bền vững, 800TB archival.

**Đáp án đúng: A - Instance Store (processing) + S3 (durable storage) + S3 Glacier (archival)**

> Instance Store: IOPS tốt nhất có thể (local NVMe/SSD). S3: 99.999999999% durability. S3 Glacier: cheapest cho long-term archival.

**Tại sao các đáp án khác sai:**
- **B**: EBS không đạt I/O performance như Instance Store.
- **C**: EFS ít bền hơn S3 và tốn tiền hơn. S3 không phải archival tốt nhất.
- **D**: EBS và EFS không optimal cho các use case này.

---

### Câu 32: CloudFront cho dynamic website on-premises

**Câu hỏi:** Dynamic website on-premises ở US, muốn optimize performance cho European users, backend phải giữ ở US.

**Đáp án đúng: D - CloudFront với custom origin pointing đến on-premises servers**

> CloudFront hỗ trợ **custom origin** (có thể là on-premises server). CloudFront cung cấp persistent TCP connections, SSL optimizations, và định tuyến qua AWS global network đến Edge Locations gần người dùng.

**Tại sao các đáp án khác sai:**
- **A**: Lambda@Edge không dùng để direct traffic đến on-premises origins.
- **B**: Chỉ migrate lên EC2 ở US không giúp European users có trải nghiệm tốt hơn.
- **C**: S3 chỉ host **static** websites, không dynamic content.

---

### Câu 33: NFS-based backup on-premises (Storage Gateway File Gateway)

**Câu hỏi:** Factory có NAS với NFS, cần daily offsite backup.

**Đáp án đúng: A - Storage Gateway file gateway hardware appliance -> S3**

> File Gateway hardware appliance: thiết bị vật lý pre-loaded, mount được qua NFS. Tự động replicate data lên S3. Không cần thay đổi application.

**Tại sao các đáp án khác sai:**
- **B/C - Volume Gateway**: Block storage (iSCSI), không phải NFS/file-based.
- **D - IPSec VPN + EFS**: Phức tạp hơn Storage Gateway. Cần manage sync thủ công.

---

### Câu 34: EFS cho Linux EC2 multi-AZ

**Câu hỏi:** Fleet EC2 Linux trong nhiều AZs, cần storage accessible đồng thời, NFS protocol.

**Đáp án đúng: B - EFS với mount targets trong mỗi AZ**

> EFS hỗ trợ NFS, multiple instances đồng thời, tạo mount targets mỗi AZ để giảm latency. Highly scalable và easy to implement.

**Tại sao các đáp án khác sai:**
- **A**: S3 không hỗ trợ NFS protocol và gateway endpoint không phải cho NFS.
- **C**: EBS Multi-Attach không hoạt động across AZs.
- **D**: RDS không phải storage solution cho NFS.

---

### Câu 35: S3 Intelligent-Tiering cho varying access patterns

**Câu hỏi:** Datasets truy cập hàng ngày hoặc không dùng trong tuần/tháng, cần durable, cost-effective, không ảnh hưởng availability cho frequent access.

**Đáp án đúng: A - S3 Intelligent-Tiering**

> S3 Intelligent-Tiering tự động chuyển objects giữa access tiers dựa trên patterns. Không có retrieval fee cho Frequent Access tier. Duy trì 99.999999999% durability.

**Tại sao các đáp án khác sai:**
- **B**: EFS tối ưu cho file workloads, không cho object storage với varying access patterns.
- **C**: Glacier Instant Retrieval là archival, không phù hợp cho data accessed daily.
- **D**: FSx for Lustre là HPC file system, quá phức tạp và đắt cho use case này.

---

### Câu 36: CloudFront để distribute software updates toàn cầu

**Câu hỏi:** Software updates trong S3 us-east-1, factories toàn cầu report download chậm.

**Đáp án đúng: B - S3 + CloudFront distribution + signed URLs**

> CloudFront cache files tại Edge Locations toàn cầu, giảm latency đáng kể. Signed URLs bảo mật access. Setup đơn giản, ít operational overhead.

**Tại sao các đáp án khác sai:**
- **A**: S3 Transfer Acceleration tăng tốc upload, không hiệu quả bằng CloudFront caching cho download.
- **C**: Dùng Outposts servers làm S3 endpoints phức tạp và tốn kém.
- **D**: S3 CRR nhiều buckets tăng overhead quản lý.

---

## 5. AWS Compute

### Điểm cần nhớ

- **On-Demand Capacity Reservations**: Reserve capacity trong AZ cụ thể, không cần 1-3 year commitment, không auto-provide discount. Đảm bảo capacity luôn available.
- **Regional Reserved Instances**: Discount nhưng KHÔNG reserve capacity.
- **Savings Plans**: Discount theo commitment usage, KHÔNG reserve capacity.
- **EBS io1/io2**: Max 64,000 IOPS với Nitro instance (50 IOPS/GiB ratio).
- **gp2**: Burst đến 3,000 IOPS, 3 IOPS/GiB baseline, cost-effective cho general workloads.
- **Amazon EKS + Fargate**: Serverless containers, không manage EC2 nodes. Dùng Fargate profiles.
- **Amazon EKS + IRSA**: IAM Roles for Service Accounts - assign IAM roles đến Kubernetes service accounts (pod-level permissions).
- **AWS Batch**: Managed batch job processing, tích hợp Step Functions cho orchestration.
- **AWS Fargate + ECS + EventBridge Scheduler**: Serverless container scheduling, tránh dùng EC2.
- **Auto Scaling + SQS**: Scale EC2 dựa trên SQS queue depth (ApproximateNumberOfMessages metric).

---

### Câu 37: Capacity reservation cho analytics workload

**Câu hỏi:** Analytics job chạy vài giờ mỗi đêm, 5 ngày/tuần, không thể interrupt, cần ít nhất 1 năm. Đảm bảo EC2 sẵn sàng khi cần.

**Đáp án đúng: D - On-Demand Capacity Reservations**

> Capacity Reservations đảm bảo capacity **luôn available** tại AZ cụ thể. Không cần 1-year commitment, có thể cancel anytime. Đây là cách duy nhất đảm bảo capacity available khi cần.

**Tại sao các đáp án khác sai:**
- **A - Savings Plans**: Discount theo usage, KHÔNG reserve capacity.
- **B - On-Demand Instances**: Không reserve capacity, có thể không available khi cần.
- **C - Regional Reserved Instances**: Discount billing, nhưng KHÔNG guarantee capacity.

---

### Câu 38: Open-source container orchestration (EKS vs ECS)

**Câu hỏi:** Company dùng containers on-premises, muốn migrate lên AWS với same configuration/tools, cloud-agnostic.

**Đáp án đúng: A - Amazon EKS với EKS worker nodes**

> Kubernetes là open-source và cloud-agnostic. EKS là managed Kubernetes service, hoàn toàn compatible với on-premises Kubernetes clusters. Không cần modify code khi migrate.

**Tại sao các đáp án khác sai:**
- **B - EC2 cluster placement group**: Không phải container orchestration, không cloud-agnostic.
- **C - ECS Fargate**: ECS là AWS-proprietary, không open-source, không cloud-agnostic.
- **D - ECS với EC2**: Tương tự C, ECS là AWS-specific.

---

### Câu 39: High Availability cho ASG single AZ

**Câu hỏi:** 6 EC2 trong ASG ở 1 AZ, có ALB. Cần HA mà không modify application.

**Đáp án đúng: B - Modify ASG để dùng 2 instances mỗi 3 AZ**

> ASG và ALB đã có sẵn, chỉ cần enable multiple AZs. Đây là minimal change để đạt AZ-level fault tolerance.

**Tại sao các đáp án khác sai:**
- **A**: CloudFront không tạo HA cho application, dùng cho content delivery.
- **C**: Launch template là để tạo instances, không đạt HA bằng multi-region (ASG không thể span regions).
- **D**: ASG không thể launch instances ở multiple Regions.

---

### Câu 40: 64,000 IOPS trên single EBS volume

**Câu hỏi:** Database cần 64,000 IOPS, nếu có thể trên 1 EBS volume.

**Đáp án đúng: C - Nitro-based EC2 + EBS Provisioned IOPS SSD (io1) với 64,000 IOPS**

> io1 volume hỗ trợ tối đa 64,000 IOPS khi dùng với Nitro-based instances (50 IOPS/GiB). Đáp ứng yêu cầu single volume.

**Tại sao các đáp án khác sai:**
- **A - I3 instance store**: Instance store không persistent, không phù hợp cho production database.
- **B - 4x gp2 volumes RAID 0**: gp2 max 16,000 IOPS/volume, phức tạp không cần thiết khi io1 đáp ứng được.
- **D - 2x io1 volumes**: Không cần 2 volumes, 1 io1 volume đã đủ 64,000 IOPS.

---

### Câu 41: EBS gp2 cho workload nhỏ với burst IOPS

**Câu hỏi:** 250GB storage, ít dùng, spike không thường xuyên, peak 3,000 IOPS, cost-effective.

**Đáp án đúng: B - EBS gp2**

> gp2 có khả năng burst đến 3,000 IOPS, phù hợp cho workloads ít dùng có spike nhỏ. Cost-effective hơn io1 cho use case này (250GB * 3 = 750 IOPS baseline, burst đến 3,000).

**Tại sao các đáp án khác sai:**
- **A - sc1**: Cold HDD, không burst đến 3,000 IOPS.
- **C - io1**: Đắt hơn không cần thiết cho 3,000 IOPS (io1 tối ưu cho 64,000 IOPS).
- **D - st1**: Throughput Optimized HDD cho sequential reads, không burst đến 3,000 random IOPS.

---

### Câu 42: EKS với Fargate - least operational overhead

**Câu hỏi:** Trading app trên Kubernetes on-premises cần migrate lên EKS, muốn tránh manage underlying compute infrastructure.

**Đáp án đúng: C - AWS Fargate với EKS Fargate profile**

> Fargate là serverless compute cho containers. Không cần provision hoặc manage EC2 nodes. AWS quản lý toàn bộ infrastructure.

**Tại sao các đáp án khác sai:**
- **A - Self-managed EC2**: Cần manual provisioning, patching, scaling - overhead cao nhất.
- **B - Managed node groups**: Ít overhead hơn self-managed nhưng vẫn cần manage EC2 nodes (patching, scaling).
- **D - Spot Instances**: Có thể bị interrupt, không đảm bảo cho trading application.

---

### Câu 43: Media processing với AWS Batch + Step Functions

**Câu hỏi:** Video processing jobs lớn, cần scalable, ít manual intervention, orchestration đơn giản, không manage infrastructure.

**Đáp án đúng: B - AWS Batch + Step Functions + S3**

> AWS Batch tự động manage infrastructure, scale theo workload, tối ưu cho batch jobs. Step Functions orchestrate workflow. S3 cho large output files.

**Tại sao các đáp án khác sai:**
- **A - ECS Fargate + SQS**: SQS cho orchestration không tốt bằng Step Functions, thêm complexity.
- **C - Lambda + EC2**: Lambda có 15 phút timeout, không phù hợp cho video processing dài. EC2 thêm overhead.
- **D - Spot Instances + Step Functions + EFS**: Spot có thể bị interrupt cho long-running jobs.

---

### Câu 44: EKS Pod-level IAM permissions (IRSA)

**Câu hỏi:** EKS cluster, management dashboard pods cần access DynamoDB only, reporting service pods cần access S3 only.

**Đáp án đúng: B - IRSA (IAM Roles for Service Accounts) với separate Kubernetes service accounts**

> IRSA assign IAM roles đến Kubernetes service accounts (Pod-level granularity). Management dashboard pods -> service account A -> IAM role với DynamoDB access. Reporting pods -> service account B -> IAM role với S3 access.

**Tại sao các đáp án khác sai:**
- **A - EC2 instance profile với cả 2 policies + Kubernetes namespaces**: Instance profile áp dụng cho tất cả pods trên node, không phân biệt được. Kubernetes namespaces không enforce IAM permissions.
- **C - Shared service account**: Một shared service account không cô lập permissions giữa các pods.
- **D - RBAC + ConfigMaps cho IAM credentials**: Lưu IAM credentials trong ConfigMaps là không bảo mật. RBAC không enforce AWS IAM permissions.

---

### Câu 45: Fargate + EventBridge Scheduler cho scheduled job

**Câu hỏi:** Critical data analysis job, mỗi thứ Sáu tối, ít nhất 2 giờ, stateful, không interrupt. Minimize operational overhead.

**Đáp án đúng: A - Fargate (ECS) + EventBridge Scheduler**

> Fargate serverless - không manage compute. EventBridge Scheduler trigger task theo schedule. Fargate không bị interrupt như Spot instances.

**Tại sao các đáp án khác sai:**
- **B - Lambda + EventBridge**: Lambda max 15 phút - không đủ cho 2+ giờ job.
- **C - EC2 On-Demand + cron**: Cần manage EC2 instance - overhead cao hơn Fargate.
- **D - EMR Spot + Step Functions**: Spot instances có thể bị interrupt, không phù hợp cho stateful jobs.

---

### Câu 46: SQS + ECS cho ML image processing service

**Câu hỏi:** ML model 500MB memory, RESTful API cho individual/batch requests, unpredictable traffic patterns.

**Đáp án đúng: C - SQS queue + ECS services + auto scaling theo queue length**

> SQS decouple API từ processing. ECS services xử lý async. Auto scaling theo queue length đảm bảo scale khi cần. ML models 500MB quá lớn cho Lambda (max 10GB memory nhưng cold start cũng là vấn đề).

**Tại sao các đáp án khác sai:**
- **A - NLB + EKS**: Complex hơn, không handle asynchronous batch tốt bằng SQS.
- **B - ALB + Lambda**: Lambda không optimal cho 500MB ML model loads và batch requests lớn.
- **D - EventBridge + Lambda**: EventBridge không phù hợp cho high-frequency batch image processing.

---

### Câu 47: Gateway Load Balancer cho security appliance (câu 12 phần networking - xem phần networking)

---

## 6. AWS Analytics

### Điểm cần nhớ

- **Kinesis Data Streams**: Real-time streaming, ordered per shard. Dùng partition key để group records theo device/ID.
- **Kinesis Data Firehose**: Delivery stream, không thể lưu vào EBS (chỉ S3, Redshift, OpenSearch, Splunk).
- **Kinesis vs SQS**: Kinesis tốt hơn cho real-time streaming. SQS tốt hơn cho decoupled messaging.
- **AWS Glue**: Managed ETL service, hỗ trợ security configurations với KMS keys.
- **EMR Runtime Roles**: Pod-level permissions cho EMR jobs, fine-grained access control.

---

### Câu 48: IoT sensors với ordering per device

**Câu hỏi:** IoT sensors từ nhiều stores, dữ liệu real-time, ordered per device, lưu để process sau.

**Đáp án đúng: A - Kinesis Data Streams (partition key per device) + Kinesis Data Firehose -> S3**

> Partition key per device đảm bảo records từ cùng device vào cùng shard -> ordering maintained. Firehose deliver vào S3 để lưu trữ.

**Tại sao các đáp án khác sai:**
- **B - Kinesis Streams (shard per device) + Firehose -> EBS**: Không thể save từ Kinesis vào EBS.
- **C/D - SQS**: SQS không efficient cho streaming real-time IoT data (độ trễ cao hơn Kinesis).

---

### Câu 49: Kinesis + Lambda cho near-real-time data ingestion

**Câu hỏi:** Partner company gửi data near-real-time, EC2 bị 503 errors khi traffic spike.

**Đáp án đúng: B - Kinesis Data Streams (ingest) + Lambda (process)**

> Kinesis buffer và xử lý data real-time ở quy mô lớn. Lambda scale tự động theo lượng records trong stream. Loại bỏ điểm bottleneck là EC2.

**Tại sao các đáp án khác sai:**
- **A - API Gateway + quota**: Quota limit sẽ gây thêm errors cho partner, không giải quyết vấn đề.
- **C - SQS + EC2**: SQS không tối ưu cho near-real-time; EC2 vẫn là bottleneck.
- **D - SNS + Lambda**: SNS không phải real-time data ingestion solution.

---

### Câu 50: AWS Glue ETL với client-specific KMS encryption

**Câu hỏi:** ETL cho nhiều clients, mỗi client cần encryption key riêng, encrypt during processing và at rest in S3.

**Đáp án đúng: C - AWS Glue individual ETL jobs + security configuration với client-specific KMS keys (SSE-KMS)**

> Glue security configurations attach KMS keys cho encryption during processing và khi lưu vào S3. Separate jobs mỗi client đảm bảo isolation và client-specific encryption.

**Tại sao các đáp án khác sai:**
- **A - Single ETL pipeline**: Shared pipeline với tagging logic phức tạp, dễ gây lỗi.
- **B - EMR cluster mỗi client**: Quá tốn kém và operational overhead cao.
- **D - Centralized EMR + TLS + SSE-S3**: TLS chỉ mã hóa in transit, không trong quá trình processing. SSE-S3 dùng AWS keys, không phải client-specific.

---

### Câu 51: EMR Runtime Roles cho fine-grained access control

**Câu hỏi:** EMR cluster cho nhiều departments, mỗi department chỉ access services riêng của họ. Block IMDSv2 access.

**Đáp án đúng: B - EMR Runtime Roles**

> EMR Runtime Roles enforce granular permissions ở job/workload level (không phải instance level). Mỗi submitted job dùng specific runtime role với chỉ permissions cần thiết.

**Tại sao các đáp án khác sai:**
- **A - VPC interface endpoints**: Restrict network access, không phải application-level permissions.
- **C - EC2 instance profiles**: Instance-level permissions áp dụng cho tất cả pods/jobs trên instance.
- **D - EMR security configuration + application-specific IAM roles**: Security configurations không provide granular per-workload access control.

---

## 7. AWS Application Integration

### Điểm cần nhớ

- **SQS Priority Queue**: Dùng **separate queues** mỗi priority level, application layer poll paid queue trước.
- **SQS FIFO**: Đảm bảo ordering, không prioritize messages.
- **SQS Dead-Letter Queue (DLQ)**: Lưu failed messages để retry sau, không ảnh hưởng messages khác.
- **SQS visibility timeout**: Thời gian message bị "invisible" sau khi consumer nhận.
- **SQS long polling vs short polling**: Long polling giảm API calls, không ảnh hưởng prioritization.
- **SQS resource-based policy**: Cho phép cross-account access đến specific queue.
- **SNS**: Pub/sub, fan-out đến nhiều subscribers. Không queue, không retry.
- **SQS + EC2 Auto Scaling**: Scale based on `ApproximateNumberOfMessages` metric.
- **Amazon MQ**: Legacy message broker, phù hợp cho JMS/AMQP protocols.

---

### Câu 52: SQS cho eCommerce order processing

**Câu hỏi:** eCommerce 3-tier, middle tier dùng SQS, delays khi busy. Cách giải quyết hiệu quả nhất.

**Đáp án đúng: B - EC2 Auto Scaling scale out dựa trên SQS queue depth**

> Bottleneck là middle tier không đủ instances để process messages. Scale out dựa trên số messages trong SQS queue (backlog per instance) là cách trực tiếp nhất.

**Tại sao các đáp án khác sai:**
- **A - Thay SQS bằng Kinesis Firehose**: Vấn đề là processing capacity, không phải queuing mechanism.
- **C - DAX cho DynamoDB**: DynamoDB đã có Auto Scaling, không phải bottleneck.
- **D - CloudFront**: Cache web responses, không giải quyết order processing delays.

---

### Câu 53: SQS priority queues (free vs paid)

**Câu hỏi:** 2 tiers service (free/paid), paid users được process trước.

**Đáp án đúng: C - Separate SQS Standard queues cho mỗi tier, EC2 poll paid queue trước**

> Best practice: 2 queues riêng biệt cho 2 priority levels. Application logic: luôn drain paid queue trước khi poll free queue.

**Tại sao các đáp án khác sai:**
- **A - 1 SQS standard + batching/short polling**: Batching không liên quan đến priority.
- **B - 2 SQS FIFO + short/long polling**: Polling type không liên quan đến priority. FIFO chỉ preserve order, không prioritize.
- **D - 1 SQS FIFO**: FIFO queues không support message prioritization.

---

### Câu 54: SQS cross-account access với least privilege

**Câu hỏi:** Partner company (AWS account riêng) cần send messages vào 1 SQS queue.

**Đáp án đúng: D - Update permission policy trên SQS queue grant sqs:SendMessage cho partner's AWS account**

> Resource-based policy trên SQS queue: chỉ grant `sqs:SendMessage` cho partner's account ID. Principle of least privilege.

**Tại sao các đáp án khác sai:**
- **A - Create user + share credentials**: Cấp access cho tất cả SQS queues, không least privilege. Sharing credentials là insecure.
- **B - Cross-account role cho tất cả SQS queues**: Quá nhiều permissions, partner chỉ cần 1 queue.
- **C - Grant all permissions**: Quá nhiều permissions, chỉ cần SendMessage.

---

### Câu 55: SQS + DLQ cho message processing 2 ngày

**Câu hỏi:** Sender -> processor app, 1,000 messages/giờ, messages có thể mất 2 ngày để process. Failed messages không ảnh hưởng messages khác.

**Đáp án đúng: C - SQS queue + Dead-Letter Queue (DLQ)**

> SQS fully managed message queuing. SQS có max retention 14 ngày (đủ cho 2 ngày processing). DLQ lưu failed messages riêng để không block queue chính.

**Tại sao các đáp án khác sai:**
- **A - Redis trên EC2**: Không fully managed, cần manage infrastructure.
- **B - Kinesis**: Kinesis tốt cho streaming nhưng không phải most efficient cho decoupled messaging với long processing time.
- **D - SNS**: SNS là pub-sub notification, không phải queue. Messages không được retain.

---

### Câu 56: SQS để decouple ingest và analysis (scale independently)

**Câu hỏi:** Logistics company, ingest rate cao hơn analysis rate nhiều khi peak. Cần scale independently, không mất data.

**Đáp án đúng: A - 2 SQS queues + Auto Scaling groups scale theo ApproximateNumberOfMessages**

> SQS decouple ingest từ analysis. Scale dựa trên queue depth đảm bảo mỗi tier scale independently theo workload thực tế.

**Tại sao các đáp án khác sai:**
- **B - Lambda + DynamoDB**: Thay EC2 bằng Lambda thêm complexity, không giải quyết root cause.
- **C - Kinesis Data Streams + Kinesis Data Analytics**: Complex hơn cần thiết, SQS đủ cho use case này.
- **D - SQS + EventBridge rules**: EventBridge không optimal để trigger Auto Scaling. SQS CloudWatch metrics trực tiếp là simpler.

---

### Câu 57: SNS cho pub/sub payment events

**Câu hỏi:** Fintech company, payments service cần notify nhiều downstream services khi payment events xảy ra (pub/sub model).

**Đáp án đúng: C - Amazon SNS topic + multiple subscribers (Lambda functions)**

> SNS là fully managed pub/sub messaging service. Một event được fan-out đến nhiều subscribers đồng thời. Cost-effective và scalable.

**Tại sao các đáp án khác sai:**
- **A - EventBridge**: Phù hợp cho complex event routing, không tối ưu cho simple pub/sub.
- **B - Kinesis Firehose -> S3 buckets**: Firehose cho data delivery streams, không phải event notification.
- **D - Amazon MQ**: Legacy protocols (JMS, AMQP), operational overhead cao hơn SNS.

---

### Câu 58: SQS + ECS cho ML image processing (câu 46 phần compute)

---

## 8. AWS Migration & Transfer

### Điểm cần nhớ

- **AWS DataSync**: Sync files từ NAS/NFS/SMB/S3/EFS. Dùng qua Direct Connect cho performance tốt nhất.
- **AWS DMS (Database Migration Service)**: Migrate databases. Khi migrate cùng engine (SQL Server -> RDS SQL Server), không cần Schema Conversion Tool (SCT).
- **AWS Snowball Edge**: Compute + storage device cho offline/intermittent connectivity environments.
- **AWS Application Migration Service (MGN)**: Lift-and-shift VM migration. Thay thế AWS SMS (deprecated).
- **Quy trình migration với MGN**: Install Replication Agent -> Initial replication -> Launch test instances -> Acceptance testing -> Cutover.

---

### Câu 59: DataSync qua Direct Connect cho 5TB/ngày

**Câu hỏi:** On-premises NAS, 5TB JSON files/ngày cần upload S3. Cần reliable, time-efficient, secure.

**Đáp án đúng: C - AWS DataSync over AWS Direct Connect**

> DataSync hỗ trợ NFS/SMB -> S3. Direct Connect cung cấp dedicated network, reliable, fast, và secure. Kết hợp là giải pháp tốt nhất cho 5TB/ngày.

**Tại sao các đáp án khác sai:**
- **A - DMS over internet**: DMS cho databases, không cho files. Internet không reliable/secure.
- **B - S3 Transfer Acceleration over internet**: Internet kém reliable và performant cho volume lớn.
- **D - Multiple Snowcone devices**: Cần ship physical devices, không time-efficient.

---

### Câu 60: Snowball Edge cho offline drone image processing

**Câu hỏi:** Drone team thu thập images, connectivity intermittent/unreliable, cần process images tại chỗ.

**Đáp án đúng: A - AWS Snowball Edge devices**

> Snowball Edge có built-in compute (EC2-compatible) và storage. Xử lý images ngay tại chỗ mà không cần internet connectivity. Ship về AWS sau để sync data.

**Tại sao các đáp án khác sai:**
- **B - Upload to SQS during intermittent connectivity**: Vẫn cần internet connection để upload.
- **C - Kinesis Data Firehose**: Vẫn cần internet connection.
- **D - Storage Gateway**: Vẫn cần internet connection để sync.

---

### Câu 61: DMS để migrate SQL Server on-premises -> RDS

**Câu hỏi:** SQL Server on-premises cần migrate sang RDS SQL Server với minimal downtime.

**Đáp án đúng: B - AWS DMS trực tiếp migrate database to RDS**

> DMS hỗ trợ migrate SQL Server trực tiếp sang RDS for SQL Server. Cùng database engine nên không cần Schema Conversion Tool (SCT). Minimal downtime với DMS CDC (Change Data Capture).

**Tại sao các đáp án khác sai:**
- **A - AWS SMS + DMS**: Không cần migrate server lên EC2 trước, có thể migrate database trực tiếp.
- **C - DataSync + DMS**: DataSync cho files, không phải databases.
- **D - DMS + SCT**: SCT chỉ cần khi migrate giữa **khác** database engines (Oracle -> PostgreSQL). Cùng engine không cần SCT.

---

### Câu 62: AWS Application Migration Service cho lift-and-shift (3 đáp án)

**Câu hỏi:** Healthcare organization cần migrate non-critical VMs lên AWS nhanh chóng (lift-and-shift).

**Các đáp án:**
- A: AWS Application Migration Service + Install Replication Agent
- B: AWS Server Migration Service (SMS)
- C: Complete initial replication + Launch test instances + acceptance testing
- D: Install Systems Manager Agent
- E: Stop operations + Cutover (launch migrated instances in AWS)
- F: AWS App Runner để containerize workloads

**Đáp án đúng: A + C + E**

> MGN là quy trình chuẩn: (1) Install Replication Agent để bắt đầu replicate; (2) Sau khi initial replication, launch test instances để test; (3) Sau acceptance test, stop operations và cutover sang AWS.

**Tại sao các đáp án khác sai:**
- **B - AWS SMS**: Deprecated, thay thế bởi AWS Application Migration Service.
- **D - Systems Manager Agent**: Hữu ích cho post-migration management, không phải migration process.
- **F - App Runner**: Containerization là re-architecture, không phải lift-and-shift.

---

## 9. AWS Security, Identity, & Compliance

### Điểm cần nhớ

- **IAM Account Password Policy**: Set một lần cho toàn bộ account, apply cho tất cả IAM users.
- **IAM Role cho EC2**: Loại bỏ cần lưu credentials. Instance nhận temporary credentials từ STS.
- **IAM Roles Anywhere**: Cho phép on-premises workloads nhận temporary AWS credentials qua X.509 certificates. Không cần long-term credentials.
- **Amazon Cognito**:
  - User Pool: Authentication (login, signup)
  - Identity Pool: Authorization (AWS credentials để access AWS services)
- **AWS Secrets Manager**: Store và auto-rotate secrets. GetSecretValue API. Tốt hơn Parameter Store cho credentials vì có auto-rotation.
- **SSM Parameter Store**: Store configuration và secrets. Không có auto-rotation native.
- **KMS**: Manage encryption keys. SSE-KMS cho phép client-specific keys.

---

### Câu 63: IAM password policy cho toàn account

**Câu hỏi:** Tất cả IAM users cần complexity requirements và minimum password length.

**Đáp án đúng: B - Set a password policy for the entire AWS account**

> Password policy áp dụng cho toàn bộ IAM users trong account. Set một lần, tự động enforce cho tất cả. Đây là cách đơn giản nhất.

**Tại sao các đáp án khác sai:**
- **A - Set per IAM user**: Không có tính năng set password policy per-user, và cũng không cần.
- **C - IAM policy cho tất cả users**: IAM policy không enforce password complexity, chỉ control permissions.
- **D - AWS Config rule**: Config có thể detect nhưng không enforce password requirements lúc tạo user.

---

### Câu 64: IAM Role cho EC2 thay vì credentials file

**Câu hỏi:** Developer lưu RDS credentials trong config file trên EBS. Cần giải pháp bảo mật hơn.

**Đáp án đúng: D - Tạo IAM Role với permission access database, attach role vào EC2**

> IAM Role loại bỏ hoàn toàn credentials. EC2 nhận temporary credentials từ STS thông qua instance metadata. Credentials được rotate tự động, không bao giờ lưu persistent.

**Tại sao các đáp án khác sai:**
- **A - Move file to S3**: File vẫn tồn tại và phải được load + pass đến RDS, insecure.
- **B - Encrypt EBS volume**: File vẫn phải đọc và pass credentials đến RDS, vẫn insecure.
- **C - SSL/TLS connection**: Mã hóa channel nhưng không giải quyết vấn đề credentials file.

---

### Câu 65: Cognito Identity Pool + S3 VPC Endpoint (2 đáp án)

**Câu hỏi:** App trong private subnet dùng Cognito user pool để authenticate. Users cần securely upload documents vào S3.

**Các đáp án:**
- A: Cognito Identity Pool để provide temporary credentials cho S3
- B: S3 VPC endpoints cho private connectivity
- C: S3 bucket policy deny requests không có valid Cognito credentials
- D: Assign IAM roles trực tiếp đến S3 bucket
- E: App generate S3 access tokens từ Cognito user pool

**Đáp án đúng: A + B**

> **A**: User Pool authenticate user -> Identity Pool cấp temporary AWS credentials để access S3. **B**: VPC endpoint đảm bảo traffic không đi qua internet (private subnet cần private connectivity).

**Tại sao các đáp án khác sai:**
- **C**: Bucket policy không tích hợp trực tiếp với Cognito credentials. Cần IAM roles từ Identity Pool.
- **D**: IAM roles gán cho entities (users, roles), không cho resources như S3 bucket.
- **E**: User pools chỉ authenticate, không cấp AWS credentials trực tiếp - cần Identity Pool.

---

### Câu 66: IAM Roles Anywhere cho on-premises workloads

**Câu hỏi:** On-premises analytics app cần access S3 bucket. Dùng IAM Identity Center. Cần temporary credentials, không long-term storage.

**Đáp án đúng: B - IAM Roles Anywhere + trust relationship với IAM Identity Center**

> IAM Roles Anywhere: on-premises workloads dùng X.509 certificates để assume IAM roles và nhận temporary credentials. Không cần long-term access keys.

**Tại sao các đáp án khác sai:**
- **A - S3 bucket policy theo IP range**: Kém bảo mật, không phải "temporary credentials".
- **C - Storage Gateway File Gateway**: Thêm complexity, không giải quyết temporary credentials yêu cầu.
- **D - Systems Manager Parameter Store lưu access keys**: Vẫn là long-term credentials, vi phạm yêu cầu.

---

### Câu 67: AWS Secrets Manager cho healthcare credentials

**Câu hỏi:** Web app cần retrieve và store nhiều patient credentials (access keys, passwords). Cần AWS-managed service, ít overhead.

**Đáp án đúng: B - AWS Secrets Manager + GetSecretValue API**

> Secrets Manager được thiết kế đặc biệt để store và manage secrets. Hỗ trợ auto-rotation, integration với RDS/Redshift/DocumentDB. GetSecretValue API retrieve securely at runtime.

**Tại sao các đáp án khác sai:**
- **A - Parameter Store**: Không có native auto-rotation, thêm overhead.
- **C - RDS + KMS**: Complex, không có built-in secret management features.
- **D - S3 + SSE-KMS + pre-signed URLs**: Không phù hợp cho credential management.

---

## Tóm tắt các dịch vụ quan trọng

### So sánh nhanh

| Tình huống | Service |
|-----------|---------|
| 2 static IPs + low latency + global failover | AWS Global Accelerator |
| DynamoDB/S3 không qua internet | VPC Gateway Endpoint |
| Kết nối 2 VPC private | VPC Peering |
| Private connectivity đến SaaS trên AWS | AWS PrivateLink |
| Security appliance tập trung | Gateway Load Balancer |
| Windows file server DFSR | Amazon FSx for Windows |
| Shared file system Linux NFS | Amazon EFS |
| Max IOPS I/O | EC2 Instance Store |
| 64,000 IOPS single volume | EBS io1/io2 Nitro |
| General purpose burst IOPS | EBS gp2 |
| Virtual tape backup | Storage Gateway Tape Gateway |
| File backup NFS on-premises | Storage Gateway File Gateway |
| Varying access patterns S3 | S3 Intelligent-Tiering |
| Real-time ordered streaming | Kinesis Data Streams (partition key) |
| Pub/sub fan-out | Amazon SNS |
| Priority queue | Separate SQS Standard queues |
| Failed message isolation | SQS Dead-Letter Queue |
| Scheduled container jobs | ECS Fargate + EventBridge Scheduler |
| Kubernetes open-source | Amazon EKS |
| Pod-level IAM permissions | IRSA (IAM Roles for Service Accounts) |
| Serverless EKS | EKS + Fargate |
| Lift-and-shift VM | AWS Application Migration Service |
| File sync on-premises to S3 | AWS DataSync |
| Database migration same engine | AWS DMS (no SCT needed) |
| Offline edge compute | AWS Snowball Edge |
| Global database read performance | Aurora Global Database |
| Encrypt existing RDS | Snapshot -> encrypt -> new instance + DMS |
| Multi-account governance | SCP (deny rule) |
| Account provisioning automation | AWS Control Tower |
| Temporary credentials on-premises | IAM Roles Anywhere |
| Secrets management | AWS Secrets Manager |
| EC2 credentials best practice | IAM Role attached to EC2 |

---

*Chúc bạn ôn thi thành công! AWS Solutions Architect Associate*
