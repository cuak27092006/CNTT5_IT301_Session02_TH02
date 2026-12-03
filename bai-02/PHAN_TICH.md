 1. Input và Output của từng chức năng
 Chức năng 1: Xem kho sách
- **Đầu vào:** Danh sách các đầu sách hiện có trong kho.
- **Kết quả:** Hiển thị từng đầu sách theo số thứ tự, sau đó in tổng số đầu sách, tổng số lượng sách và tổng giá trị kho.
- **Trường hợp lỗi:** Nếu danh sách không có sách, in `Kho sách đang trống.`.
 Chức năng 2: Nhập sách
- **Đầu vào:** Mã sách. Nếu mã đã tồn tại thì nhập số lượng cần bổ sung. Nếu là mã mới thì nhập thêm tên sách, giá bán và số lượng ban đầu.
- **Kết quả:** 
  - Với mã đã có: Cộng số lượng mới vào số lượng tồn hiện tại và in `Đã cộng thêm sách. Tồn mới: <số lượng>.`
  - Với mã chưa có: Thêm sách vào cuối danh sách và in `Đã thêm sách mới <MÃ>. Kho có <số đầu sách> đầu sách.`
- **Trường hợp lỗi:** Mã sách hoặc tên sách bị bỏ trống, giá bán hoặc số lượng không phải số nguyên dương (0, số âm, số thực, chữ hoặc để trống) thì hàm phát sinh `ValueError`. Chương trình in `Lỗi: <thông báo>` và không cập nhật dữ liệu kho.
 Chức năng 3: Bán sách
- **Đầu vào:** Mã sách cần bán và số lượng muốn bán.
- **Kết quả:** Nếu dữ liệu hợp lệ, giảm số lượng tồn kho và in `Đã bán. <tên sách> còn <số lượng> cuốn.`
- **Trường hợp lỗi:** Nếu không tìm thấy mã sách, số lượng bán không phải số nguyên dương hoặc số lượng bán vượt quá số sách đang có, hàm báo `ValueError`. Chương trình in `Lỗi: <thông báo>` và giữ nguyên số lượng tồn.
 Chức năng 4: Top 3 sách có số lượng tồn cao nhất
- **Đầu vào:** Danh sách sách trong kho.
- **Kết quả:** In tiêu đề `Top 3 sách tồn nhiều nhất:` và danh sách tối đa 3 đầu sách có số lượng tồn lớn nhất. Nếu có sách bằng số lượng tồn thì ưu tiên sách xuất hiện trước trong kho.
- **Trường hợp lỗi:** Nếu kho không có sách, in `Kho sách đang trống.`.
### Menu chính
- **Đầu vào:** Chuỗi lựa chọn từ bàn phím.
- **Kết quả:** Lựa chọn từ 1 đến 4 sẽ gọi chức năng tương ứng. Nếu chọn 5, in `Đã đóng sổ kho. Hẹn gặp lại!` và kết thúc chương trình.
- **Trường hợp lỗi:** Nếu nhập ngoài phạm vi 1 đến 5 hoặc bỏ trống, in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi yêu cầu nhập lại.
 2. Luồng hoạt động của chương trình
- **Bước 1:** Gọi `make_books()` để tạo danh sách kho sách ban đầu.
- **Bước 2:** Sử dụng vòng lặp `while True`, gọi `show_menu()` để hiển thị các chức năng và nhận lựa chọn.
- **Bước 3:** Kiểm tra lựa chọn và thực hiện:
  - `1`: Gọi `show_books(books)` để xem kho.
  - `2`: Gọi `receive_menu(books)` để nhập sách.
  - `3`: Gọi `sell_menu(books)` để bán sách.
  - `4`: Gọi `top_menu(books)` để xem Top 3.
  - `5`: In lời chào kết thúc và thoát vòng lặp.
- Nếu lựa chọn không hợp lệ, chương trình thông báo lỗi và quay lại menu chính.
 3. Tìm Top 3 và giữ nguyên thứ tự kho sách
Không nên sử dụng `sort()` trực tiếp trên danh sách `books` vì sẽ làm thay đổi vị trí các đầu sách trong kho ban đầu.
Thay vào đó, sử dụng một mảng đánh dấu có kích thước n để ghi nhận những sách đã được chọn và một danh sách kết quả chứa tối đa 3 đầu sách. Cách này giúp tìm ra các sách có số lượng tồn cao nhất mà không tác động đến danh sách gốc. Khi số lượng tồn bằng nhau, ưu tiên phần tử đứng trước.
Bộ nhớ phụ cần sử dụng là **O(n)** do phải tạo mảng đánh dấu và danh sách kết quả.
 4. Độ phức tạp Big-O của các chức năng
- **Chức năng 1 – Xem kho sách:** Có độ phức tạp **O(n)** vì phải duyệt qua toàn bộ danh sách để in thông tin và tính các giá trị tổng.
- **Chức năng 2 – Nhập sách:** Có độ phức tạp **O(n)** vì cần kiểm tra lần lượt các mã sách để xác định sách đã tồn tại hay chưa.
- **Chức năng 3 – Bán sách:** Có độ phức tạp **O(n)** vì phải tìm mã sách trong danh sách trước khi thực hiện trừ số lượng tồn.
- **Chức năng 4 – Top 3:** Có độ phức tạp **O(n)** vì thực hiện tối đa 3 lượt duyệt danh sách. Mỗi lượt kiểm tra n đầu sách, mà k = 3 là hằng số nên O(k × n) được rút gọn thành O(n).