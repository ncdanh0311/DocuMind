<div align="center">
  <img src="./assets/logo.png" alt="Logo DocuMind" width="160" />
  <h1>DocuMind</h1>
  <p>Quản lý tài liệu theo sổ tay và ôn flashcard trên web, Android.</p>
  <p><a href="https://docu-mind-eight-sable.vercel.app/">Dùng thử web</a> · <a href="https://github.com/ncdanh0311/DocuMind/releases/download/v1.0.0-beta.1-build.1047/DocuMind-1.0.0-beta.1-1047.apk">Tải APK Android · build 1047</a> · <a href="./README.md">English</a></p>
</div>

## Giới thiệu

DocuMind giúp sinh viên và người nghiên cứu tổ chức tài liệu vào sổ tay, đọc văn bản trích xuất và tạo flashcard gắn với đoạn nguồn. Lịch ôn và tiến độ được lưu trên máy chủ để sử dụng giữa các ứng dụng.

Bản beta hiện tại là `1.0.0-beta.1` (Android build `1047`). Luồng học trên web đã được kiểm tra bằng tài khoản thử. Việc cài APK, cài đè và đồng bộ web–Android vẫn chờ nghiệm thu trên điện thoại thật.

**Chat và tóm tắt bằng AI đang tạm tắt.** Bản beta đọc PDF có lớp chữ, DOCX và TXT UTF-8. PDF scan cần OCR, hiện chưa được hỗ trợ. Ôn tập cần kết nối Internet.

## Bắt đầu sử dụng

