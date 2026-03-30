# Quản Lý Chi Tiêu - Expense Management Application

## Giới Thiệu Ứng Dụng

**Quản Lý Chi Tiêu** là một ứng dụng web hiện đại giúp người dùng quản lý và theo dõi chi tiêu hàng ngày một cách hiệu quả.

### Mục Đích
- Giúp người dùng ghi lại các khoản chi tiêu hàng ngày
- Phân loại chi tiêu theo danh mục (Ăn uống, Giao thông, Giáo dục, v.v.)
- Thống kê và theo dõi tổng chi tiêu

### Người Dùng
- Sinh viên thiết kế và phát triển
- Bất kỳ ai muốn quản lý chi tiêu

### Phạm Vi
- Web application với quy mô nhỏ đến trung bình
- Lưu trữ dữ liệu trên MongoDB

## Tính Năng

1. **Thêm Chi Tiêu**
   - Người dùng có thể thêm khoản chi tiêu mới
   - Chọn danh mục, nhập số tiền, mô tả, ngày tháng

2. **Xem Danh Sách Chi Tiêu**
   - Hiển thị danh sách tất cả chi tiêu
   - Sắp xếp theo thời gian mới nhất trước

3. **Xóa Chi Tiêu**
   - Xóa các khoản chi tiêu không cần thiết

4. **Thống Kê**
   - Hiển thị tổng chi tiêu

5. **Thông Tin Sinh Viên** (/about)
   - Hiển thị thông tin sinh viên

6. **Health Check** (/health)
   - Kiểm tra trạng thái ứng dụng

## Use Cases

### UC1: Thêm Chi Tiêu
- **Actor**: Người dùng
- **Flow**: 
  1. Người dùng điền form thêm chi tiêu
  2. Chọn danh mục
  3. Nhập số tiền và mô tả
  4. Nhấn "Thêm Chi Tiêu"
  5. Hệ thống lưu vào database

### UC2: Xem Danh Sách Chi Tiêu
- **Actor**: Người dùng
- **Flow**:
  1. Người dùng vào trang chủ
  2. Hệ thống tải danh sách chi tiêu từ database
  3. Hiển thị danh sách với tổng cộng

### UC3: Xóa Chi Tiêu
- **Actor**: Người dùng
- **Flow**:
  1. Người dùng nhấn nút xóa trên chi tiêu
  2. Hệ thống xóa từ database
  3. Danh sách cập nhật

## Công Nghệ Sử Dụng

- **Backend**: Node.js, Express.js
- **Frontend**: React.js
- **Database**: MongoDB
- **Containerization**: Docker, Docker Compose
