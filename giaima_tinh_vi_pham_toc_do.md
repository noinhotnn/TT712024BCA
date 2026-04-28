# GIẢI MÃ TÍNH TOÁN VI PHẠM TỐC ĐỘ
## Thuật toán theo lưu đồ Phụ lục II - Thông tư 71/2024/TT-BCA

---

## PSEUDOCODE CHI TIẾT

```
THUẬT TOÁN: TÍNH TOÁN VI PHẠM TỐC ĐỘ

// ============================================
// KHAI BÁO BIẾN VÀ HẰNG SỐ
// ============================================

HẰNG SỐ:
    SAI_SO_TOC_DO = 3              // km/h
    NGUONG_TOC_DO_MAX = 200        // km/h
    NGUONG_THOI_GIAN_LON = 60      // giây
    NGUONG_THOI_GIAN_NHO = 10      // giây
    THOI_GIAN_VI_PHAM_TOI_THIEU = 20   // giây

BIẾN TOÀN CỤC:
    N: số nguyên                   // Thứ tự bản tin
    V[N]: số thực                  // Tốc độ tức thời (km/h)
    Vlimit[N]: số thực             // Tốc độ tối đa cho phép (km/h)
    Vtb[N]: số thực                // Tốc độ trung bình (km/h)
    Vss[N]: số thực                // Tốc độ so sánh (km/h)
    Vvipham[N]: số thực            // Tốc độ vi phạm (km/h)
    Ttb[N]: số thực                // Thời gian giữa 2 bản tin (giây)
    Dtb[N]: số thực                // Khoảng cách giữa 2 bản tin (km)
    
    KINHDO[N]: số thực             // Kinh độ
    VIDO[N]: số thực               // Vĩ độ
    THOIGIAN[N]: timestamp         // Thời gian bản tin
    
    Overspeeding_Flag: boolean     // Cờ đang vi phạm
    Overspeeding_StartTime: timestamp  // Thời điểm bắt đầu vi phạm
    Overspeeding_MaxViolation: số thực // Tốc độ vi phạm cao nhất


// ============================================
// HÀM CHÍNH: XỬ LÝ BẢN TIN
// ============================================

HÀM XuLyBanTin(BanTin_Hien_Tai):
    
    // Bước 1: Nhận bản tin số N từ thiết bị GSHT
    N = BanTin_Hien_Tai.SoThuTu
    V[N] = BanTin_Hien_Tai.TocDoTucThoi
    KINHDO[N] = BanTin_Hien_Tai.KinhDo
    VIDO[N] = BanTin_Hien_Tai.ViDo
    THOIGIAN[N] = BanTin_Hien_Tai.ThoiGian
    Vlimit[N] = LayTocDoToiDaChoPhep(KINHDO[N], VIDO[N])
    
    
    // Bước 2: Kiểm tra N có phải bản tin đầu tiên?
    NẾU N == 1 HOẶC N == 0:
        // Bản tin đầu tiên, không tính toán
        KẾT THÚC
    
    
    // Bước 3: Tính Ttb[N] - Khoảng thời gian giữa 2 bản tin
    Ttb[N] = THOIGIAN[N] - THOIGIAN[N-1]  // đơn vị: giây
    
    
    // Bước 4: Kiểm tra Ttb[N] có đủ điều kiện?
    NẾU Ttb[N] > NGUONG_THOI_GIAN_LON:  // > 60 giây
        // Không tính toán vi phạm tốc độ
        // Thống kê vi phạm truyền dữ liệu
        GhiNhanViPhamTruyenDuLieu(N, Ttb[N])
        
        // Reset cờ vi phạm nếu đang trong trạng thái vi phạm
        NẾU Overspeeding_Flag == TRUE:
            Overspeeding_Flag = FALSE
        
        KẾT THÚC
    
    
    // Bước 5: Kiểm tra và tính tốc độ trung bình Vtb[N]
    NẾU Ttb[N] > NGUONG_THOI_GIAN_NHO:  // 10 < Ttb[N] <= 60
        // Tính quãng đường dựa vào tọa độ
        Dtb[N] = TinhKhoangCach(KINHDO[N-1], VIDO[N-1], KINHDO[N], VIDO[N])
        
        // Tính tốc độ trung bình
        Vtb[N] = (Dtb[N] / Ttb[N]) * 3600  // km/h
        
    NGƯỢC LẠI:  // Ttb[N] <= 10 giây
        // Tính tốc độ trung bình từ 2 tốc độ tức thời
        Vtb[N] = (V[N] + V[N-1]) / 2
    
    
    // Bước 6: Tính tốc độ so sánh Vss[N]
    Vss[N] = Vtb[N] - SAI_SO_TOC_DO  // Vss[N] = Vtb[N] - 3
    
    
    // Bước 7: Kiểm tra Ttb[N] <= 10?
    NẾU Ttb[N] <= NGUONG_THOI_GIAN_NHO:
        
        // Bước 8: Tính V[N] = (V[N] + V[N-1]) / 2
        // Đã thực hiện ở bước 5
        
        // Bước 9: Tính Dtb[N] = Vtb[N] * Ttb[N]
        Dtb[N] = Vtb[N] * Ttb[N] / 3600  // Chuyển về km
    
    
    // Bước 10: Kiểm tra Vss[N] > Vlimit[N]?
    NẾU Vss[N] > Vlimit[N]:
        
        // Bước 11: Overspeeding_Flag = True?
        NẾU Overspeeding_Flag == FALSE:
            // Bắt đầu vi phạm mới
            Overspeeding_Flag = TRUE
            Overspeeding_StartTime = THOIGIAN[N]
            Overspeeding_MaxViolation = Vss[N] - Vlimit[N]
            
        NGƯỢC LẠI:
            // Đang trong trạng thái vi phạm, cập nhật giá trị cao nhất
            NẾU (Vss[N] - Vlimit[N]) > Overspeeding_MaxViolation:
                Overspeeding_MaxViolation = Vss[N] - Vlimit[N]
    
    NGƯỢC LẠI:  // Vss[N] <= Vlimit[N]
        
        // Bước 12: Overspeeding_Flag = True?
        NẾU Overspeeding_Flag == TRUE:
            
            // Kết thúc vi phạm
            Overspeeding_EndTime = THOIGIAN[N]
            Overspeeding_Duration = Overspeeding_EndTime - Overspeeding_StartTime
            
            // Bước 13: Kiểm tra thời gian vi phạm >= 20 giây?
            NẾU Overspeeding_Duration >= THOI_GIAN_VI_PHAM_TOI_THIEU:
                
                // Bước 14: Ghi nhận vi phạm
                Vvipham[N] = Overspeeding_MaxViolation
                
                LuuViPham(
                    ThoiGianBatDau = Overspeeding_StartTime,
                    ThoiGianKetThuc = Overspeeding_EndTime,
                    ThoiGianViPham = Overspeeding_Duration,
                    TocDoViPham = Vvipham[N],
                    TocDoToiDa = Vlimit[N],
                    MucDoViPham = XacDinhMucDoViPham(Vvipham[N])
                )
            
            // Reset cờ vi phạm
            Overspeeding_Flag = FALSE
            Overspeeding_MaxViolation = 0
    
    
    // Bước 15: Quay lại chờ bản tin tiếp theo
    KẾT THÚC HÀM


// ============================================
// HÀM PHỤ TRỢ
// ============================================

// Hàm tính khoảng cách giữa 2 tọa độ (Haversine)
HÀM TinhKhoangCach(KINHDO1, VIDO1, KINHDO2, VIDO2):
    
    // Chuyển đổi độ sang radian
    P1X = KINHDO1 * (PI / 180)
    P1Y = VIDO1 * (PI / 180)
    P2X = KINHDO2 * (PI / 180)
    P2Y = VIDO2 * (PI / 180)
    
    // Tính khoảng cách theo công thức Haversine
    Kc = P2X - P1X
    Temp = cos(Kc)
    Temp = Temp * cos(P2Y)
    Temp = Temp * cos(P1Y)
    
    Kc = sin(P1Y)
    Kc = Kc * sin(P2Y)
    Temp = Temp + Kc
    
    Kc = acos(Temp)
    Kc = Kc * 6371  // Bán kính Trái Đất (km)
    
    // Làm tròn đến 4 chữ số thập phân
    Kc = LamTron(Kc, 4)
    
    TRẢ VỀ Kc


// Hàm lấy tốc độ tối đa cho phép tại vị trí
HÀM LayTocDoToiDaChoPhep(KinhDo, ViDo):
    
    // Tìm kiếm trong database biển báo tốc độ
    BienBao = TimBienBaoGanNhat(KinhDo, ViDo)
    
    NẾU BienBao != NULL:
        TRẢ VỀ BienBao.TocDoToiDa
    NGƯỢC LẠI:
        // Áp dụng tốc độ mặc định theo loại đường
        LoaiDuong = XacDinhLoaiDuong(KinhDo, ViDo)
        TRẢ VỀ TocDoMacDinh(LoaiDuong)


// Hàm xác định mức độ vi phạm
HÀM XacDinhMucDoViPham(TocDoViPham):
    
    NẾU TocDoViPham >= 5 VÀ TocDoViPham < 10:
        TRẢ VỀ "VI_PHAM_NHE"  // 5-10 km/h
    
    NẾU TocDoViPham >= 10 VÀ TocDoViPham < 20:
        TRẢ VỀ "VI_PHAM_TRUNG_BINH"  // 10-20 km/h
    
    NẾU TocDoViPham >= 20 VÀ TocDoViPham < 35:
        TRẢ VỀ "VI_PHAM_NANG"  // 20-35 km/h
    
    NẾU TocDoViPham >= 35:
        TRẢ VỀ "VI_PHAM_RAT_NANG"  // >35 km/h
    
    TRẢ VỀ "KHONG_VI_PHAM"


// Hàm ghi nhận vi phạm vào database
HÀM LuuViPham(ThoiGianBatDau, ThoiGianKetThuc, ThoiGianViPham, 
              TocDoViPham, TocDoToiDa, MucDoViPham):
    
    ViPham = {
        BienSoXe: LAY_BIEN_SO_XE(),
        ThoiGianBatDau: ThoiGianBatDau,
        ThoiGianKetThuc: ThoiGianKetThuc,
        ThoiGianViPham: ThoiGianViPham,
        TocDoViPham: LamTron(TocDoViPham, 2),
        TocDoToiDa: TocDoToiDa,
        MucDoViPham: MucDoViPham,
        TrangThai: "CHO_XU_LY"
    }
    
    LUU_VAO_DATABASE(ViPham)
    GUI_THONG_BAO(ViPham)


// Hàm ghi nhận vi phạm truyền dữ liệu
HÀM GhiNhanViPhamTruyenDuLieu(N, ThoiGian):
    
    ViPhamTruyenDuLieu = {
        BienSoXe: LAY_BIEN_SO_XE(),
        BanTinThu: N,
        ThoiGianGianDoan: ThoiGian,
        LoaiViPham: "TRUYEN_DU_LIEU_GIAN_DOAN"
    }
    
    LUU_VAO_DATABASE(ViPhamTruyenDuLieu)


// ============================================
// CHƯƠNG TRÌNH CHÍNH
// ============================================

CHƯƠNG TRÌNH CHÍNH:
    
    // Khởi tạo
    Overspeeding_Flag = FALSE
    Overspeeding_MaxViolation = 0
    N = 0
    
    // Lặp vô hạn để nhận bản tin
    TRONG KHI TRUE:
        
        // Đợi bản tin mới từ thiết bị GSHT
        BanTin = NhanBanTinTuThietBi()
        
        // Lọc nhiễu bản tin
        NẾU LocNhieuBanTin(BanTin) == HOP_LE:
            
            N = N + 1
            
            // Xử lý bản tin
            XuLyBanTin(BanTin)
        
        NGƯỢC LẠI:
            // Bản tin không hợp lệ, bỏ qua
            TIẾP TỤC
    
KẾT THÚC CHƯƠNG TRÌNH


// ============================================
// HÀM LỌC NHIỄU BẢN TIN
// ============================================

HÀM LocNhieuBanTin(BanTin):
    
    // 1. Kiểm tra thời gian
    NẾU BanTin.ThoiGian > THOI_GIAN_HIEN_TAI:
        TRẢ VỀ KHONG_HOP_LE  // Thời gian tương lai
    
    NẾU N > 0 VÀ BanTin.ThoiGian < THOIGIAN[N-1]:
        TRẢ VỀ KHONG_HOP_LE  // Thời gian bản tin sau < bản tin trước
    
    
    // 2. Kiểm tra tọa độ
    NẾU BanTin.KinhDo == 0 HOẶC BanTin.ViDo == 0:
        TRẢ VỀ KHONG_HOP_LE  // Tọa độ = 0
    
    NẾU N > 0:
        KhoangCach = TinhKhoangCach(KINHDO[N-1], VIDO[N-1], 
                                    BanTin.KinhDo, BanTin.ViDo)
        ThoiGian = BanTin.ThoiGian - THOIGIAN[N-1]
        
        NẾU (KhoangCach / ThoiGian * 3600) >= 200:
            TRẢ VỀ KHONG_HOP_LE  // Tọa độ nhảy quá xa
    
    NẾU KHONG NamTrongLanhThoVietNam(BanTin.KinhDo, BanTin.ViDo):
        TRẢ VỀ KHONG_HOP_LE  // Tọa độ ngoài Việt Nam
    
    
    // 3. Kiểm tra tốc độ
    NẾU BanTin.TocDoTucThoi >= NGUONG_TOC_DO_MAX:
        TRẢ VỀ KHONG_HOP_LE  // Tốc độ >= 200 km/h
    
    NẾU BanTin.TocDoTucThoi < 0:
        TRẢ VỀ KHONG_HOP_LE  // Tốc độ âm
    
    NẾU N > 2 VÀ KiemTraTocDoCoDinh(BanTin.TocDoTucThoi):
        TRẢ VỀ KHONG_HOP_LE  // Tốc độ cố định
    
    
    // Bản tin hợp lệ
    TRẢ VỀ HOP_LE

KẾT THÚC HÀM
```

