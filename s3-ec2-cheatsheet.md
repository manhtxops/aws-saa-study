# 🎯 Cheat Sheet: S3 Storage Class, EC2 Pricing, Instance Type & EBS

> **Cách dùng:** Mỗi phần có 3 lớp: (1) **ví von** để hiểu bản chất, (2) **sơ đồ / bảng** để chọn nhanh, (3) **bẫy** để không chọn sai. Lần đầu đọc phần ví von; trước giờ thi chỉ cần xem bảng "Tóm tắt 1 dòng" ở cuối.

---

## PHẦN 1: S3 Storage Classes

### Bức tranh chung: S3 là một hệ thống kho chứa đồ

Quy luật duy nhất cần nhớ: **kho càng "lạnh" (xa) thì tiền thuê càng rẻ, nhưng lấy đồ ra càng chậm, càng tốn phí, và phải gửi càng lâu.**

```
NÓNG  ───────────────────────────────────────────────────────────►  LẠNH
Standard → Intelligent-Tiering → Standard-IA → One Zone-IA → Glacier Instant → Glacier Flexible → Deep Archive

Tiền lưu trữ/GB:   đắt ──────────────────────────────────────────────► rẻ
Phí lấy dữ liệu:   0 ──────────────────────────────────────────────► cao
Thời gian lấy:     mili giây ...................... mili giây │ phút→giờ │ 12→48 giờ
Lưu tối thiểu:     0 ........ 30 ngày ........ 90 ngày ......... 180 ngày
```

| Class | Ví von | Một câu để nhớ |
|---|---|---|
| **Standard** | Tủ lạnh trong bếp | Dùng hằng ngày, lấy ngay, không phí lấy |
| **Intelligent-Tiering** | Quản gia tự sắp xếp đồ | Không biết đồ nào hay dùng → để AWS tự chuyển giữa các tầng |
| **Standard-IA** | Kho chứa đồ trong nhà | Lấy ngay được, nhưng **mỗi lần lấy mất phí**; khoảng 1 lần/tháng |
| **One Zone-IA** | Kho trong nhà nhưng chỉ có **1 căn** | Như Standard-IA, rẻ hơn ~20%, nhưng **AZ sập là mất** |
| **Glacier Instant Retrieval** | Kho ngoại thành có shipper hỏa tốc | Lưu rất rẻ, vẫn lấy **trong mili giây**; khoảng 1 lần/quý |
| **Glacier Flexible Retrieval** | Kho ở tỉnh khác | Phải "đặt hàng" rồi chờ **vài phút đến vài giờ** |
| **Glacier Deep Archive** | Hầm ngầm niêm phong | Rẻ nhất, chờ **12 đến 48 giờ**; lưu trữ pháp lý nhiều năm |

### 🧠 Mẹo nhớ các con số

- **Lưu tối thiểu = nhịp truy cập:** IA = **30 ngày** (1 tháng) · Glacier Instant/Flexible = **90 ngày** (1 quý) · Deep Archive = **180 ngày** (nửa năm). Xóa sớm hơn vẫn bị tính tiền đủ số ngày đó.
- **Thời gian lấy của Glacier Flexible (3 tốc độ):** Expedited **1 đến 5 phút** · Standard **3 đến 5 giờ** · Bulk **5 đến 12 giờ**.
- **Thời gian lấy của Deep Archive (2 tốc độ):** Standard **trong 12 giờ** · Bulk **trong 48 giờ**.
- **File nhỏ bị "tính tròn":** Standard-IA, One Zone-IA, Glacier Instant tính tối thiểu **128KB/object**. Glacier Flexible/Deep Archive cộng thêm khoảng **40KB metadata/object**. Hàng triệu file nhỏ → nên gom thành file lớn trước khi đưa xuống kho lạnh.

### Sơ đồ quyết định nhanh

