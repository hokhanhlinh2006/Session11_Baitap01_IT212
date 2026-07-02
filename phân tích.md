# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án lựa chọn

**Chọn: Phương án B**

## Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc của một Prompt chuẩn với **5 thành phần**:

- **Role (Vai trò):**
    - Đóng vai **Senior Java Developer** giúp AI tạo ra mã nguồn theo tư duy của một lập trình viên có kinh nghiệm, đảm bảo chất lượng và tuân thủ best practices.

- **Task (Nhiệm vụ):**
    - Viết class `PaymentValidator` để kiểm tra tính hợp lệ của thẻ tín dụng bằng thuật toán **Luhn**.
    - Nhiệm vụ được mô tả rõ ràng, không gây hiểu nhầm.

- **Context (Ngữ cảnh):**
    - Hệ thống **E-commerce**, cần kiểm tra dữ liệu trước khi gửi API thanh toán.
    - AI hiểu được mục đích của đoạn mã và sinh code phù hợp với môi trường thực tế.

- **Constraints (Ràng buộc):**
    - Sử dụng **Java 17**.
    - Triển khai đúng thuật toán **Luhn**.
    - Ném `IllegalArgumentException` khi số thẻ rỗng hoặc chứa ký tự chữ.
    - Những ràng buộc này giúp AI tạo mã nguồn đúng tiêu chuẩn dự án.

- **Format (Định dạng đầu ra):**
    - Chỉ trả về mã nguồn Java trong **một code block**.
    - Không giải thích thêm.
    - Đầu ra rõ ràng, có thể sử dụng ngay.

### Ưu điểm

- Prompt đầy đủ và rõ ràng.
- Hạn chế AI hiểu sai yêu cầu.
- Đảm bảo code đúng công nghệ và tiêu chuẩn dự án.
- Giảm nguy cơ sinh nội dung ngoài yêu cầu.
- Dễ tái sử dụng trong môi trường phát triển phần mềm.

---

## Phân tích phương án A

**Prompt:**

> "Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé."

### Hạn chế

- Không chỉ định vai trò của AI.
- Không có ngữ cảnh dự án.
- Không yêu cầu phiên bản Java.
- Không quy định xử lý ngoại lệ.
- Không yêu cầu định dạng đầu ra.

### Rủi ro

- AI có thể sinh code quá đơn giản.
- Không xử lý dữ liệu đầu vào không hợp lệ.
- Có thể dùng cú pháp Java cũ.
- Có thể kèm theo giải thích hoặc ví dụ không cần thiết.
- Chưa đáp ứng tiêu chuẩn của dự án.

---

## Phân tích phương án C

**Prompt:**

> "Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé."

### Hạn chế

- Phạm vi yêu cầu quá rộng.
- Bao gồm nhiều nhiệm vụ không liên quan:
    - Viết class Java.
    - Sinh cơ sở dữ liệu SQL.
    - Hướng dẫn cài đặt Database.
    - Hướng dẫn JDBC.

### Rủi ro

- AI dễ bị lệch trọng tâm.
- Tăng khả năng sinh thông tin không cần thiết (hallucination).
- Mã nguồn có thể không tập trung vào thuật toán Luhn.
- Đầu ra dài, khó kiểm tra và khó sử dụng.
- Không phù hợp với yêu cầu chỉ cần tạo class `PaymentValidator`.

---

# Kết luận

**Phương án B** là lựa chọn tốt nhất vì cung cấp đầy đủ **Role – Task – Context – Constraints – Format**, giúp AI hiểu đúng yêu cầu, giảm nguy cơ hallucination, tạo mã nguồn chính xác, đúng chuẩn dự án và dễ sử dụng trong môi trường phát triển phần mềm.