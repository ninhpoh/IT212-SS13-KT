# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## HOTEL MANAGEMENT & RESORT SYSTEM

---

### 1. INTRODUCTION (GIỚI THIỆU)

#### 1.1 Purpose (Mục đích)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu nghiệp vụ, chức năng, phi chức năng và kiến trúc hệ thống cho **Hệ thống Quản lý Khách sạn & Khu nghỉ dưỡng (Hotel Management & Resort System)**. 

Mục đích của tài liệu này bao gồm:
*   **Xác định phạm vi:** Định hình rõ ràng phạm vi nghiệp vụ và các giới hạn kỹ thuật của hệ thống.
*   **Cơ sở đồng thuận:** Làm cầu nối thống nhất hiểu biết giữa khách hàng (Ban quản trị khách sạn/resort), đội ngũ phân tích nghiệp vụ (Business Analysts), đội ngũ phát triển phần mềm (Software Engineers), và bộ phận kiểm thử chất lượng (QA/QC).
*   **Căn cứ kiểm thử:** Cung cấp tài liệu tham khảo chính thức để xây dựng các kịch bản kiểm thử (Test Cases) nghiệm thu hệ thống (UAT).
*   **Tài liệu nền tảng:** Làm cơ sở cho việc thiết kế kiến trúc chi tiết, thiết kế cơ sở dữ liệu và lập kế hoạch triển khai dự án trong các giai đoạn tiếp theo.

#### 1.2 Document Conventions (Quy ước tài liệu)
Tài liệu này được biên soạn tuân thủ theo tiêu chuẩn **IEEE Std 830-1998** dành cho việc đặc tả yêu cầu phần mềm. Các quy ước cụ thể bao gồm:

*   **Mã hóa Yêu cầu chức năng (Functional Requirements - FR):** 
    *   Được định dạng dưới dạng: `FR-[Nhóm chức năng]-[Mã số]` (Ví dụ: `FR-RES-001` cho chức năng tạo đặt phòng).
*   **Mã hóa Yêu cầu phi chức năng (Non-Functional Requirements - NFR):** 
    *   Được định dạng dưới dạng: `NFR-[Phân loại]-[Mã số]` (Ví dụ: `NFR-SEC-001` cho yêu cầu bảo mật thông tin).
*   **Độ ưu tiên của yêu cầu (Priority):**
    *   **High (Cao):** Bắt buộc phải có để hệ thống có thể vận hành cơ bản (Core features).
    *   **Medium (Trung bình):** Các chức năng quan trọng hỗ trợ tối ưu hóa quy trình vận hành nhưng có thể triển khai ở các phase sau.
    *   **Low (Thấp):** Các tiện ích mở rộng hoặc tính năng bổ trợ tăng trải nghiệm người dùng.
*   **Thuật ngữ chuyên ngành:** 
    *   *PMS (Property Management System):* Hệ thống quản lý tài sản/vận hành khách sạn.
    *   *OTA (Online Travel Agent):* Các đại lý du lịch trực tuyến (như Agoda, Booking.com, Expedia...).
    *   *Channel Manager:* Hệ thống đồng bộ phòng và giá lên các kênh OTA.
    *   *POS (Point of Sale):* Điểm bán hàng (nhà hàng, spa, quầy bar...).

#### 1.3 Intended Audience and Reading Suggestions (Đối tượng hướng đến & Hướng dẫn đọc)
Tài liệu này được thiết kế để phục vụ các nhóm đối tượng sau:

1.  **Ban Giám đốc & Chủ đầu tư (Sponsors/Stakeholders):** 
    *   *Mục tiêu:* Đánh giá mức độ đáp ứng của hệ thống đối với mục tiêu kinh doanh.
    *   *Gợi ý đọc:* Tập trung vào Phần 1 (Giới thiệu), Phần 2 (Mô tả tổng quan) để hiểu luồng hoạt động tổng thể.
2.  **Đội ngũ Quản lý dự án (Project Managers - PMs):**
    *   *Mục tiêu:* Lập kế hoạch phân bổ tài nguyên, thời gian và quản trị rủi ro.
    *   *Gợi ý đọc:* Đọc toàn bộ tài liệu để hiểu rõ phạm vi và các ràng buộc kỹ thuật.
3.  **Đội ngũ Phát triển (Architects, Developers):**
    *   *Mục tiêu:* Thiết kế kiến trúc hệ thống, xây dựng cơ sở dữ liệu và viết mã nguồn.
    *   *Gợi ý đọc:* Tập trung chi tiết vào Phần 3 (Yêu cầu chức năng), Phần 4 (Giao diện ngoại vi) và Phần 5 (Yêu cầu phi chức năng).
4.  **Đội ngũ Kiểm thử (QA/QC Engineers):**
    *   *Mục tiêu:* Xây dựng kế hoạch kiểm thử và các kịch bản kiểm thử chi tiết.
    *   *Gợi ý đọc:* Đọc kỹ Phần 3 (Yêu cầu chức năng) và Phần 5 (Yêu cầu phi chức năng).

#### 1.4 Product Scope (Phạm vi sản phẩm)
Hệ thống **Hotel Management & Resort System** là giải pháp phần mềm quản trị tổng thể (All-in-one Property Management System - PMS) thế hệ mới, hỗ trợ vận hành đa nền tảng (Web App cho Quản trị viên/Nhân viên và Web/Mobile App cho Khách hàng). Hệ thống nhằm giải quyết các bài toán tối ưu hóa công suất phòng, tự động hóa quy trình nghiệp vụ và nâng cao trải nghiệm khách hàng tại khu nghỉ dưỡng.

**Phạm vi hệ thống bao gồm các phân hệ chính:**
*   **Booking Engine & Channel Manager:** Quản lý đặt phòng trực tuyến trực tiếp và đồng bộ trạng thái phòng với các kênh OTA lớn.
*   **Front Office (Lễ tân):** Thực hiện quy trình Check-in/Check-out nhanh, quản lý hồ sơ khách hàng (Guest Profile), gán phòng tự động.
*   **Housekeeping & Maintenance (Buồng phòng & Bảo trì):** Theo dõi tình trạng phòng thời gian thực, điều phối nhân sự dọn phòng qua ứng dụng di động.
*   **Point of Sale (POS) Integration:** Tích hợp quản lý dịch vụ gia tăng (Nhà hàng, Spa, Gym, Tour du lịch) và cho phép ghi nợ trực tiếp về tài khoản phòng của khách.
*   **Finance & Billing:** Quản lý hóa đơn phức hợp (Split-billing, Group billing), xử lý thanh toán đa kênh (Thẻ, ví điện tử, chuyển khoản) và đối soát doanh thu.
*   **Customer Relationship Management (CRM):** Chương trình khách hàng thân thiết (Loyalty Program), gửi email/SMS chăm sóc tự động.
*   **Dashboard & Analytics (Báo cáo & Phân tích):** Cung cấp các chỉ số vận hành quan trọng như RevPAR (Doanh thu trên mỗi phòng trống), ADR (Giá phòng trung bình hàng ngày), Occ % (Công suất sử dụng phòng) theo thời gian thực dưới dạng biểu đồ trực quan.

**Phạm vi nằm ngoài hệ thống (Out of Scope):**
*   Hệ thống không thay thế phần mềm kế toán thuế chuyên sâu (nhưng cung cấp cổng API xuất dữ liệu tài chính sang SAP/MISA).
*   Không trực tiếp quản lý hạ tầng phần cứng của hệ thống khóa thẻ từ vật lý (chỉ tích hợp thông qua SDK/API của nhà cung cấp khóa khóa phòng).

#### 1.5 References (Tài liệu tham khảo)
1.  IEEE Std 830-1998, *IEEE Recommended Practice for Software Requirements Specifications*.
2.  Tài liệu khảo sát hiện trạng vận hành và quy trình nghiệp vụ tại Khách sạn & Resort đối tác (Khảo sát nội bộ - Tháng 06/2026).
3.  Tài liệu đặc tả API của các đơn vị tích hợp bên thứ ba: VNPAY (Cổng thanh toán), SiteMinder (Channel Manager), Salto (Khóa thẻ từ).

---

### 2. OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

#### 2.1 Business Analysis (Phân tích nghiệp vụ hệ thống)

Dưới đây là bảng phân tích chi tiết về mục tiêu, vấn đề tồn tại, lợi ích kỳ vọng và phạm vi của hệ thống Hotel Management & Resort System:

##### Bảng 1: Bối cảnh, Mục tiêu và Phạm vi dự án
| Tiêu chí | Nội dung chi tiết |
| :--- | :--- |
| **1. Mục tiêu hệ thống** | <ul><li>**Tối ưu hóa công suất phòng (Occupancy Rate):** Nâng cao hiệu suất khai thác buồng phòng thông qua hệ thống tự động.</li><li>**Tự động hóa quy trình vận hành:** Giảm thiểu thao tác thủ công từ khâu đặt phòng, check-in/out, đến dọn phòng.</li><li>**Quản trị tập trung dữ liệu:** Đồng nhất dữ liệu từ tất cả các bộ phận (Lễ tân, Buồng phòng, Nhà hàng/POS, Tài chính) trên một nền tảng duy nhất.</li><li>**Cải thiện trải nghiệm khách hàng:** Giảm thời gian chờ đợi làm thủ tục, cá nhân hóa dịch vụ dựa trên lịch sử lưu trú.</li></ul> |
| **2. Các vấn đề của phương pháp quản lý hiện tại (Thủ công / Hệ thống rời rạc)** | <ul><li>**Trùng lặp phòng (Overbooking / Double-booking):** Không đồng bộ trạng thái phòng theo thời gian thực giữa các kênh OTA (Agoda, Booking.com...) và hệ thống nội bộ dẫn đến tình trạng bán vượt số phòng thực tế.</li><li>**Thất thoát doanh thu (Revenue Leakage):** Việc ghi nhận chi phí dịch vụ gia tăng (ăn uống tại nhà hàng, spa...) vào hóa đơn phòng của khách còn làm thủ công, dễ bị bỏ sót hoặc nhầm lẫn khi check-out.</li><li>**Quản lý buồng phòng kém hiệu quả:** Sự phối hợp giữa Lễ tân và bộ phận Buồng phòng bằng bộ đàm hoặc giấy tờ gây trễ thông tin phòng trống sạch, khiến khách phải đợi lâu để nhận phòng.</li><li>**Báo cáo chậm trễ và thiếu chính xác:** Ban quản lý mất từ 1-3 ngày để tổng hợp dữ liệu doanh thu và hiệu suất vận hành từ các nguồn thủ công.</li></ul> |
| **3. Lợi ích khi sử dụng hệ thống mới** | <ul><li>**Tăng 15 - 25% doanh thu:** Nhờ đồng bộ tự động với các kênh OTA qua Channel Manager và tự động hóa định giá linh hoạt theo mùa vụ/công suất.</li><li>**Tiết kiệm 40% chi phí vận hành buồng phòng:** Nhờ luồng công việc tối ưu hóa tự động cho nhân viên buồng phòng qua Mobile App.</li><li>**Giảm 50% thời gian check-in/out:** Quy trình số hóa giúp rút ngắn thời gian làm thủ tục tại quầy lễ tân xuống dưới 2 phút/khách.</li><li>**Độ chính xác tài chính đạt 99.9%:** Tự động hóa liên kết hóa đơn phòng với các điểm POS dịch vụ giúp ngăn ngừa thất thoát.</li><li>**Ra quyết định nhanh chóng:** Cung cấp Dashboard phân tích trực quan cập nhật theo thời gian thực (Real-time).</li></ul> |
| **4. Phạm vi hệ thống** | <ul><li>**Đối tượng quản lý:** Toàn bộ vòng đời khách hàng tại khách sạn/resort (tìm kiếm phòng, đặt phòng, nhận phòng, tiêu dùng dịch vụ, trả phòng, phản hồi sau dịch vụ).</li><li>**Không gian nghiệp vụ:** Áp dụng cho khối văn phòng (Quản lý, Kế toán), khối vận hành trực tiếp (Lễ tân, Buồng phòng, POS dịch vụ) và Khách hàng (khách lưu trú).</li><li>**Ranh giới tích hợp:** Tích hợp API/SDK với các dịch vụ bên thứ ba (Cổng thanh toán, khóa thẻ từ, thiết bị IoT điều khiển điện phòng, phần mềm hóa đơn điện tử).</li></ul> |

