# AWS SAA - Đề 3: Study Guide theo Chủ Đề

---

## AWS Management & Governance

### Điểm cần nhớ

> **Bức tranh chung:** Nhóm này là "bộ đồ nghề của người quản trị": **ghi lại ai đã làm gì** (CloudTrail), **đặt luật chung cho nhiều account** (Organizations + SCP), **dựng hạ tầng tự động bằng code** (CloudFormation) và **vận hành EC2 mà không cần SSH** (Systems Manager). Đề thường hỏi cách nào **tập trung**, **tự động** và **ít mở cửa cho kẻ xấu** nhất.

#### Nhóm A: Ghi log và kiểm toán

**AWS CloudTrail: management events vs data events**
- **Hiểu đơn giản:** CloudTrail là "camera an ninh" của account: ghi lại mọi lệnh gọi API (ai gọi, lúc nào, từ IP nào, làm gì).
- **Management events:** thao tác **quản lý tài nguyên** (tạo VPC, xóa bucket, gán IAM role...). Được ghi mặc định.
- **Data events:** thao tác **trên dữ liệu bên trong tài nguyên**, ví dụ GetObject / PutObject / DeleteObject trên từng object S3. **Không bật mặc định** (số lượng rất lớn, tính phí riêng), phải tự cấu hình trong trail.
- **Log file validation:** CloudTrail tạo thêm file "digest" chứa hash (dấu vân tay) của các file log. Ai sửa hoặc xóa file log thì hash không còn khớp → phát hiện được.
- **⚠️ Khác S3 server access logging:** cũng ghi request vào bucket, nhưng không có khái niệm management/data events và **không có log file validation**. Đề có "phát hiện log bị sửa" → CloudTrail.

#### Nhóm B: Quản lý nhiều account

**Service Control Policy (SCP) trong AWS Organizations**
- **Hiểu đơn giản:** AWS Organizations gom nhiều account thành một cây (root → OU → account). SCP là "nội quy" gắn lên một nhánh của cây, mọi account bên dưới đều phải theo.
- **Cách hoạt động:** SCP **không cấp quyền**, chỉ đặt **trần quyền tối đa**. User vẫn cần IAM policy để được Allow; nhưng SCP đã Deny thì kể cả admin hay root user của account thành viên cũng không làm được.
- **Ví von:** IAM policy là "chìa khóa" phát cho nhân viên; SCP là "nội quy tòa nhà". Có chìa khóa mà nội quy cấm thì vẫn không vào được.
- **Chọn khi đề có:** "giới hạn dịch vụ/action cho **tất cả account**", "một điểm quản lý duy nhất", "guardrail". Gắn ở **root** = áp dụng cho mọi account.
- **⚠️ Bẫy:** SCP không giới hạn **management account**. ACL và security group là công cụ **mạng**, không phải công cụ phân quyền dịch vụ.

**Tự động tạo nhiều account: CloudFormation + scripts**
- **Hiểu đơn giản:** CloudFormation là "Infrastructure as Code": mô tả hạ tầng (VPC, subnet...) trong một file template, chạy bao nhiêu lần cũng ra kết quả giống hệt nhau.
- **Pattern trong đề:** script gọi Organizations API để tạo account và chuyển vào OU, CloudFormation dựng VPC/subnet chuẩn trong từng account → cả quy trình **tự động và lặp lại được**.
- **Chọn khi đề có:** "automate", "repeatable", "tạo nhiều account kèm sẵn network".
- **⚠️ Bẫy:** Organizations API một mình chỉ lo phần account/OU, không dựng VPC. Console là thao tác tay. CLI là các lệnh rời rạc, không có template để quản lý và tái sử dụng.

#### Nhóm C: Vận hành EC2 bằng Systems Manager

**AWS Systems Manager (SSM)**
- **Hiểu đơn giản:** Bộ công cụ quản lý server hàng loạt. EC2 chỉ cần cài **SSM Agent** và có **instance profile** (IAM role) là được SSM điều khiển từ xa: chạy lệnh, cài patch, mở shell.

**Patch EC2 đứng sau load balancer: Maintenance Windows + Automation document**
- **Maintenance Window:** "khung giờ bảo trì" định sẵn (vd 2 giờ sáng Chủ nhật). SSM chỉ chạy tác vụ (như patch) trong khung giờ đó, theo từng đợt có kiểm soát.
- **Automation document `AWSEC2-PatchLoadBalancerInstance`:** kịch bản AWS viết sẵn: (1) gỡ instance khỏi load balancer/target group, (2) chờ connection draining, (3) chạy patch, (4) gắn instance trở lại.
- **Chọn khi đề có:** "patch EC2 sau ALB", "tạm loại instance khỏi service khi patch", "không gián đoạn traffic".
- **⚠️ Bẫy:** **State Manager** dùng để giữ cấu hình luôn đúng (vd luôn cài antivirus), không lo gỡ/gắn instance với load balancer. Dùng **Run Command thủ công** thì dễ sai sót.

**Session Manager + IAM Identity Center: truy cập EC2 an toàn nhất**
- **Session Manager:** mở terminal vào EC2 ngay từ console/CLI, **không cần SSH key, không mở port 22, không cần bastion host**; EC2 ở private subnet vẫn vào được. Nội dung phiên có thể ghi ra CloudWatch Logs/S3, việc mở phiên được ghi vào CloudTrail.
- **IAM Identity Center** (tên cũ AWS SSO): một cổng đăng nhập duy nhất cho nhiều account, cấp quyền theo **permission set**. Hợp để cấp quyền cho contractor rồi thu hồi tập trung.
- **Ví von:** Bastion + SSH giống phát chìa khóa cổng cho từng người; Session Manager giống lễ tân quẹt thẻ cho từng người vào, có camera ghi lại.
- **Chọn khi đề có:** "không mở inbound port", "không quản lý SSH key", "log mọi session", "contractor / bên thứ ba".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Log ai đọc/ghi object S3 | CloudTrail **data events** |
| Phát hiện file log bị sửa/xóa | CloudTrail **log file validation** |
| Giới hạn dịch vụ cho mọi account trong Organizations | SCP gắn ở root |
| Tự động, lặp lại việc tạo account + VPC | CloudFormation + scripts |
| Patch EC2 sau ALB, tạm gỡ khỏi service | Maintenance Windows + `AWSEC2-PatchLoadBalancerInstance` |
| Truy cập EC2 private không mở port, có log | Session Manager (+ IAM Identity Center cho console) |

---

### Câu 1: Ghi log truy cập báo cáo tài chính trên S3

**Tình huống:** Cần ghi log mọi truy cập vào báo cáo tài chính lưu trong S3 bucket. Cũng cần phát hiện bất kỳ sửa đổi nào trên file log.

**Đáp án đúng: C) Dùng AWS CloudTrail tạo trail mới, cấu hình ghi read/write data events trên S3 bucket, lưu log vào bucket mới và bật log file validation.**

> **Lý do:** CloudTrail **data events** ghi lại hoạt động cấp object như GetObject, PutObject, DeleteObject trên S3 - đây chính xác là những gì cần giám sát. Log file validation cho phép phát hiện nếu log bị sửa đổi sau khi tạo.

**Tại sao các đáp án khác sai:**
- **A) S3 server access logging với read/write data events và log file validation** — S3 server access logging không có tùy chọn chọn loại events (data/management) và không hỗ trợ log file validation.
- **B) S3 server access logging với management events và log file validation** — S3 server access logging không có tùy chọn này; đây là tính năng của CloudTrail.
- **D) CloudTrail với management events** — Management events ghi hoạt động quản lý (tạo VPC, gán IAM role...), không phải truy cập object S3. Cần **data events** cho trường hợp này.

---

### Câu 2: Kiểm soát quyền tập trung cho tất cả tài khoản AWS Organizations

**Tình huống:** Nhóm bảo mật muốn giới hạn truy cập vào dịch vụ/action cụ thể trong tất cả tài khoản AWS thuộc Organizations. Cần có điểm quản lý quyền duy nhất, có khả năng mở rộng.

**Đáp án đúng: D) Tạo Service Control Policy (SCP) tại root organizational unit để từ chối truy cập vào các dịch vụ/action đó.**

> **Lý do:** SCP cung cấp kiểm soát tập trung quyền tối đa cho tất cả tài khoản trong Organizations. Đặt ở root OU nghĩa là áp dụng cho mọi tài khoản. SCP hoạt động như guardrail - không cấp quyền mà giới hạn quyền tối đa.

**Tại sao các đáp án khác sai:**
- **A) Tạo ACL** — ACL không dùng để kiểm soát quyền IAM; chúng dùng cho networking hoặc S3 bucket.
- **B) Tạo security group và gắn vào user group** — Security group là firewall cấp instance, không liên quan đến kiểm soát quyền service.
- **C) Tạo cross-account roles trong mỗi tài khoản** — Giải pháp phức tạp, không có điểm quản lý tập trung và không scalable.

---

### Câu 3: Tự động tạo nhiều tài khoản thành viên trong AWS Organization

**Tình huống:** Architect cần tự động và lặp lại quá trình tạo nhiều tài khoản thành viên, di chuyển vào OU và tạo VPC/subnets.

**Đáp án đúng: B) Dùng CloudFormation với scripts.**

> **Lý do:** CloudFormation kết hợp scripts và AWS Organizations API có thể tự động hóa toàn bộ quy trình: tạo tài khoản, di chuyển vào OU, tạo VPC và subnets. Đây là cách tiếp cận Infrastructure as Code toàn diện nhất.

**Tại sao các đáp án khác sai:**
- **A) AWS Organizations API** — Tạo được account và chuyển account vào OU, nhưng không dựng được VPC/subnet bên trong account → mới đáp ứng một nửa yêu cầu.
- **C) AWS Management Console** — Bấm tay từng bước, không tự động và không lặp lại được.
- **D) AWS CLI** — Gõ được từng lệnh nhưng chỉ là chuỗi lệnh rời rạc, không có template mô tả trạng thái hạ tầng để chạy lại cho mỗi account mới; yêu cầu "tự động và lặp lại" hợp với Infrastructure as Code (CloudFormation) hơn.

---

### Câu 4: Patching EC2 mà không gây gián đoạn traffic (multi-select)

**Tình huống:** Công ty dùng Systems Manager để patch EC2 instances đăng ký trong IP-type target group sau ALB. Yêu cầu tạm thời loại instance khỏi service trong khi patch.

**Đáp án đúng: B) Dùng Systems Manager Maintenance Windows để lên lịch patching và tự động deregister instance khỏi ALB; C) Dùng AWSEC2-PatchLoadBalancerInstance Automation document.**

> **Lý do:** Maintenance Windows phối hợp quá trình patching có kiểm soát. Automation document `AWSEC2-PatchLoadBalancerInstance` tự động deregister instance từ ALB, áp dụng patch, rồi re-register - loại bỏ lỗi thủ công và đảm bảo không gián đoạn traffic.

**Tại sao các đáp án khác sai:**
- **A) Đổi target type từ IP sang instance** — Target type không sửa được sau khi đã tạo target group (phải tạo target group mới). Kể cả đổi được thì cũng không có gì tự gỡ instance ra khi patch; yêu cầu "tạm loại khỏi service" vẫn chưa được giải quyết.
- **D) Dùng ALB health checks + Run Command thủ công** — Health check chỉ phát hiện instance hỏng *sau khi* request đã bị lỗi, không chủ động gỡ instance trước khi patch; thêm bước thủ công dễ sai.
- **E) State Manager** — State Manager dùng để giữ cấu hình ổn định theo lịch, không có bước gỡ/gắn instance với load balancer.

---

### Câu 5: Truy cập an toàn cho contractors vào EC2 instances

**Tình huống:** Contractors cần truy cập AWS Management Console và EC2 instances trong private subnets. Cần log mọi hoạt động, tối thiểu hóa rủi ro truy cập trái phép.

**Đáp án đúng: A) Deploy SSM Agent, gán instance profile, cấp quyền console qua IAM Identity Center, dùng Session Manager để truy cập instance không cần mở port.**

> **Lý do:** Session Manager cung cấp truy cập có kiểm toán, không cần SSH key hoặc mở port. IAM Identity Center quản lý tập trung quyền truy cập console. Toàn bộ session được ghi log vào CloudTrail/CloudWatch.

**Tại sao các đáp án khác sai:**
- **B) Bastion host + SSH** — Tạo attack surface, cần quản lý SSH keys và security group phức tạp.
- **C) IAM users local trong mỗi tài khoản** — Quản lý credential phân tán, không centralized, dễ sai sót.
- **D) VPN/Direct Connect + SSH** — Phức tạp, tốn kém không cần thiết, SSH vẫn có rủi ro.

---

## AWS Networking & Content Delivery

### Điểm cần nhớ

> **Bức tranh chung:** Tài nguyên của bạn nằm trong **VPC** (mạng riêng ảo). **Public subnet** có đường ra internet qua Internet Gateway; **private subnet** thì không. Đề networking xoay quanh 3 việc: (1) **nối các mạng với nhau không qua internet** (VPC ↔ VPC, VPC ↔ on-premises, VPC ↔ dịch vụ AWS), (2) **chặn/lọc traffic**, (3) **đưa user toàn cầu tới app nhanh** và tự chuyển hướng khi có sự cố.

#### Nhóm A: Nối mạng riêng tư (không qua internet)

**VPC Peering**
- **Hiểu đơn giản:** "Sợi cáp ảo" nối thẳng 2 VPC (khác account, khác region đều được); máy hai bên gọi nhau bằng IP private.
- **⚠️ Giới hạn:** mở thông **cả hai mạng** (muốn hạn chế phải tự siết route table/security group); **không bắc cầu** (A↔B, B↔C không có nghĩa A↔C); CIDR hai bên **không được trùng**.
- **Chọn khi đề có:** "2 VPC / 2 account cần gọi nhau bằng private IP".

**AWS PrivateLink (endpoint service + interface endpoint)**
- **Hiểu đơn giản:** Bên cung cấp đặt app sau **NLB** rồi đăng ký thành **endpoint service**. Bên dùng tạo **interface endpoint** (một ENI có IP private) trong VPC của mình. Consumer chỉ thấy **đúng một service đó**, không với tới được instance nào khác của provider.
- **Ví von:** Peering là mở cửa thông hai nhà; PrivateLink là khoét một ô cửa giao hàng, chỉ đưa đúng món qua.
- **Chọn khi đề có:** "shared services VPC cho nhiều account", "consumer **không được** kết nối tới instance khác", "expose một API cho account khác một cách private".
- **Mẹo nhớ:** PrivateLink phía provider = **NLB + endpoint service**; phía consumer = **interface endpoint**.

