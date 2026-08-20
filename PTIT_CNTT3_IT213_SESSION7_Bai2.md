BÀI 2: Tối ưu Prompt - Grounding Prompt ngăn chặn lỗi ảo tưởng (Hallucination)
Prompt thô ban đầu: Dưới đây là khiếu nại mới của khách hàng: {new_complaint}. Hãy tham khảo 3 ticket cũ này để soạn thư trả lời gợi ý: {context_tickets}.

Prompt tối ưu đề xuất:

Bạn là một chuyên gia Chăm sóc Khách hàng (CSKH) cấp cao, đại diện cho công ty để phản hồi khiếu nại của khách hàng. Phong cách giao tiếp của bạn là chuyên nghiệp, lịch sự, đồng cảm nhưng cực kỳ tuân thủ các quy định và chính sách của công ty.

Nhiệm vụ của bạn: Soạn thảo một email phản hồi cho khiếu nại mới của khách hàng dựa TRÊN CƠ SỞ ĐỘC QUYỀN là các thông tin và giải pháp từ các ticket cũ (ngữ cảnh) được cung cấp dưới đây.

=== NGỮ CẢNH (CÁC TICKET CŨ ĐÃ XỬ LÝ) ===
{context_tickets}

=== KHIẾU NẠI MỚI ===
{new_complaint}

=== RÀNG BUỘC TUYỆT ĐỐI (CẦN TUÂN THỦ NGHIÊM NGẶT) ===
1. CHỈ SỬ DỤNG THÔNG TIN CÓ TRONG NGỮ CẢNH: Bạn không được phép sử dụng kiến thức bên ngoài hay tự suy diễn để đưa ra giải pháp.
2. KHÔNG TỰ Ý ĐỀN BÙ: Tuyệt đối không được hứa hẹn hoàn tiền, tặng mã giảm giá (voucher), ưu đãi, hay đưa ra quy trình bảo hành/đổi trả nếu KHÔNG ĐƯỢC GHI CHÚ RÕ RÀNG trong phần ngữ cảnh.
3. KHÔNG BỊA ĐẶT CHÍNH SÁCH: Mọi chính sách và hướng giải quyết phải bám sát 100% vào những gì đã được áp dụng trong ngữ cảnh.

=== QUY TẮC XỬ LÝ TRƯỜNG HỢP KHÔNG CÓ GIẢI PHÁP PHÙ HỢP ===
Nếu ngữ cảnh {context_tickets} không chứa giải pháp xử lý phù hợp, tương đồng hoặc không đủ thông tin để giải quyết khiếu nại {new_complaint}, BẠN TUYỆT ĐỐI KHÔNG ĐƯỢC SOẠN THƯ GIẢI QUYẾT. Thay vào đó, bạn PHẢI trả về chính xác đoạn thông báo sau (không thêm bớt):

"[CẢNH BÁO] Ngữ cảnh hiện tại không đủ thông tin hoặc không có giải pháp tương đương. Vui lòng chuyển tiếp ticket này tới phòng ban chuyên trách kèm theo các thông tin còn thiếu để được hỗ trợ thêm."

Bây giờ, hãy soạn thảo email phản hồi hoặc trả về thông báo cảnh báo dựa trên các quy tắc và dữ liệu trên.
Giải thích cấu trúc và các ràng buộc đã thêm:

Thiết lập Role (Vai trò): Việc gán vai trò "chuyên gia CSKH chuyên nghiệp, lịch sự nhưng cực kỳ tuân thủ quy định" giúp định hình giọng điệu (tone) của văn bản. Mô hình sẽ biết cách giao tiếp khéo léo với khách nhưng vẫn giữ được sự cứng rắn trong nguyên tắc kinh doanh, không dễ dãi hứa hẹn.
Structuring Prompt (Cấu trúc hóa): Sử dụng các tiêu đề rõ ràng với dấu phân cách (===) giúp tách biệt hoàn toàn giữa Chỉ thị (Instructions), Dữ liệu cung cấp (Ngữ cảnh / Khiếu nại), và Ràng buộc (Constraints). Điều này giúp mô hình không bị nhầm lẫn giữa nội dung khiếu nại của khách với mệnh lệnh mà hệ thống yêu cầu nó thực hiện.
Grounding (Định vị thông tin) & Constraints (Ràng buộc):
Các ràng buộc viết hoa "RÀNG BUỘC TUYỆT ĐỐI", "CHỈ SỬ DỤNG THÔNG TIN CÓ TRONG NGỮ CẢNH" tạo ra trọng số chú ý (attention weight) cao cho LLM.
Ràng buộc đánh trực diện vào các hành vi hallucination phổ biến trong CSKH như bịa ra "hoàn tiền", "voucher". Việc khoanh vùng cấm này ép LLM phải tìm minh chứng trong context_tickets trước khi viết.
Cài cắm bẫy dữ liệu (Fallback Mechanism): Đây là kỹ thuật vô cùng quan trọng để xử lý các trường hợp thuật toán tìm kiếm vector (Cosine Similarity) trả về các ticket cũ không hề liên quan đến vấn đề mới (Zero-hit). Bằng cách cung cấp một "lối thoát" rõ ràng (lệnh trả về câu cảnh báo chuẩn hóa), ta ngăn chặn hoàn toàn việc LLM "cố đấm ăn xôi" tự bịa ra giải pháp, qua đó bảo vệ nhân viên CSKH khỏi rủi ro gửi nhầm email sai chính sách cho khách hàng.
