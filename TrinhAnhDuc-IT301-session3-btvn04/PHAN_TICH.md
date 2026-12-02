# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | chuỗi `1` hoặc `2` cho menu phụ | `1. NV03 \| Lê Phong \| 150 triệu` … (cách 2: doanh số giảm dần); bảng rỗng: `Chưa có nhân viên nào.` | chọn khác 1/2: `Lựa chọn không hợp lệ.` |
| 2 (2 thao tác) | mã (chuỗi), doanh số thêm (chuỗi số) | `Đã cập nhật: NV05 \| Đỗ Khoa \| 85 triệu` / `Đã xóa NV03 - Lê Phong. Còn 4 nhân viên.` | mã sai: `Lỗi: Không có nhân viên NV09`; số sai: `Lỗi: Doanh số phải là số nguyên dương` — bảng giữ nguyên |
| 3 | không nhập | `Cao nhất: NV03 \| Lê Phong \| 150 triệu` và `Thấp nhất: NV05 \| Đỗ Khoa \| 60 triệu` | bảng rỗng: `Chưa có nhân viên nào.` |
| 4 (2 thống kê) | `1`/`2`; ngưỡng KPI (chuỗi số) | `Đạt KPI 100 triệu: 2/5 nhân viên.` / `Doanh số trung bình: 104,0 triệu.` | ngưỡng sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`; bảng rỗng: `Chưa có nhân viên nào.` |
| Menu chính, menu phụ | số `1-5`, `1-2` | in lại menu sau mỗi lượt | menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| 5 | `5` | `Đã chốt bảng doanh số. Tạm biệt!` | — |

Ghi chú dữ liệu: mỗi nhân viên là `[mã, họ tên, doanh số (triệu)]`; `make_staff()` trả bản sao để test không ảnh hưởng bảng mẫu.

## 2. Luồng chương trình

```
staff = make_staff()
lặp:
    in menu chính
    đọc lựa chọn
    nếu 1: nếu staff rỗng -> in EMPTY; ngược lại hỏi 1/2 -> in bảng gốc hoặc ranking(staff)
    nếu 2: hỏi 1/2
           1: đọc mã, đọc doanh số -> add_sales (bắt ValueError -> in "Lỗi: ...")
           2: đọc mã -> remove_staff (bắt ValueError -> in "Lỗi: ...")
    nếu 3: best, worst = best_and_worst(staff) -> in 2 dòng hoặc EMPTY
    nếu 4: nếu staff rỗng -> in EMPTY; ngược lại hỏi 1/2
           1: đọc ngưỡng -> count_kpi -> in "Đạt KPI <ngưỡng> triệu: x/n nhân viên."
           2: average_sales -> in 1 chữ số thập phân, dấu phẩy
    nếu 5: in "Đã chốt bảng doanh số. Tạm biệt!"; dừng
    ngược lại: in thông báo menu chính sai
```

Bất biến: mọi thao tác sai (mã không có, số không hợp lệ) đều báo lỗi và **không** sửa `staff`; chỉ `add_sales`/`remove_staff` thành công mới đổi bảng.

## 3. Xếp hạng: sort() hay sorted()

- `staff.sort(...)` sắp xếp **tại chỗ**, làm đổi thứ tự bảng gốc — vi phạm yêu cầu vì bảng gốc dùng để chấm công.
- `sorted(staff, key=lambda s: -s[2])` tạo **list mới**, bảng gốc giữ nguyên. Đây là sắp xếp **ổn định**, nên doanh số bằng nhau giữ đúng thứ tự trong bảng (NV02 trước NV04).

Chọn `sorted()`. Bộ nhớ phụ O(n) cho list mới; thời gian O(n log n). Với yêu cầu "không đổi thứ tự bảng", đây là đánh đổi bắt buộc và chấp nhận được.

## 4. Cao nhất và thấp nhất trong một lượt

Khởi tạo `cao_nhat = thap_nhat = staff[0]`, duyệt một vòng, cập nhật khi `>` (cao nhất) và `<` (thấp nhất). Dùng so sánh nghiêm ngặt nên khi bằng nhau luôn giữ người đứng trước.

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) (bản sao khi dùng `sorted`) |

Với hàng trăm nghìn nhân viên, cách một lượt duyệt nhanh hơn và không cấp phát thêm bộ nhớ; đây cũng là lý do đề cấm `max()`, `min()` và sắp xếp trong hàm này.
