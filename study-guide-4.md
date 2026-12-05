# AWS SAA - Đề 4: Study Guide theo Chủ Đề

---

## AWS Application Integration

### Điểm cần nhớ

> **Bức tranh chung:** "Application integration" là cách cho các phần của hệ thống nói chuyện với nhau mà **không phụ thuộc chặt (decouple)**: bên gửi không cần biết bên nhận là ai, đang chạy hay đang sập. Đề hầu như chỉ bắt bạn phân biệt 4 kiểu: **hàng đợi** (SQS: gửi vào, bên nhận tự kéo về làm dần), **phát loa** (SNS: một tin đẩy tới nhiều nơi), **broker chuẩn công nghiệp** (Amazon MQ: mang hệ thống cũ lên mà không sửa code), và **luồng dữ liệu liên tục** (Kinesis: dữ liệu sensor, log chảy không ngừng).

#### Nhóm A: Hàng đợi và pub/sub

**Amazon SQS (Standard và FIFO)**
- **Hiểu đơn giản:** Một "hộp thư chờ": producer bỏ message vào, consumer **tự đến lấy (poll)** khi rảnh, xử lý xong thì xóa. Message nằm an toàn trong queue (**durable**) kể cả khi consumer đang sập.
- **Ví von:** Như máy lấy số ở ngân hàng: khách (message) xếp hàng, nhân viên (consumer) rảnh thì gọi số tiếp theo. Đông khách thì mở thêm quầy (thêm consumer).
- **Cách hoạt động:** SQS là **pull-based**: queue **không tự đẩy** message tới back-end, back-end phải poll. Muốn scale EC2 theo lượng việc thì cho Auto Scaling dựa trên số message đang chờ (**backlog per instance**), không dựa trên CPU hay network.
- **Standard vs FIFO:** Standard throughput gần như không giới hạn nhưng thứ tự chỉ "cố gắng" (best-effort) và có thể giao trùng. **FIFO** đảm bảo **đúng thứ tự, không trùng**; mặc định 300 msg/s, gửi theo **batch** (10 msg/lần gọi) thì lên **3,000 msg/s** (bật high throughput mode còn cao hơn nữa).
- **Chọn khi đề có:** "decouple", "loosely coupled", "durable", "xử lý bất đồng bộ", "scale theo số job"; thêm "đúng thứ tự / không trùng" thì chọn **FIFO**.

**Amazon SNS**
- **Hiểu đơn giản:** "Loa phát thanh" kiểu pub/sub: publish 1 message lên **topic**, SNS **đẩy (push)** ngay tới mọi subscriber: Lambda, SQS, email, SMS, HTTP endpoint.
- **Chọn khi đề có:** "gửi email/SMS thông báo", "fan-out 1 tin tới nhiều nơi", "EC2 gọi Lambda **bất đồng bộ** mà vẫn decouple" (EC2 chỉ publish lên topic, SNS tự gọi Lambda; EC2 không cần biết Lambda là ai).
- **⚠️ Khác SQS:** SNS không giữ message chờ ai đến lấy; nó đẩy đi ngay, giao không được thì retry vài lần rồi bỏ (trừ khi gắn DLQ). Cần lưu việc lại để xử lý dần thì dùng SQS (hoặc SNS → SQS).

**Amazon EventBridge (tên mới của CloudWatch Events)**
- **Hiểu đơn giản:** "Tổng đài sự kiện": các dịch vụ AWS (GuardDuty, EC2, S3...) phát ra event; bạn viết **rule** lọc event (vd chỉ lấy finding mức medium/high) rồi gửi tới **target** (SNS, Lambda, SQS...).
- **Chọn khi đề có:** "khi dịch vụ AWS X có sự kiện Y thì làm Z", "GuardDuty finding → gửi email" (rule → SNS topic có subscription email).
- **⚠️ Bẫy:** CloudWatch **Alarm** theo dõi **metric** (con số như CPU %), không đọc được nội dung event. **CloudTrail** ghi lại **API call** ai đã gọi gì, không dùng để bắn cảnh báo về finding.

#### Nhóm B: Message broker cho hệ thống có sẵn

**Amazon MQ**
- **Hiểu đơn giản:** AWS chạy hộ bạn **Apache ActiveMQ hoặc RabbitMQ**, loại broker dùng giao thức chuẩn công nghiệp: **JMS, AMQP, STOMP, MQTT, OpenWire, WebSocket** (MQTT thuộc engine ActiveMQ).
- **Chọn khi đề có:** "đang dùng message broker on-premises", "MQTT / AMQP / JMS / ActiveMQ / RabbitMQ", "migrate **không sửa code**".
- **⚠️ Khác SQS/SNS:** SQS/SNS dùng API riêng của AWS, app cũ phải viết lại phần messaging. Amazon MQ nói đúng "ngôn ngữ" app cũ đang dùng nên chỉ cần đổi địa chỉ kết nối.
- **HA:** Chạy **active/standby broker trên 2 AZ**: broker chính sập thì broker standby lên thay.

**Step Functions / SWF (thường là đáp án nhiễu)**
- **Hiểu đơn giản:** Dịch vụ **điều phối workflow** (bước 1 xong thì chạy bước 2, lỗi thì retry...). SWF là bản đời cũ. Cả hai **không phải** hàng đợi hay message bus.
- **⚠️ Bẫy:** Hay được đưa vào câu "decouple" hoặc "giữ thứ tự message" để gây nhiễu. Gặp thì loại.

#### Nhóm C: Dữ liệu streaming (chảy liên tục)

**Kinesis Data Streams**
- **Hiểu đơn giản:** "Băng chuyền" nhận dữ liệu real-time khối lượng lớn (sensor IoT, clickstream, log). Dữ liệu được **giữ lại một thời gian** (mặc định 24 giờ), nhiều ứng dụng đọc cùng lúc và đọc lại (replay) được.
- **Cách hoạt động:** Stream chia thành nhiều **shard** (làn). Mỗi record gửi kèm **partition key**; cùng partition key thì luôn vào cùng shard nên **giữ đúng thứ tự** cho key đó. Vì vậy chỉ cần lấy **ID thiết bị làm partition key**, không cần mỗi thiết bị một shard riêng.
- **Chọn khi đề có:** "real-time / near-real time streaming", "IoT sensors", "thứ tự theo từng thiết bị", "nhiều consumer cùng đọc".
- **⚠️ Khác SQS:** SQS là hàng đợi việc: mỗi message do một consumer xử lý rồi bị xóa. Kinesis là luồng dữ liệu: nhiều ứng dụng cùng đọc một dòng chảy, đọc lại được.

**Amazon Data Firehose (tên cũ: Kinesis Data Firehose)**
- **Hiểu đơn giản:** "Ống dẫn tự động": nhận dữ liệu streaming rồi **gom lại và đổ vào nơi lưu trữ** như S3, Redshift, OpenSearch, Splunk. Không phải viết consumer, không quản lý shard.
- **Chọn khi đề có:** "load / deliver streaming data vào S3 hoặc Redshift", "lưu lại để phân tích sau".
- **⚠️ Bẫy:** Firehose **không** đổ dữ liệu vào EBS hay EFS, và không phải công cụ decouple hai microservice (nó chỉ giao dữ liệu tới kho lưu trữ).

**Combo Kinesis + Lambda + DynamoDB**
- Kinesis nhận luồng → Lambda xử lý từng lô → **DynamoDB** lưu và trả về trong **mili-giây**.
- **⚠️ Bẫy:** Đề có "millisecond responsiveness" thì chọn DynamoDB, không chọn **Redshift** (data warehouse, hợp truy vấn phân tích trên dữ liệu lớn, mất cỡ giây trở lên, không hợp đọc/ghi từng bản ghi tức thì).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Migrate broker cũ (MQTT, AMQP, JMS, ActiveMQ), không sửa code | Amazon MQ |
| Message broker cần HA, ít vận hành | Amazon MQ active/standby trên 2 AZ |
| Decouple, durable, consumer tự poll | SQS Standard |
| Message phải đúng thứ tự, không trùng | SQS FIFO |
| Gửi email/SMS, fan-out, EC2 gọi Lambda bất đồng bộ | SNS |
| Sự kiện từ dịch vụ AWS (GuardDuty...) → gửi thông báo | EventBridge (CloudWatch Events) rule → SNS |
| Scale EC2 theo số job đang chờ | SQS + ASG scale theo backlog per instance |
| Streaming real-time, giữ thứ tự theo từng thiết bị | Kinesis Data Streams (partition key = ID thiết bị) |
| Đổ streaming data vào S3/Redshift | Data Firehose |
| Streaming + phản hồi mili-giây | Kinesis + Lambda + DynamoDB |

---

### Câu 1: Migrate message broker dùng giao thức MQTT

**Tình huống:** Công ty đang migrate ứng dụng dùng message broker dựa trên giao thức MQTT lên AWS với EC2. Yêu cầu không cần viết lại code ứng dụng.

**Đáp án đúng: C) Amazon MQ**

> **Lý do:** Amazon MQ là dịch vụ message broker được quản lý cho Apache ActiveMQ, hỗ trợ các giao thức tiêu chuẩn ngành như JMS, NMS, AMQP, STOMP, **MQTT**, và WebSocket. Vì dùng giao thức chuẩn, hầu hết không cần viết lại code messaging khi migrate lên AWS.

**Tại sao các đáp án khác sai:**
- **A) Amazon SQS** — Đây là dịch vụ độc quyền của Amazon, không hỗ trợ các API và giao thức messaging tiêu chuẩn ngành như MQTT.
- **B) Amazon SNS** — Đây là dịch vụ thông báo (notification), không phải message bus. Không phù hợp để thay thế message broker.
- **D) AWS Step Functions** — Đây là dịch vụ điều phối workflow, không phải message bus.

---

### Câu 2: Gửi batch tin nhắn theo thứ tự với 1000 msg/s

**Tình huống:** Ứng dụng gửi batch tối đa 1000 tin nhắn/giây và người tiêu dùng phải nhận đúng thứ tự.

**Đáp án đúng: C) Create an Amazon SQS FIFO queue**

> **Lý do:** Chỉ có FIFO queue mới đảm bảo thứ tự tin nhắn (standard queue không đảm bảo). SQS FIFO hỗ trợ tới 3,000 tin nhắn/giây với batching, đáp ứng yêu cầu 1000 msg/s.

**Tại sao các đáp án khác sai:**
- **A) Amazon SQS Standard queue** — Không đảm bảo thứ tự tin nhắn (best-effort ordering).
- **B) Amazon SNS topic** — SNS topic thường (standard) không đảm bảo thứ tự, và SNS đẩy message đi ngay chứ không giữ lại cho consumer lấy dần như một hàng đợi.
- **D) AWS Step Functions state machine** — Dùng để điều phối workflow, không phải hàng đợi tin nhắn.

---

### Câu 3: Decouple EC2 với Lambda để xử lý CSV bất đồng bộ

**Tình huống:** Ứng dụng trên EC2 cần gọi Lambda bất đồng bộ để phân tích hàng nghìn file .CSV. Hai dịch vụ cần được decouple.

**Đáp án đúng: B) Amazon SNS**

> **Lý do:** Lambda function có thể xử lý các thông báo từ Amazon SNS. SNS hỗ trợ Lambda function là target cho các tin nhắn gửi tới topic. Điều này giúp decouple EC2 và Lambda, đồng thời đảm bảo Lambda được kích hoạt.

**Tại sao các đáp án khác sai:**
- **A) Amazon SWF** — Dịch vụ điều phối workflow cũ, không phải giải pháp tối ưu cho bài toán này.
- **C) Amazon Kinesis** — Dùng cho streaming data, không phải cho bài toán gọi Lambda bất đồng bộ đơn giản.
- **D) Amazon OpsWorks** — Dịch vụ configuration management, không liên quan đến application integration.

---

### Câu 4: GuardDuty gửi email thông báo sự kiện mức medium-high

**Tình huống:** Cần nhận thông báo email cho các sự kiện mức độ medium đến high từ Amazon GuardDuty.

**Đáp án đúng: B) Create an Amazon CloudWatch events rule that triggers an Amazon SNS topic**

> **Lý do:** GuardDuty tự động gửi mỗi finding thành một **event** vào CloudWatch Events (nay gọi là **Amazon EventBridge**). Ta tạo một **rule** lọc các finding có severity từ medium đến high, đặt target là một **SNS topic**; email đăng ký (subscribe) vào topic đó sẽ nhận thông báo. Không phải viết code.

**Tại sao các đáp án khác sai:**
- **A) Configure an Amazon CloudWatch alarm** — Alarm chỉ theo dõi một **metric** (con số) vượt ngưỡng; GuardDuty finding là **event** có nội dung (loại, severity), alarm không lọc được theo đó.
- **C) CloudWatch Logs rule triggers Lambda** — GuardDuty không ghi finding vào CloudWatch Logs, nên không có gì để rule này bắt; kể cả làm được thì phải viết Lambda gửi mail, phức tạp hơn SNS.
- **D) CloudTrail alarm based on GuardDuty API** — CloudTrail chỉ ghi lại các lời gọi API (ai cấu hình GuardDuty lúc nào), không chứa nội dung finding, nên không biết finding nào mức medium/high.

---

### Câu 5: Kiến trúc high availability cho ActiveMQ + EC2 + MySQL

**Tình huống:** Re-deploy ứng dụng với ActiveMQ trên EC2 + consumer EC2 + MySQL trên EC2, yêu cầu high availability và ít operational overhead.

**Đáp án đúng: D) Amazon MQ active/standby across 2 AZs + Auto Scaling group + Amazon RDS MySQL Multi-AZ**

> **Lý do:** Giải pháp tốt nhất bao gồm: Amazon MQ với active/standby brokers trên 2 AZ (HA cho message broker), Auto Scaling group cho consumer EC2 trên 2 AZ (HA + tự động scaling), và Amazon RDS MySQL Multi-AZ (HA cho database với managed service ít overhead nhất).

**Tại sao các đáp án khác sai:**
- **A)** Dùng MySQL replication thủ công thay vì RDS Multi-AZ, phức tạp hơn và kém tin cậy hơn.
- **B)** Chỉ thêm 1 EC2 consumer instance thay vì dùng Auto Scaling group, không tự động scale.
- **C)** Gần đúng nhưng không dùng Auto Scaling group cho consumer, ít resilient hơn khi tải tăng.

---

### Câu 6: Decouple EC2 và Lambda để xử lý dữ liệu (câu thứ hai tương tự)

**Tình huống:** Ứng dụng trên EC2 cần gọi Lambda bất đồng bộ để xử lý dữ liệu. Dịch vụ cần được decouple.

**Đáp án đúng: B) Amazon SNS**

> **Lý do:** Amazon SNS hỗ trợ Lambda function như là target cho messages gửi tới topic, cho phép EC2 và Lambda hoạt động độc lập (decoupled).

**Tại sao các đáp án khác sai:**
- **A) AWS Config** — Dịch vụ theo dõi cấu hình tài nguyên, không phải integration service.
- **C) Amazon MQ** — Phù hợp khi cần migrate message broker có sẵn, không phải bài toán decouple EC2-Lambda.
- **D) AWS Step Functions** — Dùng để điều phối workflow, không phải message bus.

---

### Câu 7: SQS để decouple ECS front-end và back-end

**Tình huống:** Ứng dụng chạy trên nhiều ECS task. Front-end xử lý data rồi truyền cho back-end. Cần giảm phụ thuộc lẫn nhau.

**Đáp án đúng: D) Create an Amazon SQS queue and configure the front-end to add messages to the queue and the back-end to poll the queue for messages**

> **Lý do:** SQS là dịch vụ lý tưởng để decouple ứng dụng, giảm phụ thuộc lẫn nhau qua message bus. Front-end đặt messages vào queue, back-end poll queue để lấy messages. Lưu ý: SQS là pull-based (polling), không phải push-based.

**Tại sao các đáp án khác sai:**
- **A) Kinesis Firehose** — Dùng để đổ streaming data vào kho lưu trữ (S3, Redshift, OpenSearch...), không giao message tới một back-end ECS task, nên không phải công cụ decouple giữa các microservice.
- **B) Kinesis Firehose với S3** — Tương tự lý do trên, phức tạp hơn cần thiết.
- **C) SQS queue that pushes messages** — SQS là pull-based, không phải push-based. Back-end phải tự poll queue.

---

### Câu 8: Tính toán song song với SQS, scale dựa trên số lượng jobs

