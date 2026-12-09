# AI-BRAIN — PERSONAL KNOWLEDGE BASE

Kho tri thức cá nhân dùng chung cho các AI trợ lý, được xây dựng để lưu trữ, tổ chức và tái sử dụng thông tin về hồ sơ cá nhân, mục tiêu, dự án, quy trình làm việc và kinh nghiệm tích lũy.

## 1. Mục đích

`ai-brain` đóng vai trò là nguồn tham chiếu tri thức tập trung, giúp các AI:

- Hiểu bối cảnh, mục tiêu và định hướng phát triển của chủ sở hữu.
- Tiếp nối công việc giữa các phiên làm việc và các công cụ AI khác nhau.
- Sử dụng thống nhất các quy trình và nguyên tắc đã được xác nhận.
- Hạn chế việc hỏi lại thông tin đã có hoặc đưa ra đề xuất trái với quyết định trước đó.

**Lưu ý:** Đây là kho lưu trữ tri thức, không phải hệ thống tự động đồng bộ với mọi AI. Việc truy cập phụ thuộc vào khả năng kết nối và quyền được cấp cho từng công cụ.

## 2. Cấu trúc tài liệu

| File | Chức năng |
|---|---|
| [AGENTS.md](AGENTS.md) | Quy tắc và hướng dẫn làm việc chung cho AI |
| [profile.md](profile.md) | Hồ sơ cá nhân, năng lực và mục tiêu |
| [preferences.md](preferences.md) | Phong cách giao tiếp và cách trình bày mong muốn |
| [projects.md](projects.md) | Danh mục dự án và trạng thái triển khai |
| [workflows.md](workflows.md) | Các quy trình làm việc đã chuẩn hóa |
| [learnings.md](learnings.md) | Nhật ký quyết định, kinh nghiệm và bài học |

Các dự án hoặc sản phẩm cụ thể có thể được quản lý trong những thư mục riêng, thay vì đưa toàn bộ nội dung chi tiết vào `projects.md`.

## 3. Thứ tự tiếp nhận tri thức

Khi bắt đầu làm việc với kho `ai-brain`, AI thực hiện theo thứ tự:

1. Đọc `AGENTS.md` để nắm quy tắc làm việc.
2. Đọc `profile.md` và `preferences.md` để hiểu bối cảnh và cách phối hợp.
3. Đọc `projects.md` để xác định dự án liên quan.
4. Đọc `workflows.md` nếu yêu cầu có quy trình tương ứng.
5. Tra cứu `learnings.md` khi cần kiểm tra quyết định hoặc kinh nghiệm trước đây.

**Không cần đọc toàn bộ kho trong mọi yêu cầu.** Chỉ truy xuất những tài liệu liên quan trực tiếp đến công việc đang thực hiện.

## 4. Nguyên tắc sử dụng thông tin

- Ưu tiên thông tin đã được chủ sở hữu xác nhận.
- Phân biệt rõ dữ kiện, đề xuất, giả định và thông tin chưa được kiểm chứng.
- Không tự ý biến đề xuất thành quyết định đã được phê duyệt.
- Khi phát hiện thông tin mâu thuẫn hoặc lỗi thời, cần chỉ ra và đề nghị xác nhận.
- Không tự ý thay đổi nội dung đã được phê duyệt.
- Không tự suy diễn rằng một dự án đã hoàn thành nếu chưa có căn cứ.
- Khi sử dụng thông tin từ kho, cần chú ý trạng thái và thời điểm cập nhật nếu có.

## 5. Nguyên tắc cập nhật và bảo toàn tri thức

Khi có thông tin mới hoặc thay đổi quan trọng:

- Cập nhật đúng tài liệu có chức năng tương ứng.
- Giữ nguyên những nội dung không thuộc phạm vi thay đổi.
- Không xóa quyết định cũ nếu chúng cần thiết để truy vết lịch sử.
- Ghi nhận những quyết định quan trọng và lý do thay đổi trong `learnings.md`.
- Những nội dung quan trọng cần được chủ sở hữu xác nhận trước khi xem là thông tin chính thức.
- Sau khi cập nhật, kiểm tra lại tính nhất quán giữa các tài liệu liên quan.

## 6. Bảo mật thông tin

Không đưa vào kho những thông tin nhạy cảm hoặc dữ liệu không được phép chia sẻ, bao gồm:

- Mật khẩu, API key, access token và thông tin đăng nhập.
- Dữ liệu nội bộ công ty, khách hàng, nhân sự hoặc đối tác khi chưa được phép.
- Hồ sơ cá nhân nhạy cảm và tài liệu mật.
- Tệp dữ liệu gốc có chứa thông tin cần bảo vệ.

Ưu tiên sử dụng kho GitHub ở chế độ **Private** và chỉ cấp quyền truy cập cho những công cụ, tài khoản thực sự cần thiết.

## 7. Nguyên tắc cốt lõi

`ai-brain` là nguồn tri thức tham chiếu chung, hỗ trợ AI làm việc nhất quán và có tính kế thừa.

AI có thể phân tích, phản biện, đề xuất và cải thiện nội dung; tuy nhiên, không được tự ý thay đổi các quyết định hoặc thông tin đã được chủ sở hữu phê duyệt.

**Mục tiêu dài hạn: Xây dựng một hệ thống tri thức cá nhân có cấu trúc, có khả năng mở rộng và có thể tái sử dụng giữa nhiều AI trợ lý.**
