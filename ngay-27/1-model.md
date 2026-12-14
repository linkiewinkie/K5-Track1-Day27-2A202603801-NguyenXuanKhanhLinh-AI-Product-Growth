# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Từng cá nhân tự bấm thanh toán gói tháng 99.000đ trong app Keeply. Không có công ty nào ký hợp đồng, không có đối tác chia doanh thu.
- Ai dùng: Chính người trả tiền đó: họ tự cài app, tự cho Keeply nghe cuộc họp của mình và tự đọc biên bản. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Keeply bán thẳng qua quảng cáo tới cá nhân, người dùng đăng ký tài khoản trực tiếp với Keeply, nên Keeply có đủ dữ liệu sử dụng (cuộc họp, biên bản, thanh toán) và thương hiệu Keeply là thứ người dùng thấy.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính cá nhân tự bấm trả 99.000đ/tháng, người dùng hằng tuần cũng là người đó, và Keeply chạm họ trực tiếp qua app của mình mà không qua doanh nghiệp hay đối tác nào đứng giữa.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

Đóng vai người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Chưa mở Khối 2 ở trạm này.

Sáu dòng đầu là đúng bộ chỉ số B2C trong slide "Bộ chỉ số B2C" của deck Day 27. Các dòng sau là chỉ số tôi cần thêm cho dashboard của Keeply.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Deck · Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa ★ | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện app: dựng đường giữ chân theo đợt đăng ký tuần (% còn ghi ≥ 1 biên bản mỗi tuần), cần ít nhất 1 đợt đủ 60 ngày để biết đường có phẳng từ D30 không |
| Deck · % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện app: tài khoản có biên bản đầu tiên tạo xong trong ngày đăng ký ÷ tài khoản đăng ký |
| Deck · Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: 85.000đ ÷ 99.000đ ≈ 0,86; theo dõi hằng tuần cần log chi phí gọi mô hình theo từng người |
| Deck · % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Cổng thanh toán (ngày trả tiền đầu) ghép với bảng đăng ký tài khoản |
| Deck · Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Sản phẩm mới, chưa có đợt người trả tiền nào sống đủ 12 tháng; trước đó chỉ ước được từ churn tháng, mà churn tháng đầu thường khác churn ổn định |
| Deck · LTV / CAC · thời gian hoàn vốn | Đo được hôm nay | Hoàn vốn tính từ Khối 1: 420.000đ ÷ 71.000đ ≈ 5,9 tháng. LTV/CAC chỉ ước được bằng churn giả định; churn thật có sau kỳ gia hạn đầu tiên |
| Kích hoạt 7 ngày (tài khoản mới tạo xong biên bản đầu tiên trong 7 ngày) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `transcript_completed` (cuộc họp ≥ 10 phút, biên bản tạo xong) vào bảng sự kiện app, nối với ngày đăng ký |
| Giữ chân theo cohort (tuần 1 / tuần 4) của người trả tiền | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện app + bảng thanh toán; cần ghép mã người dùng hai bảng và dựng bảng cohort theo tuần trả tiền đầu tiên |
| Nhịp dùng tự nhiên (số cuộc họp mỗi người mỗi tuần) | Chưa đo được, làm được trong 2 tuần | Cùng sự kiện `transcript_completed`; chờ đủ 2 tuần dữ liệu để thấy nhịp theo tuần |
| Tỷ lệ rời bỏ (huỷ gia hạn) mỗi tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán / App Store, Google Play: báo cáo huỷ gia hạn theo tháng |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; nguồn gốc là chi tiêu tài khoản quảng cáo ÷ người trả tiền mới |
| Chi phí AI mỗi người trả tiền | Đo được hôm nay | Khối 1: 28.000đ/tháng; nguồn gốc là hoá đơn nhà cung cấp mô hình chia theo log gọi mô hình của từng người |
| Tỷ trọng người dùng nặng (chi phí AI cao) | Đo được hôm nay | Khối 1: 10% người trả tiền tốn 85.000đ/tháng; cần log chi phí theo người dùng để theo dõi hằng tuần |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng |
| Lý do huỷ gói | Chưa biết cách đo | App chưa có màn hỏi lý do khi huỷ, và huỷ qua App Store thì Keeply không thấy màn huỷ; chưa biết cách lấy câu trả lời từ người đã rời đi |
