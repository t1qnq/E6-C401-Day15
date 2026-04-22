# Phân tích Triển khai & Chi phí: Hospital Clinical Support Assistant

**Mục tiêu:** Bệnh viện muốn dùng AI để hỗ trợ tóm tắt hồ sơ, hướng dẫn quy trình nội bộ và trả lời các câu hỏi hành chính.

---

## 📋 Worksheet 0: Bối cảnh và Giá trị

- Hiện nay thời gian mà bác sĩ/các nhân viên y tế dùng để tra cứu bệnh án thủ công đang tốn khá nhiều thời gian đồng thời các bệnh nhân chưa được giải đáp thắc mắc đúng lúc, bắt buộc phải gặp bác sĩ hoặc tìm kiếm thông tin tràn lan trên mạng. Sản phẩm này ra đời hướng đến 2 mục đích :
  - Giảm 20-30% tổng thời gian cần thiết để bác sĩ/nhân viên y tế làm tra cứu hoặc làm các thủ tục y tế
  - Hỗ trợ bệnh nhân giải đáp các thắc mắc một cách nhanh chóng, có thể là ngay lập tức (<5m) dựa trên tình trạng bệnh án (có sự kiểm chứng của bác sĩ nếu cần)

- Theo kết quả nghiên cứu từ bài báo từ trang ‘Annals of Internal Medicine’ hiện nay các bác sĩ tốn khoảng 37 - 49,2% thời gian làm việc để xử lí các tác vụ hồ sơ, đồng thời theo thông tư số 46-2018 TT-BYT, nước ta đang đẩy mạnh triển khai hệ thống bệnh án điện tử và nhìn theo góc độ thực tế, y tế Việt Nam có số lượng bệnh nhân rất đông. Chính vì những lí do trên, nhóm tin rằng hệ thống ‘

**Nguồn lực y tế của Việt Nam vẫn còn mỏng hơn trên đầu dân số.**
Năm 2025, Việt Nam đạt tương đương 1,5 bác sĩ và 3,45 giường/1.000 dân (1), không tới 1 nửa mức trung bình của OECD năm 2023 là 3,9 bác sĩ và 4,2 giường/1.000 dân (2-3).

Bệnh viện ở Việt Nam, theo WHO, đang tiếp nhận hơn 50% tổng lượt khám chữa bệnh và tiêu thụ hơn 95% chi tiêu bảo hiểm y tế (4) -> ///cho thấy áp lực rất lớn đang dồn lên tuyến bệnh viện.

Thời lượng thăm khám trung bình một bệnh viện tuyến quốc gia ghi nhận tổng thời gian chờ ngoại trú trung bình 104,1 phút (5); một khảo sát khác tại khoa khám ngoại trú ghi nhận thời gian tư vấn/khám trung bình khoảng 9,3 phút (6). Trong khi đó, tổng quan quốc tế của BMJ Open trên 67 quốc gia cho thấy thời lượng khám ban đầu trung bình có thể lên tới 22,5 phút ở Thụy Điển (7); nghiên cứu tại Anh ghi nhận khám GP mặt đối mặt trung bình 9,24 phút (8).

-> bác sĩ Việt Nam đang làm việc trong môi trường đông bệnh nhân, thời gian chờ dài, và thời gian tiếp xúc chuyên môn dễ bị nén, nên các phần mềm AI hỗ trợ hành chính có thể tạo ra lợi ích rất rõ rệt.

> **e.g.** nếu một bác sĩ khám 40 bệnh nhân/ngày và AI giúp tiết kiệm chỉ 2 phút hồ sơ mỗi ca, thì sẽ giải phóng khoảng 80 phút/ngày để bác sĩ dành thêm cho khám bệnh, giải thích điều trị, hoặc rà soát bệnh án phức tạp.

Hospital Clinical Support Assistant của nhóm sẽ mang được đóng góp đến xã hội, chính vì vậy mà cần phải được mang ra phân tích deployment và cost một cách kĩ càng.