```
Biết trước dữ liệu được dùng thường xuyên cỡ nào không?
│
├── KHÔNG BIẾT / thay đổi thất thường
│   └── S3 Intelligent-Tiering
│
├── Dùng THƯỜNG XUYÊN (hằng ngày)
│   └── S3 Standard
│
├── Dùng ÍT (~1 lần/tháng) nhưng cần lấy NGAY
│   ├── Mất cũng được / tái tạo được (thumbnail, bản copy thứ 2)
│   │   └── S3 One Zone-IA
│   └── Dữ liệu quan trọng
│       └── S3 Standard-IA
│
└── LƯU TRỮ LÂU (archive), hiếm khi dùng
    ├── Khi cần thì phải có NGAY (mili giây), ~1 lần/quý
    │   └── S3 Glacier Instant Retrieval
    ├── Chờ được vài phút đến vài giờ
    │   └── S3 Glacier Flexible Retrieval
    └── Chờ được 12 đến 48 giờ, lưu nhiều năm, cần rẻ nhất
        └── S3 Glacier Deep Archive
```

### Bảng so sánh chi tiết

| Storage Class | Tần suất truy cập | Lưu tối thiểu | Thời gian lấy | Phí lấy | Số AZ | Dùng khi |
|---|---|---|---|---|---|---|
| **Standard** | Thường xuyên | Không | Mili giây | Không | ≥ 3 | Website, app đang chạy |
| **Intelligent-Tiering** | Không biết trước | Không | Mili giây (các tầng mặc định) | Không (chỉ phí monitoring) | ≥ 3 | Truy cập thất thường |
| **Standard-IA** | ~1 lần/tháng | 30 ngày | Mili giây | Có | ≥ 3 | Backup, DR cần lấy nhanh |
| **One Zone-IA** | ~1 lần/tháng | 30 ngày | Mili giây | Có | **1** | Dữ liệu tái tạo được |
| **Glacier Instant** | ~1 lần/quý | 90 ngày | Mili giây | Có (cao hơn IA) | ≥ 3 | Archive nhưng cần lấy ngay (ảnh y tế, tin tức cũ) |
| **Glacier Flexible** | 1 đến 2 lần/năm | 90 ngày | Phút → giờ | Có | ≥ 3 | Archive không gấp |
| **Glacier Deep Archive** | < 1 lần/năm | 180 ngày | 12 đến 48 giờ | Có | ≥ 3 | Tuân thủ pháp lý, lưu 7 đến 10 năm |

### Intelligent-Tiering hoạt động thế nào?

- AWS theo dõi từng object và **tự chuyển tầng**: không ai đụng tới **30 ngày** → tầng Infrequent Access; **90 ngày** → tầng Archive Instant Access. Có ai đọc lại → tự quay về tầng Frequent.
- **Không có phí lấy dữ liệu**, không có thời gian lưu tối thiểu; chỉ trả một khoản **phí monitoring nhỏ mỗi object**.
- Object **nhỏ hơn 128KB** không bị theo dõi (không mất phí monitoring) và luôn nằm ở tầng Frequent.
- Có thể bật thêm 2 tầng archive tùy chọn (Archive Access, Deep Archive Access); các tầng này phải chờ restore như Glacier.

### Lifecycle rules: dữ liệu chỉ "chảy xuống dốc"

```
Standard
   │ (≥ 30 ngày mới được xuống IA)
   ▼
Intelligent-Tiering / Standard-IA ──► One Zone-IA
   │
   ▼
Glacier Instant → Glacier Flexible → Glacier Deep Archive
```

- Chỉ chuyển **từ nóng xuống lạnh**, không có rule nào tự kéo ngược lên (muốn lên lại phải restore/copy).
- Muốn chuyển sang **Standard-IA hoặc One Zone-IA**, object phải nằm ở Standard **ít nhất 30 ngày**.
- **Được** chuyển thẳng Standard → One Zone-IA (không bắt buộc đi qua Standard-IA). **Không được** chuyển từ One Zone-IA lên Standard-IA.
- Đặt lịch chuyển tiếp phải tôn trọng thời gian lưu tối thiểu của class đích; nếu không sẽ bị phí xóa/chuyển sớm.