**VPC Gateway Endpoint (chỉ S3 và DynamoDB)**
- **Hiểu đơn giản:** "Cửa sau" để EC2 gọi S3/DynamoDB đi trong mạng AWS, không cần internet, không cần NAT.
- **Cách hoạt động:** tạo endpoint rồi thêm route vào **route table** ("traffic tới S3 đi qua endpoint"). **Miễn phí.**
- **⚠️ Bẫy:** S3 Access Point là để **chia quyền** truy cập bucket, không tạo đường đi riêng. "VPC peering với S3" không tồn tại (S3 không phải VPC). NAT Gateway vẫn đi tới địa chỉ public của S3 và tính phí xử lý theo GB.

**DataSync qua Direct Connect**
- **DataSync:** dịch vụ copy dữ liệu lớn từ on-premises lên AWS (S3, EFS, FSx) tự động, nhanh, có kiểm tra toàn vẹn. Cài **DataSync agent** ở on-premises.
- Muốn dữ liệu đi **riêng tư** qua Direct Connect: cho agent kết nối tới DataSync qua **VPC (interface) endpoint**, không dùng public endpoint.
- **⚠️ Bẫy:** Storage Gateway để app on-premises **dùng** storage cloud hằng ngày, không phải công cụ migrate/tăng tốc replication.

**Kết nối on-premises: VGW, Site-to-Site VPN, Direct Connect**
- **Virtual Private Gateway (VGW):** "cổng" phía AWS gắn vào VPC để nhận VPN/Direct Connect. **Customer gateway:** thiết bị (router) phía on-premises.
- **Site-to-Site VPN:** đường hầm IPsec **có mã hóa** chạy qua internet, dựng nhanh, rẻ. Mỗi VPN connection có sẵn **2 tunnel** tới 2 endpoint khác nhau phía AWS → phía AWS đã dự phòng; điểm yếu (SPOF) thường là **thiết bị on-premises duy nhất** → thêm customer gateway thứ hai.
- **Direct Connect (DX):** đường truyền vật lý riêng, ổn định, nhưng **mặc định không mã hóa IPsec**. Muốn mã hóa → chạy **VPN trên DX** (VPN kết thúc ở VGW).
- **Ví von:** DX là đường ống riêng nhưng trong suốt; VPN là thùng khóa kín đặt trong ống.
- **Pattern hay gặp:** app on-premises cần vào RDS → RDS ở **private subnet** + **Site-to-Site VPN**. **Client VPN** là cho từng laptop nhân viên, không phải để nối cả văn phòng.
- **⚠️ Bẫy:** **Direct Connect Gateway** để một DX nối tới nhiều VPC/nhiều Region, không phải để mã hóa. BGP là giao thức định tuyến, không mã hóa.

#### Nhóm B: Ra internet và chặn traffic

**NAT Gateway**
- **Hiểu đơn giản:** cho máy ở private subnet **đi ra** internet (tải patch, gọi API bên thứ ba) nhưng internet **không gọi vào** được.
- **Cách dựng:** NAT Gateway đặt ở **public subnet**; route table của private subnet: `0.0.0.0/0 → NAT Gateway`.
- **⚠️ Bẫy:** NAT instance = tự chạy EC2 làm NAT, tự lo HA và patch (nhiều overhead). Trỏ private subnet thẳng vào Internet Gateway thì subnet đó thành public. VGW là cho VPN, không dùng để ra internet.

**Network ACL vs Security Group**
- **Security Group:** firewall gắn vào từng instance/ENI, **chỉ có Allow**, stateful (cho vào thì tự cho phản hồi ra).
- **Network ACL (NACL):** firewall ở cấp **subnet**, có cả **Allow và Deny**, stateless, xét rule theo **số thứ tự từ nhỏ đến lớn**, khớp rule nào thì dừng ở rule đó.
- **Chặn một dải IP xấu** → NACL, bảng **inbound**, rule **Deny** có **số nhỏ hơn** các rule Allow.
- **Mẹo nhớ:** muốn **cấm** ai đó → NACL. Security group chỉ biết **mời**.

**API Gateway resource policy**
- **Hiểu đơn giản:** policy JSON gắn thẳng lên API, quy định ai / IP nào / VPC nào được gọi. Dùng điều kiện `aws:SourceIp` để chỉ cho dải IP công ty.
- **⚠️ Bẫy:** API Gateway là dịch vụ managed: **không có security group**, không đặt vào subnet được.

#### Nhóm C: Đưa user toàn cầu tới app

**AWS Global Accelerator**
- **Hiểu đơn giản:** cấp **2 static anycast IP**; user ở đâu cũng vào mạng AWS tại edge gần nhất, rồi được chuyển tới endpoint (NLB/ALB/EC2) khỏe và nhanh nhất ở nhiều region.
- **Hỗ trợ TCP và UDP**, không cache. Failover gần như tức thì vì IP không đổi (không phụ thuộc DNS cache).
- **Chọn khi đề có:** "static IP", "multi-region", "UDP", game/VoIP, "user ở xa bị chậm".
- **⚠️ Khác CloudFront:** CloudFront không cho static IP và chỉ phục vụ HTTP/HTTPS. UDP + multi-region → **NLB + Global Accelerator** (ALB không hỗ trợ UDP).

**Amazon CloudFront (CDN)**
- **Hiểu đơn giản:** mạng edge toàn cầu, **cache** nội dung gần user. Với nội dung động (không cache được), CloudFront vẫn giảm latency vì đoạn đường từ edge về origin đi trên mạng AWS và được tối ưu.
- **Pattern rẻ:** app HTTP chỉ ở 1 region, user toàn cầu → CloudFront với origin là **ALB hiện có**, khỏi dựng thêm region.
- **OAI / OAC:** bucket policy chỉ cho "danh tính" của CloudFront đọc S3 → user không thể vòng qua CloudFront gọi thẳng S3. Thêm **AWS WAF gắn vào CloudFront** → mọi request đều bị WAF kiểm tra. OAC (Origin Access Control) là bản mới mà AWS khuyên dùng thay OAI; đề cũ vẫn ghi OAI.
- **⚠️ Bẫy:** WAF không phải đích DNS hay principal trong bucket policy; NACL không áp dụng cho S3 (S3 không nằm trong subnet).

**Route 53: failover và các routing policy**
- **Health check + failover routing:** Route 53 liên tục kiểm tra endpoint chính; fail thì tự trả DNS về bản ghi dự phòng (ALB ở region DR). Không ai phải sửa DNS bằng tay.
- **⚠️ Khác ALB health check:** ALB health check chỉ kiểm tra EC2 **phía sau** ALB đó, không chuyển user sang region khác.
- **Latency routing:** trả về region có **độ trễ đo được thấp nhất** với user. **Geolocation:** theo quốc gia/châu lục của user (dùng cho luật pháp, nội dung theo vùng). **Geoproximity:** theo khoảng cách + "bias" chỉnh tay. **Weighted:** chia theo tỷ lệ %. **Multivalue:** trả nhiều IP khỏe.
- **Mẹo nhớ:** "latency thấp nhất" → latency routing; "theo quốc gia" → geolocation; "tự chuyển khi sập" → health check + failover.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Account khác gọi API private, không qua internet | VPC Peering hoặc PrivateLink |
| Chia sẻ service, consumer không chạm instance khác | NLB + PrivateLink |
| EC2 gọi S3/DynamoDB không qua internet, miễn phí | Gateway Endpoint + route table |
| Migrate on-prem lên S3 qua DX, giữ private | DataSync agent + VPC endpoint |
| Private subnet cần ra internet | NAT Gateway ở public subnet |
| Chặn một dải CIDR | NACL inbound Deny, số rule nhỏ |
| Chỉ cho vài IP gọi API Gateway | API Gateway resource policy |
| Static IP, multi-region, UDP, giảm latency | Global Accelerator (+ NLB) |
| App HTTP 1 region, user toàn cầu, rẻ | CloudFront + ALB làm origin |
| Mọi traffic S3 phải qua WAF | CloudFront + OAI/OAC + WAF |
| Tự động failover DNS sang region DR | Route 53 health check + failover |
| Đưa user tới region latency thấp nhất | Route 53 latency routing |
| On-prem vào RDS an toàn | RDS private subnet + Site-to-Site VPN |
| Mã hóa Direct Connect | VPN (qua VGW) chạy trên DX |
| VPN có 1 thiết bị on-prem duy nhất (SPOF) | Thêm customer gateway thứ hai |

---

### Câu 6: Kết nối API giữa 2 tài khoản không qua internet (multi-select)

**Tình huống:** API được deploy trong VPC sau NLB nội bộ. Ứng dụng client ở tài khoản thứ hai (private subnets) cần dùng API mà không đi qua internet công cộng.

**Đáp án đúng: A) VPC Peering + truy cập qua private address; D) PrivateLink connection vào client VPC + truy cập qua PrivateLink address.**

> **Lý do:** VPC Peering cho phép routing qua private IPv4/IPv6 giữa 2 VPC. PrivateLink tạo interface endpoint trong client VPC, kết nối qua mạng AWS nội bộ. Cả hai đều không cần internet gateway, NAT, VPN hay Direct Connect.

**Tại sao các đáp án khác sai:**
- **B) AWS Direct Connect giữa 2 VPC** — Direct Connect dùng để kết nối từ on-premises vào AWS, không dùng giữa 2 VPC.
- **C) ClassicLink** — ClassicLink cho EC2-Classic instances (đã deprecated), không liên quan.
- **E) AWS RAM** — RAM chia sẻ tài nguyên được provisioned, không dùng để expose APIs.

---

### Câu 7: Giảm internet latency cho ứng dụng multi-region với static IP

**Tình huống:** Ứng dụng deploy nhiều AWS regions, expose static public IP. Một số users bị performance kém khi truy cập qua internet.

**Đáp án đúng: A) Dùng AWS Global Accelerator và thêm endpoints.**

> **Lý do:** Global Accelerator cung cấp 2 static anycast IP, điều hướng traffic qua AWS global network đến endpoint tối ưu nhất. Nó giảm latency bằng cách đưa traffic vào mạng AWS sớm nhất có thể thay vì đi qua công cộng internet.

**Tại sao các đáp án khác sai:**
- **B) AWS Direct Connect nhiều Regions** — Dùng để kết nối on-premises vào AWS, không giúp users internet.
- **C) CloudFront distribution** — CloudFront không expose static public IP addresses.
- **D) Route 53 geoproximity routing** — Không tối ưu latency tốt bằng GA; không dùng AWS global network.

---

### Câu 8: Chặn CIDR range nguy hiểm

**Tình huống:** Phát hiện traffic độc hại từ nhiều IP trong cùng CIDR range. Cần block cả dải IP đó.

**Đáp án đúng: C) Thêm deny rule trong inbound table của Network ACL với rule number thấp hơn các rules khác.**

> **Lý do:** Network ACL hỗ trợ **deny rules** (Security Groups không hỗ trợ). ACL xử lý rules theo thứ tự từ số nhỏ đến lớn, nên rule number thấp hơn sẽ được đánh giá trước và deny traffic từ CIDR đó.

**Tại sao các đáp án khác sai:**
- **A) Deny rule trong security group inbound** — Security Groups không có deny rules, chỉ có allow.
- **B) Deny rule trong security group outbound** — Tương tự, không có deny rules và outbound không chặn incoming traffic.
- **D) Deny rule trong outbound table của NACL** — Outbound rules chỉ ảnh hưởng traffic đi ra, không chặn incoming.

---

### Câu 9: Tự động failover DNS cho ALB ở Region khác

**Tình huống:** Môi trường DR trong Region khác với ALB thứ 2. Hiện tại failover thủ công qua cập nhật DNS alias. Cần tự động hóa.

**Đáp án đúng: B) Bật Amazon Route 53 health check.**

> **Lý do:** Route 53 health checks giám sát tình trạng resources. Kết hợp với failover routing policy, Route 53 tự động trả DNS record của ALB secondary khi primary health check fail - không cần can thiệp thủ công.

**Tại sao các đáp án khác sai:**
- **A) Bật ALB health check** — Kiểm tra sức khỏe của targets (EC2 instances) sau ALB, không redirect clients sang Region khác.
- **C) Tạo CNAME record** — Alias record đã tốt hơn CNAME cho AWS resources; vả lại vẫn cần health check cho tự động.
- **D) Latency based routing** — Chỉ xét latency, không dùng cho failover.

---

### Câu 10: Private subnets cần truy cập internet để lấy data từ third-party

**Tình huống:** MySQL cluster trong private subnet cần truy cập third-party provider qua internet. Cần giải pháp bảo mật tối đa, overhead tối thiểu.

**Đáp án đúng: C) Deploy NAT gateway trong public subnet. Cập nhật route table trong private subnet để trỏ tất cả internet traffic đến NAT gateway.**

> **Lý do:** NAT Gateway là giải pháp managed, highly available, và ít operational overhead nhất. Instances trong private subnet dùng NAT để kết nối ra internet mà không cần public IP. NAT phải nằm ở public subnet.

**Tại sao các đáp án khác sai:**
- **A) NAT instance trong private subnet** — NAT instance cần nhiều overhead và phải ở **public** subnet, không phải private.
- **B) Internet Gateway + sửa route table private subnet** — Instances private subnet không có public IP, không thể dùng IGW trực tiếp.
- **D) Virtual private gateway** — VPG dùng cho VPN connections, không để instances private subnet ra internet.

---

### Câu 11: Migrate data qua Direct Connect giữ private

**Tình huống:** Cần migrate lượng lớn data từ on-premises lên S3 qua Direct Connect, giữ data private, tự động và tăng tốc replication.

**Đáp án đúng: B) Deploy AWS DataSync agent cho on-premises. Cấu hình task replicate data và kết nối đến VPC endpoint.**

> **Lý do:** DataSync tự động hóa và tăng tốc replication data lên AWS. Dùng VPC endpoint đảm bảo traffic đi qua Direct Connect (private), không qua internet công cộng.

**Tại sao các đáp án khác sai:**
- **A) Storage Gateway volume gateway + AWS Backup** — Storage Gateway không tăng tốc replication; volume gateway tạo EBS snapshots không phải S3 objects.
- **C) Storage Gateway file gateway** — Không tăng tốc replication; dùng cho NFS/SMB access cục bộ.
- **D) DataSync với public endpoint** — Gửi data qua internet công cộng, vi phạm yêu cầu private.

---

### Câu 12: Loại bỏ single point of failure trong VPN architecture

**Tình huống:** Production VPC dùng VPN qua customer gateway tới một thiết bị on-premises duy nhất. Pre-Production VPC dùng VGW với 2 Direct Connect. Cần cải thiện kiến trúc, loại bỏ SPOF.

**Đáp án đúng: B) Thêm VPN connections từ customer gateway device thứ hai vào Production VPC.**

