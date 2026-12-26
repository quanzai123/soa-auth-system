# 🛡️ Hệ Thống Xác Thực SOA (Google OAuth 2.0 & Stateless JWT)

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1.1-brightgreen?style=for-the-badge&logo=springboot" alt="Spring Boot 4.1.1" />
  <img src="https://img.shields.io/badge/Spring_Security-7.1.1-green?style=for-the-badge&logo=springsecurity" alt="Spring Security 7.1.1" />
  <img src="https://img.shields.io/badge/OAuth_2.0-Google_SSO-4285F4?style=for-the-badge&logo=google" alt="Google OAuth" />
  <img src="https://img.shields.io/badge/JWT-RFC_7519_HS384-black?style=for-the-badge&logo=jsonwebtokens" alt="JWT HS384" />
</p>

> **Đề tài Seminar:** Cổng Xác Thực Tập Trung Google OAuth 2.0 & Stateless JWT trong Kiến Trúc SOA  
> **Học phần:** Kiến Trúc Hướng Dịch Vụ (SOA - 504070) — Khoa Công Nghệ Thông Tin — Đại học Tôn Đức Thắng (TDTU)  
> **Nhóm sinh viên thực hiện:**  
> - **Nguyễn Anh Quân** — MSSV: `524H0122`  
> - **Nguyễn Hồng Quân** — MSSV: `524H0123`  
> **Giảng viên hướng dẫn:** Thầy Dương Hữu Phúc

---

## 🎬 Video & Slide Thuyết Trình Seminar

* **Video thuyết trình Seminar (`videoSeminar.mov`):** https://drive.google.com/file/d/1nO8uDSKxkExhXOrBgBhsLTRBTgB8xGoK/view?usp=share_link
* **Slide trình chiếu chính thức (PDF 16:9):** [`1_SLIDE_THUYET_TRINH_SEMINAR.pdf`](1_SLIDE_THUYET_TRINH_SEMINAR.pdf)

---

## ⚡ Hướng Dẫn Chạy Nhanh

### Yêu cầu môi trường
* **Java Development Kit (JDK) 21** (không cần cài Maven vì đã tích hợp sẵn Maven Wrapper `mvnw` / `mvnw.cmd`).
* *(Tùy chọn)* **Docker Desktop** nếu muốn chạy cơ sở dữ liệu Microsoft SQL Server 2022 thay cho H2 In-Memory mặc định.

### 1. Clone mã nguồn
```bash
git clone https://github.com/quanzai123/soa-auth-system.git
cd soa-auth-system
```

### 2. Cấu hình Google OAuth 2.0 *(Tùy chọn để đăng nhập Google thật)*
```bash
cp .env.example .env
```
Điền `GOOGLE_CLIENT_ID` và `GOOGLE_CLIENT_SECRET` từ Google Cloud Console vào file `.env`, với Authorized Redirect URI:
`http://localhost:8080/api/auth/google/callback`

> 💡 **Chạy thử ngay không cần Google Cloud:** Hệ thống vẫn khởi động bình thường với H2 In-Memory và nạp sẵn phiên/tài khoản mẫu của nhóm sinh viên TDTU để kiểm thử API & Postman.

### 3. Khởi động ứng dụng

* **Chế độ nhanh với H2 In-Memory (không cần Docker):**
  * macOS / Linux:
    ```bash
    chmod +x mvnw
    ./mvnw spring-boot:run -Dspring-boot.run.profiles=h2
    ```
  * Windows (PowerShell / CMD):
    ```powershell
    .\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=h2"
    ```

* **Chế độ Microsoft SQL Server 2022 (Docker):**
  ```bash
  docker compose up -d
  ./mvnw spring-boot:run
  ```
  *(Container SQL Server lắng nghe trên cổng `1434`, database `google_login_db`).*

---

## 🌐 Địa Chỉ Truy Cập

| Dịch vụ | URL | Chức năng |
| :--- | :--- | :--- |
| **Cổng Xác Thực Web (SPA)** | http://localhost:8080 | Giao diện đăng nhập Google SSO, quản lý phiên và kiểm thử API |
| **Trình Xem Database** | http://localhost:8080/database.html | Xem dữ liệu bảng `users` & `user_identities` (yêu cầu Bearer JWT) |
| **Tài Liệu Kỹ Thuật** | http://localhost:8080/docs.html | Đặc tả luồng OAuth 2.0, Stateless JWT (HMAC-SHA384), Token Blacklist |

