# Bài làm DevOps – ShopLite

Họ tên: Đỗ Trí Công
Mã sinh viên: B24DTCN194
Lớp:CNTT2
Repository:https://github.com/DoTriCong/-HN-KS24-CNTT2_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [X] 4.1.1 Git  - [X] 4.1.2 Nginx  - [X] 4.1.3 PostgreSQL
- [X] 4.2.1 Dockerfile  - [X] 4.2.2 docker-compose  - [X] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | docker compose up báo lỗi: depends_on: - api nhưng service tên là shop (junior/docker-compose.yml:35) | Tên service sai: web depends_on "api" không tồn tại, phải là "shop" | Đổi depends_on: - shop | docker compose -f junior/docker-compose.yml config |
| 2 | docker compose up báo lỗi: DB_NAME: shoplite nhưng POSTGRES_DB: shop (không khớp) | shop cố kết nối DB "shoplite" nhưng PostgreSQL tạo DB "shop" | Đổi DB_NAME: shop trong shop environment | docker compose -f junior/docker-compose.yml config |
| 3 | docker compose up báo lỗi OCI runtime: mount directory to file (nginx volume) | Volume mount sai: ./nginx:/etc/nginx/conf.d/default.conf (gắn thư mục vào file) | Đổi thành ./nginx/default.conf:/etc/nginx/conf.d/default.conf | docker compose -f junior/docker-compose.yml up -d |
| 4 | Build lỗi: ./gradlew: not found (app/Dockerfile:12) | gradlew không có quyền execute trên Linux (Windows line endings) | Đổi thành gradle bootJar (dùng gradle có sẵn trong image) | docker compose -f junior/docker-compose.yml build shop |
| 5 | healthcheck shop luôn "health: starting" | Dockerfile healthcheck dùng port 8080 nhưng shop chạy port 9090 (SERVER_PORT) | Đổi EXPOSE 9090 và healthcheck URL port 9090 | docker compose -f junior/docker-compose.yml ps |
| 6 | Không có healthcheck cho db và shop, shop không đợi db ready | Thiếu healthcheck và depends_on condition | Thêm healthcheck cho db, depends_on: condition: service_healthy cho shop | docker compose -f junior/docker-compose.yml ps (xem healthy) |

### Pipeline phát hành (release.yml): lỗi đã sửa

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Pipeline không trigger khi push tag phat-hahn-* (release.yml:3-5) | Trigger sai: on: release: types: [published] thay vì push tags | Đổi thành on: push: tags: ['phat-hahn-*'] | git tag phat-hahn-1 && git push origin phat-hahn-1 |
| 2 | Pipeline build thành công nhưng không push image lên GHCR (release.yml:35) | push: false trong docker/build-push-action | Đổi push: true | Xem GitHub Actions log |
| 3 | Pipeline lỗi permission denied khi push lên GHCR | permissions chỉ có contents: read, thiếu packages: write | Thêm permissions: packages: write | Xem GitHub Actions log |

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán lỗi docker compose up không lên trong junior/ | AI đọc các file junior/docker-compose.yml, junior/nginx/default.conf, app/Dockerfile và tìm 6 lỗi: service name sai, DB_NAME mismatch, nginx volume mount sai, gradlew not found, healthcheck port sai, thiếu healthcheck | Giữ tất cả - AI chẩn đoán đúng nguyên nhân gốc rễ và đưa ra giải pháp phù hợp |
| 2 | Sửa release.yml để trigger khi push tag phat-hahn-* và push image lên GHCR | AI đổi trigger từ release:published sang push:tags, đổi push: false thành true, thêm permissions: packages: write | Giữ tất cả - giải pháp đúng theo GitHub Actions và GHCR best practices |
| 3 | Thêm healthcheck cho db và shop, shop chỉ khởi động khi db healthy | AI thêm healthcheck với pg_isready cho db, depends_on condition: service_healthy cho shop, thêm restart policies và memory limit | Giữ tất cả - tuân thủ yêu cầu bài tập và best practices Docker Compose |