---

##### Bảng 2: Danh sách các Module chính của hệ thống
Hệ thống được thiết kế dưới dạng kiến trúc Module hóa (Modular Architecture) nhằm đảm bảo khả năng mở rộng dễ dàng:

| STT | Tên Module | Mô tả chức năng chi tiết | Vai trò nghiệp vụ |
| :--- | :--- | :--- | :--- |
| **1** | **Booking Engine & Channel Manager** | <ul><li>Cung cấp giao diện đặt phòng trực tuyến trên Website/App của khách sạn.</li><li>Đồng bộ giá phòng và trạng thái phòng thực tế thời gian thực (Real-time) lên các kênh OTA lớn (Booking.com, Expedia, Agoda...) qua API hai chiều.</li></ul> | Tối ưu hóa kênh phân phối, tăng lượng đặt phòng trực tiếp (direct booking) và triệt tiêu lỗi overbooking. |
| **2** | **Front Desk & Room Management (Lễ tân)** | <ul><li>Quản lý trạng thái buồng phòng trực quan (Sơ đồ phòng theo tầng, loại phòng).</li><li>Xử lý Check-in, Check-out, đổi phòng, gia hạn lưu trú.</li><li>Quản lý thông tin định danh khách hàng (quét hộ chiếu/CCCD tự động).</li></ul> | Trung tâm vận hành hàng ngày của khách sạn, đảm bảo dịch vụ khách hàng mượt mà. |
| **3** | **Housekeeping & Maintenance (Buồng phòng)** | <ul><li>Cập nhật trạng thái phòng (Bẩn, Sạch, Đang dọn, Bảo trì).</li><li>Tự động giao việc dọn phòng cho nhân viên thông qua ứng dụng di động dựa trên trạng thái Check-out thực tế.</li><li>Báo cáo sự cố phòng vật lý (hỏng vòi nước, điều hòa...) trực tiếp cho tổ bảo trì.</li></ul> | Rút ngắn thời gian quay vòng phòng, đảm bảo phòng sạch luôn sẵn sàng đón khách mới. |
| **4** | **POS & Service Integration (Điểm bán hàng)** | <ul><li>Quản lý bán hàng và dịch vụ tại các quầy phụ trợ: Nhà hàng, Quầy Bar, Spa, Tour dịch vụ.</li><li>Cho phép chuyển phí dịch vụ vào hóa đơn tổng của phòng (Charge to Room) thông qua mã QR hoặc khóa thẻ từ.</li></ul> | Đa dạng hóa dịch vụ gia tăng, tạo luồng doanh thu phụ trợ và đơn giản hóa thanh toán. |
| **5** | **Finance, Billing & Reporting** | <ul><li>Tự động tổng hợp chi phí phòng, dịch vụ POS, thuế phí để tạo hóa đơn chi tiết.</li><li>Hỗ trợ tách hóa đơn (Split-billing) hoặc gộp hóa đơn đoàn (Group billing).</li><li>Hệ thống báo cáo tự động: RevPAR, ADR, Occupancy Rate, Báo cáo doanh thu theo ca.</li></ul> | Kiểm soát dòng tiền, chống thất thoát tài chính và cung cấp báo cáo quản trị tức thời. |

---

##### Bảng 3: Danh sách các Actors và Mô tả Trách nhiệm
Hệ thống quản lý khách sạn và resort phân quyền chặt chẽ dựa trên các vai trò người dùng (Actors) sau:

| STT | Actor | Mô tả vai trò | Quyền hạn và Trách nhiệm chính trong hệ thống |
| :--- | :--- | :--- | :--- |
| **1** | **Khách hàng (Guest / Customer)** | Người sử dụng dịch vụ lưu trú và các dịch vụ gia tăng tại khách sạn/resort. | <ul><li>Tìm kiếm, chọn lọc phòng trống và thực hiện đặt phòng trực tuyến.</li><li>Thực hiện thanh toán đặt cọc hoặc thanh toán hóa đơn trực tuyến.</li><li>Yêu cầu các dịch vụ phòng qua Mobile App (dọn phòng, gọi món, đặt lịch spa).</li><li>Xem lịch sử hóa đơn và phản hồi đánh giá chất lượng dịch vụ.</li></ul> |
| **2** | **Nhân viên Lễ tân (Receptionist)** | Nhân viên làm việc tại quầy lễ tân trực tiếp tương tác với khách hàng khi đến và đi. | <ul><li>Tiếp nhận yêu cầu đặt phòng trực tiếp tại quầy hoặc qua điện thoại.</li><li>Thực hiện check-in (gán phòng, xác minh danh tính, phát thẻ phòng).</li><li>Tiếp nhận các yêu cầu đặc biệt của khách và chuyển thông tin cho các bộ phận liên quan.</li><li>Xử lý check-out, thanh toán hóa đơn và xuất hóa đơn giá trị gia tăng.</li></ul> |
| **3** | **Nhân viên Buồng phòng (Housekeeper)** | Nhân viên chịu trách nhiệm dọn dẹp vệ sinh phòng và đảm bảo tiêu chuẩn phòng lưu trú. | <ul><li>Xem danh sách các phòng được phân công dọn dẹp trên thiết bị di động cá nhân.</li><li>Cập nhật trạng thái phòng từ "Bẩn" (Dirty) sang "Sạch" (Clean) sau khi hoàn tất dọn dẹp.</li><li>Báo cáo các hư hỏng vật tư, đồ dùng phòng lên hệ thống bảo trì.</li><li>Báo cáo các đồ vật khách bỏ quên (Lost & Found).</li></ul> |
| **4** | **Quản lý / Giám đốc (Hotel Manager / Admin)** | Người điều hành tối cao của khách sạn/resort, quản lý các cấu hình và giám sát tài chính. | <ul><li>Cài đặt cấu hình hệ thống: phân quyền nhân viên, danh mục phòng, chính sách giá phòng theo mùa vụ.</li><li>Theo dõi các báo cáo phân tích doanh thu, hiệu suất phòng, báo cáo ca làm việc của nhân viên.</li><li>Duyệt các khoản chiết khấu, giảm giá đặc biệt cho khách hàng VIP hoặc đối tác lữ hành.</li><li>Phê duyệt ngân sách mua sắm trang thiết bị bảo trì lớn.</li></ul> |

##### Sơ đồ Use Case tổng quát (System Overview Use Case Diagram)
Dưới đây là sơ đồ Use Case tổng quát của hệ thống được thiết kế theo chuẩn UML, thể hiện mối quan hệ giữa các tác nhân chính (Actors) và các chức năng cốt lõi (Use Cases):

```mermaid
flowchart LR
    %% Thiết lập Actors chính (Primary Actors)
    Customer["👤 Customer\n(Khách hàng)"]
    Receptionist["👤 Receptionist\n(Lễ tân)"]
    Housekeeper["👤 Housekeeper\n(Nhân viên buồng phòng)"]
    Manager["👤 Manager\n(Quản lý)"]
    
    %% Thiết lập Tác nhân ngoài / Hệ thống bên thứ ba (Secondary Actors)
    PaymentGateway["🖥️ Payment Gateway\n(Cổng thanh toán)"]
    OTASystem["🖥️ Channel Manager / OTAs\n(Kênh đại lý trực tuyến)"]

    %% Biên giới hệ thống (System Boundary)
    subgraph SystemBoundary["Hệ thống Hotel Management & Resort"]
        UC_Booking(["Booking\n(Đặt phòng)"])
        UC_CheckIn(["Check In\n(Nhận phòng)"])
        UC_CheckOut(["Check Out\n(Trả phòng)"])
        UC_Payment(["Payment\n(Thanh toán)"])
        UC_ManageRooms(["Manage Rooms\n(Quản lý buồng phòng)"])
        UC_GenerateReports(["Generate Reports\n(Báo cáo quản trị)"])
        
        %% Các Use Cases mở rộng (Extension Use Cases)
        UC_ApplyPromo(["Apply Promo Code\n(Áp dụng voucher)"])
        UC_OCRScan(["Scan ID/Passport OCR\n(Quét định danh)"])
        UC_Refund(["Process Refund\n(Hoàn tiền)"])
    end

    %% Mối quan hệ giữa Actor chính và Use Case
    Customer --> UC_Booking
    Customer --> UC_Payment

    Receptionist --> UC_Booking
    Receptionist --> UC_CheckIn
    Receptionist --> UC_CheckOut
    Receptionist --> UC_Payment
    Receptionist --> UC_ManageRooms

    Housekeeper --> UC_ManageRooms

    Manager --> UC_ManageRooms
    Manager --> UC_GenerateReports
    Manager --> UC_Payment

    %% Mối quan hệ giữa Use Case và Tác nhân ngoài (Secondary Actors)
    UC_Booking --> OTASystem
    UC_Payment --> PaymentGateway
    UC_Refund --> PaymentGateway

    %% Mối quan hệ UML giữa các Use Case (include)
    UC_CheckIn -.->|&lt;&lt;include&gt;&gt;| UC_ManageRooms
    UC_CheckOut -.->|&lt;&lt;include&gt;&gt;| UC_Payment
    UC_CheckOut -.->|&lt;&lt;include&gt;&gt;| UC_ManageRooms

    %% Mối quan hệ UML giữa các Use Case (extend)
    UC_ApplyPromo -.->|&lt;&lt;extend&gt;&gt;| UC_Booking
    UC_OCRScan -.->|&lt;&lt;extend&gt;&gt;| UC_CheckIn
    UC_Refund -.->|&lt;&lt;extend&gt;&gt;| UC_Payment

    %% Định dạng CSS cho sơ đồ
    classDef actorStyle fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef externalStyle fill:#eceff1,stroke:#607d8b,stroke-width:2px;
    classDef usecaseStyle fill:#fff9c4,stroke:#fbc02d,stroke-width:1.5px;
    classDef extendStyle fill:#e8f5e9,stroke:#4caf50,stroke-width:1.5px;
    
    class Customer,Receptionist,Housekeeper,Manager actorStyle;
    class PaymentGateway,OTASystem externalStyle;
    class UC_Booking,UC_CheckIn,UC_CheckOut,UC_Payment,UC_ManageRooms,UC_GenerateReports usecaseStyle;
    class UC_ApplyPromo,UC_OCRScan,UC_Refund extendStyle;
    style SystemBoundary fill:#fafafa,stroke:#37474f,stroke-width:2px;
```

