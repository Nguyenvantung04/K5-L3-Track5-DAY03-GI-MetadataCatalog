# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

>Đề xuất cho nhóm GI, phụ trách @phamtuan2xx3-alt. Vai trò, ngưỡng và quy trình chờ nhóm duyệt; chưa phải cam kết vận hành. CaseCo là giả lập.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 0.1-draft
**Ngày hiệu lực:** 2026-12-07 (đề xuất, chỉ áp dụng sau duyệt)

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến duy nhất, không tái sử dụng. |
| hanh_khach_id | văn bản | Có | Mã hành khách đặt chuyến. |
| tai_xe_id | văn bản | Khi hoàn thành | Mã tài xế; có thể trống nếu hủy trước khi được nhận. |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep. |
| doi_tac_id | văn bản | Khi kenh = doi_tac | Mã đối tác gửi chuyến. |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy. |
| dat_luc | thời điểm | Có | Thời điểm đặt, múi giờ Asia/Ho_Chi_Minh. |
| ket_thuc_luc | thời điểm | Khi hoàn thành | Thời điểm tài xế kết thúc chuyến, cùng múi giờ với dat_luc. |
| gia_cuoc_vnd | số nguyên | Khi hoàn thành | Giá cước ghi nhận khi kết thúc chuyến, đơn vị đồng Việt Nam (VND). Đề xuất đã gồm thuế và giảm giá áp dụng vào cước, chưa trừ hoàn tiền sau chuyến, không gồm tiền boa. Không đồng nhất với tiền thực thu. Chuyến hủy có thể để trống. |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| Khóa và trường bắt buộc đầy đủ | 100% dòng đủ trường bắt buộc; 0 mã chuyến trùng | Mỗi lô: đếm NULL/chuỗi trắng theo điều kiện schema; GROUP BY chuyen_id HAVING COUNT(*) > 1. |
| Phân loại hợp lệ | 100% giá trị kenh, trang_thai thuộc danh sách schema; 100% chuyến đối tác có doi_tac_id | Mỗi lô: đếm giá trị ngoài enum và chuyến đối tác thiếu mã. |
| Chuyến hoàn thành đủ dữ liệu giá | 100% chuyến hoan_thanh có tai_xe_id, ket_thuc_luc, gia_cuoc_vnd nguyên >= 0 theo VND | Mỗi lô: đếm vi phạm kiểu, trường thiếu, giá âm; đối chiếu đơn vị với đặc tả nguồn và mẫu hóa đơn. Tên cột không chứng minh đơn vị. |
| Thời gian nhất quán | 100% dòng có ket_thuc_luc thì ket_thuc_luc >= dat_luc | Mỗi lô: phân tích thời điểm theo múi giờ hợp đồng và đếm kết thúc trước lúc đặt. |

Tỷ lệ đạt = số dòng hợp lệ / số dòng thuộc phạm vi kiểm × 100%. Tập rỗng ghi “không áp dụng”. Kiểm trước công bố mỗi lô; cách ly dòng sai, đánh dấu lô chưa đạt, không âm thầm bỏ dòng rồi công bố báo cáo đủ dữ liệu. Steward dữ liệu chuyến đi thông báo bên dùng trong 1 giờ; bên tạo sửa hoặc giải trình trong 24 giờ. Lưu số dòng nhận, dòng lỗi, thời điểm và kết quả xử lý. Đây là yêu cầu đề xuất, chưa có hệ thống tự động thực thi trong lab.

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Issue GitHub trên fork nhóm, nhãn hop-dong, gắn người nhận của từng bên dùng
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

Issue ghi schema/ý nghĩa trước và sau, tác động, ngày chuyển đổi, kết quả thử tương thích và cách quay lại. Bốn bên dùng xác nhận nhận thông báo và kết quả thử trước phê duyệt. Tăng phiên bản, giữ bản cũ để truy vết; lưu quyết định vào `capstone/quyet-dinh/` khi được duyệt.

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát cước với thanh toán, lập báo cáo, xử lý hoàn tiền | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi chuyến, trạng thái và chất lượng vận hành | Trưởng khối Vận hành |
| Marketing | Phân tích hiệu quả kênh và lập ngân sách từ báo cáo đã đối soát | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây báo cáo, dashboard và kiểm tra chỉ số | Trưởng nhóm Phân tích kinh doanh |

## Căn cứ và nội dung cần duyệt

Schema theo mẫu lab và `scripts/tao_du_lieu.py`; cấu trúc theo handout 06. Phạm vi thuế, giảm giá, tiền boa và ngưỡng là đề xuất nghiệp vụ, không suy ra từ CSV. Nhóm phải duyệt và thống nhất owner với catalog trước áp dụng.
