# Trả lời S07-P2: Đo hộp trên trang bảng giá phòng của nhà nghỉ

## 1 & 2. Bảng dự đoán và kết quả đo (trước khi thêm `* { box-sizing: border-box; }`)

Cơ sở tính toán:
- `body` có `margin: 0` nên rộng bằng khung nhìn (`390 px` hoặc `1280 px`).
- `.page` có `width: 90%; margin: 0 auto;` (không padding, không border):
  - Ở `390 px`: bề rộng `.page` = `90% × 390 = 351 px`, mép trái `.page` cách mép trái khung nhìn `(390 - 351) / 2 = 19,5 px`.
  - Ở `1280 px`: bề rộng `.page` = `90% × 1280 = 1152 px`, mép trái `.page` cách mép trái khung nhìn `(1280 - 1152) / 2 = 64 px`.
- Mặc định `1rem = 16 px` và `box-sizing` mặc định là `content-box`.

| Khối | Dự đoán ở 390 px (tính đến viền / nội dung / cách trái) | Dự đoán ở 1280 px (tính đến viền / nội dung / cách trái) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| `.room-b` | 351 / 315 / 0 | 1152 / 1116 / 0 | như dự đoán | Đúng |
| `.room-a` | 387 / 351 / 0 | 1188 / 1152 / 0 | như dự đoán | Đúng |
| `.room-c` | 330.8 / 280.8 / 10.1 | 971.6 / 921.6 / 90.2 | như dự đoán | Đúng |
| `.room-d` | 300 / 252 / 25.5 | 300 / 252 / 426 | như dự đoán | Đúng |
| `.room-e` | 351 / 291 / 0 | 1152 / 1092 / 0 | như dự đoán | Đúng |
| `.note-box` | 207.5 / 175.5 / 143.5 | 608 / 576 / 544 | như dự đoán | Đúng |

### Chi tiết phép tính

- **`.room-a`** (`width: 100%; padding: 16px; border: 2px solid; box-sizing: content-box` mặc định):
  - 390 px: nội dung = `100% × 351 = 351 px`; tính đến viền = `351 + 16×2 + 2×2 = 387 px`; cách trái `.page` = `0 px`.
  - 1280 px: nội dung = `100% × 1152 = 1152 px`; tính đến viền = `1152 + 32 + 4 = 1188 px`; cách trái `.page` = `0 px`.
- **`.room-b`** (`width: 100%; padding: 16px; border: 2px solid; box-sizing: border-box`):
  - 390 px: tính đến viền = `351 px`; nội dung = `351 - 16×2 - 2×2 = 315 px`; cách trái `.page` = `0 px`.
  - 1280 px: tính đến viền = `1152 px`; nội dung = `1152 - 36 = 1116 px`; cách trái `.page` = `0 px`.
- **`.room-c`** (`width: 80%; margin: 0 auto; padding: 8px 24px; border: 1px solid; box-sizing: content-box` mặc định):
  - 390 px: nội dung = `80% × 351 = 280,8 px`; tính đến viền = `280,8 + 24×2 + 1×2 = 330,8 px`; cách trái `.page` = `(351 - 330,8) / 2 = 10,1 px`.
  - 1280 px: nội dung = `80% × 1152 = 921,6 px`; tính đến viền = `921,6 + 48 + 2 = 971,6 px`; cách trái `.page` = `(1152 - 971,6) / 2 = 90,2 px`.
- **`.room-d`** (`width: 300px; margin: 0 auto; padding: 12px 20px 4px; border: 4px solid; box-sizing: border-box`):
  - 390 px: tính đến viền = `300 px`; nội dung = `300 - 20×2 - 4×2 = 252 px`; cách trái `.page` = `(351 - 300) / 2 = 25,5 px`.
  - 1280 px: tính đến viền = `300 px`; nội dung = `252 px`; cách trái `.page` = `(1152 - 300) / 2 = 426 px`.
