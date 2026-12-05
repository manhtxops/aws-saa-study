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

> **Bức tranh chung:** **VPC** là "mạng LAN riêng" của bạn trên AWS, chia thành **public subnet** (ra được internet qua Internet Gateway) và **private subnet** (không ra internet trực tiếp). Câu hỏi networking hầu như chỉ xoay quanh 3 chuyện: (1) làm sao **user ở xa truy cập nhanh hơn**, (2) làm sao **nối các mạng với nhau mà không đi qua internet** (VPC ↔ VPC, VPC ↔ on-premises, VPC ↔ dịch vụ AWS), (3) làm sao **rẻ hơn**.

#### Nhóm A: Tăng tốc cho user ở xa

**AWS Global Accelerator**
- **Hiểu đơn giản:** AWS cấp cho bạn **2 địa chỉ IP tĩnh** dùng chung toàn cầu (anycast). User ở đâu cũng gọi vào 2 IP này, được "đón" ở edge location gần nhất, rồi đi trên **mạng cáp quang riêng của AWS** tới app, thay vì lòng vòng qua internet công cộng.
- **Ví von:** Giống số hotline 1900: cả nước gọi một số, tổng đài tự nối tới chi nhánh gần nhất *đang hoạt động*. Chi nhánh sập thì tự nối sang chi nhánh khác, khách không phải đổi số.
- **Chọn khi đề có:** "static IP / whitelist IP", "multi-region", "failover nhanh", "TCP/UDP", game, VoIP, "user ở châu lục khác báo chậm" mà **không muốn dựng thêm hạ tầng**.
- **⚠️ Khác CloudFront:** CloudFront **lưu bản copy (cache)** nội dung ở edge, hợp với web, ảnh, video (HTTP/HTTPS). Global Accelerator **không cache gì**, chỉ **rút ngắn đường đi** + cho IP cố định, hợp với API động và giao thức không phải HTTP.
- **⚠️ Khác Route 53 failover:** Route 53 đổi bản ghi DNS, nhưng client còn giữ DNS cache cũ nên chuyển chậm. Global Accelerator giữ nguyên IP nên failover gần như tức thì.

**CloudFront Price Class**
- **Hiểu đơn giản:** CloudFront (CDN) có hàng trăm edge location; edge ở một số vùng (Nam Mỹ, Úc...) có giá cao hơn. **Price Class** cho phép chỉ dùng edge ở các vùng rẻ:
  - **Price Class 100**: Bắc Mỹ + châu Âu (rẻ nhất)
  - **Price Class 200**: thêm châu Á, Trung Đông, châu Phi
  - **Price Class All**: toàn cầu (đắt nhất)
- **Chọn khi đề có:** "khách hàng chủ yếu ở US/Canada/Mexico (hoặc châu Âu)" + "cost-effective".

**CloudFront Origin Failover**
- **Origin** = nơi CloudFront lấy dữ liệu gốc khi cache chưa có (S3 bucket, ALB, web server...).
- **Origin group** = 1 primary + 1 secondary. Primary lỗi (5xx, hoặc mã 4xx bạn chọn) hay timeout thì CloudFront tự lấy từ secondary.
- **Pattern hay gặp:** S3 bucket region A **replicate (CRR)** sang bucket region B → thêm cả 2 bucket làm origin → gom vào 1 origin group. Đề hay hỏi đúng 2 bước này: *thêm origin* + *tạo origin group*.

#### Nhóm B: Kết nối riêng tư (không đi qua internet)

**VPC Gateway Endpoint**
- **Hiểu đơn giản:** "Cửa sau" để EC2 trong VPC (kể cả private subnet) gọi **S3 hoặc DynamoDB** mà không cần ra internet, không cần NAT Gateway.
- **Cách hoạt động:** Tạo endpoint → thêm một dòng vào **route table**: "traffic tới S3/DynamoDB thì đi qua endpoint". Không tạo ENI, **miễn phí**.
- **Mẹo nhớ:** Gateway Endpoint chỉ có **2 dịch vụ: S3 và DynamoDB**. Mọi dịch vụ khác dùng **Interface Endpoint** (PrivateLink).
- **⚠️ Bẫy:** Đáp án nhắc "tạo ENI trong subnet" là Interface Endpoint, không phải Gateway. "VPC peering với DynamoDB" là sai vì DynamoDB không phải một VPC.

**AWS PrivateLink (Interface Endpoint)**
- **Hiểu đơn giản:** Đặt một **card mạng ảo (ENI) có IP private** ngay trong subnet của bạn, đại diện cho một dịch vụ bên ngoài: dịch vụ AWS (Kinesis, SQS...) hoặc dịch vụ SaaS của công ty khác chạy trên AWS. App gọi IP private đó như gọi một máy trong cùng mạng.
- **Ví von:** Như mở một quầy giao dịch của ngân hàng ngay trong tòa nhà công ty, khỏi phải ra đường.
- **Chọn khi đề có:** "private connectivity tới SaaS provider / third-party", "không expose ra internet", "chỉ cho truy cập **một service cụ thể**" (VPC Peering thì mở thông cả hai mạng).
- **So với Gateway Endpoint:** có ENI, **tính phí** theo giờ + GB, dùng được cho gần như mọi dịch vụ, và **gọi được từ on-premises** qua Direct Connect/VPN.

**VPC Peering**
- **Hiểu đơn giản:** Một "sợi cáp ảo" nối thẳng 2 VPC; máy hai bên gọi nhau bằng IP private như cùng một mạng. Khác account, khác region đều được.
- **Ưu điểm:** Không có thiết bị trung gian nên **không có single point of failure, không nghẽn băng thông**.
- **⚠️ Giới hạn hay bị hỏi:** **Không bắc cầu** (A↔B và B↔C không có nghĩa là A↔C); dải IP (CIDR) của 2 VPC **không được trùng nhau**. Cần nối nhiều VPC chéo nhau thì dùng **Transit Gateway** (mô hình hub trung tâm).

**Direct Connect + PrivateLink**
- **Direct Connect (DX):** Kéo **đường truyền vật lý riêng** từ data center của bạn tới AWS (1/10/100 Gbps), không qua internet nên ổn định, nhanh, latency đều. Nhược điểm: lắp đặt mất **vài tuần**. Cần gấp hoặc rẻ thì dùng **Site-to-Site VPN** (đi qua internet, có mã hóa).
- **Combo DX + PrivateLink:** DX đưa dữ liệu từ on-prem vào VPC; Interface Endpoint trong VPC đưa tiếp tới dịch vụ AWS (vd Kinesis Data Firehose). Cả đường đi đều riêng tư, băng thông lớn.
- **Chọn khi đề có:** "on-premises", "internet chậm (100 Mbps)", "nhiều GB/TB mỗi ngày", "consistent network performance".

#### Nhóm C: Đưa traffic vào app và kiểm tra traffic

**ALB trước EC2 ở private subnet**
- Pattern chuẩn: **ALB nằm ở public subnet** (nhận traffic từ internet), chuyển tiếp tới **EC2 ở private subnet** (không lộ ra ngoài). Public subnet của ALB phải **cùng AZ** với private subnet chứa EC2.
- **Mẹo nhớ:** Muốn internet vào được mà EC2 vẫn private thì đừng chuyển EC2 sang public subnet; hãy đặt **load balancer** ở public.

**Gateway Load Balancer (GWLB)**
- **Hiểu đơn giản:** Một "trạm kiểm soát an ninh" bắt mọi traffic đi qua dàn **firewall/IDS/IPS của bên thứ ba** (Palo Alto, Fortinet...) trước khi tới đích, rồi trả về đúng đường cũ. App không hề biết (transparent).
- **Cách dựng:** Dàn appliance + GWLB đặt ở một VPC/account trung tâm (networking account); các VPC khác tạo **GWLB endpoint** và sửa route table để đẩy traffic qua đó.
- **Chọn khi đề có:** "centralized inspection", "third-party virtual appliance", "firewall / IDS / IPS", "inspect traffic giữa các VPC/account".
- **Mẹo phân biệt 3 loại LB:** ALB = layer 7 (HTTP, route theo path/host) · NLB = layer 4 (TCP/UDP, IP tĩnh, cực nhanh) · GWLB = layer 3 (dành cho **security appliance**).

**Route 53 Failover + S3 static website**
- Route 53 health check website chính; nếu fail thì trả DNS trỏ sang site dự phòng.
- Trang dự phòng chỉ là nội dung tĩnh (thông báo bảo trì, thông tin liên hệ) → **S3 static website** là rẻ nhất, khỏi phải chạy thêm EC2.

#### Nhóm D: Tiết kiệm chi phí

**Data transfer cost giữa các EC2**
- Quy tắc: **cùng AZ (dùng IP private) = miễn phí**; **khác AZ = mất phí** (khoảng $0.01/GB mỗi chiều); khác region còn đắt hơn.
- Đề hỏi "giảm chi phí truyền dữ liệu giữa các instance" → đặt chúng **cùng 1 AZ** (đánh đổi: mất high availability nếu AZ đó sập).

**Serverless stack toàn cầu, ít vận hành**
- Frontend tĩnh → **S3 + CloudFront**; backend API → **API Gateway + Lambda**; database MySQL → **Aurora Serverless**.
- Đề có "least operational overhead + globally available + scalable" thì nghĩ ngay tới combo này.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| 2 static IP, multi-region, failover nhanh, TCP/UDP | Global Accelerator |
| Cache web/ảnh/video cho user toàn cầu | CloudFront |
| Dùng CloudFront nhưng user chỉ ở vài vùng, cần rẻ | CloudFront Price Class |
| CloudFront cần chịu được lỗi origin | Origin Group (Origin Failover) |
| EC2 gọi S3/DynamoDB không qua internet | Gateway Endpoint + route table |
| Gọi dịch vụ AWS khác / SaaS một cách riêng tư | PrivateLink (Interface Endpoint) |
| Nối 2 VPC (khác account/region), không SPOF | VPC Peering |
| Nối nhiều VPC + on-premises | Transit Gateway |
| On-prem cần băng thông lớn, ổn định | Direct Connect |
| Firewall/IDS bên thứ ba, kiểm tra tập trung | Gateway Load Balancer |
| Trang dự phòng giá rẻ khi site chính sập | Route 53 failover + S3 static website |
| Giảm phí truyền dữ liệu giữa EC2 | Đặt cùng 1 AZ |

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
- **A - NLB with static IP**: NLB chỉ nằm trong 1 region. Chạy nhiều region thì mỗi NLB có bộ IP riêng (nhiều hơn 2 IP phải whitelist), và không có gì tự đưa user tới region gần nhất hay tự chuyển region khi sự cố.
- **B - ALB + Route 53 failover**: Failover bằng DNS: Route 53 đổi bản ghi, nhưng client còn giữ DNS cache cũ nên chuyển chậm. ALB cũng không có IP tĩnh để whitelist, và failover policy (primary/standby) không chọn region theo latency.
- **D - ALB + CloudFront với static IP**: CloudFront là CDN để cache nội dung HTTP, không phải công cụ định tuyến + failover giữa các region cho app; nó cũng không cho bạn "một cặp" 2 IP tĩnh để whitelist như Global Accelerator.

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

