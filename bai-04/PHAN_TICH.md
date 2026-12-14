# Phân tích lỗi: lịch sử nghe nhạc

## 1. Sau bốn lệnh add_last, prev của ZM004 và của ZM002 là gì?

Cả hai đều là `None`, vì `add_last` không hề gán `prev`.

## 2. Vì sao duyệt xuôi đủ bốn bài, duyệt ngược chỉ được một bài?

Duyệt xuôi đi theo `next`, mà `next` đã được nối đủ. Duyệt ngược đi theo `prev`, bắt đầu từ `ZM004`, gặp ngay `ZM004.prev = None` nên dừng.

## 3. Dòng lệnh cần thêm trong add_last: ở nhánh nào, trước hay sau self.tail = node, vì sao?

Thêm `node.prev = self.tail` vào nhánh `else`, **trước** `self.tail = node`. Lúc đó `tail` còn là node cũ. Nếu viết sau thì `node.prev` trỏ vào chính nó, duyệt ngược sẽ lặp mãi.

## 4. Sau khi sửa add_last, dòng "Bài đứng trước bài cũ nhất" in ra gì? Vì sao?

In ra một đối tượng Node, dạng `<__main__.Node object at 0x...>`. `head` mới là `ZM002`, nhưng `ZM002.prev` vẫn trỏ tới `ZM001` đã bỏ.

## 5. Lệnh cần thêm trong remove_first để head mới không còn liên kết về node đã bỏ

`self.head.prev = None` (chỉ chạy khi `head` mới khác `None`).

## 6. Lịch sử một bài: sau remove_first thì head, tail là gì? Sửa thế nào?

`head` là `None`, còn `tail` vẫn trỏ tới `ZM010` (bài "ma"). Sửa: nếu `self.head is None` thì gán `self.tail = None`.

## 7. remove_first trên lịch sử trống: vì sao AttributeError? Kiểm tra gì, báo lỗi nào?

`head` là `None`, mà `None` không có `.value`. Đầu phương thức kiểm tra `self.head is None`, rồi `raise IndexError("lịch sử nghe đang trống")`.

## 8. Vì sao không báo lỗi mà kết quả vẫn sai? Phát hiện loại lỗi này bằng cách nào?

`None` là giá trị hợp lệ của `prev`, nên vòng lặp chỉ dừng sớm chứ Python không coi là lỗi. Đây là **lỗi logic**. Cách phát hiện: viết test so sánh với kết quả đúng, kiểm tra cả hai chiều duyệt, `head`, `tail` và `size`.
