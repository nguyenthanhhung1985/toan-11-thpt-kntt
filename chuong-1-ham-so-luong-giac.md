# 📙 Chương I: Hàm số lượng giác & Phương trình lượng giác (Toán 11)

> **Cách tự ôn:** Cẩn thận dấu của $\sin\alpha, \cos\alpha$ theo từng góc phần tư, thống nhất dùng đơn vị **radian** ($\pi$) khi giải phương trình lượng giác, và kiểm tra kỹ đuôi $+ k\pi$ hay $+ k2\pi$. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Giá trị lượng giác & Công thức lượng giác (Bài 1 & 2)

### 1. Quy trình & Công thức cốt lõi
- **Xét dấu theo 4 góc phần tư trên đường tròn lượng giác:**
  + Góc phần tư I $\left(0; \frac{\pi}{2}\right)$: $\sin > 0, \cos > 0$.
  + Góc phần tư II $\left(\frac{\pi}{2}; \pi\right)$: $\sin > 0, \cos < 0$.
  + Góc phần tư III $\left(\pi; \frac{3\pi}{2}\right)$: $\sin < 0, \cos < 0$ (nên $\tan > 0$).
  + Góc phần tư IV $\left(\frac{3\pi}{2}; 2\pi\right)$: $\sin < 0, \cos > 0$.
- **Công thức cộng & nhân đôi hay dùng nhất:**
  + $\cos(a \pm b) = \cos a \cos b \mp \sin a \sin b$; $\quad\sin(a \pm b) = \sin a \cos b \pm \cos a \sin b$.
  + $\sin 2a = 2\sin a \cos a$; $\quad\cos 2a = \cos^2 a - \sin^2 a = 2\cos^2 a - 1 = 1 - 2\sin^2 a$.
- **Mẹo tính nhanh phân thức đồng bậc khi biết $\tan\alpha$:** Chia cả tử và mẫu cho $\cos\alpha$ (hoặc $\cos^2\alpha$ nếu bậc 2) để đưa hết về $\tan\alpha$, **không cần giải tìm góc $\alpha$**.

### 2. Ba "cái bẫy" hay mất điểm
1. **Lấy sai dấu khi khai căn $\sin\alpha = \pm\sqrt{1 - \cos^2\alpha}$:** Quên nhìn khoảng của góc $\alpha$ (ví dụ $\pi < \alpha < \frac{3\pi}{2}$) nên lấy luôn dấu `+`.
2. **Đổi ngược dấu công thức $\cos(a + b)$:** Viết thành $\cos a\cos b + \sin a\sin b$ (sai dấu giữa).
3. **Bẫy không biết xử lý khi chỉ cho $\tan\alpha$:** Cố bấm `arctan` ra góc lẻ rồi thế vào gây sai số làm tròn, thay vì chia tử mẫu cho $\cos\alpha$.

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Bẫy góc phần tư III):** Cho góc lượng giác $\alpha$ thỏa mãn $\pi < \alpha < \frac{3\pi}{2}$ và $\cos\alpha = -\frac{4}{5}$. Tính giá trị của $\sin 2\alpha$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Vì $\pi < \alpha < \frac{3\pi}{2}$ (góc phần tư III) nên $\sin\alpha < 0$.
- $\sin\alpha = -\sqrt{1 - \cos^2\alpha} = -\sqrt{1 - \frac{16}{25}} = -\frac{3}{5}$.
- Suy ra $\sin 2\alpha = 2\sin\alpha \cos\alpha = 2\cdot\left(-\frac{3}{5}\right)\cdot\left(-\frac{4}{5}\right) = \frac{24}{25} = 0{,}96$.
- **Đáp số:** `0,96` *(Bẫy: quên $\sin\alpha < 0$ sẽ ra sai thành `-0,96`).*

</details>

**Bài 1.2 (Chia tử mẫu cho $\cos\alpha$):** Biết $\tan\alpha = 2$. Tính giá trị biểu thức $P = \frac{2\sin\alpha - \cos\alpha}{\sin\alpha + 3\cos\alpha}$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $\tan\alpha$ xác định nên $\cos\alpha \ne 0$. Chia cả tử và mẫu của $P$ cho $\cos\alpha$:
  $$P = \frac{2\frac{\sin\alpha}{\cos\alpha} - 1}{\frac{\sin\alpha}{\cos\alpha} + 3} = \frac{2\tan\alpha - 1}{\tan\alpha + 3} = \frac{2\cdot 2 - 1}{2 + 3} = \frac{3}{5} = 0{,}6$$
- **Đáp số:** `0,6`

</details>

---

## 🔹 Kỹ năng 02: Hàm số lượng giác & Phương trình lượng giác (Bài 3 & 4)

