# 📙 Chương IX: Đạo hàm (Toán 11)

> **Cách tự ôn:** Chú ý Toán 11 KNTT gồm cả **đạo hàm hàm mũ ($a^x, e^x$) và lôgarit ($\log_a x, \ln x$)**. Luôn nhớ nhân thêm **$u'$** khi gặp hàm hợp!

---

## 🔹 Kỹ năng 01: Quy tắc đạo hàm & Hàm hợp (Bài 31 & 32)

### 1. Bảng đạo hàm hàm hợp bắt buộc thuộc ($u = u(x)$)
- $(u^n)' = n u^{n-1} u'$; $\quad (\sqrt{u})' = \dfrac{u'}{2\sqrt{u}}$; $\quad (\dfrac{1}{u})' = -\dfrac{u'}{u^2}$.
- $(\sin u)' = u'\cos u$; $\quad (\cos u)' = -u'\sin u$; $\quad (\tan u)' = \dfrac{u'}{\cos^2 u}$.
- $(e^u)' = u'e^u$; $\quad (a^u)' = u' a^u \ln a$; $\quad (\ln u)' = \dfrac{u'}{u}$; $\quad (\log_a u)' = \dfrac{u'}{u \ln a}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên nhân thêm $u'$ ở đạo hàm hàm hợp:** Viết $(e^{2x})' = e^{2x}$ (thiếu nhân $2$) hoặc $(\cos 2x)' = -\sin 2x$ (thiếu nhân $2$).
2. **Nhầm đạo hàm $(a^x)' = a^x \ln a$ với lũy thừa $x a^{x-1}$:** Trong $2^{3x}$, biến $x$ nằm trên số mũ nên phải dùng công thức hàm mũ, **không** hạ mũ xuống!
3. **Sai dấu đạo hàm $(\cos u)' = -u'\sin u$** (quên dấu trừ!).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Cho hàm số $f(x) = \ln(x^2 + 1) + e^{2x}$. Tính $f'(0)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Tính đạo hàm: $f'(x) = \dfrac{(x^2 + 1)'}{x^2 + 1} + (2x)'e^{2x} = \dfrac{2x}{x^2 + 1} + 2e^{2x}$.
- Thay $x = 0$: $f'(0) = \dfrac{0}{1} + 2e^0 = 2$.
- **Đáp số:** `2` *(Bẫy: quên nhân $2$ ở $(e^{2x})'$ sẽ ra sai `1`).*

</details>

**Bài 1.2:** Cho hàm số $f(x) = 2^{3x} + \cos(2x)$. Tính $f'(0)$ (làm tròn kết quả đến hàng phần trăm).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Tính đạo hàm: $f'(x) = (3x)' \cdot 2^{3x} \ln 2 - (2x)' \sin(2x) = 3 \cdot 2^{3x}\ln 2 - 2\sin(2x)$.
- Thay $x = 0$: $f'(0) = 3 \cdot 2^0 \ln 2 - 2\sin 0 = 3\ln 2 \approx 2{,}0794...$
- Làm tròn đến hàng phần trăm: **Đáp số:** `2,08`

</details>

---

## 🔹 Kỹ năng 02: Tiếp tuyến & Đạo hàm cấp hai (Bài 32 & 33)

### 1. Công thức cốt lõi
- **Tiếp tuyến của đồ thị $y = f(x)$ tại tiếp điểm $M(x_0; y_0)$:**
  $$y = f'(x_0)(x - x_0) + y_0$$
- **Đạo hàm cấp hai & Ý nghĩa cơ học:** Từ phương trình quãng đường $s(t)$:
  + Vận tốc tức thời: $v(t) = s'(t)$.
  + Gia tốc tức thời: $a(t) = v'(t) = s''(t)$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Thay nhầm $y'(x_0)$ vào $y_0$ hoặc viết $y = f'(x)(x - x_0) + y_0$** (quên thay số $x_0$ vào hệ số góc $f'(x_0)$!).
2. **Lẫn lộn tiếp tuyến *tại điểm* $M(x_0; y_0)$ với tiếp tuyến đi qua điểm $A(x_A; y_A)$:** Nếu đi qua điểm $A$ chưa chắc thuộc đồ thị thì không được thay $x_A$ làm $x_0$.
3. **Đảo ngược vận tốc và gia tốc:** Quên rằng gia tốc là **đạo hàm cấp hai** của quãng đường ($s'(t)$), còn vận tốc là đạo hàm cấp một ($s'(t)$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Tiếp tuyến tại điểm):** Tiếp tuyến của đồ thị hàm số $y = x^3 - 3x + 2$ tại điểm có hoành độ $x_0 = 2$ có phương trình dạng $y = ax + b$. Tính tổng $a + b$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Tại $x_0 = 2 \Rightarrow y_0 = 2^3 - 3\cdot 2 + 2 = 4$.
- Đạo hàm $y' = 3x^2 - 3 \Rightarrow$ hệ số góc tiếp tuyến $a = y'(2) = 3\cdot 2^2 - 3 = 9$.
- Phương trình tiếp tuyến: $y = 9(x - 2) + 4 = 9x - 14 \Rightarrow a = 9, b = -14$.
- Tổng $a + b = 9 + (-14) = -5$.
- **Đáp số:** `-5`

</details>

**Bài 2.2 (Đạo hàm cấp hai — Cơ học):** Một vật chuyển động thẳng có phương trình $s(t) = t^3 - 6t^2 + 9t + 2$ ($s$ tính bằng mét, $t$ tính bằng giây). Tính vận tốc tức thời của vật tại thời điểm gia tốc của vật bằng $12\text{ m/s}^2$ (đơn vị: $\text{m/s}$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Vận tốc tức thời: $v(t) = s'(t) = 3t^2 - 12t + 9$.
- Gia tốc tức thời: $a(t) = v'(t) = 6t - 12$.
- Tại thời điểm $a(t) = 12 \Leftrightarrow 6t - 12 = 12 \Leftrightarrow t = 4\text{ (giây)}$.
- Thay $t = 4$ vào $v(t)$: $v(4) = 3\cdot 4^2 - 12\cdot 4 + 9 = 48 - 48 + 9 = 9\text{ (m/s)}$.
- **Đáp số:** `9`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương IX
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương IX (Đạo hàm, Tiếp tuyến và Đạo hàm cấp hai).
QUY TẮC: Không giải ra đáp số hộ tôi. Khi tôi gửi bài nháp, kiểm tra xem tôi có quên nhân u' ở hàm hợp không, có nhầm đạo hàm a^x với x^n không, hay thay nhầm t vào s(t) thay vì v(t). Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
