# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

[AI, chưa duyệt] Chờ nhóm duyệt lập luận và xác nhận chức danh nhận thông báo.

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

**Bằng chứng:** Quan hệ sự kiện → chuyến đi theo [hồ sơ Citigroup, Phụ lục 3](../../docs/ho-so-ca/citigroup-lineage.md#L64-L65), là mô tả nghiệp vụ ngoài SQL. Sáu cạnh còn lại theo [SQL 01](../../du-lieu/sql/01_stg_chuyen_di.sql#L3-L12), [02](../../du-lieu/sql/02_stg_thanh_toan.sql#L3-L12), [03](../../du-lieu/sql/03_doanh_thu_theo_kenh.sql#L3-L11), [04](../../du-lieu/sql/04_dashboard_doanh_thu.sql#L3-L19) và [05](../../du-lieu/sql/05_phan_bo_ngan_sach.sql#L3-L9).

Chức danh trong bảng tham chiếu [Catalog của @NguyenQuangDao](https://github.com/Nguyenvantung04/K5-L3-Track5-DAY03-GI-MetadataCatalog/blob/4d0137e1e268ea5b4c28683317a00aa4b65d3162/capstone/catalog/README.md), đang chờ nhóm xác nhận; không phải owner đã được duyệt trên `main`.

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 · Nguồn | su_kien_ung_dung | Ghi sự kiện đặt, nhận, kết thúc chuyến theo hồ sơ ca. | Có thể: đổi quy tắc ghi nhận làm đổi số sự kiện đầu vào. | Giám đốc Sản phẩm; bên dùng dữ liệu chuyến đi. |
| 2 · Ngoài SQL | chuyen_di | Gộp sự kiện thành một dòng mỗi chuyến, gắn giá cước theo hồ sơ ca. | Có thể: đổi cách gộp hoặc gắn giá; chưa có mã ứng dụng để kiểm chi tiết. | Giám đốc Vận hành; bên dùng staging. |
| 3 · Nguồn | thanh_toan | Hệ thống thanh toán cung cấp dữ liệu; SQL 02 đọc trực tiếp. | Có thể: thay đổi dữ liệu hoặc ý nghĩa trường đầu vào. | Giám đốc Tài chính; bên vận hành pipeline. |
| 4 · SQL 01 | stg_chuyen_di | Chọn cột và lọc trạng thái `hoan_thanh` (dòng 3–12). | Có: điều kiện lọc quyết định tập chuyến được giữ. | Giám đốc Vận hành; Data Engineering. |
| 5 · SQL 02 | stg_thanh_toan | Chọn cột và lọc trạng thái `thanh_cong` (dòng 3–12). | Có: điều kiện lọc quyết định tập thanh toán được giữ. | Giám đốc Tài chính; Data Engineering. |
| 6 · SQL 03 | doanh_thu_theo_kenh | `LEFT JOIN` theo `chuyen_id`, gom ngày kết thúc/kênh; `COUNT(*)` đếm dòng sau ghép, `SUM` cộng giá trị, `COALESCE` thay tổng `NULL` bằng 0 (dòng 4–11). | Có: cách ghép, số dòng khớp và phép tổng hợp. | Giám đốc Tài chính; Data Engineering, Phân tích kinh doanh và bên dùng báo cáo. |
| 7 · SQL 04 | dashboard_doanh_thu | Gom tuần bắt đầu thứ Hai/kênh; cộng số chuyến, doanh thu; dùng `LAG` và làm tròn để tính phần trăm thay đổi (dòng 4–19). | Có: mốc tuần, phạm vi tổng hợp và công thức so sánh. | Giám đốc Tài chính; Phân tích kinh doanh và Marketing. |
| 8 · SQL 05 | phan_bo_ngan_sach | Chọn tuần gần nhất; tính doanh thu từng kênh/tổng doanh thu tuần, nhân 100 và làm tròn (dòng 3–9). | Có: tuần được chọn, đầu vào và mẫu số quyết định tỷ trọng. | Giám đốc Marketing; Phân tích kinh doanh. |

## Phân tích tác động

Nếu `thanh_toan` đổi, bốn bộ dữ liệu phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`. Phạm vi này khớp sơ đồ và kết quả `python scripts/lineage.py --tac-dong thanh_toan`.

Đổi tên/kiểu cột có thể làm truy vấn lỗi; đổi ý nghĩa, đơn vị hoặc cách lọc có thể làm kết quả khác dù truy vấn vẫn chạy. Tác động cụ thể phụ thuộc trường và phép biến đổi, không mặc nhiên làm mọi chỉ số thay đổi.

**Người phải được báo trước:** (chưa chốt theo Catalog chính thức). Theo Catalog tham chiếu, owner liên quan là Giám đốc Tài chính và Giám đốc Marketing. Steward theo dõi định nghĩa/chất lượng; Data Engineering và nhóm Phân tích kinh doanh phối hợp xử lý; Tài chính và Marketing là bên sử dụng. Các vai này không thay thế trách nhiệm của Data Owner.

## Kết quả của mảng kỹ thuật

- **Quan sát đã kiểm chứng:** Các tỷ lệ dashboard, số chuyến và số đếm được viện dẫn trong [bài của @uscalurn](https://github.com/Nguyenvantung04/K5-L3-Track5-DAY03-GI-MetadataCatalog/blob/d7d8d6cc135e3b46e44b3de14aea7dafb281c73b/ngay-03/lab-catalog.md#L15) tái hiện được. Hai đầu ra `dashboard_doanh_thu.csv` và `phan_bo_ngan_sach.csv` khớp kết quả chạy lại.
- **Phạm vi kiểm chứng:** Đã kiểm riêng ngày thanh toán và ngày kết thúc chuyến sau ghép; số đếm được viện dẫn khớp ở cả hai phạm vi trong dữ liệu hiện tại. Không có chuyến khớp nhiều thanh toán thành công, nên số dòng sau ghép bằng số chuyến staging trong lần kiểm này; `COUNT(*)` không bảo đảm điều đó với mọi dữ liệu tương lai.
- **Nhận định nguyên nhân:** Đã có trong bài kỹ thuật dẫn trên, đang chờ nhóm duyệt. Truy vấn dưới đây cung cấp bằng chứng đối chiếu; chưa tự xác nhận quan hệ nhân quả.
- **Kết luận nghiệp vụ:** Chờ nhóm xác nhận phân loại lỗi dữ liệu/dao động thật để ghi kết luận trực tiếp vào đây. Riêng việc số chuyến giảm chưa đủ chứng minh biến động thị trường. Bài kỹ thuật chưa được tổng hợp vào `main`.

Các truy vấn kiểm chứng:

```sql
-- Chỉ số dashboard theo tuần/kênh.
SELECT tuan_bat_dau, kenh, so_chuyen, doanh_thu_vnd, thay_doi_pct
FROM dashboard_doanh_thu
ORDER BY kenh, tuan_bat_dau;

-- Nhóm thanh toán theo mốc thanh toán, đơn vị và trạng thái.
SELECT date(thanh_toan_luc, 'weekday 0', '-6 days') AS tuan_thanh_toan,
       doi_tac_id, don_vi, trang_thai, COUNT(*) AS so_ban_ghi
FROM thanh_toan
GROUP BY tuan_thanh_toan, doi_tac_id, don_vi, trang_thai
ORDER BY tuan_thanh_toan, doi_tac_id, don_vi, trang_thai;

-- Phạm vi sau ghép theo tuần kết thúc chuyến.
SELECT date(c.ket_thuc_luc, 'weekday 0', '-6 days') AS tuan_ket_thuc,
       t.doi_tac_id, t.don_vi, COUNT(*) AS so_ban_ghi
FROM stg_chuyen_di AS c
JOIN stg_thanh_toan AS t ON t.chuyen_id = c.chuyen_id
GROUP BY tuan_ket_thuc, t.doi_tac_id, t.don_vi
ORDER BY tuan_ket_thuc, t.doi_tac_id, t.don_vi;

-- Kiểm tra một chuyến có nhiều thanh toán thành công.
SELECT chuyen_id, COUNT(*) AS so_ban_ghi
FROM stg_thanh_toan
GROUP BY chuyen_id
HAVING COUNT(*) > 1;
```

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Bản nghiệp vụ có quan hệ sự kiện → chuyến đi theo hồ sơ ca; bản tự động không có. [Công cụ](../../scripts/lineage.py#L38-L55) chỉ đọc `du-lieu/sql/0*.sql`, không đọc hồ sơ nghiệp vụ hoặc mã ứng dụng. Quan hệ này được tài liệu mô tả, chưa phải bằng chứng một job SQL đang thực thi.
- Sáu cạnh SQL khớp bản tự động. Sơ đồ biểu diễn quan hệ trực tiếp; phạm vi tác động có thể truyền qua nhiều cạnh.
- Bảng nghiệp vụ bổ sung phép biến đổi, khả năng đổi số và vai trò nhận thông báo; phần vai trò vẫn chờ xác nhận Catalog.
