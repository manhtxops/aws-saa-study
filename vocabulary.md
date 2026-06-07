# 📚 Từ Vựng Quan Trọng - AWS SAA Exam

## 1. Từ Vựng Tình Huống (Scenario Keywords)
*Những từ mô tả bối cảnh bài toán*

| Từ/Cụm từ | Nghĩa tiếng Việt | Ví dụ trong đề thi |
|-----------|-----------------|-------------------|
| on-premises | tại chỗ, hạ tầng nội bộ (chưa chuyển lên cloud) | "migrating from on-premises to AWS" |
| data center | trung tâm dữ liệu | "company's on-premises data center" |
| workload | khối lượng công việc, ứng dụng đang chạy | "migrating workloads to AWS" |
| fleet | nhóm nhiều máy chủ/instance | "a fleet of EC2 instances" |
| provision / provisioning | cấp phát, tạo mới tài nguyên | "provisioning EC2 instances" |
| deploy / deployment | triển khai | "deploy the application to AWS" |
| migrate / migration | di chuyển, chuyển đổi | "migrate the database to RDS" |
| legacy | hệ thống cũ, lỗi thời | "legacy application running on-premises" |
| hybrid | kết hợp on-premises và cloud | "hybrid cloud architecture" |
| multi-tier | nhiều tầng (web/app/db) | "multi-tier application architecture" |
| tier | tầng (ví dụ: web tier, database tier) | "the web tier runs on EC2" |
| decoupled | tách biệt, không phụ thuộc nhau | "decouple the application components" |
| tightly-coupled | phụ thuộc chặt vào nhau | "tightly-coupled HPC architecture" |
| containerized | đóng gói trong container | "containerized applications" |
| serverless | không cần quản lý server | "serverless solution using Lambda" |
| cloud-agnostic | không phụ thuộc vào một nhà cung cấp cloud | "remain cloud agnostic" |
| open-source | phần mềm nguồn mở | "align with open-source software" |
| managed service | dịch vụ được AWS quản lý | "fully managed solution" |
| IoT sensors | cảm biến Internet of Things | "IoT sensors gathering monitoring data" |
| real-time | thời gian thực | "data sent to AWS in real time" |
| analytics / analyze | phân tích dữ liệu | "run analytics on financial data" |
| compliance | tuân thủ quy định | "compliance reasons" |
| regulations | quy định pháp lý | "regulations mandate records are retained" |

---

## 2. Từ Vựng Yêu Cầu (Requirement Keywords)
*Những từ chỉ yêu cầu quan trọng — đọc kỹ để không chọn sai*

| Từ/Cụm từ | Nghĩa | Ý nghĩa khi gặp trong đề |
|-----------|-------|--------------------------|
| least privilege | quyền tối thiểu | Chọn IAM role/policy hạn chế nhất có thể |
| MOST cost-effective | tiết kiệm chi phí NHẤT | Ưu tiên serverless, Spot, Reserved Instance |
| LEAST operational overhead | ít tốn công vận hành NHẤT | Chọn managed/serverless thay vì tự quản lý |
| MOST efficient | hiệu quả NHẤT | Chọn giải pháp tối ưu nhất cho bài toán |
| MOST suitable | phù hợp NHẤT | Chọn dịch vụ đúng nhất cho tình huống |
| BEST performance | hiệu năng tốt NHẤT | Chọn giải pháp nhanh/ít độ trễ nhất |
| HIGHEST resiliency | khả năng phục hồi cao NHẤT | Chọn cấu hình dự phòng tốt nhất |
| MOST resilient and durable | bền vững và lâu bền NHẤT | Multi-AZ, cross-region replication |
| MINIMIZING cost | tối thiểu hóa chi phí | Chọn tier lưu trữ rẻ nhất phù hợp |
| minimum downtime | thời gian ngừng hoạt động tối thiểu | Blue/green deploy, Multi-AZ failover |
| WITHOUT interruption | không gián đoạn | Không được ngừng dịch vụ khi thay đổi |
| cannot be interrupted | không thể bị gián đoạn | On-Demand Capacity Reservation |
| must not require rewriting | không cần viết lại code | Amazon MQ (hỗ trợ giao thức chuẩn) |
| ensure | đảm bảo | Phải chắc chắn điều kiện này được thỏa |
| require / requirement | yêu cầu | Điều kiện bắt buộc phải đáp ứng |
| restrict / restriction | hạn chế, giới hạn | Giới hạn quyền truy cập |
| mandate | bắt buộc, yêu cầu bắt buộc | "regulations mandate" = luật bắt buộc |
| automate | tự động hóa | Thay thế các bước thủ công bằng tự động |
| accelerate | tăng tốc | Làm quá trình nhanh hơn |
| scalable / scalability | có thể mở rộng | Xử lý khi lượng tăng vọt |
| highly available | có tính sẵn sàng cao | Multi-AZ, nhiều AZ/Region |
| fault tolerant | chịu lỗi tốt | Tiếp tục hoạt động khi có một phần bị lỗi |
| single point of failure | điểm hỏng đơn | Thành phần mà khi hỏng sẽ làm sập cả hệ thống |
| Select TWO | Chọn HAI đáp án | Phải chọn đúng 2 option |

