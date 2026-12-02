# 📊 Phân Tích Nguyên Nhân Nghỉ Việc Của Nhân Viên (IBM HR Analytics)

Đồ án Phân tích Dữ liệu tập trung khai thác bộ dữ liệu **IBM HR Analytics Employee Attrition & Performance** nhằm tìm ra các yếu tố cốt lõi dẫn đến tình trạng nghỉ việc của nhân viên, từ đó đề xuất các giải pháp giữ chân nhân sự hiệu quả cho doanh nghiệp.

---

## 👥 Thành Viên Thực Hiện — Nhóm 01

| STT | Họ và Tên | MSSV |
| :-: | :--- | :---: |
| 1 | Dương Hoàng Thiên Phúc | `0306241473` |
| 2 | Phạm Minh Nhật | `0306241470` |
| 3 | Phạm Thanh Quỳnh | `0306241476` |
| 4 | Bùi Mạnh Huy | `0306241447` |
| 5 | Đoàn Gia Kiệt | `0306241460` |

---

## 🎯 Vấn Đề Doanh Nghiệp (Business Questions)

1. **Những yếu tố nào** đang góp phần lớn nhất vào tình trạng nhân viên nghỉ việc? (Làm thêm giờ, khoảng cách đi làm, cân bằng cuộc sống, môi trường làm việc...)
2. **Bộ phận và nhóm nhân viên nào** đang đối mặt với tình trạng nghỉ việc nhiều nhất? (Theo phòng ban, vị trí công việc, độ tuổi, giới tính, tình trạng hôn nhân...)
3. **Công ty nên áp dụng những biện pháp nào** để cải thiện tỷ lệ giữ chân nhân viên?

---

## 📂 Dữ Liệu & Công Cụ Sử Dụng