### Tài liệu tham khảo
1. Vietnam News. Health sector posts strong 2021–2025 gains, gears up for breakthrough reforms in 2026. 31 Dec 2025.
2. OECD. Doctors (overall number and distribution): Health at a Glance 2025. OECD Publishing, 2025. Dùng cho mốc so sánh bác sĩ/1.000 dân của OECD.
3. OECD. Hospital beds and occupancy: Health at a Glance 2025. OECD Publishing, 2025. Dùng cho mốc so sánh giường bệnh/1.000 dân của OECD.
4. World Health Organization (WHO) Vietnam. Hospitals in Viet Nam. Dùng cho nhận định rằng bệnh viện ở Việt Nam tiếp nhận hơn 50% lượt khám chữa bệnh và tiêu thụ hơn 95% chi tiêu bảo hiểm y tế.
5. Nguyen STT, et al. Waiting time in the outpatient clinic at a national hospital in Vietnam. 2018. Dùng cho số liệu thời gian chờ ngoại trú trung bình 104,1 phút tại một bệnh viện tuyến quốc gia ở Việt Nam.
6. Nhung PTM. The Outpatient Department of Cho Ray Hospital. Thesis, 2019. Dùng cho số liệu thời gian khám/tư vấn trung bình khoảng 9,3 phút.
7. Irving G, et al. International variations in primary care physician consultation time: a systematic review of 67 countries. BMJ Open. 2017. Dùng cho so sánh quốc tế, gồm mốc 22,5 phút ở Thụy Điển và nhận định ở Mỹ trung bình trên 20 phút.
8. Stevens S, et al. Patient-level and practice-level factors associated with consultation duration: a cross-sectional analysis of over one million consultations in English primary care. BMJ Open. 2017. Dùng cho số liệu thời gian khám GP trực tiếp trung bình 9,24 phút ở Anh.

**Tại sao bài toán này cần ptich deployment & cost:** vì hệ thống ứng dụng trong bệnh viện ngoài tốc độ phản hồi nhanh nhằm mục tiêu tiết kiệm thời gian, còn phải mang tính chính xác (thông tin ít sai lệch) cao; Số lượng bệnh nhân lớn + hệ thống bệnh viện đa tuyến -> kiểm soát cost để tránh gây gánh nặng cho hoạt động của bệnh

---

## 🏥 Worksheet 1: Deployment & Ràng buộc

**1. Bối cảnh:** Môi trường bệnh viện, nơi có quy định quản lý cực kỳ khắt khe, áp lực thời gian lớn và quy trình phức tạp. Người dùng: Bao gồm cả nhóm có chuyên môn cao (bác sĩ, điều dưỡng cần tóm tắt bệnh án chính xác tuyệt đối) và nhóm không có chuyên môn y tế (bệnh nhân cần hỏi đáp thủ tục hành chính, tình trạng cơ bản).

**2. Loại dữ liệu:**
*   **Dữ liệu y tế (Lâm sàng):** Hồ sơ bệnh án điện tử (EMR/EHR), kết quả xét nghiệm, lịch sử khám chữa bệnh, toa thuốc.
*   **Dữ liệu cá nhân (PII):** Tên tuổi, căn cước công dân, địa chỉ, bảo hiểm y tế.
*   **Dữ liệu vận hành:** Các quy trình nội bộ, sổ tay hướng dẫn của bệnh viện, lịch trực, quy trình thanh toán/bảo hiểm.

**3. Mức độ nhạy cảm dữ liệu:**
*   **Mức độ:** Cực kỳ cao (Mức độ cao nhất). 
*   **Lý do:** Đây là Dữ liệu Y tế Cá nhân (PHI - Protected Health Information). Bất kỳ sự rò rỉ nào cũng vi phạm nghiêm trọng luật bảo vệ quyền riêng tư, gây thiệt hại lớn về danh tiếng và tài chính cho bệnh viện.

