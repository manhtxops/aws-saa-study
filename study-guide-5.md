# AWS SAA - Đề 5: Study Guide theo Chủ Đề

---

## AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi Database trong đề này xoay quanh 4 chuyện: (1) **chọn loại database nào** (RDS, Aurora, DynamoDB), (2) **làm sao đọc nhanh hơn** (cache, read replica), (3) **làm sao an toàn hơn** (đăng nhập bằng IAM, mã hóa), (4) **làm sao bớt việc vận hành** (bỏ database tự cài trên EC2, chuyển sang dịch vụ managed). Thấy "least operational overhead" + "database tự cài trên EC2" thì gần như luôn là chuyển sang RDS/Aurora.

#### Nhóm A: RDS và Aurora (database quan hệ do AWS quản lý)

**Amazon RDS Multi-AZ**
- **Hiểu đơn giản:** AWS chạy sẵn một bản sao **standby ở AZ khác**, dữ liệu đồng bộ liên tục. Primary hỏng thì RDS tự failover sang standby, app vẫn kết nối cùng một endpoint.
- **Chọn khi đề có:** "high availability", "automatic failover", "nhiều AZ".
- **⚠️ Bẫy:** Single-AZ = không có HA. Với kiểu Multi-AZ DB instance thông thường, standby **không phục vụ đọc**; muốn chia tải đọc thì cần read replica.

**Amazon Aurora**
- **Hiểu đơn giản:** Database quan hệ AWS tự thiết kế lại, **tương thích MySQL hoặc PostgreSQL** (app gần như không phải sửa code), nhanh hơn bản gốc (AWS công bố tới 5 lần MySQL, 3 lần PostgreSQL).
- **Cách hoạt động:** Dữ liệu tự lưu 6 bản sao trên 3 AZ. **Aurora Replica (tối đa 15)** dùng **chung lớp storage** với primary nên gần như không trễ dữ liệu, và được promote lên làm primary khi primary lỗi.
- **Chọn khi đề có:** "MySQL/PostgreSQL" + "high availability" + "**offload reporting / read workload**" → trỏ phần reporting vào Aurora Replica.
- **Mẹo nhớ:** Giữ đúng engine: đang dùng MySQL thì chọn Aurora **MySQL**. Nhảy sang Aurora PostgreSQL là phải chuyển đổi schema và code.

**Aurora Serverless**
- **Hiểu đơn giản:** Aurora **tự tăng/giảm compute** theo tải, không cần chọn trước instance size.
- **Chọn khi đề có:** "tự động thêm/bớt compute capacity", "tải không đoán trước", "ít vận hành nhất".
- **⚠️ Bẫy:** "Đặt database vào EC2 Auto Scaling group" là sai: mỗi EC2 mới là một database riêng, dữ liệu giữa chúng không tự đồng bộ.

**Mã hóa một RDS đang chạy mà chưa mã hóa**
- **Quy tắc:** Encryption at rest chỉ chọn được **lúc tạo** DB instance. Không bật thẳng lên instance đang chạy được, và cũng **không tạo được encrypted read replica từ instance chưa mã hóa**.
- **Cách làm chuẩn:** **Snapshot → copy snapshot và bật encrypt (KMS) → restore DB mới từ snapshot đã mã hóa** → trỏ app sang DB mới.
- **Mẹo nhớ:** "Chụp ảnh → sao ảnh có khóa → dựng lại từ ảnh có khóa".

**IAM Database Authentication (RDS MySQL / PostgreSQL)**
- **Hiểu đơn giản:** Thay vì mật khẩu cố định, app xin IAM một **auth token chỉ sống 15 phút** rồi dùng token đó làm mật khẩu khi kết nối.
- **Cách hoạt động (MySQL):** Tạo user `IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS'`, rồi cấp IAM policy có quyền `rds-db:connect`.
- **Chọn khi đề có:** "short-lived credentials", "không muốn lưu password", "dùng IAM để đăng nhập database".
- **⚠️ Bẫy:** Lệnh `AUTH` là của Redis. KMS dùng để mã hóa dữ liệu, không dùng để đăng nhập. STS không cắm thẳng vào MySQL được.

**AWS DMS + CDC (đồng bộ liên tục từ on-premises)**
- **Hiểu đơn giản:** DMS (Database Migration Service) chép dữ liệu database sang AWS. Chế độ **CDC (Change Data Capture)** bắt từng thay đổi ở database nguồn và đẩy sang đích gần như real-time.
- **Chọn khi đề có:** "DR cho database on-prem", "RPO tính bằng giây/phút", "chi phí thấp" → **RDS warm standby + DMS CDC**.
- **⚠️ Bẫy:** Backup hằng ngày = có thể mất tới 24 giờ dữ liệu. Active-active multi-site thì đạt RPO nhưng đắt nhất.

#### Nhóm B: Cache (đọc nhanh hơn)

**ElastiCache: Memcached vs Redis**
- **Hiểu đơn giản:** Cả hai là cache nằm trong RAM, đặt trước database để các truy vấn lặp lại khỏi phải chạm DB.
- **Memcached:** đơn giản, **multi-threaded** (tận dụng nhiều CPU core), **không** persistence, **không** replication. Chọn khi đề có "multi-threaded", "cache đơn giản".
- **Redis:** có **persistence, replication group (failover sang AZ khác)**, nhiều kiểu dữ liệu (list, set, sorted set), pub/sub. Chọn khi đề có "**session data**", "cache cần HA", "leaderboard".
- **Mẹo nhớ:** **M**emcached = **M**ulti-thread. **R**edis = **R**eplication + **R**ich data types.

**DynamoDB Accelerator (DAX)**
- **Hiểu đơn giản:** Cache in-memory **chỉ dành cho DynamoDB**, đưa thời gian đọc từ mili giây xuống micro giây, app gần như không phải sửa (API giống DynamoDB).
- **Chọn khi đề có:** "DynamoDB" + "đọc chậm" + "không đổi kiến trúc".
- **⚠️ Bẫy:** DAX không cache cho RDS/MySQL hay database nào khác ngoài DynamoDB.

#### Nhóm C: Báo cáo và dashboard

**Amazon QuickSight**
- **Hiểu đơn giản:** Công cụ BI để **vẽ dashboard, biểu đồ**. Kết nối được S3 (thường qua Athena), RDS, Redshift...
- **Phân quyền:** Chia sẻ dashboard cho **users/groups trong QuickSight**, mỗi nhóm có mức quyền khác nhau.
- **⚠️ Bẫy:** Glue (ETL, biến đổi dữ liệu) và Athena (query SQL) **không vẽ dashboard**.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Short-lived credentials cho RDS MySQL | IAM DB Authentication (AWSAuthenticationPlugin) |
| Cache multi-threaded | ElastiCache Memcached |
| Session data, cache cần HA/persistence | ElastiCache Redis (replication group) |
| DynamoDB đọc chậm, không đổi kiến trúc | DAX |
| MySQL + HA + offload reporting | Aurora MySQL + Aurora Replica |
| Tự động thêm/bớt compute, ít vận hành | Aurora Serverless (đúng engine đang dùng) |
| Mã hóa RDS đang chạy | Snapshot → encrypted copy → restore |
| DR database on-prem, RPO < 1 phút, rẻ | RDS warm standby + DMS CDC |
| Database tự cài trên EC2, muốn HA + bớt vận hành | RDS Multi-AZ / Aurora |
| Dashboard, chia quyền xem theo nhóm | QuickSight |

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

### Câu 2: In-memory caching layer hỗ trợ multi-thread

**Tình huống:** Database layer của web application on-premises dùng multi-threaded, in-memory caching layer để cải thiện hiệu suất cho repeated queries. Cần tìm dịch vụ thay thế phù hợp.

**Đáp án đúng: C) Amazon ElastiCache Memcached**

> **Lý do:** ElastiCache với engine Memcached là in-memory database hỗ trợ multiple CPU cores và threads, cũng như large nodes - phù hợp hoàn hảo với yêu cầu multi-threaded caching layer.

**Tại sao các đáp án khác sai:**
- **A) Amazon ElastiCache Redis** — Redis xử lý lệnh trên một thread chính (single-threaded), nên không khớp yêu cầu "multi-threaded". Điểm mạnh của Redis là persistence, replication và kiểu dữ liệu phong phú, những thứ đề không hỏi.
- **B) Amazon DynamoDB DAX** — DAX chỉ dùng để cache cho DynamoDB, không phải general-purpose database cache.
- **D) Amazon RDS MySQL** — Đây không phải in-memory database để làm caching layer.

---

### Câu 3: Tối ưu hóa ứng dụng web containerized và database

**Tình huống:** Công ty luật vừa chuyển web application containerized lên AWS, chạy trên EC2 và kết nối PostgreSQL trên EC2 riêng. Muốn tối ưu operational efficiency và performance. (Chọn HAI)

**Đáp án đúng: A) Migrate the PostgreSQL database to Amazon Aurora và E) Migrate the web application to be hosted on AWS Fargate with Amazon ECS**

> **Lý do:** Đề muốn hai thứ: **bớt việc vận hành** (operational efficiency) và **nhanh hơn** (performance). Hiện công ty tự lo 2 thứ nặng nhất: PostgreSQL trên EC2 (tự patch, backup, HA) và các EC2 chạy container. (A) Aurora PostgreSQL là database managed, tương thích PostgreSQL nên không phải sửa app, AWS lo backup/patch/HA, và nhanh hơn PostgreSQL thường (AWS công bố tới 3 lần throughput). (E) ECS trên Fargate chạy container mà không cần quản lý EC2 bên dưới, bỏ hẳn việc vá OS, scale máy chủ.

**Tại sao các đáp án khác sai:**
- **B) Migrate the web application to the same Amazon EC2 instances as the database** — Dồn app và database lên cùng máy làm chúng tranh nhau CPU/RAM và tạo single point of failure; việc vận hành vẫn y nguyên.
- **C) Set up an Amazon CloudFront distribution for the web application content** — CloudFront chỉ tăng tốc phân phối nội dung tới người dùng; không bớt được việc tự quản database và EC2, tức không đáp ứng yêu cầu operational efficiency.
- **D) Set up Amazon ElastiCache between the web application and the PostgreSQL database** — Thêm một cluster cache nữa phải quản lý (và phải sửa code để dùng cache), trong khi database vẫn tự chạy trên EC2. Tăng việc vận hành chứ không giảm.

---

### Câu 4: Visualization và reporting cho data lake

**Tình huống:** Công ty analytics có data lake gồm S3 và RDS PostgreSQL. Cần giải pháp visualization với full access cho management và limited access cho người dùng còn lại.

**Đáp án đúng: B) Create an analysis in Amazon QuickSight. Connect all the data sources and create new datasets. Publish dashboards to visualize the data. Share the dashboards with the appropriate users and groups.**

> **Lý do:** Amazon QuickSight là dịch vụ phù hợp nhất cho data visualization. QuickSight hỗ trợ kết nối cả S3 (qua Athena) và RDS PostgreSQL. Tính năng chia sẻ dashboard theo users và groups cho phép kiểm soát truy cập chi tiết - management nhận full access, nhân viên còn lại nhận limited access.

**Tại sao các đáp án khác sai:**
- **A) Share the dashboards with the appropriate IAM roles** — QuickSight chia sẻ theo users/groups trong QuickSight account, không phải IAM roles.
- **C) Create an AWS Glue ETL job to produce reports. Publish to S3 with bucket policies** — Không có khả năng visualization, S3-based reports không phù hợp cho dashboards.
- **D) Use Athena Federated Query. Generate reports with Athena. Publish to S3** — Athena thiếu khả năng visualization và S3 reports không phù hợp với yêu cầu access control theo role.

---

### Câu 5: Cải thiện hiệu suất DynamoDB-backed web application

**Tình huống:** Công ty tài chính có web application 3-tier với EC2 sau ALB kết nối DynamoDB. Khách hàng phàn nàn về tốc độ tải chậm. Cần cải thiện mà không thay đổi core architecture. (Chọn HAI)

**Đáp án đúng: C) Create a CloudFront distribution and place it in front of the Application Load Balancer và D) Set up an Amazon DynamoDB Accelerator (DAX) cluster in front of the DynamoDB table**

> **Lý do:** CloudFront cache content tại các edge locations toàn cầu, giảm latency cho người dùng cuối. DAX là in-memory cache tích hợp sẵn cho DynamoDB, giảm read latency xuống microseconds. Cả hai giải pháp đều không yêu cầu rearchitect core application.

**Tại sao các đáp án khác sai:**
- **A) Migrate the DynamoDB database to Amazon Aurora** — Chuyển từ NoSQL sang SQL đòi hỏi thay đổi code và architecture đáng kể.
- **B) Migrate the entire application stack to AWS Elastic Beanstalk** — Beanstalk chỉ là công cụ deploy và quản lý môi trường (bên dưới vẫn là EC2 + load balancer), bản thân nó không làm app tải nhanh hơn, mà lại phải di chuyển toàn bộ stack.
- **E) Migrate the web application to AWS Fargate** — EC2 hiện tại không dùng container, thay đổi sẽ yêu cầu architectural changes.

---

### Câu 6: Migrating MySQL database với high availability và reporting offload

**Tình huống:** Công ty có MySQL on-premises muốn migrate lên AWS để đạt high availability, cải thiện performance và offload reporting workloads từ primary database.

**Đáp án đúng: C) Use Amazon Aurora with MySQL compatibility. Direct the reporting functions to use one of the Aurora Replicas.**

> **Lý do:** Aurora MySQL tự động phân phối data qua nhiều AZs và cung cấp tối đa 15 Aurora Replicas dùng chung underlying storage với primary. Routing reporting functions sang Aurora Replica là cách hiệu quả nhất để offload reporting workloads mà không ảnh hưởng primary.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon RDS with MySQL in a Single-AZ deployment with read replica** — Single-AZ không cung cấp high availability như Aurora.
- **B) Use AWS DMS to create Aurora DB cluster in multiple Regions** — Quá phức tạp, không cần thiết cho requirements.
- **D) Use Amazon EC2 instances to deploy a self-managed MySQL** — Tăng operational overhead đáng kể, phải tự quản lý backup, patching, HA.

---

### Câu 7: DR cho PostgreSQL on-premises với RPO < 1 phút

**Tình huống:** Công ty tài chính muốn dùng AWS Cloud cho DR của ứng dụng PostgreSQL on-premises (VM). RPO < 1 phút, RTO trong 2 giờ, chi phí tối thiểu.

**Đáp án đúng: B) Set up a warm standby Amazon RDS for PostgreSQL database on AWS. Configure AWS Database Migration Service (AWS DMS) to use change data capture (CDC).**

> **Lý do:** Warm standby RDS PostgreSQL kết hợp với DMS CDC (Change Data Capture) cung cấp near-real-time replication từ on-premises tới AWS. Trong DR scenario, standby instance có thể được promote nhanh chóng để đáp ứng RTO 2 giờ, và CDC replication liên tục đảm bảo RPO < 1 phút.

**Tại sao các đáp án khác sai:**
- **A) Configure an active-active multi-site setup with third-party HA** — Active-active nghĩa là chạy full công suất ở cả hai nơi: đạt RPO/RTO nhưng là phương án DR đắt nhất, vi phạm yêu cầu "chi phí tối thiểu".
- **C) Use AWS Elastic Disaster Recovery with continuous replication** — DRS cũng sao chép liên tục, nhưng nó chép **nguyên cả máy ảo** ở mức block; khi recover bạn nhận lại một PostgreSQL tự quản trên EC2 (vẫn tự patch, tự backup). Đề chỉ cần DR cho database, nên RDS standby + DMS CDC trực tiếp hơn và là đáp án đề mong đợi.
- **D) Utilize third-party backup software with daily backups to S3** — Daily backups sẽ có data loss đến 24 giờ, vi phạm RPO < 1 phút.

---

### Câu 8: Scale MySQL databases tự động với minimal operations

**Tình huống:** Công ty tự quản lý MySQL trên EC2, muốn có khả năng thêm/bớt compute capacity và cải thiện performance, scaling, durability với ít effort nhất.

**Đáp án đúng: A) Migrate the databases to Amazon Aurora Serverless (Aurora MySQL)**

> **Lý do:** Aurora Serverless cung cấp automatic scaling, tự động thêm hoặc bớt database capacity dựa trên nhu cầu. Aurora có built-in security, continuous backups, và up to 15 read replicas. Aurora Serverless eliminates the need to provision và manage servers.

**Tại sao các đáp án khác sai:**
- **B) Migrate the databases to Amazon Aurora Serverless (Aurora PostgreSQL)** — Database đang là MySQL; chuyển sang PostgreSQL phải chuyển đổi schema, SQL và code, tức là nhiều effort, trái yêu cầu "ít effort nhất".
- **C) Consolidate the databases into a single MySQL database with larger EC2 instances** — Gộp vào một máy to hơn = vẫn tự quản lý, vẫn single point of failure, và không tự thêm/bớt compute được.
- **D) Create an EC2 Auto Scaling group for database tier** — Auto Scaling chỉ nhân bản EC2; mỗi instance mới là một MySQL riêng với dữ liệu riêng, không tự đồng bộ với nhau. Database không scale kiểu này được, và vẫn phải tự quản lý toàn bộ.