> **Lý do:** Điểm yếu duy nhất trong kiến trúc này là customer gateway device on-premises (một thiết bị duy nhất). VGW phía AWS đã redundant sẵn. Thêm customer gateway thứ hai tạo redundancy cho phía on-premises.

**Tại sao các đáp án khác sai:**
- **A) Thêm VPC peering connection** — VPC peering đã redundant, không cần thêm.
- **C) Thêm VPN connections giữa 2 VPC** — Không thể tạo AWS VPN connections giữa các VPC.
- **D) Thêm virtual private gateway thứ hai** — VGW đã là redundant device, thêm nữa không cần thiết.

---

### Câu 13: CloudFront + S3 với WAF bắt buộc cho mọi traffic

**Tình huống:** Chia sẻ media files toàn cầu qua CloudFront với S3 origin (static website). Yêu cầu tất cả traffic phải được WAF inspect.

**Đáp án đúng: A) Deploy CloudFront với S3 origin, cấu hình OAI để restrict access vào S3 bucket. Bật AWS WAF trên CloudFront distribution.**

> **Lý do:** OAI (Origin Access Identity) đảm bảo S3 bucket chỉ nhận requests từ CloudFront distribution. WAF được attach vào CloudFront để inspect tất cả requests. Không ai có thể bypass CloudFront để truy cập thẳng S3.

**Tại sao các đáp án khác sai:**
- **B) Network ACL giới hạn S3 theo CloudFront IPs** — Network ACLs kiểm soát traffic in/out subnets; S3 là public service, không nằm trong subnet.
- **C) Route 53 Alias trỏ vào WAF** — Không thể dùng Alias record để direct traffic vào AWS WAF.
- **D) S3 bucket policy chỉ cho phép từ WAF** — Không thể tạo điều kiện như vậy; cần dùng OAI thay thế.

---

### Câu 14: Low-latency UDP multi-region với performance routing

**Tình huống:** Ứng dụng cần latency rất thấp, dùng UDP protocol, backend trên EC2. Cần highly available multi-region, route users đến region tốt nhất theo performance.

**Đáp án đúng: D) Deploy NLB trước EC2 instances mỗi Region. Dùng AWS Global Accelerator để route traffic đến Regional endpoint tối ưu.**

> **Lý do:** NLB hỗ trợ UDP protocol và có latency thấp. Global Accelerator điều hướng traffic qua AWS global network đến endpoint tối ưu nhất về performance. Kết hợp này đáp ứng đầy đủ yêu cầu UDP, low latency, multi-region, performance-based routing.

**Tại sao các đáp án khác sai:**
- **A) EC2 nhiều Regions + Route 53 multivalue** — Không đảm bảo routing đến endpoint tối ưu về performance.
- **B) ALB + WAF để direct traffic** — WAF không route traffic theo performance; ALB không hỗ trợ UDP.
- **C) CloudFront với EC2 origin** — CloudFront không hỗ trợ UDP protocol (chỉ HTTP/HTTPS).

---

### Câu 15: Restrict API Gateway theo IP

**Tình huống:** REST API trên API Gateway phục vụ metadata video bí mật. Chỉ cho phép truy cập từ một số IP addresses cụ thể của công ty.

**Đáp án đúng: A) Cấu hình API Gateway resource policy từ chối mọi IP không được phép.**

> **Lý do:** Resource policies trong API Gateway cho phép chỉ định điều kiện truy cập dựa trên IP. Tạo policy chỉ cho phép trusted IP range là cách đơn giản và chính xác nhất để giới hạn truy cập.

**Tại sao các đáp án khác sai:**
- **B) Deploy API Gateway trong private subnet + NACL** — API Gateway là managed service, không thể deploy trong subnet.
- **C) Private integration + VPC endpoint policy** — Phức tạp hơn cần thiết; không trực tiếp giải quyết IP restriction.
- **D) Modify API Gateway security group** — API Gateway không có security groups (chỉ EC2 instances/load balancers mới có).

---

### Câu 16: S3 traffic private, không qua internet (VPC endpoint)

**Tình huống:** EC2 instance upload ảnh lên S3 qua internet công cộng. Cần đảm bảo traffic S3 giữ private trong AWS network.

**Đáp án đúng: A) Tạo gateway VPC endpoint cho S3. Cập nhật route table VPC để route tất cả S3 traffic qua gateway endpoint.**

> **Lý do:** Gateway VPC endpoint tạo kết nối private đến S3 mà không dùng internet. Cập nhật route table đảm bảo tất cả S3 traffic đi qua endpoint. Giải pháp này bảo mật và không tốn thêm chi phí.

**Tại sao các đáp án khác sai:**
- **B) S3 access point** — Access points quản lý quyền truy cập, không cung cấp private connectivity.
- **C) VPC peering với S3** — VPC peering không kết nối được với AWS services như S3; dùng gateway endpoint.
- **D) NAT gateway** — NAT gateway vẫn route traffic qua internet public; S3 traffic vẫn dùng public endpoints.

---

### Câu 17: Route 53 failover tự động cho DR

**Tình huống:** DR solution với ALB thứ 2 ở Region khác. Cần tự động cập nhật DNS record trỏ sang ALB Region thứ 2.

**Đáp án đúng: C) Bật Amazon Route 53 health check.**

> **Lý do:** Route 53 health checks giám sát tình trạng primary endpoint. Khi primary ALB fail, Route 53 tự động failover DNS sang secondary record (DR ALB) theo failover routing policy. Không cần can thiệp thủ công.

**Tại sao các đáp án khác sai:**
- **A) ALB health check** — Kiểm tra targets sau ALB; không thể redirect clients sang Region khác.
- **B) EventBridge cluster ALBs** — Không thể cluster ALBs theo cách này.
- **D) Alarm trên CloudTrail trail** — CloudTrail ghi API activity, không monitor application health.

---

### Câu 18: Kết nối on-premises office đến RDS an toàn nhất

**Tình huống:** Cần kết nối ứng dụng on-premises đến RDS database Multi-AZ trên AWS. Yêu cầu kết nối bảo mật và hiệu quả.

**Đáp án đúng: A) Tạo VPC với 2 private subnets, deploy RDS trong private subnets. Thiết lập Site-to-Site VPN với customer gateway từ on-premises office.**

> **Lý do:** RDS trong private subnets không bị exposed ra internet. Site-to-Site VPN tạo kết nối mã hóa từ on-premises đến VPC, cho phép truy cập trực tiếp database qua private network.

**Tại sao các đáp án khác sai:**
- **B) RDS trong public subnets + Direct Connect** — Public subnets expose database ra internet, vi phạm bảo mật.
- **C) Security group cho phép IP range qua internet** — Private subnets không có internet access; truy cập qua internet là bảo mật kém.
- **D) Public subnets + Client VPN** — Public subnets không an toàn cho database; Client VPN cho desktop users, không cho office connectivity.

---

### Câu 19: CloudFront cho dynamic content global

**Tình huống:** Video recommendation engine trên EC2 Auto Scaling + ALB tại một Region. Cần giải pháp cost-optimized để giảm latency cho users toàn cầu.

**Đáp án đúng: A) Thiết lập CloudFront distribution, cấu hình ALB hiện tại làm origin. Dùng dynamic cache settings.**

> **Lý do:** CloudFront là CDN toàn cầu giảm latency bằng cách cache và optimize requests tại edge locations. Dùng ALB hiện tại làm origin không cần thay đổi kiến trúc nhiều, cost-effective và tăng performance cho global users.

**Tại sao các đáp án khác sai:**
- **B) Global Accelerator** — Có giảm latency (đưa traffic vào mạng AWS sớm) nhưng **không cache** gì, lại tính phí cố định theo giờ cộng phí truyền dữ liệu riêng. Với app HTTP chỉ ở 1 region, CloudFront vừa giảm latency vừa rẻ hơn; GA mạnh khi cần static IP, UDP hoặc multi-region.
- **C) EC2 + ALB nhiều Regions + Route 53 latency routing** — Chi phí cao vì phải maintain resources ở nhiều Region.
- **D) Migrate lên S3 static hosting** — Recommendation engine phục vụ dynamic content, không phải static content.

---

### Câu 20: Route 53 latency routing cho e-learning platform

**Tình huống:** E-learning platform trên EC2, nhiều AZs và Regions. Muốn students được điều hướng đến Region có latency thấp nhất.

**Đáp án đúng: B) Route 53 latency routing policy + ALB internet-facing trong mỗi Region.**

> **Lý do:** Latency routing policy điều hướng users đến Region có **latency thực tế** thấp nhất (không phải địa lý gần nhất). ALB phân phối traffic đều trong mỗi Region. Đây là giải pháp tốt nhất cho yêu cầu performance.

**Tại sao các đáp án khác sai:**
- **A) Geolocation routing** — Route dựa trên vị trí địa lý, không phải latency. Region gần địa lý chưa chắc có latency thấp nhất.
- **C) Geoproximity routing + NLB** — Geoproximity cần điều chỉnh bias thủ công; NLB kém phù hợp cho HTTP so với ALB.
- **D) Weighted routing** — Phân chia traffic theo tỷ lệ, không đảm bảo routing đến Region tốt nhất.

---

### Câu 21: Chia sẻ service từ shared VPC, không cho consumer kết nối instance khác (multi-select)

**Tình huống:** Shared services VPC dùng chung cho nhiều AWS accounts. Cần chia sẻ application an toàn, consumers không được kết nối đến instances khác trong VPC.

**Đáp án đúng: A) Tạo Network Load Balancer (NLB); B) Dùng AWS PrivateLink để expose application như endpoint service.**

> **Lý do:** PrivateLink tạo interface endpoint trong VPC của consumer, chỉ expose endpoint service cụ thể mà không cho phép kết nối trực tiếp vào instances khác. NLB là bắt buộc để PrivateLink hoạt động trong VPC provider.

**Tại sao các đáp án khác sai:**
- **C) ClassicLink** — Deprecated (EC2-Classic không còn được hỗ trợ).
- **D) VPC peering** — Peering cho phép kết nối giữa toàn bộ VPCs, khó kiểm soát granular access; phức tạp về admin.
- **E) Security groups** — Có thể kết hợp với peering nhưng phức tạp để maintain khi resources thay đổi.

---

### Câu 22: Mã hóa Direct Connect connection

**Tình huống:** Tổ chức đã secure VPC, bỏ Internet Gateway, setup Direct Connect. Cần thêm encryption.

**Đáp án đúng: A) Setup Virtual Private Gateway (VPG).**

> **Lý do:** Direct Connect là đường truyền riêng nhưng **không mã hóa IPsec**. Cách chuẩn để mã hóa là tạo **Site-to-Site VPN chạy bên trên DX**, và đầu VPN phía AWS chính là **Virtual Private Gateway**. Đường hầm IPsec này mã hóa toàn bộ traffic đi qua DX. Ví von: DX là đường ống riêng, VPN là thùng khóa kín đặt trong ống.

**Tại sao các đáp án khác sai:**
- **B) Bật IPSec trực tiếp trên Direct Connect** — DX không có nút "bật IPsec"; IPsec chỉ có khi bạn dựng VPN đi trên DX. (Một số kết nối DX dedicated có hỗ trợ MACsec, nhưng đó là mã hóa tầng 2, không phải tùy chọn IPsec như đáp án nói.)
- **C) BGP với encryption** — BGP dùng cho routing, không phải encryption.
- **D) Direct Connect Gateway** — Dùng để kết nối nhiều Regions, không liên quan đến encryption.

---

## AWS Storage

### Điểm cần nhớ

> **Bức tranh chung:** AWS có 3 kiểu lưu trữ: **Block** (EBS: "ổ cứng" gắn vào một máy), **File** (EFS/FSx: "thư mục dùng chung", nhiều máy mount cùng lúc) và **Object** (S3: kho file truy cập qua API HTTP, rẻ, gần như vô hạn). Thêm hai nhóm phụ: **hybrid** (Storage Gateway: on-premises dùng storage cloud) và **di chuyển dữ liệu** (DataSync, Snowball). Mẹo đọc đề: nhìn **giao thức** (NFS, SMB, iSCSI, API) và **hệ điều hành** (Linux, Windows) là loại được nửa số đáp án.

#### Nhóm A: Chọn kiểu lưu trữ cơ bản

**Amazon S3 (object storage)**
- **Hiểu đơn giản:** kho chứa file (object) truy cập qua **REST API** (HTTP). Nhiều máy đọc/ghi cùng lúc thoải mái, dung lượng gần như vô hạn, rẻ nhất trong các lựa chọn.
- **Chọn khi đề có:** "standard API calls", "lưu lâu dài", "nhiều instance truy cập đồng thời", "rẻ nhất".
- **⚠️ Bẫy:** S3 **không** mount được như ổ NFS/SMB thông thường.

**Amazon EBS và instance store**
- **EBS:** ổ đĩa mạng gắn vào **một** EC2 (trừ tính năng Multi-Attach có giới hạn), dữ liệu còn khi tắt máy.
- **Instance store:** ổ gắn sẵn trên máy vật lý, rất nhanh nhưng **mất dữ liệu khi stop/terminate** → không dùng để lưu lâu dài.
- **Trần IOPS:** một volume **io1** tối đa **64,000 IOPS**. Cần hơn → gắn nhiều volume rồi **stripe bằng LVM (RAID 0)** để cộng dồn IOPS. (Ngày nay còn có io2 Block Express với trần IOPS cao hơn nhiều; đề cũ vẫn hỏi LVM.)
- **Ví von:** một làn đường có giới hạn xe; muốn nhiều xe hơn thì mở thêm làn chạy song song.

#### Nhóm B: File system dùng chung

**Amazon EFS**
- **Hiểu đơn giản:** "ổ mạng" dùng giao thức **NFS**, fully managed, tự phình to/thu nhỏ, nhiều EC2 ở nhiều AZ mount cùng lúc.
- **Cách dựng:** tạo file system → mỗi AZ một **mount target** → EC2 mount vào mount target trong AZ của nó.
- **⚠️ Bẫy:** **chỉ Linux**, Windows không mount được EFS.

**Amazon FSx for Windows File Server**
- **Hiểu đơn giản:** "file server Windows" do AWS quản lý, giao thức **SMB**, tích hợp **Active Directory**.
- **Mẹo hay bị hỏi:** Linux cũng mount được SMB bằng gói **cifs-utils** → một FSx for Windows dùng chung cho **cả Windows lẫn Linux**.
- **Chọn khi đề có:** "SMB", "Windows", "Active Directory", "thay file server Windows on-premises". Nhân viên làm từ xa vào được qua **Client VPN**.

**Amazon FSx for Lustre**
- **Hiểu đơn giản:** file system **siêu nhanh** cho HPC, machine learning, mô phỏng tài chính.
- **Điểm đặc biệt:** liên kết trực tiếp với **S3 bucket**: object trong S3 hiện ra như file, xử lý xong có thể ghi ngược về S3.
- **Chọn khi đề có:** "HPC", "high-performance", "dataset trên S3 cần truy cập như file". Client là **Linux**.