**Tình huống:** Compute layer chạy song song trên EC2, scale dựa trên số jobs cần xử lý. Stateless. Cần loosely coupled và durable.

**Đáp án đúng: C) SQS queue + EC2 Auto Scaling group + scaling policy dựa trên số items trong SQS**

> **Lý do:** Amazon SQS lý tưởng cho use case này. Có thể cấu hình dynamic scaling dựa trên số jobs trong queue bằng metric "backlog per instance". Điều này đảm bảo scale đúng với tải thực tế.

**Tại sao các đáp án khác sai:**
- **A) SNS + scale theo CPU** — SNS không lưu trữ messages lâu dài (durable), không phù hợp. Scale theo CPU không phản ánh số lượng jobs.
- **B) SQS + scale theo network usage** — Scale theo network không phản ánh số lượng jobs cần xử lý.
- **D) SNS + scale theo số messages SNS** — SNS không durable và không lưu trữ messages để xử lý sau.

---

### Câu 9: IoT sensors - dữ liệu có thứ tự, lưu trữ để xử lý sau

**Tình huống:** IoT sensors từ thiết bị sản xuất gửi dữ liệu real-time. Cần nhận events theo thứ tự từ mỗi thiết bị và lưu trữ để xử lý sau.

**Đáp án đúng: A) Kinesis Data Streams với partition cho mỗi thiết bị + Kinesis Firehose lưu vào S3**

> **Lý do:** Đề cần 3 thứ: (1) nhận luồng dữ liệu real-time, (2) **đúng thứ tự theo từng thiết bị**, (3) lưu lại để xử lý sau. Kinesis Data Streams lo (1); dùng **ID thiết bị làm partition key** thì mọi record của cùng thiết bị luôn vào cùng một shard nên giữ đúng thứ tự (2); Kinesis (Data) Firehose đổ dữ liệu vào **S3** để phân tích sau (3).

**Tại sao các đáp án khác sai:**
- **B)** Một shard cho mỗi thiết bị là thừa: thứ tự đã được đảm bảo nhờ partition key, mỗi shard lại tốn tiền theo giờ, nhiều thiết bị thì rất đắt. Quan trọng hơn: Firehose **không** ghi được vào EBS.
- **C) SQS FIFO + Lambda + EFS** — Phải tạo một queue cho mỗi thiết bị, khó vận hành khi số thiết bị lớn; SQS là hàng đợi việc, không phải dịch vụ chuyên cho luồng sensor liên tục như Kinesis. EFS là file system, không phải nơi lưu dữ liệu để phân tích hợp lý bằng S3.
- **D) SQS Standard** — Standard queue **không đảm bảo thứ tự**, vi phạm yêu cầu (2).

---

### Câu 10: IoT streaming - near-real time, millisecond responsiveness

**Tình huống:** IoT sensors stream dữ liệu lớn mỗi giây. Cần ingest, lưu trữ cho analytics với near-real time performance và millisecond responsiveness.

**Đáp án đúng: B) Kinesis Data Stream + Lambda + DynamoDB**

> **Lý do:** Có 2 yêu cầu: **ingest luồng dữ liệu lớn liên tục** và **phản hồi trong mili-giây**. Kinesis Data Streams là dịch vụ chuyên để nhận luồng streaming khối lượng lớn; Lambda đọc stream và xử lý; **DynamoDB** đọc/ghi từng bản ghi với độ trễ mili-giây ở mọi quy mô.

**Tại sao các đáp án khác sai:**
- **A) SQS + Lambda + Redshift** — SQS là hàng đợi việc, không phải dịch vụ ingest streaming chuyên dụng; Redshift là data warehouse cho truy vấn phân tích lớn, không trả lời trong mili-giây.
- **C) SQS + Lambda + DynamoDB** — Phần lưu trữ đúng, nhưng với dữ liệu sensor chảy liên tục mỗi giây, đề muốn dịch vụ streaming (Kinesis) chứ không phải hàng đợi SQS.
- **D) Kinesis + Lambda + Redshift** — Phần ingest đúng, nhưng Redshift không đạt yêu cầu millisecond responsiveness.

---

## AWS Storage

### Điểm cần nhớ

> **Bức tranh chung:** S3 có nhiều "hạng phòng" (**storage class**): càng ít truy cập thì giá lưu càng rẻ, đổi lại **mỗi lần lấy ra phải trả phí (retrieval fee)**, có thể phải chờ lâu hơn, và có **thời gian lưu tối thiểu** (xóa sớm vẫn bị tính đủ số ngày đó). Câu hỏi storage thường xoay quanh 3 chuyện: (1) chọn class nào cho rẻ, (2) chống xóa nhầm thế nào, (3) nối kho dữ liệu on-premises với AWS ra sao.

#### Nhóm A: Chọn S3 storage class cho rẻ

**S3 Standard**
- **Hiểu đơn giản:** Hạng mặc định, đọc ngay lập tức, **không phí retrieval, không thời gian lưu tối thiểu**.
- **Chọn khi đề có:** dữ liệu truy cập thường xuyên, hoặc dữ liệu **chỉ sống rất ngắn** (vài giờ, 1 ngày) và không biết trước kích thước.
- **⚠️ Bẫy:** Dữ liệu chỉ giữ 24 giờ mà chọn IA/Glacier thì vẫn bị tính đủ 30/90/180 ngày tối thiểu, thành ra đắt hơn Standard.

**S3 Standard-IA và S3 One Zone-IA**
- **Hiểu đơn giản:** IA = Infrequent Access. Giá lưu rẻ hơn Standard nhưng **mỗi GB đọc ra mất phí**, lưu tối thiểu **30 ngày**. Vẫn đọc được **ngay lập tức** (mili-giây).
- **Chọn khi đề có:** "ít truy cập nhưng khi cần phải có ngay".
- **One Zone-IA:** rẻ hơn nữa vì chỉ lưu ở **1 AZ**; AZ đó gặp sự cố lớn là **mất dữ liệu**. Chỉ dùng cho dữ liệu tạo lại được (bản copy, thumbnail), không dùng cho dữ liệu quan trọng.

**S3 Glacier (3 loại)**
- **Hiểu đơn giản:** "Kho lưu trữ dài hạn", giá lưu rất rẻ cho dữ liệu hiếm khi đọc:
  - **Glacier Instant Retrieval:** đọc trong mili-giây, lưu tối thiểu 90 ngày.
  - **Glacier Flexible Retrieval** (tên cũ "S3 Glacier"): lấy ra mất từ vài phút đến vài giờ; kiểu **Expedited chỉ 1-5 phút**; tối thiểu 90 ngày.
  - **Glacier Deep Archive:** rẻ nhất, lấy ra mất **hàng giờ** (khoảng 12 giờ trở lên); tối thiểu 180 ngày.
- **Chọn khi đề có:** "lưu nhiều năm / compliance / archive", "chấp nhận chờ vài phút hoặc vài giờ khi lấy ra".
- **Mẹo nhớ:** Đề nói "phải lấy được trong 10 phút" → Glacier Flexible Retrieval với **Expedited** (1-5 phút) vẫn đạt, và rẻ hơn nhiều so với để ở Standard-IA.

**S3 Intelligent-Tiering**
- **Hiểu đơn giản:** S3 **tự theo dõi** từng object, object nào lâu không ai đọc thì tự chuyển xuống tầng rẻ, có người đọc lại thì tự đưa lên. **Không phí retrieval**, chỉ có **phí monitoring nhỏ cho mỗi object**.
- **Chọn khi đề có:** "**không biết** hoặc **thay đổi thất thường** access pattern" + "tối ưu chi phí".
- **⚠️ Bẫy:** Dữ liệu chỉ sống 24 giờ thì không kịp được chuyển tầng, chỉ tốn thêm phí monitoring, nên chọn Standard.

**Lifecycle policy**
- **Hiểu đơn giản:** Luật tự động "sau N ngày thì chuyển sang class khác, hoặc xóa". Đây là cách làm chuỗi kiểu "Standard-IA 3 tháng → Glacier".
- **⚠️ Bẫy:** Lifecycle chỉ quản lý vòng đời, **không chống xóa nhầm**.

#### Nhóm B: Chống xóa nhầm

**S3 Versioning**
- **Hiểu đơn giản:** Mỗi lần ghi đè hay xóa, S3 **giữ lại bản cũ** (version). Lệnh xóa thông thường chỉ gắn một **delete marker** (giống bỏ vào thùng rác), bản cũ vẫn khôi phục được.
- **Chọn khi đề có:** "giữ mọi phiên bản", "khôi phục khi bị ghi đè hoặc xóa nhầm".

**MFA Delete**
- **Hiểu đơn giản:** Bật thêm trên bucket đã có versioning: muốn **xóa vĩnh viễn một version** hoặc **tắt versioning** thì bắt buộc nhập mã từ thiết bị MFA.
- **Ví von:** Két sắt cần 2 chìa: có quyền (IAM) thôi chưa đủ, phải có thêm thiết bị MFA trong tay. Xóa nhầm thì bị chặn, cố ý xóa (có MFA) thì vẫn được.
- **Chọn khi đề có:** "chống xóa nhầm" + "dữ liệu vẫn truy cập được" + "user vẫn xóa được khi thật sự muốn" → **Versioning + MFA Delete**.
- **⚠️ Bẫy:** Encryption (SSE-S3, default encryption) chỉ chống **đọc trộm**, không chống xóa. Read-only permission chặn luôn cả upload/sửa nên vi phạm yêu cầu.

#### Nhóm C: Nối storage on-premises với AWS

**AWS Storage Gateway**
- **Hiểu đơn giản:** Một máy ảo (VM) đặt **ngay tại data center của bạn**, giả làm ổ đĩa hoặc thư mục chia sẻ quen thuộc, nhưng dữ liệu thật được cất trên AWS. Dữ liệu hay dùng được **cache tại chỗ** nên đọc nhanh. App **không phải sửa gì**.
- **Chọn kiểu theo giao thức app đang dùng:**
  - **File Gateway:** giao thức **NFS / SMB** (thư mục chia sẻ) → file lưu thành object trong S3.
  - **Volume Gateway:** giao thức **iSCSI** (ổ đĩa dạng **block**) → dữ liệu lưu trên AWS, backup dạng EBS snapshot.
  - **Tape Gateway:** giả lập thư viện băng từ cho phần mềm backup cũ.
- **Chọn khi đề có:** "hybrid", "local caching", "không sửa app"; "NFS" → File Gateway, "block storage" → Volume Gateway.

**AWS DataSync**
- **Hiểu đơn giản:** Dịch vụ **chép dữ liệu online** tự động từ file server on-premises (NFS, SMB...) lên S3, EFS, FSx. Cài một **agent** on-premises, đặt lịch chạy; DataSync tự tối ưu băng thông và kiểm tra dữ liệu chép đúng.
- **Chọn khi đề có:** "migrate / sync / backup định kỳ file từ NFS hoặc SMB lên S3", "qua Direct Connect hoặc internet", "tự động, có lịch".
- **⚠️ Khác Storage Gateway:** DataSync là **công cụ chuyển dữ liệu** (chạy job copy). Storage Gateway là **ổ đĩa dùng hằng ngày** có cache tại chỗ.
- **⚠️ Bẫy:** Direct Connect chỉ là **đường truyền**, tự nó không copy hay lập lịch gì. AWS Glue là ETL (biến đổi dữ liệu), không phải công cụ chép file.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Ít truy cập nhưng cần có ngay | S3 Standard-IA |
| Lưu nhiều năm, chờ vài phút được | S3 Glacier Flexible Retrieval (Expedited 1-5 phút) |
| Không biết access pattern, muốn rẻ | S3 Intelligent-Tiering |
| Dữ liệu chỉ giữ vài giờ/1 ngày | S3 Standard |
| Chống xóa nhầm, giữ mọi phiên bản, vẫn xóa được khi cần | Versioning + MFA Delete |
| On-prem dùng NFS, cần cache tại chỗ, không sửa app | Storage Gateway File Gateway |
| On-prem dùng block storage (iSCSI), cần cache tại chỗ | Storage Gateway Volume Gateway |
| Copy/sync định kỳ file NFS/SMB lên S3 | AWS DataSync |

---

### Câu 11: HR records - lưu 7 năm, ít truy cập 3 tháng đầu, available trong 10 phút

**Tình huống:** Employment records lưu 7 năm. 3 tháng đầu ít truy cập; sau đó phải available trong 10 phút. Cần minimize cost.

**Đáp án đúng: B) S3 Standard-IA 3 tháng, sau đó chuyển sang S3 Glacier**

> **Lý do:** S3 Standard-IA phù hợp cho data ít truy cập nhưng cần available ngay (3 tháng đầu). Sau 3 tháng, chuyển sang S3 Glacier giảm chi phí lưu trữ phần còn lại trong 7 năm. Glacier Expedited retrieval có thể lấy data trong 1-5 phút, đáp ứng yêu cầu "available trong 10 phút".

**Tại sao các đáp án khác sai:**
- **A) S3 Standard 3 tháng rồi Glacier** — S3 Standard đắt hơn Standard-IA cho data ít truy cập, không tối ưu chi phí.
- **C) S3 Standard 3 tháng rồi Standard-IA** — Không tận dụng Glacier để giảm chi phí trong 6.75 năm còn lại.
- **D) S3 Intelligent-Tiering 3 tháng rồi Standard-IA** — Intelligent-Tiering có phí monitoring. Standard-IA cho 6.75 năm đắt hơn Glacier.

---

### Câu 12: Critical data - bảo vệ khỏi xóa nhầm, vẫn accessible, user vẫn xóa được

**Tình huống:** Data quan trọng trên S3. Cần bảo vệ khỏi xóa nhầm. Data vẫn accessible và user vẫn có thể xóa có chủ ý.

**Đáp án đúng: A) Enable versioning + B) Enable MFA Delete**

> **Lý do:** Versioning giữ lại mọi phiên bản: xóa nhầm thì S3 chỉ gắn delete marker, bản cũ vẫn khôi phục được, nên dữ liệu vẫn accessible. MFA Delete bắt buộc nhập mã MFA khi **xóa vĩnh viễn một version** (hoặc tắt versioning), nên không ai lỡ tay xóa hẳn được, nhưng người thật sự muốn xóa (có thiết bị MFA) vẫn xóa được.

**Tại sao các đáp án khác sai:**
- **C) Bucket policy** — Policy có thể kiểm soát quyền nhưng không ngăn admin xóa nhầm và không lưu lịch sử phiên bản.
- **D) Default encryption** — Mã hóa bảo vệ confidentiality, không bảo vệ khỏi deletion.
- **E) Lifecycle policy** — Quản lý vòng đời data, không bảo vệ khỏi deletion.

---

### Câu 13: Document submission - chống xóa nhầm, lưu tất cả phiên bản

**Tình huống:** Ứng dụng nộp tài liệu cho trường học, dùng S3. Cần ngăn xóa nhầm và đảm bảo tất cả phiên bản đều available. User vẫn upload và chỉnh sửa được.

**Đáp án đúng: B) Enable versioning + D) Enable MFA Delete**

> **Lý do:** Versioning giữ lại bản sao từng phiên bản tài liệu. MFA Delete ngăn xóa nhầm bằng cách yêu cầu xác thực 2 yếu tố. Kết hợp cả hai đảm bảo đầy đủ yêu cầu.

**Tại sao các đáp án khác sai:**
- **A) Set read-only permissions** — Sẽ ngăn cả việc upload và chỉnh sửa tài liệu, vi phạm yêu cầu.
- **C) Attach IAM policy** — IAM policy chỉ cho phép hoặc cấm hẳn hành động xóa: cấm thì user không xóa được gì, cho phép thì vẫn xóa nhầm được; và nó không giữ lại các phiên bản cũ.
- **E) SSE-S3 encryption** — Bảo vệ encryption at rest, không ngăn deletion.

---

### Câu 14: On-premises block storage + NFS - cần local caching, không rewrite app

**Tình huống:** On-premises server dùng cả block storage lẫn NFS. Cần giải pháp hỗ trợ local caching mà không rewrite application.

**Đáp án đúng: A) Storage Gateway File Gateway (cho NFS) + D) Storage Gateway Volume Gateway (cho block storage)**

> **Lý do:** File Gateway thay thế NFS (dùng giao thức NFS) với local caching. Volume Gateway thay thế block storage (mount qua iSCSI) với local caching. Cả hai không yêu cầu thay đổi ứng dụng.

