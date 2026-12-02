# Bài làm DevOps – ShopLite

Họ tên: Nguyễn Lê Vũ
Mã sinh viên: N24DTCN094
Lớp: HCM-H24-CNTT1
Repository: https://github.com/Coder-LVUX/HCM-KS24-CNTT1-DevOps_DangGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `db` không khởi động (`docker compose -f junior/docker-compose.yml logs db` báo thiếu mật khẩu superuser) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` nhưng `junior/.env.example` đặt là `DB_PASSWORD` | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` | `docker compose -f junior/docker-compose.yml ps` thấy `db` healthy |
| 2 | `app` lỗi kết nối DB (`logs app`: `UnknownHostException: postgres`) | `DB_HOST` đặt là `postgres`, sai tên service `db` | Đổi `DB_HOST: db` và thêm `depends_on: db: condition: service_healthy` | `curl -s http://localhost:8080/actuator/health` có `db` `UP` |
| 3 | `proxy` crash (`logs proxy`: `"server" directive is not allowed here in /etc/nginx/nginx.conf`) | Mount `default.conf` vào `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf` | Đổi volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` thấy `proxy` Up |
| 4 | Gọi qua proxy lỗi 502 / `host not found in upstream "shop-app"` (`logs proxy`) | `junior/nginx/default.conf` dùng `proxy_pass http://shop-app:8080` sai tên service `app` | Đổi thành `proxy_pass http://app:8080;` | `curl -i http://localhost:8080/api/products` trả HTTP 200 |

### Pipeline phát hành (release.yml): lỗi đã sửa
- Trigger `on.push.branches: ['release-*']` → đổi thành `on.push.tags: ['release-*']` để chạy khi push tag.
- Thiếu quyền ghi package → thêm `permissions: contents: read, packages: write`.
- `java-version: '11'` → đổi sang `'17'`; chạy `./gradlew` trong `working-directory: app` kèm `sed -i 's/\r$//' gradlew && chmod +x gradlew`.
- `context: .` → đổi thành `context: ./app`; ép `repository_owner` về chữ thường (`coder-lvux`) vì GHCR yêu cầu tên image chữ thường.
- Tách job `test` trước `image` (`needs: test`), thêm tag `latest` và truyền `APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Hỏi cách chẩn đoán lỗi `junior/docker-compose.yml` và `default.conf` | Chỉ ra 4 lỗi sai biến môi trường, sai `DB_HOST`, sai đường dẫn mount nginx và sai upstream `shop-app` | Giữ các điểm sửa lỗi và bổ sung `healthcheck` dùng `wget` (do JRE Alpine không có `curl`) |
| 2 | Hỏi cách sửa `.github/workflows/release.yml` để push lên GHCR và gắn version | Đề xuất sửa trigger `tags`, thêm `permissions`, đổi Java 17, `context: ./app`, ép lowercase owner và truyền `ARG APP_VERSION` | Giữ toàn bộ vì đúng chuẩn GHCR và đáp ứng cả tiêu chí nâng cao |