---

### Câu 9: Mã hóa RDS MySQL database đang chạy

**Tình huống:** Application dùng EC2 và RDS MySQL hiện chưa mã hóa. Cần apply encryption cho toàn bộ data (cả mới và cũ).

**Đáp án đúng: C) Take a snapshot of the RDS instance. Create an encrypted copy of the snapshot. Restore the RDS instance from the encrypted snapshot.**

> **Lý do:** Không thể modify trực tiếp một RDS instance chưa mã hóa để bật encryption, và không thể tạo encrypted read replica từ unencrypted instance. Cách duy nhất là: snapshot -> tạo encrypted copy của snapshot -> restore RDS instance từ encrypted snapshot.

**Tại sao các đáp án khác sai:**
- **A) Create an Amazon ElastiCache cluster and encrypt data using the cache nodes** — ElastiCache không thể mã hóa RDS database.
- **B) Enable encryption for the database using the API. Take a full snapshot.** — Không thể bật encryption cho existing database.
- **D) Create an RDS read replica with encryption at rest enabled. Promote the read replica to master.** — Không thể tạo encrypted read replica từ unencrypted instance.

---

### Câu 10: Scale ứng dụng web multi-tier với PostgreSQL và session management

**Tình huống:** Health tech company có web application 3-tier trên EC2 với PostgreSQL trên EC2 instance, xử lý session states. Cần scale cho traffic surge và đảm bảo HA qua 3 AZs.

**Đáp án đúng: A) Migrate the PostgreSQL database to Amazon RDS for PostgreSQL with a Multi-AZ DB instance deployment. Use Amazon ElastiCache for Redis with a replication group to manage session data and cache reads. Migrate the application server to an Auto Scaling group across three Availability Zones.**

> **Lý do:** RDS Multi-AZ cung cấp HA và automatic failover. ElastiCache Redis với replication group lý tưởng cho session data (Redis hỗ trợ persistence, atomic operations, complex data structures). Auto Scaling group đảm bảo đủ instances xử lý traffic.

**Tại sao các đáp án khác sai:**
- **B) Aurora single AZ with Memcached** — Single AZ không đáp ứng HA requirement. Memcached không lý tưởng cho session data vì thiếu persistence.
- **C) DynamoDB with DAX for session data** — DynamoDB không phải drop-in replacement cho relational PostgreSQL.
- **D) Keep PostgreSQL on EC2 with ElastiCache Redis** — PostgreSQL trên EC2 thiếu managed service benefits như auto patching, backups, Multi-AZ failover.

---

## AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** EC2 là máy ảo thuê theo giờ. Câu hỏi Compute thường hỏi: (1) **dữ liệu của EC2 để ở đâu** (EBS, instance store, EFS), (2) **chạy sao cho rẻ** (Spot, Lambda), (3) **co giãn thế nào** (Auto Scaling), (4) **chạy container** (EKS, ECS). Đi kèm là vài dịch vụ "phụ trợ" hay xuất hiện: Cost Explorer (xem chi phí), Gateway Load Balancer (gắn firewall).

#### Nhóm A: Ổ đĩa và dữ liệu của EC2

**EBS vs Instance Store**
- **EBS:** "Ổ cứng qua mạng" gắn vào EC2, **persistent** (stop/start instance vẫn còn dữ liệu), hỗ trợ **encryption at rest** (KMS) và **snapshot**. Nằm trong 1 AZ, thường chỉ gắn vào 1 instance.
- **Instance store:** Ổ đĩa vật lý ngay trên máy chủ chạy EC2, rất nhanh nhưng **ephemeral**: stop/terminate instance hoặc phần cứng hỏng là mất dữ liệu.
- **Ví von:** EBS như ổ cứng rời, rút ra cắm máy khác vẫn còn dữ liệu. Instance store như bàn làm việc trong phòng khách sạn: trả phòng là bị dọn sạch.
- **⚠️ Bẫy:** "Persistent **block** storage" → EBS. EFS là **file** storage, S3 là **object** storage.

**Data Lifecycle Manager (DLM)**
- **Hiểu đơn giản:** Tự chụp **EBS snapshot theo lịch** (vd mỗi 12 giờ) và tự xóa snapshot cũ theo số ngày giữ lại. Không cần viết script.
- **Chọn khi đề có:** "automated volume-level backup", "tự động snapshot EBS".

**Dữ liệu dùng chung cho nhiều EC2 → EFS**
- Nếu mỗi EC2 lưu dữ liệu trên EBS riêng thì instance hỏng là dữ liệu kẹt trong AZ đó. Muốn resilient: **ALB + Auto Scaling group trải nhiều AZ + dữ liệu trên EFS** (mount cùng lúc từ nhiều instance, nhiều AZ).

#### Nhóm B: Chạy rẻ và tự co giãn

**Lambda + S3 event notification**
- **Hiểu đơn giản:** Lambda chạy code mà không cần server, **trả tiền theo số lần gọi và thời gian chạy**, mỗi lần chạy tối đa **15 phút**.
- **Cách hoạt động:** Có file mới vào bucket → S3 tự gửi event tới đích. Đích trực tiếp chỉ gồm: **Lambda, SQS, SNS, EventBridge**.
- **Chọn khi đề có:** "xử lý file khi upload lên S3", "serverless", "cost-effective", việc xử lý ngắn (vài giây tới vài phút).

**Spot Instances**
- **Hiểu đơn giản:** Thuê phần máy dư của AWS, **rẻ tới 90%** so với On-Demand, đổi lại AWS có thể lấy lại máy với **cảnh báo trước 2 phút**.
- **Chọn khi đề có:** "stateless", "chịu được gián đoạn", "có thể chạy lại khi lỗi", batch, "minimize cost".
- **⚠️ Bẫy:** Không dùng Spot cho database hay job không được phép ngắt giữa chừng.

**Auto Scaling: các kiểu policy**
- **Target tracking:** Đặt một mục tiêu (vd CPU trung bình 50%), ASG tự thêm/bớt máy để giữ quanh mục tiêu đó. **Ví von:** như máy lạnh đặt 25°C. AWS khuyến nghị kiểu này cho đa số trường hợp.
- **Step scaling:** Bạn tự định nghĩa từng bậc (CPU > 60% thêm 2 máy, > 80% thêm 4 máy), phải tự tinh chỉnh.
- **Scheduled:** Scale theo giờ cố định. Đặt min = max = 20 từ sáng thì luôn chạy đủ 20 máy dù ít người dùng → tốn tiền.
- **Cooldown:** Khoảng thời gian chờ sau một lần scale rồi mới cho scale tiếp. Rút ngắn cooldown → ASG thêm máy dồn dập hơn khi tải tăng nhanh.
- **Mẹo nhớ:** "Đầu ngày chậm, giữa sáng ổn" + "chi phí thấp nhất" → target tracking với ngưỡng thấp hơn + giảm cooldown (scale sớm hơn, nhanh hơn, nhưng vẫn theo tải thật).

**AWS Cost Explorer**
- **Hiểu đơn giản:** Công cụ có sẵn trong console để **xem và vẽ biểu đồ chi phí**, lọc theo service, instance type, region, tag..., so sánh giữa các tháng.
- **⚠️ Khác:** **AWS Budgets** = đặt ngưỡng chi tiêu + gửi cảnh báo. **Cost and Usage Report (CUR) + QuickSight** = chi tiết nhất nhưng phải tự dựng pipeline.

#### Nhóm C: Container và mạng

**EKS managed node group + Spot**
- **Hiểu đơn giản:** EKS là Kubernetes mà AWS lo phần control plane. **Managed node group** = AWS tự tạo, cập nhật và thay thế các worker node (EC2) cho bạn.
- **Điểm hay với Spot:** Khi một Spot node sắp bị thu hồi, managed node group tự dựng node thay thế và **di dời (drain) pod** sang đó, bạn không phải tự xử lý.
- **Chọn khi đề có:** "container" + "stateless" + "minimize cost **và** operational overhead" → Spot trong EKS managed node group.

**EKS private cluster: node không join được cluster**
- **Tình huống:** API endpoint của cluster chỉ để private, node nằm trong private subnet **không có đường ra internet**.
- **Hệ quả:** Node không gọi được các dịch vụ AWS mà nó cần, nhất là **ECR** (kéo container image) và các AWS API khác.
- **Cách sửa:** Tạo **VPC endpoint** cho các dịch vụ đó (ECR `api` + `dkr`, kèm **S3 gateway endpoint** vì ECR lưu các layer image trên S3, cùng các endpoint khác như EKS, STS khi cần).
- **⚠️ Bẫy:** Thêm IAM policy không sửa được lỗi **mạng**. Chuyển node ra public subnet thì vi phạm yêu cầu bảo mật.

**Gateway Load Balancer (GWLB)**
- **Hiểu đơn giản:** "Trạm kiểm soát an ninh" bắt traffic đi qua dàn **firewall/IDS/IPS ảo** (thường của bên thứ ba) trước khi tới app, rồi trả về đúng đường cũ, app không hề biết.
- **Cách dựng:** GWLB + appliance nằm trong **inspection VPC**; phía VPC của app tạo **GWLB endpoint** và sửa route table để đẩy traffic qua đó.
- **Mẹo phân biệt:** ALB = layer 7 (HTTP) · NLB = layer 4 (TCP/UDP) · GWLB = layer 3, sinh ra **dành cho security appliance** · Transit Gateway = nối mạng, không kiểm tra gói tin.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Persistent block storage, mã hóa, backup tự động | EBS encrypted + Data Lifecycle Manager |
| Xử lý file khi upload lên S3, rẻ, serverless | S3 event notification → Lambda |
| Phân tích chi phí theo instance type, ít công sức | Cost Explorer |
| Stateless, chịu gián đoạn, container, rẻ + ít vận hành | Spot trong EKS managed node group |
| EKS private, node không join / không pull image | VPC endpoints (EKS, ECR, S3...) |
| Firewall/IDS ảo, inspection VPC | Gateway Load Balancer + GWLB endpoint |
| ASG chậm đầu ngày, chi phí thấp nhất | Target tracking ngưỡng thấp + giảm cooldown |
| Tăng resilience cho EC2 lưu dữ liệu trên EBS | ALB + ASG multi-AZ + EFS |

---

### Câu 11: Persistent block storage với mã hóa và automated backup

**Tình huống:** Application cài trên EC2 cần persistent block storage volume, data phải mã hóa at rest, và phải có automated volume-level backups.

**Đáp án đúng: A) Use an encrypted Amazon EBS volume and use Data Lifecycle Manager to automate snapshots**

> **Lý do:** EBS là block storage persistent cho EC2. EBS hỗ trợ encryption at rest. AWS Data Lifecycle Manager (DLM) cho phép tự động hóa EBS snapshots theo lịch trình - đây chính xác là giải pháp cho volume-level automated backup.

**Tại sao các đáp án khác sai:**
- **B) Use an encrypted Amazon EFS filesystem** — EFS là file-level storage, không phải block storage.
- **C) Use server-side encryption on Amazon S3** — S3 là object-based storage, không phải block-based.
- **D) Use an encrypted Amazon EC2 instance store** — Instance store là non-persistent, data mất khi instance dừng.

---

### Câu 12: Xử lý log files với giải pháp serverless cost-effective

**Tình huống:** Solutions Architect thiết kế application xử lý log files từ S3 (1 GB mỗi file, xử lý ~40 giây). Cần giải pháp tiết kiệm chi phí nhất.

**Đáp án đúng: D) Write the log files to an Amazon S3 bucket. Create an event notification to invoke an AWS Lambda function that will process the files.**

> **Lý do:** S3 event notifications có thể trigger Lambda function khi object được tạo. Lambda là serverless - chỉ tính phí khi chạy, không cần quản lý infrastructure. Đây là giải pháp cost-effective và automated nhất.

**Tại sao các đáp án khác sai:**
- **A) Write the log files to an Amazon EC2 instance with EBS** — Không cost-effective vì phải duy trì EC2 instance.
- **B) Write the log files to an Amazon SQS queue** — Mỗi message SQS có giới hạn kích thước rất nhỏ (tối đa 1 MiB từ 8/2025, tài liệu cũ ghi 256 KB), không thể chứa file log 1 GB.
- **C) Create an event notification to invoke an Amazon ECS task** — S3 event notification chỉ gửi thẳng được tới Lambda, SQS, SNS hoặc EventBridge, không gọi trực tiếp ECS task. Muốn chạy ECS phải thêm EventBridge ở giữa, đồng thời phải dựng cluster và container image: nhiều việc và tốn hơn Lambda cho một job 40 giây.

---

### Câu 13: Phân tích chi phí EC2 theo instance type

**Tình huống:** Công ty nhận thấy chi phí EC2 tăng do vertical scaling của instance types. Cần tạo đồ thị so sánh 2 tháng gần nhất và phân tích in-depth với LEAST operational overhead.

**Đáp án đúng: B) Use Cost Explorer's granular filtering feature to perform an in-depth analysis of EC2 costs based on instance types.**

> **Lý do:** AWS Cost Explorer có tính năng granular filtering cho phép lọc billing data và vẽ đồ thị theo thời gian, dễ dàng phân tích chi phí theo instance type mà không cần setup thêm infrastructure hay viết code.

**Tại sao các đáp án khác sai:**
- **A) Use AWS Budgets to create a budget report** — Budgets dùng để set alerts khi vượt ngưỡng chi phí, không phải phân tích chi tiết.
- **C) Use graphs from the AWS Billing and Cost Management dashboard** — Dashboard không có granularity cần thiết.
- **D) Use AWS Cost and Usage Reports with QuickSight** — Có thể đạt được kết quả nhưng cần nhiều operational overhead hơn.

---

### Câu 14: Stateless workloads với chi phí tối thiểu trên EKS

**Tình huống:** Công ty tài chính muốn deploy end-of-day processing applications trên EC2 fleet. Applications stateless và có thể re-trigger khi failure. Cần minimize cost và operational overhead.

**Đáp án đúng: B) Use Spot Instances in an Amazon Elastic Kubernetes Service (Amazon EKS) managed node group.**

> **Lý do:** Đề có 2 yêu cầu: **rẻ nhất** và **ít vận hành nhất**. Về chi phí: app stateless và chạy lại được khi lỗi, nên chịu được việc Spot bị AWS thu hồi → dùng Spot (rẻ tới 90% so với On-Demand). Về vận hành: trong EKS managed node group, AWS tự tạo/cập nhật node, và khi một Spot node sắp bị thu hồi thì tự dựng node thay thế và di dời container sang, bạn không phải tự viết logic xử lý gián đoạn.

**Tại sao các đáp án khác sai:**
- **A) Use Spot Instances in an EC2 Auto Scaling group** — Rẻ ngang B, nhưng ASG thuần chỉ thay máy, không điều phối container: bạn phải tự lo việc đặt container lên máy, tự chuyển việc khi Spot bị thu hồi → nhiều vận hành hơn.
- **C) Use On-Demand Instances in an EC2 Auto Scaling group** — On-Demand đắt hơn nhiều so với Spot cho workloads có thể chịu được interruption.
- **D) Use On-Demand Instances in an Amazon EKS managed node group** — On-Demand không cost-effective cho end-of-day batch workloads.

---

### Câu 15: EKS private cluster nodes không join được cluster

**Tình huống:** Công ty cấu hình Amazon EKS control plane với private endpoint (public disabled), data plane trong private subnets. Nodes không thể join cluster.

**Đáp án đúng: D) Set up VPC endpoints for Amazon EKS and ECR to enable nodes to communicate with the control plane.**

> **Lý do:** Node trong private subnet không có đường ra internet, nên không gọi được các dịch vụ AWS mà nó cần để khởi động và đăng ký vào cluster, đặc biệt là **ECR** (để kéo container image). VPC endpoint tạo đường đi **riêng trong VPC** tới các dịch vụ này (EKS, ECR, và S3 gateway endpoint vì ECR lưu các layer image trên S3), giữ nguyên thiết kế private.

**Tại sao các đáp án khác sai:**
- **A) Modify the associated IAM role to include permissions to the AmazonEKSClusterPolicy** — Lỗi ở đây là **không có đường mạng**, thêm quyền IAM không tạo ra đường mạng. Hơn nữa AmazonEKSClusterPolicy dành cho role của cluster, không phải role của node.
- **B) Establish VPC peering connection for nodes to access the control plane** — Control plane do AWS quản lý, không phải một VPC của bạn để peering tới; peering cũng không giúp node gọi được ECR.
- **C) Move nodes to public subnet** — Vi phạm yêu cầu bảo mật ban đầu.

