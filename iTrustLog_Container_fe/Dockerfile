# Dockerfile cho Frontend
# Nếu bạn dùng React (Create React App hoặc Vite)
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
EXPOSE 3000

# Start development server (thay đổi tùy theo setup của bạn)
CMD ["yarn", "start"]

# ============================================
# Nếu bạn dùng Next.js, uncomment phần dưới:
# ============================================
# FROM node:18-alpine AS base
# 
# # Enable corepack để sử dụng yarn
# RUN corepack enable && corepack prepare yarn@stable --activate
# 
# # Install dependencies only when needed
# FROM base AS deps
# RUN apk add --no-cache libc6-compat
# WORKDIR /app
# COPY package.json yarn.lock* ./
# RUN yarn install --frozen-lockfile
# 
# # Rebuild the source code only when needed
# FROM base AS builder
# WORKDIR /app
# COPY --from=deps /app/node_modules ./node_modules
# COPY . .
# RUN yarn build
# 
# # Production image, copy all the files and run next
# FROM base AS runner
# WORKDIR /app
# ENV NODE_ENV production
# RUN addgroup --system --gid 1001 nodejs
# RUN adduser --system --uid 1001 nextjs
# 
# COPY --from=builder /app/public ./public
# COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
# COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
# 
# USER nextjs
# EXPOSE 3000
# ENV PORT 3000
# CMD ["node", "server.js"]

