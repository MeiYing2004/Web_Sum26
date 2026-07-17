FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json tsconfig*.json ./
COPY packages ./packages
COPY apps/web ./apps/web
RUN rm -rf apps/web/.next
RUN npm install

ENV NEXT_PUBLIC_GRAPHQL_URL=http://localhost:4001/graphql
ENV NEXT_PUBLIC_WS_URL=ws://localhost:4001/graphql
ENV NEXT_PUBLIC_API_PORT=4001

RUN npm run build -w @bus/shared
RUN npm run build -w @bus/web

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/apps/web/.next/standalone ./
COPY --from=builder /app/apps/web/.next/static ./apps/web/.next/static
COPY --from=builder /app/apps/web/public ./apps/web/public
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
CMD ["node", "apps/web/server.js"]