- **`.room-e`** (`width: auto` mặc định; `padding: 10px 30px; border: 3px #8a5a2b` thiếu kiểu nét nên viền thực tế = `0 px`):
  - 390 px: tính đến viền = `351 px` (khối có `width: auto` tự lấp đầy `.page`); nội dung = `351 - 30×2 - 0 = 291 px`; cách trái `.page` = `0 px`.
  - 1280 px: tính đến viền = `1152 px`; nội dung = `1152 - 60 - 0 = 1092 px`; cách trái `.page` = `0 px`.
- **`.note-box`** (`width: 50%; margin-left: auto; padding: 1rem = 16px; border: 0; box-sizing: content-box` mặc định):
  - 390 px: nội dung = `50% × 351 = 175,5 px`; tính đến viền = `175,5 + 16×2 = 207,5 px`; cách trái `.page` = `351 - 207,5 = 143,5 px` (đẩy sát phải).
  - 1280 px: nội dung = `50% × 1152 = 576 px`; tính đến viền = `576 + 32 = 608 px`; cách trái `.page` = `1152 - 608 = 544 px`.

## 3. Khối làm trang cuộn ngang ở 390 px và lý do `.room-e` không có viền

- **Khối gây cuộn ngang ở 390 px:** `.room-a`.
  - Do `.room-a` dùng `box-sizing: content-box` mặc định cùng `width: 100%`, tổng bề rộng tính đến viền là `387 px` (tràn khỏi `.page` rộng `351 px` thêm `36 px` sang phải).
  - Mép trái của `.page` nằm ở vị trí `19,5 px` tính từ mép trái khung nhìn, nên **mép phải của `.room-a` nằm ở `19,5 + 387 = 406,5 px`**, vượt quá mép phải khung nhìn (`390 px`) một đoạn `16,5 px` và gây thanh cuộn ngang.
- **Vì sao `.room-e` không có viền:**
  - Trong `css/style.css`, dòng 50 viết `border: 3px #8a5a2b;` bị **thiếu kiểu nét** (`border-style`, ví dụ `solid`). Khi thiếu kiểu nét, `border-style` nhận giá trị mặc định là `none`, dẫn đến độ dày viền tính toán bằng `0 px` và trình duyệt không vẽ viền.

## 4. Kết quả sau khi thêm `* { box-sizing: border-box; }` vào đầu tệp

| Khối | Thay đổi? | 390 px sau khi đổi (tính đến viền / nội dung / cách trái) | 1280 px sau khi đổi (tính đến viền / nội dung / cách trái) | Vì sao |
|---|---|---|---|---|
| `.room-a` | **Có đổi** | 351 / 315 / 0 | 1152 / 1116 / 0 | Trước đó là `content-box` có `width: 100%`, padding và border; chuyển sang `border-box` thì `width: 100%` bao gồm cả padding và border nên gọn đúng `351 px` (hết cuộn ngang ở 390 px). |
| `.room-b` | **Không đổi** | 351 / 315 / 0 | 1152 / 1116 / 0 | Đã đặt sẵn `box-sizing: border-box;` từ trước. |
| `.room-c` | **Có đổi** | 280.8 / 230.8 / 35.1 | 921.6 / 871.6 / 115.2 | Trước đó là `content-box` có `width: 80%`, padding và border; chuyển sang `border-box` thì bề rộng tính đến viền giảm xuống đúng `80%` của `.page`, vùng nội dung trừ đi `50 px`, khoảng cách căn giữa tăng lên. |
| `.room-d` | **Không đổi** | 300 / 252 / 25.5 | 300 / 252 / 426 | Đã đặt sẵn `box-sizing: border-box;` từ trước. |
| `.room-e` | **Không đổi** | 351 / 291 / 0 | 1152 / 1092 / 0 | Không khai báo `width` (`width: auto`); khối có `width: auto` luôn tự tính tổng bề rộng bằng phần tử cha `.page` dù là `content-box` hay `border-box`. |
| `.note-box` | **Có đổi** | 175.5 / 143.5 / 175.5 | 576 / 544 / 576 | Trước đó là `content-box` có `width: 50%` và `padding: 1rem`; chuyển sang `border-box` thì bề rộng tính đến viền giảm xuống đúng `50%` của `.page`, nội dung trừ đi `32 px`, lề trái tự động đẩy khối dịch thêm sang phải `32 px`. |
