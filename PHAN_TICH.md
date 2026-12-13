# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags(text)` | `text` (`str`: mô tả sản phẩm). | `None` (mọi thẻ đóng/mở đúng cặp, đúng thứ tự lồng). | - Bẫy 1 (lồng sai): `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"`<br>- Bẫy 2 (thiếu thẻ mở, bỏ qua `< 100k`): `"Thẻ </u> ở vị trí 12 không có thẻ mở"`<br>- Bẫy 3 (chưa đóng): `"Thẻ <i> ở vị trí 8 chưa đóng"` (hoặc báo không khớp nếu gặp thẻ đóng bao ngoài trước)<br>- Bẫy 4 (`<br/>`, `<B>...</b>`): `None`<br>- Bẫy 5 (20.000 thẻ lồng): `None` |
| `review_message(text)` | `text` (`str`: mô tả sản phẩm). | `"Hợp lệ (<k> thẻ)."` (đếm mọi thẻ do `find_tags` tìm được, kể cả `<br/>`). | `"Từ chối: <dòng lỗi từ check_tags>"` |

## 2. Ngăn xếp lưu gì; chạy tay

- **Ngăn xếp lưu gì cho mỗi thẻ mở**: Lưu bộ `(open_name, pos)` gồm tên thẻ mở đã chuyển về chữ thường (để so khớp không phân biệt hoa/thường và in `<ten>` chữ thường khi báo lỗi) cùng `pos` (chỉ số của dấu `<` trong mô tả).
- **Chạy tay trên `"<b>Giảm <i>50%</b></i>"`**:

| Thẻ (vị trí) | Ngăn xếp sau thẻ |
|---|---|
| `<b>` (vị trí `0`) | `[("b", 0)]` |
| `<i>` (vị trí `8`) | `[("b", 0), ("i", 8)]` |
| `</b>` (vị trí `14`) | Pop `("i", 8)` thấy `"i" != "b"` $\rightarrow$ dừng ngay, báo `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` |

## 3. Ba kiểu sai và ba thông báo

So sánh với bài toán kiểm tra dấu ngoặc ở Lesson 02:

1. **Đóng sai cặp (ngoặc đóng không khớp với ngoặc mở trên đỉnh ngăn xếp)** $\rightarrow$ `"Thẻ </ten> ở vị trí <p> không khớp với <mo> ở vị trí <q>"`.
2. **Thừa dấu đóng (gặp ngoặc đóng khi ngăn xếp đang rỗng)** $\rightarrow$ `"Thẻ </ten> ở vị trí <p> không có thẻ mở"`.
3. **Thừa dấu mở (duyệt hết chuỗi mà ngăn xếp vẫn chưa rỗng)** $\rightarrow$ `"Thẻ <mo> ở vị trí <q> chưa đóng"`.

- **Phản biện cách chỉ đếm số thẻ mở và số thẻ đóng từng tên**: Cách này **sai** vì không kiểm tra được thứ tự và cấu trúc lồng nhau. Ví dụ: `"</b><b>"` hoặc `"<b>Giảm <i>50%</b></i>"` đều có số thẻ mở bằng số thẻ đóng cho từng tên (`1 <b>`, `1 </b>`, `1 <i>`, `1 </i>`), nhưng cả hai mô tả đều sai hoàn toàn.
- **Nếu sau này cho phép thuộc tính trong thẻ (ví dụ `<a href="...">`)**:
  - Phần phải đổi: `find_tags(text)` (nhận diện tên thẻ trước khoảng trắng đầu tiên bên trong `<...>`, không đòi hỏi toàn bộ `core.isalpha()`) và cách trích tên thẻ mở (cắt đến khoảng trắng đầu tiên trước khi `.lower()`).
  - Phần giữ nguyên: toàn bộ logic ngăn xếp push/pop, bỏ qua thẻ tự đóng `/>` và ba mẫu thông báo lỗi.

## 4. Thẻ chưa đóng: báo thẻ nào

Khi kết thúc mô tả mà ngăn xếp vẫn còn nhiều thẻ chưa đóng, thẻ cần báo là thẻ **mở sau cùng** (nằm ở đỉnh ngăn xếp `stack[-1]`). Vì theo quy tắc lồng nhau (LIFO), thẻ mở sau cùng là thẻ nằm ở lớp trong cùng và phải được đóng trước tiên; chỉ ra đúng thẻ này giúp người bán sửa ngay từ chỗ thiếu gần nhất mà không bị rối bởi các thẻ bao ngoài.

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `"<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>"` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `"<b>Giảm <i>50%</b></i>"` (Bẫy 1) | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `"Giá < 100k, </u>bảo hành 12 tháng"` (Bẫy 2) | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `"<B>Hàng chính hãng</b>"` (Bẫy 4) | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| `"<ul><li>Màu đen<li>Màu trắng</ul>"` (Bẫy 3) | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `"<b>Hàng <i>mới"` (Bẫy 3) | `Thẻ <i> ở vị trí 8 chưa đóng` | `Thẻ <i> ở vị trí 8 chưa đóng` |
| `"<b>" * 20000 + "x" + "</b>" * 20000` (Bẫy 5) | `None` (không lỗi đệ quy) | `None` (đạt `test_mo_ta_dai`) |

## 6. Độ phức tạp

- **Thời gian**: $O(n + t) = O(n)$ (với $n$ là độ dài `text`, $t \le n$ là số thẻ). `find_tags(text)` duyệt qua chuỗi một lượt trong $O(n)$ (hoặc $O(n)$ tổng cộng vì `find(">", i)` chỉ quét phần mở đầu đến `>`), và `_validate_tags(tags)` duyệt $t$ thẻ, mỗi thẻ thao tác `append`/`pop` trên ngăn xếp trong $O(1)$.
- **Bộ nhớ phụ**: $O(t)$ để lưu danh sách `tags` và ngăn xếp `stack` (trường hợp xấu nhất lồng sâu toàn thẻ mở thì `stack` chứa tối đa $t$ phần tử).
