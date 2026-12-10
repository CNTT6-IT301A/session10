# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags` | `text`: chuỗi mô tả sản phẩm | `None` | Chuỗi lỗi đầu tiên: không khớp, thẻ đóng không có thẻ mở, hoặc thẻ mở chưa đóng |
| `review_message` | `text`: chuỗi mô tả sản phẩm | `"Hợp lệ (n thẻ)."` n đếm mọi thẻ nhận diện được, gồm thẻ tự đóng | `"Từ chối: <dòng lỗi check_tags>"` |

## 2. Ngăn xếp lưu gì; chạy tay

| Thẻ (vị trí) | Ngăn xếp sau thẻ |
|---|---|
| Khởi tạo | `[]` |
| `<b>` vị trí 0 | `[("b", 0)]` |
| `<i>` vị trí 8 | `[("b", 0), ("i", 8)]` |
| `</b>` vị trí 14 | Top là `"i"` nên lỗi; không pop |

## 3. Ba kiểu sai và ba thông báo

Lồng sai tương ứng thẻ đóng không khớp: `"Thẻ </b> ở vị trí ... không khớp với <i> ở vị trí ..."`.
Thẻ đóng thừa không có thẻ mở tương ứng: `"Thẻ </u> ở vị trí 12 không có thẻ mở"`.
Hết mô tả còn thẻ mở hoặc thẻ đóng ngoài thứ tự là thiếu thẻ đóng: báo `"Thẻ <i> ở vị trí 8 chưa đóng"`; trong trường hợp một thẻ đóng lồng sai, báo không khớp trước, không chờ tới cuối.

## 4. Thẻ chưa đóng: báo thẻ nào

Ngăn xếp lưu các thẻ mở theo thứ tự lồng. Khi hết mô tả, phần tử cuối cùng là thẻ mở sau cùng và cũng là thẻ bên trong cùng chưa được đóng; báo nó trước.

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `<b><i>x</i></b>` | Hợp lệ (4 thẻ) | Đúng kết quả mong đợi |
| `<b>Giảm <i>50%</b></i>` | Lỗi không khớp tại `</b>` vị trí 14 với `<i>` vị trí 8 | Đúng kết quả mong đợi |
| `Giá < 100k, </u>bảo hành` | Lỗi `</u>` vị trí 12 không có thẻ mở | Đúng kết quả mong đợi |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | Lỗi `</ul>` vị trí 28 không khớp `<li>` vị trí 15 | Đúng kết quả mong đợi |
| `<br/><B>x</b>` | Hợp lệ (3 thẻ) | Đúng kết quả mong đợi |
| `<b>Hàng <i>mới` | Lỗi `<i>` vị trí 8 chưa đóng | Đúng kết quả mong đợi |
| `Giá < 100k và > 50k` | Hợp lệ (0 thẻ) | Đúng kết quả mong đợi |

Cách đếm số thẻ mở và đóng riêng từng tên không đủ để kiểm tra thứ tự. Ví dụ `<b><i></b></i>` có mỗi tên mở/đóng đủ một lần, nhưng `</b>` gặp top `<i>` nên không hợp lệ.

Nếu sau này cho phép thuộc tính như `<a href=...>`, cần đổi phần nhận diện tên thẻ trong `find_tags`/bộ tách thẻ để lấy tên thẻ trước khoảng trắng hoặc ký tự thuộc tính, đồng thời xử lý dấu `>` trong giá trị thuộc tính. Ngăn xếp, luật so khớp top, cách phát hiện thẻ mở/đóng và báo lỗi vị trí thì giữ nguyên.

## 6. Độ phức tạp

`find_tags(text)` duyệt mô tả một lần nên O(n). `check_tags` duyệt tối đa t thẻ và mỗi thẻ thực hiện push/pop/so sánh O(1), nên O(n+t); vì t <= n/2 trong chuỗi thẻ, có thể ghi gọn O(n). Ngăn xếp phụ lưu tối đa t thẻ mở, bộ nhớ O(t); tổng bộ nhớ của `find_tags` cộng ngăn xếp là O(t). Trường hợp ngăn xếp rất sâu 20.000 thẻ không dùng đệ quy nên không tràn stack.