---

## 3. Từ Vựng Tính Chất Hệ Thống (System Property Keywords)
*Những từ mô tả đặc tính kỹ thuật cần đáp ứng*

| Từ/Cụm từ | Nghĩa | Gợi ý service thường dùng |
|-----------|-------|--------------------------|
| highly available / high availability (HA) | khả dụng cao | Multi-AZ RDS, Auto Scaling + ALB, Route 53 failover |
| fault tolerant | chịu lỗi tốt | Multi-AZ, dự phòng nhiều region |
| resilient / resiliency | có khả năng phục hồi | Multiple DX locations, Multi-AZ |
| durable / durability | bền vững, không mất dữ liệu | S3 (11 nines durability), EBS snapshots |
| redundant / redundancy | dự phòng | Nhiều instance, nhiều AZ |
| single point of failure | điểm hỏng đơn | Cần thêm dự phòng để loại bỏ |
| scalable / elastic | có thể mở rộng / co giãn | Auto Scaling, DynamoDB, EFS |
| persistent | lưu trữ lâu dài (không mất khi tắt máy) | EBS, EFS, S3 (khác với instance store) |
| ephemeral | tạm thời, mất khi tắt máy | EC2 instance store |
| stateful | lưu trạng thái phiên làm việc | Sticky sessions, ElastiCache |
| stateless | không lưu trạng thái | Lambda, S3-backed sessions |
| transitive routing | định tuyến trung gian | Transit Gateway (VPC Peering không hỗ trợ) |
| active-active | cả hai cùng hoạt động | Multi-site DR, Global Accelerator |
| active-passive | một chính một dự phòng | Route 53 failover, Pilot Light DR |
| warm standby | sẵn sàng nóng (đang chạy thu nhỏ) | DR strategy — scaled down environment |
| pilot light | ánh đèn hiệu (core services chạy) | DR strategy — chỉ chạy core |
| multi-AZ | nhiều Availability Zone | RDS Multi-AZ, ALB, Auto Scaling |
| multi-region | nhiều Region | Aurora Global, Route 53, Global Accelerator |
| deterministic failover | chuyển dự phòng xác định, không qua cache DNS | Global Accelerator (anycast IP) |

---

## 4. Từ Vựng Chi Phí (Cost Keywords)
*Những từ liên quan đến tối ưu chi phí*

| Từ/Cụm từ | Nghĩa | Hành động |
|-----------|-------|-----------|
| cost-effective | tiết kiệm chi phí | Ưu tiên serverless, Spot, Reserved |
| cost-efficient | hiệu quả về chi phí | Tránh chọn option đắt tiền không cần thiết |
| minimize costs / MINIMIZING cost | tối thiểu chi phí | Chọn tier lưu trữ rẻ nhất phù hợp (Glacier, sc1) |
| least expensive | rẻ nhất | sc1 cho lưu trữ ít dùng, Spot cho compute tạm thời |
| budget | ngân sách | Giảm chi phí, không vượt quá giới hạn |
| pay-as-you-go | trả theo dùng lượng sử dụng | Lambda, serverless services |
| On-Demand | trả theo giờ, không cam kết | Linh hoạt nhưng đắt hơn Reserved |
| Reserved Instance | đặt trước, giảm giá đến 72% | Workload ổn định, chạy liên tục |
| Spot Instance | đấu giá, rẻ nhất (giảm ~90%) | Workload có thể bị ngắt, batch, test |
| Savings Plans | cam kết mức sử dụng, giảm giá | Linh hoạt hơn Reserved |
| Capacity Reservation | đặt trước capacity (không giảm giá) | Dùng khi cần đảm bảo EC2 available |
| reduce expenses | giảm chi phí | Loại bỏ physical backup tapes (dùng Storage Gateway) |
| economical | tiết kiệm | S3 Glacier cho cold storage |
| eliminate / eliminating | loại bỏ | "eliminating physical backup tapes" |
| operational overhead | chi phí vận hành | Managed services giảm overhead |
| short-term / low-cost | ngắn hạn / chi phí thấp | VPN làm backup cho Direct Connect |

