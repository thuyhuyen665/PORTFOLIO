# BA case study: Chuyển tiền trên ứng dụng ngân hàng

Bài tự thực hành, không phải dự án của ngân hàng nào. Phạm vi: khách hàng cá nhân chuyển tiền trong nước. Không gồm chuyển theo lô, định kỳ, quốc tế.

## 1. Mục tiêu và quy tắc nghiệp vụ
Khách hàng chuyển tiền nhanh, đúng người nhận và an toàn.

| Mã | Quy tắc |
|---|---|
| BR1 | Số tiền tối thiểu 10.000đ (giả định) |
| BR2 | Số tiền không vượt số dư khả dụng |
| BR3 | Hạn mức 500 triệu đồng/ngày (giả định) |
| BR4 | Giao dịch trên 10 triệu đồng, hoặc tổng trong ngày vượt 20 triệu đồng, phải xác thực sinh trắc học (theo Quyết định 2345 và Thông tư 50/2024/TT-NHNN) |
| BR5 | Mọi giao dịch phải xác thực OTP; sai 3 lần thì hủy giao dịch (số lần là giả định) |
| BR6 | Một yêu cầu chuyển tiền chỉ được trừ tiền một lần |

## 2. Quy trình
```mermaid
flowchart TD
    A[Nhập ngân hàng và số tài khoản] --> B{Tài khoản hợp lệ?}
    B -- Không --> A
    B -- Có --> C[Hiện tên người nhận, nhập số tiền và nội dung]
    C --> D{Đủ số dư và trong hạn mức?}
    D -- Không --> C
    D -- Có --> E[Màn hình xác nhận]
    E --> F{Cần sinh trắc học?}
    F -- Có --> G{Khuôn mặt khớp?}
    G -- Không --> X[Từ chối giao dịch]
    G -- Có --> H{OTP đúng?}
    F -- Không --> H
    H -- Sai 3 lần --> X
    H -- Đúng --> I{Hệ thống xử lý}
    I -- Thành công --> J[Trừ tiền, hiện biên lai]
    I -- Lỗi --> K[Không trừ tiền, báo lỗi]
    I -- Chưa rõ kết quả --> L[Trạng thái đang xử lý, tra soát]
```

## 3. Use case chính: Chuyển tiền
- **Tác nhân:** khách hàng cá nhân; hệ thống ngân hàng; hệ thống chuyển mạch.
- **Điều kiện trước:** đã đăng nhập, tài khoản đang hoạt động.
- **Luồng chính:** nhập người nhận → nhập số tiền → xác nhận → xác thực → nhận biên lai.
- **Luồng thay thế:** chọn người nhận đã lưu.
- **Ngoại lệ:** sai số tài khoản, không đủ số dư, vượt hạn mức, xác thực thất bại, mất mạng.
- **Điều kiện sau:** giao dịch được ghi nhận kèm trạng thái.

## 4. User story và tiêu chí nghiệm thu
**US1.** Là khách hàng, tôi muốn thấy tên người nhận trước khi chuyển để tránh chuyển nhầm.
- Khi nhập số tài khoản hợp lệ, hệ thống hiển thị tên chủ tài khoản.
- Khi không tìm thấy, không cho đi tiếp.

**US2.** Là khách hàng, tôi muốn biết rõ trạng thái giao dịch khi mất mạng để không chuyển hai lần.
- Khi mở lại ứng dụng, giao dịch hiện Thành công, Thất bại hoặc Đang xử lý.
- Gửi lại cùng một yêu cầu không làm trừ tiền lần hai.

## 5. Wireframe
```
[1. Người nhận]     [2. Số tiền]        [3. Xác nhận]       [4. Kết quả]
Ngân hàng   [v]     Người nhận: ...     Người nhận          Thành công
Số TK       [__]    Số tiền   [____]    Số tiền, phí        Mã giao dịch
Tên: (tự hiện)      Nội dung  [____]    Nội dung            Thời gian
[Tiếp tục]          [Tiếp tục]          [Xác thực]          [Về trang chủ]
```

## 6. Test case
Tiền điều kiện chung (trừ khi ghi khác): số dư 100 triệu, chưa giao dịch trong ngày.

| ID | Trường hợp | Đầu vào | Kết quả mong đợi | Quy tắc |
|---|---|---|---|---|
| TC01 | Hợp lệ | 1.000.000đ, OTP đúng | Thành công, trừ đúng số tiền | BR5 |
| TC02 | Dưới tối thiểu | 9.999đ | Báo lỗi | BR1 |
| TC03 | Đúng tối thiểu | 10.000đ | Cho phép | BR1 |
| TC04 | Bằng số dư | 100.000.000đ, không phí | Cho phép, xác thực sinh trắc học | BR2, BR4 |
| TC05 | Vượt số dư | 100.000.001đ | Báo không đủ số dư | BR2 |
| TC06 | Đúng ngưỡng | 10.000.000đ | Không yêu cầu sinh trắc học | BR4 |
| TC07 | Vượt ngưỡng | 10.000.001đ | Yêu cầu sinh trắc học | BR4 |
| TC08 | Tổng ngày đúng 20 triệu | đã chuyển 15 triệu, chuyển 5 triệu | Không yêu cầu sinh trắc học | BR4 |
| TC09 | Tổng ngày vượt 20 triệu | đã chuyển 15 triệu, chuyển 6 triệu | Yêu cầu sinh trắc học | BR4 |
| TC10 | Vượt hạn mức ngày | số dư 600 triệu, chuyển 500.000.001đ | Báo vượt hạn mức | BR3 |
| TC11 | Sai OTP 3 lần | OTP sai | Hủy, không trừ tiền | BR5 |
| TC12 | Sai tài khoản nhận | số không tồn tại | Không cho đi tiếp | US1 |
| TC13 | Bấm xác nhận 2 lần | nhấn liên tiếp | Chỉ trừ tiền một lần | BR6 |
| TC14 | Mất mạng sau khi xác thực | ngắt mạng | Hiện trạng thái đúng khi mở lại | US2 |
