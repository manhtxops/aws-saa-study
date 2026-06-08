# 🎯 Cheat Sheet: Chọn Đúng S3 Storage Class & EC2 Pricing

---

## PHẦN 1: S3 Storage Classes

### Sơ đồ quyết định nhanh

```
Dữ liệu có được truy cập thường xuyên không?
│
├── CÓ, liên tục (< 1ms latency)
│   └── S3 Standard
│
├── CÓ, nhưng không biết tần suất
│   └── S3 Intelligent-Tiering ✅ (tự động chuyển tier)
│
├── KHÔNG, truy cập < 1 lần/tháng (nhưng cần ngay khi cần)
│   ├── Dữ liệu trong 1 AZ (có thể tái tạo được)
│   │   └── S3 One Zone-IA (rẻ hơn ~20%)
│   └── Dữ liệu quan trọng, cần nhiều AZ
│       └── S3 Standard-IA
│
└── KHÔNG, lưu trữ lâu năm (archive)
    ├── Cần lấy trong vài giây đến phút
    │   └── S3 Glacier Instant Retrieval
    ├── Cần lấy trong vài phút đến vài giờ (flexible)
    │   └── S3 Glacier Flexible Retrieval
    └── Không cần lấy trong 12+ giờ
        └── S3 Glacier Deep Archive (rẻ nhất)
```

---

### Bảng so sánh chi tiết

| Storage Class | Truy cập | Tối thiểu lưu | Thời gian lấy | Phí lấy | Dùng khi |
|--------------|----------|--------------|--------------|---------|----------|
| **Standard** | Thường xuyên | Không | Ngay lập tức | Không | Website, app đang chạy |
| **Intelligent-Tiering** | Không biết | 30 ngày | Ngay lập tức | Không (chỉ có phí monitor) | Dữ liệu truy cập thất thường |
| **Standard-IA** | < 1 lần/tháng | 30 ngày | Ngay lập tức | Có | Backup, DR cần truy cập nhanh |
| **One Zone-IA** | < 1 lần/tháng | 30 ngày | Ngay lập tức | Có | Dữ liệu có thể tái tạo, 1 AZ |
| **Glacier Instant** | Hàng quý | 90 ngày | Mili giây | Có | Archive nhưng cần truy cập nhanh |
| **Glacier Flexible** | 1-2 lần/năm | 90 ngày | Phút → Giờ | Có | Archive không khẩn cấp |
| **Glacier Deep Archive** | Hiếm khi | 180 ngày | 12–48 giờ | Có | Tuân thủ pháp lý, lưu 7–10 năm |

---

### Từ khóa trong đề → Storage Class tương ứng

| Từ khóa đề thi | Storage Class |
|---------------|--------------|
| "frequently accessed", "active data" | **Standard** |
| "unknown or changing access patterns" | **Intelligent-Tiering** |
| "infrequently accessed", "once a month", "30 days minimum" | **Standard-IA** |
| "can be recreated", "secondary copy", "single AZ OK" | **One Zone-IA** |
| "archive", "millisecond retrieval", "quarterly access" | **Glacier Instant Retrieval** |
| "archive", "minutes to hours acceptable", "rarely accessed" | **Glacier Flexible Retrieval** |
| "compliance", "retain for 7 years", "accessed once or twice a year" | **Glacier Deep Archive** |
| "automatically move between tiers", "unpredictable access" | **Intelligent-Tiering** |
| "cost-effective", "long-term", "don't need immediately" | **Glacier Deep Archive** |

---

### Bẫy hay gặp trong đề thi về S3

**❗ Bẫy 1:** "Infrequently accessed but needs millisecond retrieval"
- → Phải dùng **Glacier Instant Retrieval** KHÔNG phải Standard-IA
- Standard-IA cũng trả về ngay lập tức, nhưng đắt hơn cho dữ liệu lưu lâu (archive)
- Glacier Instant Retrieval dành cho archive thực sự (90 ngày minimum)

**❗ Bẫy 2:** "Move to cheaper storage after 30 days"
- Lifecycle policy: Standard → Standard-IA (sau 30 ngày) → Glacier (sau 90 ngày)
- Không thể chuyển trực tiếp Standard → One Zone-IA bỏ qua Standard-IA

**❗ Bẫy 3:** "One Zone-IA is cheaper so use it"
- One Zone-IA mất dữ liệu nếu AZ đó bị lỗi
- Chỉ dùng khi dữ liệu **có thể tái tạo được** (ví dụ: thumbnail ảnh, cache)

**❗ Bẫy 4:** "Intelligent-Tiering has retrieval fees"
- Intelligent-Tiering KHÔNG có phí lấy dữ liệu (retrieval fee)
- Chỉ có phí monitoring nhỏ mỗi object/tháng

**❗ Bẫy 5:** "S3 Glacier" — phân biệt 3 loại Glacier
- Đề thi xưa hay nói "S3 Glacier" = Flexible Retrieval (vài phút → vài giờ)
- Đề mới phân biệt rõ: Instant / Flexible / Deep Archive

---

## PHẦN 2: EC2 Pricing Models & Instance Types

