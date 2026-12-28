# Dashboard phân tích bán lẻ

Dự án làm theo nhóm.

## Bài toán

Theo dõi doanh thu, lợi nhuận và KPI của 3 chi nhánh: Hà Nội, Đà Nẵng, TP.HCM.

## Dữ liệu
Dữ liệu sử dụng trong bài dự thi: 9.810 dòng bán hàng năm 2024.
Đơn vị: đồng (VND). Các số "khoảng" trong tài liệu đã được làm tròn.
## Phân tích và công cụ

Power BI, Power Query, DAX. Gồm: báo cáo doanh thu, khách hàng (RFM, Cohort), đơn hàng, hiệu suất bán hàng và dự báo.

## Một số measure tiêu biểu:

DAX
Biên lợi nhuận = DIVIDE([Lợi nhuận gộp], [Tổng doanh thu], 0) * 100

Giá trị đơn hàng trung bình = DIVIDE([Tổng Doanh Thu], [Tổng số đơn hàng], 0)

Doanh thu sau giảm gia =
    SUM('Bảng 4 (Dữ liệu bán hàng)'[Doanh thu])
    * (1 - SELECTEDVALUE('Tỉ lệ giảm giá'[Tỉ lệ giảm giá], 0))

## Dự báo 2025: 
Tính năng Forecast có sẵn của Power BI, dự báo 12 tháng từ 12 tháng dữ liệu, khoảng tin cậy 95%. Chưa đánh giá sai số, và một năm dữ liệu chưa đủ để xác định tính mùa vụ, nên chỉ mang tính tham khảo.

## Kết quả chính
Doanh thu năm 2024 khoảng 1.034 tỷ đồng, đạt khoảng 99,4% KPI năm (1.040 tỷ).
Ba chi nhánh đóng góp gần bằng nhau; TP.HCM cao nhất (khoảng 352 tỷ, 34%).
Phần mềm chiếm khoảng 55% doanh thu, Phụ kiện khoảng 28%.

## Đề xuất: theo dõi mức độ phụ thuộc vào nhóm Phần mềm (hơn một nửa doanh thu).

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