##### Giải thích các điểm cập nhật và tinh chỉnh sơ đồ Use Case:
1.  **Bổ sung các Actor còn thiếu:**
    *   **Housekeeper (Nhân viên buồng phòng):** Được bổ sung vì đây là tác nhân trực tiếp tương tác với chức năng cập nhật trạng thái phòng thực tế (Manage Rooms) từ "Bẩn" sang "Sạch", đóng vai trò cốt lõi trong quy trình quay vòng buồng phòng khách sạn.
    *   **Payment Gateway & OTAs System:** Đây là các tác nhân hệ thống bên ngoài (Secondary Actors). Tích hợp các đối tượng này giúp biểu diễn chính xác cơ chế hoạt động thực tế của hệ thống PMS hiện đại (tự động thanh toán qua cổng và đồng bộ trạng thái phòng lên các sàn như Agoda, Booking.com).
2.  **Bổ sung các Use Case phụ trợ phục vụ quan hệ mở rộng:**
    *   **Apply Promo Code (Áp dụng voucher):** Mở rộng tính năng Booking.
    *   **Scan ID/Passport OCR (Quét định danh):** Mở rộng tính năng làm thủ tục Check In trực tiếp.
    *   **Process Refund (Hoàn tiền):** Mở rộng phân hệ Payment.
3.  **Chi tiết hóa mối quan hệ UML (include & extend):**
    *   **Mối quan hệ `<<include>>` (Bắt buộc):**
        *   Khi thực hiện *Check In*, hệ thống bắt buộc phải cập nhật trạng thái buồng phòng (*Manage Rooms*) thành "Có khách ở".
        *   Khi thực hiện *Check Out*, hệ thống bắt buộc phải chạy tính năng thanh toán công nợ (*Payment*) và đổi trạng thái phòng (*Manage Rooms*) thành "Trống bẩn".
    *   **Mối quan hệ `<<extend>>` (Không bắt buộc/Tùy chọn):**
        *   *Apply Promo Code* mở rộng *Booking*: Khách hàng có thể tùy chọn nhập hoặc không nhập mã giảm giá khi đặt phòng trực tuyến.
        *   *Scan ID/Passport OCR* mở rộng *Check In*: Lễ tân có thể quét nhanh giấy tờ hoặc chọn nhập liệu thông tin định danh bằng tay.
        *   *Process Refund* mở rộng *Payment*: Chỉ được gọi trong kịch bản hủy phòng/hủy dịch vụ được duyệt hoàn tiền.


---

### 3. SYSTEM FEATURES (YÊU CẦU CHỨC NĂNG - FUNCTIONAL REQUIREMENTS)

#### 3.1 Booking Management (Quản lý Đặt phòng)
Phân hệ này chịu trách nhiệm quản lý toàn bộ quy trình đặt phòng từ lúc khách hàng tìm kiếm phòng trống cho đến khi hoàn tất đặt phòng, cũng như đồng bộ thông tin đặt phòng với hệ thống bên ngoài.

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Actor sử dụng | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **FR-BKM-001** | Tìm kiếm phòng trống | Tìm kiếm phòng theo thời gian (check-in/check-out), số lượng khách (người lớn/trẻ em), loại phòng, và khoảng giá. Hiển thị danh sách phòng trống thực tế kèm mô tả, hình ảnh và tiện ích phòng. | Khách hàng, Nhân viên Lễ tân | High |
| **FR-BKM-002** | Tạo mới đặt phòng (Booking) | Nhập thông tin đặt phòng (thông tin khách, loại phòng, số lượng, ngày nhận/trả, ghi chú đặc biệt). Tạo mã đặt phòng duy nhất (Booking ID) và tự động giữ phòng tạm thời trong thời gian chờ thanh toán (nếu đặt trực tuyến). | Khách hàng, Nhân viên Lễ tân | High |
| **FR-BKM-003** | Thay đổi đặt phòng | Cho phép thay đổi thông tin đặt phòng (ngày lưu trú, loại phòng, thông tin người ở, áp dụng voucher giảm giá) trước thời hạn check-in theo quy định. Hệ thống tự động tính toán lại chênh lệch giá phòng và cập nhật tình trạng phòng. | Khách hàng, Nhân viên Lễ tân | Medium |
| **FR-BKM-004** | Hủy đặt phòng | Hủy yêu cầu đặt phòng và cập nhật trạng thái phòng thành trống trên hệ thống. Tự động kiểm tra chính sách hủy phòng để áp dụng mức phí phạt hủy phòng phù hợp (nếu có). | Khách hàng, Nhân viên Lễ tân | High |
| **FR-BKM-005** | Đồng bộ kênh OTA (Channel Manager) | Tự động đồng bộ số lượng phòng trống và giá phòng theo thời gian thực (Real-time) lên các đại lý trực tuyến (OTA) khi có đặt phòng mới từ hệ thống hoặc ngược lại. | Hệ thống (Tự động), Quản lý | High |
| **FR-BKM-006** | Quản lý danh sách đặt phòng (Booking List) | Giao diện quản lý toàn bộ các đặt phòng theo trạng thái: Đã đặt, Đang giữ phòng, Đã check-in, Đã check-out, Đã hủy. Bộ lọc linh hoạt theo thời gian, tên khách hàng hoặc mã booking. | Nhân viên Lễ tân, Quản lý | High |

---

#### 3.2 Room Management (Quản lý Phòng)
Phân hệ này giúp kiểm soát toàn bộ trạng thái vật lý của buồng phòng, sắp xếp gán phòng và điều phối công tác làm vệ sinh dọn phòng.

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Actor sử dụng | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **FR-ROM-001** | Sơ đồ phòng trực quan (Room Grid View) | Hiển thị trạng thái phòng theo dạng lưới (Grid) hoặc sơ đồ tầng thực tế. Trạng thái phòng được phân biệt bằng màu sắc rõ ràng: Phòng trống sạch (VD: Xanh), Phòng trống bẩn (Đỏ), Phòng có khách ở (Vàng), Phòng đang dọn (Cam), Phòng bảo trì (Xám). | Nhân viên Lễ tân, Nhân viên Buồng phòng, Quản lý | High |
| **FR-ROM-002** | Gán phòng (Room Assignment) | Tự động gán số phòng cụ thể cho các đặt phòng chuẩn bị check-in (ưu tiên gán phòng trống sạch). Cho phép Lễ tân kéo thả hoặc gán phòng thủ công theo yêu cầu đặc biệt của khách hàng. | Nhân viên Lễ tân | High |
| **FR-ROM-003** | Cập nhật trạng thái dọn phòng | Cho phép nhân viên buồng phòng cập nhật trạng thái dọn dẹp (đang dọn, đã dọn xong) của phòng qua ứng dụng di động. Trạng thái phòng ngay lập tức đồng bộ về giao diện của Lễ tân. | Nhân viên Buồng phòng | High |
| **FR-ROM-004** | Kiểm tra chất lượng phòng (Room Inspection) | Cho phép Trưởng bộ phận Buồng phòng hoặc Giám sát viên kiểm tra và xác nhận trạng thái phòng "Đã dọn xong" đạt tiêu chuẩn đón khách (Clean & Inspected) trước khi chuyển trạng thái phòng sang sẵn sàng Check-in. | Quản lý (Giám sát Buồng phòng) | Medium |
| **FR-ROM-005** | Quản lý yêu cầu bảo trì phòng | Khởi tạo phiếu yêu cầu bảo trì thiết bị trong phòng khi phát hiện sự cố (hỏng bóng đèn, vòi nước...). Khóa phòng trên hệ thống (Out of Order - OOO) để không cho phép gán phòng này cho khách mới trong thời gian sửa chữa. | Nhân viên Buồng phòng, Quản lý | High |

---

#### 3.3 Payment Management (Quản lý Thanh toán)
Phân hệ đảm bảo ghi nhận chính xác mọi chi phí phát sinh của khách hàng và thực hiện quy trình tính hóa đơn, đối soát tài chính an toàn.

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Actor sử dụng | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **FR-PAY-001** | Tạo hóa đơn tổng hợp (Folio / Invoice) | Tự động tổng hợp toàn bộ các chi phí phát sinh của khách lưu trú (tiền phòng, thuế, phí dịch vụ giặt là, gọi món ăn uống tại nhà hàng, spa...) vào một mã hồ sơ tài chính (Folio) duy nhất gắn liền với phòng. | Nhân viên Lễ tân, Quản lý | High |
| **FR-PAY-002** | Tách/Gộp hóa đơn (Split / Group Billing) | Cho phép Lễ tân chia hóa đơn phòng thành nhiều hóa đơn nhỏ (ví dụ: tách tiền phòng cho công ty trả, tiền dịch vụ ăn uống khách tự trả), hoặc gộp hóa đơn của nhiều phòng đi cùng một đoàn vào một hóa đơn thanh toán chung. | Nhân viên Lễ tân | High |
| **FR-PAY-003** | Xử lý thanh toán đa phương thức | Hỗ trợ nhiều cổng/phương thức thanh toán khác nhau bao gồm: Tiền mặt, Thẻ tín dụng (quẹt thẻ qua POS ngân hàng), Chuyển khoản ngân hàng (quét mã VietQR động), Ví điện tử (MoMo, VNPAY-QR) và tích hợp đối soát tự động từ cổng thanh toán. | Khách hàng, Nhân viên Lễ tân | High |
| **FR-PAY-004** | Ghi nợ dịch vụ về phòng (Charge to Room) | Khách hàng tiêu dùng dịch vụ tại các POS (Nhà hàng, Spa) có thể lựa chọn ghi nợ chi phí về phòng bằng cách ký xác nhận hoặc quét thẻ từ phòng. Hệ thống tự động kiểm tra hạn mức và ghi nhận chi phí vào Folio phòng. | Khách hàng, Nhân viên Lễ tân | High |
| **FR-PAY-005** | Bàn giao ca và Đối soát tài chính | Cuối mỗi ca làm việc, hệ thống yêu cầu Lễ tân thực hiện kiểm tiền mặt, đối soát danh sách giao dịch thẻ, QR code thực tế với báo cáo hệ thống. Xuất biên bản bàn giao ca tài chính chi tiết. | Nhân viên Lễ tân, Quản lý | High |