> Yêu cầu: giảm latency (→ cần CDN) nhưng phải rẻ. CloudFront Price Class cho phép chỉ dùng edge locations ở những vùng rẻ. Khách ở Bắc Mỹ thì chọn price class thấp nhất (Price Class 100: Bắc Mỹ + châu Âu) là vẫn phủ đủ user, mà không trả tiền cho edge ở các vùng đắt (Nam Mỹ, Úc...) không ai dùng.

**Tại sao các đáp án khác sai:**
- **A**: Origin chỉ là nơi chứa bản gốc; user được phục vụ từ edge location chứ không phải từ origin. Site đang nằm trong 1 bucket S3, nhân bản origin ra 3 nước chỉ tốn thêm tiền và công đồng bộ mà không giảm chi phí CloudFront.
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
- **A**: Bucket us-east-1 vốn đã là origin của distribution, chỉ cần thêm origin cho bucket replica (D). "Tạo origin cho cả 2 bucket" là thừa, và D + E đã đủ để có failover.
- **B**: Route 53 chỉ trỏ domain về CloudFront. Việc CloudFront lấy dữ liệu từ bucket nào nằm trong cấu hình distribution, Route 53 không can thiệp được.
- **C**: Trỏ thẳng Route 53 vào bucket replica là bỏ qua CloudFront (mất cache) và cũng không có failover tự động.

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
- **A**: NLB chỉ chia tải tới target, không "chèn" appliance vào giữa đường đi rồi trả traffic về đúng đích. VPC peering không bắc cầu, nên không thể bắt traffic giữa các VPC khác đi vòng qua VPC trung tâm.
- **B**: ALB chỉ hiểu HTTP/HTTPS (layer 7), trong khi cần kiểm tra mọi loại traffic. PrivateLink chỉ mở truy cập tới một service cụ thể, không phải cơ chế inspect.
- **D**: Interface endpoint chỉ là "cửa" tới một service cụ thể, không thể làm đích trong route table để hút toàn bộ traffic qua appliance (việc đó là của GWLB endpoint).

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

> **Bức tranh chung:** Công ty lớn thường có **nhiều account AWS** (mỗi team/dự án một account để tách chi phí và rủi ro). **AWS Organizations** gom chúng thành một cây: root → **OU** (Organizational Unit, giống "thư mục") → account. Câu hỏi phần này xoay quanh 3 chuyện: (1) **đặt luật chung** cho mọi account (cấm gì, bắt gắn tag gì), (2) **tạo account mới tự động** mà đã có sẵn luật, (3) **giám sát và tối ưu chi phí** tài nguyên.

#### Nhóm A: Đặt luật cho nhiều account

**SCP (Service Control Policy)**
- **Hiểu đơn giản:** "Hàng rào" gắn vào OU hoặc account trong Organizations, quy định **tối đa** account đó được làm gì. SCP **không cấp quyền** cho ai, nó chỉ giới hạn: user vẫn cần IAM policy cho phép, và quyền đó phải nằm trong hàng rào SCP.
- **Ví von:** IAM policy là "thẻ ra vào" phát cho từng nhân viên; SCP là "nội quy tòa nhà". Thẻ mở được phòng nào thì nội quy cấm vẫn thắng, kể cả với admin hay root user của account con.
- **Cách hoạt động:** Mặc định mỗi OU/account đã gắn SCP `FullAWSAccess` (cho phép tất cả). Vì vậy muốn **chặn** thì viết **Deny**, ví dụ: deny `ec2:RunInstances` nếu `ec2:InstanceType` không nằm trong danh sách cho phép. Thêm một SCP "Allow" trong khi `FullAWSAccess` vẫn còn thì không chặn được gì.
- **Chọn khi đề có:** "toàn bộ account trong OU/organization", "ngăn (prevent) mọi user", "least effort cho nhiều account".
- **⚠️ Bẫy:** IAM policy phải gắn lại trong **từng account** và admin của account đó có thể gỡ đi, nên không phải kiểm soát tập trung. SCP không áp dụng cho management account.

**Tag Policy**
- **Hiểu đơn giản:** Luật **chuẩn hóa tag** cho cả organization: key viết thế nào (`compliance-level`, không phải `Compliance_Level`), giá trị nào hợp lệ (`compliant` / `noncompliant`).
- **Cách hoạt động:** Bật **enforcement** cho loại resource (vd EC2 instance) thì thao tác gắn tag với giá trị sai sẽ bị từ chối.
- **⚠️ Bẫy:** Tag policy **không** bắt resource phải có tag lúc tạo. Muốn "thiếu tag thì không cho tạo" phải dùng **SCP** deny có điều kiện về tag trong request (`aws:RequestTag` / `aws:TagKeys`). Vì vậy đề hay cho **SCP + Tag Policy** đi thành cặp.

**AWS Config**
- **Hiểu đơn giản:** "Camera giám sát" cấu hình resource: ghi lại lịch sử thay đổi, chấm điểm theo **rule** (vd "EC2 phải có tag X") là compliant hay noncompliant, có thể tự sửa (auto-remediation).
- **⚠️ Khác SCP:** Config là **detective**: phát hiện **sau khi** resource sai đã được tạo. SCP là **preventive**: chặn **ngay từ đầu**. Đề nói "prevent / không được tạo" → SCP, không phải Config.

**AWS Control Tower**
- **Hiểu đơn giản:** "Bộ khung dựng sẵn" (landing zone) cho môi trường nhiều account, chạy trên nền Organizations. Có **Account Factory** để tạo account mới tự động, account sinh ra đã gắn sẵn **guardrails** (còn gọi là controls).
- **Guardrails:** luật dựng sẵn, gồm loại **preventive** (thực thi bằng SCP) và **detective** (thực thi bằng AWS Config). Bạn chỉ việc bật, không phải tự viết.
- **Chọn khi đề có:** "tự động tạo account cho mỗi project/team", "guardrails", "landing zone", "ít manual effort".
- **⚠️ Khác Organizations thuần:** Organizations cho bạn cây account + SCP, còn tạo account, dựng logging, cấu hình bảo mật phải tự làm. Control Tower tự động hóa phần đó.

**AWS RAM (Resource Access Manager)**
- **Hiểu đơn giản:** Cho account khác **dùng chung** resource của mình mà không phải tạo bản sao. Hay gặp nhất: **chia sẻ subnet** của VPC trung tâm (networking account) cho các account dự án, gọi là **shared VPC**. Account dự án launch EC2 vào subnet đó; VPC, route table, VPN vẫn do networking account quản lý tập trung.
- **⚠️ Bẫy:** RAM dùng để **chia sẻ**, không dùng để **hạn chế quyền** (hạn chế → SCP).

#### Nhóm B: Giám sát và tối ưu chi phí

**CloudWatch Basic vs Detailed Monitoring**
- **Hiểu đơn giản:** EC2 tự gửi metrics (CPU, network, disk I/O...) về CloudWatch. **Basic** (miễn phí): 1 điểm dữ liệu mỗi **5 phút**. **Detailed** (trả phí): mỗi **1 phút**, chỉ cần bật một tùy chọn trên instance.
- **RDS:** metrics chuẩn của RDS trên CloudWatch đã là 1 phút. Muốn chi tiết hơn (tới mức giây, xem từng process của OS) thì bật **Enhanced Monitoring**.
- **Chọn khi đề có:** "granularity 1 phút", "phát hiện bottleneck nhanh" → bật detailed monitoring, không cần tự dựng Lambda hay custom metrics.
- **⚠️ Bẫy:** Mức dùng **memory** và **dung lượng disk** bên trong OS không có trong metrics mặc định của EC2 (cả basic lẫn detailed); phải cài **CloudWatch agent**.

**AWS Compute Optimizer**
- **Hiểu đơn giản:** Dịch vụ dùng machine learning đọc lịch sử metrics CloudWatch rồi gợi ý **rightsizing**: instance nào đang quá to/quá nhỏ, nên đổi sang type nào; EBS volume nên đổi loại/size nào.
- **Phạm vi:** EC2, **Auto Scaling groups**, **EBS volumes**, Lambda, ECS trên Fargate... Chỉ cần **opt-in** (bật) là có recommendations, không phải tự phân tích thủ công.
- **⚠️ Bẫy:** **Data Lifecycle Manager (DLM)** chỉ tự động tạo/xóa **snapshot** EBS theo lịch, không gợi ý tối ưu chi phí. **Cost and Usage Report + Athena** hay **billing alarm** đều đòi phân tích thủ công.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Chặn instance type / region / hành động cho cả OU | SCP với Deny |
| Không cho tạo resource thiếu tag | SCP deny theo điều kiện tag |
| Chuẩn hóa key và giá trị tag toàn organization | Tag Policy |
| Phát hiện resource sai cấu hình (sau khi tạo) | AWS Config |
| Tự động tạo account + guardrails cho mỗi project | AWS Control Tower |
| Dùng chung subnet/VPC giữa các account | AWS RAM (shared VPC) |
| Metrics EC2 mỗi 1 phút | CloudWatch Detailed Monitoring |
| Memory / disk usage của EC2 | CloudWatch agent |
| Gợi ý rightsizing EC2/ASG/EBS, ít công sức | AWS Compute Optimizer |

---

### Câu 14: Restrict EC2 instance types trong Organizations

**Câu hỏi:** AWS Organization với OU có nhiều member accounts. Cần restrict chỉ cho phép launch specific EC2 instance types với ít effort nhất.

