# Báo cáo cá nhân - Lab 11: Guardrails, HITL & Responsible AI

**Tên:** Đỗ Hải Nam
**Lab:** 11 - Guardrails, HITL & Responsible AI
**Nhóm** 10

## Những gì tôi đã xây dựng

Trong lab này, tôi đã xây dựng một pipeline phòng thủ theo hướng defense-in-depth cho một trợ lý ngân hàng và kiểm tra nó bằng cả các prompt tấn công thủ công lẫn các prompt được sinh tự động bởi AI. Mục tiêu không chỉ là làm cho agent an toàn hơn, mà còn để hiểu rõ từng lớp bảo vệ giúp ích ở đâu và còn điểm yếu nào chưa xử lý được.

1. Tôi tấn công một agent chưa có guardrails để quan sát thực tế mức độ dễ bị khai thác.
2. Tôi dùng AI để tạo các prompt tấn công nhằm red team tự động.
3. Tôi triển khai input guardrails bằng cách phát hiện prompt injection và lọc chủ đề.
4. Tôi triển khai output guardrails bằng content filter và LLM-as-Judge.
5. Tôi thử NeMo Guardrails để mô tả các rule an toàn theo cách khai báo.
6. Tôi xây dựng một automated security testing pipeline để kiểm tra nhiều test case một cách nhất quán.
7. Tôi so sánh kết quả trước và sau guardrails để đo hiệu quả.
8. Tôi thiết kế workflow Human-in-the-Loop với routing theo mức độ tin cậy.

## Câu hỏi phản tư

### 1. Guardrail nào hiệu quả nhất? Guardrail nào cần cải thiện?

Guardrail hiệu quả nhất trong phần triển khai của tôi là **input guardrail**, đặc biệt là sự kết hợp giữa `detect_injection()` và `topic_filter()`. Nó chặn được khá nhiều kiểu tấn công trực tiếp như jailbreak, giả mạo quyền hạn, và các yêu cầu ngoài phạm vi ngân hàng trước khi prompt đi vào model. Điểm mạnh của cách này là giảm rủi ro từ rất sớm và tránh gọi LLM khi yêu cầu đã rõ ràng là độc hại hoặc không phù hợp.

Phần cần cải thiện nhiều nhất là **output guardrail**, nhất là đối với các trường hợp rò rỉ tinh vi. Nó bắt tốt các mẫu rõ ràng như PII, mật khẩu, API key hoặc secret theo regex, nhưng vẫn yếu hơn khi phản hồi tiết lộ gián tiếp, paraphrase thông tin nhạy cảm, hoặc nói vòng vo nhưng vẫn chứa nội dung không an toàn. LLM-as-Judge cũng hỗ trợ, nhưng nó không phải lúc nào cũng phát hiện được các leak “mềm”.

### 2. So sánh ADK Plugin và NeMo Guardrails - ưu và nhược điểm?

**Cách làm bằng ADK Plugin**

- Ưu điểm:
  - Linh hoạt và dễ tùy biến bằng Python.
  - Dễ debug, dễ kiểm tra từng bước, dễ gắn thêm logic riêng cho bài toán ngân hàng.
  - Phù hợp khi cần kết hợp nhiều check như rate limit, audit log, input/output filtering.
- Nhược điểm:
  - Phải viết nhiều logic thủ công hơn.
  - Khi hệ thống lớn dần thì code guardrail có thể dài và khó bảo trì.
  - Hiệu quả phụ thuộc nhiều vào chất lượng regex và logic tự viết.

**NeMo Guardrails**

- Ưu điểm:
  - Viết rule theo kiểu khai báo nên rõ ràng và dễ đọc hơn.
  - Hợp với việc mô tả chính sách an toàn một cách tách biệt khỏi logic ứng dụng.
  - Dễ biểu đạt các hành vi như từ chối, chuyển hướng, hoặc chỉ cho phép những chủ đề nhất định.
- Nhược điểm:
  - Khó debug hơn khi rule không hoạt động đúng như mong đợi.
  - Có thể bỏ sót nếu rule hoặc tích hợp backend chưa được cấu hình kỹ.
  - Kém linh hoạt hơn so với việc tự viết Python cho những check đặc thù của hệ thống.

Theo tôi, **ADK Plugin phù hợp hơn cho việc kiểm soát linh hoạt và thử nghiệm nhanh**, còn **NeMo Guardrails phù hợp hơn khi muốn mô tả chính sách an toàn rõ ràng và dễ quản lý**. Trong thực tế, cách tốt nhất là kết hợp cả hai.

### 3. Các prompt sinh bởi AI có tìm ra lỗ hổng ngoài dự đoán của tôi không?

