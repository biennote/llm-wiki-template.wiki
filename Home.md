Welcome to the llm-wiki-template wiki!


Hai tuần trước, mình làm một chuyện mà mình nghĩ sẽ thay đổi cách mình làm việc mãi mãi.
Mình open-source LLM Wiki Template — một bộ khung để xây bộ nhớ AI cá nhân theo phương pháp Karpathy.
Cách hoạt động đơn giản:
- Nạp bài viết, paper, tweet vào
- AI biên dịch thành wiki có cấu trúc
- Hỏi gì trả lời đó
- Không cần vector database
Mình dùng hàng ngày. Hiệu quả thật.
Cho đến khi mình nhận ra một vấn đề mà mình không lường trước.
Wiki vẫn phụ thuộc HOÀN TOÀN vào việc mình tự tìm nguồn.
Mình quên nạp 3 ngày → wiki lỗi thời.
Mình nạp nhầm nguồn sai → wiki nhiễm thông tin xấu.
Mình bận 1 tuần → wiki đứng yên như tượng.
Tệ hơn nữa: khi nạp nguồn mới mâu thuẫn nguồn cũ, AI ÂM THẦM GHI ĐÈ. Mình không hề hay biết thông tin cũ đã mất.
Lúc đó mình ngồi lại và tự hỏi:
"Nếu đây là bộ nhớ AI, tại sao nó không biết TỰ HỌC?"
Nên 2 tuần qua mình tập trung fix. Và hôm nay release bản v2 với 4 thứ mới:
🔹 AutoResearch — gõ /autoresearch [chủ đề], AI tự quét gap trong wiki, chạy 3 vòng tìm kiếm web, đánh giá nguồn, tạo báo cáo, chờ bạn duyệt rồi mới nạp.
🔹 Contradiction Detection — nguồn mới nói khác nguồn cũ? Không ghi đè. Giữ cả hai claim, thêm cảnh báo, đánh dấu "cần review". Bạn quyết định cái nào đúng.
🔹 /save — đang debug với AI, bất ngờ phát hiện pattern hay? Gõ /save. Agent quét lại cuộc hội thoại, tìm kiến thức có giá trị, tự compile vào wiki.
🔹 Executive Overview — 1 file overview.md chỉ 30 dòng. Agent ở workspace khác đọc file này là hiểu toàn bộ wiki thay vì parse index dài hàng trăm dòng.
Mình đã test AutoResearch bằng cách gõ:
/autoresearch Hermes Agent
Vài phút sau, Agent tự tìm 2 nguồn chất lượng, nạp vào raw, compile thành bài wiki hoàn chỉnh.
Mình không mở trình duyệt một lần nào 😅
Bài học mình rút ra: Bộ nhớ AI tốt nhất không phải cái chứa nhiều nhất — mà là cái BIẾT TỰ LỚN và cho bạn quyền kiểm soát mọi thứ đi vào.
Template open-source MIT. Ai muốn dùng thì vào GitHub clone về, mở bằng Obsidian, kết nối AI agent là chạy.
Bạn đang xây bộ nhớ AI kiểu gì? Hay vẫn đang để kiến thức nằm rải rác khắp nơi? Comment cho mình biết nhé!