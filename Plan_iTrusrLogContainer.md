# Container Logistics Marketplace

## 1. Tổng quan dự án

Sàn giao dịch vận tải container hoạt động theo mô hình **đấu giá / đấu thầu vận chuyển**.

* **Chủ hàng (Shipper)** đăng đơn vận chuyển container kèm yêu cầu cụ thể
* **Nhà xe / tài xế (Carrier / Driver)** tham gia **đấu giá (báo giá)** để giành quyền thực hiện đơn
* Hệ thống lựa chọn **giá + uy tín + điều kiện phù hợp**
* Sau khi trúng thầu, đơn được khóa và chuyển sang giai đoạn thực thi vận chuyển

---

## 2. Mục tiêu hệ thống

* Minh bạch hoá quy trình vận tải container
* Giảm thời gian điều phối
* Theo dõi trạng thái container real-time
* Chuẩn hoá chứng từ (EIR, giám định)
* Tự động hoá thanh toán & công nợ

---

## 3. Các vai trò (Business Roles)

### 3.1 Shipper (Chủ hàng)

* Tạo đơn vận chuyển
* Theo dõi tiến độ
* Thanh toán chi phí

### 3.2 Carrier (Nhà xe)

* Báo giá / nhận đơn
* Quản lý tài xế, xe, mooc
* Thực hiện vận chuyển

### 3.3 Driver (Tài xế)

* Nhận & kích hoạt đơn
* Gate in / gate out
* Chụp hình, ký nhận

### 3.4 Depot

* Quản lý container
* Gate in / gate out
* Giám định container

### 3.5 Admin

* Quản trị hệ thống
* Duyệt đơn đặc biệt
* Xử lý tranh chấp

---

## 4. TODO LIST (Vibe Code – Khởi đầu)

### Phase 0 – Nghiệp vụ sàn đấu giá

* [ ] Xác định mô hình đấu giá (đấu giá ngược – giá thấp thắng)
* [ ] Xác định thời gian mở thầu / đóng thầu
* [ ] Quy tắc chọn người thắng (giá, điểm uy tín, điều kiện)
* [ ] Quy tắc huỷ thầu / mở lại thầu

### Phase 1 – Người dùng & phân quyền

* [ ] Đăng ký / đăng nhập
* [ ] RBAC theo role
* [ ] KYC nhà xe / tài xế

### Phase 2 – Đơn đấu thầu vận chuyển

* [ ] Shipper tạo đơn đấu thầu
* [ ] Carrier / Driver tham gia báo giá
* [ ] Theo dõi danh sách giá thầu
* [ ] Đóng thầu & chọn người thắng

### Phase 3 – Thực thi vận chuyển

* [ ] Khoá đơn sau khi trúng thầu
* [ ] Phân công tài xế
* [ ] Kích hoạt đơn
* [ ] Gate Out → Vận chuyển → Gate In

### Phase 4 – Chứng từ & hoàn tất

* [ ] EIR đầu / cuối
* [ ] Giám định container
* [ ] Xác nhận hoàn tất

### Phase 5 – Thanh toán

* [ ] Thanh toán theo giá trúng thầu
* [ ] Phí phát sinh
* [ ] Đối soát & công nợ

---

## 5. Vòng đời đơn vận chuyển (Order Lifecycle)

```text
NEW
 ↓
QUOTED
 ↓
ACCEPTED
 ↓
ASSIGNED_DRIVER
 ↓
IN_PROGRESS
 ↓
GATE_OUT
 ↓
DELIVERING
 ↓
GATE_IN
 ↓
COMPLETED
 ↓
PAID
```

---

## 6. Flow nghiệp vụ sàn đấu giá vận tải

```text
Shipper tạo đơn đấu thầu
 → Hệ thống mở thầu
 → Carrier / Driver báo giá
 → Hết thời gian đấu thầu
 → Hệ thống xếp hạng giá thầu
 → Shipper / System chọn người thắng
 → Khoá đơn
 → Phân công tài xế
 → Thực thi vận chuyển
 → Hoàn tất & thanh toán
```

---

## 7. Flow đơn Reuse (Nghiệp vụ đặc thù)

```text
E-Depot duyệt Gate Out (Empty)
 → Shipper tạo 2 đơn (Gate Out + Gate In)
 → Carrier nhận 2 đơn
 → Driver kích hoạt
 → Chở container đi đóng hàng
 → Gate In về depot
 → CMS giám định
 → EIR đầu → EIR cuối
 → Hoàn tất
```

---

## 8. Trạng thái container (Container Lifecycle)

* EMPTY
* GATE_OUT
* IN_TRANSIT
* GATE_IN
* INSPECTED
* DAMAGED (nếu có)

---

## 9. Plan Agent (Vibe Code)

### Business Analyst Agent

* Chuẩn hoá nghiệp vụ
* Phát hiện edge case

### Backend Architect Agent

* Thiết kế DB & API
* State machine

### Security Agent

* RBAC
* Audit log
* Anti-fraud

### Dev Agent

* Sinh code API
* Validate logic
* Viết test

---

## 10. Ghi chú mở rộng

* Hệ thống nên hướng event-driven
* Mọi thay đổi trạng thái phải có audit log
* Đơn và container tách biệt nhưng liên kết chặt

---

**Tài liệu này là nền tảng để tiếp tục tách nhỏ thành:**

* Database schema
* API spec
* Flowchart Mermaid
* Sprint plan