**Amazon FSx for NetApp ONTAP**
- **Hiểu đơn giản:** file system "đa năng": **NFS + SMB (+ iSCSI) trên cùng một dữ liệu**, có triển khai Multi-AZ.
- **Chọn khi đề có:** "multi-protocol", "cả Windows (SMB) lẫn Linux (NFS) dùng chung", "gộp file server", "đang dùng NetApp".
- **Mẹo phân biệt FSx:** Windows = SMB · Lustre = HPC + S3 · ONTAP = đa giao thức · OpenZFS = NFS (chuyển từ ZFS).

#### Nhóm C: Hybrid, di chuyển dữ liệu và data lake

**AWS Storage Gateway (4 loại)**
- **Hiểu đơn giản:** một máy ảo đặt ở on-premises, giả làm "ổ đĩa local" cho app nhưng dữ liệu thật nằm trên AWS. Có **cache local** nên dữ liệu hay dùng được đọc nhanh.
- **S3 File Gateway:** NFS/SMB ở local → lưu thành object trong S3. Hợp với "app on-premises ghi file NFS, cloud phân tích sau" hoặc "on-premises cần đọc nhanh dữ liệu đã lên S3".
- **FSx File Gateway:** SMB ở local → FSx for **Windows** (chỉ đi với Windows, không đi với Lustre).
- **Volume Gateway:** ổ **block qua iSCSI** (cached/stored mode), backup thành EBS snapshot. **Tape Gateway:** băng từ ảo cho phần mềm backup.
- **⚠️ Bẫy:** đề nói **NFS/SMB** → File Gateway; Volume/Tape Gateway không cung cấp NFS.

**AWS Snowball (Snow Family)**
- **Hiểu đơn giản:** AWS gửi thiết bị lưu trữ vật lý tới tận nơi, bạn chép dữ liệu vào rồi gửi trả, AWS nạp lên S3.
- **Khi nào dùng:** tự tính thời gian chuyển qua mạng. Vd 30 TB qua 12.5 Mbps ≈ 220 ngày → quá deadline → Snowball.
- **Mẹo nhớ:** "băng thông chậm/bị giới hạn + nhiều TB + deadline gần" → Snowball. DataSync, VPN, Storage Gateway đều phải đi qua đường mạng chậm đó.

**AWS Lake Formation**
- **Hiểu đơn giản:** dựng **data lake** trên S3 nhanh: có sẵn "blueprint" để kéo dữ liệu từ database (MySQL, PostgreSQL, SQL Server, Oracle... trên RDS hoặc EC2) vào S3, cả nạp toàn bộ lẫn nạp phần thay đổi, và quản lý quyền truy cập tập trung.
- **Chọn khi đề có:** "centralized data repository", "data lake", "gom dữ liệu từ RDS + S3 cho ML/analytics".

#### Nhóm D: S3 nâng cao: chi phí, bảo vệ, mã hóa

**S3 Lifecycle configuration**
- **Hiểu đơn giản:** luật tự động "dọn kho": object bao nhiêu ngày tuổi thì chuyển sang class rẻ hơn (Standard-IA, Glacier...) hoặc xóa. Cài một lần, chạy mãi, không phải viết code.
- **⚠️ Bẫy:** Trusted Advisor chỉ **gợi ý**, không tự chuyển. Viết Lambda tự quét thì làm được nhưng tốn công.

**S3 Requester Pays**
- **Hiểu đơn giản:** bật lên thì **người tải dữ liệu trả phí request + phí truyền dữ liệu**, chủ bucket chỉ trả phí lưu trữ. Người tải phải là AWS account đã xác thực.
- **Chọn khi đề có:** "partner/đối tác tải dữ liệu, chủ bucket muốn giảm chi phí data transfer".

**S3 Object Lock (WORM)**
- **Hiểu đơn giản:** "ghi một lần, không sửa không xóa" trong thời hạn lưu giữ (retention). Bucket phải bật versioning.
- **Compliance mode:** **không ai** (kể cả root user) xóa/sửa hay rút ngắn thời hạn được. **Governance mode:** user có quyền đặc biệt vẫn bỏ qua được.
- **Mẹo nhớ:** "regulatory / compliance / không ai xóa được" → **Compliance mode**.

**Mã hóa S3: 4 lựa chọn**
- **SSE-S3:** AWS lo hết key, đơn giản nhất. **SSE-KMS:** key nằm trong KMS, có audit và phân quyền trên key. **SSE-C:** bạn gửi key kèm mỗi request, S3 mã hóa rồi bỏ key. **Client-side:** bạn tự mã hóa **trước khi** upload, AWS không bao giờ thấy dữ liệu gốc.
- **S3 Bucket Key:** với SSE-KMS, S3 tạo một key tạm ở cấp bucket để sinh key cho từng object → **giảm mạnh số lần gọi KMS** → giảm chi phí, vẫn dùng KMS.
- **Chọn khi đề có:** "phải mã hóa **trước khi** lưu vào S3" → client-side encryption; "dùng SSE-KMS nhưng chi phí KMS cao" → Bucket Key.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Standard API, nhiều instance, rẻ nhất | S3 |
| NFS, nhiều EC2 Linux dùng chung | EFS |
| SMB, Windows (+ Linux qua cifs-utils) | FSx for Windows File Server |
| HPC, dataset trên S3 truy cập như file | FSx for Lustre |
| NFS + SMB trên cùng dữ liệu | FSx for NetApp ONTAP |
| On-prem ghi NFS, cloud phân tích / cache dữ liệu S3 ở local | S3 File Gateway |
| Nhiều TB, mạng chậm, deadline gần | Snowball |
| Data lake gom từ RDS + S3 cho ML | Lake Formation |
| Giảm chi phí S3 theo tuổi/kiểu truy cập | S3 Lifecycle |
| Đối tác tải dữ liệu, chủ bucket muốn bớt phí | Requester Pays |
| Không ai xóa/sửa được trong thời hạn | Object Lock compliance mode |
| SSE-KMS nhưng muốn giảm số lần gọi KMS | S3 Bucket Key |
| Mã hóa trước khi lưu vào S3 | Client-side encryption |
| Vượt 64,000 IOPS của một io1 volume | Nhiều io1 + LVM stripe |

---

### Câu 23: Lưu log files từ EC2 với concurrent access, cost-effective nhất

**Tình huống:** EC2 instances ghi log files dùng standard API calls. Cần lưu trữ lâu dài, truy cập đồng thời từ nhiều instances. Chi phí thấp nhất.

**Đáp án đúng: D) Amazon S3.**

> **Lý do:** S3 sử dụng REST API tương thích với "standard API calls". S3 là key-based object store massively scalable, hỗ trợ truy cập đồng thời từ nhiều instances, và rẻ hơn đáng kể so với EBS và EFS cho cùng dung lượng.

**Tại sao các đáp án khác sai:**
- **A) Amazon EBS** — EBS mount vào một instance (trừ multi-attach), không ideal cho concurrent access từ nhiều instances.
- **B) Amazon EFS** — Hỗ trợ concurrent access NFS nhưng đắt hơn S3.
- **C) EC2 instance store** — Ephemeral storage, data mất khi instance dừng, không phù hợp lưu trữ lâu dài.

---

### Câu 24: DataSync migrate data qua Direct Connect

*(Xem Câu 11 - AWS Networking & Content Delivery ở trên)*

---

### Câu 25: Shared file system NFS cho nhiều EC2 instances

**Tình huống:** Nhiều EC2 instances nhiều subnets cần truy cập đồng thời shared data store qua NFS protocol. Highly scalable và dễ implement.

**Đáp án đúng: D) Tạo Amazon EFS file system. Cấu hình mount target mỗi AZ. Gắn mỗi instance vào mount target phù hợp.**

> **Lý do:** EFS là NFS-based file system fully managed, có thể mount bởi nhiều instances đồng thời từ nhiều subnets/AZs. Tự động scale theo nhu cầu. Đây là giải pháp tự nhiên nhất cho yêu cầu này.

**Tại sao các đáp án khác sai:**
- **A) EC2 làm file server** — Không highly scalable, cần quản lý thêm instance, không dễ implement bằng EFS.
- **B) S3 bucket + Network ACL + NFS protocol** — S3 không hỗ trợ NFS; Network ACL không kiểm soát S3 access.
- **C) EBS + resource-based policy** — Không thể tạo resource-based policy trên EBS; EBS không shared đa instance.

---

### Câu 26: SMB file share cho remote workers và on-premises

**Tình huống:** Cần thay thế on-premises storage service. Nhân viên làm việc từ xa, hệ thống on-premises cũng cần truy cập.

**Đáp án đúng: B) Dùng Amazon FSx tạo SMB file share. Kết nối remote clients qua Client VPN.**

> **Lý do:** FSx for Windows File Server là SMB file system fully managed tích hợp Active Directory. Client VPN cho phép remote workers kết nối bảo mật. On-premises cũng có thể kết nối qua VPN.

**Tại sao các đáp án khác sai:**
- **A) Transfer Acceleration replicate lên S3** — Chỉ cải thiện tốc độ upload, không thay thế file system.
- **C) DataSync sync lên S3** — DataSync là công cụ **chuyển** dữ liệu theo từng đợt, không phải một file share để nhân viên mở/sửa file hằng ngày; S3 cũng không phải SMB file share.
- **D) Storage Gateway volume gateway** — Volume gateway cung cấp **ổ block qua iSCSI** cho server on-premises, không phải thư mục chia sẻ (SMB) mà nhân viên làm từ xa mở trực tiếp được; dữ liệu vẫn "neo" ở gateway on-premises.

---

### Câu 27: File system cho cả Windows và Linux instances đồng thời

**Tình huống:** EC2 Windows và Linux instances cần mount cùng file system để xử lý cùng files. Hiệu năng cao.

**Đáp án đúng: C) Amazon FSx for Windows File Server cho cả Windows và Linux instances.**

> **Lý do:** FSx for Windows File Server hỗ trợ SMB protocol. Linux instances có thể mount SMB/CIFS file system bằng cách cài package cifs-utils. Cả hai loại instance có thể dùng cùng một file system đồng thời.

**Tại sao các đáp án khác sai:**
- **A) FSx Windows cho Windows + EFS cho Linux** — Hai file system riêng biệt, không phải shared file system như yêu cầu.
- **B) EFS cho cả Windows và Linux** — EFS không hỗ trợ Windows instances (chỉ Linux/NFS).
- **D) FSx Windows + FSx Lustre** — Hai file system riêng biệt nên không phải "cùng một file system"; FSx for Lustre cũng chỉ mount được từ Linux, Windows không dùng được.

---

### Câu 28: On-premises storage NFS + analyze trên EC2

**Tình huống:** Application on-premises tạo data cần lưu vào file system NFS locally. Data sau đó được phân tích bởi EC2 instances trên AWS Cloud.

**Đáp án đúng: D) Dùng AWS Storage Gateway file gateway để cung cấp file system accessible locally, replicates lên cloud, sau đó analyze trên AWS Cloud.**

> **Lý do:** File gateway cung cấp NFS/SMB mount point locally với local cache. Data tự động replicated lên S3, nơi EC2 instances trên cloud có thể access để phân tích.

**Tại sao các đáp án khác sai:**
- **A) Tape gateway** — Không cung cấp NFS mount point; chỉ là backup solution.
- **B) Volume gateway stored mode** — Dùng block-based protocols (iSCSI), không phải NFS.
- **C) Volume gateway cached mode** — Tương tự, block-based không phải NFS.

---

### Câu 29: Giảm chi phí S3 nhanh nhất với ít overhead

**Tình huống:** S3 buckets chứa items có access patterns khác nhau. CFO muốn giảm S3 bill nhanh nhất, ít operational overhead nhất.

**Đáp án đúng: C) Transition objects sang storage class phù hợp bằng S3 Lifecycle configuration.**

> **Lý do:** Lifecycle configuration tự động chuyển objects sang storage class rẻ hơn (Standard-IA, Glacier...) dựa trên age hoặc rules. Đây là cách nhanh nhất và ít overhead nhất để tối ưu chi phí S3 với nhiều access patterns.

**Tại sao các đáp án khác sai:**
- **A) Trusted Advisor** — Trusted Advisor chỉ cung cấp recommendations, không tự động transition objects.
- **B) Lambda function scan và move** — Khả thi nhưng phức tạp và tốn công hơn Lifecycle configuration.
- **D) Đặt tất cả vào S3 Glacier Instant Retrieval** — Glacier IR rẻ khi lưu nhưng **tính phí mỗi GB lấy ra** và có thời gian lưu tối thiểu; các item được truy cập thường xuyên sẽ làm bill **tăng** chứ không giảm. Access pattern khác nhau thì cần mỗi nhóm một class phù hợp.

---

### Câu 30: Migrate 30TB trong 20 ngày với internet 25Mbps hạn chế

**Tình huống:** Cần migrate 30TB trong 20 ngày. Internet 25Mbps, chỉ dùng được 50% (12.5Mbps). Không đủ bandwidth.

**Đáp án đúng: C) Dùng AWS Snowball.**

> **Lý do:** 30TB qua 12.5Mbps mất ~200+ ngày - không thể đáp ứng deadline. Snowball là thiết bị vật lý được ship đến nơi, load data, ship về AWS để upload lên S3. Đây là lựa chọn duy nhất đáp ứng 20 ngày.

**Tại sao các đáp án khác sai:**
- **A) DataSync** — Dùng internet, không đáp ứng 20 ngày.
- **B) Storage Gateway** — Dùng internet, không đáp ứng 20 ngày.
- **D) Site-to-site VPN** — Dùng internet, không đáp ứng 20 ngày.

---

### Câu 31: FSx for Lustre tích hợp S3 cho HPC

**Tình huống:** Ứng dụng financial modelling cần high-performance file system. Dataset lưu trên S3, cần seamless integration để access objects như files.

**Đáp án đúng: B) Amazon FSx for Lustre.**

> **Lý do:** FSx for Lustre được tối ưu cho HPC, machine learning, financial modelling. Tích hợp native với S3, cho phép truy cập S3 objects như files trực tiếp trên FSx. Đây là tính năng độc đáo không có ở EFS hay EBS.

**Tại sao các đáp án khác sai:**
- **A) FSx for Windows File Server** — Tích hợp với Windows file shares, không tích hợp với S3.
- **C) EFS** — Không thể present S3 objects như files.
- **D) EBS** — Không thể present S3 objects như files.

---

### Câu 32: Centralized data repository cho Machine Learning từ RDS MySQL

**Tình huống:** Cần centralize Machine Learning operations. Data nằm trong S3 và RDS MySQL database. Cần service dễ retrieve data từ RDS để dùng cho ML.

