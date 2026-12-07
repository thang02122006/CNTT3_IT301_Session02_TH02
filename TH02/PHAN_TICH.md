# Phân tích và thiết kế: kho sách Fahasa

## 1\. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1\. Xem kho sách | Không nhập thêm | In từng đầu sách kèm số thứ tự từ 1 theo mẫu của format\_book(), cuối cùng in: Tổng: a đầu sách, b cuốn, trị giá c | Kho rỗng: in "Kho sách đang trống." (stock\_summary trả về (0, 0, 0)) |
| 2\. Nhập sách | Mã sách (str). Nếu mã đã có: số lượng nhập thêm (str, int > 0). Nếu mã mới: tên sách (str), giá bán (str, int > 0), số lượng nhập (str, int > 0). | Mã đã có: in "Mã đã có: tên sách (tồn cũ).", cộng dồn và in "Đã cộng thêm sách. Tồn mới: tồn mới.". Mã mới: thêm vào cuối kho và in "Đã thêm sách mới MÃ. Kho có n đầu sách." | Kho giữ nguyên, hàm báo ValueError, main.py in: Lỗi: Mã sách không được để trống; Lỗi: Mã sách MÃ đã có trong kho; Lỗi: Tên sách không được để trống; Lỗi: Giá bán phải là số nguyên dương; Lỗi: Số lượng phải là số nguyên dương |
| 3\. Bán sách | Mã sách (str, bỏ khoảng trắng và đổi in hoa); Số lượng bán (str, int > 0) | Trừ tồn kho và in: Đã bán. tên sách còn m cuốn. (bán đúng bằng số tồn thì còn 0 cuốn) | Kho giữ nguyên, sell\_book báo ValueError, main.py in: Lỗi: Mã sách MÃ không có trong kho; Lỗi: Số lượng phải là số nguyên dương; Lỗi: Không đủ sách: còn n cuốn |
| 4\. Top 3 sách tồn nhiều nhất | Không nhập thêm (lấy k = 3) | In "Top 3 sách tồn nhiều nhất:" và tối đa 3 dòng có số thứ tự từ nhiều đến ít (bằng nhau giữ thứ tự trong kho). Thứ tự kho gốc không đổi | Kho rỗng: in "Kho sách đang trống.". Kho ít hơn 3 đầu sách: in đủ số đầu sách hiện có |
| 5\. Thoát | Chọn số 5 (str) | Đã đóng sổ kho. Hẹn gặp lại! rồi dừng chương trình | Không có |
| Menu (Chọn 1-5) | Chuỗi lựa chọn từ bàn phím (str: "1" đến "5") | Gọi đúng chức năng tương ứng (1-4) hoặc thoát (5) | Nhập sai (chữ, số ngoài 1-5, số thực hoặc bấm Enter trống): in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và hỏi lại, chương trình không dừng |

## 2\. Luồng chương trình

Chương trình tách làm 2 tệp:

*   kho\_sach.py chứa các hàm nghiệp vụ (stock\_summary, find\_book, add\_stock, add\_book, sell\_book, top\_stock) và các hàm tiện ích có sẵn, không gọi input() hay print().
*   main.py chứa vòng lặp menu, chịu trách nhiệm đọc input(), gọi hàm nghiệp vụ, bắt lỗi ValueError và in thông báo ra màn hình.

Các bước chạy của chương trình:

