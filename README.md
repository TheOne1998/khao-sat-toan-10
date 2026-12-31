# 📊 Khám phá dữ liệu: Mạng xã hội qua lăng kính Thống kê (Toán 10)

> **Dự án thực hành & Trực quan hóa Dữ liệu Thống kê Mô tả** — Chương V: *Các số đặc trưng của mẫu số liệu không ghép nhóm* (Toán 10 - Kết nối tri thức với cuộc sống).

🔗 **Truy cập Dashboard trực tuyến:** `https://<ten-tai-khoan>.github.io/<ten-repository>/`  
*(Bấm nút **"Chế độ màn chiếu"** ở góc trên bên phải trang web để tối ưu hóa giao diện khi thuyết trình trên lớp)*

---

## 🎯 1. Mục tiêu & Bài toán thực tiễn
Dự án chuyển hóa bộ dữ liệu khảo sát thô (`analysis.pdf`) thành một **Dashboard phân tích định lượng tương tác**, nhằm trả lời 3 câu hỏi cốt lõi về hành vi sử dụng mạng xã hội của học sinh THPT trên mẫu thực nghiệm **$n = 45$ phiếu hợp lệ** (gồm **29 Nữ** – $64,4\%$ và **16 Nam** – $35,6\%$):

1. **Xu thế trung tâm:** Thời lượng sử dụng mạng xã hội trung bình và phổ biến của học sinh hiện nay là bao nhiêu phút/ngày?
2. **Độ phân tán & Tính ổn định:** Mức độ chênh lệch thời gian sử dụng giữa các học sinh lớn cỡ nào? Nhóm Nam hay nhóm Nữ có thói quen sử dụng ổn định, đồng đều hơn?
3. **Tần số tương tác (Multiple-response):** Học sinh tìm kiếm lợi ích gì và lo ngại rủi ro nào nhất trên không gian mạng?

---

## 🧮 2. Hệ thống chỉ số Thống kê Toán 10 đã triển khai

Toàn bộ các đại lượng đều được kiểm chứng độc lập từ dữ liệu gốc và chuẩn hóa theo quy ước tính tứ phân vị `QUARTILE.INC` (tương thích với SGK Toán 10 & Excel/Python):

### A. Số đo xu thế trung tâm (Central Tendency)

| Chỉ số thống kê | Ký hiệu | Giá trị toàn mẫu ($n=45$) | Ý nghĩa thực tiễn |
| :--- | :---: | :---: | :--- |
| **Số trung bình cộng** | $\bar{x}$ | **$142,33$ phút/ngày** | Trung bình mỗi học sinh dành $\approx 2$ giờ $22$ phút/ngày cho MXH. |
| **Trung vị** | $M_e$ ($Q_2$) | **$135,00$ phút/ngày** | $50\%$ học sinh sử dụng từ $135$ phút trở xuống (ít bị nhiễu bởi giá trị biên). |
| **Tứ phân vị thứ nhất** | $Q_1$ | **$90,00$ phút/ngày** | $25\%$ học sinh sử dụng ít nhất chỉ từ $90$ phút/ngày trở xuống. |
| **Tứ phân vị thứ ba** | $Q_3$ | **$200,00$ phút/ngày** | $75\%$ học sinh sử dụng dưới mốc $200$ phút/ngày ($25\%$ dùng từ $200$–$240$ phút). |
| **Mốt (Giá trị phổ biến)** | $M_o$ | **$90$ & $240$ phút** | Phân bố hai đỉnh (Bimodal): tập trung mạnh ở mốc $1,5$ giờ và mốc trần $4$ giờ. |

### B. Số đo độ phân tán (Dispersion)

| Chỉ số thống kê | Ký hiệu / Công thức | Giá trị toàn mẫu ($n=45$) | Ý nghĩa thực tiễn |
| :--- | :---: | :---: | :--- |
| **Khoảng biến thiên** | $R = x_{\max} - x_{\min}$ | **$195,00$ phút** | Biên độ thực tế trải dài từ $45$ phút/ngày đến tối đa $240$ phút/ngày. |
| **Khoảng tứ phân vị** | $\Delta_Q = Q_3 - Q_1$ | **$110,00$ phút** | Độ trải của $50\%$ nhóm học sinh ở vùng trung tâm ($90 \to 200$ phút). |
| **Độ lệch chuẩn mẫu** | $s = \sqrt{\frac{1}{n-1}\sum (x_i - \bar{x})^2}$ | **$62,75$ phút** | Đo lường mức độ phân tán trung bình của từng cá nhân quanh giá trị $\bar{x}$. |

---

## ⚖️ 3. Đối chiếu phân tầng theo Giới tính (Nam vs Nữ)