**4. 3 ràng buộc enterprise lớn nhất:**
*   **Bảo mật & Tính tuân thủ:** Dữ liệu bệnh án tuyệt đối không được phép đưa ra các API Public Cloud (như OpenAI hay Google Gemini bản public) nếu không có các thỏa thuận bảo mật chuyên biệt. Bắt buộc phải có Audit trail (lưu vết) để biết ai đã hỏi AI thông tin gì, và AI đã lấy nguồn từ đâu ra để trả lời.
*   **Rủi ro Ảo giác & Trách nhiệm pháp lý:** Nếu AI trả lời sai (ví dụ: tóm tắt sai liều lượng thuốc, hoặc hướng dẫn sai quy trình cấp cứu), bệnh nhân là người bị ảnh hưởng trực tiếp đến sức khỏe, sau đó là bác sĩ và bệnh viện chịu trách nhiệm pháp lý. Bắt buộc phải có cơ chế Human-in-the-loop (bác sĩ duyệt lại).
*   **Tích hợp hệ thống cũ:** Các bệnh viện thường đang dùng hệ thống quản lý (HIS, LIS, PACS) rất cồng kềnh và cũ. Hệ thống AI không thể đứng độc lập mà phải tích hợp mượt mà vào workflow hiện hành của y bác sĩ mà không làm chậm hệ thống chính.

**5. Chọn Hybrid:**
*   **Lý do 1 (Đảm bảo bảo mật tối đa cho dữ liệu nhạy cảm):** Phần On-premises sẽ được dùng để xử lý tính năng "tóm tắt hồ sơ bệnh án". Dữ liệu y tế nhạy cảm không bao giờ phải rời khỏi tường lửa của tổ chức
*   **Lý do 2 (Tối ưu chi phí và khả năng mở rộng):** Phần Public Cloud sẽ được dùng để chạy tính năng "trả lời câu hỏi hành chính, quy trình nội bộ" cho bệnh nhân. Dữ liệu này không nhạy cảm, sử dụng Cloud giúp hệ thống dễ dàng chịu tải cao khi có hàng ngàn bệnh nhân truy cập hỏi đáp cùng lúc mà không cần đầu tư phần cứng máy chủ khổng lồ tại bệnh viện.

---

## 💰 Worksheet 2: Lưu lượng & Ước lượng Chi phí

**1. Ước lượng số User, Request và Peak Traffic**
Giả định cho một bệnh viện tuyến tỉnh/thành phố quy mô vừa:
*   **Số User/ngày:** Khoảng 2,500 người. Bao gồm ~500 nhân viên y tế (Bác sĩ, điều dưỡng) và ~2,000 lượt bệnh nhân tương tác qua portal/kiosk.
*   **Request/ngày:** 
    * Luồng On-prem (Nhân viên y tế): ~500 user x 15 lượt tra cứu bệnh án = 7,500 requests.
    * Luồng Cloud (Bệnh nhân): ~2,000 user x 3 câu hỏi thủ tục = 6,000 requests.
    * Tổng cộng: ~13,500 requests/ngày.
*   **Peak Traffic (Lưu lượng đỉnh):** Vô cùng khắc nghiệt. Sẽ tập trung vào 7h00 - 9h00 sáng (Bệnh nhân ồ ạt xếp hàng đăng ký khám & Bác sĩ giao ban, đọc bệnh án hàng loạt). Đỉnh điểm có thể lên tới 300 - 500 concurrent requests (truy vấn đồng thời).

**2. Ước lượng Input/Output Tokens (Chỉ tính cho luồng LLM API Cloud)**
Vì luồng On-prem chạy model local không tốn phí API, chúng ta chỉ tính tiền token cho luồng Bệnh nhân hỏi đáp trên Cloud:
*   **Input Tokens:** Các tài liệu quy trình, hướng dẫn bảo hiểm (đã được RAG trích xuất) đưa vào prompt. Ước tính 1,000 - 1,500 tokens/request.
*   **Output Tokens:** Câu trả lời cho bệnh nhân cần ngắn gọn, dễ hiểu. Ước tính 150 - 300 tokens/request.
*   **Chi phí ước tính:** Với ~6,000 requests/ngày dùng Gemini Flash hoặc GPT-4o-mini, chi phí token API thực tế chỉ loanh quanh khoảng $5 - $10/ngày. Rất rẻ.