---

## GIẢI THÍCH CÁC BƯỚC THEO LƯU ĐỒ

### Bước 1-2: Khởi đầu
- Nhận bản tin từ thiết bị giám sát hành trình (GSHT)
- Kiểm tra nếu là bản tin đầu tiên thì kết thúc

### Bước 3-4: Kiểm tra khoảng thời gian
- Tính `Ttb[N]` (thời gian giữa 2 bản tin)
- Nếu `Ttb[N] > 60 giây`: Không tính vi phạm, thống kê vi phạm truyền dữ liệu

### Bước 5-6: Tính tốc độ
- Nếu `10 < Ttb[N] <= 60`: Tính dựa trên tọa độ
- Nếu `Ttb[N] <= 10`: Tính trung bình từ tốc độ tức thời
- Tính `Vss[N] = Vtb[N] - 3`

### Bước 7-9: Xử lý trường hợp Ttb <= 10 giây
- Tính lại các thông số dựa trên tốc độ tức thời

### Bước 10-14: Kiểm tra và ghi nhận vi phạm
- So sánh `Vss[N]` với `Vlimit[N]`
- Theo dõi thời gian vi phạm liên tục
- Ghi nhận nếu vi phạm >= 20 giây

### Bước 15: Quay lại chờ bản tin tiếp theo

