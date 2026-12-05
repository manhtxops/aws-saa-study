# AWS SAA - Đề 2: Study Guide theo Chủ Đề

---

## AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** Compute là "máy chạy code". Trên AWS có 3 kiểu chính: **EC2** (máy ảo, bạn tự lo hệ điều hành và app), **container** (ECS/EKS; chạy trên EC2 hoặc trên **Fargate** nếu không muốn quản lý máy), và **Lambda** (chỉ đưa code lên, mỗi lần chạy tối đa 15 phút). Câu hỏi compute trong đề này xoay quanh 3 chuyện: (1) **đặt máy ở đâu** để mạng và ổ đĩa nhanh nhất, (2) **tự động tăng/giảm số máy** (Auto Scaling) đúng lúc, theo đúng metric, (3) **chịu được sự cố** (nhiều AZ, DR sang region khác) mà vẫn rẻ.

#### Nhóm A: Đặt EC2 ở đâu, dùng ổ nào

**Placement Group (3 loại)**
- **Hiểu đơn giản:** Một "chỉ thị xếp chỗ" cho EC2: bảo AWS đặt các instance **sát nhau** hay **tách xa nhau** trên phần cứng vật lý.
- **Cluster:** dồn các instance **sát nhau trong 1 AZ** → mạng giữa các node có latency thấp nhất, thông lượng cao nhất. Dành cho **HPC**, tính toán song song. Đánh đổi: phần cứng khu đó gặp sự cố thì cả cụm bị ảnh hưởng.
- **Spread:** mỗi instance nằm trên **một rack phần cứng riêng** (tối đa 7 instance đang chạy mỗi AZ cho mỗi group) → vài máy quan trọng không bao giờ chết cùng lúc.
- **Partition:** chia instance thành nhiều **partition**, mỗi partition dùng nhóm rack riêng → dành cho hệ phân tán lớn như **Hadoop, Cassandra, Kafka** (rack hỏng chỉ ảnh hưởng 1 partition).
- **Mẹo nhớ:** Cluster = "ngồi sát nhau" (nhanh nhất) · Spread = "rải ra" (an toàn từng máy) · Partition = "chia ngăn" (an toàn từng nhóm máy).

**Instance Store**
- **Hiểu đơn giản:** Ổ SSD (thường là NVMe) **gắn thẳng vào máy chủ vật lý** đang chạy EC2 của bạn, không đi qua mạng như EBS → I/O cực nhanh, latency cực thấp.
- **⚠️ Đánh đổi:** Dữ liệu là **tạm thời (ephemeral)**: stop, terminate hoặc phần cứng hỏng là **mất** (reboot thì vẫn còn).
- **Chọn khi đề có:** "block storage hiệu năng cao nhất", "hàng triệu transaction/giây", **kèm** "ứng dụng tự replicate dữ liệu / mất instance không mất dữ liệu" (database phân tán, cache, buffer).
- **⚠️ Khác EBS:** EBS là ổ qua mạng, bền (dữ liệu còn khi stop), snapshot được, nhưng latency cao hơn instance store.

#### Nhóm B: Auto Scaling (tự tăng/giảm số máy)

**Auto Scaling Group (ASG)**
- **Hiểu đơn giản:** Một "đội trưởng" luôn giữ số EC2 đúng như bạn muốn: máy chết thì thay máy mới, tải cao thì thêm máy, tải thấp thì bớt máy.
- **3 con số:** **min** = sàn (không bao giờ ít hơn) · **max** = trần · **desired** = số máy muốn chạy *ngay bây giờ*. Muốn "có sẵn 10 máy lúc 8h sáng" thì chỉnh **desired**, đừng khóa min = max.
- **Cách dựng:** Chụp **AMI** (bản "đóng băng" của máy đang chạy, gồm OS + app) → khai báo AMI trong **launch template** → ASG dùng template đó để sinh máy mới. Đặt **ALB** phía trước để chia tải cho các máy. App phải **stateless** (không lưu dữ liệu riêng trên từng máy).
- **High availability:** cho ASG trải trên **nhiều AZ** (vd 4 máy ở AZ-a + 4 máy ở AZ-b); ASG tự cân bằng số máy giữa các AZ. Một ASG **chỉ nằm trong 1 region**, không trải sang region khác được.
- **⚠️ Bẫy:** "Nhiều subnet" chưa chắc là nhiều AZ (nhiều subnet có thể nằm cùng 1 AZ). Đề hỏi HA thì tìm chữ **Availability Zones**.

**Các kiểu scaling policy**
- **Target tracking:** "Giữ CPU quanh 50%" → AWS tự tính cần thêm/bớt bao nhiêu máy. Dễ dùng nhất, lựa chọn mặc định khi tải **không đoán trước được**.
- **Step / Simple scaling:** "CPU > 70% thì thêm 2 máy" → bạn tự định nghĩa từng bước.
- **Scheduled scaling:** "8h45 sáng thứ 2 đến thứ 6 đặt desired = 10" → khi **biết trước giờ cao điểm**. Máy đã sẵn sàng *trước khi* tải tới.
- **Predictive scaling:** học từ lịch sử (theo ngày/tuần) để scale trước. Vô dụng khi đề nói peak **không dự đoán được**.
- **⚠️ Bẫy:** Các policy phản ứng theo metric (target tracking, step) luôn **trễ một nhịp**: phải chờ metric vượt ngưỡng rồi mới bật máy, máy mới lại cần thời gian khởi động. Đề kêu "chậm đầu giờ sáng, giờ cố định" → **Scheduled**.

**Scale theo hàng đợi SQS**
- **Hiểu đơn giản:** Khi các worker lấy việc từ SQS, **số message đang chờ trong queue** (`ApproximateNumberOfMessages`) mới là thước đo "còn bao nhiêu việc tồn đọng", chính xác hơn CPU.
- **Cách làm:** Target tracking theo độ dài queue (AWS khuyến nghị dùng **backlog per instance** = số message đang chờ / số instance). Queue dài thì thêm worker, queue ngắn thì bớt.
- **Chọn khi đề có:** "SQS", "queue length tăng", "processing tier quá tải", "peak không đoán trước".

**ECS Service Auto Scaling**
- **Hiểu đơn giản:** Auto Scaling cho **số task (container)** của một ECS service. Với **Fargate** không có EC2 nào để bạn quản lý, nên **EC2 Auto Scaling không dùng được**; phải dùng ECS Service Auto Scaling.
- **Cách hoạt động:** Target tracking theo CPU/memory/số request ALB; AWS tự tạo CloudWatch alarm và tăng/giảm số task khi alarm kích hoạt.
- **⚠️ Bẫy:** "EC2 Auto Scaling" cho app chạy Fargate là sai; "viết Lambda để tự scale ECS" là thừa vì tính năng đã có sẵn.

**AWS Compute Optimizer**
- **Hiểu đơn giản:** "Bác sĩ tư vấn size máy": đọc metric CloudWatch của EC2 rồi gợi ý **instance type** phù hợp hơn (to hơn nếu đang quá tải, nhỏ hơn nếu đang lãng phí).
- **Mẹo nhớ:** Compute Optimizer = **scale dọc (vertical)**, đổi máy to/nhỏ. ASG + ALB = **scale ngang (horizontal)**, thêm/bớt số máy. Đáp án ghép ngược hai thứ này là sai.

#### Nhóm C: Chọn nơi chạy code

**Lambda: tối đa 15 phút mỗi lần chạy**
- Task chạy 1 giờ → **loại Lambda ngay**, dù đề có nói "serverless" hay "ít quản lý".

**AWS Batch, App Runner (hay xuất hiện làm đáp án nhiễu)**
- **AWS Batch:** dịch vụ chạy **batch job** (mỗi job đóng gói thành container), tự lo hàng đợi job và máy chạy. Mạnh, nhưng phải đóng gói container và dựng compute environment, job queue, job definition.
- **App Runner:** chạy **web app/API** từ container hoặc source code, tự scale theo request. Không dành cho job chạy theo lịch.
- **Mẹo nhớ:** App đang chạy ổn trên EC2 + đề nhấn "**ít operational overhead nhất**" → thường là **AMI + ASG** (không phải viết lại hay đóng gói lại app).

#### Nhóm D: Disaster Recovery (DR) sang region khác

**4 mức DR (rẻ → đắt, phục hồi chậm → nhanh)**
- **Backup & Restore:** chỉ có bản backup; sự cố mới dựng lại từ đầu → RTO tính bằng giờ.
- **Pilot Light:** dữ liệu **luôn được replicate** sang region dự phòng, còn compute **tắt hoặc để 0** → sự cố thì bật lên. RTO cỡ vài chục phút, chi phí thấp.
- **Warm Standby:** region dự phòng chạy sẵn một bản thu nhỏ.
- **Multi-site Active-Active:** cả hai region chạy đầy đủ, đắt nhất.
- **RTO** = được phép "sập" bao lâu · **RPO** = được phép mất bao nhiêu dữ liệu (tính theo thời gian).

**Pattern: Aurora Global Database + ASG capacity = 0 + Route 53 failover**
- **Aurora Global Database:** Aurora tự replicate dữ liệu sang region thứ hai với độ trễ rất thấp; khi region chính sập thì promote region phụ thành chính.
- **ASG desired/max = 0** ở region phụ: đã cấu hình sẵn nhưng **không chạy máy nào** → không tốn tiền compute; khi failover thì tăng capacity lên.
- **Route 53 active-passive failover:** health check thấy region chính chết → DNS tự trỏ sang region phụ.
- **Chọn khi đề có:** "RTO vài chục phút", "DR không cần chạy khi primary còn sống", "region-wide outage", "tiết kiệm".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| HPC, latency mạng thấp nhất giữa các node, 1 AZ | Cluster placement group |
| Vài instance quan trọng không được hỏng cùng lúc | Spread placement group |
| Hadoop/Cassandra/Kafka, cô lập lỗi theo rack | Partition placement group |
| Block storage nhanh nhất, app tự replicate dữ liệu | Instance store |
| HA cho ASG đang ở 1 AZ, không sửa app | ASG trải trên nhiều AZ |
| App chạy ECS Fargate cần tự scale | ECS Service Auto Scaling (target tracking) |
| Worker đọc SQS, queue dài, peak không đoán trước | Target tracking theo số message trong queue |
| Chậm đầu giờ sáng, giờ cao điểm cố định | Scheduled action đặt desired capacity |
| Task chạy lâu hơn 15 phút | Không dùng Lambda |
| App đang chạy trên EC2, cần scale, ít công nhất | AMI + launch template + ASG (+ ALB) |
| Gợi ý instance type phù hợp (scale dọc) | Compute Optimizer |
| DR, RTO ~30 phút, DR không chạy khi primary ổn | Pilot light: Aurora Global DB + ASG = 0 + Route 53 failover |

---

### Câu 1: HPC cần độ trễ mạng thấp, thông lượng cao trong một AZ

**Tình huống:** Ứng dụng HPC cần độ trễ mạng thấp và thông lượng cao giữa các node, được triển khai trong một AZ. Cách triển khai nào cho hiệu năng inter-node tốt nhất?

**✅ Đáp án đúng: B) In a cluster placement group**
> **Lý do:** Cluster placement group đặt tất cả EC2 instances lại gần nhau về mặt vật lý trong cùng một AZ, cung cấp băng thông mạng cao nhất và độ trễ thấp nhất - đây chính xác là yêu cầu của HPC.

**❌ Tại sao các đáp án khác sai:**
- **A) In a partition placement group** — Partition group chia instance thành các nhóm nằm trên rack khác nhau để rack hỏng chỉ ảnh hưởng một nhóm (dùng cho Hadoop, Cassandra, Kafka). Mục tiêu là cô lập lỗi, không phải đặt các node sát nhau để giảm latency mạng như đề yêu cầu.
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
- **C) Create an Auto Scaling template that can be used to quickly create more instances in another Region** — Template chỉ là "bản mẫu" để tạo máy khi cần, bản thân nó không chạy instance nào. Khi AZ hiện tại sập thì vẫn phải có người tạo máy ở region khác, rồi còn phải lo load balancer, DNS và dữ liệu ở region đó. Như vậy không có HA tự động, và nhiều thay đổi hơn hẳn việc cho ASG trải sang AZ thứ hai.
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
- **A) Use AWS Batch** — Batch chạy job dưới dạng container, nên phải đóng gói lại từng task (viết bằng nhiều ngôn ngữ khác nhau) thành container image, rồi dựng compute environment, job queue, job definition và lịch chạy. Làm được, nhưng nhiều việc hơn so với chụp AMI của máy đang chạy sẵn và đưa vào ASG. (Lưu ý: câu này cộng đồng ôn thi còn tranh luận giữa A và D; đáp án D được chọn vì đề nhấn "ít operational overhead nhất".)
- **B) Convert the EC2 instance to a container. Use AWS App Runner** — Chuyển đổi sang container đòi hỏi nhiều công việc và không phải cách đơn giản nhất.
- **C) Copy the tasks into AWS Lambda functions** — Lambda có giới hạn 15 phút, không phù hợp cho tasks chạy 1 giờ.

---

### Câu 6: SQS queue length tăng cao khi peak, processing tier bị quá tải

**Tình huống:** Hệ thống 3-tier dùng SQS để decouple. Khi peak, processing tier đạt 100% CPU và queue length tăng mạnh. Peak periods không thể dự đoán.

**✅ Đáp án đúng: C) Configure an Amazon EC2 Auto Scaling target tracking policy for the processing tier instances. Use the SQS ApproximateNumberOfMessages metric to dynamically scale the tier based on queue length**
> **Lý do:** Target tracking với metric `ApproximateNumberOfMessages` của SQS là cách tốt nhất để scale processing tier - khi queue dài thì thêm instances, khi queue ngắn thì giảm. Đây là phản ánh trực tiếp của nhu cầu thực tế.

**❌ Tại sao các đáp án khác sai:**
- **A) Use predictive scaling with CPU utilization** — Predictive scaling không hiệu quả với traffic không thể dự đoán. CPU không phải metric tốt nhất cho queue-based workloads.
- **B) Deploy ElastiCache for Redis + scheduled scaling** — Cache chỉ giảm tải đọc cho tầng database, trong khi chỗ nghẽn là processing tier (CPU 100%, queue dài ra). Scheduled scaling lại cần biết trước giờ peak, mà đề nói peak không dự đoán được.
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
- **B) Active-active failover with RDS Cross-Region Read Replicas** — Active-active nghĩa là region thứ hai luôn chạy đầy đủ, vi phạm yêu cầu "DR không cần chạy khi primary còn khả dụng" và tốn tiền gấp đôi. Ngoài ra read replica chỉ đọc được; khi failover phải promote thủ công thành DB độc lập, kém hơn Aurora Global Database.
- **C) AWS Backup + CloudFormation templates upon failure** — Tạo infrastructure từ đầu sau khi failure sẽ làm RTO vượt quá 30 phút.
- **D) CloudWatch alarm to increase ASG capacity** — Ít hiệu quả hơn so với Aurora Global Database, thêm độ phức tạp.

---

### Câu 9: ASG scale down ban đêm, nhân viên phàn nàn chậm đầu buổi sáng

**Tình huống:** ASG scale lên 10 giờ làm việc, scale xuống 2 qua đêm. Nhân viên phàn nàn chậm vào đầu ngày làm việc.

**✅ Đáp án đúng: D) Implement a scheduled action that sets the desired capacity to 10 before business hours begin**
> **Lý do:** Scheduled scaling cho phép đặt lịch scale trước khi giờ cao điểm bắt đầu (ví dụ 8:45 sáng), đảm bảo đủ capacity ngay từ đầu buổi sáng mà không tốn chi phí giữ nhiều instances ban đêm.