---

## 5. Từ Vựng Bảo Mật (Security Keywords)
*Những từ liên quan đến bảo mật hệ thống*

| Từ/Cụm từ | Nghĩa | Lưu ý |
|-----------|-------|-------|
| encryption at rest | mã hóa khi lưu trữ | KMS, SSE-S3, SSE-KMS, EBS encryption |
| encryption in transit | mã hóa khi truyền tải | SSL/TLS, HTTPS |
| client-side encryption | mã hóa phía client (trước khi upload) | Dữ liệu mã hóa TRƯỚC khi lên S3 |
| server-side encryption | mã hóa phía server (sau khi upload) | S3 mã hóa sau khi nhận dữ liệu |
| least privilege | quyền tối thiểu | IAM policy chỉ cấp quyền thực sự cần |
| compliance | tuân thủ quy định | CloudTrail, Config, audit logs |
| audit | kiểm toán, kiểm tra | CloudTrail ghi API calls |
| credentials | thông tin xác thực (username/password/key) | Không hardcode trong code, dùng SSM/Secrets Manager |
| authentication | xác thực (bạn là ai?) | IAM, Cognito, AWSAuthenticationPlugin |
| authorization | phân quyền (bạn được làm gì?) | IAM policies, SCP |
| inbound / outbound | lưu lượng vào / lưu lượng ra | Security Group rules |
| deny rule | luật từ chối | Network ACL hỗ trợ deny (Security Group không) |
| CIDR range | dải địa chỉ IP | "requests from CIDR range" = chặn tấn công |
| whitelisted | danh sách trắng (cho phép) | Chỉ cho phép IP/port cụ thể |
| malicious traffic | lưu lượng độc hại | Network ACL deny rule |
| permissions boundary | giới hạn quyền tối đa | Ngăn dev gán admin policy |
| service control policy (SCP) | chính sách kiểm soát dịch vụ | AWS Organizations, áp dụng toàn account |
| data events | sự kiện trên dữ liệu (GetObject, PutObject) | CloudTrail data events cho S3 |
| management events | sự kiện quản lý (CreateVpc, AttachRole) | CloudTrail management events |
| log file validation | kiểm tra tính toàn vẹn của log | CloudTrail option ngăn sửa đổi log |
| short-lived credentials | thông tin xác thực hiệu lực ngắn | IAM + AWSAuthenticationPlugin |
| VPC flow logs | nhật ký lưu lượng VPC | Ghi source, destination, protocol |

---

## 6. Từ Vựng Hiệu Năng (Performance Keywords)
*Những từ liên quan đến tối ưu hiệu năng*

| Từ/Cụm từ | Nghĩa | Gợi ý service |
|-----------|-------|--------------|
| low latency | độ trễ thấp | ElastiCache, DynamoDB DAX, Global Accelerator, cluster placement group |
| high throughput | băng thông cao | Instance store, EFS, FSx for Lustre |
| IOPS | số lượng thao tác đọc/ghi mỗi giây | EBS io1/io2 (Provisioned IOPS) |
| sub-millisecond latency | độ trễ dưới 1 mili giây | ElastiCache Redis/Memcached |
| bandwidth | băng thông mạng | Enhanced networking, placement groups |
| bottleneck | điểm nghẽn, điểm gây chậm | Tìm nguyên nhân gây chậm (SQS queue depth) |
| optimize / accelerate | tối ưu / tăng tốc | CloudFront, ElastiCache, DAX |
| in-memory | lưu trong RAM | ElastiCache (Redis/Memcached) |
| cache / caching | bộ nhớ đệm | ElastiCache, CloudFront, DAX |
| read replica | bản sao chỉ đọc | RDS read replica, Aurora replica |
| performance degradation | hiệu năng giảm | Thêm read replica, cache, scale out |
| slow response times | thời gian phản hồi chậm | Aurora Global Database cho cross-region reads |
| inter-node | giữa các node | Cluster placement group cho HPC |
| HPC (High Performance Computing) | tính toán hiệu năng cao | FSx for Lustre, cluster placement group, AWS Batch |
| sequential | tuần tự (đọc file lần lượt) | HDD volumes (st1, sc1) phù hợp hơn SSD |
| random I/O | truy cập ngẫu nhiên | SSD volumes (gp2, io1) |
| millions of transactions per second | hàng triệu giao dịch/giây | EC2 instance store NVMe SSD |
| real-time processing | xử lý thời gian thực | Kinesis Data Streams |
| partition key | khóa phân vùng | Kinesis: đảm bảo thứ tự theo thiết bị |
| queue depth | độ sâu hàng đợi | SQS queue depth → trigger Auto Scaling |

