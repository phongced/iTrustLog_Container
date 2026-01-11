# Dockerfile cho Backend API
# Nếu bạn dùng Node.js
FROM node:18-alpine

# Enable corepack để sử dụng yarn
RUN corepack enable && corepack prepare yarn@stable --activate

WORKDIR /app

# Copy package files và yarn.lock
COPY package.json yarn.lock* ./

# Install dependencies
RUN yarn install --frozen-lockfile

# Copy source code
COPY . .

# Expose port
EXPOSE 8000

# Start application
CMD ["yarn", "start"]

# ============================================
# Nếu bạn dùng Python (FastAPI/Django)
# Uncomment phần dưới và comment phần trên
# ============================================
# FROM python:3.11-slim
# 
# WORKDIR /app
# 
# # Install dependencies
# COPY requirements.txt .
# RUN pip install --no-cache-dir -r requirements.txt
# 
# # Copy source code
# COPY . .
# 
# # Expose port
# EXPOSE 8000
# 
# # Start application
# CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

