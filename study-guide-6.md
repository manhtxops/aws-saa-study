# AWS SAA - Đề 6: Study Guide theo Chủ Đề

---

## AWS Database

> **💡 Điểm cần nhớ:**
> - ElastiCache for Redis: hỗ trợ HA, Multi-AZ, replication — Memcached thì không
> - DynamoDB: NoSQL key-value, tự scale, dùng cho semi-structured data
> - Aurora Global Database: RPO ~1 giây, RTO < 1 phút — tốt nhất cho DR đa Region
> - Aurora Serverless: tự khởi động/tắt/scale — lý tưởng cho workload không thường xuyên
> - RDS Automatic Storage Scaling: tự động tăng dung lượng khi sắp đầy — zero overhead
> - RDS Read Replica Multi-AZ: vừa offload read vừa đảm bảo HA cho replica

---

### Câu 1: Streaming media catalog cần >1 triệu reads/s, latency <5ms từ S3

**Tình huống:** Media catalog server kéo nội dung từ S3 với hơn 1 triệu read/s trong thời gian ngắn. Latency phải dưới 5ms. Giải pháp nào tốt nhất?

**✅ Đáp án đúng: A) Cập nhật code để dùng Amazon ElastiCache for Redis cluster**

> **Lý do:** ElastiCache Redis lưu data trong bộ nhớ (in-memory), cung cấp latency dưới millisecond và hỗ trợ hàng triệu request/s. Đây là cách tối ưu khi cần cải thiện hiệu suất đọc từ S3 cho media catalog server — Redis hoạt động như application-side cache, cho phép đọc cực nhanh mà không cần đụng đến S3 mỗi lần.

**❌ Tại sao các đáp án khác sai:**
- **B) CloudFront + Edge Locations** — CloudFront dùng để đưa content đến gần người dùng, không phải tối ưu truyền thông nội bộ từ S3 đến media catalog server.
- **C) DynamoDB Accelerator (DAX)** — DAX chỉ hoạt động với DynamoDB, không dùng được với S3.
- **D) Instance Store trên media catalog server** — Cải thiện disk local, không liên quan đến tốc độ đọc từ S3.

---

### Câu 8: Key-value store cho ứng dụng Lambda

**Tình huống:** Ứng dụng on-premises lưu trữ lớn dữ liệu semi-structured dạng key-value, sẽ migrate sang Lambda. Cần datastore highly scalable.

**✅ Đáp án đúng: D) Amazon DynamoDB**

> **Lý do:** DynamoDB là NoSQL database lưu dữ liệu theo cặp key-value, lý tưởng cho semi-structured data và tự scale không giới hạn. Tích hợp tốt với Lambda không cần quản lý server.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon EFS** — EFS là file system, không phù hợp để lưu key-value pairs.
- **B) Amazon RDS MySQL** — RDS là SQL/relational database, dành cho structured data.
- **C) Amazon EBS** — EBS là block storage gắn với EC2 instances, Lambda không dùng được EBS.

---

### Câu 17: In-memory cache cho web app on-premises migrate lên AWS, cần HA và replication

**Tình huống:** Database layer đang dùng in-memory cache. Cần managed solution hỗ trợ HA và replication.

**✅ Đáp án đúng: A) Amazon ElastiCache Redis**

> **Lý do:** ElastiCache Redis là in-memory database hỗ trợ Multi-AZ và replication. Đây là lựa chọn duy nhất trong số các options đáp ứng đủ 3 yêu cầu: in-memory, HA, và replication.

**❌ Tại sao các đáp án khác sai:**
- **C) Amazon ElastiCache Memcached** — Memcached không hỗ trợ HA và Multi-AZ.
- **B) Amazon RDS Multi-AZ** — RDS là relational database, không phải in-memory cache.
- **D) Amazon DynamoDB** — DynamoDB không phải in-memory cache; caching cho DynamoDB là DAX.

---

### Câu 24: Migrate MySQL on-premises, cần HA và automatic failover theo AZ

**Tình huống:** Server MySQL on-premises cần migrate lên AWS. Yêu cầu managed solution với HA và tự động failover khi AZ outage.

**✅ Đáp án đúng: A) Dùng AWS DMS để migrate trực tiếp sang Amazon RDS MySQL Multi-AZ**

> **Lý do:** DMS (Database Migration Service) cho phép migrate MySQL on-premises lên RDS MySQL Multi-AZ một cách trực tuyến, không cần chuyển đổi schema (cùng engine MySQL). RDS Multi-AZ tự động handle HA và failover giữa các AZ.

**❌ Tại sao các đáp án khác sai:**
- **B) DMS migrate sang Amazon EC2 MySQL Multi-AZ** — Không có tính năng "Multi-AZ" trên EC2 MySQL. Multi-AZ chỉ có trên RDS.
- **C) Snapshot + DataSync sang S3 rồi launch RDS** — Không thể tạo snapshot của MySQL server on-premises.
- **D) DMS + Schema Conversion Tool (SCT)** — SCT không cần thiết khi migrate MySQL sang RDS MySQL (cùng engine).

---

### Câu 34: RDS MySQL gần hết storage, muốn không cần manual intervention

**Tình huống:** RDS MySQL instance đang gần đầy storage. Công ty muốn luôn đủ dung lượng mà không cần vận hành thủ công.

**✅ Đáp án đúng: A) Bật tính năng automatic storage scaling cho MySQL instance**

> **Lý do:** RDS Automatic Storage Scaling tự động tăng dung lượng lưu trữ khi sắp đầy mà không cần can thiệp thủ công hay downtime — đây là giải pháp zero overhead hoàn hảo cho yêu cầu này.

**❌ Tại sao các đáp án khác sai:**
- **B) Migrate sang instance lớn hơn** — Tốn công migrate và vẫn có thể đầy lại.
- **C) Lifecycle policy xóa data cũ** — Có thể xóa data cần thiết; không phải giải pháp bền vững.
- **D) ElastiCache để offload read** — Giải quyết vấn đề performance, không phải storage.

---

### Câu 46: Reporting tool cần HA và không ảnh hưởng production RDS MySQL

**Tình huống:** Production app dùng RDS MySQL. Cần xây reporting tool truy cập cùng data, phải HA và không ảnh hưởng performance production.

**✅ Đáp án đúng: B) Tạo Multi-AZ RDS Read Replica từ production RDS instance**

> **Lý do:** Read Replica Multi-AZ vừa offload read traffic cho reporting (không ảnh hưởng production), vừa có standby ở AZ khác để đảm bảo HA cho chính replica đó.

**❌ Tại sao các đáp án khác sai:**
- **A) Single-AZ Read Replica + tạo thêm replica từ replica** — Không đảm bảo HA tốt bằng Multi-AZ.
- **C) Cross-region Multi-AZ deployment** — Không thể tạo cross-region Multi-AZ deployment với RDS.
- **D) Amazon Data Lifecycle Manager** — Chỉ quản lý snapshots, không phải giải pháp HA cho reporting.

---

### Câu 51: E-commerce cần key-value database highly scalable

**Tình huống:** Web app e-commerce cần key-value database có khả năng scale cao.

**✅ Đáp án đúng: C) Amazon DynamoDB**

> **Lý do:** DynamoDB là fully managed NoSQL database dạng key-value, cung cấp hiệu suất nhanh và predictable với seamless scalability — đây là lựa chọn tốt nhất cho key-value store.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon RDS** — RDS là relational (SQL) database, không phải key-value.
- **B) Amazon RedShift** — RedShift là data warehouse cho OLAP workloads.
- **D) Amazon ElastiCache** — ElastiCache là in-memory caching database, không phải persistent key-value database.

---

### Câu 53: MySQL chỉ dùng vài lần/tuần, cần auto instantiation và scaling

**Tình huống:** Ứng dụng cần MySQL database chỉ dùng vài lần/tuần cho các khoảng thời gian ngắn. Cần tự động khởi động và scale.

**✅ Đáp án đúng: D) Amazon Aurora Serverless**

> **Lý do:** Aurora Serverless tự động start, stop, và scale capacity dựa trên nhu cầu. Đây là giải pháp lý tưởng cho infrequently-used applications vì bạn chỉ trả tiền khi thực sự dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon RDS MySQL** — Cần instance chạy liên tục, tốn tiền hơn khi ít dùng.
- **B) EC2 instance với MySQL** — Phải quản lý instance, tốn kém và overhead cao.
- **C) Amazon Aurora** — Aurora thông thường cũng cần instance chạy liên tục.

---

### Câu 62: Disaster recovery multi-Region, RPO 1 giây, RTO 1 phút

**Tình huống:** Cần giải pháp relational database cho DR đa Region với RPO 1 giây và RTO 1 phút.

**✅ Đáp án đúng: C) Amazon Aurora Global Database**

> **Lý do:** Aurora Global Database có cross-region replication latency thường dưới 1 giây (đáp ứng RPO 1s) và có thể recover trong dưới 1 phút khi có outage toàn Region (đáp ứng RTO 1 phút). Đây là giải pháp duy nhất đáp ứng cả hai chỉ tiêu này.

