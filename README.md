# 🚑 Emergency Support — Hệ thống Hỗ trợ Cấp cứu Khẩn cấp & Điều phối 115 Thông minh

> **Tầm nhìn:** Tối ưu hóa "thời gian vàng" trong cấp cứu y tế trên toàn lãnh thổ Việt Nam thông qua nền tảng kết nối thời gian thực giữa **Người dân — Tài xế xe cấp cứu — Trung tâm điều phối 115 — Bác sĩ khoa Cấp cứu**.

---

## 1. Tổng quan Dự án

### 🎯 Mục đích
Khi xảy ra sự cố y tế khẩn cấp, khoảng thời gian chờ xe cấp cứu thường là lúc người gọi hoảng loạn nhất, dễ dẫn đến thao tác sai hoặc bỏ lỡ cơ hội cứu sống nạn nhân. **Emergency Support** ra đời để giải quyết đồng bộ 5 bài toán cốt lõi:
1. **Hỗ trợ tinh thần & Sơ cứu khẩn cấp:** Cung cấp hướng dẫn sơ cứu trực quan, từng bước, dễ thực hiện ngay khi đang hoảng loạn.
2. **Minh bạch hành trình xe cấp cứu:** Hiển thị vị trí xe cấp cứu và thời gian dự kiến đến (ETA) theo thời gian thực để trấn an người gọi.
3. **Dẫn đường tối ưu cho tài xế:** Cung cấp tuyến đường nhanh nhất tới hiện trường (tối ưu cho đặc thù giao thông và hẻm nhỏ tại Việt Nam) và cảnh báo tuyến đường xe đang chạy.
4. **Điều phối thông minh (Trung tâm 115):** Theo dõi toàn bộ mạng lưới xe cấp cứu trên bản đồ và tự động gợi ý xe gần hiện trường nhất để điều phối.
5. **Bàn giao y tế sớm (Khoa Cấp cứu):** Truyền tải trước tình trạng nguy cấp của bệnh nhân về bệnh viện để bác sĩ chuẩn bị phòng cấp cứu, nhân lực và thiết bị trước khi xe tới nơi.

### 🌍 Mục tiêu & Phạm vi
* **Phạm vi triển khai:** Toàn quốc (Việt Nam), bắt đầu từ mô hình thí điểm hẹp và mở rộng dần lên cấp tỉnh/thành phố và quốc gia.
* **Đối tượng phục vụ:** Mọi người dân (không phân biệt độ tuổi, trình độ công nghệ).
* **Khởi nguồn:** Dự án nghiên cứu và phát triển khởi xướng từ sinh viên, hướng tới tính ứng dụng thực tiễn cao.

---

## 2. Kiến trúc Hệ thống (4 Phân hệ cốt lõi)

Hệ thống vận hành trên 4 giao diện chuyên biệt kết nối đồng bộ qua máy chủ trung tâm theo thời gian thực:

| Phân hệ | Đối tượng sử dụng | Chức năng chính |
| :--- | :--- | :--- |
| **1. Citizen App** | Người dân | Nút SOS 1 chạm gửi GPS; theo dõi vị trí xe cấp cứu (ETA); hướng dẫn sơ cứu từng bước kèm âm thanh/hình ảnh. |
| **2. Driver App** | Tài xế xe cấp cứu | Nhận lệnh điều phối; dẫn đường tối ưu theo thời gian thực; cập nhật trạng thái ca cấp cứu; phát tín hiệu tuyến đường đang chạy. |
| **3. 115 Dispatch Web** | Trung tâm cấp cứu 115 | Bản đồ trực quan trạng thái xe (rảnh/bận); tự động gợi ý 3 xe gần nhất; tiếp nhận, phân loại mức độ ưu tiên (Triage) và điều xe. |
| **4. Hospital ER Portal** | Bác sĩ khoa Cấp cứu | Tiếp nhận danh sách xe đang tới viện, thời gian dự kiến đến (ETA) và thông tin tình trạng nguy cấp của bệnh nhân để chuẩn bị trước. |