---

## VÍ DỤ MINH HỌA

```
TÌNH HUỐNG: Xe vi phạm tốc độ

Vlimit = 60 km/h
Sai số = 3 km/h

Bản tin 1: V[1] = 70 km/h, t = 0s
Bản tin 2: V[2] = 75 km/h, t = 5s
Bản tin 3: V[3] = 80 km/h, t = 10s
Bản tin 4: V[4] = 78 km/h, t = 15s
Bản tin 5: V[5] = 76 km/h, t = 25s  (tổng 25s > 20s)
Bản tin 6: V[6] = 55 km/h, t = 30s

TÍNH TOÁN:
- Bản tin 2: Ttb = 5s <= 10
  Vtb[2] = (70 + 75)/2 = 72.5 km/h
  Vss[2] = 72.5 - 3 = 69.5 km/h > 60
  → Bắt đầu vi phạm (Overspeeding_Flag = TRUE)

- Bản tin 3: Vss[3] = 74.5 km/h > 60
  → Tiếp tục vi phạm, cập nhật max = 14.5

- Bản tin 4: Vss[4] = 76 km/h > 60
  → Tiếp tục vi phạm, cập nhật max = 16

- Bản tin 5: Vss[5] = 74 km/h > 60
  → Tiếp tục vi phạm (đã 25s)

- Bản tin 6: Vss[6] = 62.5 km/h (giả sử)
  Vtb[6] = (76+55)/2 = 65.5
  Vss[6] = 62.5 < 60 (hoặc gần 60)
  → Kết thúc vi phạm
  → Thời gian vi phạm = 30s >= 20s
  → GHI NHẬN VI PHẠM: 16 km/h (10-20 km/h)
```

---

## LƯU Ý QUAN TRỌNG

1. **Sai số -3 km/h**: Luôn trừ đi 3 km/h khi so sánh
2. **Thời gian tối thiểu**: Vi phạm phải kéo dài >= 20 giây liên tục
3. **Ghi nhận tốc độ cao nhất**: Lưu giá trị vi phạm lớn nhất trong suốt thời gian vi phạm
4. **Bỏ qua bản tin >= 200 km/h**: Loại bỏ nhiễu
5. **V[N] = 0**: Vẫn tính Vss bình thường

---

*Giải mã được tạo dựa trên lưu đồ thuật toán Phụ lục II, Thông tư 71/2024/TT-BCA*
