# AWS SAA - Đề 3: Study Guide theo Chủ Đề

---

## AWS Management & Governance

> **Điểm cần nhớ:**
> - CloudTrail ghi **data events** (hoạt động trên S3 objects) khác với **management events** (hoạt động quản lý tài khoản)
> - Log file validation trong CloudTrail giúp phát hiện sửa đổi trái phép trên file log
> - Service Control Policies (SCP) trong AWS Organizations kiểm soát quyền tập trung cho toàn bộ tài khoản
> - CloudFormation kết hợp scripts là cách tốt nhất để tự động tạo nhiều tài khoản thành viên
> - Systems Manager Maintenance Windows và Automation documents giúp quản lý patching có kiểm soát
> - SSM Session Manager + IAM Identity Center là giải pháp truy cập an toàn nhất cho EC2, không cần mở port SSH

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
- **A) AWS Organizations API** — Chỉ tạo tài khoản được, không cấu hình tài khoản hoặc tạo VPC/subnets.
- **C) AWS Management Console** — Không phải phương pháp tự động hóa.
- **D) AWS CLI** — Có thể làm được nhưng không bằng CloudFormation về khả năng tự động hóa và quản lý.

---

### Câu 4: Patching EC2 mà không gây gián đoạn traffic (multi-select)

**Tình huống:** Công ty dùng Systems Manager để patch EC2 instances đăng ký trong IP-type target group sau ALB. Yêu cầu tạm thời loại instance khỏi service trong khi patch.

**Đáp án đúng: B) Dùng Systems Manager Maintenance Windows để lên lịch patching và tự động deregister instance khỏi ALB; C) Dùng AWSEC2-PatchLoadBalancerInstance Automation document.**

> **Lý do:** Maintenance Windows phối hợp quá trình patching có kiểm soát. Automation document `AWSEC2-PatchLoadBalancerInstance` tự động deregister instance từ ALB, áp dụng patch, rồi re-register - loại bỏ lỗi thủ công và đảm bảo không gián đoạn traffic.

**Tại sao các đáp án khác sai:**
- **A) Đổi target type từ IP sang instance** — Không giải quyết nguyên nhân gốc rễ; patching vẫn cần quản lý deregister/register.
- **D) Dùng ALB health checks + Run Command thủ công** — Không hiệu quả và dễ xảy ra lỗi thủ công.
- **E) State Manager** — Không được thiết kế để xử lý deregister/register động với load balancer.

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

> **Điểm cần nhớ:**
> - VPC Peering và AWS PrivateLink là hai cách kết nối VPC giữa các tài khoản mà không qua internet
> - Network ACL hỗ trợ **deny rules** theo số thứ tự; Security Groups chỉ có allow rules
> - NAT Gateway đặt ở public subnet, route table private subnet trỏ vào NAT Gateway
> - AWS Global Accelerator cung cấp static IP anycast, tối ưu performance với UDP/TCP
> - Route 53 health checks kết hợp failover routing để tự động chuyển DNS khi primary fail
> - CloudFront + OAI (Origin Access Identity) đảm bảo tất cả traffic đi qua CloudFront trước khi đến S3
> - VPC Gateway Endpoint cho S3/DynamoDB: miễn phí, traffic không qua internet
> - AWS PrivateLink + NLB: chia sẻ service giữa nhiều VPC mà consumer không thể kết nối instance khác
> - Route 53 latency routing: điều hướng theo độ trễ thực tế, tốt hơn geolocation cho performance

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
- **B) Global Accelerator** — Tốt cho static/dynamic content nhưng tốn kém hơn; phù hợp hơn cho multi-Region deployments.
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

> **Lý do:** Kết hợp VPG (AWS VPN) với Direct Connect tạo IPsec-encrypted private connection. VPN trên Direct Connect mã hóa toàn bộ traffic qua DX link.

**Tại sao các đáp án khác sai:**
- **B) Bật IPSec trực tiếp trên Direct Connect** — Không có tùy chọn này; DX không tự mã hóa.
- **C) BGP với encryption** — BGP dùng cho routing, không phải encryption.
- **D) Direct Connect Gateway** — Dùng để kết nối nhiều Regions, không liên quan đến encryption.

---

## AWS Storage

> **Điểm cần nhớ:**
> - S3 dùng REST API nên phù hợp với "standard API calls"; cost-effective nhất cho concurrent access
> - EFS: NFS protocol, đa instance đồng thời, highly scalable, Linux only
> - FSx for Windows: SMB protocol, cả Windows lẫn Linux (qua cifs-utils package)
> - FSx for Lustre: HPC, tích hợp native với S3, truy cập S3 objects như files
> - FSx for NetApp ONTAP: hỗ trợ cả NFS và SMB đồng thời (multi-protocol)
> - Storage Gateway File Gateway: NFS/SMB locally, replicates to S3; có local cache
> - S3 Lifecycle configuration: tự động transition objects sang storage class phù hợp
> - AWS Snowball: physical device, dùng khi bandwidth internet quá chậm
> - S3 Object Lock compliance mode: không ai (kể cả root) có thể xóa/sửa trong retention period
> - S3 Bucket Key: giảm số KMS calls, giảm chi phí encryption
> - S3 Requester Pays: chuyển chi phí data transfer sang người truy xuất
> - EBS LVM striping: kết hợp nhiều io1 volumes để vượt giới hạn 64,000 IOPS của một volume

---

### Câu 1: Lưu log files từ EC2 với concurrent access, cost-effective nhất

**Tình huống:** EC2 instances ghi log files dùng standard API calls. Cần lưu trữ lâu dài, truy cập đồng thời từ nhiều instances. Chi phí thấp nhất.

**Đáp án đúng: D) Amazon S3.**

> **Lý do:** S3 sử dụng REST API tương thích với "standard API calls". S3 là key-based object store massively scalable, hỗ trợ truy cập đồng thời từ nhiều instances, và rẻ hơn đáng kể so với EBS và EFS cho cùng dung lượng.