**Tại sao các đáp án khác sai:**
- **B) Mount S3 buckets using NFS** — S3 là object storage, không mount trực tiếp bằng lệnh NFS chuẩn được, và không có cache tại chỗ (muốn dùng S3 qua NFS thì phải đi qua File Gateway).
- **C) FSx for Windows via iSCSI over Direct Connect** — FSx for Windows File Server là file share dùng giao thức SMB, không cung cấp ổ đĩa iSCSI; cũng không có local caching.
- **E) Amazon EFS** — EFS có thể mount từ on-premises qua Direct Connect/VPN, nhưng không có cache tại chỗ, và chỉ là file storage (NFS), không thay được phần block storage.

---

### Câu 15: Log analytics 24 giờ - không biết size/số lượng

**Tình huống:** Chạy analytics jobs trên log files hàng ngày, data chỉ lưu 24 giờ. Không biết size và số lượng logs.

**Đáp án đúng: B) Amazon S3 Standard**

> **Lý do:** S3 Standard là lựa chọn tốt nhất cho lưu trữ ngắn hạn khi không biết access pattern. Không có retrieval fees, không có minimum capacity charge per object, cho phép truy cập ngay lập tức. Với thời gian lưu chỉ 24 giờ, các tiers rẻ hơn không thể tiết kiệm vì có minimum storage duration.

**Tại sao các đáp án khác sai:**
- **A) S3 Glacier Deep Archive** — Minimum storage duration 180 ngày, retrieval mất nhiều giờ. Hoàn toàn không phù hợp.
- **C) S3 Intelligent-Tiering** — Có monitoring fee per object. Không tiết kiệm cho data chỉ 24 giờ.
- **D) S3 One Zone-IA** — Minimum storage duration 30 ngày, có retrieval fee. Không phù hợp cho data 24 giờ.

---

### Câu 16: Log files từ NFS on-premises - backup định kỳ lên S3

**Tình huống:** Nhiều NFS file server on-premises cần chạy backup định kỳ lên S3, tự động đồng bộ với lượng data nhỏ. Cần giải pháp cost-effective nhất.

**Đáp án đúng: B) AWS DataSync agent on-premises, sync to S3**

> **Lý do:** AWS DataSync là dịch vụ transfer data online, đơn giản hóa và tự động hóa việc copy data giữa NFS on-premises và S3. Hỗ trợ lập lịch, giám sát transfers, xác thực data và tối ưu băng thông mạng.

**Tại sao các đáp án khác sai:**
- **A) AWS Glue** — Dịch vụ ETL cho data transformation, không phải copy files từ NFS.
- **C) AWS Transfer for SFTP** — Không cung cấp scheduled synchronization như DataSync và đắt hơn.
- **D) AWS Direct Connect** — Giải pháp đắt tiền và không cung cấp automatic synchronization.

---

### Câu 17: Access pattern không biết - log files ecommerce

**Tình huống:** Backup log files từ ecommerce. Không biết tần suất truy cập hoặc log nào được truy cập nhiều nhất. Cần minimize cost.

**Đáp án đúng: B) S3 Intelligent-Tiering**

> **Lý do:** S3 Intelligent-Tiering tự động di chuyển data đến tier cost-effective nhất mà không ảnh hưởng performance. Khi access pattern không xác định được, Intelligent-Tiering là lựa chọn tối ưu vì tự động tối ưu chi phí.

**Tại sao các đáp án khác sai:**
- **A) S3 Glacier** — Chỉ hợp khi biết chắc dữ liệu hầu như không được đọc. Nếu thực tế log được đọc thường xuyên thì phí retrieval cao và phải chờ mới lấy được.
- **C) S3 Standard-IA** — Hợp khi biết chắc dữ liệu ít được đọc. Access pattern không rõ mà log lại được đọc nhiều thì phí retrieval sẽ đội chi phí lên.
- **D) S3 One Zone-IA** — Cùng vấn đề phí retrieval như Standard-IA, thêm nữa chỉ lưu ở 1 AZ: AZ đó gặp sự cố lớn là mất dữ liệu.

---

## AWS Compute

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi compute thường hỏi một trong 4 chuyện: (1) chạy bài toán tính toán lớn (**HPC**) thế nào, (2) **mua EC2 kiểu gì cho rẻ** mà vẫn đủ máy, (3) giữ app **sống khi có sự cố** (HA, DR, tắt/bật máy), (4) dùng **serverless và edge** (Lambda, CloudFront Functions...) để khỏi quản lý server. Mấu chốt là đọc kỹ ràng buộc: "không được gián đoạn", "đảm bảo capacity", "ít vận hành", "low latency toàn cầu".

#### Nhóm A: HPC (tính toán hiệu năng cao)

**AWS Batch multi-node parallel jobs**
- **Hiểu đơn giản:** AWS Batch là dịch vụ **tự lo hàng đợi job và tự bật/tắt EC2** để chạy job. Kiểu **multi-node parallel** cho **một job chạy trải trên nhiều EC2 cùng lúc**, các node nói chuyện với nhau qua mạng (vd bằng **MPI**: Message Passing Interface, thư viện để các máy trong cụm HPC trao đổi dữ liệu).
- **Chọn khi đề có:** "HPC", "MPI", "nhiều node", "**managed / service-managed**, ít vận hành".
- **⚠️ Bẫy:** EC2 Auto Scaling hay CloudFormation + placement group cũng dựng được cụm máy, nhưng bạn phải tự lo lập lịch và chạy job, không phải "managed".

**Elastic Fabric Adapter (EFA)**
- **Hiểu đơn giản:** Card mạng đặc biệt cho HPC: là **ENA cộng thêm khả năng "OS-bypass"**, cho app MPI nói chuyện **thẳng với card mạng**, bỏ qua tầng xử lý mạng của hệ điều hành → độ trễ giữa các node thấp và ổn định hơn nhiều.
- **Chọn khi đề có:** "**tightly-coupled** HPC" (các node phải trao đổi dữ liệu liên tục với nhau), "MPI", "latency giữa các node cực thấp".
- **Mẹo phân biệt:** **ENI** = card mạng ảo cơ bản, máy nào cũng có · **ENA** = enhanced networking, băng thông cao, dùng chung · **EFA** = ENA + OS-bypass cho HPC/ML · **Elastic IP** = chỉ là địa chỉ IP public tĩnh, không phải card mạng.

#### Nhóm B: Mua EC2 kiểu gì cho rẻ

**Các kiểu mua EC2**
- **On-Demand:** trả theo giây/giờ, không cam kết, không bị thu hồi. Hợp với việc **ngắn, thỉnh thoảng, không được gián đoạn** (vd job 25 giờ mỗi quý).
- **Reserved Instances (RI) / Savings Plans:** **cam kết 1 hoặc 3 năm** để được giảm giá lớn (RI tới khoảng 72%). Chỉ đáng khi máy chạy **gần như liên tục** (production 24/7).
- **Spot:** rẻ nhất (dùng máy thừa của AWS) nhưng AWS có thể **thu hồi với 2 phút báo trước**. Loại ngay nếu đề có "không được interrupt" hoặc "phải đảm bảo capacity".
- **Dedicated Host / Dedicated Instance:** máy vật lý riêng, đắt; chỉ chọn khi đề nói về **license theo socket/core** hoặc yêu cầu tuân thủ phần cứng riêng.

**On-Demand Capacity Reservations (ODCR)**
- **Hiểu đơn giản:** "Giữ chỗ" một số EC2 loại X ở một AZ cụ thể, đảm bảo **lúc cần là có máy**. **Không cam kết thời hạn**: tạo và hủy lúc nào cũng được.
- **Cách hoạt động:** Trong lúc reservation còn tồn tại, bạn trả giá On-Demand dù có chạy máy hay không. Muốn rẻ hơn thì **kết hợp Savings Plans** (hoặc Regional RI): mức giảm giá áp lên phần capacity đã giữ.
- **Chọn khi đề có:** "**đảm bảo capacity**" (traffic tăng đột biến có thể đoán trước, môi trường dev chạy theo giờ hành chính) mà **không muốn cam kết dài hạn**.

#### Nhóm C: Vòng đời instance, HA và DR

**Hibernate vs Stop vs Terminate**
- **Hibernate:** OS "ngủ đông": **nội dung RAM được ghi xuống EBS root volume**, lúc bật lại thì nạp RAM lên, process chạy tiếp như chưa tắt. Điều kiện: phải bật hibernation lúc launch, root volume là EBS và được mã hóa.
- **Stop:** tắt máy như shutdown bình thường: **mất RAM**, EBS còn nguyên, không tính tiền compute (vẫn tính tiền EBS).
- **Terminate:** **xóa hẳn** instance, không khôi phục được (root EBS mặc định bị xóa theo).
- **Mẹo nhớ:** Đề có "giữ nội dung **RAM / in-memory**" khi tắt máy → Hibernate.

**HA cho app chạy trong 1 AZ**
- Web tier: **Auto Scaling group trải trên nhiều AZ + load balancer** (ALB cho HTTP, **NLB cho Layer 4 TCP/UDP** như game). ASG tự thay máy hỏng và thêm/bớt máy theo tải nên vừa HA vừa tiết kiệm.
- Database tier: chuyển từ DB tự cài trên EC2 sang **RDS Multi-AZ** (AWS tự giữ một bản standby ở AZ khác và tự failover).
- **⚠️ Bẫy:** Mọi đáp án "thêm máy / thêm subnet nhưng **vẫn trong 1 AZ**" đều không phải HA.

**DR sang Region khác bằng AMI**
- **AMI** = "ảnh chụp" đầy đủ của một EC2 (OS + cấu hình + dữ liệu đĩa) dùng để launch máy mới. AMI **copy được sang Region khác** → khi có thảm họa thì launch EC2 từ AMI ở Region thứ hai.
- **⚠️ Bẫy:** Không có thao tác "copy EBS volume vào S3 bucket" (snapshot được AWS lưu ngầm, bạn không thao tác như file trong bucket).

**EC2 Detailed Monitoring**
- Mặc định (**basic monitoring**) EC2 gửi metric lên CloudWatch **mỗi 5 phút**, miễn phí. Bật **detailed monitoring** (có phí) thì **mỗi 1 phút**.
- **Chọn khi đề có:** "granularity 1 phút". **⚠️ Bẫy:** CloudTrail ghi API call, không phải metric hiệu năng.

#### Nhóm D: Serverless, container và edge

**Lưu credentials cho Lambda: Parameter Store / Secrets Manager**
- **Hiểu đơn giản:** Cất mật khẩu DB vào **SSM Parameter Store** (kiểu SecureString, được mã hóa bằng KMS) hoặc **Secrets Manager**; code Lambda gọi API để đọc lúc chạy, **execution role** của Lambda được cấp quyền đọc giá trị đó. Mật khẩu không nằm trong code.
- **⚠️ Khác KMS:** KMS chỉ giữ **khóa mã hóa**, không phải nơi cất giá trị mật khẩu. **Mẹo nhớ:** Đề nhắc "**tự động rotate** password" → Secrets Manager.

**ECS task role (`taskRoleArn`)**
- **Hiểu đơn giản:** Gắn một **IAM role riêng cho từng task** (khai báo trong task definition qua `taskRoleArn`); code trong container dùng quyền của role đó. Task khác trên cùng máy không có quyền này → đúng least privilege.
- **⚠️ Bẫy:** **Container instance role** (role của EC2) thì mọi task trên máy đều dùng chung. **Task execution role** là quyền cho ECS agent (kéo image từ ECR, ghi log), không phải quyền cho code của bạn.

**S3 Object Lambda**
- **Hiểu đơn giản:** Chèn một Lambda vào giữa lệnh **GET** tới S3: app đọc qua một **Object Lambda Access Point**, Lambda sửa dữ liệu (resize ảnh, che thông tin nhạy cảm...) rồi mới trả về. File gốc không đổi.
- **⚠️ Khác S3 Event Notifications:** Event Notifications chạy Lambda khi object được **tạo/xóa** (upload), không chạy khi có người **đọc**.

**CloudFront Functions vs Lambda@Edge**
- **CloudFront Functions:** đoạn JavaScript **rất nhẹ** chạy ở **mọi edge location**, thời gian chạy dưới 1 mili-giây, giá mỗi request khoảng **1/6 Lambda@Edge**. Hợp với logic đơn giản trên **mỗi request**: rewrite/redirect URL theo quốc gia, sửa header, kiểm tra token.
- **Lambda@Edge:** mạnh hơn (Node.js/Python, gọi mạng được, chạy lâu hơn) nhưng đắt và chậm hơn.
- **Mẹo nhớ:** "Extremely low latency + low cost + logic đơn giản mỗi request" → CloudFront Functions.

**AWS Compute Optimizer**
- **Hiểu đơn giản:** Dùng machine learning đọc lịch sử sử dụng (CloudWatch metrics) để gợi ý **cấu hình vừa đủ** (rightsizing) cho EC2, Auto Scaling group, EBS, Lambda...: máy nào thừa sức, nên hạ xuống loại nào.
- **⚠️ Khác:** **Cost Explorer** cho biết **tiền đã tiêu ở đâu** (theo service, tag, tháng). **Trusted Advisor** kiểm tra best practice chung (chi phí, bảo mật, giới hạn service). **Cost and Usage Report** là file dữ liệu chi tiêu thô.

**Serverless rẻ nhất cho tải không đều**
- **Lambda + S3 + CloudFront** (và API Gateway): chỉ trả tiền khi có request. **EC2 và ELB** tính tiền theo giờ kể cả khi không ai dùng.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| HPC, MPI, nhiều node, managed | AWS Batch multi-node parallel jobs |
| Tightly-coupled HPC, chọn network adapter | Elastic Fabric Adapter (EFA) |
| Job ngắn, thỉnh thoảng, không được gián đoạn | On-Demand |
| Production chạy 24/7 | Reserved Instances / Savings Plans |
| Đảm bảo capacity, không cam kết dài hạn | On-Demand Capacity Reservations (+ Savings Plans để giảm giá) |
| Chịu được gián đoạn, cần rẻ nhất | Spot |
| Tắt máy mà giữ nội dung RAM | Hibernate |
| Game Layer 4, cần HA | NLB + Auto Scaling group nhiều AZ |
| DR sang Region khác cho EC2 | Copy AMI sang Region 2 → launch từ AMI |
| Metric EC2 mỗi 1 phút | Detailed monitoring |
| Lambda cần mật khẩu DB không nằm trong code | Parameter Store / Secrets Manager + execution role |
| Quyền AWS chỉ cho một ECS task | IAM role qua `taskRoleArn` |
| Sửa dữ liệu S3 khi GET | S3 Object Lambda |
| Logic nhẹ mỗi request ở edge, rẻ, nhanh | CloudFront Functions |
| Gợi ý rightsizing để giảm chi phí compute | AWS Compute Optimizer |

---

### Câu 18: HPC workload MPI protocol - service-managed deployment

**Tình huống:** HPC workload dùng MPI protocol, chạy trên nhiều nodes. Cần service-managed deployment để minimize operational overhead.

**Đáp án đúng: C) AWS Batch multi-node parallel job**

> **Lý do:** AWS Batch Multi-node parallel jobs cho phép chạy single jobs trên nhiều EC2 instances. Tương thích với bất kỳ framework nào hỗ trợ IP-based internode communication như MPI. Là managed service, giảm operational overhead.

**Tại sao các đáp án khác sai:**
- **A) EC2 Auto Scaling** — Không phải managed service cho HPC, thiếu tính năng MPI-specific.
- **B) CloudFormation Cluster Placement Group** — CloudFormation là IaC tool, không managed service cho HPC.
- **D) Elastic Beanstalk** — Dành cho web applications, không phù hợp cho HPC workloads.

---

### Câu 19: Lưu credentials Lambda cho Aurora MySQL không trong code

**Tình huống:** Lambda cần database credentials để authenticate MySQL. Security policy yêu cầu không lưu credentials trong function code.

**Đáp án đúng: B) Systems Manager Parameter Store + cập nhật function code và execution role**

> **Lý do:** Yêu cầu là "credentials không nằm trong code". Cất username/password vào **Parameter Store** (kiểu SecureString, mã hóa bằng KMS); sửa code Lambda để **gọi API đọc parameter lúc chạy**, và cấp cho **execution role** của Lambda quyền đọc parameter đó. Code chỉ chứa tên parameter, không chứa mật khẩu. (Secrets Manager cũng làm được và còn tự rotate mật khẩu, nhưng không có trong đáp án.)