**❌ Tại sao các đáp án khác sai:**
- **A) RDS Multi-AZ** — Multi-AZ là trong cùng Region, không phải đa Region.
- **B) DynamoDB global tables** — DynamoDB là NoSQL, không phải relational database.
- **D) RDS cross-Region replica** — Latency replication thường cao hơn 1 giây; promote replica cũng mất nhiều hơn 1 phút.

---

## AWS Networking & Content Delivery

> **💡 Điểm cần nhớ:**
> - NAT Gateway đặt trong public subnet, private subnet route đến nó — không phải trong private subnet
> - Direct Connect Gateway + Virtual Private Gateway để cross-account Direct Connect
> - Gateway VPC Endpoint cho S3 và DynamoDB (miễn phí, không qua internet)
> - CloudFront dùng cho streaming video và deliver content toàn cầu
> - Global Accelerator tối ưu TCP/UDP performance, không phải HTTP caching
> - Lambda@Edge: chạy code tại CloudFront edge để xử lý/compress nội dung
> - WebSocket API + VPC Link cho real-time chat với backend trong private subnet

---

### Câu 2: Cross-account Direct Connect routing giữa 3 account

**Tình huống:** Account Z có 2 Direct Connect kết nối đến 2 văn phòng. Account A và B cần route qua Direct Connect của Account Z. Đã có Direct Connect gateway trong Account Z.

**✅ Đáp án đúng: B) Associate Direct Connect gateway với virtual private gateway trong Account A và B**

> **Lý do:** Để cross-account Direct Connect hoạt động, các account A và B cần tạo Virtual Private Gateway (VPG) trong VPC của mình và associate với Direct Connect gateway ở Account Z. Sau khi Account Z chấp nhận, A và B có thể route traffic qua Direct Connect gateway.

**❌ Tại sao các đáp án khác sai:**
- **A) Associate với transit gateway ở mỗi region** — Phù hợp khi có nhiều VPC trong cùng Region, không phải cross-account scenario này.
- **C) Tạo VPC Endpoint đến Direct Connect gateway** — Không thể tạo VPC endpoint cho Direct Connect gateways.
- **D) PrivateLink + ENIs** — Không thể dùng PrivateLink để publish Direct Connect gateway.

---

### Câu 5: EC2 trong private subnet cần gọi API internet, highly available

**Tình huống:** EC2 instances trong private subnet (sau ALB ở public subnet) cần gọi internet API. Cần highly available.

**✅ Đáp án đúng: D) Tạo NAT gateway trong public subnet của mỗi AZ, cập nhật route table của private subnet**

> **Lý do:** NAT Gateway phải đặt trong public subnet (có public IP và dùng Internet Gateway). Để HA, cần một NAT Gateway cho mỗi AZ. Private subnet route table cần có route đến NAT Gateway.

**❌ Tại sao các đáp án khác sai:**
- **A) Tạo NAT gateway và gắn vào VPC** — Không gắn NAT Gateway vào VPC, phải thêm vào public subnet.
- **B) Cấu hình Internet Gateway, thêm route vào private subnet** — EC2 trong private subnet không có public IP, không thể dùng Internet Gateway trực tiếp.
- **C) Tạo NAT instance trong private subnet** — NAT instance phải đặt trong public subnet, không phải private.

---

### Câu 10: Thu thập traffic info (source, destination, protocol) đến ELB

**Tình huống:** Cần capture thông tin về traffic đến ELB bao gồm source, destination, protocol.

**✅ Đáp án đúng: A) Tạo VPC flow log cho mỗi network interface gắn với ELB**

> **Lý do:** VPC Flow Logs capture thông tin chi tiết về traffic (source IP, destination IP, protocol, ports...). Tạo flow log cho từng network interface của ELB cho phép giám sát chính xác nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) CloudTrail logging với packet capturing** — CloudTrail theo dõi API actions, không capture packet.
- **C) CloudWatch Logs** — Không tự động ghi thông tin traffic network.
- **D) VPC flow log cho subnet** — Flow log cho từng network interface chính xác hơn và bảo mật hơn.

---

### Câu 7: EC2 web tier không accessible trực tiếp từ internet

**Tình huống:** Web tier EC2 instances không được accessed trực tiếp từ internet.

**✅ Đáp án đúng: A) Launch EC2 trong private subnet, tạo Application Load Balancer trong public subnet**

> **Lý do:** ALB trong public subnet nhận traffic từ internet và forward đến EC2 trong private subnet. EC2 không có public IP, không accessible trực tiếp. Đây là kiến trúc chuẩn 3-tier.

**❌ Tại sao các đáp án khác sai:**
- **B) Private subnet + NAT gateway** — NAT gateway cho phép EC2 ra internet, không cho phép internet vào — ứng dụng sẽ không accessible.
- **C) Public subnet + WAF** — EC2 trong public subnet vẫn có thể accessible trực tiếp qua public IP.
- **D) Public subnet + ALB ở public subnet** — EC2 vẫn trong public subnet, vẫn có thể bị access trực tiếp.

---

### Câu 19: Real-time chat, WebSocket API, backend trong private subnet

**Tình huống:** Ứng dụng real-time chat cần WebSocket API. Backend trong container ở private subnet của VPC.

**✅ Đáp án đúng: A) WebSocket API + API Gateway + EKS trong private subnet + VPC Link**

> **Lý do:** WebSocket API phù hợp cho real-time communication (persistent connection). VPC Link cung cấp kết nối private an toàn giữa API Gateway và EKS cluster trong private subnet. REST API không phù hợp cho real-time (request-response model).

**❌ Tại sao các đáp án khác sai:**
- **B) REST API + EKS + VPC Link** — REST API không hỗ trợ real-time/persistent connection.
- **C) WebSocket API + EKS + Security Group** — Security group kiểm soát traffic ở instance level, không phải cách tốt nhất để secure access vào VPC từ API Gateway.
- **D) REST API + EKS + Security Group** — Sai cả về loại API lẫn cơ chế bảo mật.

---

### Câu 22: Gaming multiplayer TCP/UDP, cần tăng performance và giảm latency

**Tình huống:** Gaming service dùng TCP và UDP, hiện có NLB nhiều Region với Route 53. Cần tăng performance và giảm latency.

**✅ Đáp án đúng: C) Triển khai AWS Global Accelerator trước NLBs**

> **Lý do:** AWS Global Accelerator cải thiện performance cho TCP và UDP bằng cách route traffic qua AWS global network infrastructure, giảm jitter và cải thiện performance tổng thể — đây là lựa chọn tốt nhất cho gaming applications dùng TCP/UDP.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFront + Cache-Control** — CloudFront là CDN cho HTTP/HTTPS, không trực tiếp cải thiện TCP/UDP performance cho gaming.
- **B) Thay NLB bằng ALB + latency-based routing** — ALB là layer 7, không support raw TCP/UDP traffic cần cho gaming.
- **D) API Gateway + caching** — API Gateway không phù hợp cho real-time gaming; caching không giúp ích cho dynamic gaming data.

---

### Câu 35: API với sporadic access, từ 0 đến burst traffic lớn

**Tình huống:** API cho phép access data từ RDS. Traffic sporadic, có thể từ 0 đến burst lớn.

**✅ Đáp án đúng: C) API Gateway + AWS Lambda functions**

> **Lý do:** Lambda chỉ tính phí khi có request, tự động scale từ 0 đến hàng nghìn concurrent executions. Kết hợp với API Gateway là kiến trúc lý tưởng cho sporadic traffic — không tốn tiền khi không có request.

**❌ Tại sao các đáp án khác sai:**
- **A) API Gateway + Amazon ECS** — ECS có nhiều overhead hơn Lambda cho use case này.
- **B) API Gateway + Elastic Beanstalk** — Elastic Beanstalk dựa trên EC2, phải chạy liên tục.
- **D) API Gateway + EC2 Auto Scaling** — EC2 vẫn cần instance tối thiểu chạy liên tục; scale chậm hơn Lambda.

---

### Câu 40: HTTPS badge reader messages, cần HA, lưu vào durable storage

**Tình huống:** Badge readers gửi messages qua HTTPS. Cần hệ thống HA để xử lý và lưu vào durable data store.

**✅ Đáp án đúng: B) API Gateway HTTPS endpoint + Lambda function + DynamoDB**

> **Lý do:** API Gateway cung cấp secure HTTPS endpoint. Lambda xử lý event-driven (scale tốt cho sporadic badge reads). DynamoDB là highly scalable, durable storage tốt cho future analysis.

**❌ Tại sao các đáp án khác sai:**
- **A) EC2 HTTPS endpoint + S3** — EC2 khởi động mất vài phút, không phù hợp cho badge reads vài giây.
- **C) Lambda qua Route 53** — Route 53 là DNS service, không dùng để route messages đến Lambda.
- **D) S3 gateway endpoint + Site-to-Site VPN** — VPC endpoints cho kết nối nội bộ AWS, không phải external devices.