**Đáp án đúng: B) AWS Lake Formation.**

> **Lý do:** Lake Formation giúp setup data lake trong vài ngày. Hỗ trợ import data từ MySQL, PostgreSQL, SQL Server, MariaDB, Oracle trên RDS hoặc EC2. Hỗ trợ cả bulk và incremental loading. Đây là service chuyên biệt cho centralized data repository cho ML.

**Tại sao các đáp án khác sai:**
- **A) Amazon S3** — Object storage, không phù hợp để trực tiếp retrieve data từ MySQL RDS.
- **C) QLDB** — Ledger database bất biến, không suitable cho ML data repository từ RDS.
- **D) Amazon Neptune** — Graph database, không suitable cho ML data repository từ RDS.

---

### Câu 33: S3 gateway endpoint - traffic không qua internet

*(Đã giải thích ở Câu 16 - AWS Networking & Content Delivery)*

---

### Câu 34: S3 Bucket Key để giảm chi phí KMS

**Tình huống:** Công ty dùng SSE-KMS cho S3. Muốn giảm chi phí liên quan encryption và số KMS calls, vẫn đáp ứng strict encryption requirements.

**Đáp án đúng: B) Bật S3 Bucket Key cho SSE-KMS để giảm số KMS requests.**

> **Lý do:** S3 Bucket Key cache encryption key ở bucket level, giảm đáng kể số lần gọi KMS API cho mỗi object. Vẫn dùng KMS (đáp ứng compliance), nhưng chi phí thấp hơn nhiều.

**Tại sao các đáp án khác sai:**
- **A) SSE-S3** — Không dùng KMS, vi phạm yêu cầu phải dùng KMS.
- **C) Client-side encryption với CMK** — Tăng complexity, không giảm KMS calls mà còn phức tạp hơn.
- **D) SSE-C** — Khách hàng tự quản lý keys, tăng overhead; không tối ưu KMS costs.

---

### Câu 35: On-premises simulation app với low-latency S3 data

**Tình huống:** Simulation app on-premises cần low-latency access đến data đã migrate lên S3. Cần giải pháp cost-effective, minimize costs.

**Đáp án đúng: A) Amazon S3 File Gateway cung cấp low-latency storage, cache data hay dùng locally.**

> **Lý do:** S3 File Gateway cache locally dữ liệu hay được truy cập, giảm latency cho app on-premises trong khi tận dụng chi phí lưu trữ S3. Seamless integration, không cần sửa application.

**Tại sao các đáp án khác sai:**
- **B) DataSync copy S3 về on-premises** — DataSync cho batch transfer, không phù hợp cho low-latency continuous access; thêm complexity và chi phí on-premises storage.
- **C) FSx for Lustre + FSx File Gateway** — FSx File Gateway chỉ đi với FSx for **Windows**, không ghép được với Lustre; thêm nữa phải trả tiền cho cả một file system Lustre trong khi dữ liệu đã nằm sẵn trên S3 → đắt và rườm rà.
- **D) Truy cập S3 trực tiếp qua API** — Không đáp ứng low-latency yêu cầu.

---

### Câu 36: EFS cho NFS-based application sau migration

**Tình huống:** Platform simulation analysis cần NFS. Legacy code không thể sửa đổi. Cần NFS solution trên AWS, highly available và scalable.

**Đáp án đúng: B) Amazon EFS cung cấp NFS-compatible shared file system.**

> **Lý do:** EFS là fully managed NFS service, highly available, và scalable. Ứng dụng không cần sửa đổi (vẫn dùng NFS). Seamless integration với AWS services.

**Tại sao các đáp án khác sai:**
- **A) Storage Gateway File Gateway** — Thường dùng để tích hợp on-premises với AWS, không lý tưởng cho ứng dụng đã migrate hoàn toàn lên AWS.
- **C) EBS + NFS software trên EC2** — Cần configuration và quản lý thủ công, không fully managed.
- **D) FSx for Windows File Server** — Dùng SMB protocol, không phải NFS.

---

### Câu 37: FSx for NetApp ONTAP cho cả SMB và NFS

**Tình huống:** Cần consolidate file servers với cả Windows SMB và Linux NFS. Cần multi-protocol, protocol sharing, redundancy AZ level.

**Đáp án đúng: A) Amazon FSx for NetApp ONTAP.**

> **Lý do:** FSx for NetApp ONTAP hỗ trợ đồng thời cả SMB và NFS (multi-protocol access) với protocol sharing. Cung cấp redundancy ở AZ level (triển khai Multi-AZ). Trong họ FSx, đây là loại duy nhất cho Windows (SMB) và Linux (NFS) truy cập **cùng một dữ liệu**.

**Tại sao các đáp án khác sai:**
- **B) FSx Windows + FSx OpenZFS** — Hai file systems riêng biệt, không phải protocol sharing.
- **C) S3 + S3 File Gateway** — Một gateway tạo được cả share NFS lẫn share SMB, nhưng không chia sẻ an toàn cùng dữ liệu giữa hai giao thức (không có khóa file chéo giao thức); gateway lại là một máy ảo đơn lẻ, dùng để cache cho on-premises, không cho redundancy cấp AZ.
- **D) Hai EC2 instances** — Không phải managed service, thiếu redundancy, overhead cao.

---

### Câu 38: S3 Object Lock cho data retention compliance

**Tình huống:** Cần bảo vệ sensitive documents trong S3 khỏi xóa/sửa đổi trong fixed period để đáp ứng regulatory compliance.

**Đáp án đúng: B) Bật S3 Object Lock trên objects và set compliance mode.**

> **Lý do:** Compliance mode trong S3 Object Lock đảm bảo không ai (kể cả root user) có thể xóa hoặc sửa objects trong retention period. Đây là cơ chế WORM (Write Once, Read Many) phù hợp nhất cho regulatory compliance.

**Tại sao các đáp án khác sai:**
- **A) Object Lock compliance mode trên bucket + WORM policy** — S3 không có thứ gọi là "WORM policy" riêng để gắn thêm: bản thân Object Lock đã là cơ chế WORM. Đáp án chứa một thành phần không tồn tại nên sai.
- **C) Versioning + lifecycle rules** — Versioning giữ lại bản cũ nhưng người có quyền vẫn xóa được các version; lifecycle rules dùng để chuyển/xóa object, không **cấm** xóa/sửa trong thời hạn.
- **D) AWS Backup** — AWS Backup bảo vệ **bản sao backup** (Vault Lock khóa backup), còn tài liệu gốc trong bucket vẫn bị xóa/sửa được. Yêu cầu là bảo vệ chính các document trong S3.

---

### Câu 39: LVM stripe nhiều EBS volumes để vượt giới hạn IOPS

**Tình huống:** Oracle database trên EC2 với io1 EBS volume 1TB/64,000 IOPS. Performance chậm hơn on-premises.

**Đáp án đúng: A) Thêm nhiều Provisioned IOPS SSD (io1) EBS volumes. Dùng OS commands tạo LVM stripe.**

> **Lý do:** 64,000 IOPS là maximum cho một io1 volume. Tạo striped volume bằng LVM từ nhiều io1 volumes cho phép aggregate performance, vượt qua giới hạn của một volume đơn lẻ.

**Tại sao các đáp án khác sai:**
- **B) Tăng IOPS vượt 64,000** — 64,000 là maximum cho io1, không thể tăng hơn.
- **C) Tăng size lên 2TB** — Với io1, IOPS được provision riêng; tăng dung lượng không tăng IOPS, và trần 64,000 IOPS của một volume vẫn giữ nguyên.
- **D) Đổi sang storage-optimized instance** — Loại instance này mạnh nhờ ổ instance store gắn sẵn (mất dữ liệu khi stop), còn volume EBS io1 thì vẫn bị trần 64,000 IOPS → không gỡ được nút thắt.

---

### Câu 40: S3 Requester Pays để giảm data transfer costs

**Tình huống:** Content provider có S3 bucket tại một Region. Partner ở Region khác truy xuất data. Content provider muốn giảm data transfer costs.

**Đáp án đúng: A) Bật Requester Pays feature trên S3 bucket của content provider.**

> **Lý do:** Requester Pays chuyển chi phí data transfer sang người gửi request (partner organization). Content provider không còn chịu chi phí data transfer khi partner truy xuất.

**Tại sao các đáp án khác sai:**
- **B) S3 Transfer Acceleration** — Cải thiện tốc độ transfer nhưng không giảm chi phí data transfer cho content provider.
- **C) S3 Cross-Region Replication** — Tạo thêm chi phí replication mà content provider phải trả.
- **D) S3 Standard-IA** — Tối ưu storage cost, không giải quyết data transfer costs.

---

### Câu 41: Client-side encryption với customer managed keys cho classified documents

**Tình huống:** Government agency lưu classified documents lên S3. Phải encrypt TRƯỚC KHI lưu vào S3 để đáp ứng strict data security regulations.

**Đáp án đúng: A) Encrypt bằng client-side encryption với customer managed keys rồi upload lên S3.**

> **Lý do:** Client-side encryption đảm bảo data được mã hóa trước khi rời client system - AWS không bao giờ thấy plaintext. Với customer managed keys, agency hoàn toàn kiểm soát key policies, rotation, và access. Đây là yêu cầu nghiêm ngặt nhất về bảo mật dữ liệu.

**Tại sao các đáp án khác sai:**
- **B) SSE-KMS với custom key policies** — AWS xử lý encryption sau khi data đến S3, không đáp ứng yêu cầu "encrypt before storing".
- **C) Client-side encryption với customer managed keys** — Lưu ý: nội dung option C trong bản ghi chép này trùng với A (nhiều khả năng bị chép thiếu chi tiết). Khi gặp ở đề thật, hãy tìm điểm khác: đáp án đúng phải vừa mã hóa **phía client, trước khi upload**, vừa dùng key mà **agency tự kiểm soát**; option nào mã hóa phía server hoặc dùng key do AWS quản lý là sai.
- **D) SSE-C** — Server-side encryption, không phải client-side; khách hàng phải cung cấp key cho mỗi S3 operation.

---

## AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** Câu database ở đề này chỉ xoay quanh 2 chủ đề: **Aurora** (đọc nhiều thì làm sao, region sập thì làm sao) và **cache in-memory** (Redis hay Memcached). Hai thuật ngữ DR cần thuộc: **RPO** = được phép mất tối đa bao nhiêu dữ liệu (tính bằng thời gian); **RTO** = được phép chết tối đa bao lâu trước khi chạy lại.

**Aurora Replica và reader endpoint**
- **Hiểu đơn giản:** Aurora tách "bộ não" (instance) khỏi "ổ đĩa" (storage chung, tự nhân bản qua 3 AZ). Aurora Replica đọc cùng storage đó, nên nó **vừa là bản đọc (read replica) vừa là standby** để failover.
- **Cách hoạt động:** cluster có **writer endpoint** (ghi) và **reader endpoint** (tự chia tải đọc cho các replica). Aurora "Multi-AZ" nghĩa là đã có sẵn replica ở AZ khác.
- **Chọn khi đề có:** "Aurora Multi-AZ chậm vì read nhiều, cần tách read/write" → **sửa app đọc từ Aurora Replica (reader endpoint)**, không cần tạo thêm gì.
- **⚠️ Bẫy:** Aurora không có tính năng "read-through caching" để bật.

**ElastiCache: Redis vs Memcached**
- **Hiểu đơn giản:** database nằm trong RAM, đọc/ghi cực nhanh (micro giây).
- **Redis:** có **replication**, Multi-AZ tự failover, lưu snapshot, kiểu dữ liệu phong phú (sorted set làm bảng xếp hạng game).
- **Memcached:** đơn giản, đa luồng, **không replication, không lưu bền** → chỉ để cache tạm.
- **Mẹo nhớ:** đề có "replication", "high availability", "persistence" → **Redis**. (ElastiCache bây giờ còn có Valkey, bản tương thích Redis.)

**Aurora Global Database**
- **Hiểu đơn giản:** một cluster chính ở region A, cluster phụ (chỉ đọc) ở region khác. Dữ liệu được copy ở **tầng storage**, độ trễ thường **dưới 1 giây** → RPO khoảng 1 giây; promote region phụ thường **dưới 1 phút** (RTO).
- **Failover:** AWS có sẵn thao tác failover/switchover managed; hoặc tự động hóa bằng **EventBridge + Lambda** gọi promote khi phát hiện sự cố.
- **Chọn khi đề có:** "cross-region DR", "RPO/RTO tính bằng phút hoặc giây", "Aurora".

**Aurora cross-region read replica (kiểu cũ)**
- Aurora MySQL replicate sang region khác bằng **binlog** (ở tầng database, không phải tầng storage) → độ trễ tăng khi tải ghi lớn; promote phải làm tay và mất vài phút.
- **⚠️ Bẫy:** RPO/RTO chặt + cần ít vận hành → Global Database thắng read replica.

**Aurora multi-master**
- Nhiều writer nhưng **chỉ trong một Region**, không cross-region; là tính năng cũ, không có trên các phiên bản Aurora MySQL hiện tại. Thấy "multi-master cross-Region" là loại.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Aurora Multi-AZ chậm vì read nhiều | App đọc từ Aurora Replica (reader endpoint) |
| In-memory + replication | ElastiCache for Redis |
| In-memory cache đơn giản, không cần bền | ElastiCache for Memcached |
| Aurora DR cross-region, RPO/RTO thấp | Aurora Global Database |
| Tự động promote khi region chính sập | Global Database + failover managed hoặc EventBridge + Lambda |

---

### Câu 42: Tách read/write traffic trong Aurora Multi-AZ

**Tình huống:** Aurora database Multi-AZ đang bị chậm do read requests cao. Cần tách read và write traffic.

**Đáp án đúng: B) Cập nhật application để đọc từ Aurora Replica.**

> **Lý do:** Trong Aurora Multi-AZ, Aurora Replica vừa là standby (high availability) vừa là read endpoint. Application chỉ cần cập nhật connection string: ghi vào **writer (cluster) endpoint**, đọc từ **reader endpoint** (trỏ tới các Aurora Replica) thay vì đọc từ primary.

**Tại sao các đáp án khác sai:**
- **A) Bật read through caching** — Không phải tính năng của Aurora.
- **C) Tạo read replica mới** — Aurora Replica đã tồn tại trong Multi-AZ deployment; không cần tạo thêm.
- **D) Tạo Aurora database thứ 2 như read replica** — Aurora Replica đã là standby và read target; không cần database thứ 2.

---

### Câu 43: In-memory database hỗ trợ data replication

**Tình huống:** Gaming company cần migrate từ on-premises database sang in-memory database trên AWS hỗ trợ data replication.

**Đáp án đúng: C) Amazon ElastiCache for Redis.**