- **Figma Prototype:** [Xem giao diện tổng quan — Emergency Support](https://www.figma.com/make/cOIYrXBIooBt7mazhP037k/Design-Emergency-Dashboards?t=NLRxaQ1DXE1DfCaY-1)



🔄 Luồng hoạt động chính (Main Flows)

Hệ thống vận hành xuyên suốt 5 luồng nghiệp vụ khép kín từ lúc người dân gọi cấp cứu đến khi bàn giao bệnh nhân tại bệnh viện:

| Luồng | Tên luồng | Tác nhân chính | Kết quả đầu ra |
| :--- | :--- | :--- | :--- |
| **L1** | Gọi SOS & Sơ cứu tức thì | Người dân ↔ Hệ thống | Tạo ca `NEW`, gửi GPS và mở hướng dẫn sơ cứu kèm âm thanh ngay lập tức |
| **L2** | Phân loại & Điều phối xe | Trung tâm 115 ↔ Hệ thống | Gắn mức ưu tiên (Triage) và gợi ý 3 xe rảnh gần hiện trường nhất |
| **L3** | Nhận ca & Dẫn đường tối ưu | Tài xế ↔ Hệ thống ↔ Người dân | Dẫn đường nhanh nhất, cập nhật GPS trực tiếp và ETA về bản đồ 115/Người dân |
| **L4** | Truyền sinh hiệu trước khi tới viện | Y tế trên xe ↔ Bác sĩ ER | Gửi tình trạng nguy cấp & ETA để Khoa Cấp cứu chuẩn bị sẵn phòng hồi sức |
| **L5** | Bàn giao & Đóng ca | Tài xế ↔ Bác sĩ ER ↔ Hệ thống | Đóng ca (`COMPLETED`), lưu trữ bảo mật và trả xe về trạng thái sẵn sàng |

### Sơ đồ tuần tự tổng quan

```mermaid
sequenceDiagram
    autonumber
    actor ND as Người dân
    participant SYS as Hệ thống trung tâm
    actor D115 as Trung tâm 115
    actor TX as Tài xế / Y tế trên xe
    actor ER as Bác sĩ Khoa Cấp cứu

    ND->>SYS: Bấm SOS 1 chạm (Gửi GPS + Triệu chứng)
    SYS-->>ND: Mở sơ cứu từng bước (Có/Không) + Âm thanh trấn an
    SYS->>D115: Đẩy cảnh báo SOS mới lên bản đồ
    D115->>SYS: Phân loại Triage (Đỏ/Vàng/Xanh) & Tìm xe
    SYS-->>D115: Đề xuất 3 xe rảnh gần nhất (Khoảng cách, ETA)
    D115->>TX: Gửi lệnh điều phối (Đếm ngược nhận ca)
    alt Tài xế chấp nhận
        TX->>SYS: Nhận ca (EN_ROUTE_SCENE)
    else Từ chối / Quá giờ
        SYS->>TX: Tự động đẩy lệnh sang xe gần kế tiếp
    end
    TX->>SYS: Phát GPS liên tục theo tuyến nhanh nhất
    SYS-->>ND: Cập nhật vị trí xe cấp cứu & ETA trực tiếp
    TX->>SYS: Đã đón bệnh nhân & Nhập sinh hiệu (TRANSPORTING)
    SYS->>ER: Đẩy hồ sơ nguy cấp + ETA lên ER Dashboard
    alt Bệnh viện sẵn sàng
        ER-->>SYS: Xác nhận & Chuẩn bị phòng cấp cứu
    else Bệnh viện quá tải
        ER-->>SYS: Yêu cầu chuyển tuyến sang bệnh viện dự phòng
    end
    TX->>SYS: Bàn giao bệnh nhân tại viện (COMPLETED)
    ER-->>SYS: Xác nhận tiếp nhận chính thức
    SYS->>SYS: Đóng ca, mã hóa lưu trữ & Trả xe về READY
```

> 📎 **Tài liệu chi tiết:** Xem mô tả từng bước, bảng 7 trạng thái ca cấp cứu và các luồng ngoại lệ tại [docs/mainflows.md](./docs/mainflows.md) *(hoặc sơ đồ luồng người dùng tại [docs/user-flow.png](./docs/user-flow.png))*.

---

## 3. Khung sườn Dự án (Project Skeleton)

### 📂 Cấu trúc thư mục mã nguồn (Monorepo)
```text
emergency-support/
├── apps/
│   ├── citizen-app/          # Giao diện Người dân (Mobile/Web Responsive)
│   ├── driver-app/           # Giao diện Tài xế xe cấp cứu
│   ├── dispatch-web/         # Web Dashboard cho Trung tâm 115
│   └── hospital-web/         # Web Portal cho Bác sĩ khoa Cấp cứu
├── backend/
│   ├── api-gateway/          # Xác thực, phân quyền (Auth/RBAC)
│   ├── dispatch-service/     # Thuật toán tìm xe gần nhất & điều phối
│   ├── tracking-service/     # WebSocket xử lý tọa độ GPS thời gian thực
│   ├── triage-service/       # Quản lý hồ sơ bệnh nhân & kịch bản sơ cứu
│   └── database/             # Schema & Migrations (PostgreSQL + PostGIS)
├── shared/
│   ├── types/                # Định nghĩa dữ liệu dùng chung (SOS, Ambulance, Patient)
│   └── constants/            # Mã trạng thái cấp cứu, danh mục triệu chứng
└── docs/                     # Tài liệu đề án, sơ đồ luồng (User Flow), kịch bản sơ cứu
```

### 🛠 Công nghệ định hướng
* **Frontend / Mobile:** ReactJS / Next.js (Web Dashboard & MVP Responsive), React Native hoặc Flutter (Mobile App giai đoạn mở rộng).
* **Backend & Realtime:** Node.js / Go, WebSocket (Socket.io) hoặc Firebase Realtime Database.
* **Cơ sở dữ liệu:** PostgreSQL + PostGIS (xử lý truy vấn tọa độ địa lý).
* **Bản đồ & Dẫn đường:** Goong Maps / Vietmap API / Leaflet + OpenStreetMap.

### 🗺 Lộ trình phát triển (Từ Cơ bản đến Nâng cao)
* **Giai đoạn 1 — Khung xương cốt lõi (PoC):** Xây dựng luồng dữ liệu thời gian thực (SOS -> 115 -> Tài xế -> Bệnh viện), 4 bảng dữ liệu cơ bản và công cụ giả lập GPS.
* **Giai đoạn 2 — Phiên bản MVP hoàn chỉnh:** Tích hợp thuật toán gợi ý xe gần nhất, bản đồ dẫn đường, theo dõi ETA và bộ kịch bản sơ cứu dạng cây quyết định (Decision Tree) cho các tình huống phổ biến.
* **Giai đoạn 3 — Chuẩn hóa & Thí điểm (Pilot):** Tích hợp gọi thoại/video trực tiếp (WebRTC), cơ chế hoạt động khi mất mạng (Offline-first / SMS GPS), chống gọi phá rối (OTP) và chuẩn hóa bảo mật dữ liệu y tế.
* **Giai đoạn 4 — Quy mô Quốc gia:** Chuyển đổi kiến trúc Microservices chịu tải cao (Redis, Kafka), triển khai đa vùng (Uptime 99.99%) và liên thông hạ tầng quốc gia.

---

## 4. Các bên liên quan (Stakeholders) & Yếu tố Pháp lý

Để dự án vận hành bền vững và mở rộng lên tầm quốc gia, cần có sự phối hợp và cấp phép từ các bên liên quan:

* **Bộ Y tế & Sở Y tế địa phương:**
  * Phê duyệt kết nối vào hệ thống Trung tâm Cấp cứu 115.
  * Thẩm định chuyên môn cho toàn bộ nội dung hướng dẫn sơ cứu.
  * Chuẩn hóa quy định liên thông dữ liệu vào hồ sơ bệnh án điện tử tại Khoa Cấp cứu.
* **Bộ Công an:**
  * Tuân thủ **Nghị định 13/2023/NĐ-CP** về bảo vệ dữ liệu cá nhân nhạy cảm (dữ liệu sức khỏe, vị trí) và Luật An ninh mạng (lưu trữ dữ liệu tại Việt Nam).
  * Phối hợp tích hợp định danh điện tử (VNeID) chống báo giả và phối hợp với CSGT trong việc phân luồng ưu tiên.
* **Bộ Giao thông vận tải & Hạ tầng đô thị:**
  * Phối hợp ở giai đoạn nâng cao để tích hợp vào Hệ thống giao thông thông minh (ITS) và đèn tín hiệu ưu tiên.
* **Đối tác Y khoa & Khối tư nhân (Giai đoạn thí điểm):**
  * Các CLB/tổ chức đào tạo sơ cứu uy tín, giảng viên/bác sĩ Đại học Y (cố vấn chuyên môn).
  * Các đội xe cấp cứu tư nhân và bệnh viện tư nhân (môi trường thí điểm thực tế ban đầu).

---

## 5. Hướng phát triển mở rộng (Future Roadmap)

* **AI Voicebot hỗ trợ tinh thần & Phân loại (Triage):** Nhận diện giọng nói tiếng Việt đa vùng miền để trấn an người gọi rảnh tay, tự động trích xuất triệu chứng và điền sẵn hồ sơ cho tổng đài viên 115.
* **Tích hợp IoT Y tế (IoMT):** Kết nối trực tiếp máy đo nhịp tim, huyết áp, SpO2 trên xe cấp cứu để truyền chỉ số sinh tồn tự động về màn hình Khoa Cấp cứu.
* **Giao thông thông minh (V2X / V2I):**
  * Phát cảnh báo tới các phương tiện giao thông phía trước nhường đường cho xe cấp cứu.
  * Tự động kích hoạt đèn xanh ưu tiên tại các ngã tư trên tuyến đường xe đang di chuyển.
* **Tự động phát hiện tai nạn (Wearables & eCall):** Đồng bộ với đồng hồ thông minh hoặc cảm biến va chạm trên phương tiện để tự động gửi SOS khi nạn nhân bất tỉnh.
* **Liên thông chuẩn Quốc tế & Quốc gia:** Áp dụng chuẩn trao đổi dữ liệu y tế **HL7 / FHIR** và tích hợp vào hệ sinh thái dịch vụ công (VNeID).