---

### Câu 41: Video streaming toàn cầu (real-time và on-demand)

**Tình huống:** Website streaming video có người dùng toàn cầu. Cần tối ưu performance cho cả real-time và on-demand streaming.

**✅ Đáp án đúng: A) Amazon CloudFront**

> **Lý do:** CloudFront là CDN hỗ trợ streaming video qua nhiều protocol dựa trên HTTP, bao gồm cả on-demand và real-time (live) streaming, với edge locations toàn cầu để giảm latency cho users ở mọi nơi.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Global Accelerator** — Tốn kém hơn CloudFront cho video streaming; CloudFront tối ưu hơn cho content delivery.
- **C) Amazon Route 53** — Chỉ là DNS service, không deliver content.
- **D) S3 Transfer Acceleration** — Dùng để tăng tốc upload lên S3, không phải delivery đến end users.

---

### Câu 42: API với provisioned concurrency để giảm cold start

**Tình huống:** Telecom API có traffic spikes lớn, cần low latency consistent và ít operational overhead.

**✅ Đáp án đúng: C) Amazon API Gateway + AWS Lambda với provisioned concurrency**

> **Lý do:** Provisioned concurrency trong Lambda giữ một pool functions luôn "warm" (không cold start), đảm bảo low latency ngay cả lúc traffic spike. Kết hợp với API Gateway cho giải pháp serverless fully managed.

**❌ Tại sao các đáp án khác sai:**
- **A) Elastic Beanstalk + Auto Scaling** — Không đảm bảo low latency trong mọi tình huống spike.
- **B) API Gateway + Fargate** — Fargate có overhead quản lý container lifecycle cao hơn Lambda.
- **D) EC2 + ALB + manual scaling** — Manual scaling không đáp ứng tự động; operational overhead cao.

---

### Câu 65: Unique files, giảm data transfer costs, không sửa app

**Tình huống:** App tạo unique files gửi qua CloudFront. Muốn giảm data transfer costs mà không sửa application.

**✅ Đáp án đúng: D) Dùng Lambda@Edge để compress files trước khi gửi đến users**

> **Lý do:** Lambda@Edge chạy code tại CloudFront edge locations, có thể compress files trước khi gửi đến người dùng, giảm data egress costs đáng kể mà không cần thay đổi application backend.

**❌ Tại sao các đáp án khác sai:**
- **A) Enable caching trên CloudFront** — Files là unique per request, caching không giúp ích.
- **B) AWS Global Accelerator** — Mục tiêu là giảm cost, không phải latency; GA cũng không giúp giảm transfer cost.
- **C) S3 Transfer Acceleration** — Dùng để tăng tốc upload, không giảm download costs.

---

## AWS Compute

> **💡 Điểm cần nhớ:**
> - Lambda: cost-effective nhất cho short-duration, event-driven workloads (trả tiền khi dùng)
> - NAT Gateway: phải ở public subnet, không phải private subnet
> - EBS sc1 (Cold HDD): rẻ nhất, cho data ít access, sequential reads
> - EBS io1/io2: cho high IOPS, consistent performance, low latency
> - EBS gp2/gp3: general purpose, cost-effective, burst to 3,000 IOPS
> - EBS Multi-Attach: chỉ hỗ trợ io1 và io2 (không hỗ trợ gp2)
> - Cluster Placement Group: low-latency, high-throughput cho HPC
> - Target Tracking Scaling: tốt nhất để duy trì CPU target cụ thể
> - Scheduled Scaling: cho workload có pattern theo thời gian biết trước
> - AMI copy across Regions + launch từ AMI: cách DR cho EC2

---

### Câu 3: Xử lý data từ S3 trong vài giây, memory <256MB, cost-effective nhất

**Tình huống:** Tool phân tích data từ S3 bucket, xử lý vài giây, kết quả ghi vào S3 khác. Memory <256MB. Giải pháp cost-effective nhất?

**✅ Đáp án đúng: B) AWS Lambda functions**

> **Lý do:** Lambda là lựa chọn cost-effective nhất vì chỉ trả tiền khi code chạy (không tốn tiền khi idle). Không cần provisioning server. Max execution time 900s, max memory 3008MB — đáp ứng hoàn toàn yêu cầu.

**❌ Tại sao các đáp án khác sai:**
- **A) AWS Fargate tasks** — Fargate chạy Docker container và tính phí theo running time, đắt hơn Lambda cho workload ngắn.
- **C) Amazon EC2 spot instances** — EC2 phải chạy liên tục chờ jobs, kém cost-effective và có thể bị terminate.
- **D) Elastic Beanstalk** — Dựa trên EC2, phải chạy liên tục, tốn kém hơn Lambda.

---

### Câu 6: Legacy app, data ít được access, reads sequential, EBS rẻ nhất

**Tình huống:** Legacy app có nhiều data ít được accessed, khi access thì sequential. Cần EBS volume type rẻ nhất.

**✅ Đáp án đúng: A) Cold HDD (sc1)**

> **Lý do:** sc1 là loại EBS rẻ nhất, phù hợp cho infrequently accessed data và throughput-oriented workloads như sequential data access — đây là exactly những gì yêu cầu mô tả.

**❌ Tại sao các đáp án khác sai:**
- **B) Provisioned IOPS SSD (io1)** — Đắt nhất, dành cho high IOPS workloads.
- **C) General Purpose SSD (gp2)** — SSD đắt hơn sc1, dùng cho general purpose.
- **D) Throughput Optimized HDD (st1)** — st1 cũng cho throughput-oriented nhưng đắt hơn sc1 và tốt cho frequently accessed data.

---

### Câu 9: MySQL trên EC2, high I/O, constant writes, cần consistent performance và low latency

**Tình huống:** MySQL database trên EC2, high I/O và constant writes vào một table. Cần EBS volume type cho consistent performance và low latency nhất.

**✅ Đáp án đúng: B) Provisioned IOPS SSD (io1)**

> **Lý do:** io1 cung cấp performance cao nhất và consistent nhất với IOPS được cấu hình trước. Phù hợp nhất cho I/O-intensive database workloads đòi hỏi low latency liên tục.

**❌ Tại sao các đáp án khác sai:**
- **A) General Purpose SSD (gp2)** — Không tốt nhất khi cần high I/O nhất quán.
- **C) Throughput Optimized HDD (st1)** — HDD không phù hợp cho low latency workloads.
- **D) Cold HDD (sc1)** — Rẻ nhất, dành cho ít access — không phù hợp cho workload này.

---

### Câu 11: DR cho EC2 instances sang Region khác (multi-select)

**Tình huống:** Cần đảm bảo EC2 instances có thể launch ở Region khác khi disaster. Chọn 2 bước.

**✅ Đáp án đúng: B) Tạo AMI của instances và copy sang Region khác + D) Launch instances ở Region thứ hai từ AMI**

> **Lý do:** Tạo AMI capture toàn bộ state của EC2 instance. Copy AMI sang Region thứ hai là phương pháp DR chuẩn. Sau đó launch từ AMI trong Region đó khi cần.

**❌ Tại sao các đáp án khác sai:**
- **A) Launch instances dùng S3 API** — Không thể access AMI/snapshots qua S3 API, phải dùng EC2 API.
- **C) Enable cross-region snapshots** — Không có tính năng "cross-region snapshots" tự động cho EC2.
- **E) Copy snapshots qua S3 cross-region replication** — Không thể làm việc với snapshots qua S3.

---

### Câu 13: Multi-tier app, single AZ, thêm HA (multi-select)

**Tình huống:** Web tier và database tier trong cùng AZ, private subnets. Cần thêm HA. Chọn 2 bước.

**✅ Đáp án đúng: B) Tạo Auto Scaling group + ALB spanning multiple AZs + E) Tạo private subnets mới ở AZ khác và migrate database sang RDS Multi-AZ**

> **Lý do:** Auto Scaling group + ALB trên nhiều AZ đảm bảo HA cho web tier. Migrate database sang RDS Multi-AZ đảm bảo HA cho database tier. Cùng nhau tạo kiến trúc fully redundant.

**❌ Tại sao các đáp án khác sai:**
- **A) Public subnets cùng AZ** — Nếu cùng AZ, khi AZ fail vẫn mất cả hai subnets.
- **C) Thêm existing instances vào ASG đằng sau ALB** — Instances đang trong single AZ, cần ASG mới spanning multiple AZs.
- **D) Tạo subnets ở AZ khác + database EC2 trong 1 AZ** — Database trong single AZ không phải HA.

---

### Câu 16: Python app chạy mỗi 15 phút, ~2 phút runtime, 1.5GB memory, minimize cost

**Tình huống:** Python app phân tích real-time data, chạy mỗi 15 phút, mất ~2 phút, cần 1.5GB memory. Minimize costs.

**✅ Đáp án đúng: B) Lambda function với 1.5GB memory + EventBridge schedule mỗi 15 phút**

