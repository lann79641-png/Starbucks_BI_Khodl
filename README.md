# ☕ Starbucks BI – Xây dựng Data Mart & Hệ thống Dashboard báo cáo hoạt động kinh doanh

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-ETL-0078D4)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-green)
![Schema](https://img.shields.io/badge/Schema-Constellation-blueviolet)

> Bài tập lớn học phần **Kho dữ liệu và Kinh doanh thông minh** – Học viện Ngân hàng (05/2026).
> Dự án xây dựng trọn vẹn một pipeline BI: **thiết kế Data Mart → ETL bằng SSIS → mô hình hóa → 3 dashboard Power BI** phục vụ 3 nhóm người dùng (Ban lãnh đạo, Quản lý chi nhánh, Marketing).

⚠️ *Đây là dự án học thuật, không liên kết chính thức với Starbucks.*

---

## 📌 Mục lục
1. [Tổng quan](#-tổng-quan)
2. [Kiến trúc hệ thống](#-kiến-trúc-hệ-thống)
3. [Mô hình dữ liệu](#-mô-hình-dữ-liệu-constellation-schema)
4. [Quy trình ETL](#-quy-trình-etl-với-ssis)
5. [Dashboard & Insight](#-dashboard--insight)
6. [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
7. [Hạn chế & hướng phát triển](#-hạn-chế--hướng-phát-triển)
8. [Thành viên & phân công](#-thành-viên--phân-công)

---

## 🎯 Tổng quan

**Bài toán:** Hệ thống OLTP của một chuỗi cà phê lớn xử lý tốt giao dịch nhưng yếu về phân tích đa chiều, dữ liệu phân mảnh (data silo) và thiếu dashboard trực quan cho từng cấp quản lý.

**Giải pháp:** Xây dựng một Data Mart theo mô hình **Constellation Schema** (3 bảng Fact dùng chung Dimension), nạp dữ liệu bằng **SSIS**, trực quan hóa bằng **Power BI** với các measure viết bằng **DAX**.

**Các bước thực hiện:**
- Xác định BI Users, quyết định kinh doanh (chiến lược / chiến thuật / tác nghiệp) và bộ câu hỏi phân tích cho từng nhóm.
- Phân tích hiện trạng dữ liệu, xác định Master Data và chiều sâu dữ liệu.
- Thiết kế lược đồ, ước lượng dung lượng, xây dựng ETL và các Data Mart chuyên biệt.
- So sánh các nền tảng BI (SSBI, Tableau, Power BI, Spago BI, Oracle BI) và lựa chọn **Power BI**.
- Xây dựng 3 dashboard theo vai trò, mỗi biểu đồ có ý nghĩa, công thức DAX và nhận xét.

---

## 🏗 Kiến trúc hệ thống

```mermaid
flowchart LR
    A[Excel files<br/>dữ liệu nguồn] --> B[(SQL Server)]
    B --> C[SSIS<br/>ETL]
    C --> D[(Data Mart<br/>Constellation Schema)]
    D --> E1[Data Mart Sales]
    D --> E2[Data Mart SupplierImport]
    D --> E3[Data Mart Review]
    E1 --> F[Power BI<br/>DAX]
    E2 --> F
    E3 --> F
    F --> G1[Dashboard<br/>Ban lãnh đạo]
    F --> G2[Dashboard<br/>Quản lý chi nhánh]
    F --> G3[Dashboard<br/>Marketing]
```

**Vì sao chọn Data Mart + Constellation Schema?** Hệ thống có nhiều quy trình nghiệp vụ chạy song song (bán hàng, nhập nguyên liệu, đánh giá khách hàng). Constellation cho phép nhiều bảng Fact dùng chung các Dimension (`Dim_Date`, `Dim_Store`, ...), hỗ trợ đối chiếu chỉ số tài chính với phi tài chính và giảm tải cho hệ thống OLTP.

---

## 🗂 Mô hình dữ liệu (Constellation Schema)

![Data Mart Schema](images/01_data_mart_schema.png)

| Loại | Bảng | Nội dung chính |
|---|---|---|
| **Fact** | `Fact_Sales` | Giao dịch bán hàng: số lượng, đơn giá, giảm giá, doanh thu thuần (`Net_sales`) |
| **Fact** | `Fact_SupplierImport` | Nhập nguyên liệu: số lượng, giá nhập (`Unit_cost`) |
| **Fact** | `Fact_Review` | Đánh giá khách hàng: `Rating` (1–5), `Sentiment_label` |
| **Dim** | `Dim_Date`, `Dim_Product`, `Dim_Customer`, `Dim_Store`, `Dim_Promotion`, `Dim_Channel`, `Dim_Supplier`, `Dim_Ingredient` | Ngữ cảnh phân tích theo thời gian, sản phẩm, khách hàng, cửa hàng, khuyến mãi, kênh bán, nhà cung cấp, nguyên liệu |

**Quy mô dữ liệu**

| Bảng | Số dòng |
|---|---|
| `Fact_Sales` | 1.048.004 |
| `Fact_SupplierImport` | 22.428 |
| `Fact_Review` | 3.043 |
| `Dim_Customer` | 17.000 |
| `Dim_Store` | 13.219 |
| `Dim_Date` | 2.192 (2020–2025) |
| `Dim_Product` | 214 |
| `Dim_Ingredient` / `Dim_Supplier` / `Dim_Promotion` / `Dim_Channel` | 66 / 15 / 20 / 4 |

📦 Dung lượng dữ liệu ước tính **~227,57 MB**; sau khi cộng hệ số dự phòng (index ×1,3, metadata ×1,2, sao lưu ×2) khoảng **~710 MB**.

---

## 🔄 Quy trình ETL với SSIS

1. **Khởi tạo kho dữ liệu:** dữ liệu nguồn dạng Excel được nạp vào SQL Server.
2. **Nạp bảng Dimension** (`XuLyDim`): OLE DB Source → ánh xạ cột (Mappings) → OLE DB Destination.
3. **Nạp bảng Fact** (`XuLyFact`): Excel Source → **Data Conversion** (chuẩn hóa kiểu dữ liệu) → OLE DB Destination; các task `Fact_Review`, `Fact_SupplierImport`, `Fact_Sales` nối bằng Precedence Constraints.
4. **Tách Data Mart:** Sales, SupplierImport, Review.

| Luồng nạp Dimension | Luồng nạp Fact |
|---|---|
| ![ETL Dim](images/02_ssis_dim_flow.png) | ![ETL Fact](images/03_ssis_fact_flow.png) |

---

## 📊 Dashboard & Insight

Ba dashboard được thiết kế riêng cho từng nhóm người dùng, kèm phân quyền truy cập theo vai trò (Global / Local / Chuyên biệt).

### 1️⃣ Dashboard Ban lãnh đạo – *Starbucks Strategic Operations & Performance Insights*

![Dashboard Ban lãnh đạo](images/04_dashboard_leadership.png)

- **KPI:** Total Revenue & YoY, Total Stores, Avg Rating so với cùng kỳ.
- **Biểu đồ:** Revenue Trend 2020–2025, Top 10 Stores theo chương trình khuyến mãi, Treemap cơ cấu doanh thu theo danh mục, bản đồ Revenue by State, Scatter Revenue vs Avg Rating.
- **Insight chính:**
  - Doanh thu thuần đạt **2,40M USD**, gần bằng cùng kỳ trước (2,42M, **-0,52%** YoY).
  - Điểm đánh giá trung bình giảm từ **3,97 → 3,84 sao (-3,23%)** → tín hiệu cảnh báo chất lượng dịch vụ.
  - Doanh thu tăng mạnh 2020–2024 rồi đi ngang giai đoạn 2024–2025 (dấu hiệu bão hòa).
  - **Espresso** là danh mục đóng góp lớn nhất (3.943K USD), tiếp theo Cold Brew & Iced Coffee (2.470K) và Frappuccino (2.354K).
  - Doanh thu tập trung chủ yếu tại thị trường Bắc Mỹ; một số sản phẩm Espresso/Cold Brew có doanh thu cao nhưng rating dưới 3,0 sao → cần ưu tiên cải tiến.

### 2️⃣ Dashboard Quản lý chi nhánh – *Starbucks Stores and Operations*

![Dashboard Quản lý chi nhánh](images/05_dashboard_store_manager.png)

- **KPI:** Gross Revenue, Gross Profit, Gross Profit Margin; Gauge Target vs Actual; Store Slicer.
- **Biểu đồ:** Revenue & Cost Trend theo tháng, Sales by Product, Ingredient Cost Mix, Customer Sentiment Share.
- **Insight chính:**
  - Gross Revenue **12,03M USD**, Gross Profit **8,73M USD**, biên lợi nhuận gộp **~73%**.
  - Hoàn thành khoảng **87%** mục tiêu doanh thu (13,84M USD).
  - Cảm xúc khách hàng: **69,63%** tích cực, 15,32% trung lập, **15,06%** tiêu cực.
  - Doanh thu ổn định trên 1,0M USD/tháng, chi phí nhập hàng dưới 0,6M USD/tháng.

### 3️⃣ Dashboard Marketing – *Starbucks Sales & Promotion Analytics*

![Dashboard Marketing](images/06_dashboard_marketing.png)

- **Phạm vi phân tích:** Quý 4/2025.
- **Biểu đồ:** doanh thu theo quý, Top 6 sản phẩm, doanh thu theo nhóm tuổi, theo kênh bán, Promotion Usage Rate, Avg Net Sales & Discount Rate theo khuyến mãi, Top 5 sản phẩm bị đánh giá tiêu cực.
- **Insight chính:**
  - Top sản phẩm: *Grande Mint Majesty* (3.581,92 USD, 701 đơn vị) và *Venti Gingerbread Latte* (3.414,01 USD, 654 đơn vị).
  - Nhóm tuổi **18–25** dẫn đầu doanh thu; kênh **In-store** chiếm ưu thế, **Drive-thru** đứng thứ hai (~29%).
  - **Promotion Usage Rate: 43,69%**.
  - **Loyalty Multiplier** hiệu quả nhất (Avg Net Sales ~13,4; Discount Rate ≈ 0%); **Fixed Amount** kém hiệu quả nhất (Avg Net Sales ~2,2; Discount Rate ~80%) → nên xem xét loại bỏ.

### 🧮 Một số measure DAX tiêu biểu

```DAX
Total Revenue = SUM(Fact_Sales[Net_sales])

Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dim_Date[Date_key]))

Total Stores = DISTINCTCOUNT(Dim_Store[Store_key])

Avg Rating = AVERAGE(Fact_Review[Rating])

Avg Rating LY = CALCULATE([Avg Rating], SAMEPERIODLASTYEAR(Dim_Date[Date_key]))

Revenue Contribution % =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(Dim_Product[Category]))
)
```

---

## 🛠 Công nghệ sử dụng

| Mảng | Công nghệ |
|---|---|
| Lưu trữ & Data Mart | Microsoft SQL Server |
| ETL | SQL Server Integration Services (SSIS) – OLE DB Source/Destination, Excel Source, Data Conversion |
| Mô hình hóa | Constellation (Fact Constellation) Schema, Star Schema |
| Trực quan hóa | Power BI Desktop, DAX |
| Nguồn dữ liệu | Excel |

**Kỹ năng thể hiện:** thiết kế Data Warehouse/Data Mart · mô hình hóa dữ liệu chiều · xây dựng ETL · viết DAX · thiết kế dashboard theo vai trò người dùng · phân tích nghiệp vụ & chuyển yêu cầu thành chỉ số đo lường (KPI).

---

## 🚧 Hạn chế & hướng phát triển

- Dữ liệu hiện được nạp thủ công → bổ sung lịch chạy ETL tự động (SQL Server Agent).
- Chưa có mô hình dự báo (forecasting) và phân tích hành vi khách hàng nâng cao.
- Có thể mở rộng thêm cơ chế Row-Level Security trên Power BI Service cho từng cấp quản lý.

---

## 👥 Thành viên & phân công

**Nhóm 12** – Lớp học phần 252IS24A02 – GVHD: TS. Đinh Trọng Hiếu

| Thành viên | Đóng góp chính |
|---|---|
| **Nguyễn Thu Lan** | Chương 3, 4, 5; dashboard Ban lãnh đạo (6.3.1); tổng hợp báo cáo Word |
| Đặng Thị Giang (Nhóm trưởng) | Chương 2, 4, 5; dashboard Marketing (6.3.3) |
| Nguyễn Thúy Duyên | Chương 2, 4, 5; 6.1, 6.2; dashboard Marketing (6.3.3); slide |
| Nguyễn Thị Thu Hiền | Chương 1, 4, 5; dashboard Quản lý chi nhánh (6.3.2); slide |
| Lường Thị Hà Linh | Chương 3, 4, 5; dashboard Ban lãnh đạo (6.3.1); tổng hợp báo cáo Word |

---

## 📬 Liên hệ

**Nguyễn Thu Lan** – Sinh viên năm cuối ngành Hệ thống thông tin quản lý, Học viện Ngân hàng
📧 lannthu141@gmail.com