---

### Câu 16: Gateway Load Balancer cho virtual firewall inspection

**Tình huống:** Công ty luật có web application với virtual firewall appliance trong inspection VPC. Cần integrate để inspect toàn bộ traffic trước khi tới web server với LEAST operational overhead.

**Đáp án đúng: D) Deploy a Gateway Load Balancer in the inspection VPC. Create a Gateway Load Balancer endpoint to receive the incoming packets and forward the packets to the appliance.**

> **Lý do:** Gateway Load Balancer (GWLB) được thiết kế đặc biệt để deploy, scale và quản lý virtual appliances như firewalls, IDS/IPS. GWLB là transparent network gateway kết hợp với load balancing cho virtual appliances.

**Tại sao các đáp án khác sai:**
- **A) Create a Network Load Balancer** — NLB hoạt động ở Layer 4 (TCP/UDP), không dùng cho packet inspection.
- **B) Create an Application Load Balancer** — ALB hoạt động ở Layer 7 (HTTP/HTTPS), không dùng cho packet inspection.
- **C) Deploy a transit gateway** — Transit Gateway dùng để routing và kết nối networks/VPCs, không dùng cho packet inspection.

---

### Câu 17: Auto Scaling slow performance khi bắt đầu ngày làm việc

**Tình huống:** Ứng dụng nội bộ trên EC2 Auto Scaling (scale up 20 instances trong giờ làm việc, scale down 2 qua đêm). Nhân viên phàn nàn chậm khi bắt đầu ngày, tốt vào buổi sáng. Cần giải quyết với chi phí tối thiểu.

**Đáp án đúng: C) Implement a target tracking action triggered at a lower CPU threshold, and decrease the cooldown period.**

> **Lý do:** Vấn đề: sáng sớm tải tăng vọt nhưng ASG thêm máy quá chậm, tới giữa sáng mới đủ máy. Target tracking với **ngưỡng CPU thấp hơn** → ASG bắt đầu thêm máy sớm hơn, trước khi người dùng thấy chậm. **Giảm cooldown** → sau mỗi lần thêm máy, ASG không phải chờ lâu mới được thêm tiếp, nên đuổi kịp tải nhanh hơn. Vì vẫn scale theo tải thật, ngày nào ít người thì ít máy → rẻ hơn cách đặt cứng 20 máy theo lịch.

**Tại sao các đáp án khác sai:**
- **A) Implement a scheduled action that sets the desired capacity to 20 before office opens** — Không cost-effective, 20 instances chạy bất kể demand thực tế.
- **B) Implement a step scaling action** — AWS khuyến nghị target tracking thay vì step scaling cho hầu hết use cases.
- **D) Implement a scheduled action that sets min and max to 20** — Không cost-effective, luôn giữ 20 instances.

---

### Câu 18: Tăng resilience ứng dụng web EC2 Linux

**Tình huống:** Web application trên multiple EC2 Linux instances lưu data trên EBS volumes. Cần tăng resilience trong trường hợp failure.

**Đáp án đúng: C) Create an Application Load Balancer with Auto Scaling groups across multiple Availability Zones. Store data on Amazon EFS and mount a target on each instance.**

> **Lý do:** ALB với Auto Scaling group phân phối traffic và tự động thay thế instances khi failure. EFS là shared file system có thể mount trên nhiều EC2 instances từ nhiều AZs đồng thời - đảm bảo data consistency và high availability.

**Tại sao các đáp án khác sai:**
- **A) Launch EC2 instances in each AZ with EBS volumes** — Mỗi EBS chỉ thuộc một instance trong một AZ; instance hoặc AZ đó hỏng thì phần dữ liệu đó không instance khác nào đọc được. Không có tự động thay thế hay chia tải.
- **B) Mount an instance store on each EC2 instance** — Instance store là ephemeral (mất khi instance dừng hoặc hỏng) và không thể share, tức là kém resilient hơn cả hiện tại.
- **D) Store data using Amazon S3 One Zone-Infrequent Access** — "One Zone" nghĩa là dữ liệu chỉ nằm trong **một AZ**, AZ đó sập là mất truy cập: ngược với mục tiêu tăng resilience. Ngoài ra S3 là object storage, app đang dùng file trên đĩa phải sửa code.

---

## AWS Networking & Content Delivery

### Điểm cần nhớ

> **Bức tranh chung:** **VPC** là mạng riêng của bạn trên AWS, chia thành **public subnet** (có đường ra internet qua Internet Gateway) và **private subnet** (không ra internet trực tiếp). Câu hỏi networking trong đề này xoay quanh: (1) **cho máy private ra internet một chiều**, (2) **nối các mạng với nhau** (VPC ↔ VPC, VPC ↔ on-premises), (3) **kiểm soát ai xem được nội dung CloudFront**, (4) **đưa API/Lambda ra ngoài** một cách serverless.

#### Nhóm A: Ra internet và tường lửa

**Internet Gateway (IGW) + NAT Gateway**
- **IGW:** Cửa ra/vào internet của **cả VPC**, gắn vào **VPC** (không gắn vào subnet). Subnet nào có route `0.0.0.0/0 → IGW` thì là public subnet.
- **NAT Gateway:** Đặt trong **public subnet**; private subnet thêm route `0.0.0.0/0 → NAT`. Máy private **đi ra** được (tải update) nhưng internet **không gọi vào** được.
- **Ví von:** NAT như lễ tân gọi điện ra ngoài giúp bạn: bạn gọi ra được, người ngoài không gọi thẳng vào phòng bạn được.
- **Mẹo nhớ:** Cần **cả hai**: NAT Gateway tự nó cũng phải đi qua IGW mới ra được internet.

**Security Group (SG)**
- **Hiểu đơn giản:** Firewall **stateful** gắn vào từng instance/ENI. **Chỉ có rule allow**, không có deny (muốn deny thì dùng Network ACL).
- **Điểm mạnh:** Nguồn của rule có thể là **một SG khác** (vd SG của DB cho phép inbound từ SG của tầng app) → chỉ đúng tầng app vào được DB.
- **⚠️ Bẫy:** Qua VPC peering **khác region**, không tham chiếu được SG ID của bên kia → phải dùng **CIDR/IP**. Rule cho phép vào DB phải là **inbound ở SG phía DB** (phía nhận).

#### Nhóm B: Nối các mạng với nhau

**VPC Peering**
- **Hiểu đơn giản:** "Sợi cáp ảo" nối thẳng 2 VPC, khác account hay khác region đều được.
- **⚠️ Giới hạn:** **Không bắc cầu (non-transitive)**: A↔B và B↔C không có nghĩa A↔C. Nhiều VPC thì số kết nối tăng rất nhanh.

**Transit Gateway (TGW) + AWS RAM**
- **Hiểu đơn giản:** Một **router trung tâm (hub)**: mọi VPC và VPN chỉ cần nối vào hub là thấy nhau (**transitive routing**).
- **Ví von:** Như sân bay trung chuyển: mỗi thành phố chỉ cần một đường bay tới hub thay vì bay thẳng tới mọi thành phố khác.
- **Nhiều account:** Dùng **AWS Resource Access Manager (RAM)** để chia sẻ TGW cho các account khác attach VPC vào.
- **Chọn khi đề có:** "nhiều account, nhiều VPC", "transitive routing", "đơn giản hóa".

**Site-to-Site VPN + Virtual Private Gateway (VGW)**
- **Hiểu đơn giản:** Đường hầm mã hóa đi qua internet, nối on-premises với VPC. **VGW** là "đầu cắm" VPN phía AWS, gắn vào VPC; phía on-prem là customer gateway.
- **Chọn khi đề có:** "cần kết nối **nhanh**", "giao tiếp qua private IP với on-prem", chi phí thấp.
- **⚠️ Khác Direct Connect:** DX là đường truyền vật lý riêng, ổn định nhưng **mất nhiều tuần** để lắp đặt.

**Direct Connect + FSx for Windows (hybrid file share)**
- Có sẵn Direct Connect + Windows servers ở cả on-prem lẫn EC2 cần mount **cùng một file system** → **FSx for Windows File Server** (SMB), máy on-prem mount qua DX, EC2 mount trực tiếp.

#### Nhóm C: CloudFront: ai được xem nội dung

**Signed URL vs Signed Cookies**
- **Signed URL:** Một link có chữ ký, cấp quyền cho **một file**. Hợp khi chỉ chia sẻ vài file lẻ.
- **Signed Cookies:** Cookie có chữ ký đặt vào trình duyệt sau khi user đăng nhập, cấp quyền cho **nhiều file / cả thư mục** mà không phải đổi URL.
- **Chọn khi đề có:** "chỉ học viên đã đăng ký", "nhiều tài liệu", "subscriber" → signed cookies.
- **⚠️ Bẫy:** **S3 pre-signed URL** là của S3, cấp từng object một, không đi qua cơ chế kiểm soát của CloudFront. Encryption hay Field-Level Encryption **không quyết định ai được xem**.

**CloudFront Geo Restriction**
- **Hiểu đơn giản:** Chặn hoặc cho phép theo **quốc gia** của người xem: **allow list** (chỉ những nước này được xem) hoặc **block/deny list** (chặn những nước này). Người bị chặn nhận lỗi 403, có thể cấu hình **custom error page**.
- **Chọn khi đề có:** "phát hành theo từng khu vực", "người ngoài khu vực không được truy cập".

**Field-Level Encryption (FLE)**
- Mã hóa **một vài trường nhạy cảm** (vd số thẻ) trong request POST ngay tại edge. Chỉ để bảo vệ dữ liệu, không để kiểm soát quyền xem.

#### Nhóm D: API và ứng dụng serverless

**API Gateway + Lambda**
- **Hiểu đơn giản:** API Gateway tạo một **HTTPS endpoint công khai**, mỗi request sẽ gọi Lambda. Không có server, tự scale, trả theo request.
- **Chọn khi đề có:** "migrate API lên AWS" + "HA, scalable, cost-effective"; "third-party gọi webhook vào Lambda".
- **⚠️ Bẫy:** NLB không có Lambda làm target (ALB thì có). SNS topic và SQS queue không phải endpoint HTTP công khai để bên ngoài gọi webhook.

**API Gateway Canary Release**
- **Hiểu đơn giản:** Trong một stage, chuyển **một % nhỏ traffic** sang bản deploy mới (canary), theo dõi lỗi; ổn thì **promote** canary thành bản chính, lỗi thì tắt canary.
- **Ví von:** Như cho vài khách ăn thử món mới trước khi đưa vào thực đơn.
- **Chọn khi đề có:** "giảm ảnh hưởng tới user", "rollout dần", "update lớn cho API".

**Cognito User Pools vs Identity Pools**
- **User Pool:** **Danh bạ người dùng**: đăng ký, đăng nhập, quên mật khẩu (trả lời câu hỏi "bạn là ai?").
- **Identity Pool:** Đổi danh tính đã đăng nhập thành **AWS credentials tạm thời** để gọi thẳng dịch vụ AWS (trả lời "bạn được dùng tài nguyên AWS nào?").
- **Mẹo nhớ:** Login cho người chơi/người dùng app → **User Pool**.

**AWS Amplify Hosting**
- Host frontend web app (React, Vue...), tự build/deploy từ Git, **CloudFront có sẵn bên trong**, tích hợp dễ với Cognito. Hợp với "full serverless web app, ít vận hành".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Private subnet ra internet, không cho inbound | NAT Gateway (public subnet) + IGW gắn VPC |
| Nhiều account, nhiều VPC, transitive routing | Transit Gateway + chia sẻ qua RAM |
| Kết nối on-prem **nhanh chóng** qua private IP | Site-to-Site VPN + Virtual Private Gateway |
| Windows file share chung cho on-prem và EC2, có DX | FSx for Windows File Server qua Direct Connect |
| App ở region A gọi DB ở region B | VPC peering + route table + inbound rule theo IP ở SG của DB |
| Update API, rollout dần | API Gateway canary release |
| Chỉ người đã đăng ký xem nhiều file qua CloudFront | CloudFront signed cookies |
| Chặn/cho phép theo quốc gia | CloudFront geo restriction |
| Migrate API, HA + scalable + rẻ | API Gateway + Lambda |
| Third-party gọi webhook tới Lambda | API Gateway endpoint |
| Đăng nhập cho người dùng game/app | Cognito User Pool |

---

### Câu 19: Private subnet với outbound internet, không có inbound

**Tình huống:** Application trong private subnet cần outbound internet để download updates. Không muốn expose application với inbound connections.

**Đáp án đúng: D) Create a NAT gateway and attach an internet gateway to the VPC**

> **Lý do:** NAT Gateway trong public subnet cho phép instances trong private subnet có outbound internet. Internet Gateway phải gắn vào VPC để facilitate outbound connections. Instances trong private subnet không thể được reach trực tiếp từ internet nên an toàn với inbound.

**Tại sao các đáp án khác sai:**
- **A) Create a NAT gateway but do not attach an internet gateway** — Internet Gateway bắt buộc để có outbound connections hoạt động.
- **B) Attach an internet gateway to the private subnet** — Internet Gateway gắn vào VPC, không phải subnet.
- **C) Attach an internet gateway to the VPC but do not create a NAT gateway** — Không có NAT gateway, instances trong private subnet không thể download updates.

---

### Câu 20: Migrate API on-premises lên AWS với high availability và scalability

**Tình huống:** Công ty có API chạy trên Linux server on-premises muốn migrate lên AWS. Yêu cầu highly available, scalable và cost-effective.

**Đáp án đúng: C) Migrate the API to Amazon API Gateway and use AWS Lambda as the backend**

> **Lý do:** API Gateway + Lambda là giải pháp fully serverless - đáp ứng cả 3 yêu cầu: high availability (managed service), scalability (tự động scale), cost-effective (pay-per-use). Không cần quản lý servers.

**Tại sao các đáp án khác sai:**
- **A) Migrate to API Gateway and migrate the backend to Amazon EC2** — Backend vẫn là EC2: phải tự quản lý, trả tiền cả khi không có request, và một EC2 đơn lẻ không HA, không tự scale.
- **B) Migrate the API server to EC2 instances in Auto Scaling group with ALB** — Cách này HA và scale được, nhưng luôn phải chạy (và trả tiền) ít nhất vài EC2 kể cả lúc rảnh, cộng thêm việc vá OS; kém cost-effective hơn Lambda trả theo request.
- **D) Migrate the API to Amazon CloudFront** — Không thể migrate API lên CloudFront, CloudFront chỉ là CDN.

---

### Câu 21: Transitive routing giữa nhiều AWS accounts và VPCs

**Tình huống:** Công ty có nhiều AWS accounts, mỗi account có nhiều VPCs. Cần thiết lập routing giữa tất cả private subnets. Architecture phải đơn giản và hỗ trợ transitive routing.

**Đáp án đúng: B) Create an AWS Transit Gateway and share it with each account using AWS Resource Access Manager**

> **Lý do:** Transit Gateway hỗ trợ hub-and-spoke topology với transitive routing - đơn giản hóa network topology. AWS Resource Access Manager (RAM) cho phép chia sẻ Transit Gateway với các AWS accounts khác.

**Tại sao các đáp án khác sai:**
- **A) Create a transitive VPC peering connection** — VPC peering không hỗ trợ transitive connections.
- **C) Create an AWS Managed VPN between each VPC** — VPN giữa từng cặp VPC tạo thành mạng lưới chằng chịt (n VPC cần khoảng n×(n-1)/2 kết nối), vi phạm yêu cầu "kiến trúc đơn giản".
- **D) Create a hub-and-spoke topology with AWS App Mesh** — App Mesh dùng cho application-level networking của microservices, không phải network routing.

---

### Câu 22: VPN nhanh chóng cho EC2 communicate với on-premises

**Tình huống:** Application đã migrate lên EC2 nhưng phát hiện dependency cần communicate với on-premises server qua private IP. Cần provision connectivity nhanh chóng.

**Đáp án đúng: B) Configure a Virtual Private Gateway**

> **Lý do:** Virtual Private Gateway (VPG) là thành phần cần thiết để thiết lập AWS Managed Site-to-Site VPN. VPG đặt tại edge của VPC, cho phép kết nối nhanh chóng với on-premises qua private IP.

**Tại sao các đáp án khác sai:**
- **A) Setup an AWS Direct Connect connection** — Direct Connect mất nhiều tuần để provision, không "nhanh chóng".
- **C) Create an Amazon CloudFront distribution** — CloudFront là CDN, không dùng để kết nối private addresses đến on-premises.
- **D) Create an AWS Transit Gateway** — Transit Gateway kết nối VPCs và on-premises qua central hub, phức tạp hơn cần thiết cho use case đơn giản này.

---

### Câu 23: Windows File Server hybrid với Direct Connect

**Tình huống:** Công ty dùng Windows Servers muốn move một số file servers lên cloud, giữ một số on-premises, mounted cùng filesystem. Cần extremely low latency qua private network. Có Direct Connect sẵn.

