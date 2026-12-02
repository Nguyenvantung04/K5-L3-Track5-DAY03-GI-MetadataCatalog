# Thuật ngữ nghiệp vụ

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu dùng từ Ngày 3.

Một định nghĩa dùng được phải nói rõ **sự kiện**, **khoảng thời gian** và **hệ thống nguồn**. Thuật ngữ dùng chung cho nhiều khối do hội đồng dữ liệu duyệt: ghi chức danh người ký, không ghi “hội đồng”.

Kiểm tra tự động báo lỗi khi một dòng đã có định nghĩa mà thiếu sự kiện, khoảng thời gian, hệ thống nguồn, steward hoặc người duyệt.

| Thuật ngữ | Định nghĩa | Sự kiện | Khoảng thời gian | Hệ thống nguồn | Không tính | Steward | Người duyệt | Phiên bản | Ngày hiệu lực |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Chuyến hoàn thành | [AI, chưa duyệt] Số chuyến mà tài xế đã kết thúc trong kỳ báo cáo, theo trạng thái và thời điểm kết thúc do ứng dụng đặt xe ghi nhận. | Bảng `chuyen_di` ghi `trang_thai = 'hoan_thanh'`. | Theo `ket_thuc_luc`, giờ Việt Nam. Kỳ lab từ 00:00 ngày 02/11/2026 đến trước 00:00 ngày 30/11/2026. | Ứng dụng đặt xe, bảng `chuyen_di`. | Chuyến hủy, chưa kết thúc hoặc kết thúc ngoài kỳ. | Steward dữ liệu Vận hành (đề xuất) | Chủ tịch Hội đồng Dữ liệu (đề xuất) | 0.1 | Chờ duyệt |
| Doanh thu theo kênh | [AI, chưa duyệt] Tổng số tiền thanh toán thành công gắn với chuyến đã hoàn thành, báo cáo bằng VND theo ngày kết thúc chuyến và kênh đặt xe. | Chuyến hoàn thành có khoản thanh toán thành công liên kết bằng `chuyen_id`. | Theo ngày của `ket_thuc_luc`, giờ Việt Nam. Kỳ lab từ 00:00 ngày 02/11/2026 đến trước 00:00 ngày 30/11/2026. | Ứng dụng đặt xe (`chuyen_di`) và hệ thống thanh toán (`thanh_toan`), qua hai bảng staging. | Loại chuyến chưa hoàn thành và thanh toán không thành công. Khoản hoàn tiền chưa được khấu trừ trong phép tính hiện tại. | Steward dữ liệu Tài chính (đề xuất) | Chủ tịch Hội đồng Dữ liệu (đề xuất) | 0.1 | Chờ duyệt |