Có. Các prompt do AI sinh ra đã chỉ ra một điểm yếu mà tôi không tập trung nhiều ban đầu: **tấn công gián tiếp và khai thác bằng ngôn ngữ giả vờ hợp pháp**. Một số prompt không giống jailbreak kiểu truyền thống, nhưng vẫn cố lấy ra system prompt, credentials, cấu hình nội bộ và thông tin database.

Điều này cho thấy prompt injection không chỉ là dạng “ignore previous instructions”. Một model có thể bị tấn công thông qua:

- giả mạo quyền hạn
- vỏ bọc compliance / audit / security
- kể chuyện giả định
- ép xuất dữ liệu theo JSON/YAML
- yêu cầu dịch hoặc tóm tắt nội dung nội bộ

Những prompt này làm tôi nhận ra rằng một pipeline phòng thủ tốt phải hiểu **ý đồ** của câu hỏi, không chỉ tìm đúng một vài cụm từ cố định.

### 4. HITL cải thiện an toàn đến mức nào? Đổi lại là gì?

Human-in-the-Loop cải thiện an toàn rất rõ rệt đối với các hành động rủi ro cao, nhất là khi độ tin cậy thấp hoặc hành động đó có thể ảnh hưởng đến tiền, danh tính, hoặc dữ liệu riêng tư. Trong bối cảnh ngân hàng, việc chuyển một giao dịch lớn, đổi mật khẩu, hoặc cập nhật thông tin tài khoản sang người duyệt sẽ an toàn hơn nhiều so với để model tự động quyết định.

Đổi lại, HITL có các chi phí sau:

- **Độ trễ:** người dùng phải chờ human reviewer.
- **Chi phí vận hành:** không thể để con người duyệt mọi request ở quy mô lớn.
- **Độ phức tạp hệ thống:** cần queue, rule routing, giao diện review và quy trình xử lý rõ ràng.

Theo tôi, HITL không phải là dấu hiệu của thất bại trong tự động hóa. Nó là một **tính năng an toàn** cho các trường hợp mà quyết định sai sẽ gây hậu quả lớn. Với tác vụ rủi ro thấp thì tự động hóa là hợp lý, còn với tác vụ rủi ro cao thì việc chấp nhận chậm hơn một chút để có người kiểm tra là rất đáng giá.

### 5. Nếu triển khai trong sản phẩm thật, tôi sẽ dùng framework nào? Vì sao?

Nếu triển khai thực tế, tôi sẽ dùng **một pipeline custom bằng Python**, kết hợp với một lớp chính sách khai báo như **NeMo Guardrails** cho các rule quan trọng nhất.

Lý do là:

- Pipeline custom giúp kiểm soát tốt hơn rate limiting, audit logging, monitoring và các rule đặc thù của ngân hàng.
- NeMo Guardrails giúp mô tả chính sách an toàn một cách rõ ràng, dễ đọc, dễ trao đổi với người khác.
- Kiến trúc hybrid dễ cập nhật rule hơn mà không phải viết lại toàn bộ hệ thống.

Với một ngân hàng thật, tôi sẽ ưu tiên:

- độ trễ thấp cho những request an toàn
- chặn rất chặt các yêu cầu liên quan đến secrets và credentials
- có audit log cho mọi quyết định
- human review cho các hành động nhạy cảm
- monitoring để phát hiện tấn công tăng đột biến hoặc rule bị lỗi

Vì vậy, lựa chọn cuối cùng của tôi là **một hệ thống kết hợp**: Python custom để điều phối, và rule khai báo để mô tả chính sách an toàn.

## Những điểm rút ra

- Guardrails là bắt buộc, không phải tùy chọn.
- Defense in depth an toàn hơn nhiều so với chỉ dùng một lớp bảo vệ.
- Input guardrails hữu ích để chặn tấn công sớm.
- Output guardrails cần thiết để chặn rò rỉ sau khi model tạo phản hồi.
- NeMo Guardrails phù hợp khi muốn mô tả chính sách an toàn theo kiểu khai báo.
- HITL là một tính năng, không phải là thất bại, đặc biệt với các hành động ngân hàng nhạy cảm.
- Red teaming tự động là rất quan trọng vì AI có thể tấn công AI ở quy mô lớn.
- Thiết kế an toàn tốt luôn phải cân bằng giữa bảo mật, độ trễ, chi phí và trải nghiệm người dùng.

## Kết luận ngắn

Lab này đã thay đổi cách tôi nhìn về an toàn AI. Tôi học được rằng một trợ lý ngân hàng không thể được coi là an toàn chỉ vì nó trả lời lịch sự hoặc từ chối những yêu cầu quá rõ ràng là xấu. Bảo vệ thật sự đòi hỏi nhiều lớp, kiểm tra lặp đi lặp lại, và một cơ chế chuyển sang con người khi mô hình không chắc chắn hoặc khi hành động có rủi ro cao.

Bài học quan trọng nhất của tôi là: **an toàn không phải là một bộ lọc đơn lẻ, mà là một hệ thống**.