---

## 🧪 Kiểm Thử Tự Động & Postman

### 1. Chạy Unit/Integration Tests (JUnit 5)
```bash
./mvnw test
```

### 2. Kiểm thử API với Postman / Newman
Import file **`soa-auth-collection.json`** (gồm **10 requests** chia thành **4 giai đoạn**):
1. **Giai đoạn 1 — Public APIs:** Kiểm tra cấu hình Google OAuth (`01`), lấy URL đăng nhập (`02`), kiểm chứng chặn truy cập chưa xác thực (`03`).
2. **Giai đoạn 2 — Đồng bộ phiên:** Đồng bộ phiên đăng nhập từ Web sang Postman (`04`).
3. **Giai đoạn 3 — Private APIs:** Xem hồ sơ cá nhân (`05`), xem danh sách liên kết Google (`06`), xem dữ liệu DB (`07`), gia hạn token qua Refresh Token Rotation (`08`).
4. **Giai đoạn 4 — Thu hồi quyền:** Đăng xuất đưa token vào Blacklist (`09`), gửi lại token vừa thu hồi để xác nhận bị chặn ngay lập tức (`10`).

Hoặc chạy tự động qua Newman CLI khi server đang chạy ở cổng `8080`:
```bash
newman run soa-auth-collection.json
```

---

## 🏛️ Điểm Nhấn Kiến Trúc SOA

1. **Stateless JWT (RFC 7519, HMAC-SHA384):** Máy chủ cấu hình `SessionCreationPolicy.STATELESS`; Access Token chứa `sub`, `role`, `accountType`, `jti`, `iat`, `exp`.
2. **Domain-Based Classification:** Tự động phân loại `STUDENT` cho email học thuật (`*.edu.vn`, `*.edu`, `@tdtu.edu.vn`) và `PERSONAL` cho email cá nhân trong `AuthService`.
3. **Instant Revocation via Bounded TTL Blacklist:** `TokenBlacklistService` lưu token thu hồi và mốc logout của người dùng để chặn replay token ngay tại `JwtAuthenticationFilter` (`403 Forbidden`).
4. **Multi-Identity & Orphan Account Prevention:** Tách bảng `users` và `user_identities` (1-N theo Google `sub`), chặn hủy liên kết Google (`400 Bad Request`) khi người dùng chưa thiết lập mật khẩu dự phòng.

---

## 📁 Cấu Trúc Kho Mã Nguồn

```text
soa-auth-system/
├── 1_SLIDE_THUYET_TRINH_SEMINAR.pdf    # Slide thuyết trình chính thức (16:9)
├── README.md                           # Tài liệu giới thiệu & hướng dẫn chạy
├── pom.xml                             # Cấu hình Maven (Spring Boot 4.1.1, Java 21, JJWT 0.12.6)
├── mvnw / mvnw.cmd / .mvn/             # Maven Wrapper
├── docker-compose.yml                  # Container Microsoft SQL Server 2022
├── .env.example                        # Mẫu biến môi trường Google OAuth 2.0
├── soa-auth-collection.json            # Bộ kiểm thử API Postman / Newman (10 requests)
└── src/
    ├── main/java/com/soa/auth/
    │   ├── SoaAuthSystemApplication.java
    │   ├── config/                     # SecurityConfig, DataInitializer, GlobalExceptionHandler
    │   ├── controller/                 # AuthController, UserController, DatabaseViewerController
    │   ├── dto/                        # ApiResponse, AuthResponse, DTOs
    │   ├── entity/                     # User, UserIdentity
    │   ├── repository/                 # UserRepository, UserIdentityRepository
    │   ├── security/                   # JwtTokenProvider, JwtAuthenticationFilter, TokenBlacklistService
    │   └── service/                    # AuthService, GoogleOAuthService, UserService
    ├── main/resources/
    │   ├── application.yml             # Cấu hình SQL Server
    │   ├── application-h2.yml          # Cấu hình H2 In-Memory
    │   └── static/                     # index.html, database.html, docs.html
    └── test/                           # JUnit 5 & SpringBootTest
```