---

#### 3.4 Customer Management (Quản lý Khách hàng)
Phân hệ này đóng vai trò lưu trữ và xử lý hồ sơ khách hàng nhằm cá nhân hóa dịch vụ chăm sóc và duy trì mối quan hệ bền vững với khách hàng.

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Actor sử dụng | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **FR-CUS-001** | Quản lý Hồ sơ khách hàng (Customer Profile) | Tạo và lưu trữ hồ sơ định danh duy nhất cho từng khách hàng bao gồm: Họ tên, Số điện thoại, Email, Quốc tịch, Số giấy tờ tùy thân (CCCD/Passport), Ảnh chụp chân dung. | Nhân viên Lễ tân, Quản lý | High |
| **FR-CUS-002** | Tự động quét giấy tờ tùy thân (OCR Scanner) | Tích hợp camera hoặc máy quét chuyên dụng để tự động trích xuất thông tin từ ảnh chụp thẻ CCCD hoặc Hộ chiếu của khách để điền nhanh vào hồ sơ khi làm thủ tục Check-in, giảm lỗi nhập liệu thủ công. | Nhân viên Lễ tân | Medium |
| **FR-CUS-003** | Quản lý lịch sử lưu trú & sở thích | Tự động lưu trữ lịch sử các lần lưu trú trước đây, chi tiêu tích lũy, các yêu cầu đặc biệt thường dùng (ví dụ: phòng không hút thuốc, gối cao, tầng cao) để nhân viên lễ tân chuẩn bị sẵn sàng phục vụ khi khách quay lại. | Nhân viên Lễ tân, Quản lý | Medium |
| **FR-CUS-004** | Chương trình thành viên thân thiết (Loyalty Program) | Tích điểm dựa trên doanh số chi tiêu thực tế của khách hàng tại resort. Tự động xếp hạng thành viên (Bạc, Vàng, Kim Cương) và áp dụng các chính sách chiết khấu phòng hoặc dịch vụ tương ứng theo hạng thành viên. | Khách hàng, Quản lý | Medium |
| **FR-CUS-005** | Tự động gửi Email/SMS CSKH | Tự động gửi email/SMS chúc mừng sinh nhật, gửi khảo sát mức độ hài lòng (CSAT) sau khi khách check-out, và gửi thông báo khuyến mãi cá nhân hóa dựa trên hành vi tiêu dùng trước đó. | Quản lý, Hệ thống (Tự động) | Low |

---

#### 3.5 Report Management (Quản lý Báo cáo)
Cung cấp các công cụ báo cáo phân tích số liệu vận hành và tài chính thời gian thực giúp Ban quản lý đưa ra quyết định chiến lược hiệu quả.

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Actor sử dụng | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **FR-REP-001** | Báo cáo công suất phòng (Occupancy Reports) | Thống kê tỷ lệ lấp đầy phòng (Occupancy Rate %) theo ngày, tuần, tháng, năm. So sánh hiệu suất giữa các loại phòng và chỉ ra các khung giờ cao điểm/thấp điểm trong năm. | Quản lý | High |
| **FR-REP-002** | Báo cáo doanh số & Các chỉ số PMS chủ chốt | Báo cáo chi tiết các chỉ số tài chính vận hành khách sạn tiêu chuẩn bao gồm: Doanh thu phòng, ADR (Giá phòng trung bình ngày), RevPAR (Doanh thu trên mỗi phòng trống), Doanh thu dịch vụ phụ trợ (F&B, Spa). | Quản lý | High |
| **FR-REP-003** | Báo cáo doanh thu theo nguồn khách | Phân tích nguồn gốc đặt phòng để đánh giá kênh mang lại hiệu quả cao nhất: Trực tiếp qua Web/App, qua các kênh OTA cụ thể, hoặc qua đại lý lữ hành (TA) để điều chỉnh chiến lược giá. | Quản lý | Medium |
| **FR-REP-004** | Dự báo hiệu suất vận hành (Forecasting Report) | Dựa trên dữ liệu lịch sử lưu trú và xu hướng đặt phòng hiện tại để đưa ra dự báo về tỷ lệ lấp đầy phòng và doanh thu dự kiến trong 30, 60, 90 ngày tiếp theo. | Quản lý | Medium |
| **FR-REP-005** | Báo cáo nhật ký hoạt động (Audit Trail / Logs) | Ghi nhận chi tiết tất cả hành động thay đổi dữ liệu nhạy cảm trên hệ thống (thay đổi giá phòng, xóa đặt phòng, sửa hóa đơn) kèm thông tin định danh nhân viên thực hiện, địa chỉ IP và mốc thời gian cụ thể. | Quản lý | High |

---

### 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Dưới đây là bảng đặc tả chi tiết các yêu cầu phi chức năng nhằm đảm bảo hệ thống vận hành ổn định, an toàn và có khả năng mở rộng tốt:

| Nhóm yêu cầu | Mã yêu cầu | Tiêu chí chi tiết | Chỉ số đo lường & Ràng buộc kỹ thuật | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- |
| **Performance** *(Hiệu năng)* | **NFR-PER-001** | Thời gian phản hồi hệ thống | <ul><li>Thời gian phản hồi (Response Time) cho các yêu cầu tìm kiếm phòng trống, tải trang không quá **2 giây** dưới môi trường mạng thông thường.</li><li>Các giao dịch thanh toán và xuất hóa đơn phức tạp phản hồi không quá **3 giây**.</li></ul> | High |
| | **NFR-PER-002** | Khả năng chịu tải đồng thời | <ul><li>Hệ thống hỗ trợ tối thiểu **500 người dùng hoạt động đồng thời (Concurrent Users)** tại cùng một thời điểm mà không gây suy giảm hiệu năng hoặc treo hệ thống.</li></ul> | High |
| **Security** *(Bảo mật)* | **NFR-SEC-001** | Mã hóa đường truyền & Dữ liệu | <ul><li>Toàn bộ dữ liệu truyền tải giữa Client và Server bắt buộc phải mã hóa bằng giao thức **HTTPS (SSL/TLS 1.3)**.</li><li>Mật khẩu người dùng được mã hóa một chiều bằng thuật toán băm **bcrypt** hoặc **Argon2** trước khi lưu vào Cơ sở dữ liệu.</li></ul> | High |
| | **NFR-SEC-002** | Bảo mật thanh toán & Phân quyền | <ul><li>Tuân thủ tiêu chuẩn bảo mật dữ liệu thẻ thanh toán **PCI-DSS**. Hệ thống không lưu trữ thông tin nhạy cảm của thẻ khách hàng (số CVV/CVC, mã PIN).</li><li>Áp dụng mô hình **Kiểm soát truy cập dựa trên vai trò (RBAC)** để phân quyền truy cập chặt chẽ cho từng Actor.</li></ul> | High |
| **Availability** *(Độ sẵn sàng)* | **NFR-AVA-001** | Thời gian hoạt động liên tục | <ul><li>Cam kết thời gian hoạt động liên tục (Uptime SLA) tối thiểu **99.9%** mỗi tháng (tương đương thời gian ngừng hoạt động tối đa không quá ~43 phút/tháng).</li></ul> | High |
| | **NFR-AVA-002** | Khả năng khôi phục sau sự cố | <ul><li>**RTO (Recovery Time Objective):** Dưới **2 giờ** để khôi phục toàn bộ hệ thống sau sự cố nghiêm trọng.</li><li>**RPO (Recovery Point Objective):** Dưới **15 phút** dữ liệu tối đa chấp nhận bị mất.</li></ul> | High |
| **Scalability** *(Khả năng mở rộng)* | **NFR-SCA-001** | Khả năng mở rộng hạ tầng | <ul><li>Hệ thống được phát triển theo kiến trúc **Modular Monolith** hoặc **Microservices**, sẵn sàng hỗ trợ **Auto-scaling** (Tự động tăng số lượng instance xử lý backend) trên Cloud khi lượng truy cập tăng gấp 5 lần vào mùa cao điểm du lịch.</li></ul> | Medium |
| **Reliability** *(Độ tin cậy)* | **NFR-REL-001** | Thời gian vận hành không lỗi | <ul><li>**MTBF (Mean Time Between Failures):** Tối thiểu **3 tháng** vận hành liên tục không gặp lỗi nghiêm trọng làm ngắt quãng hoạt động của bất kỳ phân hệ chính nào.</li></ul> | High |
| | **NFR-REL-002** | Quản lý và xử lý ngoại lệ | <ul><li>Mọi lỗi phát sinh ở Backend phải được bắt (catch) và trả về thông báo lỗi thân thiện ở Frontend, không hiển thị mã nguồn hoặc lỗi hệ thống thô (stack trace) cho người dùng cuối.</li></ul> | High |
| **Backup** *(Sao lưu)* | **NFR-BAK-001** | Cơ chế sao lưu tự động | <ul><li>**Sao lưu toàn bộ (Full Backup):** Tự động thực hiện vào lúc 02:00 AM hàng ngày.</li><li>**Sao lưu gia tăng (Incremental Backup):** Thực hiện mỗi **15 phút** một lần đối với dữ liệu giao dịch đặt phòng và tài chính.</li><li>Dữ liệu sao lưu phải được mã hóa (AES-256) và lưu trữ tại **Cloud Storage** tách biệt.</li></ul> | High |
| **Logging** *(Ghi nhật ký)* | **NFR-LOG-001** | Nhật ký truy vết (Audit Trail) | <ul><li>Ghi nhận nhật ký chi tiết cho toàn bộ hành động tạo, sửa, xóa dữ liệu trên hệ thống.</li><li>Nhật ký tài chính và thay đổi giá phòng phải lưu trữ tối thiểu **2 năm** và không thể sửa đổi bởi bất kỳ người dùng nào (kể cả Admin).</li></ul> | High |
| **Maintainability** *(Khả năng bảo trì)* | **NFR-MNT-001** | Quy trình cập nhật & Kiểm thử | <ul><li>Hỗ trợ quy trình triển khai liên tục **CI/CD** cho phép cập nhật phần mềm không downtime (Zero-downtime deployment).</li><li>Độ bao phủ kiểm thử đơn vị (**Unit Test Coverage**) của mã nguồn đạt tối thiểu **80%**.</li></ul> | Medium |
| **Browser Compatibility** *(Tương thích trình duyệt)* | **NFR-BRW-001** | Khả năng tương thích trình duyệt | <ul><li>Hệ thống giao diện Web (Admin và Booking Engine) hoạt động ổn định và hiển thị đồng nhất trên các trình duyệt phổ biến: Google Chrome, Apple Safari, Mozilla Firefox và Microsoft Edge (phiên bản mới nhất).</li></ul> | High |
| **Mobile Compatibility** *(Tương thích di động)* | **NFR-MOB-001** | Thiết kế đáp ứng và ứng dụng di động | <ul><li>Giao diện Booking Engine cho khách hàng đạt chuẩn **Responsive Design** tối ưu cho màn hình điện thoại di động và máy tính bảng.</li><li>Ứng dụng di động dành cho nhân viên buồng phòng và lễ tân hỗ trợ hệ điều hành **Android 10.0 trở lên** và **iOS 14.0 trở lên**.</li></ul> | High |

