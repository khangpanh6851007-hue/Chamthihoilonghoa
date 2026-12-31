# CHẤM THI HỘI LONG HOA

Website tĩnh quản lý và chấm thi Hội Long Hoa, chạy trực tiếp trên trình duyệt.

## Tính năng

- Đăng nhập bằng mã truy cập được cấu hình trong mã nguồn.
- Tổng quan, lập phiếu chấm và quản lý kết quả thí sinh.
- Quản lý quốc gia/vùng lãnh thổ và danh sách loại bỏ.
- Ghi nhận hình phạt mang tính mô phỏng.
- Bảng xếp hạng, báo cáo và thống kê.
- Quản lý người chấm thi và chức vụ.
- Xét phong chức, công nhận phép và cõi.
- Sao lưu và phục hồi dữ liệu JSON.
- Giao diện tương thích màn hình điện thoại và máy tính.

## Chạy website

Mở `index.html` bằng trình duyệt hoặc triển khai lên GitHub Pages.

## Triển khai bằng GitHub Pages

1. Đưa `index.html` và thư mục `.github/workflows/` lên repository GitHub.
2. Lưu workflow triển khai với đường dẫn `.github/workflows/deploy.yml` (nội dung lấy từ file `deploy.yml` đi kèm).
3. Vào **Settings → Pages** của repository.
4. Trong **Build and deployment**, chọn **GitHub Actions**.
5. Push lên nhánh `main`. Workflow sẽ tự động triển khai website.
6. Mở URL GitHub Pages được hiển thị trong **Settings → Pages**.

## Lưu ý dữ liệu

Đây là bản mẫu chạy phía trình duyệt. Dữ liệu được lưu bằng `localStorage` trên thiết bị/trình duyệt hiện tại, không tự đồng bộ giữa các thiết bị hoặc người dùng. Hãy thường xuyên tải bản sao lưu JSON trong website. Không dùng dữ liệu mẫu này làm hệ thống xác thực hoặc lưu trữ thông tin nhạy cảm cho môi trường thực tế.

## Cấu trúc tối thiểu

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
