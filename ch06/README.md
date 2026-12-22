# Chương 6 — Testing, Docker và CI/CD: EduHub Production-Ready

![CI](https://github.com/giahung25/IN421104-PhatTrienPhanMemHuongDoiTuong/actions/workflows/ci.yml/badge.svg)

* **Môn học:** Phát triển phần mềm hướng đối tượng (`IN4211` / `IN421104`)
* **Giảng viên hướng dẫn:** ThS. Nguyễn Tuấn Kiệt
* **Sinh viên thực hiện:** Phan Trần Gia Hưng
* **Mã số sinh viên (MSSV):** `0024417689`
* **Lớp:** ĐHCNTT24B-IT
* **Nhánh Git:** `feature/ch06-0024417689`

---

## 1. Kết quả kiểm thử & Code Coverage

- **Tổng số test:** **44 / 44 Passed** (0 Failed, 0 Skipped)
- **Line coverage:** **78.30%** (`433 / 553` dòng — vượt yêu cầu `>= 50%`)
- **Branch coverage:** **53.33%**

| Project | Line Coverage |
|---|---|
| `EduHub.Domain` | `96.00%` |
| `EduHub.Application` | `95.45%` |
| `EduHub.Infrastructure` | `71.77%` |
| `EduHub.API` | `70.65%` |

---

## 2. Hoàn thành các nhiệm vụ

- [x] **Nhiệm vụ 1 — Unit Tests (25đ):** Bỏ `Skip`, viết đầy đủ test hành vi với `xUnit`, `Moq`, `FluentAssertions` cho `CreateClubCommandTests`, `CreateEventCommandTests`, `CheckInTests`, `RegisterForEventTests` (cùng bộ test Ch05 `Auth/`, `CheckIns/`).
- [x] **Nhiệm vụ 2 — Integration Tests (15đ):** Hoàn thiện 7 test trong `Integration/ClubsApiTests.cs` bằng `WebApplicationFactory<Program>` (DB in-memory, đăng nhập 1 lần qua `ApiFactory`):
  - `GET /api/clubs` (có token → `200`, không token → `401`)
  - `POST /api/clubs` (Admin hợp lệ → `201` + `Location`, Member → `403`, tên rỗng → `400`)
  - `GET /api/clubs/{id}` không tồn tại → `404`
  - `GET /healthz` công khai → `200`
- [x] **Nhiệm vụ 3 — Dockerfile Multi-Stage (15đ):** Chuyển `EduHub.API/Dockerfile` thành 2 giai đoạn (`mcr.microsoft.com/dotnet/sdk:10.0-alpine` → `mcr.microsoft.com/dotnet/aspnet:10.0-alpine`), copy `.csproj` trước để tận dụng Docker cache, giảm kích thước image cuối (< 200 MB).
- [x] **Nhiệm vụ 4 — Docker Compose (15đ):** Cập nhật `docker-compose.yml` đọc biến bí mật từ `.env` (chỉ commit `.env.example`), cấu hình `healthcheck` cho `api` (`/healthz`) và `postgres` (`pg_isready`), dùng `depends_on` với `condition: service_healthy`.
- [x] **Nhiệm vụ 5 — GitHub Actions CI/CD (20đ):** Tạo workflow tại gốc repo [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) với 2 job:
  - `build-test`: chạy trên `push` và `pull_request` vào `main` (`working-directory: ch06`), restore → build Release → test kèm XPlat Code Coverage → upload artifact `coverage-report`.
  - `push-image`: chỉ chạy khi `build-test` xanh trên `push` vào `main`, đăng nhập `ghcr.io` bằng `secrets.GITHUB_TOKEN`, lowercase tên owner, build và push image `eduhub-api:latest` và `:${{ github.sha }}`.
- [x] **Nhiệm vụ 6 — Pull Request & Documentation (10đ):** Gắn huy hiệu CI, chia commit theo Conventional Commits, hardened `.gitignore` ở gốc repo (`.env`, `coverage/`, `TestResults/`...).

---

## 3. Endpoint

| Method | Đường dẫn | Quyền |
|---|---|---|
| GET | `/healthz` | Công khai (`200`) |
| POST | `/api/auth/register`, `/login`, `/refresh`, `/logout` | Xem README Ch05 |
| GET | `/api/clubs`, `/api/clubs/{id}`, `/api/events` | Đã đăng nhập (thiếu token: `401`, không thấy id: `404`) |
| POST/DELETE | `/api/clubs`, DELETE `/api/events/{id}` | Policy `AdminOnly` (Member: `403`, tên rỗng: `400`) |
| POST | `/api/events/{id}/register` | Đã đăng nhập (`409` nếu trùng hoặc đầy) |
| POST | `/api/events/{id}/generate-qr`, `/checkin` | Xem README Ch05 |

---

## 4. Hướng dẫn chạy & kiểm thử

```bash
# 1. Build, test & đo code coverage
dotnet build EduHub.sln -c Release
dotnet test EduHub.sln -c Release --no-build --collect:"XPlat Code Coverage" --results-directory ./coverage

# 2. Build Docker image multi-stage
docker build -f EduHub.API/Dockerfile -t eduhub-api .

# 3. Chạy cả hệ thống (API + PostgreSQL) bằng Docker Compose
cp .env.example .env
# Sửa JwtSettings__Secret trong .env (>= 32 ký tự) trước khi chạy
docker compose up -d --build
curl http://localhost:8080/healthz
# Swagger UI: http://localhost:8080/swagger
```