**Tại sao các đáp án khác sai:**
- **A) AWS KMS + environment variables trỏ đến KMS** — KMS chỉ giữ **khóa mã hóa**, không phải nơi cất giá trị mật khẩu, nên "trỏ tới KMS" không lấy ra được credentials.
- **C) AWSAuthenticationPlugin + IAM user** — AWSAuthenticationPlugin là cơ chế IAM database authentication (Aurora MySQL có hỗ trợ), nhưng đáp án gắn nó với một **IAM user**, trong khi Lambda chạy bằng **execution role**, không đăng nhập bằng IAM user. Cách này không khớp với Lambda.
- **D) IAM policy lưu credentials** — IAM policies không lưu trữ credentials như passwords.

---

### Câu 20: S3 Object Lambda - transform images khi GET request

**Tìnhhuống:** Lưu images trong S3, cần transform/process images khi được retrieve. Cần managed service, highly available, scalable, global low latency.

**Đáp án đúng: C) S3 + CloudFront + S3 Object Lambda khi GET request**

> **Lý do:** S3 Object Lambda cho phép thêm code vào S3 GET requests để modify và process data khi trả về cho ứng dụng. Kết hợp với CloudFront distribution giúp phục vụ users globally với low latency và high availability.

**Tại sao các đáp án khác sai:**
- **A) DynamoDB Global Tables + Lambda** — DynamoDB không phù hợp để lưu images. DynamoDB Global Tables quá phức tạp cho bài toán này.
- **B) S3 Event Notifications + Lambda** — Event Notifications kích hoạt Lambda khi có event (upload), không phải khi GET request.
- **D) DynamoDB DAX + EventBridge + Lambda** — DynamoDB không phù hợp lưu images, kiến trúc quá phức tạp.

---

### Câu 21: Compute Optimizer để giảm chi phí cloud

**Tình huống:** CFO cần giảm cloud spend, cần insights về chi tiêu compute để quyết định nơi cắt giảm.

**Đáp án đúng: C) AWS Compute Optimizer**

> **Lý do:** AWS Compute Optimizer dùng machine learning để phân tích historical utilization metrics và xác định cấu hình AWS resource tối ưu, giúp giảm chi phí compute.

**Tại sao các đáp án khác sai:**
- **A) AWS Trusted Advisor** — Cung cấp recommendations chung, không chuyên sâu về compute optimization như Compute Optimizer.
- **B) Cost and Usage Reports** — Báo cáo chi tiêu, không cung cấp recommendations tối ưu resource.
- **D) AWS Cost Explorer** — Cho biết tiền **đã tiêu** ở đâu (theo service, tag, thời gian) và dự báo chi phí; nó có gợi ý rightsizing cho EC2 nhưng hẹp hơn, còn Compute Optimizer phân tích sâu metrics sử dụng của nhiều loại tài nguyên compute để chỉ ra chính xác nên cắt ở đâu.

---

### Câu 22: CloudFront Functions - routing động theo vị trí user, low latency, low cost

**Tình huống:** CloudFront distribution cho website global. Cần route user đến URL mới tùy theo vị trí bằng script, xảy ra mỗi request. Yêu cầu extremely low latency và low cost.

**Đáp án đúng: B) CloudFront Functions tại Edge Location**

> **Lý do:** CloudFront Functions cho phép viết lightweight JavaScript functions cho CDN customizations với high-scale và low latency. Chi phí khoảng 1/6 so với Lambda@Edge. Chạy tại edge locations nên latency cực thấp, phù hợp cho logic đơn giản như URL routing.

**Tại sao các đáp án khác sai:**
- **A) Lambda@Edge** — Đắt hơn khoảng 6 lần so với CloudFront Functions cho cùng chức năng đơn giản.
- **C) ALB Path Based Routing** — Routing tại load balancer, không chạy tại edge location, không có "extremely low latency" toàn cầu.
- **D) Route 53 Geo Proximity Routing** — Route đến resource gần nhất, không thể chạy custom script logic để route đến URL mới.

---

### Câu 23: EC2 Capacity Reservations + Savings Plans cho surge traffic

**Tình huống:** Retail organization gửi coupon 2 lần/tuần, dẫn đến surge traffic có thể đoán trước. Cần lower costs trong khi đảm bảo capacity.

**Đáp án đúng: A) Capacity reservations với savings plans**

> **Lý do:** Đề có 2 yêu cầu: **chắc chắn có máy** lúc traffic tăng và **giảm chi phí**. On-Demand Capacity Reservations giữ sẵn số EC2 cần thiết trong AZ cụ thể (yêu cầu 1), không cam kết dài hạn. Bản thân reservation tính giá On-Demand, nên kết hợp **Savings Plans** để mức giảm giá áp lên phần capacity đó (yêu cầu 2).

**Tại sao các đáp án khác sai:**
- **B) Spot + On-Demand** — Spot instances có thể bị interrupt, không đảm bảo capacity cho surge traffic quan trọng.
- **C) Tăng instance size** — Không tối ưu chi phí khi không có surge.
- **D) Dedicated Hosts** — Đắt nhất, không phù hợp cho bài toán tối ưu chi phí.

---

### Câu 24: Batch processing job theo quý - 5 ngày, 5 giờ/ngày

**Tình huống:** Batch processing job cuối mỗi quý, chạy 5 ngày, 5 giờ/ngày, 15 EC2 instances. Không được interrupt. Cần giảm chi phí.

**Đáp án đúng: C) On-Demand Instances**

> **Lý do:** Mỗi EC2 instance chạy 5 giờ/ngày x 5 ngày/quý = 25 giờ/quý = 100 giờ/năm. Quá ít để justify Reserved Instances. Không thể dùng Spot vì không được interrupt. On-Demand là lựa chọn hợp lý duy nhất.

**Tại sao các đáp án khác sai:**
- **A) Reserved Instances** — Cần commit 1-3 năm. Chỉ dùng 100 giờ/năm thì Reserved không tiết kiệm so với On-Demand.
- **B) Spot Instances** — Có thể bị interrupt. Bài toán yêu cầu "không được interrupt".
- **D) Dedicated Instances** — Đắt hơn On-Demand, không có lý do dùng dedicated cho batch job này.

---

### Câu 25: Layer 4 game - HA và cost-effective

**Tình huống:** Multiplayer game trên EC2 trong 1 AZ, kết nối Layer 4. Cần high availability và cost-effective hơn.

**Đáp án đúng: C) Network Load Balancer + E) Auto Scaling group đa AZ**

> **Lý do:** NLB hoạt động ở Layer 4 (TCP/UDP), phù hợp cho game. Auto Scaling group trên nhiều AZ đảm bảo high availability và tự động thêm/bớt instances theo tải (cost-effective).

**Tại sao các đáp án khác sai:**
- **A) Auto Scaling trong 1 AZ** — Không cung cấp HA vì vẫn trong 1 AZ.
- **B) Nhiều instances nhỏ hơn** — Không giải quyết vấn đề HA.
- **D) Application Load Balancer** — ALB hoạt động ở Layer 7 (HTTP/HTTPS), không phù hợp cho Layer 4.

---

### Câu 26: EC2 cần lưu RAM khi tắt ngoài giờ làm việc

**Tình huống:** EC2 Linux instance cần tắt ngoài giờ làm việc để tiết kiệm. EBS volume. Cần giữ nội dung RAM khi tắt.

**Đáp án đúng: B) Hibernate instance ngoài giờ làm việc**

> **Lý do:** Khi hibernate, EC2 signals OS thực hiện hibernate (suspend-to-disk). RAM được lưu vào EBS root volume. Khi start lại: EBS volume restore, RAM contents reload, processes resume, data volumes reattach.

**Tại sao các đáp án khác sai:**
- **A) Stop instance** — Khi stop, OS shutdown và nội dung RAM bị mất.
- **C) Auto Scaling scale down** — Auto Scaling terminate instances (mất state), không hibernate.
- **D) Terminate instance** — Terminate là xóa instance, không thể recover state.

---

### Câu 27: Dev EC2 chỉ chạy 9am-5pm, Production 24/7 - pricing tối ưu

**Tình huống:** Dev instances chạy 9am-5pm Thứ Hai đến Thứ Sáu. Production chạy 24/7. Cần tối ưu chi phí và đảm bảo capacity.

**Đáp án đúng: C) On-demand Capacity Reservations cho dev + D) Reserved Instances cho production**

> **Lý do:** Dev chỉ chạy giờ hành chính nên không đáng cam kết dài hạn, nhưng vẫn cần **đảm bảo có máy**: Capacity Reservations không có commitment, tạo khi cần và hủy khi xong, giữ chắc capacity. Production chạy liên tục 24/7 nên cam kết **Reserved Instances** là rẻ nhất (giảm tới khoảng 72% so với On-Demand).

**Tại sao các đáp án khác sai:**
- **A) Spot cho dev** — Spot có thể bị AWS thu hồi bất cứ lúc nào, nên không **đảm bảo capacity** như đề yêu cầu.
- **B) Reserved cho dev** — Reserved cần commit 1-3 năm, không linh hoạt cho dev environment chỉ chạy ngắt quãng.
- **E) On-Demand cho production** — Không tối ưu chi phí cho workload 24/7.

---

### Câu 28: HPC tightly-coupled - loại network adapter

**Tình huống:** Legacy tightly-coupled HPC application sẽ migrate lên AWS. Cần loại network adapter nào?

**Đáp án đúng: C) Elastic Fabric Adapter (EFA)**

> **Lý do:** "Tightly-coupled" nghĩa là các node phải trao đổi dữ liệu với nhau liên tục (thường qua MPI), nên độ trễ mạng giữa các node quyết định tốc độ cả cụm. EFA là ENA cộng thêm khả năng **OS-bypass**: app MPI nói chuyện thẳng với card mạng, bỏ qua tầng mạng của hệ điều hành, cho độ trễ thấp và ổn định mà HPC cần.

**Tại sao các đáp án khác sai:**
- **A) Elastic Network Interface (ENI)** — Loại adapter cơ bản, không có tính năng HPC.
- **B) Elastic Network Adapter (ENA)** — Cung cấp Enhanced Networking với high bandwidth và low latency, nhưng không có tính năng tightly-coupled HPC như EFA.
- **D) Elastic IP Address** — Đây là static public IP address, không phải network adapter.

---

### Câu 29: ECS task cần quyền DynamoDB - chỉ task đó

**Tình huống:** ECS container instance (EC2 launch type) cần quyền write DynamoDB. Cần gán quyền chỉ cho ECS task cụ thể.

**Đáp án đúng: B) IAM policy + gán cho task qua taskRoleArn parameter**

> **Lý do:** Yêu cầu là chỉ **một task** được ghi DynamoDB. Dùng **IAM Roles for Tasks**: tạo IAM role chứa policy cho phép ghi DynamoDB, rồi khai báo ARN của **role** đó trong tham số `taskRoleArn` của task definition (hoặc override khi chạy task bằng CLI/SDK). Chỉ container của task đó nhận được quyền, các task khác trên cùng EC2 thì không.

**Tại sao các đáp án khác sai:**
- **A) Attach policy cho container instance** — Quyền sẽ áp dụng cho tất cả tasks trên instance, vi phạm nguyên tắc least privilege.
- **C) Security group cho outbound DynamoDB** — Security group kiểm soát network traffic, không phải IAM permissions.
- **D) Modify AmazonECSTaskExecutionRolePolicy** — Đây là Task Execution Role (cho container agent pull images, write logs), không phải task-level permissions.

---

### Câu 30: Disaster recovery - deploy resources sang Region thứ hai

**Tình huống:** EC2 instances chạy ở 1 Region. Khi disaster xảy ra, cần deploy resources sang Region thứ hai.

**Đáp án đúng: B) Launch EC2 từ AMI trong Region thứ hai + D) Copy AMI, specify Region thứ hai làm destination**

> **Lý do:** AMI có thể copy giữa các AWS Regions. Sau khi copy AMI sang Region thứ hai, có thể launch instances từ AMI đó. Đây là cách chuẩn để chuẩn bị disaster recovery multi-region.

**Tại sao các đáp án khác sai:**
- **A) Detach volume, copy to S3** — Không thể copy EBS volume trực tiếp sang S3 và recreate instance từ đó theo cách đơn giản.
- **C) Launch EC2 trong Region 2, copy volume từ S3** — Quy trình phức tạp và không chuẩn.
- **E) Copy EBS từ S3** — EBS volumes không được lưu trực tiếp trong S3.

---

### Câu 31: High availability cho web + database tier trong 1 AZ

**Tình huống:** Web app chạy trong public và private subnets. Web tier và database tier đều trên EC2, trong 1 AZ. Cần cung cấp HA.

**Đáp án đúng: B) EC2 Auto Scaling group + ALB spanning multiple AZs + E) New subnets trong AZ mới + migrate database sang RDS Multi-AZ**

> **Lý do:** Web tier cần Auto Scaling group + ALB trên nhiều AZ để luôn có instances running và distribute traffic. Database tier cần migrate từ EC2 sang RDS Multi-AZ để có managed database với failover tự động.

**Tại sao các đáp án khác sai:**
- **A) Subnets trong cùng AZ** — Không cung cấp HA, vẫn trong 1 AZ.
- **C) Thêm existing instances vào ASG** — Existing instances vẫn trong 1 subnet/1 AZ, không có HA.
- **D) New subnets trong AZ mới + EC2 database** — Vẫn dùng EC2 cho database, không có HA cho database layer.

---

### Câu 32: EC2 monitoring với granularity 1 phút

**Tình huống:** Load testing web application trên EC2. Cần phân tích performance với granularity 1 phút.

**Đáp án đúng: B) Enable detailed monitoring trên EC2 + dùng CloudWatch metrics**

> **Lý do:** Mặc định EC2 dùng basic monitoring (5 phút). Khi enable detailed monitoring, CloudWatch hiển thị monitoring graphs với period 1 phút. Đây là cách đơn giản và chính xác nhất.

**Tại sao các đáp án khác sai:**
- **A) CloudWatch logs to S3 + Athena** — Không cung cấp 1-minute granularity cho EC2 performance metrics.
- **C) Lambda fetch logs + CloudWatch metrics** — Không cần thiết và vẫn cần enable detailed monitoring.
- **D) CloudTrail + Athena** — CloudTrail ghi API calls, không phải performance metrics của EC2.

---

### Câu 33: Serverless image customization - cost-effective, highly available

**Tình huống:** Customers customize images qua API Gateway. Images được tạo on-demand và accessible online. Cần highly available và MOST cost-effective.

**Đáp án đúng: B) Lambda + S3 + CloudFront**

> **Lý do:** Tất cả giải pháp đều highly available. Key là cost-effective: Lambda, S3, CloudFront là fully serverless - chỉ tính tiền khi dùng. EC2 và ELB tính tiền liên tục kể cả khi không có traffic.

**Tại sao các đáp án khác sai:**
- **A) EC2 + ELB + S3** — EC2 và ELB tính phí 24/7 kể cả khi không có request.
- **C) Lambda + S3 + DynamoDB + ELB** — ELB tính phí liên tục. DynamoDB không phù hợp lưu images.
- **D) EC2 + S3 + DynamoDB + CloudFront** — EC2 tính phí liên tục, không cost-effective.

---

## AWS Database

### Điểm cần nhớ

> **Bức tranh chung:** Đề database thường đưa một "đặc điểm dữ liệu" rồi bắt chọn đúng loại DB: **key-value, phản hồi mili-giây, tải thất thường** → DynamoDB; **quan hệ (SQL), giao dịch** → RDS/Aurora; **phân tích hàng trăm TB bằng SQL** → Redshift; **cache trong RAM** → ElastiCache; **mang DB cũ lên mà không đổi schema** → dịch vụ "tương thích" (Keyspaces cho Cassandra, RDS for SQL Server cho SQL Server). Phần còn lại là các tính năng đi kèm: stream, endpoint, replica, mã hóa.

#### Nhóm A: DynamoDB và NoSQL

**DynamoDB Streams**
- **Hiểu đơn giản:** "Nhật ký thay đổi" của bảng DynamoDB: mỗi lần một item được **thêm, sửa, xóa**, một bản ghi thay đổi được đưa vào stream **theo đúng thứ tự thời gian**, giữ trong **24 giờ**.
- **Cách hoạt động:** Gắn **Lambda** đọc stream → mỗi thay đổi kích hoạt Lambda → Lambda ghi lại (vd vào S3) để làm audit/compliance.
- **⚠️ Bẫy:** CloudTrail chỉ ghi **ai gọi API gì**, không lưu nội dung item trước/sau khi đổi. Global Tables là nhân bản bảng sang nhiều Region, không phải công cụ ghi lịch sử.

