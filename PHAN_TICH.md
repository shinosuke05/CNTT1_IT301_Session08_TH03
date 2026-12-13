# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str, kỳ vọng "1".."5") | Hiển thị chức năng tương ứng; chọn "5" in Đã lưu danh sách đặt cọc. Tạm biệt! và thoát | Nhập sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem toàn bộ | sub = "1" (str) | In to_text() rồi in Tổng: <n> khách | Menu phụ sai (!= "1", "2"): Lựa chọn không hợp lệ. |
| 1. Xem 1 trang 3 khách | sub = "2", start_text (str số nguyên 1..n) | In tối đa 3 dòng <vị trí>. <mã> | Danh sách rỗng: Lỗi: Danh sách đặt cọc đang trống<br>Không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>Ngoài 1..n: Lỗi: Vị trí phải từ 1 đến <n> |
| 2. Khách đặt cọc | text (str dạng KH + 3 chữ số) | Đã nhận cọc của <mã>, vị trí <n>. | Sai định dạng: Lỗi: Mã khách phải có dạng KH và 3 chữ số<br>Trùng mã: Lỗi: Khách <mã> đã có trong danh sách |
| 3. Chèn khách ưu tiên | text (str), position_text (str số nguyên 1..n+1) | Đã chèn <mã> vào vị trí <pos>. | Kiểm tra mã trước: sai dạng hoặc trùng mã báo như chức năng 2<br>Sau đó kiểm tra vị trí: không phải số nguyên báo Lỗi: Vị trí phải là số nguyên; ngoài 1..n+1 báo Lỗi: Vị trí phải từ 1 đến <n+1> |
| 4. Hủy suất theo vị trí | position_text (str số nguyên 1..n) | Đã hủy suất của <mã> (vị trí <pos>). | Danh sách rỗng: Lỗi: Danh sách đặt cọc đang trống<br>Không phải số nguyên: Lỗi: Vị trí phải là số nguyên<br>Ngoài 1..n: Lỗi: Vị trí phải từ 1 đến <n> |

## 2. Luồng chương trình
1. Khởi tạo danh sách mẫu customers = make_list() (KH101 -> KH102 -> KH103 -> KH104 -> KH105 -> None).
2. Vào vòng lặp while True: gọi show_menu(), nhận choice = input("Chọn chức năng (1-5): ").strip().
3. Nếu choice == "1":
   - In 1. Toàn bộ  2. Một trang 3 khách, nhận sub = input("Chọn cách xem: ").strip().
   - Nếu sub == "1": in customers.to_text() và Tổng: <count> khách.
   - Nếu sub == "2": nhận start_text = input("Từ vị trí: "), gọi page(customers, start_text). Nếu gặp ValueError thì in Lỗi: <err>, ngược lại in từng dòng <pos>. <code>.
   - Khác "1", "2": in Lựa chọn không hợp lệ..
4. Nếu choice == "2":
   - Nhận text = input("Mã khách: "), gọi deposit(customers, text).
   - Thành công in Đã nhận cọc của <code>, vị trí <pos>.; lỗi ValueError in Lỗi: <err>.
5. Nếu choice == "3":
   - Nhận text = input("Mã khách: ") và pos_text = input("Vị trí chèn: "), gọi prioritize(customers, text, pos_text) (kiểm tra mã trước, vị trí sau).
   - Thành công in Đã chèn <code> vào vị trí <pos>.; lỗi ValueError in Lỗi: <err>.
6. Nếu choice == "4":
   - Nhận pos_text = input("Vị trí hủy: "), gọi cancel_at(customers, pos_text).
   - Thành công in Đã hủy suất của <code> (vị trí <pos>).; lỗi ValueError in Lỗi: <err>.
7. Nếu choice == "5": in Đã lưu danh sách đặt cọc. Tạm biệt! và break.
8. Các choice khác: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5..
## 3. Sơ đồ con trỏ khi chèn, hủy
Giả sử danh sách đang có $n = 3$ khách: head -> [KH101] -> [KH102] -> [KH103] <- tail (cuối trỏ tới None).

### a. Chèn vào vị trí 1 (index = 0, đầu danh sách)
Chèn KH200 vào đầu:
 Thay đổi con trỏ:
   new_node.next trỏ tới head cũ (KH101).
   head cập nhật trỏ tới new_node (KH200).
   tail không đổi (trừ trường hợp danh sách ban đầu rỗng thì cả head và tail đều trỏ tới new_node).

text
Trước:  head -> [KH101] -> [KH102] -> [KH103] -> None
                                         ^
                                        tail

Chèn:   [KH200] --(1. next)--> [KH101] -> [KH102] -> [KH103] -> None
           ^                                            ^
      (2. head)                                        tail\

## 4. Số node đi qua và Big-O

| Phương thức | Số node đi qua (vị trí k) | Big-O |
|---|---|---|
| get(index) | Đi qua $k$ node (từ head thực hiện $k - 1$ bước nhảy .next để tới node cần lấy) | $O(n)$ |
| insert_at(index, val) |- Nếu $k = 1$ hoặc $k = n + 1$: $0$ bước duyệt (dùng trực tiếp head / tail)- Nếu $1 < k \le n$: đi qua $k - 1$ node để tới prev | $O(n)$ |
| remove_at(index) | - Nếu $k = 1$: $0$ bước duyệt (cập nhật thẳng head)- Nếu $1 < k \le n$: đi qua $k - 1$ node để tới prev (kể cả khi xóa cuối ở $k = n$ vì danh sách liên kết đơn không có con trỏ ngược)$O(n)$ | $O(n)$ |
| page(customers, start) | Đi qua $k - 1$ node để tới vị trí start, sau đó đi tiếp tối đa $3$ (PAGE_SIZE) node | $O(n)$ |

## 5. So với list Python
Khi chèn một khách mới vào vị trí 1 (đầu danh sách có $n$ phần tử):Danh sách liên kết đơn (PreorderList):Chi phí: $O(1)$ thao tác con trỏ.Cơ chế: Chỉ cần tạo một Node mới, gán new_node.next = self.head và cập nhật self.head = new_node. Toàn bộ các node phía sau (KH101, KH102,...) giữ nguyên địa chỉ trong bộ nhớ, không phải sao chép hay dịch chuyển bất kỳ phần tử nào.list (mảng động) trong Python (customers.insert(0, value)):Chi phí: $O(n)$ thời gian.Cơ chế: list của Python lưu trữ các tham chiếu phần tử trên một vùng nhớ liền kề. Để chèn vào chỉ số 0, hệ thống bắt buộc phải dịch chuyển toàn bộ $n$ phần tử hiện có sang phải 1 ô nhớ (n - 1 -> n, ..., 0 -> 1) để tạo chỗ trống ở đầu mảng, sau đó mới ghi phần tử mới vào vị trí 0 (chưa kể trường hợp mảng đầy phải cấp phát vùng nhớ mới lớn hơn và chép toàn bộ sang).