# 📙 Chương VII: Quan hệ vuông góc trong không gian (Toán 11)

> **Cách tự ôn:** Luôn tận dụng đường cao $SA \perp \text{đáy}$ để tìm giao tuyến vuông góc, nắm chắc cách dựng **góc nhị diện** $[P, d, Q]$ và phân biệt rõ công thức thể tích **chóp ($\dfrac{1}{3}$)**, **lăng trụ** và **chóp cụt đều**.

---

## 🔹 Kỹ năng 01: Góc nhị diện & Khoảng cách từ chân đường cao (Bài 22–26)

### 1. Quy trình chuẩn (Dựng góc nhị diện & Khoảng cách)
- **Xác định góc phẳng nhị diện $[P, d, Q]$:** Tại một điểm $H$ trên giao tuyến $d$, dựng hai tia $Hx \subset (P)$ và $Hy \subset (Q)$ **cùng vuông góc với $d$** $\Rightarrow$ số đo nhị diện bằng $\widehat{xHy} \in [0^\circ; 180^\circ]$.
- **Khoảng cách từ chân đường cao $A$ ($SA \perp \text{đáy}$) đến mặt bên $(SBC)$:**
  1. Từ $A$ kẻ $AK \perp BC$ ($K \in BC$).
  2. Nối $SK$, từ $A$ kẻ $AH \perp SK$ ($H \in SK$) $\Rightarrow d(A, (SBC)) = AH$.
  3. Tính nhanh theo hệ thức lượng tam giác vuông $SAK$: $\dfrac{1}{AH^2} = \dfrac{1}{SA^2} + \dfrac{1}{AK^2}$.

### 2. Ba "cái bẫy" hay mất điểm
1. **Dựng sai góc nhị diện:** Lấy bừa hai đường trong hai mặt phẳng mà không kiểm tra xem cả hai có **cùng vuông góc với giao tuyến tại cùng một điểm** hay không.
2. **Dựng nhầm chân đường vuông góc $AH \perp SB$ khi đáy chưa vuông tại $B$:** Phải kẻ vuông góc xuống cạnh đáy $BC$ trước rồi mới kẻ lên cạnh nối từ $S$.
3. **Tính sai khoảng cách khi điểm cần tính không phải chân đường cao $A$** (quên dùng tỉ lệ dời điểm qua giao điểm hoặc song song).

### 3. Bài tập tự luyện (Kỹ năng 01)
**Bài 1.1 (Góc nhị diện):** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình vuông cạnh $2$, $SA \perp (ABCD)$ và $SA = 2\sqrt{3}$. Tính số đo góc phẳng nhị diện $[S, BC, A]$ (đơn vị: độ).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.1</summary>

- Giao tuyến là $BC$. Ta có $AB \perp BC$ (hình vuông) và $SA \perp BC \Rightarrow BC \perp (SAB) \Rightarrow SB \perp BC$.
- Hai tia $BS \subset (SBC)$ và $BA \subset (ABCD)$ cùng vuông góc với giao tuyến $BC$ tại $B$, nên góc phẳng nhị diện $[S, BC, A]$ chính là $\widehat{SBA}$.
- Trong $\triangle SAB$ vuông tại $A$: $\tan\widehat{SBA} = \dfrac{SA}{AB} = \dfrac{2\sqrt{3}}{2} = \sqrt{3} \Rightarrow \widehat{SBA} = 60^\circ$.
- **Đáp số:** `60`

</details>

**Bài 1.2 (Khoảng cách từ chân đường cao):** Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $B$, $AB = 3$, $BC = 4$, $SA \perp (ABC)$ và $SA = 4$. Tính khoảng cách từ $A$ đến mặt phẳng $(SBC)$ (viết dưới dạng số thập phân).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 1.2</summary>

- Vì $AB \perp BC$ và $SA \perp BC \Rightarrow BC \perp (SAB)$. Kẻ $AH \perp SB$ ($H \in SB$) thì $AH \perp (SBC) \Rightarrow d(A, (SBC)) = AH$.
- Trong $\triangle SAB$ vuông tại $A$: $\dfrac{1}{AH^2} = \dfrac{1}{SA^2} + \dfrac{1}{AB^2} = \dfrac{1}{16} + \dfrac{1}{9} = \dfrac{25}{144} \Rightarrow AH = \dfrac{12}{5} = 2{,}4$.
- **Đáp số:** `2,4`

