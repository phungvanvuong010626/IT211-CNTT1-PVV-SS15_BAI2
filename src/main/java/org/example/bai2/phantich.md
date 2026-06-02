Sự khác biệt giữa CSRF trong Web và REST API
Web truyền thống sử dụng Session và Cookie, trình duyệt tự động gửi Cookie nên có nguy cơ bị tấn công CSRF.
REST API thường sử dụng JWT/Bearer Token, token được gửi thủ công trong Header nên ít bị ảnh hưởng bởi CSRF.
Tại sao không nên tắt CSRF một cách mù quáng?

Nếu ứng dụng web vẫn sử dụng Session và Cookie mà tắt CSRF, kẻ tấn công có thể lợi dụng Cookie đăng nhập của người dùng để gửi các yêu cầu trái phép như chuyển tiền, xóa dữ liệu hoặc thay đổi thông tin tài khoản.

Kết luận
Web dùng Session/Cookie ⇒ nên bật CSRF.
REST API dùng JWT/Token ⇒ có thể tắt CSRF hoặc cấu hình CSRF phù hợp với API.
Chỉ nên tắt CSRF khi hệ thống sử dụng cơ chế xác thực stateless.