---

### 5. SYSTEM USE CASES (DANH SÁCH USE CASE CHI TIẾT)

Dưới đây là bảng tổng hợp và đặc tả tóm tắt danh sách các Use Case cốt lõi của hệ thống Hotel Management & Resort System:

| Mã Use Case | Tên Use Case | Actor chính | Mô tả tóm tắt | Điều kiện tiên quyết (Precondition) | Điều kiện sau thực hiện (Postcondition) | Độ ưu tiên |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UC-BKM-001** | Đặt phòng trực tuyến | Khách hàng (Guest) | Khách hàng tìm kiếm phòng, chọn loại phòng mong muốn, điền thông tin cá nhân và thực hiện thanh toán đặt cọc để giữ phòng trực tuyến. | Khách sạn còn phòng trống tương thích với bộ lọc tìm kiếm của khách hàng. | Một đặt phòng mới được khởi tạo ở trạng thái "Đang giữ phòng" (Pending Payment) hoặc "Đã xác nhận" (Confirmed); hệ thống gửi email xác nhận. | High |
| **UC-ROM-001** | Nhận phòng (Check-in) | Nhân viên Lễ tân | Nhân viên lễ tân tiếp đón khách, quét thông tin giấy tờ định danh, xác minh phòng trống sạch, gán số phòng vật lý và kích hoạt thẻ từ phòng. | Khách hàng có mã đặt phòng (Booking ID) hợp lệ; phòng được gán phải ở trạng thái "Trống sạch" (Clean & Inspected). | Trạng thái phòng cập nhật thành "Có khách ở" (Occupied); hồ sơ khách hàng liên kết với phòng; thẻ phòng được kích hoạt. | High |
| **UC-ROM-002** | Cập nhật trạng thái buồng phòng | Nhân viên Buồng phòng | Nhân viên buồng phòng dọn dẹp phòng xong và sử dụng ứng dụng di động để chuyển đổi trạng thái của phòng, giúp lễ tân có phòng sạch đón khách mới. | Phòng hiện tại đang có trạng thái "Trống bẩn" (Vacant Dirty) hoặc "Khách ở bẩn" (Occupied Dirty). | Trạng thái phòng cập nhật thành "Sạch" (Clean) hoặc "Đã kiểm tra" (Inspected); đồng bộ ngay lập tức về sơ đồ phòng lễ tân. | High |
| **UC-ROM-003** | Trả phòng (Check-out) | Nhân viên Lễ tân | Khách trả phòng, lễ tân phối hợp kiểm tra phòng thực tế, tổng hợp hóa đơn dịch vụ phát sinh, xử lý thanh toán và trả thẻ phòng. | Khách hàng đang lưu trú tại phòng; tất cả các dịch vụ đã sử dụng được cập nhật vào Folio phòng. | Hóa đơn phòng được đóng (Folio Closed); trạng thái phòng chuyển thành "Trống bẩn" (Vacant Dirty); khách rời khỏi resort. | High |
| **UC-PAY-001** | Ghi nợ dịch vụ về phòng (Charge to Room) | Khách hàng, Nhân viên điểm bán hàng (POS) | Khách lưu trú tiêu dùng dịch vụ tại Nhà hàng, Spa hoặc Bar của resort và chọn ghi nợ chi phí về phòng thay vì thanh toán trực tiếp tại quầy dịch vụ. | Khách hàng đang lưu trú hợp lệ tại resort; phòng ở trạng thái "Có khách ở" (Occupied) và thông tin trùng khớp. | Chi phí dịch vụ được tự động ghi nhận vào hóa đơn (Folio) phòng; hóa đơn POS được đánh dấu "Đã ghi nợ phòng". | High |
| **UC-PAY-002** | Xử lý thanh toán hóa đơn | Nhân viên Lễ tân | Tính toán tổng hóa đơn bao gồm tiền phòng và các dịch vụ ghi nợ phòng; thực hiện nhận tiền qua tiền mặt, thẻ, hoặc chuyển khoản và in hóa đơn VAT. | Hóa đơn Folio phòng đang ở trạng thái mở; khách thực hiện check-out hoặc thanh toán từng phần. | Giao dịch thanh toán thành công; trạng thái hóa đơn đổi thành "Đã thanh toán" (Paid); hóa đơn VAT điện tử được gửi cho khách. | High |
| **UC-CUS-001** | Trích xuất giấy tờ tùy thân (OCR Scan) | Nhân viên Lễ tân | Lễ tân đặt thẻ CCCD hoặc Hộ chiếu của khách lên máy quét, hệ thống tự động quét và nhận diện thông tin chữ điền vào hồ sơ khách hàng. | Nhân viên đang tạo mới hoặc cập nhật hồ sơ khách hàng; thiết bị quét kết nối bình thường với hệ thống. | Các trường thông tin (Họ tên, Ngày sinh, Số định danh, Quốc tịch) được điền tự động; ảnh chụp giấy tờ được lưu trữ. | Medium |
| **UC-REP-001** | Kết xuất báo cáo quản trị | Quản lý / Giám đốc | Quản lý lựa chọn bộ lọc thời gian và loại báo cáo để xem phân tích trực quan về doanh thu và công suất phòng, hỗ trợ xuất file PDF/Excel. | Người dùng đăng nhập bằng tài khoản Quản lý được phân quyền truy cập phân hệ Báo cáo. | Báo cáo chi tiết dạng biểu đồ và bảng dữ liệu được tạo ra; sẵn sàng để xuất file hoặc in ấn. | High |

---

### 6. SYSTEM DATABASE DESIGN (THIẾT KẾ CƠ SỞ DỮ LIỆU HỆ THỐNG)

Phần này mô tả cấu trúc thiết kế cơ sở dữ liệu quan hệ (RDBMS) cho hệ thống Hotel Management & Resort System.

#### 6.1 Sơ đồ mối quan hệ thực thể (Entity Relationship Diagram - ERD)

Dưới đây là sơ đồ mối quan hệ thực thể mô tả các liên kết dữ liệu giữa các thực thể cốt lõi trong hệ thống:

```mermaid
erDiagram
    Customer {
        int customer_id PK
        string first_name
        string last_name
        string email
        string phone_number
        string id_card_number
        string nationality
        int loyalty_points
        string membership_tier
        timestamp created_at
    }
    RoomType {
        int room_type_id PK
        string type_name
        decimal base_price
        int capacity_adults
        int capacity_children
        string description
    }
    Room {
        int room_id PK
        string room_number
        int room_type_id FK
        int floor
        string status
        timestamp created_at
    }
    Booking {
        int booking_id PK
        string booking_code
        int customer_id FK
        int room_type_id FK
        int room_id FK
        date check_in_date
        date check_out_date
        string booking_status
        decimal price_per_night
        int created_by FK
        timestamp created_at
    }
    Service {
        int service_id PK
        string service_name
        decimal price
        string category
        string description
    }
    BookingService {
        int booking_service_id PK
        int booking_id FK
        int service_id FK
        int quantity
        timestamp usage_date
        string service_status
        decimal unit_price
    }
    Invoice {
        int invoice_id PK
        string invoice_number
        int booking_id FK
        decimal subtotal_amount
        decimal tax_amount
        decimal discount_amount
        decimal total_amount
        string invoice_status
        timestamp created_at
    }
    Payment {
        int payment_id PK
        int invoice_id FK
        string payment_method
        string transaction_reference
        decimal amount
        timestamp payment_date
    }
    Staff {
        int staff_id PK
        string username
        string password_hash
        string full_name
        string role
        string email
        string phone_number
        string status
    }
    Report {
        int report_id PK
        string report_name
        string report_type
        int generated_by FK
        timestamp generated_at
        string file_path
        string parameters
    }

    Customer ||--o{ Booking : "tạo"
    RoomType ||--o{ Room : "phân loại"
    Room ||--o{ Booking : "được đặt"
    RoomType ||--o{ Booking : "đăng ký"
    Booking ||--|| Invoice : "phát sinh"
    Invoice ||--o{ Payment : "được thanh toán bằng"
    Booking ||--o{ BookingService : "sử dụng"
    Service ||--o{ BookingService : "thuộc về"
    Staff ||--o{ Booking : "tiếp nhận"
    Staff ||--o{ Report : "kết xuất"
```

---

#### 6.3 Class Diagram

