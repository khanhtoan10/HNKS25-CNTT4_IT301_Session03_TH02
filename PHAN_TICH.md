# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

**Chức năng 1 - Xem kho sách**

- Nhập: không nhập, đọc list `books`.
- Kết quả: mỗi đầu sách một dòng `<stt>. <mã> | <tên> | tồn <n> | <giá>, rồi dòng Tổng: <a> đầu sách, <b> cuốn, trị giá <c>`
- Bẫy: kho rỗng thì in `Kho sách đang trống.`

**Chức năng 2 - Nhập sách**

- Nhập: mã (`str`). Mã đã có thì nhập thêm số lượng; mã mới thì nhập tên, giá bán, số lượng (đều `str`)
- Kết quả: mã đã có in `Mã đã có: <tên> (tồn <n>).` rồi `Đã cộng thêm sách. Tồn mới: <m>.`; mã mới in `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách`
- Bẫy (kho giữ nguyên, in `Lỗi: <thông báo>`):
  - Số lượng `0`, `-2`, `2.5`, `abc`, rỗng: `Số lượng phải là số nguyên dương`
  - Giá bán sai tương tự: `Giá bán phải là số nguyên dương`
  - Mã trống: `Mã sách không được để trống`
  - Tên trống: `Tên sách không được để trống`

**Chức năng 3 - Bán sách**

- Nhập: mã (`str`), số lượng bán (`str`)
- Kết quả: `Đã bán. <tên> còn <n> cuốn.` (bán đúng bằng số tồn thì còn 0)
- Bẫy (tồn giữ nguyên, in `Lỗi: <thông báo>`):
  - Mã không có: `Mã sách <MÃ> không có trong kho`
  - Số lượng sai: `Số lượng phải là số nguyên dương`
  - Bán quá tồn: `Không đủ sách: còn <n> cuốn`

**Chức năng 4 - Top 3 sách tồn nhiều nhất**

- Nhập: không nhập.
- Kết quả: `Top 3 sách tồn nhiều nhất:` rồi tối đa 3 dòng có số thứ tự; tồn bằng nhau giữ thứ tự trong kho
- Bẫy: kho rỗng thì in `Kho sách đang trống.`; kho ít hơn 3 đầu sách thì in hết số có

**Menu**

- Nhập: 1 chuỗi (`str`) là lựa chọn.
- Kết quả: `1` đến `4` chạy chức năng tương ứng; `5` in `Đã đóng sổ kho. Hẹn gặp lại!` rồi dừng
- Bẫy: `abc`, `7`, `2.5`, Enter rỗng thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5` rồi hỏi lại

## 2. Luồng chương trình

```
books = make_books()
lặp mãi:
    in menu, đọc choice (bỏ khoảng trắng hai đầu)
    "1": show_books      -> stock_summary, in từng dòng và dòng tổng
    "2": receive_menu    -> hỏi mã, find_book
            có sách: in tên, tồn; hỏi số lượng; add_stock
            chưa có: hỏi tên, giá, số lượng; add_book (thêm vào cuối)
            ValueError -> in "Lỗi: ..."
    "3": sell_menu       -> hỏi mã, số lượng; sell_book
            kiểm tra theo thứ tự: mã có không, số lượng hợp lệ, đủ tồn
            chỉ khi đạt cả ba mới trừ tồn; ValueError -> in "Lỗi: ..."
    "4": top_menu        -> top_stock(books, 3), in có số thứ tự
    "5": in lời chào, dừng
    khác: in "Lựa chọn không hợp lệ..." rồi lặp tiếp
```

Các hàm nghiệp vụ kiểm tra hết dữ liệu trước khi sửa kho, nên khi báo lỗi kho luôn giữ nguyên

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Nếu gọi `books.sort(...)` thì thứ tự của chính danh sách kho bị đổi, làm sai số thứ tự và thứ tự nhập ban đầu mà các chức năng khác và nhân viên đang dùng, vì vậy `top_stock` dùng `sorted(...)`: tạo một list mới đã sắp xếp theo số tồn giảm dần, rồi cắt lấy k phần tử đầu; list `books` không bị động tới `sorted` ổn định nên các sách tồn bằng nhau giữ nguyên thứ tự tương đối trong kho

Bộ nhớ phụ: list mới chứa n tham chiếu tới các đầu sách, tức O(n) (các đầu sách không bị sao chép). Nếu chỉ cần k phần tử có thể dùng `heapq.nlargest(k, ...)` để giảm còn O

## 4. Big-O

- Chức năng 1 (xem kho): O(n), vì duyệt n đầu sách một lần để in và cộng số cuốn, giá trị
- Chức năng 2 (nhập sách): O(n), vì `find_book` tìm tuần tự trong n đầu sách; cộng dồn hay `append` chỉ O(1)
- Chức năng 3 (bán sách): O(n), vì tìm sách theo mã tuần tự O(n), trừ tồn O(1)
- Chức năng 4 (top 3): O(n log n), vì sắp xếp n đầu sách (Timsort); thêm O(n) bộ nhớ phụ
