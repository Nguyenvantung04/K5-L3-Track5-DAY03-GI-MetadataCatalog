# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** GI
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @BSFactor, @nguyenquangtiep, @NguyenQuangDao, @phamtuan2xx3-alt |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @uscalurn (Quan sát viên tổng hợp: @Nguyenvantung04) |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - 
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - 
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - 
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - 

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả hai thuật ngữ ("Chuyến hoàn thành", "Doanh thu theo kênh") có đủ sự kiện, khoảng thời gian và hệ thống nguồn. |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung nhiều khối do một chức danh nghiệp vụ đúng tầng ký duyệt (Chủ tịch hội đồng dữ liệu), không ghi "hội đồng" hay DE. |
| Catalog có owner nghiệp vụ | 20 | Đủ bảng dữ liệu có owner là chức danh nghiệp vụ; tách bạch owner, steward, custodian và cột dữ liệu cá nhân. |
| Lineage và lỗi | 20 | Đủ 7 cạnh thật, phân biệt được dao động thật và lỗi dữ liệu (`HK02`, `don_vi = nghin_VND`) kèm bằng chứng truy từ pipeline. |
| Hợp đồng kiểm tra được | 20 | Hợp đồng bảng `chuyen_di` có đủ đơn vị tiền (`VND`), ngưỡng chất lượng bằng số và số ngày báo trước (`14 ngày`). |
| Tổng | 100/100 | Quan sát viên (@Nguyenvantung04) tự soát trước khi chốt nộp. |
