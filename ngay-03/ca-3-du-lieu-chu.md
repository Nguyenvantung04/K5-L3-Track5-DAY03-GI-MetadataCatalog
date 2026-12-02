# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** GI
**Vai trong ca này:** trưởng nhóm: @BSFactor · thư ký: @Nguyenvantung04 · người trình bày: @nguyenquangtiep · người phản biện: @phamtuan2xx3-alt

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn **lúc nhà cung cấp gửi & lúc nhập SAP**: bắt buộc trường `don_vi = 'cm'` và kiểm tra giá trị nằm trong ngưỡng hợp lý của ngành hàng. |
| Sai thứ tự dài · rộng · cao | Chặn **lúc nhà cung cấp gửi & lúc nhập SAP**: tách 3 cột rõ tên (`chieu_dai_cm`, `chieu_rong_cm`, `chieu_cao_cm`) theo Data Contract thay vì gộp 1 chuỗi. |
| Sai đơn vị tiền | Chặn **lúc nhập SAP**: áp danh sách giá trị cố định (enum), chỉ chấp nhận mã tiền tệ `CAD` (hoặc `VND` với CaseCo), từ chối mọi mã khác. |
| Dữ liệu giả để "cho qua" | Chặn **lúc nhập & nghiệm thu trước go-live**: cấm giá trị placeholder (`TBD`, `N/A`, `0`, `9999`) ở các trường bắt buộc và quét xóa toàn bộ bản ghi test trước khi mở hệ thống. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Là **bản ghi vàng (Golden Record)** — tập giá trị chuẩn đã được kiểm chứng và thống nhất dùng chung cho toàn công ty khi dữ liệu nằm rải rác ở nhiều hệ thống. Mỗi trường dữ liệu chủ có một **quy tắc chọn nguồn (survivorship rule)** riêng để xác định hệ thống nào thắng khi xảy ra mâu thuẫn.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Nhóm Quản lý tài xế (hồ sơ giấy tờ) | **Căn cứ:** Ba nguồn ghi `Nguyen Van An`, `Nguyễn Văn An` và `NGUYEN VAN AN`, khác cách viết hoa và dấu tiếng Việt; hồ sơ giấy tờ ghi đầy đủ họ tên. **Trạng thái:** Có căn cứ để ưu tiên nguồn, nhưng chưa có bằng chứng đã đối chiếu CCCD hoặc giấy tờ gốc. **Quy tắc đề xuất:** Nếu chỉ khác cách viết hoa hoặc dấu thì chuẩn hóa; nếu khác nội dung họ tên, yêu cầu Nhóm Quản lý tài xế đối chiếu giấy tờ gốc trước khi xác nhận. |
| Biển số | Nhóm Quản lý tài xế (hồ sơ giấy tờ) | **Căn cứ:** Ứng dụng và hồ sơ giấy tờ cùng ghi `59A-xxx.12`; hồ sơ giấy tờ có chú thích cập nhật 9/2026; hệ thống thanh toán không có biển số. **Trạng thái:** Hai nguồn nhất quán, nhưng chưa có bằng chứng đã đối chiếu giấy đăng ký xe. **Quy tắc đề xuất:** Khi mâu thuẫn, yêu cầu Nhóm Quản lý tài xế kiểm tra giấy đăng ký xe và xác nhận phương tiện đang sử dụng; không tự động chọn bản ghi mới nhất. |
| Số điện thoại | Chưa chốt | **Căn cứ:** Ứng dụng và hồ sơ giấy tờ ghi `0901 xxx 218`, thanh toán ghi `0938 xxx 507`; ngày cập nhật hồ sơ thanh toán 11/2026 không chứng minh riêng trường điện thoại đã được cập nhật hoặc xác minh lúc đó. **Mục đích:** Liên hệ tài xế phục vụ vận hành, điều phối chuyến đi và hỗ trợ. **Trạng thái:** Có xung đột, chưa đủ bằng chứng để lựa chọn; đề bài không cung cấp bằng chứng OTP. **Quy tắc đề xuất:** Yêu cầu tài xế xác nhận số đang sử dụng và xác minh OTP hoặc phương thức phù hợp; chỉ cập nhật Golden Record sau khi xác minh thành công, không chọn theo số đông nguồn hoặc ngày cập nhật hồ sơ đơn thuần. |
| Tài khoản nhận tiền | Đề xuất hệ thống thanh toán; chưa xác nhận nguồn chính thức | **Căn cứ:** Phụ lục 3 không cung cấp trường tài khoản nhận tiền, nên chưa xác định được giá trị hoặc hệ thống thực sự lưu trường này. **Trạng thái:** Chưa đủ dữ liệu. **Đề xuất quản trị:** Có thể ưu tiên hệ thống thanh toán quản lý trường này vì liên quan đến chi trả và đối soát. **Quy tắc đề xuất:** Khi thiếu bằng chứng hoặc có mâu thuẫn, yêu cầu xác nhận thông tin tài khoản, quyền sở hữu hoặc quyền nhận tiền hợp lệ trước khi đưa vào Golden Record; không tự động dùng tài khoản chưa xác minh để chi trả. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. **Đơn vị chuẩn:** 100% giá trị kích thước dùng đơn vị `cm` và 100% giá trị tiền dùng `VND` (hoặc `CAD` với Target Canada); tỷ lệ sai đơn vị cho phép = `0%`.
2. **Độ đầy đủ trường bắt buộc:** 100% bản ghi ở các trường trọng yếu không được `NULL` và không chứa dữ liệu giả (`0`, `TBD`, `N/A`); tỷ lệ thiếu cho phép = `0%`.
3. **Ngưỡng chính xác trước khi sử dụng:** Dữ liệu chủ phải đạt độ chính xác tối thiểu **>= 98%** (qua kiểm tra tự động + đối chiếu mẫu) mới được mở khóa đặt hàng tự động.
4. **Thời gian xử lý bản ghi lỗi:** Hệ thống kiểm tra tự động ngay lúc nhập (`< 1 phút`); bản ghi bị từ chối phải được bên tạo sửa và gửi lại trong vòng **24 giờ**.
5. **Báo trước khi thay đổi:** Bên tạo dữ liệu phải thông báo bằng văn bản cho toàn bộ bên dùng ít nhất **14 ngày** trước khi thay đổi schema, đơn vị đo hoặc công thức tính.