**Đáp án đúng: C) Install an SMB client on to the on-premises servers and mount an Amazon FSx file system. Mount the same file system to the EC2 instances. Use the existing Direct Connect connection.**

> **Lý do:** Amazon FSx for Windows File Server hỗ trợ SMB protocol - native với Windows. Direct Connect cung cấp low latency private network connection. Cả on-premises servers và EC2 instances đều có thể mount cùng FSx file system.

**Tại sao các đáp án khác sai:**
- **A) Migrate all data to Amazon DynamoDB Local** — DynamoDB là NoSQL database, không phải Windows File Server.
- **B) Use Amazon S3 on Outposts with S3 File Gateway** — S3 là object storage; File Gateway chỉ "dịch" file thành object S3 và cache cục bộ, không phải một file system dùng chung có độ trễ cực thấp cho cả on-prem lẫn EC2. S3 on Outposts còn đòi mua thêm phần cứng Outposts đặt tại data center: quá cồng kềnh.
- **D) Install an NFS client and mount Amazon EFS** — EFS dùng NFS protocol, chỉ cho Linux clients, không native với Windows.

---

### Câu 24: Inter-region VPC peering với security group rules

**Tình huống:** Công ty logistics có web app ở us-west-2 và database ở eu-central-1 cần communicate securely.

**Đáp án đúng: B) Configure a VPC peering connection. Update the subnet route tables. Create an inbound rule in the eu-central-1 database security group that allows traffic from the us-west-2 application server IP addresses.**

> **Lý do:** VPC peering kết nối hai VPCs cross-region. Quan trọng: security groups không thể tham chiếu security group ID từ region khác - phải dùng IP addresses. Inbound rule cần ở phía database (eu-central-1) cho phép traffic từ application server IPs của us-west-2.

**Tại sao các đáp án khác sai:**
- **A) Create an inbound rule that references the security group ID of application servers in us-west-2** — Không thể tham chiếu security group từ region khác.
- **C) Create an inbound rule in the us-west-2 application security group** — Inbound rule phải ở phía nhận (database), không phải phía gửi.
- **D) Establish a transit gateway and reference security group ID from us-west-2** — Không thể tham chiếu security group từ region khác dù dùng Transit Gateway.

---

### Câu 25: Canary release deployment cho API Gateway

**Tình huống:** Công ty game muốn deploy update lớn cho API Gateway. Cần minimize impact lên existing users với gradual rollout và monitoring.

**Đáp án đúng: A) Use an API Gateway canary release deployment. Initially direct a small percentage of user traffic to the new API version. After API verification, promote the canary stage to the production stage.**

> **Lý do:** API Gateway canary release deployment cho phép route một phần nhỏ traffic đến version mới. Có thể monitor, sau đó tăng dần percentage hoặc rollback nếu có vấn đề. Sau khi verify, promote canary lên production.

**Tại sao các đáp án khác sai:**
- **B) Update the existing API directly and immediately direct all traffic** — Rủi ro cao nếu có bugs ảnh hưởng tất cả users.
- **C) Create a completely new API and redirect half the user traffic** — Không phải gradual rollout, 50% users ngay lập tức exposed.
- **D) Create a new version and use Route 53 to gradually shift DNS queries** — DNS changes có thể mất thời gian propagate, ít efficient hơn canary release.

---

### Câu 26: CloudFront signed cookies cho authenticated access

**Tình huống:** Online education platform dùng CloudFront để distribute course materials từ S3. Chỉ enrolled students được truy cập. Đôi khi cung cấp exclusive resources cho một số students.

**Đáp án đúng: D) Implement CloudFront signed cookies for authenticated students.**

> **Lý do:** CloudFront signed cookies kiểm soát access cho nhiều files/directories cùng lúc. Khi student xác thực thành công, set cookie trong browser. Cookie áp dụng cho tất cả files trong một hay nhiều directories - phù hợp khi cần grant access cho toàn bộ course materials.

**Tại sao các đáp án khác sai:**
- **A) Create and provide S3 pre-signed URLs to authenticated students** — S3 pre-signed URLs chỉ cho individual file access, không efficient cho nhiều files.
- **B) Utilize Amazon S3 object-level encryption** — Encryption bảo vệ data at rest, không kiểm soát ai có thể truy cập.
- **C) Implement CloudFront Field-Level Encryption** — FLE xử lý sensitive information trong POST requests, không dùng để kiểm soát access.

---

### Câu 27: Game platform serverless với user authentication (Chọn BA)

**Tình huống:** Công ty game muốn build cloud-based platform. Player activity unpredictable, có thể idle lâu. Chỉ players đã mua game được login. Cần cost-effective nhất. (Chọn BA)

**Đáp án đúng: A) Lambda + DynamoDB + API Gateway, C) AWS Cognito User Pools, và E) AWS Amplify với CloudFront**

> **Lý do:** Lambda + DynamoDB phù hợp cho unpredictable traffic (pay-per-use, scale-to-zero). Cognito User Pools cung cấp user directory với sign-up/sign-in cho game authentication. AWS Amplify với integrated CloudFront là cách hiệu quả nhất để serve frontend với global distribution.

**Tại sao các đáp án khác sai:**
- **B) ECS behind ALB with RDS** — ECS + RDS là overkill cho unpredictable, possibly idle traffic.
- **D) Use AWS Cognito Identity Pools to handle user authentication** — Identity Pools dùng để grant access to AWS resources, không phải user authentication.
- **F) Use Amazon S3 static web hosting with CloudFront** — Về kỹ thuật cũng chạy được, nhưng đề chỉ cho chọn 3. Amplify Hosting đã bao gồm CloudFront, tự build/deploy từ Git và tích hợp sẵn với Cognito, nên là lựa chọn trọn gói hơn, ít việc hơn cho một web app game.

---

### Câu 28: CloudFront geo-restriction theo region

**Tình huống:** Công ty podcast dùng CloudFront, muốn gradually introduce content theo regions. Listeners ngoài các region đã release không được truy cập.

**Đáp án đúng: A) Implement geographical restrictions on CloudFront content using a deny list and create a custom error message.**

> **Lý do:** Yêu cầu là chặn theo **vị trí địa lý** của người nghe. CloudFront geo restriction làm đúng việc đó: xác định quốc gia của người xem và chặn (hoặc chỉ cho phép) theo danh sách quốc gia. Người bị chặn nhận lỗi 403, và có thể cấu hình custom error page để giải thích. (Geo restriction hỗ trợ cả allow list lẫn deny list; trong 4 đáp án chỉ có A là kiểm soát theo địa lý.)

**Tại sao các đáp án khác sai:**
- **B) Control access with signed URLs and cookies** — Signed URLs/cookies không xét vị trí địa lý của users.
- **C) Encrypt the company's distributed content data** — Mã hóa không kiểm soát geographic access.
- **D) Create a new URL with expiration date-based access policy** — Time-based policy không kiểm soát geographic location.

---

### Câu 29: Expose Lambda function cho third-party webhook

**Tình huống:** Music streaming company cần expose Lambda function để third-party song feed có thể invoke qua webhook với LEAST operational complexity.

**Đáp án đúng: A) Generate an API Gateway endpoint for the Lambda function. Provide the API Gateway endpoint to the third party for the webhook.**

> **Lý do:** API Gateway tạo RESTful API endpoint để expose Lambda function ra internet. Chỉ cần cung cấp API Gateway endpoint URL cho third party là xong - giải pháp đơn giản nhất, không cần thêm infrastructure.

**Tại sao các đáp án khác sai:**
- **B) Deploy a Network Load Balancer to distribute requests to Lambda** — ALB có thể trigger Lambda nhưng NLB thì không. Thêm vào đó, NLB/ALB làm phức tạp hóa solution.
- **C) Create an Amazon SNS topic and link to Lambda. Provide SNS topic ARN** — SNS không expose public-facing endpoint cho third-party webhooks qua internet.
- **D) Create an SQS queue and connect to Lambda. Provide ARN** — SQS không thể được invoke trực tiếp từ internet.

---

## AWS Security, Identity, & Compliance

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi security trong đề này chia thành 4 loại: (1) **cấp quyền đúng cách** (IAM role, bucket policy, security group), (2) **mã hóa dữ liệu** (KMS), (3) **chặn tấn công web** (WAF, Shield, Firewall Manager), (4) **phát hiện và cảnh báo** (CloudTrail, Config, EventBridge, Macie). Nguyên tắc chung khi chọn đáp án: ưu tiên tính năng có sẵn của AWS hơn là tự viết Lambda/script.

#### Nhóm A: Cấp quyền đúng cách

**IAM Role cho EC2 (instance profile)**
- **Hiểu đơn giản:** Gắn một role vào EC2; app trên máy tự nhận **credentials tạm thời, tự xoay vòng** (qua STS). Không có access key nào nằm trên máy.
- **Chọn khi đề có:** "EC2 cần truy cập S3/DynamoDB", "most secure". Kèm **least privilege** (chỉ cấp đúng quyền cần).
- **⚠️ Bẫy:** Tạo IAM user cho app, hay lưu access key trên EC2 đều là sai. Bucket ACL không nhận "EC2 instance ID" làm grantee.

**aws:PrincipalOrgID trong bucket policy**
- **Hiểu đơn giản:** Một điều kiện trong bucket policy: "chỉ cho phép người gọi thuộc **organization có ID này**". Viết một dòng thay cho cả danh sách account ID.
- **Điểm hay:** Account mới vào hay rời organization thì policy tự đúng, không phải sửa.
- **⚠️ Khác `aws:PrincipalOrgPaths`:** dùng để giới hạn tới **một OU cụ thể** → chi tiết hơn mức cần thiết khi đề chỉ nói "cả organization".

**Security Group tham chiếu Security Group**
- Rule inbound của DB: "cho phép từ **SG của tầng app**" → chỉ instance mang SG đó vào được DB, frontend/internet thì không.
- **⚠️ Bẫy:** SG **không có deny rule** (deny dùng Network ACL). VPC peering là nối giữa các VPC, không dùng cho các subnet trong cùng VPC.

#### Nhóm B: Mã hóa

**KMS + S3 + Athena**
- **KMS:** Dịch vụ quản lý khóa mã hóa. Bật SSE-KMS cho bucket → mọi object được mã hóa at rest.
- **Athena:** Chạy **SQL trực tiếp trên file trong S3** (CSV, JSON, Parquet...), serverless, trả tiền theo lượng dữ liệu quét. Đọc được dữ liệu SSE-KMS nếu có quyền dùng khóa.
- **Chọn khi đề có:** "query bằng SQL" + "dữ liệu trên S3" + "fully serverless".

**EKS secrets encryption bằng KMS**
- **Hiểu đơn giản:** Kubernetes lưu Secrets trong etcd. Bật tính năng này thì EKS dùng **KMS key của bạn** để mã hóa lớp ngoài (envelope encryption) cho các Secrets.
- **⚠️ Lưu ý:** Tính năng này mã hóa **Secrets**, không mã hóa ConfigMaps → dữ liệu nhạy cảm (password, API key) nên đặt trong Secrets.
- **⚠️ Bẫy:** Secrets Manager là nơi lưu secret riêng, không mã hóa thứ đang nằm trong etcd; EFS CSI driver chỉ để mount EFS.

#### Nhóm C: Chặn tấn công web

**AWS WAF**
- **Hiểu đơn giản:** Firewall tầng ứng dụng (layer 7), đọc nội dung HTTP request để chặn **SQL injection, XSS**, chặn theo IP, rate limit...
- **Gắn được vào:** **CloudFront, ALB, API Gateway (REST API), AppSync, Cognito user pool** và một số dịch vụ khác. **Không** gắn được vào **NLB** hay **Classic Load Balancer**.
- **Chọn khi đề có:** "SQL injection", "cross-site scripting (XSS)".

**AWS Shield**
- **Hiểu đơn giản:** Chống **DDoS** (tấn công làm ngập băng thông/kết nối). Shield Standard miễn phí, tự bật; Shield Advanced trả phí, bảo vệ sâu hơn.
- **⚠️ Bẫy:** Shield **không** chặn SQL injection hay XSS. Thấy SQLi/XSS → WAF.

**AWS Firewall Manager**
- **Hiểu đơn giản:** "Bảng điều khiển trung tâm" để đặt một bộ rule WAF (và Shield Advanced, security group, Network Firewall...) rồi **tự áp xuống nhiều account, nhiều resource**, kể cả resource tạo sau này.
- **Điều kiện:** Cần **AWS Organizations**. Policy được tạo **theo từng region**.
- **Chọn khi đề có:** "centrally", "nhiều account/region", "least administrative effort" với WAF.

#### Nhóm D: Phát hiện và cảnh báo

**CloudTrail vs Config**
- **CloudTrail:** Ghi **ai gọi API gì, lúc nào, từ IP nào** (kể cả đăng nhập console). Trả lời câu hỏi "**ai đã làm gì?**".
- **Config:** Ghi **cấu hình của resource thay đổi ra sao theo thời gian** và kiểm tra có tuân thủ rule không. Trả lời "**resource này trông như thế nào, đổi khi nào?**".
- **Mẹo nhớ:** Trail = dấu vết hành động; Config = ảnh chụp cấu hình. CloudWatch = metrics/logs hiệu năng.

**EventBridge + SNS: cảnh báo khi có API call cụ thể**
- **Cách hoạt động:** API call được CloudTrail ghi lại cũng được đẩy thành event vào EventBridge. Tạo **rule** khớp đúng `eventName` (vd `CreateImage`) → **target SNS topic** → gửi email/SMS. Không cần viết code.
- **⚠️ Bẫy:** CloudTrail chỉ giao log vào S3/CloudWatch Logs, không giao thẳng vào SQS. Athena là để query, không để cảnh báo real-time.

**Amazon Macie**
- **Hiểu đơn giản:** Quét object trong **S3** bằng machine learning + mẫu nhận dạng để tìm **dữ liệu nhạy cảm**: PII, PHI (thông tin sức khỏe), thông tin tài chính, credentials.
- **Loại finding cần nhớ:** `SensitiveData:S3Object/Personal` (PII **và PHI**), `/Financial`, `/Credentials`, `/CustomIdentifier`, `/Multiple`. **Không có** loại riêng tên `/Health`.
- **Cách hoạt động:** Finding tự đẩy vào **EventBridge** → rule lọc theo loại finding → gửi tới SNS/Lambda để báo cho đội compliance.
- **⚠️ Khác Security Hub:** Security Hub **gom finding** từ nhiều dịch vụ để xem tập trung, nó không tự đọc nội dung file để tìm PHI.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Mã hóa + query SQL dữ liệu S3, serverless | SSE-KMS + Athena |
| Track config changes + ghi lại API calls | Config + CloudTrail |
| Chỉ account trong Organization được vào bucket | `aws:PrincipalOrgID` trong bucket policy |
| SQLi/XSS cho API Gateway nhiều region, ít công quản trị | Firewall Manager + WAF rules tập trung |
| SQLi/XSS cho web server | ALB + AWS WAF |
| DDoS | AWS Shield |
| DB chỉ cho tầng app truy cập | SG của DB allow inbound từ SG của app |
| EC2 truy cập S3 an toàn nhất | IAM role (instance profile) + least privilege |
| Cảnh báo khi một API cụ thể được gọi | EventBridge rule → SNS |
| Tìm PII/PHI trong S3 | Macie (finding `SensitiveData:S3Object/Personal`) |
| Mã hóa Kubernetes Secrets trên EKS | EKS secrets encryption với KMS key |

---

### Câu 30: Encrypt và query serverless S3 data

**Tình huống:** Application phân tích ảnh, lưu demographic data vào CSV file trên S3 bucket. Data phải mã hóa at rest và có thể query bằng SQL. Giải pháp phải fully serverless.

**Đáp án đúng: B) Use AWS KMS encryption keys for the S3 bucket and use Amazon Athena to query the data.**

> **Lý do:** AWS KMS cung cấp encryption at rest cho S3. Amazon Athena là serverless query service cho phép analyze data trong S3 bằng standard SQL. Athena hỗ trợ encrypted data sử dụng KMS. Cả hai đều serverless - không cần quản lý infrastructure.

**Tại sao các đáp án khác sai:**
- **A) Use Amazon S3 server-side encryption and use Amazon RedShift Spectrum** — Spectrum là tính năng của Redshift: phải có sẵn một Redshift cluster (data warehouse) chạy liên tục mới dùng được, quá nặng và không fully serverless chỉ để query vài file CSV.
- **C) Use AWS KMS and use Amazon Managed Service for Apache Flink** — Flink dùng để analyze real-time streaming data trong Kinesis, không phải S3 data.
- **D) Use Amazon S3 server-side encryption and Amazon QuickSight** — QuickSight là interactive dashboard, không phải query service.

---

### Câu 31: Compliance: tracking config changes và API calls

