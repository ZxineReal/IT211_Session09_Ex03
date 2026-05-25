## Tại sao Parameterized `{}` tối ưu hơn dùng dấu `+`?

- **Tránh tính toán không cần thiết khi log bị tắt:** Với dấu `+`, chuỗi luôn được nối (concatenate) bất kể level log có được bật hay không. Với Parameterized `{}`, việc ghép chuỗi chỉ xảy ra nếu level log được kích hoạt, giúp tiết kiệm CPU khi log ở mức DEBUG/TRACE bị tắt trên Production.

- **Giảm tạo đối tượng tạm thời (temporary objects):** Phép `+` trong Java tạo ra nhiều đối tượng `StringBuilder` và `String` trung gian, gây áp lực lên Garbage Collector. Parameterized không tạo chuỗi trung gian trước khi gọi log.

- **An toàn hơn với null:** Nếu biến là `null`, dùng `+` có thể gây ra chuỗi `"null"` vô tình, hoặc cần xử lý thủ công. Parameterized cho phép truyền trực tiếp biến, logger framework tự xử lý null an toàn.