> **Lý do:** Lambda là cost-effective nhất vì chỉ trả tiền cho thời gian chạy (2 phút/lần, 4 lần/giờ). EventBridge có thể trigger Lambda theo schedule định kỳ 15 phút. Không cần quản lý infrastructure.

**❌ Tại sao các đáp án khác sai:**
- **A) App2Container + ECS Fargate** — Fargate vẫn tốn tiền cho idle time giữa các lần chạy, không cost-effective bằng Lambda.
- **C) App2Container + EC2 + CloudWatch alarm để stop** — Quản lý phức tạp; EC2 start/stop không đúng timing.
- **D) EC2 + manual start/stop** — Manual intervention không tự động, overhead cao.

---

### Câu 20: RDS MySQL downtime 3 phút khi failover, minimize downtime khi scale

**Tình huống:** Web app bị downtime ~3 phút mỗi khi failover RDS MySQL. Cần giảm downtime với minimal overhead.

**✅ Đáp án đúng: D) Cấu hình Amazon RDS Proxy và cập nhật app kết nối qua proxy endpoint**

> **Lý do:** RDS Proxy giữ connection pool và tự động kết nối đến standby instance trong quá trình failover, giảm failover time xuống còn rất ít (vài giây thay vì vài phút) — và không ảnh hưởng đến connection của application.

**❌ Tại sao các đáp án khác sai:**
- **A) Thêm Read Replicas** — Read replicas giúp scale reads, không giảm downtime khi failover.
- **B) Secondary RDS cluster cùng Region, đổi endpoint thủ công** — Quản lý phức tạp và manual, có thể có inconsistency.
- **C) ElastiCache for Redis** — ElastiCache là in-memory cache, không giải quyết vấn đề database failover.

---

### Câu 21: Multi-Region expansion với Aurora, HA tối đa

**Tình huống:** Multinational org muốn launch services ở Region mới, dùng Aurora, cần maximum HA minimal interruption.

**✅ Đáp án đúng: D) Application layer ở Region mới + Aurora Global Database + Route 53 failover routing + manual failover khi cần**

> **Lý do:** Aurora Global Database hỗ trợ cross-region replication với RPO ~1 giây và RTO < 1 phút. Route 53 health checks + failover routing tự động chuyển traffic. Hỗ trợ cả managed planned failover và manual unplanned failover.

**❌ Tại sao các đáp án khác sai:**
- **A) Mở rộng ASG sang Region mới** — ASG chỉ hoạt động trong một Region, không thể span qua Region.
- **B) Aurora MySQL Read Replica + promote khi fail** — Promote replica không nhanh bằng Aurora Global Database; có thể gây gián đoạn.
- **C) Aurora MySQL mới + AWS DMS replication** — DMS dành cho migration, không phải HA/DR scenario tốc độ cao.

---

### Câu 27: Concurrent writes từ nhiều EC2 lên shared block storage, Nitro-based, cùng AZ

**Tình huống:** Cần concurrent writes từ nhiều EC2 (Nitro-based, cùng AZ) lên shared block storage.

**✅ Đáp án đúng: C) Provisioned IOPS SSD (io2) EBS volumes với Amazon EBS Multi-Attach**

> **Lý do:** EBS Multi-Attach cho phép gắn một volume vào nhiều EC2 instances trong cùng AZ. Chỉ hỗ trợ io1 và io2 volumes. io2 lý tưởng cho I/O-intensive workloads với high performance.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon EFS với NFSv4.1** — EFS là file storage, không phải block storage, không đáp ứng yêu cầu high IOPS.
- **B) Amazon S3 + Transfer Acceleration** — S3 là object storage, không phải block storage.
- **D) gp2 EBS với Multi-Attach** — Multi-Attach không hỗ trợ gp2 volumes.

---

### Câu 37: Serverless app với nhiều DynamoDB tables, cần consistent performance

**Tình huống:** Serverless app cần interact với nhiều DynamoDB tables. Cần operational efficiency cao nhất.

**✅ Đáp án đúng: D) AWS AppSync với multiple data sources và resolvers**

> **Lý do:** AppSync dùng GraphQL để truy cập nhiều data sources (DynamoDB tables) trong một query, được managed và hỗ trợ real-time/offline access — lý tưởng cho serverless applications.

**❌ Tại sao các đáp án khác sai:**
- **A) Lambda + Step Functions** — Phức tạp hơn và có thêm latency cho multi-table queries.
- **B) S3 với Lambda triggers** — Không phù hợp để query DynamoDB tables.
- **C) AWS Glue + DynamoDB connector** — Glue dành cho ETL, không phải real-time data retrieval.

---

### Câu 38: EKS cluster scaling theo traffic fluctuation (multi-select)

**Tình huống:** EKS cluster cần scale up/down theo traffic patterns với minimal operational overhead. Chọn 2.

**✅ Đáp án đúng: B) Kubernetes Metrics Server để enable HPA + C) Kubernetes Cluster Autoscaler để manage số lượng nodes**

> **Lý do:** Metrics Server cung cấp resource metrics (CPU, memory) cho Horizontal Pod Autoscaler (HPA) để scale pods. Cluster Autoscaler tự động thêm/bớt nodes khi pods không có đủ resources hoặc nodes underutilized.

**❌ Tại sao các đáp án khác sai:**
- **A) Vertical Pod Autoscaler** — VPA điều chỉnh resources của pods, không scale số lượng pods/nodes.
- **D) Amazon SQS + EKS** — SQS là message queue, không trực tiếp hỗ trợ autoscaling EKS.
- **E) AWS X-Ray** — X-Ray là tracing/observability, không liên quan đến autoscaling.

---

### Câu 43: RDS encrypted backups, database hiện chưa encrypt

**Tình huống:** Production RDS MySQL với daily backups không được mã hóa. Cần enable encryption cho tương lai.

**✅ Đáp án đúng: C) Tạo snapshot, copy sang encrypted snapshot, restore database từ encrypted snapshot**

> **Lý do:** Không thể bật encryption cho existing RDS instance. Cách duy nhất là: 1) Tạo snapshot, 2) Copy snapshot với encryption enabled, 3) Restore từ encrypted snapshot tạo ra new DB instance có encryption. Từ đó mọi backup đều được mã hóa.

**❌ Tại sao các đáp án khác sai:**
- **D) Bật encrypted read replica rồi promote** — Không thể tạo encrypted read replica từ unencrypted master.
- **B) Toggle Enable encryption trong config** — Không thể bật encryption cho existing database.
- **A) Enable S3 bucket encryption** — Không có quyền truy cập S3 bucket lưu snapshots RDS.

---

### Câu 47: Month-end reports làm CPU 100%, cần handle workload

**Tình huống:** Financial app bị CPU 100% khi chạy month-end reports vào ngày và giờ cố định mỗi tháng.

**✅ Đáp án đúng: C) Cấu hình EC2 Auto Scaling scheduled scaling policy theo lịch tháng**

> **Lý do:** Vì biết chính xác thời điểm tải cao (ngày/giờ cố định mỗi tháng), scheduled scaling cho phép scale up trước khi event xảy ra, đảm bảo instances sẵn sàng trước khi reports chạy.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFront phía trước ALB** — CloudFront giúp cache static content, không giải quyết CPU compute.
- **B) Simple scaling policy theo CPU** — Simple scaling sẽ chậm trễ vì phải chờ CPU đạt 100% rồi mới scale — lúc đó đã chậm rồi.
- **D) ElastiCache** — ElastiCache là database cache, không thay thế EC2 compute.

---

### Câu 48: HPC app, EC2 cần low latency, high throughput giữa các instances

**Tình huống:** HPC application cần tất cả EC2 instances giao tiếp với nhau với low latency và high throughput.

**✅ Đáp án đúng: A) Launch EC2 instances trong cluster placement group, một AZ**

> **Lý do:** Cluster placement group đặt instances gần nhau trong cùng AZ, cho phép low-latency, high-throughput network performance cần thiết cho HPC workloads tightly-coupled.

**❌ Tại sao các đáp án khác sai:**
- **B) Spread placement group** — Spread trải instances ra distinct hardware để reduce correlated failures, không tối ưu network performance.
- **C) ASG trong 2 Regions + NLB** — ELB không thể span cross-region; cách này không giảm network latency.
- **D) ASG spanning multiple AZs** — Multiple AZs tăng latency, không giảm.

---

### Câu 49: Monitoring swap space trên EC2, không phải CloudWatch standard metric

**Tình huống:** EC2 instances nghi ngờ thiếu swap space. Cần monitoring để xác định.

**✅ Đáp án đúng: C) Cài CloudWatch agent, chạy script theo schedule, monitor SwapUtilization metrics**

> **Lý do:** CloudWatch agent cho phép thu thập system metrics và log files. SwapUtilization không phải là standard metric của CloudWatch — phải cài agent và cấu hình để gửi custom metrics này.

