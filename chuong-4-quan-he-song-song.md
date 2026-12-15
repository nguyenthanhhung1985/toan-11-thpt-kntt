# 📙 Chương IV: Quan hệ song song trong không gian (Toán 11)

> **Cách tự ôn:** Luôn tự vẽ hình chóp/tứ diện ra giấy (phân biệt nét đứt – nét liền), chỉ cho hai đường thẳng cắt nhau khi chúng **cùng nằm trong một mặt phẳng**, và nhớ **tỉ số diện tích bằng bình phương tỉ số cạnh ($k^2$)**. Tự nháp trước khi bấm mở **Gợi ý & Đáp số**.

---

## 🔹 Kỹ năng 01: Giao tuyến, Giao điểm & Thiết diện (Bài 10 & 11)

### 1. Quy trình tìm Giao điểm $d \cap (P)$ & Thiết diện song song
- **Tìm giao điểm của đường $d$ và mặt phẳng $(P)$:**
  1. Chọn một mặt phẳng phụ $(Q)$ chứa $d$.
  2. Tìm giao tuyến $\Delta = (P) \cap (Q)$.
  3. Trong mặt phẳng $(Q)$, giao điểm $I = d \cap \Delta$ chính là giao điểm $d \cap (P)$ cần tìm.
- **Tìm giao tuyến bằng quan hệ song song:** Nếu $(P)$ và $(Q)$ có 1 điểm chung $S$ và lần lượt chứa hai đường thẳng song song $a \subset (P),\; b \subset (Q)$ thì giao tuyến đi qua $S$ và song song với $a, b$.
- **Xác định thiết diện của hình chóp cắt bởi $(\alpha)$:** Kéo dài các đoạn giao tuyến để tìm các giao điểm mới với tất cả các mặt của hình chóp đến khi khép kín thành đa giác.

### 2. Ba "cái bẫy" hay mất điểm
1. **Cho hai đường thẳng chéo nhau cắt nhau vì "nhìn trên hình thấy cắt nhau":** Phải chứng minh cả hai đường **cùng nằm trong một mặt phẳng** trước khi viết $A = d_1 \cap d_2$.
2. **Nhầm tỉ số diện tích của thiết diện đồng dạng với tỉ số cạnh:** Thiết diện song song đáy có tỉ số cạnh là $k$ thì tỉ số diện tích là $k^2$!
3. **Quên hai cạnh đối của tứ diện đều vuông góc với nhau:** Trong tứ diện đều $ABCD$, ta luôn có $AB \perp CD$, $AC \perp BD$, $AD \perp BC$ $\rightarrow$ thiết diện song song với hai cạnh đối là **hình vuông**!

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Tìm giao điểm & Tỉ số đoạn thẳng):** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành tâm $O$. Gọi $M$ là trung điểm của cạnh $SB$, $N$ là điểm thuộc cạnh $SC$ sao cho $SN = \frac{1}{3}SC$. Mặt phẳng $(AMN)$ cắt cạnh $SD$ tại điểm $P$. Tính tỉ số $\frac{SP}{SD}$ (viết kết quả dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Trong mặt phẳng $(SAC)$, gọi $I = AN \cap SO$ ($SO$ là giao tuyến của $(SAC)$ và $(SBD)$).
- Vì $O$ là trung điểm $AC$ và $\frac{NC}{NS} = 2$: xét $\triangle SOC$ bị cát tuyến $A-I-N$ cắt (hoặc kẻ đường phụ $OE \parallel AN$ với $E \in SC \Rightarrow E$ là trung điểm $NC \Rightarrow SE = 2SN \Rightarrow I$ là **trung điểm của $SO$**).
- Trong mặt phẳng $(SBD)$, $MI$ nằm trong $(AMN)$ và cắt $SD$ tại $P$. Vì $M$ là trung điểm $SB$ và $I$ là trung điểm $SO$ nên $MI$ là đường trung bình của $\triangle SBO \Rightarrow MI \parallel BD \Rightarrow MP \parallel BD$.
- Do đó $P$ là trung điểm của $SD \Rightarrow \frac{SP}{SD} = \frac{1}{2} = 0{,}5$.
- **Đáp số:** `0,5`

</details>

**Bài 1.2 (Diện tích thiết diện song song trong tứ diện đều):** Cho tứ diện đều $ABCD$ có cạnh bằng $6$. Gọi $M$ là trung điểm của $AB$. Mặt phẳng $(P)$ đi qua $M$ và song song với cả hai đường thẳng $AC$ và $BD$, cắt các cạnh $BC, CD, DA$ lần lượt tại $N, P, Q$. Tính diện tích tứ giác $MNPQ$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $(P) \parallel AC$ nên $MN \parallel AC$ ($N$ là trung điểm $BC$) và $PQ \parallel AC$ ($P$ là trung điểm $CD$, $Q$ là trung điểm $AD$).
- Tứ giác $MNPQ$ có các cạnh là đường trung bình của các mặt tam giác nên $MN = PQ = \frac{1}{2}AC = 3$ và $MQ = NP = \frac{1}{2}BD = 3$.
- Hơn nữa vì $ABCD$ là tứ diện đều nên $AC \perp BD \Rightarrow MN \perp NP$. Vậy $MNPQ$ là hình vuông cạnh $3$.
- Diện tích thiết diện: $S_{MNPQ} = 3^2 = 9$.
- **Đáp số:** `9`

</details>

---

## 🔹 Kỹ năng 02: Đường – Mặt song song, Định lí Thalès & Phép chiếu song song (Bài 12, 13, 14)

### 1. Kiến thức & Định lí cốt lõi
- **Đường thẳng song song mặt phẳng ($d \parallel (\alpha)$):** $d \not\subset (\alpha)$ và $d \parallel d' \subset (\alpha)$.
- **Hai mặt phẳng song song ($(\alpha) \parallel (\beta)$):** $(\alpha)$ chứa hai đường thẳng cắt nhau $a, b$ cùng song song với $(\beta)$.
- **Định lí Thalès trong không gian:** Ba mặt phẳng đôi một song song $(P) \parallel (Q) \parallel (R)$ chắn trên hai cát tuyến bất kỳ $d_1, d_2$ những đoạn thẳng tương ứng tỉ lệ:
  $$\frac{AB}{A'B'} = \frac{BC}{B'C'} = \frac{AC}{A'C'}$$
- **Phép chiếu song song:** Giữ nguyên tỉ số độ dài của các đoạn thẳng nằm trên cùng một đường thẳng hoặc trên các đường thẳng song song (biến trung điểm thành trung điểm, trọng tâm thành trọng tâm).

### 2. Ba "cái bẫy" hay mất điểm
1. **Nhầm tỉ số $\frac{BC}{AB}$ với $\frac{BC}{AC}$ trong Định lí Thalès:** Cho $AB = 4, BC = 6$ và tổng $A'C' = 15$, học sinh lại lấy $\frac{6}{4}\cdot 15$ (quên rằng mẫu số ứng với $A'C'$ phải là $AC = 4 + 6 = 10$!).
2. **Diện tích thiết diện song song đáy nhân nhầm $k$ thay vì $k^2$:** Mặt phẳng $(\alpha) \parallel (ABCD)$ cắt $SA$ tại $M$ với $\frac{SM}{SA} = k$ thì $\frac{S_{\text{thiết diện}}}{S_{\text{đáy}}} = k^2$.
3. **Ngộ nhận phép chiếu song song bảo toàn góc vuông hoặc độ dài:** Phép chiếu song song **không** bảo toàn góc vuông hay độ dài đoạn thẳng (chỉ bảo toàn tính song song, thẳng hàng và tỉ số hai đoạn thẳng cùng phương).

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Định lí Thalès trong không gian):** Ba mặt phẳng đôi một song song $(P) \parallel (Q) \parallel (R)$. Hai đường thẳng $d_1$ và $d_2$ lần lượt cắt ba mặt phẳng đó tại $A, B, C$ và $A', B', C'$ theo đúng thứ tự. Biết $AB = 4$, $BC = 6$ và $A'C' = 15$. Tính độ dài đoạn thẳng $B'C'$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Theo thứ tự các điểm, $B$ nằm giữa $A$ và $C$ nên $AC = AB + BC = 4 + 6 = 10$.
- Áp dụng định lí Thalès trong không gian:
  $$\frac{B'C'}{A'C'} = \frac{BC}{AC} \Rightarrow \frac{B'C'}{15} = \frac{6}{10} \Rightarrow B'C' = 9$$
