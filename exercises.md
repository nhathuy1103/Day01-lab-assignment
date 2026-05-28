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
> Sau khi sử dụng prompt và thay đổi các giá trị temperature, em thấy câu trả lời có sự thay đổi. Khi temperature càng tăng lên câu trả lời của có sự sáng tạo hơn 

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Em sẽ đặt là 0.3 vì ở mức này câu trả lời chuẩn và độ sáng tạo sẽ thấp đảm bảo câu trả lời chính 

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> *Câu trả lời của bạn*

```
AĐể ước tính sự chênh lệch chi phí giữa GPT-4 và GPT-4-mini cho một workload cụ thể, chúng ta cần biết một số thông tin chi tiết cụ thể:

1. **Mức tiêu thụ tài nguyên**: GPT-4 thường sẽ sử dụng nhiều tài nguyên hơn GPT-4-mini. Nếu bạn biết lượng tài nguyên (như CPU, GPU, bộ nhớ) mà mỗi phiên bản mô hình sử dụng để xử lý cùng một khối lượng công việc, điều này sẽ rất hữu ích.

2. **Chi phí vận hành**: Đây có thể là chi phí liên quan đến điện năng tiêu thụ, thời gian tính toán, hoặc bất kỳ chi phí nào khác liên quan đến việc vận hành mô hình trên phần cứng cụ thể của bạn.

3. **Hiệu quả xử lý**: Cần xem xét khả năng mẫu hình (chẳng hạn, tốc độ hoàn thành công việc của mỗi mô hình, độ chính xác thiết yếu, etc.).

4. **Cài đặt cụ thể của workload**: Ví dụ, số lượng của các tác vụ cần hoàn thành, độ phức tạp của mỗi tác vụ, etc.

Không có số liệu cụ thể, ta chỉ có thể đưa ra một giả định thô về chênh lệch chi phí này:

- **Quy mô cấu trúc**: GPT-4-mini có thể là một phiên bản được tinh giảm với ít tham số hơn, nên có lẽ sẽ rẻ hơn về tài nguyên sử dụng (và do đó chi phí) so với GPT-4 tiêu chuẩn.
  
- **Thực nghiệm thực tế**: Thường thì chênh lệch có thể là từ vài lần cho đến một bậc số lớn hơn, tùy mức độ tối ưu hóa và thu nhỏ của mô hình "mini".

Nếu bạn có các ngữ cảnh sử dụng cụ thể và dữ liệu chi tiết, việc sử dụng chúng để tính toán chi phí sẽ giúp có cái nhìn chính xác hơn. Bạn có thể áp dụng tỷ lệ giữa chi phí của từng tài nguyên được sử dụng bởi cả hai mô hình để suy ra tỷ lệ chi phí tổng thể.
```

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> *Câu trả lời của bạn*
```
Assistant: Để quyết định khi nào chi phí cao hơn của GPT-4 là xứng đáng và khi nào lựa chọn GPT-4-mini sẽ hợp lý hơn, cần xem xét các yếu tố như độ phức tạp của nhiệm vụ, yêu cầu về chất lượng đầu ra, và hạn chế về tài nguyên.

### Trường hợp chi phí cao hơn của GPT-4 là xứng đáng:

**Nhiệm vụ đòi hỏi độ chính xác và phức tạp cao**: 

- **Ví dụ**: Một công ty phát triển một sản phẩm mới cần tạo ra báo cáo tài liệu kỹ thuật chi tiết trong lĩnh vực y tế hoặc luật pháp. Những lĩnh vực này thường đòi hỏi độ chính xác cực kỳ cao, hiểu biết sâu và khả năng xử lý ngữ cảnh rất tốt.
  
- **Lý do chọn GPT-4**: GPT-4 có nhiều tham số hơn và khả năng hiểu ngữ cảnh, ngôn ngữ, và thông tin phức tạp tốt hơn, do đó có thể tạo ra kết quả đáng tin cậy và chính xác hơn trong những nhiệm vụ đòi hỏi sự tinh vi cao.

### Trường hợp GPT-4-mini là lựa chọn tốt hơn:

**Nhiệm vụ không yêu cầu mức độ chi tiết cao nhưng cần hiệu quả chi phí**:

- **Ví dụ**: Một chatbot cơ bản cho dịch vụ khách hàng của một cửa hàng trực tuyến, nơi mà các truy vấn thường là những yêu cầu đơn giản như hỏi giờ mở cửa, tình trạng đơn hàng, hoặc chính sách đổi trả.

- **Lý do chọn GPT-4-mini**: Đối với những tác vụ đơn giản hơn, GPT-4-mini có thể cung cấp hiệu suất khá mà vẫn đủ đáp ứng nhu cầu, trong khi tiêu tốn ít tài nguyên và chi phí hơn. Mô hình nhẹ hơn sẽ xử lý nhanh hơn và tiết kiệm chi phí triển khai, làm cho nó trở thành lựa chọn kinh tế hợp lý hơn trong các tình huống này.

Trong cả hai trường hợp, quyết định lựa chọn mô hình nào cần dựa vào sự cân nhắc giữa yêu cầu nhiệm vụ cụ thể và tài nguyên sẵn có.

```
---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> *Streaming quan trọng nhất trong những trường hợp cần trải nghiệm thời gian thực như chatbot AI, AI agent, coding assistant hoặc voice assistant, vì người dùng có thể thấy phản hồi xuất hiện từng phần ngay khi mô hình đang xử lý, tạo cảm giác nhanh và tự nhiên hơn rất nhiều. Đặc biệt với các câu trả lời dài hoặc tác vụ suy luận phức tạp, streaming giúp giảm cảm giác chờ đợi và cải thiện UX rõ rệt. Ngược lại, non-streaming sẽ phù hợp hơn trong các hệ thống backend, automation hoặc khi cần nhận toàn bộ kết quả hoàn chỉnh trước khi xử lý tiếp, ví dụ như trả về JSON, lưu database, batch processing hoặc các hệ thống cần kiểm duyệt nội dung trước khi hiển thị. Nói đơn giản, streaming tối ưu cho trải nghiệm người dùng, còn non-streaming tối ưu cho độ ổn định và xử lý logic hệ thống.*


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