**Tại sao các đáp án khác sai:**
- **A) Amazon EBS** — EBS mount vào một instance (trừ multi-attach), không ideal cho concurrent access từ nhiều instances.
- **B) Amazon EFS** — Hỗ trợ concurrent access NFS nhưng đắt hơn S3.
- **C) EC2 instance store** — Ephemeral storage, data mất khi instance dừng, không phù hợp lưu trữ lâu dài.

---

### Câu 2: DataSync migrate data qua Direct Connect

*(Xem Câu 11 - AWS Networking & Content Delivery ở trên)*

---

### Câu 3: Shared file system NFS cho nhiều EC2 instances

**Tình huống:** Nhiều EC2 instances nhiều subnets cần truy cập đồng thời shared data store qua NFS protocol. Highly scalable và dễ implement.

**Đáp án đúng: D) Tạo Amazon EFS file system. Cấu hình mount target mỗi AZ. Gắn mỗi instance vào mount target phù hợp.**

> **Lý do:** EFS là NFS-based file system fully managed, có thể mount bởi nhiều instances đồng thời từ nhiều subnets/AZs. Tự động scale theo nhu cầu. Đây là giải pháp tự nhiên nhất cho yêu cầu này.

**Tại sao các đáp án khác sai:**
- **A) EC2 làm file server** — Không highly scalable, cần quản lý thêm instance, không dễ implement bằng EFS.
- **B) S3 bucket + Network ACL + NFS protocol** — S3 không hỗ trợ NFS; Network ACL không kiểm soát S3 access.
- **C) EBS + resource-based policy** — Không thể tạo resource-based policy trên EBS; EBS không shared đa instance.

---

### Câu 4: SMB file share cho remote workers và on-premises

**Tình huống:** Cần thay thế on-premises storage service. Nhân viên làm việc từ xa, hệ thống on-premises cũng cần truy cập.

**Đáp án đúng: B) Dùng Amazon FSx tạo SMB file share. Kết nối remote clients qua Client VPN.**

> **Lý do:** FSx for Windows File Server là SMB file system fully managed tích hợp Active Directory. Client VPN cho phép remote workers kết nối bảo mật. On-premises cũng có thể kết nối qua VPN.

**Tại sao các đáp án khác sai:**
- **A) Transfer Acceleration replicate lên S3** — Chỉ cải thiện tốc độ upload, không thay thế file system.
- **C) DataSync sync lên S3** — DataSync một chiều, không phải replacement cho file system.
- **D) Storage Gateway volume gateway** — Volume gateway dùng iSCSI (block-based), không hoạt động qua khoảng cách xa.

---

### Câu 5: File system cho cả Windows và Linux instances đồng thời

**Tình huống:** EC2 Windows và Linux instances cần mount cùng file system để xử lý cùng files. Hiệu năng cao.

**Đáp án đúng: C) Amazon FSx for Windows File Server cho cả Windows và Linux instances.**

> **Lý do:** FSx for Windows File Server hỗ trợ SMB protocol. Linux instances có thể mount SMB/CIFS file system bằng cách cài package cifs-utils. Cả hai loại instance có thể dùng cùng một file system đồng thời.

**Tại sao các đáp án khác sai:**
- **A) FSx Windows cho Windows + EFS cho Linux** — Hai file system riêng biệt, không phải shared file system như yêu cầu.
- **B) EFS cho cả Windows và Linux** — EFS không hỗ trợ Windows instances (chỉ Linux/NFS).
- **D) FSx Windows + FSx Lustre** — Hai file system riêng biệt; FSx Windows không dùng S3 buckets.

---

### Câu 6: On-premises storage NFS + analyze trên EC2

**Tình huống:** Application on-premises tạo data cần lưu vào file system NFS locally. Data sau đó được phân tích bởi EC2 instances trên AWS Cloud.

**Đáp án đúng: D) Dùng AWS Storage Gateway file gateway để cung cấp file system accessible locally, replicates lên cloud, sau đó analyze trên AWS Cloud.**

> **Lý do:** File gateway cung cấp NFS/SMB mount point locally với local cache. Data tự động replicated lên S3, nơi EC2 instances trên cloud có thể access để phân tích.

**Tại sao các đáp án khác sai:**
- **A) Tape gateway** — Không cung cấp NFS mount point; chỉ là backup solution.
- **B) Volume gateway stored mode** — Dùng block-based protocols (iSCSI), không phải NFS.
- **C) Volume gateway cached mode** — Tương tự, block-based không phải NFS.

---

### Câu 7: Giảm chi phí S3 nhanh nhất với ít overhead

**Tình huống:** S3 buckets chứa items có access patterns khác nhau. CFO muốn giảm S3 bill nhanh nhất, ít operational overhead nhất.

**Đáp án đúng: C) Transition objects sang storage class phù hợp bằng S3 Lifecycle configuration.**

> **Lý do:** Lifecycle configuration tự động chuyển objects sang storage class rẻ hơn (Standard-IA, Glacier...) dựa trên age hoặc rules. Đây là cách nhanh nhất và ít overhead nhất để tối ưu chi phí S3 với nhiều access patterns.

**Tại sao các đáp án khác sai:**
- **A) Trusted Advisor** — Trusted Advisor chỉ cung cấp recommendations, không tự động transition objects.
- **B) Lambda function scan và move** — Khả thi nhưng phức tạp và tốn công hơn Lifecycle configuration.
- **D) Đặt tất cả vào S3 Glacier Instant Retrieval** — Không phù hợp vì items có access patterns khác nhau; Glacier không phù hợp tất cả.

---

### Câu 8: Migrate 30TB trong 20 ngày với internet 25Mbps hạn chế

**Tình huống:** Cần migrate 30TB trong 20 ngày. Internet 25Mbps, chỉ dùng được 50% (12.5Mbps). Không đủ bandwidth.

**Đáp án đúng: C) Dùng AWS Snowball.**

> **Lý do:** 30TB qua 12.5Mbps mất ~200+ ngày - không thể đáp ứng deadline. Snowball là thiết bị vật lý được ship đến nơi, load data, ship về AWS để upload lên S3. Đây là lựa chọn duy nhất đáp ứng 20 ngày.

