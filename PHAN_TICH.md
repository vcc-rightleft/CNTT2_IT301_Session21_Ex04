# Phân tích lỗi báo giá kỳ lưu trú theo giá từng đêm

Giá mỗi đêm trong tuần mẫu là `[800, 800, 950, 1200, 1200, 800, 750]`. Đơn vị tiền trong bài là nghìn đồng. Đêm đầu tiên có chỉ số 0.

## 1. Mảng cộng dồn hiện tại và mảng đúng

| Phiên bản | Kết quả in `build_prefix(nightly)` | Độ dài |
|---|---|---|
| Trước khi sửa | `[800, 1600, 2550, 3750, 4950, 5750, 6500]` | 7 |
| Đúng theo đặc tả | `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]` | 8 |

Mã cũ khởi tạo `prefix = []` và chỉ thêm tổng sau khi cộng giá một đêm. Vì thiếu mốc 0, `prefix[k]` chứa tổng của **k + 1 đêm đầu**. Chẳng hạn, `prefix[2]` là 2550 dù hai đêm đầu chỉ có giá 1600. Khởi tạo `prefix = [0]` đưa từng tổng về đúng chỉ số và cho kết quả `[0]` khi danh sách giá rỗng.

## 2. Những đêm được tính trong `stay_total(prefix, 2, 5)`

Với mảng cũ, `prefix[5]` gồm các đêm 0 đến 5, còn `prefix[2]` gồm các đêm 0 đến 2. Phép trừ `5750 - 2550 = 3200` giữ lại các đêm **3, 4, 5** với giá `1200 + 1200 + 800`.

Khách ở các đêm **2, 3, 4** nên phải trả `950 + 1200 + 1200 = 3350`. Việc bỏ đêm 2 và tính thêm đêm 5 làm báo giá thấp hơn 150 nghìn đồng.

## 3. Vì sao đặt cả tuần bị `IndexError` còn đêm đầu lại đúng tiền?

Mảng cũ chỉ có các chỉ số từ 0 đến 6. Khi khách trả ngày 7, việc đọc `prefix[7]` gây `IndexError`. Mảng đúng có phần tử thứ tám là `prefix[7] = 6500`.

Với cặp ngày `(0, 1)`, mã cũ tính `prefix[1] - prefix[0] = 1600 - 800 = 800`. Đây là giá đêm 1, tình cờ bằng giá đêm 0. Nếu chỉ đổi giá đêm 1 thành 950, phép trừ sẽ là `1750 - 800 = 950`. Khi chạy lại, mã cũ in đúng dòng sau.

```text
Nhận 0, trả 1: 2 đêm, 950 nghìn đồng
```

Sau khi sửa, khách vẫn chỉ trả 800 cho một đêm vì giá đêm 0 không đổi.

## 4. Lỗi số đêm

Dòng `nights = checkout - checkin + 1` trong `report` tính thừa đêm của ngày trả phòng. Khoảng lưu trú `[checkin, checkout)` chỉ gồm các đêm từ `checkin` đến `checkout - 1`, nên công thức đúng là `nights = checkout - checkin`. Nhận ngày 2, trả ngày 5 gồm các đêm 2, 3, 4, tổng cộng `5 - 2 = 3` đêm.

## 5. Chạy tay sau khi sửa

| Lời gọi | Hai phần tử được trừ | Tổng tiền (nghìn đồng) |
|---|---|---|
| `stay_total(prefix, 5, 6)` | `prefix[6] - prefix[5]` | `5750 - 4950 = 800` |
| `stay_total(prefix, 0, 7)` | `prefix[7] - prefix[0]` | `6500 - 0 = 6500` |

## 6. 10.000 lượt báo giá trên 365 đêm

Giả sử bảng giá không đổi và chỉ đếm phép toán tính tiền.

- **Cộng trực tiếp từ 0** cần 365 phép cộng mỗi lượt nếu khách ở cả năm. Trường hợp xấu nhất cần `365 × 10.000 = 3.650.000` phép cộng.
- **Dựng mảng cộng dồn một lần** cần 365 phép cộng. Dùng lại mảng đó cho 10.000 lần gọi `stay_total` cần thêm 10.000 phép trừ. Tổng cộng có 10.365 phép toán.

## 7. Độ phức tạp

Gọi `n` là số đêm trong bảng giá.

| Hàm | Thời gian | Bộ nhớ |
|---|---|---|
| `build_prefix` | `O(n)` vì duyệt bảng giá một lần | `O(n)` cho mảng gồm `n + 1` phần tử, `O(1)` cho các biến tạm |
| `stay_total` | `O(1)` vì chỉ đọc hai phần tử và trừ một lần | `O(1)` bộ nhớ phụ |

Hàm `report` trong kịch bản nhận danh sách giá và dựng lại mảng mỗi lần gọi nên mất `O(n)` thời gian mỗi lượt. Để đạt chi phí ở mục 6, trang tìm kiếm cần dựng mảng khi nhận bảng giá, dùng lại mảng cho các cặp ngày và dựng lại khi giá thay đổi.

## 8. Bộ dữ liệu thử

Năm ca sau dùng chung bảng giá tuần mẫu. Cột cuối ghi nguyên văn kết quả chạy `report` sau khi sửa.

| Trường hợp | Nhận, trả | Mong đợi khi cộng tay (nghìn đồng) | Kết quả chạy thật |
|---|---|---|---|
| Một đêm đầu tuần | `(0, 1)` | 1 đêm, `800` | Nhận 0, trả 1: 1 đêm, 800 nghìn đồng |
| Một đêm cuối tuần | `(3, 4)` | 1 đêm, `1200` | Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng |
| Cả tuần | `(0, 7)` | 7 đêm, `800 + 800 + 950 + 1200 + 1200 + 800 + 750 = 6500` | Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng |
| Đêm cuối cùng | `(6, 7)` | 1 đêm, `750` | Nhận 6, trả 7: 1 đêm, 750 nghìn đồng |
| Hai đêm khác giá | `(2, 4)` | 2 đêm, `950 + 1200 = 2150` | Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng |

Lệnh `python tien_luu_tru.py` in đúng cả bốn dòng mẫu. Lệnh `pytest -q` cho kết quả `5 passed`. Bộ kiểm thử đối chiếu `stay_total` với `sum(nightly[checkin:checkout])` trên cả 28 khoảng hợp lệ trong tuần và 2.000 lượt chọn ngẫu nhiên trên bảng giá 365 đêm.