**❌ Tại sao các đáp án khác sai:**
- **D) Enable detailed monitoring + tạo SwapUtilization custom metric trong console** — Không tạo custom metrics trong console; phải cấu hình instances gửi metrics lên.
- **A) CloudWatch SwapUsage metric dimension trong EC2 metrics** — Không có SwapUsage trong EC2 metrics mặc định; phải là custom metric.
- **B) EC2 metadata** — Performance data không được lưu trong EC2 metadata.

---

### Câu 57: CPU 40% target tracking, nhiều AZs

**Tình huống:** App chạy tốt nhất khi CPU utilization ~40%. Cần duy trì hiệu suất này.

**✅ Đáp án đúng: B) Dùng target tracking policy để dynamically scale Auto Scaling group**

> **Lý do:** Target tracking scaling policy cho phép set metric target (CPU 40%) và ASG tự động thêm/bớt instances để giữ metric ở target value đó. Đây là cách chính xác nhất để duy trì CPU target.

**❌ Tại sao các đáp án khác sai:**
- **A) Simple scaling policy** — Simple scaling thêm instances khi đạt threshold, không maintain target liên tục.
- **C) Lambda update desired capacity** — Có thể làm nhưng không tự động như target tracking.
- **D) Scheduled scaling** — Dùng cho known time patterns, không dynamic theo load.

---

### Câu 59: CPU 40% target, fleet EC2, Auto Scaling Group (câu tương tự)

**Tình huống:** Web app fleet EC2 trong ASG, muốn giữ CPU fleet ở 40%.

**✅ Đáp án đúng: B) Dùng target tracking policy giữ aggregate CPU utilization ở 40%**

> **Lý do:** Target tracking policy với CPU target 40% là cách đơn giản và hiệu quả nhất để duy trì CPU ở mức mong muốn — ASG tự tính toán scaling adjustments.

**❌ Tại sao các đáp án khác sai:**
- **A) Simple scaling policy — launch khi CPU đạt 40%** — Simple scaling sẽ launch instances khi CPU đạt 40%, không phải duy trì ở 40%.
- **C) Step scaling + PercentChangeInCapacity** — Không liên quan đến CPU target cụ thể.
- **D) Custom CloudWatch alarm + SNS** — Không cần custom alarm; ASG tích hợp sẵn với CloudWatch metrics.

---

## AWS Storage

> **💡 Điểm cần nhớ:**
> - S3 Standard-IA: cho data ít access nhưng cần nhanh khi access; có lifecycle policy
> - S3 Cross-Region Replication: cần versioning bật ở CẢ hai bucket (source và destination)
> - S3 Deep Archive: rẻ nhất, cho compliance data ít access, giữ dài hạn
> - EFS: shared file system, concurrent access, hỗ trợ Fargate (KHÔNG dùng EBS với Fargate)
> - FSx for Lustre + S3: ideal cho HPC workloads; integrate với S3 để import data
> - S3 Static Website: rẻ nhất cho static content (HTML/CSS/JS/images)
> - SSE-KMS: AWS quản lý data key, customer quản lý CMK (kiểm soát access), không cần rotate thủ công

---

### Câu 25: Upload/download files, files >2 năm ít access, cần scale và HA/durability

**Tình huống:** App cho phép upload/download files. Files cũ hơn 2 năm ít được access hơn. Cần scale không giới hạn, HA và durability cao.

**✅ Đáp án đúng: A) S3 với lifecycle policy chuyển objects >2 năm sang S3 Standard-IA**

> **Lý do:** S3 tự scale không giới hạn với HA và durability 99.999999999%. S3 Standard-IA phù hợp cho data ít access nhưng cần rapid access khi cần, rẻ hơn Standard. Lifecycle policy tự động quản lý transition.

**❌ Tại sao các đáp án khác sai:**
- **B) EFS với lifecycle policy sang EFS IA** — EFS transition options chỉ tối đa 90 ngày, không hỗ trợ transition sau 2 năm.
- **C) EBS + snapshots để archive data >2 năm** — Không thể xác định tuổi data trong EBS và archive theo cách này.
- **D) EBS + lifecycle policy sang S3 Glacier** — Không thể archive từ EBS sang Glacier qua lifecycle policy.

---

### Câu 26: S3 cross-region replication, source bucket đã có versioning

**Tình huống:** Data sẽ upload vào versioning-enabled S3 bucket ở us-west-1. Cần replicate sang Region khác cho DR.

**✅ Đáp án đúng: C) Tạo S3 bucket với versioning ở Region khác và cấu hình cross-Region replication**

> **Lý do:** Cross-Region Replication yêu cầu versioning được bật ở CẢ hai buckets — source VÀ destination. Source đã có versioning, nên destination cũng phải enable versioning.

**❌ Tại sao các đáp án khác sai:**
- **A) Destination bucket không có versioning** — Destination bucket cũng phải có versioning để CRR hoạt động.
- **B và D) Cross-origin resource sharing (CORS)** — CORS là cơ chế web security, không liên quan đến S3 replication.

---

### Câu 29: Data health access thường xuyên 90 ngày, sau đó giữ 7 năm cho compliance (hiếm access)

**Tình huống:** Health data cần access thường xuyên trong 90 ngày đầu, sau đó giữ 7 năm cho compliance (hiếm access).

**✅ Đáp án đúng: A) Lưu STANDARD 90 ngày rồi transition sang DEEP_ARCHIVE**

> **Lý do:** STANDARD cho frequent access (90 ngày đầu). S3 Glacier Deep Archive là rẻ nhất và phù hợp cho data hiếm khi access nhưng cần giữ lâu dài cho compliance. Lifecycle policy tự động transition.

**❌ Tại sao các đáp án khác sai:**
- **B) INTELLIGENT_TIERING sang STANDARD_IA** — Không thể transition từ INTELLIGENT_TIERING sang STANDARD_IA.
- **C) STANDARD rồi expire data** — Không thể expire vì cần giữ data 7 năm cho compliance.
- **D) STANDARD sang REDUCED_REDUNDANCY** — Không thể transition sang REDUCED_REDUNDANCY từ bất kỳ class nào.

---

### Câu 31: S3 cho documents, encrypted at rest, không muốn manage/rotate keys, muốn control access

**Tình huống:** Documents lưu trong S3 phải mã hóa at rest. Không muốn quản lý/rotate keys, nhưng muốn kiểm soát ai được access keys.

**✅ Đáp án đúng: D) Server-Side Encryption với AWS KMS-Managed Keys (SSE-KMS)**

> **Lý do:** SSE-KMS dùng AWS KMS để quản lý data keys (không cần rotate thủ công) nhưng customer có thể dùng customer managed CMK để kiểm soát key policies — ai được access keys. Đây là điểm cân bằng hoàn hảo giữa convenience và control.

**❌ Tại sao các đáp án khác sai:**
- **A) Keys lưu trong S3 bucket** — Không thể lưu encryption keys trong S3 bucket.
- **B) SSE-C (Customer-Provided Keys)** — Với SSE-C, customer phải tự quản lý và cung cấp keys — không muốn quản lý.
- **C) SSE-S3 (S3-Managed Keys)** — AWS quản lý hoàn toàn, không có cách kiểm soát access to keys.

---

### Câu 33: Lake Formation multi-account, marketing team cần access selective data

**Tình huống:** Media company có data lake (AWS Lake Formation) trên nhiều accounts. Marketing team cần access selective data từ nhiều accounts.

**✅ Đáp án đúng: D) Dùng Lake Formation tag-based access control để grant cross-account permissions**

> **Lý do:** Lake Formation tag-based access control (LF-TBAC) cho phép quản lý permissions qua tags và grant cross-account access — đây là cách có ít operational overhead nhất vì không cần replicate data hay execute commands trên từng account.

**❌ Tại sao các đáp án khác sai:**
- **A) Replicate data sang shared account** — Tốn storage và operational overhead cao.
- **B) Grant command trên mỗi account** — Phải thực hiện thủ công trên mỗi account, overhead cao khi có nhiều accounts.
- **C) AWS DataSync** — DataSync dùng để transfer data, không phải grant permissions.

---

### Câu 43 (Storage): Hosting website static HTML/CSS/JS/images, cost-effective nhất

**Tình huống:** Development team cần host website chứa HTML, CSS, client-side JavaScript, images.

**✅ Đáp án đúng: D) Tạo Amazon S3 bucket và host website ở đó**

> **Lý do:** S3 static website hosting là giải pháp rẻ nhất cho static content. Không cần server, trả tiền theo storage và requests. Perfect cho HTML/CSS/JS/images.

**❌ Tại sao các đáp án khác sai:**
- **A) Launch EC2 instance** — Đắt hơn nhiều so với S3 hosting.
- **B) Docker container trên Fargate** — Overkill cho static website, đắt hơn.
- **C) ALB với Lambda target** — Đắt hơn và không cần thiết cho static content.

---

### Câu 52: HPC app cần 135,000 IOPS, storage replicated across cluster

**Tình huống:** HPC app cần 135,000 IOPS. Storage layer được replicated qua tất cả instances trong cluster.