**Tại sao các đáp án khác sai:**
- **A) DataSync** — Dùng internet, không đáp ứng 20 ngày.
- **B) Storage Gateway** — Dùng internet, không đáp ứng 20 ngày.
- **D) Site-to-site VPN** — Dùng internet, không đáp ứng 20 ngày.

---

### Câu 9: FSx for Lustre tích hợp S3 cho HPC

**Tình huống:** Ứng dụng financial modelling cần high-performance file system. Dataset lưu trên S3, cần seamless integration để access objects như files.

**Đáp án đúng: B) Amazon FSx for Lustre.**

> **Lý do:** FSx for Lustre được tối ưu cho HPC, machine learning, financial modelling. Tích hợp native với S3, cho phép truy cập S3 objects như files trực tiếp trên FSx. Đây là tính năng độc đáo không có ở EFS hay EBS.

**Tại sao các đáp án khác sai:**
- **A) FSx for Windows File Server** — Tích hợp với Windows file shares, không tích hợp với S3.
- **C) EFS** — Không thể present S3 objects như files.
- **D) EBS** — Không thể present S3 objects như files.

---

### Câu 10: Centralized data repository cho Machine Learning từ RDS MySQL

**Tình huống:** Cần centralize Machine Learning operations. Data nằm trong S3 và RDS MySQL database. Cần service dễ retrieve data từ RDS để dùng cho ML.

**Đáp án đúng: B) AWS Lake Formation.**

> **Lý do:** Lake Formation giúp setup data lake trong vài ngày. Hỗ trợ import data từ MySQL, PostgreSQL, SQL Server, MariaDB, Oracle trên RDS hoặc EC2. Hỗ trợ cả bulk và incremental loading. Đây là service chuyên biệt cho centralized data repository cho ML.

**Tại sao các đáp án khác sai:**
- **A) Amazon S3** — Object storage, không phù hợp để trực tiếp retrieve data từ MySQL RDS.
- **C) QLDB** — Ledger database bất biến, không suitable cho ML data repository từ RDS.
- **D) Amazon Neptune** — Graph database, không suitable cho ML data repository từ RDS.

---

### Câu 11: S3 gateway endpoint - traffic không qua internet

*(Đã giải thích ở Câu 16 - AWS Networking & Content Delivery)*

---

### Câu 12: S3 Bucket Key để giảm chi phí KMS

**Tình huống:** Công ty dùng SSE-KMS cho S3. Muốn giảm chi phí liên quan encryption và số KMS calls, vẫn đáp ứng strict encryption requirements.

**Đáp án đúng: B) Bật S3 Bucket Key cho SSE-KMS để giảm số KMS requests.**

> **Lý do:** S3 Bucket Key cache encryption key ở bucket level, giảm đáng kể số lần gọi KMS API cho mỗi object. Vẫn dùng KMS (đáp ứng compliance), nhưng chi phí thấp hơn nhiều.

**Tại sao các đáp án khác sai:**
- **A) SSE-S3** — Không dùng KMS, vi phạm yêu cầu phải dùng KMS.
- **C) Client-side encryption với CMK** — Tăng complexity, không giảm KMS calls mà còn phức tạp hơn.
- **D) SSE-C** — Khách hàng tự quản lý keys, tăng overhead; không tối ưu KMS costs.

---

### Câu 13: On-premises simulation app với low-latency S3 data

**Tình huống:** Simulation app on-premises cần low-latency access đến data đã migrate lên S3. Cần giải pháp cost-effective, minimize costs.

**Đáp án đúng: A) Amazon S3 File Gateway cung cấp low-latency storage, cache data hay dùng locally.**

> **Lý do:** S3 File Gateway cache locally dữ liệu hay được truy cập, giảm latency cho app on-premises trong khi tận dụng chi phí lưu trữ S3. Seamless integration, không cần sửa application.

**Tại sao các đáp án khác sai:**
- **B) DataSync copy S3 về on-premises** — DataSync cho batch transfer, không phù hợp cho low-latency continuous access; thêm complexity và chi phí on-premises storage.
- **C) FSx for Lustre + FSx File Gateway** — Đắt hơn cần thiết, thêm complexity.
- **D) Truy cập S3 trực tiếp qua API** — Không đáp ứng low-latency yêu cầu.

---

### Câu 14: EFS cho NFS-based application sau migration

**Tình huống:** Platform simulation analysis cần NFS. Legacy code không thể sửa đổi. Cần NFS solution trên AWS, highly available và scalable.

**Đáp án đúng: B) Amazon EFS cung cấp NFS-compatible shared file system.**

> **Lý do:** EFS là fully managed NFS service, highly available, và scalable. Ứng dụng không cần sửa đổi (vẫn dùng NFS). Seamless integration với AWS services.

**Tại sao các đáp án khác sai:**
- **A) Storage Gateway File Gateway** — Thường dùng để tích hợp on-premises với AWS, không lý tưởng cho ứng dụng đã migrate hoàn toàn lên AWS.
- **C) EBS + NFS software trên EC2** — Cần configuration và quản lý thủ công, không fully managed.
- **D) FSx for Windows File Server** — Dùng SMB protocol, không phải NFS.

---

### Câu 15: FSx for NetApp ONTAP cho cả SMB và NFS

**Tình huống:** Cần consolidate file servers với cả Windows SMB và Linux NFS. Cần multi-protocol, protocol sharing, redundancy AZ level.

**Đáp án đúng: A) Amazon FSx for NetApp ONTAP.**

> **Lý do:** FSx for NetApp ONTAP hỗ trợ đồng thời cả SMB và NFS (multi-protocol access) với protocol sharing. Cung cấp redundancy ở AZ level. Đây là dịch vụ duy nhất trên AWS hỗ trợ cả hai protocol đồng thời trên cùng file system.

**Tại sao các đáp án khác sai:**
- **B) FSx Windows + FSx OpenZFS** — Hai file systems riêng biệt, không phải protocol sharing.
- **C) S3 + S3 File Gateway** — File Gateway không hỗ trợ SMB và NFS đồng thời.
- **D) Hai EC2 instances** — Không phải managed service, thiếu redundancy, overhead cao.

---

### Câu 16: S3 Object Lock cho data retention compliance

