<<<<<<< HEAD
# TEAM · Track 5 · Day 03

- **Tên nhóm:** GI
- **Lớp:** K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @uscalurn | Nguyễn Minh Nhân | 2A202603723 | Kỹ thuật | Chạy `check_setup.py`, `tao_du_lieu.py`, `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan`; trả lời 4 câu kỹ thuật trong `ngay-03/lab-catalog.md`; sinh `capstone/catalog/lineage-tu-dong.md` (`--ghi`) và ghi khác biệt với bản vẽ tay. |
| 2 | @BSFactor | Nguyễn Nam Khánh | 2A202603871 | Nghiệp vụ (Ca 3) | Phụ trách Mục 1 & 2 trong `ngay-03/ca-3-du-lieu-chu.md` (lỗi chặn ở đâu + nguồn sự thật); viết thuật ngữ trong `capstone/thuat-ngu.md`. |
| 3 | @nguyenquangtiep | Nguyễn Quang Tiệp | 2A202603946 | Nghiệp vụ (Ca 3) | Phụ trách Mục 3 trong `ngay-03/ca-3-du-lieu-chu.md` (Golden Record tài xế Nguyễn Văn An) và vẽ/phân tích tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md`. |
| 4 | @NguyenQuangDao | Nguyễn Quang Đạo | 2A202603614 | Nghiệp vụ | Lập Catalog 11 bộ dữ liệu trong `capstone/catalog/README.md` (owner nghiệp vụ, steward, custodian, dữ liệu cá nhân, CDE) và điền mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`. |
| 5 | @phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Nghiệp vụ (Ca 3) | Phụ trách Mục 4 trong `ngay-03/ca-3-du-lieu-chu.md` (5 cam kết Data Contract), viết `capstone/catalog/hop-dong-chuyen-di.md` và `capstone/catalog/golden-record-tai-xe.md`. |
| 6 | @Nguyenvantung04 | Nguyễn Văn Tùng | 2A202603471 | Quan sát viên & Tổng hợp | Tổng hợp `ngay-03/ca-3-du-lieu-chu.md`, chấm phiếu quan sát viên 10 điểm trong `ngay-03/lab-catalog.md`, cập nhật dòng Metadata trong `capstone/van-hanh/muc-truong-thanh.md`, chạy `python -m labkit` và push lên fork. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup | | | | |
| Ca 3 · Target Canada | @BSFactor | @Nguyenvantung04 | @nguyenquangtiep | @phamtuan2xx3-alt |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @phamtuan2xx3-alt

- **Phần tôi đã đóng góp:** Tôi phụ trách Mục 4 Ca 3 về năm cam kết Data Contract, xây dựng bản nháp hợp đồng dữ liệu `chuyen_di` và quy tắc golden record tài xế với sự hỗ trợ của AI. Nội dung gồm ngưỡng chất lượng và cách đo, thông báo thay đổi, chọn nguồn khi dữ liệu mâu thuẫn và xử lý bản ghi trùng; các đề xuất đang chờ nhóm duyệt.
- **Điều tôi học được:** Data Contract cần ghi rõ đơn vị, ngưỡng bằng số và cách kiểm tra để bên tạo và bên dùng hiểu cùng một cam kết. Golden record cần chọn nguồn theo từng trường và bằng chứng xác minh; ngày cập nhật mới hơn chưa đủ để kết luận dữ liệu đúng hơn.

### @uscalurn

- **Phần tôi đã đóng góp:** Phụ trách mảng kỹ thuật, kiểm tra môi trường, sinh dữ liệu giả lập, chạy pipeline doanh thu, phân tích tác động khi bảng `thanh_toan` thay đổi và sinh lineage tự động. Hoàn thành 4 câu hỏi kỹ thuật trong `ngay-03/lab-catalog.md`, xác định nguyên nhân lỗi doanh thu dựa trên dữ liệu thanh toán và truy vấn SQL.
- **Điều tôi học được:** Hiểu cách sử dụng data lineage để truy vết nguồn gốc dữ liệu, phân tích tác động của thay đổi và phân biệt lỗi dữ liệu với biến động kinh doanh thực tế. Nhận thức được tầm quan trọng của việc chuẩn hóa đơn vị tiền và thiết lập data contract giữa các bên.

### @NguyenQuangDao

