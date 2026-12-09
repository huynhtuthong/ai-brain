# PROJECT PORTFOLIO – DANH MỤC DỰ ÁN

**Owner:** Thông  
**Purpose:** Quản lý tập trung các hệ thống, dự án công nghệ, lộ trình phát triển năng lực và hệ sinh thái sáng tạo nội dung AI.

---

# PHẦN I. CORE SYSTEMS – HỆ THỐNG CHÍNH

## 1. NDT DATA MANAGEMENT SYSTEM

- **Project ID:** NDT-001
- **Project Type:** Business Automation / Data Management
- **Mục tiêu:** Số hóa và tự động hóa công tác quản lý dữ liệu, hồ sơ và chứng chỉ trong lĩnh vực Kiểm tra không phá hủy (NDT).
- **Công cụ chính:** Microsoft Excel 365, Google AppSheet.
- **Phạm vi chức năng:**
  - Quản lý danh mục thiết bị NDT.
  - Quản lý hồ sơ nhân sự.
  - Quản lý chứng chỉ ISO 9712, PCN, CSWIP.
  - Quản lý hồ sơ kiểm tra PAUT, RT, UT, MT, PT.
  - Theo dõi thời hạn chứng chỉ và thiết bị.
  - Cảnh báo các trường hợp sắp hết hạn.
  - Tổng hợp và lập báo cáo quản lý.
- **Nguyên tắc:** Chính xác, nhất quán, có khả năng truy xuất và hạn chế nhập liệu thủ công.
- **Status:** Active / Optimization.
- **Định hướng:** Tiếp tục nâng cấp khả năng tự động hóa và quản lý dữ liệu.

## 2. AI FILM PRODUCTION SYSTEM

- **Project ID:** AIFPS-001
- **Project Type:** AI Software / Film Production Platform
- **Mục tiêu:** Xây dựng hệ thống sản xuất phim AI toàn diện, hỗ trợ cả Live Action và Fantasy/Tiên hiệp.
- **Định hướng kiến trúc đã thống nhất:**
  - Hỗ trợ hai hướng sản xuất: Live Action và Fantasy.
  - Không gian 3D toàn diện.
  - Kiểm soát và tự động hóa quy trình.
  - Thiết kế kiến trúc V1–V3 ngay từ đầu.
  - Triển khai từng module theo lộ trình.
- **Phạm vi chức năng định hướng:**
  1. Project & Production Management.
  2. Script & Story Development.
  3. Character Management.
  4. World Building & Environment.
  5. 3D Asset Management.
  6. Storyboard & Shot Planning.
  7. AI Prompt Engineering.
  8. Image & Video Generation.
  9. Audio & Voice Production.
  10. Timeline & Editing.
  11. Quality Control.
  12. Asset Library & Version Management.
  13. Production Workflow Automation.
- **Công nghệ định hướng:**
  - Frontend: React, TypeScript.
  - Backend: Python, FastAPI.
  - 3D: Unreal Engine, Blender, OpenUSD.
  - Database và Storage: PostgreSQL, IndexedDB, Object Storage.
- **Kiến trúc AI định hướng:**
  - Multi-provider AI Adapter.
  - AI Agent System.
  - Workflow Orchestrator.
  - Rule Engine.
  - QC Engine.
- **Nguyên tắc kiến trúc:**
  - Single Source of Truth.
  - Version Control.
  - Character & World Continuity.
  - Quality Control Gates.
  - Bảo toàn dữ liệu đã được con người xác nhận.
- **Định hướng phiên bản:**
  - V1: Nền tảng sản xuất và quản lý, chuẩn bị kiến trúc dữ liệu cho 3D.
  - V2: Mở rộng sản xuất 3D toàn diện.
  - V3: Hệ thống sản xuất phim AI tự động hóa ở mức cao.
- **Status:** Architecture Design / Module Planning.
- **Related Projects:** CineForge AI, AI Creative Content Production.

Lưu ý: Công nghệ và phạm vi module là định hướng kiến trúc, cần được xác nhận trước khi trở thành yêu cầu triển khai chính thức.

## 3. CINEFORGE AI

- **Project ID:** CINE-001
- **Project Type:** AI Filmmaking Workflow Tool.
- **Mục tiêu:** Xây dựng trung tâm hỗ trợ sản xuất phim AI hoạt động trên Google Flow.
- **Phạm vi chức năng:**
  - Quản lý hồ sơ dự án.
  - Quản lý nhân vật và Character DNA.
  - Quản lý thế giới và bối cảnh.
  - Quản lý kịch bản.
  - Quản lý storyboard.
  - Quản lý Prompt Matrix.
  - Quản lý keyframe và cảnh quay.
  - Hỗ trợ quy trình tạo hình ảnh và video.
  - Quản lý hồ sơ sản xuất.