**Tình huống:** Cần bảo vệ sensitive documents trong S3 khỏi xóa/sửa đổi trong fixed period để đáp ứng regulatory compliance.

**Đáp án đúng: B) Bật S3 Object Lock trên objects và set compliance mode.**

> **Lý do:** Compliance mode trong S3 Object Lock đảm bảo không ai (kể cả root user) có thể xóa hoặc sửa objects trong retention period. Đây là cơ chế WORM (Write Once, Read Many) phù hợp nhất cho regulatory compliance.

**Tại sao các đáp án khác sai:**
- **A) Object Lock compliance mode trên bucket + WORM policy** — Object Lock áp dụng cho objects cụ thể, không phải bucket; không có cấu hình WORM riêng.
- **C) Versioning + lifecycle rules** — Lifecycle rules để xóa versions, không bảo vệ khỏi deletion/modification trong retention period.
- **D) AWS Backup** — AWS Backup không tích hợp trực tiếp với S3 Object Lock cho compliance immutability.

---

### Câu 17: LVM stripe nhiều EBS volumes để vượt giới hạn IOPS

**Tình huống:** Oracle database trên EC2 với io1 EBS volume 1TB/64,000 IOPS. Performance chậm hơn on-premises.

**Đáp án đúng: A) Thêm nhiều Provisioned IOPS SSD (io1) EBS volumes. Dùng OS commands tạo LVM stripe.**

> **Lý do:** 64,000 IOPS là maximum cho một io1 volume. Tạo striped volume bằng LVM từ nhiều io1 volumes cho phép aggregate performance, vượt qua giới hạn của một volume đơn lẻ.

**Tại sao các đáp án khác sai:**
- **B) Tăng IOPS vượt 64,000** — 64,000 là maximum cho io1, không thể tăng hơn.
- **C) Tăng size lên 2TB** — Kích thước volume không ảnh hưởng IOPS nếu IOPS đã được cấu hình.
- **D) Đổi sang storage-optimized instance** — Không giải quyết bottleneck ở EBS level.

---

### Câu 18: S3 Requester Pays để giảm data transfer costs

**Tình huống:** Content provider có S3 bucket tại một Region. Partner ở Region khác truy xuất data. Content provider muốn giảm data transfer costs.

**Đáp án đúng: A) Bật Requester Pays feature trên S3 bucket của content provider.**

> **Lý do:** Requester Pays chuyển chi phí data transfer sang người gửi request (partner organization). Content provider không còn chịu chi phí data transfer khi partner truy xuất.

**Tại sao các đáp án khác sai:**
- **B) S3 Transfer Acceleration** — Cải thiện tốc độ transfer nhưng không giảm chi phí data transfer cho content provider.
- **C) S3 Cross-Region Replication** — Tạo thêm chi phí replication mà content provider phải trả.
- **D) S3 Standard-IA** — Tối ưu storage cost, không giải quyết data transfer costs.

---

### Câu 19: Client-side encryption với customer managed keys cho classified documents

**Tình huống:** Government agency lưu classified documents lên S3. Phải encrypt TRƯỚC KHI lưu vào S3 để đáp ứng strict data security regulations.

**Đáp án đúng: A) Encrypt bằng client-side encryption với customer managed keys rồi upload lên S3.**

> **Lý do:** Client-side encryption đảm bảo data được mã hóa trước khi rời client system - AWS không bao giờ thấy plaintext. Với customer managed keys, agency hoàn toàn kiểm soát key policies, rotation, và access. Đây là yêu cầu nghiêm ngặt nhất về bảo mật dữ liệu.

**Tại sao các đáp án khác sai:**
- **B) SSE-KMS với custom key policies** — AWS xử lý encryption sau khi data đến S3, không đáp ứng yêu cầu "encrypt before storing".
- **C) Client-side encryption với customer managed keys** — Đây là duplicate của đáp án A trong câu hỏi gốc; nếu khác nhau về chi tiết thì client-side encryption với CMK từ KMS khác với self-managed CMK.
- **D) SSE-C** — Server-side encryption, không phải client-side; khách hàng phải cung cấp key cho mỗi S3 operation.

---

## AWS Database

> **Điểm cần nhớ:**
> - Aurora Multi-AZ: Aurora Replica vừa là standby vừa là read replica - chỉ cần cập nhật app để đọc từ Aurora Replica
> - ElastiCache Redis: in-memory, hỗ trợ data replication và clustering; Memcached không có replication
> - Aurora Global Database: RPO ~1 giây, RTO < 1 phút; phù hợp cho cross-region DR
> - Aurora cross-region read replica: có thể promote nhưng chậm hơn Global Database
> - Aurora multi-master: chỉ hoạt động TRONG một Region, không cross-Region

---

### Câu 1: Tách read/write traffic trong Aurora Multi-AZ

**Tình huống:** Aurora database Multi-AZ đang bị chậm do read requests cao. Cần tách read và write traffic.

**Đáp án đúng: B) Cập nhật application để đọc từ Aurora Replica.**

> **Lý do:** Trong Aurora Multi-AZ, Aurora Replica vừa là standby (high availability) vừa là read endpoint. Application chỉ cần cập nhật connection string để đọc từ Aurora Replica endpoint thay vì primary.

**Tại sao các đáp án khác sai:**
- **A) Bật read through caching** — Không phải tính năng của Aurora.
- **C) Tạo read replica mới** — Aurora Replica đã tồn tại trong Multi-AZ deployment; không cần tạo thêm.
- **D) Tạo Aurora database thứ 2 như read replica** — Aurora Replica đã là standby và read target; không cần database thứ 2.

---

### Câu 2: In-memory database hỗ trợ data replication

**Tình huống:** Gaming company cần migrate từ on-premises database sang in-memory database trên AWS hỗ trợ data replication.

**Đáp án đúng: C) Amazon ElastiCache for Redis.**

> **Lý do:** Redis là in-memory database hỗ trợ data replication và clustering. Memcached là in-memory nhưng KHÔNG có data replication. RDS MySQL/PostgreSQL không phải in-memory databases.