**Tình huống:** Công ty media lo về compliance, governance, auditing, security. Cần track configuration changes và record API call history.

**Đáp án đúng: B) Use AWS Config to track configuration changes and AWS CloudTrail to record API calls.**

> **Lý do:** AWS Config tracks changes trong configuration của AWS resources. AWS CloudTrail records API calls bao gồm user identity, source IP, request parameters và response - đây chính xác là "who logged in and which API calls they made".

**Tại sao các đáp án khác sai:**
- **A) Use AWS CloudTrail to track configuration changes and AWS Config to record API calls** — Ngược lại hoàn toàn - Config theo dõi configuration, CloudTrail theo dõi API calls.
- **C) Use AWS Config to track changes and Amazon CloudWatch to record API calls** — CloudWatch dùng cho performance monitoring, không track API calls.
- **D) Use AWS CloudTrail to track configuration changes and CloudWatch to record API calls** — CloudTrail không track configuration changes.

---

### Câu 32: Restricting S3 bucket access to AWS Organizations

**Tình huống:** Solutions Architect cần restrict S3 bucket chỉ cho users trong accounts thuộc organization trong AWS Organizations. Cần LEAST operational overhead.

**Đáp án đúng: A) Add the aws:PrincipalOrgID global condition key with a reference to the organization ID to the S3 bucket policy.**

> **Lý do:** `aws:PrincipalOrgID` là condition key trong resource-based policy cho phép chỉ định Organization ID. Khi accounts được thêm/xóa khỏi organization, policy tự động áp dụng đúng mà không cần manual update.

**Tại sao các đáp án khác sai:**
- **B) Create an OU for each department and add aws:PrincipalOrgPaths** — `aws:PrincipalOrgPaths` đảm bảo requester thuộc specific OU/root, phức tạp hơn cần thiết.
- **C) Use AWS CloudTrail to monitor events and update S3 bucket policy accordingly** — CloudTrail monitor events nhưng solution này yêu cầu workflow phức tạp để update bucket policy.
- **D) Tag each user and add aws:PrincipalTag** — Phải gắn tag cho **từng user** trong mọi account và giữ tag luôn đúng khi có user mới: nhiều công sức, dễ sót. Trái yêu cầu least operational overhead.

---

### Câu 33: WAF multi-region với least administrative effort

**Tình huống:** Công ty tài chính có API Gateway serverless ở us-east-1 và eu-west-1. Cần bảo vệ chống SQL injection và XSS với LEAST administrative effort.

**Đáp án đúng: B) Set up AWS Firewall Manager in both Regions. Centrally configure AWS WAF rules.**

> **Lý do:** AWS Firewall Manager quản lý centralized các protection (WAF, Shield, Network Firewall) qua nhiều accounts và resources. Cấu hình một lần, tự động apply cho tất cả accounts và resources. AWS WAF bảo vệ chống SQL injection và XSS. (Policy của Firewall Manager tạo theo từng region nên đáp án ghi "in both Regions"; dịch vụ này yêu cầu AWS Organizations.)

**Tại sao các đáp án khác sai:**
- **A) Set up AWS WAF in both Regions and associate Regional web ACLs** — Cần quản lý rules riêng cho mỗi region, administrative effort cao hơn.
- **C) Set up AWS Shield in both Regions** — Shield bảo vệ chống DDoS (Layer 3/4), không phải SQL injection hay XSS.
- **D) Set up AWS Shield in one of the Regions** — Shield không phù hợp cho SQL injection và XSS, thiếu coverage.

---

### Câu 34: Security group cho database layer trong 3-tier app

**Tình huống:** 3-tier web app với frontend ở public subnet, application middleware và database ở private subnets. Database chỉ được access từ application layer.

**Đáp án đúng: C) Create a security group that allows inbound traffic from the security group that is assigned to instances in the private subnets. Attach the security group to the DB instances.**

> **Lý do:** Security groups stateful, cho phép reference security group ID khác. Cho phép inbound từ security group của application layer đảm bảo chỉ application layer (không phải frontend hay internet) có thể kết nối database.

**Tại sao các đáp án khác sai:**
- **A) Create a new route table that excludes route to public subnets** — Sẽ phá vỡ routing trong VPC.
- **B) Create a security group that denies inbound traffic from public subnet security group** — Security groups không hỗ trợ deny rules (dùng NACLs cho deny).
- **D) Create VPC peering connections between subnets** — VPC peering dùng để kết nối nhiều VPCs, không phải các subnets trong cùng VPC.

---

### Câu 35: Grant EC2 access to S3 securely

**Tình huống:** Công ty lưu small files trên S3. Application trên EC2 cần permissions để access và process files. Cách nào MOST securely grant access?

**Đáp án đúng: B) Create an IAM role with least privilege permissions and attach it to the EC2 instance profile.**

> **Lý do:** IAM roles sử dụng short-lived credentials (AWS STS), không lưu trữ access keys trên instance. IAM role gắn vào instance profile là best practice bảo mật. Principle of least privilege đảm bảo chỉ cấp quyền tối thiểu cần thiết.

**Tại sao các đáp án khác sai:**
- **A) Create a bucket ACL with the EC2 instance ID as a grantee** — Không thể cấu hình EC2 instance ID trên bucket ACL.
- **C) Create an IAM user for the application with specific permissions** — Instances nên dùng IAM Roles, không phải user accounts.
- **D) Generate access keys and store the credentials on the EC2 instance** — Lưu credentials trên EC2 là bad practice bảo mật.

---

### Câu 36: Alert khi EC2 CreateImage API được gọi

**Tình huống:** Công ty tài chính cần capture AWS API calls và send alerts khi Amazon EC2 CreateImage API operation được gọi. LEAST operational overhead.

**Đáp án đúng: C) Create an Amazon EventBridge rule for the CreateImage API call. Configure the target as an Amazon SNS topic to send an alert when a CreateImage API call is detected.**

> **Lý do:** EventBridge có thể trigger dựa trên CloudTrail API calls. Tạo rule cho CreateImage API call, target là SNS topic để gửi alert. Giải pháp này không cần viết code, minimal setup.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda function to query CloudTrail logs** — Cần viết và maintain custom code, more operational overhead.
- **B) Configure AWS CloudTrail with SNS notification, use Athena to query** — SNS notification của CloudTrail chỉ báo "có file log mới được ghi vào S3", không báo riêng CreateImage. Còn Athena là công cụ query thủ công, không tự bắn cảnh báo real-time.
- **D) Configure SQS FIFO queue as target for CloudTrail logs** — Không thể cấu hình CloudTrail logs gửi trực tiếp tới SQS queue.

---

### Câu 37: PHI detection trong S3 với HIPAA compliance

**Tình huống:** Healthcare company lưu patient records trên S3. Cần tự động detect PHI trong S3 và notify compliance team.

**Đáp án đúng: A) Use Amazon Macie with Lambda to filter 'SensitiveData:S3Object/Personal'** *(bản gốc đánh dấu C; đã sửa, xem giải thích)*

> **Lý do:** Cần 2 việc: **tìm PHI trong S3** và **báo cho đội compliance**. Dịch vụ tìm dữ liệu nhạy cảm trong S3 là **Amazon Macie** → loại B, D. Điểm quyết định giữa A và C là **tên loại finding**: theo tài liệu Macie, PHI (vd số bảo hiểm y tế, mã định danh y tế) được báo dưới loại **`SensitiveData:S3Object/Personal`** (gồm cả PII và PHI). Macie **không có** loại finding `SensitiveData:S3Object/Health`. Vì vậy A lọc đúng loại finding chứa PHI rồi dùng Lambda gửi thông báo; còn bộ lọc của C sẽ không bao giờ khớp với finding nào, đội compliance không nhận được gì.

**Tại sao các đáp án khác sai:**
- **C) Use Amazon Macie. Create an Amazon EventBridge rule to filter the 'SensitiveData:S3Object/Health' event type from Macie findings and trigger an Amazon SES notification to the compliance team.** — Đúng hướng (Macie + EventBridge) nhưng lọc theo loại finding `/Health` không tồn tại, nên rule không bao giờ chạy. Ngoài ra SES không phải target có sẵn của EventBridge (target hay dùng để gửi thông báo là SNS). *(Một số bộ đề cũ chấm C là đáp án; theo tài liệu AWS hiện tại thì A mới đúng.)*
- **B) Use AWS Security Hub with EventBridge** — Security Hub không offer data-specific detection như PHI trong S3 objects.
- **D) Use AWS Security Hub with Lambda** — Sai service và cần custom code.

---

### Câu 38: Bảo vệ Kubernetes Secrets trong EKS bằng KMS

**Tình huống:** Công ty phát triển microservices trên EKS. Cần encrypt sensitive configuration data (database credentials, API keys) stored in Kubernetes ConfigMaps và Secrets.

**Đáp án đúng: B) Create a new AWS Key Management Service (AWS KMS) key. Enable Amazon EKS KMS secrets encryption on the Amazon EKS cluster.**

> **Lý do:** Amazon EKS hỗ trợ envelope encryption của Kubernetes secrets sử dụng AWS KMS customer managed keys. Đây là cách trực tiếp nhất để encrypt data trong etcd key-value store của Kubernetes. (Lưu ý: tính năng này mã hóa Secrets chứ không mã hóa ConfigMaps, nên credentials và API key cần được đặt trong Secrets.)

**Tại sao các đáp án khác sai:**
- **A) Implement AWS Secrets Manager and integrate with EKS** — Secrets Manager lưu và quản lý secrets nhưng không trực tiếp encrypt Kubernetes Secrets trong etcd.
- **C) Create EKS cluster with default options and use EFS CSI driver** — EFS CSI driver dùng để mount EFS volumes, không encrypt Kubernetes secrets.
- **D) Use Amazon S3 to store all sensitive data with KMS encryption** — S3 không có cách để trực tiếp encrypt Kubernetes ConfigMaps và Secrets trong etcd.

---

### Câu 39: XSS protection cho web application

**Tình huống:** Web application 2-tier vừa launch. Web server layer có thể vulnerable to cross-site scripting (XSS) attacks. Cần remediate.

**Đáp án đúng: C) Create an Application Load Balancer. Put the web layer behind the load balancer and enable AWS WAF.**

> **Lý do:** AWS WAF có thể được enable trực tiếp trên Application Load Balancer. WAF tạo cross-site scripting match conditions để inspect các phần của web requests (URI, query string) để phát hiện malicious scripts.

**Tại sao các đáp án khác sai:**
- **A) Create a Classic Load Balancer and enable AWS WAF** — AWS WAF không hoạt động với Classic Load Balancer.
- **B) Create a Network Load Balancer and enable AWS WAF** — AWS WAF không hoạt động với Network Load Balancer.
- **D) Create an Application Load Balancer and use AWS Shield Standard** — Shield bảo vệ chống DDoS attacks (Layer 3/4), không phải XSS attacks.

---

## AWS Storage

### Điểm cần nhớ

> **Bức tranh chung:** AWS có 3 kiểu lưu trữ: **block** (EBS, như ổ cứng gắn vào một máy), **file** (EFS, FSx, như ổ mạng dùng chung nhiều máy), **object** (S3, lưu từng file qua API HTTP). Câu hỏi storage trong đề này chủ yếu là: **file share dùng chung thì chọn loại nào**. Quy tắc gốc: **Windows / SMB → FSx for Windows; Linux / NFS → EFS**.

#### Nhóm A: File storage dùng chung

**Amazon FSx for Windows File Server**
- **Hiểu đơn giản:** "Windows file server" do AWS quản lý: nói giao thức **SMB**, tích hợp **Active Directory**, hỗ trợ **DFS Namespaces (DFSN)**, quyền NTFS.
- **HA:** Chọn **Multi-AZ** để có bản standby ở AZ khác, tự failover.
- **Chọn khi đề có:** "Windows", "SMB", ".NET / SQL Server trên Windows", "DFSN", "Active Directory", "NAS SMB on-prem".
- **⚠️ Bẫy:** EFS **không** dùng cho Windows (EFS là NFS). FSx for **Lustre** là cho HPC/ML trên Linux, không phải Windows.

**Amazon EFS**
- **Hiểu đơn giản:** Ổ mạng **NFS** dùng chung cho **Linux** (EC2, ECS, EKS, Lambda), tự co giãn dung lượng, nhiều máy ở nhiều AZ mount cùng lúc.
- **Tính chất file system thật:** **strong consistency** và **file locking**: máy này ghi xong, máy kia đọc thấy ngay.
- **Standard vs One Zone:** Bản **Standard (Regional)** lưu dữ liệu trên nhiều AZ, tạo được **mount target ở mỗi AZ**. Bản One Zone chỉ nằm trong 1 AZ.
- **Sang region khác:** Dùng **EFS Replication** (thiết kế RPO 15 phút cho hầu hết file system) hoặc **AWS Backup** copy bản backup sang region khác.
- **Chọn khi đề có:** "shared storage cho Auto Scaling group / nhiều AZ", "container ECS cần file system chung", "Linux".

**Các FSx khác (để loại đáp án)**
- **FSx for Lustre:** cực nhanh cho HPC, ML, Linux.
- **FSx for NetApp ONTAP / OpenZFS:** hợp khi đang dùng NetApp ONTAP hay ZFS và muốn giữ nguyên tính năng. Đề không nhắc tới thì thường là đáp án nhiễu.

**Storage Gateway / S3 File Gateway**
- **Hiểu đơn giản:** Cầu nối cho **máy on-premises** dùng storage AWS: File Gateway cho phép mount S3 như một ổ NFS/SMB, có cache cục bộ.
- **⚠️ Bẫy:** Đây là giải pháp hybrid cho on-prem, không phải file system dùng chung tốt nhất cho EC2 trong AWS.

#### Nhóm B: EBS nâng cao

**EBS Fast Snapshot Restore (FSR)**
- **Vấn đề:** Bình thường volume tạo từ snapshot được nạp dữ liệu **dần dần** từ S3: lần đầu đọc block nào thì block đó chậm.
- **FSR:** Bật trên snapshot (cho từng AZ) → volume tạo ra **đạt full performance ngay lập tức**, không cần "làm nóng". Tốn phí theo giờ cho mỗi AZ bật FSR.
- **Chọn khi đề có:** "clone dữ liệu production sang test", "cần I/O cao ngay", "giảm thời gian clone".

**EBS Multi-Attach**
- Cho **nhiều instance cùng gắn một volume** (chỉ io1/io2, và chỉ trong **cùng một AZ**). Không dùng được cho ASG trải nhiều AZ.

#### Nhóm C: Đưa file lớn ra khỏi database

**S3 cho blob/tài liệu + database chỉ giữ metadata**
- **Vấn đề:** Nhét file (blob) vào database làm DB phình to, chậm, và storage DB (EBS Provisioned IOPS, Multi-AZ x2) đắt hơn S3 nhiều.
- **Cách làm:** Lưu file lên **S3**, database chỉ lưu **metadata + key của object**.
- **⚠️ Bẫy:** DynamoDB giới hạn **400 KB mỗi item**, không chứa nổi tài liệu vài MB.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| NAS SMB on-prem → managed + công cụ migrate | FSx for Windows + DataSync |
| Windows, .NET/SQL Server, file share HA | FSx for Windows File Server Multi-AZ |
| Clone EBS production sang test, I/O cao ngay | EBS Fast Snapshot Restore |
| ECS cần file system chung, mount mỗi AZ, DR khác region | EFS Standard (+ AWS Backup / EFS Replication) |
| DB phình to vì lưu file/blob | Chuyển file sang S3, DB giữ metadata |
| Shared storage cho ASG nhiều AZ, strong consistency | EFS |
| HPC, ML trên Linux | FSx for Lustre |

---

### Câu 40: NAS SMB data migration lên AWS managed service

**Tình huống:** Lượng lớn data lưu trên NAS on-premises, accessed qua SMB protocol. Cần managed service để host filesystem và tool tự động hóa migration.

**Đáp án đúng: C) Migrate the data to Amazon FSx for Windows File Server using AWS DataSync.**

> **Lý do:** FSx for Windows File Server là fully managed service hỗ trợ SMB protocol - phù hợp nhất cho use case này. AWS DataSync có thể di chuyển large amounts of data từ on-premises SMB file servers lên FSx for Windows.

**Tại sao các đáp án khác sai:**
- **A) Migrate the data to Amazon EFS using the AWS Server Migration Service** — EFS dùng NFS protocol cho Linux, không SMB. SMS dùng để migrate VMs, không data (SMS cũng đã ngừng hoạt động, thay bằng AWS Application Migration Service).
- **B) Migrate to Amazon FSx for Lustre** — FSx for Lustre dùng cho HPC và Linux workloads, không phải Windows SMB.
- **D) Migrate to Amazon S3 using Snowball Edge** — S3 là object store, không phù hợp để host SMB filesystem.

---

### Câu 41: Shared filesystem cho Windows workloads trên EC2

