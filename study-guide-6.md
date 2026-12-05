# AWS SAA - Đề 6: Study Guide theo Chủ Đề

---

## AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi database thường xoay quanh 3 chuyện: (1) chọn **đúng loại database** cho dạng dữ liệu (bảng quan hệ SQL → RDS/Aurora; key-value → DynamoDB; cache trong RAM → ElastiCache), (2) làm sao database **vẫn sống khi có sự cố** (Multi-AZ trong 1 Region, Global Database giữa nhiều Region), (3) làm sao **ít phải vận hành tay** (tự tăng storage, tự bật/tắt theo nhu cầu).

#### Nhóm A: Cache trong bộ nhớ (in-memory)

**Amazon ElastiCache for Redis**
- **Hiểu đơn giản:** Dịch vụ cache chạy trong **RAM** do AWS quản lý. App hỏi cache trước, có sẵn thì trả về ngay (dưới 1 ms), khỏi phải đọc lại từ database hay S3 mỗi lần.
- **Ví von:** Như cuốn sổ tay để ngay trên bàn: tra nhanh hơn nhiều so với lần nào cũng chạy xuống kho (S3/database).
- **Chọn khi đề có:** "in-memory", "sub-millisecond / latency < 5ms", "hàng triệu reads/s", "cache cần HA + replication", "session store".
- **⚠️ Khác Memcached:** Redis có **replication** (node chính + replica), **Multi-AZ với failover tự động**, lưu được xuống đĩa (persistence). Memcached chỉ là cache đơn giản: không replication, node chết là mất phần cache trên node đó, không có failover.
- **⚠️ Bẫy:** **DAX** cũng là cache trong RAM nhưng **chỉ dùng cho DynamoDB**, không cache được S3 hay RDS.

#### Nhóm B: Chọn loại database

**Amazon DynamoDB**
- **Hiểu đơn giản:** Database NoSQL dạng **key-value**: mỗi bản ghi lấy ra bằng một khóa (key), không cần schema cố định, nên hợp với dữ liệu **semi-structured** (ví dụ JSON, mỗi item có thể có field khác nhau).
- **Đặc điểm:** Serverless, fully managed, tự scale gần như không giới hạn, latency ổn định ở mức mili giây. Ghép rất hợp với **Lambda** (cả hai đều không có server để quản lý).
- **Chọn khi đề có:** "key-value", "semi-structured", "highly scalable", "serverless / Lambda".
- **⚠️ Bẫy:** RDS = SQL quan hệ (structured); Redshift = data warehouse để phân tích (OLAP); ElastiCache = cache đặt trước database, không phải nơi lưu chính; EFS/EBS = file/ổ đĩa, không phải database.

**Amazon Aurora Serverless**
- **Hiểu đơn giản:** Aurora (tương thích MySQL/PostgreSQL) mà **không cần chọn cỡ máy**: capacity tự tăng khi có tải, tự giảm khi rảnh, và có thể tự **tạm dừng (pause)** khi không ai dùng, lúc đó chủ yếu chỉ trả tiền storage.
- **Chọn khi đề có:** "chỉ dùng vài lần mỗi tuần", "infrequent / intermittent / unpredictable workload", "tự khởi động, tự scale".
- **⚠️ Khác Aurora/RDS thường:** Instance chạy 24/7 và tính tiền theo giờ dù không có query nào.

#### Nhóm C: Sẵn sàng cao (HA), DR và storage

**RDS Multi-AZ**
- **Hiểu đơn giản:** RDS giữ một bản **standby** ở AZ khác, ghi đồng bộ. AZ chính sập thì RDS **tự failover** sang standby, app vẫn dùng cùng endpoint.
- **⚠️ Bẫy:** Multi-AZ chỉ nằm **trong 1 Region** (không có "cross-region Multi-AZ"). Đây là tính năng của RDS/Aurora; MySQL tự cài trên EC2 thì không có sẵn, phải tự dựng HA.

**RDS Read Replica bật Multi-AZ**
- **Hiểu đơn giản:** Read Replica là bản sao **chỉ đọc** của database, nhận dữ liệu bất đồng bộ. Cho reporting/analytics đọc vào replica thì production không bị chậm.
- **Bật Multi-AZ cho replica:** bản thân replica cũng có standby ở AZ khác, nên reporting vẫn chạy khi 1 AZ sập.
- **Chọn khi đề có:** "reporting / read-heavy", "không ảnh hưởng production", kèm "highly available".

**Aurora Global Database**
- **Hiểu đơn giản:** Một cluster Aurora chính ở 1 Region, nhân bản sang một hoặc nhiều Region phụ bằng tầng storage chuyên dụng của Aurora (không đi qua engine MySQL nên rất nhanh).
- **Con số cần thuộc:** replication thường **dưới 1 giây (RPO ~1 giây)**, promote Region phụ thành chính **dưới 1 phút (RTO < 1 phút)**.
- **Chọn khi đề có:** "relational" + "multi-Region DR" + "RPO tính bằng giây, RTO tính bằng phút".
- **⚠️ Khác:** RDS cross-Region read replica có lag lớn hơn và promote chậm hơn. DynamoDB global tables cũng multi-Region nhưng là **NoSQL**, không phải relational.

**RDS Storage Auto Scaling**
- **Hiểu đơn giản:** Bạn đặt một mức tối đa (maximum storage threshold); khi dung lượng trống sắp hết, RDS **tự nới thêm storage**, không downtime, không cần làm tay.
- **Chọn khi đề có:** "sắp hết storage", "không muốn can thiệp thủ công".
- **⚠️ Bẫy:** Đổi sang instance lớn hơn chỉ tăng CPU/RAM, không tự giải quyết chuyện storage đầy; xóa dữ liệu cũ thì có thể mất dữ liệu cần dùng.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Cache trong RAM, latency < 5ms, hàng triệu reads/s | ElastiCache for Redis |
| Cache cần HA, Multi-AZ, replication | ElastiCache for Redis (không phải Memcached) |
| Cache cho riêng DynamoDB | DAX |
| Key-value, semi-structured, scale lớn, dùng với Lambda | DynamoDB |
| MySQL ít dùng, tự khởi động, tự scale | Aurora Serverless |
| MySQL managed, failover tự động khi AZ sập | RDS Multi-AZ |
| Reporting không ảnh hưởng production, cần HA | Read Replica bật Multi-AZ |
| Relational, DR đa Region, RPO 1 giây, RTO 1 phút | Aurora Global Database |
| RDS sắp đầy storage, không muốn làm tay | RDS Storage Auto Scaling |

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

### Câu 2: Key-value store cho ứng dụng Lambda

**Tình huống:** Ứng dụng on-premises lưu trữ lớn dữ liệu semi-structured dạng key-value, sẽ migrate sang Lambda. Cần datastore highly scalable.

**✅ Đáp án đúng: D) Amazon DynamoDB**

> **Lý do:** DynamoDB là NoSQL database lưu dữ liệu theo cặp key-value, lý tưởng cho semi-structured data và tự scale không giới hạn. Tích hợp tốt với Lambda không cần quản lý server.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon EFS** — EFS là file system, không phù hợp để lưu key-value pairs.
- **B) Amazon RDS MySQL** — RDS là SQL/relational database, dành cho structured data.
- **C) Amazon EBS** — EBS là block storage gắn với EC2 instances, Lambda không dùng được EBS.

---

### Câu 3: In-memory cache cho web app on-premises migrate lên AWS, cần HA và replication

**Tình huống:** Database layer đang dùng in-memory cache. Cần managed solution hỗ trợ HA và replication.

**✅ Đáp án đúng: A) Amazon ElastiCache Redis**

> **Lý do:** ElastiCache Redis là in-memory database hỗ trợ Multi-AZ và replication. Đây là lựa chọn duy nhất trong số các options đáp ứng đủ 3 yêu cầu: in-memory, HA, và replication.

**❌ Tại sao các đáp án khác sai:**
- **C) Amazon ElastiCache Memcached** — Memcached không có replication giữa các node: node nào chết là mất phần cache trên node đó và không có failover tự động, nên không đáp ứng yêu cầu HA + replication.
- **B) Amazon RDS Multi-AZ** — RDS là relational database, không phải in-memory cache.
- **D) Amazon DynamoDB** — DynamoDB không phải in-memory cache; caching cho DynamoDB là DAX.

---

### Câu 4: Migrate MySQL on-premises, cần HA và automatic failover theo AZ

**Tình huống:** Server MySQL on-premises cần migrate lên AWS. Yêu cầu managed solution với HA và tự động failover khi AZ outage.

**✅ Đáp án đúng: A) Dùng AWS DMS để migrate trực tiếp sang Amazon RDS MySQL Multi-AZ**

> **Lý do:** DMS (Database Migration Service) cho phép migrate MySQL on-premises lên RDS MySQL Multi-AZ một cách trực tuyến, không cần chuyển đổi schema (cùng engine MySQL). RDS Multi-AZ tự động handle HA và failover giữa các AZ.

**❌ Tại sao các đáp án khác sai:**
- **B) DMS migrate sang Amazon EC2 MySQL Multi-AZ** — Không có tính năng "Multi-AZ" trên EC2 MySQL. Multi-AZ chỉ có trên RDS.
- **C) Snapshot + DataSync sang S3 rồi launch RDS** — "Snapshot" của RDS chỉ là snapshot của chính RDS; không có cách chụp snapshot một MySQL server on-premises rồi đem lên S3 để launch RDS từ đó. Cách này không khả thi, trong khi DMS làm được trực tiếp.
- **D) DMS + Schema Conversion Tool (SCT)** — SCT không cần thiết khi migrate MySQL sang RDS MySQL (cùng engine).

---

### Câu 5: RDS MySQL gần hết storage, muốn không cần manual intervention

**Tình huống:** RDS MySQL instance đang gần đầy storage. Công ty muốn luôn đủ dung lượng mà không cần vận hành thủ công.

**✅ Đáp án đúng: A) Bật tính năng automatic storage scaling cho MySQL instance**

> **Lý do:** RDS Automatic Storage Scaling tự động tăng dung lượng lưu trữ khi sắp đầy mà không cần can thiệp thủ công hay downtime — đây là giải pháp zero overhead hoàn hảo cho yêu cầu này.

**❌ Tại sao các đáp án khác sai:**
- **B) Migrate sang instance lớn hơn** — Tốn công migrate và vẫn có thể đầy lại.
- **C) Lifecycle policy xóa data cũ** — Có thể xóa data cần thiết; không phải giải pháp bền vững.
- **D) ElastiCache để offload read** — Giải quyết vấn đề performance, không phải storage.

---

### Câu 6: Reporting tool cần HA và không ảnh hưởng production RDS MySQL

**Tình huống:** Production app dùng RDS MySQL. Cần xây reporting tool truy cập cùng data, phải HA và không ảnh hưởng performance production.

**✅ Đáp án đúng: B) Tạo Multi-AZ RDS Read Replica từ production RDS instance**

> **Lý do:** Read Replica Multi-AZ vừa offload read traffic cho reporting (không ảnh hưởng production), vừa có standby ở AZ khác để đảm bảo HA cho chính replica đó.

**❌ Tại sao các đáp án khác sai:**
- **A) Single-AZ Read Replica + tạo thêm replica từ replica** — Replica chỉ nằm ở 1 AZ, AZ đó sập là reporting ngừng; replica xếp tầng (replica của replica) chỉ thêm độ trễ replication và phức tạp hơn, không có failover tự động như khi bật Multi-AZ cho replica.
- **C) Cross-region Multi-AZ deployment** — Không thể tạo cross-region Multi-AZ deployment với RDS.
- **D) Amazon Data Lifecycle Manager** — Chỉ quản lý snapshots, không phải giải pháp HA cho reporting.

---

### Câu 7: E-commerce cần key-value database highly scalable

**Tình huống:** Web app e-commerce cần key-value database có khả năng scale cao.

**✅ Đáp án đúng: C) Amazon DynamoDB**

> **Lý do:** DynamoDB là fully managed NoSQL database dạng key-value, cung cấp hiệu suất nhanh và predictable với seamless scalability — đây là lựa chọn tốt nhất cho key-value store.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon RDS** — RDS là relational (SQL) database, không phải key-value.
- **B) Amazon RedShift** — RedShift là data warehouse cho OLAP workloads.
- **D) Amazon ElastiCache** — ElastiCache là in-memory caching database, không phải persistent key-value database.

---

### Câu 8: MySQL chỉ dùng vài lần/tuần, cần auto instantiation và scaling

**Tình huống:** Ứng dụng cần MySQL database chỉ dùng vài lần/tuần cho các khoảng thời gian ngắn. Cần tự động khởi động và scale.

**✅ Đáp án đúng: D) Amazon Aurora Serverless**

> **Lý do:** Aurora Serverless tự động start, stop, và scale capacity dựa trên nhu cầu. Đây là giải pháp lý tưởng cho infrequently-used applications vì bạn chỉ trả tiền khi thực sự dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon RDS MySQL** — Cần instance chạy liên tục, tốn tiền hơn khi ít dùng.
- **B) EC2 instance với MySQL** — Phải quản lý instance, tốn kém và overhead cao.
- **C) Amazon Aurora** — Aurora thông thường cũng cần instance chạy liên tục.

---

### Câu 9: Disaster recovery multi-Region, RPO 1 giây, RTO 1 phút

**Tình huống:** Cần giải pháp relational database cho DR đa Region với RPO 1 giây và RTO 1 phút.

**✅ Đáp án đúng: C) Amazon Aurora Global Database**

> **Lý do:** Aurora Global Database có cross-region replication latency thường dưới 1 giây (đáp ứng RPO 1s) và có thể recover trong dưới 1 phút khi có outage toàn Region (đáp ứng RTO 1 phút). Đây là giải pháp duy nhất đáp ứng cả hai chỉ tiêu này.

**❌ Tại sao các đáp án khác sai:**
- **A) RDS Multi-AZ** — Multi-AZ là trong cùng Region, không phải đa Region.
- **B) DynamoDB global tables** — DynamoDB là NoSQL, không phải relational database.
- **D) RDS cross-Region replica** — Latency replication thường cao hơn 1 giây; promote replica cũng mất nhiều hơn 1 phút.

---

## AWS Networking & Content Delivery

### Điểm cần nhớ