**Tại sao các đáp án khác sai:**
- **A) RDS MySQL** — Không phải in-memory database.
- **B) RDS PostgreSQL** — Không phải in-memory database.
- **D) ElastiCache Memcached** — In-memory nhưng không hỗ trợ data replication hoặc high availability.

---

### Câu 3: Aurora Global Database cho DR cross-region (RTO 10 phút, RPO 5 phút)

**Tình huống:** Aurora MySQL 2TB tại us-east-1 cần DR sang us-west-2. RTO 10 phút, RPO 5 phút.

**Đáp án đúng: B) Tạo Aurora global database với primary tại us-east-1 và secondary tại us-west-2. Dùng EventBridge rule gọi Lambda function để promote khi phát hiện failure.**

> **Lý do:** Aurora Global Database cung cấp RPO ~1 giây và RTO < 1 phút - vượt xa yêu cầu. EventBridge + Lambda tự động hóa quá trình promotion khi failure được phát hiện.

**Tại sao các đáp án khác sai:**
- **A) Multi-Region Aurora MySQL cluster** — Không tồn tại. Aurora không hỗ trợ multi-Region cluster thông thường.
- **C) Cross-Region Aurora MySQL read replica + promote** — Database 2TB có thể mất hơn 10 phút để promote, không đáp ứng RTO.
- **D) Aurora multi-master cross-Region** — Multi-master chỉ hoạt động trong một Region, không cross-Region.

---

### Câu 4: Aurora Global Database cho payment processing (RPO < 5 phút, RTO 15 phút)

**Tình huống:** Aurora MySQL cluster tại ap-southeast-1 cần DR sang ap-northeast-1. RPO < 5 phút, RTO <= 15 phút. Minimize operational overhead.

**Đáp án đúng: A) Convert Aurora cluster thành Aurora global database. Cấu hình cross-Region replication và managed failover.**

> **Lý do:** Aurora global database có RPO dưới 5 giây và RTO dưới 1 phút - vượt xa yêu cầu. Managed failover giảm operational overhead, không cần can thiệp thủ công.

**Tại sao các đáp án khác sai:**
- **B) Aurora read replica + promote thủ công** — Manual intervention tăng RTO và operational overhead.
- **C) Tạo Aurora mới + DMS** — DMS không ideal cho high-throughput transactional DB; không có automated failover.
- **D) S3 CRR backup + restore** — Restore từ backup tạo downtime đáng kể, không đáp ứng RPO/RTO.

---

## AWS Compute

> **Điểm cần nhớ:**
> - Target tracking scaling: maintain metric ở target value (ví dụ CPU 60%); tốt nhất để optimize performance
> - Simple scaling: điều chỉnh đơn giản lên/xuống dựa trên threshold
> - Step scaling: bước điều chỉnh phụ thuộc vào mức độ alarm breach
> - Scheduled scaling: theo lịch định sẵn
> - Reserved Instances (Standard): dài hạn, không interruption; Scheduled RI: cho workloads lặp lại theo lịch
> - Spot Instances: rẻ nhất nhưng có thể bị interrupted bất cứ lúc nào
> - NLB: TCP/UDP, layer 4, low latency; ALB: HTTP/HTTPS, layer 7
> - Bastion host: NLB + ASG nhiều AZs cho resilience
> - ECS Fargate: serverless container; ECS Anywhere: on-premises containers
> - CloudWatch Container Insights: metrics/logs cho EKS/ECS namespaces, services, pods
> - AWS App Runner: minimal overhead cho containerized apps với auto-scaling
> - QLDB: immutable ledger database với ACID properties
> - AWS Batch + Spot Instances: tối ưu cho batch processing workloads

---

### Câu 1: Target tracking scaling để duy trì CPU 60%

**Tình huống:** Application muốn duy trì CPU utilization EC2 ở mức 60%. Cần scaling configuration tối ưu performance.

**Đáp án đúng: D) Dùng target tracking policy để dynamically scale Auto Scaling group.**

> **Lý do:** Target tracking scaling tự động tạo và quản lý CloudWatch alarms để duy trì metric (CPU utilization) gần target value đã chọn (60%). CloudWatch tự điều chỉnh capacity khi metric thay đổi.

**Tại sao các đáp án khác sai:**
- **A) Simple scaling** — Điều chỉnh đơn giản theo threshold, không maintain target value cụ thể.
- **B) Step scaling** — Điều chỉnh theo bước dựa trên mức độ alarm, không maintain target.
- **C) Scheduled scaling** — Theo lịch định sẵn, không dynamic theo actual usage.

---

### Câu 2: Resilient bastion host architecture

**Tình huống:** Staff từ home offices dùng bastion hosts để admin applications. Cần resilient architecture, minimal operational overhead.

**Đáp án đúng: A) NLB backed by Auto Scaling group với instances trong nhiều Availability Zones.**

> **Lý do:** NLB forward connections đến ASG có instances trải đều nhiều AZs - đảm bảo high availability trong một Region. ASG tự động thay thế failed instances.

**Tại sao các đáp án khác sai:**
- **B) NLB + Reserved Instances cluster placement group** — Cluster placement group pack instances trong một AZ để giảm latency HPC, không phù hợp cho resilience.
- **C) NLB + existing servers ở different AZs** — Không có ASG để maintain instances; không đảm bảo tự động recovery.
- **D) NLB + ASG instances nhiều Regions** — Không thể có instances ASG cross-Region; NLB không distribute cross-Region.

---

### Câu 3: Decouple microservices bằng SQS

**Tình huống:** Microservices trên EC2 sau API Gateway không được thiết kế để elastic scale khi có surge. Cần giải pháp xử lý tăng đột biến.

**Đáp án đúng: A) Tạo SQS queue để lưu incoming requests. Cấu hình microservices retrieve requests từ queue.**

> **Lý do:** SQS queue decouples requests từ microservices. Requests được buffer trong queue, microservices xử lý khi sẵn sàng - không bị overwhelmed. Đây là pattern cổ điển để xử lý spikes mà không cần elastic scale.