### 1. Bộ dữ liệu
* **Nguồn:** [IBM HR Analytics Employee Attrition & Performance (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
* **Quy mô ban đầu:** `1,470` dòng × `35` cột.
* **Quy mô sau làm sạch:** `1,470` dòng × `31` cột (`0` giá trị thiếu, `0` dòng trùng lặp).

### 2. Công cụ
* **Python (Pandas, NumPy):** Làm sạch, kiểm tra và chuyển đổi dữ liệu trên Kaggle Notebook.
* **Microsoft Power BI:** Xây dựng mô hình dữ liệu, chỉ số DAX, Custom Tooltips và Dashboard tương tác.
* **PowerPoint:** Tổng hợp phát hiện chính (Insights) và trình bày giải pháp.

---

## 🧹 Quy Trình Tiền Xử Lý Dữ Liệu (Python)

1. **Kiểm tra chất lượng dữ liệu:** Xác nhận không có giá trị bị thiếu (`null`) và không có dòng trùng lặp (`duplicates`).
2. **Loại bỏ cột không mang giá trị phân tích:**
   * Xóa các cột chỉ chứa 1 giá trị duy nhất (hằng số): `EmployeeCount`, `Over18`, `StandardHours`.
   * Xóa cột mã định danh nhân viên: `EmployeeNumber`.
3. **Chuyển đổi dữ liệu (Data Transformation):**
   * Mã hóa biến mục tiêu `Attrition` từ dạng văn bản (`Yes`/`No`) sang dạng số nhị phân (`1`/`0`).
4. **Xuất dữ liệu sạch:** Lưu kết quả ra file `IBM_HR_Analytics_Clean.csv` để đưa vào Power BI.

---

## 📈 Cấu Trúc Dashboard Power BI

Báo cáo Power BI được thiết kế gồm các trang phân tích chính và hệ thống Tooltip động:

* **Executive Summary (Tổng quan):**
  * Các chỉ số KPI chính: Tổng nhân viên (`1,470`), Số người nghỉ (`237`), Tỷ lệ nghỉ việc (`16.12%`), Tuổi trung bình (`36.92`), Thâm niên trung bình (`7.01` năm).
  * Biểu đồ Tỷ trọng nghỉ việc theo Phòng ban, Số lượng nghỉ việc theo Vị trí, Xu hướng nghỉ việc theo Độ tuổi.
  * Bộ lọc tương tác theo *Phòng ban*, *Giới tính*, *Tình trạng hôn nhân*.
* **Detailed Analysis (Phân tích chi tiết):**
  * Chỉ số Khoảng cách đi lại trung bình (`9.19`) và Điểm cân bằng cuộc sống trung bình (`2.76`).
  * Phân tích sâu 4 yếu tố áp lực: *Khoảng cách đi làm*, *Mất cân bằng cuộc sống*, *Đánh giá môi trường làm việc*, và *Áp lực làm thêm giờ*.
* **Custom Tooltips:**
  * `Tooltip_OT`: Chi tiết thâm niên trung bình và số lượng nghỉ theo từng vị trí công việc.
  * `Tooltip_NhanKhau`: Chi tiết cơ cấu giới tính và tình trạng hôn nhân.
  * `Tooltip_HieuSuat`: Điểm hài lòng công việc trung bình (`2.73`) và phân bố điểm hiệu suất.
* **Forecasting / What-if:**
  * Tham số giả định tăng lương (`%`) giúp mô phỏng tác động đến ngân sách phát sinh.

---

## 💡 Phát Hiện Chính (Key Insights)

1. **Phòng ban & Vị trí có lượng nghỉ việc cao nhất:**
   * **Research & Development (R&D)** chiếm tới **56.12%** (`133` người) tổng số nhân viên nghỉ việc; trong đó vị trí **Laboratory Technician** có số lượng nghỉ cao nhất.
   * Xét về **tỷ lệ nghỉ việc**, phòng **Sales** dẫn đầu với mức khoảng **20%**.
2. **Áp lực làm thêm giờ (OverTime) & Mất cân bằng cuộc sống:**
   * Tỷ lệ nghỉ việc của nhóm có làm thêm giờ cao gấp **~2.5 lần** so với nhóm không làm thêm giờ.
   * Tình trạng tăng ca kéo dài (đặc biệt ở nhóm *Laboratory Technician*) gây mất cân bằng cuộc sống, là nguyên nhân trực tiếp đẩy tỷ lệ nghỉ việc lên cao.
3. **Xu hướng theo độ tuổi:**
   * Phòng R&D luôn chiếm **40%–60%** lượng nhân viên nghỉ việc ở hầu hết các nhóm tuổi.
   * Nhóm tuổi **36–55** có tỷ lệ nhảy việc thấp nhất do nhu cầu ổn định gia đình. Riêng nhóm **56–60 tuổi**, 100% nhân sự nghỉ việc đến từ phòng R&D (chủ yếu do đến độ tuổi nghỉ hưu).
4. **Khoảng cách đi làm & Môi trường làm việc:**
   * Nhóm nhân viên có khoảng cách đi làm xa (**21–30 km**) ghi nhận tỷ lệ nghỉ việc cao nhất (~**22%**).
   * Gần **50%** nhân viên nghỉ việc vẫn đánh giá môi trường làm việc ở mức khá/tốt, cho thấy yếu tố địa lý và áp lực công việc đóng vai trò quyết định lớn hơn.

---

## 🚀 Giải Pháp Đề Xuất

| # | Mục tiêu | Đối tượng | Hành động đề xuất |
| :-: | :--- | :--- | :--- |
| **1** | **Cải thiện cân bằng cuộc sống** | Nhân viên *Laboratory Technician* | Phân bổ giờ tăng ca đồng đều giữa các nhân viên; bố trí thời gian nghỉ phục hồi sau các dự án lớn và chuyến công tác. |
| **2** | **Gia tăng sự gắn bó** | Nhân viên trẻ và độc thân | Triển khai chính sách hợp đồng dài hạn và xây dựng lộ trình thăng tiến minh bạch, rõ ràng. |
| **3** | **Hỗ trợ đi lại & Làm việc linh hoạt** | Toàn bộ nhân viên | Nghiên cứu mở rộng chi nhánh hoặc áp dụng chính sách làm việc linh hoạt (*Remote / Hybrid*) cho các vị trí phù hợp. |

---

## 📁 Cấu Trúc Thư Mục Dự Án (Đề xuất)

```text
├── data/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Dữ liệu gốc từ Kaggle
│   └── IBM_HR_Analytics_Clean.csv              # Dữ liệu sau khi làm sạch
├── notebooks/
│   └── data_preprocessing.ipynb                # Notebook tiền xử lý dữ liệu
├── powerbi/
│   └── 0306241476_Dashboard_TrucQuanHoa.pbix   # File Power BI Dashboard
├── presentation/
│   └── Khung_PPT_Phan_tich_nghi_viec_v2.pptx   # Slide thuyết trình đồ án
└── README.md
```