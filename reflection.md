# Individual reflection — Trịnh Kế Tiến (2A202600500)

## 1. Role
**AI Engineer / Fullstack**. Phụ trách ráp nối kiến trúc AI và viết code chính cho hệ thống.

## 2. Đóng góp cụ thể
- Cấu hình framework `LangGraph` để điều phối các luồng của chatbot sơ bộ.
- Viết 2 function (Tools) cơ bản cho RAG: hàm tính phép `calculate_leave` và hàm tạo form ticket cơ bản gửi về cho HR `create_ticket`.
- Chịu trách nhiệm tổng hợp form tài liệu `spec-final.md`.

## 3. SPEC mạnh/yếu
- **Mạnh nhất:** Phần "Top 3 failure modes", nhóm xác định đúng rủi ro rò rỉ dữ liệu lương thưỏng của cấp quản lý, từ đó nhận ra cần phải thêm cơ chế phân quyền người dùng.
- **Yếu nhất:** Bảng Eval Metrics. Việc đòi hỏi accuracy >98% là phi thực tế với nguồn lực hiện tại của nhóm vì chưa có tool test tự động, chủ yếu vẫn là dò đáp án bằng mắt.

## 4. Đóng góp khác
- Tham gia hỗ trợ config các thiết lập API chung để frontend và backend chạy được cùng nhau (fix lỗi port).
- Phụ test thử một số câu lệnh prompt mồi.

## 5. Điều học được
Em hiểu ra sự khác biệt giữa Auto và Augmentation. Chức năng AI không nên tự động xử lý mọi thứ trên database (rất rủi ro). Việc dùng AI làm trợ lý phân tích dữ liệu rồi nhường quyền quyết định (duyệt phép/ticket) lại cho người dùng là cách làm an toàn và khả thi nhất.

## 6. Nếu làm lại
Sẽ dành nhiều thời gian hơn để làm sẵn một database nhỏ thay vì lưu dữ liệu in-memory, vì mỗi lần sập server là mất sạch lịch sử chat, làm quá trình test mất rất nhiều thời gian.

## 7. AI giúp gì / AI sai gì
- **Giúp:** AI viết lại các đoạn boilerplate code và config API nhanh chóng, tiết kiệm thời gian đọc tài liệu.
- **Sai/mislead:** Quá trình brainstorm bằng Claude/ChatGPT, AI thường vẽ ra scope (quy mô) dự án quá lớn, xúi giục dùng những framework phức tạp không cần thiết cho một buổi hackathon. Rất dễ bị ngợp chạy theo nếu không tỉnh táo.