**Tại sao các đáp án khác sai:**
- **B) CloudWatch alarms notify operations staff** — Manual intervention, không giải quyết elastic scaling.
- **C) Spread nhiều AZs + Data Lifecycle Manager snapshots** — Không giải quyết elastic scale; DLM cho snapshots không liên quan.
- **D) ELB distribute traffic** — ELB không route đến individual microservices riêng lẻ hiệu quả; cần target group riêng mỗi service.

---

### Câu 4: CloudWatch Container Insights cho EKS

**Tình huống:** EKS cluster chạy microservices. Cần collect, aggregate, summarize metrics và logs. Dashboard tập trung cho CPU/memory theo EKS namespaces, services, pods.

**Đáp án đúng: A) Cấu hình Amazon CloudWatch Container Insights trong EKS cluster. Xem metrics và logs trong CloudWatch console.**

> **Lý do:** Container Insights hỗ trợ EKS và cung cấp dashboards cho EKS Namespaces, EKS Services, EKS Pods - đúng với yêu cầu. Không cần migrate sang ECS.

**Tại sao các đáp án khác sai:**
- **B) Chỉ chạy CloudWatch agent** — Container Insights là cách tốt nhất để xem required statistics.
- **C) Migrate sang ECS** — Không cần thiết; EKS đã được hỗ trợ Container Insights.
- **D) X-Ray + Elasticsearch** — X-Ray dùng cho tracing, không cung cấp centralized performance dashboard như yêu cầu.

---

### Câu 5: ECS Fargate + QLDB cho financial data immutable

**Tình huống:** Financial institution cần storage layer immutable, encrypt at rest, ACID properties. Compute layer container, ít operational overhead nhất.

**Đáp án đúng: D) ECS cluster trên AWS Fargate. Amazon QLDB cho storage layer.**

> **Lý do:** QLDB là ledger database immutable by default (append-only journal), cung cấp ACID, mã hóa at rest. Fargate là serverless container solution (ít overhead nhất). Kết hợp này đáp ứng đầy đủ yêu cầu.

**Tại sao các đáp án khác sai:**
- **A) EC2 Auto Scaling + S3** — EC2 không phải container; S3 không immutable by default, không có ACID.
- **B) ECS trên EC2 + DynamoDB** — ECS trên EC2 có overhead hơn Fargate; DynamoDB không immutable.
- **C) ECS Fargate + S3** — S3 không immutable by default và không có ACID properties.

---

### Câu 6: Reserved Instances + Scheduled Reserved Instances cho mixed schedule

**Tình huống:** EC2 instances cần chạy liên tục Thứ 3 đến Thứ 7, không được interruption. Thứ 2 chỉ cần 8 tiếng, cũng không tolerate interruption. Cost-effective nhất.

**Đáp án đúng: A) Standard Reserved Instances cho Thứ 3-7. Scheduled Reserved Instances cho 8 giờ Thứ 2.**

> **Lý do:** Standard RI tiết kiệm chi phí cho workloads chạy liên tục. Scheduled RI phù hợp cho workloads có lịch cố định định kỳ như Thứ 2 8 tiếng, đảm bảo không bị interrupt trong thời gian đó.

**Tại sao các đáp án khác sai:**
- **B) Spot Instances cho Thứ 2** — Spot có thể bị terminated bất ngờ, không đáp ứng "không tolerate interruption".
- **C) Convertible RI + Spot** — Convertible RI ít tiết kiệm hơn Standard RI; Spot vẫn bị interrupt.
- **D) Standard RI + Convertible RI cho Thứ 2** — Convertible RI không tối ưu cho lịch cố định, kém hơn Scheduled RI.

---

### Câu 7: AWS Batch + Spot Instances cho video editing

**Tình huống:** Video editing jobs, mỗi video vài TB, xử lý 25 phút. Cần scale cho peak periods, cost-effective. Videos accessible tối thiểu 90 ngày.

**Đáp án đúng: C) AWS Batch orchestrate video editing jobs trên Spot Instances. ElastiCache for Redis cho metadata. S3 Intelligent-Tiering cho processed videos.**

> **Lý do:** AWS Batch được thiết kế cho batch processing workloads. Spot Instances giảm compute costs. S3 Intelligent-Tiering tự động optimize storage costs trong khi giữ data accessible (phù hợp 90 ngày).

**Tại sao các đáp án khác sai:**
- **A) ECS Fargate + DynamoDB + S3 Standard-IA** — ECS Fargate kém phù hợp cho batch processing hơn AWS Batch.
- **B) EC2 Auto Scaling + SQS + S3 Glacier Flexible Retrieval** — Glacier Flexible Retrieval dùng cho archival, không accessible nhanh trong 90 ngày; EC2 management overhead cao.
- **D) On-premises + Storage Gateway** — On-premises infrastructure phức tạp và không scalable.

---

### Câu 8: App Runner cho containerized app với minimal overhead

**Tình huống:** Spring Boot application trên Windows servers cần containerize và migrate lên AWS. Tự động scale theo CloudWatch metrics, minimal operational overhead.

**Đáp án đúng: C) Dùng AWS App Runner để containerize và deploy/manage tự động.**

> **Lý do:** App Runner là giải pháp fully managed đơn giản nhất cho containerized apps. Tự động scale theo demand, tích hợp CloudWatch, zero infrastructure management.

**Tại sao các đáp án khác sai:**
- **A) App2Container + ECS trên Fargate** — Fargate giảm EC2 overhead nhưng vẫn cần quản lý ECS nhiều hơn App Runner.
- **B) App2Container + ECS trên EC2** — Cần quản lý EC2 instances, overhead cao nhất trong các lựa chọn.
- **D) App Runner + EKS trên EC2** — EKS + EC2 phức tạp nhất, overhead cao nhất.

---

### Câu 9: ECS Anywhere cho hybrid environment (multi-select)

**Tình huống:** Cần chạy ECS containers trong hybrid environment (on-premises + AWS). Load balancer cho HTTP traffic ở AWS Cloud.

**Đáp án đúng: A) ECS cluster với Fargate launch type cho cloud containers; ECS Anywhere external launch type cho on-premises containers. B) Application Load Balancer cho cloud ECS services.**

> **Lý do:** ECS Anywhere cho phép on-premises servers join ECS cluster (external launch type). Fargate cho cloud containers (serverless). ALB là load balancer phù hợp cho HTTP traffic (Layer 7).

