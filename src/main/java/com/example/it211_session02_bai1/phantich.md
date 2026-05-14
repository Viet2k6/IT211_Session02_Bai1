Nguyên nhân là phương thức getHotProducts() trả về kiểu String và sử dụng products.toString().

toString() của List không tạo ra dữ liệu JSON hợp lệ mà chỉ tạo ra chuỗi văn bản thông thường, nên các ứng dụng client không thể phân tích cú pháp dữ liệu thành object JSON.

Khi trả về trực tiếp List<Product>, Spring Boot sẽ tự động chuyển đổi các object Java thành định dạng JSON, giúp client nhận và xử lý dữ liệu đúng cách.