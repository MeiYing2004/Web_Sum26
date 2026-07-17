FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig*.json ./
COPY packages ./packages
COPY services/auth-service ./services/auth-service
RUN npm install
RUN npm run build -w @bus/shared
RUN cd services/auth-service && npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/services/auth-service/dist ./services/auth-service/dist
COPY --from=builder /app/services/auth-service/package.json ./services/auth-service/
COPY --from=builder /app/services/auth-service/prisma ./services/auth-service/prisma
ENV NODE_PATH=/app/node_modules
CMD ["sh", "-c", "cd /app/services/auth-service && npx prisma db push && node dist/index.js"]