**Truy cập DynamoDB từ private subnet: Gateway VPC Endpoint**
- **Hiểu đơn giản:** "Cửa sau" cho EC2 trong VPC gọi DynamoDB (hoặc S3) **không qua internet, không cần NAT**. Tạo endpoint rồi thêm một dòng vào **route table**. **Miễn phí**.
- **⚠️ Khác Interface Endpoint (PrivateLink):** Interface endpoint tạo **ENI có IP private** trong subnet, **tính phí** theo giờ + GB, dùng được cho hầu hết dịch vụ. S3 và DynamoDB hỗ trợ **cả hai** loại, nhưng app chạy trong VPC thì Gateway endpoint là rẻ và đơn giản nhất; Interface endpoint chỉ cần khi phải gọi từ on-premises.

**Amazon Keyspaces (for Apache Cassandra)**
- **Hiểu đơn giản:** Cassandra "do AWS chạy hộ", serverless, dùng **cùng ngôn ngữ truy vấn CQL và driver** của Cassandra → mang DB Cassandra lên **không phải đổi schema hay code**.
- **⚠️ Bẫy:** DynamoDB cũng là NoSQL nhưng mô hình dữ liệu và API khác Cassandra, chuyển sang phải thiết kế lại.

**Lambda + DynamoDB cho API key-value tải thất thường**
- Cả hai đều **serverless**, tự scale từ 0 tới hàng nghìn request/giây, không cần dự đoán dung lượng. Đề có "key-value", "từ 0 đến N req/s", "growth unknown" → Lambda + DynamoDB.

#### Nhóm B: RDS và Aurora

**RDS Read Replica dạng Multi-AZ**
- **Hiểu đơn giản:** **Read Replica** là bản sao chỉ-đọc để **chia tải đọc**. **Multi-AZ** là có bản standby ở AZ khác để **tự failover**. Có thể tạo **read replica dạng Multi-AZ**: replica đó cũng có standby riêng, nên vừa scale đọc vừa HA, bất kể DB gốc có Multi-AZ hay không.
- **⚠️ Bẫy:** Một replica đơn lẻ (dù đặt ở AZ khác) chỉ là một instance, chết là mất. ElastiCache là lớp cache riêng, không phải "read replica".

**Mã hóa RDS: không bật được sau khi tạo**
- RDS **không cho bật encryption trên instance đang chạy**, và replica của master không mã hóa thì cũng không mã hóa được.
- **Cách làm:** chụp **snapshot** master → **copy snapshot và bật encryption** khi copy → **restore** ra master mới đã mã hóa → tạo (cross-region) Read Replica mã hóa từ master mới.
- **⚠️ Bẫy:** Không tạo Read Replica **trực tiếp từ snapshot** được; replica luôn tạo từ một DB instance đang chạy.

**Aurora Replicas + CloudFront khi traffic tăng đột biến**
- **Aurora Replicas** nhận bớt truy vấn đọc khỏi DB chính. **CloudFront** đặt trước ALB để cache nội dung, nhiều request được trả từ edge, không chạm tới EC2 và DB.
- **⚠️ Bẫy:** WAF là bảo mật, Global Accelerator là tăng tốc đường đi (không cache), Transit Gateway là nối mạng; không cái nào giảm tải cho DB.

#### Nhóm C: Phân tích và cache

**Amazon Redshift + Redshift Spectrum**
- **Hiểu đơn giản:** **Redshift** là data warehouse cỡ petabyte, truy vấn bằng **SQL chuẩn**, nối được với các công cụ BI. **Spectrum** cho Redshift **query thẳng file trên S3** mà không cần nạp vào bảng.
- **Chọn khi đề có:** "hàng trăm TB / PB", "SQL BI tools", "một phần dữ liệu nằm trên S3".

**ElastiCache for Redis: Redis AUTH**
- **Hiểu đơn giản:** Bật **Redis AUTH** thì client phải gửi đúng **token (mật khẩu)** mới được chạy lệnh. Muốn dùng AUTH thì phải bật **mã hóa in-transit**.
- **⚠️ Bẫy:** **Security group** chỉ chặn theo IP/port, không phải mật khẩu. **IAM policy** không phải là "password" của Redis. **Directory Service** là Active Directory, không liên quan.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Ghi lại mọi thay đổi item DynamoDB | DynamoDB Streams + Lambda → S3 |
| Private subnet gọi DynamoDB/S3, không qua internet | Gateway VPC Endpoint + route table |
| Migrate Cassandra, không đổi schema | Amazon Keyspaces |
| Migrate SQL Server, managed | Amazon RDS for SQL Server |
| Container không muốn quản lý server | ECS on Fargate |
| ElastiCache Redis cần password | Redis AUTH |
| Phân tích 500TB+ bằng SQL, có dữ liệu trên S3 | Redshift + Redshift Spectrum |
| API key-value, tải từ 0 tới hàng trăm req/s | Lambda + DynamoDB |
| Scale đọc + HA cho replica | Read Replica dạng Multi-AZ |
| Replica mã hóa từ master không mã hóa | Snapshot → copy có mã hóa → master mới → replica |
| Chịu traffic tăng đột biến (web + Aurora) | Aurora Replicas + CloudFront |

---

### Câu 34: DynamoDB - ghi lại mọi thay đổi item cho compliance

**Tình huống:** Mỗi khi item trong DynamoDB table bị modify, phải lưu lại record cho compliance.

**Đáp án đúng: B) Enable DynamoDB Streams + Lambda poll stream + lưu vào S3**

> **Lý do:** DynamoDB Streams capture time-ordered sequence of item-level modifications và lưu trong log tới 24 giờ. Lambda có thể poll stream và lưu modified item data vào S3 để compliance.

**Tại sao các đáp án khác sai:**
- **A) CloudWatch Logs + Lambda** — CloudWatch Logs không tự động capture DynamoDB item changes.
- **C) CloudTrail + EC2 monitor** — CloudTrail ghi API calls, không capture nội dung item changes. EC2 là overhead không cần thiết.
- **D) DynamoDB Global Tables + Streams + S3** — Global Tables là multi-region replication, quá phức tạp và không cần thiết cho bài toán này.

---

### Câu 35: Private subnet cần query DynamoDB - không dùng public endpoint

**Tình huống:** Application trong private subnet cần query DynamoDB. Phải tránh dùng DynamoDB public endpoints.

**Đáp án đúng: B) Gateway VPC endpoint + thêm entry vào route table**

> **Lý do:** Gateway endpoint cho phép traffic đến DynamoDB (và S3) đi qua AWS private network thay vì internet. Cấu hình route table để point đến endpoint. Đây là cách EFFICIENT nhất - không cần NAT Gateway hay internet.

**Tại sao các đáp án khác sai:**
- **A) Interface VPC endpoint với ENI** — DynamoDB hiện cũng hỗ trợ Interface endpoint (PrivateLink), nhưng loại này tạo ENI và **tính phí** theo giờ + GB; với app chạy ngay trong VPC, Gateway endpoint làm được việc tương tự mà **miễn phí** và chỉ cần thêm route, nên đó mới là đáp án tối ưu.
- **C) Private DynamoDB endpoint + VPN** — VPN dùng để nối mạng on-premises với VPC, không cần cho app đã nằm trong VPC; thêm VPN chỉ tốn tiền và phức tạp.
- **D) Software VPN** — Phức tạp và không cần thiết khi có VPC endpoints.

---

### Câu 36: Migrate Cassandra + containerized SUSE Linux + SQL Server

**Tình huống:** Migrate Cassandra NoSQL + containerized SUSE Linux + Microsoft SQL Server lên AWS. Không muốn schema conversion, muốn managed services, HA.

**Đáp án đúng: C) Amazon Keyspaces + ECS Fargate + Amazon RDS for SQL Server**

> **Lý do:** Amazon Keyspaces là managed Cassandra-compatible service, migrate không cần schema conversion. ECS Fargate là serverless container platform không cần quản lý EC2. RDS for SQL Server là managed Microsoft SQL Server service với HA.

**Tại sao các đáp án khác sai:**
- **A) DynamoDB + ECS EC2 + RDS SQL Server** — DynamoDB yêu cầu schema conversion từ Cassandra. ECS EC2 không fully managed.
- **B) DynamoDB + ECS Fargate + RDS SQL Server** — DynamoDB yêu cầu schema conversion.
- **D) Keyspaces + ECS Fargate + Aurora** — Aurora là MySQL/PostgreSQL compatible, không phải SQL Server. Schema conversion cần thiết.

---

### Câu 37: ElastiCache Redis - yêu cầu password

**Tình huống:** Triển khai ElastiCache for Redis cluster. Cần yêu cầu password để truy cập database.

**Đáp án đúng: C) Redis AUTH command**

> **Lý do:** Bật Redis AUTH (kèm mã hóa in-transit) thì ElastiCache bắt client gửi đúng **token, tức mật khẩu**, trước khi cho chạy bất kỳ lệnh nào. Đây chính xác là "yêu cầu password để truy cập".

**Tại sao các đáp án khác sai:**
- **A) AWS Directory Service** — Dùng cho managed Microsoft Active Directory, không cho Redis authentication.
- **B) AWS IAM Policy** — IAM policy chỉ quyết định ai được gọi các API quản lý ElastiCache (tạo, xóa cluster...), không đặt mật khẩu cho việc kết nối và chạy lệnh Redis.
- **D) VPC Security Group** — Security Groups kiểm soát network access (IP/port), không phải application-level password.

---

### Câu 38: Phân tích 500TB dữ liệu structured + unstructured với SQL

**Tình huống:** 500TB+ data cần phân tích với SQL BI tools. Gồm structured data và unstructured data nhỏ trên S3.

**Đáp án đúng: D) Amazon Redshift + Amazon Redshift Spectrum**

> **Lý do:** Amazon Redshift là enterprise-level, petabyte scale data warehouse. Redshift Spectrum cho phép query và retrieve cả structured lẫn semi-structured data từ S3 mà không cần load vào Redshift tables. Hỗ trợ standard SQL BI tools.

**Tại sao các đáp án khác sai:**
- **A) RDS MariaDB + Athena** — RDS không scale tốt cho 500TB. Athena cho S3 nhưng không phải data warehouse solution.
- **B) DynamoDB + DAX** — DynamoDB không phải SQL database, không phù hợp cho BI analytics.
- **C) ElastiCache Redis** — Là in-memory cache, không phải analytics platform.

---

### Câu 39: API Gateway + key-value + 0-800+ req/s, 1GB data, growth unknown

**Tình huống:** New service dùng API Gateway frontend. Cần persist data với key-value requests. ~1GB data ban đầu, growth unknown. 0 đến 800+ req/s.

**Đáp án đúng: B) AWS Lambda + C) Amazon DynamoDB**

> **Lý do:** Lambda scale concurrent executions tự động để đáp ứng demand (từ 0 đến hàng nghìn). DynamoDB được thiết kế cho key-value storage, serverless, dễ scale. Cả hai phù hợp với traffic từ 0 đến 800+ req/s và data growth không xác định.

**Tại sao các đáp án khác sai:**
- **A) AWS Fargate** — Fargate chạy container không cần quản lý server, nhưng bạn vẫn phải đóng gói container và tự cấu hình số task/auto scaling; task chạy liên tục nên tốn tiền cả lúc 0 request. Lambda tự scale theo từng request và không tốn tiền khi không có request.
- **D) EC2 Auto Scaling** — Phải tự quản lý EC2, thêm máy mới mất vài phút nên phản ứng chậm với traffic tăng vọt, và luôn phải chạy ít nhất vài máy dù không có request.
- **E) Amazon RDS** — Relational database, không phải key-value. Khó scale tự động cho traffic biến động lớn.

---

### Câu 40: RDS Read Replica với HA cho PostgreSQL Multi-AZ

**Tình huống:** RDS PostgreSQL đã cấu hình Multi-AZ. Cần scale read performance và HA. Cost-effective nhất.

**Đáp án đúng: A) Create read replica as Multi-AZ DB instance**

> **Lý do:** Có thể tạo read replica dạng Multi-AZ DB instance. RDS tạo standby của replica ở AZ khác để failover. Điều này độc lập với việc source database có phải Multi-AZ hay không. Đây là cách tốt nhất vừa scale reads vừa có HA.

**Tại sao các đáp án khác sai:**
- **B) Read replica ở AZ khác** — Chỉ có 1 instance, không có HA cho read replica.
- **C) Read replica dùng ElastiCache** — ElastiCache không tạo RDS read replica, đây là separate cache layer.
- **D) Read replica cùng AZ với master** — Không có HA, và nếu AZ fail thì cả master lẫn replica đều mất.

---

### Câu 41: RDS Read Replica cần encrypt - master không encrypt

**Tình huống:** Deploy RDS Read Replica ở separate Region. Master database không encrypt nhưng data ở Region mới phải encrypt.

**Đáp án đúng: D) Encrypt snapshot từ master -> tạo encrypted master mới -> tạo encrypted cross-region Read Replica**

> **Lý do:** Không thể tạo encrypted Read Replica từ unencrypted master. Không thể enable encryption sau khi launch master. Do đó phải: (1) Snapshot master, (2) encrypt snapshot, (3) tạo new encrypted master từ snapshot, (4) tạo encrypted cross-region Read Replica từ encrypted master.

**Tại sao các đáp án khác sai:**
- **A) Enable KMS khi tạo cross-region Read Replica** — Không thể tạo encrypted Read Replica từ unencrypted master.
- **B) Encrypt snapshot -> cross-region Read Replica từ snapshot** — Không thể tạo Read Replica trực tiếp từ snapshot.
- **C) Enable encryption trên master** — Không thể enable encryption trên existing RDS instance sau khi tạo.

---

### Câu 42: Web application weather updates - resilient to sporadic traffic spikes

**Tình huống:** Web app thời tiết trên EC2 Multi-AZ ASG sau ALB với Aurora database. Cần resilient hơn với sporadic traffic spikes.

**Đáp án đúng: B) Aurora Replicas + E) CloudFront distribution trước ALB**

> **Lý do:** Aurora Read Replicas phục vụ read traffic, giảm tải cho main database. CloudFront distribution trước ALB cache content, cải thiện performance và giảm tải cho backend khi traffic tăng đột biến.

**Tại sao các đáp án khác sai:**
- **A) AWS WAF trước ALB** — WAF bảo vệ security, không cải thiện performance cho traffic spikes.
- **C) AWS Transit Gateway** — Dùng cho network connectivity giữa VPCs/accounts, không liên quan.
- **D) AWS Global Accelerator** — Tốt cho global routing, nhưng không giải quyết database bottleneck.

---

## AWS Networking & Content Delivery

### Điểm cần nhớ

> **Bức tranh chung:** Phần này xoay quanh 3 chuyện: (1) **nối data center với AWS** (Direct Connect là đường truyền riêng, VPN là đường hầm mã hóa qua internet) và nối nhiều VPC với nhau; (2) **đưa user tới đúng chỗ** theo vị trí địa lý (Route 53, Global Accelerator, CloudFront); (3) **khóa cửa sau**: chỉ cho truy cập qua CloudFront, chặn theo quốc gia hoặc IP. Ngoài ra có vài dịch vụ "nhận mặt" (AppSync, Private 5G) chỉ cần nhớ định nghĩa.

#### Nhóm A: Nối on-premises và nhiều VPC

**Backup cho Direct Connect bằng Site-to-Site VPN**
- **Hiểu đơn giản:** **Direct Connect (DX)** là đường cáp riêng từ data center tới AWS, ổn định nhưng lắp mất **vài tuần trở lên** và đắt. **Site-to-Site VPN** là đường hầm IPsec mã hóa chạy qua internet, dựng trong **vài phút/giờ**, rẻ.
- **Cách hoạt động:** Chạy song song DX và VPN, cả hai quảng bá **cùng dải IP qua BGP** (giao thức các router dùng để báo cho nhau "đường nào đi tới mạng nào"). AWS mặc định **ưu tiên DX**; DX đứt thì traffic tự chuyển sang VPN.
- **Chọn khi đề có:** "backup cho Direct Connect" + "low-cost / short-term".
- **⚠️ Bẫy:** "VPN chạy **trên** đường Direct Connect" chỉ là cách **mã hóa** traffic DX; DX đứt thì VPN đó đứt theo, không phải backup.

