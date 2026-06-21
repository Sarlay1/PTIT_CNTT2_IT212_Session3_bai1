# BÀI 1: PHÂN TÍCH & LỰA CHỌN PROMPT TỐI ƯU

## Đáp án lựa chọn

**Phương án B**

---

## Phân tích tại sao phương án B là tối ưu nhất

Phương án B là lựa chọn tốt nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của Prompt Engineering gồm:

1. Role (Vai trò)
2. Goal (Mục tiêu)
3. Context (Bối cảnh)
4. Constraint (Ràng buộc)
5. Format (Định dạng đầu ra)

Nhờ đó AI có thể hiểu chính xác yêu cầu và sinh mã nguồn đúng ngay từ lần đầu tiên.

### 1. Role (Vai trò)

Prompt B xác định rõ:

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Điều này giúp AI hiểu mình cần hành xử như một lập trình viên Java có kinh nghiệm, từ đó tạo ra mã nguồn theo đúng chuẩn OOP, Clean Code và Spring Boot.

### 2. Goal (Mục tiêu)

Prompt B nêu rõ:

> "Viết class UserService xử lý đăng ký tài khoản (registerUser)."

Mục tiêu được xác định cụ thể nên AI biết chính xác cần tạo lớp nào và chức năng nào, tránh sinh ra các thành phần không liên quan như Controller hoặc Security Config.

### 3. Context (Bối cảnh)

Prompt B cung cấp:

> "Dự án sử dụng Spring Boot 3.x và Java 17."

Thông tin này giúp AI sinh mã tương thích với môi trường thực tế của dự án, tránh sử dụng các cú pháp hoặc thư viện đã lỗi thời.

### 4. Constraint (Ràng buộc)

Prompt B mô tả rất rõ các quy tắc nghiệp vụ:

* Kiểm tra email bằng `userRepository.existsByEmail()`
* Nếu email tồn tại thì ném `DuplicateEmailException`
* Mật khẩu phải được mã hóa bằng `PasswordEncoder`

Nhờ vậy AI không cần suy đoán cách triển khai và có thể tạo mã nguồn chính xác theo yêu cầu.

### 5. Format (Định dạng đầu ra)

Prompt B yêu cầu:

> "Trình bày kết quả dưới dạng mã nguồn Java kèm chú thích tiếng Việt."

Điều này giúp đầu ra có cấu trúc rõ ràng, dễ đọc, dễ hiểu và thuận tiện cho việc học tập hoặc đánh giá.

---

## Phân tích phương án A

### Nội dung

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

### Hạn chế

#### Thiếu Role

Không xác định AI đóng vai trò gì nên mức độ chuyên môn có thể không ổn định.

#### Goal chưa rõ ràng

Chỉ yêu cầu viết code đăng ký tài khoản mà không chỉ rõ:

* Tên lớp
* Tên phương thức
* Tầng xử lý (Service hay Controller)

#### Context chưa đầy đủ

Không đề cập:

* Java 17
* Spring Boot 3.x

#### Constraint chưa cụ thể

Không yêu cầu:

* `userRepository.existsByEmail()`
* `DuplicateEmailException`

AI có thể triển khai theo nhiều cách khác nhau.

#### Thiếu Format

Không yêu cầu chú thích tiếng Việt hoặc cấu trúc đầu ra cụ thể.

### Đánh giá

| Thành phần | Mức độ      |
| ---------- | ----------- |
| Role       | Thiếu       |
| Goal       | Chưa rõ     |
| Context    | Chưa đầy đủ |
| Constraint | Chưa đầy đủ |
| Format     | Thiếu       |

---

## Phân tích phương án C

### Nội dung

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

### Hạn chế

#### Thiếu Role

Không xác định vai trò chuyên môn của AI.

#### Goal chưa cụ thể

Không nêu rõ:

* Class nào
* Tên phương thức nào

#### Context chưa đầy đủ

Không đề cập:

* Java 17
* Spring Boot 3.x

#### Constraint chưa đầy đủ

Có yêu cầu kiểm tra email và ném lỗi nhưng thiếu:

* `PasswordEncoder`
* `userRepository.existsByEmail()`

#### Format còn sơ sài

Chỉ yêu cầu code Java mà không yêu cầu chú thích hoặc giải thích logic.

### Đánh giá

| Thành phần | Mức độ      |
| ---------- | ----------- |
| Role       | Thiếu       |
| Goal       | Chưa rõ     |
| Context    | Chưa đầy đủ |
| Constraint | Chưa đầy đủ |
| Format     | Cơ bản      |

---

## Kết luận

Phương án B là lựa chọn tối ưu nhất vì đáp ứng đầy đủ 5 thành phần cốt lõi của Prompt Engineering gồm:

* Role
* Goal
* Context
* Constraint
* Format

Nhờ đó AI có thể sinh mã nguồn Java Spring Boot chính xác, đầy đủ nghiệp vụ và đúng định dạng ngay từ lần đầu tiên.

### Xếp hạng

1. B - Tốt nhất
2. C - Khá tốt
3. A - Chưa đạt yêu cầu
