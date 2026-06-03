Vấn đề cốt lõi trong đoạn code hiện tại nằm ở thứ tự thực thi và cách truyền tham số không hợp lý tại dòng:
if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null))

Sai lệch tham số (NullPointerException / Trả về false): Theo thiết kế chuẩn của lớp JwtTokenProvider trong Spring Security, phương thức validateToken(String token, UserDetails userDetails) có nhiệm vụ kiểm tra 2 thứ: token có hợp lệ không (chưa hết hạn, đúng chữ ký) và username lưu trong token có khớp với username trong hệ thống (đối tượng UserDetails) hay không. Bằng cách truyền null vào tham số thứ hai, phương thức này sẽ báo lỗi (do cố gọi userDetails.getUsername()) hoặc trả về false.

Khối try-catch nuốt lỗi (Swallow Exception): Khi lỗi xảy ra, khối catch (Exception ex) sẽ bắt lấy nó, ghi log ra console và... đi tiếp. Lúc này, hệ thống không hề thiết lập Authentication vào SecurityContextHolder.

Kết quả: Request tiếp tục đi qua các filter khác với trạng thái "chưa đăng nhập" (Anonymous). Khi chạm tới các API quản lý hàng tồn kho yêu cầu quyền truy cập, hệ thống lập tức chặn lại và trả về mã lỗi 403 Forbidden.

Cách khắc phục logic: Chúng ta phải đảo ngược quy trình một chút.

Bước 1: Trích xuất JWT.

Bước 2: Lấy username từ JWT (lúc này chỉ cần token đúng chữ ký và chưa hết hạn).

Bước 3: Dùng username đó để gọi userDetailsService.loadUserByUsername() nhằm lấy lên UserDetails.

Bước 4: Truyền cả jwt và userDetails vào validateToken() để chốt hạ việc xác thực.

Bước 5: Đưa thông tin vào SecurityContextHolder.