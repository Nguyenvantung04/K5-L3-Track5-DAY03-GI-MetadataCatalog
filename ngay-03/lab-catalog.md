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
   - Có hai kênh giảm doanh thu khoảng 18%:
      - Kênh doanh_nghiep giảm 18,4% trong tuần ngày 16/11/2026.
      - Kênh doi_tac giảm 18,9% trong tuần ngày 23/11/2026.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Có 4 bảng bị ảnh hưởng: 
      - stg_thanh_toan
      - doanh_thu_theo_kenh
      - dashboard_doanh_thu 
      - phan_bo_ngan_sach
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Mức giảm 18,9% của kênh doi_tac trong tuần 23–29/11/2026 là do lỗi dữ liệu. Mức giảm 18,4% của kênh doanh_nghiep trong tuần 16–22/11/2026 phù hợp với dao động kinh doanh thực tế khi số chuyến giảm từ 205 xuống 172.
   - Bằng chứng: bảng thanh_toan có 67 bản ghi của đối tác HK02 sử dụng đơn vị nghin_VND trong tuần 23–29/11/2026. Tuy nhiên, file 03_doanh_thu_theo_kenh.sql sử dụng SUM(t.so_tien) mà không quy đổi nghin_VND sang VND, khiến doanh thu được ghi nhận thấp hơn thực tế.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Trong khoảng thời gian từ 02/11 đến 29/11/2026: 
      - Vận hành ghi nhận 5.083 chuyến dựa trên sự kiện tài xế bấm kết thúc chuyến.
      - Tài chính ghi nhận 4.894 chuyến dựa trên thanh toán thành công, loại trừ hoàn tiền trong 7 ngày
      - Marketing ghi nhận 5.247 lượt đặt không bị hủy trong 2 phút đầu.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả hai thuật ngữ ("Chuyến hoàn thành", "Doanh thu theo kênh") có đủ sự kiện, khoảng thời gian và hệ thống nguồn. |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung nhiều khối do một chức danh nghiệp vụ đúng tầng ký duyệt (Chủ tịch hội đồng dữ liệu), không ghi "hội đồng" hay DE. |
| Catalog có owner nghiệp vụ | 20 | Đủ bảng dữ liệu có owner là chức danh nghiệp vụ; tách bạch owner, steward, custodian và cột dữ liệu cá nhân. |
| Lineage và lỗi | 20 | Đủ 7 cạnh thật, phân biệt được dao động thật và lỗi dữ liệu (`HK02`, `don_vi = nghin_VND`) kèm bằng chứng truy từ pipeline. |
| Hợp đồng kiểm tra được | 20 | Hợp đồng bảng `chuyen_di` có đủ đơn vị tiền (`VND`), ngưỡng chất lượng bằng số và số ngày báo trước (`14 ngày`). |
| Tổng | 100/100 | Quan sát viên (@Nguyenvantung04) tự soát trước khi chốt nộp. |
