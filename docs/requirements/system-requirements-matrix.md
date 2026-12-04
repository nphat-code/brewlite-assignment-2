# 📋 BẢNG DANH MỤC YÊU CẦU HỆ THỐNG & ÁNH XẠ MÔ HÌNH HÓA (SRS RÚT GỌN)
## Dự án: BrewLite — Hệ thống đặt đồ uống không dùng tiền mặt (Cashless Coffee Ordering System)

---

> **Cơ sở đào tạo:** Trường Đại học Sài Gòn — Khoa Công nghệ Thông tin  
> **Môn học:** Công nghệ Phần mềm (Software Engineering)  
> **Hạng mục:** Assignment 2 — Task 1.2: Yêu cầu chức năng và phi chức năng (SRS rút gọn)  
> **Phiên bản:** v1.0  
> **Liên kết User Stories:** [`docs/requirements/user-stories.md`](user-stories.md) (`US-01` $\rightarrow$ `US-10`).  

---

## 1. SƠ ĐỒ USE CASE TỔNG QUÁT TOÀN HỆ THỐNG (OVERALL USE CASE MODEL)

Sơ đồ Use Case tổng quát thể hiện toàn bộ các chức năng của hệ thống BrewLite, phân định ranh giới giữa 5 phân hệ và mối quan hệ với 5 nhóm tác nhân (Khách hàng, Khách thành viên, Barista, Admin, Cổng thanh toán).

* **Hình ảnh sơ đồ trực quan:** [`docs/diagrams/use-case/use-case-system.png`](../diagrams/use-case/use-case-system.png) | [`SVG Vector`](../diagrams/use-case/use-case-system.svg)
* **Mã nguồn sơ đồ:** [`Mermaid Source (docs/diagrams/use-case/use-case-system.mmd)`](../diagrams/use-case/use-case-system.mmd)

```mermaid
flowchart LR
    Customer[Khách hàng]
    Member[Khách thành viên]
    PaymentGW[Cổng thanh toán PayOS VietQR / Mô phỏng]
    Barista[Nhân viên Barista]
    Admin[Quản trị viên]

    Member -.->|Kế thừa| Customer

    subgraph SystemBoundary [HỆ THỐNG ĐẶT ĐỒ UỐNG BREWLITE]
        subgraph P1 [1. Khám phá & Tùy biến món]
            UC01([UC01: Xem thực đơn & danh mục])
            UC02([UC02: Tìm kiếm đồ uống])
            UC03([UC03: Tùy biến đồ uống])
            UC03_1([UC03.1: Chọn kích cỡ Size])
            UC03_2([UC03.2: Thêm Topping])
            UC03_3([UC03.3: Ghi chú cho Barista])
        end

        subgraph P2 [2. Giỏ hàng & Xác thực]
            UC04([UC04: Quản lý giỏ hàng])
            UC05([UC05: Đăng ký / Đăng nhập])
        end

        subgraph P3 [3. Đặt hàng & Thanh toán]
            UC06([UC06: Đặt hàng - Checkout])
            UC06_1([UC06.1: Áp dụng mã Voucher])
            UC07([UC07: Thanh toán trực tuyến])
            UC08([UC08: Tích lũy điểm thưởng])
            UC09([UC09: Xem lịch sử đơn hàng])
        end

        subgraph P4 [4. Vận hành Quầy Barista]
            UC10([UC10: Tiếp nhận đơn pha chế])
            UC11([UC11: Cập nhật trạng thái đơn])
            UC12([UC12: Hủy đơn hàng])
        end

        subgraph P5 [5. Quản trị hệ thống Admin]
            UC13([UC13: Quản lý thực đơn & Topping])
            UC14([UC14: Quản lý tồn kho đồ uống])
            UC15([UC15: Quản lý mã giảm giá])
            UC16([UC16: Xem báo cáo thống kê])
        end
    end

    Customer --- UC01
    Customer --- UC02
    Customer --- UC03
    Customer --- UC04
    Customer --- UC05

    Member --- UC06
    Member --- UC09
    Member --- UC12

    UC03 -.->|include| UC03_1
    UC03_2 -.->|extend| UC03
    UC03_3 -.->|extend| UC03

    UC06 -.->|include| UC05
    UC06 -.->|include| UC07
    UC06_1 -.->|extend| UC06
    UC08 -.->|extend| UC06
    UC07 --- PaymentGW

    Barista --- UC10
    Barista --- UC11
    Barista --- UC12

    Admin --- UC13
    Admin --- UC14
    Admin --- UC15
    Admin --- UC16
```

