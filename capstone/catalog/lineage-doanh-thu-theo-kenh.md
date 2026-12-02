# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR

```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |


## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: (chưa xác định).

Người phải được báo trước: (chưa chọn).

## Kết quả của mảng kỹ thuật

- Mức giảm 18,9% của kênh doi_tac trong tuần 23–29/11/2026 là do lỗi dữ liệu. Mức giảm 18,4% của kênh doanh_nghiep trong tuần 16–22/11/2026 phù hợp với dao động kinh doanh thực tế khi số chuyến giảm từ 205 xuống 172. Bằng chứng: bảng thanh_toan có 67 bản ghi của đối tác HK02 sử dụng đơn vị nghin_VND trong tuần 23–29/11/2026. Tuy nhiên, file 03_doanh_thu_theo_kenh.sql sử dụng SUM(t.so_tien) mà không quy đổi nghin_VND sang VND, khiến doanh thu được ghi nhận thấp hơn thực tế.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

-
