# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| Khởi tạo; push TH01 | `[]`; `["TH01"]` | Không trả về |
| push TH02 | `["TH01", "TH02"]` | Không trả về |
| push TH03 | `["TH01", "TH02", "TH03"]` | Không trả về |
| peek() | `["TH01", "TH02", "TH03"]` | TH01 (sai) |
| pop() | `["TH02", "TH03"]` | TH01 (sai) |
| pop() | `["TH03"]` | TH02 (mã hiện tại dùng `pop(0)`) |
| pop() | `[]` | TH03 |
| peek() trên rỗng | `[]` | `list index out of range` |

## 2. Đỉnh ở đầu hay cuối list; push và pop

Mã hiện tại đặt đỉnh ở **đầu** list (`self._items[0]`) nhưng `push()` lại thêm phần tử bằng `append()` vào **cuối** list. Hai đầu không trùng nhau nên thứ tự không thành LIFO. Sau sửa, đỉnh ở cuối list: `push()` dùng `append`, `pop()` dùng `pop()` ở cùng cuối, vì vậy phần tử sau cùng được lấy trước.

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

Với chồng n thùng, `pop(0)` xóa phần tử đầu rồi dịch n-1 tham chiếu còn lại sang trái. Một lần pop là O(n); lấy hết n thùng là O(n²). Sau sửa `pop()` ở cuối là O(1), nên lấy hết n thùng là O(n); trường hợp 100.000 thùng thỏa dưới 0,5 giây.

## 4. peek trên chồng rỗng

`peek()` cũ truy cập `self._items[0]` khi list rỗng; list không có phần tử 0 nên Python tự ném `IndexError: list index out of range`. Sau sửa, `peek()` kiểm tra `is_empty()` trước rồi ném `IndexError("ngăn xếp rỗng")`.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Với ba lần push theo thứ tự TH01, TH02, TH03 rồi xen kẽ pop hợp lệ, chỉ có 5 thứ tự hoán vị hợp lệ:

- TH01 TH02 TH03: push TH01 rồi pop; push TH02 rồi pop; push TH03 rồi pop.
- TH01 TH03 TH02: push TH01 rồi pop; push TH02 rồi push TH03; pop TH03 rồi pop TH02.
- TH02 TH01 TH03: push TH01 rồi push TH02; pop TH02 rồi pop TH01; push TH03 rồi pop TH03.
- TH02 TH03 TH01: push TH01 rồi push TH02; pop TH02; push TH03; pop TH03 rồi pop TH01.
- TH03 TH02 TH01: push đủ ba rồi lấy liên tiếp.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: `peek()`, `pop()` | Cả hai đều ném `IndexError("ngăn xếp rỗng")` | Đúng đặc tả |
| Chồng 1 thùng: push TH01 | `peek() == "TH01"`, `size() == 1` | Pop trả TH01; chồng rỗng |
| Push sau khi đã pop: push TH01, pop, push TH09 | `peek() == "TH09"`, `size() == 1` | Phần tử cũ không còn; đỉnh mới ở cuối |
| peek liên tiếp hai lần: push TH01, TH02 | Hai lần đều trả TH02; `size() == 2` | Không làm thay đổi chồng |