> **Bức tranh chung:** VPC chia thành **public subnet** (có đường ra Internet Gateway) và **private subnet** (không ra internet trực tiếp). Các câu networking trong đề này hỏi: (1) cho internet **đi vào** app mà server vẫn private (ALB, API Gateway + VPC Link), (2) cho server private **đi ra** internet (NAT Gateway), (3) **kết nối riêng** không qua internet (Direct Connect, VPC Endpoint), (4) **tăng tốc / giảm chi phí** cho user toàn cầu (CloudFront, Lambda@Edge, Global Accelerator), (5) **giám sát traffic** (VPC Flow Logs).

#### Nhóm A: Ra / vào internet cho VPC

**NAT Gateway**
- **Hiểu đơn giản:** "Cổng ra một chiều": máy trong private subnet đi ra internet được (gọi API bên ngoài, tải bản vá), nhưng từ internet không ai gọi vào được.
- **Cách hoạt động:** Đặt NAT Gateway trong **public subnet** (subnet có route ra Internet Gateway), rồi thêm route `0.0.0.0/0 → NAT Gateway` vào route table của **private subnet**.
- **HA:** Mỗi NAT Gateway chỉ sống trong **1 AZ**. Muốn HA thì tạo **1 NAT Gateway cho mỗi AZ**, private subnet ở AZ nào route tới NAT Gateway của AZ đó.
- **⚠️ Bẫy:** NAT Gateway / NAT instance đặt trong private subnet → sai (chính nó không có đường ra internet). Route private subnet thẳng tới Internet Gateway → sai (máy không có public IP, và làm vậy là biến subnet thành public).

**ALB ở public subnet, EC2 ở private subnet**
- **Pattern chuẩn:** ALB nhận traffic từ internet rồi chuyển vào EC2 ở private subnet. EC2 không có public IP nên không ai truy cập thẳng được.
- **⚠️ Bẫy:** NAT Gateway chỉ cho **đi ra**, không cho internet **đi vào**, nên không dùng để publish web. EC2 nằm ở public subnet thì vẫn có thể bị truy cập thẳng qua public IP, dù phía trước có WAF hay ALB.

#### Nhóm B: Kết nối riêng tư

**Direct Connect Gateway (dùng chung giữa nhiều account)**
- **Hiểu đơn giản:** Direct Connect (DX) là **đường truyền vật lý riêng** từ văn phòng/data center tới AWS. **DX Gateway** là "trạm chia" cho phép đường DX đó nối tới VPC ở nhiều Region và **nhiều account**.
- **Cách hoạt động:** Mỗi VPC có một **Virtual Private Gateway (VGW)**. Account A, B gửi đề nghị gắn (association proposal) VGW của mình vào DX Gateway của account Z; account Z chấp nhận → A, B đi chung đường DX của Z.
- **⚠️ Bẫy:** Không có "VPC endpoint tới DX Gateway", cũng không dùng PrivateLink để chia sẻ DX Gateway.

**Gateway VPC Endpoint (S3, DynamoDB)**
- **Hiểu đơn giản:** "Cửa sau" **miễn phí** để máy trong VPC gọi S3 hoặc DynamoDB mà không qua internet, không cần NAT. Cách làm: tạo endpoint + thêm route vào route table.
- **Mẹo nhớ:** Gateway Endpoint chỉ có **2 dịch vụ: S3 và DynamoDB**. Dịch vụ khác dùng Interface Endpoint (PrivateLink, có phí).

**API Gateway + VPC Link (WebSocket API)**
- **Hiểu đơn giản:** API Gateway là dịch vụ managed nằm **ngoài** VPC của bạn. **VPC Link** là "đường hầm riêng" để API Gateway gọi vào backend trong **private subnet** (thường qua một load balancer nội bộ đặt trước backend) mà backend không phải mở ra internet.
- **WebSocket API vs REST API:** WebSocket giữ **kết nối 2 chiều lâu dài**, server đẩy tin xuống client bất cứ lúc nào → chat real-time, game, live update. REST là kiểu hỏi-đáp (request/response): client phải hỏi thì mới có trả lời.
- **⚠️ Bẫy:** Mở security group không thay được VPC Link: API Gateway không nằm trong VPC, nên chỉnh security group cũng không tạo ra đường đi riêng vào private subnet.

#### Nhóm C: Tăng tốc và giảm chi phí cho user toàn cầu

**Amazon CloudFront**
- **Hiểu đơn giản:** CDN: lưu **bản copy (cache)** nội dung ở hàng trăm edge location gần user. Hợp với web, ảnh, file, và **video streaming** cả on-demand lẫn live (các giao thức chạy trên HTTP).
- **Chọn khi đề có:** "global users", "video streaming", "static content", "giảm latency khi tải nội dung".

**Lambda@Edge**
- **Hiểu đơn giản:** Chạy một đoạn code nhỏ ngay tại edge của CloudFront để **sửa request/response trên đường đi** (nén file, thêm/sửa header, redirect...) mà không phải sửa app gốc.
- **Chọn khi đề có:** "xử lý tại edge", "không sửa application", "nén nội dung để giảm data transfer".
- **⚠️ Bẫy:** Nếu mỗi file là **duy nhất** (unique per request) thì caching vô dụng vì không ai xin lại cùng file. Muốn giảm phí truyền dữ liệu thì phải **giảm số byte gửi đi** (nén).

**AWS Global Accelerator**
- **Hiểu đơn giản:** Cấp **2 IP tĩnh anycast**, "đón" traffic ở edge gần user rồi đi trên **mạng riêng của AWS** tới endpoint (NLB, ALB, EC2). **Không cache gì cả.**
- **Chọn khi đề có:** "TCP và UDP", gaming, VoIP, "static IP", "failover nhanh giữa Region".
- **⚠️ Khác CloudFront:** CloudFront cache nội dung HTTP; Global Accelerator chỉ **rút ngắn đường đi**. Video/nội dung tĩnh cho user toàn cầu → CloudFront. Global Accelerator không giảm chi phí truyền dữ liệu.
- **⚠️ Khác S3 Transfer Acceleration:** Transfer Acceleration chỉ tăng tốc **upload vào S3** từ xa, không phục vụ người xem tải nội dung về.

#### Nhóm D: API serverless và giám sát traffic

**API Gateway + Lambda**
- **Hiểu đơn giản:** API Gateway nhận request HTTPS, Lambda chạy code xử lý. Không có request thì không tốn tiền compute; tự scale từ 0 lên hàng nghìn request đồng thời; HA sẵn qua nhiều AZ.
- **Chọn khi đề có:** "sporadic traffic", "từ 0 đến burst lớn", "thiết bị gửi HTTPS message" (badge reader, IoT), "least operational overhead". Cần lưu bền → ghép thêm **DynamoDB**.
- **Provisioned concurrency:** giữ sẵn một số môi trường Lambda đã khởi tạo ("warm") để tránh **cold start** (độ trễ lần đầu khi Lambda phải dựng môi trường mới). Chọn khi đề nói "low latency nhất quán kể cả lúc spike".
- **⚠️ Bẫy:** EC2, Elastic Beanstalk, ECS phải giữ máy/container chạy nền (tốn tiền khi idle) và scale chậm hơn (phải boot máy/container).

**VPC Flow Logs**
- **Hiểu đơn giản:** "Nhật ký giao thông" mạng: ghi source/destination IP, port, **protocol**, traffic được chấp nhận hay bị chặn. Không ghi nội dung gói tin.
- **Cách hoạt động:** Bật được ở 3 cấp: **VPC**, **subnet**, hoặc từng **network interface (ENI)**. Chỉ cần traffic của một tài nguyên (ví dụ ELB) → bật ở ENI của tài nguyên đó cho đúng phạm vi.
- **⚠️ Bẫy:** CloudTrail ghi **API call** (ai làm gì với tài nguyên AWS), không ghi traffic mạng. CloudWatch Logs chỉ là **nơi chứa** log, không tự thu thập traffic.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| EC2 private subnet cần gọi API ngoài internet, HA | NAT Gateway trong public subnet ở **mỗi AZ** |
| Web tier không được truy cập trực tiếp từ internet | EC2 private subnet + ALB public subnet |
| Nhiều account dùng chung Direct Connect của 1 account | DX Gateway + associate VGW của từng account |
| EC2 gọi S3/DynamoDB không qua internet | Gateway VPC Endpoint |
| Chat real-time, backend trong private subnet | API Gateway WebSocket API + VPC Link |
| TCP/UDP, gaming, cần giảm latency | Global Accelerator |
| Video streaming (live + on-demand) cho user toàn cầu | CloudFront |
| File unique qua CloudFront, giảm phí, không sửa app | Lambda@Edge nén file |
| Traffic thất thường, từ 0 đến burst | API Gateway + Lambda |
| Spike lớn, cần latency thấp ổn định | Lambda provisioned concurrency |
| Ghi source/destination/protocol của traffic tới ELB | VPC Flow Logs trên ENI của ELB |

---

### Câu 10: Cross-account Direct Connect routing giữa 3 account

**Tình huống:** Account Z có 2 Direct Connect kết nối đến 2 văn phòng. Account A và B cần route qua Direct Connect của Account Z. Đã có Direct Connect gateway trong Account Z.

**✅ Đáp án đúng: B) Associate Direct Connect gateway với virtual private gateway trong Account A và B**

> **Lý do:** Để cross-account Direct Connect hoạt động, các account A và B cần tạo Virtual Private Gateway (VPG) trong VPC của mình và associate với Direct Connect gateway ở Account Z. Sau khi Account Z chấp nhận, A và B có thể route traffic qua Direct Connect gateway.

**❌ Tại sao các đáp án khác sai:**
- **A) Associate với transit gateway ở mỗi region** — Transit Gateway dùng khi cần nối rất nhiều VPC qua một hub; ở đây phải dựng thêm Transit Gateway ở từng Region rồi mới gắn vào DX Gateway, thừa bước. Yêu cầu chỉ là cho VPC của A và B đi chung DX Gateway có sẵn, nên gắn thẳng VGW vào DX Gateway là cách trực tiếp.
- **C) Tạo VPC Endpoint đến Direct Connect gateway** — Không thể tạo VPC endpoint cho Direct Connect gateways.
- **D) PrivateLink + ENIs** — Không thể dùng PrivateLink để publish Direct Connect gateway.

---

### Câu 11: EC2 trong private subnet cần gọi API internet, highly available

**Tình huống:** EC2 instances trong private subnet (sau ALB ở public subnet) cần gọi internet API. Cần highly available.

**✅ Đáp án đúng: D) Tạo NAT gateway trong public subnet của mỗi AZ, cập nhật route table của private subnet**

> **Lý do:** NAT Gateway phải đặt trong public subnet (có public IP và dùng Internet Gateway). Để HA, cần một NAT Gateway cho mỗi AZ. Private subnet route table cần có route đến NAT Gateway.

**❌ Tại sao các đáp án khác sai:**
- **A) Tạo NAT gateway và gắn vào VPC** — Không gắn NAT Gateway vào VPC, phải thêm vào public subnet.
- **B) Cấu hình Internet Gateway, thêm route vào private subnet** — EC2 trong private subnet không có public IP, không thể dùng Internet Gateway trực tiếp.
- **C) Tạo NAT instance trong private subnet** — NAT instance phải đặt trong public subnet, không phải private.

---

### Câu 12: Thu thập traffic info (source, destination, protocol) đến ELB

**Tình huống:** Cần capture thông tin về traffic đến ELB bao gồm source, destination, protocol.

**✅ Đáp án đúng: A) Tạo VPC flow log cho mỗi network interface gắn với ELB**

> **Lý do:** VPC Flow Logs capture thông tin chi tiết về traffic (source IP, destination IP, protocol, ports...). Tạo flow log cho từng network interface của ELB cho phép giám sát chính xác nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) CloudTrail logging với packet capturing** — CloudTrail theo dõi API actions, không capture packet.
- **C) CloudWatch Logs** — CloudWatch Logs chỉ là nơi chứa log; tự nó không thu thập thông tin traffic mạng (phải có Flow Logs gửi vào).
- **D) VPC flow log cho subnet** — Flow log cấp subnet ghi traffic của **mọi** ENI trong subnet (cả EC2 và tài nguyên khác), lẫn nhiều dữ liệu thừa. Đề chỉ cần traffic tới ELB, nên bật flow log trên ENI của ELB là đúng phạm vi nhất.

---

### Câu 13: EC2 web tier không accessible trực tiếp từ internet

**Tình huống:** Web tier EC2 instances không được accessed trực tiếp từ internet.

**✅ Đáp án đúng: A) Launch EC2 trong private subnet, tạo Application Load Balancer trong public subnet**

> **Lý do:** ALB trong public subnet nhận traffic từ internet và forward đến EC2 trong private subnet. EC2 không có public IP, không accessible trực tiếp. Đây là kiến trúc chuẩn 3-tier.

**❌ Tại sao các đáp án khác sai:**
- **B) Private subnet + NAT gateway** — NAT gateway cho phép EC2 ra internet, không cho phép internet vào — ứng dụng sẽ không accessible.
- **C) Public subnet + WAF** — EC2 trong public subnet vẫn có thể accessible trực tiếp qua public IP.
- **D) Public subnet + ALB ở public subnet** — EC2 vẫn trong public subnet, vẫn có thể bị access trực tiếp.

---

### Câu 14: Real-time chat, WebSocket API, backend trong private subnet

**Tình huống:** Ứng dụng real-time chat cần WebSocket API. Backend trong container ở private subnet của VPC.

**✅ Đáp án đúng: A) WebSocket API + API Gateway + EKS trong private subnet + VPC Link**

> **Lý do:** WebSocket API phù hợp cho real-time communication (persistent connection). VPC Link cung cấp kết nối private an toàn giữa API Gateway và EKS cluster trong private subnet. REST API không phù hợp cho real-time (request-response model).

**❌ Tại sao các đáp án khác sai:**
- **B) REST API + EKS + VPC Link** — REST API không hỗ trợ real-time/persistent connection.
- **C) WebSocket API + EKS + Security Group** — Loại API đúng, nhưng API Gateway là dịch vụ managed nằm ngoài VPC: chỉ mở security group thì không tạo ra đường kết nối riêng tới backend trong private subnet. Cần VPC Link để API Gateway đi vào private subnet.
- **D) REST API + EKS + Security Group** — Sai cả về loại API lẫn cơ chế bảo mật.