**Tại sao các đáp án khác sai:**
- **C) NLB** — NLB cho TCP/UDP, không phải HTTP (Layer 7).
- **D) Fargate cho on-premises** — Fargate không thể chạy trên on-premises environments.
- **E) EC2 launch type + ECS Anywhere với Fargate** — ECS Anywhere dùng external instances, không phải Fargate.

---

### Câu 10: Resilient EC2 với AMI cho legacy proprietary apps

**Tình huống:** Legacy apps trên VMs với proprietary software không thể modify. Cần highly available, survive AZ failure, minimize changes.

**Đáp án đúng: A) Tạo AMI cho mỗi app. Launch 2 EC2 instances mỗi app ở different AZs. ALB distribute traffic.**

> **Lý do:** AMI capture toàn bộ app state. EC2 ở 2 AZs đảm bảo survive AZ failure. ALB distribute traffic. Đây là lift-and-shift approach tối giản, không cần modify app.

**Tại sao các đáp án khác sai:**
- **B) AWS Backup + restore** — Backup không cung cấp real-time availability; restore mất thời gian, không HA.
- **C) AWS DRS + Auto Scaling** — DRS cho disaster recovery phức tạp, không cần thiết cho migration này.
- **D) Refactor sang ECS Fargate** — App không thể modify, không thể refactor thành microservices.

---

### Câu 11: NLB + Auto Scaling cho gaming platform TCP (multi-select)

**Tình huống:** Gaming platform trên EC2 nhiều AZs. TCP real-time communication. Cần highly available, auto-scale, cost-effective.

**Đáp án đúng: B) Configure Auto Scaling group để add/remove instances theo player traffic; D) Network Load Balancer trước EC2 instances để manage TCP traffic.**

> **Lý do:** ASG tự động scale in/out theo demand - cost-effective. NLB tối ưu cho TCP traffic với low latency, hỗ trợ nhiều AZs.

**Tại sao các đáp án khác sai:**
- **A) ALB cho TCP** — ALB cho HTTP/HTTPS (Layer 7), không tối ưu cho TCP; NLB phù hợp hơn.
- **C) ECS cluster thay EC2** — Thêm complexity không cần thiết; câu hỏi chỉ định dùng EC2.
- **E) Route 53 latency-based routing** — Không cung cấp auto-scaling hay load balancing; dùng để route cross-Region.

---

## AWS Application Integration

> **Điểm cần nhớ:**
> - SQS FIFO queue: đảm bảo thứ tự messages; Standard queue chỉ "best-effort ordering"
> - SQS Standard: lưu messages tới 14 ngày, hỗ trợ dead-letter queue cho messages thất bại
> - SQS + custom CloudWatch metric (số messages): trigger ASG scale dựa trên queue depth
> - SNS: immediate delivery đến subscribers, không lưu messages cho processing sau

---

### Câu 1: SQS FIFO cho ordered processing

**Tình huống:** Application tạo data phải xử lý theo thứ tự nhận được. Cần decouple với minimal operational overhead.

**Đáp án đúng: C) Tạo SQS FIFO queue. Configure Lambda function để process messages từ queue.**

> **Lý do:** SQS FIFO queue đảm bảo thứ tự messages nghiêm ngặt (first-in, first-out). Lambda function có thể poll queue và xử lý messages theo đúng thứ tự.

**Tại sao các đáp án khác sai:**
- **A) SQS Standard queue** — Standard queue chỉ "best-effort ordering" không đảm bảo thứ tự.
- **B) SNS topic + Lambda subscriber** — SNS deliver ngay lập tức, không duy trì thứ tự cho sequential events.
- **D) SNS topic + SQS subscriber** — Vẫn không giải quyết yêu cầu thứ tự tốt bằng FIFO queue trực tiếp.

---

### Câu 2: SQS + dead-letter queue cho 10,000 requests/ngày

**Tình huống:** Application nhiều components cần decouple. 10,000 requests/ngày, xử lý có thể mất 2 ngày. Requests fail phải được giữ lại.

**Đáp án đúng: B) Decouple bằng SQS queue. Configure dead-letter queue cho requests thất bại.**

> **Lý do:** SQS Standard hỗ trợ 120,000 in-flight messages, lưu messages tới 14 ngày. Dead-letter queue tự động nhận messages fail sau số lần retry đã cấu hình - đảm bảo không mất requests.

**Tại sao các đáp án khác sai:**
- **A) SNS Topic** — SNS không lưu messages; chuyển ngay đến subscribers, không phù hợp cho queuing 2 ngày.
- **C) Kinesis data stream + KCL** — Ít hiệu quả hơn SQS, không có built-in dead-letter queue.
- **D) DynamoDB table + DynamoDB streams** — Không có cơ chế retain/retry cho failed requests.

---

### Câu 3: SQS + custom metric để scale ASG theo queue depth

**Tình huống:** Web app cho phép upload images. Processing layer sau ASG cần decouple từ frontend. ASG cần scale dynamically theo số images uploaded.

**Đáp án đúng: C) Tạo SQS queue và custom CloudWatch metric đo số messages trong queue. Configure ASG scale dựa trên số messages.**

> **Lý do:** SQS decouples frontend (upload) từ processing layer. Custom CloudWatch metric (queue depth) cho phép ASG scale chính xác theo demand thực tế - số images đang chờ xử lý.

**Tại sao các đáp án khác sai:**
- **A) SNS Topic để generate notifications** — SNS không lưu images, không phù hợp cho queuing processing jobs.
- **B) Target tracking policy giữ ASG ở 70% CPU** — Không scale theo số images; CPU có thể thấp dù queue đầy.
- **D) Scheduled policy** — Không dynamic; không phản ứng với actual upload patterns.

---

## AWS Security, Identity, & Compliance