**Direct Connect Gateway + Transit Gateway**
- **Hiểu đơn giản:** **Transit Gateway (TGW)** là "router trung tâm" (hub) mà mọi VPC và VPN cắm vào. **Direct Connect gateway** là điểm để các kết nối DX đi vào AWS. **Gắn DX gateway với TGW** (qua một *transit VIF*) thì mọi DX dùng chung cho mọi VPC gắn vào TGW.
- **Chọn khi đề có:** "nhiều VPC dùng chung nhiều đường Direct Connect", "quản lý tập trung", "dễ mở rộng".
- **⚠️ Bẫy:** VPC Peering **không bắc cầu**: traffic từ DX không thể đi xuyên qua VPC A để sang VPC B.

#### Nhóm B: Đưa user tới đúng chỗ theo vị trí

**AWS Global Accelerator**
- **Hiểu đơn giản:** Cho bạn **2 IP tĩnh anycast** dùng chung toàn cầu; user được đón ở edge gần nhất rồi đi trên mạng riêng của AWS tới **endpoint gần/khỏe nhất** (NLB, ALB, EC2 ở nhiều Region).
- **BYOIP:** Đang có sẵn IP public của riêng mình mà không muốn đổi (vì khách đã whitelist)? **Mang dải IP đó vào Global Accelerator** (tối đa 2 dải /24) rồi chọn đúng IP cũ làm IP tĩnh của accelerator.
- **⚠️ Khác CloudFront:** Global Accelerator **không cache**, chỉ rút ngắn đường đi và cho IP cố định.

**Route 53: Geolocation vs Geoproximity**
- **Geolocation:** trả lời DNS theo **vị trí của user** (quốc gia, châu lục): user ở Pháp → luôn vào Region châu Âu. Biên giới rõ ràng nên dùng được cho **bản quyền phân phối nội dung (distribution rights)**, bản địa hóa.
- **Geoproximity:** trả lời theo **khoảng cách giữa user và resource**, có **bias** để nới rộng/thu hẹp vùng phục vụ của từng resource. Ranh giới là khoảng cách, không bám biên giới quốc gia.
- **Mẹo nhớ:** "theo **quốc gia** / luật / bản quyền" → Geolocation; "dịch chuyển bớt traffic sang resource khác theo khoảng cách" → Geoproximity.

**CloudFront cho website tĩnh và chặn theo quốc gia**
- **Hiểu đơn giản:** CloudFront là CDN, **cache nội dung ở hàng trăm edge location** gần user. Website tĩnh trên S3 + nhiều người xem toàn cầu → đặt CloudFront trước S3.
- **Geo restriction:** bật trên distribution để **cho phép (allowlist) hoặc chặn (blocklist) theo quốc gia**. Không phải viết rule hay duy trì danh sách IP → cách **dễ nhất** để chặn nước.
- **CloudFront Functions:** đoạn JavaScript nhẹ chạy ở edge trên mỗi request, rẻ (khoảng 1/6 Lambda@Edge), hợp để rewrite/redirect URL theo vị trí user.

#### Nhóm C: Khóa cửa sau, chỉ cho vào qua CloudFront

**Bảo vệ origin S3: OAI / OAC + bucket policy**
- **Hiểu đơn giản:** Cho CloudFront một "danh tính" riêng (**OAI**, bản mới hơn là **OAC: Origin Access Control**, AWS khuyên dùng OAC), rồi viết bucket policy **chỉ cho danh tính đó đọc**. User không đọc thẳng S3 được, buộc phải đi qua CloudFront.
- **Muốn giới hạn IP cho nội dung qua CloudFront:** gắn **AWS WAF web ACL** có rule IP vào **CloudFront distribution**. WAF **không gắn được vào S3 bucket**, và CloudFront **không có security group**.

**Bảo vệ origin ALB/ELB (OAI không dùng được cho ELB)**
- Cho security group của load balancer **chỉ nhận traffic từ dải IP của CloudFront**. Cách cũ: Lambda nghe SNS thông báo của AWS mỗi khi dải IP thay đổi rồi tự cập nhật security group. Cách mới gọn hơn: dùng **AWS-managed prefix list của CloudFront** trong security group (AWS tự cập nhật).
- Có thể thêm: CloudFront gửi kèm một **custom header bí mật**, ALB chỉ chấp nhận request có header đó.

#### Nhóm D: Dịch vụ "nhận mặt"

**AWS AppSync**
- **Hiểu đơn giản:** Dịch vụ **GraphQL API** được quản lý, serverless (kèm real-time Pub/Sub). Một endpoint GraphQL duy nhất gom dữ liệu từ DynamoDB, Lambda, HTTP... **Chọn khi đề có:** "GraphQL".
- **⚠️ Khác API Gateway:** API Gateway làm REST, HTTP và WebSocket API, không phải dịch vụ GraphQL.

**AWS Private 5G vs Wavelength vs Outposts**
- **Private 5G:** dựng **mạng di động (cellular) riêng** của bạn, AWS cung cấp phần cứng và phần mềm.
- **Wavelength:** đặt compute của AWS **bên trong mạng 5G của nhà mạng** để app trên điện thoại có độ trễ cực thấp; không phải mạng riêng của bạn.
- **Outposts:** đặt **rack máy chủ AWS** trong data center của bạn.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Backup rẻ, ngắn hạn cho Direct Connect | Site-to-Site VPN cùng BGP prefix |
| Nhiều VPC dùng chung nhiều đường DX | DX gateway gắn với Transit Gateway |
| Giữ IP public cũ, route tới endpoint gần nhất | Global Accelerator + BYOIP |
| Chặn/cho phép theo quốc gia, dễ nhất | CloudFront geo restriction |
| User ở vùng X phải vào Region Y (bản quyền) | Route 53 Geolocation |
| Website tĩnh S3, nhiều người xem toàn cầu | CloudFront + S3 origin |
| Rewrite/redirect URL mỗi request, rẻ, nhanh | CloudFront Functions |
| Không cho bypass CloudFront vào thẳng S3 | OAC/OAI + bucket policy |
| Không cho bypass CloudFront vào thẳng ALB | Security group chỉ nhận IP CloudFront (prefix list) |
| Giới hạn IP cho nội dung qua CloudFront | WAF web ACL gắn vào CloudFront |
| GraphQL API serverless | AWS AppSync |
| Mạng di động (cellular) riêng | AWS Private 5G |

---

### Câu 43: Direct Connect backup - low-cost, short-term

**Tình huống:** Cần giải pháp backup low-cost, short-term cho AWS Direct Connect connection.

**Đáp án đúng: B) IPSec VPN connection với cùng BGP prefix**

> **Lý do:** Đề cần backup **rẻ** và **dựng nhanh, dùng ngắn hạn**. Site-to-Site VPN chạy qua internet, tạo trong vài phút/giờ, chi phí thấp. Cho cả DX và VPN cùng quảng bá **cùng dải IP qua BGP**: AWS mặc định ưu tiên đường Direct Connect, nên bình thường traffic đi DX; khi DX đứt thì route qua DX biến mất và traffic tự chuyển sang VPN.

**Tại sao các đáp án khác sai:**
- **A) Second Direct Connect** — Đắt nhất, và lắp một đường DX mới mất vài tuần trở lên, không phải giải pháp "low-cost, short-term".
- **C) Transit Gateway + VPN backup** — Bản chất backup vẫn là VPN, thêm Transit Gateway chỉ tốn thêm phí theo giờ và phức tạp hơn mà không cần thiết.
- **D) IPSec VPN over Direct Connect link** — VPN chạy **trên chính đường DX** chỉ dùng để **mã hóa** traffic DX; DX đứt thì VPN này cũng đứt theo, nên không phải đường dự phòng.

---

### Câu 44: 3 VPCs, 2 Direct Connect, chia sẻ kết nối

**Tình huống:** 3 VPCs trong cùng Region. 2 Direct Connect connections đến 2 offices. Muốn chia sẻ với cả 3 VPCs. Đã tạo DX gateway.

**Đáp án đúng: A) Associate Direct Connect gateway với Transit Gateway**

> **Lý do:** Transit Gateway là "router trung tâm": gắn cả 3 VPC vào TGW, rồi **associate DX gateway với TGW** (qua transit VIF trên các đường DX). Khi đó cả 2 đường Direct Connect đều dùng chung cho mọi VPC gắn vào TGW, quản lý ở một chỗ, thêm VPC mới chỉ cần gắn vào TGW.

**Tại sao các đáp án khác sai:**
- **B) Associate DX gateway với virtual private gateway trong mỗi VPC** — Về kỹ thuật cách này cũng chạy được (một DX gateway gắn được VGW của nhiều VPC), nhưng phải quản lý một VGW riêng cho từng VPC và các VPC không đi được sang nhau qua đó; đề muốn mô hình tập trung, dễ mở rộng nên TGW là đáp án tốt nhất.
- **C) VPC peering + route entries** — VPC peering không bắc cầu (transitive): traffic từ DX đi vào VPC A không thể đi tiếp sang VPC B qua peering.
- **D) Transit virtual interface đến mỗi VPC** — Transit VIF không nối thẳng tới VPC; nó nối DX tới DX gateway để DX gateway gắn với Transit Gateway.

---

### Câu 45: Global Accelerator - giữ 2 IPs sẵn có, route đến endpoint gần nhất

**Tình huống:** Ứng dụng chạy ở nhiều Regions sau NLBs. Dùng 2 public IPs từ /24 address ranges và không muốn thay đổi. Users được route đến endpoint gần nhất.

**Đáp án đúng: B) Create AWS Global Accelerator + attach endpoints mỗi Region + D) Migrate cả 2 IPs vào Global Accelerator**

> **Lý do:** AWS Global Accelerator dùng static IPs làm fixed entry points. Có thể migrate tới 2 /24 IPv4 address ranges và chọn /32 IPs cụ thể khi tạo accelerator. Endpoints ở nhiều Regions giúp route users đến endpoint gần nhất.

**Tại sao các đáp án khác sai:**
- **A) Route 53 geolocation routing** — Không hỗ trợ giữ nguyên 2 IPs hiện tại.
- **C) Gán new static anycast IPs** — Bài toán yêu cầu không thay đổi IPs.
- **E) PTR records** — DNS PTR records là reverse DNS, không giải quyết routing requirements.

---

### Câu 46: Block access cho specific countries - EASIEST method

**Tình huống:** EC2 fleet sau ALB trong private subnet. Cần block access cho specific countries do copyright restrictions.

**Đáp án đúng: C) Amazon CloudFront geo restriction**

> **Lý do:** CloudFront có tính năng geo restriction (geographic restrictions) cho phép block users từ specific countries. Đây là cách EASIEST - chỉ cần enable tính năng trên CloudFront distribution.

**Tại sao các đáp án khác sai:**
- **A) Modify ALB security group** — Security groups không hiểu geographic location của IPs.
- **B) Modify EC2 security groups** — Tương tự, security groups không filter theo country.
- **D) Network ACL với IP ranges** — Phải manually maintain danh sách IP ranges theo country, rất khó và không hiệu quả.

---

### Câu 47: Geolocation routing cho distribution rights

**Tình huống:** EC2 sau ALB ở nhiều Regions. Distribution rights yêu cầu users ở different geographies phải được served từ specific regions.

**Đáp án đúng: A) Route 53 geolocation routing policy**

> **Lý do:** Geolocation routing cho phép chọn resources serve traffic dựa trên geographic location của users. Có thể dùng geolocation routing để hạn chế distribution của content chỉ đến locations có distribution rights.

**Tại sao các đáp án khác sai:**
- **B) Geoproximity routing** — Route theo **khoảng cách** giữa user và resource (có thể chỉnh bias), ranh giới không bám theo biên giới quốc gia; user ở sát biên giới có thể bị đưa sang Region của nước khác, nên không đảm bảo được distribution rights.
- **C) CloudFront + WAF** — WAF bảo vệ web exploits, không hỗ trợ directing users đến different content theo geography.
- **D) ALB multi-Region routing** — Không có tính năng multi-Region routing trên ALB.

---

### Câu 48: Static website S3 - large views globally

**Tình huống:** Tổ chức chia sẻ updates trên static webpages từ S3. Nhiều lượt xem toàn cầu. Cần efficient solution.

**Đáp án đúng: D) Amazon CloudFront với S3 bucket làm origin**

> **Lý do:** CloudFront cache files ở edge locations trên toàn thế giới, cải thiện performance cho users toàn cầu bằng cách serve content từ location gần nhất.

**Tại sao các đáp án khác sai:**
- **A) Presigned URLs** — Dùng để restrict access, không cải thiện performance cho large views.
- **B) Cross-Region replication** — Không cung cấp mechanism để direct users đến copy gần nhất.
- **C) Route 53 geoproximity** — Không kèm giải pháp lưu nhiều bản copies ở các geographic locations.

---

### Câu 49: CloudFront Functions - dynamic URL routing

**Tình huống:** CloudFront distribution trước web server global. Cần route user đến URL mới theo vị trí bằng script, mỗi request. Cần extremely low latency và low cost.

**Đáp án đúng: B) CloudFront Functions tại Edge Location**

> **Lý do:** CloudFront Functions chạy lightweight JavaScript tại edge locations với latency cực thấp. Chi phí khoảng 1/6 Lambda@Edge. Phù hợp cho lightweight manipulation như URL routing/rewriting.

**Tại sao các đáp án khác sai:** (xem Câu 22 - câu hỏi tương đương)

---

### Câu 50: Restrict CloudFront - users không bypass qua ELB

**Tình huống:** EC2 sau ELB, content qua CloudFront. Cần ngăn users bypass CloudFront và truy cập thẳng qua ELB.

**Đáp án đúng: D) VPC Security Group cho ELB + Lambda tự động update CloudFront IP ranges**

> **Lý do:** Muốn user không vào thẳng ELB thì ELB chỉ được nhận traffic **đến từ CloudFront**. Trong các đáp án, cách làm được là: security group của ELB chỉ allow **dải IP mà CloudFront dùng để gọi về origin**. Dải IP này thay đổi theo thời gian; AWS gửi thông báo qua một SNS topic mỗi khi đổi, nên dùng Lambda subscribe topic đó để tự cập nhật security group. (Hiện nay có cách gọn hơn: dùng **AWS-managed prefix list của CloudFront** trong security group, AWS tự cập nhật nên không cần Lambda; hoặc cho CloudFront gửi custom header bí mật và ALB chỉ nhận request có header đó.)

**Tại sao các đáp án khác sai:**
- **A) Origin Access Identity (OAI)** — OAI chỉ dùng cho origin là **S3 bucket**, không áp dụng được cho ELB.
- **B) Signed URLs/cookies** — Chỉ kiểm soát **ai** được xem nội dung qua CloudFront; ELB vẫn mở public, user gọi thẳng địa chỉ ELB là bỏ qua được CloudFront.
- **C) Network ACL** — NACL giới hạn số rule rất ít, không chứa nổi danh sách dải IP dài của CloudFront, và không tự cập nhật khi dải IP thay đổi.

---

### Câu 51: AWS Private 5G

**Tình huống:** Telecom company cần build private cellular network với sự hỗ trợ của AWS.

**Đáp án đúng: C) AWS Private 5G**

> **Lý do:** AWS Private 5G là managed service giúp dễ dàng deploy, operate, và scale private cellular network của riêng bạn, với hardware và software do AWS cung cấp.

**Tại sao các đáp án khác sai:**
- **A) AWS Wavelength** — Đưa AWS compute và storage đến 5G networks của carriers, không phải để build private cellular network.
- **B) AWS Outposts** — Đưa AWS infrastructure on-premises, không phải cellular network.
- **D) AWS CloudHSM** — Hardware Security Module cho cryptographic operations.

---

### Câu 52: AWS AppSync cho GraphQL API

**Tình huống:** Serverless microservices web application cần GraphQL API làm single entry point.

**Đáp án đúng: C) AWS AppSync**

> **Lý do:** AWS AppSync là serverless GraphQL và Pub/Sub API service, đơn giản hóa xây dựng modern web và mobile applications.

**Tại sao các đáp án khác sai:**
- **A) API Gateway** — Hỗ trợ REST và HTTP APIs, không native GraphQL.
- **B) Amazon Athena** — Query service cho S3, không phải API gateway.
- **D) AWS Lambda** — Function compute, cần kết hợp với API Gateway/AppSync để tạo API endpoint.

---

### Câu 53: IP restrictions cho CloudFront + S3 origin

