# Chương 4 — EF Core, PostgreSQL và Full API: EduHub Database

* **Môn học:** Phát triển phần mềm hướng đối tượng (`IN4211` / `IN421104`)
* **Giảng viên hướng dẫn:** ThS. Nguyễn Tuấn Kiệt
* **Sinh viên thực hiện:** Phan Trần Gia Hưng
* **Mã số sinh viên (MSSV):** `0024417689`
* **Lớp:** ĐHCNTT24B-IT
* **Nhánh Git:** `feature/ch04-0024417689`

---

## 1. Cấu trúc dự án

```text
ch04/
├── EduHub.sln
├── docker-compose.yml         # PostgreSQL 16 + EduHub API (healthcheck & depends_on)
├── EduHub.Domain/             # Entities (Member, Club, Event, Registration), IRepository, IUnitOfWork
├── EduHub.Application/        # ClubService, EventService, Handlers, DTOs, PagedResult, AppExceptions, IEventReportQuery
├── EduHub.Infrastructure/     # EduHubDbContext (Fluent API + SeedAsync), Migrations/Init, EF Repositories, EfUnitOfWork, DapperEventReportQuery
├── EduHub.API/                # Controllers, Requests (DataAnnotations + FutureDate), GlobalExceptionHandler, Serilog, Dockerfile
└── EduHub.Tests/              # xUnit + Moq + SQLite in-memory (26 test cases)
```

---

## 2. Hoàn thành 6 nhiệm vụ

- [x] **Nhiệm vụ 1 — EF Core, PostgreSQL, Migration & Seeding (20đ):** Cấu hình Fluent API cho 4 bảng (`members`, `clubs`, `events`, `registrations`), ràng buộc `UNIQUE` (`StudentId`, `Email`, tổ hợp `(MemberId, EventId)`), khóa ngoại Cascade, `Capacity` mặc định `100`, tạo migration `Init`, triển khai `SeedAsync` idempotent (3 CLB, 2 sự kiện — `Hackathon nhỏ` sức chứa 2 để demo đầy, 3 thành viên `SV001`–`SV003`), tự migrate/seed ở Development (`Database:AutoMigrate`).
- [x] **Nhiệm vụ 2 — Repository & Unit of Work (15đ):** Hoàn thiện `EfUnitOfWork`, `EfClubRepository`, `EfEventRepository`, `EfRegistrationRepository` (async + `CancellationToken` toàn chuỗi), đăng ký DI `Scoped` trong `Program.cs`.
- [x] **Nhiệm vụ 3 — CRUD, DTO, Validation & Phân trang (25đ):** DataAnnotations + `[FutureDate]` trên Request DTO, truy vấn `IQueryable` theo đúng thứ tự `filter -> order (ThenBy Id) -> skip/take`, hoàn thiện `ClubService`, `EventService` (kiểm tra CLB tồn tại, không cho giảm `Capacity` dưới số lượt đã đăng ký), `GetEventsQueryHandler`.
- [x] **Nhiệm vụ 4 — Registration API & Unit Test (15đ):** Kiểm tra theo đúng thứ tự: sự kiện tồn tại (**404**) → thành viên tồn tại (**404**) → trùng đăng ký (**409**) → sự kiện đầy (**400**); hủy đăng ký bằng cách chuyển `Status = "Cancelled"`; viết đủ test bằng Moq trong `RegisterForEventTests.cs`.
- [x] **Nhiệm vụ 5 — Dapper cho báo cáo (10đ):** Truy vấn SQL thuần tham số hóa (`@minRegistered`) dùng `JOIN clubs`, `LEFT JOIN registrations` loại trừ `Cancelled`, `GROUP BY`, `HAVING`, `ORDER BY` chống SQL injection.
- [x] **Nhiệm vụ 6 — ProblemDetails & Serilog (15đ):** `GlobalExceptionHandler` chuẩn RFC 9457 (`application/problem+json`) kèm `traceId`, ẩn chi tiết lỗi 500 ngoài Development, cấu hình Serilog console có cấu trúc, thứ tự middleware `UseSerilogRequestLogging()` → `UseExceptionHandler()` → `UseStatusCodePages()`.

---

## 3. Trả lời 2 câu hỏi thiết kế

