# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5). Bài này AI viết nháp phần lớn nội dung; tôi chọn hướng, duyệt và quyết định commit.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply, chốt B2C | Tôi chọn | Bài D không làm được vì repo không có file Day 24; đối chiếu ba câu hỏi ai trả tiền / ai dùng / có trung gian không với đề bài A |
| Đối chiếu deck với ngưỡng đã commit | AI so, tôi quyết giữ nguyên ngưỡng | Slide đến sau khi đã commit ngưỡng và mở Khối 2, nên không sửa ngưỡng (sửa lúc này là đặt đích sau khi bắn). Ghi lại khác biệt: (1) đèn ★ của deck là "đường giữ chân ngừng rơi từ D30"; đợt 3 ở Khối 2 vẫn rơi 20% → 16% → 13% ở W4–W6, cùng hướng với Luật 1; (2) deck có "tiền AI nhóm dùng nặng ÷ doanh thu", Khối 1 cho 85.000 ÷ 99.000 ≈ 0,86, quá mức đỏ 0,6 của deck, còn O4 của tôi chỉ đo tỷ trọng người dùng nặng; (3) ngưỡng NGÀNH chuyển đổi của deck là > 8,5% / 5–8,5% / < 5%, chặt hơn mốc 2,1% tôi dùng; theo deck, 5,1% là VÀNG |
| Chọn 8 chỉ số và viết thẻ đèn | AI viết, tôi duyệt | Chạy `scripts/kiem_nop_bai.py`: đủ cột, 2 báo sớm, 4 vận hành, 2 kết quả, có chi phí AI (O2, O4) |
| 7 phép tính TỰ TÍNH (G1, L1, O1, O2, O3, O4, G2) | AI tính | Tính lại toàn bộ bằng Python lần hai: churn 5,63% / 8,45%, chi phí AI tối đa 29.000đ, CAC tối đa 426.000đ, tỷ trọng dùng nặng 11,58%, hoàn vốn 5,9 / 8,9 tháng, chuyển đổi đỏ 1,39%: khớp hết |
| Benchmark NGÀNH cho O1 | AI tìm trên web, tôi chốt nguồn | Đọc trang gốc RevenueCat State of Subscription Apps 2026 ngày 14/12/2026: trung vị D35 của app freemium 2,1%. Trang chính gọi là download-to-paid, bài blog lại gọi trial-to-paid; dùng định nghĩa ở phần phương pháp của trang chính |
| Từ chối: dùng mốc top quartile 4,5% làm ngưỡng xanh cho O1 | AI gợi ý, tôi từ chối | Số 4,5% chỉ có trong bản tóm tắt, chưa đọc được nguyên văn trên trang, nên chỉ dùng trung vị 2,1% đã đọc nguyên văn |
| Từ chối: tính G2 "hoàn vốn toàn phần" có cả chi phí AI người dùng miễn phí | AI thử, tôi loại | Với số Khối 1, cách tính đó cho hoàn vốn ≈ 7,9 tháng ngay từ đầu, nên đèn gần như luôn VÀNG; giữ phần chi phí miễn phí ở phép tính O1 thay vì đưa vào G2 |
| Commit ngưỡng trước khi mở Khối 2 | Tôi cho phép, AI chạy lệnh | Commit `Tram 3: nguong` chứa 3-thresholds.md và 2-metrics.csv trước khi đọc docs/08; script mục "Thứ tự commit" kiểm |
| Tô màu dashboard | AI tô theo ngưỡng đã commit | Từ chối dùng W4 của cả đợt (37% / 34% / 20%) để tô L1 ĐỎ, vì L1 đã commit là định nghĩa cho người trả tiền mới; tô XÁM, ghi số gần nhất và hạn tách số 21/12/2026. Không sửa ngưỡng nào sau khi thấy Khối 2 |
