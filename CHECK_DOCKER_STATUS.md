# Cách kiểm tra Docker đang chạy hay chưa

## 1. Kiểm tra containers đang chạy (Nhanh nhất)

```bash
# Xem tất cả containers (đang chạy và đã dừng)
docker compose ps

# Xem chi tiết hơn
docker compose ps -a

# Hoặc dùng lệnh Docker thuần
docker ps
docker ps -a
```

**Kết quả:**
- Nếu có containers → Sẽ hiển thị bảng với STATUS (Running, Exited, etc.)
- Nếu không có → Hiển thị "NAME IMAGE COMMAND SERVICE CREATED STATUS PORTS" (trống)

## 2. Kiểm tra trong Docker Desktop

Mở **Docker Desktop**:
- Tab **"Containers"** → Xem có containers nào đang chạy không
- Nếu có → Thấy containers với status "Running"
- Nếu không → Thấy message "Your running containers show up here"

## 3. Kiểm tra service cụ thể

```bash
# Kiểm tra API container
docker compose ps api

# Kiểm tra FE container  
docker compose ps fe

# Kiểm tra bằng tên container
docker ps | Select-String "itrustlog_api"
docker ps | Select-String "itrustlog_fe"
```

## 4. Kiểm tra Docker Engine

```bash
# Kiểm tra Docker daemon đang chạy
docker info

# Hoặc test đơn giản
docker version
```

**Nếu lỗi:** `Cannot connect to the Docker daemon` → Docker Desktop chưa chạy

## 5. Kiểm tra ports đang được sử dụng

```bash
# Kiểm tra port 8000 (API)
netstat -ano | Select-String "8000"

# Kiểm tra port 3000 (FE)
netstat -ano | Select-String "3000"

# Hoặc dùng PowerShell
Get-NetTCPConnection -LocalPort 3000,8000 -ErrorAction SilentlyContinue
```

**Nếu có kết quả:** Port đang được dùng → Containers có thể đang chạy

## 6. Kiểm tra logs (nếu đang chạy)

```bash
# Xem logs - nếu có logs → Container đang chạy
docker compose logs api --tail=10

# Nếu không có logs hoặc lỗi → Container chưa chạy
```

## 7. Kiểm tra bằng script PowerShell (Tự động)

Tạo file `check-docker.ps1`:

```powershell
Write-Host "=== Kiểm tra Docker Status ===" -ForegroundColor Cyan

# Check Docker Engine
Write-Host "`n1. Docker Engine:" -ForegroundColor Yellow
try {
    docker version | Select-Object -First 2
    Write-Host "   ✓ Docker đang chạy" -ForegroundColor Green
} catch {
    Write-Host "   ✗ Docker chưa chạy - Mở Docker Desktop" -ForegroundColor Red
    exit
}

# Check Containers
Write-Host "`n2. Containers:" -ForegroundColor Yellow
$containers = docker compose ps --format json 2>$null | ConvertFrom-Json
if ($containers) {
    foreach ($container in $containers) {
        $status = $container.State
        $name = $container.Service
        $color = if ($status -eq "running") { "Green" } else { "Red" }
        Write-Host "   $name : $status" -ForegroundColor $color
    }
} else {
    Write-Host "   Không có containers nào" -ForegroundColor Gray
}

# Check Ports
Write-Host "`n3. Ports đang sử dụng:" -ForegroundColor Yellow
$port8000 = Get-NetTCPConnection -LocalPort 8000 -ErrorAction SilentlyContinue
$port3000 = Get-NetTCPConnection -LocalPort 3000 -ErrorAction SilentlyContinue

if ($port8000) { Write-Host "   Port 8000 (API): Đang dùng" -ForegroundColor Green }
else { Write-Host "   Port 8000 (API): Chưa dùng" -ForegroundColor Gray }

if ($port3000) { Write-Host "   Port 3000 (FE): Đang dùng" -ForegroundColor Green }
else { Write-Host "   Port 3000 (FE): Chưa dùng" -ForegroundColor Gray }

Write-Host "`n=== Kết thúc ===" -ForegroundColor Cyan
```

## 8. Lệnh nhanh nhất (Một dòng)

```bash
# Kiểm tra tất cả trong một lệnh
docker compose ps && echo "---" && docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

## 9. Phân biệt các trạng thái

| Trạng thái | Ý nghĩa | Cần làm gì |
|------------|---------|------------|
| **Running** | Container đang chạy | ✓ OK, có thể sử dụng |
| **Exited** | Container đã dừng | Chạy: `docker compose up -d` |
| **Restarting** | Đang restart (có thể lỗi) | Xem logs: `docker compose logs api` |
| **Created** | Đã tạo nhưng chưa start | Start: `docker compose up -d` |
| **Removed** | Đã xóa | Tạo lại: `docker compose up -d` |

## 10. Lệnh hữu ích để xem status real-time

```bash
# Xem status liên tục (refresh mỗi 2 giây)
while ($true) { Clear-Host; docker compose ps; Start-Sleep 2 }
```

## Checklist nhanh

```bash
# ✅ Checklist kiểm tra Docker
echo "1. Docker Engine:" && docker version >$null 2>&1 && echo "   ✓ Chạy" || echo "   ✗ Chưa chạy"
echo "2. Containers:" && docker compose ps --format "{{.Service}}: {{.State}}" | ForEach-Object { "   $_" }
echo "3. Ports:" && (Get-NetTCPConnection -LocalPort 3000,8000 -ErrorAction SilentlyContinue | Measure-Object).Count && echo "   Có ports đang dùng" || echo "   Không có ports"
```