---

## 7. Từ Vựng Khả Năng Mở Rộng (Scalability Keywords)
*Những từ liên quan đến scale*

| Từ/Cụm từ | Nghĩa | Gợi ý |
|-----------|-------|-------|
| scale out / horizontal scaling | thêm instance | Auto Scaling Group thêm EC2 |
| scale up / vertical scaling | tăng cấp hình instance | Chuyển sang instance lớn hơn |
| elastic | co giãn tự động (tăng/giảm theo nhu cầu) | Auto Scaling, EFS, DynamoDB |
| auto-scale / Auto Scaling | tự động mở rộng | EC2 Auto Scaling Group |
| burst | lượng tăng đột ngột | Xử lý spike traffic |
| spike | đỉnh (lưu lượng tăng đột) | "traffic spike" = lưu lượng tăng bất ngờ |
| traffic | lưu lượng mạng | Traffic vào web server |
| workload | khối lượng công việc | Workload tăng → cần scale |
| target tracking policy | chính sách theo dõi mục tiêu | Scale dựa trên metric (CPU, SQS queue depth) |
| scale based on SQS queue depth | scale dựa trên số message trong SQS | Middle tier processing → scale theo queue |
| on-demand | theo yêu cầu, tự động | DynamoDB on-demand billing |
| Auto Scaling group | nhóm tự động scale | Web tier, app tier |
| fleet | nhóm instances đang chạy | "fleet of EC2 instances" |
| busy periods | thời điểm cao điểm | "delays during busy periods" → scale out |

---

## 8. Từ Vựng Lưu Trữ (Storage Keywords)
*Những từ liên quan đến lưu trữ*

| Từ/Cụm từ | Nghĩa | Gợi ý service |
|-----------|-------|--------------|
| persistent storage | lưu trữ lâu bền (không mất khi tắt) | EBS, EFS, S3 |
| ephemeral / temporary storage | lưu trữ tạm thời | EC2 instance store |
| block storage | lưu trữ dạng block | EBS, EC2 instance store |
| object storage | lưu trữ dạng object | S3 |
| file storage / file system | lưu trữ dạng file system | EFS (Linux/NFS), FSx for Windows (SMB) |
| NFS protocol | giao thức NFS (cho Linux) | EFS (Amazon Elastic File System) |
| SMB protocol | giao thức SMB (cho Windows) | FSx for Windows File Server |
| iSCSI protocol | giao thức iSCSI (block storage) | Storage Gateway Volume Gateway |
| mount | gắn volume/filesystem vào instance | EFS mount target, EBS attach |
| shared storage | lưu trữ dùng chung (nhiều instance cùng truy cập) | EFS, FSx |
| concurrent access | nhiều người/instance cùng truy cập | EFS, S3 |
| archive | lưu trữ lâu dài, ít truy cập | S3 Glacier, S3 Glacier Deep Archive |
| backup | sao lưu | EBS snapshots, DLM, AWS Backup |
| snapshot | ảnh chụp trạng thái tại một thời điểm | EBS snapshot, RDS snapshot |
| replicate / replication | sao chép dữ liệu | S3 CRR, RDS read replica, DynamoDB Global Tables |
| sync / synchronize | đồng bộ | DataSync, DFSR, Storage Gateway |
| lifecycle policy | chính sách vòng đời dữ liệu | Chuyển từ S3 Standard → IA → Glacier |
| tiered storage | lưu trữ theo tầng (hot/warm/cold) | S3 Standard → Standard-IA → Glacier |
| hot storage | lưu trữ truy cập thường xuyên | S3 Standard, EBS gp2/io1 |
| cold storage | lưu trữ ít truy cập | S3 Glacier, S3 Standard-IA, sc1 |
| infrequently accessed | ít khi truy cập | S3 Standard-IA, EBS sc1 |
| durability (11 nines) | xác suất không mất dữ liệu | S3: 99.999999999% durability |
| DFSR | Distributed File System Replication | FSx for Windows File Server hỗ trợ |
| NAS (Network-Attached Storage) | thiết bị lưu trữ mạng | FSx là replacement trên cloud |
| virtual tape library (VTL) | thư viện băng từ ảo | Storage Gateway Tape Gateway |
| S3 Standard-IA | S3 ít truy cập, truy xuất có phí | Dữ liệu ít dùng nhưng cần truy cập nhanh |
| S3 Glacier | lưu trữ lâu dài, giá rẻ, truy xuất mất vài phút | Lưu trữ lâu năm, chỉ cần trong 1–5 phút (Expedited) |
| Expedited retrieval | truy xuất nhanh từ Glacier (1–5 phút) | Khi cần lấy dữ liệu trong 10 phút |