### Từ khóa trong đề → Storage Class

| Từ khóa đề thi | Storage Class |
|---|---|
| "frequently accessed", "active data" | **Standard** |
| "unknown / changing / unpredictable access patterns", "automatically move between tiers" | **Intelligent-Tiering** |
| "infrequently accessed", "once a month", "rapid access when needed" | **Standard-IA** |
| "can be recreated", "secondary copy", "single AZ is acceptable" | **One Zone-IA** |
| "archive" + "millisecond / immediate retrieval", "once a quarter" | **Glacier Instant Retrieval** |
| "archive", "minutes to hours acceptable", "rarely accessed" | **Glacier Flexible Retrieval** |
| "compliance", "retain for 7 years", "retrieval within 12/48 hours", "lowest cost" | **Glacier Deep Archive** |
| "cannot be deleted or modified (WORM)" | Thêm **S3 Object Lock** (Compliance mode) |

### ❗ Bẫy hay gặp về S3

**Bẫy 1: "Ít truy cập nhưng cần lấy ngay" chọn Standard-IA hay Glacier Instant?**
- Cả hai đều lấy trong mili giây. Phân biệt bằng **tần suất**:
  - ~1 lần/**tháng** → **Standard-IA** (phí lưu cao hơn, phí lấy thấp hơn)
  - ~1 lần/**quý** hoặc đề nói rõ "archive" → **Glacier Instant Retrieval** (phí lưu rẻ hơn, phí lấy cao hơn)

**Bẫy 2: "One Zone-IA rẻ hơn thì chọn"**
- Chỉ nằm trong **1 AZ**; AZ đó gặp sự cố là mất dữ liệu.
- Chỉ chọn khi đề nói rõ dữ liệu **tái tạo được** hoặc đã có bản gốc ở nơi khác.

**Bẫy 3: "Intelligent-Tiering có phí lấy dữ liệu"**
- **Sai.** Nó không có phí lấy, chỉ có phí monitoring nhỏ mỗi object. Vì vậy là lựa chọn an toàn khi không đoán được tần suất truy cập.

**Bẫy 4: "S3 Glacier" trong đề cũ**
- Đề cũ nói "S3 Glacier" là ý chỉ **Glacier Flexible Retrieval** (vài phút đến vài giờ).
- Đề mới tách rõ: Instant / Flexible / Deep Archive.

**Bẫy 5: Hàng triệu file nhỏ (vài KB) đẩy thẳng xuống IA/Glacier**
- Bị tính tối thiểu 128KB/object (IA, Glacier Instant) hoặc cộng thêm khoảng 40KB metadata (Flexible, Deep Archive) → hóa đơn đội lên nhiều lần.
- Cách rẻ: **gom nhiều file thành một object lớn** (vd file .tar/.zip) trước khi lưu.

---

## PHẦN 2: EC2 Pricing Models

### Bức tranh chung: thuê máy chủ giống như đi lại bằng xe

| Pricing Model | Ví von | Một câu để nhớ |
|---|---|---|
| **On-Demand** | Gọi taxi | Cần lúc nào gọi lúc đó, giá niêm yết, không cam kết |
| **Reserved Instance (RI)** | Thuê xe hợp đồng 1 đến 3 năm | Cam kết **một loại xe cụ thể** → giảm tới **72%** |
| **Savings Plans** | Gói cam kết chi **$X/giờ** | Cam kết **số tiền**, đi xe gì cũng được → giảm tới **72%**, linh hoạt hơn RI |
| **Spot** | Xe trống của hãng, giá siêu rẻ | Giảm tới **90%**, nhưng AWS lấy lại xe bất cứ lúc nào (báo trước **2 phút**) |
| **Capacity Reservation** | Gọi tổng đài giữ chỗ | **Chắc chắn có xe** khi cần, trả giá taxi kể cả khi không đi |
| **Dedicated Host** | Thuê nguyên chiếc xe, biết rõ số khung số máy | Thuê nguyên **máy chủ vật lý**, thấy được socket/core → dùng cho license tính theo phần cứng |
| **Dedicated Instance** | Xe riêng không đi ghép | Máy vật lý **không dùng chung với account khác**, nhưng không kiểm soát được máy nào |

### 🧠 Ba câu hỏi để chọn pricing model

1. **Có chịu được bị ngắt giữa chừng không?** Chịu được → **Spot**.
2. **Chạy đều đặn, dài hạn (≥ 1 năm) không?** Có → **RI / Savings Plans**. Ngắn hạn hoặc thất thường → **On-Demand**.
3. **Có bắt buộc phải chắc chắn có máy (capacity) vào đúng lúc cần không?** Có → **Capacity Reservation** (hoặc **Zonal RI**).

### Điểm hay bị hỏi nhất: GIẢM GIÁ khác GIỮ CHỖ

| Lựa chọn | Có giảm giá? | Có giữ capacity? |
|---|---|---|
| **Regional RI** (áp dụng cả Region) | ✅ | ❌ |
| **Zonal RI** (gắn 1 AZ cụ thể) | ✅ | ✅ (trong AZ đó) |
| **Savings Plans** | ✅ | ❌ |
| **On-Demand Capacity Reservation** | ❌ (giá On-Demand) | ✅ |
| **Capacity Reservation + Savings Plans / Regional RI** | ✅ | ✅ |

> **Mẹo nhớ:** RI và Savings Plans là **phiếu giảm giá**, không phải **vé giữ chỗ**. Chỉ có Zonal RI và Capacity Reservation là giữ chỗ.

### Sơ đồ chọn Pricing Model

```
Workload có chịu được việc bị ngắt bất cứ lúc nào không?
│
├── CÓ (batch, render, CI/CD, xử lý ảnh, stateless)
│   └── Spot Instance (giảm tới 90%)
│
└── KHÔNG
    │
    ├── Bắt buộc phải có capacity đúng lúc cần?
    │   ├── Chạy vài giờ mỗi ngày theo lịch, ≥ 1 năm
    │   │   └── On-Demand Capacity Reservation (+ Savings Plans để có giảm giá)
    │   └── Chạy 24/7 trong 1 AZ cố định
    │       └── Zonal Reserved Instance
    │
    ├── Chạy đều đặn 24/7, ≥ 1 năm
    │   ├── Biết chắc instance family + Region
    │   │   └── Standard RI hoặc EC2 Instance Savings Plans (giảm nhiều nhất)
    │   ├── Muốn đổi được instance type sau này
    │   │   └── Convertible RI
    │   └── Dùng lẫn EC2, Lambda, Fargate hoặc nhiều Region
    │       └── Compute Savings Plans (linh hoạt nhất)
    │
    ├── Ngắn hạn, thất thường, dev/test
    │   └── On-Demand
    │
    └── License tính theo socket/core, hoặc compliance đòi máy riêng
        └── Dedicated Host (cần thấy socket/core) / Dedicated Instance (chỉ cần không dùng chung)
```

> Scheduled Reserved Instances đã **ngừng bán**. Đề có lịch chạy cố định thì nghĩ tới **Capacity Reservation**.

### Bảng so sánh Pricing Models

| Pricing Model | Giảm tối đa | Cam kết | Bị ngắt? | Dùng khi |
|---|---|---|---|---|
| **On-Demand** | 0% | Không | Không | Dev/test, ngắn hạn, không đoán trước |
| **Standard RI** | ~72% | 1 hoặc 3 năm, cố định instance family | Không | Production ổn định 24/7 |
| **Convertible RI** | Thấp hơn Standard RI | 1 hoặc 3 năm, đổi được instance type | Không | Production nhưng có thể đổi cấu hình |
| **EC2 Instance Savings Plans** | ~72% | $/giờ, cố định family + Region | Không | Như Standard RI nhưng đổi size/OS thoải mái hơn |
| **Compute Savings Plans** | ~66% | $/giờ, mọi family, Region, cả Lambda/Fargate | Không | Nhiều loại workload, muốn linh hoạt nhất |
| **Spot** | ~90% | Không | **Có** (báo trước 2 phút) | Batch, fault-tolerant |
| **Capacity Reservation** | 0% | Không (hủy lúc nào cũng được) | Không | Cần chắc chắn có capacity |
| **Dedicated Host** | Có thể mua reservation | Theo giờ hoặc reservation | Không | License per-socket/per-core (BYOL) |

### Từ khóa → Pricing Model

| Từ khóa đề thi | Pricing Model |
|---|---|
| "steady state", "always running", "predictable", "1 or 3 year" | **Reserved Instance / Savings Plans** |
| "can be interrupted", "fault tolerant", "flexible start/end time" | **Spot** |
| "cannot be interrupted" + "guaranteed capacity" | **On-Demand Capacity Reservation** (hoặc **Zonal RI**) |
| "runs a few hours a night, 5 days a week, 1 year, cannot be interrupted" | **On-Demand Capacity Reservation** ✅ |
| "short-term", "unpredictable", "testing" | **On-Demand** |
| "change instance families", "multiple Regions", "Lambda and Fargate too" | **Compute Savings Plans** |
| "commit to $X per hour" | **Savings Plans** |
| "software license tied to physical socket/core" | **Dedicated Host** |
| "dedicated hardware", "not shared with other customers" | **Dedicated Instance** (hoặc Dedicated Host) |

### ❗ Bẫy hay gặp về EC2 Pricing

**Bẫy 1: Chạy vài giờ mỗi đêm, 5 ngày/tuần, không được ngắt, trong 1 năm**
- → **On-Demand Capacity Reservation**, không phải RI.
- RI tính tiền **24/7** dù chỉ chạy vài giờ, và Regional RI không giữ capacity.
- Spot bị loại vì "không được ngắt".

**Bẫy 2: Regional RI và Zonal RI**
- **Regional RI:** giảm giá cho instance ở **bất kỳ AZ** nào trong Region, **không** giữ capacity.
- **Zonal RI:** gắn **1 AZ**, **có** giữ capacity.

**Bẫy 3: Spot cho workload không được ngắt**
- Spot có thể bị lấy lại bất cứ lúc nào → không dùng cho database production hay xử lý real-time.
- Đúng chỗ: batch job, rendering, CI/CD, web server stateless nằm sau load balancer (trộn với On-Demand).

**Bẫy 4: Savings Plans và Reserved Instance**
- Mức giảm **tương đương** (EC2 Instance Savings Plans ≈ Standard RI ≈ 72%).
- Savings Plans **linh hoạt hơn**: cam kết theo **$/giờ** chứ không theo loại instance. Compute Savings Plans còn áp dụng cho Lambda và Fargate.
- Cả hai đều **không giữ capacity** (trừ Zonal RI).

**Bẫy 5: Dedicated Host và Dedicated Instance**
- **Dedicated Host:** thuê **nguyên máy vật lý**, thấy được socket/core → cần cho license tính theo socket/core (Windows Server, SQL Server, Oracle BYOL).
- **Dedicated Instance:** chỉ đảm bảo phần cứng **không dùng chung với account khác**; không chọn hay thấy được máy vật lý.

---

## PHẦN 3: EC2 Instance Families

### 🧠 Nhớ theo chữ cái đầu

| Chữ cái | Mẹo nhớ | Family | Dùng khi |
|---|---|---|---|
| **T** | **T**urbo / burst | General Purpose (burstable) | Web nhỏ, dev/test, tải thấp có lúc tăng vọt |
| **M** | **M**ain / **M**edium (cân bằng) | General Purpose | Web server, app server, CPU:RAM cân bằng |
| **C** | **C**ompute | Compute Optimized | CPU nặng: batch, video encoding, gaming server, HPC |
| **R** | **R**AM | Memory Optimized | Database, cache in-memory (Redis), phân tích dữ liệu lớn trong RAM |
| **X** | e**X**treme memory | Memory Optimized | SAP HANA, database in-memory cực lớn |
| **I** | **I**/O | Storage Optimized | NVMe SSD local, IOPS cực cao: OLTP, NoSQL |
| **D** | **D**ense storage | Storage Optimized | HDD local dung lượng lớn: data warehouse, Hadoop |
| **P / G** | **P**rocessing GPU / **G**raphics | Accelerated Computing | P: ML training; G: đồ họa, ML inference |
| **Inf / Trn** | **Inf**erence / **Tr**ai**n**ing | Accelerated (chip AWS) | Inferentia: chạy model rẻ; Trainium: train model |
| **Hpc** | **HPC** | HPC Optimized | Mô phỏng khoa học, tính toán phân tán (đi với cluster placement group) |

