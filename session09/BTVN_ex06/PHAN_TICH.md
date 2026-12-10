# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Ban đầu `head = tail = None`.

Sau enqueue TK101: `head -> TK101`, `tail -> TK101`, TK101.next = None.
Sau enqueue TK102: mã cũ không đặt `tail = node`, nên `tail` vẫn trỏ TK101; TK102 chưa được nối vào TK101. Chuỗi thực tế vẫn chỉ là TK101 -> None.
Sau enqueue TK103: cũng không cập nhật tail; nối TK103 vào tail nhưng tail vẫn TK101, vẫn không nối TK102. Kết quả là `head -> TK101 -> TK103 -> None`, `tail -> TK101`, còn TK102 bị cô lập do không nằm trong chuỗi. Vì vậy dequeue lấy TK101 rồi TK103; lần thứ ba không còn head và báo rỗng.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

`enqueue()` sau mỗi lần gắn nút mới phải cập nhật `tail = node`, vừa hợp với hàng rỗng vừa nối nút sau tail. Khi sửa enqueue nhưng chưa sửa peek, peek vẫn trả `tail.value`, tức đơn mới nhất ở cuối hàng thay vì đơn đầu hàng `head.value` sẽ được đóng gói trước. Vì vậy sửa peek để trả `head.value`.

## 3. Hàng rỗng rồi thêm 2 đơn

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Đầu: dequeue TK101, TK102, còn TK103 | TK103 | TK103 | TK103 |
| dequeue TK103 | None | TK103 (trước khi sửa dequeue) | rỗng |
| Sau sửa dequeue, cả head và tail đều None | None | None | rỗng |
| enqueue TK104 | TK104 | TK104 | TK104 |
| enqueue TK105 | TK104 | TK105 | TK104 -> TK105 |

## 4. Sửa dequeue; tail is None

Sau dequeue TK103, nếu `head` trở thành None phải đồng thời đặt `tail = None`, tránh để tail trỏ tới nút đã lấy ra. `enqueue()` dùng `tail is None` để phân biệt hàng rỗng: khi tail None, nút mới vừa là head vừa là tail; trường hợp hàng chưa rỗng thì nối sau tail rồi cập nhật tail.

Test kiểm tra `q.tail is None` ngay sau khi lấy hết vì đây là bất biến quan trọng của hàng rỗng: cả hai con trỏ head và tail đều phải None, `size()` không được dùng thay cho trạng thái liên kết của nút. Chỉ để dequeue giảm size rồi vẫn để tail trỏ nút cũ sẽ làm enqueue không hoạt động đúng vì nó nối nhầm sau nút đã lấy ra.

## 5. Big-O; nếu không có tail

`enqueue`: O(1), `dequeue`: O(1), `peek`: O(1), `size`: O(1). Không có tail, enqueue phải duyệt từ head tới nút cuối để gắn nút mới, nên O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng 1 đơn: enqueue A | `peek() == "A"`, `size() == 1` | Dequeue trả A, head/tail đều None |
| Lấy hết rồi thêm lại: lấy A, thêm X, Y | `tail is None` ngay sau lấy hết; sau đó dequeue X rồi Y | Đóng gói đúng FIFO |
| Peek khi rỗng | `peek()` ném `IndexError("hàng đợi rỗng")` | Không thay đổi hàng |
| Thêm xen kẽ lấy: A, B; dequeue A; thêm C | `peek() == "B"`, rồi dequeue B, C | Tail/head giữ liên kết đúng |