**Các đáp án:**
- A: SCP với allow rule cho phép specific instance types
- B: SCP với deny rule chặn tất cả trừ specific instance types
- C: IAM policy để deny launching
- D: AWS Resource Access Manager để control launch types

**Đáp án đúng: B - SCP với deny rule**

> SCP gắn một lần vào OU là áp dụng cho mọi account bên trong (least effort). Viết **Deny** `ec2:RunInstances` với condition `StringNotEquals` trên `ec2:InstanceType` → mọi type ngoài danh sách đều bị chặn, và deny luôn thắng mọi allow, kể cả admin của account con.

**Tại sao các đáp án khác sai:**
- **A**: Mặc định OU/account đã có SCP `FullAWSAccess` cho phép tất cả. Thêm một SCP "allow vài instance type" không lấy đi quyền nào, nên user vẫn launch được type khác. Muốn chặn chắc chắn phải dùng Deny.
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

> Đề có 2 yêu cầu: (1) tag phải có, (2) giá trị phải là `compliant`/`noncompliant`. **SCP (A)** chặn ngay lệnh tạo EC2 nếu request thiếu tag `compliance-level` (SCP cũng là chỗ để deny thao tác xóa tag này). **Tag Policy (B)** quy định key và 2 giá trị hợp lệ, bật enforcement thì gắn giá trị sai sẽ bị từ chối. Tag policy một mình không bắt "phải có tag", nên cần SCP đi kèm. Cả hai đều là cơ chế **ngăn chặn từ đầu**, áp cho toàn organization.

**Tại sao các đáp án khác sai:**
- **C**: AWS Config là detective: chỉ phát hiện sau khi EC2 sai đã được tạo, không ngăn được việc tạo.
- **D**: IAM policy phải gắn vào từng user/role trong từng account, admin account con có thể gỡ, không phải luật chung toàn organization như SCP.
- **E**: Cũng chỉ phản ứng sau khi sự việc xảy ra, và terminate instance là quá tay, có thể làm sập service đang chạy.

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
- **B**: Tạo account và cấu hình bảo mật thủ công, ngược với yêu cầu "tự động, ít manual effort".
- **C**: Mỗi project tự có VPC riêng nghĩa là networking bị phân tán, không phải "quản lý shared networking tập trung"; Transit Gateway + Config là thêm thành phần phải vận hành.
- **D**: Organizations thuần không tự động tạo account kèm guardrails; Firewall Manager quản lý firewall rule, không lo việc tạo account; routing lại làm thủ công.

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
- **D**: Compute Optimizer đã tự gợi ý cho cả EBS. Data Lifecycle Manager chỉ tự động tạo/xóa snapshot EBS theo lịch, không tối ưu chi phí volume, nên thêm vào chỉ làm phức tạp.

---

## 3. AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** **RDS** = AWS chạy hộ bạn MySQL, PostgreSQL, Oracle, SQL Server... (tự patch, backup, failover). **Aurora** = database do AWS tự xây, tương thích MySQL/PostgreSQL, mạnh hơn về HA và chạy đa region. Câu hỏi database hầu như hỏi 4 chuyện: (1) **sập thì sao** (HA), (2) **đọc chậm thì sao** (replica, cache, global), (3) **mã hóa** (at rest, in transit), (4) **backup** giữ bao lâu, khôi phục tới lúc nào.

#### Nhóm A: Chịu lỗi và tăng tốc đọc

**RDS Multi-AZ**
- **Hiểu đơn giản:** RDS giữ một bản **standby** ở AZ khác, ghi đồng bộ (synchronous) từng thay đổi. Primary hoặc AZ sập thì RDS tự **failover** sang standby; endpoint (DNS) giữ nguyên nên app không phải đổi cấu hình.
- **Ví von:** Thủ môn dự bị ngồi sẵn trên ghế: không ra sân đá cùng, chỉ vào khi thủ môn chính chấn thương.
- **⚠️ Bẫy:** Multi-AZ là để **HA**, không để tăng tốc đọc (với kiểu Multi-AZ 1 standby, standby không nhận query), và chỉ **trong 1 region**. User ở region khác chậm thì Multi-AZ không giúp gì.

**RDS Read Replica**
- **Hiểu đơn giản:** Bản sao **chỉ đọc**, nhận dữ liệu từ DB chính theo kiểu **bất đồng bộ** (asynchronous, có độ trễ nhỏ). App đẩy query đọc sang replica để giảm tải cho primary. Có thể đặt cùng region hoặc khác region, và có thể promote thành DB độc lập.
- **Cách sizing:** Replica là một instance riêng, size độc lập với primary. Replica rảnh (CPU thấp) thì hạ size replica để tiết kiệm, giữ nguyên primary nếu primary vẫn bận.
- **⚠️ Bẫy:** Chỉ tạo được từ DB do **RDS/Aurora** quản lý, **không** tạo từ MySQL tự cài trên EC2. Replica có cùng trạng thái mã hóa với nguồn: **không** tạo được replica mã hóa từ DB chưa mã hóa.

**Aurora Global Database**
- **Hiểu đơn giản:** Một database Aurora trải ra nhiều region: **1 primary region** nhận ghi, các **secondary region** chỉ đọc. Dữ liệu được sao chép ở tầng storage, độ trễ thường **dưới 1 giây**. User ở region xa đọc từ bản sao ngay trong region của họ.
- **Bonus:** Region chính sập thì có thể promote một secondary region thành primary (dùng cho disaster recovery).
- **Chọn khi đề có:** "user ở châu lục khác query chậm", "read xuyên region", MySQL/PostgreSQL. DB đang chạy trên EC2 thì migrate sang Aurora trước rồi dùng Global Database.
- **⚠️ Bẫy:** **DynamoDB global tables** cũng đa region nhưng là NoSQL, phải viết lại app. **Redshift** là data warehouse cho phân tích (OLAP), không thay DB giao dịch của app (OLTP).

**ElastiCache (Redis)**
- **Hiểu đơn giản:** Bộ nhớ đệm **in-memory** đặt trước database. Dữ liệu đọc nhiều mà ít thay đổi (danh mục phim, sản phẩm) được trả từ RAM, nhanh hơn nhiều và DB không phải chạy lại cùng một query.
- **Lazy loading (cache-aside):** App hỏi cache trước → có thì trả luôn (cache hit) → không có (cache miss) thì query DB, rồi ghi kết quả vào cache cho lần sau.
- **Chọn khi đề có:** "dữ liệu ít thay đổi, đọc lặp lại nhiều", "CPU của DB tăng vọt vì query giống nhau".
- **⚠️ Khác Read Replica:** Replica chia tải đọc nhưng mỗi query vẫn chạy lại trên DB. Cache thì không phải chạy query nữa. **DAX** là cache riêng cho DynamoDB, không dùng cho RDS.

#### Nhóm B: Mã hóa

**RDS Encryption at rest (mã hóa dữ liệu lưu trên đĩa)**
- **Hiểu đơn giản:** Chỉ bật được **lúc tạo** DB (dùng KMS key). DB đã tạo không mã hóa thì không có nút "bật mã hóa".
- **Cách làm với DB đang chạy:** Snapshot → **copy snapshot và bật mã hóa** → restore ra DB mới (đã mã hóa). Trong lúc làm, DB cũ vẫn nhận ghi; muốn không mất thay đổi thì dùng **AWS DMS** (chế độ CDC, đồng bộ liên tục thay đổi) để sync từ DB cũ sang DB mới rồi mới chuyển app.
- **⚠️ Bẫy:** Không tạo được read replica mã hóa từ DB chưa mã hóa; không "bật mã hóa riêng cho standby" của Multi-AZ được.

**RDS SSL/TLS (mã hóa đường truyền)**
- **Hiểu đơn giản:** RDS đã có sẵn certificate do AWS cấp ngay khi tạo instance. Phía app chỉ cần **tải root/CA certificate bundle của AWS** và kết nối với SSL bật.
- **Ép buộc dùng SSL:** đặt parameter trong parameter group (MySQL: `require_secure_transport`, PostgreSQL: `rds.force_ssl`).
- **⚠️ Bẫy:** KMS key là cho mã hóa **at rest**, không liên quan TLS. RDS không cho bạn cài self-signed certificate lên server, và không cần tạo lại instance để có SSL.

#### Nhóm C: Backup

**RDS Automated Backups + AWS Backup**
- **Automated backups:** RDS tự snapshot hằng ngày + lưu transaction log → cho phép **point-in-time recovery (PITR)**: khôi phục về một thời điểm bất kỳ trong khoảng retention. Retention **tối đa 35 ngày**.
- **AWS Backup:** dịch vụ backup tập trung theo **backup plan**: lịch backup, **retention dài** (vd 120 ngày, nhiều năm), copy sang region/account khác.
- **Combo hay gặp:** "PITR 10 ngày + giữ backup 120 ngày" → automated backups (PITR, ≤ 35 ngày) cho nhu cầu PITR + AWS Backup cho retention dài.
- **Lưu ý:** AWS Backup cũng có continuous backup hỗ trợ PITR cho RDS, nhưng phần PITR cũng giới hạn tối đa 35 ngày; retention dài vẫn là các bản snapshot.

#### Nhóm D: Storage dùng chung (đề xếp vào phần Database)

