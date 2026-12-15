Phân tích và thiết kế hàng đợi yêu cầu thanh toán MoMo

1. Input, output và trường hợp lỗi

make_queue() không nhận đối số, trả hàng đợi PaymentQueue chứa bốn yêu cầu mẫu theo thứ tự gửi.

Xem hàng đợi nhận lựa chọn menu 1. In từng yêu cầu theo định dạng mã, điện thoại và số tiền, sau đó in tổng số yêu cầu. Hàng rỗng thì in 0 yêu cầu.

submit(queue, phone_text, amount_text) nhận hai chuỗi. Điện thoại hợp lệ phải có đúng 10 chữ số và bắt đầu bằng 0. Số tiền phải là số nguyên trong khoảng 1.000 đến 50.000.000. Thành công thêm yêu cầu mới vào cuối deque và trả tuple (mã, điện thoại, số tiền). Mã tăng liên tục từ YC00001. Dữ liệu sai báo đúng một trong hai ValueError: “Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0” hoặc “Số tiền phải là số nguyên từ 1.000 đến 50.000.000”. Lỗi không tăng số mã và không thêm phần tử.

process(queue, k_text) nhận số lượng cần xử lý dưới dạng str. k phải là số nguyên dương. Trả list tối đa k yêu cầu lấy từ đầu hàng theo thứ tự FIFO. Nếu k lớn hơn hàng đợi, lấy hết. k sai báo “Số yêu cầu phải là số nguyên dương”. Hàng rỗng báo “Không có yêu cầu đang chờ”.

bench_drain(sizes) nhận dãy số nguyên kích thước. Mỗi kết quả là tuple (n, ms pop(0), ms LinkedQueue, ms deque). Các cấu trúc được dựng trước lúc tính giờ. memory_report(n) trả tuple hai số byte do sys.getsizeof đo trên máy chạy, lần lượt cho list và deque n phần tử, không tính các đối tượng số nguyên bên trong.

Menu 4 in bảng đo với 20.000, 40.000, 80.000 phần tử và kích thước bộ nhớ tại 80.000. Menu ngoài 1 đến 5 in “Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.”. Thao tác sai in “Lỗi: <thông báo>” rồi quay lại menu. Chọn 5 in “MoMo cảm ơn bạn!” và thoát.

2. Luồng xử lý

Tạo hàng đợi mẫu và bộ đếm mã. Lặp menu. Với gửi yêu cầu, đọc điện thoại và tiền rồi gọi submit. Với xử lý, đọc k rồi gọi process và in từng yêu cầu theo thứ tự. Với đo, gọi bench_drain và memory_report rồi in kết quả. Bắt lỗi nhập liệu để tiếp tục vòng lặp. Khi chọn thoát, in lời cảm ơn và kết thúc.

3. Thứ tự FIFO

deque dùng append để thêm yêu cầu mới ở cuối và popleft để lấy yêu cầu cũ nhất ở đầu. Nếu k lớn hơn số yêu cầu, số lượt lấy là min(k, độ dài hàng đợi). Mã được cấp tăng liên tục kể cả khi yêu cầu cũ đã xử lý.

4. Độ phức tạp

Thao tác | Chi phí một lần | Lấy hết n phần tử
list.pop(0) | O(n) do phải dịch các phần tử còn lại | O(n²)
LinkedQueue.dequeue | O(1) | O(n)
deque.popleft | O(1) | O(n)

Để đo công bằng, mỗi cấu trúc đã được dựng trước khi bắt đầu bộ đếm. Mỗi phép đo lặp ba lần và dùng lần nhanh nhất để giảm ảnh hưởng tiến trình khác. Thời gian là mili giây trên môi trường Codex, Python 3.12.14, Linux x86_64, CPU AMD EPYC 9V74.

n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms)
20.000 | 21,49 | 2,50 | 0,40
40.000 | 88,63 | 4,59 | 0,79
80.000 | 337,99 | 9,71 | 1,63

Khi n gấp đôi, list tăng khoảng 4,1 lần rồi 3,8 lần, phù hợp xu hướng O(n²). LinkedQueue tăng 1,8 rồi 2,1 lần. deque tăng khoảng 2,0 rồi 2,1 lần. Hai hàng đợi có chi phí lấy hết gần tuyến tính.

5. Bộ nhớ và lựa chọn cài đặt

Trên máy đo, memory_report(80000) trả list 640056 byte và deque 660760 byte. deque tốn hơn 20.704 byte trong phép đo cấu trúc này. sys.getsizeof không tính từng số nguyên được lưu, đúng với yêu cầu đo riêng cấu trúc.

LinkedQueue có enqueue và dequeue O(1), dễ giải thích cách hoạt động nhưng phải tự quản lý node, head, tail và kích thước. Mỗi node có chi phí đối tượng và con trỏ riêng, thường tốn bộ nhớ và công bảo trì nhiều hơn cấu trúc dựng sẵn. deque cũng có thêm chi phí khối so với list trong phép đo này, nhưng cung cấp popleft O(1), đã được Python tối ưu và ít mã tự quản lý hơn. list pop(0) dễ đọc nhưng dịch cả phần còn lại mỗi lần lấy, làm tổng thời gian O(n²).

Chọn collections.deque cho hàng đợi thanh toán MoMo. Mẫu đo cho thấy dequeue của deque gần tuyến tính theo n và nhanh hơn rõ so với list.pop(0), đồng thời tránh phải tự bảo trì hàng đợi liên kết.