### Câu 1: Vì sao dự án có `IEventRepository` nhưng không tạo `IMemberRepository` hay generic `IRepository<T>`?
- **Có `IEventRepository`, `IClubRepository`, `IRegistrationRepository`:** Mỗi repository ứng với một aggregate có các truy vấn nghiệp vụ đặc thù (ví dụ tìm kiếm + lọc + phân trang, đếm lượt đăng ký còn hiệu lực, join kèm `Member`). Việc tách interface giúp tầng `Application` không phụ thuộc EF Core và dễ viết unit test cô lập bằng `Moq`.
- **Không tạo `IMemberRepository`:** Trong phạm vi Ch04, thực thể `Member` chỉ phục vụ kiểm tra tồn tại khi đăng ký sự kiện (không có CRUD riêng), nên chỉ cần phương thức `MemberExistsAsync` đặt gọn trong `IRegistrationRepository` — tránh sinh thêm lớp/file thừa không mang lại giá trị.
- **Không tạo generic `IRepository<T>`:** Generic repository thường chỉ bọc lại `DbSet<T>` sẵn có của EF Core (leaky abstraction), vừa làm mất khả năng tối ưu truy vấn theo từng nghiệp vụ, vừa tạo thêm lớp trung gian thừa mà không giải quyết được vấn đề gì thêm.

### Câu 2: `IUnitOfWork` có cần thiết không khi `DbContext` đã là Unit of Work? (Nêu 1 lý do giữ và 1 lý do bỏ)
- **1 lý do giữ `IUnitOfWork`:** Giữ được ranh giới sạch của Clean Architecture — tầng `Application` chỉ phụ thuộc interface `IUnitOfWork` trong `Domain` thay vì tham chiếu trực tiếp `Microsoft.EntityFrameworkCore`, đồng thời giúp mock và kiểm chứng lời gọi `SaveChangesAsync` đúng một lần trong unit test (như `Times.Once` / `Times.Never` ở `RegisterForEventTests`).
- **1 lý do có thể bỏ `IUnitOfWork`:** `DbContext` của EF Core vốn đã hiện thực sẵn pattern Unit of Work (change tracker + atomic `SaveChangesAsync`). Với nhóm nhỏ hoặc dự án đơn giản chấp nhận `Application` dùng trực tiếp `DbContext`, việc bỏ `IUnitOfWork` giúp giảm bớt boilerplate code và tránh dư thừa một lớp wrapper mỏng.

---

## 4. Bảng Endpoint

| Method | Route | Mã trạng thái |
|---|---|---|
| GET | `/api/clubs?search=&page=&pageSize=` | 200 `{items,totalCount,page,pageSize,totalPages}` |
| GET, PUT, DELETE | `/api/clubs/{id}` | 200 / 404, 204 |
| POST | `/api/clubs` | 201 / 400 |
| GET | `/api/events?clubId=&search=&page=&pageSize=` | 200 (phân trang) |
| GET | `/api/events/{id}` | 200 / 404 |
| POST | `/api/events` | 201 / 400 |
| PUT | `/api/events/{id}` | 200 / 400 / 404 |
| DELETE | `/api/events/{id}` | 204 / 404 |
| POST | `/api/events/{eventId}/registrations` | 201 / 400 / 404 / 409 |
| GET | `/api/events/{eventId}/registrations` | 200 / 404 |
| DELETE | `/api/events/{eventId}/registrations/{registrationId}` | 204 / 404 |
| GET | `/api/reports/events?minRegistered=` | 200 (báo cáo Dapper) |

Mọi lỗi 4xx/5xx đều trả `application/problem+json` (RFC 9457) kèm `traceId`.

---

## 5. Hướng dẫn chạy & kiểm thử

### Build & chạy test (không cần PostgreSQL thật)
```bash
dotnet build EduHub.sln -c Release
dotnet test EduHub.sln -c Release
```

### Chạy với Docker (PostgreSQL + API)
```bash
# Tạo lại hoặc áp migration khi cần
dotnet ef migrations add Init --project EduHub.Infrastructure --startup-project EduHub.API

# Chạy cả hệ thống bằng Docker Compose
docker compose up -d --build
# Swagger UI: http://localhost:8080/swagger
```

### Chạy API trực tiếp trên máy (DB trong Docker)
```bash
docker compose up -d postgres
dotnet run --project EduHub.API --urls http://localhost:5000
# Swagger UI: http://localhost:5000/swagger
```