> Chữ **g** ở cuối (vd `c6g`, `m7g`, `t4g`) = chip **Graviton** (ARM) của AWS: rẻ hơn, hiệu năng trên giá tốt hơn x86.

### Từ khóa → Instance Family

| Từ khóa đề thi | Instance Family |
|---|---|
| "machine learning training", "GPU", "deep learning" | **P** (hoặc Trn) |
| "ML inference", "graphics rendering" | **G** (hoặc Inf) |
| "in-memory database", "SAP HANA", "large RAM" | **R, X** |
| "high IOPS", "NVMe", "millions of IOPS", "low-latency local storage" | **I** |
| "HPC", "tightly coupled", "MPI", "low-latency network" | **Hpc / C** + **cluster placement group** (+ EFA) |
| "web server", "general workload" | **T, M** |
| "video encoding", "compute intensive", "CPU bound" | **C** |

---

## PHẦN 4: EBS Volume Types & Instance Store

### Bức tranh chung

- **EBS** = ổ cứng **gắn qua mạng** vào EC2: dữ liệu còn nguyên khi stop/terminate (nếu không bật xóa), nằm trong **1 AZ**, chụp snapshot được.
- **Instance Store** = ổ cứng **gắn thẳng vào máy vật lý**: nhanh nhất, nhưng **stop hoặc terminate là mất dữ liệu** (reboot thì còn).
- EBS chia 2 nhóm: **SSD** (giỏi **IOPS**, nhiều thao tác nhỏ ngẫu nhiên như database) và **HDD** (giỏi **throughput**, đọc/ghi tuần tự file lớn như log, big data).

