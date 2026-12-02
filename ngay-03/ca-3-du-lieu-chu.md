# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** GI
**Vai trong ca này:** trưởng nhóm: @BSFactor · thư ký: @Nguyenvantung04 · người trình bày: @nguyenquangtiep · người phản biện: @phamtuan2xx3-alt

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Kiểm khi nhận hồ sơ nhà cung cấp, trước khi nhập SAP. Yêu cầu khai báo đơn vị gốc, chuyển inch sang cm khi đơn vị được xác nhận và đối chiếu với thông số hoặc mẫu đo. Giữ lại hồ sơ thiếu đơn vị hoặc có số đo bất thường để xác minh. |
| Sai thứ tự dài · rộng · cao | Kiểm ở bước ánh xạ dữ liệu nhà cung cấp sang SAP. Dùng ba trường có tên và quy ước đo rõ ràng, đối chiếu từng trường với thông số gốc để phát hiện trường hợp điền đúng kiểu số nhưng sai vị trí. |
| Sai đơn vị tiền | Kiểm khi nhập giá vào SAP. Yêu cầu mã tiền tệ, đối chiếu với báo giá và tách rõ tiền gốc với tiền đã quy đổi. Chặn khi thiếu mã, mã không khớp hoặc thiếu căn cứ quy đổi. |
| Dữ liệu giả để "cho qua" | Chặn khi duyệt hồ sơ trước khi phát hành. Trường bắt buộc chưa có bằng chứng thì giữ hồ sơ ở trạng thái chờ xác minh. Tách dữ liệu thử khỏi dữ liệu vận hành. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Nguồn sự thật là nguồn được giao thẩm quyền xác nhận giá trị của từng trường, chẳng hạn hồ sơ đã xác minh cho tên pháp lý. Bản ghi vàng là kết quả tổng hợp các giá trị được chọn từ những nguồn đó theo quy tắc xử lý mâu thuẫn.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Nhóm Quản lý tài xế (hồ sơ giấy tờ) | Đã đối chiếu trực tiếp với CCCD/giấy tờ gốc, có đầy đủ dấu tiếng Việt (`Nguyễn Văn An`). |
| Biển số | Nhóm Quản lý tài xế (hồ sơ giấy tờ) | Bản ghi mới hơn (cập nhật 9/2026) và đã kiểm tra giấy tờ xe thực tế; hệ thống thanh toán không lưu trường này. |
| Số điện thoại | Hệ thống thanh toán (kèm quy tắc xác minh OTP) | Cập nhật mới nhất (11/2026), nhưng vì ứng dụng tài xế dùng để liên hệ trực tiếp nên quy tắc là lấy số mới nhất đã xác thực OTP. |
| Tài khoản nhận tiền | Hệ thống thanh toán | Hệ thống trực tiếp thực hiện đối soát và chi trả tiền cho tài xế (hai hệ thống còn lại không có). |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. **Đơn vị chuẩn:** 100% giá trị kích thước dùng đơn vị `cm` và 100% giá trị tiền dùng `VND` (hoặc `CAD` với Target Canada); tỷ lệ sai đơn vị cho phép = `0%`.
2. **Độ đầy đủ trường bắt buộc:** 100% bản ghi ở các trường trọng yếu không được `NULL` và không chứa dữ liệu giả (`0`, `TBD`, `N/A`); tỷ lệ thiếu cho phép = `0%`.
3. **Ngưỡng chính xác trước khi sử dụng:** Dữ liệu chủ phải đạt độ chính xác tối thiểu **>= 98%** (qua kiểm tra tự động + đối chiếu mẫu) mới được mở khóa đặt hàng tự động.
4. **Thời gian xử lý bản ghi lỗi:** Hệ thống kiểm tra tự động ngay lúc nhập (`< 1 phút`); bản ghi bị từ chối phải được bên tạo sửa và gửi lại trong vòng **24 giờ**.
5. **Báo trước khi thay đổi:** Bên tạo dữ liệu phải thông báo bằng văn bản cho toàn bộ bên dùng ít nhất **14 ngày** trước khi thay đổi schema, đơn vị đo hoặc công thức tính.