**3. Liệt kê các lớp Cost của hệ thống:**
*   **Compute (Chi phí tính toán):** Tiền thuê/khấu hao Server GPU nội bộ để chạy Local LLM (xử lý tóm tắt bệnh án chứa PHI) và chạy Embedding Model.
*   **Token API:** Trả cho Public Cloud (OpenAI/Google) xử lý câu hỏi của bệnh nhân.
*   **Storage (Lưu trữ):** Vector Database nội bộ và đặc biệt là hệ thống Audit Logging (lưu vết toàn bộ lịch sử hỏi-đáp để phục vụ thanh tra y tế trong 5-10 năm).
*   **Human Review:** Lương trả cho các bác sĩ/chuyên gia để định kỳ đánh giá mức độ chính xác của AI và gán nhãn dữ liệu.
*   **Maintenance & MLOps:** Chi phí bản quyền cho các công cụ giám sát (LangSmith, Datadog) và lương kỹ sư vận hành duy trì SLA 99.9%.

**4. Tính sơ bộ Cost ở mức MVP (Phục vụ 1 khoa nội trú)**
*   **Compute On-prem:** Thuê 1 server GPU vừa phải (VD: 1x RTX A6000) ->~20-30 triệu VNĐ/tháng.
*   **Cloud API Token:** Lưu lượng bệnh nhân thử nghiệm ít -> ~2-3 triệu VNĐ/tháng.
*   **Storage & Tooling:** Vector DB Open-source + Tooling bản Starter -> ~5 triệu VNĐ/tháng.
*   **Tổng Infra Cost** (chưa tính lương Dev & Bác sĩ review): Khoảng 30 - 40 triệu VNĐ/tháng. Đây là mức chi phí cực kỳ hợp lý để trình Ban giám đốc bệnh viện phê duyệt POC .

**5. Khi User tăng 5x - 10x, phần nào tăng mạnh nhất?**
*   **Phần tăng mạnh nhất:** Compute On-prem và Storage Logging.
*   **Lý do:** Khi mở rộng toàn bệnh viện, 1 server GPU không thể gánh được Peak Traffic lúc 7h sáng. Nhóm bắt buộc phải xây dựng cụm Cluster (nhiều máy chủ), có Load Balancer và hệ thống High-Availability (dự phòng sập nguồn). Chi phí từ vài chục triệu sẽ nhảy vọt lên tiền tỷ (CapEx). Đồng thời, dung lượng ổ cứng để lưu Audit Log tuân thủ luật pháp sẽ phình to theo cấp số nhân.

**Các câu hỏi đánh giá Cost:**
1.  **Cost driver lớn nhất của hệ thống là gì?** Cost driver lớn nhất không phải là phí API, mà là Chi phí duy trì Hạ tầng On-premises (Compute). Vì giới hạn bảo mật PHI (không được đưa bệnh án lên Cloud), bệnh viện bắt buộc phải "nuôi" các hệ thống GPU nội bộ đắt đỏ và tốn kém chi phí điện năng, tản nhiệt, cũng như kỹ sư bảo trì tại chỗ.
2.  **Hidden cost nào dễ bị quên nhất?** Đó là Chi phí làm sạch dữ liệu (Data Readiness Cost) và Chi phí tuân thủ (Compliance/Audit Cost).
    *   Hệ thống HIS/EMR cũ thường chứa dữ liệu rác, từ viết tắt vô tội vạ của bác sĩ, hoặc file PDF scan mờ. Đội dự án thường quên tính chi phí/thời gian để viết các luồng OCR và chuẩn hóa dữ liệu trước khi đưa vào RAG.
    *   Chi phí xây dựng cơ sở hạ tầng lưu vết (Audit Trail) chống chối bỏ trách nhiệm pháp lý thường bị các kỹ sư AI bỏ qua.
