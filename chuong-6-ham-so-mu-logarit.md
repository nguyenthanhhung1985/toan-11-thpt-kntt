# 📙 Chương VI: Hàm số mũ và Hàm số lôgarit (Toán 11)

> **Cách tự ôn:** Luôn đặt **Điều kiện xác định ($> 0$)** cho biểu thức trong lôgarit TRƯỚC KHI biến đổi, và kiểm tra cơ số **$a > 1$ hay $0 < a < 1$** trước khi bỏ lôgarit ở bất phương trình.

---

## 🔹 Kỹ năng 01: Phép tính Lũy thừa, Lôgarit & Lãi kép (Bài 18, 19, 20)

### 1. Công thức cốt lõi ($0 < a \ne 1,\; M, N > 0$)
- $\log_a(MN) = \log_a M + \log_a N$; $\quad\log_a\left(\dfrac{M}{N}\right) = \log_a M - \log_a N$.
- $\log_a(M^\alpha) = \alpha\log_a M$; $\quad\log_{a^\beta} M = \dfrac{1}{\beta}\log_a M$; $\quad\log_a b = \dfrac{\ln b}{\ln a}$.
- **Lãi kép:** Gửi vốn $A_0$ với lãi suất $r$ mỗi kỳ thì sau $n$ kỳ nhận được $A_n = A_0(1 + r)^n$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Tách sai $\log_a(M + N) = \log_a M + \log_a N$:** Không có công thức tách tổng trong lôgarit!
2. **Đưa số mũ từ cơ số ra ngoài quên nghịch đảo:** $\log_{a^2} b = \dfrac{1}{2}\log_a b$ (nhiều em viết thành $2\log_a b$).
3. **Nhầm $r$ ở công thức lãi kép:** Lãi suất $6\%$/năm thì $r = 0{,}06$ (không phải $6$!), và phải đổi đơn vị kỳ hạn cho khớp.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Cho $a, b > 0$ thỏa mãn $\log_2 a = 3$ và $\log_2 b = 5$. Tính $P = \log_2\left(\frac{4a^2}{b}\right)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- $P = \log_2 4 + \log_2(a^2) - \log_2 b = 2 + 2\log_2 a - \log_2 b = 2 + 2\cdot 3 - 5 = 3$.
- **Đáp số:** `3`

</details>

**Bài 1.2 (Lãi kép thực tế):** Một người gửi tiết kiệm $100$ triệu đồng với lãi suất $6\%$/năm theo hình thức lãi kép hằng năm. Hỏi sau ít nhất bao nhiêu năm người đó thu được tổng số tiền (cả gốc và lãi) vượt quá $150$ triệu đồng?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Giải bất phương trình $100(1 + 0{,}06)^n > 150 \Leftrightarrow 1{,}06^n > 1{,}5 \Leftrightarrow n > \log_{1{,}06}(1{,}5) \approx 6{,}958$.
- Vì $n$ nguyên dương nên sau ít nhất $7$ năm.
- **Đáp số:** `7`

</details>

---

## 🔹 Kỹ năng 02: Phương trình & Bất phương trình Mũ – Lôgarit (Bài 21)

### 1. Quy trình giải chuẩn 3 bước
- **Bước 1 (Đặt ĐKXĐ):** Với mọi $\log_a u(x)$, bắt buộc đặt $u(x) > 0$.
- **Bước 2 (Đưa về cùng cơ số hoặc đặt ẩn phụ):**
  + $\log_a u(x) = b \Leftrightarrow u(x) = a^b$.
  + Với bất phương trình $\log_a u(x) \ge \log_a v(x)$ (hoặc $a^{u(x)} \ge a^{v(x)}$): nếu **$a > 1$ giữ nguyên chiều**; nếu **$0 < a < 1$ phải ĐỔI CHIỀU**.
- **Bước 3 (Kết hợp ĐKXĐ):** Đối chiếu nghiệm với bước 1 để loại nghiệm ngoại lai.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên đặt điều kiện $u(x) > 0$ trước khi gộp $\log_a u + \log_a v = \log_a(uv)$:** Dẫn tới nhận luôn nghiệm âm làm hàm lôgarit vô nghĩa!
2. **Quên đổi chiều bất phương trình khi cơ số $0 < a < 1$** (ví dụ $0{,}5$; $\dfrac{1}{3}$; $\dfrac{2}{5}$).
3. **Đặt $t = a^x$ quên điều kiện $t > 0$** (nên lấy cả nghiệm $t \le 0$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy ĐKXĐ lôgarit):** Tính tổng tất cả các nghiệm của phương trình $\log_2(x - 1) + \log_2(x + 1) = 3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- ĐKXĐ: $\begin{cases} x - 1 > 0 \\ x + 1 > 0 \end{cases} \Leftrightarrow x > 1$.
- Phương trình $\Leftrightarrow \log_2\left[(x-1)(x+1)\right] = 3 \Leftrightarrow x^2 - 1 = 2^3 = 8 \Leftrightarrow x^2 = 9 \Leftrightarrow x = 3$ (nhận) hoặc $x = -3$ (**loại** vì không thỏa $x > 1$).
- Tổng các nghiệm chỉ có $3$.
- **Đáp số:** `3` *(Bẫy: quên ĐKXĐ sẽ cộng $3 + (-3) = 0$).*

</details>

**Bài 2.2 (Bẫy đổi chiều cơ số $< 1$):** Có bao nhiêu nghiệm nguyên dương của bất phương trình $\log_{0{,}5}(x - 2) \ge -2$?

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- ĐKXĐ: $x - 2 > 0 \Leftrightarrow x > 2$.
- Vì cơ số $0 < 0{,}5 < 1$ nên đổi chiều: $x - 2 \le (0{,}5)^{-2} = 4 \Leftrightarrow x \le 6$.
- Kết hợp điều kiện: $2 < x \le 6 \Rightarrow x \in \{3; 4; 5; 6\}$.
- **Đáp số:** `4` *(Bẫy: quên đổi chiều hoặc quên $x > 2$).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VI
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương VI (Mũ và Lôgarit).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi đã đặt ĐKXĐ > 0 trước khi gộp log chưa, có đổi chiều bất phương trình khi cơ số nằm trong (0;1) không, và có đặt t > 0 khi đặt ẩn phụ mũ không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
