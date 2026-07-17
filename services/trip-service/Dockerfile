FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig*.json ./
COPY packages ./packages
COPY services/trip-service ./services/trip-service

RUN npm install
RUN npm run build -w @bus/shared

# Tạo Prisma Client nội bộ và biên dịch TypeScript
RUN cd services/trip-service && npx prisma generate && npx tsc

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/services/trip-service/dist ./services/trip-service/dist
COPY --from=builder /app/services/trip-service/package.json ./services/trip-service/
COPY --from=builder /app/services/trip-service/prisma ./services/trip-service/prisma

# VÁ LỖI SONG SONG: Sao chép client vào cả đầu src (để seed/push) và đầu dist (để chạy runtime)
COPY --from=builder /app/services/trip-service/src/generated /app/services/trip-service/src/generated
COPY --from=builder /app/services/trip-service/src/generated /app/services/trip-service/dist/generated

ENV NODE_PATH=/app/node_modules
CMD ["sh", "-c", "cd /app/services/trip-service && npx prisma db push && node dist/index.js"]