### 🧠 Mẹo nhớ tên

- **gp** = **g**eneral **p**urpose (mặc định cho hầu hết workload)
- **io** = **I**/**O** (provisioned IOPS, cho database "khó tính")
- **st** = **s**treaming **t**hroughput (HDD, đọc tuần tự)
- **sc** = **s**uper **c**old (HDD, ít dùng, rẻ nhất)
- **HDD (st1, sc1) không làm boot volume được.** Chỉ SSD (gp2, gp3, io1, io2) làm boot volume.

### Bảng so sánh

| Volume | Loại | IOPS tối đa | Throughput tối đa | Dùng khi |
|---|---|---|---|---|
| **gp3** | SSD | 16,000 (đề thi) | 1,000 MB/s | Mặc định: boot volume, web, dev. **Baseline 3,000 IOPS bất kể dung lượng**, chỉnh IOPS/throughput độc lập, rẻ hơn gp2 khoảng 20% |
| **gp2** | SSD | 16,000 | 250 MB/s | Đời cũ: IOPS **tăng theo dung lượng** (3 IOPS/GB); volume nhỏ **burst lên 3,000 IOPS** nhờ credit |
| **io1** | SSD | 64,000 | 1,000 MB/s | Database cần IOPS cao, ổn định |
| **io2 Block Express** | SSD | 256,000 | 4,000 MB/s | Database quan trọng nhất, độ bền cao hơn |
| **st1** | HDD | 500 | 500 MB/s | Log, big data, data warehouse: đọc tuần tự, truy cập thường xuyên |
| **sc1** | HDD | 250 | 250 MB/s | Dữ liệu lạnh, ít truy cập, **block storage rẻ nhất** |

- **Multi-Attach** (1 volume gắn vào nhiều EC2 cùng lúc): chỉ **io1/io2**, và các EC2 phải **cùng AZ**.
- **IOPS vượt mức 16,000 trên 1 volume** → bắt buộc io1/io2 (và EC2 dòng Nitro để đạt 64,000 trở lên).

### Từ khóa → EBS Volume

| Từ khóa đề thi | Chọn |
|---|---|
| "general purpose", "cost-effective", "boot volume" | **gp3** |
| "burst to 3,000 IOPS", "small volume" | **gp2** (cơ chế burst credit) |
| "64,000 IOPS", "consistent low latency", "single volume", "Nitro" | **io1/io2** |
| "attach to multiple instances" (block) | **io1/io2 Multi-Attach** |
| "sequential", "throughput", "log processing", "big data" | **st1** |
| "infrequently accessed", "cheapest block storage" | **sc1** |
| "maximum I/O performance", "temporary data", "data replicated elsewhere" | **EC2 Instance Store** (không phải EBS!) |

---

## PHẦN 5: Kết hợp S3 + EC2 hay gặp trong đề

| Tình huống | Giải pháp |
|---|---|
| Xử lý video: cần I/O cực nhanh lúc xử lý + lưu lâu dài | **Instance Store** (vùng làm việc tạm) + **S3 Standard** (file đang dùng) + **Glacier** (archive) |
| Query dữ liệu cũ trên S3 bằng SQL | **Athena** trên Standard / Standard-IA / Glacier Instant. Glacier Flexible và Deep Archive phải **restore trước** mới query được |
| Backup từ on-premises | S3 **Standard-IA** (30 ngày đầu) → **Glacier Flexible** hoặc **Deep Archive** (lâu dài) |
| Web app có nhiều nội dung tĩnh | **S3 Standard + CloudFront** |
| Log giữ 90 ngày rồi xóa | **Standard → Standard-IA sau 30 ngày → xóa (expire) sau 90 ngày**. Đừng đẩy xuống Glacier rồi xóa ngay vì Glacier tính tối thiểu 90 ngày |
| Lưu trữ tuân thủ 7 năm, không ai được xóa/sửa | **Glacier Deep Archive + S3 Object Lock (Compliance mode)** |

---

## Tóm tắt 1 dòng để ghi nhớ

| Khi đề nói... | Nhớ ngay... |
|---|---|
| "frequent access" | S3 Standard |
| "unknown access pattern" | S3 Intelligent-Tiering |
| "infrequent (~1 lần/tháng), cần lấy ngay" | S3 Standard-IA |
| "tái tạo được, 1 AZ cũng được" | S3 One Zone-IA |
| "archive + mili giây", "~1 lần/quý" | S3 Glacier Instant Retrieval |
| "archive + chờ vài phút đến vài giờ" | S3 Glacier Flexible Retrieval |
| "compliance, 7 đến 10 năm, chờ 12 giờ được" | S3 Glacier Deep Archive |
| "không ai được xóa/sửa (WORM)" | S3 Object Lock |
| "steady state 24/7, 1 năm trở lên" | Reserved Instance / Savings Plans |
| "bị ngắt được, batch" | Spot Instance |
| "phải chắc chắn có capacity" | On-Demand Capacity Reservation (hoặc Zonal RI) |
| "linh hoạt mọi instance type, cả Lambda/Fargate" | Compute Savings Plans |
| "license per-socket/core" | Dedicated Host |
| "64,000 IOPS, single volume" | EBS io1/io2 (EC2 Nitro) |
| "I/O cao nhất, dữ liệu tạm" | EC2 Instance Store |
| "block storage rẻ nhất" | EBS sc1 |
| "throughput cao, đọc tuần tự" | EBS st1 |
