# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Bài A · Keeply. Số gốc lấy từ **Khối 1** của đề: giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · 10% người trả tiền dùng nặng nhất tốn 85.000đ/tháng · chi phí AI mỗi người dùng miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 4 của người trả tiền mới | ≥ 94,4% | 91,6–94,4% | < 91,6% | TỰ TÍNH: xem phép tính L1 | Người không dùng ở tuần 4 coi như huỷ ở kỳ gia hạn đầu, nên L1 phải giữ được đúng mức churn mà G1 cho phép; mức này chặt vì đó là điều kinh tế đơn vị đòi hỏi, không phải mức ngành. |
| L2 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có benchmark ngành cho đúng định nghĩa "biên bản đầu tiên từ cuộc họp thật ≥ 10 phút", và không suy được từ Khối 1, nên đo 2 cohort tuần rồi lấy làm mốc thay vì đoán một con số tròn. |
| O1 | Chuyển đổi miễn phí → trả tiền trong 35 ngày | ≥ 2,1% | 1,4–2,1% | < 1,4% | NGÀNH: RevenueCat State of Subscription Apps 2026, D35 download-to-paid của app freemium, trung vị 2,1% · kiểm tra 14/12/2026 + TỰ TÍNH: xem phép tính O1 | Xanh là trung vị ngành (mẫu số của mình là tài khoản đăng ký, nhỏ hơn lượt tải, nên đạt 2,1% còn dễ hơn ngành, không được lỏng hơn); đỏ là mức mà chi phí AI nuôi người dùng miễn phí kéo LTV/(CAC + chi phí miễn phí) xuống dưới 2. |
| O2 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ | 28.001–29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O2 | Trên 29.000đ thì lãi gộp dưới 70.000đ và hoàn vốn CAC 420.000đ vượt mục tiêu 6 tháng; xanh là đúng mức Khối 1, vì Keeply chỉ còn 1.000đ dư địa. |
| O3 | CAC mỗi người trả tiền mới | ≤ 420.000đ | 420.001–426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ, CAC trên 426.000đ là hoàn vốn quá 6 tháng; dải vàng hẹp vì Khối 1 đã sát mục tiêu (5,9 tháng). |
| O4 | Tỷ trọng người trả tiền dùng nặng | ≤ 10% | 10–11,6% | > 11,6% | TỰ TÍNH: xem phép tính O4 | Mỗi điểm % người dùng nặng tăng thêm kéo chi phí AI trung bình lên khoảng 633đ, nên quá 11,6% là O2 vượt 29.000đ; 10% là cơ cấu của Khối 1, không phải số tròn đoán. |
| G1 | Tỷ lệ rời bỏ tháng của người trả tiền | ≤ 5,6% | 5,6–8,4% | > 8,4% | TỰ TÍNH: xem phép tính G1 | Churn ≤ 5,6% là điều kiện để LTV/CAC ≥ 3; trên 8,4% thì LTV/CAC < 2, tức mỗi đồng quảng cáo thu về dưới 2 đồng lãi gộp, chưa trừ lương và chi phí người dùng miễn phí. |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | 6–8,9 tháng | > 8,9 tháng | TỰ TÍNH: xem phép tính G2 | Xanh là mục tiêu công ty ở Khối 1; đỏ khi hoàn vốn chiếm quá nửa tuổi đời trung bình của khách (17,8 tháng ở mức churn xanh), tức LTV/CAC < 2, khớp mức đỏ của G1. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài A. Tôi tự bấm lại mọi phép tính bên dưới.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- LTV cần để LTV/CAC ≥ 3 = 3 × 420.000 = 1.260.000đ
- LTV ≈ lãi gộp ÷ churn tháng → churn tối đa = 71.000 ÷ 1.260.000 ≈ 0,0563 = 5,6% → **Xanh ≤ 5,6%**
- Mức đỏ LTV/CAC = 2 → LTV = 2 × 420.000 = 840.000đ → churn = 71.000 ÷ 840.000 ≈ 0,0845 → **Đỏ > 8,4%** (làm tròn xuống cho chặt)
- Giả định: tính LTV trên lãi gộp (đã trừ chi phí AI), không trên doanh thu 99.000đ.

### L1