**✅ Đáp án đúng: B) Dùng Amazon Instance Store**

> **Lý do:** Instance Store cung cấp IOPS cực cao và latency thấp. Chi phí đã được tính trong instance charges (không tốn thêm). Vì data được replicated qua cluster, việc mất instance store khi terminate không phải vấn đề.

**❌ Tại sao các đáp án khác sai:**
- **A) EBS Provisioned IOPS với 135,000 IOPS** — Đắt hơn Instance Store vì phải trả riêng cho EBS; không cần thiết khi có replication.
- **C) S3 với byte-range fetch** — S3 là object storage, không cung cấp block-level IOPS.
- **D) Enhanced networking + EBS HDD Throughput Optimized** — HDD không phù hợp cho IOPS cao.

---

### Câu 56: HPC data từ Snowball Edge, cần low latency và high throughput cho HPC cluster

**Tình huống:** 250TB data trên Snowball Edge Storage Optimized devices. HPC cluster cần consistent low latency và high-throughput access.

**✅ Đáp án đúng: B) S3 bucket + FSx for Lustre tích hợp với S3 + truy cập từ HPC cluster**

> **Lý do:** FSx for Lustre được thiết kế cho HPC workloads, cung cấp high-performance, low-latency access. Native integration với S3 (Snowball import data vào S3 trước, sau đó FSx for Lustre mount từ S3) đáp ứng đầy đủ yêu cầu.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + Storage Gateway File Gateway** — File Gateway là hybrid storage, không phải high-performance HPC solution.
- **C) EFS + S3** — EFS standard không đủ performance cho HPC yêu cầu.
- **D) Import data trực tiếp vào FSx for Lustre** — Không thể access FSx for Lustre từ HPC instances qua cách này; phải qua S3.

---

### Câu 63: Fargate analytics app cần shared file storage, concurrent access

**Tình huống:** Analytics app trên Fargate cần storage cho phép concurrent access đến files với high performance.

**✅ Đáp án đúng: A) Tạo Amazon EFS file share + IAM role cho Fargate communicate với EFS**

> **Lý do:** EFS cung cấp shared file system với concurrent access và high performance. Fargate hỗ trợ EFS. Dùng IAM role để kiểm soát quyền truy cập.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 bucket** — S3 dùng REST API, không phải file system API — access không phải concurrent theo nghĩa file system.
- **C) EBS volume** — EBS volumes không thể share giữa nhiều Fargate tasks; EBS dùng với EC2.
- **D) FSx for Lustre** — Fargate không hỗ trợ kết nối đến FSx for Lustre.

---

## AWS Application Integration

> **💡 Điểm cần nhớ:**
> - SQS: decoupling services, consumer pulls messages (microservices process khi sẵn sàng)
> - SNS: push notifications đến subscribers — không phù hợp khi cần pull-based processing
> - Kinesis Data Firehose: delivery stream đến destinations (S3, Redshift, etc.), không phải message queue
> - SQS tốt nhất cho microservices cần scale independently với processing rate khác nhau

---

### Câu 4: REST API với long-running endpoint gây latency

**Tình huống:** Một endpoint trong REST API mất rất lâu để complete, gây latency cho toàn hệ thống.

**✅ Đáp án đúng: B) Tạo Amazon SQS queue và decouple long-running API calls**

> **Lý do:** SQS cho phép offload và decouple long-running requests, xử lý asynchronously bởi EC2 instances riêng. Khi request đến, thêm vào queue và return ngay — giảm latency cho các request khác.

**❌ Tại sao các đáp án khác sai:**
- **A) Đổi EC2 instance có enhanced networking** — Network latency không phải vấn đề; vấn đề là API call mất lâu.
- **C) Tăng ALB idle timeout** — Connection không bị ngắt; vấn đề là thời gian xử lý lâu.
- **D) Đổi sang NLB + SSL/TLS termination** — SSL termination không liên quan đến API call latency.

---

### Câu 43 (App Integration): Hai microservices ECS, cần decouple và scale independently

**Tình huống:** Hai microservices trên ECS, phần 2 chạy lâu hơn phần 1. Cần integrate và cho phép scale độc lập.

**✅ Đáp án đúng: D) Microservice 1 gửi data vào SQS queue, microservice 2 process messages từ queue**

> **Lý do:** SQS là giải pháp lý tưởng để decouple microservices với tốc độ xử lý khác nhau. Microservice 1 thêm messages vào queue (không cần chờ MS2). Microservice 2 pull và xử lý khi sẵn sàng. Mỗi service scale độc lập dựa trên load của riêng mình.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + S3 event notifications** — Message queue phù hợp hơn S3 bucket cho use case này.
- **B) SNS topic** — SNS push notifications đến subscribers ngay lập tức — microservice 2 cần pick up messages khi ready (pull-based), không phải push.
- **C) Kinesis Data Firehose** — Firehose gửi data trực tiếp đến destinations (S3, Redshift), không phải message queue.

---

## AWS Migration & Transfer

> **💡 Điểm cần nhớ:**
> - AWS DMS: migrate databases, không cần SCT khi migrate cùng engine (MySQL -> MySQL)
> - AWS Transfer Family: SFTP/FTPS/FTP managed server, lưu thẳng vào S3/EFS
> - AWS Storage Gateway: hybrid cloud storage, on-premises access đến cloud storage
> - DataSync: transfer data one-time hoặc recurring, không phải hybrid storage service

---

### Câu 14: MySQL on-premises sang AWS, cần HA và automatic failover

**Tình huống:** MySQL on-premises cần migrate sang AWS với HA và automatic failover theo AZ.

**✅ Đáp án đúng: A) Dùng AWS DMS migrate trực tiếp sang Amazon RDS MySQL Multi-AZ**

> **Lý do:** DMS migrate online không cần schema conversion (MySQL -> MySQL). RDS Multi-AZ tự động handle failover giữa AZs.

*(Xem chi tiết ở phần AWS Database - Câu 24)*

---

### Câu 28: Healthcare SFTP file processing, process ngay khi arrive, delete sau khi process

**Tình huống:** Healthcare company nhận hàng nghìn encrypted files qua FTP mỗi ngày. Cần process ngay khi file arrive, xóa sau khi process, mỗi file mất ~10 phút.

**✅ Đáp án đúng: D) AWS Transfer Family SFTP server -> S3 Standard + Lambda function + S3 event notification để trigger Lambda**

> **Lý do:** Transfer Family cung cấp managed SFTP (minimal changes cho FTP clients). S3 Standard cho reliability. S3 event notification trigger Lambda ngay khi file arrive. Lambda process và delete file. Fully serverless, operational efficient.

**❌ Tại sao các đáp án khác sai:**
- **A) Transfer Family + S3 Glacier + EC2** — S3 Glacier dùng cho archival, không phải active processing; EC2 phải manage.
- **B) Transfer Family + S3 + EC2 Auto Scaling + Lambda** — Phức tạp và tốn kém hơn cần thiết; không cần EC2 khi Lambda đủ.
- **C) EC2 SFTP server + AWS Batch + EventBridge 2 lần/ngày** — Không xử lý ngay khi files arrive; EventBridge schedule chỉ chạy 2 lần/ngày.

---

### Câu 30: On-premises storage đầy, cần offload lên AWS, data thay đổi thường xuyên, cần audit

**Tình huống:** On-premises storage đầy, cần offload lên AWS. Data thay đổi thường xuyên và phải được audit.

**✅ Đáp án đúng: D) AWS Storage Gateway để move data sang S3 + AWS CloudTrail để log management events**

> **Lý do:** Storage Gateway là hybrid cloud storage service cung cấp on-premises access đến cloud storage — phù hợp cho data thay đổi thường xuyên cần seamless access. CloudTrail log mọi management events để đáp ứng audit requirements.

**❌ Tại sao các đáp án khác sai:**
- **A) DataSync + CloudTrail** — DataSync là service transfer data (one-time hoặc recurring), không phải hybrid storage service.
- **B) Snowcone** — Snowcone không phải hybrid cloud service.
- **C) S3 Transfer Acceleration** — Transfer Acceleration tối ưu transfer speed, không phải migration service.

---

## AWS Management & Governance

> **💡 Điểm cần nhớ:**
> - SCP (Service Control Policy): kiểm soát tập trung permissions cho toàn Organizations
> - AWS Budgets: quản lý cost, cần IAM role (không phải IAM user) để execute budget actions
> - AWS Service Catalog: portfolio cho phép clients self-service IT services
> - AWS Cost Explorer API: programmatic access đến cost data, hỗ trợ pagination
> - CloudWatch agent: cần thiết cho custom metrics như SwapUtilization, memory
> - AWS Budgets KHÔNG hỗ trợ real-time monitoring (có thể delay đến 24 giờ)

---

### Câu 18: Organizations với nhiều accounts, giới hạn specific API actions, cách đơn giản nhất

**Tình huống:** AWS Organizations với nhiều accounts. Cần giới hạn tập trung một số API actions. Cách đơn giản nhất?

