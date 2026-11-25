# Chấm Thi Hội Long Hoa

Website tĩnh một trang dùng HTML, CSS và JavaScript để quản lý và chấm thi Hội Long Hoa.

## Tệp chính

- `index.html`: giao diện và mã nguồn website.
- `.github/workflows/deploy.yml`: GitHub Actions tự động triển khai website lên GitHub Pages.

## Các chức năng hiện có

- Đăng nhập bằng mã key.
- Lập phiếu chấm, tính tổng điểm và quản lý kết quả.
- Quản lý quốc gia/vùng lãnh thổ.
- Ghi nhận Hình Phạt.
- Bảng xếp hạng và báo cáo.
- Danh sách 6 người chấm thi.
- Mục Phong Chức và phép: thiết lập ngưỡng Công đức, Phước đức; ghi nhận chức vị, phép và một trong Tám Cõi.
- Trang Lời Nói Vàng Ngọc Của Ngọc Đế.
- Sao lưu và phục hồi dữ liệu JSON.

## Chạy website trên máy tính

Mở trực tiếp `index.html` bằng trình duyệt hiện đại. Dữ liệu được lưu trong `localStorage` của trình duyệt trên thiết bị đang sử dụng.

## Đưa website lên GitHub Pages

1. Tạo một repository trên GitHub.
2. Tải `index.html`, `README.md` và thư mục `.github/workflows/` lên repository.
3. Đảm bảo workflow nằm đúng đường dẫn `.github/workflows/deploy.yml`.
4. Vào **Settings → Pages** của repository.
5. Trong **Build and deployment**, chọn **GitHub Actions** làm nguồn triển khai.
6. Push các tệp lên nhánh `main` (hoặc chạy workflow thủ công trong tab **Actions**).
7. Khi workflow hoàn tất, mở URL GitHub Pages hiển thị trong **Settings → Pages**.

## Lưu ý

- Workflow này triển khai website tĩnh từ thư mục gốc của repository.
- Không cần build step hoặc framework.
- Dữ liệu `localStorage` chỉ nằm trên trình duyệt và thiết bị tương ứng; nó không tự đồng bộ giữa người dùng hoặc thiết bị.
- Mã key đăng nhập hiện được đặt trong mã JavaScript phía trình duyệt. Đây chỉ là lớp khóa giao diện, **không phải cơ chế bảo mật** để bảo vệ dữ liệu nhạy cảm. Không đưa thông tin bí mật hoặc dữ liệu cá nhân nhạy cảm vào website công khai.
- Các quyết định phong chức, phân cõi và nội dung trong website là dữ liệu do người quản trị nhập; website không thể xác minh các tuyên bố siêu nhiên hoặc kết luận về đời sau.
