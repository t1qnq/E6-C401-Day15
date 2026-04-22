# Phân tích Chi tiết: Hospital Clinical Support Assistant (AI Agent)

Tài liệu này hệ thống hóa toàn bộ nội dung từ bản brainstorm về trợ lý AI hỗ trợ lâm sàng và hành chính trong môi trường bệnh viện.

---

## 🏗️ Kiến trúc Tổng quan (Architecture Layers)

Hệ thống được thiết kế theo các lớp từ giao diện đến hạ tầng dữ liệu:

1.  **UI Layer**: Giao diện Chat (Chat Interface) và Bảng điều khiển (Dashboard).
2.  **Agent Orchestrator**: Sử dụng LangGraph hoặc AutoGen để điều phối luồng xử lý (Router + Planner).
3.  **RBAC Middleware**: Lớp kiểm soát quyền truy cập dựa trên vai trò (Role-Based Access Control) trước khi thực hiện truy vấn.
4.  **RAG Pipeline**: Luồng xử lý Retrieval (Truy xuất) → Rerank (Tái xếp hạng) → Generate (Tạo phản hồi).
5.  **De-ID Layer**: Lớp ẩn danh hóa thông tin định danh (PII) trước khi gửi dữ liệu lên Cloud API.
6.  **Data Sources**: Kết nối với hệ thống HIS/EMR, Vector Database và Kho lưu trữ tài liệu (Document Store).

---

## 🏥 1. Bài toán Thực sự (Problem & Core Solution)

### Pain Points Hiện tại
*   **Cổ chai thông tin**: Bác sĩ mất 15–20 phút mỗi lần tra cứu bệnh án trong hệ thống HIS/EMR cồng kềnh.
*   **Quy trình rời rạc**: Nhân viên tiếp nhận phải ghi nhớ hơn 50 loại biểu mẫu bảo hiểm khác nhau.
*   **Giao ca mất thông tin**: Điều dưỡng thường bỏ sót các chỉ số theo dõi quan trọng khi bàn giao ca.
*   **Tìm kiếm thủ công**: Phải tìm bằng mã bệnh nhân, không thể truy vấn bằng ngôn ngữ tự nhiên.

### Giải pháp Cốt lõi: Intelligent Retrieval Layer
*   **Hỏi-đáp tức thì**: Trả lời nhanh các câu hỏi như "Bệnh nhân có dị ứng thuốc gì?" trong dưới 3 giây.
*   **Tóm tắt thông minh**: Tóm tắt hồ sơ bệnh án dài thành các đầu dòng súc tích cho bác sĩ trực.
*   **Hướng dẫn quy trình**: Giải đáp các thủ tục hành chính (ví dụ: quy trình chuyển viện).
*   **Điền biểu mẫu tự động**: Hỗ trợ điền thông tin bệnh nhân vào các mẫu BHYT phổ biến.

### 🚧 Giới hạn của MVP (Constraints)
*   **KHÔNG chẩn đoán bệnh**: Tuyệt đối không gợi ý phác đồ điều trị để tránh rủi ro y khoa và pháp lý.
*   **KHÔNG ra y lệnh**: Không tự động tạo đơn thuốc hay chỉ định xét nghiệm.
*   **KHÔNG thay thế bác sĩ**: Luôn định vị là trợ lý hỗ trợ quyết định của con người.
*   **CHỈ hỗ trợ hành chính**: Tập trung vào tóm tắt, tra cứu và hướng dẫn quy trình nội bộ.

---

## ☁️ 2. Mô hình Triển khai (Cloud / On-prem / Hybrid)

### On-Premise (Bắt buộc cho dữ liệu định danh - PII)
*   **Dữ liệu**: Database HIS/EMR và thông tin bệnh nhân lưu tại máy chủ nội bộ.
*   **Mô hình**: Chạy các LLM Local nhỏ (Llama 3 8B, Qwen 2.5 7B).
*   **RAG**: Sử dụng mô hình Embedding (BGE-M3, Multilingual-E5) và Vector DB (Qdrant, Milvus) self-hosted.

### Cloud (Chỉ dành cho dữ liệu đã ẩn danh hóa)
*   **Mô hình lớn**: Sử dụng Gemini 1.5 Pro hoặc GPT-4o cho các tác vụ phân tích phức tạp.
*   **Dịch vụ bổ trợ**: Dịch thuật tài liệu quốc tế và OCR (Google Document AI) xử lý hình ảnh.
*   **Giám sát**: Sử dụng các công cụ SaaS như LangSmith, Datadog để quản lý hiệu suất.

### Lớp De-identification (Lớp Bảo mật)
*   **NER Pipeline**: Tự động phát hiện và thay thế Tên, CCCD, SĐT bằng token giả.
*   **Audit Log**: Ghi lại lịch sử dữ liệu gửi ra ngoài để đảm bảo tuân thủ (compliance).
*   **Data Vault**: Bản đồ ánh xạ token-to-real chỉ tồn tại on-premise.