1.  Bước 1 - Khởi tạo dữ liệu: Gọi make\_books() để tạo bản sao kho sách gồm 5 đầu sách mẫu ban đầu.
2.  Bước 2 - Hiển thị menu và nhận lựa chọn: Vào vòng lặp chính (while True), gọi show\_menu() in 5 chức năng và đọc lựa chọn của người dùng từ bàn phím (bỏ khoảng trắng hai đầu).
3.  Bước 3 - Xử lý theo lựa chọn:
    *   Chọn 1 (Xem kho sách): Nếu kho rỗng thì in "Kho sách đang trống.". Ngược lại duyệt in từng đầu sách kèm số thứ tự từ 1 bằng format\_book(), gọi stock\_summary() lấy tổng số đầu sách, tổng số cuốn, tổng giá trị tồn kho và in dòng tổng.
    *   Chọn 2 (Nhập sách): Nhập mã sách; nếu mã trống thì in "Lỗi: Mã sách không được để trống". Ngược lại gọi find\_book() kiểm tra mã:
        *   Nếu mã đã có trong kho: in tên sách và số tồn hiện tại, hỏi số lượng nhập thêm, gọi add\_stock() trong try...except ValueError để cộng dồn tồn kho và in số tồn mới (nếu sai số lượng thì in lỗi, giữ nguyên tồn).
        *   Nếu mã mới chưa có trong kho: hỏi tên sách, giá bán, số lượng nhập, gọi add\_book() trong try...except ValueError để kiểm tra dữ liệu, thêm đầu sách mới vào cuối kho và in xác nhận (nếu sai dữ liệu thì in lỗi, giữ nguyên kho).
    *   Chọn 3 (Bán sách): Nhập mã sách và số lượng bán, gọi sell\_book() trong try...except ValueError để kiểm tra mã tồn tại, số lượng nguyên dương và đủ tồn kho; nếu hợp lệ thì trừ tồn và in số cuốn còn lại, nếu lỗi thì in "Lỗi: thông báo lỗi" và giữ nguyên tồn.
    *   Chọn 4 (Top 3 sách tồn nhiều nhất): Nếu kho rỗng thì in "Kho sách đang trống.". Ngược lại gọi top\_stock(books, 3) để sắp xếp trên bản sao (không đổi thứ tự kho gốc) và in tối đa 3 đầu sách tồn nhiều nhất kèm số thứ tự từ 1.
    *   Chọn 5 (Thoát): In "Đã đóng sổ kho. Hẹn gặp lại!" và dừng vòng lặp (break) để kết thúc chương trình.
    *   Nhập sai (ngoài 1 đến 5, chữ hoặc bấm Enter trống): In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và quay lại Bước 2.
4.  Bước 4 - Lặp lại phiên làm việc: Sau khi hoàn thành chức năng 1, 2, 3 hoặc 4 (kể cả khi gặp lỗi nhập liệu), chương trình không dừng mà tự quay lại Bước 2 cho đến khi người dùng chọn 5.

## 3\. Top 3 và thứ tự của kho; bộ nhớ phụ

*   Vì sao không được sắp xếp thẳng trên danh sách kho: Nếu gọi books.sort(key=..., reverse=True) trực tiếp lên books, danh sách gốc bị sắp xếp tại chỗ và thay đổi hoàn toàn thứ tự đầu sách trong kho. Sau khi nhân viên xem top 3 rồi chọn lại chức năng 1 (Xem kho sách), thứ tự gốc của kho sẽ bị đảo lộn.
*   Cách xử lý: Dùng hàm sorted() sắp xếp bản sao theo số cuốn tồn giảm dần (reverse=True) rồi lấy k đầu sách đầu tiên. Hàm sorted() tạo ra một danh sách mới đã sắp xếp nên kho books giữ nguyên thứ tự gốc. Ngoài ra, thuật toán Timsort của Python có tính ổn định (stable), nên khi hai đầu sách có số cuốn tồn bằng nhau (ví dụ FB002 và FB004 cùng tồn 25), chúng vẫn giữ đúng thứ tự xuất hiện ban đầu trong kho.
*   Bộ nhớ phụ: O(n) với n là số đầu sách trong kho, vì sorted() tạo ra một danh sách bản sao mới chứa đủ n tham chiếu đầu sách ngoài dữ liệu đầu vào books (và việc lấy k đầu sách đầu tiên chỉ tạo thêm một list nhỏ tối đa k phần tử, với k = 3 là O(1)).

## 4\. Big-O

| Chức năng | Big-O thời gian | Lý do |
| --- | --- | --- |
| 1\. Xem kho sách | O(n) | Duyệt qua toàn bộ n đầu sách một lần để in danh sách và tính tổng số cuốn, tổng giá trị tồn kho. |
| 2\. Nhập sách | O(n) | Phải gọi find\_book duyệt tối đa n đầu sách để kiểm tra mã đã tồn tại hay chưa; sau đó cộng tồn hoặc append vào cuối kho đều tốn O(1), nên tổng thời gian là O(n). |
| 3\. Bán sách | O(n) | Phải gọi find\_book duyệt tối đa n đầu sách để tìm mã cần bán; bước kiểm tra số lượng và trừ tồn tốn O(1), nên tổng thời gian là O(n). |
| 4\. Top 3 sách tồn nhiều nhất | O(n log n) | Dùng hàm sorted() (Timsort) để sắp xếp bản sao của n đầu sách theo số lượng tồn giảm dần, sau đó lấy 3 phần tử đầu (O(1)), nên độ phức tạp thời gian là O(n log n). |