### Sơ đồ chọn Pricing Model

```
Workload chạy bao lâu? Có thể bị ngắt không?
│
├── Chạy LIÊN TỤC, ổn định (1–3 năm)
│   └── Reserved Instance (tiết kiệm đến 72%)
│       ├── Standard RI: cam kết cứng, giảm nhiều nhất
│       └── Convertible RI: đổi instance type được, giảm ít hơn
│
├── Chạy KHÔNG LIÊN TỤC nhưng CÓ LỊCH (ví dụ: mỗi thứ 2, 9h sáng)
│   └── Scheduled Reserved Instances (deprecated, thay bằng Capacity Reservation)
│
├── Chạy vài GIỜ MỖI NGÀY, không thể bị ngắt, ít nhất 1 năm
│   └── On-Demand Capacity Reservation (+ Savings Plans để giảm giá)
│
├── Chạy TẠM THỜI, LINH HOẠT, CÓ THỂ bị ngắt
│   └── Spot Instance (tiết kiệm đến 90%)
│       ⚠️ Bị terminate khi AWS cần capacity
│
├── Chạy TẠM THỜI, không biết khi nào cần
│   └── On-Demand (trả theo giờ/giây)
│
└── Chạy ĐA DẠNG workload, muốn linh hoạt
    └── Savings Plans (cam kết $/giờ, áp dụng cho mọi instance type)
        ├── Compute Savings Plans: linh hoạt nhất (EC2 + Lambda + Fargate)
        └── EC2 Instance Savings Plans: cụ thể hơn, giảm nhiều hơn
```

---

### Bảng so sánh Pricing Models

| Pricing Model | Giảm giá | Cam kết | Có thể bị ngắt? | Dùng khi |
|--------------|---------|---------|----------------|----------|
| **On-Demand** | 0% | Không | Không | Dev/test, workload bất ngờ |
| **Reserved (Standard)** | ~72% | 1–3 năm | Không | Production ổn định, chạy 24/7 |
| **Reserved (Convertible)** | ~54% | 1–3 năm | Không | Production nhưng cần đổi instance type |
| **Savings Plans (Compute)** | ~66% | 1–3 năm | Không | Đa dạng service, linh hoạt |
| **Spot** | ~90% | Không | **CÓ** (bất cứ lúc nào) | Batch, test, fault-tolerant |
| **Dedicated Host** | Không giảm | Theo giờ/năm | Không | License per-socket/core, compliance |
| **Capacity Reservation** | 0% (giá On-Demand) | Không | Không | Đảm bảo có capacity khi cần |

---

### Từ khóa → Pricing Model

| Từ khóa đề thi | Pricing Model |
|---------------|--------------|
| "steady state", "always running", "predictable", "1 year commitment" | **Reserved Instance** |
| "can be interrupted", "fault tolerant", "batch processing", "flexible start/end" | **Spot Instance** |
| "cannot be interrupted", "must be available", "guaranteed capacity" | **On-Demand Capacity Reservation** |
| "short-term", "unpredictable", "testing" | **On-Demand** |
| "flexibility to change instance types", "multiple regions" | **Compute Savings Plans** |
| "runs a few hours a night, 5 days a week, 1 year" | **On-Demand Capacity Reservation** ✅ |
| "commitment to spend $X/hour", "any instance family" | **Savings Plans** |
| "software license tied to physical socket/core" | **Dedicated Host** |
| "compliance requires dedicated hardware" | **Dedicated Host** hoặc **Dedicated Instance** |

---

### EC2 Instance Families — Chọn đúng loại

| Family | Ký hiệu | Đặc điểm | Dùng khi |
|--------|---------|----------|----------|
| **General Purpose** | t3, t4g, m5, m6i | CPU:RAM cân bằng | Web server, app server, dev |
| **Compute Optimized** | c5, c6g | CPU cao, RAM thấp | HPC, batch, gaming, video encoding |
| **Memory Optimized** | r5, r6g, x1e | RAM rất lớn | Database in-memory, SAP HANA, Redis |
| **Storage Optimized** | i3, i4i, d3 | NVMe SSD tốc độ cao | OLTP, NoSQL, data warehouse |
| **Accelerated Computing** | p4, g4, inf1 | GPU/FPGA | ML training, graphics, deep learning |
| **HPC Optimized** | hpc6a | Network băng thông cao | Mô phỏng khoa học, tính toán phân tán |

---

### Từ khóa → Instance Family

| Từ khóa đề thi | Instance Family |
|---------------|----------------|
| "machine learning training", "GPU", "deep learning" | **p4, g4** (Accelerated) |
| "in-memory database", "SAP HANA", "large RAM" | **r5, x1e** (Memory Optimized) |
| "OLTP", "high IOPS", "NVMe", "millions of IOPS" | **i3, i4i** (Storage Optimized) |
| "HPC", "tightly coupled", "MPI", "low latency network" | **hpc6a + cluster placement group** |
| "web server", "general workload" | **t3, m5** (General Purpose) |
| "video encoding", "compute intensive", "CPU bound" | **c5, c6g** (Compute Optimized) |

