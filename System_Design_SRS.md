# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM
# HỆ THỐNG QUẢN LÝ CHUỖI PHÒNG HÁT KARAOKE
# (Karaoke Booking & POS System)

---

| Thông tin | Chi tiết |
|-----------|----------|
| **Tên dự án** | Hệ thống Quản lý Chuỗi Phòng hát Karaoke |
| **Mã môn học** | IT211 - Web Service |
| **Trường** | Học viện Công nghệ Bưu chính Viễn thông (PTIT) |
| **Phiên bản** | 1.0.0 |
| **Ngày tạo** | 02/07/2026 |
| **Trạng thái** | Draft |

---

## MỤC LỤC

1. [Giới thiệu](#1-giới-thiệu)
2. [Mô tả tổng quan hệ thống](#2-mô-tả-tổng-quan-hệ-thống)
3. [Các bên liên quan (Stakeholders)](#3-các-bên-liên-quan-stakeholders)
4. [Yêu cầu chức năng](#4-yêu-cầu-chức-năng)
5. [Yêu cầu phi chức năng](#5-yêu-cầu-phi-chức-năng)
6. [Thiết kế kiến trúc hệ thống](#6-thiết-kế-kiến-trúc-hệ-thống)
7. [Thiết kế cơ sở dữ liệu](#7-thiết-kế-cơ-sở-dữ-liệu)
8. [Thiết kế API](#8-thiết-kế-api)
9. [Thiết kế giao diện](#9-thiết-kế-giao-diện)
10. [Bảo mật hệ thống](#10-bảo-mật-hệ-thống)
11. [Kế hoạch kiểm thử](#11-kế-hoạch-kiểm-thử)
12. [Kế hoạch triển khai](#12-kế-hoạch-triển-khai)

---

## 1. GIỚI THIỆU

### 1.1 Mục đích tài liệu

Tài liệu này mô tả đầy đủ các yêu cầu chức năng, phi chức năng và thiết kế kiến trúc cho **Hệ thống Quản lý Chuỗi Phòng hát Karaoke (Karaoke Booking & POS System)**. Tài liệu được xây dựng theo chuẩn **IEEE 830-1998** và phục vụ cho quá trình phát triển, kiểm thử và triển khai hệ thống.

### 1.2 Phạm vi hệ thống

Hệ thống quản lý toàn bộ hoạt động của chuỗi phòng hát Karaoke, bao gồm:

- **Đặt phòng trực tuyến** (Online Booking)
- **Quản lý phòng và chi nhánh** (Room & Branch Management)
- **Bán hàng tại quầy** (Point of Sale - POS)
- **Quản lý khách hàng và thành viên** (CRM & Loyalty)
- **Quản lý nhân viên** (Staff Management)
- **Báo cáo và thống kê** (Reports & Analytics)

### 1.3 Định nghĩa và từ viết tắt

| Thuật ngữ | Giải thích |
|-----------|------------|
| POS | Point of Sale - Hệ thống bán hàng tại quầy |
| SRS | Software Requirements Specification - Đặc tả yêu cầu phần mềm |
| API | Application Programming Interface |
| JWT | JSON Web Token - Phương thức xác thực |
| CRM | Customer Relationship Management |
| KPI | Key Performance Indicator |
| CSDL | Cơ sở dữ liệu |
| UI/UX | User Interface / User Experience |
| CDN | Content Delivery Network |

### 1.4 Tài liệu tham khảo

- IEEE Std 830-1998: Recommended Practice for Software Requirements Specifications
- REST API Design Best Practices
- OWASP Security Guidelines
- PCI DSS Standard (Payment Card Industry Data Security Standard)

---

## 2. MÔ TẢ TỔNG QUAN HỆ THỐNG

### 2.1 Bối cảnh kinh doanh

Thị trường Karaoke tại Việt Nam đang phát triển mạnh mẽ với nhu cầu giải trí ngày càng tăng cao. Tuy nhiên, việc quản lý chuỗi phòng Karaoke hiện nay còn thủ công, dễ xảy ra sai sót trong đặt phòng, tính tiền và quản lý dịch vụ. Hệ thống này được xây dựng nhằm **số hóa toàn bộ quy trình** vận hành, nâng cao trải nghiệm khách hàng và tối ưu hóa doanh thu.

### 2.2 Mô hình vận hành

```
┌─────────────────────────────────────────────────────────┐
│                    KARAOKE CHAIN                         │
│                                                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  Chi nhánh 1 │  │  Chi nhánh 2 │  │  Chi nhánh N │    │
│  │             │  │             │  │             │     │
│  │ • Phòng VIP │  │ • Phòng VIP │  │ • Phòng VIP │     │
│  │ • Phòng STD │  │ • Phòng STD │  │ • Phòng STD │     │
│  │ • Phòng SMR │  │ • Phòng SMR │  │ • Phòng SMR │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                          │
│          HỆ THỐNG QUẢN LÝ TRUNG TÂM                     │
│    (Booking + POS + CRM + Reports + Admin)               │
└─────────────────────────────────────────────────────────┘
```

### 2.3 Các loại phòng

| Loại phòng | Sức chứa | Mô tả |
|------------|----------|-------|
| **Phòng Small** | 2–6 người | Phòng nhỏ, thích hợp nhóm nhỏ |
| **Phòng Standard** | 6–12 người | Phòng tiêu chuẩn |
| **Phòng VIP** | 12–20 người | Phòng cao cấp, trang bị đầy đủ |
| **Phòng Party** | 20–50 người | Phòng sự kiện, tiệc lớn |

### 2.4 Các chức năng chính

```
KARAOKE BOOKING & POS SYSTEM
│
├── 🏢 Quản lý Chi nhánh & Phòng
├── 📅 Đặt phòng Online
├── 💰 POS - Thanh toán tại quầy
├── 👥 Quản lý Khách hàng (CRM)
├── 🎁 Chương trình Thành viên
├── 👔 Quản lý Nhân viên
├── 📊 Báo cáo & Thống kê
└── ⚙️ Quản trị Hệ thống
```

---

## 3. CÁC BÊN LIÊN QUAN (STAKEHOLDERS)

### 3.1 Primary Stakeholders

| Actor | Vai trò | Quyền hạn |
|-------|---------|-----------|
| **Khách hàng** | Người đặt phòng, sử dụng dịch vụ | Đặt phòng, xem lịch sử, tích điểm |
| **Nhân viên thu ngân** | Xử lý thanh toán, check-in/out | Quản lý POS, hóa đơn |
| **Nhân viên phục vụ** | Phục vụ đồ uống, hỗ trợ kỹ thuật | Nhận order, cập nhật trạng thái |
| **Quản lý chi nhánh** | Điều hành hoạt động tại chi nhánh | Quản lý phòng, nhân viên, báo cáo chi nhánh |

### 3.2 Secondary Stakeholders

| Actor | Vai trò | Quyền hạn |
|-------|---------|-----------|
| **Admin hệ thống** | Quản trị toàn bộ hệ thống | Full quyền hệ thống |
| **Chủ chuỗi/Ban Giám đốc** | Xem báo cáo tổng hợp | Xem dashboard, báo cáo tất cả chi nhánh |
| **Bộ phận kế toán** | Đối soát doanh thu | Xem báo cáo tài chính |
| **Bộ phận IT** | Vận hành & bảo trì hệ thống | Quản lý hạ tầng, logs |

### 3.3 Use Case Diagram (Mô tả)

**Actor: Khách hàng**
- UC01: Đăng ký tài khoản
- UC02: Đăng nhập / Đăng xuất
- UC03: Tìm kiếm chi nhánh và phòng trống
- UC04: Đặt phòng online
- UC05: Hủy đặt phòng
- UC06: Xem lịch sử đặt phòng
- UC07: Xem điểm thưởng và hạng thành viên
- UC08: Đổi điểm lấy ưu đãi
- UC09: Đánh giá dịch vụ

**Actor: Nhân viên Thu ngân**
- UC10: Check-in khách hàng
- UC11: Mở phòng / Đóng phòng
- UC12: Nhận order dịch vụ (đồ uống, thức ăn)
- UC13: Tạo hóa đơn
- UC14: Áp dụng khuyến mãi
- UC15: Thanh toán (tiền mặt/thẻ/ví điện tử)
- UC16: In hóa đơn

**Actor: Quản lý Chi nhánh**
- UC17: Quản lý danh sách phòng
- UC18: Cập nhật trạng thái phòng
- UC19: Quản lý danh sách dịch vụ và giá
- UC20: Quản lý nhân viên chi nhánh
- UC21: Xem báo cáo doanh thu chi nhánh
- UC22: Quản lý khuyến mãi chi nhánh

**Actor: Admin**
- UC23: Quản lý chi nhánh
- UC24: Quản lý tài khoản người dùng
- UC25: Cấu hình hệ thống
- UC26: Xem báo cáo tổng hợp toàn chuỗi
- UC27: Quản lý chương trình khách hàng thân thiết

---

## 4. YÊU CẦU CHỨC NĂNG

### 4.1 Module Quản lý Chi nhánh & Phòng (Branch & Room Management)

#### FR-001: Quản lý Chi nhánh
- **Mô tả:** Hệ thống cho phép Admin tạo, cập nhật, vô hiệu hóa chi nhánh.
- **Đầu vào:** Tên chi nhánh, địa chỉ, số điện thoại, giờ mở cửa/đóng cửa, ảnh.
- **Đầu ra:** Chi nhánh được tạo với mã duy nhất (branch_id).
- **Điều kiện:** Admin phải đăng nhập với vai trò ADMIN.

#### FR-002: Quản lý Phòng hát
- **Mô tả:** Quản lý thông tin từng phòng trong mỗi chi nhánh.
- **Đầu vào:** Tên phòng, loại phòng, sức chứa, thiết bị, giá theo giờ.
- **Đầu ra:** Phòng được tạo với mã duy nhất, trạng thái mặc định AVAILABLE.
- **Điều kiện:** Quản lý chi nhánh có thể thêm/sửa phòng trong chi nhánh mình.

#### FR-003: Theo dõi Trạng thái Phòng
- **Mô tả:** Hệ thống hiển thị trạng thái phòng theo thời gian thực.
- **Các trạng thái:**
  - `AVAILABLE` - Phòng trống, sẵn sàng đón khách
  - `BOOKED` - Phòng đã được đặt trước (chưa check-in)
  - `OCCUPIED` - Phòng đang có khách sử dụng
  - `CLEANING` - Phòng đang được vệ sinh
  - `MAINTENANCE` - Phòng đang bảo trì
- **Điều kiện:** Cập nhật tự động khi có sự kiện (check-in, check-out, đặt phòng).

### 4.2 Module Đặt Phòng (Booking Management)

#### FR-004: Tìm kiếm Phòng trống
- **Mô tả:** Khách hàng tìm kiếm phòng trống theo tiêu chí.
- **Tìm kiếm theo:** Chi nhánh, ngày/giờ, loại phòng, số người.
- **Đầu ra:** Danh sách phòng trống kèm giá, ảnh, mô tả.

#### FR-005: Đặt Phòng Online
- **Mô tả:** Khách hàng thực hiện đặt phòng qua web/app.
- **Luồng xử lý:**
  1. Chọn chi nhánh → chọn loại phòng → chọn ngày/giờ
  2. Hệ thống kiểm tra phòng còn trống
  3. Khách xác nhận thông tin và đặt cọc (30% giá trị)
  4. Hệ thống gửi email/SMS xác nhận kèm mã QR
  5. Phòng chuyển trạng thái BOOKED
- **Điều kiện:** Khách hàng phải đăng nhập, đặt cọc bắt buộc.

#### FR-006: Hủy Đặt Phòng
- **Mô tả:** Khách hàng có thể hủy đặt phòng trước giờ hẹn.
- **Chính sách hoàn tiền:**
  - Hủy trước 24h: Hoàn 100% tiền cọc
  - Hủy trước 4h: Hoàn 50% tiền cọc
  - Hủy dưới 4h: Không hoàn tiền cọc

#### FR-007: Check-in & Check-out
- **Check-in:** Nhân viên quét mã QR → xác nhận thông tin → mở phòng → tính giờ bắt đầu.
- **Check-out:** Nhân viên đóng phòng → tính tổng thời gian + dịch vụ → xuất hóa đơn.

### 4.3 Module POS - Bán hàng tại quầy

#### FR-008: Quản lý Menu Dịch vụ
- **Mô tả:** Quản lý danh sách đồ uống, thức ăn, dịch vụ thêm.
- **Thông tin:** Tên, mô tả, giá, danh mục, ảnh, trạng thái (còn/hết).
- **Điều kiện:** Quản lý chi nhánh có thể cập nhật giá và trạng thái.

#### FR-009: Xử lý Order
- **Mô tả:** Nhân viên thêm order dịch vụ cho phòng đang hoạt động.
- **Luồng:** Chọn phòng → chọn dịch vụ → xác nhận số lượng → cập nhật hóa đơn.
- **Điều kiện:** Order được cập nhật theo thời gian thực trên màn hình bếp/bar.

#### FR-010: Tính Tiền và Thanh toán
- **Công thức tính tiền:**
  ```
  Tổng = (Thời gian sử dụng × Giá phòng/giờ) + Tổng dịch vụ - Khuyến mãi + Thuế VAT
  ```
- **Phương thức thanh toán:**
  - Tiền mặt (Cash)
  - Thẻ ngân hàng (Debit/Credit Card)
  - Ví điện tử (MoMo, ZaloPay, VNPay)
  - Điểm thành viên

#### FR-011: Quản lý Khuyến mãi
- **Các loại khuyến mãi:**
  - Giảm theo % (VD: giảm 20% tổng hóa đơn)
  - Giảm theo số tiền cố định (VD: giảm 100.000 VNĐ)
  - Combo (VD: thuê phòng 3h tặng 1 khay đồ uống)
  - Happy Hour (giảm giá theo khung giờ)

### 4.4 Module Quản lý Khách hàng (CRM)

#### FR-012: Đăng ký & Quản lý Tài khoản
- **Thông tin đăng ký:** Họ tên, email, số điện thoại, ngày sinh, mật khẩu.
- **Xác thực:** OTP qua SMS/Email.
- **Đăng nhập:** Email/SĐT + mật khẩu hoặc Social Login (Google, Facebook).

#### FR-013: Chương trình Khách hàng Thân thiết (Loyalty)
- **Tích điểm:** 1.000 VNĐ chi tiêu = 1 điểm
- **Hạng thành viên:**

| Hạng | Điểm tích lũy | Ưu đãi |
|------|--------------|--------|
| Bronze | 0 – 999 | Giảm 5% |
| Silver | 1.000 – 4.999 | Giảm 8%, ưu tiên đặt phòng |
| Gold | 5.000 – 19.999 | Giảm 12%, phòng VIP ưu tiên |
| Diamond | 20.000+ | Giảm 15%, dịch vụ butler, phòng miễn phí 1 lần/tháng |

#### FR-014: Lịch sử & Đánh giá
- Xem lịch sử đặt phòng, hóa đơn chi tiết.
- Đánh giá dịch vụ sau khi checkout (1–5 sao + nhận xét).

### 4.5 Module Quản lý Nhân viên

#### FR-015: Quản lý Hồ sơ Nhân viên
- Thông tin: Họ tên, mã NV, vai trò, chi nhánh, lương.
- Phân quyền theo role: ADMIN, MANAGER, CASHIER, STAFF.

#### FR-016: Quản lý Ca làm việc
- Lên lịch ca theo tuần.
- Chấm công vào/ra qua hệ thống hoặc khuôn mặt.
- Báo cáo giờ làm việc theo tháng.

### 4.6 Module Báo cáo & Thống kê

#### FR-017: Báo cáo Doanh thu
- Doanh thu theo ngày / tuần / tháng / năm.
- So sánh doanh thu giữa các chi nhánh.
- Biểu đồ xu hướng doanh thu.

#### FR-018: Báo cáo Vận hành
- Tỷ lệ sử dụng phòng (Room Occupancy Rate).
- Phòng được đặt nhiều nhất.
- Dịch vụ bán chạy nhất.
- Khung giờ cao điểm/thấp điểm.

#### FR-019: Báo cáo Khách hàng
- Số lượng khách hàng mới theo tháng.
- Khách hàng quay lại (Retention Rate).
- Phân tích hạng thành viên.

---

## 5. YÊU CẦU PHI CHỨC NĂNG

### 5.1 Hiệu năng (Performance)

| Chỉ số | Yêu cầu |
|--------|---------|
| Thời gian phản hồi API | < 500ms (95th percentile) |
| Thời gian tải trang | < 2 giây |
| Số người dùng đồng thời | Hỗ trợ 1.000 concurrent users |
| Uptime | 99.9% (tối đa 8.7 giờ downtime/năm) |
| Throughput | 500 requests/second |

### 5.2 Bảo mật (Security)

- **Xác thực:** JWT Access Token (15 phút) + Refresh Token (7 ngày).
- **Mã hóa:** Mật khẩu hash bằng **bcrypt** (salt rounds = 12).
- **Truyền dữ liệu:** Bắt buộc HTTPS/TLS 1.3.
- **Thanh toán:** Tuân thủ chuẩn **PCI DSS**.
- **API:** Rate Limiting (100 requests/phút/IP).
- **Input Validation:** Chống SQL Injection, XSS, CSRF.

### 5.3 Khả năng mở rộng (Scalability)

- Kiến trúc hỗ trợ **horizontal scaling**.
- Database **sharding** theo chi nhánh khi cần thiết.
- Sử dụng **Cache (Redis)** cho dữ liệu truy cập thường xuyên.
- **Message Queue (RabbitMQ/Kafka)** cho xử lý bất đồng bộ.

### 5.4 Độ tin cậy (Reliability)

- **Backup:** Tự động backup database mỗi 6 giờ.
- **Recovery:** RTO ≤ 4 giờ, RPO ≤ 1 giờ.
- **Failover:** Tự động chuyển sang backup server khi server chính gặp sự cố.

### 5.5 Khả năng sử dụng (Usability)

- Giao diện hỗ trợ **đa ngôn ngữ** (Tiếng Việt, Tiếng Anh).
- **Responsive Design** – hoạt động tốt trên mobile, tablet, desktop.
- **Màn hình POS** tối ưu cho màn hình cảm ứng (touch screen).

### 5.6 Khả năng bảo trì (Maintainability)

- Code coverage test ≥ 80%.
- API documentation bằng **Swagger/OpenAPI 3.0**.
- Logging đầy đủ với cấp độ: DEBUG, INFO, WARN, ERROR.

---

## 6. THIẾT KẾ KIẾN TRÚC HỆ THỐNG

### 6.1 Technology Stack

| Tầng | Công nghệ | Lý do chọn |
|------|-----------|------------|
| **Frontend Web** | React.js + TypeScript | SPA, hiệu năng cao, hỗ trợ TypeScript |
| **Mobile App** | React Native | Code sharing với web, đa nền tảng iOS/Android |
| **Backend API** | Node.js + Express.js | Non-blocking I/O, phù hợp real-time |
| **Database chính** | PostgreSQL | ACID compliance, hỗ trợ JSON, quan hệ phức tạp |
| **Cache** | Redis | In-memory, tốc độ cao, session management |
| **Message Queue** | RabbitMQ | Xử lý bất đồng bộ (email, SMS, report) |
| **Search** | Elasticsearch | Tìm kiếm full-text nhanh |
| **File Storage** | AWS S3 | Lưu ảnh phòng, hóa đơn, tài liệu |
| **Payment** | VNPay + MoMo SDK | Phổ biến tại Việt Nam |
| **Authentication** | JWT + OAuth2 | Chuẩn công nghiệp, bảo mật |
| **Deployment** | Docker + Kubernetes | Container hóa, tự động scale |
| **CI/CD** | GitHub Actions | Tự động hóa deploy pipeline |
| **Monitoring** | Prometheus + Grafana | Giám sát hệ thống real-time |

### 6.2 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Web App     │  │  Mobile App  │  │  POS Terminal        │  │
│  │  (React.js)  │  │(React Native)│  │  (Web-based)         │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
└─────────┼─────────────────┼──────────────────────┼─────────────┘
          │                 │                      │
          ▼                 ▼                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API GATEWAY (Nginx)                           │
│         Load Balancer + Rate Limiting + SSL Termination          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┼───────────────────┐
          ▼                ▼                   ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────────┐
│ Auth Service │  │Booking Service│  │   POS Service    │
│  (JWT/OAuth) │  │              │  │                  │
└──────────────┘  └──────────────┘  └──────────────────┘
          │                │                   │
          ▼                ▼                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────────┐   │
│  │ PostgreSQL  │  │    Redis    │  │    AWS S3 Storage     │   │
│  │  (Primary)  │  │   (Cache)   │  │   (Files/Images)     │   │
│  └─────────────┘  └─────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 6.3 Luồng xử lý Đặt phòng (Booking Flow)

```
Khách hàng → [Chọn chi nhánh + loại phòng + thời gian]
           → [Kiểm tra phòng trống - Real-time Check]
           → [Khách xác nhận thông tin]
           → [Thanh toán đặt cọc - VNPay/MoMo]
           → [Hệ thống xác nhận - cập nhật DB]
           → [Gửi Email + SMS xác nhận + QR Code]
           → [Phòng chuyển trạng thái: AVAILABLE → BOOKED]
           → [Đến ngày - Nhân viên quét QR Check-in]
           → [Phòng chuyển trạng thái: BOOKED → OCCUPIED]
```

---

## 7. THIẾT KẾ CƠ SỞ DỮ LIỆU

### 7.1 Danh sách Bảng

| STT | Tên bảng | Mô tả |
|-----|----------|-------|
| 1 | `branches` | Thông tin chi nhánh |
| 2 | `rooms` | Thông tin phòng hát |
| 3 | `room_prices` | Bảng giá phòng theo loại/khung giờ |
| 4 | `customers` | Thông tin khách hàng |
| 5 | `bookings` | Đơn đặt phòng |
| 6 | `invoices` | Hóa đơn thanh toán |
| 7 | `invoice_items` | Chi tiết hóa đơn (dịch vụ) |
| 8 | `services` | Danh sách dịch vụ (đồ uống, thức ăn) |
| 9 | `promotions` | Chương trình khuyến mãi |
| 10 | `loyalty_points` | Điểm tích lũy khách hàng |
| 11 | `employees` | Thông tin nhân viên |
| 12 | `shifts` | Ca làm việc |
| 13 | `reviews` | Đánh giá dịch vụ |
| 14 | `payments` | Giao dịch thanh toán |

### 7.2 Thiết kế Bảng Chi tiết

```sql
-- BẢNG CHI NHÁNH
CREATE TABLE branches (
    branch_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_code     VARCHAR(10) UNIQUE NOT NULL,
    branch_name     VARCHAR(100) NOT NULL,
    address         TEXT NOT NULL,
    district        VARCHAR(50),
    city            VARCHAR(50) NOT NULL,
    phone           VARCHAR(15) NOT NULL,
    email           VARCHAR(100),
    open_time       TIME NOT NULL DEFAULT '08:00:00',
    close_time      TIME NOT NULL DEFAULT '02:00:00',
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG PHÒNG HÁT
CREATE TABLE rooms (
    room_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID NOT NULL REFERENCES branches(branch_id),
    room_code       VARCHAR(20) NOT NULL,
    room_name       VARCHAR(50) NOT NULL,
    room_type       VARCHAR(20) NOT NULL 
                    CHECK (room_type IN ('SMALL','STANDARD','VIP','PARTY')),
    capacity_min    INT NOT NULL,
    capacity_max    INT NOT NULL,
    description     TEXT,
    status          VARCHAR(20) DEFAULT 'AVAILABLE' 
                    CHECK (status IN ('AVAILABLE','BOOKED','OCCUPIED','CLEANING','MAINTENANCE')),
    floor_number    INT,
    amenities       JSONB,
    images          TEXT[],
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(branch_id, room_code)
);

-- BẢNG GIÁ PHÒNG
CREATE TABLE room_prices (
    price_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_type       VARCHAR(20) NOT NULL,
    day_type        VARCHAR(20) CHECK (day_type IN ('WEEKDAY','WEEKEND','HOLIDAY')),
    time_slot       VARCHAR(20) CHECK (time_slot IN ('NORMAL','PEAK','OFF_PEAK')),
    start_hour      TIME,
    end_hour        TIME,
    price_per_hour  DECIMAL(10,2) NOT NULL,
    effective_from  DATE NOT NULL,
    effective_to    DATE,
    is_active       BOOLEAN DEFAULT TRUE
);

-- BẢNG KHÁCH HÀNG
CREATE TABLE customers (
    customer_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_code   VARCHAR(20) UNIQUE NOT NULL,
    full_name       VARCHAR(100) NOT NULL,
    email           VARCHAR(100) UNIQUE,
    phone           VARCHAR(15) UNIQUE NOT NULL,
    date_of_birth   DATE,
    gender          VARCHAR(10) CHECK (gender IN ('MALE','FEMALE','OTHER')),
    password_hash   VARCHAR(255),
    loyalty_tier    VARCHAR(20) DEFAULT 'BRONZE' 
                    CHECK (loyalty_tier IN ('BRONZE','SILVER','GOLD','DIAMOND')),
    total_points    INT DEFAULT 0,
    is_verified     BOOLEAN DEFAULT FALSE,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG ĐẶT PHÒNG
CREATE TABLE bookings (
    booking_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_code    VARCHAR(20) UNIQUE NOT NULL,
    customer_id     UUID REFERENCES customers(customer_id),
    room_id         UUID NOT NULL REFERENCES rooms(room_id),
    branch_id       UUID NOT NULL REFERENCES branches(branch_id),
    booked_date     DATE NOT NULL,
    start_time      TIME NOT NULL,
    end_time        TIME,
    duration_hours  DECIMAL(4,2),
    num_people      INT NOT NULL,
    status          VARCHAR(20) DEFAULT 'PENDING'
                    CHECK (status IN ('PENDING','CONFIRMED','CHECKED_IN','COMPLETED','CANCELLED','NO_SHOW')),
    deposit_amount  DECIMAL(12,2) DEFAULT 0,
    deposit_paid    BOOLEAN DEFAULT FALSE,
    qr_code         TEXT,
    note            TEXT,
    cancelled_at    TIMESTAMP,
    cancel_reason   TEXT,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG HÓA ĐƠN
CREATE TABLE invoices (
    invoice_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_code    VARCHAR(20) UNIQUE NOT NULL,
    booking_id      UUID REFERENCES bookings(booking_id),
    branch_id       UUID NOT NULL REFERENCES branches(branch_id),
    customer_id     UUID REFERENCES customers(customer_id),
    room_fee        DECIMAL(12,2) NOT NULL DEFAULT 0,
    service_fee     DECIMAL(12,2) NOT NULL DEFAULT 0,
    discount_amount DECIMAL(12,2) NOT NULL DEFAULT 0,
    vat_amount      DECIMAL(12,2) NOT NULL DEFAULT 0,
    total_amount    DECIMAL(12,2) NOT NULL,
    payment_status  VARCHAR(20) DEFAULT 'UNPAID'
                    CHECK (payment_status IN ('UNPAID','PARTIAL','PAID')),
    cashier_id      UUID REFERENCES employees(employee_id),
    note            TEXT,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG CHI TIẾT HÓA ĐƠN
CREATE TABLE invoice_items (
    item_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoices(invoice_id),
    service_id      UUID REFERENCES services(service_id),
    item_name       VARCHAR(100) NOT NULL,
    quantity        INT NOT NULL DEFAULT 1,
    unit_price      DECIMAL(10,2) NOT NULL,
    total_price     DECIMAL(10,2) NOT NULL,
    note            TEXT,
    ordered_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG DỊCH VỤ
CREATE TABLE services (
    service_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    branch_id       UUID REFERENCES branches(branch_id),
    service_code    VARCHAR(20) NOT NULL,
    service_name    VARCHAR(100) NOT NULL,
    category        VARCHAR(50) NOT NULL,
    description     TEXT,
    price           DECIMAL(10,2) NOT NULL,
    unit            VARCHAR(20),
    image_url       TEXT,
    is_available    BOOLEAN DEFAULT TRUE,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- BẢNG THANH TOÁN
CREATE TABLE payments (
    payment_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id      UUID NOT NULL REFERENCES invoices(invoice_id),
    payment_method  VARCHAR(30) NOT NULL
                    CHECK (payment_method IN ('CASH','CARD','MOMO','ZALOPAY','VNPAY','POINTS')),
    amount          DECIMAL(12,2) NOT NULL,
    transaction_id  VARCHAR(100),
    payment_status  VARCHAR(20) DEFAULT 'PENDING'
                    CHECK (payment_status IN ('PENDING','SUCCESS','FAILED','REFUNDED')),
    paid_at         TIMESTAMP,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 7.3 ER Diagram (Mô tả quan hệ)

```
branches (1) ──────< rooms (N)
branches (1) ──────< employees (N)
branches (1) ──────< bookings (N)
branches (1) ──────< services (N)

customers (1) ──────< bookings (N)
customers (1) ──────< invoices (N)

rooms (1) ──────< bookings (N)
bookings (1) ──────< invoices (1)
invoices (1) ──────< invoice_items (N)
invoices (1) ──────< payments (N)
services (1) ──────< invoice_items (N)
```

---

## 8. THIẾT KẾ API

### 8.1 Chuẩn API

- **Phong cách:** RESTful API
- **Format dữ liệu:** JSON
- **Xác thực:** Bearer Token (JWT)
- **Base URL:** `https://api.karaoke.vn/v1`
- **Documentation:** Swagger UI tại `/api-docs`

### 8.2 Cấu trúc Response chuẩn

```json
{
  "success": true,
  "message": "Thực hiện thành công",
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  },
  "timestamp": "2026-07-02T08:00:00Z"
}
```

**Response lỗi:**
```json
{
  "success": false,
  "error": {
    "code": "ROOM_NOT_AVAILABLE",
    "message": "Phòng không còn trống trong thời gian này",
    "details": { ... }
  },
  "timestamp": "2026-07-02T08:00:00Z"
}
```

### 8.3 API Xác thực (Authentication)

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| POST | `/auth/register` | Đăng ký tài khoản | Không |
| POST | `/auth/login` | Đăng nhập | Không |
| POST | `/auth/logout` | Đăng xuất | Có |
| POST | `/auth/refresh-token` | Làm mới token | Có |
| POST | `/auth/forgot-password` | Quên mật khẩu | Không |
| POST | `/auth/reset-password` | Đặt lại mật khẩu | OTP |
| POST | `/auth/verify-otp` | Xác thực OTP | Không |

**POST /auth/login - Request:**
```json
{
  "phone": "0901234567",
  "password": "MyPassword123!"
}
```
**POST /auth/login - Response:**
```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
    "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g...",
    "expiresIn": 900,
    "user": {
      "customerId": "uuid-...",
      "fullName": "Nguyễn Văn A",
      "phone": "0901234567",
      "loyaltyTier": "GOLD"
    }
  }
}
```

### 8.4 API Quản lý Phòng

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| GET | `/branches` | Danh sách chi nhánh | Không |
| GET | `/branches/{id}/rooms` | Phòng theo chi nhánh | Không |
| GET | `/rooms/available` | Tìm phòng trống | Không |
| GET | `/rooms/{id}` | Chi tiết phòng | Không |
| POST | `/rooms` | Thêm phòng mới | MANAGER |
| PUT | `/rooms/{id}` | Cập nhật phòng | MANAGER |
| PATCH | `/rooms/{id}/status` | Cập nhật trạng thái | STAFF+ |
| DELETE | `/rooms/{id}` | Vô hiệu hóa phòng | ADMIN |

**GET /rooms/available - Query Params:**
```
branch_id=uuid
date=2026-07-10
start_time=19:00
end_time=22:00
room_type=VIP
num_people=8
```

**GET /rooms/available - Response:**
```json
{
  "success": true,
  "data": [
    {
      "roomId": "uuid-...",
      "roomCode": "VIP-01",
      "roomName": "Phòng VIP Hướng Đông",
      "roomType": "VIP",
      "capacityMin": 10,
      "capacityMax": 20,
      "pricePerHour": 350000,
      "totalPrice": 1050000,
      "amenities": ["Micro không dây", "Màn hình 75 inch", "Sofa cao cấp"],
      "images": ["https://...jpg"],
      "status": "AVAILABLE"
    }
  ]
}
```

### 8.5 API Đặt Phòng

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| POST | `/bookings` | Tạo đặt phòng mới | CUSTOMER |
| GET | `/bookings` | Lịch sử đặt phòng | CUSTOMER |
| GET | `/bookings/{id}` | Chi tiết đặt phòng | CUSTOMER |
| PATCH | `/bookings/{id}/cancel` | Hủy đặt phòng | CUSTOMER |
| PATCH | `/bookings/{id}/checkin` | Check-in | STAFF+ |
| PATCH | `/bookings/{id}/checkout` | Check-out | STAFF+ |

**POST /bookings - Request:**
```json
{
  "roomId": "uuid-...",
  "branchId": "uuid-...",
  "bookedDate": "2026-07-10",
  "startTime": "19:00",
  "endTime": "22:00",
  "numPeople": 8,
  "note": "Sinh nhật bạn thân"
}
```

### 8.6 API POS - Hóa đơn & Thanh toán

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| POST | `/invoices` | Tạo hóa đơn | CASHIER+ |
| GET | `/invoices/{id}` | Chi tiết hóa đơn | CASHIER+ |
| POST | `/invoices/{id}/items` | Thêm dịch vụ | CASHIER+ |
| DELETE | `/invoices/{id}/items/{itemId}` | Xóa dịch vụ | CASHIER+ |
| POST | `/invoices/{id}/apply-promotion` | Áp dụng KM | CASHIER+ |
| POST | `/invoices/{id}/pay` | Thanh toán | CASHIER+ |
| GET | `/invoices/{id}/receipt` | Xuất hóa đơn PDF | CASHIER+ |

**POST /invoices/{id}/pay - Request:**
```json
{
  "paymentMethod": "VNPAY",
  "amount": 1350000,
  "usePoints": 500
}
```

### 8.7 API Báo cáo

| Method | Endpoint | Mô tả | Auth |
|--------|----------|-------|------|
| GET | `/reports/revenue` | Báo cáo doanh thu | MANAGER+ |
| GET | `/reports/rooms/occupancy` | Tỷ lệ sử dụng phòng | MANAGER+ |
| GET | `/reports/services/top-selling` | Dịch vụ bán chạy | MANAGER+ |
| GET | `/reports/customers` | Thống kê khách hàng | MANAGER+ |
| GET | `/reports/summary` | Tổng quan toàn chuỗi | ADMIN |

---

## 9. THIẾT KẾ GIAO DIỆN

### 9.1 Màn hình Dashboard Quản lý Chi nhánh

**Các thông tin hiển thị:**
- **Header:** Tên chi nhánh, thời gian hiện tại, cảnh báo
- **Thống kê nhanh:** Phòng đang dùng / Tổng phòng | Doanh thu hôm nay | Đặt phòng sắp tới
- **Sơ đồ phòng (Floor Map):** Hiển thị màu sắc theo trạng thái
  - 🟢 Xanh = AVAILABLE
  - 🟡 Vàng = BOOKED
  - 🔴 Đỏ = OCCUPIED
  - ⚪ Xám = CLEANING/MAINTENANCE
- **Danh sách order đang chờ**
- **Biểu đồ doanh thu tuần**

### 9.2 Màn hình POS (Thu ngân)

**Bố cục giao diện:**
```
┌───────────────────┬──────────────────────────────┐
│   DANH SÁCH PHÒNG │        CHI TIẾT HÓA ĐƠN       │
│                   │                              │
│  [VIP-01] 2h15p  │  Phòng VIP-01               │
│  [STD-02] 1h30p  │  ⏱ 2 giờ 15 phút           │
│  [SMR-03] 0h45p  │  Tiền phòng: 700.000đ       │
│                   │                              │
│                   │  🍺 Bia Heineken x2: 80.000đ │
│                   │  🥤 Nước ngọt x3: 45.000đ   │
│                   │  🍟 Snack x1: 35.000đ       │
│                   │                              │
│                   │  Tổng: 860.000đ             │
│                   │  VAT (8%): 68.800đ          │
│                   │  ─────────────────────      │
│                   │  TỔNG CỘNG: 928.800đ        │
│                   │                              │
│                   │  [💵 TIỀN MẶT] [💳 THẺ]    │
│                   │  [📱 MOMO]    [📱 VNPAY]    │
└───────────────────┴──────────────────────────────┘
```

### 9.3 Màn hình Đặt phòng (Khách hàng - Web/Mobile)

**Luồng màn hình:**
```
[1. Trang chủ] → [2. Chọn Chi nhánh] → [3. Chọn Ngày/Giờ]
→ [4. Chọn Loại phòng] → [5. Xem phòng trống]
→ [6. Chi tiết phòng] → [7. Xác nhận đặt]
→ [8. Thanh toán cọc] → [9. Xác nhận thành công + QR]
```

### 9.4 Màu sắc chủ đạo

| Màu | HEX | Sử dụng |
|-----|-----|---------|
| Tím đậm | `#2D1B69` | Primary brand color |
| Tím sáng | `#7B2FBE` | Accent, buttons |
| Hồng neon | `#FF2D78` | Highlight, CTA |
| Vàng gold | `#FFD700` | VIP, premium |
| Nền tối | `#0F0F1A` | Dark mode background |
| Trắng | `#FFFFFF` | Text trên nền tối |

---

## 10. BẢO MẬT HỆ THỐNG

### 10.1 Kiến trúc Bảo mật

```
Internet → WAF (Tường lửa ứng dụng)
        → Nginx (Reverse Proxy + Rate Limiting)
        → API Gateway (JWT Validation)
        → Service Layer (RBAC Authorization)
        → Database (Encrypted at rest)
```

### 10.2 Phân quyền (Role-Based Access Control)

| Permission | CUSTOMER | STAFF | CASHIER | MANAGER | ADMIN |
|------------|----------|-------|---------|---------|-------|
| Đặt phòng | ✅ | ❌ | ❌ | ❌ | ✅ |
| Check-in/out | ❌ | ✅ | ✅ | ✅ | ✅ |
| Xử lý thanh toán | ❌ | ❌ | ✅ | ✅ | ✅ |
| Quản lý phòng | ❌ | ❌ | ❌ | ✅ | ✅ |
| Xem báo cáo | ❌ | ❌ | ❌ | ✅ | ✅ |
| Quản lý chi nhánh | ❌ | ❌ | ❌ | ❌ | ✅ |
| Quản trị hệ thống | ❌ | ❌ | ❌ | ❌ | ✅ |

### 10.3 Biện pháp bảo mật

| Rủi ro | Biện pháp |
|--------|-----------|
| SQL Injection | Dùng Parameterized Query / ORM |
| XSS | Sanitize input, Content Security Policy |
| CSRF | CSRF Token, SameSite Cookie |
| Brute Force | Rate Limiting, Account Lockout (5 lần sai) |
| Data Breach | Mã hóa dữ liệu nhạy cảm (AES-256) |
| API Abuse | Rate Limiting (100 req/phút/IP) |
| Insecure Password | Bcrypt hash, yêu cầu mật khẩu mạnh |

---

## 11. KẾ HOẠCH KIỂM THỬ

### 11.1 Phân loại kiểm thử

| Loại kiểm thử | Công cụ | Mục tiêu |
|---------------|---------|---------|
| Unit Test | Jest | Test từng function độc lập |
| Integration Test | Supertest | Test API endpoints |
| E2E Test | Playwright | Test luồng người dùng hoàn chỉnh |
| Performance Test | k6 | Test hiệu năng dưới tải cao |
| Security Test | OWASP ZAP | Phát hiện lỗ hổng bảo mật |

### 11.2 Test Cases mẫu - Chức năng Đặt phòng

| TC-ID | Mô tả | Input | Expected Output | Status |
|-------|-------|-------|-----------------|--------|
| TC-001 | Đặt phòng thành công | Phòng trống, đủ thông tin | Booking confirmed, QR sent | Pass |
| TC-002 | Đặt phòng đã có người đặt | Phòng BOOKED | Lỗi: "Phòng đã được đặt" | Pass |
| TC-003 | Đặt phòng không đủ người | numPeople=1, phòng min=6 | Lỗi: "Số người không hợp lệ" | Pass |
| TC-004 | Đặt phòng không đăng nhập | Token trống | 401 Unauthorized | Pass |
| TC-005 | Hủy đặt phòng trước 24h | Status CONFIRMED | Hoàn 100% cọc, Status CANCELLED | Pass |
| TC-006 | Hủy đặt phòng dưới 4h | Status CONFIRMED | Không hoàn cọc, Status CANCELLED | Pass |

### 11.3 Tiêu chí Chấp nhận (Acceptance Criteria)

- ✅ Code coverage ≥ 80%
- ✅ Tất cả API endpoint hoạt động đúng theo spec
- ✅ Thời gian phản hồi API < 500ms (95th percentile)
- ✅ Không có lỗ hổng bảo mật Critical/High
- ✅ UAT được phê duyệt bởi Quản lý chi nhánh

---

## 12. KẾ HOẠCH TRIỂN KHAI

### 12.1 Môi trường

| Môi trường | Mục đích | URL |
|------------|---------|-----|
| Development | Phát triển | localhost |
| Staging | Kiểm thử UAT | https://staging.karaoke.vn |
| Production | Chạy thực tế | https://karaoke.vn |

### 12.2 CI/CD Pipeline

```
Push Code → GitHub Actions Trigger
         → Run Unit Tests
         → Run Integration Tests
         → Build Docker Image
         → Push to Container Registry
         → Deploy to Staging
         → Run E2E Tests on Staging
         → Manual Approval Gate
         → Deploy to Production
         → Health Check
         → Notify Team (Slack)
```

### 12.3 Kế hoạch Phát triển (Sprint)

| Sprint | Thời gian | Nội dung |
|--------|-----------|----------|
| Sprint 1 | Tuần 1-2 | Setup hạ tầng, Auth module, Database |
| Sprint 2 | Tuần 3-4 | Room management, Branch management |
| Sprint 3 | Tuần 5-6 | Booking module (Online + Offline) |
| Sprint 4 | Tuần 7-8 | POS module, Payment integration |
| Sprint 5 | Tuần 9-10 | CRM, Loyalty program, Mobile App |
| Sprint 6 | Tuần 11-12 | Reports, Analytics, Dashboard |
| Sprint 7 | Tuần 13-14 | Testing, Bug fixes, Security audit |
| Sprint 8 | Tuần 15-16 | UAT, Performance tuning, Go-live |

### 12.4 Yêu cầu Hạ tầng

| Thành phần | Cấu hình tối thiểu |
|------------|-------------------|
| Application Server | 4 vCPU, 8GB RAM, 100GB SSD |
| Database Server | 8 vCPU, 16GB RAM, 500GB SSD |
| Redis Cache | 2 vCPU, 4GB RAM |
| Load Balancer | AWS ALB hoặc Nginx |
| CDN | AWS CloudFront |

---

## PHỤ LỤC

### A. Bảng mã lỗi API

| Error Code | HTTP Status | Mô tả |
|------------|-------------|-------|
| `AUTH_INVALID_TOKEN` | 401 | Token không hợp lệ |
| `AUTH_TOKEN_EXPIRED` | 401 | Token đã hết hạn |
| `FORBIDDEN` | 403 | Không có quyền truy cập |
| `ROOM_NOT_FOUND` | 404 | Phòng không tồn tại |
| `ROOM_NOT_AVAILABLE` | 409 | Phòng đã được đặt |
| `BOOKING_CANNOT_CANCEL` | 422 | Không thể hủy đặt phòng |
| `PAYMENT_FAILED` | 402 | Thanh toán thất bại |
| `VALIDATION_ERROR` | 400 | Dữ liệu đầu vào không hợp lệ |
| `INTERNAL_ERROR` | 500 | Lỗi hệ thống |

### B. Định nghĩa trạng thái hệ thống

**Trạng thái Booking:**
```
PENDING → CONFIRMED → CHECKED_IN → COMPLETED
                    ↓
                CANCELLED
CONFIRMED → NO_SHOW
```

**Trạng thái Payment:**
```
PENDING → SUCCESS → (REFUNDED)
        ↓
      FAILED
```

---

*Tài liệu này được tạo tự động bởi hệ thống AI hỗ trợ thiết kế phần mềm.*
*Phiên bản: 1.0.0 | Ngày: 02/07/2026 | Môn: IT211 - PTIT*
