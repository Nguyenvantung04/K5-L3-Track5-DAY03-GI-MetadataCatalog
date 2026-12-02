# Golden record · Tài xế

> Đề xuất cho nhóm GI, phụ trách @phamtuan2xx3-alt; chờ duyệt nguồn, vai trò và quy trình xác minh. CaseCo là giả lập.

**Owner của dữ liệu tài xế:** Trưởng nhóm Quản lý tài xế
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | tai_xe_ho_so — hồ sơ đối chiếu giấy tờ | tai_xe_ung_dung — dùng tạm khi thiếu hồ sơ | Giữ tên từ hồ sơ đã xác minh. Chuẩn hóa dấu/in hoa chỉ để so khớp, không tự thay tên pháp lý. Thiếu hồ sơ thì giá trị ứng dụng ở trạng thái chờ xác minh; steward đối chiếu giấy tờ trước công bố. |
| Số điện thoại liên lạc | tai_xe_ung_dung — nguồn phục vụ liên lạc | tai_xe_thanh_toan — chỉ dùng sau xác nhận | Không chọn chỉ vì cap_nhat mới hơn. Giữ số hiện hành tới khi tài xế xác nhận số mới và xác minh OTP thành công; lưu thời điểm xác minh riêng. Chưa có bằng chứng thì ghi trạng thái chờ xác minh. |
| Biển số xe | tai_xe_ho_so — giấy tờ xe đã đối chiếu | tai_xe_ung_dung — nguồn yêu cầu cập nhật | Ưu tiên hồ sơ đã xác minh; khi ứng dụng khác, mở yêu cầu đổi xe, kiểm giấy tờ và ngày hiệu lực rồi cập nhật hồ sơ. Không chọn chỉ theo ngày sửa tài khoản. |
| Tài khoản nhận tiền | tai_xe_thanh_toan — nguồn phục vụ chi trả | Không có trong hai nguồn còn lại; xác minh thủ công qua quy trình thanh toán | Không suy diễn từ tên hay điện thoại. Khi thiếu hoặc yêu cầu đổi, tạm giữ chi trả liên quan, xác minh chủ tài khoản và lấy phê duyệt trước kích hoạt. Giữ bằng chứng, phiên bản cũ và ngày hiệu lực; không tự dùng nguồn không có trường này. |

## Bản ghi trùng

- Hậu tố `-B` chỉ tạo ứng viên trùng. Steward đối chiếu mã gốc, tên chuẩn hóa, số liên lạc và biển số với hồ sơ; mâu thuẫn phải xác minh giấy tờ qua quy trình riêng. Không gộp chỉ vì trùng tên hoặc điện thoại.
- Trưởng nhóm Quản lý tài xế duyệt từng cặp. Giữ mã gốc không có `-B` nếu liên kết đúng hồ sơ đã xác minh; chưa đủ bằng chứng thì giữ riêng và đánh dấu chờ xử lý.
- Tạo ánh xạ mã cũ sang mã chuẩn, có người duyệt, lý do và ngày hiệu lực. Chuyến cũ tra ánh xạ về tài xế chuẩn; giữ mã gốc trong giao dịch và lịch sử thanh toán, không xóa hay nhân đôi giao dịch.
- Kiểm trước/sau gộp: số chuyến và tổng tiền không đổi, không còn liên kết tài xế bị mồ côi. Sai kiểm tra thì chưa áp dụng ánh xạ và chuyển steward xử lý.
- Lưu lịch sử giá trị, nguồn và phiên bản ánh xạ để hoàn tác từng lần gộp.

## Phạm vi và bằng chứng

- Căn cứ: handout 05, Mục 5 trang lab và cấu trúc ba nguồn tại `scripts/tao_du_lieu.py`. TX0023 của pipeline/HTML khác tên và ngày cập nhật với Nguyễn Văn An trong Ca 3; không trộn giá trị hai ví dụ.
- CSV không có trạng thái OTP, xác minh chủ tài khoản hay ngày hiệu lực từng trường. Các bước xác minh trên là đề xuất, không coi là đã thực hiện từ cap_nhat.
- Tài khoản chỉ có ở hệ thống thanh toán. Ô ưu tiên 2 ghi phương án khi thiếu nguồn, không khẳng định có nguồn dữ liệu thứ hai; cần giải thích ngoại lệ khi nghiệm thu.
- Nhật ký quản trị ghi mã chuẩn, trường đổi, giá trị cũ/mới, nguồn, bằng chứng, người duyệt và ngày hiệu lực; giới hạn quyền truy cập. Không đưa dữ liệu cá nhân thật vào bài nộp.
