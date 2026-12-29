# Dashboard phân tích bán lẻ

Dự án làm theo nhóm.

## Bài toán
Theo dõi hiệu quả bán hàng theo sản phẩm, khách hàng, khu vực, đơn hàng và tìm nguyên nhân gây lỗ.

## Dữ liệu
- Dữ liệu sử dụng trong dự án: 9.994 dòng bán hàng, giai đoạn 2014–2017.
- Đơn vị: USD. Các số "khoảng" đã được làm tròn.

## Phân tích và công cụ
Power BI, Power Query, DAX. Gồm: Cohort, phân loại ABC (Pareto), tỷ lệ hoàn hàng, mô phỏng lợi nhuận và dự báo.

Một số measure tiêu biểu:

```DAX
Profit Margin = DIVIDE(SUM('Retail Order'[Profit]), SUM('Retail Order'[Sales]), 0)

Loi_Nhuan_Du_Bao =
VAR He_So = SELECTEDVALUE('Tăng/giảm giá'[Tăng/giảm giá])
RETURN SUM('Retail Order'[Profit]) * (1 + He_So)
```

**Mô phỏng và dự báo:** mô phỏng lợi nhuận giả định lợi nhuận thay đổi cùng tỷ lệ với hệ số điều chỉnh giá. Dự báo doanh thu và hàng hoàn dùng tính năng Forecast của Power BI cho 4 quý, khoảng tin cậy 80%, chưa đánh giá sai số.

**Hạn chế:** cột ngày đang có lỗi định dạng, nên thời gian giao hàng và các phân tích theo tháng, quý cần được rà soát lại.

## Kết quả chính
- Doanh thu khoảng 2,30 triệu USD, lợi nhuận 286 nghìn USD (biên khoảng 12,5%).
- Khu vực West có doanh thu và lợi nhuận cao nhất.
- Tables, Bookcases và Supplies đang lỗ; lỗ nhiều nhất là Tables (khoảng 17,7 nghìn USD).
- Các giao dịch giảm giá trên 20% lỗ tổng cộng khoảng 135 nghìn USD.

**Đề xuất:** rà soát chính sách giảm giá trên 20% và giá bán nhóm Tables.

## Hình ảnh dashboard

### Tổng quan
![Tổng quan](images/1-tong-quan.png)

### Sản phẩm
![Sản phẩm](images/2-san-pham.png)

### Khách hàng
![Khách hàng](images/3-khach-hang.png)

### Đơn hàng
![Đơn hàng](images/4-don-hang.png)

### Dự báo
![Dự báo](images/5-du-bao.png)