- **Phần tôi đã đóng góp**: Hoàn thành catalog cho đủ 11 bộ dữ liệu trong `capstone/catalog/README.md` (mô tả dựa trên schema/SQL thực tế, tách rõ Owner nghiệp vụ – Steward – Custodian, phân loại Dữ liệu cá nhân và chọn CDE) và hoàn thiện 7 gạch đầu dòng mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`.
- **Điều tôi học được**: Hiểu rõ sự khác biệt giữa Owner (chức danh nghiệp vụ chịu trách nhiệm về ý nghĩa dữ liệu) với Custodian (Data Engineering/IT vận hành hệ thống), và thấy trực tiếp rủi ro khi mô tả catalog không kiểm chứng đơn vị thực tế (`VND` vs `nghin_VND` ở `thanh_toan`).

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
=======
# TEAM · Track 5 · Day 03

- **Tên nhóm:** GI
- **Lớp:** K5-L3-Track5

## Thành viên và mảng trong Lab 3

Điền một dòng cho mỗi thành viên. Lab chia hai mảng: **nghiệp vụ** (thuật ngữ, catalog, golden record, hợp đồng) và **kỹ thuật** (chạy pipeline, lineage tự động, tìm lỗi). Một người làm quan sát viên giữ phiếu chấm.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
|---:|---|---|---|---|---|
| 1 | @uscalurn | Nguyễn Minh Nhân | 2A202603723 | Kỹ thuật | Chạy `check_setup.py`, `tao_du_lieu.py`, `chay_pipeline.py`, `lineage.py --tac-dong thanh_toan`; trả lời 4 câu kỹ thuật trong `ngay-03/lab-catalog.md`; sinh `capstone/catalog/lineage-tu-dong.md` (`--ghi`) và ghi khác biệt với bản vẽ tay. |
| 2 | @BSFactor | Nguyễn Nam Khánh | 2A202603871 | Nghiệp vụ (Ca 3) | Phụ trách Mục 1 & 2 trong `ngay-03/ca-3-du-lieu-chu.md` (lỗi chặn ở đâu + nguồn sự thật); viết thuật ngữ trong `capstone/thuat-ngu.md`. |
| 3 | @nguyenquangtiep | Nguyễn Quang Tiệp | 2A202603946 | Nghiệp vụ (Ca 3) | Phụ trách Mục 3 trong `ngay-03/ca-3-du-lieu-chu.md` (Golden Record tài xế Nguyễn Văn An) và vẽ/phân tích tác động trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md`. |
| 4 | @NguyenQuangDao | Nguyễn Quang Đạo | 2A202603614 | Nghiệp vụ | Lập Catalog 11 bộ dữ liệu trong `capstone/catalog/README.md` (owner nghiệp vụ, steward, custodian, dữ liệu cá nhân, CDE) và điền mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`. |
| 5 | @phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Nghiệp vụ (Ca 3) | Phụ trách Mục 4 trong `ngay-03/ca-3-du-lieu-chu.md` (5 cam kết Data Contract), viết `capstone/catalog/hop-dong-chuyen-di.md` và `capstone/catalog/golden-record-tai-xe.md`. |
| 6 | @Nguyenvantung04 | Nguyễn Văn Tùng | 2A202603471 | Quan sát viên & Tổng hợp | Tổng hợp `ngay-03/ca-3-du-lieu-chu.md`, chấm phiếu quan sát viên 10 điểm trong `ngay-03/lab-catalog.md`, cập nhật dòng Metadata trong `capstone/van-hanh/muc-truong-thanh.md`, chạy `python -m labkit` và push lên fork. |

## Vai trong ba ca

Vai đổi sau mỗi ca: **dẫn** (giữ nhịp, giữ câu hỏi), **ghi** (điền file kiểm tra nhanh), **trình bày** (nói thay nhóm), **phản biện** (tìm chỗ yếu trong lập luận).

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
|---|---|---|---|---|
| Ca 1 · PHE | | | | |
| Ca 2 · Citigroup | | | | |
| Ca 3 · Target Canada | @BSFactor | @Nguyenvantung04 | @nguyenquangtiep | @phamtuan2xx3-alt |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @ten-github

- **Phần tôi đã đóng góp**
- **Điều tôi học được**

### @nguyenquangtiep

- **Phần tôi đã đóng góp:** Tôi đã đối chiếu và chốt bốn quyết định cho Mục 3 Ca 3 về Nguyễn Văn An: ưu tiên nguồn hồ sơ cho họ tên và biển số nhưng không khẳng định đã kiểm giấy tờ; chưa chốt số điện thoại; coi nguồn quản lý tài khoản nhận tiền là đề xuất do đề bài thiếu dữ liệu. Nội dung này đã được tôi xác nhận trong phiên làm bài và cập nhật đúng Mục 3, không sửa Mục 1, 2, 4. Phần lineage có bản nháp được AI hỗ trợ đọc SQL, sắp xếp bằng chứng và kiểm tra; tôi chưa xác nhận đã tự điều tra lỗi hoặc duyệt toàn bộ bản nháp đó.
- **Điều tôi học được:** Chờ @nguyenquangtiep tự viết và xác nhận; không dùng nhận xét do AI soạn thay cho trải nghiệm cá nhân.

Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.
>>>>>>> pr-5