**✅ Đáp án đúng: D) Tạo service control policy trong root organizational unit để deny access**

> **Lý do:** SCPs cung cấp central control cho tất cả accounts trong Organization. Đặt SCP ở root OU áp dụng cho mọi account — đây là cách đơn giản nhất và ít overhead nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Network ACL** — NACL kiểm soát network traffic, không phải API actions.
- **B) IAM policy trong root account gắn vào users/groups** — Không hiệu quả và không central management.
- **C) Cross-account roles** — Phức tạp và không restrict API actions within account.

---

### Câu 17 (Management): Nhiều accounts, phân bổ budget khác nhau, ngăn provision thêm khi hết budget (multi-select 3)

**Tình huống:** Nhiều AWS accounts trong Organizations, muốn allocate budgets khác nhau cho mỗi account và ngăn provision thêm khi hết budget. Chọn 3.

**✅ Đáp án đúng: A) Dùng AWS Budgets qua Billing and Cost Management console + C) Setup IAM role với permissions cho AWS Budgets execute budget actions + E) Cấu hình alerts trong Budgets và link budget action với IAM role**

> **Lý do:** AWS Budgets cho phép set budgets per account. IAM role (không phải IAM user) là best practice để cho Budgets execute actions. Budget action kết nối với IAM role để tự động ngăn provisioning khi hết budget.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Budgets với cost threshold** — Không chính xác; budgets không set theo "cost threshold per account" theo cách này.
- **D) IAM user thay vì IAM role** — IAM user có long-term credentials; IAM role là best practice cho automated actions.
- **F) Real-time monitoring** — AWS Budgets không hỗ trợ real-time; data có thể delay đến 24 giờ.

---

### Câu 32: Service Catalog cho clients self-service

**Tình huống:** Software firm muốn centrally manage và distribute tools/solutions cho clients tự phục vụ.

**✅ Đáp án đúng: B) Tạo AWS Service Catalog portfolios cho clients**

> **Lý do:** AWS Service Catalog cho phép tổ chức tạo và quản lý catalog of IT services approved for use on AWS. Clients có thể self-discover và sử dụng từ portfolio — đây chính xác là use case của Service Catalog.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFormation stacks** — Không cung cấp self-service discovery cho clients.
- **C) Systems Manager documents** — SSM documents dùng cho managed instances, không phải self-service catalog.
- **D) AWS Config rules** — Config dùng để assess/audit configurations, không phải distribute solutions.

---

### Câu 36: Cost Explorer API để lấy cost data và project costs lập trình

**Tình huống:** Cần fetch cost data năm nay và project costs 12 tháng tới lập trình với minimal operational burden.

**✅ Đáp án đúng: A) Dùng AWS Cost Explorer API với pagination cho large data sets**

> **Lý do:** Cost Explorer API cung cấp programmatic access đến cost và usage data, hỗ trợ aggregated queries và pagination — đây là cách minimal overhead nhất để tích hợp cost data vào dashboard.

**❌ Tại sao các đáp án khác sai:**
- **B) Cost Explorer .csv reports** — Không programmatically accessible, phải download thủ công.
- **C) AWS Budgets actions qua FTP** — Budgets không hỗ trợ transmit data qua FTP.
- **D) AWS Budgets reports qua SMTP** — Budgets không hỗ trợ dispatch data qua SMTP.

---

### Câu 50: CloudWatch monitoring SwapUtilization cho EC2 (đã có ở AWS Compute - Câu 49)

*(Xem phần AWS Compute - Câu 49 về CloudWatch Agent và SwapUtilization)*

---

### Câu 55: Nhiều accounts, restrict launch EC2 lớn, least operational overhead

**Tình huống:** Nhiều AWS accounts, muốn restrict launch EC2 lớn trong tất cả accounts với least operational overhead.

**✅ Đáp án đúng: C) Tạo Organizations bao gồm tất cả accounts và tạo SCP deny launch EC2 lớn**

> **Lý do:** SCP trong AWS Organizations áp dụng cho tất cả accounts trong org — cách tập trung nhất và ít overhead nhất để enforce guardrails.

**❌ Tại sao các đáp án khác sai:**
- **A) Service-linked role cho EC2** — Không thể tạo service-linked roles; AWS tạo với predefined policies.
- **B) Resource-based policy gắn vào EC2** — Không thể gắn resource-based policy vào EC2.
- **D) IAM role trong từng account** — Kém hiệu quả; phải setup trong mỗi account riêng lẻ.

---

## AWS Security, Identity, & Compliance

> **💡 Điểm cần nhớ:**
> - Root user: dùng strong password + MFA; không thể delete root user
> - SSE-KMS: AWS quản lý data keys, customer quản lý CMK (control access) — không cần rotate thủ công
> - KMS mã hóa cả EBS lẫn RDS — đây là giải pháp đầy đủ cho PII encryption at rest
> - GuardDuty: detect và remediate compromise của EC2, S3, accounts
> - Gateway VPC Endpoint + S3 bucket policy: private connection từ EC2 đến S3
> - SCP: giới hạn permissions cho toàn Organization
> - SSL/TLS mã hóa data in transit, KHÔNG phải at rest

---

### Câu 23: Bảo mật root user account (multi-select 2)

**Tình huống:** Cần bảo mật AWS account root user access. Chọn 2 actions.

**✅ Đáp án đúng: A) Đảm bảo root user dùng strong password + B) Enable multi-factor authentication (MFA) cho root user**

> **Lý do:** Đây là best practices cơ bản nhất: strong password và MFA. Root user có full privileges không thể restrict — bảo vệ account là tối quan trọng.

**❌ Tại sao các đáp án khác sai:**
- **C) Lưu root user access keys trong S3 encrypted bucket** — Best practice là lock away hoặc delete access keys, không lưu trong S3 dù encrypted.
- **D) Thêm root user vào group có admin permissions** — Không cần và không restrict được access.
- **E) Delete root user account** — Không thể delete root user account.

---

### Câu 44: Private subnet EC2 cần private và secure connection đến S3

**Tình huống:** EC2 trong private subnet cần kết nối private và secure đến S3 bucket, data confidential.

**✅ Đáp án đúng: C) Setup S3 bucket policies để allow access từ VPC endpoint**

> **Lý do:** Gateway VPC endpoint cho S3 tạo private connection đến S3 (không qua internet). S3 bucket policy restrict access chỉ từ VPC endpoint — double security: private connection + access control.

**❌ Tại sao các đáp án khác sai:**
- **A) IAM policy grant read-write access** — IAM policy không enable private access; vẫn cần VPC endpoint.
- **B) Encryption cho S3 bucket với KMS** — Mã hóa at rest, không secure connection.
- **D) Custom SSL/TLS certificate trên S3** — Không thể thêm custom certificate vào S3.

---

### Câu 45: Detect và remediate compromise của EC2 và S3

**Tình huống:** Administrator muốn detect và remediate compromise của EC2 instances và S3 buckets.

**✅ Đáp án đúng: D) Amazon GuardDuty**

> **Lý do:** GuardDuty là threat detection service với built-in detection cho reconnaissance, instance compromise, account compromise, và bucket compromise. Hỗ trợ automated response qua CloudWatch Events + Lambda.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon Cognito** — Dùng cho user authentication/sign-up cho mobile apps.
- **B) Amazon Inspector** — Inspector identify vulnerabilities và evaluate security best practices, không detect active compromise.
- **C) Amazon Macie** — Macie detect và protect sensitive data trong S3, không detect compromise.

---

### Câu 64: PII encryption at rest trên EC2/EBS và RDS

**Tình huống:** App trên EC2 với EBS và RDS. PII phải được mã hóa at rest.

**✅ Đáp án đúng: B) Cấu hình Amazon EBS encryption và Amazon RDS encryption với AWS KMS keys**

> **Lý do:** Cần mã hóa at rest cho CẢ HAI nơi lưu trữ: EBS volumes (EC2) VÀ RDS database. KMS keys có thể encrypt cả hai. RDS với KMS mã hóa DB instance, logs, backups, và snapshots.

**❌ Tại sao các đáp án khác sai:**
- **A) Enable RDS encryption + Amazon Macie** — Không mã hóa EBS volumes; Macie không dùng được với RDS.
- **C) SSL/TLS encryption** — SSL/TLS mã hóa data in transit, KHÔNG phải at rest.
- **D) CloudHSM** — CloudHSM không bắt buộc và không giải quyết đủ cả EBS lẫn RDS cùng lúc.

---

## AWS Analytics

> **💡 Điểm cần nhớ:**
> - Amazon Athena: query CloudTrail logs (lưu trong S3) bằng SQL, zero infrastructure
> - Athena tốt nhất để query logs một cách ad-hoc với ít operational effort nhất
> - Elasticsearch/Kibana: powerful nhưng nhiều setup hơn Athena

---

### Câu 39: Analyze failed login attempts trong CloudTrail, ít operational effort

