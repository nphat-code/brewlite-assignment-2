# 🛡️ MINH CHỨNG CONTINUOUS INTEGRATION & CONTINUOUS DELIVERY (TASK 4.4 & TASK 5.3)

> **Căn cứ đề bài:** Mục 6.4 (Task 4.4 – Continuous Integration) & Mục 7.3 (Task 5.3 – Continuous Delivery/Deployment) trong [`docs/DE_BAI_ASSIGNMENT_2_GOC.md`](../../DE_BAI_ASSIGNMENT_2_GOC.md).  
> **Workflows:** [`.github/workflows/ci.yml`](../../../.github/workflows/ci.yml) & [`.github/workflows/cd.yml`](../../../.github/workflows/cd.yml)  
> **Kho mã nguồn:** [nphat-code/brewlite-assignment-2](https://github.com/nphat-code/brewlite-assignment-2)

---

## 1. LẦN CHẠY PHÁT HIỆN LỖI (PIPELINE FAILURE — RUN `#6`)

* **Workflow:** `BrewLite CD Pipeline (Package, Compose Smoke & Delivery)` (`workflow_dispatch`)
* **Actions Run ID:** [`46220832023`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46220832023)
* **Trạng thái:** `Failure` (`8m 49s`) — `Quality Gate` pass (`1m 55s`), `Docker Build, Registry Tagging & Compose E2E Smoke` dừng ở bước `Push Versioned Backend & Frontend Images to GHCR` với lỗi `error from registry: denied` do OCI attestation manifest của Docker Buildx và thiếu nhãn `org.opencontainers.image.source`.
* **Khắc phục:** Commit `57d92af` (`fix(cd): disable buildx provenance and link GHCR image namespace to repo`) và commit `b0a3a72` (`chore(ci): upgrade GitHub Actions to Node 24 compatible versions`).

![Pipeline Failure Run 6 Summary](cd-fail-run-6.png)

---

## 2. LẦN CHẠY THÀNH CÔNG (PIPELINE SUCCESS — RUN `#10`)

* **Workflow:** `BrewLite CD Pipeline (Package, Compose Smoke & Delivery)` (`push` trên `main`)
* **Commit:** `b0a3a72` (`chore(ci): upgrade GitHub Actions to Node 24 compatible versions`)
* **Actions Run ID:** [`46223868627`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46223868627)
* **Trạng thái:** `Success` (`0 errors`, `0 warnings`) — Vượt qua toàn bộ các chặng `Quality Gate (Lint, TypeCheck, Unit, E2E & Build)` $\rightarrow$ `Docker Build & Compose E2E Smoke` $\rightarrow$ `Deploy to AWS EC2 Production & Post-Deploy /health Verification`.
* **Các lần chạy xanh liên quan trên `brewlite-assignment-2`:**
  * **CI Pipeline (`ci.yml`) — Run `#7` (Success):** [Actions Run `46223868596`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46223868596)
  * **CD Pipeline (`cd.yml`) — Run `#8` (`workflow_dispatch`, kèm Push GHCR — Success):** [Actions Run `46222031045`](https://github.com/nphat-code/brewlite-assignment-2/actions/runs/46222031045)
  * **GitHub Release tự động (`v1.0.0`):** [BrewLite `v1.0.0`](https://github.com/nphat-code/brewlite-assignment-2/releases/tag/v1.0.0)

![Pipeline Success Run 10 Summary](cd-success-run-10.png)
