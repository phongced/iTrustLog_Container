# Hướng dẫn Setup Docker cho iTrustLog Container

## Cấu trúc dự án

```
Project_TrustLog_Container/
├── docker-compose.yml          # File orchestration chính
├── .env.example                # File mẫu biến môi trường
├── iTrustLog_Container_api/    # Backend API
│   ├── Dockerfile
│   └── .dockerignore
└── iTrustLog_Container_fe/     # Frontend
    ├── Dockerfile
    └── .dockerignore
```

## Yêu cầu

- Docker Desktop đã được cài đặt và đang chạy
- Docker Compose (thường đi kèm với Docker Desktop)

## Các bước setup

### 1. Kiểm tra Docker đã chạy chưa

Mở Docker Desktop và đảm bảo Docker Engine đang chạy.

### 2. Copy file .env (nếu cần)

```bash
cp .env.example .env
```

Sau đó chỉnh sửa file `.env` theo nhu cầu của bạn.

### 3. Build và chạy các container

```bash
# Build và start tất cả services
docker-compose up -d --build

# Hoặc chạy không detach để xem logs
docker-compose up --build
```

### 4. Kiểm tra các services đã chạy

```bash
# Xem status của các containers
docker-compose ps

# Xem logs
docker-compose logs -f

# Xem logs của service cụ thể
docker-compose logs -f api
docker-compose logs -f fe
docker-compose logs -f db
```

## Truy cập ứng dụng

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8000
- **Database**: localhost:5432
  - Database: itrustlog
  - User: itrustlog_user
  - Password: itrustlog_password

## Các lệnh hữu ích

### Dừng services
```bash
docker-compose stop
```

### Dừng và xóa containers
```bash
docker-compose down
```

### Xóa containers, volumes, networks
```bash
docker-compose down -v
```

### Rebuild một service cụ thể
```bash
docker-compose up -d --build api
docker-compose up -d --build fe
```

### Vào trong container để debug
```bash
# Vào container API
docker-compose exec api sh

# Vào container FE
docker-compose exec fe sh

# Vào database
docker-compose exec db psql -U itrustlog_user -d itrustlog
```

## Lưu ý quan trọng

### 1. Technology Stack

Dockerfile hiện tại được cấu hình cho **Node.js với Yarn**. Nếu bạn dùng:
- **Python**: Uncomment phần Python trong Dockerfile của API
- **Next.js**: Uncomment phần Next.js trong Dockerfile của FE (đã cấu hình Yarn)
- **Công nghệ khác**: Cần chỉnh sửa Dockerfile tương ứng

### 2. Package.json và Yarn

Bạn cần tạo file `package.json` và `yarn.lock` trong:
- `iTrustLog_Container_api/package.json` và `yarn.lock` cho backend
- `iTrustLog_Container_fe/package.json` và `yarn.lock` cho frontend

**Lưu ý**: Hệ thống sử dụng **Yarn** thay vì npm. Để tạo `yarn.lock`, chạy:
```bash
cd iTrustLog_Container_api && yarn install
cd ../iTrustLog_Container_fe && yarn install
```

### 3. Database

Database PostgreSQL sẽ tự động được tạo khi chạy `docker-compose up`. Dữ liệu sẽ được lưu trong volume `postgres_data`.

### 4. Hot Reload

Để enable hot reload trong development:
- Đảm bảo volumes đã được mount đúng (đã có trong docker-compose.yml)
- Sử dụng development server với watch mode

### 5. Environment Variables

Các biến môi trường có thể được set trong:
- File `.env` (cho docker-compose)
- Trong `docker-compose.yml` (environment section)
- Trong Dockerfile (ENV)

## Troubleshooting

### Port đã được sử dụng
Nếu port 3000, 8000, hoặc 5432 đã được sử dụng, bạn có thể:
1. Dừng service đang dùng port đó
2. Hoặc thay đổi port trong `docker-compose.yml`

### Container không start
```bash
# Xem logs chi tiết
docker-compose logs service_name

# Rebuild từ đầu
docker-compose down -v
docker-compose up -d --build
```

### Database connection error
- Đảm bảo service `db` đã healthy (check với `docker-compose ps`)
- Kiểm tra các biến môi trường DB_HOST, DB_USER, DB_PASSWORD trong service `api`

## Next Steps

1. Tạo code cho API và FE trong các folder tương ứng
2. Cập nhật Dockerfile theo technology stack bạn chọn
3. Cấu hình database schema và migrations
4. Setup CI/CD pipeline (tùy chọn)

