# Kịch Bản Trình Bày & Demo Bảo Vệ — BrewLite (Assignment 2)

> **Đề tài:** BrewLite — Hệ thống đặt và thanh toán đồ uống không dùng tiền mặt (*Cashless Coffee Ordering System*)  
> **Phạm vi:** Assignment 2 (5 Tasks: Requirements → Modeling → Architecture → Sprint 1 → Sprint 2, CI/CD & Production Delivery)  
> **Kho mã nguồn:** [https://github.com/nphat-code/brewlite-assignment-2](https://github.com/nphat-code/brewlite-assignment-2)  
> **Live Production:** [https://nphat-brewlite.duckdns.org](https://nphat-brewlite.duckdns.org)  
> **Health Probe:** [https://nphat-brewlite.duckdns.org/health](https://nphat-brewlite.duckdns.org/health)  
> **Postman Collection (17/17 APIs):** [`apps/api/brewlite-postman.json`](../apps/api/brewlite-postman.json)  
> **Thời lượng:** 6 – 8 phút (Demo Web + Demo API Postman + Chốt CI/CD & Q&A)

---

## 0. Chuẩn bị trước khi demo (mở sẵn 4 tab)

1. **Tab 1 — Web Production:** `https://nphat-brewlite.duckdns.org` *(mở ở cửa sổ ẩn danh hoặc đã đăng xuất sẵn để demo bước bắt đăng nhập)*
2. **Tab 2 — Health Check:** `https://nphat-brewlite.duckdns.org/health`
3. **Tab 3 — GitHub Repo & Actions:** `https://github.com/nphat-code/brewlite-assignment-2` *(tab Actions, PR `#1`, Release `v1.0.0`)*
4. **App Postman:** Import sẵn file `apps/api/brewlite-postman.json` (`BrewLite Assignment 2 API (Full 17 Endpoints)`)

**Tài khoản & Voucher test sẵn:**
* Khách hàng: `customer@brewlite.vn` / `BrewLite@2026`
* Barista (`STAFF`): `barista@brewlite.vn` / `BrewLite@2026`
* Mã giảm giá: `BREWLITEFIRST` (-20%, tối đa 30k, đơn từ 40k), `COFFEELOVER` (-10%, tối đa 25k, đơn từ 50k)

---

## PHẦN 1: DEMO TRÊN WEB & GIẢI THÍCH LUỒNG XỬ LÝ (3 phút)

### Bước 1 — Xem thực đơn, Lọc danh mục & Tùy biến món (`FR-01`, `FR-02`)
* **Thao tác:**
  1. Mở `https://nphat-brewlite.duckdns.org`.
  2. Chuyển qua các Tab danh mục (*Cà phê Việt Nam*, *Cà phê Pha Máy*, *Trà & Trái Cây*, *Đá Xay*).
  3. Bấm chọn món **Cà Phê Sữa Đá** → chọn **Size M (+6.000đ)** + 1 Topping + nhập ghi chú *"Ít đá"* → bấm **Thêm vào giỏ hàng**.
* **Lời nói luồng xử lý:**
  > *"Khi mở trang, Next.js gọi song song `GET /products/categories` và `GET /products` lấy 12 món từ PostgreSQL; giao diện hỗ trợ đủ 3 trạng thái UX: Skeleton Loading, Empty State và Error State. Khi chọn Size/Topping, modal tính giá tạm tính realtime; bấm thêm vào giỏ sẽ lưu vào Zustand Store (`useCartStore`) đồng bộ `localStorage` nên nhấn F5 không bị mất món."*

### Bước 2 — Giỏ hàng, Voucher & Rẽ nhánh bắt đăng nhập JWT (`FR-03`, `FR-04`, `FR-11`)
* **Thao tác:**
  1. Mở **Giỏ hàng (`CartDrawer`)** → áp nhanh mã **`BREWLITEFIRST`** (thấy giảm 20%).
  2. Bấm nút **"Đăng nhập để thanh toán"** → đăng nhập `customer@brewlite.vn` / `BrewLite@2026`.
* **Lời nói luồng xử lý:**
  > *"Ở giỏ hàng, Frontend gọi `GET /vouchers/validate` để kiểm tra điều kiện đơn tối thiểu. Vì chưa có JWT trong `useAuthStore`, `page.tsx` tính `isAuthenticated = Boolean(displayUser && accessToken)` là `false` nên nút tự chuyển thành 'Đăng nhập để thanh toán' và mở `AuthModal`. Backend kiểm tra mật khẩu băm `bcrypt` và cấp JWT `accessToken`; toàn bộ giỏ hàng vẫn được giữ nguyên."*

### Bước 3 — Đặt đơn & Thanh toán: Test cả Thất bại lẫn Thành công (`FR-05`, `FR-06`, `FR-08`, `FR-09`)
* **Thao tác:**
  1. Trong `CheckoutModal`, chỉ rõ 3 lựa chọn: **Chuyển khoản nhanh VietQR (PayOS thật)**, **Ví điện tử mô phỏng (`WALLET`)** và **Thẻ ngân hàng mô phỏng (`CARD`)**.
  2. Chọn **Ví điện tử mô phỏng** → tích ô **"Giả lập giao dịch thất bại"** → bấm **Xác nhận thanh toán** → thấy đơn báo **`PAYMENT_FAILED`** nhưng **giỏ hàng vẫn giữ nguyên**.
  3. Bỏ tích ô giả lập thất bại → bấm **Thử thanh toán lại** → đơn chuyển **`PAID`**, hiện `OrderConfirmationModal` kèm mã nhận nước `#xxxxxx` + điểm thưởng vừa cộng, giỏ hàng tự xóa sạch.
* **Lời nói luồng xử lý:**
  > *"Khi bấm thanh toán, Frontend gọi `POST /orders` — Backend hoàn toàn không tin giá từ Client mà tự truy vấn CSDL để tính lại tổng tiền (Server-side Calculation), áp voucher và tạo đơn `PENDING`. Sau đó Frontend sinh `Idempotency-Key` (UUIDv4) gọi `POST /payments`:*
  > *– Nếu thất bại, đơn chuyển `PAYMENT_FAILED`, không trừ tồn kho và giữ nguyên giỏ hàng.*
  > *– Nếu thành công, Backend mở 1 `prisma.$transaction` duy nhất: kiểm tra State Machine (`PENDING -> PAID`), trừ tồn kho bằng **Optimistic Locking (`Product.version`)**, tạo bản ghi `Payment`, cộng điểm vào `User.loyaltyPoints` và ghi sổ cái `LoyaltyTransaction`."*

### Bước 4 — Lịch sử đơn hàng (`FR-10`)
* **Thao tác:** Bấm **"Xem lịch sử đơn hàng"** → cho thấy đơn vừa tạo ở trạng thái `PAID` kèm mã `#xxxxxx` và nút hủy đơn.

---

## PHẦN 2: DEMO THEO HƯỚNG API TRÊN POSTMAN (2–3 phút)

Mở Postman → collection **`BrewLite Assignment 2 API (Full 17 Endpoints)`**, chạy lần lượt **6 request**:

1. **`1. Health → GET /health`:**
   * Bấm **Send** → `200 OK`, `"database": { "status": "up", "latencyMs": 1 }`.
   * *Giải thích:* Endpoint probe ping thật xuống PostgreSQL bằng `SELECT 1`, dùng cho Docker healthcheck và CD smoke test.
2. **`2. Products → GET /products`:**
   * Bấm **Send** → trả danh sách 12 món, tự động lưu `productId` vào collection variable.
3. **`4. Auth → POST /auth/login (Customer)`:**
   * Bấm **Send** → trả JWT `accessToken`, tự động lưu vào biến `accessToken`.
4. **`5. Orders → POST /orders`:**
   * Bấm **Send** → trả **`201 Created`**, trạng thái `PENDING`, tự lưu `orderId` và sinh `idempotencyKey` mới.
   * *Giải thích:* Payload gửi lên không chứa đơn giá — toàn bộ `totalAmount`, `discountAmount`, `finalAmount` đều do `OrdersService` tự tính từ PostgreSQL.
5. **`6. Payments → POST /payments (Success & Replay)`:**
   * **Bấm Send lần 1:** `200 OK`, `"status": "PAID"`, **`"idempotentReplay": false`**, kèm `loyaltyPointsEarned`.
   * **Bấm Send lần 2 (giữ nguyên `Idempotency-Key`):** `200 OK`, **`"idempotentReplay": true`**.
   * *Giải thích:* Chứng minh khi mạng chập chờn gửi lặp request, hệ thống trả về ngay kết quả đã lưu trong bảng `payments`, tuyệt đối không trừ tiền hay trừ kho lần 2.
6. **`5. Orders → PATCH /orders/:id/status (Customer CANCELLED)`:**
   * Bấm **Send** → đơn `PAID` chuyển sang `CANCELLED` và Backend **tự động hoàn lại tồn kho (`stock + qty`, `version + 1`)**.
   * **Bấm Send thử chuyển tiếp sang trạng thái khác** (hoặc `Barista PREPARING` trên đơn đã hủy) → trả **`400 Bad Request`**.
   * *Giải thích:* Chứng minh Order State Machine (`assertTransition`) chặn triệt để nhảy cóc trạng thái.

---

## PHẦN 3: DEMO ĐỐI CHIẾU SEQUENCE DIAGRAM VỚI SOURCE CODE (2 phút)

**Chuẩn bị trong IDE (chia đôi màn hình):**
* **Bên trái:** Mở ảnh [`docs/diagrams/sequence/sequence-checkout.png`](diagrams/sequence/sequence-checkout.png)
* **Bên phải:** Mở sẵn 4 tab code: `CartDrawer.tsx` / `page.tsx`, `orders.service.ts`, `payments.service.ts`, `CheckoutModal.tsx`

Đi lần lượt **5 chặng cốt lõi** từ trên xuống dưới của sơ đồ và chỉ thẳng vào dòng code tương ứng:

1. **Chặng 1 — Rẽ nhánh chưa đăng nhập JWT (Bước 1–10 trên sơ đồ):**
   * *Chỉ vào khung `alt [Chưa có JWT]` trên sơ đồ* → mở `apps/web/src/app/page.tsx` (dòng `210–218` & `371`):
   * *Lời nói:* *"Khi khách nhấn thanh toán từ `CartDrawer`, hàm `handleProceedCheckout()` kiểm tra `if (!displayUser || !accessToken)`. Nếu chưa có JWT, hệ thống mở `AuthModal` đăng nhập (`POST /auth/login`) và lưu token vào `useAuthStore` (`localStorage`), giữ nguyên toàn bộ giỏ hàng."*
2. **Chặng 2 — Tạo đơn `PENDING` & Server-side Price Calculation (Bước 11–23):**
   * *Chỉ vào mũi tên `POST /orders` + khung `opt [Có mã Voucher]`* → mở `apps/api/src/orders/orders.service.ts` (dòng `138–243`):
   * *Lời nói:* *"`OrdersController` chặn bằng `@UseGuards(JwtAuthGuard)`. `OrdersService.createOrder()` truy vấn giá gốc + size + topping từ PostgreSQL, kiểm tra `stock < totalRequestedQty` (ném `409 Conflict` nếu thiếu), áp mã giảm giá qua `vouchersService.applyVoucherDiscount()`, tự tính `finalAmount` trên Server và tạo đơn `PENDING` (chưa trừ kho)."*
3. **Chặng 3 — Sinh `Idempotency-Key` & Chống trừ tiền 2 lần (Bước 24–29):**
   * *Chỉ vào bước sinh UUIDv4 + khung `alt [Khóa Idempotent đã tồn tại]`* → mở `apps/web/src/components/CheckoutModal.tsx` (dòng `74`) và `apps/api/src/payments/payments.service.ts` (dòng `144–147`, `78–111`):
   * *Lời nói:* *"Client sinh `Idempotency-Key` bằng `generateIdempotencyKey()`. Ở Backend, `PaymentsService.processPayment()` tra `findExistingPaymentByKey()` trước khi xử lý; nếu trùng khóa thì gọi `buildReplayResult()` trả ngay kết quả đã lưu (`idempotentReplay: true`), không trừ tiền hay chạm kho lần 2."*
4. **Chặng 4 — Thanh toán thất bại `PAYMENT_FAILED` (Bước 30–36):**
   * *Chỉ vào khung `else [Khóa mới - Thanh toán thất bại]`* → mở `apps/api/src/payments/payments.service.ts` (dòng `167–176`, `241–270`) và `CheckoutModal.tsx` (dòng `226–232`):
   * *Lời nói:* *"Khi giao dịch thất bại, `assertTransition()` chuyển đơn sang `PAYMENT_FAILED`, lưu bản ghi `Payment (FAILED)` gắn `idempotencyKey`, không trừ kho, và Frontend tuyệt đối không gọi `clearCart()` để khách thử lại ngay."*
5. **Chặng 5 — Happy Path: `$transaction` + Optimistic Locking + `LoyaltyTransaction` (Bước 37–51):**
   * *Chỉ vào khối `BEGIN $transaction` + `alt [Xung đột version]` + `COMMIT`* → mở `apps/api/src/payments/payments.service.ts` (dòng `178–232` & `275–310`):
   * *Lời nói:* *"Toàn bộ bước trừ tồn kho, đổi trạng thái `PAID`, tạo `Payment` và cộng điểm thưởng đều bọc trong một `prisma.$transaction`. Lệnh `product.updateMany` có điều kiện `where: { id, version: product.version, stock: { gte: requiredQty } }` — nếu bị khách khác mua trước làm tăng `version` thì `lockUpdate.count === 0` → ném `409 Conflict` và rollback toàn bộ. Nếu thành công, hệ thống cộng `User.loyaltyPoints`, ghi sổ cái `tx.loyaltyTransaction.create(EARN)`, Frontend gọi `clearCart()` và mở `OrderConfirmationModal`."*

---

## PHẦN 4: CHỐT CI/CD, TESTING & PRODUCTION (1 phút)

Mở Tab 3 (`https://github.com/nphat-code/brewlite-assignment-2`) lướt nhanh 3 điểm:
1. **Cấu trúc Monorepo chuẩn Mục 9:** `apps/web`, `apps/api`, `tests/`, `docs/` (đủ SRS, Activity, 4 Sequence khớp code, Class 7 lớp, Deployment 3 ranh giới, 6 ADRs, Ma trận truy vết).
2. **PR `#1` & GitHub Actions CI/CD:** PR `#1` chạy CI xanh, ảnh fail (`Run #6`) & pass (`Run #10`, `0 warnings`), tổng **32 test suites / 144 test cases** (BE 89 + E2E 1 + FE 54, gồm test đồng thời 5 luồng idempotency & 8 khách tranh tồn kho `stock = 3`).
3. **Release `BrewLite v1.0.0` & Production AWS EC2:** Tự động push image lên GHCR, SSH deploy lên AWS EC2 Ubuntu + Nginx SSL HTTPS (`https://nphat-brewlite.duckdns.org`), PostgreSQL cô lập cổng nội bộ `127.0.0.1:5432`.

---

## PHẦN 5: 4 CÂU HỎI GIẢNG VIÊN HAY HỎI & CÁCH TRẢ LỜI NHANH

1. **Tại sao có cả `POST /payments` lẫn PayOS VietQR?**
   * *Trả lời:* `POST /payments` là cổng thanh toán mô phỏng đúng yêu cầu đề bài để chạy test tự động và demo không cần tiền thật; PayOS VietQR là phần mở rộng giúp tạo mã QR động và nhận Webhook thật trên Production. Cả hai dùng chung 1 lõi Transaction, Idempotency và Optimistic Lock.
2. **Nếu 2 khách mua cùng lúc ly cuối cùng thì xử lý thế nào?**
   * *Trả lời:* Backend dùng Optimistic Locking với cột `Product.version` trong `prisma.$transaction` (`WHERE id = ? AND version = ? AND stock >= qty`). Khách thứ 1 trừ thành công và tăng `version + 1`; khách thứ 2 cập nhật được `count = 0` nên rollback toàn bộ transaction và trả `409 Conflict`, không bao giờ bán âm kho.
3. **Làm sao đảm bảo code và sơ đồ khớp nhau?**
   * *Trả lời:* Toàn bộ mã `FR/NFR` được truy vết trong `docs/traceability-matrix.md`; cả 4 sơ đồ Sequence và Class Diagram (`LoyaltyTransaction`) đều đối chiếu trực tiếp với `OrdersService`, `PaymentsService` và `apps/api/prisma/schema.prisma`.
4. **Nếu deploy bản mới bị lỗi trên Production thì rollback như thế nào?**
   * *Trả lời:* Chạy lại workflow `cd.yml` với tham số `rollback_tag` (commit SHA hoặc tag `v1.0.0`) hoặc SSH vào EC2 `git checkout <tag_cũ>` và `docker compose -f docker-compose.prod.yml up --build -d`, sau đó kiểm tra lại `GET /health`.
