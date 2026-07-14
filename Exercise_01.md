# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án lựa chọn

**Chọn: Phương án B - Khởi tạo workspace trong Antigravity, index toàn bộ thư mục Guai-api và yêu cầu AI phân tích luồng Checkout để sinh tài liệu SRS.**

---

## Lý do lựa chọn Phương án B

### 1. Có đầy đủ ngữ cảnh của toàn hệ thống

- Antigravity index toàn bộ source code của dự án.
- AI có thể truy cập đồng thời Controller, Service, Repository, Security Filter và các thành phần liên quan.
- Không bị giới hạn trong phạm vi một file hoặc một đoạn code riêng lẻ.

### 2. Truy vết được toàn bộ luồng nghiệp vụ

- Có khả năng theo dõi luồng xử lý từ endpoint `/api/v1/checkout`.
- Xác định được các service được gọi.
- Xác định được các bước truy xuất dữ liệu.
- Phân tích được các bước xác thực và phân quyền thông qua JWT Security Filter.
- Hiểu được các trường hợp ngoại lệ phát sinh trong quá trình thanh toán.

### 3. Phù hợp với mục tiêu tài liệu hóa SRS

- Chuyển đổi từ logic lập trình sang mô tả nghiệp vụ.
- Có thể tổng hợp thành:
  - Pre-conditions
  - Main Flow
  - Exception Flow
- Giúp tạo tài liệu ở góc nhìn Business/System Analyst thay vì chỉ giải thích code.

### 4. Hạn chế tối đa Context Loss

- Toàn bộ repository đã được AI lập chỉ mục.
- Không cần copy thủ công từng đoạn code.
- Không phụ thuộc vào việc người dùng chọn đúng hay thiếu file.
- Giảm nguy cơ bỏ sót logic nghiệp vụ.

### 5. Khai thác đúng sức mạnh của Antigravity trong Session 10

- Repository-level Analysis.
- Reverse Engineering hệ thống.
- System Documentation.
- Phân tích luồng xử lý xuyên nhiều tầng kiến trúc.

---

## Lý do loại trừ Phương án A (VSCode + GitHub Copilot)

### 1. Chỉ phân tích được từng phần nhỏ của hệ thống

- Copilot chủ yếu hiểu đoạn code được chọn.
- Khó nhìn thấy toàn bộ luồng xử lý xuyên nhiều lớp.

### 2. Người dùng phải tự tổng hợp kết quả

- Phải đọc từng file riêng lẻ.
- Phải tự ghép các kết quả phân tích lại với nhau.
- Tốn thời gian và dễ sai sót.

### 3. Dễ bỏ sót logic nghiệp vụ

- Có thể không phát hiện được các xử lý nằm ở:
  - JWT Filter
  - Validation
  - Exception Handler
  - Security Configuration

### 4. Không tối ưu cho tài liệu hóa hệ thống

- Mạnh về giải thích và sinh code.
- Không phải công cụ tối ưu để phân tích toàn bộ codebase và sinh tài liệu SRS.

---

## Lý do loại trừ Phương án C (Copy code vào ChatGPT/Gemini)

### 1. Nguy cơ Context Loss rất cao

- AI chỉ nhìn thấy các file được cung cấp.
- Không nhìn thấy toàn bộ hệ thống.
- Dễ thiếu thông tin quan trọng.

### 2. Phụ thuộc vào việc chọn file của người dùng

- Nếu thiếu một file liên quan, AI sẽ phân tích sai hoặc không đầy đủ.
- Các điều kiện xác thực, phân quyền hoặc xử lý lỗi có thể bị bỏ sót.

### 3. Giới hạn kích thước ngữ cảnh

- Dự án lớn không thể copy toàn bộ source code vào cửa sổ chat.
- AI chỉ phân tích được một phần của hệ thống.

### 4. Không có khả năng tự khám phá dependency

- Không thể tự truy vết các class liên quan.
- Không thể tự tìm các lời gọi hàm hoặc luồng xử lý nằm ngoài phần code được dán vào.

---

## Kết luận

Phương án B là lựa chọn tối ưu nhất vì cung cấp đầy đủ ngữ cảnh của toàn bộ repository, cho phép AI truy vết chính xác luồng Checkout từ Controller đến Security Filter, giảm thiểu thất thoát ngữ cảnh (Context Loss) và tạo ra tài liệu SRS đầy đủ, chính xác hơn so với hai phương án còn lại.