---

### Câu 15: Gaming multiplayer TCP/UDP, cần tăng performance và giảm latency

**Tình huống:** Gaming service dùng TCP và UDP, hiện có NLB nhiều Region với Route 53. Cần tăng performance và giảm latency.

**✅ Đáp án đúng: C) Triển khai AWS Global Accelerator trước NLBs**

> **Lý do:** AWS Global Accelerator cải thiện performance cho TCP và UDP bằng cách route traffic qua AWS global network infrastructure, giảm jitter và cải thiện performance tổng thể — đây là lựa chọn tốt nhất cho gaming applications dùng TCP/UDP.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFront + Cache-Control** — CloudFront là CDN cho HTTP/HTTPS, không trực tiếp cải thiện TCP/UDP performance cho gaming.
- **B) Thay NLB bằng ALB + latency-based routing** — ALB là layer 7, không support raw TCP/UDP traffic cần cho gaming.
- **D) API Gateway + caching** — API Gateway không phù hợp cho real-time gaming; caching không giúp ích cho dynamic gaming data.

---

### Câu 16: API với sporadic access, từ 0 đến burst traffic lớn

**Tình huống:** API cho phép access data từ RDS. Traffic sporadic, có thể từ 0 đến burst lớn.

**✅ Đáp án đúng: C) API Gateway + AWS Lambda functions**

> **Lý do:** Lambda chỉ tính phí khi có request, tự động scale từ 0 đến hàng nghìn concurrent executions. Kết hợp với API Gateway là kiến trúc lý tưởng cho sporadic traffic — không tốn tiền khi không có request.

**❌ Tại sao các đáp án khác sai:**
- **A) API Gateway + Amazon ECS** — ECS phải giữ task/container chạy nền (tốn tiền cả lúc traffic = 0) và khởi động thêm container mất thời gian khi burst tới; còn phải quản lý cluster, task definition. Lambda scale từ 0 tức thì và chỉ tính tiền khi có request.
- **B) API Gateway + Elastic Beanstalk** — Elastic Beanstalk dựa trên EC2, phải chạy liên tục.
- **D) API Gateway + EC2 Auto Scaling** — EC2 vẫn cần instance tối thiểu chạy liên tục; scale chậm hơn Lambda.

---

### Câu 17: HTTPS badge reader messages, cần HA, lưu vào durable storage

**Tình huống:** Badge readers gửi messages qua HTTPS. Cần hệ thống HA để xử lý và lưu vào durable data store.

**✅ Đáp án đúng: B) API Gateway HTTPS endpoint + Lambda function + DynamoDB**

> **Lý do:** API Gateway cung cấp secure HTTPS endpoint. Lambda xử lý event-driven (scale tốt cho sporadic badge reads). DynamoDB là highly scalable, durable storage tốt cho future analysis.

**❌ Tại sao các đáp án khác sai:**
- **A) EC2 HTTPS endpoint + S3** — Một EC2 làm endpoint là single point of failure (EC2 hoặc AZ sập là mất dữ liệu badge), muốn HA phải tự dựng thêm ASG + load balancer và tự quản lý server. Không đáp ứng "highly available" một cách đơn giản như API Gateway + Lambda.
- **C) Lambda qua Route 53** — Route 53 là DNS service, chỉ trả về địa chỉ; nó không nhận message HTTPS và không gọi được Lambda.
- **D) S3 gateway endpoint + Site-to-Site VPN** — Gateway endpoint chỉ dùng được cho tài nguyên bên trong VPC, không truy cập được từ on-premises qua VPN; và S3 chỉ lưu file, không có bước xử lý message.

---

### Câu 18: Video streaming toàn cầu (real-time và on-demand)

**Tình huống:** Website streaming video có người dùng toàn cầu. Cần tối ưu performance cho cả real-time và on-demand streaming.

**✅ Đáp án đúng: A) Amazon CloudFront**

> **Lý do:** CloudFront là CDN hỗ trợ streaming video qua nhiều protocol dựa trên HTTP, bao gồm cả on-demand và real-time (live) streaming, với edge locations toàn cầu để giảm latency cho users ở mọi nơi.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Global Accelerator** — Global Accelerator không cache nội dung: mọi lượt xem vẫn phải kéo video từ origin, chỉ là đi đường mạng AWS nhanh hơn. Video on-demand cho user toàn cầu cần cache tại edge, đó là việc của CloudFront.
- **C) Amazon Route 53** — Chỉ là DNS service, không deliver content.
- **D) S3 Transfer Acceleration** — Dùng để tăng tốc upload lên S3, không phải delivery đến end users.

---

### Câu 19: API với provisioned concurrency để giảm cold start

**Tình huống:** Telecom API có traffic spikes lớn, cần low latency consistent và ít operational overhead.

**✅ Đáp án đúng: C) Amazon API Gateway + AWS Lambda với provisioned concurrency**

> **Lý do:** Provisioned concurrency trong Lambda giữ một pool functions luôn "warm" (không cold start), đảm bảo low latency ngay cả lúc traffic spike. Kết hợp với API Gateway cho giải pháp serverless fully managed.

**❌ Tại sao các đáp án khác sai:**
- **A) Elastic Beanstalk + Auto Scaling** — Auto Scaling phải boot thêm EC2 (mất vài phút) sau khi tải đã tăng, nên trong lúc spike latency vẫn tăng; còn phải quản lý EC2.
- **B) API Gateway + Fargate** — Phải đóng gói và quản lý container, task, scaling; khởi động thêm task khi spike cũng mất thời gian. Không có cơ chế "giữ sẵn warm" đơn giản như provisioned concurrency của Lambda.
- **D) EC2 + ALB + manual scaling** — Manual scaling không đáp ứng tự động; operational overhead cao.

---

### Câu 20: Unique files, giảm data transfer costs, không sửa app

**Tình huống:** App tạo unique files gửi qua CloudFront. Muốn giảm data transfer costs mà không sửa application.

**✅ Đáp án đúng: D) Dùng Lambda@Edge để compress files trước khi gửi đến users**

> **Lý do:** Lambda@Edge chạy code tại CloudFront edge locations, có thể compress files trước khi gửi đến người dùng, giảm data egress costs đáng kể mà không cần thay đổi application backend.

**❌ Tại sao các đáp án khác sai:**
- **A) Enable caching trên CloudFront** — Files là unique per request, caching không giúp ích.
- **B) AWS Global Accelerator** — Mục tiêu là giảm cost, không phải latency; GA cũng không giúp giảm transfer cost.
- **C) S3 Transfer Acceleration** — Dùng để tăng tốc upload, không giảm download costs.

---

## AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** Section này hỏi 4 nhóm chuyện: (1) chọn **kiểu compute** hợp workload (việc ngắn, chạy theo sự kiện → Lambda), (2) chọn **loại ổ EBS** (cần IOPS cao hay cần rẻ), (3) chọn **kiểu Auto Scaling** (giữ mức CPU, theo lịch, hay theo ngưỡng), (4) **HA / DR** cho EC2 và database đi kèm, cộng vài dịch vụ hay gặp (RDS Proxy, AppSync, EKS autoscaling, CloudWatch agent). Nhắc lại: **NAT Gateway luôn đặt ở public subnet** (xem phần Networking).

#### Nhóm A: AWS Lambda

**AWS Lambda**
- **Hiểu đơn giản:** Bạn chỉ đưa code, AWS lo server. Tính tiền theo số request và thời gian chạy × lượng RAM cấp cho function; **không chạy thì không trả tiền**.
- **Giới hạn cần thuộc:** mỗi lần chạy tối đa **15 phút (900 giây)**; RAM cấu hình tối đa **10,240 MB (10 GB)**.
- **Chọn khi đề có:** việc ngắn (vài giây đến vài phút), event-driven (file vào S3 thì xử lý), job định kỳ (ghép với **EventBridge schedule**, ví dụ mỗi 15 phút), "cost-effective", "không quản lý server".
- **⚠️ Bẫy:** Job dài hơn 15 phút → không dùng Lambda (dùng Fargate/Batch/EC2). EC2, Elastic Beanstalk phải chạy nền liên tục nên đắt hơn cho việc ngắn, thưa.

#### Nhóm B: Chọn loại ổ EBS

> **EBS** = ổ đĩa mạng gắn vào EC2. Hai họ: **SSD** (đo bằng IOPS, hợp đọc/ghi ngẫu nhiên nhỏ như database) và **HDD** (đo bằng throughput MB/s, hợp đọc tuần tự khối lớn, rẻ hơn).

**gp2 / gp3 (General Purpose SSD)**
- **Hiểu đơn giản:** Ổ mặc định cho đa số workload, giá vừa phải.
- **Cách hoạt động:** **gp2**: IOPS tỉ lệ theo dung lượng, ổ nhỏ có thể **burst lên 3,000 IOPS** nhờ "tín dụng burst"; ghi liên tục thì hết tín dụng và tụt về baseline. **gp3**: baseline **3,000 IOPS** cố định, cần thêm thì mua thêm IOPS/throughput riêng.

**io1 / io2 (Provisioned IOPS SSD)**
- **Hiểu đơn giản:** Bạn đặt trước số IOPS, AWS đảm bảo IOPS đó **ổn định, latency thấp**. Đắt nhất.
- **Chọn khi đề có:** database I/O nặng, "constant writes", "consistent performance", "low latency".
- **EBS Multi-Attach:** chỉ **io1/io2** hỗ trợ: một volume gắn vào nhiều EC2 (Nitro) **trong cùng AZ**, các máy cùng ghi được. gp2/gp3 không hỗ trợ.

**st1 / sc1 (HDD)**
- **st1 (Throughput Optimized):** đọc tuần tự, truy cập **thường xuyên** (big data, log).
- **sc1 (Cold HDD):** **rẻ nhất**, data **ít truy cập**, đọc tuần tự.
- **Mẹo nhớ:** s**c**1 = **c**old = rẻ nhất. HDD không bao giờ là đáp án cho "low latency" hay "high IOPS".

**Cluster Placement Group**
- **Hiểu đơn giản:** Yêu cầu AWS đặt các EC2 **sát nhau trong cùng 1 AZ** → mạng giữa chúng latency thấp, throughput cao. Dành cho HPC, các node nói chuyện với nhau liên tục.
- **⚠️ Khác Spread:** Spread placement group rải instance ra phần cứng khác nhau để tránh hỏng đồng loạt, không tối ưu tốc độ mạng.

#### Nhóm C: Auto Scaling

**Các kiểu scaling policy**
- **Target tracking:** "Giữ CPU quanh 40%". **Ví von:** như điều hòa đặt 25°C, tự bật/tắt để giữ nhiệt độ. ASG tự thêm/bớt instance để metric bám mục tiêu.
- **Scheduled:** biết trước giờ cao điểm (cuối tháng, 9h sáng thứ Hai) → scale **sẵn trước** khi tải tới.
- **Simple / Step:** phản ứng **sau khi** alarm vượt ngưỡng (simple: một mức điều chỉnh rồi chờ cooldown; step: tăng theo bậc tùy mức vượt). Luôn đến sau khi tải đã cao.
- **⚠️ Bẫy:** "Launch khi CPU đạt 40%" (simple) khác "giữ CPU ở 40%" (target tracking). Tải cao vào thời điểm cố định đã biết → scheduled, đừng chọn simple.

**EKS autoscaling**
- **Metrics Server** thu CPU/RAM của pod → **HPA (Horizontal Pod Autoscaler)** tăng/giảm **số pod**.
- **Cluster Autoscaler** thêm/bớt **node** (EC2) khi pod không còn chỗ chạy hoặc node bị bỏ trống.
- **⚠️ Bẫy:** VPA (Vertical Pod Autoscaler) chỉ chỉnh CPU/RAM của từng pod, không tăng số pod hay số node.

#### Nhóm D: HA, DR và dịch vụ đi kèm

**HA cho app đang nằm trong 1 AZ**
- Web tier → **Auto Scaling group + ALB trải nhiều AZ**. Database → chuyển sang **RDS Multi-AZ**.

**DR cho EC2 sang Region khác**
- **Cách làm:** Tạo **AMI** (ảnh chụp đầy đủ của instance) → **copy AMI** sang Region khác → khi có sự cố, **launch** EC2 từ AMI đó.
- **⚠️ Bẫy:** Snapshot/AMI được AWS lưu trong S3 do AWS quản lý, bạn không thấy bucket nên không dùng S3 API hay S3 CRR với chúng được; phải dùng EC2 API (copy AMI / copy snapshot).

**RDS Proxy**
- **Hiểu đơn giản:** Lớp trung gian giữa app và RDS, giữ sẵn một **pool kết nối**. Khi RDS failover, app vẫn nối vào proxy endpoint; proxy tự chuyển sang instance mới, app không phải chờ DNS cập nhật và ít bị rớt kết nối → **downtime khi failover giảm mạnh**, không cần sửa logic app.
- **⚠️ Bẫy:** Read replica, ElastiCache giúp đọc nhanh hơn, không rút ngắn thời gian failover.

**Mở rộng sang Region mới với Aurora**
- Dựng app layer ở Region mới + **Aurora Global Database** + **Route 53 failover routing** (health check tự chuyển traffic).
- **⚠️ Bẫy:** Auto Scaling group chỉ nằm trong 1 Region, không trải qua nhiều Region được.

**Mã hóa RDS đang chạy chưa encrypt**
- Không bật encryption trực tiếp cho instance có sẵn được. **Cách làm:** tạo snapshot → **copy snapshot và bật encryption** → restore ra instance mới đã mã hóa (từ đó backup cũng được mã hóa).
- **⚠️ Bẫy:** Không tạo được read replica có mã hóa từ instance chưa mã hóa.

**AWS AppSync**
- **Hiểu đơn giản:** Dịch vụ **GraphQL API** managed. Một query có thể lấy dữ liệu từ nhiều nguồn (nhiều bảng DynamoDB, Lambda, HTTP...) thông qua **resolvers**; hỗ trợ real-time subscription.
- **Chọn khi đề có:** "serverless app truy cập nhiều DynamoDB tables / nhiều data source", "GraphQL", "operational efficiency".