**Tình huống:** Website trên EC2 với IP restrictions. Migrate static content lên S3 làm CloudFront origin. Cần giữ nguyên IP restrictions.

**Đáp án đúng: A) OAI + bucket policy chỉ OAI đọc được + D) AWS WAF web ACL với IP restrictions gắn vào CloudFront**

> **Lý do:** Cần chặn 2 lối: (1) **vào thẳng S3**: tạo OAI cho CloudFront và viết bucket policy chỉ cho OAI đọc, nên mọi request phải đi qua CloudFront; (2) **qua CloudFront nhưng từ IP không được phép**: gắn WAF web ACL có rule IP vào CloudFront distribution. (Hiện nay AWS khuyên dùng **OAC**, bản thay thế mới của OAI; trên đề thi cũ vẫn thấy OAI.)

**Tại sao các đáp án khác sai:**
- **B) OAI + presigned URLs cho OAI** — Presigned URLs không thể limit access đến OAI.
- **C) WAF ACL gắn vào S3 bucket** — Web ACL phải gắn vào CloudFront, không phải S3.
- **E) Gắn security group vào CloudFront** — Không thể gắn security group vào CloudFront distribution.

---

## AWS Security, Identity, & Compliance

### Điểm cần nhớ

> **Bức tranh chung:** Có 2 tầng "lọc" cần phân biệt: **tầng mạng trong VPC** (Security Group, NACL: lọc theo IP, port) và **tầng ứng dụng web** (AWS WAF: đọc được nội dung request HTTP, đếm tốc độ request, chặn IP ngay tại CloudFront/ALB). Thêm vào đó là **quyền truy cập dữ liệu** (S3 Access Points, SCP). Hầu hết câu hỏi chỉ cần chọn đúng tầng cho đúng việc.

#### Nhóm A: Lọc traffic trong VPC

**Security Group tham chiếu Security Group**
- **Hiểu đơn giản:** Security Group (SG) là "tường lửa gắn trên từng máy", **chỉ có rule allow**, stateful (cho chiều vào thì chiều trả về tự được phép). Trong rule, nguồn có thể là **một SG khác** thay vì dải IP.
- **Ví von:** Thay vì ghi danh sách tên từng nhân viên được vào phòng server (IP thay đổi liên tục), bạn ghi "ai đeo thẻ phòng App thì được vào". Nhân viên mới nhận thẻ là tự vào được.
- **Chọn khi đề có:** "chỉ cho tier A gọi tier B", "instance launch/terminate liên tục (Auto Scaling)" → inbound rule của SG database chọn nguồn là **SG của application tier**.
- **⚠️ Khác NACL:** NACL gắn ở **subnet**, có cả allow và deny, stateless, chỉ lọc theo dải IP; không "biết" máy nào thuộc tier nào.

#### Nhóm B: Bảo vệ ứng dụng web bằng AWS WAF

**AWS WAF (Web Application Firewall)**
- **Hiểu đơn giản:** Tường lửa tầng HTTP gắn vào **CloudFront, ALB, API Gateway, AppSync**... (không gắn được vào S3, EC2 hay NLB). Bạn tạo **web ACL** gồm các rule: chặn SQL injection, chặn IP, chặn theo quốc gia, giới hạn tốc độ.
- **Rate-based rule:** đếm số request **của mỗi IP** trong một khoảng thời gian (mặc định 5 phút); IP nào vượt ngưỡng thì **tự động bị chặn** tới khi giảm xuống. Đây là cách giảm tác động **DDoS tầng ứng dụng (HTTP flood)**.
- **IP set match:** danh sách IP/dải IP để **chặn hoặc cho phép**. Có một IP độc hại cụ thể → thêm vào IP set trong WAF đang dùng.
- **⚠️ Bẫy:** Khi app nằm sau CloudFront/ALB, NACL và SG của EC2 chỉ thấy IP của CloudFront/ALB, **không thấy IP thật của client**, nên không chặn được IP độc hại ở đó. Phải chặn ở WAF. Ngoài ra SG không có rule deny.
- **Mẹo nhớ:** DDoS tầng mạng (layer 3/4) đã có **AWS Shield Standard** bảo vệ miễn phí, tự động.

#### Nhóm C: Quyền truy cập dữ liệu S3

**S3 Access Points (+ SCP)**
- **Hiểu đơn giản:** Thay vì nhồi quyền của 20 team vào **một** bucket policy khổng lồ, tạo **mỗi team một access point** (một "cổng vào" riêng có tên và policy riêng) trỏ vào cùng bucket. Mỗi team chỉ thấy và làm được đúng phần của mình.
- **SCP (Service Control Policy)** trong AWS Organizations đặt **giới hạn quyền tối đa cho cả account**: dù IAM trong account cho phép, SCP cấm thì vẫn bị cấm.
- **Chọn khi đề có:** "nhiều team/account cần quyền khác nhau trên cùng bucket", "least privilege", "đơn giản để quản lý".

**OAI / OAC cho S3 sau CloudFront**
- Cho CloudFront một danh tính riêng và bucket policy chỉ cho danh tính đó đọc, để user không vào thẳng S3 được. **OAC** là bản mới AWS khuyên dùng, **OAI** là bản cũ (xem thêm phần Networking).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| DB chỉ nhận traffic từ app tier, instance thay đổi liên tục | SG của DB tham chiếu SG của app |
| 20 team cần quyền khác nhau trên 1 bucket | S3 Access Points (+ SCP) |
| Giảm tác động DDoS trên ALB | WAF rate-based rule gắn vào ALB |
| Chặn một IP độc hại khi đã có WAF | Thêm IP set match vào WAF |
| Không cho bypass CloudFront vào thẳng S3 | OAC / OAI + bucket policy |

---

### Câu 54: Database security group - chỉ allow traffic từ application tier

**Tình huống:** Application tier trong Auto Scaling group viết vào RDS MySQL. Cần restrict database tier chỉ nhận traffic từ application tier. Instances launch/terminate liên tục.

**Đáp án đúng: A) Configure database security group chỉ allow traffic từ application security group**

> **Lý do:** Reference một security group khác trong inbound rule của database security group là cách tốt nhất. Khi instances trong application tier được launch/terminate, chúng tự động vào/ra application security group. Database chỉ nhận traffic từ instances thuộc application security group, bất kể IP thay đổi.

**Tại sao các đáp án khác sai:**
- **B) Allow only port 3306** — Không restrict theo source, bất kỳ IP nào cũng có thể kết nối port 3306.
- **C) NACL deny all except 3306** — Không restrict theo source IP cụ thể của application tier.
- **D) NACL allow from application subnet** — Allow toàn bộ subnet, không restrict chỉ application instances.

---

### Câu 55: S3 Access Points cho 20 teams với permissions khác nhau

**Tình huống:** S3 bucket với financial records. 20 teams cần permissions khác nhau. 20 accounts trong AWS Organizations.

**Đáp án đúng: C) S3 Access Points với access policies riêng cho mỗi team + SCPs trong AWS Organizations**

> **Lý do:** S3 Access Points đơn giản hóa data access bằng cách tạo access control policies riêng cho từng access point. SCPs trong Organizations kiểm soát quyền ở account level. Đây là giải pháp đơn giản nhất theo least privilege.

**Tại sao các đáp án khác sai:**
- **A) New Organizations + OU + permissions** — Tạo Organizations mới là không cần thiết khi đã có sẵn.
- **B) Sao chép items sang buckets mới** — Tốn kém chi phí lưu trữ và phức tạp để quản lý.
- **D) IAM Role cho mỗi user** — Quản lý phức tạp với số lượng users lớn.

---

### Câu 56: AWS WAF để chống DDoS trên ALB

**Tình huống:** EC2 sau ALB. Cần improve security posture và minimize DDoS impact.

**Đáp án đúng: A) AWS WAF ACL với rate-based rules gắn vào ALB**

> **Lý do:** Rate-based rule đếm số request của **mỗi IP nguồn** trong một khoảng thời gian (mặc định 5 phút) và **tự động chặn** IP vượt ngưỡng. Gắn web ACL này vào ALB là cách được quản lý sẵn, không cần code, để giảm tác động của DDoS tầng HTTP.

**Tại sao các đáp án khác sai:**
- **B) Custom Lambda monitors + modifies NACL** — Phải tự viết và vận hành Lambda giám sát traffic; NACL có rất ít rule nên không chặn nổi hàng loạt IP tấn công; phản ứng chậm hơn WAF vốn chặn ngay trên từng request.
- **C) VPC Flow Logs + Athena** — Athena không thể block DDoS attacks, chỉ analyze logs.
- **D) ALB access logs + CloudWatch + Lambda** — Access logs xuất ra S3, không phải CloudWatch. Security groups không support deny rules cho specific IPs.

---

### Câu 57: AWS WAF block malicious IP

**Tình huống:** Website EC2 sau ALB với CloudFront. Đang dùng WAF chống SQL injection. Phát hiện malicious IP cần block.

**Đáp án đúng: B) Modify AWS WAF configuration - thêm IP match condition để block malicious IP**

> **Lý do:** IP match condition (IP set match statement) inspect IP address của web request origin và so với set of IPs/address ranges. Dùng để allow hoặc block web requests dựa trên origin IP.

**Tại sao các đáp án khác sai:**
- **A) Modify NACL trên CloudFront** — CloudFront không có NACL, đây là VPC concept.
- **C) NACL cho EC2 instances** — Request đi qua CloudFront rồi ALB mới tới EC2, nên ở subnet của EC2, IP nguồn là IP của ALB chứ không phải IP thật của kẻ tấn công; NACL ở đây không chặn được IP đó.
- **D) Security group cho EC2** — Security group chỉ có rule allow, không có rule deny; và cũng chỉ thấy IP của ALB, không thấy IP thật của client.

---

## AWS Cloud Architecture & Design

### Điểm cần nhớ

> **Bức tranh chung:** Disaster Recovery (DR) là kế hoạch "nếu cả Region/data center sập thì làm sao chạy lại". Hai thước đo: **RTO** (Recovery Time Objective: mất **bao lâu** để chạy lại) và **RPO** (Recovery Point Objective: chấp nhận **mất bao nhiêu dữ liệu**, tính bằng thời gian). 4 chiến lược xếp theo thứ tự: càng chuẩn bị sẵn nhiều ở site DR thì càng **phục hồi nhanh** nhưng càng **đắt**.

**Backup and restore**
- **Hiểu đơn giản:** Chỉ cất **bản backup** (snapshot, AMI, dữ liệu trên S3) ở site DR, **không có gì đang chạy**. Thảm họa xảy ra mới dựng hạ tầng và restore.
- RTO/RPO **cao** (hàng giờ), chi phí **thấp nhất**.

**Pilot light**
- **Hiểu đơn giản:** Chỉ **phần lõi** (thường là database, được đồng bộ dữ liệu liên tục) luôn chạy ở site DR; các phần khác (app server...) **tắt sẵn**, khi có sự cố mới bật lên và scale.
- **Ví von:** Ngọn lửa mồi của bếp gas: chỉ cháy nhỏ, cần thì vặn to lên ngay.
- RTO cỡ hàng chục phút (có thể tới vài giờ). **Chọn khi đề có:** "chỉ **core services** được replicate", "phần còn lại tắt".

**Warm standby**
- **Hiểu đơn giản:** **Toàn bộ hệ thống** đã chạy ở site DR nhưng **thu nhỏ** (ít máy, máy nhỏ), xử lý được request ngay; sự cố thì chỉ cần scale lên.
- RTO **vài phút**. **⚠️ Khác Pilot light:** warm standby là **mọi thành phần đều đang chạy** (bản nhỏ), pilot light thì chỉ phần lõi chạy.

**Multi-site (Hot standby / active-active)**
- **Hiểu đơn giản:** **Hai bản production đầy đủ** chạy song song ở hai nơi, cùng phục vụ user.
- RTO **gần bằng 0**, chi phí **cao nhất**.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Rẻ nhất, chấp nhận RTO hàng giờ | Backup and restore |
| Chỉ core services replicate, phần còn lại tắt | Pilot light |
| Hệ thống đầy đủ nhưng thu nhỏ, luôn chạy | Warm standby |
| RTO gần 0, chạy song song cả hai nơi | Multi-site (active-active) |

---

### Câu 58: DR strategy - core services replicated, các service khác tắt

**Tình huống:** Limited set of core services được replicate đến DR site để seamlessly takeover khi disaster. Các service khác tắt.

**Đáp án đúng: B) Pilot light**

> **Lý do:** Pilot light chỉ replicate một phần nhỏ IT infrastructure cho core services. Cloud environment seamlessly takeover khi disaster. Một phần nhỏ infrastructure luôn chạy và sync mutable data, phần còn lại tắt và chỉ dùng khi test.

**Tại sao các đáp án khác sai:**
- **A) Backup and restore** — Không có gì running trước disaster, chỉ restore từ backup. RTO cao nhất.
- **C) Warm standby** — Scaled-down nhưng fully functional system luôn chạy, không chỉ core services.
- **D) Multi-site** — Full production environment chạy ở cả hai sites simultaneously.

---

## AWS Machine Learning

### Điểm cần nhớ

> **Bức tranh chung:** Làm một ứng dụng ML cần 2 thứ: **chỗ để build/train/deploy model** và **dữ liệu**. Đề hay bắt bẫy bằng các dịch vụ tên na ná nhau ("Data Exchange" và "DataSync"), hoặc bằng phương án tự dựng trên EC2 khi đề đòi "managed".

**Amazon SageMaker**
- **Hiểu đơn giản:** "Xưởng ML trọn gói" được quản lý: notebook để viết code, chạy **train** trên cụm máy do AWS tự bật/tắt, rồi **deploy** model thành endpoint gọi được qua API. Không phải tự cài và quản lý server.
- **Chọn khi đề có:** "build, train, deploy model", "managed ML".
- **⚠️ Bẫy:** **AMI cài sẵn TensorFlow (Deep Learning AMI)** chỉ là ảnh máy EC2 có sẵn thư viện; bạn vẫn phải tự quản lý EC2, không phải managed service.

**AWS Data Exchange**
- **Hiểu đơn giản:** "Chợ dữ liệu": nơi **tìm, đăng ký (subscribe) và dùng dataset của bên thứ ba** (dữ liệu thời tiết, tài chính, y tế...) ngay trên AWS.
- **Chọn khi đề có:** "**third-party data**", "dữ liệu từ nhà cung cấp bên ngoài".

**AWS DataSync (để loại trừ)**
- **Hiểu đơn giản:** Công cụ **chép dữ liệu của chính bạn** từ chỗ này sang chỗ khác (on-premises ↔ S3/EFS/FSx). Nó **không cung cấp** dữ liệu của bên thứ ba.
- **Mẹo nhớ:** Data**Exchange** = **trao đổi/mua** dữ liệu; Data**Sync** = **đồng bộ/chép** dữ liệu.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Build/train/deploy model, managed | Amazon SageMaker |
| Cần dataset của bên thứ ba | AWS Data Exchange |
| Chép dữ liệu của mình lên AWS | AWS DataSync |

---

### Câu 59: ML application cho weather prediction với third-party data

**Tình huống:** Xây dựng ML application để predict thời tiết dùng telemetry data. Cần managed services và third-party data.

**Đáp án đúng: D) Amazon SageMaker + AWS Data Exchange**

> **Lý do:** Amazon SageMaker cho phép build, train và deploy ML models (managed service). AWS Data Exchange cung cấp access đến third-party datasets (bao gồm telemetry data).

**Tại sao các đáp án khác sai:**
- **A) SageMaker + AWS DataSync** — DataSync là data TRANSFER service (move data between storage), không phải marketplace cho third-party data.
- **B) TensorFlow AMI + DataSync** — TensorFlow AMI không phải managed service. DataSync không đúng purpose.
- **C) TensorFlow AMI + Data Exchange** — TensorFlow AMI không phải managed service, tăng operational overhead.

---

## AWS Management & Governance

### Điểm cần nhớ

> **Bức tranh chung:** Công ty lớn thường không dùng một account AWS mà dùng **nhiều account** (mỗi phòng ban/môi trường một account) để tách quyền và chi phí. AWS Organizations là "cái khung" gom các account lại; Control Tower là "bộ dựng sẵn" trên khung đó theo best practice. Ngoài ra có dịch vụ quản lý **license phần mềm** cho môi trường hybrid.

