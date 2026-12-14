# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng đợi | Không nhập thêm (`choice = "1"`) | In từng dòng `<mã> | <sđt> | <số tiền>` và `Đang chờ: <n> yêu cầu` | Khi hết yêu cầu (Bẫy 1/4): in `Đang chờ: 0 yêu cầu` |
| 2. Gửi yêu cầu | `phone_text: str`, `amount_text: str` | In `Đã nhận <YCxxxxx>: <số tiền>.` | SĐT sai (Bẫy 4): `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; số tiền sai (Bẫy 4): `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000` |
| 3. Xử lý yêu cầu | `k_text: str` | In từng dòng `Đã xử lý <YCxxxxx>: <số tiền>` và `Còn <n> yêu cầu chờ.` | `k` lớn hơn số chờ (Bẫy 1): xử lý hết phần còn lại và in `Còn 0 yêu cầu chờ.`; `k` không nguyên dương (Bẫy 4): `Lỗi: Số yêu cầu phải là số nguyên dương`; hàng trống (Bẫy 4): `Lỗi: Không có yêu cầu đang chờ` |
| 4. Đo ba cách cài hàng đợi | Không nhập thêm (`choice = "4"`, `SIZES = (20000, 40000, 80000)`) | In bảng `n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms)` và dòng `80000 phần tử: list <x> byte, deque <y> byte` | Dựng sẵn dữ liệu ngoài phần tính giờ (Bẫy 2) và lấy số đo `sys.getsizeof` thật trên máy (Bẫy 3) |
| 5. Thoát | Không nhập thêm (`choice = "5"`) | In `MoMo cảm ơn bạn!` và thoát vòng lặp | Nhập lựa chọn menu khác 1-5 (Bẫy 4): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

Khởi tạo hàng đợi mẫu 4 yêu cầu bằng `make_queue()`, lặp menu 1-5: chọn 1 duyệt `queue.requests` in từng yêu cầu và tổng số đang chờ; chọn 2 gọi `submit(queue, phone_text, amount_text)` bắt `ValueError` in `Lỗi: <thông báo>`; chọn 3 gọi `process(queue, k_text)` lấy tối đa `k` phần tử bằng `popleft()` và bắt `ValueError`; chọn 4 gọi `bench_drain(SIZES)` và `memory_report(80000)` để in kết quả đo; chọn 5 in lời cảm ơn rồi thoát; chọn khác in thông báo lỗi lựa chọn.

## 3. Thời gian

| Cách | Lấy một phần tử (Big-O) | Lấy hết n phần tử (Big-O) |
|---|---|---|
| list.pop(0) | O(n) | O(n^2) |
| LinkedQueue | O(1) (`dequeue`) | O(n) |
| deque.popleft | O(1) (`popleft`) | O(n) |

Phiên bản Python, máy đo: Python 3.14

| n | list.pop(0) (ms) | LinkedQueue (ms) | deque (ms) |
|---|---|---|---|
| 20.000 | 51.0 | 24.2 | 3.7 |
| 40.000 | 206.4 | 38.2 | 4.5 |
| 80.000 | 946.3 | 72.3 | 7.4 |

Khi `n` gấp đôi (từ 20.000 lên 40.000 và từ 40.000 lên 80.000): cột `list.pop(0) (ms)` tăng khoảng `4,05 lần` và `4,58 lần` (bậc hai theo O(n^2)); cột `LinkedQueue (ms)` tăng khoảng `1,58 lần` và `1,89 lần` (tuyến tính theo O(n)); cột `deque (ms)` tăng khoảng `1,22 lần` và `1,64 lần` (tuyến tính theo O(n)).

## 4. Bộ nhớ

Với `n = 80.000` số nguyên (đo bằng `memory_report(80000)`): `list` tốn `640.056 byte` và `deque` tốn `660.624 byte` (chênh lệch `20.568 byte`, khoảng `20,09 KiB`). `deque` tốn nhỉnh hơn một chút do tổ chức thành các khối (block) con trỏ hai chiều để hỗ trợ `append`/`popleft` hai đầu trong O(1), trong khi `list` là mảng con trỏ liên tục.

So với `LinkedQueue` tự cài: `LinkedQueue` mất công cài đặt và bảo trì lớp `Node`/con trỏ (`head`, `tail`, `_size`), mỗi node là một đối tượng Python riêng nên tốn bộ nhớ per-item lớn hơn và chậm hơn `deque` (vì `deque` cài đặt ở tầng C với thao tác khối), đổi lại giúp hiểu rõ cơ chế danh sách liên kết.

## 5. Kết luận

Với hệ thống hàng đợi thanh toán của ví MoMo có thể phình to hàng chục nghìn yêu cầu vào giờ cao điểm và liên tục lấy ở đầu hàng, chọn `collections.deque` (kết hợp `append` và `popleft` O(1)) là tối ưu nhất: tốc độ nhanh nhất trong cả ba cách, tăng trưởng tuyến tính ổn định và mức chênh lệch bộ nhớ ~20 KB ở 80.000 phần tử là rất nhỏ so với lợi ích hiệu năng và độ ổn định.