# OEE Optimization, Defect Control & SAP PM Maintenance Standardization

> **Tối Ưu Hiệu Suất OEE, Kiểm Soát Phế Phẩm & Chuẩn Hóa Bảo Trì SAP PM** — End-to-End Business Intelligence & Manufacturing Analytics in Power BI.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-57%20Measures-0078D4)
![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-217346)
![Machine Learning](https://img.shields.io/badge/ML-K--Means%20Clustering-7C3AED)

Dự án **Trí Tuệ Kinh Doanh (Business Intelligence)** phân tích toàn diện hiệu suất thiết bị (**OEE / AE / TEEP**), nguyên nhân dừng máy đột xuất (**Pareto 80/20 & Z-Score**), chất lượng sản phẩm (**Six Sigma PPM**), hiệu quả bảo trì **SAP PM**, chuyển đổi khuôn (**SMED**) và phân cụm học máy **K-Means** cho nhà máy sản xuất bàn chải đánh răng (**53 dây chuyền · 6 họ máy · 451.14M sản phẩm · 194 lệnh bảo trì SAP PM**, giai đoạn 01–06/2025).

---

## 1. Tổng Quan Chỉ Số Nổi Bật (Key KPIs)

| Chỉ số | Giá trị thực tế | Ý nghĩa quản trị |
| :--- | :---: | :--- |
| **OEE Chuẩn** | **83.55%** | Cách chuẩn World-Class `85%` đúng `1.45%p` (dư địa thu hồi **`5,764.2 giờ`**, riêng họ `MKZA` chiếm 55%) |
| **Asset Effectiveness (AE)** | **74.61%** | Phản ánh hiệu suất khai thác tài sản bao gồm cả tổn thất kế hoạch |
| **TEEP (24/7 Utilization)** | **49.76%** | Mới khai thác ~50% tổng quỹ thời gian lịch `230,232 giờ` (`No Demand = 35,340 giờ`) |
| **Sản lượng Chính phẩm** | **443.91M** | Tỷ lệ đạt chuẩn **98.40%** · Phế phẩm **7.23M** (`1.60%` / `16,030 PPM`) |
| **Dừng máy Đột xuất** | **21,197 giờ** | `56,836` sự cố · **MTBF `2.04 giờ`** · **MTTR `22.4 phút`** |
| **Lỗi Kẹt Cán (Handle Jam)** | **28.70%** | `6,083 giờ` — nguyên nhân cơ khí lớn nhất toàn nhà máy |
| **Post-PM Startup Loss** | **+0.97%p** | Tỷ lệ dừng máy 7 ngày sau bảo trì (`17.45%`) cao hơn 7 ngày trước bảo trì (`16.48%`) |
| **Đổi khuôn Tooling (SMED)** | **251.3 phút/lần** | Gấp 12× đổi vật tư thường; Ca Sáng (`Day-1`) gánh **53%** tổng giờ Changeover |

---

## 2. Kiến Trúc Dữ Liệu (Fact Constellation) & ETL Power Query

Hệ thống tích hợp dữ liệu từ 2 nguồn độc lập (**MES** sản xuất & **SAP PM** bảo trì) qua quy trình ETL 3 tầng (**RAW → Staging → Fact Constellation: 4 Facts × 8 Dims**):

![Fact Constellation Data Model](reports/images/01_data_model_constellation.png)

- **Tham số hóa nguồn (`pDataFolder` + `fnReadCsv`):** Đọc động UTF-8 (`QuoteStyle.None`) giúp chuyển đổi máy chỉ cần sửa 1 tham số.
- **Tách chuỗi 4 chữ số & làm sạch chính tả (`DimReason`):** Dùng `List.PositionOf` giữ trọn tên trạm có dấu gạch nối (`In-feed conveyor`), `List.Accumulate` sửa lỗi chính tả nhập tay (`hadle`, `Turet`, `Casselte`, `encorder`...) và quy tắc `HandleJamRule`.
- **Phát hiện bất thường thống kê (`FactDowntime`):** Tính `DowntimeZScore` chuẩn hóa theo từng trạm máy ngay tầng ETL, cô lập `1,756` sự cố dị thường (`Z > 2.0`, tổng `2,727.1 giờ`).
- **Bảo toàn dữ liệu Master Data (`FactMaintenance`):** Dùng Left Outer Join giữ đủ `194` lệnh bảo trì, gắn cờ `Mapped (95.36%)` vs `Unmapped (4.64%)` để kiểm toán lỗ hổng thiết bị phụ trợ dùng chung.

---

## 3. Tầng Tính Toán (57 DAX Measures — 7 Display Folders)

Toàn bộ 57 measures được tổ chức khoa học trong bảng `_Measures`:
1. **`01. Volume & Quality` (8):** `Good Units`, `Reject Units`, `Quality %`, `Defect Rate %`, `Scrap PPM`, `True Lost Capacity (Units)`...
2. **`02. OEE & Waterfall` (17):** Tháp thời gian `Calendar → Effective Runtime`, `OEE %`, `AE %`, `TEEP %`, `Recoverable Hours to 85% OEE`, `Time Waterfall (Hrs)`...
3. **`03. Reliability & Pareto` (15):** `MTBF`, `MTTR`, `Handle Jam Share %`, `Outlier Downtime (Hrs)`, `Top 10 Station Pareto`, `Top 3 Station Downtime`...
4. **`04. Schedule & SMED` (5):** `Changeover (Hrs)`, `Avg SMED Setup (Min)`, `Autonomous Maintenance (Hrs)`...
5. **`05. Maintenance SAP PM` (6):** `Proactive Maintenance Ratio % (EN 15341)`, `Downtime Rate 7D Before/After PM %`, `Post-PM Startup Loss Delta`, `Master Data Mapping %`...
6. **`06. Time & Benchmark` (5):** `OEE Rolling 7D %`, `OEE MoM Change`, `Line OEE Rank`, `Gap to Best Peer in Family`, `Daily Downtime Z-Score`.
7. **`07. UX & Formatting` (1):** `OEE Status Color` (định dạng màu động Xanh/Vàng/Đỏ theo ngưỡng 85%).

---

## 4. Điểm Nhấn Phân Tích & Hình Ảnh Trực Quan (Visual Highlights)

### Trang 1 — Executive OEE & Tháp Hao Hụt Công Suất
> Tổng quỹ `230.2K` giờ lịch sau khi trừ tổn thất còn `114.6K` giờ hữu ích; họ **MKZA (`68.8%`)** và **MAFT (`70.9%`)** kéo tụt OEE chung, riêng MKZA nắm giữ **55% (`3,165h`)** tổng dư địa thu hồi.

![OEE Waterfall and Line Family Performance](reports/images/02_oee_waterfall_family.png)

### Trang 2 — Downtime & Pareto 80/20
> Chỉ **3 trạm đầu** (*Quality Rework*, *Auto handle feeder*, *End Feeder*) chiếm **`51.0%`** và **Top 10 trạm** chiếm đúng **`79.9%`** tổng giờ dừng máy đột xuất (`21,197h`).

![Pareto 80/20 Top 10 Stations](reports/images/03_pareto_downtime.png)

### Trang 3 — Chất Lượng Sản Phẩm (SKU) & Hiệu Suất Ca/Kíp
> Phế phẩm tập trung gấp 3× mức trung bình xưởng ở **`Renew 360` (`5.12%`)** & **`Oral Care 360` (`4.54%`)** trên họ `MAFT`; **Ca Sáng (`Day-1`)** OEE thấp nhất do gánh tới **`53%`** tổng thời gian đổi mã.

![Quality Defect Rate by SKU and Shift Changeover](reports/images/04_quality_sku_shift.png)

### Trang 4 — Bảo Trì SAP PM & Đổi Khuôn Nhanh SMED
> **Nghịch lý bảo trì:** `MKZA` yếu nhất nhưng chỉ nhận `2.8 lệnh/line`, và tỷ lệ dừng máy 7 ngày sau PM tăng **`+0.97%p`** do thiếu quy trình nghiệm thu khởi động chuẩn (*Vertical Startup*). Về dài hạn, PM10 kéo `Availability` tăng **`+6.7%p`**, trong khi đổi khuôn **`Tooling`** mất tới **`251.3 phút/lần`**.

![SAP PM Allocation and Post-PM Startup Loss](reports/images/05_maintenance_startup_loss.png)

![Long-term PM10 Impact and SMED Setup Time](reports/images/06_pm10_smed_tooling.png)

### Trang 5 — Phân Cụm Học Máy K-Means & Hành Động (P1–P5)
> Thuật toán **K-Means ($K=4$, Auto)** phân 53 dây chuyền theo 3 chiều (`Availability % × Defect Rate % × Total Units`) thành 4 nhóm rõ rệt: *Benchmark (`MKFX/MHPT`)*, *Điểm nghẽn cơ khí (`MKZA`)*, *Rủi ro phế phẩm (`MAFT`)* và *Cảnh báo trung gian*.

![K-Means Clustering of 53 Manufacturing Lines](reports/images/07_kmeans_clustering.png)

---

## 5. Cấu Trúc Repository & Hướng Dẫn Mở Dự Án

```text
├── dashboards/
│   └── powerbi/
│       ├── Toothbrush_Manufacturing_Analysis.pbix  # File Power BI hoàn chỉnh (mở trực tiếp bằng Power BI Desktop)
│       └── EnterpriseLight_Theme.json              # Theme giao diện Light Blue & White tùy chỉnh
├── data/
│   └── raw/
│       ├── production_logs.csv                     # Dữ liệu vận hành MES (167,946 dòng)
│       ├── maintenance_order.csv                   # Dữ liệu lệnh bảo trì SAP PM (194 lệnh)
│       └── cross_reference.csv                     # Bảng ánh xạ thiết bị SAP PM – MES
├── reports/
│   ├── images/                                     # 7 ảnh trực quan Data Model, KPI, Pareto, SMED & K-Means
│   └── slides/
│       └── Presentation_BI_Final.pptx              # Slide thuyết trình 23 trang (Storytelling with Data)
├── .gitignore
└── README.md
```

### Cách mở & làm mới dữ liệu (Refresh)
1. Clone repository về máy và mở **`dashboards/powerbi/Toothbrush_Manufacturing_Analysis.pbix`** bằng **Power BI Desktop**.
2. Nếu muốn bấm **Refresh** dữ liệu từ thư mục `data/raw`:
   - Vào **Home → Transform data → Edit parameters**.
   - Đổi giá trị **`pDataFolder`** sang đường dẫn thư mục `data/raw` trên máy của bạn rồi bấm **OK → Refresh**.