**CloudWatch agent**
- **Hiểu đơn giản:** Mặc định CloudWatch chỉ thấy EC2 "từ bên ngoài" (CPU, network, disk I/O). **RAM, swap, dung lượng ổ trống** nằm bên trong hệ điều hành → phải **cài CloudWatch agent** để gửi lên dưới dạng custom metric (ví dụ `SwapUtilization`).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Xử lý vài giây/phút, RAM nhỏ, chạy theo sự kiện, rẻ nhất | Lambda |
| Job định kỳ mỗi N phút, chạy < 15 phút | Lambda + EventBridge schedule |
| EBS rẻ nhất, ít truy cập, đọc tuần tự | sc1 (Cold HDD) |
| Database I/O nặng, ghi liên tục, latency thấp ổn định | io1/io2 (Provisioned IOPS) |
| Nhiều EC2 cùng ghi một block volume, cùng AZ | io2 + EBS Multi-Attach |
| HPC, latency thấp giữa các instance | Cluster placement group (1 AZ) |
| Giữ CPU ở mức X% | Target tracking |
| Tải cao vào thời điểm cố định đã biết | Scheduled scaling |
| EKS scale pod và node | Metrics Server + HPA + Cluster Autoscaler |
| DR cho EC2 sang Region khác | Copy AMI sang Region kia + launch từ AMI |
| RDS failover gây downtime vài phút | RDS Proxy |
| Mã hóa RDS đang chạy chưa encrypt | Snapshot → copy có encryption → restore |
| Serverless app đọc nhiều DynamoDB tables | AppSync (GraphQL) |
| Theo dõi RAM / swap của EC2 | CloudWatch agent |

---

### Câu 21: Xử lý data từ S3 trong vài giây, memory <256MB, cost-effective nhất

**Tình huống:** Tool phân tích data từ S3 bucket, xử lý vài giây, kết quả ghi vào S3 khác. Memory <256MB. Giải pháp cost-effective nhất?

**✅ Đáp án đúng: B) AWS Lambda functions**

> **Lý do:** Lambda là lựa chọn cost-effective nhất vì chỉ trả tiền khi code chạy (không tốn tiền khi idle). Không cần provisioning server. Giới hạn của Lambda là tối đa 900 giây (15 phút) mỗi lần chạy và tối đa 10,240 MB RAM, nên job vài giây với dưới 256MB RAM nằm gọn trong giới hạn.

**❌ Tại sao các đáp án khác sai:**
- **A) AWS Fargate tasks** — Fargate chạy Docker container và tính phí theo running time, đắt hơn Lambda cho workload ngắn.
- **C) Amazon EC2 spot instances** — EC2 phải chạy liên tục chờ jobs, kém cost-effective và có thể bị terminate.
- **D) Elastic Beanstalk** — Dựa trên EC2, phải chạy liên tục, tốn kém hơn Lambda.

---

### Câu 22: Legacy app, data ít được access, reads sequential, EBS rẻ nhất

**Tình huống:** Legacy app có nhiều data ít được accessed, khi access thì sequential. Cần EBS volume type rẻ nhất.

**✅ Đáp án đúng: A) Cold HDD (sc1)**

> **Lý do:** sc1 là loại EBS rẻ nhất, phù hợp cho infrequently accessed data và throughput-oriented workloads như sequential data access — đây là exactly những gì yêu cầu mô tả.

**❌ Tại sao các đáp án khác sai:**
- **B) Provisioned IOPS SSD (io1)** — Đắt nhất, dành cho high IOPS workloads.
- **C) General Purpose SSD (gp2)** — SSD đắt hơn sc1, dùng cho general purpose.
- **D) Throughput Optimized HDD (st1)** — st1 cũng cho throughput-oriented nhưng đắt hơn sc1 và tốt cho frequently accessed data.

---

### Câu 23: MySQL trên EC2, high I/O, constant writes, cần consistent performance và low latency

**Tình huống:** MySQL database trên EC2, high I/O và constant writes vào một table. Cần EBS volume type cho consistent performance và low latency nhất.

**✅ Đáp án đúng: B) Provisioned IOPS SSD (io1)**

> **Lý do:** io1 cung cấp performance cao nhất và consistent nhất với IOPS được cấu hình trước. Phù hợp nhất cho I/O-intensive database workloads đòi hỏi low latency liên tục.

**❌ Tại sao các đáp án khác sai:**
- **A) General Purpose SSD (gp2)** — gp2 dựa vào "tín dụng burst": ghi liên tục thì hết tín dụng và IOPS tụt về mức baseline, nên performance không ổn định (không consistent) cho workload I/O nặng liên tục.
- **C) Throughput Optimized HDD (st1)** — HDD không phù hợp cho low latency workloads.
- **D) Cold HDD (sc1)** — Rẻ nhất, dành cho ít access — không phù hợp cho workload này.

---

### Câu 24: DR cho EC2 instances sang Region khác (multi-select)

**Tình huống:** Cần đảm bảo EC2 instances có thể launch ở Region khác khi disaster. Chọn 2 bước.

**✅ Đáp án đúng: B) Tạo AMI của instances và copy sang Region khác + D) Launch instances ở Region thứ hai từ AMI**

> **Lý do:** Tạo AMI capture toàn bộ state của EC2 instance. Copy AMI sang Region thứ hai là phương pháp DR chuẩn. Sau đó launch từ AMI trong Region đó khi cần.

**❌ Tại sao các đáp án khác sai:**
- **A) Launch instances dùng S3 API** — Không thể access AMI/snapshots qua S3 API, phải dùng EC2 API.
- **C) Enable cross-region snapshots** — EC2 instance không có tùy chọn "bật cross-region snapshots". Snapshot EBS có thể được copy sang Region khác, nhưng đó chỉ là bản sao ổ đĩa; để launch instance nhanh ở Region kia thì cách chuẩn là copy AMI.
- **E) Copy snapshots qua S3 cross-region replication** — Snapshot được lưu trong S3 do AWS quản lý, bạn không thấy bucket đó nên không thể bật S3 CRR cho snapshot.

---

### Câu 25: Multi-tier app, single AZ, thêm HA (multi-select)

**Tình huống:** Web tier và database tier trong cùng AZ, private subnets. Cần thêm HA. Chọn 2 bước.

**✅ Đáp án đúng: B) Tạo Auto Scaling group + ALB spanning multiple AZs + E) Tạo private subnets mới ở AZ khác và migrate database sang RDS Multi-AZ**

> **Lý do:** Auto Scaling group + ALB trên nhiều AZ đảm bảo HA cho web tier. Migrate database sang RDS Multi-AZ đảm bảo HA cho database tier. Cùng nhau tạo kiến trúc fully redundant.

**❌ Tại sao các đáp án khác sai:**
- **A) Public subnets cùng AZ** — Nếu cùng AZ, khi AZ fail vẫn mất cả hai subnets.
- **C) Thêm existing instances vào ASG đằng sau ALB** — Instances đang trong single AZ, cần ASG mới spanning multiple AZs.
- **D) Tạo subnets ở AZ khác + database EC2 trong 1 AZ** — Database trong single AZ không phải HA.

---

### Câu 26: Python app chạy mỗi 15 phút, ~2 phút runtime, 1.5GB memory, minimize cost

**Tình huống:** Python app phân tích real-time data, chạy mỗi 15 phút, mất ~2 phút, cần 1.5GB memory. Minimize costs.

**✅ Đáp án đúng: B) Lambda function với 1.5GB memory + EventBridge schedule mỗi 15 phút**

> **Lý do:** Lambda là cost-effective nhất vì chỉ trả tiền cho thời gian chạy (2 phút/lần, 4 lần/giờ). EventBridge có thể trigger Lambda theo schedule định kỳ 15 phút. Không cần quản lý infrastructure.

**❌ Tại sao các đáp án khác sai:**
- **A) App2Container + ECS Fargate** — Phải đóng gói app thành container, tạo cluster, task definition và cơ chế lịch chạy; nếu để task chạy liên tục thì còn trả tiền cả 13 phút idle giữa các lần. Lambda + EventBridge làm cùng việc với ít bước hơn và chỉ tính tiền cho 2 phút chạy mỗi lần.
- **C) App2Container + EC2 + CloudWatch alarm để stop** — Alarm chỉ stop được EC2, vẫn cần cơ chế khác để start lại mỗi 15 phút; thêm thời gian boot và phải quản lý OS. Phức tạp và tốn kém hơn Lambda.
- **D) EC2 + manual start/stop** — Manual intervention không tự động, overhead cao.

---

### Câu 27: RDS MySQL downtime 3 phút khi failover, minimize downtime khi scale

**Tình huống:** Web app bị downtime ~3 phút mỗi khi failover RDS MySQL. Cần giảm downtime với minimal overhead.

**✅ Đáp án đúng: D) Cấu hình Amazon RDS Proxy và cập nhật app kết nối qua proxy endpoint**

> **Lý do:** Phần lớn downtime khi failover đến từ việc app phải chờ DNS của endpoint RDS trỏ sang instance mới và phải mở lại kết nối. RDS Proxy đứng giữa app và database, giữ sẵn connection pool; khi failover, app vẫn nối vào proxy endpoint, còn proxy tự chuyển sang instance mới. App không phải chờ DNS và ít bị rớt kết nối, nên downtime giảm mạnh (AWS công bố thời gian failover giảm tới khoảng 66%). Chỉ cần đổi endpoint trong app, overhead rất thấp.

**❌ Tại sao các đáp án khác sai:**
- **A) Thêm Read Replicas** — Read replicas giúp scale reads, không giảm downtime khi failover.
- **B) Secondary RDS cluster cùng Region, đổi endpoint thủ công** — Quản lý phức tạp và manual, có thể có inconsistency.
- **C) ElastiCache for Redis** — ElastiCache là in-memory cache, không giải quyết vấn đề database failover.

---

### Câu 28: Multi-Region expansion với Aurora, HA tối đa

**Tình huống:** Multinational org muốn launch services ở Region mới, dùng Aurora, cần maximum HA minimal interruption.

**✅ Đáp án đúng: D) Application layer ở Region mới + Aurora Global Database + Route 53 failover routing + manual failover khi cần**

> **Lý do:** Aurora Global Database hỗ trợ cross-region replication với RPO ~1 giây và RTO < 1 phút. Route 53 health checks + failover routing tự động chuyển traffic. Hỗ trợ cả managed planned failover và manual unplanned failover.

**❌ Tại sao các đáp án khác sai:**
- **A) Mở rộng ASG sang Region mới** — ASG chỉ hoạt động trong một Region, không thể span qua Region.
- **B) Aurora MySQL Read Replica + promote khi fail** — Promote replica không nhanh bằng Aurora Global Database; có thể gây gián đoạn.
- **C) Aurora MySQL mới + AWS DMS replication** — DMS dành cho migration, không phải HA/DR scenario tốc độ cao.

---

### Câu 29: Concurrent writes từ nhiều EC2 lên shared block storage, Nitro-based, cùng AZ

**Tình huống:** Cần concurrent writes từ nhiều EC2 (Nitro-based, cùng AZ) lên shared block storage.

**✅ Đáp án đúng: C) Provisioned IOPS SSD (io2) EBS volumes với Amazon EBS Multi-Attach**

> **Lý do:** EBS Multi-Attach cho phép gắn một volume vào nhiều EC2 instances trong cùng AZ. Chỉ hỗ trợ io1 và io2 volumes. io2 lý tưởng cho I/O-intensive workloads với high performance.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon EFS với NFSv4.1** — EFS là file storage (chia sẻ qua NFS), không phải block storage như đề yêu cầu.
- **B) Amazon S3 + Transfer Acceleration** — S3 là object storage, không phải block storage.
- **D) gp2 EBS với Multi-Attach** — Multi-Attach không hỗ trợ gp2 volumes.

---

### Câu 30: Serverless app với nhiều DynamoDB tables, cần consistent performance

**Tình huống:** Serverless app cần interact với nhiều DynamoDB tables. Cần operational efficiency cao nhất.

**✅ Đáp án đúng: D) AWS AppSync với multiple data sources và resolvers**

> **Lý do:** AppSync dùng GraphQL để truy cập nhiều data sources (DynamoDB tables) trong một query, được managed và hỗ trợ real-time/offline access — lý tưởng cho serverless applications.

**❌ Tại sao các đáp án khác sai:**
- **A) Lambda + Step Functions** — Phức tạp hơn và có thêm latency cho multi-table queries.
- **B) S3 với Lambda triggers** — Không phù hợp để query DynamoDB tables.
- **C) AWS Glue + DynamoDB connector** — Glue dành cho ETL, không phải real-time data retrieval.

---

### Câu 31: EKS cluster scaling theo traffic fluctuation (multi-select)

**Tình huống:** EKS cluster cần scale up/down theo traffic patterns với minimal operational overhead. Chọn 2.

**✅ Đáp án đúng: B) Kubernetes Metrics Server để enable HPA + C) Kubernetes Cluster Autoscaler để manage số lượng nodes**

> **Lý do:** Metrics Server cung cấp resource metrics (CPU, memory) cho Horizontal Pod Autoscaler (HPA) để scale pods. Cluster Autoscaler tự động thêm/bớt nodes khi pods không có đủ resources hoặc nodes underutilized.

**❌ Tại sao các đáp án khác sai:**
- **A) Vertical Pod Autoscaler** — VPA điều chỉnh resources của pods, không scale số lượng pods/nodes.
- **D) Amazon SQS + EKS** — SQS là message queue, không trực tiếp hỗ trợ autoscaling EKS.
- **E) AWS X-Ray** — X-Ray là tracing/observability, không liên quan đến autoscaling.

---

### Câu 32: RDS encrypted backups, database hiện chưa encrypt

**Tình huống:** Production RDS MySQL với daily backups không được mã hóa. Cần enable encryption cho tương lai.

**✅ Đáp án đúng: C) Tạo snapshot, copy sang encrypted snapshot, restore database từ encrypted snapshot**

> **Lý do:** Không thể bật encryption cho existing RDS instance. Cách duy nhất là: 1) Tạo snapshot, 2) Copy snapshot với encryption enabled, 3) Restore từ encrypted snapshot tạo ra new DB instance có encryption. Từ đó mọi backup đều được mã hóa.

**❌ Tại sao các đáp án khác sai:**
- **D) Bật encrypted read replica rồi promote** — Không thể tạo encrypted read replica từ unencrypted master.
- **B) Toggle Enable encryption trong config** — Không thể bật encryption cho existing database.
- **A) Enable S3 bucket encryption** — Không có quyền truy cập S3 bucket lưu snapshots RDS.

