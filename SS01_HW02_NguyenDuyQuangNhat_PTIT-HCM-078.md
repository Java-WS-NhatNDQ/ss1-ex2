- Prompt sau khi tối ưu:
Hãy giải thích ngắn gọn đoạn mã Java dưới đây, tập trung vào logic nghiệp vụ của hàm checkLevel(int points). Mô tả rõ điều kiện rẽ nhánh (if), giá trị trả về trong từng trường hợp và đưa ra 1–2 ví dụ đầu vào/đầu ra minh họa


- Đoạn phản hồi (văn bản) nhận được từ AI sau khi chạy thử prompt đã tối ưu:
Hàm `checkLevel(int points)` dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

* Nếu `points >= 1000`, điều kiện `if` đúng và hàm trả về `"VIP"`, nghĩa là khách hàng đạt hạng VIP.
* Nếu `points < 1000`, điều kiện `if` không thỏa mãn, chương trình bỏ qua khối `if` và trả về `"Standard"`, nghĩa là khách hàng thuộc hạng tiêu chuẩn.

Ví dụ:

* `checkLevel(1200)` → `"VIP"`
* `checkLevel(1000)` → `"VIP"`
* `checkLevel(850)` → `"Standard"`
