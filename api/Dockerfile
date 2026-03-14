FROM node:20-alpine AS builder

WORKDIR /build

COPY package*.json ./
RUN npm ci

COPY . .

FROM node:20-alpine

WORKDIR /app

COPY --from=builder /build/node_modules ./node_modules
COPY server.js package.json ./

EXPOSE 3000

CMD ["node", "server.js"]