3.  **Đội có chỗ nào đang ước lượng quá lạc quan không?** Nhóm rất dễ rơi vào bẫy lạc quan ở Peak Traffic. Nếu chỉ lấy tổng số request chia đều cho 24 giờ, hệ thống có vẻ tải rất nhẹ. Nhưng trong y tế thực tế, 60% lưu lượng dồn vào 2 tiếng buổi sáng. Nếu kiến trúc phần cứng không tính toán độ dự phòng dư ra ít nhất 2-3 lần so với mức trung bình, hệ thống sẽ timeout ngay trong giờ giao ban sáng của bác sĩ – gây hậu quả nghiêm trọng về vận hành.

---

## ⚡ Worksheet 3: Chiến lược Tối ưu

**Chiến lược 1: Smaller/self-hosted model (Trọng tâm bảo mật)**
*   **Tiết kiệm phần nào:** Loại bỏ hoàn toàn chi phí trả phí API theo token cho các truy vấn chứa dữ liệu nhạy cảm (PII).
*   **Lợi ích:** Đảm bảo tuân thủ tuyệt đối quy định bảo mật y tế (dữ liệu không rời khỏi mạng nội bộ). Latency ổn định vì không phụ thuộc vào đường truyền mạng quốc tế.
*   **Trade-off:** Chi phí đầu tư hạ tầng ban đầu (CapEx) lớn để mua/thuê server GPU. Đội ngũ engineer sẽ vất vả hơn trong việc setup, cấu hình và duy trì MLOps pipeline.
*   **Thời điểm áp dụng:** Bắt buộc áp dụng ngay từ đầu cho các tác vụ tóm tắt bệnh án lâm sàng.

**Chiến lược 2: Model routing / Selective inference (Trọng tâm luồng xử lý)**
*   **Tiết kiệm phần nào:** Tối ưu chi phí compute/API bằng cách không dùng "dao mổ trâu giết gà".
*   **Lợi ích:** Phân loại rõ ràng: Câu hỏi hành chính/biểu mẫu -> Đẩy cho model nhỏ hoặc cache. Câu hỏi dịch thuật tài liệu y khoa phức tạp (đã xóa PII) -> Đẩy ra Cloud LLM mạnh mẽ.
*   **Trade-off:** Tăng độ phức tạp của kiến trúc hệ thống. Phải xây dựng một "Router" (như một model BERT nhỏ) đủ độ nhạy bén. Nếu Router phân loại sai intent, chất lượng câu trả lời sẽ đi xuống.
*   **Thời điểm áp dụng:** Khi hệ thống bắt đầu tích hợp nhiều loại model khác nhau (On-prem và Cloud).

**Chiến lược 3: Semantic caching (Trọng tâm hiệu năng mảng hành chính)**
*   **Tiết kiệm phần nào:** Tiết kiệm 100% phí LLM (cả compute nội bộ lẫn API) cho các câu hỏi trùng lặp.
*   **Lợi ích:** Đưa thời gian phản hồi (latency) về gần 0 (chỉ tính bằng mili-giây). Giảm tải cực mạnh cho server GPU trong các giờ cao điểm (giao ca, tiếp nhận bệnh nhân buổi sáng).
*   **Trade-off:** Phức tạp trong việc quản lý vòng đời bộ nhớ đệm (Cache Invalidation). Rủi ro nghiêm trọng nếu quy trình y tế thay đổi nhưng cache chưa kịp xóa, dẫn đến AI hướng dẫn sai quy trình cũ.
*   **Thời điểm áp dụng:** Khi lượng người dùng thực tế (volume) đủ lớn để tạo ra các cụm truy vấn lặp lại.

