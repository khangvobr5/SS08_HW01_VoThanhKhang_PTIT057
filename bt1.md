Bạn là Senior Java Developer tại SecureBank.

Hãy viết class TransactionParser bằng Java 17 sử dụng Jackson ObjectMapper để đọc danh sách giao dịch từ một chuỗi Raw JSON.

Input:
Raw JSON chứa các trường:
- id
- amount
- status
- transactionDate

Dữ liệu có thể chứa lỗi:
- id rỗng hoặc null
- amount là chuỗi "abc"
- amount <= 0
- status khác SUCCESS hoặc FAILED
- transactionDate sai định dạng

Output:
Danh sách List<TransactionDTO>

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
){}

Yêu cầu:
- Sử dụng Jackson ObjectMapper.
- amount phải > 0.
- status chỉ nhận SUCCESS hoặc FAILED.
- Nếu dữ liệu không hợp lệ thì bỏ qua bản ghi.
- Ghi log lỗi nhưng không làm dừng chương trình.
- Trả về danh sách các giao dịch hợp lệ.
- Không bao giờ trả về null.

Trước khi viết code:
Bước 1: Phân tích các trường hợp dữ liệu lỗi có thể xảy ra.
Bước 2: Mô tả thuật toán xử lý.
Bước 3: Dry-run với dữ liệu hợp lệ và không hợp lệ.
Bước 4: Sinh mã nguồn Java 17 hoàn chỉnh cho TransactionDTO và TransactionParser.