---

### Câu 33: Month-end reports làm CPU 100%, cần handle workload

**Tình huống:** Financial app bị CPU 100% khi chạy month-end reports vào ngày và giờ cố định mỗi tháng.

**✅ Đáp án đúng: C) Cấu hình EC2 Auto Scaling scheduled scaling policy theo lịch tháng**

> **Lý do:** Vì biết chính xác thời điểm tải cao (ngày/giờ cố định mỗi tháng), scheduled scaling cho phép scale up trước khi event xảy ra, đảm bảo instances sẵn sàng trước khi reports chạy.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFront phía trước ALB** — CloudFront giúp cache static content, không giải quyết CPU compute.
- **B) Simple scaling policy theo CPU** — Simple scaling chỉ phản ứng sau khi CPU đã vượt ngưỡng alarm, rồi mới launch instance (mất vài phút để boot), nên report đã bị chậm trong lúc chờ. Thời điểm tải cao đã biết trước thì scale sẵn bằng scheduled scaling tốt hơn.
- **D) ElastiCache** — ElastiCache là database cache, không thay thế EC2 compute.

---

### Câu 34: HPC app, EC2 cần low latency, high throughput giữa các instances

**Tình huống:** HPC application cần tất cả EC2 instances giao tiếp với nhau với low latency và high throughput.

**✅ Đáp án đúng: A) Launch EC2 instances trong cluster placement group, một AZ**

> **Lý do:** Cluster placement group đặt instances gần nhau trong cùng AZ, cho phép low-latency, high-throughput network performance cần thiết cho HPC workloads tightly-coupled.

**❌ Tại sao các đáp án khác sai:**
- **B) Spread placement group** — Spread trải instances ra distinct hardware để reduce correlated failures, không tối ưu network performance.
- **C) ASG trong 2 Regions + NLB** — ELB không thể span cross-region; cách này không giảm network latency.
- **D) ASG spanning multiple AZs** — Multiple AZs tăng latency, không giảm.

---

### Câu 35: Monitoring swap space trên EC2, không phải CloudWatch standard metric

**Tình huống:** EC2 instances nghi ngờ thiếu swap space. Cần monitoring để xác định.

**✅ Đáp án đúng: C) Cài CloudWatch agent, chạy script theo schedule, monitor SwapUtilization metrics**

> **Lý do:** CloudWatch agent cho phép thu thập system metrics và log files. SwapUtilization không phải là standard metric của CloudWatch — phải cài agent và cấu hình để gửi custom metrics này.

**❌ Tại sao các đáp án khác sai:**
- **D) Enable detailed monitoring + tạo SwapUtilization custom metric trong console** — Không tạo custom metrics trong console; phải cấu hình instances gửi metrics lên.
- **A) CloudWatch SwapUsage metric dimension trong EC2 metrics** — Không có SwapUsage trong EC2 metrics mặc định; phải là custom metric.
- **B) EC2 metadata** — Performance data không được lưu trong EC2 metadata.

---

### Câu 36: CPU 40% target tracking, nhiều AZs

**Tình huống:** App chạy tốt nhất khi CPU utilization ~40%. Cần duy trì hiệu suất này.

**✅ Đáp án đúng: B) Dùng target tracking policy để dynamically scale Auto Scaling group**

> **Lý do:** Target tracking scaling policy cho phép set metric target (CPU 40%) và ASG tự động thêm/bớt instances để giữ metric ở target value đó. Đây là cách chính xác nhất để duy trì CPU target.

**❌ Tại sao các đáp án khác sai:**
- **A) Simple scaling policy** — Simple scaling thêm instances khi đạt threshold, không maintain target liên tục.
- **C) Lambda update desired capacity** — Có thể làm nhưng không tự động như target tracking.
- **D) Scheduled scaling** — Dùng cho known time patterns, không dynamic theo load.

---

### Câu 37: CPU 40% target, fleet EC2, Auto Scaling Group (câu tương tự)

**Tình huống:** Web app fleet EC2 trong ASG, muốn giữ CPU fleet ở 40%.

**✅ Đáp án đúng: B) Dùng target tracking policy giữ aggregate CPU utilization ở 40%**

> **Lý do:** Target tracking policy với CPU target 40% là cách đơn giản và hiệu quả nhất để duy trì CPU ở mức mong muốn — ASG tự tính toán scaling adjustments.

**❌ Tại sao các đáp án khác sai:**
- **A) Simple scaling policy — launch khi CPU đạt 40%** — Simple scaling sẽ launch instances khi CPU đạt 40%, không phải duy trì ở 40%.
- **C) Step scaling + PercentChangeInCapacity** — Step scaling chỉ tăng/giảm theo bậc khi alarm vượt các ngưỡng bạn tự định nghĩa; nó không tự giữ CPU bám quanh 40% như target tracking, và phải tự cấu hình alarm, các bậc, nên nhiều công hơn.
- **D) Custom CloudWatch alarm + SNS** — Không cần custom alarm; ASG tích hợp sẵn với CloudWatch metrics.

---

## AWS Storage

### Điểm cần nhớ

> **Bức tranh chung:** AWS có 3 kiểu lưu trữ chính: **object** (S3: lưu file qua API, không giới hạn dung lượng), **file** (EFS, FSx: ổ chia sẻ mount được như thư mục mạng) và **block** (EBS, Instance Store: ổ đĩa gắn vào một máy). Câu hỏi storage thường hỏi: chọn đúng kiểu, chọn đúng **storage class** theo tần suất truy cập, và cách **mã hóa / phân quyền**.

#### Nhóm A: S3 storage class, lifecycle, replication

**Các storage class hay gặp**
- **S3 Standard:** truy cập thường xuyên.
- **S3 Standard-IA (Infrequent Access):** ít truy cập nhưng khi cần thì **lấy ngay** (mili giây). Tiền lưu rẻ hơn Standard, nhưng mất phí mỗi lần đọc; tính tối thiểu 30 ngày.
- **S3 Glacier Deep Archive:** **rẻ nhất**, lấy dữ liệu ra mất hàng giờ; hợp lưu trữ **compliance nhiều năm** mà gần như không đọc; tính tối thiểu 180 ngày.

**S3 Lifecycle policy**
- **Hiểu đơn giản:** Luật tự động: "sau N ngày thì chuyển object sang class rẻ hơn" hoặc "sau N ngày thì xóa (expire)".
- **⚠️ Bẫy:** Lifecycle chỉ chuyển "xuống" theo thứ tự cố định: không chuyển từ Intelligent-Tiering sang Standard-IA được, và không chuyển sang Reduced Redundancy được. **Expire = xóa**, nên sai khi đề bắt giữ dữ liệu 7 năm.
- **⚠️ Khác EFS lifecycle:** EFS cũng có lifecycle sang lớp IA, nhưng chỉ cho chọn vài mốc cố định tính theo ngày kể từ lần truy cập cuối, không có mốc "sau 2 năm".

**S3 Cross-Region Replication (CRR)**
- **Hiểu đơn giản:** S3 tự copy object mới sang một bucket ở **Region khác** (cho DR, cho user ở xa).
- **Điều kiện bắt buộc:** **versioning bật ở CẢ bucket nguồn VÀ bucket đích** (kèm IAM role cho S3 thực hiện copy).
- **⚠️ Bẫy:** **CORS** là cơ chế cho trình duyệt gọi tài nguyên khác domain, không liên quan gì đến replication.

**S3 static website hosting**
- **Hiểu đơn giản:** Website chỉ gồm HTML/CSS/JavaScript chạy phía trình duyệt + ảnh → host thẳng trên S3, không cần server, trả tiền theo storage và request → **rẻ nhất**.
- **⚠️ Bẫy:** EC2, Fargate, ALB + Lambda đều chạy được nhưng thừa và đắt hơn cho nội dung tĩnh.

#### Nhóm B: Mã hóa và quyền truy cập

**SSE-S3 vs SSE-KMS vs SSE-C (mã hóa phía server của S3)**
- **SSE-S3:** S3 tự lo key hoàn toàn. Tiện nhất nhưng bạn **không kiểm soát** được ai dùng key.
- **SSE-KMS:** Key nằm trong **AWS KMS**. Bạn không phải tự giữ hay tự rotate key (AWS lo, có thể bật rotation tự động), nhưng **kiểm soát được ai dùng key qua key policy**, và mỗi lần dùng key đều được ghi vào CloudTrail.
- **SSE-C:** Bạn tự giữ key và gửi kèm mỗi request → phải **tự quản lý** key.
- **Mẹo nhớ:** "Không muốn quản lý/rotate key" + "muốn kiểm soát ai truy cập key" → **SSE-KMS**.

**Lake Formation tag-based access control (LF-TBAC)**
- **Hiểu đơn giản:** **Lake Formation** là dịch vụ quản lý quyền cho data lake trên S3 (cấp quyền tới mức database, table, column). **LF-TBAC**: gắn tag (LF-Tag) lên dữ liệu, ví dụ `team=marketing`, rồi cấp quyền theo tag, kể cả **cho account khác**.
- **Lợi ích:** Thêm bảng mới chỉ cần gắn tag là người có quyền theo tag tự thấy, không phải grant lại từng bảng, từng account.
- **⚠️ Bẫy:** Copy dữ liệu sang account chung hoặc chạy lệnh grant thủ công ở từng account → nhiều công; DataSync chỉ chuyển dữ liệu, không cấp quyền.

#### Nhóm C: Storage hiệu năng cao và file dùng chung

**Instance Store**
- **Hiểu đơn giản:** Ổ đĩa **gắn vật lý** trên chính máy chủ chạy EC2: IOPS rất cao, latency rất thấp, giá đã nằm trong giá instance.
- **⚠️ Nhược điểm:** Dữ liệu **mất khi stop/terminate** (ephemeral).
- **Chọn khi đề có:** "IOPS cực cao" + dữ liệu **đã được replicate ở tầng ứng dụng** (cluster tự sao chép) hoặc chỉ là dữ liệu tạm.

**Amazon FSx for Lustre**
- **Hiểu đơn giản:** File system hiệu năng rất cao cho **HPC / ML**, latency thấp, throughput lớn.
- **Cách hoạt động với S3:** Liên kết FSx for Lustre với một S3 bucket: object trong S3 hiện ra như file, được nạp khi đọc, kết quả ghi lại được về S3. Các máy HPC **mount FSx** để đọc ghi.
- **Pattern hay gặp:** Snowball Edge → import vào **S3** → FSx for Lustre liên kết với bucket → HPC cluster mount FSx.

**Amazon EFS**
- **Hiểu đơn giản:** Ổ mạng dùng chung (NFS) do AWS quản lý: nhiều EC2, container, Lambda **mount cùng lúc và đọc ghi đồng thời**; dung lượng tự co giãn.
- **Chọn khi đề có:** "shared file storage", "concurrent access", "Fargate cần lưu file dùng chung".
- **⚠️ Bẫy với Fargate:** EBS gắn được vào task Fargate (qua ECS) nhưng mỗi volume chỉ thuộc **1 task**, không chia sẻ được; FSx for Lustre không dùng được với Fargate; S3 không mount như file system. → File dùng chung cho Fargate = **EFS**.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| File cũ ít truy cập nhưng cần lấy ngay khi cần | Lifecycle → S3 Standard-IA |
| Giữ nhiều năm cho compliance, hiếm khi đọc, rẻ nhất | Lifecycle → S3 Glacier Deep Archive |
| Replicate bucket sang Region khác | CRR + versioning ở **cả 2** bucket |
| Website HTML/CSS/JS/ảnh, rẻ nhất | S3 static website hosting |
| Mã hóa at rest, không tự quản lý key, nhưng kiểm soát ai dùng key | SSE-KMS |
| Data lake nhiều account, cấp quyền có chọn lọc | Lake Formation tag-based access control |
| IOPS cực cao, dữ liệu đã replicate trong cluster | Instance Store |
| HPC cần latency thấp, dữ liệu nằm trên S3 | FSx for Lustre liên kết S3 |
| Fargate cần file dùng chung, truy cập đồng thời | Amazon EFS |

---

### Câu 38: Upload/download files, files >2 năm ít access, cần scale và HA/durability

**Tình huống:** App cho phép upload/download files. Files cũ hơn 2 năm ít được access hơn. Cần scale không giới hạn, HA và durability cao.

**✅ Đáp án đúng: A) S3 với lifecycle policy chuyển objects >2 năm sang S3 Standard-IA**

> **Lý do:** S3 tự scale không giới hạn với HA và durability 99.999999999%. S3 Standard-IA phù hợp cho data ít access nhưng cần rapid access khi cần, rẻ hơn Standard. Lifecycle policy tự động quản lý transition.

**❌ Tại sao các đáp án khác sai:**
- **B) EFS với lifecycle policy sang EFS IA** — EFS lifecycle chỉ cho chọn vài mốc cố định tính theo ngày kể từ lần truy cập cuối (mốc dài nhất vẫn ngắn hơn 2 năm), nên không đặt được quy tắc "sau 2 năm". Ngoài ra EFS đắt hơn S3 cho kho file upload/download.
- **C) EBS + snapshots để archive data >2 năm** — Không thể xác định tuổi data trong EBS và archive theo cách này.
- **D) EBS + lifecycle policy sang S3 Glacier** — Không thể archive từ EBS sang Glacier qua lifecycle policy.

---

### Câu 39: S3 cross-region replication, source bucket đã có versioning

**Tình huống:** Data sẽ upload vào versioning-enabled S3 bucket ở us-west-1. Cần replicate sang Region khác cho DR.

**✅ Đáp án đúng: C) Tạo S3 bucket với versioning ở Region khác và cấu hình cross-Region replication**

> **Lý do:** Cross-Region Replication yêu cầu versioning được bật ở CẢ hai buckets — source VÀ destination. Source đã có versioning, nên destination cũng phải enable versioning.

**❌ Tại sao các đáp án khác sai:**
- **A) Destination bucket không có versioning** — Destination bucket cũng phải có versioning để CRR hoạt động.
- **B và D) Cross-origin resource sharing (CORS)** — CORS là cơ chế web security, không liên quan đến S3 replication.

---

### Câu 40: Data health access thường xuyên 90 ngày, sau đó giữ 7 năm cho compliance (hiếm access)