- **Đáp số:** `9` *(Bẫy: chia nhầm cho $AB = 4$ thay vì $AC = 10$).*

</details>

**Bài 2.2 (Tỉ số diện tích thiết diện song song):** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $6$. Mặt phẳng $(\alpha)$ song song với đáy $(ABCD)$ cắt cạnh $SA$ tại điểm $M$ sao cho $SM = \frac{1}{3}SA$. Tính diện tích thiết diện của hình chóp $S.ABCD$ cắt bởi mặt phẳng $(\alpha)$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Vì $(\alpha) \parallel (ABCD)$ nên thiết diện là hình vuông $MNPQ$ đồng dạng với hình vuông $ABCD$ theo tỉ số $k = \frac{SM}{SA} = \frac{1}{3}$.
- Cạnh hình vuông thiết diện là $MN = \frac{1}{3}AB = \frac{1}{3}\cdot 6 = 2 \Rightarrow S_{MNPQ} = 2^2 = 4$ (hoặc $S_{MNPQ} = k^2 \cdot S_{ABCD} = \frac{1}{9}\cdot 36 = 4$).
- **Đáp số:** `4` *(Bẫy: lấy $36 \cdot \frac{1}{3}$ sẽ ra sai thành `12`).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho cả Chương IV (Copy dán vào ChatGPT / Gemini)
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương IV (Quan hệ song song trong không gian, Thiết diện và Định lí Thalès).
QUY TẮC BẮT BUỘC:
1. Khi tôi gửi đề và hướng dựng hình của tôi, TUYỆT ĐỐI KHÔNG giải trọn vẹn hộ tôi.
2. Kiểm tra giúp tôi: hai đường tôi cho cắt nhau có thực sự đồng phẳng không, tỉ số Thalès tôi có cộng đủ đoạn AC = AB + BC chưa, và tỉ số diện tích thiết diện tôi có bình phương k^2 chưa. Chỉ ra lỗi sai đầu tiên và gợi ý ngắn 1 bước.
3. Khi tôi tính đúng, hãy ra thêm 1 bài thiết diện mới để tôi tự luyện lại.
```
