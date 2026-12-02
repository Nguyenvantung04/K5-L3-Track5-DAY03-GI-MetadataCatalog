# Mức trưởng thành governance của CaseCo · Nhóm GI

> Tự chấm theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem").

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `TEAM.md` và `capstone/catalog/README.md` (đã phân công Owner nghiệp vụ, Steward, Custodian cho các bộ dữ liệu) | Rà soát và gán đủ owner cho toàn bộ 11 bộ dữ liệu trong `capstone/catalog/README.md`. |
| Cơ quan và quyết định | 2 | `capstone/van-hanh/charter-v0.md` và `ngay-03/lab-catalog.md` (đã xác định chức danh ký duyệt và trách nhiệm từng mảng) | Hoàn thiện quy chế họp định kỳ và cơ chế leo thang cho các quyết định thay đổi dữ liệu. |
| Chính sách và tiêu chuẩn | 1 | Chưa có văn bản chính sách và tiêu chuẩn ban hành chính thức trong repo | Viết và ban hành 1 chính sách cùng 1 tiêu chuẩn cho dữ liệu chuyến đi kèm người duyệt và chỉ số tuân thủ. |
| Metadata và glossary | 2 | `capstone/catalog/README.md` và `capstone/thuat-ngu.md` (đã lập catalog, thuật ngữ có owner/steward và lineage) | Đủ 10 thuật ngữ có người duyệt, hoàn tất golden record tài xế và đối chiếu lineage tự động định kỳ. |
| Chất lượng dữ liệu | 1 | Chưa có bộ quy tắc chất lượng dữ liệu kèm ngưỡng và người đọc định kỳ | Cài kiểm tra tự động `don_vi = 'VND'` và ngưỡng chất lượng theo `capstone/catalog/hop-dong-chuyen-di.md`. |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/catalog/README.md` (đã phân loại cột dữ liệu cá nhân Có/Không cho từng bảng dữ liệu) | Hoàn tất hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (DPIA) và kiểm soát quyền truy cập các bảng có dữ liệu cá nhân. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Metadata và glossary và Chất lượng dữ liệu — vì CaseCo cần định nghĩa, catalog và lineage thống nhất làm nền để chặn các lỗi đơn vị tiền như `HK02` ngay từ nguồn.
