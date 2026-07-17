FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig*.json ./
COPY packages ./packages
COPY services/booking-service ./services/booking-service
RUN npm install
RUN npm run build -w @bus/shared
RUN cd services/booking-service && npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/services/booking-service/dist ./services/booking-service/dist
COPY --from=builder /app/services/booking-service/package.json ./services/booking-service/
COPY --from=builder /app/services/booking-service/prisma ./services/booking-service/prisma
ENV NODE_PATH=/app/node_modules
CMD ["sh", "-c", "cd /app/services/booking-service && npx prisma db push && node dist/index.js"]