- **Yêu cầu giao diện:**
  - Ngôn ngữ tiếng Việt.
  - Responsive.
  - Header cố định.
  - Hướng dẫn sử dụng cho từng chức năng.
- **Nguyên tắc phát triển:**
  - Chỉ sửa đúng phạm vi yêu cầu.
  - Không phá vỡ chức năng đang hoạt động.
  - Giữ nguyên dữ liệu và nội dung đã được phê duyệt.
  - Kiểm thử sau mỗi lần cập nhật.
  - Loại bỏ code và thành phần dư thừa sau khi hoàn thành.
- **Quan hệ với AI Film Production System:** Công cụ hỗ trợ quy trình sản xuất phim trên Google Flow, có thể chia sẻ mô hình quản lý dự án và dữ liệu với hệ thống sản xuất phim AI tổng thể.
- **Status:** Development / Iterative Improvement.
- **Related Projects:** AI Film Production System, AI Creative Content Production.

## 4. XK​​IRO AI CHAT

- **Project ID:** XKIRO-001
- **Project Type:** AI Application / API Integration.
- **Mục tiêu:** Thử nghiệm xây dựng ứng dụng trò chuyện AI thông qua API.
- **Công nghệ đã thử nghiệm:**
  - Python 3.14.
  - OpenAI SDK.
  - xKiro API.
  - Qwen model.
- **Thông số môi trường đã thử nghiệm:**
  - Base URL: https://api.xkiro.com/v1
- **Tính năng định hướng:**
  - Chat Completion.
  - Streaming Response.
  - Conversation History.
  - Model Switching.
  - API Integration.
- **Status:** Experimental / Prototype.
- **Related Projects:** AI Integration, Personal AI Knowledge Base.

---

# PHẦN II. LEARNING & DEVELOPMENT – PHÁT TRIỂN NĂNG LỰC

## 5. DATA ANALYST LEARNING PATH

- **Project ID:** LEARN-001
- **Project Type:** Personal Learning / Career Development.
- **Mục tiêu:** Phát triển năng lực phân tích dữ liệu từ nền tảng cơ bản đến chuyên môn cao.
- **Định hướng:** Data + AI + Automation.
- **Lộ trình kỹ năng:**
  1. Excel 365 Advanced.
  2. Power Query.
  3. Power Pivot.
  4. DAX.
  5. Power BI.
  6. SQL & Database.
  7. Python for Data Analysis.
  8. AI & Workflow Automation.
  9. Data Analytics & Decision Intelligence.
- **Phương pháp học:**
  - Học từ nền tảng.
  - Thực hành trên dữ liệu thực tế phù hợp.
  - Xây dựng sản phẩm ứng dụng.
  - Đánh giá kết quả qua bài tập và dự án.
- **Nguyên tắc:** Ưu tiên kiến thức có thể ứng dụng trực tiếp vào công việc.
- **Status:** Long-term Learning & Development.

---

# PHẦN III. CREATIVE CONTENT – HỆ SINH THÁI SÁNG TẠO NỘI DUNG AI

Đây là nhóm hoạt động sáng tạo nội dung, không phải một phần mềm độc lập.

## 6. AI CREATIVE CONTENT ECOSYSTEM

- **Portfolio ID:** CREATIVE-001
- **Portfolio Type:** AI Content Production.
- **Mục tiêu:** Xây dựng hệ sinh thái sáng tạo và sản xuất nội dung số bằng AI.
- **Các lĩnh vực hoạt động:**

### 6.1. AI Film & Video Production
- Phim ngắn bằng AI.
- Phim dài tập bằng AI.
- Tiên hiệp, huyền huyễn, Fantasy, Dark Fantasy.
- Khoa học viễn tưởng.
- Hành động và đời sống.
- Kể chuyện bằng hình ảnh và video AI.

### 6.2. AI Image & Character Creation
- Tạo hình ảnh chân dung.
- Character DNA.
- Character Consistency.
- Environment & World Building.
- AI Lifestyle Photography.
- Cinematic Image Generation.

### 6.3. AI Music Video Production
- Sản xuất MV bằng AI.
- Kết hợp hình ảnh, video và âm nhạc.
- Xây dựng câu chuyện và hình ảnh điện ảnh.
- Duy trì tính nhất quán giữa các cảnh.

### 6.4. AI Viral Content
- Video TikTok.
- YouTube Shorts.
- Instagram Reels.
- Nội dung kể chuyện ngắn.
- Nội dung giải trí và lan truyền.