- Giả định: người trả tiền mới không tạo biên bản nào ở ngày 22–28 sẽ huỷ ở kỳ gia hạn đầu (ngày 30); người còn dùng thì gia hạn.
- Khi đó tỷ lệ huỷ kỳ đầu ≈ 1 − L1 → muốn churn ≤ 5,63% thì L1 ≥ 1 − 0,0563 = 0,9437 → **Xanh ≥ 94,4%**
- Muốn churn không vượt mức đỏ 8,45% thì L1 ≥ 1 − 0,0845 = 0,9155 → **Đỏ < 91,6%**
- Giả định này sẽ kiểm sau 2 cohort: so L1 của cohort với tỷ lệ huỷ thật ở kỳ gia hạn đầu của chính cohort đó. Lệch nhiều thì sửa hệ số, không sửa màu đã tô.

### O1

- Chi phí AI một tài khoản miễn phí trong cửa sổ 35 ngày ≈ 2.500 × 35 ÷ 30 ≈ 2.917đ
- Chi phí AI miễn phí cho mỗi người trả tiền mới = 2.917 ÷ tỷ lệ chuyển đổi c
- Ở mức churn xanh, LTV = 1.260.000đ. Giữ LTV ÷ (CAC + chi phí miễn phí) ≥ 2 → CAC + chi phí miễn phí ≤ 1.260.000 ÷ 2 = 630.000đ
- Chi phí miễn phí tối đa = 630.000 − 420.000 = 210.000đ → c ≥ 2.917 ÷ 210.000 ≈ 0,0139 → **Đỏ < 1,4%**
- Kiểm tra ở mức xanh 2,1%: chi phí miễn phí = 2.917 ÷ 0,021 ≈ 138.900đ, tức thêm khoảng 33% vào CAC 420.000đ. Đây là chi phí mà CAC "quảng cáo" của Khối 1 không thấy.
- Giả định: tài khoản miễn phí không chuyển đổi chỉ tốn tiền trong 35 ngày đầu; nếu họ dùng tiếp thì chi phí thật còn cao hơn, nên mức đỏ này đang lỏng chứ không chặt.

### O2

- Hoàn vốn ≤ 6 tháng → lãi gộp tối thiểu = 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → **Đỏ > 29.000đ**
- Mức Khối 1: hoàn vốn = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → **Xanh ≤ 28.000đ**, dải vàng chỉ rộng 1.000đ.
- Giả định: CAC giữ nguyên 420.000đ khi tính O2 (O3 giữ chi phí AI nguyên khi tính, xem dưới).

### O3

- Lãi gộp ở Khối 1 = 99.000 − 28.000 = 71.000đ
- CAC tối đa để hoàn vốn ≤ 6 tháng = 6 × 71.000 = 426.000đ → **Đỏ > 426.000đ**
- **Xanh ≤ 420.000đ** = mức Khối 1.

### O4

- Chi phí AI trung bình của 90% người không dùng nặng = (28.000 − 10% × 85.000) ÷ 90% = (28.000 − 8.500) ÷ 0,9 ≈ 21.667đ
- Khi tỷ trọng người dùng nặng là x: chi phí trung bình = 21.667 + x × (85.000 − 21.667) = 21.667 + 63.333 × x
- Kiểm tra x = 10%: 21.667 + 6.333 = 28.000đ, khớp Khối 1 → **Xanh ≤ 10%**
- Chặn trên theo O2: 21.667 + 63.333 × x ≤ 29.000 → x ≤ 7.333 ÷ 63.333 ≈ 0,1158 → **Đỏ > 11,6%**
- Ngưỡng tuần cho "dùng nặng" = 85.000 × 7 ÷ 30 ≈ 19.833đ chi phí AI trong tuần.

### G2

- Tuổi đời trung bình khi churn ở mức xanh = 1 ÷ 0,0563 ≈ 17,8 tháng
- LTV = lãi gộp × tuổi đời, CAC = lãi gộp × hoàn vốn → LTV/CAC = tuổi đời ÷ hoàn vốn
- LTV/CAC = 3 → hoàn vốn = 17,8 ÷ 3 ≈ 5,9 tháng, khớp mục tiêu ≤ 6 tháng → **Xanh ≤ 6 tháng**
- LTV/CAC = 2 → hoàn vốn = 17,8 ÷ 2 ≈ 8,9 tháng → **Đỏ > 8,9 tháng**
