# Chương 5 — Authentication & Security: JWT + Argon2id + Identity + QR Check-in

* **Môn học:** Phát triển phần mềm hướng đối tượng (`IN4211` / `IN421104`)
* **Giảng viên hướng dẫn:** ThS. Nguyễn Tuấn Kiệt
* **Sinh viên thực hiện:** Phan Trần Gia Hưng
* **Mã số sinh viên (MSSV):** `0024417689`
* **Lớp:** ĐHCNTT24B-IT
* **Nhánh Git:** `ch05/0024417689`

---

## 1. Tổng quan các biện pháp bảo mật đã triển khai

1. **Argon2id Password Hashing (`Argon2PasswordHasher`, `IdentityArgon2Hasher`):**
   - Tham số chuẩn vượt khuyến nghị OWASP: **64 MB RAM**, **4 iterations**, **2 parallelism**, salt ngẫu nhiên **16 byte**, output **32 byte**.
   - Lưu trữ định dạng `base64(salt):base64(hash)`, so sánh bằng `CryptographicOperations.FixedTimeEquals` để chống timing attack.
   - Tích hợp thay thế PBKDF2 mặc định của ASP.NET Core Identity.
2. **JWT Access Token & Refresh Token Rotation (`JwtTokenService`, `LoginCommandHandler`, `RefreshCommandHandler`):**
   - Access token ký HS256 (bắt buộc `JwtSettings:Secret >= 32 bytes`), chứa claims `sub`, `email`, `jti`, `role`, và custom claims (`permission`).
   - Refresh token ngẫu nhiên 32 byte, DB chỉ lưu bản băm **SHA-256**. Xoay vòng mỗi lần làm mới; phát hiện dùng lại token đã thu hồi sẽ tự động **thu hồi toàn bộ phiên** (`RevokeAllAsync`).
   - Đăng nhập sai email hay sai mật khẩu đều trả về cùng một thông điệp lỗi `401 Unauthorized` (chống dò email).
   - Cấu hình `MapInboundClaims = false`, `ClockSkew = TimeSpan.Zero`, `NameClaimType = "sub"`, `RoleClaimType = "role"`.
3. **ASP.NET Core Identity, Role, Claim & Authorization Policies (`Policies.cs`):**
   - Quản lý `AppUser`, `AppRole` qua `IdentityDbContext` (mật khẩu >= 8 ký tự, có chữ hoa, có chữ số, email duy nhất).
   - Policy `AdminOnly`: yêu cầu role `Admin`.
   - Policy `CanIssueQr`: yêu cầu role `Admin` **hoặc** claim `permission = qr.issue`.
4. **QR Check-in có chữ ký HMAC-SHA256 (`QrTokenService`, `CheckInService`):**
   - Payload định dạng `base64url(json{eventId, issuedAt}).base64url(HMAC-SHA256)`.
   - Kiểm tra **chữ ký trước** bằng `FixedTimeEquals`, sau đó kiểm tra hạn **15 phút**, khớp `eventId`, đã đăng ký (chưa hủy), và chống check-in trùng (`409`).
5. **CORS, HTTPS, Rate Limiting & Secret Management:**
   - CORS policy `EduHubWeb` giới hạn origin theo cấu hình `Cors:AllowedOrigins`, đặt trước `UseAuthentication()`.
   - Bật `UseHsts()` và `UseHttpsRedirection()` khi không ở môi trường Development.
   - Rate limiting: 10 req/phút/IP cho nhóm auth, 20 req/phút/user cho check-in.
   - Secret được truyền qua `dotnet user-secrets` hoặc biến môi trường (`JwtSettings__Secret`), tuyệt đối không commit `.env` hay secret thật.

---

## 2. Bảng Endpoint

| Method | Đường dẫn | Quyền & Mã trạng thái |
|---|---|---|
| POST | `/api/auth/register` | Công khai (`201`, mật khẩu yếu/email trùng: `400`) |
| POST | `/api/auth/login` | Công khai (`200` cặp token, sai: `401`) |
| POST | `/api/auth/refresh` | Công khai (`200` cặp token mới, dùng lại/hết hạn: `401`) |
| POST | `/api/auth/logout` | Thu hồi refresh token (`204`) |
| GET | `/api/auth/me` | Đã đăng nhập (`200` thông tin claims) |
| GET | `/api/clubs`, `/api/events` | Đã đăng nhập (thiếu token: `401`) |
| POST/DELETE | `/api/clubs`, DELETE `/api/events/{id}` | Policy `AdminOnly` (Member: `403`) |
| POST | `/api/events/{id}/register` | Đã đăng nhập (`201`, trùng: `409`) |
| POST | `/api/events/{id}/generate-qr` | Policy `CanIssueQr` (`200`, hạn 15 phút) |
| POST | `/api/events/{id}/checkin` | Đã đăng nhập (`200`, QR sai/hết hạn/sai event: `400`, chưa đăng ký: `403`, trùng: `409`) |

---

## 3. Tài khoản mẫu (tạo bởi `DbSeeder`)

| Email | Mật khẩu | Vai trò / Claim |
|---|---|---|
| `admin@eduhub.local` | `Admin@123` | `Admin` |
| `member@eduhub.local` | `Member@123` | `Member` |
| `organizer@eduhub.local` | `Organizer@123` | `Member` + claim `permission = qr.issue` |

---

## 4. Hướng dẫn chạy & kiểm thử

```bash
# 1. Thiết lập secret (không commit secret thật vào Git)
dotnet user-secrets set "JwtSettings:Secret" "chuoi-ngau-nhien-it-nhat-32-ky-tu-abcdef" --project EduHub.API

# 2. Build & chạy unit test (22/22 pass, không cần PostgreSQL)
dotnet build EduHub.sln -c Release
dotnet test EduHub.sln -c Release

# 3. Chạy cùng PostgreSQL trong Docker
docker compose up -d postgres
dotnet run --project EduHub.API
# Mở Swagger UI (/swagger), bấm Authorize và dán accessToken để thử nghiệm
```