- **Công cụ:** Google Flow, Veo, Google AI Studio, các mô hình tạo ảnh/video AI, CapCut và các công cụ phù hợp khác.
- **Nguyên tắc sản xuất:**
  - Mỗi sản phẩm có hồ sơ riêng.
  - Quản lý nhân vật, bối cảnh, đạo cụ và diễn biến.
  - Duy trì tính liên tục giữa các cảnh.
  - Chuẩn hóa kịch bản, storyboard, prompt và hậu kỳ.
  - Quản lý phiên bản và trạng thái phê duyệt.
- **Status:** Ongoing / Expanding.

## 7. VIRAL SHORT VIDEO PRODUCTION WORKFLOW

- **Workflow ID:** VSW-001
- **Project Type:** Standardized Production Workflow.
- **Mục tiêu:** Chuẩn hóa quy trình sản xuất video ngắn 60–90 giây cho TikTok, Reels và Shorts.
- **Quy trình 6 giai đoạn:**
  1. Concept Development.
  2. Script Writing.
  3. Storyboard Creation.
  4. Video Prompt Engineering.
  5. Editing Guide.
  6. Final QC & Publishing Preparation.
- **Nguyên tắc:**
  - Mỗi giai đoạn cần được kiểm tra và phê duyệt.
  - Chỉ chuyển sang giai đoạn tiếp theo khi giai đoạn trước đã được duyệt.
  - Không tự ý thay đổi nội dung đã khóa.
  - Bảo đảm tính liên tục của nhân vật và bối cảnh.
  - Kiểm tra chất lượng trước khi xuất bản.
- **Status:** Workflow Standardized / Testing.
- **Belongs To:** AI Creative Content Ecosystem.
- **Related Projects:** AI Film Production System, CineForge AI.

---

# PHẦN IV. QUẢN LÝ DỰ ÁN THÀNH PHẦN

Các sản phẩm cụ thể được tạo ra từ hệ sinh thái sáng tạo AI không được liệt kê thành dự án hệ thống độc lập.

Mỗi sản phẩm có hồ sơ riêng trong:

`creative-projects/`

Ví dụ:

- Phàm Nhân Nghịch Mệnh.
- Các phim tiên hiệp mới.
- Các dự án Fantasy và Dark Fantasy.
- Các MV ca nhạc AI.
- Các video kể chuyện.
- Các dự án hình ảnh và nhân vật AI.

Mỗi dự án thành phần cần có:
- Project ID riêng.
- Project Configuration.
- Character & Environment Profile.
- Script.
- Storyboard.
- Prompt Library.
- Production Log.
- Version History.
- QC & Approval Status.

Không giới hạn số lượng dự án thành phần. Có thể tạo mới bất cứ lúc nào mà không phải thay đổi danh mục dự án hệ thống.

---

# PHẦN V. QUY TẮC QUẢN LÝ DANH MỤC

## 1. Phân biệt loại đối tượng

- System Project: Hệ thống hoặc ứng dụng độc lập.
- Learning Path: Lộ trình phát triển năng lực.
- Portfolio: Nhóm hoạt động hoặc lĩnh vực sáng tạo.
- Workflow: Quy trình chuẩn có thể tái sử dụng.
- Project Instance: Sản phẩm hoặc dự án thành phần cụ thể.

## 2. Quy tắc trạng thái

Sử dụng các trạng thái thống nhất:

- Proposed: Đề xuất.
- Planning: Đang lập kế hoạch.
- Architecture Design: Thiết kế kiến trúc.
- Development: Đang phát triển.
- Active: Đang vận hành.
- Optimization: Đang tối ưu.
- Experimental: Thử nghiệm.
- On Hold: Tạm dừng.
- Completed: Hoàn thành.
- Archived: Lưu trữ.

## 3. Quy tắc cập nhật

Mỗi dự án cần được cập nhật khi có thay đổi quan trọng:

- Status.
- Current Version.
- Last Updated.
- Next Action.
- Major Decisions.
- Related Projects.

Không tự ý thay đổi trạng thái dự án nếu chưa có căn cứ.

## 4. Nguyên tắc mở rộng

- Không giới hạn số lượng dự án mới.
- Không đưa sản phẩm thành phần vào danh mục hệ thống chính.
- Không tạo dự án trùng chức năng nếu chưa đánh giá quan hệ với dự án hiện có.
- Khi một workflow phát triển thành phần mềm độc lập, có thể tách thành System Project.
- Khi một dự án kết thúc, chuyển trạng thái thay vì xóa lịch sử.