**Amazon EFS vs EBS**
- **EFS:** ổ mạng dạng file (giao thức **NFS**), **nhiều EC2 mount cùng lúc**, kể cả ở nhiều AZ, dung lượng **tự giãn** tới mức petabyte, không phải provision trước.
- **EBS:** "ổ cứng" gắn vào 1 EC2, nằm trong 1 AZ. Multi-Attach chỉ có ở io1/io2, cùng AZ, và app/file system phải tự xử lý ghi đồng thời.
- **Chọn khi đề có:** "nhiều instance đọc/ghi cùng lúc", "dung lượng tăng dần" → EFS. (Chi tiết ở phần Storage.)

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| DB tự failover khi AZ sập | RDS Multi-AZ |
| Giảm tải đọc trong cùng region | Read Replica |
| User ở region/châu lục khác đọc chậm (SQL) | Aurora Global Database |
| Dữ liệu ít đổi, query lặp lại, CPU DB cao | ElastiCache (lazy loading) |
| Mã hóa at rest cho RDS đang chạy, không mất data | Snapshot → copy có mã hóa → restore + DMS sync |
| Mã hóa in transit cho RDS | Tải AWS root certificate, kết nối SSL |
| PITR ≤ 35 ngày | RDS automated backups |
| Giữ backup dài hơn 35 ngày | AWS Backup |
| Replica dư tài nguyên | Hạ size replica, giữ primary |
| Nhiều EC2 dùng chung storage, tự giãn | Amazon EFS |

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
- **A**: EBS về cơ bản gắn vào 1 instance. Multi-Attach chỉ có với io1/io2, các instance phải cùng AZ, app phải tự xử lý ghi đồng thời, và dung lượng không tự giãn như yêu cầu "dung lượng tăng dần".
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
- **C**: Mỗi region một MySQL riêng thì thành các database độc lập, dữ liệu không tự đồng bộ với nhau. ALB chỉ chia tải HTTP/HTTPS, không dùng để đặt trước kết nối database.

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
- **A**: KMS key dùng cho mã hóa at rest (đã có rồi), không liên quan TLS. Không có nút "bật encryption in transit bằng KMS key"; TLS dựa trên certificate.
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
- **A**: Subnet mới vẫn nằm trong cùng AZ cũ, AZ đó sập thì mọi thứ vẫn sập. Tạo thêm VPC cũng không làm tăng HA.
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
- **C**: Phương án chỉ dùng AWS Backup với backup theo lịch thì chỉ khôi phục về các mốc snapshot, không phải một thời điểm bất kỳ. (Lưu ý cho chính xác: AWS Backup *có* tính năng continuous backup hỗ trợ PITR cho RDS, nhưng phương án này không dựa vào đó; với đề này, combo automated backups + AWS Backup ở A là đáp án được chấp nhận.)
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

> **Bức tranh chung:** AWS có 3 kiểu lưu trữ, giống 3 thứ quen thuộc ngoài đời: **block** (EBS, Instance Store) như **ổ cứng gắn vào máy**; **file** (EFS, FSx) như **ổ mạng dùng chung** trong công ty; **object** (S3) như **kho chứa file** truy cập qua HTTP, rẻ và gần như vô hạn. Thêm nhóm **hybrid** (Storage Gateway, DataSync) để nối kho on-premises với AWS. Đọc đề, hãy hỏi: ai dùng (1 máy hay nhiều máy, Linux hay Windows), cần nhanh cỡ nào, giữ bao lâu, truy cập thường xuyên không.

#### Nhóm A: Block storage (ổ cứng gắn vào EC2)

**EBS volume types**
- **Hiểu đơn giản:** EBS là ổ cứng qua mạng, gắn vào EC2 trong **cùng 1 AZ**, dữ liệu còn nguyên khi stop instance. Có 2 họ: **SSD** (đo bằng IOPS, hợp với database, random I/O) và **HDD** (đo bằng throughput MB/s, hợp với đọc tuần tự file lớn).
- **SSD:**
  - `gp2`: general purpose. IOPS tỉ lệ theo dung lượng (**3 IOPS/GiB**), volume nhỏ dưới 1 TiB được **burst tới 3,000 IOPS** bằng "tín dụng" tích lũy lúc rảnh. Tối đa 16,000 IOPS/volume. Rẻ, hợp workload ít dùng thỉnh thoảng có spike.
  - `gp3`: thế hệ mới của gp2, có sẵn 3,000 IOPS không phụ thuộc dung lượng và thường rẻ hơn gp2. Đề cũ hay chỉ có gp2.
  - `io1` / `io2`: **Provisioned IOPS**: bạn đặt trước số IOPS cần và trả tiền theo đó. io1 tối đa **64,000 IOPS** (cần instance **Nitro**, tỉ lệ tối đa 50 IOPS/GiB). Dành cho database quan trọng cần IOPS cao, ổn định.
- **HDD** (không làm boot volume được):
  - `st1`: Throughput Optimized, đọc/ghi **tuần tự** lượng lớn (log, big data).
  - `sc1`: Cold HDD, dữ liệu **ít truy cập nhất**, **rẻ nhất**.
- **Mẹo nhớ:** cần IOPS rất cao trên 1 volume → io1/io2; ít dùng + spike nhỏ + rẻ → gp2/gp3; HDD thì không bao giờ là đáp án cho "IOPS".

**Instance Store**
- **Hiểu đơn giản:** Ổ đĩa **gắn vật lý** trên chính máy chủ chạy EC2 (thường NVMe SSD), nên **I/O nhanh nhất** có thể.
- **⚠️ Bẫy:** **Ephemeral**: dữ liệu mất khi instance **stop/terminate** hoặc máy chủ hỏng (reboot thì còn). Chỉ dùng cho dữ liệu tạm (scratch, cache, buffer xử lý), không dùng làm nơi lưu lâu dài.

#### Nhóm B: File storage (ổ mạng dùng chung)

**Amazon EFS**
- **Hiểu đơn giản:** Ổ mạng **NFS** cho **Linux**, nhiều EC2 ở **nhiều AZ** mount cùng lúc, dung lượng tự giãn, trả tiền theo GB dùng thực tế.
- **Cách hoạt động:** Tạo **mount target trong mỗi AZ** để EC2 ở AZ nào cũng mount gần nhất.
- **⚠️ Bẫy:** EFS **không dùng cho Windows** (Windows dùng SMB → FSx for Windows).

**Amazon FSx for Windows File Server**
- **Hiểu đơn giản:** Windows file server do AWS quản lý: giao thức **SMB**, quyền NTFS, tích hợp **Active Directory**, hỗ trợ **DFS Namespaces** và **DFS Replication (DFSR)**.
- **Chọn khi đề có:** "Windows file server farm", "DFSR", "SMB", "Active Directory" → thay thế gần như 1:1.

**Amazon FSx for Lustre**
- **Hiểu đơn giản:** File system hiệu năng cực cao cho **HPC, machine learning**, xử lý song song; tích hợp đọc/ghi dữ liệu từ S3.
- **⚠️ Bẫy:** Là đáp án "quá đà" cho nhu cầu lưu trữ thông thường.

#### Nhóm C: Object storage (S3) và phân phối

**S3 Storage Classes**
- **Hiểu đơn giản:** Cùng là S3, cùng độ bền 99.999999999% (11 số 9), khác nhau ở **giá lưu trữ** và **phí/thời gian lấy dữ liệu ra**. Lưu càng rẻ thì lấy ra càng đắt hoặc càng chậm.
  - **Standard:** truy cập thường xuyên.
  - **Standard-IA / One Zone-IA:** ít truy cập nhưng cần lấy ngay; lưu rẻ hơn, có phí retrieval.
  - **Intelligent-Tiering:** không biết trước tần suất truy cập → để S3 tự chuyển.
  - **Glacier Instant Retrieval:** lưu trữ lâu dài, hiếm khi truy cập, nhưng lấy ra tính bằng mili giây.
  - **Glacier Flexible Retrieval / Deep Archive:** archive, lấy ra mất từ phút tới nhiều giờ; Deep Archive rẻ nhất.
- **⚠️ Bẫy:** Data truy cập **hằng ngày** mà để Glacier thì phí retrieval rất đắt.

**S3 Intelligent-Tiering**
- **Hiểu đơn giản:** S3 tự theo dõi từng object: lâu không ai đọc thì chuyển xuống tier rẻ hơn, có người đọc lại thì đưa về tier Frequent Access. **Không có phí retrieval**, chỉ có một khoản phí monitoring nhỏ theo số object.
- **Chọn khi đề có:** "access pattern thay đổi / không đoán trước", "lúc dùng hằng ngày, lúc bỏ hàng tuần/tháng", "không muốn tự viết lifecycle rule".

**CloudFront + S3 / custom origin**
- **Phân phối file toàn cầu:** CloudFront cache file (vd bản cập nhật phần mềm) ở edge gần user → tải nhanh. Dùng **signed URL / signed cookie** để chỉ người được phép mới tải được.
- **Custom origin:** Origin của CloudFront không nhất thiết là S3: có thể là ALB, EC2, hoặc **server on-premises**. Kể cả nội dung **dynamic** (không cache được) vẫn nhanh hơn nhờ đi trên mạng AWS và giữ sẵn kết nối tới origin.
- **⚠️ Khác S3 Transfer Acceleration:** Transfer Acceleration tăng tốc đường truyền tới/từ một bucket (chủ yếu dùng cho upload từ xa), **không cache**, mỗi lần tải vẫn kéo từ bucket gốc.

#### Nhóm D: Nối on-premises với AWS

**AWS Storage Gateway**
- **Hiểu đơn giản:** Một máy ảo (hoặc thiết bị) đặt ở data center của bạn, **giả làm thiết bị lưu trữ quen thuộc** nhưng dữ liệu thực ra được đẩy lên AWS. App on-prem không phải sửa gì.
  - **File Gateway:** giả làm **file share NFS/SMB** → mỗi file thành một object trong **S3**. Hợp với backup từ NAS.
  - **Volume Gateway:** giả làm **ổ đĩa iSCSI** (block storage), backup thành snapshot trên AWS.
  - **Tape Gateway:** giả làm **thư viện băng từ** (iSCSI-VTL) → phần mềm backup (Veeam, Commvault...) vẫn "ghi băng" như cũ, băng ảo nằm trên S3/Glacier. Thay thế **physical tape**.
- **Mẹo nhớ:** đề nói giao thức gì thì chọn gateway đó: NFS/SMB → File; iSCSI block → Volume; tape/VTL → Tape.

**AWS DataSync**
- **Hiểu đơn giản:** Dịch vụ **chép/đồng bộ dữ liệu online** từ NAS, file server (NFS/SMB) sang **S3, EFS, FSx** (và ngược lại). Cài một agent ở on-prem, tự lên lịch, mã hóa đường truyền, kiểm tra toàn vẹn dữ liệu.
- **Chọn khi đề có:** "chuyển nhiều TB file mỗi ngày", "reliable, nhanh, an toàn" → DataSync, chạy **qua Direct Connect** để có băng thông ổn định và không đi qua internet.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Windows file server, SMB, DFSR, AD | FSx for Windows File Server |
| Linux, NFS, nhiều EC2 nhiều AZ dùng chung | Amazon EFS (mount target mỗi AZ) |
| HPC / ML, file system cực nhanh | FSx for Lustre |
| I/O nhanh nhất, dữ liệu tạm | Instance Store |
| 64,000 IOPS trên 1 volume | EBS io1/io2 + Nitro |
| Ít dùng, spike nhỏ (~3,000 IOPS), rẻ | EBS gp2/gp3 |
| Đọc tuần tự file lớn / dữ liệu lạnh rẻ nhất (HDD) | st1 / sc1 |
| Access pattern thay đổi, không đoán trước | S3 Intelligent-Tiering |
| Archive lâu dài, rẻ | S3 Glacier (Deep Archive rẻ nhất) |
| Thay băng từ vật lý, giữ phần mềm backup | Storage Gateway Tape Gateway |
| NAS NFS backup lên S3 | Storage Gateway File Gateway |
| Chép nhiều TB file từ on-prem lên S3 | DataSync (qua Direct Connect) |
| Phân phối file toàn cầu, user tải chậm | CloudFront (+ signed URL) |
| Web dynamic on-prem, user ở xa chậm | CloudFront với custom origin |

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