**Tình huống:** Công ty có .NET application servers và SQL Server databases trên EC2 Windows Server 2016. Cần shared file system highly available, durable, với high throughput và IOPS.

**Đáp án đúng: C) Extend the file share environment to Amazon FSx for Windows File Server with a Multi-AZ configuration. Migrate all the data to FSx for Windows File Server.**

> **Lý do:** FSx for Windows File Server là fully managed Windows-native file system. Multi-AZ deployment cung cấp high availability. FSx tích hợp sâu với Active Directory, IAM, KMS và cung cấp performance cao cho Windows workloads.

**Tại sao các đáp án khác sai:**
- **A) Migrate all the data to Amazon S3** — S3 không phải native file system cho Windows workloads.
- **B) Set up an Amazon S3 File Gateway** — File Gateway là cầu nối để máy **on-premises** dùng S3; dữ liệu cuối cùng vẫn là object S3, không phải Windows file system có throughput/IOPS cao và HA như đề yêu cầu cho EC2.
- **D) Extend to Amazon EFS with Multi-AZ** — EFS chỉ hỗ trợ NFS (Linux), không hỗ trợ SMB cho Windows.

---

### Câu 42: EBS Fast Snapshot Restore cho clone production data

**Tình huống:** Công ty muốn clone large amounts of production data (EBS volumes) vào test environment trong cùng region. Cần high I/O performance, không ảnh hưởng production. Cần minimize clone time.

**Đáp án đúng: D) Take EBS snapshots. Turn on the EBS fast snapshot restore feature on the EBS snapshots. Restore the snapshots into new EBS volumes. Attach the new EBS volumes to EC2 instances in the test environment.**

> **Lý do:** EBS Fast Snapshot Restore (FSR) tạo volume từ snapshot được fully initialized ngay khi tạo. Không có I/O latency khi truy cập blocks lần đầu. Volumes khởi tạo với FSR cung cấp full provisioned performance ngay lập tức.

**Tại sao các đáp án khác sai:**
- **A) Restore snapshots onto EC2 instance store volumes** — Không thể restore EBS snapshots sang instance store volumes.
- **B) Configure EBS Multi-Attach** — Multi-Attach cho phép nhiều instances dùng cùng volume (cùng AZ), không giúp với cloning requirement.
- **C) Create and initialize new EBS volumes before restoring** — Cách này lâu hơn và không đảm bảo consistent performance như FSR.

---

### Câu 43: EFS cho microservices ECS với cross-region replication

**Tình huống:** Microservices trên ECS cần resilient shared filesystem, có thể restore sang different region với RPO 2 giờ. Cần mount target trong mỗi AZ. Dùng AWS Backup cho cross-region replication.

**Đáp án đúng: C) Amazon Elastic File System (Amazon EFS) with the Standard storage class.**

> **Lý do:** Ghép từng yêu cầu: (1) **shared filesystem cho container ECS** → EFS, vì ECS gắn EFS làm volume trực tiếp trong task definition; (2) **mount target trong mỗi AZ** → bản **Standard** (Regional), dữ liệu lưu trên nhiều AZ, khác bản One Zone chỉ có 1 AZ; (3) **restore sang region khác với RPO 2 giờ, dùng AWS Backup** → AWS Backup chụp EFS theo lịch và copy bản backup sang region khác. EFS còn có tính năng Replication gốc (thiết kế RPO 15 phút cho hầu hết file system) nếu cần RPO thấp hơn.

**Tại sao các đáp án khác sai:**
- **A) Amazon FSx for Windows File Server** — Đây là file system SMB cho Windows; container ECS chạy Linux dùng NFS, nên không phải lựa chọn tự nhiên.
- **B) Amazon FSx for NetApp ONTAP** — Phù hợp khi đang dùng NetApp ONTAP và cần giữ tính năng của nó; đề không có yêu cầu đó, lại phải tự chọn dung lượng và throughput → nhiều việc hơn EFS.
- **D) Amazon FSx for OpenZFS** — Chỉ hợp khi cần đúng tính năng của ZFS; với yêu cầu chung là file system NFS dùng chung cho ECS thì EFS đơn giản và tích hợp sẵn hơn.

---

### Câu 44: Offload large blobs từ RDS sang S3

**Tình huống:** Công ty có 2-tier app với RDS Oracle Multi-AZ, 12 TB EBS storage. Documents lưu dưới dạng blobs (avg 6 MB) trong database. Database size tăng làm giảm performance và tăng cost. Cần highly available và cost-effective.

**Đáp án đúng: C) Set up an Amazon S3 bucket. The application should be updated to use S3 buckets to store documents. Store the object metadata in the existing database.**

> **Lý do:** S3 là ideal cho Write Once Read Many (WORM) applications và blob storage. Lưu blobs trong database làm database phình to và giảm performance. Di chuyển blobs sang S3 và chỉ giữ metadata trong database sẽ giảm database size, cải thiện performance và giảm storage cost đáng kể.

**Tại sao các đáp án khác sai:**
- **A) Reduce the size of the RDS DB instance with Magnetic storage** — Giảm instance size chỉ giảm performance, Magnetic storage cũ kỹ.
- **B) Increase the RDS DB instance size with Provisioned IOPS** — Tăng cost mà không giảm database size.
- **D) Create a table in Amazon DynamoDB** — Mỗi item DynamoDB tối đa 400 KB, không chứa nổi tài liệu trung bình 6 MB; và lưu dữ liệu lớn trên DynamoDB cũng đắt hơn S3 nhiều.

---

### Câu 45: Shared storage cho EC2 Auto Scaling group với strong consistency

**Tình huống:** Web application chạy trên EC2 Auto Scaling group qua nhiều AZs. Cần shared storage với strong consistency. Content được update thường xuyên. LEAST amount of effort.

**Đáp án đúng: B) Create an Amazon Elastic File System (Amazon EFS) file system and mount it on the individual Amazon EC2 instances.**

> **Lý do:** EFS là fully-managed file system cho EC2. Supports file system access semantics bao gồm strong consistency và file locking. Có thể mount trên nhiều EC2 instances từ nhiều AZs đồng thời - giải pháp shared storage lý tưởng.

**Tại sao các đáp án khác sai:**
- **A) Create an Amazon S3 bucket and use CloudFront** — Cần reprogramming để dùng S3 API thay vì file system API, more effort.
- **C) Create a shared Amazon EBS volume** — EBS Multi-Attach chỉ cho instances trong cùng AZ, không phù hợp cho multi-AZ requirement.
- **D) Create a volume gateway using AWS Storage Gateway** — Storage Gateway dùng on-premises, không phải cho EC2 instances.

---

## AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** Đưa dữ liệu lên AWS chỉ có 2 đường: **qua mạng** (DataSync, Direct Connect...) hoặc **chở bằng thiết bị vật lý** (họ Snow). Câu hỏi đầu tiên luôn là: **đường mạng có đủ rộng và còn trống không?** Đề nói "low bandwidth", "bandwidth saturated", "không được làm nghẽn mạng" → chở thiết bị Snow. Mạng ổn → DataSync.

#### Nhóm A: Chuyển qua mạng

**AWS DataSync**
- **Hiểu đơn giản:** Dịch vụ copy dữ liệu **online** từ file server on-prem (NFS, SMB...) lên **S3, EFS, FSx**. Cài một agent ở on-prem, DataSync tự chép, kiểm tra toàn vẹn, giữ metadata và lên lịch được.
- **Chọn khi đề có:** "migrate file share", "tự động hóa", "SMB/NFS → AWS" và đường mạng đủ dùng.
- **Combo hay gặp:** File share Windows / NAS SMB / **DFSN** → **DataSync → FSx for Windows File Server**.
- **⚠️ Bẫy:** DataSync đi qua mạng, nên mạng đã nghẽn (saturated) thì không dùng được.

#### Nhóm B: Chở bằng thiết bị (họ Snow)

**AWS Snowball Edge**
- **Hiểu đơn giản:** AWS gửi tới một **thiết bị lưu trữ cứng cáp**; bạn chép dữ liệu vào, gửi trả, AWS nạp dữ liệu vào **S3**. Không tốn băng thông internet.
- **Dung lượng:** Đề thường tính **80 TB/thiết bị** (bản Storage Optimized đời cũ; đời mới lớn hơn). Vd 500 TB → khoảng 7 thiết bị.
- **⚠️ Bẫy quan trọng:** Đích nhập dữ liệu là **S3 bucket**, không chọn thẳng **S3 Glacier vault** được. Muốn vào Glacier: nhập vào S3 rồi dùng **S3 Lifecycle policy** chuyển sang Glacier.
- **Storage Optimized vs Compute Optimized:** Storage Optimized ưu tiên dung lượng; có thể chạy EC2 trên thiết bị nhưng đó là thêm việc phải quản lý.

**Snowcone**
- Thiết bị Snow **nhỏ nhất** (8 TB HDD hoặc 14 TB SSD). Với vài chục TB trở lên thì phải dùng rất nhiều cái → không hợp.

#### Nhóm C: Biến đổi dữ liệu và migrate server

**AWS Glue**
- **Hiểu đơn giản:** Dịch vụ **ETL serverless**: đọc dữ liệu, biến đổi (lọc, đổi định dạng, gộp), ghi ra nơi khác. Không phải quản lý server.
- **Chọn khi đề có:** "data transformation job" + "least operational overhead" sau khi dữ liệu đã lên S3.

**AWS SMS → AWS Application Migration Service (MGN)**
- **SMS (Server Migration Service)** dùng để migrate **máy ảo (VM)**, không phải để chép dữ liệu file. SMS **đã ngừng hoạt động**, được thay bằng **AWS Application Migration Service (MGN)**.
- **⚠️ Bẫy:** Đáp án "dùng SMS để chuyển file share" luôn sai.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| File share Windows dùng DFSN | DataSync → FSx for Windows File Server |
| Hàng trăm TB, mạng yếu, xong trong vài tuần | Nhiều Snowball Edge |
| Dữ liệu cuối cùng phải nằm ở Glacier | Snowball → S3 bucket → Lifecycle sang Glacier |
| Mạng nghẽn + cần biến đổi dữ liệu trên cloud, ít vận hành | Snowball Edge Storage Optimized + AWS Glue |
| Mạng đủ băng thông, chép file share định kỳ | DataSync |
| Migrate máy ảo/server | AWS Application Migration Service (thay cho SMS) |

---

### Câu 46: Migration filesystem Windows DFSN

**Tình huống:** Công ty đang migrate lên AWS Cloud. Dùng shared Microsoft filesystem với Distributed File System Namespaces (DFSN). Cần migration strategy phù hợp nhất.

**Đáp án đúng: D) Use AWS DataSync to migrate to Amazon FSx for Windows File Server.**

> **Lý do:** FSx for Windows File Server hỗ trợ DFSN và là destination phù hợp nhất cho Microsoft filesystems. AWS DataSync hỗ trợ migrate lên FSx và tự động hóa quá trình migration từ SMB file servers.

**Tại sao các đáp án khác sai:**
- **A) Use AWS Server Migration Service to migrate to Amazon S3** — SMS dùng để migrate VMs, không phải data. S3 không phù hợp cho Microsoft filesystem.
- **B) Use AWS Server Migration Service to migrate to Amazon FSx for Lustre** — SMS dùng để migrate VMs. FSx for Lustre không hỗ trợ Windows filesystems.
- **C) Use AWS DataSync to migrate to Amazon EFS** — EFS chỉ cho Linux/NFS, không phù hợp cho Windows filesystem.

---

### Câu 47: 500 TB data migration với low-bandwidth internet

**Tình huống:** Công ty có 500 TB data on-premises cần move lên Amazon S3 Glacier. Migration không được saturate low-bandwidth internet connection, phải hoàn thành trong vài tuần.

**Đáp án đúng: D) Order 7 AWS Snowball appliances and select an Amazon S3 bucket as the destination. Create a lifecycle policy to transition the S3 objects to Amazon S3 Glacier.**

> **Lý do:** Với low-bandwidth internet, upload trực tiếp sẽ saturate link. Đề tính mỗi Snowball khoảng 80 TB (7 × 80 = 560 TB ≥ 500 TB), nên cần 7 thiết bị. Snowball không cần internet để transfer data. Destination phải là S3 bucket (không phải Glacier vault trực tiếp), sau đó dùng lifecycle policy để transition sang Glacier.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Direct Connect connection** — Direct Connect tốn thời gian setup và chi phí cao, không cost-effective nhất.
- **B) Order 7 Snowball appliances and select S3 Glacier vault as destination** — Không thể set Glacier vault làm destination trực tiếp từ Snowball.
- **C) Use AWS Global Accelerator** — Global Accelerator không dùng để accelerate upload data từ on-premises networks.

---

### Câu 48: 45 TB migration với saturated bandwidth và data transformation

**Tình huống:** Công ty cần move 45 TB data lên AWS (data center bandwidth saturated). Custom application chạy weekly data transformation job sẽ pause trong quá trình transfer. Cần transfer ngay và transformation job phải tiếp tục chạy trên AWS cloud. LEAST operational overhead.

**Đáp án đúng: C) Order an AWS Snowball Edge Storage Optimized device. Copy the data to the device. Create a custom transformation job by using AWS Glue.**

> **Lý do:** Vì bandwidth saturated, cần physical transfer (Snowball). AWS Glue là managed data transformation service - không cần manage servers. Kết hợp Snowball (physical transfer) + Glue (data transformation trên cloud) là giải pháp least operational overhead.

**Tại sao các đáp án khác sai:**
- **A) Use AWS DataSync with AWS Glue** — DataSync là online transfer service, không hoạt động khi bandwidth saturated.
- **B) Use Snowcone device, deploy the transformation application to the device** — Snowcone rất nhỏ (8 TB HDD hoặc 14 TB SSD), 45 TB phải dùng nhiều thiết bị; CPU/RAM của nó cũng rất hạn chế. Hơn nữa đề muốn job biến đổi tiếp tục chạy **trên AWS cloud**, không phải trên thiết bị.
- **D) Order Snowball Edge Storage Optimized with EC2 compute. Launch EC2 for transformation** — EC2 instance tốn operational overhead hơn managed service AWS Glue.

---

## AWS Cloud Architecture & Design

### Điểm cần nhớ

> **Bức tranh chung:** DR (Disaster Recovery) là kế hoạch "nếu cả site/region chính sập thì làm sao chạy lại". Hai con số quyết định: **RPO** = được phép **mất bao nhiêu dữ liệu** (tính ngược từ lúc sự cố), **RTO** = được phép **ngừng dịch vụ bao lâu**. Có 4 chiến lược, xếp từ rẻ/chậm tới đắt/nhanh. Đề luôn cho RPO/RTO + "cost-effective" → chọn chiến lược **rẻ nhất mà vẫn đạt** RPO/RTO.

#### 4 chiến lược DR (rẻ → đắt)

**1. Backup and Restore**
- **Hiểu đơn giản:** Chỉ có bản backup (snapshot, AMI...) ở nơi dự phòng; sự cố xảy ra mới dựng lại mọi thứ từ backup.
- **Đặc điểm:** **Rẻ nhất**, RTO/RPO **cao nhất** (vài giờ trở lên).
- **Ví dụ trong đề:** Copy **AMI sang region khác** + **CloudFormation** để tự dựng hạ tầng khi cần → hợp với RTO vài giờ (vd 4 giờ) và "ít resource nhất lúc bình thường".

**2. Pilot Light**
- **Hiểu đơn giản:** Chỉ giữ chạy **phần lõi tối thiểu** (thường là database đang replicate dữ liệu); app server tắt, sự cố mới bật lên.
- **Ví von:** Như ngọn lửa mồi của bếp gas: luôn cháy nhỏ, cần thì vặn to.

**3. Warm Standby**
- **Hiểu đơn giản:** Một bản **thu nhỏ nhưng chạy đầy đủ chức năng** luôn hoạt động ở nơi dự phòng; sự cố thì **scale up** lên công suất thật.
- **Chọn khi đề có:** "**scaled-down version of a fully functional environment**", "minimize recovery time".
- **⚠️ Khác Pilot Light:** Pilot light chỉ có lõi (app chưa chạy); warm standby thì cả hệ thống đã chạy, chỉ nhỏ hơn.

**4. Multi-site (Active-Active)**
- **Hiểu đơn giản:** Hai nơi cùng chạy **full công suất** và cùng nhận traffic.
- **Đặc điểm:** RTO/RPO **gần như bằng 0**, nhưng **đắt nhất**.

**Infrastructure as Code cho DR: CloudFormation**
- Viết hạ tầng thành template → dựng lại y hệt ở region khác chỉ bằng một lệnh. Tốt hơn Lambda + script tự viết vì không phải viết và bảo trì code.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Rẻ nhất, chấp nhận RTO/RPO lớn | Backup and Restore |
| Chỉ chạy lõi tối thiểu (database) ở nơi dự phòng | Pilot Light |
| Bản thu nhỏ nhưng đủ chức năng, recovery nhanh | Warm Standby |
| RTO/RPO gần 0, không quan tâm chi phí | Multi-site active-active |
| DR khác region, RTO vài giờ, ít resource lúc bình thường | AMI copy sang region khác + CloudFormation |