**❌ Tại sao các đáp án khác sai:**
- **A) Step scaling with lower CPU threshold and shorter cooldown** — Vẫn có độ trễ khi scale up, instances cần thời gian để sẵn sàng, có thể không kịp đầu buổi sáng.
- **B) Scheduled action sets minimum and maximum capacity to 10** — Đặt min = max = 10 là "khóa cứng" ASG ở đúng 10 máy: không scale in khi vắng, không scale out thêm khi cần, và nếu không có action khác mở khóa thì giữ 10 máy cả đêm (tốn tiền). Chỉ cần đặt **desired** = 10 để có sẵn 10 máy lúc sáng, sau đó ASG vẫn tự điều chỉnh bình thường.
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

### Điểm cần nhớ

> **Bức tranh chung:** AWS có 3 kiểu lưu trữ, giống 3 kiểu "ổ" ngoài đời: **Block** (ổ cứng gắn vào 1 máy: EBS, instance store), **File** (thư mục dùng chung qua mạng, như ổ share của công ty: EFS, FSx), **Object** (kho chứa file kèm metadata, truy cập qua HTTP: S3). Câu hỏi storage thường hỏi: (1) **Windows hay Linux**, có **nhiều máy dùng chung** không, (2) **hybrid**: on-premises muốn đẩy dữ liệu lên cloud nhưng vẫn truy cập nhanh tại chỗ, (3) **S3 class nào rẻ nhất** theo tần suất truy cập, (4) **bảo mật** (mã hóa, chia sẻ an toàn, chống xóa nhầm).

#### Nhóm A: File system dùng chung (nhiều máy cùng truy cập)

**Amazon EFS**
- **Hiểu đơn giản:** Ổ mạng dùng chung giao thức **NFS** cho **Linux**. Nhiều EC2 ở nhiều AZ mount cùng lúc và thấy cùng một bộ file. Dung lượng tự co giãn, không cần cấp phát trước.
- **Chọn khi đề có:** "nhiều EC2 / ASG cùng đọc ghi một bộ dữ liệu", "user chỉ thấy một phần file sau khi scale ra nhiều instance", "ít sửa code" (app vẫn đọc ghi file như trên ổ cũ).
- **Performance mode:** **General Purpose** (mặc định, latency thấp, hợp đa số app) · Max I/O (cho rất nhiều client song song, đổi lại latency cao hơn).
- **⚠️ Bẫy:** EFS **không dùng cho Windows** (Windows dùng SMB). Thấy Windows thì loại EFS.

**Amazon FSx for Windows File Server**
- **Hiểu đơn giản:** Ổ share Windows do AWS quản lý: giao thức **SMB**, tích hợp **Active Directory** (user đăng nhập bằng tài khoản AD như cũ, giữ nguyên phân quyền Windows), có bản **Multi-AZ** để chịu lỗi.
- **Chọn khi đề có:** "Windows file share / NAS của Windows", "Active Directory", "SMB", "Windows failover cluster cần shared storage nhiều AZ".
- **Mẹo nhớ:** Windows + dùng chung file → **FSx for Windows**. Gần như luôn đúng.

**Amazon FSx for Lustre**
- **Hiểu đơn giản:** File system **song song tốc độ cực cao** cho **Linux HPC / machine learning**: hàng trăm máy đọc ghi cùng lúc.
- **Cách hoạt động:** Liên kết với một **S3 bucket**: dữ liệu trong S3 hiện ra dưới dạng file để xử lý, kết quả ghi ngược về S3. S3 làm "kho lạnh" rẻ, Lustre làm "bàn làm việc nóng".
- **Chọn khi đề có:** "HPC", "parallel", "Linux", "hot storage + cold storage", "native file system interface + lưu lâu dài rẻ".
- **⚠️ Bẫy:** Lustre chỉ nằm trong **1 AZ** và sinh ra cho HPC. App web thông thường cần share file giữa nhiều AZ thì dùng **EFS**.

**Amazon EBS**
- **Hiểu đơn giản:** "Ổ cứng gắn ngoài" cho **1 EC2**, nằm trong **1 AZ**. Dữ liệu bền (còn khi stop máy), snapshot được.
- **⚠️ Ngoại lệ Multi-Attach:** io1/io2 gắn được vào nhiều instance, nhưng **vẫn trong cùng 1 AZ** → không phải giải pháp share giữa nhiều AZ.
- **⚠️ Bẫy:** Chuyển app từ 1 EC2 + EBS sang nhiều EC2 → mỗi máy có EBS riêng, user thấy dữ liệu "lúc có lúc không". Cách sửa: đưa dữ liệu sang **EFS**, không phải viết script đồng bộ hay bật sticky session.

#### Nhóm B: Hybrid storage (on-premises dùng cloud)

**AWS Storage Gateway**
- **Hiểu đơn giản:** Một máy ảo (hoặc thiết bị) đặt **tại data center của bạn**, giả làm ổ lưu trữ quen thuộc cho server on-prem, nhưng dữ liệu thật nằm trên AWS. Có **local cache** nên dữ liệu hay dùng vẫn mở nhanh.
- **Ví von:** Như tủ hồ sơ nhỏ ở văn phòng chỉ giữ hồ sơ hay dùng, còn phần lớn gửi kho lớn bên ngoài; cần hồ sơ cũ thì kho gửi về.
- **3 loại, nhớ theo giao thức:**
  - **File Gateway (S3 File Gateway):** **file** (NFS/SMB) → mỗi file lưu thành một object trong **S3**. Dùng để thay NAS/file server, giảm footprint data center, làm đích copy cho DR.
  - **Volume Gateway:** **block** (iSCSI) → dữ liệu lưu trên AWS. **Cached mode** = dữ liệu chính trên AWS, chỉ cache phần hay dùng ở local. **Stored mode** = dữ liệu chính ở local, backup bất đồng bộ lên AWS.
  - **Tape Gateway:** giả làm **thư viện băng từ** cho phần mềm backup cũ, lưu vào S3/Glacier. Chỉ hợp backup/archive.
- **Chọn khi đề có:** "on-premises" + "giảm footprint / thay NAS" → File Gateway; "block storage / iSCSI" + "cache local cho dữ liệu hay dùng" → Volume Gateway cached.
- **⚠️ Bẫy:** Storage Gateway dành cho **server ở on-premises**. Nếu server đã chạy trên EC2 thì dùng thẳng FSx/EFS.

#### Nhóm C: S3 storage class và lifecycle (tiết kiệm tiền)

**Chọn storage class theo tần suất truy cập**
- **S3 Standard:** dùng thường xuyên.
- **S3 Standard-IA:** ít dùng nhưng cần lấy **ngay** (mili giây), dữ liệu nằm ở nhiều AZ. Phí lưu rẻ hơn, nhưng **mất phí mỗi lần đọc**.
- **S3 One Zone-IA:** như Standard-IA nhưng chỉ ở **1 AZ** → rẻ hơn, AZ đó hỏng thì mất dữ liệu. Chỉ dùng cho dữ liệu **tạo lại được** hoặc khi đề **không đòi high availability**.
- **S3 Glacier Instant Retrieval:** rất ít dùng (vài lần/năm) nhưng vẫn lấy được **ngay**; phí lưu rẻ hơn Standard-IA, phí đọc đắt hơn.
- **S3 Glacier Flexible Retrieval:** archive, lấy ra mất **vài phút đến vài giờ**.
- **S3 Glacier Deep Archive:** **rẻ nhất**, lấy ra mất tới khoảng **12 giờ** (bulk tới 48 giờ) → lưu trữ dài hạn nhiều năm vì quy định.

**Quy tắc lifecycle hay bị hỏi**
- Object phải ở S3 Standard **ít nhất 30 ngày** thì lifecycle mới chuyển được sang **Standard-IA / One Zone-IA**. Đáp án "chuyển sang IA sau 7 ngày" là sai.
- Số ngày trong lifecycle rule **tính từ lúc object được tạo**, không tính từ lần chuyển trước.
- **Expiration** = tự xóa object khi tới hạn. Đề nói "sau đó không cần nữa" → expire, đừng chuyển sang Glacier.
- **Phí tối thiểu cho file nhỏ:** Standard-IA, One Zone-IA, Glacier Instant Retrieval tính tiền mỗi object **tối thiểu 128 KB**; Glacier Flexible Retrieval / Deep Archive cộng thêm khoảng **40 KB metadata** mỗi object. → Hàng triệu file vài KB nên **gom thành object lớn** trước khi đưa vào các class này.
- **Mẹo nhớ:** "Ít truy cập + **immediately available** + **highly available**" → Standard-IA (không phải One Zone-IA, không phải Glacier Flexible/Deep Archive).

#### Nhóm D: Bảo mật dữ liệu

**Client-side vs Server-side encryption**
- **Server-side (SSE-S3, SSE-KMS, SSE-C):** bạn gửi dữ liệu **chưa mã hóa** (qua HTTPS) lên, **S3 mã hóa khi ghi xuống đĩa**.
- **Client-side:** ứng dụng **tự mã hóa trước khi upload**, S3 chỉ nhận dữ liệu đã mã hóa. Key có thể lấy từ **AWS KMS** (vd dùng Amazon S3 Encryption Client).
- **Chọn khi đề có:** "phải mã hóa **trước khi** upload / trước khi dữ liệu rời khỏi app" → **client-side encryption + KMS key**.
- **⚠️ Bẫy:** "Client-side với S3 managed key" là sai: key của SSE-S3 do S3 giữ, bạn không lấy ra để tự mã hóa được. SSE-C dù là "customer-provided key" vẫn là **server-side**.

**Presigned URL**
- **Hiểu đơn giản:** Một **đường link tạm thời có chữ ký**, ai cầm link thì tải (hoặc upload) được **đúng một object** trong thời gian giới hạn, không cần tài khoản AWS.
- **Chọn khi đề có:** "chia sẻ file S3 với bên ngoài (vendor, khách hàng)", "an toàn nhất", "tạm thời".
- **⚠️ Bẫy:** Đưa access key, mở bucket public, hay tạo IAM user cho vendor đều kém an toàn hoặc tốn công hơn.

**Mã hóa at rest cho EBS và RDS**
- Bật encryption với **KMS key** cho cả EBS volume và RDS database. "At rest" = dữ liệu đang nằm trên đĩa.
- **⚠️ Khác in-transit:** ACM / SSL/TLS = mã hóa **trên đường truyền**, không phải at rest. DLM (Data Lifecycle Manager) chỉ tự động tạo/xóa snapshot, không mã hóa gì.
- **Lưu ý:** Volume/DB đã tạo mà chưa mã hóa thì không bật thẳng được; phải snapshot → copy snapshot có bật mã hóa → tạo lại từ bản copy.

**Recycle Bin (cho EBS snapshot)**
- **Hiểu đơn giản:** "Thùng rác" cho EBS snapshot (và AMI): snapshot bị xóa không mất ngay mà nằm trong Recycle Bin theo **retention rule** (vd 7 ngày); trong thời gian đó khôi phục được, hết hạn mới bị xóa vĩnh viễn.
- **Chọn khi đề có:** "xóa nhầm snapshot", "không muốn giữ mãi", "ít effort".
- **⚠️ Khác DLM:** DLM tạo/xóa snapshot theo lịch, không chống xóa nhầm. IAM deny xóa thì chặn luôn cả việc dọn dẹp hợp lệ.

#### Nhóm E: Truy cập S3 đa region, web tĩnh, chuyển dữ liệu lớn

**S3 Multi-Region Access Points**
- **Hiểu đơn giản:** **Một endpoint toàn cầu** đứng trước nhiều bucket ở nhiều region. App chỉ gọi một địa chỉ, AWS tự đưa request tới bucket **gần nhất** (latency thấp nhất), đi trên **mạng AWS** thay vì internet công cộng.
- **Cách dùng:** Bật thêm **Cross-Region Replication (CRR)** để dữ liệu các bucket giống nhau. **Active-active** = mọi bucket đều nhận request (bucket gần nhất phục vụ); **active-passive** = chỉ một bucket nhận, muốn chuyển sang bucket kia phải chủ động kích hoạt failover.
- **Chọn khi đề có:** "S3 nhiều region", "route tới bucket gần nhất", "single global endpoint", "ít quản lý".

**Website tĩnh: S3 + CloudFront**
- Website chỉ có HTML/CSS/JS/ảnh → bỏ EC2 + ALB, đưa lên **S3**, đặt **CloudFront** phía trước để cache ở edge. Rẻ hơn nhiều, không còn server phải vận hành.

**Snowball và DataSync (chi tiết ở phần Migration)**
- **Snowball:** AWS gửi thiết bị tới, bạn copy dữ liệu vào rồi gửi trả; dữ liệu **không đi qua internet** và được nạp vào **S3** (không vào thẳng Glacier, phải dùng lifecycle).
- **DataSync:** copy dữ liệu **qua mạng** từ on-prem lên S3/EFS/FSx, chọn được storage class đích ngay khi copy.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Windows file share, SMB, Active Directory | FSx for Windows File Server |
| Windows failover cluster cần shared storage nhiều AZ | FSx for Windows (Multi-AZ) |
| Nhiều EC2 Linux ở nhiều AZ dùng chung dữ liệu, ít sửa code | EFS |
| HPC Linux, parallel file system, lưu lâu dài rẻ | FSx for Lustre + S3 |
| On-prem thay NAS, giảm footprint, cache local | Storage Gateway File Gateway |
| On-prem block (iSCSI), dữ liệu chính trên cloud, cache local | Volume Gateway cached mode |
| Mã hóa trước khi upload | Client-side encryption + KMS key |
| Chia sẻ một object S3 tạm thời với bên ngoài | Presigned URL |
| Ít truy cập, cần lấy ngay, highly available | S3 Standard-IA (sớm nhất sau 30 ngày) |
| Lưu trữ nhiều năm, rẻ nhất | S3 Glacier Deep Archive |
| Hàng triệu file rất nhỏ vào IA/Glacier | Gom thành object lớn trước |
| Dữ liệu hết cần dùng | Lifecycle expiration |
| Chống xóa nhầm EBS snapshot | Recycle Bin |
| S3 nhiều region, 1 endpoint, bucket gần nhất | Multi-Region Access Points (active-active) + CRR |
| Website tĩnh, giảm chi phí | S3 + CloudFront |

---

### Câu 11: Windows NAS migration sang AWS - resilient và durable

**Tình huống:** Windows server dùng NAS on-premises. Migrate sang EC2 Windows instances ở nhiều AZ. Cần giải pháp thay thế NAS resilient nhất.

**✅ Đáp án đúng: C) Migrate the file share to Amazon FSx for Windows File Server**
> **Lý do:** FSx for Windows File Server hỗ trợ SMB protocol (giống NAS Windows), tích hợp Active Directory, hỗ trợ Multi-AZ deployment, đây là giải pháp duy nhất cung cấp shared storage resilient cho Windows instances.

**❌ Tại sao các đáp án khác sai:**
- **A) Migrate to Amazon EBS** — Một EBS volume chỉ nằm trong 1 AZ và gắn vào 1 instance, nên các EC2 ở nhiều AZ không thể cùng dùng một ổ như NAS; AZ đó sập là mất truy cập.
- **B) Migrate to AWS Storage Gateway** — Storage Gateway là cầu nối cho server **ở on-premises** dùng storage của AWS. Ở đây server đã chuyển lên EC2, thêm gateway chỉ là một lớp trung gian (và chính máy gateway thành điểm lỗi), không resilient bằng một file share Multi-AZ được quản lý sẵn.
- **D) Migrate to Amazon EFS** — EFS không hỗ trợ Windows instances (chỉ NFS, Linux).

---

### Câu 12: HPC workload cần hot storage + cold storage - chọn 2

