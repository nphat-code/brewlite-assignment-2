# 🛡️ MINH CHỨNG CONTINUOUS INTEGRATION & CONTINUOUS DELIVERY (TASK 4.4 & TASK 5.3)

> **Căn cứ đề bài:** Mục 6.4 (Task 4.4 – Continuous Integration) & Mục 7.3 (Task 5.3 – Continuous Delivery/Deployment) trong [`docs/DE_BAI_ASSIGNMENT_2_GOC.md`](../../DE_BAI_ASSIGNMENT_2_GOC.md).  
> **Workflows:** [`.github/workflows/ci.yml`](../../../.github/workflows/ci.yml) & [`.github/workflows/cd.yml`](../../../.github/workflows/cd.yml)  
> **Kho mã nguồn:** [nphat-code/brewlite-assignment-2](https://github.com/nphat-code/brewlite-assignment-2)

---

## 1. LẦN CHẠY PHÁT HIỆN LỖI MỚI NHẤT TRÊN `brewlite-assignment-2` (FAILURE — RUN `#6`)

* **Workflow:** `BrewLite CD Pipeline (Package, Compose Smoke & Delivery)` (`workflow_dispatch`)
* **Actions Run ID:** [`46220832023`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46220832023)
* **Trạng thái:** `Failure` (`8m 49s`) — `Quality Gate` pass (`1m 55s`), `Docker Build, Registry Tagging & Compose E2E Smoke` dừng ở bước `Push Versioned Backend & Frontend Images to GHCR` với lỗi `error from registry: denied` do OCI attestation manifest của Docker Buildx và thiếu nhãn `org.opencontainers.image.source`.
* **Khắc phục:** Commit `57d92af` (`fix(cd): disable buildx provenance and link GHCR image namespace to repo`) và commit `b0a3a72` (`chore(ci): upgrade GitHub Actions to Node 24 compatible versions`).

![CD Failure Run 6 Summary](cd-fail-run-6.png)

---

## 2. LẦN CHẠY THÀNH CÔNG MỚI NHẤT TRÊN `brewlite-assignment-2` (SUCCESS — RUN `#10`)

* **Workflow:** `BrewLite CD Pipeline (Package, Compose Smoke & Delivery)` (`push` trên `main`)
* **Commit:** `b0a3a72` (`chore(ci): upgrade GitHub Actions to Node 24 compatible versions`)
* **Actions Run ID:** [`46223868627`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46223868627)
* **Trạng thái:** `Success` (`0 errors`, `0 warnings`) — Vượt qua toàn bộ các chặng `Quality Gate (Lint, TypeCheck, Unit, E2E & Build)` $\rightarrow$ `Docker Build & Compose E2E Smoke` $\rightarrow$ `Deploy to AWS EC2 Production & Post-Deploy /health Verification`.
* **Các lần chạy xanh liên quan:**
  * **CI Pipeline (`ci.yml`) — Run `#7` (Success):** [Actions Run `46223868596`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46223868596)
  * **CD Pipeline (`cd.yml`) — Run `#8` (`workflow_dispatch`, kèm Push GHCR — Success):** [Actions Run `46222031045`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46222031045)

![CD Success Run 10 Summary](cd-success-run-10.png)

---

## 3. LỊCH SỬ MINH CHỨNG CI PHÁT HIỆN LỖI ESLINT SPRINT 1 (RUN `#24` & `#25`)

* **CI Failure — Run `#24` (Actions Run `42547817722`):** `Backend CI` pass, `Frontend CI` chặn tự động tại bước `Run ESLint Quality Check` (rule `react-hooks/set-state-in-effect` tại `page.tsx:56`).
* **CI Success — Run `#25` (Actions Run `42550203806`):** Sau commit sửa lỗi `82f60b4`, cả `Backend CI` và `Frontend CI` vượt qua 100% `Install -> Lint -> TypeCheck -> Unit Test -> Build`.

![CI Failure Run 24 Summary](ci-fail-run-24.png)

![CI Failure Run 24 ESLint Log](ci-fail-log.png)

![CI Success Run 25 Summary](ci-success-run-25.png)
