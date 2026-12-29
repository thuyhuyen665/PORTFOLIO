# Dashboard kinh doanh theo chi nhánh (Data Explorers 2025)

Dự án làm theo nhóm.

## Bài toán
Theo dõi doanh thu, lợi nhuận và KPI của 3 chi nhánh: Hà Nội, Đà Nẵng, TP.HCM.

## Dữ liệu
- Dữ liệu sử dụng trong bài dự thi: 9.810 dòng bán hàng năm 2024.
- Đơn vị: đồng (VND). Các số "khoảng" trong tài liệu đã được làm tròn.

## Phân tích và công cụ
Power BI, Power Query, DAX. Gồm: báo cáo doanh thu, khách hàng (RFM, Cohort), đơn hàng, hiệu suất bán hàng và dự báo.

Một số measure tiêu biểu:

```DAX
Biên lợi nhuận = DIVIDE([Lợi nhuận gộp], [Tổng doanh thu], 0) * 100

Giá trị đơn hàng trung bình = DIVIDE([Tổng Doanh Thu], [Tổng số đơn hàng], 0)

Doanh thu sau giảm gia =
    SUM('Bảng 4 (Dữ liệu bán hàng)'[Doanh thu])
    * (1 - SELECTEDVALUE('Tỉ lệ giảm giá'[Tỉ lệ giảm giá], 0))
```

**Dự báo 2025:** tính năng Forecast có sẵn của Power BI, dự báo 12 tháng từ 12 tháng dữ liệu, khoảng tin cậy 95%. Chưa đánh giá sai số, và một năm dữ liệu chưa đủ để xác định tính mùa vụ, nên chỉ mang tính tham khảo.

## Kết quả chính
- Doanh thu năm 2024 khoảng 1.034 tỷ đồng, đạt khoảng 99,4% KPI năm (1.040 tỷ).
- Ba chi nhánh đóng góp gần bằng nhau; TP.HCM cao nhất (khoảng 352 tỷ, 34%).
- Phần mềm chiếm khoảng 55% doanh thu, Phụ kiện khoảng 28%.

**Đề xuất:** theo dõi mức độ phụ thuộc vào nhóm Phần mềm (hơn một nửa doanh thu).

## Hình ảnh dashboard

### Tổng quan kinh doanh
![Tổng quan kinh doanh](images/1-tong-quan.png)

### Báo cáo doanh thu
![Báo cáo doanh thu](images/2-doanh-thu.png)

### Phân tích khách hàng
![Phân tích khách hàng](images/3-khach-hang.png)

### Phân tích đơn hàng
![Phân tích đơn hàng](images/4-don-hang.png)

### Hiệu suất bán hàng
![Hiệu suất bán hàng](images/5-hieu-suat.png)

### Dự báo kết quả kinh doanh
![Dự báo kết quả kinh doanh](images/6-du-bao.png)
