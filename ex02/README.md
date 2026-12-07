# Ex02 - Khởi tạo Dịch vụ Quản lý Tài khoản (Account Service)

`banking-app` ở Ex01 được chuyển thành dịch vụ thật [account-service/](account-service/) (Spring Boot 4.2, Gradle, Java 17). Trong [docker-compose.yml](docker-compose.yml), service `banking-app` đổi tên thành `account-service` và vẫn dùng `core-db` (PostgreSQL, `banking_db`) đã định nghĩa ở Ex01.

## API

| Method | Path | Mô tả | Mã trả về |
|---|---|---|---|
| `POST` | `/api/v1/accounts` | Tạo tài khoản. Body `{"accountNumber", "ownerName", "initialBalance"}` | `201`; `400` dữ liệu sai; `409` số tài khoản đã tồn tại |
| `GET` | `/api/v1/accounts/{accountNumber}` | Truy vấn một tài khoản | `200`; `404` không tồn tại |
| `GET` | `/api/v1/accounts` | Danh sách tài khoản | `200` |
| `POST` | `/api/v1/accounts/{accountNumber}/balance` | Cộng/trừ số dư, body `{"amount"}` (âm là trừ). Dùng cho chuyển tiền ở Ex04 | `200`; `404`; `409` không đủ số dư |

Validation (`spring-boot-starter-validation`): `accountNumber` gồm 6-20 chữ số, `ownerName` không rỗng, `initialBalance >= 0`.

Thay đổi số dư dùng khóa dòng `SELECT ... FOR UPDATE` (`@Lock(PESSIMISTIC_WRITE)`) trong một transaction, nên hai yêu cầu đồng thời trên cùng tài khoản không ghi đè lên nhau và số dư không bao giờ âm.

## Lưu trữ

Entity [Account](account-service/src/main/java/com/banking/account/Account.java) ánh xạ vào bảng `accounts` trong `banking_db`. Bảng do Hibernate tạo (`spring.jpa.hibernate.ddl-auto: update`).

| Cột | Kiểu |
|---|---|
| `id` | `bigint` identity, khóa chính |
| `account_number` | `varchar(20)`, unique |
| `owner_name` | `varchar(255)` |
| `balance` | `numeric(19,2)` |
| `created_at` | `timestamp with time zone` |

```mermaid
flowchart LR
  P["Postman / Newman"] -- "localhost:8080/api/v1/accounts" --> A
  subgraph net["network banking_default"]
    A["account-service :8080"] -- "core-db:5432" --> D[("core-db<br/>banking_db.accounts")]
  end
  classDef g fill:#f1f5f9,stroke:#475569,color:#0f172a
  class P,A,D g
  style net fill:#e2e8f0,stroke:#475569,color:#0f172a
```

## Chạy

```bash
docker compose up -d --build
```

Collection Postman: [banking.postman_collection.json](banking.postman_collection.json) (biến `baseUrl = http://localhost:8080`). Import vào Postman, hoặc chạy bằng Newman (Postman CLI):

```bash
docker run --rm --network host -v "$PWD":/etc/newman postman/newman:alpine run banking.postman_collection.json
```

## Kết quả

Chạy trong container Ubuntu 24.04 (Docker 29). Log: [run-output.txt](run-output.txt).

Tạo và truy vấn tài khoản (collection Postman chạy bằng Newman; mỗi request có test kiểm tra mã HTTP và in body response):

![postman_create_account](postman_create_account.png)

Tạo 2 tài khoản trả `201 Created`, GET trả `200 OK` với đúng dữ liệu; 4/4 assertion đạt.

Truy vấn trực tiếp database bằng `psql` trong container `core-db` (thay cho DBeaver):

![db_accounts](db_accounts.png)

Bảng `accounts` có đúng 2 bản ghi vừa tạo qua API.
