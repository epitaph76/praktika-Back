FROM node:22-alpine
WORKDIR /app

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci --no-audit --no-fund

COPY . .
ENV PUBLIC_URL=/kittygram
RUN npm run build

FROM alpine:3.22
COPY --from=0 /app/build /app/build
CMD ["cp", "-r", "/app/build/.", "/static/"]