```mermaid
classDiagram
class Customer {
    +int customer_id
    +string first_name
    +string last_name
    +string email
    +string phone_number
    +string id_card_number
    +string nationality
    +int loyalty_points
    +string membership_tier
    +timestamp created_at
    +register()
    +updateProfile()
}
class Booking {
    +int booking_id
    +string booking_code
    +date check_in_date
    +date check_out_date
    +string booking_status
    +decimal price_per_night
    +create()
    +cancel()
    +checkIn()
    +checkOut()
}
class Room {
    +int room_id
    +string room_number
    +string status
    +int floor
    +assign()
    +release()
}
class Invoice {
    +int invoice_id
    +string invoice_number
    +decimal subtotal_amount
    +decimal tax_amount
    +decimal discount_amount
    +decimal total_amount
    +string invoice_status
    +generate()
    +markPaid()
}
class Payment {
    +int payment_id
    +string payment_method
    +decimal amount
    +timestamp payment_date
    +process()
}
class Staff {
    +int staff_id
    +string username
    +string full_name
    +string role
    +string email
    +string phone_number
    +login()
    +logout()
}
class Service {
    +int service_id
    +string service_name
    +decimal price
    +string category
    +string description
    +add()
    +update()
}
class RoomType {
    +int room_type_id
    +string type_name
    +decimal base_price
    +int capacity_adults
    +int capacity_children
    +string description
    +add()
    +update()
}
Customer "1" --> "0..*" Booking : makes
Booking "0..*" --> "1" Room : reserves
Booking "0..*" --> "1" Invoice : generates
Invoice "1" --> "0..*" Payment : pays
Room "1" --> "1" RoomType : type
Staff "1" --> "0..*" Booking : handles
Service "1" --> "0..*" Booking : includes
```

---

#### 7. REST API Specification

> **Note**: All endpoints are versioned under `/api/v1` and expect/return JSON payloads. Authentication uses JWT Bearer tokens passed in the `Authorization` header.

---

### 7.1 Authentication

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| POST | `/api/v1/auth/login` | User login – returns JWT token. | `{ "username": "string", "password": "string" }` | `{ "access_token": "jwt", "token_type": "Bearer", "expires_in": 3600 }` | 200, 401 |
| POST | `/api/v1/auth/register` | Register new customer account. | `{ "first_name": "string", "last_name": "string", "email": "string", "phone_number": "string", "password": "string" }` | `{ "customer_id": 123, "message": "Registration successful" }` | 201, 400 |
| POST | `/api/v1/auth/refresh` | Refresh JWT token. | `{ "refresh_token": "string" }` | `{ "access_token": "jwt", "expires_in": 3600 }` | 200, 401 |

---

### 7.2 Customer

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| GET | `/api/v1/customers/{id}` | Retrieve customer profile. | — | `{ "customer_id": 123, "first_name": "...", "last_name": "...", "email": "...", "phone_number": "...", "membership_tier": "Gold", ... }` | 200, 404 |
| PUT | `/api/v1/customers/{id}` | Update customer profile. | `{ "first_name": "string", "last_name": "string", "email": "string", "phone_number": "string" }` | `{ "message": "Profile updated" }` | 200, 400, 404 |
| DELETE | `/api/v1/customers/{id}` | Soft‑delete a customer (set status = inactive). | — | `{ "message": "Customer deactivated" }` | 200, 404 |

---

### 7.3 Booking

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| POST | `/api/v1/bookings` | Create a new booking (holds room temporarily). | `{ "customer_id": 123, "room_type_id": 2, "check_in_date": "2026-08-01", "check_out_date": "2026-08-07", "price_per_night": 150.00, "special_requests": "string" }` | `{ "booking_id": 456, "booking_code": "BK-20260706-001", "status": "Pending", "expires_at": "2026-07-06T12:00:00Z" }` | 201, 400 |
| GET | `/api/v1/bookings/{id}` | Retrieve booking details. | — | `{ "booking_id": 456, "booking_code": "...", "customer": { ... }, "room": { ... }, "status": "Confirmed", "price_total": 1050.00 }` | 200, 404 |
| PATCH | `/api/v1/bookings/{id}` | Update mutable fields (dates, room type). | `{ "check_in_date": "2026-08-02", "check_out_date": "2026-08-08" }` | `{ "message": "Booking updated" }` | 200, 400, 404 |
| DELETE | `/api/v1/bookings/{id}` | Cancel a booking (apply cancellation policy). | — | `{ "message": "Booking cancelled", "refund_amount": 0 }` | 200, 404 |

---

### 7.4 Room

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| GET | `/api/v1/rooms` | List all rooms with optional filters (`status`, `type`, `floor`). | — | `[ { "room_id": 1, "room_number": "101", "type": "Deluxe", "status": "Available-Clean", ... }, ... ]` | 200 |
| GET | `/api/v1/rooms/{id}` | Get details of a specific room. | — | `{ "room_id": 1, "room_number": "101", "room_type": { ... }, "status": "Occupied", "floor": 1 }` | 200, 404 |
| PATCH | `/api/v1/rooms/{id}` | Change room status (e.g., clean → dirty, out‑of‑order). | `{ "status": "Occupied" }` | `{ "message": "Room status updated" }` | 200, 400, 404 |

---

### 7.5 Payment

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| POST | `/api/v1/payments` | Register a payment for an invoice. | `{ "invoice_id": 789, "payment_method": "credit_card", "amount": 1050.00, "transaction_reference": "tx_12345" }` | `{ "payment_id": 321, "status": "Completed", "payment_date": "2026-07-06T10:00:00Z" }` | 201, 400, 404 |
| GET | `/api/v1/payments/{id}` | Retrieve payment information. | — | `{ "payment_id": 321, "invoice_id": 789, "method": "credit_card", "amount": 1050.00, "status": "Completed" }` | 200, 404 |

---

### 7.6 Invoice

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| GET | `/api/v1/invoices/{id}` | Get invoice details (including line items). | — | `{ "invoice_id": 789, "invoice_number": "INV-20260706-001", "booking_id": 456, "subtotal": 1000.00, "tax": 50.00, "total": 1050.00, "status": "Unpaid" }` | 200, 404 |
| POST | `/api/v1/invoices/{id}/pay` | Mark invoice as paid (shortcut, creates payment internally). | `{ "payment_method": "credit_card", "transaction_reference": "tx_12345" }` | `{ "message": "Invoice paid", "payment_id": 321 }` | 200, 400, 404 |

---

### 7.7 Report

| Method | Endpoint | Description | Request | Response | Status Code |
|--------|----------|-------------|---------|----------|-------------|
| GET | `/api/v1/reports/occupancy?start=2026-01-01&end=2026-01-31` | Occupancy rate report for a period. | — | `{ "period": "2026‑01", "occupancy_rate": 78.5, "total_rooms": 120, "occupied_rooms": 94 }` | 200 |
| GET | `/api/v1/reports/revenue?start=2026-01-01&end=2026-01-31` | Revenue & key PMS metrics. | — | `{ "period": "2026‑01", "total_revenue": 250000.00, "ADR": 208.33, "RevPAR": 162.50 }` | 200 |
| GET | `/api/v1/reports/audit` | Audit‑trail log (admin only). | — | `[ { "action": "CREATE", "entity": "Booking", "entity_id": 456, "user_id": 12, "timestamp": "2026‑07‑06T09:30:00Z" }, ... ]` | 200, 403 |

---

*All timestamps are ISO‑8601 strings. All monetary values are in the system’s base currency (e.g., VND) with two decimal places.*

---

#### 6.4 Architecture Diagram

```mermaid
architectureDiagram
    Frontend --> Backend : API Calls (REST/GraphQL)
    Backend --> Database : CRUD Operations
    Backend --> Authentication : Token issuance (JWT/OAuth2)
    Backend --> PaymentGateway : Payment processing
    Backend --> EmailService : Notification emails
    Backend --> CloudStorage : Store assets, backups
    Backend --> Monitoring : Metrics & alerts
    Frontend --> CloudStorage : Load static assets (JS, CSS, images)
    Monitoring --> Backend : Health checks
    Monitoring --> Database : DB health metrics
```
---

#### 6.2 Đặc tả chi tiết các bảng dữ liệu (Data Dictionary)

##### 6.2.1 Bảng `Customer` (Quản lý hồ sơ khách hàng)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `customer_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh duy nhất của khách hàng |
| `first_name` | VARCHAR(50) | No | No | No | Tên của khách hàng |
| `last_name` | VARCHAR(50) | No | No | No | Họ và tên đệm của khách hàng |
| `email` | VARCHAR(100) | No | No | Yes | Địa chỉ email của khách (để gửi thông tin booking/hóa đơn) |
| `phone_number` | VARCHAR(20) | No | No | No | Số điện thoại liên hệ |
| `id_card_number` | VARCHAR(30) | No | No | No | Số định danh cá nhân (CCCD hoặc số Hộ chiếu) |
| `nationality` | VARCHAR(50) | No | No | Yes | Quốc tịch của khách hàng |
| `loyalty_points` | INT | No | No | No | Số điểm tích lũy thành viên (Mặc định: 0) |
| `membership_tier` | VARCHAR(20) | No | No | No | Hạng thành viên (Standard, Silver, Gold, Platinum) |
| `created_at` | TIMESTAMP | No | No | No | Thời điểm tạo hồ sơ khách hàng trên hệ thống |

---

##### 6.2.2 Bảng `RoomType` (Danh mục loại phòng của khách sạn/resort)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `room_type_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh loại phòng |
| `type_name` | VARCHAR(50) | No | No | No | Tên loại phòng (ví dụ: Standard, Deluxe, Suite, President) |
| `base_price` | DECIMAL(12,2) | No | No | No | Giá phòng cơ bản cho một đêm nghỉ |
| `capacity_adults` | INT | No | No | No | Số lượng người lớn tối đa được lưu trú |
| `capacity_children`| INT | No | No | No | Số lượng trẻ em tối đa được lưu trú |
| `description` | TEXT | No | No | Yes | Mô tả thông tin chi tiết về loại phòng (diện tích, view...) |

---

##### 6.2.3 Bảng `Room` (Thông tin chi tiết các phòng vật lý)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `room_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh phòng vật lý |
| `room_number` | VARCHAR(10) | No | No | No | Số phòng thực tế (ví dụ: 101, 202, A-301) |
| `room_type_id` | INT | No | Yes | No | Liên kết tới loại phòng (`RoomType.room_type_id`) |
| `floor` | INT | No | No | No | Số tầng của phòng |
| `status` | VARCHAR(20) | No | No | No | Trạng thái phòng hiện tại (Available-Clean, Available-Dirty, Occupied-Clean, Occupied-Dirty, Out-of-Order) |
| `created_at` | TIMESTAMP | No | No | No | Thời gian phòng được cập nhật vào cơ sở dữ liệu |

---