---

### Câu 49: Chiến lược DR cho scaled-down functional environment

**Tình huống:** Công ty lập kế hoạch DR. Muốn chạy scaled-down version của fully functional environment. Trong DR situation, recovery time phải được minimized.

**Đáp án đúng: C) Warm standby**

> **Lý do:** Warm standby là DR strategy trong đó scaled-down version của fully functional environment luôn chạy. Khi DR event xảy ra, scale up để handle production traffic - minimizes recovery time vì services đã sẵn sàng.

**Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Lowest cost nhưng highest recovery time, chỉ có backups không có running instances.
- **B) Pilot light** — Chỉ core minimum services chạy, phần còn lại cần bật lên khi DR - recovery time dài hơn warm standby.
- **D) Multi-site** — Multi-site chạy **full công suất** ở cả hai nơi, không phải bản "scaled-down" như đề mô tả; lại là phương án đắt nhất.

---

### Câu 50: DR cross-region cho EC2 instances với RTO 4 giờ

**Tình huống:** Công ty media cần DR solution cho business-critical application. RTO ≤ 4 giờ. Application trên EC2 với fewest possible resources trong normal operations. Cần cost-effective cross-region DR.

**Đáp án đúng: B) Create Amazon Machine Images (AMIs) to back up the EC2 instances. Copy the AMIs to a secondary AWS Region. Automate infrastructure deployment in the secondary Region by using AWS CloudFormation.**

> **Lý do:** Copy AMIs sang secondary region và dùng CloudFormation để tự động spin up instances khi DR event - đủ nhanh cho RTO 4 giờ. Cost-effective vì chỉ active site có running instances. CloudFormation phù hợp hơn Lambda để deploy infrastructure.

**Tại sao các đáp án khác sai:**
- **A) Copy AMIs and use AWS Lambda with custom scripts** — Chạy được, nhưng phải tự viết, test và bảo trì script dựng hạ tầng. CloudFormation là công cụ chuyên để dựng hạ tầng từ template, lặp lại y hệt và ít lỗi hơn.
- **C) Launch EC2 instances in a secondary Region, keep them active** — Không cost-effective, luôn pay cho 2 bộ instances.
- **D) Launch EC2 instances in a secondary Availability Zone, keep them active** — Không cost-effective và chỉ trong cùng region (không cross-region).

---

## AWS Management & Governance

### Điểm cần nhớ

> **Bức tranh chung:** Nhóm Management & Governance là các công cụ để **vận hành và kiểm soát** hệ thống: quản lý hàng loạt EC2 (Systems Manager), giám sát (CloudWatch), kiểm toán (CloudTrail, Config), quản lý nhiều account (Organizations, IAM Identity Center), sao lưu (AWS Backup). Đề gần như luôn hỏi "**least operational overhead**" → chọn tính năng có sẵn, tránh tự viết Lambda/script.

#### Nhóm A: AWS Systems Manager (quản lý hàng loạt EC2)

**Run Command**
- **Hiểu đơn giản:** Gõ một lệnh/script, chạy **cùng lúc trên hàng trăm, hàng nghìn EC2** (chọn máy theo tag), **không cần SSH**, không cần mở port. Kết quả từng máy được ghi lại.
- **Chọn khi đề có:** "cài tool / chạy script trên nhiều instance", "**ngay lập tức**", "patch phần mềm bên thứ ba bằng lệnh của nhà cung cấp".

**Patch Manager**
- **Hiểu đơn giản:** Tự động quét và cài **bản vá hệ điều hành** theo **patch baseline** (bộ quy tắc: vá loại nào, sau bao nhiêu ngày). Trên Windows chỉ vá được OS và ứng dụng của **Microsoft**.
- **Chọn khi đề có:** "patch OS định kỳ", "tuân thủ patch baseline".
- **⚠️ Bẫy:** Phần mềm **bên thứ ba** cần vá **gấp** → Run Command chạy lệnh vá, không phải Patch Manager.

**Maintenance Windows**
- **Hiểu đơn giản:** Lịch "giờ bảo trì" cố định để chạy việc (patch, script). Dùng để **hẹn giờ**, không dùng khi cần làm **ngay**.

**Mẹo nhớ:** Run Command = "làm ngay, lệnh gì cũng được" · Patch Manager = "vá OS theo baseline" · Maintenance Window = "hẹn giờ làm" · Session Manager = "vào shell không cần SSH key".

#### Nhóm B: Giám sát và kiểm toán

**CloudTrail vs Config vs CloudWatch vs EventBridge**
- **CloudTrail:** Ghi **ai gọi API gì, lúc nào, từ đâu** (kể cả đăng nhập). Câu hỏi "who logged in, which API calls" → CloudTrail.
- **Config:** Ghi **lịch sử cấu hình** của resource và kiểm tra tuân thủ bằng rule (vd rule `required-tags` tìm resource thiếu tag).
- **CloudWatch:** **Metrics, logs, alarms, dashboard** về hiệu năng. Không ghi lịch sử API, không track cấu hình.
- **EventBridge:** "Bưu điện" chuyển **event** tới đích theo rule, real-time; không lưu lịch sử để tra cứu.

**CloudWatch Logs → OpenSearch**
- **Cách làm ít việc nhất:** Tạo **subscription filter** trên log group, chọn đích **Amazon OpenSearch Service** ngay trong console; AWS tự tạo Lambda đẩy log sang, gần như real-time. Không cài agent, không viết code.

**CloudWatch dashboard sharing**
- Chia sẻ dashboard cho người **không có tài khoản AWS**: theo **email cụ thể** (người nhận đăng nhập bằng mật khẩu), công khai bằng link, hoặc qua SSO.
- **Least privilege:** người nhận chỉ thấy đúng dashboard đó, không vào được console.

#### Nhóm C: Nhiều account

**AWS Organizations + IAM Identity Center + Directory Service**
- **Organizations:** Gom nhiều account vào một cây, có **consolidated billing** và (khi bật **all features**) dùng được SCP và các dịch vụ quản lý tập trung.
- **IAM Identity Center** (tên cũ AWS SSO): **đăng nhập một lần** vào mọi account trong organization.
- **AWS Directory Service:** Nối với **Active Directory** của công ty (qua AD Connector hoặc AWS Managed Microsoft AD), để Identity Center dùng chính user/nhóm trong AD.
- **⚠️ Bẫy:** Cognito là cho **người dùng của app** (web/mobile), không phải nhân viên đăng nhập nhiều account.

**Chia sẻ Reserved Instance (RI)**
- Trong cùng một **Organization** (consolidated billing), giảm giá RI của account này **tự áp cho account khác** đang chạy instance khớp loại, nếu account mua RI chưa dùng hết.
- Bật/tắt chia sẻ nằm ở **Billing preferences**; **management account** là nơi điều khiển việc này cho các account trong organization.
- **⚠️ Bẫy:** **AWS RAM không chia sẻ RI**. Không cần tạo payer account mới.

**AWS Config + AWS Backup cho resource chưa gắn tag**
- **Config** (rule `required-tags`) tìm resource thiếu tag; **remediation tự động** (SSM Automation) gắn tag cho chúng.
- **AWS Backup** tạo backup plan chọn resource **theo tag** → mọi resource có tag là được backup tự động.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Vá gấp phần mềm bên thứ ba trên hàng nghìn EC2 | Systems Manager Run Command |
| Vá OS định kỳ theo baseline | Patch Manager |
| Cài tool trên 500 EC2, sau này lặp lại | Run Command (target theo tag) |
| CloudWatch Logs → OpenSearch gần real-time, ít việc | CloudWatch Logs subscription filter |
| Chỉ account trong Organization vào được bucket | `aws:PrincipalOrgID` |
| Người ngoài (không có tài khoản AWS) xem dashboard | CloudWatch dashboard sharing |
| Nhiều account + đăng nhập bằng AD công ty | Organizations (all features) + Directory Service + IAM Identity Center |
| Dùng RI thừa cho account khác | Organizations + bật RI sharing trong Billing preferences |
| Backup cả resource chưa có tag | Config (tìm + gắn tag) + AWS Backup (theo tag) |
| Track config changes + ai gọi API gì | Config + CloudTrail |

---

### Câu 51: Patch Manager cho bảo mật EC2 instances

**Tình huống:** Công ty media có production workload trên hàng nghìn EC2 instances. Third-party software cần patch gấp để remediate security exposure. Cần patch nhanh nhất.

**Đáp án đúng: D) Use AWS Systems Manager Run Command** (chạy một lệnh tùy chỉnh để cài bản vá lên tất cả EC2) *(bản gốc đánh dấu B; đã sửa, xem giải thích)*

> **Lý do:** Hai chữ quyết định: **phần mềm bên thứ ba** và **nhanh nhất**. Run Command chạy ngay một lệnh/script (vd lệnh cài bản vá do nhà cung cấp phần mềm đưa ra) trên hàng nghìn EC2 cùng lúc, chọn máy theo tag, không cần SSH. Patch Manager được thiết kế để vá **hệ điều hành** theo patch baseline (trên Windows chỉ vá OS và ứng dụng của Microsoft), nên không phải công cụ tự nhiên cho bản vá khẩn của phần mềm bên thứ ba. Nhất quán với Câu 57: cần chạy lệnh tùy chỉnh trên nhiều instance → Run Command.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda function to apply the patch** — Phải tự viết code để kết nối và chạy lệnh trên từng máy, lâu hơn và rủi ro hơn dùng Run Command có sẵn.
- **B) Configure AWS Systems Manager Patch Manager to apply the patch to all EC2 instances** — Patch Manager vá theo patch baseline từ nguồn bản vá của OS; bản vá phần mềm bên thứ ba thường không nằm trong nguồn đó, phải cấu hình baseline/repository trước nên không phải cách nhanh nhất. *(Một số bộ đề chấm B; đáp án D bám sát yêu cầu "bên thứ ba" + "nhanh nhất" hơn.)*
- **C) Schedule an AWS Systems Manager maintenance window** — Maintenance window là để **hẹn giờ** bảo trì, trái với yêu cầu vá ngay lập tức.

---

### Câu 52: CloudWatch logs streaming sang OpenSearch với least overhead

**Tình huống:** Công ty lưu application logs trên CloudWatch Logs. Cần store tất cả logs trong Amazon OpenSearch Service trong near-real time. LEAST operational overhead.

**Đáp án đúng: A) Configure a CloudWatch Logs subscription to stream the logs to Amazon OpenSearch Service (Amazon Elasticsearch Service).**

> **Lý do:** CloudWatch Logs có sẵn tùy chọn tạo **subscription filter với đích là Amazon OpenSearch Service** ngay trong console: chọn log group, chọn domain OpenSearch, xong. Bên dưới AWS tự tạo một Lambda để đẩy log sang gần như real-time, bạn không phải viết code, cài agent hay dựng thêm pipeline.

**Tại sao các đáp án khác sai:**
- **B) Create an Amazon Kinesis Data Firehose delivery stream** — Có thể hoạt động nhưng cần configure và manage thêm một service.
- **C) Create an AWS Lambda function to write logs to OpenSearch** — Cần viết và maintain custom code.
- **D) Install Amazon Kinesis Agent on each application server** — Cần install và configure agent trên từng server, operational overhead cao.

---

### Câu 53: Restrict S3 bucket cho AWS Organizations members

**Tình huống:** Công ty finance có nhiều AWS accounts trong AWS Organizations. Cần restrict S3 bucket chỉ cho users trong organization. Không muốn list nhiều account IDs. LEAST effort.

**Đáp án đúng: B) Use the global key of AWS Organizations within a bucket policy using the aws:PrincipalOrgID key to allow access only to accounts which are part of the Organization.**

> **Lý do:** `aws:PrincipalOrgID` cho phép reference toàn bộ organization bằng một ID duy nhất. Khi accounts thêm/xóa khỏi organization, bucket policy tự động apply đúng mà không cần update thủ công.

**Tại sao các đáp án khác sai:**
- **A) Use Attribute Based Access Control with Tags** — Maintain accurate tagging policy khó hơn nhiều so với PrincipalOrgID.
- **C) Use AWS Config and Lambda to update bucket policy dynamically** — Cần build và maintain workflow phức tạp.
- **D) Add non-organizational accounts to an OU with SCP to deny access** — SCPs chỉ hoạt động với accounts trong Organizations, không apply cho accounts ngoài.

---

### Câu 54: CloudWatch dashboard sharing không cần IAM

**Tình huống:** Product manager cần xem CloudWatch logs để trace production incident. Không có AWS account access (managed by third-party). Cần provide access theo principle of least privilege.

**Đáp án đúng: A) Share the dashboard from the CloudWatch console. Enter the client's email address and complete the sharing steps. Provide a shareable link for the dashboard to the product manager.**

> **Lý do:** CloudWatch dashboard sharing cho phép chia sẻ dashboards với người không có AWS account access, qua email và shareable link. Đây là least privilege - chỉ access dashboard cụ thể, không phải toàn bộ AWS console.

**Tại sao các đáp án khác sai:**
- **B) Create an IAM user with CloudWatchReadOnlyAccess** — Tốn manual effort mỗi khi cần share với user mới.
- **C) Create an IAM user with ViewOnly Access** — Manual steps nhiều, không optimal khi số lượng recipients tăng.
- **D) Deploy a bastion server** — Exposing bastion server không cần thiết chỉ để share dashboard.

---

### Câu 55: Multi-account management với corporate directory integration (Chọn HAI)

**Tình huống:** Công ty multinational muốn chuyển từ independent AWS accounts sang structured multi-account AWS setup. Cần authenticate access sử dụng centralized corporate directory service. (Chọn HAI)

**Đáp án đúng: A) Create a new AWS Organizations entity with all features enabled và C) Deploy AWS Directory Service and integrate it with the corporate directory service. Set up AWS Identity Center for authentication across accounts.**

> **Lý do:** AWS Organizations với all features enabled cho phép centralized management của multiple accounts. AWS Directory Service tích hợp với on-premises Active Directory, và AWS Identity Center (IAM Identity Center) cung cấp single sign-on access qua tất cả accounts.

**Tại sao các đáp án khác sai:**
- **B) Install AWS Control Tower for centralized account management** — Control Tower dựng sẵn landing zone (Organizations + guardrails), nhưng nó không tự kết nối với directory của công ty; yêu cầu xác thực bằng corporate directory vẫn phải giải quyết bằng Directory Service + IAM Identity Center (đáp án C). Còn phần quản lý nhiều account thì A đã đáp ứng.
- **D) Set up Amazon Cognito identity pool and configure IAM Identity Center** — Cognito dùng cho web/mobile app users, không phải multi-account corporate SSO.
- **E) Establish AWS Transit Gateway for centralized network management** — Transit Gateway là network transit hub, không phải authentication service.

---

### Câu 56: Chia sẻ Reserved Instance qua nhiều accounts (Chọn HAI)

**Tình huống:** Công ty có nhiều AWS accounts. Purchased EC2 Reserved Instance cho project đã hoàn thành. Muốn sử dụng benefits của unused RI cho các accounts khác. (Chọn HAI)

**Đáp án đúng: A) Enable Reserved Instance sharing in the billing preferences section cho account đã mua RI và B) Establish an AWS Organization trong account đã mua RI. Invite other AWS accounts to join.**

> **Lý do:** Giảm giá RI chỉ chia sẻ được giữa các account **cùng một AWS Organization** (cùng consolidated billing). Các account hiện đang độc lập, nên: (B) tạo Organization **từ chính account đã mua RI** rồi mời các account khác vào → account mua RI trở thành management account; (A) bật RI sharing trong **Billing preferences** của account đó. Theo AWS, việc bật/tắt chia sẻ RI được điều khiển từ management account, và ở đây management account cũng chính là account đã mua RI, nên A khớp hoàn toàn.

**Tại sao các đáp án khác sai:**
- **C) Use AWS Resource Access Manager (AWS RAM) to share the Reserved Instance** — AWS RAM không apply cho Reserved Instances.
- **D) Enable Reserved Instance sharing trong management account** — Lúc đầu các account đang độc lập, chưa có organization nên chưa có "management account" nào để bật. Sau bước B thì management account chính là account mua RI, tức D không thêm gì so với A; đáp án đầy đủ là A + B.
- **E) Use AWS Organizations to establish a new payer account** — Không cần tạo payer account mới, phức tạp và không cần thiết.

---

### Câu 57: Run Command để install tool trên 500 EC2 instances

**Tình huống:** Công ty cần install third-party tool trên 500 EC2 instances nhanh nhất có thể, và sẽ cần làm tương tự trong tương lai. Solution phải scale khi thêm instances.