---

## 2. BẢNG DANH MỤC YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS - FR)

Mỗi yêu cầu chức năng được chuẩn hóa mã định danh `FR-xx`, phân loại mức độ ưu tiên theo chuẩn **MoSCoW** (*Must have, Should have, Could have, Won't have*), tiêu chí chấp nhận có thể kiểm chứng, và được ánh xạ trực tiếp sang các Sơ đồ UML phụ trách:

| Mã FR | Tên yêu cầu chức năng | Phân hệ & Tác nhân | MoSCoW | Tiêu chí chấp nhận có thể kiểm chứng (AC) | Sơ đồ UML phụ trách | Hiện thực API / Code |
| :---: | :--- | :--- | :---: | :--- | :--- | :--- |
| **FR-01** | **Duyệt menu & Lọc danh mục** | Menu<br/>*(Customer)* | **Must** | - Hiển thị danh sách đồ uống phân theo 4 Tabs danh mục (Cà phê Việt Nam, Cà phê Pha Máy, Trà & Trái Cây, Đá Xay & Thức Uống Đá).<br/>- Cho phép lọc sản phẩm theo danh mục (`GET /products?category=...`).<br/>- Hiển thị đầy đủ: ảnh, tên, mô tả, giá gốc định dạng VND (`35.000đ`).<br/>- Xử lý trạng thái Skeleton Loading, Empty State và Error State. | - Use Case: `UC01`<br/>- Activity: `activity-flow.puml`<br/>- Class: `Product`, `Category` | - API: `GET /products`, `GET /products/categories`<br/>- UI: `page.tsx`, `CategoryFilter.tsx`, `ProductCard.tsx` |
| **FR-02** | **Tùy biến Size & Topping** | Menu / Cart<br/>*(Customer)* | **Must** | - Nhấn vào món hiển thị Modal chi tiết tùy biến.<br/>- Cho phép chọn Size (S: +0đ, M: +6.000đ, L: +10.000đ).<br/>- Cho phép chọn đa Topping (`GET /products/toppings`).<br/>- Tổng giá tạm tính trên nút thêm giỏ hàng tự động cập nhật realtime khi click. | - Use Case: `UC03`<br/>- Activity: `activity-flow.puml`<br/>- Class: `Product`, `SizeOption`, `Topping` | - API: `GET /products/:id`, `GET /products/toppings`<br/>- UI: `ProductDetailModal.tsx` |
| **FR-03** | **Quản lý Giỏ hàng (Client Store)** | Giỏ hàng<br/>*(Customer)* | **Must** | - Thêm món cùng Size & Topping tự tăng số lượng `quantity`.<br/>- Cho phép tăng (`+`), giảm (`-`), hoặc xóa món khỏi giỏ hàng.<br/>- Tự động tính Tạm tính, Giảm giá và Tổng tiền thanh toán.<br/>- Dữ liệu giỏ hàng lưu vào `localStorage`, không mất khi F5 trang. | - Use Case: `UC04`<br/>- Activity: `activity-flow.puml`<br/>- Class: `Order`, `OrderItem` | - Client Store: `useCartStore.ts` (Zustand)<br/>- UI: `CartDrawer.tsx` |
| **FR-04** | **Xác thực người dùng bằng JWT** | Tài khoản<br/>*(Customer / Member)* | **Must** | - `POST /auth/register`: Đăng ký tài khoản, mật khẩu băm bằng `bcrypt` (salt rounds = 10).<br/>- `POST /auth/login`: Xác thực tài khoản, phản hồi chuỗi `accessToken` (JWT).<br/>- Sử dụng `JwtAuthGuard` bảo vệ các endpoint bắt buộc đăng nhập: khởi tạo đơn (`POST /orders`), thanh toán (`POST /payments`), và xem lịch sử (`GET /orders/me`). | - Use Case: `UC05`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `User`, `Role` | - API: `POST /auth/login`, `POST /auth/register`, `GET /auth/me`<br/>- Backend: `AuthService`, `JwtStrategy`, `JwtAuthGuard` |
| **FR-05** | **Khởi tạo đơn hàng (Server Calculation & JWT Guard)** | Đơn hàng<br/>*(Member / System)* | **Must** | - `POST /orders` tiếp nhận DTO chứa danh sách món, số lượng, size, toppings; **yêu cầu bắt buộc header `Authorization: Bearer <JWT>`**.<br/>- Backend kiểm tra danh tính và gắn đơn hàng trực tiếp với `userId` của Member.<br/>- Backend **tự truy vấn CSDL để tính lại tổng tiền**, chống gian lận giá từ Client.<br/>- Tạo bản ghi `Order` ở trạng thái ban đầu là `PENDING`, sinh mã đơn hiển thị thân thiện (`#xxxxxx`) và hiển thị Modal xác nhận nhận nước tại quầy sau 5–7 phút khi thanh toán thành công. | - Use Case: `UC06`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `Order`, `OrderItem` | - API: `POST /orders`<br/>- Backend: `OrdersController`, `OrdersService.createOrder`<br/>- UI: `CheckoutModal.tsx`, `OrderConfirmationModal.tsx` |
| **FR-06** | **Thanh toán trực tuyến Idempotent** | Thanh toán<br/>*(Customer / Gateway)* | **Must** | - Hỗ trợ chọn: Ví MoMo, VNPay, Thẻ ngân hàng, hoặc Ví BrewLite.<br/>- Client gửi kèm header `Idempotency-Key` (UUIDv4). Gửi lặp request cùng key chỉ xử lý trừ tiền 1 lần.<br/>- Thành công: chuyển đơn sang `PAID`, dọn sạch giỏ hàng.<br/>- Thất bại: chuyển đơn sang `PAYMENT_FAILED`, giữ nguyên giỏ hàng. | - Use Case: `UC07`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `Payment`, `PaymentStatus` | - API: `POST /payments`<br/>- Backend: `PaymentsController`, `PaymentsService.processPayment` (DB unique `idempotencyKey`) |
| **FR-07** | **Cỗ máy trạng thái đơn (State Machine)** | Vòng đời đơn<br/>*(System / Barista)* | **Must** | - Kiểm soát chuyển đổi trạng thái nghiêm ngặt qua hàm `assertTransition`:<br/>  `PENDING` $\rightarrow$ `PAID` $\rightarrow$ `PREPARING` $\rightarrow$ `READY` $\rightarrow$ `COMPLETED`<br/>  `PENDING` $\rightarrow$ `PAYMENT_FAILED` $\rightarrow$ `PENDING` $\rightarrow$ `PAID`<br/>  `PENDING` / `PAYMENT_FAILED` / `PAID` $\rightarrow$ `CANCELLED`<br/>- Chuyển trạng thái vi phạm (nhảy cóc) bị chặn và trả về lỗi `400 Bad Request`. | - Use Case: `UC11`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `Order`, `OrderStatus` | - Backend: `OrdersService.updateOrderStatus`, `order-state-machine.ts` (`assertTransition`) |
| **FR-08** | **Kiểm soát tồn kho tranh chấp (Concurrency)** | Tồn kho<br/>*(System)* | **Must** | - Sử dụng kỹ thuật Khóa lạc quan (**Optimistic Locking**) với trường `version` trong bảng `Product`.<br/>- Thực thi trừ tồn kho trong Database Transaction: `WHERE id = :id AND version = :version AND stock >= :qty`.<br/>- Nếu hết hàng hoặc tranh chấp phiên bản, ném lỗi `409 Conflict`. | - Use Case: `UC14`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `Product` | - Backend: `PaymentsService.processPayment` (`prisma.$transaction` + `product.updateMany`), `OrdersService.updateOrderStatus` (hoàn kho) |
| **FR-09** | **Tích lũy điểm thưởng thành viên** | Thành viên<br/>*(Member)* | **Should** | - Tự động cộng điểm thưởng cho khách hàng thành viên khi đơn đạt trạng thái `PAID` (công thức: `Math.floor(finalAmount / 10000)`).<br/>- Mọi đơn hàng đều được liên kết tài khoản thành viên và cộng vào `User.loyaltyPoints`. | - Use Case: `UC08`<br/>- Sequence: `sequence-checkout.mmd`<br/>- Class: `User`, `LoyaltyTransaction` | - Backend: `PaymentsService.calculateLoyaltyPoints`<br/>- UI: `Header.tsx`, `OrderConfirmationModal.tsx` |
| **FR-10** | **Xem lịch sử đơn hàng** | Thành viên<br/>*(Member)* | **Must** | - Modal Lịch sử đơn hàng (`GET /orders/me`) hiển thị danh sách các đơn đã đặt của tài khoản thành viên, thời gian, tổng tiền và trạng thái hiện tại (`PAID`, `PREPARING`, `READY`, `COMPLETED`, `PAYMENT_FAILED`, `CANCELLED`), cho phép thanh toán lại hoặc hủy đơn. | - Use Case: `UC09`<br/>- Activity: `activity-flow.puml`<br/>- Class: `Order` | - API: `GET /orders/me`, `GET /orders/:id`<br/>- UI: `OrderHistoryModal.tsx` |
| **FR-11** | **Áp dụng mã Voucher giảm giá** | Khuyến mãi<br/>*(Customer)* | **Should** | - Khách hàng nhập mã Voucher (ví dụ: `BREWLITEFIRST`, `COFFEELOVER`).<br/>- Kiểm tra điều kiện đơn hàng tối thiểu và hạn sử dụng.<br/>- Trừ tiền chiết khấu tự động vào `discountAmount` của đơn hàng. | - Use Case: `UC06.1`<br/>- Class: `Voucher`, `Promotion` | - API: `GET /vouchers/validate`<br/>- Backend: `VouchersController`, `VouchersService` |
| **FR-12** | **Quầy tiếp nhận pha chế Barista** | Vận hành<br/>*(Barista)* | **Could** | - API `PATCH /orders/:id/status` (RBAC `STAFF`/`ADMIN`) cập nhật tiến độ pha chế `PAID` $\rightarrow$ `PREPARING` $\rightarrow$ `READY` $\rightarrow$ `COMPLETED`. Giao diện KDS chuyên dụng là hạng mục mở rộng v1.1. | - Use Case: `UC10`, `UC11`<br/>- Activity: `activity-flow.puml` | - API: `PATCH /orders/:id/status` (`OrdersController`, `OrdersService`) *(UI KDS mở rộng v1.1)* |
| **FR-W01** | **Giao hàng tận nhà (Delivery Logistics)** | Giao vận | **Won't** | - Hệ thống không điều phối tài xế giao hàng, không tính phí ship, không theo dõi lộ trình shipper trên bản đồ. Toàn bộ đơn hàng là hình thức khách tự đến lấy tại quầy (Takeaway). | - Ngoài phạm vi MVP (Out-of-Scope) | - Loại trừ khỏi phiên bản v1.0 |
| **FR-W02** | **Thu / Thối tiền mặt tại quầy** | Thu ngân | **Won't** | - Hệ thống không hỗ trợ giao dịch tiền giấy/tiền xu, không in hóa đơn đối soát tiền mặt. Mọi đơn hàng bắt buộc hoàn tất thanh toán trực tuyến không tiền mặt. | - Ngoài phạm vi MVP (Out-of-Scope) | - Loại trừ khỏi phiên bản v1.0 |

### 2.1. Bảng đối chiếu độ phủ 12 nhóm yêu cầu tối thiểu theo đề bài gốc

Theo Mục 3.2 của tệp đề bài gốc [`docs/DE_BAI_ASSIGNMENT_2_GOC.md`](../DE_BAI_ASSIGNMENT_2_GOC.md), tài liệu SRS bắt buộc phải bao quát tối thiểu 12 nhóm yêu cầu:

| STT | Nhóm yêu cầu tối thiểu (Đề bài) | Phân loại | Mã định danh phụ trách | Trạng thái đáp ứng |
| :---: | :--- | :---: | :---: | :---: |
| **1** | **Menu** | Chức năng (FR) | `FR-01` | ✅ Đã đặc tả (Tabs danh mục, lọc món, VND) |
| **2** | **Chi tiết sản phẩm** | Chức năng (FR) | `FR-02` | ✅ Đã đặc tả (Modal Size S/M/L, chọn Topping) |
| **3** | **Giỏ hàng** | Chức năng (FR) | `FR-03` | ✅ Đã đặc tả (Zustand client store, localStorage) |
| **4** | **Xác thực** | Chức năng (FR) | `FR-04` | ✅ Đã đặc tả (Đăng ký, Đăng nhập, JWT, Bcrypt) |
| **5** | **Đặt đơn** | Chức năng (FR) | `FR-05` | ✅ Đã đặc tả (`POST /orders`, tính giá server-side) |
| **6** | **Thanh toán** | Chức năng (FR) | `FR-06` | ✅ Đã đặc tả (Mock Ví/Thẻ, `Idempotency-Key`) |
| **7** | **Lịch sử đơn** | Chức năng (FR) | `FR-10` | ✅ Đã đặc tả (Mã nhận nước `#1042`, `GET /orders/me`) |
| **8** | **Quản lý trạng thái đơn** | Chức năng (FR) | `FR-07` | ✅ Đã đặc tả (State Machine, `assertTransition`) |
| **9** | **Hiệu năng** | Phi chức năng (NFR) | `NFR-01` | ✅ Đã đặc tả ($p95 \le 500\text{ms}$, FCP $\le 1.8\text{s}$) |
| **10** | **Bảo mật** | Phi chức năng (NFR) | `NFR-02` | ✅ Đã đặc tả (Bcrypt $\ge 10$, HTTPS/TLS 1.3, JWT) |
| **11** | **Tính khả dụng** | Phi chức năng (NFR) | `NFR-03` | ✅ Đã đặc tả (Mobile-first, Skeleton, Empty, Error) |
| **12** | **Khả năng triển khai** | Phi chức năng (NFR) | `NFR-05` | ✅ Đã đặc tả (Docker Compose, Cloud HTTPS) |

---

## 3. BẢNG DANH MỤC YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS - NFR)

Các yêu cầu phi chức năng được thiết kế đảm bảo hệ thống đạt độ tin cậy cao, bảo mật, vận hành mượt mà trên môi trường Production Cloud:

| Mã NFR | Nhóm chất lượng | Tiêu chuẩn kỹ thuật định lượng & Kiểm chứng | MoSCoW | Giải pháp kiến trúc / Công nghệ áp dụng |
| :---: | :--- | :--- | :---: | :--- |
| **NFR-01** | **Hiệu năng (Performance)** | - Thời gian phản hồi API (`Response Time`): $\le 500\text{ ms}$ cho 95% request duyệt menu (`p95`).<br/>- Thời gian tải trang ban đầu (First Contentful Paint): $\le 1.8\text{ s}$ trên mạng di động 4G.<br/>- Kích thước Bundle JavaScript tải về client $\le 250\text{ KB}$. | **Must** | - Next.js Server-Side Rendering (SSR) kết hợp Client-Side Caching.<br/>- Tối ưu truy vấn Prisma với Connection Pooling.<br/>- Tailwind CSS tự động purge loại bỏ CSS thừa. |
| **NFR-02** | **Bảo mật (Security)** | - Mật khẩu người dùng bắt buộc được băm bằng thuật toán `bcrypt` với Salt Rounds $\ge 10$, tuyệt đối không lưu plaintext.<br/>- Chuỗi JWT Token có thời hạn sử dụng (`expiresIn: 7d`, cấu hình qua `JWT_EXPIRES_IN`) và ký bằng Secret Key an toàn.<br/>- Toàn bộ giao dịch truyền thông trên Production bắt buộc qua giao thức mã hóa **HTTPS/TLS 1.3**.<br/>- Header `Idempotency-Key` ngăn chặn hoàn toàn tấn công lặp giao dịch (Replay attacks). | **Must** | - NestJS `Passport-JWT`, `@nestjs/jwt`, `bcrypt`.<br/>- Chứng chỉ SSL Let's Encrypt tự động gia hạn trên Nginx Reverse Proxy (AWS EC2).<br/>- Bộ chặn `ValidationPipe` loại bỏ dữ liệu độc hại (XSS, Injection). |
| **NFR-03** | **Tính khả dụng (Usability & UX)** | - Giao diện thiết kế theo triết lý **Mobile-first**, tối ưu hóa cho màn hình cảm ứng di động.<br/>- Phục vụ trọn vẹn 3 trạng thái UX: Đang tải (**Skeleton Loading**), Không tìm thấy (**Empty State**) và Báo lỗi (**Error State** có nút Thử lại tự động).<br/>- Định dạng tiền tệ VND chuẩn mực (`35.000đ`). Tên món hiển thị cân đối tối đa 2 dòng (`text-balance`). | **Must** | - Tailwind CSS v4 Utility Classes.<br/>- Component `ProductSkeleton`, `EmptyState`, `ProductDetailModal`.<br/>- Thư viện icon Lucide React sắc nét. |
| **NFR-04** | **Toàn vẹn dữ liệu (Data Integrity)** | - Không bao giờ tin tưởng dữ liệu giá tiền từ Client; Backend tự động truy vấn CSDL để tính toán lại tổng tiền (**Server-side Price Calculation**).<br/>- Sử dụng Database Transaction đảm bảo tính chất **ACID** khi khởi tạo đơn hàng và trừ tồn kho nguyên liệu.<br/>- Cơ chế **Optimistic Locking** ngăn chặn triệt để tình trạng bán âm tồn kho. | **Must** | - Prisma Transaction API (`prisma.$transaction`).<br/>- PostgreSQL ACID Compliance.<br/>- Ràng buộc khóa ngoại Foreign Keys và Unique Index trên CSDL. |
| **NFR-05** | **Khả năng triển khai (Deployability)** | - Hệ thống có thể khởi tạo toàn bộ môi trường local bao gồm Frontend, Backend và CSDL PostgreSQL chỉ bằng **1 lệnh duy nhất** (`docker compose up --build -d`).<br/>- Có kịch bản chạy Migration và Seed dữ liệu mẫu tự động.<br/>- Triển khai thành công lên máy chủ **AWS EC2 Ubuntu** (`https://nphat-brewlite.duckdns.org`) với PostgreSQL cô lập nội bộ. | **Must** | - `docker-compose.yml` & `docker-compose.prod.yml` đa tầng (Multi-container).<br/>- Prisma Migrate & Prisma Seed.<br/>- AWS EC2 Ubuntu + Nginx Reverse Proxy + Let's Encrypt HTTPS. |
| **NFR-06** | **Tự động hóa CI/CD (Automation)** | - Tự động kích hoạt kiểm tra khi mở Pull Request hoặc Push code lên nhánh chính.<br/>- Pipeline CI thực hiện tuần tự: `Install Dependencies` $\rightarrow$ `Lint Code` $\rightarrow$ `Run Unit Test` $\rightarrow$ `Build Frontend & Backend`.<br/>- Không cho phép merge mã nguồn nếu bất kỳ bước kiểm tra nào bị thất bại (Quality Gate). | **Must** | - GitHub Actions Workflows (`.github/workflows/ci.yml`, `cd.yml`).<br/>- ESLint, TypeScript Compiler (`tsc --noEmit`). |
| **NFR-07** | **Chuẩn mực mã nguồn (Clean Code)** | - **Tuyệt đối không có bất kỳ comment giải thích, ghi chú nào trong các file mã nguồn** (`.ts`, `.tsx`, `.js`, `.css`). Mã nguồn phải tự tường minh (Self-documenting code).<br/>- Không để lại code thừa bị comment.<br/>- Đặt tên biến, hàm, class chuẩn tiếng Anh chuyên ngành. | **Must** | - Tuân thủ quy định [`AGENTS.md`](../../AGENTS.md).<br/>- Quy chuẩn Git Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`). |
| **NFR-08** | **Khả năng mở rộng (Scalability)** | - Kiến trúc Backend thiết kế dạng module hóa cao (NestJS Modules: `ProductsModule`, `OrdersModule`, `PaymentsModule`, `AuthModule`, `VouchersModule`), dễ dàng tách thành Microservices khi cần.<br/>- Đóng gói container độc lập (`apps/web`, `apps/api`, `postgres`) cho phép scale ngang dễ dàng. | **Should** | - NestJS Modular Architecture.<br/>- Docker Multi-stage Builds & Prisma Connection Pooling. |
| **NFR-09** | **Giám sát sức khỏe hệ thống (Health Check)** | - Cung cấp endpoint `GET /health` phản hồi mã HTTP `200 OK` kèm uptime và tình trạng kết nối CSDL PostgreSQL (`SELECT 1`, `latencyMs`).<br/>- Sử dụng bởi Docker healthcheck và CD smoke test để xác nhận triển khai thành công hoặc kích hoạt rollback. | **Must** | - `AppController` / `AppService` (`GET /health`).<br/>- Docker Container Healthcheck & GitHub Actions Post-Deploy Probe. |

---

## 4. TỔNG HỢP PHÂN BỔ MỨC ƯU TIÊN THEO PHƯƠNG PHÁP MoSCoW

```mermaid
pie title Phân Bổ Mức Ưu Tiên Yêu Cầu Chức Năng (MoSCoW)
    "Must Have (Bắt buộc cho MVP)" : 9
    "Should Have (Nên có trong Sprint 2)" : 2
    "Could Have (Mở rộng nếu kịp giờ)" : 1
    "Won't Have (Loại trừ khỏi phạm vi v1.0)" : 2
```

* **Must Have (9/14 yêu cầu chức năng):** Bắt buộc phải có để tạo nên sản phẩm khả dụng tối thiểu (MVP) có thể demo trọn vẹn luồng từ duyệt menu đến thanh toán và nhận đồ uống tại quầy (`FR-01` đến `FR-08`, `FR-10`).
* **Should Have (2/14 yêu cầu chức năng):** Tích điểm thưởng thành viên (`FR-09`) và Áp dụng mã Voucher (`FR-11`) nhằm tăng giá trị giữ chân khách hàng trong Sprint 2.
* **Could Have (1/14 yêu cầu chức năng):** Màn hình Barista KDS chuyên dụng tại quầy (`FR-12`).
* **Won't Have (2/14 yêu cầu chức năng):** Giao hàng tận nhà (`FR-W01`) và Thu tiền mặt tại quầy (`FR-W02`) nhằm giữ đúng định vị không tiền mặt và đặt lấy tại quầy.

---

## 5. KẾT NỐI SANG MA TRẬN TRUY VẾT (TRACEABILITY READINESS)

Tài liệu danh mục `FR` và `NFR` này đóng vai trò là **cột mốc gốc (Source of Truth)** để liên kết xuyên suốt hệ thống theo yêu cầu Mục 8.1 của Assignment 2:

$$\text{Yêu cầu (FR-xx)} \iff \text{Sơ đồ UML (Use Case / Activity / Sequence / Class)} \iff \text{Mã nguồn API / UI} \iff \text{Mã Kiểm thử (Test ID)}$$

Toàn bộ ma trận truy vết chi tiết 4 chiều sẽ được lưu trữ chính thức tại [`docs/traceability-matrix.md`](../traceability-matrix.md).

---
* **Tài liệu bàn giao Task 1:**
  * 📋 **Task 1.1:** [Bối cảnh, Stakeholder & Phạm vi](context-and-scope.md)
  * 📋 **Task 1.2:** [Danh mục yêu cầu FR/NFR & Sơ đồ Use Case tổng quát](system-requirements-matrix.md)
  * 📋 **Task 1.3:** [Đặc tả Use Case trọng tâm: Đặt & Thanh toán trực tuyến](core-use-case-specification.md)

