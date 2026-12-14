# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?
Sau khi gọi play_first(), con trỏ current trỏ đến node ZM001
Sau khi gọi next_song(), current chuyển đến node ZM002
Tuy nhiên, phương thức prev_song() hiện tại lại sử dụng self.current.next, nghĩa là vẫn di chuyển theo chiều tiến đến node tiếp theo
Vì vậy, khi đang ở ZM002 mà bấm "Bài trước", chương trình lại chuyển đến ZM003 thay vì quay về ZM001

## 2. Dòng lệnh cần sửa trong prev_song
Dòng lệnh hiện tại:
self.current = self.current.next

Cần sửa thành:
self.current = self.current.prev

Vì danh sách liên kết đôi có liên kết prev để trỏ đến node đứng trước

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?
Theo mã hiện tại, sau lần bấm "Bài trước" đầu tiên, current đang ở ZM003
Khi bấm lần thứ hai, chương trình thực hiện:
self.current = self.current.next

Vì ZM003 là node cuối nên current.next có giá trị None
Do đó, current trở thành None

Ở dòng:
return "Đang phát: " + self.current.value

chương trình cố truy cập thuộc tính value của None, nên xuất hiện lỗi:
AttributeError: 'NoneType' object has no attribute 'value'

Sau lỗi này, trình phát không còn biết bài đang phát là bài nào vì current đã bị gán thành None

## 4. Vì sao phải kiểm tra biên trước khi dời current?
Cần kiểm tra biên trước khi di chuyển để tránh làm current trở thành None

Ví dụ:
khi đang ở bài cuối mà tiếp tục bấm "Bài tiếp theo", chương trình phải giữ nguyên bài đang phát và trả về thông báo phù hợp

Nếu kiểm tra sau khi di chuyển thì current có thể đã bị thay đổi thành None, làm mất vị trí bài đang phát và gây lỗi khi truy cập value

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current
Có thể kiểm tra bằng hai điều kiện:
- Đang ở bài cuối: self.current.next is None
- Đang ở bài đầu: self.current.prev is None

Trước khi kiểm tra hai điều kiện này cần kiểm tra self.current is None để tránh lỗi khi chưa phát bài nào

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?
Khi trình phát mới được tạo, current có giá trị None vì chưa có bài nào được phát
Nếu gọi next_song() theo mã hiện tại:
self.current = self.current.next

chương trình sẽ báo lỗi:
AttributeError: 'NoneType' object has no attribute 'next'

Lỗi xảy ra ngay tại dòng truy cập self.current.next, vì current đang là None

Cần kiểm tra current trước khi di chuyển và trả về thông báo:
Chưa phát bài nào

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?
Mã hiện tại thực hiện:
self.current = self.head
return "Đang phát: " + self.current.value

Khi danh sách chưa có bài, head bằng None, nên current cũng bằng None

Sau đó chương trình truy cập self.current.value, dẫn đến lỗi AttributeError

Cần kiểm tra danh sách có rỗng hay không trước khi phát:
if self.head is None:
    self.current = None
    return "Danh sách phát đang trống."

Nếu danh sách có bài thì mới gán current = self.head và trả về thông báo đang phát

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?
Với danh sách liên kết đôi, mỗi node có hai liên kết prev và next
Khi bấm "Bài trước" hoặc "Bài tiếp theo", chương trình chỉ cần kiểm tra điều kiện rồi di chuyển current sang node bên cạnh
Vì vậy, mỗi lần bấm nút có độ phức tạp O(1), dù danh sách có 3 hay 3.000 bài
Nếu sử dụng danh sách liên kết đơn, mỗi node chỉ có liên kết next, không có prev
Muốn tìm bài đứng trước bài hiện tại, chương trình phải duyệt từ đầu danh sách để tìm node có next trỏ đến current
Vì vậy, nút "Bài trước" trong danh sách liên kết đơn có độ phức tạp O(n)

Bảng trạng thái

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp |