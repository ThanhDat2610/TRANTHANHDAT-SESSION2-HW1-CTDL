# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách | Không có (dùng danh sách `orders` kiểu `list`) | Từng đơn dạng `<stt>. <mã> \| <người nhận> \| <quận> \| <tiền>` và dòng `Tổng: <số đơn> đơn, thu hộ <tổng tiền>` | Danh sách rỗng: `Danh sách đơn đang trống.` |
| 2. Thêm đơn mới | `code` (`str`), `name` (`str`), `district` (`str`), `cod_text` (`str`) | Chuẩn hóa mã in hoa bỏ khoảng trắng hai đầu, thêm vào cuối `orders`, in `Đã thêm đơn <mã>. Hiện có <n> đơn.` | Mã trống: `Lỗi: Mã đơn không được để trống`<br>Mã trùng (kể cả chữ thường): `Lỗi: Mã đơn <MÃ> đã tồn tại`<br>Người nhận trống: `Lỗi: Người nhận không được để trống`<br>Quận trống: `Lỗi: Quận không được để trống`<br>Tiền sai (`-5000`, `12.5`, `abc`, trống): `Lỗi: Tiền thu hộ phải là số nguyên không âm` (danh sách giữ nguyên) |
| 3. Tra cứu theo mã | `code` (`str`) | Tìm thấy: `Tìm thấy: <thông tin đơn> (đã so sánh <k> mã).` | Mã viết thường/có khoảng trắng (VD: `  gh1003 `): chuẩn hóa rồi tìm vẫn thấy bình thường<br>Không có trong danh sách: `Không tìm thấy đơn <MÃ> (đã so sánh <n> mã).` |
| 4. Đếm đơn theo quận | `district` (`str`) | Không phân biệt hoa thường, bỏ khoảng trắng hai đầu; in `Quận <tên> có <k> đơn.` | Tên quận trống: `Lỗi: Quận không được để trống` |
| Menu chính | `choice` (`str`) từ `"1"` đến `"5"` | `"1"`–`"4"`: gọi chức năng tương ứng; `"5"`: in `Đã lưu ca làm việc. Tạm biệt!` và thoát | Nhập sai (`abc`, `7`, `2.5`, Enter trống): in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo danh sách `orders = make_orders()` (bản sao của `SAMPLE_ORDERS`).
2. Lặp vô hạn `while True`:
   - In menu chính gồm 5 lựa chọn.
   - Đọc `choice` từ bàn phím (`.strip()`).
   - Nếu `choice == "1"`: gọi `show_orders(orders)` (rỗng thì báo trống; có đơn thì in từng dòng và gọi `total_cod(orders)`).
   - Nếu `choice == "2"`: đọc 4 chuỗi đầu vào, gọi `add_order(orders, ...)`; nếu phát sinh `ValueError` thì bắt lỗi và in `Lỗi: <thông báo>`, ngược lại in `Đã thêm đơn ...`.
   - Nếu `choice == "3"`: đọc mã đơn, gọi `find_order(orders, code)`, in kết quả tìm thấy hoặc không tìm thấy kèm số lần so sánh.
   - Nếu `choice == "4"`: đọc tên quận (`.strip()`), nếu rỗng in lỗi, ngược lại gọi `count_by_district(orders, district)` và in số đơn.
   - Nếu `choice == "5"`: in `Đã lưu ca làm việc. Tạm biệt!` và `break` khỏi vòng lặp.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và tiếp tục vòng lặp.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 (VD: `GH1001`) | 1 (tốt nhất) |
| Mã ở cuối | 5 (VD: `GH1005`) | n (xấu nhất khi có trong danh sách) |
| Mã không có | 5 (VD: `GH9999`) | n (xấu nhất; nếu danh sách rỗng thì 0) |

- Với `n` đơn (`n >= 1`): **tốt nhất** tốn **1** lần so sánh (mã nằm ngay đầu danh sách); **xấu nhất** tốn **n** lần so sánh (mã nằm ở cuối danh sách hoặc không tồn tại).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tổng thu hộ | $O(n)$ | Duyệt qua toàn bộ `n` đơn để in từng dòng và cộng dồn tiền thu hộ trong `total_cod`. |
| 2. Thêm đơn mới | $O(n)$ | Cần duyệt tối đa `n` đơn để kiểm tra trùng mã trước khi `append` ($O(1)$) vào cuối danh sách. |
| 3. Tra cứu đơn theo mã | $O(n)$ | Tìm kiếm tuần tự từ đầu danh sách; trường hợp xấu nhất phải so sánh cả `n` phần tử. |
| 4. Đếm đơn theo quận | $O(n)$ | Phải duyệt qua toàn bộ `n` đơn để so khớp tên quận và cộng biến đếm. |