**Tình huống:** Health data cần access thường xuyên trong 90 ngày đầu, sau đó giữ 7 năm cho compliance (hiếm access).

**✅ Đáp án đúng: A) Lưu STANDARD 90 ngày rồi transition sang DEEP_ARCHIVE**

> **Lý do:** STANDARD cho frequent access (90 ngày đầu). S3 Glacier Deep Archive là rẻ nhất và phù hợp cho data hiếm khi access nhưng cần giữ lâu dài cho compliance. Lifecycle policy tự động transition.

**❌ Tại sao các đáp án khác sai:**
- **B) INTELLIGENT_TIERING sang STANDARD_IA** — Không thể transition từ INTELLIGENT_TIERING sang STANDARD_IA.
- **C) STANDARD rồi expire data** — Không thể expire vì cần giữ data 7 năm cho compliance.
- **D) STANDARD sang REDUCED_REDUNDANCY** — Không thể transition sang REDUCED_REDUNDANCY từ bất kỳ class nào.

---

### Câu 41: S3 cho documents, encrypted at rest, không muốn manage/rotate keys, muốn control access

**Tình huống:** Documents lưu trong S3 phải mã hóa at rest. Không muốn quản lý/rotate keys, nhưng muốn kiểm soát ai được access keys.

**✅ Đáp án đúng: D) Server-Side Encryption với AWS KMS-Managed Keys (SSE-KMS)**

> **Lý do:** Đề có 2 yêu cầu: (1) không muốn tự quản lý/rotate key, (2) vẫn muốn kiểm soát ai được dùng key. Với SSE-KMS, key nằm trong AWS KMS: KMS lo lưu trữ, tạo data key và có thể rotate tự động (đáp ứng 1); còn bạn quyết định ai được dùng key qua **key policy** của KMS key, và mọi lần dùng key đều được ghi vào CloudTrail (đáp ứng 2).

**❌ Tại sao các đáp án khác sai:**
- **A) Keys lưu trong S3 bucket** — Không thể lưu encryption keys trong S3 bucket.
- **B) SSE-C (Customer-Provided Keys)** — Với SSE-C, customer phải tự quản lý và cung cấp keys — không muốn quản lý.
- **C) SSE-S3 (S3-Managed Keys)** — AWS quản lý hoàn toàn, không có cách kiểm soát access to keys.

---

### Câu 42: Lake Formation multi-account, marketing team cần access selective data

**Tình huống:** Media company có data lake (AWS Lake Formation) trên nhiều accounts. Marketing team cần access selective data từ nhiều accounts.

**✅ Đáp án đúng: D) Dùng Lake Formation tag-based access control để grant cross-account permissions**

> **Lý do:** Lake Formation tag-based access control (LF-TBAC) cho phép quản lý permissions qua tags và grant cross-account access — đây là cách có ít operational overhead nhất vì không cần replicate data hay execute commands trên từng account.

**❌ Tại sao các đáp án khác sai:**
- **A) Replicate data sang shared account** — Tốn storage và operational overhead cao.
- **B) Grant command trên mỗi account** — Phải thực hiện thủ công trên mỗi account, overhead cao khi có nhiều accounts.
- **C) AWS DataSync** — DataSync dùng để transfer data, không phải grant permissions.

---

### Câu 43: Hosting website static HTML/CSS/JS/images, cost-effective nhất

**Tình huống:** Development team cần host website chứa HTML, CSS, client-side JavaScript, images.

**✅ Đáp án đúng: D) Tạo Amazon S3 bucket và host website ở đó**

> **Lý do:** S3 static website hosting là giải pháp rẻ nhất cho static content. Không cần server, trả tiền theo storage và requests. Perfect cho HTML/CSS/JS/images.

**❌ Tại sao các đáp án khác sai:**
- **A) Launch EC2 instance** — Đắt hơn nhiều so với S3 hosting.
- **B) Docker container trên Fargate** — Overkill cho static website, đắt hơn.
- **C) ALB với Lambda target** — Đắt hơn và không cần thiết cho static content.

---

### Câu 44: HPC app cần 135,000 IOPS, storage replicated across cluster

**Tình huống:** HPC app cần 135,000 IOPS. Storage layer được replicated qua tất cả instances trong cluster.

**✅ Đáp án đúng: B) Dùng Amazon Instance Store**

> **Lý do:** Instance Store cung cấp IOPS cực cao và latency thấp. Chi phí đã được tính trong instance charges (không tốn thêm). Vì data được replicated qua cluster, việc mất instance store khi terminate không phải vấn đề.

**❌ Tại sao các đáp án khác sai:**
- **A) EBS Provisioned IOPS với 135,000 IOPS** — Đắt hơn Instance Store vì phải trả riêng cho EBS; không cần thiết khi có replication.
- **C) S3 với byte-range fetch** — S3 là object storage, không cung cấp block-level IOPS.
- **D) Enhanced networking + EBS HDD Throughput Optimized** — HDD không phù hợp cho IOPS cao.

---

### Câu 45: HPC data từ Snowball Edge, cần low latency và high throughput cho HPC cluster

**Tình huống:** 250TB data trên Snowball Edge Storage Optimized devices. HPC cluster cần consistent low latency và high-throughput access.

**✅ Đáp án đúng: B) S3 bucket + FSx for Lustre tích hợp với S3 + truy cập từ HPC cluster**

> **Lý do:** FSx for Lustre được thiết kế cho HPC workloads: latency thấp, throughput rất cao, ổn định. Luồng đi: Snowball Edge import dữ liệu vào **S3** → tạo FSx for Lustre **liên kết với bucket S3** đó (object S3 hiện ra như file) → HPC cluster **mount FSx for Lustre** để đọc ghi. Đáp ứng đủ yêu cầu low latency + high throughput.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + Storage Gateway File Gateway** — File Gateway là hybrid storage cho on-premises truy cập S3 qua NFS/SMB, không phải file system hiệu năng cao cho HPC.
- **C) EFS + S3** — EFS là file system dùng chung đa năng, latency và throughput không bằng FSx for Lustre, và không có liên kết sẵn với S3 như Lustre, nên không phải lựa chọn tối ưu cho HPC.
- **D) Import data trực tiếp vào FSx for Lustre** — Snowball Edge import job chỉ đưa dữ liệu vào Amazon S3, không đổ thẳng vào FSx for Lustre được. Phải đi qua S3 rồi liên kết FSx for Lustre với bucket.

---

### Câu 46: Fargate analytics app cần shared file storage, concurrent access

**Tình huống:** Analytics app trên Fargate cần storage cho phép concurrent access đến files với high performance.

**✅ Đáp án đúng: A) Tạo Amazon EFS file share + IAM role cho Fargate communicate với EFS**

> **Lý do:** EFS cung cấp shared file system với concurrent access và high performance. Fargate hỗ trợ EFS. Dùng IAM role để kiểm soát quyền truy cập.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 bucket** — S3 là object storage, đọc ghi qua API (REST), không mount được như một file system để nhiều task cùng mở, sửa file như ổ đĩa.
- **C) EBS volume** — ECS cho phép gắn EBS vào task Fargate, nhưng mỗi volume chỉ gắn vào **một task**, không chia sẻ được giữa nhiều task, nên không đáp ứng concurrent access.
- **D) FSx for Lustre** — Fargate không hỗ trợ kết nối đến FSx for Lustre.

---

## AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** "Decouple" nghĩa là tách hai thành phần để bên này không phải đứng chờ bên kia. Cách phổ biến nhất là đặt một **hàng đợi (queue)** ở giữa: bên gửi bỏ việc vào rồi làm tiếp, bên nhận xử lý theo tốc độ của mình.

**Amazon SQS**
- **Hiểu đơn giản:** Hàng đợi message managed. Producer bỏ message vào queue; consumer tự **kéo (poll)** message ra xử lý khi rảnh, xong thì xóa. Message chưa xử lý thì nằm chờ trong queue, không mất.
- **Ví von:** Như quầy nhận order ở quán cà phê: thu ngân ghi phiếu rồi phục vụ khách tiếp, quầy pha chế làm theo tốc độ của mình. Đông khách thì phiếu xếp hàng dài hơn, không ai phải đứng chờ ở quầy thu ngân.
- **Chọn khi đề có:** "decouple", "scale independently", "hai service xử lý tốc độ khác nhau", "một API call chạy lâu làm chậm cả hệ thống" (đẩy việc chậm vào queue, trả lời ngay, xử lý async).
- **Mẹo nhớ:** Mỗi bên scale riêng: queue dài ra thì thêm consumer, producer không bị ảnh hưởng.

**Amazon SNS**
- **Hiểu đơn giản:** Pub/sub: gửi 1 message tới topic, SNS **đẩy (push) ngay** tới mọi subscriber (email, SMS, Lambda, SQS, HTTP...). Dùng để thông báo, fan-out 1 → nhiều.
- **⚠️ Khác SQS:** SNS đẩy ngay, không giữ message chờ consumer "sẵn sàng thì lấy". Consumer chậm cần buffer → dùng SQS (hoặc SNS → SQS).

**Amazon Data Firehose (trước đây là Kinesis Data Firehose)**
- **Hiểu đơn giản:** Đường ống **đổ dữ liệu streaming vào nơi lưu trữ/phân tích** (S3, Redshift, OpenSearch...).
- **⚠️ Bẫy:** Không phải queue để service này giao việc cho service khác xử lý.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Endpoint chạy lâu làm chậm API, xử lý bất đồng bộ | SQS + worker riêng |
| Hai microservice tốc độ khác nhau, scale độc lập, consumer kéo khi sẵn sàng | SQS |
| Gửi thông báo tới nhiều subscriber cùng lúc | SNS |
| Đổ dữ liệu streaming vào S3/Redshift | Data Firehose |

---

### Câu 47: REST API với long-running endpoint gây latency

**Tình huống:** Một endpoint trong REST API mất rất lâu để complete, gây latency cho toàn hệ thống.

**✅ Đáp án đúng: B) Tạo Amazon SQS queue và decouple long-running API calls**

> **Lý do:** SQS cho phép offload và decouple long-running requests, xử lý asynchronously bởi EC2 instances riêng. Khi request đến, thêm vào queue và return ngay — giảm latency cho các request khác.

**❌ Tại sao các đáp án khác sai:**
- **A) Đổi EC2 instance có enhanced networking** — Network latency không phải vấn đề; vấn đề là API call mất lâu.
- **C) Tăng ALB idle timeout** — Connection không bị ngắt; vấn đề là thời gian xử lý lâu.
- **D) Đổi sang NLB + SSL/TLS termination** — SSL termination không liên quan đến API call latency.

---

### Câu 48: Hai microservices ECS, cần decouple và scale independently

**Tình huống:** Hai microservices trên ECS, phần 2 chạy lâu hơn phần 1. Cần integrate và cho phép scale độc lập.

**✅ Đáp án đúng: D) Microservice 1 gửi data vào SQS queue, microservice 2 process messages từ queue**

> **Lý do:** SQS là giải pháp lý tưởng để decouple microservices với tốc độ xử lý khác nhau. Microservice 1 thêm messages vào queue (không cần chờ MS2). Microservice 2 pull và xử lý khi sẵn sàng. Mỗi service scale độc lập dựa trên load của riêng mình.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + S3 event notifications** — S3 là kho lưu file, không phải hàng đợi: phải ghi data thành object rồi dựa vào event notification để báo cho microservice 2, thêm bước và thêm chi phí, trong khi không có cơ chế giữ message chờ tới khi xử lý xong như SQS. Dùng thẳng SQS đơn giản và đúng mục đích hơn.
- **B) SNS topic** — SNS push notifications đến subscribers ngay lập tức — microservice 2 cần pick up messages khi ready (pull-based), không phải push.
- **C) Kinesis Data Firehose** — Firehose gửi data trực tiếp đến destinations (S3, Redshift), không phải message queue.

---

## AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** Có hai kiểu câu: (1) **chuyển hẳn** thứ gì đó lên AWS (database → DMS; file qua mạng → DataSync; dữ liệu khổng lồ offline → Snow Family), (2) **dùng lâu dài kiểu lai (hybrid)**: on-premises vẫn chạy nhưng dữ liệu nằm trên AWS (Storage Gateway), hoặc đối tác vẫn gửi file qua FTP/SFTP nhưng file vào thẳng S3 (Transfer Family).

**AWS DMS (Database Migration Service)**
- **Hiểu đơn giản:** Chép dữ liệu từ database nguồn sang database đích trên AWS, có thể vừa chép vừa đồng bộ thay đổi liên tục để downtime thấp.
- **Mẹo nhớ:** Cùng engine (MySQL → RDS MySQL) thì **không cần SCT**. Khác engine (ví dụ Oracle → PostgreSQL) mới cần **SCT (Schema Conversion Tool)** để chuyển đổi schema.
- **Pattern:** MySQL on-premises cần HA + failover tự động → DMS sang **RDS MySQL Multi-AZ**.

**AWS Transfer Family**
- **Hiểu đơn giản:** Server **SFTP / FTPS / FTP** do AWS quản lý, file upload vào được lưu thẳng vào **S3 hoặc EFS**. Đối tác/client cũ vẫn dùng công cụ FTP quen thuộc, không phải đổi gì.
- **Pattern hay gặp:** Transfer Family → S3 → **S3 event notification** → Lambda xử lý ngay khi file tới, xử lý xong thì xóa file (mỗi file phải xử lý xong trong 15 phút, giới hạn của Lambda).

**AWS Storage Gateway**
- **Hiểu đơn giản:** Dịch vụ **hybrid**: máy on-premises thấy nó như một ổ mạng/ổ đĩa bình thường, nhưng dữ liệu thật nằm trên AWS (S3), và phần dữ liệu hay dùng được **cache tại chỗ** cho nhanh.
- **Chọn khi đề có:** "on-premises hết dung lượng", "offload lên AWS nhưng app on-prem vẫn cần truy cập", "data thay đổi thường xuyên".
- **Audit:** Ghép với **CloudTrail** để ghi lại các thao tác API.