---

## 9. Từ Vựng Di Chuyển & Tích Hợp (Migration & Integration Keywords)
*Những từ liên quan đến di chuyển hệ thống*

| Từ/Cụm từ | Nghĩa | Gợi ý service |
|-----------|-------|--------------|
| migrate / migration | di chuyển hệ thống lên AWS | DMS, DataSync, Snowball |
| lift-and-shift | di chuyển nguyên xi lên cloud | Rehost — không thay đổi architecture |
| rehost | tiêu chuẩn hóa lại trên cloud | "lift-and-shift" to EC2 |
| replatform | chuyển sang platform tốt hơn | Ví dụ: MySQL on EC2 → RDS |
| cutover | thời điểm chuyển hẳn sang mới | Switchover from old to new system |
| downtime | thời gian ngừng hoạt động | Minimize downtime khi migration |
| bandwidth limitation | giới hạn băng thông mạng | Dùng Snowball khi internet chậm |
| schema conversion | chuyển đổi cấu trúc CSDL | AWS SCT khi đổi từ Oracle sang PostgreSQL |
| AWS DMS | Database Migration Service | Di chuyển CSDL online |
| AWS DataSync | đồng bộ dữ liệu on-prem lên cloud | Nhanh hơn copy tay, qua Direct Connect |
| AWS Snowball Edge | thiết bị vật lý chuyển dữ liệu lớn | Khi không đủ băng thông internet |
| AWS SCT | Schema Conversion Tool | Dùng trước DMS khi đổi CSDL khác loại |
| decoupled | tách rời các thành phần | SQS, SNS để decouple services |
| message broker | trung gian tin nhắn | Amazon MQ (hỗ trợ MQTT, AMQP, STOMP) |
| MQTT protocol | giao thức nhắn tin IoT | Amazon MQ (không cần viết lại code) |
| asynchronously | bất đồng bộ | SNS/SQS invoke Lambda async |
| FIFO queue | hàng đợi theo thứ tự | SQS FIFO: đảm bảo thứ tự message |
| standard queue | hàng đợi tiêu chuẩn (không đảm bảo thứ tự) | SQS Standard: throughput cao hơn |
| decouple | tách rời, giảm phụ thuộc | SQS giữa EC2 và Lambda |
| failover | chuyển dự phòng tự động | Route 53 health check, Multi-AZ |

---

## 10. Từ Viết Tắt Thường Gặp (Common Abbreviations)