**Tình huống:** HPC application cần hot high-performance parallel storage khi chạy và cold storage khi không dùng. Chọn 2 giải pháp.

**✅ Đáp án đúng: A) Amazon S3 for cold data storage + D) Amazon FSx for Lustre for high-performance parallel storage**
> **Lý do:** FSx for Lustre là giải pháp tối ưu cho HPC workloads (parallel file system), tích hợp native với S3. S3 là lưu trữ lạnh tiết kiệm nhất, và FSx for Lustre có thể đọc/ghi trực tiếp từ S3 bucket.

**❌ Tại sao các đáp án khác sai:**
- **B) Amazon EFS for cold storage** — FSx Lustre tích hợp native với S3, không phải EFS. S3 rẻ hơn EFS cho cold storage.
- **C) Amazon S3 for high-performance parallel storage** — S3 không phải file system, không phù hợp cho HPC parallel workloads.
- **E) Amazon FSx for Windows for high-performance parallel storage** — FSx for Windows dành cho Windows workloads với SMB, không tối ưu cho HPC Linux.

---

### Câu 13: Users chỉ thấy subset documents sau khi migrate sang multi-AZ

**Tình huống:** Ứng dụng upload/share documents, chuyển từ 1 EC2+EBS sang ASG nhiều AZ. Sau đó users chỉ thấy một phần documents.

**✅ Đáp án đúng: C) Copy the data from all EBS volumes to Amazon EFS. Modify the application to save new documents to Amazon EFS**
> **Lý do:** Vấn đề là mỗi EC2 có EBS riêng, không chia sẻ. EFS là shared file system cho phép nhiều EC2 trong nhiều AZ đồng thời đọc/ghi, giải quyết triệt để vấn đề.

**❌ Tại sao các đáp án khác sai:**
- **A) Run a script to synchronize EBS volumes** — Phức tạp, khó đồng bộ real-time, dễ xảy ra race condition.
- **B) Use Sticky Sessions with ALB** — Sticky session chỉ giữ user trên cùng 1 instance, họ vẫn không thấy documents của instance khác.
- **D) Configure ALB to send request to all servers** — Không có cơ chế để biết document nào trên server nào.

---

### Câu 14: HPC Linux cần native file system interface + long-term storage tiết kiệm

**Tình huống:** HPC workload trên EC2 Linux, sinh ra nhiều small output files. Cần native file system interface và lưu trữ dài hạn tiết kiệm.

**✅ Đáp án đúng: A) Amazon FSx for Lustre with Amazon S3**
> **Lý do:** FSx for Lustre cung cấp native file system interface cho Linux, S3 là lưu trữ dài hạn tiết kiệm nhất. FSx for Lustre tích hợp native với S3 - dữ liệu được present như files, kết quả ghi ngược về S3.

**❌ Tại sao các đáp án khác sai:**
- **B) FSx for Windows with S3** — FSx for Windows dùng SMB, sinh ra cho Windows; nó không phải file system HPC cho Linux và không có tính năng liên kết dữ liệu trực tiếp với S3 như FSx for Lustre.
- **C) EBS with S3 Glacier** — EBS không cung cấp shared high-performance file system interface.
- **D) AWS DataSync with S3 Intelligent-Tiering** — DataSync là công cụ migrate/sync dữ liệu, không phải shared file system.

---

### Câu 15: Mã hóa data trước khi upload S3

**Tình huống:** Cần mã hóa sensitive data trước khi upload lên S3. Bộ phận bảo mật yêu cầu dữ liệu phải được mã hóa trước khi upload.

**✅ Đáp án đúng: B) Use client-side encryption with a master key stored in AWS KMS**
> **Lý do:** Client-side encryption mã hóa data trước khi gửi đến S3. Với key từ AWS KMS, bạn có thể mã hóa tại ứng dụng trước khi upload. Server-side encryption chỉ mã hóa sau khi data đã đến S3.

**❌ Tại sao các đáp án khác sai:**
- **A) Server-side encryption with customer-provided keys** — Mã hóa xảy ra ở phía AWS sau khi upload, không đáp ứng yêu cầu.
- **C) Client-side encryption with S3 managed keys** — Không thể dùng S3 managed keys cho client-side encryption.
- **D) Server-side encryption with keys in KMS** — Mã hóa ở phía AWS, không phải trước khi upload.

---

### Câu 16: Chia sẻ log file 5GB trên S3 với vendor một cách an toàn nhất

**Tình huống:** Log file 5GB trên S3 cần chia sẻ an toàn với vendor bên ngoài để troubleshoot.

**✅ Đáp án đúng: D) Generate a presigned URL and ask the vendor to download the log file before the URL expires**
> **Lý do:** Presigned URL cung cấp quyền truy cập time-limited vào object cụ thể mà không cần tạo tài khoản AWS hay cấp quyền lâu dài. Đây là cách an toàn và đơn giản nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Create access keys with admin account and share** — Cực kỳ nguy hiểm - admin access keys cấp toàn quyền AWS.
- **B) Enable default encryption + public access** — Bucket public thì bất kỳ ai cũng truy cập được, không an toàn.
- **C) Create IAM user for vendor with MFA** — Cần tạo và quản lý account, phức tạp hơn presigned URL.

---

### Câu 17: Windows NAS on-premises cần giảm footprint, tiết kiệm chi phí

**Tình huống:** Windows file server dùng NAS on-premises vài TB. Cần giảm footprint data center và chi phí lưu trữ.

**✅ Đáp án đúng: B) Configure an AWS Storage Gateway file gateway**
> **Lý do:** Storage Gateway File Gateway cho phép on-premises applications truy cập storage trên S3 thông qua file protocols (SMB/NFS). Data được lưu trên S3 (tiết kiệm), local cache cho frequently accessed files.

**❌ Tại sao các đáp án khác sai:**
- **A) Create EFS volume + IPSec VPN** — EFS chỉ hỗ trợ NFS (Linux), Windows file server dùng SMB nên không dùng được. Thêm nữa, mọi lần đọc ghi đều phải đi qua VPN trên internet, không có cache tại chỗ như File Gateway.
- **C) Create S3 bucket + S3 gateway endpoint** — S3 object storage không phải file-level storage, gateway endpoint chỉ cho private VPC access.
- **D) Storage Gateway as volume gateway** — Volume gateway dùng block protocols, trong khi NAS dùng file protocols - File Gateway phù hợp hơn.

---

### Câu 18: Windows file share + Active Directory, di chuyển lên AWS

**Tình huống:** Windows file share, users xác thực qua Active Directory. Di chuyển lên AWS, giữ nguyên authentication.

**✅ Đáp án đúng: A) Move the documents and media files to Amazon FSx for Windows File Server**
> **Lý do:** FSx for Windows File Server tích hợp native với Microsoft Active Directory, hỗ trợ SMB protocol, có thể mount từ on-premises qua VPN/DX. Đây là giải pháp duy nhất giữ nguyên authentication system hiện tại.

**❌ Tại sao các đáp án khác sai:**
- **B) Move to Amazon EFS with POSIX permissions** — POSIX permissions khác hoàn toàn với Windows permissions, yêu cầu thay đổi authentication system.
- **C) Move to Amazon FSx for Lustre** — FSx for Lustre không phù hợp cho Windows file server migration.
- **D) Move to S3 with bucket ACLs** — Object storage với ACLs hoàn toàn khác file share với AD authentication.

---

### Câu 19: Disaster recovery + low-latency access cho recent files

**Tình huống:** Cần replicate data lên AWS cho DR. Dùng scripts copy data vào Windows file server on-premises. Cần một số files gần đây truy cập với low latency.

**✅ Đáp án đúng: A) Update the script to copy data to an AWS Storage Gateway for File Gateway virtual appliance**
> **Lý do:** File Gateway hỗ trợ cùng protocols như Windows File Server (SMB), chỉ cần update destination của script. Data chính lưu trên S3, local cache cung cấp low-latency access cho recent files.

**❌ Tại sao các đáp án khác sai:**
- **B) Update script to copy to EBS** — EBS cần EC2 instance đính kèm, không có local cache on-premises.
- **C) Update script to copy to EFS** — EFS không có local cache on-premises.
- **D) Update script to copy to S3 Glacier** — Glacier có retrieval time cao, không đáp ứng yêu cầu low-latency.

---

### Câu 20: S3 lifecycle - truy cập thường 30 ngày đầu, ít dùng 90 ngày, sau đó không cần

**Tình huống:** Objects truy cập thường xuyên 30 ngày, ít dùng 90 ngày tiếp theo, sau đó không cần nữa.

**✅ Đáp án đúng: C) Transition to ONEZONE_IA after 30 days. After 90 days expire the objects**
> **Lý do:** 30 ngày đầu dùng nhiều → để ở S3 Standard. Sau đó ít dùng → chuyển sang ONEZONE_IA (30 ngày là mốc sớm nhất được phép chuyển sang IA). Khi hết giai đoạn ít dùng thì objects không còn cần → **expire** (tự xóa), không tốn thêm tiền lưu. ONEZONE_IA rẻ hơn STANDARD_IA và đề không đòi high availability cho giai đoạn này, nên chấp nhận rủi ro chỉ lưu ở 1 AZ. Lưu ý: số ngày trong lifecycle rule tính từ lúc object được tạo, nên muốn giữ đủ 30 + 90 ngày thì mốc expire thực tế là ngày 120.

**❌ Tại sao các đáp án khác sai:**
- **A) Transition to STANDARD_IA after 30 days, then GLACIER after 90 days** — Dùng Glacier thêm chi phí và phức tạp khi cuối cùng objects không còn cần thiết, nên xóa đi.
- **B) Transition to STANDARD_IA then ONEZONE_IA** — Không cần thiết phải giữ objects, nên expire.
- **D) Transition to REDUCED_REDUNDANCY** — Reduced Redundancy không được AWS khuyến nghị dùng nữa.

---

### Câu 21: S3 transactional data, phân tích tuần đầu, sau đó vẫn cần available và highly available

**Tình huống:** Data phân tích tuần đầu, sau đó cần immediate available và highly available cho occasional analysis. Giải pháp tiết kiệm nhất.

**✅ Đáp án đúng: C) Configure a lifecycle policy to transition the objects to S3 Standard-IA after 30 days**
> **Lý do:** Không thể chuyển sang Standard-IA trong 30 ngày đầu (giới hạn kỹ thuật của S3). Standard-IA (không phải One Zone-IA) đảm bảo high availability. Chuyển sau 30 ngày là sớm nhất có thể.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 Standard-IA after 7 days** — Không thể chuyển sang Standard-IA trước 30 ngày.
- **B) S3 One Zone-IA after 7 days** — Cũng không thể trước 30 ngày, và One Zone-IA kém available hơn.
- **D) S3 One Zone-IA after 30 days** — One Zone-IA có availability thấp hơn, không đáp ứng yêu cầu "highly available".

---

### Câu 22: EBS + RDS cần encryption at rest

**Tình huống:** Ứng dụng lưu data tạm trên EBS rồi lưu kết quả vào RDS. Security team yêu cầu mã hóa at rest.

**✅ Đáp án đúng: A) Configure encryption for the Amazon EBS volumes and Amazon RDS database with AWS KMS keys**
> **Lý do:** Data lưu ở cả EBS (tạm thời) và RDS, cần mã hóa cả hai. Bật encryption khi tạo volumes với KMS keys là cách tiêu chuẩn để mã hóa at rest cho cả hai service.

**❌ Tại sao các đáp án khác sai:**
- **B) Use ACM to encrypt connections** — ACM mã hóa data in-transit (TLS/SSL), không phải at rest.
- **C) Use Amazon Data Lifecycle Manager** — DLM quản lý snapshots EBS, không mã hóa data.
- **D) Configure SSL/TLS with KMS CMKs** — Không thể dùng KMS CMKs cho SSL/TLS, và SSL/TLS là mã hóa in-transit không phải at rest.

---

### Câu 23: Block storage on-premises cho medical imaging, cần cloud offload + local low-latency cache

**Tình huống:** Bệnh viện lưu imaging data trên block storage on-premises. Cần offload lên cloud nhưng frequently accessed images phải có low latency.

**✅ Đáp án đúng: A) Use AWS Storage Gateway Volume Gateway in cached mode. Configure cached volumes as iSCSI targets**
> **Lý do:** Volume Gateway cached mode lưu data chính trên AWS, cache local cho frequently accessed data với iSCSI (block storage protocol). Phù hợp cho medical imaging applications cần block-level access với local caching.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 File Gateway with NFS/SMB** — File Gateway cho file-based workloads, không phải block storage. Medical imaging thường cần block-level access.
- **C) AWS Snowball Edge** — Snowball là công cụ data transfer, không phải storage gateway liên tục.
- **D) Tape Gateway + S3 Glacier Instant Retrieval** — Tape Gateway cho backup/archival, không phù hợp cho frequently accessed data.

---

### Câu 24: Nhiều EC2 instances trong ASG cần cùng truy cập 1TB data, ít thay đổi code

**Tình huống:** Python app trên EC2 với EBS 1TB. Muốn deploy lên ASG nhiều instances. Tất cả instances cần truy cập cùng data. Cần giải pháp ít thay đổi code nhất.

**✅ Đáp án đúng: B) Use Amazon Elastic File System (Amazon EFS) and configure it in General Purpose performance mode. Mount the EFS file system on all EC2 instances**
> **Lý do:** EFS là shared file system cho Linux, nhiều EC2 instances trong nhiều AZ có thể mount đồng thời, không cần thay đổi code ứng dụng. General Purpose mode cho low latency.

**❌ Tại sao các đáp án khác sai:**
- **A) FSx for Lustre + S3** — Lustre sinh ra cho HPC, chỉ nằm trong 1 AZ, trong khi ASG trải nhiều AZ cần ổ dùng chung có sẵn ở mọi AZ. Với một app Python thông thường, Lustre phức tạp và đắt hơn cần thiết; EFS đáp ứng đủ mà đơn giản hơn.
- **C) EC2 instance as NFS server với EBS** — Single point of failure, giảm availability.
- **D) Amazon S3 with REST API** — Cần thay đổi đáng kể application code để dùng S3 API.

---

### Câu 25: 750TB data từ NAS branch office lên S3 Glacier, internet yếu

**Tình huống:** Cần chuyển 750TB từ NAS của branch office lên S3 Glacier. Kết nối internet yếu, không được làm bão hòa đường truyền.

**✅ Đáp án đúng: D) Order 10 AWS Snowball appliances and select an Amazon S3 bucket as the destination. Create a lifecycle policy to transition the S3 objects to Amazon S3 Glacier**
> **Lý do:** Snowball là thiết bị vật lý: copy dữ liệu vào rồi gửi trả AWS, dữ liệu **không đi qua đường internet yếu**. Loại Snowball Edge Storage Optimized mà đề này dựa vào có khoảng 80TB usable mỗi thiết bị → 750TB cần khoảng 10 thiết bị. Snowball chỉ nạp dữ liệu vào **S3**, không nạp thẳng vào Glacier, nên đặt S3 bucket làm đích rồi dùng lifecycle policy chuyển sang Glacier.

**❌ Tại sao các đáp án khác sai:**
- **A) Site-to-site VPN directly to S3** — Dùng internet, sẽ làm bão hòa đường truyền.
- **B) Snowball direct to S3 Glacier vault** — Snowball không hỗ trợ Glacier là destination trực tiếp.
- **C) Copy directly from NAS to S3** — Không có cách "mount" NAS thẳng vào S3; và dù copy bằng công cụ nào thì 750TB vẫn phải đi qua đường internet yếu, làm bão hòa băng thông (vi phạm yêu cầu của đề) và mất rất lâu.

---