**Tình huống:** Cần analyze high volume failed login attempts và unauthorized activities trong CloudTrail. Ít operational effort nhất.

**✅ Đáp án đúng: C) Dùng Amazon Athena để directly query CloudTrail logs**

> **Lý do:** CloudTrail logs được lưu trong S3. Athena có thể query trực tiếp từ S3 bằng SQL chuẩn — không cần quản lý infrastructure, không cần custom scripts. Nhanh chóng và hiệu quả.

**❌ Tại sao các đáp án khác sai:**
- **A) Lambda trigger + custom script** — Cần setup và maintain script, operational overhead cao.
- **B) AWS Data Pipeline + custom script** — Phức tạp, cần manage pipeline và script.
- **D) Elasticsearch + Kibana** — Powerful nhưng setup phức tạp; không phải cách ít operational effort nhất.

---

## AWS Machine Learning

> **💡 Điểm cần nhớ:**
> - SageMaker: build, train, deploy ML models — fully managed
> - QuickSight: business intelligence, data visualization
> - Amazon Comprehend: NLP (Natural Language Processing), không phải fraud detection
> - Amazon Forecast: time-series forecasting, không phải general ML
> - Glue: ETL service, không phải ML model building

---

### Câu 23 (ML): Fraud detection với ML models, tích hợp vào BI system

**Tình huống:** Financial institution muốn dùng ML để detect fraudulent transactions, tích hợp vào BI system, minimal operational overhead.

**✅ Đáp án đúng: A) Amazon SageMaker để build/train/deploy ML models + Amazon QuickSight để data visualization**

> **Lý do:** SageMaker là fully managed ML platform — build, train, deploy models không cần quản lý infrastructure. QuickSight là BI tool tích hợp tốt với AWS để create dashboards. Kết hợp hai service này đáp ứng đầy đủ yêu cầu.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Glue + Amazon Forecast** — Glue là ETL; Forecast là time-series forecasting, không phải fraud detection general.
- **C) ML AMI từ Marketplace + Athena** — AMI cần quản lý EC2 instances, overhead cao; Athena là query service không phải BI visualization.
- **D) Amazon Comprehend + Elasticsearch** — Comprehend dùng cho NLP, không phù hợp cho fraud detection; Elasticsearch không phải BI tool.

---

## AWS Cloud Architecture & Design

> **💡 Điểm cần nhớ:**
> - Multi-site (Active-Active): DR tốt nhất, zero downtime, active-active configuration
> - Warm standby: scaled-down version luôn chạy — phải scale up khi disaster
> - Pilot light: chỉ core services chạy tối thiểu — cold start nhanh hơn backup/restore
> - Backup and restore: rẻ nhất, chỉ backup data, không có running infrastructure

---

### Câu 12: DR giữa các Regions, active-active, minimal downtime và data loss

**Tình huống:** Cần failover giữa AWS Regions khi disaster, seamlessly, minimal downtime và data loss. Applications chạy active-active.

**✅ Đáp án đúng: D) Multi-site**

> **Lý do:** Multi-site (Active-Active) chạy ứng dụng đồng thời ở nhiều Regions với replication real-time. Khi một Region fail, traffic tự động chuyển sang Region còn lại với minimal downtime và data loss — đây là DR strategy tốt nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Chỉ backup data, không có running infrastructure, RTO và RPO cao nhất.
- **B) Pilot light** — Chỉ core services chạy tối thiểu, cần khởi động phần còn lại khi disaster.
- **C) Warm standby** — Scaled-down version luôn chạy, cần scale up khi disaster — không phải active-active.

---

## AWS Storage (bổ sung)

### Câu 29b (RDS migrate, financial services): Secure storage, reduced maintenance overhead

**Tình huống:** Financial services company muốn migrate sensitive customer data và apps lên AWS, secure storage với ít maintenance overhead.

**✅ Đáp án đúng: B) Migrate data và applications sang Amazon RDS + Enable encryption at rest với KMS**

> **Lý do:** RDS là fully managed — tự handle backups, patching, monitoring, scaling, replication (giảm operational overhead). KMS encryption at rest đảm bảo bảo mật data nhạy cảm.

**❌ Tại sao các đáp án khác sai:**
- **A) EC2 + KMS** — EC2 yêu cầu manage database manually — overhead cao.
- **C) S3 + Amazon Macie** — S3 không phải transactional database.
- **D) RDS + Amazon GuardDuty** — GuardDuty là threat detection, không phải data protection trong database.

---

## Bảng Tóm Tắt Nhanh

### EBS Volume Types So Sánh

| Volume Type | Use Case | IOPS | Chi Phí |
|---|---|---|---|
| gp2/gp3 (General Purpose SSD) | General workloads, burst đến 3,000 IOPS | Up to 16,000 | Trung bình |
| io1/io2 (Provisioned IOPS SSD) | High I/O, databases, low latency | Up to 64,000 | Cao nhất |
| st1 (Throughput Optimized HDD) | Big data, frequent sequential reads | N/A (throughput) | Thấp |
| sc1 (Cold HDD) | Infrequent access, sequential reads | N/A (throughput) | Rẻ nhất |

> **Multi-Attach:** Chỉ io1 và io2 hỗ trợ gắn vào nhiều EC2 instances trong cùng AZ

---

### S3 Storage Classes So Sánh

| Class | Use Case | Durability | Minimum Storage | Access |
|---|---|---|---|---|
| STANDARD | Frequently accessed | 99.999999999% | None | Milliseconds |
| STANDARD-IA | Infrequent, rapid access needed | 99.999999999% | 30 days | Milliseconds |
| INTELLIGENT_TIERING | Unknown access pattern | 99.999999999% | None | Milliseconds |
| GLACIER | Archive, minutes to hours | 99.999999999% | 90 days | Minutes-hours |
| DEEP_ARCHIVE | Long-term compliance archive | 99.999999999% | 180 days | Hours |

> **CRR (Cross-Region Replication):** Versioning phải bật ở BOTH source và destination buckets

---

### DR Strategies So Sánh

| Strategy | RTO | RPO | Cost | Description |
|---|---|---|---|---|
| Backup & Restore | Hours | Hours | Thấp nhất | Chỉ backup data |
| Pilot Light | Minutes-Hours | Minutes | Thấp | Core services chạy tối thiểu |
| Warm Standby | Minutes | Seconds | Trung bình | Scaled-down version luôn chạy |
| Multi-Site (Active-Active) | Near zero | Near zero | Cao nhất | Fully running ở nhiều sites |

---

### ElastiCache Redis vs Memcached

| Feature | Redis | Memcached |
|---|---|---|
| Multi-AZ | Có | Không |
| Replication | Có | Không |
| Data persistence | Có | Không |
| High Availability | Có | Không |
| Pub/Sub messaging | Có | Không |
| Dùng khi nào | HA caching, sessions, pub/sub | Simple caching, horizontal scaling |

---

### VPC Endpoint Types

| Type | Services | Traffic |
|---|---|---|
| Gateway Endpoint | S3, DynamoDB | Free, route table entry |
| Interface Endpoint (PrivateLink) | Hầu hết AWS services | Tính phí, ENI trong subnet |

---

### Auto Scaling Policies So Sánh

| Policy | Dùng khi nào | Cách hoạt động |
|---|---|---|
| Target Tracking | Duy trì metric ở mức cụ thể (CPU 40%) | Tự tính scaling adjustment |
| Step Scaling | Scale theo mức độ metric vượt threshold | Scale theo steps |
| Simple Scaling | Scale dựa trên một alarm | Chờ cooldown giữa actions |
| Scheduled | Biết trước thời điểm tải cao | Scale theo lịch |

---

### Security Services So Sánh

| Service | Mục đích | Phạm vi |
|---|---|---|
| GuardDuty | Detect active threats & compromise | EC2, S3, accounts |
| Inspector | Identify vulnerabilities | EC2, container images |
| Macie | Discover & protect sensitive data | S3 only |
| Security Hub | Aggregate security findings | Cross-service dashboard |
| Shield | DDoS protection | CloudFront, ELB, Route 53 |
| WAF | Filter malicious web requests | HTTP/HTTPS (ALB, CloudFront) |

---

### S3 Encryption Methods

| Method | Key Management | Control Access to Keys |
|---|---|---|
| SSE-S3 | AWS quản lý hoàn toàn | Không |
| SSE-KMS | AWS quản lý data key; customer quản lý CMK | Có (qua key policy) |
| SSE-C | Customer tự cung cấp keys | Customer hoàn toàn |
| Client-Side | Customer manage và encrypt trước khi upload | Customer hoàn toàn |

---

### Placement Groups So Sánh

| Type | Use Case | Characteristics |
|---|---|---|
| Cluster | HPC, low latency | Instances gần nhau, 1 AZ, high network throughput |
| Spread | Critical instances tránh correlated failure | Max 7 instances/AZ, trải ra distinct hardware |
| Partition | Big data (Hadoop, Kafka, Cassandra) | Groups không share underlying hardware |
