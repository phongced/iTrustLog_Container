# Workflow Development với Docker cho iTrustLog Container

## Quy trình làm việc hàng ngày

### 1. Development (Phát triển code)

#### Bước 1: Viết code trong local
```bash
# Code trong các folder:
# - iTrustLog_Container_api/ (Backend)
# - iTrustLog_Container_fe/ (Frontend)
```

#### Bước 2: Chạy containers để test
```bash
# Khởi động containers (lần đầu hoặc sau khi thay đổi dependencies)
docker compose up -d

# Hoặc chạy và xem logs real-time
docker compose up
```

**Lưu ý quan trọng:**
- Code của bạn được **mount trực tiếp** vào container (nhờ volumes trong docker-compose.yml)
- Khi bạn sửa code → Container tự động nhận thay đổi (hot reload)
- **KHÔNG CẦN rebuild images** mỗi lần sửa code
- Chỉ cần rebuild khi:
  - Thay đổi `package.json` (thêm dependencies mới)
  - Thay đổi `Dockerfile`
  - Thay đổi `docker-compose.yml`

#### Bước 3: Test code trong container
```bash
# Xem logs để kiểm tra
docker compose logs -f api
docker compose logs -f fe

# Vào container để debug
docker compose exec api sh
docker compose exec fe sh
```

### 2. Commit lên Git

#### Bước 1: Kiểm tra thay đổi
```bash
git status
git diff
```

#### Bước 2: Add và commit
```bash
git add .
git commit -m "Mô tả thay đổi"
```

#### Bước 3: Push lên GitHub
```bash
git push origin main
```

**Lưu ý:**
- File `.env` đã có trong `.gitignore` → không bị commit (bảo mật password)
- Chỉ commit code, không commit:
  - `.env` (chứa password)
  - `node_modules/` (tự động install)
  - `.next/`, `dist/`, `build/` (build artifacts)

### 3. Khi nào cần rebuild Docker images?

#### KHÔNG CẦN rebuild khi:
- ✅ Sửa code JavaScript/TypeScript
- ✅ Sửa code React components
- ✅ Sửa logic business
- ✅ Thêm file mới

→ Chỉ cần restart container hoặc đợi hot reload

#### CẦN rebuild khi:
- ❌ Thay đổi `package.json` (thêm/xóa dependencies)
- ❌ Thay đổi `Dockerfile`
- ❌ Thay đổi `docker-compose.yml`
- ❌ Thay đổi `.dockerignore`

```bash
# Rebuild và restart
docker compose up -d --build

# Hoặc rebuild service cụ thể
docker compose up -d --build api
docker compose up -d --build fe
```

## Workflow chi tiết theo tình huống

### Tình huống 1: Bắt đầu code mới

```bash
# 1. Viết code trong iTrustLog_Container_api/ hoặc iTrustLog_Container_fe/

# 2. Nếu thêm dependencies mới, cập nhật package.json
cd iTrustLog_Container_api
yarn add express  # ví dụ

# 3. Rebuild container vì đã thay đổi package.json
cd ..
docker compose up -d --build api

# 4. Code tiếp, không cần rebuild nữa
```

### Tình huống 2: Sửa code thường xuyên

```bash
# 1. Containers đang chạy
docker compose ps

# 2. Sửa code trong editor
# → Code tự động sync vào container (nhờ volumes)

# 3. Nếu có hot reload → tự động refresh
# Nếu không → restart service
docker compose restart api
docker compose restart fe

# 4. Xem logs để kiểm tra
docker compose logs -f api
```

### Tình huống 3: Commit và push code

```bash
# 1. Kiểm tra thay đổi
git status

# 2. Add files
git add iTrustLog_Container_api/
git add iTrustLog_Container_fe/

# 3. Commit
git commit -m "feat: thêm tính năng XYZ"

# 4. Push
git push origin main
```

### Tình huống 4: Pull code mới từ Git

```bash
# 1. Pull code từ GitHub
git pull origin main

# 2. Nếu có thay đổi package.json → install dependencies
cd iTrustLog_Container_api && yarn install && cd ..
cd iTrustLog_Container_fe && yarn install && cd ..

# 3. Rebuild containers nếu cần
docker compose up -d --build

# 4. Restart containers
docker compose restart
```

## Workflow Production (Deploy)

Khi deploy lên server, quy trình khác:

### 1. Build images trên server
```bash
# Pull code từ Git
git pull origin main

# Build images
docker compose build

# Start containers
docker compose up -d
```

### 2. Hoặc dùng CI/CD
- GitHub Actions tự động build và deploy
- Docker Hub để lưu images
- Server pull images từ registry

## Tóm tắt nhanh

### Development workflow:
```
1. Code → 2. docker compose up → 3. Test → 4. Commit → 5. Push
```

### Khi thay đổi dependencies:
```
1. yarn add package → 2. docker compose up -d --build → 3. Test
```

### Khi chỉ sửa code:
```
1. Sửa code → 2. (Hot reload tự động) hoặc docker compose restart
```

## Lệnh thường dùng nhất

```bash
# Khởi động tất cả
docker compose up -d

# Xem logs
docker compose logs -f api

# Restart service
docker compose restart api

# Rebuild khi thay đổi dependencies
docker compose up -d --build api

# Dừng tất cả
docker compose stop

# Xem status
docker compose ps
```

## Lưu ý quan trọng

1. **Volumes mount**: Code được mount trực tiếp → sửa code không cần rebuild
2. **Hot reload**: Nếu setup đúng, code tự động reload khi sửa
3. **Dependencies**: Chỉ cần rebuild khi thay đổi `package.json`
4. **Git**: Luôn commit code, không commit `.env` và `node_modules`
5. **Database**: Đã kết nối sẵn, không cần setup lại

