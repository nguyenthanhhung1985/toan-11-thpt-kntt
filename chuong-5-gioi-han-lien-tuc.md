# 📙 Chương V: Giới hạn. Hàm số liên tục (Toán 11)

> **Cách tự ôn:** Nhớ quy tắc chia cho bậc cao nhất của $n$ (hoặc $x$), kiểm tra dấu âm khi đưa $x$ ra khỏi $\sqrt{x^2}$ lúc $x \to -\infty$, và luôn xét giới hạn trái – phải tại điểm chia nhánh.

---

## 🔹 Kỹ năng 01: Giới hạn dãy số & Tổng CSN lùi vô hạn (Bài 15)

### 1. Quy trình & Công thức cốt lõi
- **Giới hạn phân thức bậc đa thức:** Chia cả tử và mẫu cho $n^k$ với $k$ là số mũ lớn nhất ở mẫu.
- **Giới hạn có chứa căn ($\infty - \infty$):** Nhân lượng liên hợp $(\sqrt{A} - B) = \frac{A - B^2}{\sqrt{A} + B}$ trước khi chia cho $n$.
- **Tổng cấp số nhân lùi vô hạn** ($|q| < 1$): $S = u_1 + u_1q + u_1q^2 + \dots = \frac{u_1}{1 - q}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy $\sqrt{n^2 + 4n} - n \to n - n = 0$:** Sai! Phải nhân lượng liên hợp vì còn phần $+4n$ trong căn.
2. **Sai dấu trong $1 - q$ khi $q < 0$:** Ví dụ $q = -\frac{1}{3}$ thì $1 - q = 1 - \left(-\frac{1}{3}\right) = \frac{4}{3}$.
3. **Dùng công thức $\frac{u_1}{1 - q}$ khi $|q| \ge 1$** (không tồn tại tổng hữu hạn!).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Nhân liên hợp dãy số):** Tính giới hạn $L = \lim \left(\sqrt{n^2 + 4n} - n\right)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Nhân liên hợp: $L = \lim \frac{(n^2 + 4n) - n^2}{\sqrt{n^2 + 4n} + n} = \lim \frac{4n}{\sqrt{n^2 + 4n} + n}$.
- Chia tử và mẫu cho $n$: $L = \lim \frac{4}{\sqrt{1 + \frac{4}{n}} + 1} = \frac{4}{1 + 1} = 2$.
- **Đáp số:** `2`

</details>

**Bài 1.2 (Cấp số nhân lùi vô hạn):** Tính tổng $S = 6 - 2 + \frac{2}{3} - \frac{2}{9} + \dots$

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Đây là cấp số nhân lùi vô hạn có $u_1 = 6$, công bội $q = -\frac{1}{3}$ ($|q| < 1$).
- $S = \frac{u_1}{1 - q} = \frac{6}{1 - \left(-\frac{1}{3}\right)} = \frac{6}{4/3} = \frac{9}{2} = 4{,}5$.
- **Đáp số:** `4,5`

</details>

---

## 🔹 Kỹ năng 02: Giới hạn hàm số & Hàm số liên tục (Bài 16 & 17)

### 1. Quy trình & Công thức cốt lõi
- **Dạng $\frac{0}{0}$ khi $x \to x_0$:** Phân tích nhân tử $(x - x_0)$ (hoặc nhân liên hợp) để rút gọn trước khi thay $x_0$.
- **Giới hạn vô cực ($x \to \pm\infty$):** Nhớ $\sqrt{x^2} = |x|$; nếu $x \to +\infty$ thì $|x| = x$, nếu $x \to -\infty$ thì $|x| = -x$.
- **Điều kiện liên tục tại $x_0$:** $\lim_{x \to x_0^+} f(x) = \lim_{x \to x_0^-} f(x) = f(x_0)$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên dấu trừ khi $x \to -\infty$:** Đưa $x^2$ ra khỏi căn thức mà vẫn viết bằng $x$ thay vì $-x$.
2. **Thay thẳng $x_0$ vào biểu thức nhánh $\ne x_0$** mà quên tính giới hạn rút gọn dạng $\frac{0}{0}$.
3. **Xét liên tục tại điểm chia nhánh `<` và `>=` nhưng chỉ tính một phía** (bỏ quên $\lim^-$ hoặc $\lim^+$).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Bẫy $x \to -\infty$):** Tính giới hạn $L = \lim_{x \to -\infty} \frac{\sqrt{4x^2 + 3x} + x}{x - 2}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Vì $x \to -\infty$ ($x < 0$) nên $\sqrt{4x^2 + 3x} = |x|\sqrt{4 + \frac{3}{x}} = -x\sqrt{4 + \frac{3}{x}}$.
- Chia tử và mẫu cho $x$: $L = \lim_{x \to -\infty} \frac{-\sqrt{4 + \frac{3}{x}} + 1}{1 - \frac{2}{x}} = \frac{-2 + 1}{1} = -1$.
- **Đáp số:** `-1` *(Bẫy: quên dấu âm khi $x \to -\infty$ sẽ ra sai thành `3`).*

</details>

**Bài 2.2 (Liên tục tại điểm):** Tìm giá trị tham số $m$ để hàm số $f(x) = \begin{cases} \frac{x^2 - 9}{x - 3} & \text{khi } x \ne 3 \\ 2m - 2 & \text{khi } x = 3 \end{cases}$ liên tục tại $x_0 = 3$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Tính giới hạn: $\lim_{x \to 3} f(x) = \lim_{x \to 3} \frac{(x-3)(x+3)}{x - 3} = \lim_{x \to 3}(x + 3) = 6$.
- Hàm số liên tục tại $x_0 = 3 \Leftrightarrow \lim_{x \to 3} f(x) = f(3) \Leftrightarrow 2m - 2 = 6 \Leftrightarrow m = 4$.
- **Đáp số:** `4`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương V
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương V (Giới hạn & Hàm số liên tục).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi bài nháp, chỉ kiểm tra xem tôi có quên nhân liên hợp, quên đổi dấu |x| = -x khi x -> -vô cực, hay quên xét đủ giới hạn trái-phải không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
