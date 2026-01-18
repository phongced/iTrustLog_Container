# Cách tắt Docker Containers

## 1. Tắt tất cả containers (Khuyến nghị)

```bash
# Dừng tất cả services nhưng giữ lại containers
docker compose stop

# Hoặc dùng
docker compose down
```

**Khác biệt:**
- `docker compose stop` → Chỉ dừng containers, giữ lại containers (có thể start lại nhanh)
- `docker compose down` → Dừng và XÓA containers (phải tạo lại khi start)

## 2. Tắt service cụ thể

```bash
# Tắt chỉ API
docker compose stop api

# Tắt chỉ FE
docker compose stop fe

# Tắt nhiều services
docker compose stop api fe
```

## 3. Tắt và xóa containers

```bash
# Dừng và xóa containers (nhưng giữ volumes và networks)
docker compose down

# Dừng, xóa containers VÀ volumes (CẨN THẬN - mất dữ liệu!)
docker compose down -v

# Dừng, xóa containers, volumes VÀ images
docker compose down -v --rmi all
```

## 4. Tắt bằng tên container

```bash
# Tắt container cụ thể
docker stop itrustlog_api
docker stop itrustlog_fe

# Tắt nhiều containers
docker stop itrustlog_api itrustlog_fe
```

## 5. Force stop (Bắt buộc dừng)

```bash
# Dừng ngay lập tức (không đợi graceful shutdown)
docker compose kill

# Hoặc kill container cụ thể
docker kill itrustlog_api
```

## 6. Tắt Docker Desktop hoàn toàn

### Cách 1: Từ Docker Desktop UI
- Click vào icon Docker Desktop trên system tray
- Chọn "Quit Docker Desktop"

### Cách 2: Từ Command Line
```powershell
# Tắt Docker Desktop
Stop-Process -Name "Docker Desktop" -Force

# Hoặc dùng Task Manager
taskkill /F /IM "Docker Desktop.exe"
```

## 7. Các lệnh hữu ích khác

```bash
# Restart containers (tắt và bật lại)
docker compose restart

# Restart service cụ thể
docker compose restart api

# Pause containers (tạm dừng, không giải phóng resources)
docker compose pause

# Unpause containers
docker compose unpause
```

## 8. Kiểm tra sau khi tắt

```bash
# Kiểm tra containers đã tắt chưa
docker compose ps

# Kiểm tra tất cả containers (kể cả đã dừng)
docker compose ps -a

# Kiểm tra ports đã giải phóng chưa
netstat -ano | Select-String "3000|8000"
```

## So sánh các lệnh tắt

| Lệnh | Hành động | Containers | Volumes | Networks | Images |
|------|-----------|------------|---------|----------|--------|
| `docker compose stop` | Dừng containers | ✅ Giữ lại | ✅ Giữ lại | ✅ Giữ lại | ✅ Giữ lại |
| `docker compose down` | Dừng + Xóa containers | ❌ Xóa | ✅ Giữ lại | ❌ Xóa | ✅ Giữ lại |
| `docker compose down -v` | Dừng + Xóa tất cả | ❌ Xóa | ❌ Xóa | ❌ Xóa | ✅ Giữ lại |
| `docker compose kill` | Force stop | ✅ Giữ lại | ✅ Giữ lại | ✅ Giữ lại | ✅ Giữ lại |

## Khi nào dùng lệnh nào?

### Development hàng ngày:
```bash
# Khi xong việc, tắt containers
docker compose stop

# Khi bắt đầu làm việc lại
docker compose up -d
```

### Cleanup hoàn toàn:
```bash
# Khi muốn xóa sạch mọi thứ
docker compose down -v

# Sau đó build lại từ đầu
docker compose up -d --build
```

### Emergency (Containers bị đơ):
```bash
# Force stop ngay
docker compose kill

# Sau đó restart
docker compose restart
```

## Lệnh nhanh nhất

### Tắt tất cả:
```bash
docker compose stop
```

### Tắt và xóa:
```bash
docker compose down
```

## Checklist sau khi tắt

```bash
# ✅ Kiểm tra containers đã tắt
docker compose ps

# ✅ Kiểm tra ports đã giải phóng
Get-NetTCPConnection -LocalPort 3000,8000 -ErrorAction SilentlyContinue

# ✅ Kiểm tra Docker Engine vẫn chạy (nếu muốn)
docker version
```