</details>

---

## 🔹 Kỹ năng 02: Thể tích Khối chóp, Lăng trụ & Chóp cụt đều (Bài 27)

### 1. Ba công thức Thể tích bắt buộc nhớ
- **Khối chóp:** $V_{\text{chóp}} = \dfrac{1}{3} S_{\text{đáy}} \cdot h$.
- **Khối lăng trụ:** $V_{\text{lăng trụ}} = S_{\text{đáy}} \cdot h$ (**không** có $\dfrac{1}{3}$).
- **Khối chóp cụt đều** (chiều cao $h$, hai đáy có diện tích $S_1, S_2$):
  $$V_{\text{chóp cụt}} = \dfrac{1}{3}h\left(S_1 + \sqrt{S_1 S_2} + S_2\right)$$

### 2. Ba "cái bẫy" hay mất điểm
1. **Quên hệ số $\frac{1}{3}$ ở khối chóp** (hoặc ngược lại tự thêm $\dfrac{1}{3}$ vào khối lăng trụ!).
2. **Quên số hạng $\sqrt{S_1 S_2}$ trong công thức chóp cụt đều** (tính nhầm thành $\dfrac{1}{2}h(S_1 + S_2)$).
3. **Nhầm diện tích tam giác đều cạnh $a$** ($S = \dfrac{a^2\sqrt{3}}{4}$) hoặc đường cao hình chóp đều.

### 3. Bài tập tự luyện (Kỹ năng 02)
**Bài 2.1 (Thể tích khối chóp):** Cho hình chóp $S.ABC$ có đáy $ABC$ là tam giác vuông tại $A$, $AB = 3$, $AC = 4$, cạnh bên $SA \perp (ABC)$ và góc giữa $SB$ với đáy $(ABC)$ bằng $45^\circ$. Tính thể tích khối chóp $S.ABC$.

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.1</summary>

- Vì $SA \perp (ABC)$ nên góc giữa $SB$ và đáy là $\widehat{SBA} = 45^\circ \Rightarrow SA = AB \cdot \tan 45^\circ = 3$.
- Diện tích đáy: $S_{\triangle ABC} = \dfrac{1}{2}\cdot 3\cdot 4 = 6$.
- Thể tích: $V = \dfrac{1}{3}S_{\triangle ABC}\cdot SA = \dfrac{1}{3}\cdot 6\cdot 3 = 6$.
- **Đáp số:** `6`

</details>

**Bài 2.2 (Thể tích khối chóp cụt đều):** Một bục trưng bày có dạng khối chóp cụt tứ giác đều với cạnh đáy lớn bằng $6\text{ dm}$, cạnh đáy nhỏ bằng $3\text{ dm}$ và chiều cao bằng $4\text{ dm}$. Tính thể tích của bục đó ($\text{dm}^3$).

<details>
<summary>👉 Bấm xem Gợi ý & Đáp số Bài 2.2</summary>

- Diện tích hai đáy hình vuông: $S_1 = 6^2 = 36\text{ (dm}^2)$, $S_2 = 3^2 = 9\text{ (dm}^2)$, chiều cao $h = 4\text{ dm}$.
- Áp dụng công thức chóp cụt đều:
  $$V = \dfrac{1}{3}\cdot 4 \cdot \left(36 + \sqrt{36\cdot 9} + 9\right) = \dfrac{4}{3}(36 + 18 + 9) = \dfrac{4}{3}\cdot 63 = 84$$
- **Đáp số:** `84` *(Bẫy: quên căn $\sqrt{S_1 S_2}$ sẽ tính sai).*

</details>

---

## 🤖 Hộp "Gia sư AI tự ôn" cho Chương VII
```text
Bạn là gia sư Toán 11 hỗ trợ tôi tự ôn Chương VII (Quan hệ vuông góc, Góc nhị diện, Khoảng cách & Thể tích).
QUY TẮC: Không giải trọn vẹn hộ tôi. Khi tôi gửi hướng dựng hình hoặc công thức tính, kiểm tra xem tôi có dựng đúng hai tia cùng vuông góc giao tuyến của nhị diện không, có kẻ đúng đường vuông góc trong khoảng cách chân đường cao không, và có dùng đúng 1/3 hay sqrt(S1*S2) trong thể tích không. Chỉ ra lỗi đầu tiên và gợi ý 1 bước.
```
