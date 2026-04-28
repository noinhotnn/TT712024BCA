# HỆ THỐNG GIÁM SÁT HÀNH TRÌNH VÀ TÍNH TOÁN VI PHẠM GIAO THÔNG

## Giới thiệu

Tài liệu này mô tả các phương pháp tính toán vi phạm giao thông đường bộ dựa trên dữ liệu từ thiết bị giám sát hành trình, theo **Thông tư số 71/2024/TT-BCA** ngày 12/11/2024 của Bộ trưởng Bộ Công an.

## Mục lục

1. [Phụ lục II - Phương pháp tính toán quá tốc độ xe chạy](#phụ-lục-ii)
2. [Phụ lục III - Phương pháp tính toán thời gian lái xe](#phụ-lục-iii)
3. [Phụ lục IV - Phương pháp xác định không truyền dữ liệu](#phụ-lục-iv)

---

## PHỤ LỤC II: PHƯƠNG PHÁP TÍNH TOÁN QUÁ TỐC ĐỘ XE CHẠY

### 1. Xử lý lọc nhiễu bản tin

Trước khi tính toán, hệ thống lọc bỏ các bản tin không hợp lệ:

#### 1.1. Bản tin có thời gian không hợp lệ
- Thời gian gửi về tương lai
- Thời gian bản tin sau nhỏ hơn thời gian bản tin trước

#### 1.2. Bản tin có tọa độ không hợp lệ
- Kinh độ hoặc vĩ độ = 0
- Tọa độ nhảy quá xa trong thời gian ngắn (quãng đường/thời gian ≥ 200 km/h)
- Tọa độ nằm ngoài lãnh thổ Việt Nam hoặc không nằm trên mặt đất

#### 1.3. Bản tin có tốc độ không hợp lệ
- Tốc độ tức thời ≥ 200 km/h
- Tốc độ cố định tại các bản tin liên tiếp
- Tốc độ < 0 km/h

### 2. Phương pháp tính khoảng cách di chuyển

#### 2.1. Công thức tính khoảng cách

Khoảng cách giữa hai tọa độ được tính theo công thức **Haversine**:

```javascript
function khoangcach(KINHDO1, VIDO1, KINHDO2, VIDO2) {
    const P1X = KINHDO1 * (Math.PI/180);
    const P1Y = VIDO1 * (Math.PI/180);
    const P2X = KINHDO2 * (Math.PI/180);
    const P2Y = VIDO2 * (Math.PI/180);
    
    let Kc = P2X - P1X;
    let Temp = Math.cos(Kc);
    Temp = Temp * Math.cos(P2Y);
    Temp = Temp * Math.cos(P1Y);
    
    Kc = Math.sin(P1Y);
    Kc = Kc * Math.sin(P2Y);
    Temp = Temp + Kc;
    
    Kc = Math.acos(Temp);
    Kc = Kc * 6371; // Bán kính Trái Đất (km)
    
    return Kc;
}
```

**Lưu ý:**
- Chỉ tính khi tốc độ tức thời > 0 km/h
- Kết quả làm tròn đến 4 chữ số thập phân

#### 2.2. Ví dụ tính toán

**Ví dụ 1:** Biển số xe 24C04608
- Bản tin 1: (26/05/2024 00:04:56, 104.33180167, 22.14273667, 12 km/h)
- Bản tin 2: (26/05/2024 00:05:09, 104.33188833, 22.14348, 19 km/h)
- **Khoảng cách:** Dtb[2] = 0.0831 km

**Ví dụ 2:** Biển số xe 30S4546
- Bản tin 1: (26/05/2024 07:39:45, 105.651398, 21.101025, 41 km/h)
- Bản tin 2: (26/05/2024 07:40:04, 105.652657, 21.100183, 36 km/h)
- **Khoảng cách:** Dtb[2] = 0.1607 km

### 3. Giải thuật tính toán vi phạm tốc độ

#### 3.1. Thuật ngữ và ký hiệu

| Ký hiệu | Ý nghĩa | Đơn vị |
|---------|---------|--------|
| N | Thứ tự bản tin | - |
| V[N] | Tốc độ tức thời | km/h |
| Vlimit[N] | Tốc độ tối đa cho phép | km/h |
| Vtb[N] | Tốc độ trung bình | km/h |
| Vss[N] | Tốc độ so sánh | km/h |
| Vvipham[N] | Tốc độ vi phạm | km/h |
| Ttb[N] | Thời gian giữa bản tin N và N-1 | giây |
| Dtb[N] | Khoảng cách giữa bản tin N và N-1 | km |

#### 3.2. Quy trình tính toán

**Bước 1: Tính khoảng thời gian**
```
Ttb[N] = Thời gian bản tin N - Thời gian bản tin N-1
```

**Bước 2: Tính tốc độ trung bình** (tùy theo Ttb[N])

| Điều kiện | Cách tính |
|-----------|-----------|
| Ttb[N] > 60 giây | Không tính toán (thống kê vi phạm truyền dữ liệu) |
| 10 < Ttb[N] ≤ 60 giây | Vtb[N] = (Dtb[N]/Ttb[N]) × 3600 |
| Ttb[N] ≤ 10 giây | Vtb[N] = (V[N] + V[N-1])/2 |

**Bước 3: Tính tốc độ so sánh**
```
Vss[N] = Vtb[N] - 3
```
*(Sai số -3 km/h áp dụng cho toàn bộ thiết bị)*

**Bước 4: Xác định vi phạm**

Vi phạm được ghi nhận khi:
- Vss[N] > Vlimit[N] liên tục trong ≥ 20 giây
- Tốc độ vi phạm: Vvipham[N] = Vss[N] - Vlimit[N]

**Bước 5: Phân loại mức độ vi phạm**

| Mức độ | Khoảng tốc độ vi phạm |
|--------|------------------------|
| Nhẹ | 5 - 10 km/h |
| Trung bình | 10 - 20 km/h |
| Nặng | 20 - 35 km/h |
| Rất nặng | > 35 km/h |

#### 3.3. Các trường hợp đặc biệt

- **V[N] ≥ 200 km/h:** Bỏ bản tin
  - Nếu bản tin sau cách bản tin trước > 60 giây → dừng tính toán
  - Nếu < 60 giây → vẫn tính Vss
  
- **V[N] = 0 km/h:** Vẫn tính Vss bình thường

#### 3.4. Nguyên tắc áp dụng

1. Tính toán dựa trên tọa độ và chiều biển báo tốc độ (nếu có dữ liệu)
2. Nếu chưa có dữ liệu biển báo → dùng tốc độ tối đa theo quy định
3. Đường có nhiều làn với tốc độ khác nhau → áp dụng tốc độ làn cao nhất
4. Kết quả làm tròn đến 2 chữ số thập phân

---

## PHỤ LỤC III: PHƯƠNG PHÁP TÍNH TOÁN THỜI GIAN LÁI XE

### 1. Xác định thời gian lái xe

#### 1.1. Bắt đầu lái xe
Khi đồng thời:
- Người lái xe quẹt thẻ
- Có 2 bản tin liên tiếp có vận tốc tức thời > 3 km/h

#### 1.2. Kết thúc lái xe
Khi thiết bị ghi nhận thay đổi lái xe

### 2. Tính toán vi phạm thời gian lái xe

#### 2.1. Cơ sở pháp lý
Vi phạm được xác định theo **khoản 1 Điều 64 Luật Trật tự, an toàn giao thông đường bộ**

#### 2.2. Thời gian tính toán
- **Ngày làm việc:** 00:00 giờ → 24:00 giờ
- Vi phạm khi lái xe liên tục quá thời gian quy định

### 3. Thời gian dừng, đỗ xe

#### 3.1. Bắt đầu dừng/đỗ
- 2 bản tin liên tiếp có vận tốc tức thời ≤ 3 km/h

#### 3.2. Kết thúc dừng/đỗ (cả hai điều kiện)
- 2 bản tin liên tiếp có vận tốc tức thời > 3 km/h
- Quãng đường dịch chuyển > 100m

#### 3.3. Bắt đầu hành trình
- 2 bản tin liên tiếp có vận tốc tức thời > 3 km/h
- Quãng đường dịch chuyển > 100m

---

## PHỤ LỤC IV: PHƯƠNG PHÁP XÁC ĐỊNH KHÔNG TRUYỀN DỮ LIỆU

### 1. Xác định đơn vị truyền dữ liệu

#### 1.1. Nguyên tắc
Với phương tiện lắp nhiều thiết bị:
- Tại một thời điểm chỉ truyền dữ liệu từ **một thiết bị giám sát hành trình**
- Và **một thiết bị ghi nhận hình ảnh người lái xe**

#### 1.2. Vi phạm
Nếu đồng thời có ≥ 2 nguồn dữ liệu truyền lên → ghi nhận vi phạm

### 2. Truyền dữ liệu khi mất tín hiệu

#### 2.1. Khi đường truyền hoạt động trở lại

**Truyền đồng thời:**
- **Dữ liệu hiện tại:** Hiển thị vị trí thời gian thực trên màn hình
- **Dữ liệu cũ:** Từ thời điểm mất tín hiệu đến khi có tín hiệu

#### 2.2. Yêu cầu kỹ thuật
- Dữ liệu cũ truyền qua **kênh riêng**, độc lập với dữ liệu hiện tại
- Dữ liệu cũ truyền **theo thứ tự thời gian**
- Sau khi truyền xong → hệ thống tính toán lại toàn bộ

### 3. Tính toán vi phạm truyền dữ liệu

#### 3.1. Xác định từng lần vi phạm

Vi phạm khi **đồng thời**:
- Thời gian giữa 2 bản tin liên tiếp > 120 giây
- Khoảng cách giữa 2 bản tin liên tiếp > 500m
- Phương tiện có sự dịch chuyển vị trí

#### 3.2. Phương tiện không truyền dữ liệu trong ngày

Được xác định khi:
- Không truyền bản tin nào (N = 0), **HOẶC**
- Có truyền nhưng tất cả bản tin đều không hợp lệ

---

## Sơ đồ tổng quan quy trình

```
┌─────────────────────────────┐
│  Thiết bị giám sát hành trình│
│  truyền dữ liệu              │
└──────────────┬───────────────┘
               │
               ▼
┌─────────────────────────────┐
│  Lọc nhiễu bản tin          │
│  (Phụ lục II - Mục I)       │
└──────────────┬───────────────┘
               │
      ┌────────┴────────┐
      │                 │
      ▼                 ▼
┌──────────┐    ┌──────────────┐
│ Tính toán│    │ Tính toán    │
│ quá tốc độ│    │ thời gian lái│
│ (PL II)  │    │ xe (PL III)  │
└──────────┘    └──────────────┘
      │                 │
      └────────┬────────┘
               ▼
    ┌─────────────────────┐
    │ Ghi nhận vi phạm    │
    │ & Phân loại mức độ  │
    └─────────────────────┘
```

---

## Tài liệu tham khảo

- **Thông tư số 71/2024/TT-BCA** ngày 12/11/2024 của Bộ trưởng Bộ Công an
- **Luật Trật tự, an toàn giao thông đường bộ** - Điều 64

---

## Liên hệ và hỗ trợ

Để biết thêm thông tin chi tiết, vui lòng liên hệ:
- **Cục Cảnh sát giao thông** - Bộ Công an
- Website: [Bộ Công an](https://bocongan.gov.vn)

---

*Tài liệu này được tạo ra nhằm mục đích giải thích và hướng dẫn thực hiện theo đúng quy định pháp luật về giám sát hành trình phương tiện giao thông.*
