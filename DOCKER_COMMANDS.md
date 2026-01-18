# Các lệnh Docker hữu ích cho iTrustLog Container

## 1. Kiểm tra trạng thái containers

```bash
# Xem tất cả containers (đang chạy và đã dừng)
docker compose ps -a

# Xem chỉ containers đang chạy
docker compose ps

# Xem thông tin chi tiết containers
docker ps -a
```

## 2. Xem logs

```bash
# Xem logs của tất cả services
docker compose logs -f

# Xem logs của service cụ thể
docker compose logs -f api
docker compose logs -f fe

# Xem logs 100 dòng cuối
docker compose logs --tail=100 api

# Xem logs từ thời điểm cụ thể
docker compose logs --since 10m api
```

## 3. Quản lý containers

```bash
# Khởi động tất cả services
docker compose up -d

# Khởi động service cụ thể
docker compose up -d api
docker compose up -d fe

# Dừng tất cả services
docker compose stop

# Dừng service cụ thể
docker compose stop api

# Dừng và xóa containers
docker compose down

# Dừng, xóa containers và volumes
docker compose down -v

# Restart service
docker compose restart api
docker compose restart fe
```

## 4. Build images

```bash
# Build tất cả images
docker compose build

# Build lại từ đầu (không dùng cache)
docker compose build --no-cache

# Build service cụ thể
docker compose build api
docker compose build fe

# Build và chạy luôn
docker compose up -d --build
```

## 5. Vào trong container để debug

```bash
# Vào container API
docker compose exec api sh

# Vào container FE
docker compose exec fe sh

# Hoặc dùng bash (nếu có)
docker compose exec api bash

# Chạy lệnh trong container mà không vào shell
docker compose exec api ls -la
docker compose exec api cat package.json
```

## 6. Kiểm tra kết nối database

```bash
# Test kết nối database từ Docker container
docker run --rm postgres:15-alpine sh -c "PGPASSWORD=123456 psql -h host.docker.internal -p 5432 -U postgres -d itrustlog_container -c 'SELECT version();'"

# Test kết nối và xem databases
docker run --rm postgres:15-alpine sh -c "PGPASSWORD=123456 psql -h host.docker.internal -p 5432 -U postgres -d postgres -c '\l'"

# Test kết nối và xem tables trong database
docker run --rm postgres:15-alpine sh -c "PGPASSWORD=123456 psql -h host.docker.internal -p 5432 -U postgres -d itrustlog_container -c '\dt'"
```

## 7. Kiểm tra images

```bash
# Xem tất cả images
docker images

# Xem images của project
docker images | Select-String "trustlog"

# Xóa image không dùng
docker image prune

# Xóa image cụ thể
docker rmi project_trustlog_container-api:latest
```

## 8. Kiểm tra networks

```bash
# Xem tất cả networks
docker network ls

# Xem chi tiết network
docker network inspect project_trustlog_container_itrustlog_network

# Kiểm tra containers trong network
docker network inspect project_trustlog_container_itrustlog_network | Select-String "Containers"
```

## 9. Kiểm tra volumes

```bash
# Xem tất cả volumes
docker volume ls

# Xem chi tiết volume
docker volume inspect project_trustlog_container_postgres_data

# Xóa volume (cẩn thận - sẽ mất dữ liệu)
docker volume rm project_trustlog_container_postgres_data
```

## 10. Kiểm tra resource usage

```bash
# Xem CPU, Memory usage của containers
docker stats

# Xem resource usage của container cụ thể
docker stats itrustlog_api
docker stats itrustlog_fe

# Xem thông tin container
docker inspect itrustlog_api

# Xem thông tin chi tiết về network, volumes
docker compose config
```

## 11. Xử lý lỗi

```bash
# Xem logs khi container lỗi
docker compose logs api | Select-String -Pattern "error" -Context 5

# Xem events của Docker
docker events

# Restart Docker service (nếu cần)
# Trong PowerShell với quyền Admin:
Restart-Service docker
```

## 12. Cleanup (dọn dẹp)

```bash
# Xóa tất cả containers đã dừng
docker container prune

# Xóa tất cả images không dùng
docker image prune -a

# Xóa tất cả (containers, images, networks, volumes) - CẨN THẬN!
docker system prune -a --volumes

# Chỉ xóa containers và networks không dùng
docker system prune
```

## 13. Kiểm tra port

```bash
# Xem ports đang được sử dụng
netstat -ano | Select-String "3000"
netstat -ano | Select-String "8000"
netstat -ano | Select-String "5432"

# Hoặc dùng
Get-NetTCPConnection -LocalPort 3000,8000,5432 -ErrorAction SilentlyContinue
```

## 14. Test API/FE (khi đã có code)

```bash
# Test API endpoint (khi đã chạy)
curl http://localhost:8000

# Test FE (khi đã chạy)
curl http://localhost:3000

# Hoặc mở browser:
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
```

## 15. Backup và restore

```bash
# Backup database (từ host machine, không phải Docker)
pg_dump -h localhost -p 5432 -U postgres -d itrustlog_container > backup.sql

# Restore database
psql -h localhost -p 5432 -U postgres -d itrustlog_container < backup.sql
```

## Lưu ý:

- Tất cả lệnh trên dùng `docker compose` (Docker Compose v2)
- Nếu dùng Docker Compose v1, thay `docker compose` thành `docker-compose`
- Trên Windows PowerShell, có thể cần thay `grep` thành `Select-String`
- File `.env` cần có trong thư mục project để Docker Compose đọc biến môi trường

