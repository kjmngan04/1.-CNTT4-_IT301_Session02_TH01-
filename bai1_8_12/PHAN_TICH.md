# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu)      | Kết quả in ra khi hợp lệ  | Thông báo trong các bẫy  |
| --------- | ------------------------ | ------------------------- | ------------------------ |
| 1         | không nhập thêm          | in ra từng đơn dòng       | nếu trống hiện thông báo |
| 2         | nhập mã đơn (str),       | mã đổi thành chữ in hoa   | để trống: lỗi            |
|           | quận(str)                |                           |                          |
|           | người nhận(str)          |                           |                          |
|           | tiền thu hộ(int >= 0)    |                           |                          |
| 3         | mã đơn cần tìm(str)      | in đơn tìm thấy và số lần | nhập chữ thường và chuẩn |
|           |                          |                           | hóa ký tự và tìm thấy    |
|           |                          |                           | không tìm thấy: lỗi      |
| 4         | tên quận(str)            | in tên quận               | tên quận để trống: lỗi   |
| Menu      | Số chức năng từ 1-5(str) |                           | chỉ được nhập 1-5        |
|           |                          |                           | còn lại: lỗi             |

## 2. Luồng chương trình

Khởi tạo danh sách có 5 dữ liệu mẫu
Menu có 5 chức năng
Yêu cầu nhân viên chọn 1-5
Chức năng 1: in lần lượt từng đơn kèm số thứ tự, rồi tính và in tổng số đơn cùng tổng tiền thu hộ
Chức năng 2: hỏi mã đơn, người nhận, quận, tiền thu hộ → gọi add_order(). Nếu dữ liệu đúng thì thêm vào cuối danh sách và báo thành công; nếu sai thì in lỗi và giữ nguyên danh sách
Chức năng 3: hỏi mã đơn → gọi find_order() tìm từ đầu danh sách, dừng ngay khi thấy → in đơn tìm thấy hoặc báo không tìm thấy kèm số lần so sánh
Chức năng 4: hỏi tên quận; nếu trống thì báo lỗi, ngược lại gọi count_by_district() và in số đơn của quận đó
Chức năng 5: Thoát

## 3. Số lần so sánh của tra cứu

| Trường hợp  | 5 đơn mẫu            | n đơn             |
| ----------- | -------------------- | ----------------- |
| Mã ở đầu    | 1 lần (ví dụ GH1001) | 1 bước (tốt nhất) |
| Mã ở cuối   | 5 lần (ví dụ GH1005) | n bước (xấu nhất) |
| Mã không có | 5 lần (ví dụ GH9999) | n bước (xấu nhất) |

tốt nhất: 1 bước — mã cần tìm nằm ngay ở đơn đầu tiên nên dừng ngay lập tức
xấu nhất: n bước — mã nằm ở đơn cuối cùng hoặc không có trong danh sách nên phải kiểm tra hết toàn bộ n đơn

## 4. Big-O

| Chức năng                            | Big-O thời gian | Lý do                                           |
| ------------------------------------ | --------------- | ----------------------------------------------- |
| 1. Xem danh sách và tổng tiền thu hộ | O(n)            | Phải đi qua từng đơn trong cả n đơn để in ra và |
|                                      |                 | cộng dồn tiền thu hộ                            |
| 2. Thêm đơn mới                      | O(n)            | Thêm vào cuối danh sách rất nhanh O(1)          |
|                                      |                 | nhưng trước đó phải duyệt tối đa n đơn          |
|                                      |                 | để kiểm tra xem mã đơn có bị trùng không        |
| 3. Tra cứu đơn theo mã               | O(n)            | Tìm lần lượt từ đầu danh sách; trường hợp       |
|                                      |                 | xấu nhất (ở cuối hoặc không có) phải so         |
|                                      |                 | sánh cả n đơn                                   |
| 4. Đếm đơn theo quận                 | O(n)            | Phải kiểm tra tất cả n đơn để không bỏ          |
|                                      |                 | sót đơn nào thuộc quận cần đếm                  |
