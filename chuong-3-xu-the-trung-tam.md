# 📙 Chương III: Các số đặc trưng đo xu thế trung tâm (Toán 11)

> **Cách tự ôn:** Lập thêm cột **Tần số tích lũy** ngay cạnh bảng đề bài cho trước khi tính Trung vị ($M_e$) và Tứ phân vị ($Q_1, Q_3$). Chú ý trường hợp đặc biệt của Mốt ($M_o$) khi nhóm tần số lớn nhất nằm ở đầu hoặc cuối bảng. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Số trung bình, Trung vị & Tứ phân vị (Bài 8 & 9)

### 1. Công thức chuẩn Toán 11 (Kết nối tri thức)
Cho mẫu số liệu ghép nhóm gồm các nhóm $[a_1; a_2),\; [a_2; a_3),\; \dots,\; [a_k; a_{k+1})$ với tần số $m_1, m_2, \dots, m_k$ và cỡ mẫu $n = m_1 + m_2 + \dots + m_k$:
- **Số trung bình ($\bar{x}$):** Với giá trị đại diện $x_i = \frac{a_i + a_{i+1}}{2}$, ta có $\bar{x} = \frac{m_1x_1 + m_2x_2 + \dots + m_kx_k}{n}$.
- **Trung vị ($M_e$) & Tứ phân vị thứ hai ($Q_2 = M_e$):**
  1. Tìm nhóm đầu tiên $[a_p; a_{p+1})$ có **tần số tích lũy $\ge \frac{n}{2}$**.
  2. Áp dụng công thức nội suy:
     $$M_e = a_p + \frac{\frac{n}{2} - (m_1 + \dots + m_{p-1})}{m_p} \cdot (a_{p+1} - a_p)$$
- **Tứ phân vị $Q_1, Q_3$:** Làm tương tự như $M_e$, chỉ thay $\frac{n}{2}$ bằng $\frac{n}{4}$ (cho $Q_1$) và $\frac{3n}{4}$ (cho $Q_3$).

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm tần số riêng $m_p$ với tần số tích lũy ở mẫu số:** Dưới mẫu là tần số **riêng** $m_p$ của nhóm đang xét; còn trên tử mới trừ đi tổng tần số tích lũy của các nhóm đứng **trước** nó.
2. **Quên tính lại tần số tích lũy nên chọn sai nhóm:** Chỉ nhìn tần số cao nhất thay vì cộng dồn từ đầu bảng.
3. **Bẫy nhóm dạng rời rạc (ví dụ `[10; 19]`, `[20; 29]`):** Phải hiệu chỉnh thành khoảng liên tiếp `[9,5; 19,5)`, `[19,5; 29,5)` trước khi tính $M_e, Q_1, Q_3, M_o$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Tính Trung vị $M_e$):** Bảng sau thống kê chiều dài ($\text{cm}$) của $40$ lá dương xỉ trưởng thành:

| Chiều dài (cm) | $[10; 20)$ | $[20; 30)$ | $[30; 40)$ | $[40; 50)$ | $[50; 60)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Số lá | $4$ | $8$ | $16$ | $9$ | $3$ |