---

### EBS Volume Types — Chọn đúng loại

| Volume Type | Loại | IOPS tối đa | Throughput | Dùng khi |
|------------|------|------------|-----------|----------|
| **gp3** | SSD | 16,000 | 1,000 MB/s | Workload phổ thông, boot volume ✅ mặc định |
| **gp2** | SSD | 16,000 | 250 MB/s | Cũ hơn gp3, ít dùng trong đề mới |
| **io1/io2** | SSD | 64,000 (io1) / 256,000 (io2) | 4,000 MB/s | Database cần IOPS cao, consistent low latency |
| **st1** | HDD | 500 | **500 MB/s** | Log processing, data warehouse (throughput cao) |
| **sc1** | HDD | 250 | 250 MB/s | Cold storage, ít truy cập, **rẻ nhất** |

### Từ khóa → EBS Volume

| Từ khóa đề thi | EBS Volume |
|---------------|-----------|
| "64,000 IOPS", "consistent", "single volume", "Nitro" | **io1/io2** |
| "burst to 3,000 IOPS", "cost-effective", "general purpose" | **gp2/gp3** |
| "sequential throughput", "log files", "frequently accessed" | **st1** |
| "infrequently accessed", "cheapest block storage" | **sc1** |
| "maximum I/O performance", "ephemeral OK", "NVMe" | **EC2 Instance Store** (không phải EBS!) |

---

### Bẫy hay gặp về EC2

**❗ Bẫy 1:** "Runs several hours a night, 5 days a week, cannot be interrupted, 1 year"
- → **On-Demand Capacity Reservation** (KHÔNG phải Reserved Instance)
- Reserved Instance giảm giá nhưng KHÔNG đảm bảo có capacity
- Capacity Reservation đảm bảo có capacity nhưng tính giá On-Demand

**❗ Bẫy 2:** "Regional Reserved Instance vs Zonal Reserved Instance"
- **Regional RI**: áp dụng cho bất kỳ AZ nào trong Region, KHÔNG đặt trước capacity
- **Zonal RI**: cụ thể 1 AZ, CÓ đặt trước capacity
- Đề hỏi "guarantee capacity" → Zonal RI hoặc Capacity Reservation

**❗ Bẫy 3:** "Spot Instance cho workload không thể bị ngắt"
- Spot bị terminate bất cứ lúc nào → KHÔNG dùng cho production database, real-time processing
- Dùng Spot cho: batch job, rendering, CI/CD, stateless web server

**❗ Bẫy 4:** "Savings Plans vs Reserved Instance"
- Savings Plans linh hoạt hơn (đổi instance type, region, OS được)
- Reserved Instance giảm giá nhiều hơn nhưng cứng hơn
- Cả hai KHÔNG đảm bảo capacity

**❗ Bẫy 5:** "Dedicated Host vs Dedicated Instance"
- **Dedicated Host**: bạn thuê nguyên máy vật lý, kiểm soát socket/core → dùng cho **per-socket license**
- **Dedicated Instance**: instance chạy trên hardware chỉ của bạn, không dùng chung với account khác → compliance đơn giản

---

## PHẦN 3: Kết Hợp S3 + EC2 Hay Gặp Trong Đề

| Tình huống | Giải pháp |
|-----------|-----------|
| Video production: xử lý nhanh + lưu lâu dài | EC2 instance store (xử lý) + S3 Standard (lưu) + S3 Glacier (archive) |
| Analytics: query dữ liệu cũ trên S3 | S3 Standard-IA hoặc Glacier Instant + Athena |
| Backup on-premises lên cloud | S3 Standard-IA (30 ngày) → Glacier Flexible (lâu dài) |
| Web app: static content | S3 Standard + CloudFront |
| Log files: giữ 90 ngày rồi xóa | S3 Standard → Standard-IA (30 ngày) → Glacier (60 ngày) → xóa |
| Compliance: giữ 7 năm | S3 Glacier Deep Archive + Object Lock (WORM) |

---

## Tóm Tắt 1 Dòng Để Ghi Nhớ

| Khi đề nói... | Nhớ ngay... |
|--------------|------------|
| "frequent access" | S3 Standard |
| "unknown access pattern" | S3 Intelligent-Tiering |
| "infrequent, need fast" | S3 Standard-IA |
| "can recreate, 1 AZ OK" | S3 One Zone-IA |
| "archive + millisecond" | S3 Glacier Instant |
| "archive + minutes OK" | S3 Glacier Flexible |
| "compliance, 7-10 years, 12h OK" | S3 Glacier Deep Archive |
| "steady state 24/7, 1+ year" | Reserved Instance |
| "can be interrupted, batch" | Spot Instance |
| "guaranteed capacity" | On-Demand Capacity Reservation |
| "flexible, any instance type" | Compute Savings Plans |
| "per-socket license" | Dedicated Host |
| "64,000 IOPS, single volume" | EBS io1/io2 (Nitro EC2) |
| "max I/O, ephemeral OK" | EC2 Instance Store |
| "cheapest block storage" | EBS sc1 |
