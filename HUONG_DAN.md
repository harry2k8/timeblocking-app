# Hướng dẫn tạo file APK cho Time Blocking (bản 23)

## Bước 1: Tạo kho trên GitHub
1. Vào github.com, đăng nhập (hoặc tạo tài khoản miễn phí).
2. Bấm **New repository**, đặt tên `timeblocking`, chọn **Private**, bấm **Create repository**.

## Bước 2: Tải mã nguồn lên
1. Giải nén file `TimeBlocking-GitHub.zip`. Bạn sẽ thấy các mục: `www`, `.github`, `package.json`, `capacitor.config.json`, `debug.keystore`, `HUONG_DAN.md`.
2. Trong trang repo, bấm **uploading an existing file**, rồi kéo thả **toàn bộ nội dung bên trong thư mục đã giải nén** (không kéo cả thư mục cha). Bấm **Commit changes**.
   - Nếu thư mục `.github` không hiện trong Windows: File Explorer > View > Show > Hidden items.
   - Nếu `.github` vẫn không lên được: ở repo bấm **Add file > Create new file**, gõ tên `.github/workflows/build.yml`, rồi dán nội dung file `build.yml` vào.
   - Kiểm tra lại trên GitHub phải thấy đủ: `www/index.html`, `www/sw.js`, `www/manifest.json`, `www/icon-192.png`, `www/icon-512.png`, `.github/workflows/build.yml`, `debug.keystore`.

## Bước 3: Build APK
1. Mở tab **Actions**. Workflow **Build APK** tự chạy sau khi tải lên (hoặc bấm **Run workflow**). Chờ khoảng 5 đến 10 phút tới khi có dấu tick xanh.
2. Bấm vào lần chạy đó, kéo xuống mục **Artifacts**, tải **TimeBlocking-APK**. Giải nén sẽ có file `app-debug.apk`.
3. Chép sang điện thoại, mở lên và cài. Android sẽ hỏi cho phép cài từ nguồn không rõ, hãy cho phép.

## Sau khi cài trên điện thoại
- Mở app lần đầu, cho phép **Thông báo**.
- Cài đặt Android > Ứng dụng > Time Blocking:
  - Pin: chọn **Không hạn chế**.
  - Android 12 trở lên: bật **Báo thức và lời nhắc**.
- Trong app, kéo xuống mục **Thông báo**, bấm **Gửi thử thông báo** để kiểm tra.

## Chuyển dữ liệu từ bản cũ sang app
Dữ liệu của bản web và của app là hai nơi lưu khác nhau.
1. Ở bản cũ: kéo xuống **Sao lưu dữ liệu** > **Xuất dữ liệu** > **Sao chép**. Dán vào ghi chú hoặc tin nhắn gửi cho chính bạn.
2. Trong app mới: **Sao lưu dữ liệu** > **Nhập dữ liệu** > dán vào > **Nhập dữ liệu này**.

## Cập nhật app sau này
1. Trên GitHub, mở `www/index.html`, bấm biểu tượng bút chì để sửa (hoặc tải bản mới lên đè), rồi **Commit changes**. Workflow tự build lại.
2. Tải APK mới và cài **đè lên** app cũ.
- Bản này đã có file `debug.keystore` cố định, nên các bản APK build từ repo này đều cùng chữ ký: cài đè được và **không mất dữ liệu**.
- Riêng lần đầu: nếu điện thoại đang có app cũ ký bằng khóa khác, Android sẽ bắt gỡ app cũ. Hãy **Xuất dữ liệu** trước khi gỡ.
- Vẫn nên Xuất dữ liệu trước mỗi lần cập nhật cho chắc.
- Khi sửa `www/index.html`, nên đổi số `tb-v23` trong `www/sw.js` thành số lớn hơn (ví dụ `tb-v24`).
