# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh `add_last` (mã hiện tại)

| Sau lệnh | Các node từ `head` | `tail` đang trỏ tới |
|---|---|---|
| `add_last("ZM001")` | `head` -> `ZM001` -> `None` | `ZM001` |
| `add_last("ZM002")` | `head` -> `ZM001` -> `ZM002` -> `None` | `ZM001` |
| `add_last("ZM003")` | `head` -> `ZM001` -> `ZM003` -> `None` | `ZM001` |

Sau lệnh thứ hai (`add_last("ZM002")`), `tail` vẫn đang trỏ tới **`ZM001`** (không được dời sang `ZM002`).

## 2. Vì sao `ZM002` biến mất?

Vì sau `add_last("ZM002")`, `self.tail` vẫn trỏ vào `ZM001`. Khi gọi `add_last("ZM003")`, nhánh `else` thực hiện `self.tail.next = node`, tức là gán `ZM001.next = ZM003`, ghi đè lên liên kết cũ `ZM001.next` (trước đó đang trỏ tới `ZM002`).

Node `ZM002` **không còn được node nào (hay `head`, `tail`) trỏ tới nữa**, nên bị tách khỏi danh sách (và bị thu gom rác).

## 3. Dòng lệnh cần thêm trong `add_last`, và thêm ở nhánh nào

Trong `add_last`, cần thêm dòng:

```python
self.tail = node
```

vào cuối **nhánh `else`** (ngay sau `self.tail.next = node`) để cập nhật `tail` luôn trỏ tới node mới vừa thêm vào cuối danh sách.

## 4. `head` và `tail` của `morning` sau `add_first("ZM010")`

- `morning.head`: trỏ tới node **`ZM010`** (`Node("ZM010", None)`).
- `morning.tail`: vẫn là **`None`** (vì `add_first` trong mã hiện tại không cập nhật `self.tail` khi danh sách rỗng).

## 5. Vì sao `self.tail.next = node` báo `AttributeError`?

Khi gọi `morning.add_last("ZM011")`:
- Vì `self.head` đang là `ZM010` (không phải `None`), điều kiện `if self.head is None:` là sai nên chương trình đi vào nhánh `else`.
- Ở nhánh `else`, lệnh `self.tail.next = node` truy cập thuộc tính `.next` trên `self.tail`, nhưng `self.tail` đang là `None`, nên Python báo `AttributeError: 'NoneType' object has no attribute 'next'`.

## 6. `add_first` cần làm thêm gì khi danh sách đang rỗng?

Khi danh sách đang rỗng (`self.tail is None`, hoặc kiểm tra trước khi gán `self.head`), node mới chèn vừa là phần tử đầu vừa là phần tử cuối, nên `add_first` cần cập nhật:

```python
if self.tail is None:
    self.tail = node
```

## 7. Vì sao số bài là 3? Phương thức nào quên tăng `size`?

Người nghe đã thêm 4 bài (`ZM001`, `ZM002`, `ZM003` bằng `add_last` và `ZM000` bằng `add_first`), nhưng phương thức **`add_first` quên tăng `self.size += 1`**. Vì vậy chỉ có 3 lần `add_last` tăng `size`, dẫn đến `playlist.size` bằng `3` thay vì `4`.

## 8. Sau khi sửa, hai thao tác còn là $O(1)$ không? Vì sao?

**Có**, cả `add_first` và `add_last` đều có độ phức tạp thời gian **$O(1)$**:
- `add_first` chỉ tạo 1 node mới, gán con trỏ `head` (và `tail` nếu rỗng), tăng `size` — số phép toán cố định, không phụ thuộc số phần tử $n$.
- `add_last` nối trực tiếp qua con trỏ `self.tail.next` và dời `self.tail` — không cần duyệt danh sách từ `head` để tìm cuối.
