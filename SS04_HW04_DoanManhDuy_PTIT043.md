# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

### 1. Đáp án lựa chọn
**Phương án B**

### 2. Giải thích lý do lựa chọn Phương án B
Phương án B là minh chứng hoàn hảo cho kỹ thuật **Iterative Prompting** (Prompt lặp và tinh chỉnh) ở cấp độ chuyên gia thuật toán. Nó bao gồm đầy đủ các yếu tố kiểm soát AI:
- **Đánh giá và chẩn đoán:** Chỉ mặt đặt tên chính xác "căn bệnh" của đoạn code cũ là độ phức tạp thời gian $O(2^N)$ gây tràn bộ nhớ/treo máy ở $n = 50$.
- **Định hướng kỹ thuật cụ thể:** Yêu cầu đích danh phương pháp **Quy hoạch động (Dynamic Programming)** thay vì nói chung chung "tối ưu đi".
- **Thông số ràng buộc (Constraints):** Giới hạn khắt khe về độ phức tạp thời gian $O(N)$ và không gian bộ nhớ $O(1)$ hoặc $O(N)$. Đồng thời, chốt chặt ràng buộc *"giữ nguyên kiểu trả về long"* để tránh việc AI tự ý đổi sang `BigInteger` hay `int` làm hỏng API của hệ thống hiện tại.

### 3. Phân tích nhược điểm của các phương án còn lại
- **Phương án A (Chỉ trích mơ hồ):** Mắc lỗi "Garbage In". Lệnh "viết lại bằng thuật toán khác tối ưu hơn" không cung cấp bất kỳ bối cảnh số liệu nào. AI có thể sẽ chỉ tối ưu bằng cách thêm một chút Cache sơ sài, hoặc đổi sang thuật toán lặp thông thường nhưng không đảm bảo được bài toán tràn số (overflow) hoặc độ phức tạp không gian, khiến người dùng phải mất thêm nhiều vòng lặp chat nữa để sửa lỗi.
- **Phương án C (Sai lầm nền tảng kỹ thuật):** Đây là một "cú lừa" công nghệ. Bản chất của dãy số Fibonacci là tuần tự tuyệt đối (số hiện tại phụ thuộc chặt chẽ vào 2 số liền trước nó). Việc cố ép sử dụng **Java Stream API chạy song song (parallel)** cho một bài toán phụ thuộc dữ liệu tuần tự là phi logic. Nếu áp dụng, AI sẽ bị rơi vào trạng thái ảo giác (hallucination), sinh ra mã nguồn vô nghĩa, sai kết quả, hoặc thậm chí làm hệ thống chậm hơn gấp bội do chi phí khởi tạo và quản lý đa luồng (Thread Context Switching overhead) quá lớn.