| Viết tắt | Đầy đủ | Nghĩa tiếng Việt |
|---------|--------|-----------------|
| HA | High Availability | Tính sẵn sàng cao |
| DR | Disaster Recovery | Khôi phục thảm họa |
| RPO | Recovery Point Objective | Dữ liệu tối đa có thể mất (tính bằng thời gian) |
| RTO | Recovery Time Objective | Thời gian tối đa để khôi phục hệ thống |
| HPC | High Performance Computing | Tính toán hiệu năng cao |
| IOPS | Input/Output Operations Per Second | Số thao tác đọc/ghi mỗi giây |
| VPC | Virtual Private Cloud | Mạng ảo riêng trên AWS |
| AZ | Availability Zone | Vùng khả dụng (trung tâm dữ liệu riêng biệt) |
| ELB | Elastic Load Balancer | Cân bằng tải |
| ALB | Application Load Balancer | Cân bằng tải tầng 7 (HTTP/HTTPS) |
| NLB | Network Load Balancer | Cân bằng tải tầng 4 (TCP/UDP) |
| ASG | Auto Scaling Group | Nhóm tự động scale |
| IAM | Identity and Access Management | Quản lý danh tính và quyền truy cập |
| SCP | Service Control Policy | Chính sách kiểm soát dịch vụ (AWS Org) |
| OU | Organizational Unit | Đơn vị tổ chức (trong AWS Organizations) |
| KMS | Key Management Service | Dịch vụ quản lý khóa mã hóa |
| SSE | Server-Side Encryption | Mã hóa phía server |
| CMK | Customer Master Key | Khóa chủ của khách hàng trong KMS |
| VPN | Virtual Private Network | Mạng riêng ảo |
| DX | Direct Connect | Kết nối riêng từ trường tới AWS |
| VGW | Virtual Private Gateway | Cổng AWS phía AWS của VPN |
| CGW | Customer Gateway | Thiết bị phía khách hàng của VPN |
| BGP | Border Gateway Protocol | Giao thức định tuyến động |
| NAT | Network Address Translation | Biến đổi địa chỉ mạng |
| ACL | Access Control List | Danh sách kiểm soát truy cập |
| NFS | Network File System | Giao thức file system cho Linux |
| SMB | Server Message Block | Giao thức file system cho Windows |
| DFSR | Distributed File System Replication | Sao chép hệ thống file phân tán |
| AMI | Amazon Machine Image | Ảnh máy tính để tạo EC2 instance |
| EBS | Elastic Block Store | Lưu trữ dạng block cho EC2 |
| EFS | Elastic File System | Hệ thống file NFS quản lý bởi AWS |
| S3 | Simple Storage Service | Lưu trữ object |
| RDS | Relational Database Service | CSDL quan hệ quản lý bởi AWS |
| DMS | Database Migration Service | Di chuyển CSDL |
| SCT | Schema Conversion Tool | Chuyển đổi schema CSDL |
| SQS | Simple Queue Service | Dịch vụ hàng đợi tin nhắn |
| SNS | Simple Notification Service | Dịch vụ thông báo |
| MQ | Amazon MQ | Message broker (hỗ trợ MQTT/AMQP) |
| API GW | API Gateway | Cổng vào API |
| CRR | Cross-Region Replication | Sao chép S3 sang region khác |
| DLM | Data Lifecycle Manager | Quản lý vòng đời EBS snapshots |
| VTL | Virtual Tape Library | Thư viện băng từ ảo (Storage Gateway) |
| NAS | Network-Attached Storage | Thiết bị lưu trữ mạng |
| ENI | Elastic Network Interface | Giao diện mạng ảo |

---

## 11. Các Cụm Từ Hay Gặp Trong Câu Hỏi (Common Question Phrases)
*Hiểu đúng những cụm từ này giúp xác định đúng đáp án*