### 1. Quy trình & Công thức nghiệm chuẩn
- **Tìm GTLN – GTNN của hàm số chứa $\sin u$ hoặc $\cos u$:** Xuất phát từ $-1 \le \sin u \le 1$ (hoặc $0 \le \sin^2 u \le 1$), nhân/cộng dần hai vế theo đúng chiều bất đẳng thức.
- **4 phương trình lượng giác cơ bản (với $|m| \le 1$ cho $\sin, \cos$):**
  + $\sin x = \sin\alpha \Leftrightarrow \left[\begin{array}{l} x = \alpha + k2\pi \\ x = \pi - \alpha + k2\pi \end{array}\right.$ $\qquad$ | $\qquad$ $\cos x = \cos\alpha \Leftrightarrow x = \pm\alpha + k2\pi$
  + $\tan x = \tan\alpha \Leftrightarrow x = \alpha + k\pi$ $\qquad$ | $\qquad$ $\cot x = \cot\alpha \Leftrightarrow x = \alpha + k\pi$ ($k \in \mathbb{Z}$)

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên chia đuôi $+ k2\pi$ cho hệ số trước $x$:** Từ $2x = \frac{\pi}{3} + k2\pi$ lại suy ra $x = \frac{\pi}{6} + k2\pi$ (đúng phải chia đôi thành $+ k\pi$), dẫn tới đếm thiếu một nửa số nghiệm trên đoạn!
2. **Viết lẫn lộn độ và radian trong cùng một công thức:** Viết $x = 30^\circ + k2\pi$ là **SAI** $\rightarrow$ đã dùng $k2\pi$ thì góc phải là $\frac{\pi}{6}$; đã dùng $30^\circ$ thì đuôi phải là $k360^\circ$.
3. **Quên điều kiện $|m| \le 1$ hoặc điều kiện mẫu số của $\tan x, \cot x$:** Giải ra họ nghiệm $\sin x = 2$ hoặc quên loại nghiệm làm $\cos x = 0$.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (GTLN – GTNN):** Gọi $M$ và $m$ lần lượt là giá trị lớn nhất và giá trị nhỏ nhất của hàm số $y = 3\sin\left(2x - \frac{\pi}{4}\right) + 5$. Tính $M + 2m$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Với mọi $x \in \mathbb{R}$, ta luôn có $-1 \le \sin\left(2x - \frac{\pi}{4}\right) \le 1$.
- Nhân $3$ rồi cộng $5$ vào các vế: $3(-1) + 5 \le y \le 3(1) + 5 \Leftrightarrow 2 \le y \le 8$.
- Suy ra $M = 8$ và $m = 2 \Rightarrow M + 2m = 8 + 2\cdot 2 = 12$.
- **Đáp số:** `12`

</details>

**Bài 2.2 (Đếm nghiệm trên đoạn — Bẫy chia đuôi $+ k2\pi$):** Tìm số nghiệm thuộc đoạn $[0; 2\pi]$ của phương trình $2\sin\left(2x - \frac{\pi}{6}\right) - 1 = 0$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Phương trình $\Leftrightarrow \sin\left(2x - \frac{\pi}{6}\right) = \frac{1}{2} = \sin\frac{\pi}{6}$, cho hai họ nghiệm:
  + $2x - \frac{\pi}{6} = \frac{\pi}{6} + k2\pi \Leftrightarrow x = \frac{\pi}{6} + k\pi$. Xét $0 \le \frac{\pi}{6} + k\pi \le 2\pi \Leftrightarrow -\frac{1}{6} \le k \le \frac{11}{6} \Rightarrow k \in \{0; 1\}$ ($2$ nghiệm).
  + $2x - \frac{\pi}{6} = \pi - \frac{\pi}{6} + k2\pi \Leftrightarrow 2x = \pi + k2\pi \Leftrightarrow x = \frac{\pi}{2} + k\pi$. Xét $0 \le \frac{\pi}{2} + k\pi \le 2\pi \Leftrightarrow -\frac{1}{2} \le k \le \frac{3}{2} \Rightarrow k \in \{0; 1\}$ ($2$ nghiệm).
- Vì $4$ nghiệm $\frac{\pi}{6}, \frac{7\pi}{6}, \frac{\pi}{2}, \frac{3\pi}{2}$ đôi một khác nhau nên có tất cả $4$ nghiệm.
- **Đáp số:** `4` *(Bẫy: quên chia $k2\pi$ cho $2$ sẽ chỉ đếm ra `2`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương I (Copy dán vào ChatGPT / Gemini)
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương I (Hàm số lượng giác & Phương trình lượng giác).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và phần bài nháp, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: tôi có xét đúng dấu theo góc phần tư không, có chia cả đuôi k2pi cho hệ số của x không, hay có trộn lẫn độ với radian không. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài đổi số liệu để tôi tự luyện lại.
```