**Đáp án đúng: D) Use AWS Systems Manager Run Command to run a custom command that installs the tool on all the EC2 instances.**

> **Lý do:** AWS Systems Manager Run Command cho phép chạy commands trên large groups of instances không cần SSH. Có thể target instances bằng tags, scales tự động khi có instances mới. Không cần maintain access keys hay individual access cho từng instance.

**Tại sao các đáp án khác sai:**
- **A) Create an AWS Lambda Function to make configuration changes** — Cần develop và test custom code phức tạp.
- **B) Use AWS Systems Manager Patch Manager** — Patch Manager dùng để apply OS patches, không phải để run custom commands.
- **C) Use AWS Systems Manager Maintenance Windows** — Maintenance Windows dùng để schedule specific time window, không phải run commands ngay lập tức.

---

### Câu 58: Backup untagged resources với AWS Config và AWS Backup

**Tình huống:** Digital marketing agency muốn đảm bảo tất cả AWS resources (kể cả untagged ones) được backup đúng cách. LEAST operational overhead.

**Đáp án đúng: A) Use AWS Config to identify all untagged resources and tag them programmatically. Then, use AWS Backup to automate the backup of all AWS resources based on tags.**

> **Lý do:** AWS Backup chọn resource cần backup **theo tag**, nên resource thiếu tag sẽ bị bỏ sót. AWS Config liên tục ghi nhận mọi resource và có rule có sẵn (`required-tags`) để **tìm resource thiếu tag**; kèm remediation tự động (SSM Automation) để **gắn tag** cho chúng. Khi mọi resource đã có tag, backup plan của AWS Backup tự bao phủ hết. Toàn bộ dùng tính năng managed, không phải tự viết hay chạy script.

**Tại sao các đáp án khác sai:**
- **B) Manually search for all untagged resources in each service** — Manual effort cao đáng kể.
- **C) Rely on each account owner to identify their untagged resources** — Không consistent, tăng risk bỏ sót.
- **D) Use AWS Lambda to periodically scan for untagged resources** — Cần develop và maintain custom Lambda script, more overhead hơn AWS Config.

---

### Câu 59: CloudTrail + Config cho financial company security audit

**Tình huống:** Công ty financial services large multi-Region footprint. Audit phát hiện vấn đề. Cần track configuration changes và have detailed records of who logged in và which API calls.

**Đáp án đúng: B) Use AWS Config to track configuration changes and AWS CloudTrail to record API calls and track access patterns in the AWS Cloud.**

> **Lý do:** AWS Config theo dõi configuration changes của AWS resources. AWS CloudTrail record API calls chi tiết (identity, source IP, request parameters) - đây chính là "who logged in and which API calls they made".

**Tại sao các đáp án khác sai:**
- **A) Use Amazon CloudWatch to track configuration changes and AWS Config to record API calls** — Ngược lại - CloudWatch theo dõi performance metrics, không track configuration changes.
- **C) Use AWS Config to track changes and Amazon EventBridge to record API calls** — EventBridge chỉ **chuyển tiếp** event tới đích theo rule ngay lúc nó xảy ra; nó không **lưu lại lịch sử** ai đã đăng nhập, gọi API gì để tra cứu khi audit. Việc ghi lại đó là của CloudTrail.
- **D) Use Amazon Macie to track configuration changes** — Macie dùng để detect sensitive PII data trong S3, không track configuration changes.

---

## AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** Khi một phần của hệ thống nhận request nhanh hơn phần phía sau xử lý kịp (vd database), hệ thống sẽ nghẽn. Cách chữa kinh điển là **tách đôi (decouple)** bằng một hàng đợi ở giữa: phần nhận cứ nhận, phần xử lý làm dần theo sức của nó.

**Amazon SQS (hàng đợi)**
- **Hiểu đơn giản:** Một **hàng đợi message**: bên gửi bỏ message vào, bên nhận **chủ động lấy ra** xử lý khi rảnh. Message nằm chờ an toàn trong hàng đợi (mặc định 4 ngày, tối đa 14 ngày).
- **Ví von:** Như quầy bốc số ở ngân hàng: khách đông thì số xếp hàng dài ra, giao dịch viên cứ xử lý lần lượt, không ai bị "đuổi về".
- **Lambda + SQS:** Lambda tự **poll** hàng đợi và xử lý theo lô; tốc độ ghi vào database được kiểm soát, DB không bị dồn quá tải.
- **Chọn khi đề có:** "decouple", "buffer", "traffic tăng đột biến", "database bị quá tải", "xử lý bất đồng bộ".

**Amazon SNS (phát tin)**
- **Hiểu đơn giản:** **Đẩy (push)** một message tới **nhiều subscriber** cùng lúc (fan-out): email, SMS, Lambda, SQS...
- **⚠️ Khác SQS:** SNS không giữ message chờ xử lý dần; nhận là đẩy đi ngay. Nên SNS **không làm bộ đệm** chống quá tải được.
- **Mẹo nhớ:** SQS = **Q**ueue (xếp hàng chờ); SNS = **N**otification (phát loa cho nhiều người).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Nhiều request làm DB quá tải, cần scale, ít cấu hình | Tách 2 Lambda + SQS ở giữa |
| Một sự kiện gửi tới nhiều nơi cùng lúc | SNS (fan-out) |
| Fan-out + mỗi nơi xử lý theo tốc độ riêng | SNS → nhiều SQS |

---

### Câu 60: Scale e-commerce application với Lambda và SQS

**Tình huống:** E-commerce company có Lambda + Aurora + API Gateway. Gặp performance issues khi nhiều requests. Cần cải thiện scalability với minimal configuration effort.

**Đáp án đúng: D) Set up two Lambda functions. Configure one function to receive the information. Configure the other function to load the information into the database. Integrate the Lambda functions by using an Amazon Simple Queue Service (Amazon SQS) queue.**

> **Lý do:** SQS làm message bus decoupling ingest và database processing. Lambda poll SQS queue và process asynchronously. Khi traffic tăng, messages queue up trong SQS và Lambda scale để process. Điều này ngăn database bị overwhelm và cải thiện scalability.

**Tại sao các đáp án khác sai:**
- **A) Refactor the Lambda function code to Apache Tomcat code on EC2** — Phải viết lại code sang nền tảng khác và tự quản lý server, scale EC2: rất nhiều effort, trái yêu cầu "minimal configuration effort", và vẫn không có gì đệm cho database.
- **B) Change the platform from Aurora to Amazon DynamoDB with DAX** — Đổi từ database quan hệ sang NoSQL là viết lại cả tầng dữ liệu; DAX chỉ tăng tốc **đọc**, không giải quyết việc ghi dồn dập.
- **C) Integrate the Lambda functions using Amazon SNS** — SNS đẩy message đi **ngay lập tức** tới function thứ hai, không giữ lại chờ; traffic tăng vọt thì database vẫn bị dội y như cũ. Cần hàng đợi (SQS) để làm bộ đệm.

---

## AWS Analytics

### Điểm cần nhớ

> **Bức tranh chung:** Một pipeline dữ liệu có 3 khâu: **nhận dữ liệu vào (ingest)** → **lưu trữ** → **phân tích / hiển thị**. Mỗi khâu có dịch vụ "chuẩn": ingest streaming → Kinesis (Firehose hoặc Data Streams); lưu → S3 (data lake); phân tích real-time → Managed Service for Apache Flink; query SQL → Athena; dashboard → QuickSight.

#### Nhóm A: Ingest dữ liệu streaming

**Amazon Data Firehose (tên cũ: Kinesis Data Firehose)**
- **Hiểu đơn giản:** "Ống dẫn tự động": nhận dữ liệu liên tục và **tự giao tới đích** (S3, Redshift, OpenSearch, Splunk...), tự gom lô, nén, scale. Bạn không quản lý server hay shard nào.
- **Chọn khi đề có:** "ingest + lưu vào S3/data lake", "không muốn quản lý hạ tầng", "near real-time".
- **Combo hay gặp:** Firehose → S3 → **S3 Lifecycle** chuyển sang Glacier sau N ngày.

**Kinesis Data Streams**
- **Hiểu đơn giản:** Một "băng chuyền" dữ liệu real-time; bạn phải tự viết/chạy **consumer** để đọc và xử lý, và quản lý capacity.
- **⚠️ Khác Firehose:** Data Streams linh hoạt hơn nhưng nhiều việc hơn; Firehose chỉ "giao hàng" nhưng gần như không phải vận hành.

#### Nhóm B: Phân tích

**Amazon Managed Service for Apache Flink (tên cũ: Kinesis Data Analytics)**
- **Hiểu đơn giản:** Chạy phép tính **liên tục trên dữ liệu đang chảy** (đếm, gom theo cửa sổ thời gian, phát hiện bất thường), managed, không quản lý cluster.
- **Chọn khi đề có:** "**real-time analysis**" trên dữ liệu streaming.

**Amazon Athena**
- **Hiểu đơn giản:** Chạy **SQL trực tiếp lên file trong S3**, serverless, trả theo lượng dữ liệu quét. Hợp với query **ad-hoc**, không phải real-time.

**Amazon QuickSight**
- **Hiểu đơn giản:** Công cụ **dashboard / BI**: kết nối nguồn dữ liệu (S3 qua Athena, RDS, Redshift...), kéo thả để vẽ biểu đồ, lọc, không cần viết code.
- **Ví dụ trong đề:** Phân tích log CloudTrail (nằm trong S3) để tìm lỗi `AccessDenied` / `Unauthorized` → dựng dashboard QuickSight.

**Amazon EMR (để loại đáp án)**
- Cluster Spark/Hadoop do AWS dựng giúp, nhưng bạn vẫn phải chọn cỡ cluster, quản lý job. Mạnh cho xử lý big data theo lô, nhiều việc hơn các dịch vụ serverless ở trên.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Ingest lượng lớn → S3, không quản lý hạ tầng, archive sau N ngày | Firehose → S3 + Lifecycle sang Glacier |
| Ingest + phân tích real-time, vận hành ít nhất | Firehose + Managed Service for Apache Flink |
| Query SQL ad-hoc trên dữ liệu S3 | Athena |
| Dashboard, trực quan hóa, không viết code | QuickSight |
| Real-time nhưng cần tự viết consumer | Kinesis Data Streams |

---

### Câu 61: Ingest 1 TB alerts/day với 14-day retention

**Tình huống:** Công ty có thousands of edge devices tạo 1 TB status alerts/day (mỗi entry ~2KB). Cần ingest và store alerts cho future analysis. Highly available, minimize costs, không manage additional infrastructure. Keep 14 ngày dữ liệu, archive sau 14 ngày.

**Đáp án đúng: A) Create an Amazon Kinesis Data Firehose delivery stream to ingest the alerts. Configure the Kinesis Data Firehose stream to deliver the alerts to an Amazon S3 bucket. Set up an S3 Lifecycle configuration to transition data to Amazon S3 Glacier after 14 days.**

> **Lý do:** Kinesis Data Firehose là fully managed service để ingest high-velocity data, không cần manage additional infrastructure. S3 là highly available và cost-effective storage. S3 Lifecycle configuration tự động transition data sang Glacier sau 14 ngày.

**Tại sao các đáp án khác sai:**
- **B) Launch EC2 instances across two AZs** — Provisioning EC2 là managing additional infrastructure, vi phạm yêu cầu.
- **C) Kinesis Firehose to OpenSearch with manual snapshots** — OpenSearch cluster yêu cầu provision servers, data deletion không phải archival.
- **D) Amazon SQS standard queue with 14-day retention** — SQS cần processing components để add/retrieve messages - additional infrastructure cần manage.

---

### Câu 62: Real-time analytics cho shipment tracking với Kinesis Firehose

**Tình huống:** Công ty logistics có shipment tracking data cập nhật mỗi vài giây. Cần real-time analysis và ingest vào S3-based data lake. MOST operational efficiency.

**Đáp án đúng: B) Use Amazon Kinesis Data Firehose for data ingestion and Amazon Managed Service for Apache Flink for real-time analysis.**

> **Lý do:** Kinesis Data Firehose ideal cho high-velocity data ingestion vào AWS (không cần manage infrastructure). Amazon Managed Service for Apache Flink (formerly Kinesis Data Analytics) dùng để real-time analysis của streaming data. Kết hợp này là most operationally efficient.

**Tại sao các đáp án khác sai:**
- **A) Use Kinesis Data Streams and AWS Lambda** — Kinesis Data Streams + Lambda cần manage stream consumers và ensure proper scaling.
- **C) Use AWS Direct Connect and Amazon Athena** — Direct Connect là networking service, không phải data ingestion. Athena phù hợp cho ad-hoc queries, không phải real-time analysis.
- **D) Use Amazon SQS and Amazon EMR** — SQS là hàng đợi để decouple, không giao dữ liệu thẳng vào S3 data lake. EMR là cluster Spark/Hadoop mà bạn phải chọn cỡ và quản lý job: nhiều vận hành hơn, trái yêu cầu "most operational efficiency".

---

### Câu 63: CloudTrail log analysis với least effort

**Tình huống:** Công ty cần analyze và troubleshoot IAM permissions-related Access Denied errors và Unauthorized errors. AWS CloudTrail đã enabled. LEAST effort.

**Đáp án đúng: D) Search CloudTrail logs with Amazon QuickSight. Create a dashboard to identify the errors.**

> **Lý do:** Yêu cầu là "**least effort**". CloudTrail đã ghi log vào S3; QuickSight đọc được dữ liệu đó (thường qua Athena) và cho dựng dashboard bằng kéo thả, lọc theo `errorCode` như `AccessDenied` hay `UnauthorizedOperation` để thấy ai, ở đâu, gặp lỗi gì. Không phải viết script hay dựng hạ tầng. Ba đáp án còn lại đều cần viết code hoặc dựng thêm hệ thống.

**Tại sao các đáp án khác sai:**
- **A) Create a custom script and execute against CloudTrail logs using AWS Batch** — Phải tự viết script và cấu hình môi trường Batch (job queue, compute environment): nhiều effort hơn.
- **B) Search CloudTrail logs with Amazon RedShift** — Phải dựng data warehouse Redshift và nạp log vào trước khi query: quá nặng cho việc tra lỗi.
- **C) Write custom scripts to query CloudTrail logs using AWS Glue** — Lại là tự viết script (ETL), tăng effort so với dashboard có sẵn.

---

## AWS Machine Learning

### Điểm cần nhớ

> **Bức tranh chung:** AWS có sẵn nhiều dịch vụ AI "gọi API là dùng", không cần biết machine learning. Mẹo làm bài: **nhìn loại dữ liệu đầu vào** (âm thanh, ảnh/video, văn bản, tài liệu scan) là đoán ra dịch vụ.

**Amazon Transcribe (âm thanh → chữ)**
- **Hiểu đơn giản:** Chuyển **giọng nói thành văn bản**. Có tính năng **speaker diarization** (phân biệt người nói): đánh dấu đoạn nào do người 1, đoạn nào do người 2 nói.
- **Chọn khi đề có:** "call center", "ghi âm cuộc gọi", "transcript", "nhận diện nhiều người nói".

**Amazon Rekognition (ảnh/video)**
- Nhận diện **vật thể, khuôn mặt, cảnh, chữ trong ảnh/video**. **Không xử lý audio.**

**Amazon Translate (dịch văn bản)**
- Dịch **văn bản** giữa các ngôn ngữ. Không nhận diện người nói.

**Amazon Textract (tài liệu scan)**
- Trích **chữ, bảng, form** từ tài liệu scan/PDF/ảnh chụp giấy tờ. Không dùng để query hay phân tích dữ liệu.

**Amazon Athena (để phân tích kết quả)**
- Transcript của Transcribe lưu ra **S3** (dạng JSON) → dùng **Athena** chạy SQL trực tiếp lên các file đó để tìm xu hướng, không cần dựng database.

**Mẹo nhớ:** **Trans*cribe*** = chép lại lời nói (scribe = người chép) · **Trans*late*** = dịch · **Rekog**nition = nhìn (recognize hình ảnh) · **Text**ract = rút chữ (extract text) từ giấy tờ.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Audio → text, nhận diện nhiều người nói | Transcribe |
| Query/phân tích file transcript trên S3 | Athena |
| Nhận diện vật thể/khuôn mặt trong ảnh, video | Rekognition |
| Dịch ngôn ngữ | Translate |
| Trích chữ, bảng từ tài liệu scan | Textract |

---

### Câu 64: Customer call center với speaker recognition và transcript analysis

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
| AWS Snowball Edge | Physical transfer khi bandwidth không đủ (đề thường tính 80 TB/thiết bị; đời mới lớn hơn) |
| AWS DataSync | Online data transfer qua network |
| AWS DMS | Database migration và ongoing replication (CDC) |
| AWS SMS | Virtual machine migration (đã ngừng, thay bằng AWS Application Migration Service - MGN) |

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
