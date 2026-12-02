# Bài làm DevOps – ShopLite

Họ tên: Lê Hữu Nhật Hào
Mã sinh viên:
Lớp: K24-HCM-CNTT1
Repository: https://github.com/HaoLe-cyber/K24-HCM-CNTT1_Devops_DanhgGiaNangLuc_LeHuuNhatHao

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `db` không khởi động được hoặc cảnh báo biến `POSTGRES_PASSWORD` rỗng khi chạy `docker compose -f junior/docker-compose.yml up`, kiểm tra qua `docker compose -f junior/docker-compose.yml logs db` | Tệp `junior/.env.example` (và `junior/.env`) chỉ định nghĩa khóa `DB_PASSWORD`, nhưng `junior/docker-compose.yml` lại tham chiếu `${POSTGRES_PASSWORD}` | Sửa thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong dịch vụ `db` ở `junior/docker-compose.yml` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml logs db` |
| 2 | `app` báo lỗi `UnknownHostException: postgres` / không kết nối được PostgreSQL trong `docker compose -f junior/docker-compose.yml logs app` | `app` cấu hình `DB_HOST: postgres` trong khi tên dịch vụ PostgreSQL trong Compose là `db` | Sửa `DB_HOST: db` và bổ sung `DB_PORT: 5432` trong dịch vụ `app`, đưa cả 3 dịch vụ vào chung network `km-net` | `curl -s http://localhost:8080/actuator/health` trả `"status":"UP"` và `"db":{"status":"UP"}` |
| 3 | `proxy` thoát ngay với lỗi cấu hình Nginx (`"server" directive is not allowed here in /etc/nginx/nginx.conf:1`), xem ở `docker compose -f junior/docker-compose.yml logs proxy` | Mount `./nginx/default.conf` vào `/etc/nginx/nginx.conf` (tệp cấu hình gốc cần khối `events`/`http`), trong khi `default.conf` chỉ là khối `server { ... }` | Đổi đường dẫn mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` thấy `proxy` ở trạng thái `Up` |
| 4 | Gọi `http://localhost:8080/api/products` trả lỗi `502 Bad Gateway`, trong log `proxy` báo `host not found in upstream "shop-app:8080"` | `junior/nginx/default.conf` cấu hình `proxy_pass http://shop-app:8080;`, sai tên dịch vụ `app` trong Compose | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8080/api/products` trả `HTTP/1.1 200` |
| 5 | Lần đầu khởi động trên volume trống, `app` chạy trước khi Postgres kịp mở cổng nên lỗi kết nối và thoát/khởi động lại (xem `docker compose -f junior/docker-compose.yml logs app`); chưa có `healthcheck`, `restart`, giới hạn RAM | `depends_on` mặc định chỉ đợi container `db` tạo xong chứ chưa đợi Postgres sẵn sàng; thiếu `healthcheck` cho `db` và `app`, thiếu `restart: unless-stopped` và giới hạn bộ nhớ | Thêm `healthcheck` cho `db` (`pg_isready`) và `app` (`/actuator/health`), dùng `depends_on: db: { condition: service_healthy }` và `proxy` đợi `app: service_healthy`; thêm `restart: unless-stopped` cho cả 3 dịch vụ và `deploy.resources.limits.memory: 512m` cho `app` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, kiểm tra `docker compose -f junior/docker-compose.yml ps` thấy `db` và `app` đều `healthy`, `docker inspect --format '{{.RestartCount}}' shoplite-km-app-1` bằng `0` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger sự kiện**: `on.push.branches: ['release-*']` chỉ kích hoạt theo nhánh chứ không kích hoạt khi đẩy tag -> sửa thành `on.push.tags: ['release-*']`.
2. **Sai phiên bản Java và thiếu cache Gradle**: `actions/setup-java@v4` dùng `java-version: '11'` trong khi `app/build.gradle` yêu cầu JDK 17 -> sửa thành `java-version: '17'` và bật `cache: gradle`.
3. **Sai thư mục chạy `./gradlew test`**: lệnh chạy ở thư mục gốc repo không có `gradlew` -> đặt `defaults.run.working-directory: app` cho job `test`.
4. **Thiếu quyền ghi GHCR**: `GITHUB_TOKEN` mặc định không có quyền push package -> thêm `permissions: { contents: read, packages: write }`.
5. **Sai Docker build context**: `context: .` không tìm thấy `Dockerfile` nằm trong `app/` -> sửa thành `context: ./app`.
6. **Chữ hoa trong tên repository owner**: GHCR yêu cầu tên image viết thường hoàn toàn, nhưng `${{ github.repository_owner }}` có chữ hoa (`HaoLe-cyber`) -> thêm bước chuyển về chữ thường bằng `tr '[:upper:]' '[:lower:]'` trước khi gán tag `ghcr.io/${{ steps.vars.outputs.owner }}/shoplite-km:${{ github.ref_name }}`.
7. **Cải tiến nâng cao (4.3.4 c, d)**: tách thành 2 job với `image` khai báo `needs: test` để chỉ đẩy image khi test xanh; gắn thêm tag `:latest`; thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` trong `app/Dockerfile` kết hợp `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân cụm `junior/` không khởi động được và lỗi `502`/`nginx.conf` | Liệt kê các lỗi sai tên biến `${POSTGRES_PASSWORD}` -> `${DB_PASSWORD}`, `DB_HOST: postgres` -> `db`, mount `conf.d/default.conf`, và `proxy_pass http://app:8080` | **Giữ** toàn bộ vì khớp chính xác với tên dịch vụ trong `junior/docker-compose.yml`, `application.properties` và `junior/.env.example` |
| 2 | Viết `healthcheck` cho `db` (`postgres:16-alpine`) và `app` (`eclipse-temurin:17-jre-alpine`) để `app` không lỗi lần đầu | Gợi ý `pg_isready -U $POSTGRES_USER` cho `db` và `curl -f http://localhost:8080/actuator/health` cho `app` | **Sửa**: thêm `-h 127.0.0.1` và escape `$$POSTGRES_USER` / `$$POSTGRES_DB` trong `pg_isready` để tránh Docker Compose nội suy nhầm từ host; **bỏ** `curl` và **thay** bằng `wget -q -O /dev/null` vì image `eclipse-temurin:17-jre-alpine` có sẵn `wget` (BusyBox) nhưng không cài sẵn `curl` |
| 3 | Sửa `.github/workflows/release.yml` chạy khi push tag `release-*` và push GHCR không bị lỗi chữ hoa | Gợi ý đổi `branches` sang `tags`, JDK 17, `permissions: packages: write`, `context: ./app`, và viết cứng tên tài khoản chữ thường trong tag image | **Giữ** các phần sửa lỗi trigger/JDK/context/permission; **sửa** phần tên tài khoản thành bước shell dùng `tr '[:upper:]' '[:lower:]'` từ `${{ github.repository_owner }}` để workflow tổng quát hơn, không phải hardcode username |
| 4 | Làm sao chỉ đẩy image khi test xanh, gắn tag `latest` và trả `/api/version` đúng tên tag | Gợi ý tách 2 job `test` và `image` (`needs: test`), thêm tag `:latest`, và thêm `ARG APP_VERSION` / `ENV APP_VERSION` vào `app/Dockerfile` truyền qua `build-args` | **Giữ** vì giữ nguyên cách chạy mặc định `APP_VERSION=dev` khi build thường ở Pha 1, đồng thời khi build release từ tag `release-*` sẽ tự động trả đúng `{"version":"<tên tag>"}` mà không cần sửa mã nguồn Java |