**Các công cụ hay bị nhầm**
- **DataSync:** công cụ **copy/đồng bộ** dữ liệu qua mạng (một lần hoặc theo lịch). Copy xong là xong, không phải ổ dùng chung lâu dài cho app on-prem.
- **Snowcone / Snowball:** **thiết bị vật lý** chở dữ liệu offline khi mạng quá chậm hoặc dữ liệu quá lớn. Không cho truy cập dữ liệu liên tục.
- **S3 Transfer Acceleration:** chỉ **tăng tốc upload** lên S3 qua internet.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| MySQL on-prem → AWS, HA, failover tự động | DMS → RDS MySQL Multi-AZ (không cần SCT) |
| Đối tác gửi file qua SFTP/FTP, xử lý ngay khi tới | Transfer Family → S3 → event → Lambda |
| On-prem hết chỗ, vẫn cần truy cập dữ liệu, data thay đổi thường xuyên | Storage Gateway (+ CloudTrail để audit) |
| Copy dữ liệu một lần / theo lịch qua mạng | DataSync |
| Dữ liệu rất lớn, mạng chậm, chở offline | Snow Family |

---

### Câu 49: MySQL on-premises sang AWS, cần HA và automatic failover

**Tình huống:** MySQL on-premises cần migrate sang AWS với HA và automatic failover theo AZ.

**✅ Đáp án đúng: A) Dùng AWS DMS migrate trực tiếp sang Amazon RDS MySQL Multi-AZ**

> **Lý do:** DMS migrate online không cần schema conversion (MySQL -> MySQL). RDS Multi-AZ tự động handle failover giữa AZs.

*(Xem chi tiết ở phần AWS Database - Câu 4)*

---

### Câu 50: Healthcare SFTP file processing, process ngay khi arrive, delete sau khi process

**Tình huống:** Healthcare company nhận hàng nghìn encrypted files qua FTP mỗi ngày. Cần process ngay khi file arrive, xóa sau khi process, mỗi file mất ~10 phút.

**✅ Đáp án đúng: D) AWS Transfer Family SFTP server -> S3 Standard + Lambda function + S3 event notification để trigger Lambda**

> **Lý do:** Transfer Family cung cấp managed SFTP (minimal changes cho FTP clients). S3 Standard cho reliability. S3 event notification trigger Lambda ngay khi file arrive. Lambda process và delete file; mỗi file mất ~10 phút, vẫn nằm trong giới hạn 15 phút của Lambda. Fully serverless, operational efficient.

**❌ Tại sao các đáp án khác sai:**
- **A) Transfer Family + S3 Glacier + EC2** — S3 Glacier dùng cho archival, không phải active processing; EC2 phải manage.
- **B) Transfer Family + S3 + EC2 Auto Scaling + Lambda** — Phức tạp và tốn kém hơn cần thiết; không cần EC2 khi Lambda đủ.
- **C) EC2 SFTP server + AWS Batch + EventBridge 2 lần/ngày** — Không xử lý ngay khi files arrive; EventBridge schedule chỉ chạy 2 lần/ngày.

---

### Câu 51: On-premises storage đầy, cần offload lên AWS, data thay đổi thường xuyên, cần audit

**Tình huống:** On-premises storage đầy, cần offload lên AWS. Data thay đổi thường xuyên và phải được audit.

**✅ Đáp án đúng: D) AWS Storage Gateway để move data sang S3 + AWS CloudTrail để log management events**

> **Lý do:** Storage Gateway là hybrid cloud storage service cung cấp on-premises access đến cloud storage — phù hợp cho data thay đổi thường xuyên cần seamless access. CloudTrail log mọi management events để đáp ứng audit requirements.

**❌ Tại sao các đáp án khác sai:**
- **A) DataSync + CloudTrail** — DataSync chỉ copy dữ liệu sang AWS (một lần hoặc theo lịch); sau khi offload, app on-premises không có ổ dùng chung kèm cache để tiếp tục truy cập dữ liệu đang thay đổi thường xuyên. Đó là việc của Storage Gateway.
- **B) Snowcone** — Snowcone là thiết bị vật lý chở dữ liệu offline một lần; không phù hợp với dữ liệu thay đổi liên tục và không cho on-premises truy cập dữ liệu sau khi đã chuyển đi.
- **C) S3 Transfer Acceleration** — Chỉ tăng tốc upload lên S3 qua internet; không cho app on-premises truy cập dữ liệu như ổ đĩa cục bộ, không giải quyết bài toán offload lâu dài.

---

## AWS Management & Governance

### Điểm cần nhớ

> **Bức tranh chung:** Khi công ty có **nhiều AWS account**, họ gom lại trong **AWS Organizations** để quản lý tập trung: đặt luật chung (SCP), quản lý chi phí (Budgets, Cost Explorer), và cung cấp sẵn các "sản phẩm" đã duyệt cho người dùng tự lấy (Service Catalog). Đề hay hỏi "cách đơn giản nhất / least operational overhead" → chọn thứ **áp một lần ở trung tâm** thay vì làm ở từng account.

**SCP (Service Control Policy)**
- **Hiểu đơn giản:** "Luật trần" áp cho cả account trong Organizations. SCP **không cấp quyền**, chỉ đặt **giới hạn tối đa**: kể cả admin trong account con cũng không vượt qua được.
- **Cách hoạt động:** Gắn SCP ở **root** → áp cho mọi account; gắn ở một **OU** → áp cho nhóm account trong OU đó. (SCP không áp lên management account.)
- **Chọn khi đề có:** "nhiều account", "chặn tập trung một số API action", "cấm launch instance type lớn", "least operational overhead".
- **⚠️ Bẫy:** IAM policy chỉ có hiệu lực **trong account chứa nó**, muốn áp cho nhiều account phải làm từng nơi. NACL chặn traffic mạng, không chặn API.

**AWS Budgets + Budget Actions**
- **Hiểu đơn giản:** Đặt ngân sách (cho từng account, dịch vụ...) và nhận **cảnh báo** khi chi tiêu chạm ngưỡng. **Budget action** còn tự động phản ứng: áp IAM policy hoặc SCP chặn tạo thêm tài nguyên, hoặc dừng EC2/RDS.
- **Cách hoạt động:** Budgets cần một **IAM role** để có quyền thực thi action. Dùng role (credential tạm thời), không dùng IAM user (access key dài hạn).
- **⚠️ Bẫy:** Budgets **không real-time**: dữ liệu chi phí cập nhật vài lần mỗi ngày và có thể trễ đến khoảng 24 giờ.

**AWS Service Catalog**
- **Hiểu đơn giản:** "Cửa hàng nội bộ": admin đóng gói các sản phẩm đã duyệt (thường là CloudFormation template) vào **portfolio**, chia sẻ cho người dùng/khách hàng **tự launch** mà không cần quyền rộng.
- **Chọn khi đề có:** "self-service", "catalog đã phê duyệt", "quản lý và phân phối tập trung".
- **⚠️ Bẫy:** CloudFormation stack là công cụ triển khai, không có giao diện "cửa hàng" cho người dùng tự chọn; SSM documents là kịch bản chạy trên máy; Config rules là kiểm tra tuân thủ.

**AWS Cost Explorer API**
- **Hiểu đơn giản:** Lấy dữ liệu chi phí/usage và **dự báo (forecast)** chi phí bằng code; kết quả lớn được trả theo trang (**pagination**).
- **⚠️ Bẫy:** File CSV tải từ console phải tải tay, không tự động; Budgets không gửi dữ liệu qua FTP/SMTP.

**CloudWatch agent**
- Metric như **SwapUtilization, memory** nằm trong hệ điều hành, CloudWatch không thấy mặc định → phải cài CloudWatch agent (xem phần Compute).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Nhiều account, chặn tập trung API action / instance type | SCP trong AWS Organizations |
| Budget riêng từng account, tự chặn provisioning khi hết budget | AWS Budgets + budget action + IAM role |
| Khách hàng/người dùng tự phục vụ sản phẩm đã duyệt | Service Catalog portfolio |
| Lấy cost data và dự báo chi phí bằng code | Cost Explorer API (pagination) |
| Theo dõi swap/memory của EC2 | CloudWatch agent |

---

### Câu 52: Organizations với nhiều accounts, giới hạn specific API actions, cách đơn giản nhất

**Tình huống:** AWS Organizations với nhiều accounts. Cần giới hạn tập trung một số API actions. Cách đơn giản nhất?

**✅ Đáp án đúng: D) Tạo service control policy trong root organizational unit để deny access**

> **Lý do:** SCPs cung cấp central control cho tất cả accounts trong Organization. Đặt SCP ở root OU áp dụng cho mọi account — đây là cách đơn giản nhất và ít overhead nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Network ACL** — NACL kiểm soát network traffic, không phải API actions.
- **B) IAM policy trong root account gắn vào users/groups** — IAM policy chỉ có hiệu lực trong account chứa nó; policy tạo ở management account không ảnh hưởng gì tới user ở các account khác. Muốn áp cho mọi account phải lặp lại ở từng account, không phải central control.
- **C) Cross-account roles** — Phức tạp và không restrict API actions within account.

---

### Câu 53: Nhiều accounts, phân bổ budget khác nhau, ngăn provision thêm khi hết budget (multi-select 3)

**Tình huống:** Nhiều AWS accounts trong Organizations, muốn allocate budgets khác nhau cho mỗi account và ngăn provision thêm khi hết budget. Chọn 3.

**✅ Đáp án đúng: A) Dùng AWS Budgets qua Billing and Cost Management console + C) Setup IAM role với permissions cho AWS Budgets execute budget actions + E) Cấu hình alerts trong Budgets và link budget action với IAM role**

> **Lý do:** AWS Budgets cho phép set budgets per account. IAM role (không phải IAM user) là best practice để cho Budgets execute actions. Budget action kết nối với IAM role để tự động ngăn provisioning khi hết budget.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Budgets với cost threshold** — Không chính xác; budgets không set theo "cost threshold per account" theo cách này.
- **D) IAM user thay vì IAM role** — IAM user có long-term credentials; IAM role là best practice cho automated actions.
- **F) Real-time monitoring** — AWS Budgets không hỗ trợ real-time; data có thể delay đến 24 giờ.

---

### Câu 54: Service Catalog cho clients self-service

**Tình huống:** Software firm muốn centrally manage và distribute tools/solutions cho clients tự phục vụ.

**✅ Đáp án đúng: B) Tạo AWS Service Catalog portfolios cho clients**

> **Lý do:** AWS Service Catalog cho phép tổ chức tạo và quản lý catalog of IT services approved for use on AWS. Clients có thể self-discover và sử dụng từ portfolio — đây chính xác là use case của Service Catalog.

**❌ Tại sao các đáp án khác sai:**
- **A) CloudFormation stacks** — Không cung cấp self-service discovery cho clients.
- **C) Systems Manager documents** — SSM documents dùng cho managed instances, không phải self-service catalog.
- **D) AWS Config rules** — Config dùng để assess/audit configurations, không phải distribute solutions.

---

### Câu 55: Cost Explorer API để lấy cost data và project costs lập trình

**Tình huống:** Cần fetch cost data năm nay và project costs 12 tháng tới lập trình với minimal operational burden.

**✅ Đáp án đúng: A) Dùng AWS Cost Explorer API với pagination cho large data sets**

> **Lý do:** Cost Explorer API cung cấp programmatic access đến cost và usage data, hỗ trợ aggregated queries và pagination — đây là cách minimal overhead nhất để tích hợp cost data vào dashboard.

**❌ Tại sao các đáp án khác sai:**
- **B) Cost Explorer .csv reports** — Không programmatically accessible, phải download thủ công.
- **C) AWS Budgets actions qua FTP** — Budgets không hỗ trợ transmit data qua FTP.
- **D) AWS Budgets reports qua SMTP** — Budgets không hỗ trợ dispatch data qua SMTP.

---

### Câu 56: CloudWatch monitoring SwapUtilization cho EC2 (đã có ở AWS Compute - Câu 35)

*(Xem phần AWS Compute - Câu 35 về CloudWatch Agent và SwapUtilization)*

---

### Câu 57: Nhiều accounts, restrict launch EC2 lớn, least operational overhead

**Tình huống:** Nhiều AWS accounts, muốn restrict launch EC2 lớn trong tất cả accounts với least operational overhead.

**✅ Đáp án đúng: C) Tạo Organizations bao gồm tất cả accounts và tạo SCP deny launch EC2 lớn**

> **Lý do:** SCP trong AWS Organizations áp dụng cho tất cả accounts trong org — cách tập trung nhất và ít overhead nhất để enforce guardrails.

**❌ Tại sao các đáp án khác sai:**
- **A) Service-linked role cho EC2** — Service-linked role là role do AWS định nghĩa sẵn quyền để một dịch vụ thay bạn gọi dịch vụ khác; bạn không sửa được policy của nó, và nó không dùng để giới hạn user được launch instance type nào.
- **B) Resource-based policy gắn vào EC2** — Không thể gắn resource-based policy vào EC2.
- **D) IAM role trong từng account** — Kém hiệu quả; phải setup trong mỗi account riêng lẻ.

---

## AWS Security, Identity, & Compliance

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi bảo mật trong đề này chia 4 mảng: (1) bảo vệ **tài khoản** (root user, SCP), (2) **mã hóa** dữ liệu (at rest bằng KMS, in transit bằng SSL/TLS), (3) **kết nối riêng** tới dịch vụ AWS (VPC endpoint + bucket policy), (4) **phát hiện tấn công** (GuardDuty) và phân biệt với các dịch vụ "nghe giống" (Inspector, Macie).

#### Nhóm A: Tài khoản và quyền

**Root user**
- **Hiểu đơn giản:** Tài khoản email tạo ra AWS account, có **toàn quyền** và không bị IAM policy giới hạn.
- **Bảo vệ:** **password mạnh + bật MFA**; không tạo access key cho root (nếu có thì xóa); chỉ dùng root cho vài việc bắt buộc.
- **⚠️ Bẫy:** Không xóa được root user; root không phải IAM user nên không thêm vào IAM group được; lưu access key của root ở đâu (kể cả S3 mã hóa) cũng là sai.

**SCP**
- Giới hạn quyền tối đa cho mọi account trong Organization (chi tiết ở phần Management & Governance).

#### Nhóm B: Mã hóa

**Encryption at rest với AWS KMS**
- **Hiểu đơn giản:** **At rest** = dữ liệu đang nằm trên ổ đĩa / trong database. Bật encryption cho **EBS** và **RDS** bằng KMS key; RDS mã hóa luôn backup, snapshot, log và read replica.
- **⚠️ Bẫy:** **SSL/TLS** mã hóa dữ liệu **đang truyền (in transit)**, không phải at rest. Đề nói EBS **và** RDS thì phải mã hóa **cả hai** chỗ.

