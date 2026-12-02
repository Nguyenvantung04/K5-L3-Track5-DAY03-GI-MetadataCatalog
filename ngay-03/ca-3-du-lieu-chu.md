# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** GI
**Vai trong ca này:** trưởng nhóm: @BSFactor · thư ký: @Nguyenvantung04 · người trình bày: @nguyenquangtiep · người phản biện: @phamtuan2xx3-alt

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi                         | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì                                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inch thay vì cm             | Chặn **lúc nhà cung cấp gửi & lúc nhập SAP**: bắt buộc trường `don_vi = 'cm'` và kiểm tra giá trị nằm trong ngưỡng hợp lý của ngành hàng.                                       |
| Sai thứ tự dài · rộng · cao | Chặn **lúc nhà cung cấp gửi & lúc nhập SAP**: tách 3 cột rõ tên (`chieu_dai_cm`, `chieu_rong_cm`, `chieu_cao_cm`) theo Data Contract thay vì gộp 1 chuỗi.                       |
| Sai đơn vị tiền             | Chặn **lúc nhập SAP**: áp danh sách giá trị cố định (enum), chỉ chấp nhận mã tiền tệ `CAD` (hoặc `VND` với CaseCo), từ chối mọi mã khác.                                        |
| Dữ liệu giả để "cho qua"    | Chặn **lúc nhập & nghiệm thu trước go-live**: cấm giá trị placeholder (`TBD`, `N/A`, `0`, `9999`) ở các trường bắt buộc và quét xóa toàn bộ bản ghi test trước khi mở hệ thống. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Là **bản ghi vàng (Golden Record)** — tập giá trị chuẩn đã được kiểm chứng và thống nhất dùng chung cho toàn công ty khi dữ liệu nằm rải rác ở nhiều hệ thống. Mỗi trường dữ liệu chủ có một **quy tắc chọn nguồn (survivorship rule)** riêng để xác định hệ thống nào thắng khi xảy ra mâu thuẫn.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường              | Hệ thống ưu tiên 1                             | Lý do                                                                                                                           |
| ------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Họ tên              | Nhóm Quản lý tài xế (hồ sơ giấy tờ)            | Đã đối chiếu trực tiếp với CCCD/giấy tờ gốc, có đầy đủ dấu tiếng Việt (`Nguyễn Văn An`).                                        |
| Biển số             | Nhóm Quản lý tài xế (hồ sơ giấy tờ)            | Bản ghi mới hơn (cập nhật 9/2026) và đã kiểm tra giấy tờ xe thực tế; hệ thống thanh toán không lưu trường này.                  |
| Số điện thoại       | Hệ thống thanh toán (kèm quy tắc xác minh OTP) | Cập nhật mới nhất (11/2026), nhưng vì ứng dụng tài xế dùng để liên hệ trực tiếp nên quy tắc là lấy số mới nhất đã xác thực OTP. |
| Tài khoản nhận tiền | Hệ thống thanh toán                            | Hệ thống trực tiếp thực hiện đối soát và chi trả tiền cho tài xế (hai hệ thống còn lại không có).                               |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Đề xuất của @phamtuan2xx3-alt cho dữ liệu sản phẩm Target Canada. Ngưỡng do nhóm đề xuất, không phải số liệu lịch sử. Hợp đồng chuyến đi CaseCo nằm riêng ở `capstone/catalog/hop-dong-chuyen-di.md`.

1. **Schema và đơn vị:** 100% bản ghi tách dài, rộng, cao thành ba trường rõ tên, dùng `cm`; giá vốn có mã tiền `CAD`. Kiểm schema, kiểu và mã đơn vị mỗi lô trước nhập SAP; tỷ lệ sai cho phép 0%. Đối chiếu mẫu với tài liệu nhà cung cấp để kiểm giá trị đã quy đổi đúng, không chỉ kiểm nhãn đơn vị.
2. **Độ đầy đủ và dữ liệu thử:** 100% bản ghi có mã sản phẩm/UPC, ba kích thước, số đơn vị mỗi thùng, giá vốn và mã tiền. Tỷ lệ NULL, chuỗi trắng, placeholder `TBD`, `N/A` ở các trường này bằng 0%; loại 100% bản ghi test trước công bố. Kích thước và số đơn vị mỗi thùng > 0; giá vốn >= 0, trường hợp bằng 0 cần lý do và phê duyệt. Kiểm từng lô, không cấm số 0 chung cho mọi trường.
3. **Độ chính xác và điều kiện sử dụng:** Mỗi lô qua 100% kiểm cấu trúc. Trong hai tuần rà soát, chọn ngẫu nhiên 200 sản phẩm mỗi nhà cung cấp, hoặc toàn bộ nếu ít hơn 200; lưu mẫu và đối chiếu tất cả trường trọng yếu ở cam kết 2 với tài liệu đã xác nhận. Tỷ lệ chính xác = số ô khớp / tổng số ô đối chiếu × 100%, yêu cầu >= 98% cho từng nhà cung cấp. Ngưỡng mẫu không chứng minh toàn bộ dữ liệu chính xác 98%; chỉ sản phẩm đã xác minh đầy đủ mới được mở đặt hàng tự động. Lô không đạt phải sửa và đánh giá lại.
4. **Xử lý vi phạm:** Kiểm tự động 100% bản ghi trước nhập, trả kết quả trong <= 1 phút từ lúc nhận. Cách ly bản ghi sai; nhà cung cấp sửa và gửi lại trong 24 giờ từ thông báo. Đo bằng nhật ký nhận, kiểm, từ chối và nhận lại; quá hạn chuyển Trưởng khối Mua hàng xử lý.
5. **Quản lý thay đổi:** Báo trước ít nhất 14 ngày khi đổi schema, đơn vị hoặc ý nghĩa trường qua phiếu thay đổi có phiên bản và ngày hiệu lực; gửi Mua hàng, Kho vận, Tài chính và IT. Yêu cầu 100% đại diện bên dùng xác nhận nhận thông báo. Giám đốc Chuỗi cung ứng duyệt sau kiểm thử tương thích, trước áp dụng; lưu bằng chứng và kế hoạch quay lại. Đo số ngày từ thông báo tới hiệu lực và tỷ lệ xác nhận.