**Quyết định Triển khai:**
*   **LÀM NGAY (Giai đoạn MVP):**
    *   **Smaller/self-hosted model:** Không có cái này thì hệ thống không thể vượt qua vòng kiểm duyệt bảo mật (Compliance) của bệnh viện để được phép chạm vào dữ liệu thật.
    *   **Model routing:** Cần thiết lập ngay một Router đơn giản để làm "cổng gác", đảm bảo phân tách rạch ròi luồng truy vấn nào được phép gọi ra Cloud, luồng nào phải ở lại On-prem.
*   **ĐỂ SAU (Giai đoạn Growth/Scale):**
    *   **Semantic caching:** Ở mức MVP khi chỉ có vài user test, việc làm cache là over-engineering (tối ưu quá mức cần thiết). Chỉ triển khai khi hệ thống bắt đầu có dấu hiệu nghẽn cổ chai do lượng request hành chính tăng vọt.
    *   **Prompt compression:** Chiến lược này tạm thời chưa cần thiết ở MVP trừ khi bệnh án của bệnh viện quá dài, vượt quá Context Window của model đang dùng.

---

## 🛡️ Worksheet 4: Reliability & Xử lý rủi ro

**Tình huống A: Traffic tăng đột biến** - Cuối ca trực, hàng loạt bác sĩ cùng bấm "Tóm tắt bệnh án" để bàn giao, hoặc có đợt dịch khiến bệnh nhân nhắn tin hỏi thủ tục hành chính ồ ạt. 
*   **Tác động tới user:** Hệ thống bị đơ, chatbot quay đều không trả lời. Bác sĩ phải chờ đợi rất lâu mới có tóm tắt hồ sơ, gây chậm trễ việc ra quyết định hoặc xuất viện cho bệnh nhân. 
*   **Phản ứng ngắn hạn:**
    *   **Rate Limiting:** Tạm thời giới hạn số lượng câu hỏi hành chính của mỗi user để nhường tài nguyên cho các tác vụ quan trọng (hồ sơ bệnh án).
    *   **Thông báo UX:** Hiện thông báo trên giao diện Chatbot: "Hệ thống đang quá tải, thời gian phản hồi có thể lâu hơn bình thường".
*   **Giải pháp dài hạn:**
    *   Tách biệt hạ tầng: Deploy AI model/API keys riêng cho task "Tóm tắt hồ sơ" (ưu tiên cao) và "Hỏi đáp hành chính" (ưu tiên thấp).
    *   Auto-scaling cho các service trung gian.

**Tình huống B: Provider timeout** - API của OpenAI/Azure hoặc server chạy model nội bộ bị sập hoàn toàn. 
*   **Tác động tới user:** Toàn bộ tính năng AI tê liệt. Bác sĩ nhận thông báo lỗi đỏ chót khi đang cần tóm tắt gấp. Bệnh nhân không nhận được phản hồi từ chatbot. 
*   **Phản ứng ngắn hạn:**
    *   **Circuit Breaker (Cầu dao):** Ngắt kết nối tới Provider đang lỗi ngay lập tức để tránh treo (block) toàn bộ server hệ thống bệnh viện. Trả về lỗi Fail-fast.
    *   **Thông báo lỗi thân thiện:** "Hệ thống AI đang tạm gián đoạn để bảo trì. Vui lòng tra cứu tài liệu thủ công hoặc liên hệ quầy hành chính."
*   **Giải pháp dài hạn:**
    *   Implement chiến lược Multi-provider (xem chi tiết ở phần Fallback Proposal).

**Tình huống C: Response chậm** - Provider vẫn sống nhưng sinh token (generate text) rất chậm chạp. 
*   **Tác động tới user:** Trải nghiệm người dùng cực kỳ ức chế. Bệnh nhân nghĩ chatbot bị hỏng nên spam gửi câu hỏi liên tục, càng làm hệ thống nghẽn. 
*   **Phản ứng ngắn hạn:**
    *   **Streaming UI:** Bắt buộc áp dụng cơ chế stream token (chữ hiện ra từ từ) thay vì đợi load xong cả đoạn văn dài mới hiển thị. User thấy chữ đang chạy sẽ kiên nhẫn hơn.
    *   **Timeout Policy:** Cắt ngắt yêu cầu nếu sau 15-20s model vẫn chưa trả ra token đầu tiên (Time-to-first-token quá cao).