### Câu 26: DataSync migrate small files, 1 năm đầu accessed ít, sau đó lưu trữ 7 năm

**Tình huống:** Migrate hàng triệu files nhỏ (~10KB) bằng DataSync sang S3. 1 năm đầu accessed 1-2 lần, cần immediate available. Sau 1 năm archive ít nhất 7 năm.

**✅ Đáp án đúng: A) Group files into large objects then S3 Glacier Instant Retrieval** *(gom file nhỏ thành object lớn, lưu ở S3 Glacier Instant Retrieval năm đầu, sau 1 năm lifecycle sang S3 Glacier Deep Archive để lưu 7 năm)*
> **Lý do:** Đề có 3 yêu cầu: (1) năm đầu chỉ đọc 1-2 lần nhưng phải lấy được **ngay**, (2) sau 1 năm lưu trữ ít nhất 7 năm, (3) **rẻ nhất**. Điểm mấu chốt là file rất nhỏ (~10KB): Standard-IA và Glacier Instant Retrieval tính tiền mỗi object **tối thiểu 128KB**, còn Deep Archive cộng thêm khoảng 40KB metadata cho mỗi object. Để hàng triệu file 10KB riêng lẻ thì bị tính tiền gấp nhiều lần dung lượng thật; **gom thành object lớn** xóa được khoản phí này. Glacier Instant Retrieval vẫn trả dữ liệu trong mili giây (đáp ứng "immediately available") mà phí lưu thấp hơn Standard-IA nhiều; phí đọc của nó cao hơn nhưng chỉ đọc 1-2 lần/năm nên không đáng kể. Sau 1 năm chuyển sang Deep Archive, class rẻ nhất cho lưu trữ nhiều năm.

**❌ Tại sao các đáp án khác sai:**
- **B) Large objects + S3 Standard-IA then Glacier Instant Retrieval** — Có gom file, nhưng năm đầu dùng Standard-IA đắt hơn Glacier Instant Retrieval với dữ liệu chỉ đọc 1-2 lần/năm; 7 năm lưu trữ ở Glacier Instant Retrieval cũng đắt hơn nhiều so với Deep Archive.
- **C) S3 Glacier Instant Retrieval + S3 Glacier Flexible Retrieval** — Không gom file nên hàng triệu file 10KB bị tính tối thiểu 128KB mỗi file ở Glacier Instant Retrieval; giai đoạn lưu 7 năm dùng Flexible Retrieval cũng đắt hơn Deep Archive.
- **D) DataSync to S3 Standard-IA, then S3 Deep Archive after 1 year** — Hướng đi hợp lý về class nhưng không gom file: mỗi file 10KB bị tính như 128KB ở Standard-IA và cộng ~40KB metadata ở Deep Archive. Năm đầu Standard-IA cũng đắt hơn Glacier Instant Retrieval cho dữ liệu hầu như không đọc. Vì vậy không phải phương án rẻ nhất.

---

### Câu 27: Windows clustering (active-passive) cho inventory system, multi-AZ, shared block storage

**Tình huống:** Windows Server inventory system cần shared block storage cho active-passive clustering qua nhiều AZ. Cần ít implementation effort nhất.

**✅ Đáp án đúng: A) Deploy Amazon FSx for Windows File Server in Multi-AZ mode. Configure Windows Server failover cluster using FSx as shared storage**
> **Lý do:** Yêu cầu là shared storage cho cụm Windows active-passive trải **nhiều AZ**, ít công triển khai nhất. FSx for Windows File Server Multi-AZ là storage dùng chung, tự chịu lỗi giữa 2 AZ, do AWS quản lý. Windows Server Failover Clustering chấp nhận SMB file share (loại continuously available như FSx Multi-AZ) làm shared storage, nên dù FSx là file storage chứ không phải block, nó vẫn đáp ứng nhu cầu của cluster. Các lựa chọn block khác (EBS Multi-Attach) chỉ nằm trong 1 AZ.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 with S3 File Gateway** — S3 File Gateway dùng object storage qua file interfaces, không tương thích với Windows failover clustering hay block-level storage.
- **C) Storage Gateway with cached volumes** — Storage Gateway cho hybrid environments, thêm độ phức tạp so với FSx cho AWS-native workloads.
- **D) EFS in Standard mode** — EFS cho Linux workloads, không hỗ trợ Windows failover clustering block-level requirements.

---

### Câu 28: EBS snapshots bị xóa nhầm, cần bảo vệ khỏi accidental deletion

**Tình huống:** Script cleanup vô tình xóa hết EBS snapshots. Cần giải pháp ngăn xóa nhầm mà không giữ snapshots mãi mãi. Ít development effort nhất.

**✅ Đáp án đúng: D) Apply an EBS snapshot retention rule in Recycle Bin to retain snapshots for 7 days before permanent deletion**
> **Lý do:** Recycle Bin là tính năng built-in của AWS, không cần code, cho phép khôi phục snapshots bị xóa nhầm trong khoảng thời gian cấu hình. Đây là giải pháp ít effort nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) IAM policy deny deletion for all users** — Ngăn cả việc xóa hợp lệ, gây chi phí tăng vì không xóa được snapshots cũ.
- **B) Cross-region copy daily** — Tốn kém, phức tạp, không cần thiết khi Recycle Bin là giải pháp đơn giản hơn.
- **C) Amazon Data Lifecycle Manager** — DLM quản lý tạo và xóa snapshots nhưng không bảo vệ khỏi xóa nhầm như Recycle Bin.

---

### Câu 29: S3 Multi-Region, route đến bucket gần nhất, không qua public internet, ít quản lý

**Tình huống:** App dùng S3 ở 2 regions. Cần gửi data đến S3 bucket gần nhất qua private network, failover tự động với ít quản lý S3 nhất.

**✅ Đáp án đúng: D) Set up Amazon S3 to use Multi-Region Access Points in active-active configuration with a single global endpoint. Configure S3 Cross-Region Replication**
> **Lý do:** S3 Multi-Region Access Points cung cấp single global endpoint, tự động route requests đến S3 bucket gần nhất dựa trên network conditions, không đi qua public internet. Kết hợp CRR đảm bảo dữ liệu đồng bộ.

**❌ Tại sao các đáp án khác sai:**
- **A) Active-active with regional endpoints** — Ứng dụng phải tự quản lý routing và failover, tăng complexity.
- **B) Active-passive with Multi-Region Access Points** — Ở chế độ active-passive, mọi request đều đi vào một bucket chính chứ không phải bucket **gần nhất**; muốn chuyển sang bucket còn lại phải chủ động kích hoạt failover. Không đáp ứng "route tới bucket gần nhất" và "failover tự động".
- **C) Regional endpoints + cross-account replication** — Không tối ưu routing và cần manual failover.

---

### Câu 30: Static website hosting tối ưu chi phí

**Tình huống:** Website static trên EC2 + ALB, traffic tăng, muốn tối thiểu chi phí.

**✅ Đáp án đúng: A) Move the website to an Amazon S3 bucket. Configure an Amazon CloudFront distribution for the S3 bucket**
> **Lý do:** S3 static website hosting rẻ hơn EC2 nhiều lần. CloudFront CDN cache content ở edge locations, giảm bandwidth cost và latency. Không cần EC2 instances chạy liên tục.

**❌ Tại sao các đáp án khác sai:**
- **B) S3 bucket + ElastiCache** — ElastiCache là in-memory cache, không tối ưu cho static content từ S3.
- **C) AWS Amplify + ALB** — Amplify đã là managed service, không cần ALB.
- **D) AWS Amplify + EC2 for caching** — EC2 cho caching thêm chi phí và phức tạp không cần thiết.

---

## AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** Có hai họ database: **Relational (SQL)** gồm bảng, quan hệ, transaction (RDS, Aurora) và **NoSQL** dạng key-value/document (DynamoDB). Câu hỏi database trong đề này thường xoay quanh: (1) **DB bị đọc quá nhiều** → tách việc đọc sang replica hoặc cache, (2) **serverless / tự scale** cho tải khó đoán, (3) **quá nhiều kết nối** từ Lambda, (4) **làm gì đó mỗi khi dữ liệu thay đổi**, (5) **multi-region** và **backup**. Mẹo chung: đề cần SQL/transaction thì loại DynamoDB; đề nói "ít thay đổi" thì chọn tính năng có sẵn thay vì đổi loại database.

#### Nhóm A: Giảm tải đọc cho database

**RDS Read Replica**
- **Hiểu đơn giản:** Một bản sao **chỉ đọc** của DB chính, được cập nhật liên tục bằng replication **bất đồng bộ** (có thể trễ vài giây). Read replica có **endpoint riêng**; ai muốn đọc từ replica phải trỏ query vào endpoint đó.
- **Chọn khi đề có:** "nhiều query read-only (báo cáo, business analyst) làm chậm DB chính", "cần dữ liệu gần như mới nhất", "ít thay đổi".
- **⚠️ Khác Multi-AZ:** Multi-AZ (kiểu 1 standby) dùng để **failover** khi DB chính hỏng, standby không nhận query đọc. Muốn offload đọc thì dùng read replica.

**Aurora Replica và các loại endpoint của Aurora**
- **Hiểu đơn giản:** Aurora lưu dữ liệu trên một lớp storage dùng chung (6 bản sao trên 3 AZ). Aurora Replica (tối đa 15) đọc chung storage đó nên độ trễ replication rất thấp, rẻ và nhanh để thêm.
- **4 loại endpoint:**
  - **Cluster (writer) endpoint:** để ghi, luôn trỏ tới instance chính.
  - **Reader endpoint:** chia kết nối đọc tới **tất cả** replica.
  - **Custom endpoint:** chia kết nối tới **nhóm replica do bạn chọn** (vd 3 replica cấu hình mạnh dành cho analytics).
  - **Instance endpoint:** trỏ tới đúng 1 instance, app phải tự chia tải.
- **Chọn khi đề có:** "reporting/báo cáo làm tăng CPU Aurora" → thêm Aurora Replica, chạy report qua reader endpoint; "chỉ route tới vài replica cụ thể" → custom endpoint.

**Amazon ElastiCache**
- **Hiểu đơn giản:** Bộ nhớ đệm **in-memory** (Redis OSS / Valkey / Memcached) đặt trước database. Kết quả hay được đọc nằm sẵn trong RAM, trả về trong khoảng mili giây hoặc nhanh hơn, DB đỡ phải đọc lại.
- **Ví von:** Như bảng xếp hạng viết sẵn trên bảng trắng: ai hỏi thì nhìn bảng, khỏi lục lại sổ sách mỗi lần.
- **Chọn khi đề có:** "read performance kém", "leaderboard", "session", "cùng dữ liệu bị đọc lặp đi lặp lại".
- **⚠️ Khác:** **DAX** là cache dành riêng cho **DynamoDB**. **RDS Proxy** giải quyết số kết nối, không làm đọc nhanh hơn.

#### Nhóm B: Kết nối, serverless và quản lý ít

**RDS Proxy**
- **Hiểu đơn giản:** "Tổng đài" đứng giữa app và RDS/Aurora, giữ sẵn một **pool connection** và cho rất nhiều client dùng chung.
- **Vì sao Lambda cần nó:** Mỗi Lambda chạy song song mở một connection riêng. Lúc peak có hàng nghìn Lambda → DB cạn connection → **connection timeout**. Proxy gom các kết nối lại.
- **Cách dùng:** Đổi chuỗi kết nối của app sang endpoint của proxy, gần như không sửa code. Proxy lấy credential từ Secrets Manager.
- **Chọn khi đề có:** "Lambda + RDS", "too many connections / connection timeout", "ít sửa code".

**Aurora Serverless v2**
- **Hiểu đơn giản:** Aurora (MySQL/PostgreSQL) **tự tăng giảm capacity** theo tải thực tế, trả tiền theo lượng dùng. Vẫn là relational, có transaction, có automated backup (lưu trên S3 do AWS quản lý).
- **Chọn khi đề có:** "relational + transaction" kèm "tải khó đoán / biến động" + "ít quản lý" + "tiết kiệm".
- **⚠️ Bẫy:** Đáp án DynamoDB on-demand cũng tự scale nhưng là NoSQL; đề nói "relational / structured / SQL" thì loại.

**RDS + Fargate cho app không muốn quản lý server**
- **RDS for MySQL:** AWS lo cài đặt, vá lỗi, backup database. **Fargate:** chạy container mà không phải quản lý EC2 hay cluster EC2.
- **Chọn khi đề có:** app có MySQL + "không muốn quản lý instance hay cluster".

**Kiến trúc serverless xử lý file: S3 + Lambda + Aurora**
- File (vd JSON) upload vào **S3** → **S3 event** kích hoạt **Lambda** (chạy Python) → ghi kết quả vào **Aurora** (highly available). Không có server nào để quản lý, tự scale theo số file.

**Backup RDS: automated vs manual**
- **Automated backup:** AWS tự chụp hằng ngày + lưu log để restore về một thời điểm bất kỳ; giữ theo **retention period** (tối đa 35 ngày), hết hạn tự xóa.
- **Manual snapshot:** bạn tự tạo, **giữ mãi** cho tới khi bạn tự xóa; retention period **không áp dụng**.
- **Mẹo nhớ:** Muốn "giữ 30 ngày cho cả hai" → retention 30 ngày cho automated + một script/lịch tự xóa manual snapshot cũ hơn 30 ngày.

#### Nhóm C: DynamoDB

**DynamoDB Streams**
- **Hiểu đơn giản:** "Nhật ký thay đổi" của bảng: mỗi khi item được thêm/sửa/xóa, một bản ghi được đưa vào stream theo đúng thứ tự, giữ trong 24 giờ.
- **Cách hoạt động:** Bật Streams → gắn **Lambda trigger** đọc stream → Lambda làm việc tiếp (publish lên **SNS topic** để báo cho nhiều team, đồng bộ, audit...). Không làm chậm việc ghi vào bảng, không phải sửa app.
- **Chọn khi đề có:** "mỗi khi có item mới thì thông báo / xử lý", "không ảnh hưởng performance", "ít overhead".

**DynamoDB Global Tables + On-demand capacity**
- **Global Tables:** bảng tự replicate sang nhiều region, **region nào cũng đọc ghi được** → user ở đâu cũng có latency thấp, một region sập thì các region khác vẫn chạy.
- **On-demand capacity:** không cần khai báo trước read/write capacity, trả tiền theo số request → hợp với tải không đoán trước.
- **Chọn khi đề có:** "global", "nhiều quốc gia", "unpredictable workload", "regional outage".
- **⚠️ Bẫy:** Tự viết replication bằng Streams + Lambda, hoặc DAX + replicate thủ công, đều tốn công hơn tính năng có sẵn.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Query read-only/báo cáo làm chậm RDS | Read replica (trỏ query vào replica endpoint) |
| Báo cáo làm tăng CPU Aurora | Aurora Replica + reader endpoint |
| Chỉ route query tới vài replica cụ thể | Aurora custom endpoint |
| Đọc lặp lại nhiều, leaderboard, read chậm | ElastiCache |
| Lambda + RDS bị connection timeout | RDS Proxy |
| Relational + transaction + tải khó đoán + ít quản lý | Aurora Serverless v2 |
| App MySQL, không muốn quản lý server | RDS for MySQL + Fargate |
| Xử lý file serverless rồi lưu SQL | S3 event → Lambda → Aurora |
| Làm gì đó mỗi khi item DynamoDB thay đổi | DynamoDB Streams + Lambda (+ SNS) |
| NoSQL toàn cầu, multi-region, tải khó đoán | DynamoDB Global Tables + on-demand |
| Giữ cả automated và manual backup N ngày | Retention period + tự xóa manual snapshot |

---

### Câu 31: Business analysts cần read-only SQL queries không ảnh hưởng production

