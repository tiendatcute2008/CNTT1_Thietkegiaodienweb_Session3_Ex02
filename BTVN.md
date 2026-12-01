# NỘI DUNG BÀI NỘP FIGJAM - LUỒNG ĐẶT VÉ XEM PHIM MOBILE (375PX)

---

## KHU VỰC 1: PHÂN TÍCH ĐIỂM RẼ NHÁNH & USER FLOW

### 1. Danh sách điểm rẽ nhánh và các lối ra (Branch Codes)

* **R1 — Phim T18 đã tích xác nhận?**
  * *Chưa tích:* Nút **Tiếp tục** bị khóa (Disabled); người dùng ở lại màn Chọn suất chiếu để tích xác nhận hoặc bấm **Quay lại** để đổi suất khác.
  * *Đã tích (hoặc không phải T18):* Mở khóa nút **Tiếp tục** -> Chuyển sang màn hình **Chọn ghế**.
* **R2 — Ghế chọn còn trống khi bấm Tiếp tục?**
  * *Có ghế đã bị bán trước:* Giữ nguyên màn hình Chọn ghế, đánh dấu ghế trùng xung đột (Thẻ `R2`), giữ nguyên các ghế còn trống đã chọn, hiển thị thông báo lý do kèm lối ra chọn ghế khác hoặc bấm **Quay lại** để đổi suất.
  * *Tất cả ghế còn trống:* Chuyển sang màn hình **Tóm tắt đơn**.
* **R3 — Số ghế vượt quá 4 ghế?**
  * *Có (bấm chạm ghế thứ 5):* Không thêm ghế thứ 5, giữ nguyên tối đa 4 ghế đã chọn, hiển thị thông báo giới hạn (Thẻ `R3`) -> người dùng tiếp tục với ≤ 4 ghế hoặc bỏ bớt ghế.
  * *Không (từ 1 đến 4 ghế):* Cập nhật danh sách ghế đã chọn, thanh đếm số ghế và dòng tổng tạm tính.
* **R4 — Ngày thường (T2–T6) khi chọn ưu đãi HSSV?**
  * *Có (Ngày thường + Chọn HSSV):* Áp dụng giảm 20% trên giá vé cơ bản (90.000đ × 0,8 = 72.000đ/vé thường).
  * *Không (Cuối tuần hoặc không chọn HSSV):* Không giảm giá HSSV; giữ nguyên giá vé gốc theo ngày (Thứ Sáu: 90.000đ, Chủ Nhật: 110.000đ; ghế VIP phụ thu +15.000đ).

---

### 2. Sơ đồ User Flow (Chuẩn 4 ký hiệu: Oval, Hình chữ nhật, Hình thoi, Mũi tên)

```text
          (Bắt đầu: Vào màn Chọn suất chiếu)
                        │
                        ▼
   [Chọn suất chiếu & bấm Tiếp tục | Có nút Quay lại]
                        │
                        ▼
                <R1: T18? tích Đã>
               /                  \
       (Chưa tích)                 (Đã tích)
            /                        \
           ▼                          ▼
 [Khóa nút Tiếp tục;             [Mở màn Chọn ghế
  chờ tích hoặc đổi suất]         (giữ lựa chọn cũ khi Quay lại)]
           │                          │
           │ (Đã tích xong)           ▼
           └────────────> [Chạm vào ô ghế]
                                      │
                                      ▼
                        <R3: 4 Quá ghế?>
                       /                \
                (Có - ghế 5)             (Không - 1..4 ghế)
                    /                      \
                   ▼                        ▼
         [Báo lỗi R3; không thêm ghế;   [Cập nhật đếm ghế &
          giữ tối đa 4 ghế hiện tại]     tổng tạm tính]
                   │                        │
                   └───────────> [Bấm Tiếp tục]
                                      │
                                      ▼
                        <R2: Ghế còn trống?>
                       /                  \
             (Có ghế đã bán)              (Tất cả trống)
                  /                          \
                 ▼                            ▼
       [Quay về sơ đồ ghế; đánh dấu      [Mở màn Tóm tắt đơn
        ghế R2; giữ ghế còn lại; báo      (chọn loại vé / Quay lại)]
        lý do -> chọn lại hoặc đổi suất]          │
                                                ▼
                                   <R4: & HSSV? T2-T6>
                                    /               \
                              (Có)                 (Không)
                                /                     \
                               ▼                       ▼
                      [Giảm 20% giá cơ bản]    [Giữ giá vé theo ngày]
                                \                     /
                                 └─────────> [Bấm Thanh toán]
                                                │