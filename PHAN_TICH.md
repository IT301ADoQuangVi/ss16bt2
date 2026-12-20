# PHÂN TÍCH VÀ THIẾT KẾ: PHÚC LONG SHIFT SALES CLI

## 1. Input / Output của từng chức năng

| Chức năng | Input | Output khi hợp lệ | Trường hợp lỗi / bẫy |
|---|---|---|---|
| 1. Xem thực đơn | Lựa chọn `1` | In mã món, tên món và giá theo thứ tự trong `menu` | Không có dữ liệu nhập thêm |
| 2. Bán món | Mã món và số ly | Chuẩn hóa mã bằng `strip().upper()`, cộng số ly vào `sales`, trả tên món và tổng số ly của món | Mã không tồn tại: `Không có món <MÃ>`; số ly rỗng, chữ, số thập phân, nhỏ hơn 1 hoặc lớn hơn 20: `Số ly phải từ 1 đến 20`. Dữ liệu sai không làm đổi `sales` |
| 3. Thống kê ca | Lựa chọn `3` | In từng món đã bán theo thứ tự thực đơn, số ly, doanh thu; cuối cùng in tổng doanh thu | Ca chưa bán món nào: chỉ in `Tổng doanh thu: 0đ` |
| 4. Món bán chạy nhất | Lựa chọn `4` | In tên món có số ly cao nhất và số ly; nếu đồng hạng, in tất cả theo thứ tự thực đơn | Ca chưa bán món nào: `Ca này chưa bán món nào` |
| 5. Thoát | Lựa chọn `5` | In `Đã chốt ca. Tạm biệt!` và kết thúc vòng lặp | Lựa chọn ngoài 1-5: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại menu |

## 2. Luồng chương trình

1. Tạo thực đơn bằng `make_menu()` và tạo dict `sales = {}` cho ca mới.
2. In menu chính, nhận lựa chọn của nhân viên.
3. Dùng `match case` để xử lý lựa chọn:
   - `1`: duyệt thực đơn và in món.
   - `2`: nhận mã món và số ly, gọi `sell()`. Nếu hàm phát sinh `ValueError`, in `Lỗi: ...` và tiếp tục vòng lặp.
   - `3`: gọi `shift_report()` và in từng dòng kết quả.
   - `4`: gọi `best_sellers()`. Nếu ca trống, bắt lỗi và in thông báo.
   - `5`: in lời chào kết thúc và `break`.
   - Trường hợp khác: báo lựa chọn không hợp lệ.
4. Mỗi lần bán hợp lệ được cộng dồn ngay vào `sales`; không lưu danh sách từng giao dịch.

## 3. Chạy tay dict `sales`

Với kịch bản kiểm tra CLI có các giao dịch:

| Lần thao tác | Kết quả | Dict `sales` sau thao tác |
|---|---|---|
| Ban đầu | Mở ca mới | `{}` |
| Bán `td02`, 3 ly | Chuẩn hóa thành `TD02`, bán thành công | `{'TD02': 3}` |
| Bán `XX99`, 1 ly | Mã món không tồn tại, báo lỗi | `{'TD02': 3}` |
| Bán `CF03`, 25 ly | Số ly ngoài khoảng, báo lỗi | `{'TD02': 3}` |
| Bán `CF03`, 3 ly | Bán cà phê sữa thành công | `{'TD02': 3, 'CF03': 3}` |
| Bán `TD02`, 1 ly | Cộng thêm vào món trà đào | `{'TD02': 4, 'CF03': 3}` |

Các thao tác lỗi không làm thay đổi dict. Khi thống kê, thứ tự hiển thị vẫn theo thực đơn: Trà đào trước Cà phê sữa.

## 4. So sánh cách lưu list và cách đếm bằng dict

Gọi `N` là tổng số lần bán trong ca, `M` là số món trong thực đơn.

| Tiêu chí | Cách cũ: lưu list rồi đếm cuối ca | Cách mới: dict đếm ngay |
|---|---|---|
| Ghi một lần bán | `append` trung bình `O(1)`; cần giữ cả giao dịch | Tra cứu và cập nhật dict trung bình `O(1)` |
| Bộ nhớ lưu số liệu bán | `O(N)` giao dịch | `O(M)` mã món đã bán |
| Thống kê cuối ca | Đếm lại từng món bằng cách quét lịch sử, `O(N × M)` | Duyệt thực đơn và đọc dict, `O(M)` |
| Chuẩn hóa mã | Nếu không chuẩn hóa, `td02` và `TD02` bị xem là khác nhau | Chuẩn hóa `strip().upper()` trước khi tra cứu |

Vì thực đơn có số món hữu hạn và mỗi lần bán chỉ cập nhật một khóa, dict giúp ghi nhận giao dịch nhanh, tiết kiệm bộ nhớ và thống kê cuối ca hiệu quả hơn. Các độ phức tạp tra cứu/cập nhật dict là trung bình; trường hợp xấu nhất của bảng băm có thể cao hơn.