**Tình huống:** Nhiều business analysts chạy read-only SQL queries làm chậm RDS. Phải dùng data mới nhất. Cần giải pháp thay đổi ít nhất.

**✅ Đáp án đúng: D) Create a read replica of the primary database and instruct the business analysts to direct queries to the replica**
> **Lý do:** Read replica nhận các query read-only của analyst nên DB chính (production) không còn bị chậm. Replica được cập nhật liên tục (replication bất đồng bộ, thường chỉ trễ vài giây) nên analyst vẫn thấy dữ liệu gần như mới nhất. Web application giữ nguyên; chỉ analyst đổi endpoint kết nối.

**❌ Tại sao các đáp án khác sai:**
- **A) Export to S3 + Athena** — Data sẽ outdated sau khi export, cần export liên tục.
- **B) Load into Redshift** — Cần ETL pipeline, data sẽ không phải latest.
- **C) Load into ElastiCache** — Yêu cầu thay đổi application code, phức tạp hơn read replica.

---

### Câu 32: Aurora eCommerce - monthly reports làm tăng CPU, giải pháp tiết kiệm nhất

**Tình huống:** Aurora database chạy tốt trừ khi monthly sales reports làm tăng Read Ops và CPU. Cần giải pháp tiết kiệm nhất.

**✅ Đáp án đúng: C) Create an Aurora Replica and use the replica endpoint for reporting**
> **Lý do:** Aurora Replica phục vụ read operations, cho phép reporting chạy trên replica endpoint mà không ảnh hưởng production. Đây là giải pháp đơn giản và tiết kiệm nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) Create Amazon Redshift data warehouse** — Tốn kém hơn, cần copy data sang warehouse.
- **B) Modify Aurora to larger instance** — Phải trả tiền cho instance lớn hơn cả tháng chỉ để gánh vài ngày chạy báo cáo, và báo cáo vẫn chạy chung với giao dịch production nên vẫn tranh tài nguyên. Một Aurora Replica tách hẳn tải báo cáo ra, rẻ và đúng chỗ hơn.
- **D) Enable storage Auto Scaling** — Vấn đề là Read Ops và CPU tăng, không phải hết dung lượng. Hơn nữa storage của Aurora vốn đã tự tăng theo dữ liệu, không có gì để bật thêm.

---

### Câu 33: Legacy web app MySQL, không quản lý instances hay clusters - chọn 2

**Tình huống:** Legacy web app với web tier, app tier, MySQL. Không muốn quản lý instances hay clusters. Chọn 2 services.

**✅ Đáp án đúng: B) Amazon RDS for MySQL + E) AWS Fargate**
> **Lý do:** RDS là managed service cho MySQL, không cần quản lý instances. Fargate là serverless container service, không cần quản lý EC2 instances hay clusters. Cả hai giải quyết yêu cầu "không quản lý infrastructure".

**❌ Tại sao các đáp án khác sai:**
- **A) Amazon DynamoDB** — NoSQL, không tương thích với relational MySQL database.
- **C) EC2 Spot Instances** — Cần quản lý instances.
- **D) Amazon Kinesis Data Streams** — Service cho streaming data, không phải compute/database.

---

### Câu 34: Lambda + RDS PostgreSQL bị connection timeout khi peak, ít thay đổi code nhất

**Tình huống:** Serverless app (API GW + Lambda + RDS PostgreSQL). Khi peak traffic, nhiều connection timeouts. Cần giải pháp ít thay đổi code nhất.

**✅ Đáp án đúng: B) Enable an RDS Proxy instance on your RDS Database**
> **Lý do:** RDS Proxy pool và share connections với database, Lambda functions connect đến proxy thay vì trực tiếp đến RDS. Không cần thay đổi code. Giải quyết triệt để vấn đề connection exhaustion của Lambda.

**❌ Tại sao các đáp án khác sai:**
- **A) Reduce Lambda concurrency** — Giảm concurrency làm giảm hiệu năng, không giải quyết root cause.
- **C) Change to larger instance class** — Instance lớn hơn cho phép thêm một ít connection, nhưng Lambda có thể scale lên hàng nghìn bản chạy song song, mỗi bản mở connection riêng, nên peak lớn hơn là lại cạn. Đổi instance class còn gây gián đoạn và tốn tiền hơn. Gốc vấn đề là số connection, và RDS Proxy xử lý đúng gốc đó.
- **D) Change to DynamoDB** — Cần thay đổi schema và code đáng kể.

---

### Câu 35: Gaming leaderboard - poor RDS MySQL read performance, ít thay đổi architecture

**Tình huống:** Game leaderboard app dùng RDS MySQL, read performance kém. Cần cải thiện với ít thay đổi architecture nhất.

**✅ Đáp án đúng: A) Use Amazon ElastiCache to cache the database layer**
> **Lý do:** ElastiCache (Redis/Memcached) cache kết quả database reads trong memory, giảm đáng kể số lần đọc database. Phù hợp cho leaderboard - data được đọc thường xuyên nhưng update ít hơn.

**❌ Tại sao các đáp án khác sai:**
- **B) RDS Proxy** — RDS Proxy cải thiện connection pooling, không trực tiếp cải thiện read performance.
- **C) AWS Lambda instead of EC2** — Đổi tầng compute từ EC2 sang Lambda không làm database đọc nhanh hơn, vì chỗ chậm nằm ở database layer. Đó còn là thay đổi kiến trúc lớn, trái yêu cầu "ít thay đổi".
- **D) Amazon DynamoDB instead of RDS** — Migration sang DynamoDB thay đổi schema đáng kể.

---

### Câu 36: Python xử lý JSON documents, chạy hàng nghìn lần/ngày, serverless

**Tình huống:** Python app xử lý JSON documents và ghi vào SQL database. Chạy hàng nghìn lần/ngày, muốn serverless, highly available.

**✅ Đáp án đúng: B) Put JSON documents in S3. Create Lambda function to process with Python. Use Amazon Aurora DB clusters to store results**
> **Lý do:** Đề cần: serverless, highly available, chạy hàng nghìn lần/ngày, kết quả ghi vào SQL database. S3 lưu file JSON bền, rẻ, và mỗi file mới upload có thể phát **S3 event** kích hoạt Lambda. Lambda chạy Python sẵn, tự scale theo số file, không có server để quản lý. Aurora là SQL database managed, highly available (6 bản sao dữ liệu trên 3 AZ).

**❌ Tại sao các đáp án khác sai:**
- **A) S3 + EC2 instances for processing + Aurora** — Tầng xử lý chạy trên EC2 nên phải quản lý, vá lỗi, scale máy: không serverless. Để máy chạy liên tục thì lãng phí giữa các lần xử lý.
- **C) EBS Multi-Attach + EC2 + RDS** — EBS Multi-Attach chỉ trong 1 AZ (không highly available) và vẫn cần EC2 để xử lý, nên không serverless.
- **D) SQS + ECS EC2 + RDS** — ECS với EC2 launch type vẫn phải quản lý các EC2 chạy container, không phải serverless; Lambda đơn giản hơn cho tác vụ xử lý từng file.

---

### Câu 37: DynamoDB - cần alert khi có trading event mới, ít overhead nhất

**Tình huống:** DynamoDB lưu trading data. Cần gửi alert đến 4 teams mỗi khi có trading event mới. Không ảnh hưởng performance. Ít overhead nhất.

**✅ Đáp án đúng: C) Enable Amazon DynamoDB Streams. Subscribe to SNS topic using triggers**
> **Lý do:** DynamoDB Streams capture item-level changes theo thứ tự thời gian. Dùng triggers (Lambda) để publish SNS, SNS gửi đến subscribers của 4 teams. Đây là native solution với ít overhead nhất.

**❌ Tại sao các đáp án khác sai:**
- **A) DynamoDB transactions to notify teams** — Transactions là ACID operations, không có notification mechanism.
- **B) Application publishes to 4 separate SNS topics** — Phải sửa code ứng dụng để mỗi lần ghi lại gửi thêm 4 thông báo (thêm độ trễ vào luồng ghi, có thể ảnh hưởng performance), và phải quản lý 4 topic. Trong khi 1 SNS topic đã gửi được cho nhiều subscriber, còn Streams bắt thay đổi mà không đụng tới app.
- **D) CRON job to scan DynamoDB** — CRON job overhead cao hơn DynamoDB Streams, không real-time.

---

### Câu 38: DynamoDB global social media platform, unpredictable workloads, multi-region

**Tình huống:** Social media platform mở rộng sang nhiều quốc gia, cần low latency global, handle unpredictable workloads và regional outages. Tiết kiệm nhất.

**✅ Đáp án đúng: C) Use DynamoDB global tables to replicate data automatically across multiple Regions. Deploy in on-demand capacity mode**
> **Lý do:** Global tables cung cấp automatic multi-region replication cho low latency global access. On-demand capacity mode tự động điều chỉnh theo workload không thể dự đoán - chỉ trả tiền cho những gì dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) Single Region + DynamoDB Streams for cross-region replication** — Custom implementation với Streams tăng overhead, single region không đảm bảo low latency global.
- **B) S3 + Lambda for real-time updates** — S3 không phải transactional database, không phù hợp cho social media data.
- **D) DAX + manual cross-region replication** — DAX chỉ giảm read latency, manual replication thêm operational complexity.

---

### Câu 39: Aurora reporting queries cần route tự động đến 3 replicas có hiệu năng cao hơn

**Tình huống:** Aurora MySQL cluster có 8 replicas. Analytics team cần queries tự động distributed vào 3 replicas có compute/memory cao hơn.

**✅ Đáp án đúng: A) Create and use a custom endpoint that targets the three high-capacity replicas**
> **Lý do:** Aurora custom endpoint cho phép định nghĩa một subset của replicas cho workload cụ thể. Queries được tự động distributed trong group 3 high-capacity replicas mà không ảnh hưởng phần còn lại của cluster.

**❌ Tại sao các đáp án khác sai:**
- **B) Reader endpoint** — Reader endpoint distributes queries across ALL replicas, không giới hạn 3 replicas cụ thể.
- **C) Cluster clone with writer endpoint** — Clone tốn kém, writer endpoint không distribute queries.
- **D) Instance endpoints of three replicas** — Quản lý connections thủ công, không có automatic distribution.

---

### Câu 40: RDS MySQL backup 30 ngày, automated + manual backups

**Tình huống:** RDS MySQL Multi-AZ, cần giữ cả automated và manual backups 30 ngày. Tiết kiệm nhất, ít effort nhất.

**✅ Đáp án đúng: A) Configure RDS backup retention policy to 30 days for automated backups. Use a script to identify and delete manual backups older than 30 days**
> **Lý do:** RDS retention policy áp dụng cho automated backups (dễ dàng). Manual snapshots cần quản lý riêng - một script đơn giản là đủ. Không cần AWS Backup hay Lambda cho use case đơn giản này.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Backup + Lambda for manual backups** — AWS Backup không cần thiết cho automated backups đã có retention policy native. Lambda thêm overhead.
- **C) Disable automated backups + use AWS Backup** — Disable automated backups rủi ro cao, không tiết kiệm.
- **D) CloudWatch Events + Lambda** — Quá phức tạp cho use case đơn giản này.

---

### Câu 41: Fitness app, relational DB, transactions, scale tự động, backup tự động - tiết kiệm nhất

**Tình huống:** Fitness platform cần structured data, transactions, scale tự động cho unpredictable traffic spikes, automated backups, ít quản lý.

**✅ Đáp án đúng: C) Use Amazon Aurora Serverless v2. Enable serverless auto-scaling and configure automated backups to Amazon S3 with a 7-day retention period**
> **Lý do:** Aurora Serverless v2 hỗ trợ relational data và transactions, scale linh hoạt theo workload, tích hợp native với S3 cho automated backups. Pay-per-use tiết kiệm hơn provisioned capacity.

**❌ Tại sao các đáp án khác sai:**
- **A) DynamoDB on-demand + PITR** — DynamoDB là NoSQL, không hỗ trợ relational data và complex transactions.
- **B) EC2 Spot Instances + open-source DB** — Spot Instances có thể bị interrupt, tăng operational complexity.
- **D) RDS MySQL Multi-AZ + provisioned IOPS + Glacier** — Provisioned IOPS tốn kém không cần thiết, Glacier không phù hợp cho backups cần truy cập nhanh.

---

### Câu 42: Healthcare relational DB, read-heavy variable workload - tiết kiệm nhất

**Tình huống:** Healthcare app, relational DB, steady growth, read-heavy với occasional writes. Cần cost-optimize với performance đủ.

**✅ Đáp án đúng: B) Deploy the database on Amazon Aurora Serverless v2 to automatically scale based on actual usage**
> **Lý do:** Aurora Serverless v2 tự động scale capacity theo usage thực tế, pay-per-use. Phù hợp cho variable workloads - không trả tiền cho capacity không dùng.

**❌ Tại sao các đáp án khác sai:**
- **A) RDS with gp3 + read replica** — Read replica thêm cost và management overhead so với Aurora Serverless v2.
- **C) DynamoDB on-demand** — NoSQL, không đáp ứng relational database requirements.
- **D) RDS with magnetic storage + Multi-AZ** — Magnetic storage lỗi thời, performance thấp, không tiết kiệm.

---

## AWS Networking & Content Delivery

### Điểm cần nhớ

> **Bức tranh chung:** Phần networking của đề này xoay quanh 4 chuyện: (1) **nối nhiều account/VPC với on-premises** qua một đường Direct Connect có sẵn, (2) **nối riêng tư** giữa VPC với VPC hoặc với dịch vụ AWS mà không ra internet, (3) **đưa user toàn cầu tới app nhanh và ổn định** (upload, download, chọn region gần nhất, trang lỗi khi sập), (4) **kiểm soát traffic đi ra internet**. Ngoài ra có vài câu "hấp thụ dữ liệu đổ về" (Firehose, SQS) được xếp vào đây.

#### Nhóm A: Nối on-premises và nhiều VPC/account

**Direct Connect (DX) và độ bền (resiliency)**
- **Hiểu đơn giản:** Đường truyền vật lý riêng từ data center của bạn tới AWS, đi qua một **DX location** (trung tâm dữ liệu đối tác nơi cáp của bạn gặp mạng AWS).
- **VIF (virtual interface):** trên một connection vật lý có thể tạo nhiều "làn ảo": **private VIF** (vào VPC), **public VIF** (tới dịch vụ public của AWS như S3), **transit VIF** (vào Transit Gateway qua Direct Connect Gateway). Nhiều VIF vẫn **chung một sợi cáp**.
- **Resiliency cao nhất:** có connection ở **nhiều DX location khác nhau** (AWS khuyến nghị nhiều connection, trên thiết bị riêng, ở hơn một location). Một location mất điện hay đứt cáp thì location kia vẫn chạy.
- **⚠️ Bẫy:** Thêm VIF hoặc chạy VPN mã hóa **bên trên** cùng một connection thì không thêm dự phòng: cáp đứt là mất hết.

**Transit Gateway (TGW)**
- **Hiểu đơn giản:** "Router trung tâm" (hub): mọi VPC (ở nhiều account, chia sẻ qua AWS RAM) và mọi kết nối on-prem (DX qua **Direct Connect Gateway**, VPN) chỉ cần nối vào hub là thông nhau.
- **Ví von:** Như sân bay trung chuyển: thay vì mở đường bay thẳng giữa mọi cặp thành phố, mọi chuyến bay về hub rồi đi tiếp.
- **Chọn khi đề có:** "nhiều account/VPC mới cần dùng chung Direct Connect có sẵn", "ít operational overhead", "tiết kiệm".
- **⚠️ Bẫy:** Kéo DX riêng cho từng account thì rất đắt. VPC peering **không bắc cầu**: VPC A peer với VPC B (VPC có DX) thì A vẫn không đi tiếp ra on-prem qua đường của B được.