---

## 🔐 3. Ràng buộc Enterprise (Enterprise Constraints)

### RBAC - Phân quyền chi tiết
*   **Bác sĩ**: Xem toàn bộ bệnh án bệnh nhân phụ trách.
*   **Điều dưỡng**: Xem chỉ số sinh tồn, lịch y lệnh (không xem hồ sơ nhạy cảm như HIV/Tâm lý).
*   **Nhân viên tiếp nhận**: Chỉ xem thông tin hành chính và biểu mẫu.
*   **Bác sĩ trực**: Quyền truy cập tạm thời khi được chuyển giao ca.

### Tích hợp hệ thống Legacy
*   **HL7 FHIR R4**: Sử dụng chuẩn trao đổi dữ liệu y tế quốc tế.
*   **Kết nối DB**: Đọc trực tiếp từ HIS qua read-only replica nếu không có API.
*   **Đồng bộ**: Pipeline ETL đồng bộ dữ liệu sang Vector DB định kỳ 15 phút hoặc real-time.

### Kiểm soát ảo giác (Hallucination Control)
*   **Strict RAG Grounding**: Bắt buộc trả lời "Không tìm thấy" nếu dữ liệu không có trong hệ thống.
*   **Trích dẫn (Citation)**: Mọi câu trả lời phải kèm nguồn (Bệnh án số, ngày, bác sĩ ghi).
*   **Confidence Score**: Hiển thị mức độ tin cậy của câu trả lời.

---

## 💰 4. Chi phí & Lộ trình Phát triển

### Giai đoạn MVP (200M – 500M VND | 3–6 tháng)
*   **Hạ tầng**: Thuê GPU A100/H100 (~30-50M/tháng).
*   **Nhân sự**: 1-2 AI Engineer (RAG logic) + 1 Backend Engineer (Integration).
*   **Chuyên gia**: Bác sĩ/Điều dưỡng review kết quả (part-time).

### Giai đoạn Growth (1 – 5 tỷ VND | Scale-up)
*   **Hạ tầng**: Cluster nhiều node GPU, Load Balancer, Multi-AZ cho uptime 99.99%.
*   **Chuyên môn**: Fine-tuning mô hình riêng cho từng chuyên khoa (Tim mạch, Nhi, Ung bướu).
*   **Bảo mật**: Kiểm định ISO 27001 / HIPAA và Penetration testing.

---

## ⚙️ 5. Chiến lược Tối ưu Chi phí

1.  **RAG thay vì Fine-tuning**:
    *   Cập nhật kiến thức mới bằng cách nạp vào Vector DB (không cần retrain).
    *   Chi phí: ~$0.01/query so với hàng chục ngàn USD nếu fine-tune liên tục.
2.  **LLM Routing (Model Cascading)**:
    *   **Tier 1**: Model nhỏ local (Llama 8B) cho FAQ đơn giản.
    *   **Tier 2**: Model trung bình (Gemini Flash) cho tóm tắt ngắn.
    *   **Tier 3**: Model lớn (GPT-4o) cho phân tích bệnh án phức tạp.
3.  **Semantic Caching**:
    *   Lưu trữ kết quả các câu hỏi tương tự để tái sử dụng, giảm 40-60% số lần gọi LLM API.

---

## 🛡️ 6. Vận hành & Độ tin cậy (Reliability)

*   **Human-in-the-Loop (HITL)**: Bác sĩ phải bấm "Xác nhận" trước khi AI lưu tóm tắt vào hồ sơ.
*   **Observability**: Trace toàn bộ luồng xử lý qua LangSmith để debug và theo dõi latency P95.
*   **High Availability**: Hệ thống tự động fallback về tìm kiếm truyền thống nếu module AI gặp sự cố.
*   **Regression Test**: Bộ 500 câu hỏi "Golden Set" để kiểm tra chất lượng trước mỗi lần deploy model mới.

---

## 🏆 7. Định hướng Phase 2 (Track Fit)

*   **Track A - AI Application (5/5★)**: Tập trung xây dựng sản phẩm hoàn chỉnh, demo được luồng dữ liệu thực tế từ HIS.
*   **Track B - AI PM (4/5★)**: Tập trung vào nghiên cứu người dùng, chỉ số North Star và lộ trình sản phẩm.
*   **Track C - Infrastructure (4/5★)**: Tập trung sâu vào pipeline xử lý dữ liệu, lớp ẩn danh hóa và benchmark RAG.

---

## 📊 Thông số Key (Quick Stats)
*   **Chi phí MVP**: 200M – 500M VND.
*   **Độ trễ mục tiêu**: < 3 giây.
*   **Uptime SLA**: 99.9%.
*   **Tỉ lệ Cache**: 40 – 60%.
*   **Chẩn đoán**: 0 (Tuyệt đối không thực hiện).
