# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Không có | In từng dòng dạng i. mã | trạng thái | tiền (VD: 1. PC1001 | MOI | 120.000đ) và dòng cuối Tổng: n đơn | Nếu danh sách rỗng: in Chưa có đơn nào. |
| 2. Nhận đơn | Mã đơn (str) và số tiền (str chuyển sang int) | Thêm đơn mới trạng thái MOI vào cuối và in xác nhận nhận đơn | Mã sai định dạng: in Lỗi: Mã đơn phải có dạng PC và 4 chữ số. Tiền <= 0 hoặc không phải số: in Lỗi: Số tiền phải là số nguyên dương |
| 3. Hủy đơn | Mã đơn cần hủy (str) | Chuyển toàn bộ đơn MOI có mã đó sang HUY và in Đã hủy k đơn. | Mã sai: in Lỗi: Mã đơn phải có dạng PC và 4 chữ số. Không có đơn MOI trùng mã (kể cả đã HUY trước đó): in Lỗi: Không có đơn <MÃ> đang chờ |
| 4.1. Bỏ đơn hủy | Nhập lựa chọn menu phụ 1 (str) | Xóa tại chỗ các đơn HUY, in Đã bỏ k đơn hủy. Còn m đơn. | Nếu không có đơn HUY nào: in Đã bỏ 0 đơn hủy. Còn m đơn. |
| 4.2. Gộp đơn trùng liền nhau | Nhập lựa chọn menu phụ 2 (str) | Giữ đơn đầu của mỗi nhóm mã trùng liền nhau, in Đã gộp k đơn trùng. Còn m đơn. | Các đơn trùng nhưng không đứng cạnh nhau sẽ được giữ nguyên |
| 4.3. Đảo thứ tự | Nhập lựa chọn menu phụ 3 (str) | Đảo ngược tại chỗ danh sách và in Đã đảo thứ tự danh sách. | Nếu chọn ngoài 1-3 ở menu phụ: in Lựa chọn không hợp lệ. |
| 5. Thoát | Nhập lựa chọn 5 (str) | In Đã chốt danh sách đơn. Tạm biệt! và kết thúc chương trình | Nếu chọn ngoài 1-5 ở menu chính (như 9, x, rỗng): in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo dữ liệu: Gọi make_orders() để nạp bản sao danh sách SAMPLE gồm 9 đơn mẫu ban đầu.
2. Vòng lặp chính: Hiển thị menu 5 chức năng qua show_menu() và đọc lựa chọn người dùng (dùng .strip() loại bỏ khoảng trắng thừa).
3. Điều hướng và xử lý ngoại lệ:
   - Nhánh 1 gọi show_orders(orders) để duyệt và định dạng tiền tệ bằng money().
   - Nhánh 2 và 3 bọc lời gọi add_order(), cancel_order() trong khối try...except ValueError; nếu dữ liệu vi phạm quy tắc nghiệp vụ thì bắt lỗi và in theo mẫu Lỗi: <thông báo> để vòng lặp tiếp tục chạy không bị sập.
   - Nhánh 4 mở menu phụ clean_menu(orders) thực hiện các thao tác biến đổi tại chỗ trên chính biến orders.
   - Nhánh 5 in lời chào tạm biệt và dùng break thoát vòng lặp.
   - Mọi ký tự khác 1-5 đều in cảnh báo và quay lại đầu vòng lặp.

## 3. Chạy tay compact

Minh họa hàm compact(orders) trên 5 đơn đầu tiên của SAMPLE:
- Chỉ số 0: ["PC1001", "MOI", 120000]
- Chỉ số 1: ["PC1002", "HUY", 45000]
- Chỉ số 2: ["PC1003", "MOI", 89000]
- Chỉ số 3: ["PC1003", "MOI", 89000]
- Chỉ số 4: ["PC1004", "HUY", 230000]

Khởi tạo: write = 0, assigns = 0.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| read = 0 (PC1001 - MOI) | write = 0 (trùng read nên không cần hoán đổi, tăng write lên 1) | ['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004'] | 0 |
| read = 1 (PC1002 - HUY) | write = 1 (bỏ qua đơn HUY, giữ nguyên write) | ['PC1001', 'PC1002', 'PC1003', 'PC1003', 'PC1004'] | 0 |
| read = 2 (PC1003 - MOI) | write = 1 (hoán đổi vị trí 1 và 2, tăng assigns thêm 2, tăng write lên 2) | ['PC1001', 'PC1003', 'PC1002', 'PC1003', 'PC1004'] | 2 |
| read = 3 (PC1003 - MOI) | write = 2 (hoán đổi vị trí 2 và 3, tăng assigns thêm 2, tăng write lên 3) | ['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004'] | 4 |
| read = 4 (PC1004 - HUY) | write = 3 (bỏ qua đơn HUY, kết thúc vòng lặp) | ['PC1001', 'PC1003', 'PC1003', 'PC1002', 'PC1004'] | 4 |

Kết quả trả về của compact trên 5 đơn này là (3, 4): giữ được 3 đơn MOI ở đầu và tốn 4 lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

Xét bài toán lọc bỏ 100.000 đơn hủy xen kẽ trong danh sách N = 200.000 đơn (cứ 1 đơn MOI lại có 1 đơn HUY):

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa phần tử đầu/giữa, Python phải dịch toàn bộ phần tử phía sau sang trái 1 ô. Với 100.000 lần xóa, số lượt dịch là 199.998 + 199.996 + ... + 2 = 9.999.900.000 (khoảng 10 tỷ lượt dịch phần tử) | O(N^2) |
| Dồn tại chỗ | Chỉ duyệt danh sách đúng 1 lượt từ trái sang phải, mỗi phần tử hợp lệ ghi đè tối đa 1 lần và cắt đuôi danh sách đúng 1 lần duy nhất (khoảng 100.000 lần gán) | O(N) |