**AWS PrivateLink (VPC này dùng dịch vụ ở VPC kia)**
- **Hiểu đơn giản:** Bên cung cấp (**provider**) đặt dịch vụ sau một **NLB** và mở "endpoint service"; bên dùng (**consumer**) tạo **interface endpoint** (một ENI có IP private) trong VPC của mình. Consumer gọi IP private đó, traffic không ra internet.
- **Điểm mạnh:** chỉ mở **đúng một dịch vụ**, không mở thông cả hai mạng như peering; dải IP hai bên trùng nhau cũng không sao.
- **⚠️ Bẫy:** **NLB ở VPC provider** (VPC có app/ECS), **endpoint ở VPC consumer** (VPC gọi tới). Đặt cả hai ở cùng VPC provider là sai.

**VPC Gateway Endpoint + bucket policy (khóa S3 chỉ cho VPC)**
- **Gateway Endpoint:** chỉ cho **S3 và DynamoDB**, thêm một route vào route table, **miễn phí**, EC2 gọi S3 không qua internet.
- **Khóa bucket:** bucket policy từ chối mọi request **không** đi qua endpoint đó (dùng condition `aws:SourceVpce`) → bucket chỉ truy cập được từ VPC.
- **⚠️ Bẫy:** S3 không nằm trong VPC nào, nên "peering tới VPC của S3" là sai. Bật encryption không kiểm soát được đường truy cập.

**EKS và Amazon VPC CNI plugin**
- **Hiểu đơn giản:** Plugin mạng mặc định của EKS: mỗi **pod nhận IP thật của VPC** lấy từ subnet, nên pod nói chuyện trực tiếp với RDS, EC2... và áp được security group như máy bình thường.
- **Custom subnets:** cấu hình để pod lấy IP từ những subnet bạn chỉ định.
- **⚠️ Bẫy:** Kubernetes network policy chỉ quy định pod nào được nói chuyện với pod nào, không quyết định pod lấy IP từ subnet nào. Transit Gateway, VPN là để nối các mạng khác nhau, không liên quan.

#### Nhóm B: Đưa user toàn cầu tới app

**AWS Global Accelerator**
- **Hiểu đơn giản:** Cấp **2 IP anycast tĩnh** dùng toàn cầu. User vào edge location gần nhất rồi đi trên **mạng riêng của AWS** tới endpoint (ALB, NLB, EC2, Elastic IP) ở region gần nhất và còn khỏe; region hỏng thì tự chuyển.
- **Chọn khi đề có:** "multi-region", "deterministic routing tới region gần nhất", "đi qua AWS global network", "failover tự động", "static IP".
- **⚠️ Khác Route 53 latency-based routing:** Route 53 chỉ trả lời DNS; sau đó client tự đi qua **internet công cộng** tới region, và client còn giữ DNS cache cũ nên đổi hướng chậm.
- **⚠️ Bẫy:** Global Accelerator **không nhận S3 bucket** làm endpoint.

**Amazon CloudFront**
- **Hiểu đơn giản:** CDN: cache nội dung ở hàng trăm edge location. User tới edge gần nhất (đoạn ngắn qua internet), edge lấy dữ liệu từ origin trên mạng AWS. Hợp với web, ảnh, video (HTTP/HTTPS).
- **Custom error pages:** khi origin (vd ALB) trả lỗi 5xx hoặc không phản hồi, CloudFront tự trả một **trang lỗi tĩnh** do bạn chọn. Nên đặt trang lỗi trên **S3**, vì origin đang sập thì không lấy được trang lỗi từ chính nó.
- **⚠️ Khác Global Accelerator:** CloudFront chọn origin theo đường dẫn hoặc theo cặp primary/secondary (origin group), không tự chọn "ALB của region gần user nhất".

**S3 Transfer Acceleration**
- **Hiểu đơn giản:** Upload vào **edge location gần user**, rồi dữ liệu chạy trên mạng AWS về bucket → upload từ xa nhanh hơn. Chỉ cần bật trên bucket và dùng endpoint `s3-accelerate`.
- **Combo hay gặp:** **CloudFront** tăng tốc **download** + **Transfer Acceleration** tăng tốc **upload**, đều là tính năng managed, ít công nhất.

#### Nhóm C: Kiểm soát traffic đi ra internet

**AWS Network Firewall**
- **Hiểu đơn giản:** Firewall managed đặt ở mức VPC, kiểm tra traffic **ra/vào VPC**. Có **domain list rule group**: cho phép hoặc chặn theo tên miền (vd chỉ cho `*.github.com`).
- **Cách dùng:** sửa **route table** của private subnet để traffic đi ra internet phải qua firewall endpoint trước.
- **Chọn khi đề có:** "EC2 chỉ được truy cập vài URL/domain cụ thể, chặn mọi traffic internet khác".
- **⚠️ So sánh:** **Security group** chỉ lọc theo IP/port/SG, không hiểu tên miền. **AWS WAF** bảo vệ **inbound** HTTP cho ALB/CloudFront/API Gateway (SQL injection, XSS), không lọc traffic EC2 gọi ra ngoài. **ALB** nhận request đi vào app, không đứng trên đường đi ra internet của EC2.

#### Nhóm D: Hấp thụ dữ liệu đổ về (các câu được xếp vào phần này)

**Amazon Data Firehose (tên cũ: Kinesis Data Firehose)**
- **Hiểu đơn giản:** "Băng chuyền giao hàng": nhận dữ liệu liên tục và **tự giao** tới đích như S3, Redshift, OpenSearch; tự scale, gần real-time (có gom buffer), không phải quản lý gì.
- **Combo trong đề:** API Gateway → Firehose → S3 → Lambda gọi **Amazon Comprehend** (dịch vụ NLP managed, phân tích sentiment) → lưu DynamoDB với **TTL** (DynamoDB tự xóa item khi tới thời điểm hết hạn, vd 12 tháng).

**SQS làm bộ đệm chống mất dữ liệu**
- Dữ liệu đổ về nhanh hơn app xử lý → ghi vào **SQS queue** trước; app **poll** lấy ra xử lý theo sức mình. Message nằm trong queue tới khi xử lý xong (giữ tối đa 14 ngày) → peak không làm mất dữ liệu.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Nhiều account mới cần dùng chung Direct Connect, ít overhead | Transit Gateway + Direct Connect Gateway |
| Direct Connect resiliency cao nhất | Connection ở nhiều DX location |
| VPC A gọi dịch vụ (ECS) ở VPC B, private | PrivateLink: NLB ở VPC B, interface endpoint ở VPC A |
| EC2 gọi S3, bucket chỉ cho phép từ VPC | Gateway Endpoint + bucket policy `aws:SourceVpce` |
| EC2 chỉ được ra vài domain, chặn phần còn lại | AWS Network Firewall + domain list rule |
| Pod EKS dùng subnet tùy chọn trong VPC | Amazon VPC CNI plugin |
| Multi-region, region gần nhất, mạng AWS, failover | Global Accelerator |
| Upload/download S3 từ xa chậm, ít công | Transfer Acceleration (upload) + CloudFront (download) |
| Tự hiện trang lỗi tĩnh khi website sập | CloudFront custom error pages |
| Thu thập dữ liệu, giao tới S3, tự scale | Amazon Data Firehose |
| Peak làm app quá tải, không được mất dữ liệu | SQS queue + app poll |

---

### Câu 43: Nhiều AWS accounts mới cần kết nối on-premises qua Direct Connect có sẵn - ít overhead

**Tình huống:** Công ty có Direct Connect đến AWS. Cần thêm nhiều AWS accounts kết nối with on-premises với ít operational overhead và tiết kiệm.

**✅ Đáp án đúng: D) Configure AWS Transit Gateway between the accounts. Assign Direct Connect to the transit gateway and route network traffic to the on-premises servers**
> **Lý do:** Transit Gateway là hub trung tâm, kết nối tất cả VPCs và accounts với nhau và với on-premises qua một Direct Connect duy nhất. Không cần tạo nhiều DX connections riêng lẻ.

**❌ Tại sao các đáp án khác sai:**
- **A) Create Direct Connect in each new account** — Rất tốn kém, mỗi DX connection có chi phí port cao.
- **B) VPC endpoints for all services** — Không thể tạo VPC endpoints cho tất cả services, phức tạp.
- **C) VPN connection between each account and DX VPC** — Không thể dùng AWS managed VPNs như vậy, cần software VPN phức tạp.

---

### Câu 44: Direct Connect - cấu hình nào HIGH RESILIENCY nhất?

**Tình huống:** Cần thiết kế hybrid cloud với Direct Connect có resiliency cao nhất.

**✅ Đáp án đúng: D) Configure DX connections at multiple DX locations**
> **Lý do:** Kết nối từ nhiều DX locations khác nhau đảm bảo nếu một location gặp sự cố, các location khác vẫn hoạt động. Đây là AWS best practice cho highest resiliency.

**❌ Tại sao các đáp án khác sai:**
- **A) DX with encrypted VPN on top** — VPN trên DX tăng security nhưng không tăng resiliency. Encryption không giúp khi DX connection bị đứt.
- **B) Multiple public VIFs on one DX connection** — Virtual interfaces không tăng resiliency vì vẫn phụ thuộc vào cùng một physical connection.
- **C) Multiple private VIFs on one DX connection** — Tương tự, multiple VIFs trên cùng connection không giúp khi connection đứt.

---

### Câu 45: Hai VPCs cần giao tiếp private, không qua internet

**Tình huống:** App trong VPC A cần truy cập ECS cluster ở VPC B. Không qua internet.

**✅ Đáp án đúng: D) Create a Network Load Balancer in one VPC and an AWS PrivateLink endpoint for Amazon ECS in another VPC**
> **Lý do:** PrivateLink cho phép giao tiếp private giữa VPCs. NLB ở provider VPC (VPC B với ECS), PrivateLink endpoint ở consumer VPC (VPC A). Traffic không qua internet.

**❌ Tại sao các đáp án khác sai:**
- **A) NLB and PrivateLink endpoint for ECS in the VPC that hosts the ECS cluster** — Endpoint phải ở consumer VPC (VPC A), không phải provider VPC.
- **B) Gateway endpoint for Amazon ECS** — Gateway endpoints chỉ cho S3 và DynamoDB, không cho ECS.
- **C) Route 53 private hosted zones** — Không cung cấp private connectivity mechanism.

---

### Câu 46: EC2 trong private subnet cần truy cập URL cụ thể, block tất cả traffic internet khác

**Tình huống:** EC2 trong private subnet cần truy cập software repositories qua URL cụ thể. Tất cả internet traffic khác phải bị block.

**✅ Đáp án đúng: A) Configure the route table for the private subnet to route outbound traffic to an AWS Network Firewall firewall then configure domain list rule groups**
> **Lý do:** AWS Network Firewall hỗ trợ domain list rules, cho phép block/allow traffic theo URL/domain. Route table định hướng outbound traffic qua firewall trước khi ra internet.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS WAF web ACL** — WAF bảo vệ ứng dụng khỏi malicious inbound traffic, không kiểm soát outbound traffic từ VPC.
- **C) Security group rules with URLs** — Security groups không hỗ trợ URL rules, chỉ IP/port.
- **D) ALB in front of EC2 + URL-based rule** — ALB chỉ nhận request **đi vào** app và route theo URL của request đó. Traffic EC2 tự gọi ra internet (tải package từ repository) không đi qua ALB, nên ALB không chặn hay cho phép được.

---

### Câu 47: EC2 + S3, không qua internet, bucket chỉ cho phép VPC access - chọn 2

**Tình huống:** EC2 cần truy cập S3 bucket private, không qua internet, bucket chỉ allow VPC access. Chọn 2 actions.

**✅ Đáp án đúng: A) Create a VPC endpoint for Amazon S3 + B) Apply a bucket policy to restrict access to the S3 endpoint**
> **Lý do:** VPC Gateway Endpoint cho S3 cho phép EC2 truy cập S3 qua AWS private network, không qua internet. Bucket policy với condition `aws:SourceVpce` restrict access chỉ từ VPC endpoint.

**❌ Tại sao các đáp án khác sai:**
- **C) Enable default encryption** — Mã hóa at rest, không kiểm soát access path.
- **D) Create peering connection to S3 VPC** — S3 là public service, không chạy trong VPC, không thể VPC peer.
- **E) Apply IAM policy to VPC peering connection** — Không thể apply IAM policy cho VPC peering connection.

---

### Câu 48: Multi-region ALB, deterministic routing đến region gần nhất, qua AWS global network

**Tình huống:** Web app multi-region sau nhiều ALBs. Cần deterministic routing đến region gần nhất, automatic failover, traffic qua AWS global network.

**✅ Đáp án đúng: A) Configure AWS Global Accelerator and configure the ALBs as targets**
> **Lý do:** Global Accelerator dùng static anycast IPs, tự động route đến point of presence gần nhất, failover tự động, và traffic đi trên AWS global network (không qua public internet) cho consistent performance.

**❌ Tại sao các đáp án khác sai:**
- **B) EC2 Proxy in front of ALB** — Không đảm bảo deterministic routing theo region, tạo bottleneck và không có regional failover.
- **C) Route 53 Alias with latency-based routing** — Route 53 latency routing dùng DNS, traffic vẫn qua public internet, không qua AWS global network.
- **D) CloudFront distribution with multiple origins** — CloudFront mạnh về cache nội dung HTTP. Nó chọn origin theo đường dẫn (cache behavior) hoặc theo cặp primary/secondary (origin group), không tự đưa user tới ALB của region gần nhất, nên không đáp ứng "deterministic routing tới region gần nhất".

---

### Câu 49: Video platform toàn cầu, latency cao khi upload/download - ít effort nhất

**Tình huống:** Video platform có S3 bucket, users bị latency cao khi upload và download. Cần cải thiện với ít implementation effort nhất.

**✅ Đáp án đúng: A) Configure Amazon CloudFront distribution for S3 bucket (download) + Enable S3 Transfer Acceleration (upload)**
> **Lý do:** CloudFront CDN cache content ở edge locations, giảm download latency. S3 Transfer Acceleration dùng AWS edge locations để tăng tốc upload. Cả hai là managed services, ít effort, hiệu quả cao.

**❌ Tại sao các đáp án khác sai:**
- **B) Deploy EC2 in multiple Regions + ALB + Global Accelerator** — Migration sang EC2 phức tạp hơn nhiều so với dùng managed services.
- **C) CloudFront + multiple S3 buckets + replication rules** — Multiple S3 buckets và replication thêm complexity khi S3 Transfer Acceleration đơn giản hơn cho uploads.
- **D) Global Accelerator for S3** — Global Accelerator không hỗ trợ S3 buckets trực tiếp.

---

### Câu 50: University Direct Connect, nhiều department accounts, ít overhead

**Tình huống:** University dùng Direct Connect. Cần thêm nhiều AWS accounts cho các department, tất cả cần truy cập on-premises services. Ít overhead nhất.

**✅ Đáp án đúng: A) Configure AWS Transit Gateway to connect the Direct Connect gateway to the VPCs in the new accounts**
> **Lý do:** Transit Gateway kết nối Direct Connect gateway với nhiều VPCs trong nhiều accounts qua hub trung tâm. Chỉ cần một Direct Connect connection, tất cả accounts kết nối qua Transit Gateway.

**❌ Tại sao các đáp án khác sai:**
- **B) Site-to-Site VPN for each account** — Nhiều VPN connections tốn kém và phức tạp để quản lý.
- **C) VPC peering for each account** — VPC peering không bắc cầu: VPC của department peer với VPC đang có Direct Connect thì vẫn không đi tiếp ra on-premises qua đường đó được. Thêm nữa, mỗi account một peering, càng nhiều account càng khó quản lý.
- **D) Direct Connect in each account** — Rất tốn kém, mỗi DX connection chi phí port riêng.

