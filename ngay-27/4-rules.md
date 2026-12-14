# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.

Keeply là B2C, nên phản xạ sai hay gặp nhất là **đổ thêm quảng cáo** và **giảm giá để kéo số**. Hầu hết vế KHÔNG THÌ dưới đây chặn hai phản xạ đó. L2 chưa có luật vì ngưỡng còn TỰ ĐO (có mốc ngày 28/12/2026); khi có mốc, viết luật cho L2.

## Luật 1 · L1 ⏹
- NẾU: L1 (giữ chân tuần 4 của người trả tiền mới) < 91,6%
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort có ≥ 100 người trả tiền mới (ít hơn thì một người bỏ đã làm lệch hơn 1 điểm %)
- THÌ: Đóng băng ngân sách quảng cáo ở mức tuần hiện tại (dừng mọi đợt tăng ngân sách đã lên lịch); gọi phỏng vấn 15 người trả tiền không dùng ở tuần 4 để hỏi cuộc họp gần nhất họ bỏ không ghi là cuộc nào; đưa luồng "nhắc ghi cuộc họp kế tiếp từ lịch Google/Outlook" lên việc số 1 của sprint tới.
- KHÔNG THÌ: Không đổ thêm quảng cáo để bù số người mới, và không tặng giảm giá tháng thứ 2 cho người đã không dùng: mua thêm khách vào một cái xô thủng chỉ làm G1 đỏ to hơn sau 4–8 tuần.

## Luật 2 · O2 ⏹
- NẾU: O2 (chi phí AI mỗi người trả tiền, quy ra tháng) > 29.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 300 người đang trả tiền trong tuần (ít hơn thì vài người dùng nặng đủ kéo trung bình)
- THÌ: Dừng gọi mô hình ngôn ngữ lớn cho cuộc họp dưới 30 phút, chuyển bước tóm tắt của nhóm này sang mô hình nhỏ hơn; tắt tính năng tự tạo lại biên bản khi người dùng chưa bấm yêu cầu.
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho mọi người dùng chỉ vì con số trung bình, và không hạ chất lượng biên bản của tất cả người dùng: chi phí tăng thường do một nhóm nhỏ (xem O4), phạt cả gói là đánh vào người đang có lãi.

## Luật 3 · O3 ⏹
- NẾU: O3 (CAC mỗi người trả tiền mới, cửa sổ cuộn 4 tuần) > 426.000đ
- TRONG: 2 lần đo hằng tuần liên tiếp
- VÀ: cửa sổ 4 tuần có ≥ 50 người trả tiền mới
- THÌ: Tắt 2 nhóm quảng cáo có CAC cao nhất trong 4 tuần qua và giữ trần tổng ngân sách ở mức tuần trước, không chuyển phần tiết kiệm sang kênh khác cho tới khi O3 về dưới 426.000đ.
- KHÔNG THÌ: Không tăng ngân sách với lý do "chạy to thì thuật toán học nhanh, CAC sẽ giảm", và không hạ giá gói để tăng chuyển đổi: hạ giá làm lãi gộp giảm, kéo trần CAC xuống thấp hơn nữa.

## Luật 4 · O4
- NẾU: O4 (tỷ trọng người trả tiền dùng nặng) > 11,6%
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 300 người đang trả tiền trong tuần
- THÌ: Tách gói: mở gói Pro giá tối thiểu 156.000đ/tháng (= 85.000đ chi phí AI + 71.000đ lãi gộp như người thường) cho người ghi trên 20 giờ/tháng; gọi cho 10 người dùng nặng nhất trong tuần đó để hỏi họ dùng Keeply cho việc gì.
- KHÔNG THÌ: Không khoá hay chặn cứng tài khoản dùng nặng và không bóp chất lượng của họ một cách âm thầm: họ là người dùng gắn bó nhất, là nguồn lời giới thiệu, và có thể là tín hiệu cho một gói giá cao hơn.

## Luật 5 · O1 ⏹
- NẾU: O1 (chuyển đổi miễn phí → trả tiền trong 35 ngày) < 1,4%
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort có ≥ 2.000 tài khoản mới đăng ký (ở 1,4% là khoảng 28 người trả tiền, đủ để không phải nhiễu)
- THÌ: Dừng các chiến dịch quảng cáo tối ưu theo lượt cài hay lượt đăng ký, chỉ giữ chiến dịch tối ưu theo sự kiện trả tiền; đặt màn nâng cấp ngay sau biên bản miễn phí thứ 3.
- KHÔNG THÌ: Không nới gói miễn phí lên quá 3 cuộc họp/tháng để "cho người dùng thấy giá trị" và không giảm giá 50% tháng đầu: cả hai làm chi phí AI miễn phí mỗi người trả tiền (đang khoảng 138.900đ ở mức 2,1%) phình thêm.

## Guardrail

- Khi đẩy O1 lên (màn nâng cấp sớm, nhắc nâng cấp), L1 của cohort người trả tiền mới không được xuống dưới 91,6%; xuống dưới thì thay đổi đó không tính là thắng, dù O1 tăng.
- Khi kéo O2 xuống (đổi sang mô hình rẻ hơn ở Luật 2), tỷ lệ biên bản bị người dùng chấm 👎 hoặc sửa tay không được tăng quá 2 điểm % so với trung bình 2 tuần trước thay đổi; vượt thì quay lại mô hình cũ cho nhóm đó.
- Khi đẩy L2 (kích hoạt) bằng cách cho dùng nhiều hơn ở gói miễn phí, chi phí AI mỗi người dùng miễn phí không được vượt 2.500đ/tháng (mức Khối 1).