Tính trung vị $M_e$ của mẫu số liệu ghép nhóm trên ($\text{cm}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Cỡ mẫu $n = 40 \Rightarrow \frac{n}{2} = 20$.
- Dãy tần số tích lũy: $4 \rightarrow 12 \rightarrow 28 \rightarrow 37 \rightarrow 40$. Nhóm đầu tiên có tần số tích lũy $\ge 20$ là $[30; 40)$.
- Áp dụng công thức: $M_e = 30 + \frac{20 - 12}{16}\cdot (40 - 30) = 30 + \frac{8}{16}\cdot 10 = 35$.
- **Đáp số:** `35`

</details>

**Bài 1.2 (Tính Tứ phân vị thứ ba $Q_3$):** Khảo sát thời gian tập thể dục mỗi ngày (phút) của $48$ người trưởng thành thu được bảng sau:

| Thời gian (phút) | $[0; 20)$ | $[20; 40)$ | $[40; 60)$ | $[60; 80)$ | $[80; 100)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Số người | $6$ | $12$ | $16$ | $10$ | $4$ |

Tính tứ phân vị thứ ba $Q_3$ của mẫu số liệu ghép nhóm trên (phút).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Cỡ mẫu $n = 48 \Rightarrow \frac{3n}{4} = 36$.
- Dãy tần số tích lũy: $6 \rightarrow 18 \rightarrow 34 \rightarrow 44 \rightarrow 48$. Nhóm đầu tiên có tần số tích lũy $\ge 36$ là $[60; 80)$.
- Áp dụng công thức: $Q_3 = 60 + \frac{36 - 34}{10}\cdot (80 - 60) = 60 + \frac{2}{10}\cdot 20 = 64$.
- **Đáp số:** `64`

</details>

---

## 🔹 Kỹ năng 02: Tìm Mốt ($M_o$) của mẫu số liệu ghép nhóm (Bài 9)

### 1. Quy trình & Công thức chuẩn
- **Bước 1:** Tìm nhóm $[a_j; a_{j+1})$ có **tần số $m_j$ lớn nhất** (gọi là nhóm chứa mốt).
- **Bước 2:** Áp dụng công thức:
  $$M_o = a_j + \frac{m_j - m_{j-1}}{(m_j - m_{j-1}) + (m_j - m_{j+1})} \cdot (a_{j+1} - a_j)$$
  *(Quy ước đặc biệt: Nếu nhóm có tần số lớn nhất nằm ở **đầu bảng** ($j=1$) thì lấy $m_0 = 0$; nếu nằm ở **cuối bảng** ($j=k$) thì lấy $m_{k+1} = 0$).*

### 2. Ba "cái bẫy" hay mất điểm
1. **Lúng túng khi nhóm chứa mốt nằm ở đầu bảng hoặc cuối bảng:** Không biết thay $m_{j-1}$ hoặc $m_{j+1}$ bằng số gì $\rightarrow$ nhớ quy ước luôn thay nhóm khuyết bằng **`0`**.
2. **Nhầm công thức Mốt (tử số là $m_j - m_{j-1}$, không phải $m_j - m_{j+1}$).**
3. **Chọn nhầm nhóm chứa mốt khi các độ rộng nhóm không bằng nhau** (SGK chuẩn thường cho độ rộng bằng nhau; nếu độ rộng bằng nhau thì cứ nhóm tần số lớn nhất là nhóm chứa mốt).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1:** Thống kê điểm kiểm tra của $47$ học sinh (thang điểm $10$):

| Điểm | $[2; 4)$ | $[4; 6)$ | $[6; 8)$ | $[8; 10]$ |
| :--- | :---: | :---: | :---: | :---: |
| Số học sinh | $3$ | $14$ | $20$ | $10$ |

Tìm mốt $M_o$ của mẫu số liệu ghép nhóm trên (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Nhóm có tần số lớn nhất là $[6; 8)$ với $m_3 = 20$; tần số kề trước $m_2 = 14$, tần số kề sau $m_4 = 10$.
- $M_o = 6 + \frac{20 - 14}{(20 - 14) + (20 - 10)} \cdot (8 - 6) = 6 + \frac{6}{6 + 10}\cdot 2 = 6 + \frac{12}{16} = 6{,}75$.
- **Đáp số:** `6,75`

</details>

**Bài 2.2 (Bẫy nhóm chứa mốt ở đầu bảng):** Một cửa hàng thống kê giá trị (nghìn đồng) của $50$ hóa đơn bán hàng trong buổi sáng:

| Số tiền (nghìn đồng) | $[0; 50)$ | $[50; 100)$ | $[100; 150)$ | $[150; 200)$ |
| :--- | :---: | :---: | :---: | :---: |
| Số hóa đơn | $20$ | $15$ | $10$ | $5$ |

Tìm mốt $M_o$ của mẫu số liệu trên (nghìn đồng).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Nhóm có tần số lớn nhất là nhóm **đầu tiên** $[0; 50)$ với $m_1 = 20$.
- Vì không có nhóm đứng trước nên quy ước $m_0 = 0$; nhóm đứng sau có $m_2 = 15$.
- $M_o = 0 + \frac{20 - 0}{(20 - 0) + (20 - 15)} \cdot (50 - 0) = \frac{20}{25}\cdot 50 = 40$.
- **Đáp số:** `40`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương III (Copy dán vào ChatGPT / Gemini)
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương III (Số trung bình, Trung vị, Tứ phân vị, Mốt của mẫu số liệu ghép nhóm).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi bảng số liệu và bước tính của tôi, TUYỆT ĐỐI KHÔNG giải ra đáp số hộ tôi.
2. Kiểm tra giúp tôi: tôi có tính đúng tần số tích lũy để chọn nhóm không, có đặt đúng tần số riêng m_p ở mẫu số không, và với Mốt ở đầu/cuối bảng tôi có đặt m khuyết bằng 0 không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bảng số liệu mới để tôi tự luyện lại.
```