##### 6.2.4 Bảng `Booking` (Thông tin giao dịch đặt phòng)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `booking_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh duy nhất của giao dịch đặt phòng |
| `booking_code` | VARCHAR(20) | No | No | No | Mã đặt phòng hiển thị cho khách hàng (ví dụ: BK-20260706-001) |
| `customer_id` | INT | No | Yes | No | Khách hàng thực hiện đặt phòng (`Customer.customer_id`) |
| `room_type_id` | INT | No | Yes | No | Loại phòng khách đặt (`RoomType.room_type_id`) |
| `room_id` | INT | No | Yes | Yes | Phòng vật lý được gán (`Room.room_id`), cho phép NULL trước khi check-in |
| `check_in_date` | DATE | No | No | No | Ngày dự kiến hoặc thực tế nhận phòng |
| `check_out_date` | DATE | No | No | No | Ngày dự kiến hoặc thực tế trả phòng |
| `booking_status` | VARCHAR(20) | No | No | No | Trạng thái đặt phòng (Pending, Confirmed, Checked-In, Checked-Out, Canceled) |
| `price_per_night` | DECIMAL(12,2) | No | No | No | Giá phòng thỏa thuận trên mỗi đêm lưu trú |
| `created_by` | INT | No | Yes | Yes | Nhân viên lễ tân tạo booking (`Staff.staff_id`), NULL nếu đặt trực tuyến |
| `created_at` | TIMESTAMP | No | No | No | Thời điểm thực hiện đặt phòng |

---

##### 6.2.5 Bảng `Service` (Danh mục các dịch vụ gia tăng phụ trợ)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `service_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh dịch vụ gia tăng |
| `service_name` | VARCHAR(100) | No | No | No | Tên dịch vụ (ví dụ: Massage toàn thân, Buffet sáng, Giặt là) |
| `price` | DECIMAL(12,2) | No | No | No | Đơn giá của dịch vụ |
| `category` | VARCHAR(50) | No | No | No | Phân loại dịch vụ (ví dụ: F&B, Spa, Laundry, Transport) |
| `description` | TEXT | No | No | Yes | Mô tả ngắn gọn về dịch vụ |

---

##### 6.2.6 Bảng `BookingService` (Nhật ký tiêu dùng dịch vụ của khách hàng)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `booking_service_id`| INT (Auto-Increment) | Yes | No | No | Mã định danh việc sử dụng dịch vụ |
| `booking_id` | INT | No | Yes | No | Liên kết tới đặt phòng sử dụng dịch vụ (`Booking.booking_id`) |
| `service_id` | INT | No | Yes | No | Dịch vụ được sử dụng (`Service.service_id`) |
| `quantity` | INT | No | No | No | Số lượng sử dụng (mặc định: 1) |
| `usage_date` | TIMESTAMP | No | No | No | Thời điểm sử dụng dịch vụ |
| `service_status` | VARCHAR(20) | No | No | No | Trạng thái (Charged: Đã ghi nợ phòng, Paid: Đã thanh toán ngay) |
| `unit_price` | DECIMAL(12,2) | No | No | No | Đơn giá của dịch vụ tại thời điểm sử dụng (bảo toàn lịch sử giá) |

---

##### 6.2.7 Bảng `Invoice` (Hóa đơn Folio phòng)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `invoice_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh hóa đơn tổng |
| `invoice_number` | VARCHAR(20) | No | No | No | Số hóa đơn hiển thị (ví dụ: INV-20260706-999) |
| `booking_id` | INT | No | Yes | No | Liên kết tới giao dịch đặt phòng (`Booking.booking_id`) |
| `subtotal_amount` | DECIMAL(12,2) | No | No | No | Tổng tiền trước thuế và giảm giá (tiền phòng + tiền dịch vụ ghi nợ) |
| `tax_amount` | DECIMAL(12,2) | No | No | No | Thuế giá trị gia tăng (VAT) và phí phục vụ |
| `discount_amount` | DECIMAL(12,2) | No | No | No | Số tiền được giảm trừ (do voucher hoặc hạng thành viên) |
| `total_amount` | DECIMAL(12,2) | No | No | No | Tổng tiền khách phải thanh toán (Subtotal + Tax - Discount) |
| `invoice_status` | VARCHAR(20) | No | No | No | Trạng thái hóa đơn (Unpaid: Chưa thanh toán, Paid: Đã thanh toán, Refunded: Đã hoàn tiền) |
| `created_at` | TIMESTAMP | No | No | No | Thời điểm tạo hóa đơn (thường khi khách check-out) |

---

##### 6.2.8 Bảng `Payment` (Ghi nhận thông tin giao dịch thanh toán thực tế)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `payment_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh giao dịch thanh toán |
| `invoice_id` | INT | No | Yes | No | Giao dịch thanh toán cho hóa đơn nào (`Invoice.invoice_id`) |
| `payment_method` | VARCHAR(30) | No | No | No | Phương thức thanh toán (Cash, Credit Card, Bank Transfer, E-Wallet) |
| `transaction_reference`| VARCHAR(100)| No | No | Yes | Mã giao dịch tham chiếu từ cổng thanh toán bên thứ ba |
| `amount` | DECIMAL(12,2) | No | No | No | Số tiền thanh toán thực tế |
| `payment_date` | TIMESTAMP | No | No | No | Thời điểm thanh toán thành công |

---

##### 6.2.9 Bảng `Staff` (Quản lý tài khoản nhân viên hệ thống)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `staff_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh tài khoản nhân viên |
| `username` | VARCHAR(50) | No | No | No | Tên đăng nhập vào hệ thống (duy nhất) |
| `password_hash` | VARCHAR(255) | No | No | No | Mật khẩu tài khoản đã được mã hóa băm an toàn |
| `full_name` | VARCHAR(100) | No | No | No | Họ và tên đầy đủ của nhân viên |
| `role` | VARCHAR(20) | No | No | No | Vai trò chức danh (Admin, Receptionist, Housekeeper, Manager) |
| `email` | VARCHAR(100) | No | No | Yes | Email liên hệ của nhân viên |
| `phone_number` | VARCHAR(20) | No | No | Yes | Số điện thoại liên hệ của nhân viên |
| `status` | VARCHAR(20) | No | No | No | Trạng thái tài khoản nhân viên (Active: Đang hoạt động, Suspended: Đã khóa) |

---

##### 6.2.10 Bảng `Report` (Nhật ký kết xuất báo cáo quản trị)
| Tên cột | Kiểu dữ liệu | Primary Key | Foreign Key | Nullable | Mô tả nghiệp vụ |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `report_id` | INT (Auto-Increment) | Yes | No | No | Mã định danh bản báo cáo kết xuất |
| `report_name` | VARCHAR(100) | No | No | No | Tiêu đề của báo cáo (ví dụ: Báo cáo Doanh thu Tháng 07/2026) |
| `report_type` | VARCHAR(50) | No | No | No | Phân loại báo cáo (Occupancy, Revenue, Audit) |
| `generated_by` | INT | No | Yes | No | Người thực hiện xuất báo cáo (`Staff.staff_id`) |
| `generated_at` | TIMESTAMP | No | No | No | Thời điểm xuất báo cáo |
| `file_path` | VARCHAR(255) | No | No | No | Đường dẫn lưu trữ tệp tin xuất ra (PDF/Excel) trên Cloud Storage |
| `parameters` | TEXT | No | No | Yes | Lưu tham số cấu hình lọc báo cáo (dạng chuỗi JSON, ví dụ: start_date, end_date) |

---

#### 6.3 Giải trình Chuẩn hóa 3NF và Cố ý Phi chuẩn hóa (Architectural Decoupling & Denormalization Note)

Với tư cách là Solution Architect, thiết kế cơ sở dữ liệu trên đã được rà soát kỹ lưỡng để đảm bảo đáp ứng chuẩn hóa **3NF (Third Normal Form)**, đồng thời cân nhắc các bài toán thực tế về mặt vận hành và hiệu năng thông qua cơ chế **Cố ý phi chuẩn hóa (Intentional Denormalization)** được kiểm soát:

1.  **Đảm bảo chuẩn hóa 3NF:**
    *   **Bảng `BookingService`**: Loại bỏ cột `total_amount` (thành tiền) là giá trị dẫn xuất (phụ thuộc vào `quantity` và `Service.price`). Thay vào đó, hệ thống lưu trữ `unit_price` (đơn giá lịch sử). Điều này vừa triệt tiêu sự phụ thuộc bắc cầu (3NF), vừa giải quyết lỗi mất an toàn dữ liệu khi bảng giá dịch vụ `Service` thay đổi trong tương lai.
    *   **Bảng `Booking`**: Loại bỏ cột `total_price` (giá trị dẫn xuất) và thay thế bằng `price_per_night` (giá phòng thỏa thuận tại thời điểm đặt phòng). Do đó, tổng tiền phòng sẽ được tính toán động dựa trên hiệu số của `check_out_date - check_in_date` nhân với `price_per_night`, tránh trùng lặp thông tin và duy trì chuẩn 3NF.
2.  **Cố ý phi chuẩn hóa được kiểm soát (Controlled Denormalization) trong `Invoice`:**
    *   **Bối cảnh:** Bảng `Invoice` lưu trữ các cột `subtotal_amount`, `tax_amount` và `total_amount`. Về mặt lý thuyết 3NF, đây là các cột dẫn xuất có thể tính bằng cách gộp tiền từ `Booking` và `BookingService`, do đó vi phạm 3NF.
    *   **Lý do kiến trúc (Solution Architecture Decoupling):** Trong hệ thống kế toán khách sạn, hóa đơn đã xuất là **Tài liệu pháp lý bất biến (Immutable Audit Trail)**. Nếu tính toán động hoàn toàn theo 3NF, khi quản trị viên thay đổi giá dịch vụ trong quá khứ hoặc sửa đổi công thức thuế suất của hệ thống, dữ liệu của các hóa đơn lịch sử đã xuất cho khách hàng sẽ bị thay đổi theo. Điều này vi phạm nghiêm trọng luật kế toán. Do đó, việc lưu trữ cứng giá trị cuối cùng vào bảng `Invoice` là cần thiết để bảo toàn trạng thái tài chính tại đúng thời điểm check-out.
3.  **Tối ưu hóa nghiệp vụ luồng đi của buồng phòng (Operational decoupling):**
    *   Trước đây, việc gán `room_id` là `NOT NULL` trong bảng `Booking` ép hệ thống phải chọn phòng vật lý cụ thể ngay khi khách đặt phòng. Thiết kế mới chuyển `room_id` thành `Nullable = Yes` và bổ sung `room_type_id` (FK, NOT NULL). Điều này cho phép khách hàng đặt loại phòng từ trước, còn việc chọn phòng cụ thể sẽ do Lễ tân linh hoạt xử lý lúc check-in (tùy thuộc vào trạng thái sạch/bẩn thực tế của các phòng trống cùng loại).

---

### 7. ACTIVITY DIAGRAMS (SƠ ĐỒ HOẠT ĐỘNG)

Phần này mô tả luồng xử lý động của các quy trình nghiệp vụ chính trong hệ thống dưới dạng Sơ đồ Hoạt động (Activity Diagram).