**SSE-KMS cho S3**
- Không phải tự quản lý/rotate key (KMS lo), nhưng **kiểm soát ai dùng key qua key policy** (chi tiết ở phần Storage).

#### Nhóm C: Kết nối riêng tới S3

**Gateway VPC Endpoint + S3 bucket policy**
- **Cách hoạt động:** Gateway endpoint tạo **đường riêng** từ VPC tới S3 (không qua internet). **Bucket policy** chỉ cho phép request đi qua endpoint đó (điều kiện `aws:SourceVpce`).
- **Ví von:** Endpoint là con đường riêng; bucket policy là ổ khóa chỉ mở cho người đi đường đó.
- **⚠️ Bẫy:** Mã hóa KMS bảo vệ dữ liệu lúc lưu, không tạo đường kết nối riêng; IAM policy chỉ cấp quyền, không đổi đường đi; S3 không cho gắn SSL certificate riêng.

#### Nhóm D: Phát hiện tấn công

**Amazon GuardDuty**
- **Hiểu đơn giản:** "Camera an ninh" của account: liên tục phân tích CloudTrail, VPC Flow Logs, DNS logs... để phát hiện **dấu hiệu đang bị tấn công**: EC2 bị chiếm (đào coin, liên lạc máy chủ độc hại), credential bị lộ, S3 bị truy cập bất thường.
- **Khắc phục:** GuardDuty tạo finding; muốn **tự động remediate** thì nối finding → **EventBridge** → Lambda.
- **Chọn khi đề có:** "detect compromise", "threat detection", "hoạt động bất thường".
- **⚠️ Khác:** **Inspector** quét **lỗ hổng** phần mềm (CVE) trước khi bị khai thác; **Macie** tìm **dữ liệu nhạy cảm** (PII) trong S3; **Cognito** là đăng nhập cho user của app.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Bảo vệ root user | Strong password + MFA |
| EC2 private subnet → S3 riêng tư, an toàn | Gateway VPC Endpoint + bucket policy giới hạn theo endpoint |
| Phát hiện và xử lý EC2/S3 bị xâm nhập | GuardDuty (+ EventBridge/Lambda để tự xử lý) |
| Quét lỗ hổng phần mềm | Inspector |
| Tìm PII trong S3 | Macie |
| Mã hóa PII at rest trên EBS và RDS | Bật EBS encryption + RDS encryption với KMS |
| Mã hóa dữ liệu đang truyền | SSL/TLS |

---

### Câu 58: Bảo mật root user account (multi-select 2)

**Tình huống:** Cần bảo mật AWS account root user access. Chọn 2 actions.

**✅ Đáp án đúng: A) Đảm bảo root user dùng strong password + B) Enable multi-factor authentication (MFA) cho root user**

> **Lý do:** Đây là best practices cơ bản nhất: strong password và MFA. Root user có full privileges không thể restrict — bảo vệ account là tối quan trọng.

**❌ Tại sao các đáp án khác sai:**
- **C) Lưu root user access keys trong S3 encrypted bucket** — Best practice là lock away hoặc delete access keys, không lưu trong S3 dù encrypted.
- **D) Thêm root user vào group có admin permissions** — Root user không phải IAM user nên không thêm vào IAM group được; root vốn đã có toàn quyền, việc này không bảo vệ gì thêm.
- **E) Delete root user account** — Không thể delete root user account.

---

### Câu 59: Private subnet EC2 cần private và secure connection đến S3

**Tình huống:** EC2 trong private subnet cần kết nối private và secure đến S3 bucket, data confidential.

**✅ Đáp án đúng: C) Setup S3 bucket policies để allow access từ VPC endpoint**

> **Lý do:** Gateway VPC endpoint cho S3 tạo private connection đến S3 (không qua internet). S3 bucket policy restrict access chỉ từ VPC endpoint — double security: private connection + access control.

**❌ Tại sao các đáp án khác sai:**
- **A) IAM policy grant read-write access** — IAM policy không enable private access; vẫn cần VPC endpoint.
- **B) Encryption cho S3 bucket với KMS** — Mã hóa at rest, không secure connection.
- **D) Custom SSL/TLS certificate trên S3** — Không thể thêm custom certificate vào S3.

---

### Câu 60: Detect và remediate compromise của EC2 và S3

**Tình huống:** Administrator muốn detect và remediate compromise của EC2 instances và S3 buckets.

**✅ Đáp án đúng: D) Amazon GuardDuty**

> **Lý do:** GuardDuty là threat detection service với built-in detection cho reconnaissance, instance compromise, account compromise, và bucket compromise. Remediate tự động bằng cách nối GuardDuty finding qua Amazon EventBridge (trước đây là CloudWatch Events) tới Lambda.

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon Cognito** — Dùng cho user authentication/sign-up cho mobile apps.
- **B) Amazon Inspector** — Inspector identify vulnerabilities và evaluate security best practices, không detect active compromise.
- **C) Amazon Macie** — Macie detect và protect sensitive data trong S3, không detect compromise.

---

### Câu 61: PII encryption at rest trên EC2/EBS và RDS

**Tình huống:** App trên EC2 với EBS và RDS. PII phải được mã hóa at rest.

**✅ Đáp án đúng: B) Cấu hình Amazon EBS encryption và Amazon RDS encryption với AWS KMS keys**

> **Lý do:** Cần mã hóa at rest cho CẢ HAI nơi lưu trữ: EBS volumes (EC2) VÀ RDS database. KMS keys có thể encrypt cả hai. RDS với KMS mã hóa DB instance, logs, backups, và snapshots.

**❌ Tại sao các đáp án khác sai:**
- **A) Enable RDS encryption + Amazon Macie** — Chỉ mã hóa RDS, bỏ sót EBS volumes; Macie chỉ phát hiện dữ liệu nhạy cảm trong S3, không mã hóa gì cả.
- **C) SSL/TLS encryption** — SSL/TLS mã hóa data in transit, KHÔNG phải at rest.
- **D) CloudHSM** — CloudHSM chỉ là thiết bị phần cứng giữ key do bạn tự quản lý cluster; tự nó không bật mã hóa cho EBS hay RDS, và tốn công vận hành hơn nhiều. KMS đã đáp ứng đủ yêu cầu mã hóa at rest cho cả hai.

---

## AWS Analytics

### Điểm cần nhớ

**Amazon Athena**
- **Hiểu đơn giản:** Viết **SQL chạy thẳng trên file nằm trong S3**, không cần dựng server hay nạp dữ liệu vào database. Serverless, trả tiền theo lượng dữ liệu quét.
- **Ví von:** Như tra cứu thẳng trong tủ hồ sơ bằng một câu hỏi, khỏi phải chép hồ sơ sang sổ khác trước.
- **Chọn khi đề có:** "query log trong S3" (CloudTrail, ALB, VPC Flow Logs), "ad-hoc", "least operational effort".
- **⚠️ Bẫy:** **OpenSearch** (tên mới của Amazon Elasticsearch Service) + Kibana/OpenSearch Dashboards rất mạnh nhưng phải dựng cluster và nạp dữ liệu vào; Lambda / Data Pipeline + script tự viết thì phải tự bảo trì. Đều tốn công hơn Athena.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Phân tích CloudTrail log (đã nằm trong S3), ít công nhất | Athena |
| Tìm kiếm/dashboard log real-time, chấp nhận dựng cluster | OpenSearch |

---

### Câu 62: Analyze failed login attempts trong CloudTrail, ít operational effort

**Tình huống:** Cần analyze high volume failed login attempts và unauthorized activities trong CloudTrail. Ít operational effort nhất.

**✅ Đáp án đúng: C) Dùng Amazon Athena để directly query CloudTrail logs**

> **Lý do:** CloudTrail logs được lưu trong S3. Athena có thể query trực tiếp từ S3 bằng SQL chuẩn — không cần quản lý infrastructure, không cần custom scripts. Nhanh chóng và hiệu quả.

**❌ Tại sao các đáp án khác sai:**
- **A) Lambda trigger + custom script** — Cần setup và maintain script, operational overhead cao.
- **B) AWS Data Pipeline + custom script** — Phức tạp, cần manage pipeline và script.
- **D) Elasticsearch + Kibana** — Powerful nhưng setup phức tạp; không phải cách ít operational effort nhất.

---

## AWS Machine Learning

### Điểm cần nhớ

**Amazon SageMaker**
- **Hiểu đơn giản:** Nền tảng ML fully managed để **tự build, train, deploy model** của bạn (ví dụ model phát hiện giao dịch gian lận), không phải tự quản lý server GPU.
- **Chọn khi đề có:** "build/train/deploy ML model", "custom model", "minimal operational overhead".

**Amazon QuickSight**
- **Hiểu đơn giản:** Công cụ **BI (business intelligence)**: dựng dashboard, biểu đồ từ dữ liệu AWS cho người làm business xem.
- **Chọn khi đề có:** "BI", "dashboard", "data visualization".

**Các dịch vụ hay bị nhầm**
- **Amazon Comprehend:** **NLP**, hiểu văn bản (cảm xúc, thực thể, chủ đề). Không phải phát hiện gian lận.
- **Amazon Forecast:** dự báo **chuỗi thời gian** (doanh số, nhu cầu theo ngày/tháng), không phải ML tổng quát.
- **AWS Glue:** **ETL** (trích xuất, biến đổi, nạp dữ liệu), không build model.
- **Athena:** query SQL, không phải công cụ vẽ dashboard. **OpenSearch/Elasticsearch:** tìm kiếm, phân tích log, không phải BI tool chính.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Tự build/train/deploy ML model | SageMaker |
| BI dashboard, trực quan hóa dữ liệu | QuickSight |
| Phân tích văn bản, cảm xúc | Comprehend |
| Dự báo theo thời gian | Forecast |
| ETL dữ liệu | Glue |

---

### Câu 63: Fraud detection với ML models, tích hợp vào BI system

**Tình huống:** Financial institution muốn dùng ML để detect fraudulent transactions, tích hợp vào BI system, minimal operational overhead.

**✅ Đáp án đúng: A) Amazon SageMaker để build/train/deploy ML models + Amazon QuickSight để data visualization**

> **Lý do:** SageMaker là fully managed ML platform — build, train, deploy models không cần quản lý infrastructure. QuickSight là BI tool tích hợp tốt với AWS để create dashboards. Kết hợp hai service này đáp ứng đầy đủ yêu cầu.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Glue + Amazon Forecast** — Glue là ETL; Forecast là time-series forecasting, không phải fraud detection general.
- **C) ML AMI từ Marketplace + Athena** — AMI cần quản lý EC2 instances, overhead cao; Athena là query service không phải BI visualization.
- **D) Amazon Comprehend + Elasticsearch** — Comprehend dùng cho NLP, không phù hợp cho fraud detection; Elasticsearch không phải BI tool.

---

## AWS Cloud Architecture & Design

### Điểm cần nhớ

> **Bức tranh chung:** Hai chỉ số của DR: **RPO** = chấp nhận mất tối đa bao nhiêu dữ liệu (tính theo thời gian, ví dụ 1 giờ dữ liệu cuối); **RTO** = mất bao lâu để hệ thống chạy lại. 4 chiến lược DR xếp từ **rẻ + chậm** đến **đắt + gần như tức thì**:

**Backup and restore**
- Chỉ sao lưu dữ liệu (snapshot, backup), không có hạ tầng nào chạy sẵn ở nơi dự phòng. Sự cố thì dựng lại từ đầu → **rẻ nhất**, RTO/RPO cao nhất (hàng giờ).

**Pilot light**
- Chỉ phần **lõi** (thường là database đang replicate) chạy sẵn ở mức tối thiểu; app server chưa chạy. Sự cố thì bật phần còn lại lên. Nhanh hơn backup/restore.
- **Ví von:** Như ngọn lửa mồi của bếp gas: lúc nào cũng cháy nhỏ, cần là bật to lên được ngay.

**Warm standby**
- Một bản **thu nhỏ nhưng đầy đủ** của hệ thống luôn chạy ở nơi dự phòng. Sự cố thì **scale up** lên công suất thật. Vẫn là active-passive.

**Multi-site (active-active)**
- Hệ thống chạy **đầy đủ ở nhiều Region cùng lúc**, cùng nhận traffic. Một Region sập thì Region kia gánh tiếp → downtime và mất dữ liệu gần như bằng 0. **Đắt nhất.**
- **Chọn khi đề có:** "active-active", "seamless failover", "minimal downtime và data loss".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Rẻ nhất, chấp nhận khôi phục hàng giờ | Backup and restore |
| Chỉ giữ phần lõi (database) chạy sẵn | Pilot light |
| Bản thu nhỏ luôn chạy, sự cố thì scale up | Warm standby |
| Active-active, gần như không downtime, không mất dữ liệu | Multi-site |

---

### Câu 64: DR giữa các Regions, active-active, minimal downtime và data loss

**Tình huống:** Cần failover giữa AWS Regions khi disaster, seamlessly, minimal downtime và data loss. Applications chạy active-active.

**✅ Đáp án đúng: D) Multi-site**

> **Lý do:** Multi-site (Active-Active) chạy ứng dụng đồng thời ở nhiều Regions với replication real-time. Khi một Region fail, traffic tự động chuyển sang Region còn lại với minimal downtime và data loss — đây là DR strategy tốt nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Chỉ backup data, không có running infrastructure, RTO và RPO cao nhất.
- **B) Pilot light** — Chỉ core services chạy tối thiểu, cần khởi động phần còn lại khi disaster.
- **C) Warm standby** — Scaled-down version luôn chạy, cần scale up khi disaster — không phải active-active.

---

## AWS Storage (bổ sung)

### Câu 65: Secure storage, reduced maintenance overhead (RDS migrate, financial services)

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
| gp2/gp3 (General Purpose SSD) | General workloads; gp2 burst đến 3,000 IOPS, gp3 baseline 3,000 IOPS | gp2: up to 16,000; gp3: mua thêm IOPS ngoài baseline | Trung bình |
| io1/io2 (Provisioned IOPS SSD) | High I/O, databases, low latency | io1: up to 64,000; io2 (Block Express): up to 256,000 | Cao nhất |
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