| Cụm từ | Nghĩa chính xác | Lưu ý |
|--------|----------------|-------|
| "MOST cost-effective" | tiết kiệm chi phí NHẤT | Loại bỏ option đắt: EC2 on-demand, Direct Connect mới |
| "LEAST operational overhead" | ít tốn công vận hành NHẤT | Ưu tiên: managed service > tự quản lý |
| "MOST efficient" | hiệu quả NHẤT | Chọn giải pháp tối ưu cho bài toán cụ thể |
| "WITHOUT interruption" | không gián đoạn | Không được ngừng dịch vụ, dùng blue/green hoặc Multi-AZ |
| "minimum downtime" | thời gian ngừng hoạt động tối thiểu | DMS online migration, Multi-AZ failover |
| "least effort" | ít công nhất | Dùng SCP ở cấp OU thay vì IAM từng account |
| "with the least amount of operational overhead" | với ít công vận hành nhất | Managed > serverless > tự quản lý |
| "fully managed" | được AWS quản lý hoàn toàn | ECS Fargate, RDS, EFS (khác với EC2 tự cài) |
| "cannot be interrupted once started" | không thể bị ngắt khi đang chạy | On-Demand Capacity Reservation |
| "do not traverse the internet" | không đi qua internet công cộng | VPC Endpoint, PrivateLink, VPC Peering |
| "without using the public internet" | không dùng internet công cộng | VPC Peering, PrivateLink |
| "existing backup applications and workflows should continue" | giữ nguyên ứng dụng backup cũ | Storage Gateway VTL |
| "must not require rewriting application code" | không viết lại code | Amazon MQ (MQTT/AMQP), FSx (thay NAS) |
| "single point of failure" | điểm hỏng đơn | Thêm dự phòng: second CGW, Multi-AZ |
| "remove any single point of failure" | loại bỏ điểm hỏng đơn | Thêm thiết bị dự phòng phía on-premises |
| "highly available" | khả dụng cao | Multi-AZ, nhiều AZ trong Auto Scaling |
| "latest data" | dữ liệu mới nhất | Read Replica (không dùng export/load) |
| "run against the latest data" | truy vấn dữ liệu mới nhất | RDS Read Replica (không phải ElastiCache) |
| "automatically" | tự động | Route 53 health check, Auto Scaling |
| "in order" / "correct order" | theo thứ tự | SQS FIFO (Standard không đảm bảo) |
| "Which combination" / "Select TWO" | chọn HAI đáp án | Đọc kỹ, cần chọn đúng 2 option |
| "best inter-node performance" | hiệu năng tốt nhất giữa các node | Cluster placement group |
| "periodically" / "periodic" | định kỳ | Workload chạy theo lịch, dùng Scheduled Reserved |
| "several hours a night, 5 days a week" | vài giờ mỗi đêm, 5 ngày/tuần | On-Demand Capacity Reservation |
| "for a minimum of 1 year" | ít nhất 1 năm | Reserved Instance hoặc Capacity Reservation |
| "active-active configuration" | cả hai đang hoạt động song song | Multi-site DR strategy |
| "scaled-down version always running" | phiên bản thu nhỏ luôn chạy | Warm standby DR strategy |
| "limited set of core services" | chỉ chạy core services tối thiểu | Pilot light DR strategy |
| "simple backups only" | chỉ sao lưu đơn giản | Backup and restore DR strategy (rẻ nhất) |
| "intelligently route traffic for lowest latency" | định tuyến thông minh độ trễ thấp | Global Accelerator (không phải CloudFront) |
| "static IP addresses" | địa chỉ IP tĩnh | Global Accelerator (anycast IP) |
| "geoproximity routing" | định tuyến theo vị trí địa lý | Route 53 geoproximity policy |
| "maximum security and minimum operational overhead" | bảo mật tối đa và ít quản lý nhất | NAT Gateway (không phải NAT Instance) |

---

## 12. Phân Biệt Các Dịch Vụ Hay Nhầm (Service Confusion Guide)
*Các dịch vụ hay bị nhầm lẫn nhau trong đề thi*

| Nếu đề bài nói... | Chọn dịch vụ này | KHÔNG chọn |
|-------------------|-----------------|------------|
| MQTT/AMQP/STOMP protocol, không viết lại code | Amazon MQ | SQS, SNS |
| Thứ tự message đảm bảo (ordering) | SQS FIFO | SQS Standard |
| Throughput cao, không cần thứ tự | SQS Standard | SQS FIFO |
| Phân tích / query S3 bằng SQL, serverless | Amazon Athena | Redshift Spectrum |
| NFS protocol, Linux, chia sẻ nhiều instance | Amazon EFS | EBS, FSx |
| SMB protocol, Windows file server | FSx for Windows | EFS |
| HPC workload, Linux, high-performance parallel | FSx for Lustre | FSx for Windows |
| Thay thế băng từ vật lý (backup tapes) | Storage Gateway Tape Gateway (VTL) | EFS, S3 trực tiếp |
| Di chuyển dữ liệu lớn (không đủ bandwidth) | Snowball Edge + DMS | DMS trực tiếp |
| Ghi API calls, audit trail | CloudTrail | CloudWatch, Config |
| Theo dõi thay đổi cấu hình AWS resource | AWS Config | CloudTrail |
| IP tĩnh toàn cầu, tối ưu latency toàn cầu | Global Accelerator | CloudFront |
| CDN cho nội dung tĩnh (images, videos) | CloudFront | Global Accelerator |
| Container, open-source, cloud agnostic | EKS (Kubernetes) | ECS |
| Container, AWS native, không quan tâm tool | ECS Fargate | EKS |
| In-memory cache, data replication, pub/sub | ElastiCache Redis | ElastiCache Memcached |
| In-memory cache, multi-threaded, multiple cores | ElastiCache Memcached | ElastiCache Redis |
| Cache cho DynamoDB | DynamoDB DAX | ElastiCache |
| Kết nối nhiều VPC/account đơn giản, transitive | Transit Gateway | VPC Peering (không transitive) |
| Kết nối 2 VPC đơn giản, ít VPC | VPC Peering | Transit Gateway |
| Truy cập DynamoDB/S3 không qua internet | Gateway VPC Endpoint | Interface VPC Endpoint |
| Truy cập dịch vụ AWS khác không qua internet | Interface VPC Endpoint (PrivateLink) | Gateway Endpoint |
| Mã hóa TRƯỚC khi upload S3 | Client-side encryption + KMS | SSE-KMS (mã hóa sau) |
| Mã hóa khi lưu trong S3 (sau khi upload) | SSE-S3 hoặc SSE-KMS | Client-side encryption |
| Giới hạn quyền max cho IAM user/role | Permissions Boundary | SCP |
| Giới hạn quyền toàn account/OU | SCP (Service Control Policy) | Permissions Boundary |
| Provisioned IOPS, consistent, low latency | EBS io1/io2 | gp2, st1, sc1 |
| Sequential access, infrequent, cheapest | EBS sc1 (Cold HDD) | st1, gp2, io1 |
| Sequential access, frequent, high throughput | EBS st1 (Throughput Optimized) | sc1 |