---

### Câu 51: EKS pods cần dùng custom subnets trong VPC existing

**Tình huống:** EKS cluster cần pods dùng custom subnets trong VPC existing, giao tiếp secure với resources trong VPC.

**✅ Đáp án đúng: A) Use the Amazon VPC CNI plugin for Kubernetes. Configure the custom subnets in the VPC and associate the subnets with the EKS cluster**
> **Lý do:** VPC CNI plugin cho phép EKS pods nhận IP addresses trực tiếp từ các subnets cụ thể trong VPC, đảm bảo native VPC networking với security group support.

**❌ Tại sao các đáp án khác sai:**
- **B) Transit Gateway** — Transit Gateway kết nối VPCs/networks, không cấu hình subnet cho pods.
- **C) Site-to-Site VPN** — VPN không cần thiết cho resources trong cùng VPC.
- **D) Kubernetes network policies** — Network policies kiểm soát pod-to-pod traffic flow, không cấu hình subnet assignment.

---

### Câu 52: API Kinesis Firehose - survey data, sentiment analysis, lưu 12 tháng

**Tình huống:** Fitness company thu thập survey responses hàng nghìn/ngày. Cần phân tích sentiment và lưu 12 tháng. Giải pháp scalable nhất.

**✅ Đáp án đúng: A) API Gateway → Kinesis Data Firehose → S3 → Lambda (Comprehend) → DynamoDB with TTL 12 months**
> **Lý do:** Kinesis Firehose tự động scale cho data volumes lớn. S3 lưu raw data. Lambda + Comprehend tự động phân tích sentiment không cần manage servers. DynamoDB TTL tự động xóa data sau 12 tháng.

**❌ Tại sao các đáp án khác sai:**
- **B) EventBridge + Step Functions + Lambda** — Thêm complexity không cần thiết so với Kinesis Firehose + S3 đơn giản hơn.
- **C) Amazon Redshift ML** — Redshift cho batch analytics, không tối ưu cho real-time sentiment analysis, đắt hơn.
- **D) On-premises server + custom ML** — Ngược với serverless requirements, tăng operational overhead.

---

### Câu 53: GPS tracking app bị overwhelmed, cần không mất data, scale hiệu quả

**Tình huống:** GPS truck tracking, updates mỗi 5 phút. Khi peak, web app bị overwhelmed và mất data. Cần zero data loss và scale hiệu quả.

**✅ Đáp án đúng: C) Use Amazon SQS queue to store the incoming GPS data. Modify the application to poll the queue for new messages**
> **Lý do:** SQS decouple data ingestion từ processing. GPS devices ghi vào queue, app xử lý theo pace của mình. Không mất data khi app overwhelmed. SQS giữ messages cho đến khi được xử lý.

**❌ Tại sao các đáp án khác sai:**
- **A) S3 bucket + periodic scanning** — S3 không phù hợp cho real-time message queuing, latency cao với periodic scanning.
- **B) Kinesis Data Streams + Lambda** — Kinesis phù hợp cho high-throughput streaming, thêm operational complexity so với SQS.
- **D) DynamoDB + TTL** — DynamoDB không phải message queue, không thiết kế cho use case này.

---

### Câu 54: CloudFront + Route 53 - hiện thị error page tự động khi website down - ít overhead nhất

**Tình huống:** Website EC2 + ALB + Route 53. Cần hiển thị static error page tự động khi website unavailable. Ít operational overhead nhất.

**✅ Đáp án đúng: A) Create a Route 53 alias record for a CloudFront distribution and specify the ALB as the origin. Create custom error pages for the distribution**
> **Lý do:** CloudFront hỗ trợ custom error pages - khi origin (ALB) trả về lỗi, CloudFront tự động trả về custom error page. Không cần can thiệp thủ công, hoàn toàn tự động. (Trong thực tế nên đặt file trang lỗi trên S3 làm origin thứ hai, vì khi ALB sập thì CloudFront không lấy được trang lỗi từ chính ALB.)

**❌ Tại sao các đáp án khác sai:**
- **B) Route 53 active-passive failover with S3 static website** — Cách này cũng tự động (health check fail thì trỏ sang S3, primary khỏe lại thì tự quay về), nhưng phải dựng thêm health check, bucket S3 và cặp record failover. Việc chuyển hướng còn phụ thuộc DNS: client giữ DNS cache cũ nên có độ trễ. CloudFront custom error page phản ứng ngay trên từng request khi origin lỗi. (Câu này cộng đồng còn tranh luận giữa A và B; đáp án A được chọn theo tiêu chí "ít operational overhead".)
- **C) Route 53 weighted routing with S3 static website** — Cần tăng weight thủ công khi có vấn đề, delay.
- **D) Route 53 active-active with EC2 hosting error page** — Active-active chia traffic ra cả error page lẫn website thật.

---

## AWS Security, Identity, & Compliance

### Điểm cần nhớ

> **Bức tranh chung:** Bảo mật trên AWS là trả lời 3 câu hỏi: **ai được làm gì** (IAM: user, role, policy, permissions boundary), **traffic nào được đi** (security group, firewall), và **dữ liệu được bảo vệ thế nào** (mã hóa, quản lý mật khẩu/secret, gom log bảo mật). Đề luôn thích đáp án **chặn từ trước (preventive)** thay vì chỉ báo động sau, **cấp đúng quyền cần thiết**, và **dùng tính năng có sẵn** thay vì tự viết code.

#### Nhóm A: Phân quyền (IAM)

**IAM Permissions Boundary**
- **Hiểu đơn giản:** Một "trần quyền" gắn vào user hoặc role. Quyền thực tế = phần **giao nhau** giữa policy được gán và boundary: policy cho rộng đến đâu cũng không vượt được trần.
- **Ví von:** Như thẻ từ nhân viên: sếp có ký giấy cho vào mọi phòng thì thẻ vẫn chỉ mở được những cửa đã lập trình sẵn.
- **Cách dùng trong đề:** đặt boundary lên **role của developer**, trong boundary có lệnh **Deny** việc attach policy AdministratorAccess → developer vẫn attach được các policy khác, nhưng không tự leo thang thành admin.
- **⚠️ Khác SCP:** SCP (Service Control Policy) áp cho cả account/OU trong AWS Organizations; "dùng SCP tắt IAM" là chặn luôn công việc bình thường. Gửi alert qua SNS chỉ **phát hiện sau**, không ngăn được.

**ECS Task Role (`taskRoleArn`)**
- **Hiểu đơn giản:** IAM role gắn cho **từng task** trong task definition; code trong container tự nhận credential tạm thời để gọi S3, DynamoDB... Không cần access key.
- **⚠️ Khác task execution role:** execution role là để **ECS** kéo image từ ECR và ghi log; task role là để **code của bạn** gọi dịch vụ AWS.
- **⚠️ Bẫy:** Tạo access key nhét vào container, hay "thêm container instance vào IAM group" đều sai (IAM group chỉ chứa IAM user).

**IAM Identity Center + AD Connector**
- **IAM Identity Center** (tên cũ AWS SSO): đăng nhập một lần để vào **nhiều account** trong AWS Organizations; quyền được gán bằng **permission set** (một gói policy) cho user hoặc group.
- **AD Connector:** "cầu nối" chuyển yêu cầu đăng nhập về **Active Directory on-premises**, không copy hay đồng bộ user lên AWS.
- **Chọn khi đề có:** "on-premises AD", "nhiều AWS account", "phân quyền theo AD group", "ít overhead".
- **⚠️ Khác:** AWS Managed Microsoft AD + trust = phải chạy thêm một AD trên AWS và duy trì quan hệ trust, nhiều việc hơn. Tạo IAM user cho từng người = không scale, dễ sai.

#### Nhóm B: Kiểm soát traffic

**Security Group (SG)**
- **Hiểu đơn giản:** Firewall ảo gắn vào EC2 (chính xác là gắn vào card mạng). Chỉ có rule **allow**, không có rule deny.
- **Stateful:** request đã được cho vào thì **response tự được đi ra** (và ngược lại), không cần viết rule cho chiều trả về.
- **Mặc định:** inbound chặn hết, outbound cho hết.
- **Tham chiếu SG:** nguồn của rule có thể là **một SG khác**, vd "DB chỉ nhận port 1433 từ SG của web tier", không cần biết IP của từng máy web.
- **Pattern 2 tầng:** Web SG: inbound 443 từ `0.0.0.0/0` · DB SG: inbound 1433 (SQL Server) từ Web SG.

**AWS Network Firewall**
- Firewall ở mức VPC, lọc traffic ra/vào theo **tên miền** (domain list). Dùng khi EC2 chỉ được truy cập vài domain cụ thể (chi tiết ở phần Networking).

#### Nhóm C: Mã hóa, secret, log bảo mật

**AWS Secrets Manager vs Parameter Store**
- **Secrets Manager:** lưu secret (mật khẩu DB, API key) đã mã hóa bằng KMS, **tự động rotate theo lịch** (vd 30 ngày), tích hợp sẵn với RDS/Aurora. App gọi API để lấy secret mới nhất.
- **Parameter Store:** lưu cấu hình và secret (SecureString), rẻ hơn, nhưng **không có rotate có sẵn**; muốn rotate phải tự viết Lambda.
- **Mẹo nhớ:** Thấy "**rotate tự động**" → Secrets Manager.

**Mã hóa dữ liệu S3 và KMS multi-Region key**
- **SSE-S3:** S3 tự lo key, bạn không quản lý gì (mặc định cho mọi object mới).
- **SSE-KMS:** key nằm trong **AWS KMS** → kiểm soát ai được dùng key, có log CloudTrail. Đề nhắc "KMS" thì loại SSE-S3.
- **Multi-Region key:** một KMS key có **cùng key material và key ID ở nhiều region** → dữ liệu mã hóa ở region này giải mã được ở region kia, hợp với dữ liệu được replicate (CRR) giữa các region.
- **Client-side encryption:** app tự mã hóa **trước khi** upload (xem phần Storage).

**Amazon Athena**
- **Hiểu đơn giản:** Chạy **SQL trực tiếp trên file trong S3**, serverless: không có cluster nào để dựng, trả tiền theo lượng dữ liệu quét.
- **⚠️ Khác Redshift:** Redshift là data warehouse phải dựng cluster (hoặc dùng bản serverless riêng) và nạp dữ liệu vào; với "serverless SQL trên S3, ít overhead" thì Athena gọn hơn.

**Amazon Security Lake**
- **Hiểu đơn giản:** Tự động **gom log bảo mật** (CloudTrail, VPC Flow Logs, Route 53 resolver logs, Security Hub findings...) từ **nhiều account và region** về một data lake trên S3 trong account của bạn, **chuẩn hóa theo định dạng OCSF** để các công cụ phân tích đọc được ngay.
- **Chọn khi đề có:** "tập trung security data từ nhiều account/region", "ít development effort".
- **⚠️ Bẫy:** Tự dựng bằng Glue + Lake Formation hay viết Lambda thu thập đều tốn công hơn; DMS là để migrate database.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Developer attach policy được nhưng không được thành admin | Permissions boundary trên role của developer |
| Container ECS cần quyền gọi S3 | IAM role làm `taskRoleArn` |
| DB chỉ nhận traffic từ web tier | DB SG inbound từ Web SG (tham chiếu SG) |
| EC2 chỉ được ra vài domain | AWS Network Firewall |
| Credential DB rotate tự động mỗi N ngày | Secrets Manager |
| Serverless SQL trên S3 + mã hóa KMS + replicate region | SSE-KMS multi-Region key + CRR + Athena |
| Gom security log nhiều account/region, ít công | Amazon Security Lake |
| On-prem AD + nhiều account + phân quyền theo group | IAM Identity Center + AD Connector |
| Mã hóa at rest cho EBS + RDS | Bật encryption với KMS key |

---

### Câu 55: Two-tier web app security groups cần cấu hình - chọn 2

**Tình huống:** Web tier EC2 ở public subnets, database tier SQL Server EC2 ở private subnet. Cấu hình security groups thế nào? Chọn 2.

**✅ Đáp án đúng: A) Web tier SG: inbound 443 from 0.0.0.0/0 + outbound 1433 to DB SG và C) DB tier SG: inbound 1433 from web tier SG**
> **Lý do:** Web tier cần inbound HTTPS (443) từ internet. Web tier cần outbound đến DB port (1433). DB tier cần inbound từ web tier security group (không phải IP, dùng SG reference). Đây là best practice.

**❌ Tại sao các đáp án khác sai:**
- **B) Web tier SG: outbound 443 from 0.0.0.0/0** — Cấu hình ngược, inbound mới là từ internet vào web tier.
- **D) DB tier SG: outbound ports 443 và 1433 to web tier** — DB không cần gửi outbound traffic trên các ports này đến web tier.
- **E) DB tier SG: inbound ports 443 và 1433 from web tier** — DB không cần inbound 443 từ web tier.

---

### Câu 56: Developers có thể attach IAM policies, cần ngăn attach admin policy

**Tình huống:** Developers được phép attach existing IAM policies vào IAM roles. Security team lo ngại họ có thể attach administrator policy.

**✅ Đáp án đúng: D) Set an IAM permissions boundary on the developer IAM role that explicitly denies attaching the administrator policy**
> **Lý do:** Permissions boundary xác định maximum permissions mà role có thể có. Bằng cách set boundary deny attach admin policy, developers không thể leo thang quyền dù được phép attach policies khác.

**❌ Tại sao các đáp án khác sai:**
- **A) SNS alert khi developer tạo policy** — Chỉ thông báo, không ngăn chặn việc attach.
- **B) Service control policies disable IAM** — Disable IAM hoàn toàn ngăn developers làm việc bình thường.
- **C) Prevent developers from attaching any policies** — Quá hạn chế, không đáp ứng yêu cầu cho phép developers làm việc với policies.

---

### Câu 57: ECS application cần permissions đến S3

**Tình huống:** Application trên ECS cần ghi vào S3 bucket. Cần cấp quyền như thế nào?

**✅ Đáp án đúng: C) Create an IAM role with read/write permissions to the bucket and update the task definition to specify the role as the taskRoleArn**
> **Lý do:** ECS Task Role (taskRoleArn) cấp permissions cho containers trong task cụ thể. Đây là best practice - không cần access keys, không cần sửa bucket policy, permissions đúng mức cần thiết.

**❌ Tại sao các đáp án khác sai:**
- **A) Update S3 policy to allow from ECS** — Không thể specify ECS service như một principal trong bucket policy mà không có role.
- **B) Create Access Keys and update task credential ID** — Không có khái niệm "task credential ID" cho access keys.
- **D) IAM policy to IAM group and add container instances** — Không thể add container instances vào IAM group.

---

### Câu 58: IAM Permissions Boundary - developers không được attach admin policy

**Tình huống:** Tương tự Câu 56 (câu hỏi lặp lại với wording khác), developers attach policies vào roles, cần ngăn attach admin policy.

**✅ Đáp án đúng: D) Set a permissions boundary on the developer IAM role that denies attaching administrator access**
> **Lý do:** Permissions boundary là cơ chế an toàn nhất và đơn giản nhất để giới hạn maximum permissions, không ảnh hưởng đến các permissions hợp lệ khác của developers.

**❌ Tại sao các đáp án khác sai:**
- **A) Send SNS alert** — Reactive, không preventive.
- **B) Disable IAM using SCPs** — Disable hoàn toàn quá mức cần thiết.
- **C) Assign all IAM duties to security team** — Không linh hoạt, bottleneck cho security team.