> Đề có 3 nhu cầu, mỗi nhu cầu một chỗ: (1) **5TB đang xử lý, cần I/O tối đa** → Instance Store (đĩa NVMe gắn trực tiếp trên máy, nhanh nhất; mất dữ liệu khi stop cũng không sao vì đây chỉ là dữ liệu đang xử lý tạm). (2) **400TB cần lưu bền** → S3 (độ bền 11 số 9, rẻ hơn nhiều so với EBS/EFS ở quy mô này). (3) **800TB archive** → S3 Glacier, rẻ nhất cho dữ liệu hiếm khi lấy ra.

**Tại sao các đáp án khác sai:**
- **B**: EBS là ổ qua mạng, I/O không bằng Instance Store gắn trực tiếp trên máy, nên không đạt "I/O tối đa".
- **C**: Lưu 400TB trên EFS đắt hơn S3 rất nhiều; và để S3 Standard cho 800TB archive thì đắt hơn Glacier.
- **D**: EBS không đạt I/O tối đa, EFS quá đắt cho lưu trữ hàng trăm TB; không phần nào là lựa chọn rẻ/nhanh nhất cho nhu cầu tương ứng.

---

### Câu 32: CloudFront cho dynamic website on-premises

**Câu hỏi:** Dynamic website on-premises ở US, muốn optimize performance cho European users, backend phải giữ ở US.

**Đáp án đúng: D - CloudFront với custom origin pointing đến on-premises servers**

> CloudFront hỗ trợ **custom origin** (có thể là on-premises server). CloudFront cung cấp persistent TCP connections, SSL optimizations, và định tuyến qua AWS global network đến Edge Locations gần người dùng.

**Tại sao các đáp án khác sai:**
- **A**: Lambda@Edge chỉ là đoạn code chạy bên trong CloudFront để tùy biến request/response. Bản thân CloudFront với custom origin đã đủ đưa traffic về server on-prem; thêm code là không cần thiết.
- **B**: Chỉ migrate lên EC2 ở US không giúp European users có trải nghiệm tốt hơn.
- **C**: S3 chỉ host **static** websites, không dynamic content.

---

### Câu 33: NFS-based backup on-premises (Storage Gateway File Gateway)

**Câu hỏi:** Factory có NAS với NFS, cần daily offsite backup.

**Đáp án đúng: A - Storage Gateway file gateway hardware appliance -> S3**

> Yêu cầu: backup offsite hằng ngày cho NAS dùng **NFS**. File Gateway (ở đây là bản thiết bị phần cứng đặt tại nhà máy) mở ra một **NFS share**; job backup chỉ việc chép file vào share này như chép vào một NAS khác, còn gateway tự đẩy từng file lên **S3** (offsite, bền). Không phải đổi giao thức hay phần mềm.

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

> Yêu cầu: data lúc dùng hằng ngày, lúc bỏ hàng tuần/tháng (không đoán trước), cần bền và rẻ, nhưng lúc cần đọc thì phải đọc ngay. S3 Intelligent-Tiering tự chuyển object lâu không đọc xuống tier rẻ, có người đọc lại thì đưa về tier Frequent Access, **không tính phí retrieval** (chỉ có phí monitoring nhỏ), độ bền 11 số 9.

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
- **A**: S3 Transfer Acceleration tăng tốc đường truyền tới bucket (chủ yếu dùng cho upload) nhưng **không cache**: mỗi nhà máy tải về vẫn kéo từ us-east-1, lại tính thêm phí mỗi GB. CloudFront cache file ở edge gần nhà máy nên hiệu quả hơn cho download lặp lại.
- **C**: Dùng Outposts servers làm S3 endpoints phức tạp và tốn kém.
- **D**: S3 CRR nhiều buckets tăng overhead quản lý.

---

## 5. AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** "Compute" là chỗ chạy code. Từ "tự lo nhiều" tới "AWS lo hết": **EC2** (máy ảo, bạn quản lý OS) → **container** trên ECS/EKS (chạy trên EC2 do bạn quản lý, hoặc trên **Fargate** do AWS quản lý) → **Lambda** (chỉ đưa code, tối đa 15 phút mỗi lần chạy). Câu hỏi compute thường hỏi: (1) **mua capacity kiểu nào** (rẻ hay chắc chắn có máy), (2) **chạy container** ra sao với ít vận hành nhất, (3) **job dài/batch/định kỳ** chạy ở đâu, (4) **scale và HA**.

#### Nhóm A: Mua capacity EC2 (giảm giá vs chắc chắn có máy)

**On-Demand Capacity Reservations**
- **Hiểu đơn giản:** "Giữ chỗ" một số instance của một type cụ thể trong **một AZ cụ thể**. Đến lúc cần là chắc chắn có máy, kể cả khi AZ đó đang khan hàng.
- **Cách tính tiền:** Trả giá On-Demand cho phần giữ chỗ **dù có chạy hay không**. Không cần cam kết 1 hay 3 năm, hủy lúc nào cũng được. Bản thân nó **không giảm giá** (muốn giảm thì kết hợp thêm Savings Plans/Regional RI).
- **Ví von:** Đặt bàn trước ở nhà hàng: chắc chắn có chỗ, nhưng không được giảm giá món ăn.
- **Chọn khi đề có:** "không được thiếu capacity", "đảm bảo instance sẵn sàng khi cần", "không thể interrupt".

**Reserved Instances (RI) và Savings Plans**
- **Hiểu đơn giản:** Cam kết dùng **1 hoặc 3 năm** để được **giảm giá** so với On-Demand.
- **Regional RI** và **Savings Plans**: chỉ giảm giá, **KHÔNG giữ capacity**. **Zonal RI** (RI gắn vào 1 AZ) thì có kèm giữ capacity.
- **⚠️ Bẫy:** Đề hỏi "đảm bảo có capacity" mà đáp án là Savings Plans / Regional RI / On-Demand thường → sai.

**Spot Instances**
- **Hiểu đơn giản:** Dùng capacity thừa của AWS với giá rẻ hơn rất nhiều, nhưng AWS có thể **lấy lại máy** với cảnh báo 2 phút.
- **⚠️ Bẫy:** Job "không được gián đoạn", "stateful", "critical" → **không** chọn Spot.

#### Nhóm B: Chạy container

**ECS vs EKS**
- **ECS:** dịch vụ điều phối container **của riêng AWS**, đơn giản, nhưng không mang sang cloud khác được.
- **EKS:** **Kubernetes** do AWS quản lý control plane. Kubernetes là open-source, chạy được ở on-prem và mọi cloud → dùng chung cấu hình/công cụ (kubectl, manifest).
- **Chọn khi đề có:** "đang dùng Kubernetes on-prem", "open-source", "cloud-agnostic", "giữ nguyên tool" → EKS.

**Fargate (cho ECS và EKS)**
- **Hiểu đơn giản:** "Serverless cho container": bạn chỉ khai báo container cần bao nhiêu CPU/RAM, AWS tự lo máy chạy bên dưới. Không phải tạo, patch, scale EC2 node.
- **Với EKS:** tạo **Fargate profile** để chọn pod nào (theo namespace/label) chạy trên Fargate.
- **So sánh mức vận hành của EKS:** self-managed nodes (nặng nhất) → managed node groups (AWS hỗ trợ tạo/cập nhật node, nhưng vẫn là EC2 của bạn) → **Fargate** (nhẹ nhất).
- **Chọn khi đề có:** "không muốn quản lý hạ tầng / EC2 nodes", "least operational overhead" cho container.

**IRSA (IAM Roles for Service Accounts) trên EKS**
- **Hiểu đơn giản:** Gán IAM role theo **từng pod** thay vì cho cả node. Mỗi nhóm pod dùng một Kubernetes **service account** riêng; service account đó gắn với một IAM role riêng → pod nhận credentials tạm thời chỉ với đúng quyền của role đó.
- **⚠️ Bẫy:** Instance profile của node thì **mọi pod trên node** đều dùng chung quyền. Namespace hay RBAC của Kubernetes **không** kiểm soát quyền gọi AWS API. Lưu IAM credentials trong ConfigMap là không an toàn. (EKS Pod Identity là cách mới hơn cùng mục đích.)

#### Nhóm C: Job dài, batch và chạy định kỳ

**Lambda: giới hạn cần nhớ**
- Mỗi lần chạy tối đa **15 phút**, RAM tối đa khoảng 10 GB. Job chạy hàng giờ (video, phân tích 2 giờ) → **không** dùng Lambda.

**AWS Batch + Step Functions**
- **AWS Batch:** bạn gửi job vào hàng đợi, Batch tự dựng/tắt compute (EC2, Spot hoặc Fargate) phù hợp và chạy job. Không phải quản lý cluster.
- **Step Functions:** "nhạc trưởng" điều phối workflow nhiều bước (bước 1 xong → bước 2, lỗi thì retry), tích hợp sẵn với Batch.
- **Chọn khi đề có:** "batch jobs lớn (xử lý video/media)", "scale tự động", "orchestration đơn giản", "không quản lý hạ tầng".

**ECS trên Fargate + EventBridge Scheduler**
- **Hiểu đơn giản:** EventBridge Scheduler là "đồng hồ hẹn giờ" (cron) của AWS, đến giờ thì tự chạy một ECS task trên Fargate. Job dài bao lâu cũng được, không phải giữ EC2 chạy chờ.
- **Chọn khi đề có:** "chạy định kỳ (mỗi thứ Sáu)", "vài giờ", "không được gián đoạn", "ít vận hành".

#### Nhóm D: Scale và chịu lỗi

