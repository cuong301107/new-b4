# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --------- | ------------------- | ------------------------ | ----------------------- |
| Xem lịch sử | Lựa chọn thứ tự: chuỗi `1` hoặc `2` | Danh sách mới nhất trước hoặc cũ nhất trước, rồi `<n> mục` | `Lựa chọn không hợp lệ.` |
| Xem một phim | Tên phim dạng chuỗi | `Đã ghi <tên> vào lịch sử.`; có thể thêm `Đã bỏ mục cũ nhất: <tên>.` | Tên rỗng hoặc trên 40 ký tự: `Lỗi: Tên phim phải có từ 1 đến 40 ký tự` |
| Xóa mục vừa xem | Không cần nhập | `Đã xóa <tên> khỏi lịch sử.` | Lịch sử rỗng: `Lỗi: Lịch sử xem đang trống` |
| Nhập mục cũ | Tên phim dạng chuỗi | `Đã nhập <tên> vào đầu lịch sử.` | Đủ 6 mục: `Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ`; tên sai: `Lỗi: Tên phim phải có từ 1 đến 40 ký tự` |
| Thoát | Không cần nhập | `Hẹn gặp lại trên Galaxy Play!` | Không có |

## 2. Luồng chương trình
Chương trình tạo lịch sử mẫu rồi lặp menu chính. Với lựa chọn 1, nhập thứ tự xem xuôi hoặc ngược. Với lựa chọn 2, chuẩn hóa tên bằng `check_title`, thêm vào cuối, nếu vượt 6 thì xóa đầu. Với lựa chọn 3, xóa phần tử cuối. Với lựa chọn 4, kiểm tra tên rồi kiểm tra giới hạn và thêm ở đầu. Mỗi thao tác bắt lỗi `ValueError` để in `Lỗi: ...`, không dừng chương trình. Lựa chọn 5 kết thúc vòng lặp

## 3. Sơ đồ prev, next
Ba node: `A <-> B <-> C`

`remove_first` với ba node:

```text
Trước: head -> A <-> B <-> C <- tail
Sau:   head -> B <-> C <- tail
       head.prev = None
       C.prev = B
       size giảm 1
```

`remove_last` với ba node:

```text
Trước: head -> A <-> B <-> C <- tail
Sau:   head -> A <-> B <- tail
       tail.next = None
       B.next = None
       size giảm 1
```

Một node `A`:

```text
Trước: head/tail -> A, A.prev = None, A.next = None
remove_first hoặc remove_last:
Sau: head = None, tail = None, size = 0
```

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
| -------- | --------------------- | --------------------- | ------- |
| `add_first` | O(1) | O(1) | Cập nhật `next`; danh sách đôi còn gắn `prev` |
| `add_last` | O(1) nếu có `tail` | O(1) | Gắn hai chiều |
| `remove_first` | O(1) | O(1) | Cập nhật đầu |
| `remove_last` | O(n) nếu không có `tail` ngược | O(1) | Danh sách đơn phải duyệt để tìm node đứng trước |
| In mới nhất trước | O(n) | O(n) | Danh sách đơn duyệt rồi đảo; danh sách đôi duyệt ngược từ `tail` |

Bộ nhớ thêm mỗi node:

Danh sách đơn thêm một liên kết `next`, vì vậy mỗi node cần giá trị và một con trỏ. Danh sách đôi thêm cả `prev` và `next`, nên mỗi node cần hai con trỏ. Đổi lại, danh sách đôi có thể xóa cuối và duyệt ngược trong `O(n)` hoặc `O(1)` theo thao tác mà không duyệt.
