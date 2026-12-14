# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 4 của người trả tiền mới · XÁM (Khối 2 chưa tách người trả tiền; số gần nhất là W4 của cả đợt: 37% → 34% → 20%, thấp xa mức đỏ 91,6%)

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 4 của người trả tiền mới | Chưa tách được người trả tiền. Số gần nhất (cả đợt, gồm người miễn phí): W4 đợt 1 = 37%, đợt 2 = 34%, đợt 3 = 20% | ≥ 94,4% / 91,6–94,4% / < 91,6% | TỰ TÍNH | G1 | XÁM |
| BÁO SỚM | L2 | Kích hoạt 7 ngày | Chỉ có số ngày đầu: 4.080 ÷ 12.000 = 34% (chặn dưới của số 7 ngày) | chưa có mốc | TỰ ĐO | O1 | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền trong 35 ngày | 610 ÷ 12.000 ≈ 5,1% (khớp số "dùng thử → trả tiền" 5,1% của Khối 2) | ≥ 2,1% / 1,4–2,1% / < 1,4% | NGÀNH + TỰ TÍNH | G2 | XANH |
| VẬN HÀNH | O2 | Chi phí AI mỗi người trả tiền | Khối 2 không có chi phí AI | ≤ 28.000đ / 28.001–29.000đ / > 29.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | CAC mỗi người trả tiền mới | Khối 2 không có chi tiêu quảng cáo | ≤ 420.000đ / 420.001–426.000đ / > 426.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O4 | Tỷ trọng người trả tiền dùng nặng | Khối 2 không có chi phí AI theo người | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O2, G2 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ tháng của người trả tiền | Tháng đầu, 610 người trả tiền chưa tới kỳ gia hạn | ≤ 5,6% / 5,6–8,4% / > 8,4% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC | Cần O2 và O3, cả hai chưa có | ≤ 6 / 6–8,9 / > 8,9 tháng | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 91,6% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 100 người trả tiền mới THÌ đóng băng ngân sách quảng cáo, phỏng vấn 15 người bỏ, đưa nhắc ghi họp từ lịch lên việc số 1 KHÔNG THÌ đổ thêm quảng cáo hay giảm giá tháng 2 cho người không dùng.
2. ⏹ NẾU O2 > 29.000đ TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ dừng mô hình lớn cho cuộc họp < 30 phút, tắt tự tạo lại biên bản KHÔNG THÌ tăng giá cả gói hay hạ chất lượng của mọi người dùng.
3. ⏹ NẾU O3 > 426.000đ TRONG 2 lần đo tuần liên tiếp VÀ ≥ 50 người trả tiền mới THÌ tắt 2 nhóm quảng cáo CAC cao nhất, giữ trần ngân sách KHÔNG THÌ tăng ngân sách "cho thuật toán học" hay hạ giá gói.
4. NẾU O4 > 11,6% TRONG 2 tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ tách gói Pro ≥ 156.000đ cho người ghi > 20 giờ/tháng, gọi 10 người nặng nhất KHÔNG THÌ khoá hay bóp ngầm chất lượng của người dùng nặng.
5. ⏹ NẾU O1 < 1,4% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 2.000 tài khoản mới THÌ dừng chiến dịch tối ưu theo lượt cài, đặt màn nâng cấp sau biên bản thứ 3 KHÔNG THÌ nới gói miễn phí quá 3 cuộc họp hay giảm 50% tháng đầu.

- GUARDRAIL: Khi đẩy O1, L1 không được dưới 91,6%; khi kéo O2 xuống, tỷ lệ biên bản bị chấm 👎 hoặc sửa tay không tăng quá 2 điểm %; khi đẩy L2, chi phí AI mỗi người dùng miễn phí không vượt 2.500đ/tháng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, nhưng chưa đủ điều kiện ở Khối 2: luật đòi L1 của người trả tiền, Khối 2 chỉ có W4 của cả đợt (37% → 34% → 20%, đợt 3 là đợt sau chiến dịch quảng cáo lớn). Việc tuần này là tách L1 theo người trả tiền trước 21/12/2026; nếu 2 đợt liên tiếp < 91,6% với ≥ 100 người mỗi đợt thì Luật 1 chạy ngay: đóng băng ngân sách quảng cáo. Luật 5 không chạy vì O1 = 5,1% ≥ 1,4%.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 | Có số L1 của người trả tiền cho ≥ 2 cohort tuần, mỗi cohort ≥ 100 người, và biết L1 của đợt chạy quảng cáo lớn khác đợt thường bao nhiêu điểm % | File bảng cohort L1 xuất từ bảng sự kiện ghép bảng thanh toán, kèm truy vấn dùng để tính | FIX: gắn sự kiện `transcript_completed`, ghép mã người dùng hai bảng trong 1 tuần; không mở rộng quảng cáo khi chưa có bảng này |
| Ngày 60 | O3 | CAC 4 tuần cuộn ≤ 426.000đ ở 2 lần đo liên tiếp | Báo cáo chi tiêu tài khoản quảng cáo 4 tuần + danh sách người trả tiền lần đầu từ cổng thanh toán | PIVOT kênh: dừng quảng cáo đại trà, chuyển toàn bộ ngân sách sang nhóm đối tượng giống đợt 1–2 và chương trình giới thiệu bạn bè |
| Ngày 90 | G1 | Churn tháng của người trả tiền ≤ 8,4% ở cả 2 kỳ gia hạn đầu tiên | Báo cáo huỷ gia hạn từ App Store, Google Play và cổng thanh toán của 2 tháng | KILL gói 99.000đ cho cá nhân: dừng toàn bộ quảng cáo B2C, giữ người đang trả tiền tới hết kỳ |

- KILL CRITERIA: Nếu tới 14/03/2027 churn tháng của người trả tiền vẫn > 8,4% ở 2 kỳ gia hạn liên tiếp (tức LTV/CAC < 2) thì dừng chi tiền quảng cáo và đóng bản B2C của Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Giữ chân tuần 4 của người trả tiền mới | Ghép bảng thanh toán (ngày trả tiền đầu) với bảng sự kiện biên bản, lọc cohort theo tuần trả tiền đầu thay vì tuần đăng ký | 21/12/2026 |
| L2 · Kích hoạt 7 ngày | Khối 2 chỉ có số ngày đầu (34%); cần sự kiện biên bản đầu tiên trong 7 ngày và 2 cohort tuần để lấy mốc | 28/12/2026 |
| O2 · Chi phí AI mỗi người trả tiền | Chia hoá đơn nhà cung cấp mô hình theo log gọi mô hình của từng mã người dùng | 21/12/2026 |
| O3 · CAC mỗi người trả tiền mới | Xuất chi tiêu tài khoản quảng cáo 4 tuần, chia cho 610 người trả tiền lần đầu | 16/12/2026 |
| O4 · Tỷ trọng người trả tiền dùng nặng | Cùng log chi phí theo người như O2, đếm người có chi phí tuần ≥ 19.833đ | 21/12/2026 |
| G1 · Tỷ lệ rời bỏ tháng của người trả tiền | Chờ kỳ gia hạn đầu tiên của 610 người trả tiền tháng đầu | 13/01/2027 |
| G2 · Thời gian hoàn vốn CAC | Cần O2 và O3 có số | 21/12/2026 |