1. Mở [web DocuMind](https://docu-mind-eight-sable.vercel.app/), đăng ký hoặc đăng nhập.
2. Tạo sổ tay và tải PDF có thể chọn văn bản, DOCX hoặc TXT UTF-8 lên.
3. Chọn **Đọc tài liệu**, bôi đen đoạn văn để tạo thẻ gắn nguồn hoặc mở **Thẻ học và ôn tập** để nhập thẻ thủ công.
4. Chọn **Ôn thẻ đến hạn**, xem đáp án rồi chọn **Đã nhớ** hoặc **Chưa nhớ**. Lịch ôn và tiến độ được lưu vào tài khoản.
5. Tải lại trang để xem tài liệu, thẻ và tiến độ đã lưu.

Trên Android, tải [APK beta có chữ ký](https://github.com/ncdanh0311/DocuMind/releases/download/v1.0.0-beta.1-build.1047/DocuMind-1.0.0-beta.1-1047.apk). [Trang phát hành](https://github.com/ncdanh0311/DocuMind/releases/tag/v1.0.0-beta.1-build.1047) có checksum và manifest. Dùng cùng tài khoản để truy cập dữ liệu trên máy chủ. Việc cài đặt và đồng bộ trên thiết bị thật vẫn chưa được nghiệm thu.

## Tính năng

- Tổ chức tài liệu theo sổ tay, tải lên và tải lại file gốc.
- Đọc văn bản trích xuất, tìm nội dung trong sổ tay và mở phiên bản nguồn đã lưu.
- Tạo, sửa, xóa flashcard và gắn thẻ với đoạn văn được chọn.
- Ôn thẻ đến hạn, theo dõi tiến độ hằng ngày và chuỗi ngày học.
- Quản lý tài khoản và khôi phục mật khẩu bằng OTP qua email.

## Kiến trúc

| Thành phần | Công nghệ |
| --- | --- |
| Web | Next.js, React, TypeScript |
| Mobile | Flutter |
| API | FastAPI, SQLModel, Alembic |
| Dữ liệu | PostgreSQL với pgvector, Neon object storage trên bản cloud beta |
| Triển khai | Vercel, Render, GitHub Actions |

`backend/` chứa API, xử lý tài liệu và migration. `web/` và `mobile/` chứa các ứng dụng khách. `ai/` chứa mã nghiên cứu và inference, còn `contracts/` chứa dữ liệu kiểm thử dùng chung. Hướng dẫn vận hành nằm trong `docs/`.

Các ứng dụng kết nối FastAPI qua HTTPS trên cloud. API kiểm tra quyền sở hữu, lưu metadata và trạng thái ôn trong PostgreSQL, đồng thời truy cập bucket tài liệu riêng tư từ máy chủ. Văn bản được trích xuất khi người dùng yêu cầu. Bản beta cloud đặt `AI_ENABLED=false`.

## Chạy trên máy local

Cần Python 3.12.9+, uv, PostgreSQL có pgvector, Node.js 22 và Flutter nếu chạy mobile.

1. Sao chép `.env.example` thành `.env`. Cấu hình database PostgreSQL mới, `SECRET_KEY` riêng và các origin được phép trong `CORS_ORIGINS`. Giữ thông tin bí mật ngoài Git.
2. Từ thư mục gốc, cài dependency backend, chạy migration và khởi động API.

   ```bash
   uv sync --frozen --only-group backend --only-group dev
   uv run --no-sync alembic upgrade head
   uv run --no-sync uvicorn backend.main:app --host 127.0.0.1 --port 8000
   ```

3. Mở terminal khác để chạy web.

   ```bash
   cd web
   npm ci
   npm run dev
   ```

   Mở http://localhost:3000. Khi cần, đặt `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000/api/v1` trong `web/.env.local`.

4. Chạy mobile với địa chỉ API mà thiết bị truy cập được.

   ```bash
   cd mobile
   flutter pub get
   flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1
   ```

   Địa chỉ ví dụ dành cho Android emulator. Điện thoại thật cần địa chỉ LAN truy cập được hoặc chuyển tiếp cổng phù hợp.

Dùng database mới cho migration baseline. Xem [hướng dẫn giai đoạn 1](docs/PHASE1_IMPLEMENTATION_VI.md) để cấu hình và xử lý database cũ. Có thêm [hướng dẫn Docker](docs/docker_setup_vn.md).

### Cấu hình

| Biến | Công dụng |
| --- | --- |
| `SECRET_KEY` | Khóa ký ngẫu nhiên dài ít nhất 32 ký tự |
| `DATABASE_URL_OVERRIDE` | URL PostgreSQL cho API |
| `DATABASE_DIRECT_URL` | URL kết nối trực tiếp cho migration và sao lưu |
| `CORS_ORIGINS` | Mảng JSON các origin web được phép |
| `STORAGE_BACKEND` | `local` cho file cục bộ hoặc `neon_s3` cho cloud |
| `AI_ENABLED` | Giữ `false` cho bản beta hiện tại |
| `EMAIL_PROVIDER` | `smtp`, `brevo` hoặc `gmail_api` để gửi OTP |
| `NEXT_PUBLIC_API_URL` | URL API cho web, gồm `/api/v1` |

Tạo khóa bằng `python -c "import secrets; print(secrets.token_hex(32))"`. Chỉ cấu hình thông tin bí mật của nhà cung cấp trên backend. Xem `.env.example` để biết các biến còn lại.

### Kiểm tra API

- `GET /health` kiểm tra tiến trình API đang phản hồi.
- `GET /ready` kiểm tra kết nối database, revision migration và extension pgvector.
- Tài liệu API tương tác có tại `/docs` trên backend local.

Render Free có thể đưa dịch vụ vào trạng thái ngủ khi không có truy cập. Lần đăng nhập đầu sau thời gian nghỉ có thể mất khoảng một phút để khởi động dịch vụ.

## Kiểm thử

```bash
uv run --no-sync pytest
```

```bash
cd web
npm test
npm run lint
npm run build
```

```bash
cd mobile
flutter test
```

Kiểm thử tích hợp cần `TEST_DATABASE_URL` trỏ đến database riêng có tên kết thúc bằng `_test`. Bộ test có thể xóa dữ liệu trong các bảng của database này. Xem [hướng dẫn kiểm thử](docs/PHASE1_IMPLEMENTATION_VI.md#kiểm-thử-cô-lập).

GitHub Actions chạy test backend và kiểm tra migration, lint và build web, test Flutter và build APK. Bản beta có chữ ký cần cấu hình khóa phát hành. Xem [hướng dẫn phát hành](docs/CLOUD_BETA_RELEASE_VI.md).

## Tài liệu

- [Đọc tài liệu và lịch sử](docs/PHASE3_READING_VI.md)
- [Flashcard và lịch ôn](docs/PHASE4_STUDY_VI.md)
- [Lưu trữ, sao lưu và vận hành](docs/PHASE3_OPERATIONS_VI.md)
- [Phát hành beta trên cloud](docs/CLOUD_BETA_RELEASE_VI.md)
- [Cấu hình OTP qua Gmail](docs/GMAIL_OTP_VI.md)
- [Pipeline và cấu hình mô hình AI](docs/PHASE2_IMPLEMENTATION_VI.md)
- [Lộ trình dự án](docs/PERSONAL_PROJECT_ROADMAP_VI.md)

## Nguồn gốc

DocuMind được phát triển dựa trên dự án của [Đoàn Tấn Minh Tân](https://github.com/TanDoan1234).
