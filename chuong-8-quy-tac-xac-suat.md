# 📙 Chương VIII: Các quy tắc tính xác suất (Toán 11)

> **Cách tự ôn:** Phân biệt dứt khoát **Xung khắc** ($A \cap B = \emptyset$) với **Độc lập** ($P(AB) = P(A)\cdot P(B)$), và luôn nghĩ ngay đến **biến cố đối** khi gặp từ khóa *"ít nhất một"*.

---

## 🔹 Kỹ năng 01: Biến cố hợp & Công thức cộng xác suất (Bài 28 & 29)

### 1. Công thức chuẩn
- **Công thức cộng tổng quát:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$.
- **Nếu $A$ và $B$ xung khắc** (không thể cùng xảy ra, tức $A \cap B = \emptyset$): $P(A \cup B) = P(A) + P(B)$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên trừ $P(A \cap B)$ khi hai biến cố không xung khắc:** Ra xác suất lớn hơn $1$ mà không nhận ra mình sai!
2. **Nhầm $A \cup B$ ("ít nhất một") với $A \cap B$ ("cả hai cùng xảy ra").**
3. **Ngộ nhận "hai biến cố độc lập thì xung khắc":** Hai biến cố có xác suất khác $0$ mà độc lập thì **không bao giờ** xung khắc (vì $P(AB) = P(A)P(B) > 0$).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1:** Một lớp học có $40$ học sinh, trong đó có $25$ em giỏi Toán, $18$ em giỏi Tiếng Anh và $10$ em giỏi cả hai môn. Chọn ngẫu nhiên $1$ học sinh. Tính xác suất để học sinh đó giỏi ít nhất một trong hai môn Toán hoặc Tiếng Anh (viết dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Gọi $A$: "HS giỏi Toán" ($P(A) = \dfrac{25}{40}$), $B$: "HS giỏi Tiếng Anh" ($P(B) = \dfrac{18}{40}$), $A \cap B$: "Giỏi cả hai" ($P(A \cap B) = \frac{10}{40}$).
- $P(A \cup B) = \dfrac{25}{40} + \dfrac{18}{40} - \dfrac{10}{40} = \dfrac{33}{40} = 0{,}825$.
- **Đáp số:** `0,825`

</details>

**Bài 1.2:** Cho hai biến cố $A$ và $B$ có $P(A) = 0{,}5$, $P(B) = 0{,}4$ và $P(A \cup B) = 0{,}7$. Tính $P(A \cap B)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Từ $P(A \cup B) = P(A) + P(B) - P(A \cap B) \Rightarrow P(A \cap B) = 0{,}5 + 0{,}4 - 0{,}7 = 0{,}2$.
- **Đáp số:** `0,2`

</details>

---

## 🔹 Kỹ năng 02: Biến cố độc lập & Công thức nhân (Bài 30)

### 1. Công thức chuẩn cho hai biến cố độc lập $A, B$
- $P(A \cap B) = P(A) \cdot P(B)$; $\quad P(\overline{A} \cap \overline{B}) = (1 - P(A))(1 - P(B))$.
- **Bài toán "Đúng một người thành công":** $P = P(A)\cdot P(\overline{B}) + P(\overline{A})\cdot P(B)$.
- **Bài toán "Ít nhất một thành công":** Dùng biến cố đối: $P = 1 - P(\overline{A})\cdot P(\overline{B})$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Thiếu 1 trường hợp ở câu hỏi "đúng một người":** Chỉ tính $P(A)P(\overline{B})$ mà quên cộng thêm $P(\overline{A})P(B)$.
2. **Tính "ít nhất một" bằng cách cộng thẳng $P(A) + P(B)$:** Quên trừ phần giao $P(AB)$.
3. **Không chuyển về biến cố đối** khi có $3$–$4$ người cùng thực hiện độc lập, làm bài toán bị rối và sót trường hợp.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 ("Đúng một người"):** Hai xạ thủ độc lập cùng bắn vào bia. Xác suất bắn trúng bia của người thứ nhất là $0{,}7$ và của người thứ hai là $0{,}8$. Tính xác suất để có **đúng một người** bắn trúng bia.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Có 2 trường hợp xung khắc:
  + Người 1 trúng, người 2 trượt: $0{,}7 \cdot (1 - 0{,}8) = 0{,}7 \cdot 0{,}2 = 0{,}14$.
  + Người 1 trượt, người 2 trúng: $(1 - 0{,}7) \cdot 0{,}8 = 0{,}3 \cdot 0{,}8 = 0{,}24$.
- Tổng xác suất: $0{,}14 + 0{,}24 = 0{,}38$.
- **Đáp số:** `0,38`

</details>

**Bài 2.2 ("Ít nhất một"):** Hai bệnh nhân cùng được điều trị độc lập bằng một loại thuốc mới. Xác suất khỏi bệnh của bệnh nhân A là $0{,}8$, của bệnh nhân B là $0{,}75$. Tính xác suất để có **ít nhất một** trong hai bệnh nhân khỏi bệnh.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Xác suất để cả hai bệnh nhân đều **không** khỏi bệnh là: $(1 - 0{,}8)\cdot(1 - 0{,}75) = 0{,}2 \cdot 0{,}25 = 0{,}05$.
- Dùng biến cố đối: $P(\text{ít nhất 1 khỏi}) = 1 - 0{,}05 = 0{,}95$.
- **Đáp số:** `0,95`

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VIII
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương VIII (Các quy tắc tính xác suất).
QUY TẮC: Không giải ra đáp số hộ tôi. Kiểm tra giúp tôi: tôi có nhầm xung khắc với độc lập không, có quên trừ P(AB) trong công thức cộng không, và với bài "đúng 1 người" hay "ít nhất 1" tôi có chia đủ trường hợp hoặc dùng biến cố đối đúng chưa. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