---

### Câu 59: EBS + RDS cần encryption at rest (lặp lại từ storage section)

**Tình huống:** Sensitive data trên EBS và RDS, cần mã hóa at rest.

**✅ Đáp án đúng: A) Configure encryption for the Amazon EBS volumes and Amazon RDS database with AWS KMS keys**
> **Lý do:** Mã hóa EBS và RDS at rest với KMS là giải pháp chuẩn, cover cả hai nơi data được lưu.

---

### Câu 60: Aurora PostgreSQL database credentials cần rotate mỗi 30 ngày tự động

**Tình huống:** Game server dùng Aurora PostgreSQL. Security policy yêu cầu credentials được mã hóa và rotate mỗi 30 ngày. Ít overhead nhất.

**✅ Đáp án đúng: A) Use AWS Secrets Manager. Configure Secrets Manager to rotate credentials automatically every 30 days. Update the game server application to retrieve credentials from Secrets Manager**
> **Lý do:** AWS Secrets Manager tích hợp native với Aurora PostgreSQL, hỗ trợ automatic rotation theo schedule, application chỉ cần call Secrets Manager API để lấy credentials mới nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) Parameter Store + custom Lambda for rotation** — Parameter Store không có native integration với Aurora rotation, cần custom Lambda.
- **C) Amazon Cognito** — Cognito cho user identity management, không phải database credential management.
- **D) DynamoDB + Lambda** — DynamoDB không phải secure credential store, custom implementation phức tạp.

---

### Câu 61: Tập trung security data từ nhiều accounts và regions, ít development effort nhất

**Tình huống:** Cần tập trung và phân tích security data từ nhiều AWS accounts và regions. Ít development effort nhất.

**✅ Đáp án đúng: A) Configure Amazon Security Lake to automatically collect, normalize, and store security data in Amazon S3 for analysis**
> **Lý do:** Amazon Security Lake là managed service được thiết kế chuyên để tập trung security data. Tự động collect và normalize data sang OCSF format. Không cần code custom, ít effort nhất.

**❌ Tại sao các đáp án khác sai:**
- **B) AWS Glue crawlers + Lake Formation** — Cần thêm effort để setup ingestion pipelines và manage schema.
- **C) RDS + DMS** — DMS cho database migration, không phù hợp cho security data centralization.
- **D) Custom Lambda function** — Custom code cần develop và maintain, nhiều effort nhất.

---

### Câu 62: S3 serverless analytics, encryption + cross-region replication, SQL queries - ít overhead

**Tình huống:** Research org muốn serverless analytics trên S3 data. Cần SQL queries, encryption at rest với KMS, cross-region replication.

**✅ Đáp án đúng: A) New S3 bucket with SSE-KMS multi-Region keys. Configure CRR. Use Amazon Athena to query the data**
> **Lý do:** SSE-KMS với multi-Region keys cho encryption và cross-region replication. Athena là serverless SQL query engine không cần manage cluster. Kết hợp minimal operational overhead.

**❌ Tại sao các đáp án khác sai:**
- **B) SSE-S3 + CRR + Redshift Spectrum** — SSE-S3 dùng key do S3 tự quản lý, không phải KMS key, nên không đáp ứng yêu cầu mã hóa bằng KMS. Redshift Spectrum lại cần có Redshift để chạy query, thêm việc quản lý so với Athena.
- **C) CRR + SSE-S3 + Athena** — Athena đúng, nhưng SSE-S3 dùng key do S3 quản lý chứ không phải KMS key, nên không đáp ứng yêu cầu mã hóa at rest bằng KMS (không kiểm soát được ai dùng key, không có log sử dụng key).
- **D) SSE-KMS + Glue + Redshift** — Glue và Redshift thêm management overhead không cần thiết cho simple SQL querying.

---

### Câu 63: Global company tích hợp on-premises Active Directory với nhiều AWS accounts - ít overhead

**Tình huống:** Global retail company dùng on-premises AD. Cần tích hợp với nhiều AWS accounts qua AWS Organizations, role-based access. Ít overhead nhất.

**✅ Đáp án đúng: B) Use AWS Identity Center (IAM Identity Center) integrated with AD Connector to link on-premises AD. Configure permission sets based on AD groups**
> **Lý do:** AD Connector link on-premises AD mà không cần sync/duplicate. IAM Identity Center quản lý access tập trung qua permission sets mapped vào AD groups. Đây là giải pháp ít overhead nhất cho multi-account AD integration.

**❌ Tại sao các đáp án khác sai:**
- **A) AWS Managed Microsoft AD + one-way trust** — Phải manage AWS-hosted directory và maintain trust relationship.
- **C) Individual IAM users for each team member** — Quản lý IAM users individual qua nhiều accounts rất tốn thời gian và error-prone.
- **D) OIDC-compatible identity provider** — Phức tạp hơn, phù hợp cho customer-facing apps hơn là workforce access.

---

## AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** Muốn đưa nhiều dữ liệu lên AWS có 2 cách: **gửi qua mạng** (DataSync, qua internet/VPN/Direct Connect) hoặc **chở bằng thiết bị vật lý** (Snowball). Câu hỏi gần như luôn xoay quanh: đường mạng có **đủ mạnh** để chuyển hết trong thời gian hợp lý mà không làm nghẽn công việc hằng ngày không?

**AWS Snowball Edge**
- **Hiểu đơn giản:** AWS gửi tới một thiết bị lưu trữ cứng cáp; bạn cắm vào mạng nội bộ, copy dữ liệu vào, gửi trả AWS; AWS nạp dữ liệu vào **S3** của bạn. Dữ liệu **không đi qua internet**.
- **Ví von:** Như chuyển nhà bằng xe tải thay vì gửi từng thùng qua bưu điện: khối lượng càng lớn càng có lợi.
- **Dung lượng:** loại Snowball Edge Storage Optimized mà đề thi hay dùng có khoảng **80TB usable** mỗi thiết bị → 750TB cần khoảng **10 thiết bị**.
- **⚠️ Bẫy:** Snowball chỉ nạp vào **S3**, không nạp thẳng vào Glacier. Muốn dữ liệu nằm ở Glacier → đích là S3 bucket, rồi dùng **lifecycle policy** chuyển sang Glacier.
- **Chọn khi đề có:** "hàng trăm TB", "internet yếu / không được làm nghẽn đường truyền", "chuyển một lần".

**AWS DataSync**
- **Hiểu đơn giản:** Dịch vụ copy dữ liệu **qua mạng** (internet, VPN hoặc Direct Connect): cài một agent cạnh NAS/file server, DataSync tự copy lên S3/EFS/FSx, có lập lịch, mã hóa, kiểm tra toàn vẹn dữ liệu, và chọn được S3 storage class đích.
- **Chọn khi đề có:** "migrate/đồng bộ file online", "đường mạng đủ băng thông", "lặp lại theo lịch".

**Snowball hay DataSync?**
- Đường truyền yếu hoặc không được làm bão hòa + dữ liệu khổng lồ → **Snowball**.
- Đường truyền đủ mạnh, hoặc cần đồng bộ liên tục → **DataSync**.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Hàng trăm TB, internet yếu, không được làm nghẽn | Snowball Edge (nhiều thiết bị) |
| Muốn dữ liệu Snowball nằm ở Glacier | Đích S3 + lifecycle sang Glacier |
| Copy file online lên S3/EFS/FSx, có lịch | DataSync |

---

### Câu 64: 750TB từ NAS với internet yếu lên S3 Glacier

*(Đã trình bày trong phần AWS Storage - Câu 25)*

---

## AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** Application Integration là các "đường ống" để các phần của hệ thống nói chuyện với nhau **mà không phải chờ nhau** (decouple). Phần nhanh cứ đẩy việc vào ống, phần chậm lấy ra làm theo sức mình. Đề hay hỏi chọn đúng loại ống: **hàng đợi** (SQS), **loa phát thanh** (SNS), hay **luồng dữ liệu** (Kinesis).

**Amazon SQS (hàng đợi)**
- **Hiểu đơn giản:** Hộp chứa việc cần làm. Bên gửi (producer) bỏ message vào, bên nhận (consumer) **chủ động poll** lấy ra xử lý, xong thì xóa. Mỗi message do **một** consumer xử lý.
- **Ví von:** Như máy bốc số ở ngân hàng: khách cứ lấy số, quầy nào rảnh thì gọi số tiếp theo; đông khách thì hàng dài ra chứ không ai bị đuổi về.
- **Không mất dữ liệu:** message nằm trong queue tới khi được xử lý xong (giữ mặc định 4 ngày, tối đa 14 ngày) → peak không làm rơi dữ liệu.
- **Chọn khi đề có:** "decouple", "buffer", "phần sau chậm hơn phần trước", "không được mất dữ liệu khi quá tải".

**Amazon SNS (pub/sub, đẩy thông báo)**
- **Hiểu đơn giản:** "Loa phát thanh": publish **một** message vào topic → SNS **đẩy (push)** tới **mọi** subscriber (email, SMS, Lambda, SQS, HTTP).
- **Chọn khi đề có:** "thông báo cho nhiều team/hệ thống", "fan-out".
- **⚠️ Khác SQS:** SNS không giữ message để xử lý dần; subscriber không nhận kịp thì không có hàng đợi chờ sẵn (trừ khi subscriber là một SQS queue).

**Kinesis Data Streams (luồng dữ liệu)**
- **Hiểu đơn giản:** Luồng dữ liệu real-time lưu theo thứ tự; **nhiều consumer cùng đọc** một dữ liệu, và có thể **đọc lại (replay)** trong thời gian lưu (mặc định 24 giờ, tối đa 365 ngày).
- **Chọn khi đề có:** "real-time analytics", "high throughput", "nhiều ứng dụng cùng xử lý một luồng", "replay".
- **⚠️ So với SQS:** mạnh hơn nhưng phức tạp hơn (shard, consumer). Chỉ cần "giữ việc lại để xử lý dần" thì SQS đơn giản hơn.

**Amazon Data Firehose (tên cũ: Kinesis Data Firehose)**
- Nhận dữ liệu và **tự giao** tới đích (S3, Redshift, OpenSearch...). Là băng chuyền giao hàng, không phải hàng đợi để một service khác lấy việc ra làm.

**Pattern: tách ECS task + SQS**
- App có 2 bước, bước 2 chậm hơn nhiều → tách thành **2 ECS task riêng**, ở giữa đặt **SQS queue**. Task 1 làm xong thì bỏ message vào queue và trả lời ngay; task 2 lấy dần ra xử lý. Hai bên scale độc lập.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Decouple, phần sau chậm, cần buffer | SQS |
| Quá tải lúc peak, không được mất dữ liệu | SQS (app poll queue) |
| Một sự kiện báo cho nhiều bên | SNS (fan-out) |
| Streaming real-time, nhiều consumer, replay | Kinesis Data Streams |
| Đổ dữ liệu liên tục vào S3/Redshift/OpenSearch | Amazon Data Firehose |

---

### Câu 65: ECS data processing 2 parts, part 2 chậm hơn nhiều - cần decouple

**Tình huống:** ECS application xử lý data 2 phần. Phần 2 chậm hơn nhiều. Cần decouple để backend không bị delay.

**✅ Đáp án đúng: D) Process each part using a separate ECS task. Create an Amazon SQS queue**
> **Lý do:** Tách 2 phần thành ECS tasks riêng, dùng SQS làm buffer giữa chúng. Task 1 ghi message vào SQS khi hoàn thành, Task 2 poll và xử lý khi sẵn sàng. Backend không bị block bởi task 2 chậm.

**❌ Tại sao các đáp án khác sai:**
- **A) Same ECS task + Kinesis Firehose** — Kinesis Firehose cho streaming data, không phải message queue cho decoupling.
- **B) Separate tasks + SNS notification** — SNS phù hợp khi cần notify nhiều services, không phải queue buffering.
- **C) DynamoDB table for part 1 output** — DynamoDB có giới hạn item size, không phải message queue.

---

### Câu 66: GPS tracking app overwhelmed, cần không mất data

*(Đã trình bày trong phần AWS Networking - Câu 53)*

---

## AWS Analytics

### Điểm cần nhớ

> **Bức tranh chung:** Một pipeline phân tích dữ liệu luôn có 4 khâu: **thu thập (ingest)** → **xử lý** → **lưu trữ / tìm kiếm** → **hiển thị (visualize)**. Đề cho từ khóa thời gian: "**real-time / near real-time**" thì chọn dịch vụ streaming (Kinesis, OpenSearch); "**batch / báo cáo định kỳ**" thì chọn kho dữ liệu và query (S3 + Athena, Redshift, EMR).

**Amazon Kinesis Data Streams**
- **Hiểu đơn giản:** "Ống dẫn" nhận dữ liệu liên tục từ hàng nghìn thiết bị theo thời gian thực, giữ theo thứ tự để các ứng dụng (vd Lambda) đọc và xử lý ngay.
- **Chọn khi đề có:** "streaming từ thiết bị", "real-time ingestion", "high throughput".

**Amazon OpenSearch Service**
- **Hiểu đơn giản:** Công cụ **tìm kiếm toàn văn** (gõ từ khóa ra kết quả như Google) và phân tích log gần real-time; phát triển từ Elasticsearch.
- **Chọn khi đề có:** "search", "full-text search", "log analytics".

**Amazon Managed Grafana / Amazon QuickSight**
- **Managed Grafana:** dashboard theo dõi metric, log, dữ liệu vận hành (đọc được từ OpenSearch, CloudWatch...).
- **QuickSight:** công cụ BI làm biểu đồ, báo cáo kinh doanh.

**Amazon Athena**
- SQL **serverless** chạy thẳng trên file trong S3, không dựng cluster. Hợp truy vấn ad-hoc/batch, không phải phân tích streaming real-time.

**Amazon Redshift**
- **Data warehouse**: kho dữ liệu lớn để chạy báo cáo, phân tích SQL phức tạp theo lô (batch). Không phải lựa chọn cho xử lý streaming real-time.

**Amazon EMR / Amazon MSK (đáp án nhiễu hay gặp)**
- **EMR:** cụm Hadoop/Spark managed để xử lý dữ liệu lớn theo lô; vẫn phải cấu hình cluster.
- **MSK:** Apache Kafka managed, dùng khi đã quen Kafka; nhiều thứ cần cấu hình hơn Kinesis.

**Amazon Comprehend**
- Dịch vụ AI xử lý ngôn ngữ tự nhiên (NLP) managed: **phân tích cảm xúc (sentiment)**, trích xuất thực thể, từ khóa. Không cần tự train model.

**Amazon Security Lake**
- Gom và **chuẩn hóa log bảo mật theo OCSF** từ nhiều account/region về S3 (chi tiết ở phần Security).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Ingest streaming real-time từ thiết bị | Kinesis Data Streams |
| Full-text search, log analytics gần real-time | OpenSearch Service |
| Dashboard metric/vận hành | Amazon Managed Grafana |
| Báo cáo BI | QuickSight |
| SQL serverless trên S3, ad-hoc | Athena |
| Data warehouse, báo cáo batch | Redshift |
| Phân tích sentiment văn bản | Comprehend |
| Gom security log, chuẩn OCSF | Security Lake |

---

### Câu 67: Streaming data từ video devices, near real-time analytics, search, visualization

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
| EBS | Block | Single EC2 block storage | Yes | No (1 AZ) |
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
| CloudFront | CDN, caching, custom errors | Chỉ chặng user → edge (edge → origin đi mạng AWS) | Cache content, custom error pages |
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
| Aurora Serverless v2 | Relational SQL | Yes | Full ACID | Via Aurora Global Database |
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
| EventBridge | Event bus | Yes (Archive & Replay) | Yes | Event-driven architectures |