| Đại lượng thống kê | Nhóm Nữ ($n = 29$) | Nhóm Nam ($n = 16$) | Chênh lệch & Nhận xét toán học |
| :--- | :---: | :---: | :--- |
| **Số trung bình ($\bar{x}$)** | $140,86$ phút | $145,00$ phút | Nam cao hơn nhẹ ($+4,14$ phút, tương đương $+2,9\%$). |
| **Tứ phân vị $Q_1$** | $90$ phút | $90$ phút | **Đồng nhất** ở ngưỡng $25\%$ thấp nhất. |
| **Trung vị ($Q_2$)** | $135$ phút | $135$ phút | **Đồng nhất** tuyệt đối ở mốc phân chia $50\%$ mẫu. |
| **Tứ phân vị $Q_3$** | $180$ phút | $210$ phút | Nhóm $25\%$ dùng nhiều nhất của Nam cao hơn Nữ $30$ phút. |
| **Khoảng biến thiên ($R$)** | $195$ phút | $195$ phút | Cùng biên độ $[45; 240]$ phút/ngày. |
| **Khoảng tứ phân vị ($\Delta_Q$)** | **$90$ phút** | **$120$ phút** | $\Delta_{Q(\text{Nữ})} < \Delta_{Q(\text{Nam})}$ ($90 < 120$) $\Rightarrow$ nhóm giữa của Nữ cô đọng hơn. |
| **Độ lệch chuẩn mẫu ($s$)** | **$60,37$ phút** | **$68,80$ phút** | $s_{\text{Nữ}} < s_{\text{Nam}}$ ($8,43$ phút) $\Rightarrow$ **Học sinh Nữ sử dụng ổn định hơn Nam**. |

---

## 📈 4. Tổng hợp tần số Lợi ích & Bất lợi (Multiple-Response)

> **Lưu ý phương pháp luận:** Do phiếu khảo sát cho phép mỗi học sinh chọn *đồng thời nhiều phương án*, tổng số lượt chọn vượt quá cỡ mẫu $n=45$ (**97 lượt** ở nhóm Lợi ích; **91 lượt** ở nhóm Bất lợi). Tỷ lệ phần trăm được chuẩn hóa theo từng phiếu hợp lệ:
> $$\text{Tỷ lệ (\%)} = \frac{\text{Số lượt chọn}}{45} \times 100\%$$

* **Nhóm Lợi ích (Trung bình $2,16$ lựa chọn/HS):**
  1. **Giải trí:** Dẫn đầu tuyệt đối với **$73,3\%$** số học sinh lựa chọn.
  2. **Tìm hiểu thế giới xung quanh:** Đạt **$55,6\%$**.
  3. **Thu thập thông tin:** Đạt **$44,4\%$**.
  4. **Kết nối bạn bè:** Đạt **$42,2\%$**.
* **Nhóm Bất lợi & Rủi ro (Trung bình $2,02$ lựa chọn/HS):**
  1. **Đánh cắp thông tin cá nhân** & **Bắt nạt trên Internet:** Đồng dẫn đầu với **$55,6\%$**.
  2. **Tiếp xúc nội dung tiêu cực:** Sát nút ở mức **$53,3\%$**.

---

## ✨ 5. Tính năng nổi bật trên Web Dashboard
* **Biểu đồ hộp tương tác (Interactive Boxplot):** Nhấp trực tiếp vào từng mốc chỉ số ($Q_1, Q_2, Q_3, \bar{x}, M_o, R, \Delta_Q, s$) để xem giải thích ý nghĩa thống kê và công thức Toán 10 tương ứng.
* **Bộ lọc đối chiếu động:** Chuyển đổi linh hoạt giữa góc nhìn *Toàn mẫu*, *Đối chiếu song song Nam vs Nữ*, hoặc *Tập trung từng nhóm giới tính*.
* **Phân tích câu hỏi đa lựa chọn:** Hỗ trợ lọc riêng nhóm Lợi ích/Bất lợi và sắp xếp theo *Tần số giảm dần* hoặc *Thứ tự câu hỏi gốc*.
* **Chế độ Màn chiếu (Presentation Mode):** Tối ưu kích thước chữ và bố cục cho máy chiếu lớp học, không cần cài đặt phần mềm.

---

## 🚀 6. Hướng dẫn triển khai & Chạy dự án
1. **Chạy cục bộ (Offline):** Tải file `index.html` về máy và mở trực tiếp bằng bất kỳ trình duyệt nào (Chrome, Edge, Safari) — không yêu cầu Internet hay thư viện cài đặt ngoài.
2. **Triển khai qua GitHub Pages:**
   * Đảm bảo file HTML chính được đặt tên là `index.html` ở thư mục gốc (`root`).
   * Vào **Settings** $\rightarrow$ **Pages** $\rightarrow$ Chọn nhánh `main` và bấm **Save** để xuất bản trang web.

---
*Dự án được xây dựng phục vụ môn Toán 10 · Dữ liệu thực nghiệm được đối chiếu trực tiếp từ `analysis.pdf`.*