#### 7.1 Quy trình Đặt phòng của Khách hàng (Customer Booking Room Process)

Sơ đồ hoạt động dưới đây thể hiện trình tự các bước từ lúc khách hàng tìm kiếm phòng cho đến khi giao dịch đặt phòng thành công hoặc thất bại:

```mermaid
flowchart TD
    %% Initial Node
    StartNode((●)) --> SearchRoom["Search Room\n(Tìm kiếm phòng theo bộ lọc)"]

    %% Activities
    SearchRoom --> SelectRoom["Select Room\n(Chọn loại phòng và số lượng)"]
    SelectRoom --> CheckAvailability["Check Availability\n(Hệ thống kiểm tra phòng trống thực tế)"]

    %% Decision 1: Is Room Available?
    Dec1{Is Room Available?\nCòn phòng trống?}
    CheckAvailability --> Dec1

    Dec1 -- "No (Không)" --> MsgNoRoom["Show Notification\n(Thông báo hết phòng)"]
    MsgNoRoom --> BookingFailed((●\nBooking Failed))

    Dec1 -- "Yes (Có)" --> CreateBooking["Create Booking\n(Tạo đặt giữ phòng tạm thời trong 15p)"]

    %% Payment Activity
    CreateBooking --> Payment["Process Payment\n(Xử lý thanh toán cọc)"]

    %% Decision 2: Payment Successful?
    Dec2{Payment Successful?\nThanh toán thành công?}
    Payment --> Dec2

    Dec2 -- "No (Không)" --> ReleaseRoom["Release Held Room\n(Giải phóng phòng tạm giữ)"]
    ReleaseRoom --> BookingFailed

    Dec2 -- "Yes (Có)" --> ConfirmBooking["Confirm Booking\n(Xác nhận đặt phòng chính thức)"]
    ConfirmBooking --> SendEmail["Send Confirmation Email\n(Gửi email xác nhận kèm mã Booking)"]
    SendEmail --> BookingSuccess(((●\nBooking Success)))

    %% Định dạng CSS cho sơ đồ hoạt động
    classDef startEnd fill:#000,stroke:#000,color:#fff;
    classDef activity fill:#fff9c4,stroke:#fbc02d,stroke-width:1.5px;
    classDef decision fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef fail fill:#ffebee,stroke:#c62828,stroke-width:1.5px;
    classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:1.5px;

    class StartNode startEnd;
    class SearchRoom,SelectRoom,CheckAvailability,CreateBooking,Payment,ConfirmBooking,SendEmail,ReleaseRoom activity;
    class Dec1,Dec2 decision;
    class MsgNoRoom,BookingFailed fail;
    class BookingSuccess success;
```

##### Mô tả chi tiết luồng quy trình:
1.  **Khởi đầu**: Quy trình bắt đầu khi khách hàng truy cập giao diện Booking Engine trên Web/Mobile App.
2.  **Tìm kiếm phòng (Search Room)**: Khách hàng nhập các tiêu chí lọc bao gồm Ngày nhận phòng (Check-in), Ngày trả phòng (Check-out), Số lượng khách ở (Người lớn & Trẻ em).
3.  **Chọn phòng (Select Room)**: Hệ thống hiển thị danh sách phòng khả dụng kèm hình ảnh và giá cả. Khách chọn loại phòng và số lượng muốn đặt.
4.  **Kiểm tra phòng trống (Check Availability)**: Hệ thống thực hiện truy vấn thời gian thực đối chiếu với cơ sở dữ liệu và các kênh OTA để kiểm tra xem loại phòng đó có thực sự còn khả dụng trong giai đoạn yêu cầu hay không.
5.  **Rẽ nhánh Kiểm tra phòng trống (Is Room Available?)**:
    *   *Nếu hết phòng (No)*: Hệ thống hiển thị thông báo loại phòng đã được đặt hết, quy trình kết thúc ở trạng thái **Booking Failed**.
    *   *Nếu còn phòng (Yes)*: Hệ thống tạo bản ghi đặt giữ phòng tạm thời (trạng thái `Pending Payment`) để khóa phòng trong vòng 15 phút, tránh tình trạng trùng lặp (overbooking).
6.  **Thanh toán (Payment)**: Khách hàng thực hiện thanh toán tiền cọc phòng thông qua Cổng thanh toán (thẻ tín dụng, quét mã QR, hoặc ví điện tử).
7.  **Rẽ nhánh Kết quả thanh toán (Payment Successful?)**:
    *   *Nếu thanh toán thất bại hoặc quá 15 phút không thanh toán (No)*: Hệ thống tự động hủy giữ phòng, đưa phòng trở lại trạng thái trống khả dụng (`Release Held Room`), hiển thị thông báo lỗi và kết thúc ở trạng thái **Booking Failed**.
    *   *Nếu thanh toán thành công (Yes)*: Hệ thống chuyển trạng thái đặt phòng thành `Confirmed` (Xác nhận đặt phòng chính thức), tạo hóa đơn nháp, gửi email xác nhận booking kèm mã QR code nhận phòng và kết thúc ở trạng thái **Booking Success**.

#### 7.2 Sequence Diagram: Quy trình Đặt phòng trực tuyến (Customer Booking Sequence)

Sơ đồ tuần tự dưới đây thể hiện luồng tương tác chi tiết giữa các đối tượng (Customer, Website, Booking Service, Database, Payment Gateway, Receptionist, Manager) trong quy trình đặt phòng và thanh toán trực tuyến:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as 👤 Customer (Khách)
    participant Website as 💻 Website / App
    participant BookingService as ⚙️ Booking Service
    participant Database as 🗄️ Database
    participant PaymentGateway as 💳 Payment Gateway
    actor Receptionist as 🔑 Receptionist (Lễ tân)
    actor Manager as 📈 Manager (Quản lý)

    %% Giai đoạn Tìm kiếm phòng
    Customer->>Website: Tìm kiếm phòng (ngày, số người)
    activate Website
    Website->>BookingService: Gọi API tìm phòng trống
    activate BookingService
    BookingService->>Database: Truy vấn danh mục phòng trống khả dụng
    activate Database
    Database-->>BookingService: Trả về danh sách phòng trống
    deactivate Database
    BookingService-->>Website: Định dạng dữ liệu danh sách phòng trống
    deactivate BookingService
    Website-->>Customer: Hiển thị danh sách phòng trống & giá tương ứng
    deactivate Website

    %% Giai đoạn Đặt giữ phòng tạm thời
    Customer->>Website: Chọn loại phòng & Nhập thông tin cá nhân
    activate Website
    Website->>BookingService: Gửi yêu cầu đặt phòng (Create Booking)
    activate BookingService
    BookingService->>Database: Khóa phòng tạm thời (giữ phòng trong 15 phút)
    activate Database
    Database-->>BookingService: Trả về trạng thái khóa phòng thành công
    deactivate Database
    BookingService->>Database: Tạo bản ghi đặt phòng nháp (Trạng thái: Pending Payment)
    activate Database
    Database-->>BookingService: Xác nhận lưu thông tin đặt phòng nháp
    deactivate Database
    BookingService-->>Website: Trả về mã Booking nháp & Token thanh toán
    deactivate BookingService
    Website->>PaymentGateway: Chuyển hướng trình duyệt tới Cổng thanh toán
    deactivate Website
    activate PaymentGateway
    PaymentGateway-->>Customer: Hiển thị màn hình thanh toán (Thẻ / VietQR)

    %% Giai đoạn Xử lý Thanh toán
    Customer->>PaymentGateway: Thực hiện thanh toán & xác thực OTP/mã PIN
    PaymentGateway->>PaymentGateway: Xử lý giao dịch tài chính
    PaymentGateway-->>BookingService: Gửi Webhook xác nhận giao dịch thành công (IPN)
    deactivate PaymentGateway
    activate BookingService
    
    %% Cập nhật hệ thống sau thanh toán
    BookingService->>Database: Chuyển trạng thái Booking thành "Confirmed" & Tạo Invoice
    activate Database
    Database-->>BookingService: Xác nhận cập nhật CSDL thành công
    deactivate Database

    %% Đẩy thông báo và cập nhật tới các bên liên quan
    BookingService->>Customer: Gửi email xác nhận đặt phòng kèm mã QR nhận phòng
    BookingService->>Receptionist: Đẩy thông báo đặt phòng mới trên màn hình Dashboard
    BookingService->>Manager: Cập nhật chỉ số doanh thu phòng thời gian thực (Dashboard)
    
    BookingService-->>Website: Gửi tín hiệu thanh toán thành công
    deactivate BookingService
    activate Website
    Website-->>Customer: Hiển thị màn hình thông báo đặt phòng thành công
    deactivate Website
```

##### Lý giải quy trình tương tác tuần tự:
1.  **Tìm kiếm & hiển thị**: Khách hàng khởi tạo tìm kiếm phòng trên Website. Yêu cầu được gửi qua API của `Booking Service` để truy vấn danh sách phòng từ `Database`. Kết quả trả ngược lại hiển thị cho khách hàng.
2.  **Đặt giữ phòng (Locking State)**: Khi khách chọn phòng và bấm xác nhận, hệ thống thực hiện nghiệp vụ **Khóa phòng tạm thời** (Lock) trong cơ sở dữ liệu để giữ phòng trống cho khách trong 15 phút. Điều này đảm bảo không xảy ra tình trạng xung đột đặt phòng (race condition/overbooking) nếu có một khách hàng khác cũng đang đặt cùng loại phòng vào cùng một thời điểm. Trạng thái booking được ghi nhận ban đầu là `Pending Payment`.
3.  **Xử lý qua Cổng thanh toán ngoài (Asynchronous Payment Callback)**: Khách hàng được chuyển hướng sang `Payment Gateway`. Sau khi khách hàng hoàn tất xác thực thanh toán, Cổng thanh toán gửi thông báo tức thời thông qua cơ chế **Webhook/IPN** trực tiếp đến `Booking Service` của hệ thống để đảm bảo độ tin cậy của giao dịch (kể cả khi khách hàng vô tình đóng trình duyệt).
4.  **Cập nhật & kích hoạt luồng thông báo tự động (Publish-Subscribe Model)**: Khi nhận được Webhook thanh toán thành công, `Booking Service` đóng băng trạng thái đặt phòng thành `Confirmed` và tạo hóa đơn nháp. Đồng thời, hệ thống kích hoạt luồng xử lý gửi email cho khách và cập nhật thông tin thời gian thực (qua WebSocket/SSE) lên màn hình giám sát của `Receptionist` (Lễ tân) và màn hình báo cáo doanh số của `Manager` (Quản lý), khép kín quy trình tương tác một cách đồng bộ.
