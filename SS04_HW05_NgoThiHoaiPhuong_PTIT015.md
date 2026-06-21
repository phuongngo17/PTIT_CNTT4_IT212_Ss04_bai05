# BÀI 5: Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector

## 1. Ý tưởng thiết kế quy trình 2 bước

Quy trình được thiết kế theo mô hình **AI sinh mã nguồn → AI kiểm toán và tối ưu thuật toán**.

* **Bước 1: Code Generation**
  * Yêu cầu AI đóng vai trò lập trình viên Java Backend.
  * AI tạo lớp `FraudDetector` có nhiệm vụ phân tích danh sách giao dịch.
  * Phiên bản đầu ưu tiên tính đúng nghiệp vụ, có thể sử dụng cách duyệt lồng nhau để kiểm tra các giao dịch liên tiếp.
  * Đảm bảo xử lý các trường hợp dữ liệu lỗi như:
    * Danh sách transaction null.
    * Danh sách rỗng.
    * Transaction thiếu cardId, location hoặc thời gian.
* **Bước 2: Performance Audit**
  * Yêu cầu AI đóng vai trò chuyên gia tối ưu thuật toán.
  * AI phân tích điểm nghẽn của phiên bản đầu.
  * Nếu phát hiện thuật toán O(N²), AI đề xuất cải tiến:
    * Gom nhóm transaction theo cardId.
    * Sắp xếp theo LocalDateTime.
    * Chỉ so sánh các transaction kế tiếp.
  * Đưa độ phức tạp xuống O(NlogN).

---

# BƯỚC 1: PROMPT SINH MÃ NGUỒN

## Prompt:

Bạn là một Senior Java Backend Engineer.

Tôi đang xây dựng hệ thống FinTech có tên "SmartCheck".
Hãy viết mã nguồn Java 8 để tạo lớp:

FraudDetector

với phương thức:

public List detectFraud(List transactions)

## Yêu cầu nghiệp vụ:

Một giao dịch được xem là đáng ngờ nếu:

1. Giá trị giao dịch đơn lẻ lớn hơn:

100,000,000 VND

thì lập tức đánh dấu fraud.

2. Nếu có hai giao dịch liên tiếp trên cùng một thẻ:

cardId

nhưng khác vị trí địa lý:

Ví dụ:

* Hanoi
* Saigon

và khoảng cách thời gian giữa hai giao dịch nhỏ hơn 10 phút.

Cả hai giao dịch phải được đánh dấu đáng ngờ.

## Yêu cầu kỹ thuật:

* Sử dụng Java 8.
* Sử dụng Java Time API:
  * LocalDateTime
  * Duration

để tính khoảng cách thời gian.

* Tạo class Transaction gồm:

Fields:

String transactionId;
String cardId;
double amount;
String location;
LocalDateTime transactionTime;

* Phương thức detectFraud nhận:

List

và trả về:

List

chứa các giao dịch bị nghi ngờ.

## Xử lý dữ liệu lỗi:

Nếu:

* transactions == null
* transactions.isEmpty()

thì trả về danh sách rỗng.

Nếu transaction bị thiếu:

* cardId
* location
* transactionTime

thì bỏ qua transaction đó.

## Yêu cầu code:

* Viết đầy đủ import.
* Có comment giải thích thuật toán.
* Code có thể chạy trực tiếp.
* Ưu tiên dễ đọc trước, chưa cần tối ưu hiệu năng.

Hãy tạo toàn bộ code Java.



# BƯỚC 2: PROMPT KIỂM CHỨNG CHÉO HIỆU NĂNG

## Prompt:

Bạn là một chuyên gia tối ưu thuật toán và Performance Engineer.

Tôi có một lớp Java:

FraudDetector

được sinh ra để kiểm tra giao dịch đáng ngờ trong hệ thống FinTech SmartCheck.

Hiện tại code đang xử lý danh sách:

List<Transaction>

có thể lên tới:

10,000 transactions

Hãy thực hiện kiểm toán hiệu năng.

## Nhiệm vụ:

1. Phân tích thuật toán hiện tại.

Xác định:

* Độ phức tạp thời gian Big-O.
* Điểm nghẽn performance.
* Vì sao cách duyệt hiện tại không phù hợp với dữ liệu lớn.

## Yêu cầu tối ưu:

Hãy refactor thuật toán theo hướng:

1. Nhóm giao dịch theo:

cardId

2. Trong từng nhóm:

* Sắp xếp transaction theo:

transactionTime tăng dần.

3. Chỉ so sánh các giao dịch liền kề thay vì so sánh toàn bộ cặp.

Mục tiêu:

Giảm độ phức tạp từ:

O(N²)

xuống:

O(NlogN)

## Yêu cầu kỹ thuật:

* Java 8.
* Sử dụng:
  * HashMap
  * List
  * Comparator
  * LocalDateTime
  * Duration
* Giữ nguyên:

public List<Transaction> detectFraud(List<Transaction> transactions)

* Kết quả trả về vẫn là:

List<Transaction>

chứa giao dịch đáng ngờ.

## Output cần có:

1. Giải thích lỗi performance của code cũ.
2. Mô tả thuật toán mới.
3. Viết lại toàn bộ code Java tối ưu.
4. Phân tích Big-O của phiên bản mới.

Hãy đóng vai reviewer code trong môi trường production.


# Minh chứng log chat cần đưa vào bài làm

## Log lượt chat 1:

Nội dung cần thể hiện:

* Prompt Bước 1 được gửi.
* AI sinh ra class FraudDetector.
* Code ban đầu có thể sử dụng:

for(int i = 0; i < transactions.size(); i++){
for(int j = i + 1; j < transactions.size(); j++){
...
}
}

Đây là thuật toán:

O(N²)

---

## Log lượt chat 2:

Nội dung cần thể hiện:

AI phân tích:

"Thuật toán hiện tại duyệt tất cả cặp transaction nên khi N = 10000 sẽ tạo khoảng 50 triệu phép so sánh."

Sau đó AI đề xuất:

* HashMap nhóm theo cardId.
* Sort theo transactionTime.
* So sánh transaction kế tiếp.

Code cuối đạt:

Sorting:
O(NlogN)

Scanning:
O(N)

Tổng:

O(NlogN)