---

## 13. Mẹo Đọc Câu Hỏi Nhanh (Quick Reading Tips)
*Chiến lược đọc đề thi hiệu quả*

### Bước 1: Xác định loại câu hỏi
- Câu hỏi có chữ **"MOST"**, **"LEAST"**, **"BEST"** → So sánh để chọn option tốt nhất
- Câu hỏi có **"Select TWO"** → Phải chọn chính xác 2 đáp án
- Câu hỏi có **"Which combination"** → Thường là Select TWO

### Bước 2: Tìm từ khóa quan trọng
Đọc kỹ và gạch chân:
- **Giao thức**: NFS (EFS), SMB (FSx Windows), MQTT (MQ), iSCSI (Storage Gateway)
- **Hệ điều hành**: Windows (FSx), Linux (EFS, FSx Lustre)
- **Tính năng bắt buộc**: "must not require rewriting code", "cannot be interrupted"
- **Hạn chế**: "do not traverse internet", "without public IP"
- **Chi phí**: "MINIMIZING cost", "LEAST expensive", "cost-effective"

### Bước 3: Phân loại bài toán

| Tham số đề bài nói | Hướng giải quyết |
|---------------------|-----------------|
| HA + scale out | Multi-AZ + Auto Scaling + ALB |
| DR + RTO thấp | Multi-site hoặc Warm Standby |
| DR + tiết kiệm | Pilot Light hoặc Backup & Restore |
| Chi phí thấp + ít code | Serverless (Lambda + API GW + DynamoDB) |
| Migration + không ngừng dịch vụ | DMS online, Multi-AZ failover |
| Dữ liệu lớn + bandwidth hạn chế | Snowball Edge |
| Windows filesystem | FSx for Windows |
| HPC + Linux | FSx for Lustre + cluster placement group |
| Real-time streaming + thứ tự | Kinesis Data Streams (partition key) |
| Message queue + thứ tự | SQS FIFO |
| Giao thức chuẩn (MQTT, AMQP) | Amazon MQ |
| Cache CSDL | ElastiCache (Redis hoặc Memcached) |
| Thông tin xác thực an toàn | SSM Parameter Store hoặc Secrets Manager |
| Theo dõi API calls | CloudTrail |
| Theo dõi cấu hình | AWS Config |
| IP tĩnh toàn cầu + latency | Global Accelerator |

### Bước 4: Loại trừ đáp án sai
- Option nào thêm phức tạp không cần thiết → Loại
- Option nào đòi đổi protocol / viết lại code (mà đề bài cấm) → Loại
- Option nào chỉ có 1 AZ khi đề bài cần HA → Loại
- Option nào sử dụng public internet khi đề bài cấm → Loại
- Option nào đắt hơn mà không tốt hơn → Loại (ưu tiên managed/serverless)

### Mẹo ghi nhớ nhanh
| Khi gặp... | Nhớ ngay... |
|-----------|------------|
| "not require rewriting" | Amazon MQ |
| "NFS + Linux + concurrent access" | EFS |
| "SMB + Windows" | FSx for Windows |
| "HPC + Linux" | FSx for Lustre |
| "ordered messages" | SQS FIFO |
| "static anycast IP + global latency" | Global Accelerator |
| "transitive routing" | Transit Gateway |
| "not traverse internet (DynamoDB/S3)" | Gateway VPC Endpoint |
| "before uploading + encrypted" | Client-side encryption |
| "track config changes" | AWS Config |
| "track API calls" | CloudTrail |
| "active-active DR" | Multi-site |
| "scaled-down always running" | Warm Standby |
| "core only running" | Pilot Light |
| "cheapest DR, highest RTO" | Backup & Restore |