**Auto Scaling group (ASG) nhiều AZ**
- **Hiểu đơn giản:** ASG tự giữ đúng số instance mong muốn và có thể trải instance ra **nhiều AZ trong cùng 1 region**. AZ sập thì ASG bù instance ở AZ còn lại.
- **⚠️ Bẫy:** ASG **không** trải qua nhiều region. Đang có ASG + ALB ở 1 AZ → cách thay đổi ít nhất để HA là thêm subnet ở các AZ khác vào ASG (và ALB).

**Scale theo hàng đợi SQS**
- **Hiểu đơn giản:** Số message đang chờ trong queue chính là "lượng việc tồn". Dùng metric của SQS (`ApproximateNumberOfMessagesVisible`, tương ứng thuộc tính `ApproximateNumberOfMessages` của queue), thường tính thành "backlog per instance", để ASG hoặc ECS service tự thêm/bớt worker.
- **Chọn khi đề có:** "traffic không đoán trước", "xử lý bất đồng bộ", "tier xử lý chậm khi đông".

**EBS cho compute** (chi tiết ở phần Storage)
- **io1/io2:** tối đa **64,000 IOPS** trên 1 volume io1 với instance **Nitro** (tỉ lệ tối đa 50 IOPS/GiB).
- **gp2:** baseline **3 IOPS/GiB**, burst tới **3,000 IOPS**, rẻ cho workload thông thường.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Phải chắc chắn có capacity trong AZ, không cam kết dài | On-Demand Capacity Reservation |
| Chỉ cần giảm giá, chạy đều | Savings Plans / RI |
| Rẻ nhất, chịu được gián đoạn | Spot |
| Kubernetes, open-source, cloud-agnostic | Amazon EKS |
| Container, không muốn quản lý node | Fargate (ECS hoặc EKS Fargate profile) |
| Pod khác nhau cần IAM quyền khác nhau | IRSA (service account riêng) |
| Batch job lớn, cần điều phối | AWS Batch + Step Functions |
| Job định kỳ chạy vài giờ, ít vận hành | ECS Fargate + EventBridge Scheduler |
| Job > 15 phút | Không dùng Lambda |
| HA cho ASG đang ở 1 AZ | Mở ASG ra nhiều AZ |
| Scale worker theo lượng việc tồn | Scale theo số message SQS |
| 64,000 IOPS trên 1 volume | io1/io2 + Nitro |

---

### Câu 37: Capacity reservation cho analytics workload

**Câu hỏi:** Analytics job chạy vài giờ mỗi đêm, 5 ngày/tuần, không thể interrupt, cần ít nhất 1 năm. Đảm bảo EC2 sẵn sàng khi cần.

**Đáp án đúng: D - On-Demand Capacity Reservations**

> Yêu cầu then chốt là "không thể interrupt, EC2 phải sẵn sàng khi cần" → cần **giữ capacity**, không chỉ giảm giá. Capacity Reservations giữ chỗ capacity tại AZ cụ thể, không cần cam kết 1 năm, hủy lúc nào cũng được. Trong 4 đáp án, đây là lựa chọn duy nhất có giữ capacity (ngoài đề: Zonal RI cũng giữ capacity, nhưng không có trong đáp án).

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
- **C - io1**: io1 tính tiền cả theo số IOPS provisioned (trả kể cả lúc không dùng), dành cho workload cần IOPS cao liên tục. Workload ít dùng, chỉ thỉnh thoảng spike 3,000 IOPS thì gp2 burst là đủ và rẻ hơn nhiều.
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

> Yêu cầu: nhận cả request đơn lẻ lẫn batch, traffic không đoán trước, model nặng phải nạp vào RAM. Đẩy request vào **SQS** để hàng đợi hứng hết lúc traffic dồn dập (không mất request). **ECS service** là các worker chạy lâu dài, nạp model một lần rồi xử lý liên tục. **Auto scaling theo độ dài queue**: việc tồn nhiều thì thêm worker, hết việc thì bớt.

**Tại sao các đáp án khác sai:**
- **A - NLB + EKS**: Gọi đồng bộ qua NLB không có chỗ đệm khi traffic tăng đột biến, và EKS nặng vận hành hơn ECS cho nhu cầu này.
- **B - ALB + Lambda**: Lambda đủ RAM cho model 500MB, nhưng mỗi môi trường Lambda mới phải nạp lại model (cold start chậm), mỗi lần chạy giới hạn 15 phút nên batch lớn dễ quá hạn, và gọi đồng bộ qua ALB không có hàng đợi để hứng đỉnh traffic.
- **D - EventBridge + Lambda**: EventBridge không phù hợp cho high-frequency batch image processing.

---

### Câu 47: Gateway Load Balancer cho security appliance (câu 12 phần networking - xem phần networking)

---

## 6. AWS Analytics

### Điểm cần nhớ

> **Bức tranh chung:** Phần Analytics trong đề này xoay quanh 2 việc: (1) **hứng dòng dữ liệu liên tục** (sensor IoT, log, click) theo thời gian thực rồi đổ vào kho → họ **Kinesis**; (2) **biến đổi dữ liệu lớn** (ETL, Spark, Hadoop) → **Glue** (serverless) hoặc **EMR** (cluster bạn quản lý). Từ khóa hay gặp: "real-time", "ordering", "mã hóa riêng cho từng khách hàng", "quyền riêng cho từng team".

#### Nhóm A: Dữ liệu streaming

**Kinesis Data Streams**
- **Hiểu đơn giản:** Một "băng chuyền" dữ liệu real-time. Dữ liệu chia vào nhiều **shard** (làn). Mỗi record kèm một **partition key**; cùng key thì luôn vào cùng shard, và **trong một shard thứ tự được giữ nguyên**.
- **Ví von:** Băng chuyền sân bay có nhiều làn; hành lý cùng một chuyến bay (partition key) luôn đi cùng một làn và ra theo đúng thứ tự.
- **Cách dùng hay gặp:** partition key = **device ID** → dữ liệu mỗi thiết bị giữ đúng thứ tự. Dữ liệu được **giữ lại** một thời gian (mặc định 24 giờ, kéo dài được), nhiều consumer đọc cùng lúc hoặc đọc lại được. **Lambda** đọc stream và tự scale theo lượng dữ liệu.
- **⚠️ Bẫy:** Không cần "1 shard cho mỗi device"; nhiều device dùng chung shard vẫn giữ thứ tự theo từng device nhờ partition key.

**Amazon Data Firehose** (tên cũ: Kinesis Data Firehose)
- **Hiểu đơn giản:** "Xe chở hàng" tự động: nhận dữ liệu streaming, gom lại rồi **giao tới nơi lưu**: **S3, Redshift, OpenSearch, Splunk**, HTTP endpoint và một số dịch vụ bên thứ ba. Không phải viết code consumer.
- **⚠️ Bẫy:** Firehose **không** giao vào **EBS** (EBS là ổ gắn vào EC2, không phải đích lưu dữ liệu stream).
- **Combo hay gặp:** Data Streams (thu, giữ thứ tự) → Firehose → S3 (lưu để xử lý sau).

**Kinesis vs SQS**
- **Kinesis:** stream real-time, giữ thứ tự theo shard, nhiều consumer đọc lại cùng dữ liệu.
- **SQS:** hàng đợi để **tách rời** (decouple) các phần của app; message được xử lý xong là xóa. SQS Standard không đảm bảo thứ tự.
- **Mẹo nhớ:** "streaming / real-time / analytics / ordering theo device" → Kinesis. "Hàng đợi công việc, worker xử lý từng việc" → SQS.

#### Nhóm B: Xử lý dữ liệu lớn (ETL)

**AWS Glue**
- **Hiểu đơn giản:** Dịch vụ **ETL serverless** (Extract, Transform, Load: lấy dữ liệu, biến đổi, ghi ra chỗ khác), chạy Spark mà không phải dựng cluster.
- **Security configuration:** Gắn vào ETL job để chỉ định **KMS key** dùng mã hóa dữ liệu ghi ra S3 (SSE-KMS), log và dữ liệu trung gian của job. Mỗi khách hàng một job + một security configuration với **KMS key riêng** → tách biệt mã hóa theo từng khách.
- **Chọn khi đề có:** "ETL", "nhiều client, mỗi client key riêng", "ít vận hành".

**Amazon EMR + Runtime Roles**
- **EMR:** cluster Hadoop/Spark do AWS dựng giúp, nhưng vẫn là các EC2 bạn phải lo.
- **Vấn đề:** Mặc định mọi job trên cluster dùng chung quyền của **EC2 instance profile** → team nào cũng truy cập được dữ liệu của team khác.
- **Runtime role:** Mỗi job/step được gửi lên kèm **IAM role riêng**, job chỉ có quyền của role đó → phân quyền theo từng job/team trên cùng một cluster. Đi kèm thường là chặn job truy cập instance metadata (IMDS) để job không lấy được credentials của instance profile.
- **Chọn khi đề có:** "EMR dùng chung cho nhiều department", "fine-grained access control theo job".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Streaming real-time, thứ tự theo device | Kinesis Data Streams (partition key = device ID) |
| Đổ stream vào S3/Redshift/OpenSearch, không viết code | Amazon Data Firehose |
| Ingest dữ liệu đột biến, xử lý serverless | Kinesis Data Streams + Lambda |
| ETL serverless, mỗi client KMS key riêng | Glue job + security configuration |
| Nhiều team dùng chung EMR, quyền riêng từng job | EMR Runtime Roles |
| Đích là EBS | Sai (Firehose không giao vào EBS) |

---

### Câu 48: IoT sensors với ordering per device

**Câu hỏi:** IoT sensors từ nhiều stores, dữ liệu real-time, ordered per device, lưu để process sau.

**Đáp án đúng: A - Kinesis Data Streams (partition key per device) + Kinesis Data Firehose -> S3**

> Partition key per device đảm bảo records từ cùng device vào cùng shard -> ordering maintained. Firehose deliver vào S3 để lưu trữ.

**Tại sao các đáp án khác sai:**
- **B - Kinesis Streams (shard per device) + Firehose -> EBS**: Không thể save từ Kinesis vào EBS.
- **C/D - SQS**: SQS là hàng đợi công việc: SQS Standard không đảm bảo thứ tự, và message bị xóa sau khi xử lý nên không phải chỗ "thu stream rồi giữ lại để xử lý sau". Thu dữ liệu sensor liên tục, giữ thứ tự theo device rồi đổ vào kho là đúng bài của Kinesis Data Streams + Firehose.