> **Lý do:** Redis là in-memory database hỗ trợ data replication và clustering. Memcached là in-memory nhưng KHÔNG có data replication. RDS MySQL/PostgreSQL không phải in-memory databases.

**Tại sao các đáp án khác sai:**
- **A) RDS MySQL** — Không phải in-memory database.
- **B) RDS PostgreSQL** — Không phải in-memory database.
- **D) ElastiCache Memcached** — In-memory nhưng không hỗ trợ data replication hoặc high availability.

---

### Câu 44: Aurora Global Database cho DR cross-region (RTO 10 phút, RPO 5 phút)

**Tình huống:** Aurora MySQL 2TB tại us-east-1 cần DR sang us-west-2. RTO 10 phút, RPO 5 phút.

**Đáp án đúng: B) Tạo Aurora global database với primary tại us-east-1 và secondary tại us-west-2. Dùng EventBridge rule gọi Lambda function để promote khi phát hiện failure.**

> **Lý do:** Aurora Global Database cung cấp RPO ~1 giây và RTO < 1 phút - vượt xa yêu cầu. EventBridge + Lambda tự động hóa quá trình promotion khi failure được phát hiện.

**Tại sao các đáp án khác sai:**
- **A) Multi-Region Aurora MySQL cluster** — Không tồn tại. Aurora không hỗ trợ multi-Region cluster thông thường.
- **C) Cross-Region Aurora MySQL read replica + promote** — Kiểu replica này copy bằng binlog nên độ trễ có thể tăng mạnh khi tải ghi cao (rủi ro vượt RPO 5 phút), và promote mất vài phút, phải tự lo quy trình. Không có gì đảm bảo đạt RPO/RTO như Global Database (replicate ở tầng storage, trễ thường dưới 1 giây).
- **D) Aurora multi-master cross-Region** — Multi-master chỉ hoạt động trong một Region (và là tính năng cũ, không còn trên các phiên bản Aurora MySQL hiện tại), nên không có "multi-master cross-Region".

---

### Câu 45: Aurora Global Database cho payment processing (RPO < 5 phút, RTO 15 phút)

**Tình huống:** Aurora MySQL cluster tại ap-southeast-1 cần DR sang ap-northeast-1. RPO < 5 phút, RTO <= 15 phút. Minimize operational overhead.

**Đáp án đúng: A) Convert Aurora cluster thành Aurora global database. Cấu hình cross-Region replication và managed failover.**

> **Lý do:** Aurora global database có RPO dưới 5 giây và RTO dưới 1 phút - vượt xa yêu cầu. Managed failover giảm operational overhead, không cần can thiệp thủ công.

**Tại sao các đáp án khác sai:**
- **B) Aurora read replica + promote thủ công** — Manual intervention tăng RTO và operational overhead.
- **C) Tạo Aurora mới + DMS** — DMS không ideal cho high-throughput transactional DB; không có automated failover.
- **D) S3 CRR backup + restore** — Restore từ backup tạo downtime đáng kể, không đáp ứng RPO/RTO.

---

## AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** Câu compute hỏi 4 chuyện: (1) **tự co giãn** số máy thế nào (Auto Scaling policy), (2) **trả tiền kiểu nào** cho rẻ (On-Demand, Reserved, Spot), (3) **đặt load balancer nào** trước máy (ALB hay NLB), (4) **chạy container** ở đâu với ít việc vận hành nhất (Fargate, ECS Anywhere, App Runner...). Quy tắc chung: "least operational overhead" thường nghiêng về dịch vụ **serverless/managed**.

#### Nhóm A: Auto Scaling và chịu lỗi

**4 kiểu scaling policy của Auto Scaling group (ASG)**
- **Target tracking:** đặt mục tiêu (vd "CPU trung bình 60%"), ASG tự thêm/bớt máy để giữ quanh mức đó. **Ví von:** máy lạnh đặt 25°C, tự bật tắt để giữ nhiệt độ.
- **Step scaling:** "CPU vượt 70% thêm 1 máy, vượt 90% thêm 3 máy": mức thêm tùy alarm vượt ngưỡng bao xa.
- **Simple scaling:** vượt ngưỡng thì thêm/bớt một lượng cố định, rồi chờ hết cooldown mới xét tiếp.
- **Scheduled scaling:** theo lịch (vd 8h sáng thứ Hai tăng lên 10 máy).
- **Mẹo nhớ:** đề có "**duy trì** metric ở X%" → target tracking. Đề có "scale theo **số việc đang chờ**" → custom metric từ hàng đợi SQS (xem phần Application Integration).

**Kiến trúc chịu lỗi: nhiều AZ + ASG + load balancer**
- **Bastion host bền vững:** NLB (TCP port 22) → ASG có instance ở **nhiều AZ**; máy chết thì ASG tự thay.
- **App cũ không sửa được code:** tạo **AMI** (ảnh chụp toàn bộ server) → chạy ít nhất 2 EC2 ở **2 AZ** → ALB chia tải. Một AZ sập vẫn còn máy kia.
- **⚠️ Bẫy:** **cluster placement group** dồn máy vào **một AZ** để giảm latency (HPC), ngược với chịu lỗi. ASG và NLB đều chỉ trong **một Region**, không trải nhiều Region.

**ALB vs NLB**
- **ALB:** layer 7, hiểu **HTTP/HTTPS** (route theo path, host).
- **NLB:** layer 4, **TCP/UDP**, latency cực thấp, hợp game, real-time, giao thức không phải HTTP.
- **Mẹo nhớ:** "HTTP" → ALB; "TCP/UDP, real-time" → NLB.

#### Nhóm B: Chọn kiểu mua EC2

**On-Demand, Reserved, Spot**
- **Standard Reserved Instance (RI):** cam kết 1 hoặc 3 năm, giảm giá sâu nhất, không bị gián đoạn. **Convertible RI:** đổi được loại instance nhưng giảm ít hơn.
- **Scheduled RI:** RI cho khung giờ lặp lại (vd mỗi thứ Hai 8 tiếng). **Lưu ý:** AWS **đã ngừng bán Scheduled RI**; ngoài đời dùng On-Demand Capacity Reservation hoặc Savings Plans. Đề cũ vẫn có thể ra đáp án này.
- **Spot:** rẻ nhất (dùng máy thừa của AWS) nhưng **có thể bị thu hồi** chỉ với 2 phút báo trước → chỉ cho việc chịu được gián đoạn (batch, xử lý video...).
- **⚠️ Bẫy:** đề nói "**không được gián đoạn**" → loại mọi đáp án có Spot.

**AWS Batch + Spot**
- **Hiểu đơn giản:** "quản đốc" xếp hàng các job xử lý theo lô, tự bật/tắt máy (EC2, Spot, Fargate) để chạy, job lỗi thì chạy lại.
- **Chọn khi đề có:** "batch jobs", "xử lý video/render", "cost-effective", "peak periods".
- **⚠️ Bẫy:** Fargate có giới hạn ổ đĩa tạm (tối đa 200 GiB mỗi task) → xử lý file vài TB không hợp.

#### Nhóm C: Container

**Amazon ECS: 3 nơi chạy container**
- **EC2 launch type:** container chạy trên EC2 do **bạn** quản lý (patch, scale máy).
- **Fargate:** **serverless**, chỉ khai báo CPU/RAM cho container, AWS lo máy. Ít overhead nhất. **Không chạy được ở on-premises.**
- **ECS Anywhere (external launch type):** đăng ký server **on-premises** vào cluster ECS, quản lý chung một chỗ với container trên cloud.
- **Pattern hybrid:** cloud dùng Fargate + **ALB** cho HTTP; on-premises dùng ECS Anywhere.

**AWS App2Container vs AWS App Runner**
- **App2Container (A2C):** công cụ dòng lệnh **quét app đang chạy trên server** (Java, .NET), tự tạo Dockerfile, image và file deploy (CloudFormation) cho **ECS/EKS**. Đây là công cụ "đóng gói" app cũ thành container.
- **App Runner:** đưa source code hoặc image vào là có ngay web service HTTPS, tự scale theo **số request đồng thời**. Đơn giản nhất cho web app mới, nhưng **không** tự đóng gói app từ server cũ và **không deploy vào ECS/EKS**.
- **Mẹo nhớ:** "containerize app đang chạy + scale theo **CloudWatch metrics** + ít overhead" → **App2Container + ECS trên Fargate** (ECS Service Auto Scaling dùng CloudWatch metrics).

**CloudWatch Container Insights**
- **Hiểu đơn giản:** bật lên là tự thu thập metric (CPU, RAM...) và log của ECS/EKS, **gom sẵn theo cluster, namespace, service, pod** và có dashboard dựng sẵn.
- **⚠️ Bẫy:** chỉ cài CloudWatch agent thì phải tự gom và tự dựng dashboard; X-Ray là **tracing** request, không phải dashboard tài nguyên.

**Amazon QLDB (ledger database)**
- **Hiểu đơn giản:** "sổ cái kế toán điện tử": chỉ **ghi thêm** (append-only), không sửa/xóa lịch sử, mỗi thay đổi được móc nối bằng hash nên kiểm chứng được; có ACID và mã hóa at rest.
- **Chọn khi đề có:** "immutable", "ledger", "lịch sử thay đổi không chối cãi được" + "ACID".
- **Lưu ý:** AWS đã **ngừng hỗ trợ QLDB từ 31/07/2025** (khuyên chuyển sang Aurora PostgreSQL). Đề cũ vẫn dùng QLDB làm đáp án cho "immutable + ACID".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Duy trì CPU ở X% | Target tracking policy |
| Bastion/app chịu lỗi AZ | ASG nhiều AZ + NLB/ALB |
| App cũ không sửa code, cần HA | AMI + EC2 ở 2 AZ + ALB |
| TCP/UDP, real-time, game | NLB |
| Chạy liên tục, không gián đoạn | Standard RI |
| Batch, chịu gián đoạn, rẻ | AWS Batch + Spot |
| Container serverless, ít overhead | ECS on Fargate |
| Container ở cả on-prem và cloud | Fargate (cloud) + ECS Anywhere (on-prem) + ALB |
| Containerize app cũ, scale theo CloudWatch | App2Container + ECS on Fargate |
| Dashboard CPU/RAM theo namespace/pod EKS | CloudWatch Container Insights |
| Immutable + ACID | QLDB (đã ngừng hỗ trợ ngoài đời) |

---

### Câu 46: Target tracking scaling để duy trì CPU 60%

**Tình huống:** Application muốn duy trì CPU utilization EC2 ở mức 60%. Cần scaling configuration tối ưu performance.

**Đáp án đúng: D) Dùng target tracking policy để dynamically scale Auto Scaling group.**

> **Lý do:** Target tracking scaling tự động tạo và quản lý CloudWatch alarms để duy trì metric (CPU utilization) gần target value đã chọn (60%). Khi alarm báo metric lệch khỏi mục tiêu, Auto Scaling tự thêm hoặc bớt instance (CloudWatch chỉ đo và báo động, việc điều chỉnh capacity là do Auto Scaling).

**Tại sao các đáp án khác sai:**
- **A) Simple scaling** — Điều chỉnh đơn giản theo threshold, không maintain target value cụ thể.
- **B) Step scaling** — Điều chỉnh theo bước dựa trên mức độ alarm, không maintain target.
- **C) Scheduled scaling** — Theo lịch định sẵn, không dynamic theo actual usage.

---

### Câu 47: Resilient bastion host architecture

**Tình huống:** Staff từ home offices dùng bastion hosts để admin applications. Cần resilient architecture, minimal operational overhead.

**Đáp án đúng: A) NLB backed by Auto Scaling group với instances trong nhiều Availability Zones.**

> **Lý do:** NLB forward connections đến ASG có instances trải đều nhiều AZs - đảm bảo high availability trong một Region. ASG tự động thay thế failed instances.

**Tại sao các đáp án khác sai:**
- **B) NLB + Reserved Instances cluster placement group** — Cluster placement group pack instances trong một AZ để giảm latency HPC, không phù hợp cho resilience.
- **C) NLB + existing servers ở different AZs** — Không có ASG để maintain instances; không đảm bảo tự động recovery.
- **D) NLB + ASG instances nhiều Regions** — Không thể có instances ASG cross-Region; NLB không distribute cross-Region.

---

### Câu 48: Decouple microservices bằng SQS

**Tình huống:** Microservices trên EC2 sau API Gateway không được thiết kế để elastic scale khi có surge. Cần giải pháp xử lý tăng đột biến.

**Đáp án đúng: A) Tạo SQS queue để lưu incoming requests. Cấu hình microservices retrieve requests từ queue.**

> **Lý do:** SQS queue decouples requests từ microservices. Requests được buffer trong queue, microservices xử lý khi sẵn sàng - không bị overwhelmed. Đây là pattern cổ điển để xử lý spikes mà không cần elastic scale.

**Tại sao các đáp án khác sai:**
- **B) CloudWatch alarms notify operations staff** — Manual intervention, không giải quyết elastic scaling.
- **C) Spread nhiều AZs + Data Lifecycle Manager snapshots** — Không giải quyết elastic scale; DLM cho snapshots không liên quan.
- **D) ELB distribute traffic** — Load balancer chỉ **chia** request cho các máy đang có, không **giữ lại** request. Khi microservices không scale kịp, ELB vẫn đẩy hết request vào và chúng vẫn bị quá tải; cần một hàng đợi (SQS) làm "bể chứa" để xử lý dần.

---

### Câu 49: CloudWatch Container Insights cho EKS

**Tình huống:** EKS cluster chạy microservices. Cần collect, aggregate, summarize metrics và logs. Dashboard tập trung cho CPU/memory theo EKS namespaces, services, pods.

**Đáp án đúng: A) Cấu hình Amazon CloudWatch Container Insights trong EKS cluster. Xem metrics và logs trong CloudWatch console.**

> **Lý do:** Container Insights hỗ trợ EKS và cung cấp dashboards cho EKS Namespaces, EKS Services, EKS Pods - đúng với yêu cầu. Không cần migrate sang ECS.

**Tại sao các đáp án khác sai:**
- **B) Chỉ chạy CloudWatch agent** — Agent chỉ thu thập metric/log thô; muốn xem theo namespace, service, pod thì phải tự gom dữ liệu và tự dựng dashboard. Container Insights làm sẵn việc gom và có dashboard đúng các chiều đề yêu cầu.
- **C) Migrate sang ECS** — Không cần thiết; EKS đã được hỗ trợ Container Insights.
- **D) X-Ray + Elasticsearch** — X-Ray dùng cho tracing, không cung cấp centralized performance dashboard như yêu cầu.

---

### Câu 50: ECS Fargate + QLDB cho financial data immutable

**Tình huống:** Financial institution cần storage layer immutable, encrypt at rest, ACID properties. Compute layer container, ít operational overhead nhất.

