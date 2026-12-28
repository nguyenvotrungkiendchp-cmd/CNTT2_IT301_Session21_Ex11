# Phân tích và thiết kế: cước theo vùng và khối lượng
## 1. Input / Output
| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| `table_error` | `limits` là list int và `fees` là list int | `none` nếu số mức cước bằng số ngưỡng cộng một và ngưỡng dương tăng dần | chuỗi `số mức cước phải nhiều hơn số ngưỡng một` nếu thiếu hoặc thừa cước và chuỗi `ngưỡng phải dương và tăng dần` nếu có ngưỡng nhỏ hơn hoặc bằng 0 hoặc bị trùng hoặc giảm |
| `quote` | `zone` là str và `weight` là int và `tables` là dict str sang tuple hai list int | số nguyên là mức cước ứng với vùng và khối lượng | vùng lạ trả `Vùng không hợp lệ: <vùng>` và gam không dương trả `Khối lượng không hợp lệ: <weight>` và bảng lỗi trả `Bảng cước lỗi (<vùng>): <lỗi>` |
| `quote_many` | `orders` là list tuple `(str str int)` và `tables` là dict bảng cước | list các dòng `mã \| vùng \| gam \| cước` và dòng cuối `Tổng cước: <tổng>` | đơn lỗi in `mã \| lỗi: <thông báo>` không cộng vào tổng và list rỗng chỉ trả `Tổng cước: 0` |
## 2. Chọn bisect_left hay bisect_right
chọn `bisect_left` vì quy tắc đến gồm cả ngưỡng nên khi khối lượng đúng bằng ngưỡng thì `bisect_left` trả vị trí của chính ngưỡng đó để lấy đúng mức cước hiện tại còn `bisect_right` trả vị trí sau ngưỡng nên đẩy kiện đúng ngưỡng lên mức cao hơn một bậc
| Gam (liên tỉnh) | bisect_left | bisect_right | Cước đúng |
| 500 | 0 | 1 | 32000 |
| 501 | 1 | 1 | 37000 |
| 3000 | 3 | 4 | 52000 |
| 3001 | 4 | 4 | 68000 |
## 3. Bảng lỗi [500, 500, 2000]
với bảng `[500 500 2000]` và cước `[22000 27000 33000 45000]` thì hàm `bisect_left` vẫn chạy bình thường vì list vẫn không giảm
khi tra 500 gam thì `bisect_left` tìm vị trí đầu tiên chèn được 500 mà vẫn giữ thứ tự là chỉ số 0 nên trả `22000` kết quả này tình cờ đúng với mức đầu
khi tra 700 gam thì `bisect_left` vượt qua cả hai số 500 để dừng ở trước 2000 tức là chỉ số 2 nên trả `33000` trong khi mức `27000` ở chỉ số 1 bị kẹp giữa hai ngưỡng 500 giống nhau nên không bao giờ được chọn làm cước nhảy cóc sai một bậc
## 4. Thiết kế quote và lưu đồ
các bước xử lý của hàm `quote` theo đúng thứ tự kiểm tra
- b1 chuẩn hóa tên vùng bằng `normalize(zone)`
- b2 kiểm tra tên vùng đã chuẩn hóa có trong `tables` không nếu không có trả `Vùng không hợp lệ: <vùng>`
- b3 kiểm tra `weight <= 0` nếu đúng trả `Khối lượng không hợp lệ: <weight>`
- b4 gọi `table_error(limits fees)` cho vùng đó nếu khác `none` trả `Bảng cước lỗi (<vùng>): <lỗi>`
- b5 tính `index = bisect_left(limits weight)` và trả `fees[index]`
```mermaid
flowchart TD
    A["b1 chuẩn hóa zone"] --> B{"b2 zone có trong tables"}
    B -- không --> C["trả Vùng không hợp lệ"]
    B -- có --> D{"b3 weight <= 0"}
    D -- đúng --> E["trả Khối lượng không hợp lệ"]
    D -- sai --> F{"b4 table_error khác none"}
    F -- có lỗi --> G["trả Bảng cước lỗi"]
    F -- hợp lệ --> H["b5 bisect_left và trả fees[index]"]
```
## 5. Bộ dữ liệu thử
| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
| `quote("nội thành" 500 TABLES)` (bẫy 1 đúng ngưỡng) | `22000` | `22000` |
| `quote("liên tỉnh" 3001 TABLES)` (bẫy 1 vượt ngưỡng 1g) | `68000` | `68000` |
| `quote(" ngoại thành " 3000 TABLES)` (bẫy 2 viết hoa khoảng trắng) | `42000` | `42000` |
| `quote("hải đảo" 800 TABLES)` (bẫy 2 vùng lạ) | `Vùng không hợp lệ: hải đảo` | `Vùng không hợp lệ: hải đảo` |
| `quote("nội thành" 700 broken)` với ngưỡng `[500 500 2000]` (bẫy 3 bảng lỗi) | `Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần` | `Bảng cước lỗi (nội thành): ngưỡng phải dương và tăng dần` |
| `quote("nội thành" 0 TABLES)` và `quote_many([] TABLES)` (bẫy 4 gam 0 và list rỗng) | `Khối lượng không hợp lệ: 0` và `["Tổng cước: 0"]` | `Khối lượng không hợp lệ: 0` và `["Tổng cước: 0"]` |
| `quote_many` với 100000 đơn ngẫu nhiên (bẫy 5 dữ liệu lớn) | xong dưới 2 giây và đúng tổng cước | đạt (5 test chạy hết 0s30) |
## 6. Độ phức tạp và kiểm tra bảng một lần
gọi `m` là số đơn và `k` là số ngưỡng mỗi bảng thì mỗi lần gọi `quote` mất `o(k)` để kiểm tra bảng cộng thêm `o(log k)` để tìm nhị phân nên tổng độ phức tạp cho `quote_many` là `o(m * (k + log k))` hay `o(m * k)`
việc kiểm tra bảng trong mỗi lần `quote` có làm chậm nếu `k` lớn nhưng với bảng GHN chỉ có 3 đến 5 ngưỡng và `m = 100000` thì tổng thời gian chạy cả 5 test chỉ khoảng 0s30 vẫn nhanh hơn nhiều so với giới hạn 2 giây
để tối ưu hơn khi `k` lớn ta có thể kiểm tra mỗi bảng đúng một lần trước vòng lặp trong `quote_many` bằng cách tạo một dict lưu trạng thái hợp lệ hoặc thông báo lỗi của từng vùng trong `tables` khi đó vòng lặp xử lý `m` đơn chỉ cần tra từ dict trạng thái và chạy `bisect_left` nên độ phức tạp giảm xuống còn `o(t * k + m * log k)` với `t` là số vùng