---

### Câu 49: Kinesis + Lambda cho near-real-time data ingestion

**Câu hỏi:** Partner company gửi data near-real-time, EC2 bị 503 errors khi traffic spike.

**Đáp án đúng: B - Kinesis Data Streams (ingest) + Lambda (process)**

> Kinesis buffer và xử lý data real-time ở quy mô lớn. Lambda scale tự động theo lượng records trong stream. Loại bỏ điểm bottleneck là EC2.

**Tại sao các đáp án khác sai:**
- **A - API Gateway + quota**: Quota limit sẽ gây thêm errors cho partner, không giải quyết vấn đề.
- **C - SQS + EC2**: SQS không tối ưu cho near-real-time; EC2 vẫn là bottleneck.
- **D - SNS + Lambda**: SNS đẩy message đi ngay chứ không lưu lại làm "vùng đệm" (buffer); khi lượng dữ liệu đột biến, nó không giữ dữ liệu để xử lý dần hay đọc lại như Kinesis.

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
- **C - EC2 instance profiles**: Instance profile là quyền ở mức máy: mọi job chạy trên instance đều dùng chung, không tách được quyền theo department.
- **D - EMR security configuration + application-specific IAM roles**: Security configuration là nơi bật các thiết lập bảo mật của cluster (mã hóa, xác thực...), bản thân nó không gán role riêng cho từng job. Cơ chế gán role theo từng job/step chính là runtime role (B).

---

## 7. AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** Các phần của một app cần "nói chuyện" với nhau mà không phụ thuộc chặt (**decouple**): bên gửi không phải chờ bên nhận, bên nhận chậm hay sập cũng không làm mất việc. Hai công cụ chính: **SQS** = **hàng đợi** (mỗi việc do **một** worker lấy ra xử lý) và **SNS** = **loa phát thanh** (một tin gửi tới **nhiều** người nghe cùng lúc). Đề hay hỏi: xử lý chậm khi đông, ưu tiên khách trả tiền, message lỗi, cho account khác gửi vào, một sự kiện báo cho nhiều service.

#### Nhóm A: SQS (hàng đợi)

**SQS cơ bản**
- **Hiểu đơn giản:** Hàng đợi do AWS quản lý hoàn toàn. Producer bỏ message vào, consumer (worker) **chủ động kéo (poll)** ra xử lý, xong thì **xóa** message.
- **Ví von:** Quầy lấy số ở ngân hàng: khách đông thì phiếu xếp hàng dài ra, nhân viên xử lý dần, không ai bị bỏ sót.
- **Giữ message bao lâu:** mặc định 4 ngày, chỉnh được tới tối đa **14 ngày**.
- **Standard vs FIFO:** Standard throughput gần như không giới hạn, có thể giao trùng và **không đảm bảo thứ tự**. **FIFO** giữ đúng thứ tự và không trùng, nhưng **không có khái niệm ưu tiên** message.

**Visibility timeout**
- Khi một consumer nhận message, message bị **"ẩn" tạm** khỏi các consumer khác trong khoảng visibility timeout. Xử lý xong mà xóa kịp thì thôi; không xóa (lỗi, quá giờ) thì message hiện lại cho consumer khác thử lại.

**Dead-Letter Queue (DLQ)**
- **Hiểu đơn giản:** Queue phụ chứa các message **thất bại nhiều lần** (vượt `maxReceiveCount`). Message lỗi bị dời ra chỗ riêng để xem xét/xử lý lại sau, không quay vòng mãi làm **ảnh hưởng các message khác**.
- **Chọn khi đề có:** "message lỗi không được ảnh hưởng message khác", "cô lập message lỗi".

**Ưu tiên (priority) trong SQS**
- SQS **không có** tính năng ưu tiên message. Cách làm chuẩn: **mỗi mức ưu tiên một queue riêng** (vd `paid` và `free`), code consumer luôn **poll queue paid trước**, hết mới sang queue free.
- **⚠️ Bẫy:** FIFO chỉ giữ thứ tự; **long polling** (chờ tới 20 giây cho tới khi có message, giảm số lần gọi API rỗng) và **short polling** chỉ ảnh hưởng chi phí/độ trễ khi nhận, đều **không** tạo ra ưu tiên.

**Cross-account: SQS resource-based policy**
- **Hiểu đơn giản:** Queue có "access policy" riêng gắn trên chính nó. Thêm một statement cho phép **account ID của đối tác** được `sqs:SendMessage` vào **đúng queue này**, không cần tạo user hay chia sẻ access key.
- **Mẹo nhớ:** least privilege = **đúng 1 action** + **đúng 1 queue** + **đúng 1 account**.

**Scale worker theo SQS**
- Số message đang chờ trong queue (metric CloudWatch `ApproximateNumberOfMessagesVisible`, tương ứng thuộc tính `ApproximateNumberOfMessages`) cho biết lượng việc tồn → dùng cho **EC2 Auto Scaling** (hoặc ECS) thêm/bớt worker. Đây là cách sửa chuẩn cho "tier xử lý chậm khi đông".
- Đặt một queue giữa mỗi cặp tầng (ingest → queue → analysis) thì mỗi tầng **scale độc lập**, lúc peak dữ liệu nằm chờ trong queue chứ không mất.

#### Nhóm B: SNS và các lựa chọn khác

**Amazon SNS (pub/sub)**
- **Hiểu đơn giản:** Producer gửi 1 message vào **topic**, SNS **đẩy (push)** ngay bản sao tới **mọi subscriber** (Lambda, SQS, HTTP, email, SMS...). Gọi là **fan-out**.
- **Ví von:** Loa phát thanh của tòa nhà: nói một lần, mọi phòng đều nghe.
- **⚠️ Khác SQS:** SNS **không lưu message** để consumer kéo về sau. Subscriber không nhận được thì SNS thử gửi lại theo delivery policy, hết lượt thì bỏ (trừ khi cấu hình DLQ cho subscription). Cần vừa fan-out vừa bền → **SNS + nhiều SQS** (mỗi service một queue subscribe vào topic).

**Amazon EventBridge**
- Event bus định tuyến sự kiện theo **rule** (lọc theo nội dung), nhận sự kiện từ dịch vụ AWS và SaaS, có Scheduler. Mạnh khi cần **lọc/định tuyến phức tạp**; với pub/sub đơn giản "1 sự kiện → nhiều service" thì đề SAA thường chọn SNS.

**Amazon MQ**
- Message broker được quản lý (**ActiveMQ, RabbitMQ**) dùng các giao thức chuẩn như **JMS, AMQP, MQTT**. Chọn khi **migrate app sẵn có** đang dùng các giao thức này mà không muốn viết lại code. App mới trên AWS → ưu tiên SQS/SNS (ít vận hành hơn).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Tier xử lý chậm khi đông | ASG scale theo số message SQS |
| Ingest nhanh hơn xử lý, scale độc lập, không mất data | SQS giữa các tầng + scale theo queue |
| Khách trả tiền được xử lý trước | 2 queue Standard riêng, poll queue paid trước |
| Message lỗi không ảnh hưởng message khác | SQS + Dead-Letter Queue |
| Account khác cần gửi vào 1 queue | SQS access policy cho account đó, chỉ `SendMessage` |
| 1 sự kiện báo cho nhiều service | SNS topic (fan-out) |
| App cũ dùng JMS/AMQP, migrate không sửa code | Amazon MQ |
| Cần giữ thứ tự tuyệt đối | SQS FIFO |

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

> Yêu cầu: (1) message có thể chờ tới 2 ngày → queue phải giữ message đủ lâu: SQS giữ mặc định 4 ngày, tối đa 14 ngày. (2) message lỗi không được ảnh hưởng message khác → **DLQ**: message thất bại nhiều lần bị dời sang queue riêng, các message còn lại vẫn chạy bình thường. SQS lại fully managed, 1,000 message/giờ là rất nhẹ.

**Tại sao các đáp án khác sai:**
- **A - Redis trên EC2**: Phải tự dựng, vá, scale EC2 và Redis; không phải dịch vụ queue được quản lý.
- **B - Kinesis**: Kinesis đọc theo thứ tự trong mỗi shard: một record xử lý lỗi có thể chặn các record phía sau trong shard (ngược yêu cầu "lỗi không ảnh hưởng message khác"), và retention mặc định chỉ 24 giờ. Nó dành cho streaming, không phải hàng đợi công việc.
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
- **D - Amazon MQ**: Là broker (ActiveMQ/RabbitMQ) dành cho app sẵn có dùng JMS/AMQP; phải chọn size broker, bảo trì, nên vận hành nặng hơn SNS serverless cho một bài pub/sub mới.

---

### Câu 58: SQS + ECS cho ML image processing (câu 46 phần compute)

---

## 8. AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** Chuyển thứ gì lên AWS thì dùng công cụ dành cho thứ đó: **file** → DataSync; **database** → DMS; **cả server/VM** → Application Migration Service (MGN); **không có mạng tốt** hoặc dữ liệu khổng lồ → thiết bị vật lý họ **Snow**. Đọc đề, xác định 2 điều: đang chuyển **cái gì**, và **đường mạng** thế nào (Direct Connect, internet, gần như không có mạng).

**AWS DataSync (chuyển file)**
- **Hiểu đơn giản:** Dịch vụ chép/đồng bộ **file** online: cài agent cạnh NAS/file server (NFS, SMB), DataSync chép sang **S3, EFS, FSx** (hoặc giữa các dịch vụ lưu trữ AWS). Tự lên lịch, mã hóa đường truyền, kiểm tra dữ liệu chép đúng.
- **Chọn khi đề có:** "NAS", "nhiều TB file mỗi ngày", "reliable, nhanh, an toàn" → DataSync **qua Direct Connect** (đường riêng, băng thông ổn định, không qua internet).
- **⚠️ Bẫy:** DMS là cho **database**, không cho file. S3 Transfer Acceleration vẫn đi qua internet công cộng.