**Đáp án đúng: D) ECS cluster trên AWS Fargate. Amazon QLDB cho storage layer.**

> **Lý do:** QLDB là ledger database immutable by default (append-only journal), cung cấp ACID, mã hóa at rest. Fargate là serverless container solution (ít overhead nhất). Kết hợp này đáp ứng đầy đủ yêu cầu. *(Lưu ý thực tế: AWS đã ngừng hỗ trợ QLDB từ 31/07/2025; trong đề thi cũ, "immutable + ACID" vẫn chọn QLDB.)*

**Tại sao các đáp án khác sai:**
- **A) EC2 Auto Scaling + S3** — EC2 không phải container; S3 không immutable by default, không có ACID.
- **B) ECS trên EC2 + DynamoDB** — ECS trên EC2 có overhead hơn Fargate; DynamoDB không immutable.
- **C) ECS Fargate + S3** — S3 không immutable by default và không có ACID properties.

---

### Câu 51: Reserved Instances + Scheduled Reserved Instances cho mixed schedule

**Tình huống:** EC2 instances cần chạy liên tục Thứ 3 đến Thứ 7, không được interruption. Thứ 2 chỉ cần 8 tiếng, cũng không tolerate interruption. Cost-effective nhất.

**Đáp án đúng: A) Standard Reserved Instances cho Thứ 3-7. Scheduled Reserved Instances cho 8 giờ Thứ 2.**

> **Lý do:** Standard RI tiết kiệm chi phí cho workloads chạy liên tục. Scheduled RI phù hợp cho workloads có lịch cố định định kỳ như Thứ 2 8 tiếng, đảm bảo không bị interrupt trong thời gian đó. *(Lưu ý thực tế: AWS đã ngừng bán Scheduled RI; ngoài đời dùng On-Demand Capacity Reservation hoặc Savings Plans. Trong đề này A vẫn là đáp án đúng vì là phương án duy nhất vừa rẻ vừa không bị gián đoạn.)*

**Tại sao các đáp án khác sai:**
- **B) Spot Instances cho Thứ 2** — Spot có thể bị terminated bất ngờ, không đáp ứng "không tolerate interruption".
- **C) Convertible RI + Spot** — Convertible RI ít tiết kiệm hơn Standard RI; Spot vẫn bị interrupt.
- **D) Standard RI + Convertible RI cho Thứ 2** — Convertible RI không tối ưu cho lịch cố định, kém hơn Scheduled RI.

---

### Câu 52: AWS Batch + Spot Instances cho video editing

**Tình huống:** Video editing jobs, mỗi video vài TB, xử lý 25 phút. Cần scale cho peak periods, cost-effective. Videos accessible tối thiểu 90 ngày.

**Đáp án đúng: C) AWS Batch orchestrate video editing jobs trên Spot Instances. ElastiCache for Redis cho metadata. S3 Intelligent-Tiering cho processed videos.**

> **Lý do:** AWS Batch được thiết kế cho batch processing workloads. Spot Instances giảm compute costs. S3 Intelligent-Tiering tự động optimize storage costs trong khi giữ data accessible (phù hợp 90 ngày).

**Tại sao các đáp án khác sai:**
- **A) ECS Fargate + DynamoDB + S3 Standard-IA** — Mỗi video vài TB, trong khi ổ tạm của một Fargate task tối đa 200 GiB; Fargate cũng đắt hơn Spot. Không có bộ xếp hàng/retry job như AWS Batch.
- **B) EC2 Auto Scaling + SQS + S3 Glacier Flexible Retrieval** — Glacier Flexible Retrieval dùng cho archival, không accessible nhanh trong 90 ngày; EC2 management overhead cao.
- **D) On-premises + Storage Gateway** — On-premises infrastructure phức tạp và không scalable.

---

### Câu 53: App2Container + ECS Fargate cho containerized app với minimal overhead

**Tình huống:** Spring Boot application trên Windows servers cần containerize và migrate lên AWS. Tự động scale theo CloudWatch metrics, minimal operational overhead.

**Đáp án đúng: A) Dùng AWS App2Container để containerize, deploy lên Amazon ECS trên AWS Fargate.**

> **Lý do:** Đề có 3 yêu cầu: (1) **đóng gói app đang chạy** thành container, (2) **scale theo CloudWatch metrics**, (3) ít vận hành nhất. **App2Container** là công cụ AWS làm đúng việc (1): quét app trên server, tự tạo Dockerfile, image và file deploy cho ECS. **ECS trên Fargate** không có server nào phải quản lý, và **ECS Service Auto Scaling** scale theo CloudWatch metrics (CPU, memory, custom metric) → đáp ứng (2) và (3).

**Tại sao các đáp án khác sai:**
- **B) App2Container + ECS trên EC2** — Đóng gói đúng, nhưng phải tự quản lý, patch và scale cụm EC2 → overhead cao hơn Fargate.
- **C) Dùng AWS App Runner để containerize và deploy/manage tự động** — App Runner không quét và đóng gói app từ server cũ, cũng không deploy vào ECS; nó tự scale theo **số request đồng thời**, không theo CloudWatch metrics như đề yêu cầu.
- **D) App Runner + EKS trên EC2** — App Runner không deploy vào EKS; EKS trên EC2 lại là lựa chọn nặng vận hành nhất (quản lý cả Kubernetes lẫn máy).

---

### Câu 54: ECS Anywhere cho hybrid environment (multi-select)

**Tình huống:** Cần chạy ECS containers trong hybrid environment (on-premises + AWS). Load balancer cho HTTP traffic ở AWS Cloud.

**Đáp án đúng: A) ECS cluster với Fargate launch type cho cloud containers; ECS Anywhere external launch type cho on-premises containers. B) Application Load Balancer cho cloud ECS services.**

> **Lý do:** ECS Anywhere cho phép on-premises servers join ECS cluster (external launch type). Fargate cho cloud containers (serverless). ALB là load balancer phù hợp cho HTTP traffic (Layer 7).

**Tại sao các đáp án khác sai:**
- **C) NLB** — NLB cho TCP/UDP, không phải HTTP (Layer 7).
- **D) Fargate cho on-premises** — Fargate không thể chạy trên on-premises environments.
- **E) EC2 launch type + ECS Anywhere với Fargate** — ECS Anywhere dùng external instances, không phải Fargate.

---

### Câu 55: Resilient EC2 với AMI cho legacy proprietary apps

**Tình huống:** Legacy apps trên VMs với proprietary software không thể modify. Cần highly available, survive AZ failure, minimize changes.

**Đáp án đúng: A) Tạo AMI cho mỗi app. Launch 2 EC2 instances mỗi app ở different AZs. ALB distribute traffic.**

> **Lý do:** AMI capture toàn bộ app state. EC2 ở 2 AZs đảm bảo survive AZ failure. ALB distribute traffic. Đây là lift-and-shift approach tối giản, không cần modify app.

**Tại sao các đáp án khác sai:**
- **B) AWS Backup + restore** — Backup không cung cấp real-time availability; restore mất thời gian, không HA.
- **C) AWS DRS + Auto Scaling** — DRS cho disaster recovery phức tạp, không cần thiết cho migration này.
- **D) Refactor sang ECS Fargate** — App không thể modify, không thể refactor thành microservices.

---

### Câu 56: NLB + Auto Scaling cho gaming platform TCP (multi-select)

**Tình huống:** Gaming platform trên EC2 nhiều AZs. TCP real-time communication. Cần highly available, auto-scale, cost-effective.

**Đáp án đúng: B) Configure Auto Scaling group để add/remove instances theo player traffic; D) Network Load Balancer trước EC2 instances để manage TCP traffic.**

> **Lý do:** ASG tự động scale in/out theo demand - cost-effective. NLB tối ưu cho TCP traffic với low latency, hỗ trợ nhiều AZs.

**Tại sao các đáp án khác sai:**
- **A) ALB cho TCP** — ALB cho HTTP/HTTPS (Layer 7), không tối ưu cho TCP; NLB phù hợp hơn.
- **C) ECS cluster thay EC2** — Thêm complexity không cần thiết; câu hỏi chỉ định dùng EC2.
- **E) Route 53 latency-based routing** — Không cung cấp auto-scaling hay load balancing; dùng để route cross-Region.

---

## AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** "Decouple" nghĩa là đặt một **trung gian** giữa bên gửi và bên xử lý, để bên này chậm hay sập thì bên kia không bị kéo theo. **SQS** là **hàng đợi** (bên xử lý tự đến lấy việc, việc nằm chờ được nhiều ngày); **SNS** là **loa phát thanh** (đẩy ngay tới mọi người đăng ký, không giữ lại để xử lý sau).

**SQS Standard vs SQS FIFO**
- **Standard:** throughput gần như không giới hạn, nhưng thứ tự chỉ là "cố gắng" (best-effort) và một message có thể được giao **hơn một lần**.
- **FIFO:** vào trước ra trước, **đúng thứ tự** và **không trùng lặp**; throughput có giới hạn thấp hơn Standard.
- **Chọn khi đề có:** "xử lý **theo đúng thứ tự** nhận được" → FIFO (+ Lambda xử lý).
- **⚠️ Bẫy:** SNS topic thường (Standard) **không** đảm bảo thứ tự; thêm SNS phía trước khi chỉ có 1 bên xử lý là thừa.

**Lưu message và dead-letter queue (DLQ)**
- SQS giữ message mặc định 4 ngày, **tối đa 14 ngày** → hợp với "xử lý có thể mất vài ngày".
- **DLQ:** một queue phụ. Message bị xử lý lỗi quá số lần cấu hình (maxReceiveCount) sẽ tự chuyển sang DLQ để xem lại, **không bị mất**.
- **Ví von:** DLQ giống "khay hồ sơ lỗi": giấy tờ xử lý mãi không xong thì để riêng ra, không vứt đi và không chặn hàng.
- **⚠️ Bẫy:** SNS không lưu message để xử lý sau; Kinesis không có DLQ dựng sẵn.

**Scale ASG theo độ dài hàng đợi**
- **Cách làm:** tạo **custom CloudWatch metric** từ số message đang chờ trong queue (thường chia cho số instance = "backlog mỗi instance"), rồi cho ASG scale theo metric đó.
- **Vì sao không dùng CPU:** CPU có thể thấp trong khi queue đang dồn hàng nghìn ảnh chờ xử lý; độ dài queue mới phản ánh đúng **lượng việc thật**.
- **Chọn khi đề có:** "scale theo số job/ảnh/request đang chờ".

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Xử lý đúng thứ tự, decouple | SQS FIFO + Lambda |
| Giữ request lỗi để xử lý lại, chờ vài ngày | SQS + dead-letter queue |
| ASG scale theo số việc đang chờ | SQS + custom CloudWatch metric (queue depth) |
| Gửi ngay một thông báo tới nhiều nơi | SNS |
| Microservices quá tải khi traffic tăng đột biến | Đặt SQS làm bộ đệm |

---

### Câu 57: SQS FIFO cho ordered processing

**Tình huống:** Application tạo data phải xử lý theo thứ tự nhận được. Cần decouple với minimal operational overhead.

**Đáp án đúng: C) Tạo SQS FIFO queue. Configure Lambda function để process messages từ queue.**

> **Lý do:** SQS FIFO queue đảm bảo thứ tự messages nghiêm ngặt (first-in, first-out). Lambda function có thể poll queue và xử lý messages theo đúng thứ tự.

**Tại sao các đáp án khác sai:**
- **A) SQS Standard queue** — Standard queue chỉ "best-effort ordering" không đảm bảo thứ tự.
- **B) SNS topic + Lambda subscriber** — SNS deliver ngay lập tức, không duy trì thứ tự cho sequential events.
- **D) SNS topic + SQS subscriber** — SNS topic thường và SQS queue thường đều không đảm bảo thứ tự, nên message có thể đến lệch thứ tự; muốn đúng thứ tự qua SNS thì phải dùng cả SNS FIFO lẫn SQS FIFO, tức thêm một thành phần thừa so với dùng thẳng SQS FIFO.

---

### Câu 58: SQS + dead-letter queue cho 10,000 requests/ngày

**Tình huống:** Application nhiều components cần decouple. 10,000 requests/ngày, xử lý có thể mất 2 ngày. Requests fail phải được giữ lại.

**Đáp án đúng: B) Decouple bằng SQS queue. Configure dead-letter queue cho requests thất bại.**

> **Lý do:** SQS Standard hỗ trợ 120,000 in-flight messages, lưu messages tới 14 ngày. Dead-letter queue tự động nhận messages fail sau số lần retry đã cấu hình - đảm bảo không mất requests.

**Tại sao các đáp án khác sai:**
- **A) SNS Topic** — SNS không lưu messages; chuyển ngay đến subscribers, không phù hợp cho queuing 2 ngày.
- **C) Kinesis data stream + KCL** — Ít hiệu quả hơn SQS, không có built-in dead-letter queue.
- **D) DynamoDB table + DynamoDB streams** — Không có cơ chế retain/retry cho failed requests.

---

### Câu 59: SQS + custom metric để scale ASG theo queue depth

**Tình huống:** Web app cho phép upload images. Processing layer sau ASG cần decouple từ frontend. ASG cần scale dynamically theo số images uploaded.

**Đáp án đúng: C) Tạo SQS queue và custom CloudWatch metric đo số messages trong queue. Configure ASG scale dựa trên số messages.**

> **Lý do:** SQS decouples frontend (upload) từ processing layer. Custom CloudWatch metric (queue depth) cho phép ASG scale chính xác theo demand thực tế - số images đang chờ xử lý.

**Tại sao các đáp án khác sai:**
- **A) SNS Topic để generate notifications** — SNS không lưu images, không phù hợp cho queuing processing jobs.
- **B) Target tracking policy giữ ASG ở 70% CPU** — Không scale theo số images; CPU có thể thấp dù queue đầy.
- **D) Scheduled policy** — Không dynamic; không phản ứng với actual upload patterns.

---

## AWS Security, Identity, & Compliance

### Điểm cần nhớ

> **Bức tranh chung:** Gần như mọi câu bảo mật ở đây xoay quanh **IAM**: đọc và viết policy cho đúng (least privilege), cấp quyền cho **người** (IAM Identity Center) và cấp quyền cho **ứng dụng** (IAM role, IRSA cho Kubernetes). Phần mã hóa S3 đã có ở mục AWS Storage.

#### Nhóm A: Đọc và viết IAM policy

**Least privilege**
- **Hiểu đơn giản:** chỉ cho **đúng những action cần** trên **đúng tài nguyên cần**, không hơn.
- **Cách viết:** liệt kê từng action (`dynamodb:PutItem`, `UpdateItem`, `DeleteItem`) + **ARN cụ thể** của tài nguyên (table Orders). Tránh `dynamodb:*` hoặc `table/*`.
- **⚠️ Bẫy:** thấy dấu `*` trong Action hoặc Resource ở đáp án → gần như chắc chắn không phải least privilege.

