# 📙 Chương II: Dãy số. Cấp số cộng và Cấp số nhân (Toán 11)

> **Cách tự ôn:** Phân biệt thật kỹ công thức **Cấp số cộng** (cộng thêm $d$) và **Cấp số nhân** (nhân thêm $q$), chú ý số mũ $n - 1$ và trường hợp $q$ âm trong bài giải hệ. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Cấp số cộng & Ứng dụng (Bài 5 & 6)

### 1. Công thức chuẩn Cấp số cộng $(u_n)$ với số hạng đầu $u_1$, công sai $d$
- **Số hạng tổng quát:** $u_n = u_1 + (n - 1)d$ (tổng quát: $u_n = u_k + (n - k)d$).
- **Tổng $n$ số hạng đầu tiên:**
  $$S_n = \frac{n(u_1 + u_n)}{2} = \frac{n\left[2u_1 + (n - 1)d\right]}{2}$$
- **Tính chất 3 số hạng liên tiếp:** $u_{k-1} + u_{k+1} = 2u_k$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm số hạng tổng quát $u_n = u_1 + nd$:** Quên trừ $1$ ở $(n-1)d$ (ví dụ $u_5 = u_1 + 4d$, không phải $u_1 + 5d$).
2. **Đếm thiếu $1$ số hạng khi tính tổng đoạn giữa:** Tổng từ $u_3$ đến $u_{12}$ có **$12 - 3 + 1 = 10$** số hạng (không phải $12 - 3 = 9$).
3. **Quên loại nghiệm $n$ âm hoặc không nguyên** khi giải phương trình tìm vị trí $n$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Thực tế — Rạp hát):** Một rạp hát có $20$ hàng ghế, hàng đầu tiên có $16$ ghế, mỗi hàng sau nhiều hơn hàng ngay trước đó $3$ ghế. Hỏi cả rạp hát đó có tất cả bao nhiêu ghế?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Số ghế ở mỗi hàng lập thành một cấp số cộng với $u_1 = 16$, công sai $d = 3$ và số hàng $n = 20$.
- Tổng số ghế: $S_{20} = \frac{20}{2}\left[2\cdot 16 + (20 - 1)\cdot 3\right] = 10(32 + 57) = 890$.
- **Đáp số:** `890`

</details>

**Bài 1.2 (Giải hệ Cấp số cộng):** Cho cấp số cộng $(u_n)$ thỏa mãn $\begin{cases} u_2 + u_5 = 19 \\ u_4 - u_1 = 9 \end{cases}$. Tính tổng $10$ số hạng đầu tiên $S_{10}$ của cấp số cộng đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Đưa mọi số hạng về $u_1$ và $d$:
  + $u_4 - u_1 = (u_1 + 3d) - u_1 = 3d = 9 \Leftrightarrow d = 3$.
  + $u_2 + u_5 = (u_1 + d) + (u_1 + 4d) = 2u_1 + 5d = 19 \Rightarrow 2u_1 + 15 = 19 \Leftrightarrow u_1 = 2$.
- Tổng $10$ số hạng đầu: $S_{10} = \frac{10}{2}\left[2\cdot 2 + 9\cdot 3\right] = 5(4 + 27) = 155$.
- **Đáp số:** `155`

</details>

---

## 🔹 Kỹ năng 02: Cấp số nhân & Bài toán Tăng trưởng thực tế (Bài 7)

### 1. Công thức chuẩn Cấp số nhân $(u_n)$ với số hạng đầu $u_1$, công bội $q$
- **Số hạng tổng quát:** $u_n = u_1 \cdot q^{n - 1}$ (tổng quát: $u_n = u_k \cdot q^{n - k}$).
- **Tổng $n$ số hạng đầu tiên:**
  + Nếu $q \ne 1$: $S_n = u_1 \cdot \frac{1 - q^n}{1 - q}$.
  + Nếu $q = 1$: $S_n = n \cdot u_1$.
- **Tính chất 3 số hạng liên tiếp:** $u_{k-1} \cdot u_{k+1} = u_k^2$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên điều kiện $q = 1$ hoặc bỏ sót dấu âm $q < 0$:** Từ $q^2 = 4$ phải ra $q = \pm 2$; đọc kỹ đề xem có điều kiện $q < 0$ (cấp số nhân đan dấu) hay $q > 0$ không.
2. **Nhầm số mũ $n$ với $n-1$ ở bài toán tăng trưởng thực tế:** Nếu ban đầu (lúc $t = 0$) có $A_0$ và cứ mỗi chu kỳ nhân lên $q$ lần, thì sau **$k$ lần phân chia/kỳ hạn** số lượng là **$A_0 \cdot q^k$** (không phải $q^{k-1}$!).
3. **Thay nhầm dấu trừ ở mẫu số $1 - q$ khi $q < 0$:** Khi $q = -2$ thì $1 - q = 1 - (-2) = 3$ (nhiều em tính nhầm thành $1 - 2 = -1$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy công bội âm):** Cho cấp số nhân $(u_n)$ có công bội $q < 0$, biết $u_2 = -6$ và $u_4 = -24$. Tính tổng $6$ số hạng đầu tiên $S_6$ của cấp số nhân đó.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Ta có $u_4 = u_2 \cdot q^2 \Rightarrow -24 = (-6) \cdot q^2 \Leftrightarrow q^2 = 4 \Leftrightarrow q = \pm 2$.
- Vì đề cho $q < 0$ nên chọn $q = -2$.
- Suy ra $u_1 = \frac{u_2}{q} = \frac{-6}{-2} = 3$.
- Tổng $6$ số hạng đầu: $S_6 = u_1 \cdot \frac{1 - q^6}{1 - q} = 3 \cdot \frac{1 - (-2)^6}{1 - (-2)} = 3 \cdot \frac{1 - 64}{3} = -63$.
- **Đáp số:** `-63` *(Bẫy: chọn nhầm $q = 2$ sẽ ra sai thành `-189`).*

</details>

**Bài 2.2 (Bài toán tăng trưởng thực tế):** Một loại vi khuẩn trong phòng thí nghiệm cứ sau mỗi $20$ phút lại phân chia làm đôi (số lượng tăng gấp $2$ lần). Ban đầu lúc $8\text{ giờ }00$ có $500$ con vi khuẩn. Hỏi đến $10\text{ giờ }00$ cùng ngày có bao nhiêu **nghìn** con vi khuẩn?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Khoảng thời gian từ $8\text{h}00$ đến $10\text{h}00$ là $2\text{ giờ} = 120\text{ phút}$.
- Số lần phân chia làm đôi là: $k = \frac{120}{20} = 6$ (lần).
- Số lượng vi khuẩn lúc $10\text{h}00$ là: $500 \cdot 2^6 = 500 \cdot 64 = 32\,000$ (con) $= 32$ nghìn con.
- **Đáp số:** `32` *(Bẫy: dùng nhầm $2^5$ sẽ ra sai `16`, hoặc quên đổi ra đơn vị "nghìn" nên điền `32000`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương II (Copy dán vào ChatGPT / Gemini)
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương II (Dãy số, Cấp số cộng và Cấp số nhân).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và phần bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có nhầm (n-1) với n, quên kiểm tra dấu công bội q (âm hay dương), sai dấu 1 - (-q) ở mẫu, hay nhầm số lần tăng trưởng thực tế không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài thực tế mới để tôi tự luyện lại.
```