*   **Giải pháp dài hạn:**
    *   Dùng các model nhỏ hơn (như GPT-3.5-turbo, Haiku, hoặc Llama-3-8B) cho các tác vụ đơn giản (hỏi đáp hành chính) để tăng tốc độ. Chỉ dùng model to (on-prem) cho tóm tắt hồ sơ phức tạp.
    *   Sử dụng Caching (Semantic Cache) cho các câu hỏi thủ tục hành chính thường gặp.

### Các Metric cần Monitor:
*   **Latency (Độ trễ):** Đo lường TTFT (Time-To-First-Token) và Total Response Time. Đặc biệt chú ý p90, p99 latency của Provider.
*   **Error Rates:** Tỷ lệ lỗi 4xx, 5xx từ API của Provider. Tỷ lệ Timeout.
*   **Queue Depth (Độ dài hàng đợi):** Theo dõi xem có bao nhiêu "Hồ sơ bệnh án" đang bị kẹt trong Queue chưa được xử lý. Nếu số này tăng vọt -> Hệ thống xử lý không kịp.
*   **Token Usage / Cost:** Số lượng Token in/out theo phút (TPM - Tokens Per Minute) để tránh chạm limit của Provider gây ra lỗi Rate Limit (429).
*   **Circuit Breaker Status:** Theo dõi trạng thái của "cầu dao" (Đóng / Mở / Mở một nửa) để biết khi nào tính năng dự phòng đang được kích hoạt.

### Fallback Proposal:
*   **Đối với "Tóm tắt hồ sơ bệnh án":**
    *   **Cơ chế:** Khi bác sĩ yêu cầu, đẩy Job vào Message Queue (VD: RabbitMQ/Kafka). Hệ thống sẽ trả về: "Hồ sơ đang được tóm tắt, sẽ có trong ít phút".
    *   **Retry Policy:** Áp dụng Exponential Backoff Retry. Nếu API lỗi mạng tạm thời, tự động thử lại sau 2s, 4s, 8s... Tối đa thử 3 lần.
    *   **Fallback Strategy:**
        *   **Fallback Model:** Triển khai model phụ nhận request điều hướng khi model chính lỗi
        *   **Human Fallback:** Nếu tất cả model đều lỗi, đổi trạng thái Job trên màn hình của bác sĩ thành: “AI không khả dụng. Yêu cầu bác sĩ tự đọc và tóm tắt hồ sơ thủ công."
*   **Đối với "Hướng dẫn quy trình / Hỏi đáp hành chính":**
    *   **Cơ chế:** Gọi API trực tiếp qua một API Gateway có tích hợp Circuit Breaker. Không dùng Queue vì user cần đọc ngay.
    *   **Fallback Strategy:** Từng bước hạ cấp (Graceful Degradation)
        *   **Tier 1 (Model Fallback):** Nếu model chính sập/chậm -> Chuyển sang model nhỏ hơn, rẻ hơn, phản hồi nhanh hơn ngay lập tức.
        *   **Tier 2 (Rule-based / Search Fallback):** Nếu toàn bộ API AI sập -> Giao diện Chatbot tự động chuyển thành thanh Search truyền thống (Keyword Search/Elasticsearch). Khi user gõ câu hỏi, trả về link bài viết hướng dẫn trên portal nội bộ thay vì câu trả lời do AI generate.
        *   **Tier 3 (Human Escalation):** Nếu câu hỏi nhạy cảm hoặc không tìm thấy bài viết, Chatbot tự động hiện nút: "Chuyển câu hỏi tới nhân viên hành chính/trực ban" để con người tiếp quản phiên chat.