**Cách AWS xét một policy**
- Mặc định **từ chối tất cả** → có **Allow** khớp thì được phép → nhưng có **Deny** khớp thì **Deny luôn thắng**.
- **Condition** là "chỉ khi...": statement chỉ có hiệu lực khi điều kiện đúng.
- **`aws:SourceIp`** = IP của **người gọi API** (máy admin), **không phải** IP của instance bị tác động.
- **`StringNotEquals` với Region** trong một statement Deny = "nếu Region **không phải** us-east-1 thì cấm" → chỉ còn làm được ở us-east-1.
- **Mẹo nhớ:** đọc policy theo thứ tự: (1) có Deny nào khớp không? (2) nếu không, có Allow nào khớp và đủ điều kiện không?

#### Nhóm B: Cấp quyền cho người và cho ứng dụng

**IAM Identity Center + Active Directory**
- **Hiểu đơn giản:** một cổng đăng nhập chung. Nối với **Active Directory** có sẵn để dùng lại tài khoản và nhóm của công ty, rồi gán **permission set** (bộ quyền mẫu) cho từng nhóm.
- **Chọn khi đề có:** "centralized access", "nhiều team", "đã có AD", "least privilege + ít overhead".
- **⚠️ Bẫy:** **Cognito** là đăng nhập cho **khách hàng/người dùng cuối** của app, không phải cho nhân viên nội bộ. Tạo IAM user riêng cho từng người thì khó quản lý.

**IRSA (IAM Roles for Service Accounts) trên EKS**
- **Hiểu đơn giản:** cho **từng pod** (qua Kubernetes service account) một IAM role riêng, thay vì mọi pod dùng chung quyền của node.
- **Cách dựng (2 bước đề hay hỏi):** (1) tạo IAM role có đúng quyền cần, rồi **annotate** service account bằng ARN của role; (2) cấu hình **trust relationship** giữa role và **OIDC identity provider** của cluster EKS.
- **⚠️ Bẫy:** gắn policy vào **IAM role của worker node** = mọi pod trên node đều có quyền đó → vi phạm least privilege. (AWS còn có EKS Pod Identity là cách mới hơn, nhưng đề này yêu cầu IRSA.)

**Nhắc lại phần mã hóa (chi tiết ở mục Storage)**
- **S3 Bucket Key:** giảm số lần gọi KMS → giảm chi phí SSE-KMS.
- **Client-side encryption + key do mình quản lý:** dữ liệu được mã hóa **trước khi rời máy**, kiểm soát cao nhất.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Least privilege cho Lambda/role | Liệt kê đúng action + ARN cụ thể |
| Đọc policy có Allow + Deny + Condition | Deny thắng; `aws:SourceIp` = IP người gọi |
| Nhiều team, đã có AD, quản lý tập trung | IAM Identity Center + AD + permission sets |
| Pod EKS cần quyền AWS riêng, fine-grained | IRSA: annotate SA + OIDC trust |
| Giảm chi phí KMS | S3 Bucket Key |
| Mã hóa trước khi lên S3 | Client-side encryption |

---

### Câu 60: Least privilege IAM policy cho Lambda ghi DynamoDB

**Tình huống:** Lambda cần put, update, delete items trong DynamoDB table "Orders". Không cho phép actions khác.

**Đáp án đúng: A) Policy với Effect Allow, Action [dynamodb:PutItem, dynamodb:UpdateItem, dynamodb:DeleteItem], Resource = ARN cụ thể của table Orders.**

> **Lý do:** Chỉ định exact 3 actions cần thiết + exact ARN của table cụ thể. Không dùng wildcard cho action hay resource - đây là principle of least privilege.

**Tại sao các đáp án khác sai:**
- **B) Resource = arn:aws:dynamodb:...:table/*** — Wildcard resource cho phép truy cập MỌI table trong account.
- **C) Action = dynamodb:*** — Wildcard action cho phép MỌI DynamoDB operation.
- **D) Effect = Deny** — Deny mọi action, hoàn toàn ngược lại với yêu cầu.

---

### Câu 61: Phân tích IAM policy với Condition

**Tình huống:** Policy có 2 statements: (1) Allow ec2:TerminateInstances khi SourceIp trong 10.1.2.0/24; (2) Deny ec2:* khi Region NOT EQUALS us-east-1.

**Đáp án đúng: B) Administrators có thể terminate EC2 instance ở Region us-east-1 khi source IP của user là 10.1.2.28.**

> **Lý do:** Statement 1: Allow terminate chỉ khi requester IP trong 10.1.2.0/24 (bao gồm .28). Statement 2: Deny mọi EC2 action nếu region KHÔNG phải us-east-1. Kết hợp: chỉ có thể terminate ở us-east-1 từ IP trong dải 10.1.2.0/24.

**Tại sao các đáp án khác sai:**
- **A) Có thể terminate ở mọi Region trừ us-east-1** — Sai; Statement 1 chỉ allow, Statement 2 deny ngoài us-east-1.
- **C) Terminate instance có IP 10.1.2.5** — Sai; aws:SourceIp kiểm tra IP của **requester** (người gọi API), không phải IP của instance.
- **D) Không thể terminate ở us-east-1 khi IP là 10.1.2.28** — Sai; có thể terminate vì cả 2 conditions được thỏa mãn.

---

### Câu 62: S3 Bucket Key để giảm KMS costs

*(Đã giải thích ở AWS Storage - Câu 34)*

---

### Câu 63: IAM Identity Center cho healthcare startup

**Tình huống:** Healthcare startup cần secure access cho dev/test/ops teams đến RDS và S3. Compliance yêu cầu least privilege và centralized access control. Minimal operational overhead.

**Đáp án đúng: A) IAM Identity Center tích hợp với Active Directory. Tạo permission sets. Gán team members vào groups trong AD map sang Identity Center permission sets.**

> **Lý do:** IAM Identity Center centralized management, tích hợp AD sẵn có, permission sets enforce least privilege, dùng lại group structures hiện có. Đây là giải pháp ít overhead nhất cho centralized access management.

**Tại sao các đáp án khác sai:**
- **B) Cognito + custom Lambda** — Cognito cho end-user authentication, không cho internal team management; Lambda thêm complexity.
- **C) Separate IAM users** — Quản lý individual IAM users là administrative overhead lớn, không scalable.
- **D) Separate accounts + SCPs + cross-account roles** — Tạo separate accounts cho mỗi team thêm unnecessary complexity cho single-account use case.

---

### Câu 64: Client-side encryption cho classified documents

*(Đã giải thích ở AWS Storage - Câu 41)*

---

### Câu 65: IRSA cho EKS service accounts (multi-select)

**Tình huống:** EKS cluster chạy ML workloads. Kubernetes service accounts cần secure, fine-grained access đến AWS resources. Phải dùng IRSA.

**Đáp án đúng: B) Define IAM role với required permissions. Annotate Kubernetes service accounts với ARN của IAM role; C) Configure trust relationship giữa IAM roles và OIDC identity provider của EKS cluster.**

> **Lý do:** IRSA yêu cầu: (1) IAM role với permissions cần thiết, annotate service account với role ARN; (2) OIDC integration để EKS service accounts có thể assume IAM roles securely.

**Tại sao các đáp án khác sai:**
- **A) Attach policy vào worker node IAM role** — Cấp permissions cho MỌI pods trên nodes đó, vi phạm least privilege.
- **D) Pod security policies** — Quản lý pod-level security, không kiểm soát AWS resource access qua IAM.
- **E) Map tất cả service accounts vào một IAM role** — Không có granularity cần thiết.

---

## AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** **AWS DMS** (Database Migration Service) chép dữ liệu từ database nguồn sang database đích: chép toàn bộ một lần (full load), rồi tiếp tục chép **các thay đổi đang diễn ra** (CDC, ongoing replication) để hai bên luôn khớp. Câu hỏi chỉ là chọn **kiểu chạy DMS** nào.

**DMS provisioned (replication instance)**
- **Hiểu đơn giản:** bạn tự chọn kích cỡ một "máy chép dữ liệu" (replication instance). Capacity **cố định**: tải tăng vọt thì chậm, tải thấp thì vẫn trả tiền cả máy.
- **Multi-AZ:** có thêm máy dự phòng ở AZ khác → tăng **availability**, nhưng **không** tăng hay giảm capacity theo tải.

**DMS Serverless**
- **Hiểu đơn giản:** không chọn máy; DMS **tự cấp và tự co giãn capacity** theo lượng dữ liệu cần chép.
- **Ví von:** provisioned như thuê xe tải cố định một cỡ; serverless như gọi dịch vụ chở hàng, hàng nhiều thì họ tự điều thêm xe.
- **Chọn khi đề có:** "khối lượng thay đổi theo giờ / có spike", "dynamic capacity", "low overhead".
- **⚠️ Bẫy:** DMS không chạy trên EKS; tự dựng DMS trên Spot thì có thể bị ngắt giữa chừng và phải scale tay.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Replicate liên tục, tải thay đổi theo giờ, ít vận hành | DMS Serverless |
| Cần chịu lỗi AZ cho replication instance | DMS provisioned Multi-AZ |

---

### Câu 66: AWS DMS Serverless cho variable workload

**Tình huống:** Replicate ongoing changes từ SQL Server on-premises sang RDS SQL Server. Volume thay đổi theo giờ do activity spikes. Cần dynamic capacity, low overhead.

**Đáp án đúng: A) Configure AWS DMS Serverless để tự động scale capacity dựa trên workload demand.**

> **Lý do:** DMS Serverless tự động điều chỉnh capacity khi data volume thay đổi - phù hợp với periodic spikes. Không cần provisioning manual, giảm operational overhead.

**Tại sao các đáp án khác sai:**
- **B) DMS trên EKS cluster + autoscaler** — AWS DMS không hỗ trợ deploy trên EKS; thêm complexity không cần thiết.
- **C) EC2 Spot Instances cho DMS + manual scaling** — Spot có thể bị terminated, ảnh hưởng replication; manual scaling không phù hợp.
- **D) DMS provisioned Multi-AZ** — Multi-AZ tăng availability nhưng không auto-scale capacity.

---

## Bảng Tóm Tắt Nhanh

| Tình huống | Giải pháp đúng | Lý do chính |
|---|---|---|
| Log S3 object access + detect log modification | CloudTrail data events + log file validation | Data events theo dõi object-level ops |
| Centralized permissions tất cả tài khoản | SCP tại root OU (Organizations) | Guardrail cho toàn bộ org |
| Kết nối 2 VPC không qua internet | VPC Peering hoặc PrivateLink | Private routing, không cần internet |
| Block CIDR range | NACL inbound deny rule (số nhỏ) | Chỉ NACL có deny rules |
| Private subnet ra internet | NAT Gateway ở public subnet | Managed, HA, no overhead |
| Migrate data offline 30TB/20 ngày | AWS Snowball | Physical device, bypass bandwidth limit |
| In-memory DB với replication | ElastiCache Redis | Redis = replication; Memcached = không |
| Aurora read traffic cao | Đọc từ Aurora Replica | Replica đã có sẵn trong Multi-AZ |
| Aurora DR cross-region RTO/RPO thấp | Aurora Global Database | RPO ~1s, RTO <1 phút |
| SQS ordered processing | SQS FIFO queue | FIFO đảm bảo strict ordering |
| SQS fail retention | SQS + dead-letter queue | DLQ giữ messages fail tới 14 ngày |
| Scale ASG theo queue | SQS + custom CloudWatch metric | Queue depth = actual demand |
| Static IP, reduce latency globally | AWS Global Accelerator | Anycast static IP + AWS global network |
| HTTP global latency (single region) | CloudFront distribution + ALB origin | CDN cache + edge locations |
| Route đến Region có latency thấp nhất | Route 53 latency routing + ALB | Latency routing = actual performance |
| Shared service VPC giới hạn access | NLB + AWS PrivateLink | Chỉ expose endpoint, không kết nối instances khác |
| Mã hóa Direct Connect | Virtual Private Gateway (VPG) | VPN over DX = IPsec encryption |
| CloudFront + WAF cho mọi traffic | CloudFront + OAI + WAF | OAI ngăn bypass CloudFront |
| S3 traffic private không qua internet | Gateway VPC Endpoint | Free, private, không cần internet |
| Restrict API Gateway theo IP | API Gateway resource policy | Resource policies hỗ trợ IP conditions |
| NFS cho nhiều EC2 đồng thời | Amazon EFS | NFS fully managed, multi-instance |
| SMB cho Windows + Linux | FSx for Windows (cifs-utils trên Linux) | Linux mount SMB qua cifs-utils |
| NFS + SMB đồng thời (multi-protocol) | FSx for NetApp ONTAP | Duy nhất hỗ trợ cả hai protocol |
| HPC + S3 như files | FSx for Lustre | Native S3 integration |
| On-premises NFS + analyze trên Cloud | Storage Gateway File Gateway | NFS local + replicate lên S3 |
| Giảm chi phí S3 theo access pattern | S3 Lifecycle configuration | Tự động transition storage classes |
| S3 cost khi partner truy xuất | S3 Requester Pays | Chuyển chi phí sang người request |
| Immutability regulatory compliance | S3 Object Lock compliance mode | Không ai xóa/sửa trong retention period |
| Encrypt trước khi upload S3 | Client-side encryption + CMK | Data mã hóa trước khi rời client |
| Giảm KMS costs dùng SSE-KMS | S3 Bucket Key | Cache key ở bucket level, giảm API calls |
| IAM least privilege DynamoDB | Exact actions + exact resource ARN | Không dùng wildcard |
| Centralized access management teams | IAM Identity Center + AD | Permission sets, group mapping |
| IRSA cho EKS | IAM role annotation + OIDC trust | OIDC cho phép service accounts assume roles |
| Containerize app cũ, scale theo CloudWatch, minimal overhead | App2Container + ECS on Fargate | A2C đóng gói app; Fargate serverless; ECS scale theo CloudWatch metrics |
| Container hybrid environment | ECS Fargate (cloud) + ECS Anywhere (on-premises) | ECS Anywhere cho on-premises |
| Immutable + ACID + container | QLDB + ECS Fargate | QLDB = immutable ledger; Fargate = serverless |
| DMS auto-scale variable workload | AWS DMS Serverless | Dynamic capacity adjustment |
| EBS IOPS vượt 64,000 limit | Nhiều io1 volumes + LVM stripe | Aggregate performance qua striping |
| Batch processing cost-effective | AWS Batch + Spot Instances | Batch cho batch jobs, Spot giảm chi phí |
| RDS on-premises connectivity | Private subnets + Site-to-Site VPN | VPN encrypt traffic, DB không public |