**AWS DMS (Database Migration Service)**
- **Hiểu đơn giản:** Chuyển dữ liệu từ database nguồn sang database đích trong khi **nguồn vẫn chạy bình thường**. Chép toàn bộ một lần (full load) rồi tiếp tục chép các thay đổi mới (**CDC**, Change Data Capture) cho tới lúc chuyển app → **downtime tối thiểu**.
- **Cùng engine** (SQL Server → RDS for SQL Server): dùng DMS là đủ. **Khác engine** (Oracle → PostgreSQL): phải chuyển đổi schema trước bằng **Schema Conversion Tool (SCT)** (hoặc tính năng DMS Schema Conversion).
- **⚠️ Bẫy:** Không cần dựng server lên EC2 trước rồi mới chuyển DB; DMS chuyển thẳng DB on-prem sang RDS.

**AWS Snowball Edge**
- **Hiểu đơn giản:** Thiết bị vật lý AWS gửi tới tận nơi, vừa có **ổ lưu trữ lớn** vừa có **compute** (chạy được EC2 instance). Dùng ở nơi **mạng chập chờn hoặc không có** (tàu, mỏ, hiện trường bay drone): xử lý dữ liệu ngay tại chỗ, sau đó gửi thiết bị về AWS để nạp dữ liệu vào S3.
- **Chọn khi đề có:** "offline", "intermittent connectivity", "xử lý tại edge". Các đáp án cần internet liên tục (SQS, Firehose, Storage Gateway) đều sai trong bối cảnh này.
- **⚠️ Bẫy:** Đã có Direct Connect và cần chuyển **hằng ngày** thì đừng chọn thiết bị Snow: ship thiết bị mất nhiều ngày, không "time-efficient".

**AWS Application Migration Service (MGN)**
- **Hiểu đơn giản:** Công cụ chính của AWS để **lift-and-shift** (bê nguyên server/VM lên AWS, không sửa app). Thay thế **AWS SMS** (Server Migration Service) đã ngừng hoạt động.
- **Quy trình:** Cài **Replication Agent** trên server nguồn → MGN **replicate liên tục** ổ đĩa lên AWS (initial replication rồi đồng bộ tiếp) → **launch test instances** và làm **acceptance testing** → tới giờ chốt thì dừng ứng dụng nguồn và **cutover** (launch instance chính thức trên AWS).
- **⚠️ Bẫy:** Containerize (App Runner, ECS) là **re-architect**, không phải lift-and-shift. Systems Manager Agent dùng để quản lý server, không làm migration.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| NAS/file on-prem → S3, nhiều TB/ngày, reliable, secure | DataSync qua Direct Connect |
| Migrate DB cùng engine, downtime thấp | AWS DMS (không cần SCT) |
| Migrate DB khác engine | SCT (chuyển schema) + DMS |
| Mạng chập chờn, xử lý dữ liệu tại hiện trường | Snowball Edge |
| Lift-and-shift VM nhanh | Application Migration Service (MGN) |
| Các bước MGN | Agent → replication → test → cutover |
| AWS SMS | Đã ngừng, thay bằng MGN |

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

> **Bức tranh chung:** Nguyên tắc vàng của bảo mật AWS: **đừng để access key/mật khẩu dài hạn nằm trong code hay file**. Thay vào đó dùng **credentials tạm thời** (tự hết hạn, tự xoay vòng) qua **IAM role**, và nếu buộc phải có secret (mật khẩu DB, API key) thì cất vào **kho secret** có xoay vòng tự động. Đề hay hỏi: ai cần quyền (EC2, server on-prem, user mobile/web), lấy credentials bằng cách nào, secret cất ở đâu, key mã hóa của ai.

#### Nhóm A: Cấp quyền không cần access key dài hạn

**IAM Role cho EC2 (instance profile)**
- **Hiểu đơn giản:** Gắn một IAM role vào EC2; app trên máy (qua AWS SDK) tự lấy **credentials tạm thời** từ instance metadata, credentials **tự xoay vòng**. Không còn file chứa access key.
- **Với RDS:** kết hợp **IAM database authentication** (MySQL/PostgreSQL): app dùng quyền của role để sinh **auth token** ngắn hạn thay cho mật khẩu DB lưu trong file.
- **⚠️ Bẫy:** Mã hóa EBS, chuyển file sang S3, bật SSL đều **không** giải quyết gốc vấn đề: credentials vẫn nằm trong file và app vẫn đọc được bản rõ.

**IAM Roles Anywhere**
- **Hiểu đơn giản:** "IAM role cho máy **ngoài AWS**" (server on-prem, cloud khác). Máy chứng minh danh tính bằng **X.509 certificate** do CA (certificate authority) mà bạn đăng ký làm **trust anchor** cấp, rồi nhận **credentials tạm thời** của một IAM role.
- **Chọn khi đề có:** "on-premises workload cần gọi S3/AWS API", "temporary credentials", "không lưu long-term access key".
- **⚠️ Khác IAM Identity Center:** Identity Center là **SSO cho con người** (nhân viên đăng nhập console/CLI). Workload (máy, app chạy tự động) ngoài AWS thì dùng Roles Anywhere.

**Amazon Cognito: User Pool vs Identity Pool**
- **User Pool = authentication** ("bạn là ai"): đăng ký, đăng nhập, MFA cho user của app web/mobile; trả về token đăng nhập (JWT), **không phải** AWS credentials.
- **Identity Pool = authorization tới AWS** ("bạn được làm gì trên AWS"): đổi token đăng nhập lấy **AWS credentials tạm thời** gắn với một IAM role → user upload thẳng lên S3, gọi DynamoDB...
- **Mẹo nhớ:** **U**ser pool = **U**ser đăng nhập; **I**dentity pool = **I**AM credentials.
- **⚠️ Bẫy:** IAM role không "gắn vào bucket"; bucket dùng **bucket policy**. Role được **assume** bởi user/service/app.

**IAM Account Password Policy**
- **Hiểu đơn giản:** Luật mật khẩu (độ dài tối thiểu, bắt buộc chữ hoa/số/ký tự đặc biệt, hết hạn, cấm dùng lại) đặt **một lần cho cả account**, tự áp dụng cho **mọi IAM user**.
- **⚠️ Bẫy:** Không có password policy riêng cho từng user. IAM policy chỉ quản lý **quyền**, không quản lý độ phức tạp mật khẩu. AWS Config chỉ phát hiện, không ép.

#### Nhóm B: Cất secret và quản lý key

**AWS Secrets Manager**
- **Hiểu đơn giản:** Kho cất **secret** (mật khẩu DB, API key, access key) được mã hóa bằng KMS. App gọi API **`GetSecretValue`** lúc chạy để lấy secret, không hard-code.
- **Điểm mạnh:** **Tự xoay vòng (auto-rotation)** có sẵn cho RDS, Aurora, Redshift, DocumentDB; secret loại khác thì xoay bằng Lambda tự viết.
- **Chọn khi đề có:** "credentials", "rotation", "AWS-managed, ít overhead".

**SSM Parameter Store**
- **Hiểu đơn giản:** Kho lưu **cấu hình** và cả giá trị bí mật (kiểu `SecureString`, mã hóa bằng KMS). Bậc standard miễn phí.
- **⚠️ Khác Secrets Manager:** **Không có auto-rotation tích hợp sẵn**. Đề nhấn mạnh "secret/credentials + rotation" → Secrets Manager. Chỉ cần lưu config rẻ → Parameter Store. Lưu access key dài hạn vào đây vẫn là access key dài hạn.

**AWS KMS**
- **Hiểu đơn giản:** Dịch vụ tạo và quản lý **key mã hóa**; các dịch vụ khác (S3, EBS, RDS, Glue...) gọi KMS để mã hóa dữ liệu. Mọi lần dùng key đều được ghi log CloudTrail.
- **SSE-KMS vs SSE-S3:** SSE-KMS dùng key trong KMS, có thể tạo **customer managed key riêng cho từng khách hàng** và kiểm soát ai được dùng key. SSE-S3 dùng key do S3 tự quản lý, bạn không chọn key theo khách hàng được.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Luật mật khẩu cho mọi IAM user | Account password policy |
| App trên EC2 đang lưu credentials trong file | IAM role gắn vào EC2 (+ IAM DB auth cho RDS) |
| Server on-prem cần credentials tạm thời | IAM Roles Anywhere |
| User web/mobile đăng nhập | Cognito User Pool |
| User đã đăng nhập cần upload thẳng lên S3 | Cognito Identity Pool |
| App ở private subnet gọi S3 không qua internet | S3 VPC (gateway) endpoint |
| Lưu credentials + tự xoay vòng | Secrets Manager |
| Lưu config, không cần rotation | SSM Parameter Store |
| Mỗi khách hàng một key mã hóa riêng | KMS customer managed key (SSE-KMS) |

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

> Vấn đề gốc là **mật khẩu DB nằm trong file**. Gắn IAM role vào EC2 thì app nhận credentials tạm thời từ instance metadata, tự xoay vòng, không lưu ở đâu cả. Kết hợp **IAM database authentication** của RDS (MySQL/PostgreSQL), app dùng quyền của role để sinh auth token ngắn hạn thay cho mật khẩu, nên file credentials không còn cần nữa.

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
- **C**: Bucket policy deny chỉ **chặn**; user vẫn chưa có AWS credentials nào để gọi S3. Thứ cấp credentials tạm thời cho user đã đăng nhập là Identity Pool.
- **D**: IAM role không gắn vào bucket được. Role được "assume" bởi user/service/app; bucket kiểm soát truy cập bằng bucket policy.
- **E**: User pools chỉ authenticate, không cấp AWS credentials trực tiếp - cần Identity Pool.

---

### Câu 66: IAM Roles Anywhere cho on-premises workloads

**Câu hỏi:** On-premises analytics app cần access S3 bucket. Dùng IAM Identity Center. Cần temporary credentials, không long-term storage.

**Đáp án đúng: B - IAM Roles Anywhere + trust relationship với IAM Identity Center**

> Yêu cầu: app on-prem (máy, không phải người) cần credentials **tạm thời** để gọi S3, không lưu access key dài hạn. IAM Roles Anywhere đúng bài này: app trình **X.509 certificate** để assume IAM role và nhận temporary credentials. B là đáp án duy nhất cho temporary credentials.
>
> **Lưu ý cho chính xác:** Trong thực tế, "trust anchor" của Roles Anywhere là một **certificate authority (CA)** (ACM Private CA hoặc CA riêng của công ty), không phải IAM Identity Center. Identity Center là SSO cho **con người**; cụm "trust relationship với IAM Identity Center" trong đáp án là cách diễn đạt lỏng của đề, ý chính để chọn là "Roles Anywhere".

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
