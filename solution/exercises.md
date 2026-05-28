# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Temperature càng thấp, phản hồi càng mang tính nhất quán, cứng nhắc và tập trung vào những sự thật phổ biến nhất. Khi temperature tăng lên, mô hình trở nên sáng tạo và đa dạng hơn trong cách diễn đạt, nhưng ở mức rất cao, câu trả lời có thể trở nên thiếu logic,bị hiện tượng hallucination.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature ở mức thấp, khoảng từ 0.0 đến 0.2. Lý do là chatbot hỗ trợ khách hàng cần sự chính xác, độ tin cậy và tính nhất quán cao.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Theo bảng giá hiện hành cho output token (GPT-4o là $0.010/1K token, GPT-4o-mini là $0.0006/1K token), chi phí sinh token của GPT-4o đắt hơn GPT-4o-mini là: $0.010 / $0.0006 ≈ 16.67 lần. Với cùng một lượng token tiêu thụ, việc sử dụng GPT-4o sẽ tốn chi phí gấp hơn 16.6 lần.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> - **GPT-4o xứng đáng:** Khi cần giải quyết các bài toán phức tạp đòi hỏi tư duy đa chiều, logic code sâu, phân tích toán học hoặc dịch thuật với sắc thái tinh tế.
> - **GPT-4o-mini tốt hơn:** Khi thực hiện các tác vụ hàng loạt, đơn giản, ví dụ như phân loại phản hồi khách hàng (sentiment analysis), tóm tắt tin tức ngắn, hay trích xuất thông tin cơ bản nơi cần tốc độ nhanh và chi phí thấp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming đặc biệt quan trọng đối với các ứng dụng giao tiếp theo thời gian thực (như chatbot, trợ lý ảo) vì nó giúp giảm mạnh độ trễ nhận biết (Time-To-First-Token). Người dùng có thể bắt đầu đọc ngay lập tức thay vì phải chờ mô hình sinh ra toàn bộ câu trả lời, từ đó tạo trải nghiệm mượt mà và tự nhiên hơn. Ngược lại, non-streaming phù hợp với các tác vụ chạy ngầm (batch processing) như xử lý ngôn ngữ hàng loạt, dịch tài liệu, tổng hợp báo cáo tự động hoặc đánh giá dữ liệu, khi mà người dùng không tương tác trực tiếp và chỉ quan tâm đến kết quả hoàn chỉnh.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