> **Điểm cần nhớ:**
> - IAM Least Privilege: chỉ định exact actions + exact resource ARN (không dùng wildcard)
> - IAM Condition element: IpAddress/aws:SourceIp là IP của requester (người gọi API), không phải IP resource
> - StringNotEquals: nếu Region KHÔNG phải us-east-1 thì deny
> - S3 Bucket Key: giảm KMS calls, tiết kiệm chi phí encryption
> - IAM Identity Center + Active Directory: centralized access management, permission sets
> - Client-side encryption + CMK: data mã hóa trước khi rời client, maximum control
> - IRSA (IAM Roles for Service Accounts): annotate K8s service accounts với IAM role ARN + OIDC trust relationship

---

### Câu 1: Least privilege IAM policy cho Lambda ghi DynamoDB

**Tình huống:** Lambda cần put, update, delete items trong DynamoDB table "Orders". Không cho phép actions khác.

**Đáp án đúng: A) Policy với Effect Allow, Action [dynamodb:PutItem, dynamodb:UpdateItem, dynamodb:DeleteItem], Resource = ARN cụ thể của table Orders.**

> **Lý do:** Chỉ định exact 3 actions cần thiết + exact ARN của table cụ thể. Không dùng wildcard cho action hay resource - đây là principle of least privilege.

**Tại sao các đáp án khác sai:**
- **B) Resource = arn:aws:dynamodb:...:table/*** — Wildcard resource cho phép truy cập MỌI table trong account.
- **C) Action = dynamodb:*** — Wildcard action cho phép MỌI DynamoDB operation.
- **D) Effect = Deny** — Deny mọi action, hoàn toàn ngược lại với yêu cầu.

---

### Câu 2: Phân tích IAM policy với Condition

**Tình huống:** Policy có 2 statements: (1) Allow ec2:TerminateInstances khi SourceIp trong 10.1.2.0/24; (2) Deny ec2:* khi Region NOT EQUALS us-east-1.

**Đáp án đúng: B) Administrators có thể terminate EC2 instance ở Region us-east-1 khi source IP của user là 10.1.2.28.**

> **Lý do:** Statement 1: Allow terminate chỉ khi requester IP trong 10.1.2.0/24 (bao gồm .28). Statement 2: Deny mọi EC2 action nếu region KHÔNG phải us-east-1. Kết hợp: chỉ có thể terminate ở us-east-1 từ IP trong dải 10.1.2.0/24.

**Tại sao các đáp án khác sai:**
- **A) Có thể terminate ở mọi Region trừ us-east-1** — Sai; Statement 1 chỉ allow, Statement 2 deny ngoài us-east-1.
- **C) Terminate instance có IP 10.1.2.5** — Sai; aws:SourceIp kiểm tra IP của **requester** (người gọi API), không phải IP của instance.
- **D) Không thể terminate ở us-east-1 khi IP là 10.1.2.28** — Sai; có thể terminate vì cả 2 conditions được thỏa mãn.

---

### Câu 3: S3 Bucket Key để giảm KMS costs

*(Đã giải thích ở AWS Storage - Câu 12)*

---

### Câu 4: IAM Identity Center cho healthcare startup

**Tình huống:** Healthcare startup cần secure access cho dev/test/ops teams đến RDS và S3. Compliance yêu cầu least privilege và centralized access control. Minimal operational overhead.

**Đáp án đúng: A) IAM Identity Center tích hợp với Active Directory. Tạo permission sets. Gán team members vào groups trong AD map sang Identity Center permission sets.**

> **Lý do:** IAM Identity Center centralized management, tích hợp AD sẵn có, permission sets enforce least privilege, dùng lại group structures hiện có. Đây là giải pháp ít overhead nhất cho centralized access management.

**Tại sao các đáp án khác sai:**
- **B) Cognito + custom Lambda** — Cognito cho end-user authentication, không cho internal team management; Lambda thêm complexity.
- **C) Separate IAM users** — Quản lý individual IAM users là administrative overhead lớn, không scalable.
- **D) Separate accounts + SCPs + cross-account roles** — Tạo separate accounts cho mỗi team thêm unnecessary complexity cho single-account use case.

---

### Câu 5: Client-side encryption cho classified documents

*(Đã giải thích ở AWS Storage - Câu 19)*

---

### Câu 6: IRSA cho EKS service accounts (multi-select)

**Tình huống:** EKS cluster chạy ML workloads. Kubernetes service accounts cần secure, fine-grained access đến AWS resources. Phải dùng IRSA.

**Đáp án đúng: B) Define IAM role với required permissions. Annotate Kubernetes service accounts với ARN của IAM role; C) Configure trust relationship giữa IAM roles và OIDC identity provider của EKS cluster.**

> **Lý do:** IRSA yêu cầu: (1) IAM role với permissions cần thiết, annotate service account với role ARN; (2) OIDC integration để EKS service accounts có thể assume IAM roles securely.

**Tại sao các đáp án khác sai:**
- **A) Attach policy vào worker node IAM role** — Cấp permissions cho MỌI pods trên nodes đó, vi phạm least privilege.
- **D) Pod security policies** — Quản lý pod-level security, không kiểm soát AWS resource access qua IAM.
- **E) Map tất cả service accounts vào một IAM role** — Không có granularity cần thiết.

---

## AWS Migration & Transfer

> **Điểm cần nhớ:**
> - AWS DMS Serverless: tự động scale capacity dựa trên workload demand, ít overhead
> - DMS provisioned: cố định capacity, Multi-AZ cho availability nhưng không auto-scale

---

### Câu 1: AWS DMS Serverless cho variable workload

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
| Containerize minimal overhead | AWS App Runner | Fully managed, auto-scale, minimal config |
| Container hybrid environment | ECS Fargate (cloud) + ECS Anywhere (on-premises) | ECS Anywhere cho on-premises |
| Immutable + ACID + container | QLDB + ECS Fargate | QLDB = immutable ledger; Fargate = serverless |
| DMS auto-scale variable workload | AWS DMS Serverless | Dynamic capacity adjustment |
| EBS IOPS vượt 64,000 limit | Nhiều io1 volumes + LVM stripe | Aggregate performance qua striping |
| Batch processing cost-effective | AWS Batch + Spot Instances | Batch cho batch jobs, Spot giảm chi phí |
| RDS on-premises connectivity | Private subnets + Site-to-Site VPN | VPN encrypt traffic, DB không public |
