# 🎓 IN4211 / IN421104 — PHÁT TRIỂN PHẦN MỀM HƯỚNG ĐỐI TƯỢNG (OOP)
## KHOA CÔNG NGHỆ VÀ KỸ THUẬT — TRƯỜNG ĐẠI HỌC ĐỒNG THÁP

![CI](https://github.com/giahung25/IN421104-PhatTrienPhanMemHuongDoiTuong/actions/workflows/ci.yml/badge.svg)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)
[![C# 13/14](https://img.shields.io/badge/C%23-13%20%7C%2014-239120?style=flat&logo=c-sharp)](https://docs.microsoft.com/dotnet/csharp/)
[![OOP Architecture](https://img.shields.io/badge/Architecture-Clean%20Arch%20%7C%20SOLID-blue?style=flat)]()
[![Git Workflow](https://img.shields.io/badge/Git-Conventional%20Commits-orange?style=flat)]()

---

## 📌 THÔNG TIN HỌC PHẦN & SINH VIÊN

* **Học phần:** Phát triển phần mềm hướng đối tượng (**IN4211** — Mã lớp: **IN421104**)
* **Giảng viên hướng dẫn:** **ThS. Nguyễn Tuấn Kiệt** (Email: `nguyentuankiet@dthu.edu.vn`)
* **Sinh viên thực hiện:** **Phan Trần Gia Hưng**
* **Mã số sinh viên (MSSV):** **`0024417689`**
* **Lớp sinh hoạt:** **ĐHCNTT24B-IT**
* **Kho lưu trữ chính thức (GitHub):** [giahung25/IN421104-PhatTrienPhanMemHuongDoiTuong](https://github.com/giahung25/IN421104-PhatTrienPhanMemHuongDoiTuong)

---

## 🗂️ MỤC LỤC BÀI TẬP CÁC CHƯƠNG (COURSE MODULES)

Kho mã nguồn được tổ chức theo từng chương bài học độc lập, rõ ràng và chuẩn mực:

```text
IN421104-PhatTrienPhanMemHuongDoiTuong/
├── .github/workflows/ci.yml            # GitHub Actions CI/CD (build -> test -> coverage -> push GHCR)
├── .gitignore                          # Quy chuẩn loại trừ file rác, .env, coverage, build artifacts
├── README.md                           # Master README tổng quan toàn bộ môn học (tệp này)
│
├── ch01/                               # 📁 CHƯƠNG 01: Phân tích yêu cầu & Domain Model
├── ch02/                               # 📁 CHƯƠNG 02: SOLID, Design Patterns & xUnit Testing
├── ch03/                               # 📁 CHƯƠNG 03: Clean Architecture 4 lớp & REST API cơ bản
├── ch04/                               # 📁 CHƯƠNG 04: EF Core, PostgreSQL, Dapper, ProblemDetails & Serilog
├── ch05/                               # 📁 CHƯƠNG 05: Security & Auth (Argon2id, JWT, Identity, QR Check-in)
└── ch06/                               # 📁 CHƯƠNG 06: Testing (78.30% coverage), Docker Multi-stage & CI/CD
```

---

## 📖 TÓM TẮT NỘI DUNG TỪNG CHƯƠNG

| Chương | Nội dung chính | Nhánh Git | Trạng thái |
|---|---|---|---|
| **Ch01** | User Stories (6 US + AC), 5 Domain Entities đóng gói chặt, Console demo & sơ đồ lớp Mermaid | `ch01/0024417689` | Đã hoàn thành |
| **Ch02** | Phân tích vi phạm SOLID, tách God Class `ClubManager`, 4 Design Patterns (Factory, Decorator, Strategy, Observer) & xUnit | `feature/solid-refactor` | Đã hoàn thành |
| **Ch03** | Clean Architecture 4 lớp, CQRS handlers, `InMemoryClubRepository`, REST API + Swagger & Moq tests | `ch03/0024417689/feature/clean-arch-api` | Đã hoàn thành |
| **Ch04** | EF Core + PostgreSQL (Fluent API, migration `Init`, seeding), Repo/UoW, DTO/validation/paging, Dapper report, `ProblemDetails`, Serilog (**26/26 tests**) | `feature/ch04-0024417689` | Đã hoàn thành |
| **Ch05** | Argon2id (64 MB, 4 iter, 2 threads), JWT + rotating Refresh Token, ASP.NET Core Identity + Policies (`AdminOnly`, `CanIssueQr`), HMAC-SHA256 QR Check-in, CORS/HTTPS/Rate Limiting (**22/22 tests**) | `ch05/0024417689` | Đã hoàn thành |
| **Ch06** | Unit + Integration tests (`WebApplicationFactory`, **44/44 tests**, **78.30% line coverage**), Alpine multi-stage Dockerfile, Docker Compose healthchecks & GitHub Actions CI/CD lên `ghcr.io` | `feature/ch06-0024417689` | Đã hoàn thành |

---

## 🛠️ YÊU CẦU MÔI TRƯỜNG & CÔNG CỤ

* **Hệ điều hành:** Windows 10/11, Linux, macOS
* **SDK:** [.NET SDK 10.0](https://dotnet.microsoft.com/)
* **Công cụ bổ sung:** `dotnet-ef` (`10.x`), Docker Desktop (cho PostgreSQL & Docker Compose)
* **Quy trình Git:** Branch theo chương, commit theo **Conventional Commits**, mở Pull Request đủ `What / Why / How to test`

---
*© 2026 Phan Trần Gia Hưng — MSSV: 0024417689 — ĐHCNTT24B-IT — Trường Đại học Đồng Tháp*
