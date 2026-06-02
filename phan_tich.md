# Phân tích logic

Sự cố trả về lỗi 403 Forbidden bắt nguồn từ việc thiết kế quy trình xác thực bị ngược (sai thứ tự logic) trong bộ lọc JwtAuthenticationFilter.

## 1. Phân tích lỗi bất nhất trong tham số

Trong đoạn mã lỗi, phương thức xác thực được gọi như sau:

```java
tokenProvider.validateToken(jwt, null)
```

Hàm `validateToken` của lớp tiện ích JWT tiêu chuẩn luôn cần hai điều kiện để khẳng định một mã token hợp lệ:

- Mã token phải đúng định dạng cấu trúc, chữ ký hợp lệ và chưa hết hạn.
- Danh tính chứa bên trong mã token (Username) phải trùng khớp với danh tính của tài khoản đang lưu trong hệ thống dữ liệu (UserDetails).

Việc truyền giá trị `null` thay cho một đối tượng `UserDetails` cụ thể khiến logic kiểm tra tính hợp lệ của danh tính bị gãy hoàn toàn. Hệ thống sẽ phát sinh lỗi `NullPointerException` khi thực hiện so sánh chuỗi hoặc trực tiếp trả về kết quả phủ định (false).

## 2. Hệ quả đối với luồng xử lý của Spring Security

Do hàm kiểm tra trả về false hoặc ném ngoại lệ, luồng thực thi lập tức bỏ qua khối mã xử lý bên trong lệnh `if`.

Kết quả là đối tượng `UsernamePasswordAuthenticationToken` không bao giờ được khởi tạo và cấu hình vào hệ thống qua lệnh `SecurityContextHolder.getContext().setAuthentication(...)`. Chuỗi bộ lọc tiếp tục chuyển tiếp yêu cầu sang các bước sau với một ngữ cảnh bảo mật trống rỗng (Anonymous User), dẫn đến việc Spring Security chặn quyền truy cập và phản hồi mã lỗi 403 Forbidden.