**AWS Organizations + SCP**
- **Hiểu đơn giản:** Gom nhiều account vào một tổ chức, chia thành các **OU** (Organizational Unit, như "thư mục" chứa account), gộp hóa đơn. **SCP** (Service Control Policy) đặt **giới hạn quyền tối đa** cho cả account/OU: IAM trong account cho phép mà SCP cấm thì vẫn bị cấm.
- **Chuyển account sang tổ chức khác:** account **rời** tổ chức cũ (hoặc bị management account cũ gỡ ra) rồi **chấp nhận lời mời** của tổ chức mới, làm qua console/CLI/API của Organizations. Tài nguyên trong account giữ nguyên, không phải tạo account mới.

**AWS Control Tower (Landing Zone)**
- **Hiểu đơn giản:** Dựng **tự động** một môi trường nhiều account theo best practice của AWS, gọi là **landing zone**: tạo sẵn Organizations, các account dùng chung (log, audit), đăng nhập tập trung (identity, federated access), và **guardrails/controls** (các luật bảo mật áp sẵn bằng SCP và AWS Config).
- **Account Factory:** tạo account mới cho phòng ban theo khuôn mẫu, đã gắn sẵn guardrails.
- **Chọn khi đề có:** "nhiều phòng ban / nhiều account", "setup nhanh theo best practice", "governance", "least privilege cho từng team".
- **⚠️ Bẫy:** "Landing zone" là khái niệm của **Control Tower**. Tự ghép Organizations + SCP + CloudFormation cũng làm được nhưng phải tự dựng, tốn công hơn.

**AWS License Manager**
- **Hiểu đơn giản:** Theo dõi và kiểm soát **license phần mềm** (Microsoft, Oracle, SAP, IBM...) đang dùng **trên AWS lẫn on-premises**, đặt luật để không dùng vượt số license đã mua.
- **⚠️ Bẫy:** Secrets Manager (cất mật khẩu), KMS (khóa mã hóa), S3 Object Lock (chống xóa dữ liệu) đều không liên quan tới license.

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Nhiều phòng ban, mỗi bên một account, setup theo best practice | AWS Control Tower (landing zone) |
| Giới hạn quyền tối đa cho cả account | SCP trong AWS Organizations |
| Chuyển account sang Organization khác | Organizations: rời tổ chức cũ → nhận lời mời tổ chức mới |
| Quản lý license phần mềm, hybrid | AWS License Manager |

---

### Câu 60: Multi-department migration với least privilege per team

**Tình huống:** Tổ chức tài chính nhiều phòng ban muốn migrate lên AWS. Mỗi phòng ban cần AWS account riêng với limited access theo least privilege.

**Đáp án đúng: B) Landing Zone trong AWS Control Tower**

> **Lý do:** AWS Control Tower tự động setup landing zone dùng best practices blueprints cho identity, federated access và account structure. Cho phép department administrators tạo member accounts và networking mới, với AWS power user permissions.

**Tại sao các đáp án khác sai:**
- **A) CloudFormation + IAM roles** — Không cung cấp automated landing zone setup với governance built-in.
- **C) AWS Organizations + SCPs + CloudFormation** — Không có automated onboarding và guardrails như Control Tower.
- **D) Landing Zone trong AWS Organizations** — Landing Zone là tính năng của Control Tower, không phải Organizations.

---

### Câu 61: Software license management - hybrid cloud

**Tình huống:** Công ty đang shift sang AWS cloud, gặp khó khăn quản lý software licenses. Muốn hybrid (cloud + on-premises).

**Đáp án đúng: C) AWS License Manager**

> **Lý do:** AWS License Manager giúp quản lý software licenses từ các vendors như Microsoft, SAP, Oracle, và IBM across AWS và on-premises environments. Hỗ trợ hybrid cloud setup.

**Tại sao các đáp án khác sai:**
- **A) AWS Secrets Manager** — Lưu trữ secrets/credentials, không phải software license management.
- **B) AWS KMS** — Key Management Service cho encryption keys, không phải software licenses.
- **D) S3 với governance lock** — S3 Object Lock bảo vệ data, không phải license management platform.

---

## AWS Migration & Transfer

### Điểm cần nhớ

> **Bức tranh chung:** Câu hỏi migration gần như luôn là bài toán **"bao nhiêu dữ liệu, đường truyền nhanh cỡ nào, có bao nhiêu thời gian"**. Dữ liệu quá lớn so với băng thông → **chở bằng thiết bị vật lý** (Snowball). Băng thông đủ → **chép qua mạng** (DataSync cho file, DMS cho database). Cần kết nối riêng gấp → **VPN ngay**, Direct Connect thì phải chờ lắp.

**AWS Snowball Edge**
- **Hiểu đơn giản:** AWS gửi tới một **thiết bị lưu trữ cứng cáp**; bạn chép dữ liệu vào tại chỗ, gửi trả AWS, AWS nạp dữ liệu vào **S3**. Không tốn băng thông internet.
- **Chọn khi đề có:** "hàng chục TB trở lên", "băng thông hạn chế", "chép qua mạng mất quá lâu".

**SCT + Snowball Edge + DMS (migrate database lớn)**
- **SCT** (Schema Conversion Tool): chuyển đổi schema giữa các loại DB, và có **data extraction agent** để **trích dữ liệu ra** khỏi DB nguồn.
- **DMS** (Database Migration Service): **nạp dữ liệu vào DB đích** (và có thể đồng bộ tiếp các thay đổi).
- **Quy trình:** SCT trích dữ liệu → chép vào Snowball Edge → gửi về AWS → dữ liệu vào S3 → DMS nạp từ S3 vào DB đích (vd DynamoDB).
- **⚠️ Bẫy:** Bước **trích dữ liệu** là việc của **SCT**, không phải DMS.

**Direct Connect vs VPN khi cần kết nối gấp**
- **Direct Connect:** đường truyền riêng, ổn định, nhưng lắp đặt thường **mất hơn 1 tháng**.
- **Site-to-Site VPN:** dựng trong vài phút/giờ qua internet, có mã hóa.
- **Pattern hay gặp:** cần chuyển nhiều TB trong 1 tháng + cần kết nối riêng an toàn → **Snowball** chở dữ liệu, **VPN** dùng ngay, **đặt Direct Connect** để dùng lâu dài khi lắp xong.

**AWS DataSync**
- **Hiểu đơn giản:** Chép dữ liệu **online** tự động từ file share **NFS/SMB** (kể cả Windows file server) lên S3, EFS, FSx; chạy qua internet hoặc **Direct Connect**; có lịch, kiểm tra dữ liệu, tối ưu băng thông.
- **⚠️ Khác Snowball:** DataSync đi **qua mạng**, Snowball là **chở thiết bị** (offline). Đề có "tự động hóa qua Direct Connect" → DataSync.

**Chuyển AWS account sang Organization khác**
- Không cần tạo account mới hay di chuyển tài nguyên: account rời tổ chức cũ rồi nhận lời mời của tổ chức mới, làm ngay trong **AWS Organizations** (console, CLI hoặc API).

#### 🔑 Đọc đề → chọn gì

| Từ khóa trong đề | Chọn |
|---|---|
| Database rất lớn, băng thông hạn chế, vài tuần | SCT (trích) + Snowball Edge + DMS (nạp) |
| Nhiều TB trong 1 tháng + cần kết nối riêng ngay | Snowball + VPN, đặt Direct Connect sau |
| File share SMB/NFS lên S3 qua mạng, tự động | AWS DataSync |
| Dữ liệu quá lớn cho đường truyền | Snowball Edge |
| Chuyển account sang Organization khác | AWS Organizations (rời → nhận lời mời) |

---

### Câu 62: Migrate 50TB MongoDB - bandwidth hạn chế

**Tình huống:** MongoDB 50TB cần migrate lên DynamoDB trong vài tuần. Database quá lớn cho internet bandwidth.

**Đáp án đúng: B) SCT extract + AWS Snowball Edge + DMS migrate**

> **Lý do:** AWS DMS có thể dùng Snowball Edge và S3 để migrate large databases nhanh hơn. Quy trình: (1) SCT extract data locally load vào Snowball Edge, (2) Ship Snowball về AWS, (3) Snowball tự động load data vào S3, (4) DMS migrate từ S3 đến DynamoDB target.

**Tại sao các đáp án khác sai:**
- **A) Direct Connect** — Lead times thường > 1 tháng, không kịp timeframe "vài tuần".
- **C) Enable compression + DMS** — Bandwidth vẫn là bottleneck ngay cả với compression.
- **D) DMS extract to Snowball** — SCT (Schema Conversion Tool) phải thực hiện extraction, không phải DMS.

---

### Câu 63: 50TB data migration + secure private connection trong 1 tháng

**Tình huống:** Công ty cần migrate 50TB data lên AWS trong 1 tháng. Cần secure, reliable, private connection.

**Đáp án đúng: B) Snowball để migrate data + VPN ngay + order Direct Connect sau**

> **Lý do:** Direct Connect cung cấp kết nối secure, reliable, private nhưng thời gian setup thường > 1 tháng. Dùng Snowball để migrate 50TB nhanh trong 1 tháng. Dùng VPN ngay để có secure private access trong khi chờ Direct Connect.

**Tại sao các đáp án khác sai:**
- **A) Direct Connect ngay** — Lead time thường > 1 tháng, không kịp.
- **C) VPN gateway migrate data** — VPN bandwidth không đủ để migrate 50TB trong 1 tháng reliably.
- **D) VPN CloudHub** — CloudHub là hub-spoke VPN topology cho multiple sites, không phải data migration solution.

---

### Câu 64: Windows SMB data - migrate lên S3 qua Direct Connect

**Tình huống:** Large amount of Windows SMB file share data on-premises. Muốn move vào S3, automate migration qua Direct Connect.

**Đáp án đúng: D) AWS DataSync**

> **Lý do:** AWS DataSync move large amounts of data online giữa on-premises storage và S3. Hỗ trợ SMB file servers làm source. Tự động hóa scripting copy jobs, scheduling, monitoring, validation và tối ưu network.

**Tại sao các đáp án khác sai:**
- **A) AWS Database Migration Service** — DMS dùng cho migrating databases, không phải file shares.
- **B) AWS CloudFormation** — Infrastructure as Code tool, không phải data migration tool.
- **C) AWS Snowball** — Hardware device cho offline migration, không automate migration over Direct Connect.

---

### Câu 65: Di chuyển AWS account sang AWS Organization khác

**Tình huống:** Công ty divest một business unit, cần move AWS account đó sang AWS Organization khác.

**Đáp án đúng: D) Migrate account dùng AWS Organizations console**

> **Lý do:** Một account AWS có thể chuyển thẳng sang Organization khác mà không phải tạo lại: account đó **rời tổ chức cũ** (hoặc được management account cũ gỡ ra), sau đó management account của **tổ chức mới gửi lời mời** và account **chấp nhận**. Cần quyền root hoặc IAM phù hợp trên account được chuyển và các management account. Mọi tài nguyên vẫn nằm nguyên trong account đó, không phải di chuyển gì.

**Tại sao các đáp án khác sai:**
- **A) Tạo new account + migrate resources** — Không cần tạo account mới, có thể migrate account hiện tại trực tiếp.
- **B) Tạo new account + AWS Resource Access Manager** — Không cần, có thể migrate trực tiếp.
- **C) Migrate qua AWS CloudFormation** — CloudFormation không cần thiết cho việc này. Dùng Organizations API, CLI, hoặc console.

---

## Bảng Tóm Tắt Nhanh

### So sánh S3 Storage Classes

| Storage Class | Use Case | Availability | Min Duration | Retrieval Fee |
|---|---|---|---|---|
| S3 Standard | Dữ liệu ngắn hạn / không biết access | 99.99% | Không | Không |
| S3 Standard-IA | Ít truy cập nhưng cần ngay | 99.9% | 30 ngày | Có |
| S3 One Zone-IA | Ít truy cập, tolerate loss | 99.5% | 30 ngày | Có |
| S3 Intelligent-Tiering | Access pattern không biết | 99.9% | Không | Không (monitoring fee) |
| S3 Glacier Instant | Archives, retrieval milliseconds | 99.9% | 90 ngày | Có |
| S3 Glacier Flexible | Archives, retrieval 1-5 min (Expedited) | 99.99% | 90 ngày | Có |
| S3 Glacier Deep Archive | Long-term, retrieval 12+ giờ | 99.99% | 180 ngày | Có |

---

### So sánh các Message/Streaming Services

| Service | Protocol | Ordering | Use Case |
|---|---|---|---|
| Amazon SQS Standard | Proprietary | Best-effort | Decoupling, async processing |
| Amazon SQS FIFO | Proprietary | Guaranteed | Ordered processing, 3000 msg/s with batching |
| Amazon SNS | Proprietary | Không (SNS FIFO topic: có) | Pub/Sub, fan-out, trigger Lambda |
| Amazon MQ | MQTT, AMQP, STOMP, JMS | Depends | Migrate existing message broker (no rewrite) |
| Kinesis Data Streams | AWS | Per shard/partition | Real-time streaming, ordered per partition key |
| Kinesis Firehose | AWS | N/A | Load streaming data to S3/Redshift/OpenSearch |

---

### So sánh DR Strategies (chi phí tăng dần, RTO giảm dần)

| Strategy | Mô tả | RTO | Chi phí |
|---|---|---|---|
| Backup & Restore | Chỉ backup data, restore khi cần | Hàng giờ | Thấp nhất |
| Pilot Light | Core services running, phần còn lại tắt | Phút - vài giờ | Thấp |
| Warm Standby | Scaled-down fully functional system | Phút | Trung bình |
| Multi-Site/Hot | Full production ở cả hai sites | Gần zero | Cao nhất |

---

### So sánh Network Adapters cho EC2

| Adapter | Use Case | Key Feature |
|---|---|---|
| ENI (Elastic Network Interface) | General purpose networking | Basic adapter |
| ENA (Elastic Network Adapter) | Enhanced Networking | High bandwidth, low latency |
| EFA (Elastic Fabric Adapter) | Tightly-coupled HPC, MPI | Bypass OS kernel, ultra-low latency |
| Elastic IP | Static public IP | Không phải network adapter |

---

### So sánh EC2 Pricing Models

| Pricing Model | Best For | Can be Interrupted? | Commitment |
|---|---|---|---|
| On-Demand | Short-term, unpredictable | Không | Không |
| Reserved (Standard) | 24/7 workloads, 1-3 năm | Không | 1 hoặc 3 năm |
| Capacity Reservations | Ensure capacity, no commitment | Không | Không |
| Savings Plans | Flexible, continuous workloads | Không | 1 hoặc 3 năm |
| Spot | Fault-tolerant, flexible timing | Có (2 min notice) | Không |
| Dedicated Host | Licensing per-socket/per-core | Không | On-Demand hoặc 1-3 năm |

---

### So sánh VPC Endpoints

| Loại | Services | Mechanism | Chi phí |
|---|---|---|---|
| Gateway Endpoint | S3, DynamoDB | Route table entry | Miễn phí |
| Interface Endpoint (PrivateLink) | Hầu hết AWS services | ENI với private IP | Có phí |

---

### So sánh AWS Storage Gateway Modes

| Gateway Type | Protocol | Replaces | Use Case |
|---|---|---|---|
| File Gateway | NFS, SMB | NFS/SMB file shares | File storage với local cache |
| Volume Gateway (Stored) | iSCSI | Block storage | Primary data on-premises, backup S3 |
| Volume Gateway (Cached) | iSCSI | Block storage | Primary data on S3, cache on-premises |
| Tape Gateway | iSCSI VTL | Physical tape library | Backup to S3/Glacier |

---

### So sánh Migration Services

| Service | Use Case | Network/Offline |
|---|---|---|
| AWS DataSync | NFS/SMB/S3/EFS sync | Network (online) |
| AWS DMS | Database migration | Network |
| AWS SCT | Schema conversion + extract for Snowball | Local |
| AWS Snowball | Large data, limited bandwidth | Offline (ship device) |
| AWS Snowball Edge | Large data + compute at edge | Offline |
| AWS Snowmobile | Petabyte-scale migration | Offline (truck) |

---

### So sánh Route 53 Routing Policies

| Policy | Use Case |
|---|---|
| Simple | Single resource, no health checks |
| Weighted | A/B testing, gradual migration |
| Latency | Route to lowest latency region |
| Failover | Active-passive DR |
| Geolocation | Route based on user location / distribution rights |
| Geoproximity | Route based on user + resource location (distance), bias adjustment |
| Multivalue Answer | Simple load balancing with health checks |
| IP-based | Route based on client IP CIDR |
