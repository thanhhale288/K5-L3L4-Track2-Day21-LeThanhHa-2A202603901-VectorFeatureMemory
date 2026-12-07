# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Lê Thanh Hà · MSSV: 2A202603901 · Mã học viên (`--team`): hv2A202603901

Máy đo: Apple M1 Pro, 10 lõi, RAM 16 GB, macOS 27.0.1; Docker qua colima (VM 8 CPU / 8 GiB); dùng `compose.yaml` (Postgres lõi 0–3, Qdrant lõi 4–7 trong VM). Đã tắt 5 container khác trước khi đo. Mọi số đều có trong `results/`, đường dẫn ghi ngay sau số.

## Phần A: ngân sách SLO

**A1.** Các dòng ngoài "Tra vector" là **ước lượng thiết kế, không phải số đo** (tham chiếu docs/GUIDE.md mục 2.1: cả luồng ~100 ms, tra feature 20–30 ms).

| Bước | ms | Lý do |
|---|---:|---|
| Mạng hai chiều (POS/ATM, cổng thanh toán, hệ thống phê duyệt) | 20 | Hai chặng qua đối tác, khó kiểm soát |
| Xác thực thẻ, kiểm tra hạn mức | 10 | Tra khoá-giá trị, bắt buộc |
| Truy xuất feature (velocity 24 giờ, hồ sơ khách) | 15 | Cần trước khi dựng vector truy vấn |
| Rule engine | 10 | Luật cứng chạy tuần tự |
| **Tra vector** | **≤ 25 (p99)** | Phần của lab này |
| Model chấm điểm | 10 | Chạy trên điểm kNN và feature |
| Ghi log, audit, trả kết quả | 5 | Ghi bất đồng bộ |
| Dự phòng cho đuôi | 5 | Không để tổng sát 100 ms |

SLO đặt trên p99 vì các bước nối tiếp nên đuôi chậm cộng dồn và trung bình che mất đuôi: ở 64 client, `results/ramp.csv` có trung bình 23,61 ms (dưới 25) nhưng p99 44,44 ms. Với 2.000 TPS, 1% chậm là 20 giao dịch mỗi giây vượt ngân sách (theo GUIDE mục 2.1 chúng rơi sang giám sát bất đồng bộ, gian lận có thể lọt qua).

**A2.** `results/fraud.csv`, dòng `index=none` (70.119 dòng × 10 chiều, 1 client): **p50 = 8,22 ms, p99 = 10,65 ms**. Chưa cần ANN ở quy mô này. Exact tăng gần tuyến tính theo số dòng: p99 chạm 25 ms ở khoảng 70.119 × 25 / 10,65 ≈ **165.000 dòng** (1 client); ở 100 triệu dòng khoảng 15,2 giây mỗi truy vấn. Đây là cận thô, bỏ qua chi phí cố định và tranh CPU giữa các client.

**A3.** `results/ramp.csv`, `results/ramp.png` (`pg-hnsw`, `ef_search=40`, Cohere). QPS theo 1/2/4/8/16/32/64 client: 458 / 1.047 / 2.023 / 2.775 / 2.884 / 2.749 / 2.712. **Đầu gối ở khoảng 8 client**: từ 8 lên 16 client QPS chỉ tăng 3,9% còn độ trễ trung bình gấp đôi (2,88 lên 5,55 ms). Nguyên nhân là CPU: `server_cores` = 3,84 ở 8 client và 3,93–3,97 từ 16 client, trong khi container Postgres có 4 lõi (docs/SETUP.md). Kiểm Little (`L=X*R` so với `conc`): 1,00 / 2,00 / 4,01 / 7,99 / 16,00 / 31,48 / 64,02, khớp trong 2%; dòng 32 client hụt nhiều nhất và là dòng duy nhất có `errors` = 2. **Replica cho 2.000 TPS:** một replica ở 8 client đạt 2.775 QPS với p99 5,86 ms, nên 2.000 / 2.775 ≈ 72% công suất, tối thiểu 1 replica. Nên dùng **2**: giữ mức dùng tối đa 70% thì cần 2.000 / (0,7 × 2.775) = 1,03; và khi có ghi/xoá (`results/churn-pg-hnsw-20261207-220659.json`, 16 client) QPS còn 2.621, tức 76% công suất.

## Phần B: index và đánh đổi

**B1.** Mỗi dòng là điểm `--set` rẻ nhất đạt recall ≥ 0,90 (`results/sweep.csv`, 8 client). Biểu đồ: `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (c=8) | p99 (c=8, ms) |
|---|---|---:|---:|---:|---|---:|---:|---:|
| `pg-hnsw` | mặc định (m=16,ef_construction=64) | 75,8 | 371,1 | 870,1 | `ef_search=20` | 0,9061 | 3.940,1 | 4,15 |
| `pg-halfvec` | mặc định | 53,0 | 185,6 | 890,8 | `ef_search=20` | 0,9032 | 4.501,9 | 3,35 |
| `pg-vchordrq` | mặc định | 11,6 | 394,4 | 887,1 | `probes=10` | 0,9037 | 2.470,1 | 7,29 |
| `qd-int8` | mặc định | 7,1 | 402,0 | 438,7 | `ef=32` | 0,9029 | 5.303,9 | 2,35 |

- **VectorChord so với HNSW:** build nhanh hơn 6,5 lần (11,6 so với 75,8 s); đổi lại QPS thấp hơn 37%, p99 cao hơn 76%, index to hơn 6%. Cơ chế: IVF chỉ gán vector vào cụm và lượng tử hoá, HNSW phải tìm trên đồ thị cho mỗi vector chèn; khi truy vấn IVF phải quét `probes` cụm bằng mã nén rồi chấm lại.
- **`halfvec`:** index nhỏ hơn 50% (185,6 so với 371,1 MB), build nhanh hơn 30%, recall gần như không đổi. QPS **tăng** 14% ở `ef_search=20` và 11% ở `ef_search=40`. Cơ chế (suy luận): mỗi vector còn một nửa số byte nên đọc ít bộ nhớ hơn mỗi lần tính khoảng cách. Cột RAM không giảm (890,8 so với 870,1 MB), chưa rõ vì sao.
- **`qd-int8`** nhanh nhất ở recall ≥ 0,90: 5.304 QPS, hơn `pg-hnsw` 35%, dùng ~2,0 lõi so với 3,7 lõi (`server_cores`); gRPC so với SQL nên không ngang hàng hoàn toàn. Build lại cho `disk_mb` 755,0 (`results/state.json`) so với 402,0 ở lần đầu. `qd-binary` (mặc định) không đạt 0,90: recall tối đa 0,655.
- **B1b, `faiss-ivfpq`** (m=96): `refine=1` dừng ở recall 0,6084 dù `nprobe` lên 64 (m=48: 0,4673); trần do PQ, không do IVF (từ `nprobe=32` lên 64 chỉ tăng 0,6061 lên 0,6084). `refine=4` đạt 0,9077 ở `nprobe=64`, nhưng index 10,3 MB còn `refine_mb` = 278,3 MB để giữ vector gốc. Chạy trong tiến trình client nên QPS là cận trên.

**B2.** `pg-hnsw` `ef_search=40` chạy bốn lần: QPS 2.826,8 / 2.836,9 / 2.882,6 / 2.855,6 (biên độ 2,0%), p99 5,00–5,31 ms, recall luôn 0,9540. **Build lại dao động lớn hơn:** `fraud.csv` cho recall HNSW m=16, `ef_search=40` là 0,9859 / 0,9792 / 0,9502 qua 3 lần build. Ngưỡng đáng tin: QPS khác trên ~5%; recall khác trên ~0,04 khi phải build lại. Vậy `halfvec` nhanh hơn 14% là đáng tin, còn recall 0,9037 và 0,9061 coi như bằng nhau.

**B3.** `results/fraud.csv` (k = 10; 9.526 truy vấn sau phân vị 70 theo thời gian, 4.526 ca gian lận):

| cấu hình (HNSW: 3 lần build, cách nhau bởi “/”) | recall@10 | fill | catch@1% | p99 (ms) |
|---|---:|---:|---:|---:|
| exact (không index) | 1,0000 | 1,000 | 0,8915 | 10,65 |
| hnsw m=16, ef_search=5 | 0,4942 / 0,4903 / 0,4798 | 0,500–0,501 | 0,8977 / 0,8944 / 0,8553 | 0,84–1,16 |
| hnsw m=16, ef_search=40 | 0,9859 / 0,9792 / 0,9502 | 1,000 | 0,8915 / 0,8906 / 0,8685 | 1,10–1,17 |
| hnsw m=4, ef_search=5 | 0,4375 / 0,4490 / 0,4243 | 0,500–0,501 | 0,8677 / 0,8586 / 0,8617 | 0,92–0,95 |
| hnsw m=4, ef_search=40 | 0,8756 / 0,8664 / 0,7639 | 1,000 | 0,8831 / 0,8875 / 0,8725 | 0,94–1,23 |
| ivfflat lists=265, probes=1 | 0,8743 | 0,999 | 0,8897 | 1,41 |
| ivfflat lists=265, probes=4 | 0,9984 | 1,000 | 0,8913 | 1,93 |

- **B3a.** `fill` < 1 ở **HNSW `ef_search=5`** (0,50): `ef_search` là số ứng viên index giữ, nhỏ hơn k = 10 thì chỉ trả tối đa 5 dòng. IVFFlat `probes=1` (0,9993) vì có truy vấn gặp cụm ít hơn 10 dòng. **Không có exception.** Phát hiện bằng metric số dòng trả về chia cho k, cảnh báo khi dưới 1.
- **B3b.** (i) m=16, `ef_search=5`: recall giảm 0,506 / 0,510 / 0,520, catch@1% đổi +0,0062 / +0,0029 / −0,0362 (exact 0,8915). (ii) m=4, `ef_search=40`: recall giảm 0,124 / 0,134 / 0,236, catch đổi −0,0084 / −0,0040 / −0,0190. Chênh lệch catch giữa hai cách (~0,01) nhỏ hơn dao động giữa các lần build của một cấu hình (0,8553–0,8977), nên **chưa đủ** để kết luận hai cách khác nhau. Chắc chắn là recall mất 12–52 điểm mà catch giảm tối đa 0,036. Cơ chế (suy luận từ công thức điểm GUIDE mục 2.1, chưa có thí nghiệm riêng): trọng số 1/(khoảng cách + 0,001) khiến 1–5 hàng xóm gần nhất chiếm gần hết điểm; ca gian lận co cụm (97,6% rút cạn tài khoản so với 42,7% ca hợp lệ, đầu ra `bank-prepare`, không lưu trong `results/`). Recall@10 tính cả các hạng xa gần như không có trọng số. **Kết luận:** đặt SLO trên **cả hai**: recall ≥ 0,90 là chốt chặn rẻ và tái lập được; catch@FPR là kết quả nghiệp vụ nhưng nhiễu theo lần build và chậm phản ánh.
- **B3c.** Exact đã đủ ngân sách (p99 10,65 ms) nên ANN chỉ mua dư địa: HNSW m=16 có p99 0,84–1,17 ms, thấp hơn 9–13 lần. Ở 100 triệu giao dịch exact ước tính 15,2 giây mỗi truy vấn (A2) nên ANN bắt buộc; dữ liệu thô chỉ khoảng 4 GB, nút thắt là tính toán, chưa phải RAM.
- **B3d.** Tỉ lệ gian lận theo tuần 0–4 (`data/paysim/paysim-stats.json`): 0,00225 / 0,00149 / 0,00335 / 0,01881 / 0,02815, tuần cuối gấp 12,5 lần tuần đầu. Bộ nhớ chỉ chứa giao dịch tới phân vị 70, nên kiểu gian lận mới chưa có trong bộ nhớ, hàng xóm của chúng là giao dịch hợp lệ và catch giảm. Lab **không đo** mức giảm này nên đây là lập luận. Luật insert lag ≤ 2 s giữ cho ca mới xác nhận vào bộ nhớ kịp thời.

## Phần C: lọc theo chi nhánh và RLS

Bộ sinh so với PaySim (đầu ra `bank-prepare`, không lưu trong `results/`): tỉ lệ gian lận 0,00297 so với 0,00296; KS log số tiền 0,0053 (hợp lệ), 0,0324 (gian lận). `results/branch.csv`, k = 10, `ef_search=40`, hai lần chạy (fill và recall giống nhau giữa hai lần):

| chi nhánh | chế độ | fill | recall | p99 (ms) lần 1 / 2 | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (~10%) | `post-filter` | 0,384 | 0,371 | 1,47 / 1,66 | 0 | HNSW |
| 1 (~10%) | `iterative-strict` | 1,000 | 0,923 | 1,51 / 2,02 | 0 | HNSW |
| 1 (~10%) | `iterative-relaxed` | 1,000 | 0,935 | 1,42 / 1,66 | 0 | HNSW |
| 1 (~10%) | `exact-btree` | 1,000 | 1,000 | 8,27 / 12,41 | 0 | btree + sort |
| 1 (~10%) | `rls` | 0,384 | 0,371 | 3,40 / 7,49 | 0 | HNSW |
| 1 (~10%) | `rls-iterative` | 1,000 | 0,923 | 4,07 / 6,41 | 0 | HNSW |
| 1 (~10%) | `qdrant` | 1,000 | 1,000 | 2,20 / 1,94 | 0 | filtered HNSW (17.605 điểm) |
| 18 (~1%) | `post-filter` | 0,047 | 0,046 | 2,04 / 2,87 | 0 | HNSW |
| 18 (~1%) | `iterative-strict` | 1,000 | 0,918 | 10,97 / 12,99 | 0 | HNSW |
| 18 (~1%) | `iterative-relaxed` | 1,000 | 0,961 | 7,83 / 6,23 | 0 | HNSW |
| 18 (~1%) | `exact-btree` | 1,000 | 1,000 | 2,32 / 2,42 | 0 | btree + sort |
| 18 (~1%) | `rls` | 0,047 | 0,046 | 4,32 / 5,39 | 0 | HNSW |
| 18 (~1%) | `rls-iterative` | 1,000 | 0,918 | 11,77 / 13,49 | 0 | HNSW |
| 18 (~1%) | `qdrant` | 1,000 | 1,000 | 1,74 / 2,18 | 0 | exact, payload index (1864 điểm) |
| 95 (~0,2%) | `post-filter` | 1,000 | 1,000 | 0,93 / 1,17 | 0 | btree + sort |
| 95 (~0,2%) | `iterative-strict` | 1,000 | 1,000 | 1,95 / 1,18 | 0 | btree + sort |
| 95 (~0,2%) | `iterative-relaxed` | 1,000 | 1,000 | 1,34 / 1,27 | 0 | btree + sort |
| 95 (~0,2%) | `exact-btree` | 1,000 | 1,000 | 1,23 / 1,20 | 0 | btree + sort |
| 95 (~0,2%) | `rls` | 1,000 | 1,000 | 5,22 / 3,88 | 0 | btree + sort |
| 95 (~0,2%) | `rls-iterative` | 1,000 | 1,000 | 4,24 / 4,19 | 0 | btree + sort |
| 95 (~0,2%) | `qdrant` | 1,000 | 1,000 | 1,39 / 2,51 | 0 | exact, payload index (358 điểm) |

- **C1.** Fill kỳ vọng ≈ `ef_search` × tỉ lệ / k: chi nhánh 10%: 0,391, đo 0,384; chi nhánh 1%: 0,042, đo 0,047 (`post-filter` và `rls` khớp). Chi nhánh 0,2%: công thức cho 0,008 nhưng đo 1,000 vì planner bỏ HNSW chọn btree. Giao dịch viên chi nhánh 1% nhận trung bình 0,47 dòng trong 10, phần lớn truy vấn **rỗng** mà không báo lỗi. Kiểm thử chỉ đếm "0 dòng chi nhánh khác" vẫn đạt khi hệ thống hỏng: `rls` ở chi nhánh 1% có `foreign_rows` = 0 với recall 0,046, và quên đặt chi nhánh (`results/leak-20261207-233923.json`) cũng cho 0 dòng lạ. Cần khẳng định dương: số dòng thấy bằng giá trị kỳ vọng (1.864 dòng của chi nhánh 18) và fill không dưới ngưỡng.
- **C2.** Ở chi nhánh 0,2% (358 dòng) mọi chế độ Postgres dùng **btree + sort**: quét ~358 dòng rồi sắp xếp chính xác rẻ hơn đi qua đồ thị, nên recall = fill = 1,000. Ở chi nhánh 10%, `exact-btree` có p99 8,27 / 12,41 ms, gấp 5,5 / 6,2 lần `iterative-strict` (1,51 / 2,02), vẫn dưới 25 ms. Ở chi nhánh 1%, planner chọn HNSW (fill 0,047) trong khi `exact-btree` cho recall 1,000 và p99 2,32 / 2,42 ms, nhanh hơn `iterative-strict` 4,7–5,4 lần. **Luật đề xuất:** theo số dòng chi nhánh: dưới vài nghìn dòng dùng btree exact, lớn hơn dùng HNSW với `iterative_scan`, không dùng HNSW lọc sau. Ngưỡng nằm giữa 1.864 và 17.605 dòng; lab chỉ có ba điểm nên cần đo thêm.
- **C3.** Ở chi nhánh 1%: `iterative-relaxed` có recall 0,961 so với 0,918 của `iterative-strict`, p99 7,83 / 6,23 ms so với 10,97 / 12,99 ms (chênh 1,4–2,1 lần, sát ngưỡng nhiễu 2 lần); ở chi nhánh 10% hai chế độ gần như bằng nhau. Relaxed bỏ thứ tự khoảng cách nghiêm ngặt để quét hiệu quả hơn, nên **phải sắp xếp lại ở truy vấn ngoài** qua CTE `MATERIALIZED`. Quên thì kết quả không còn nearest-first, ai lấy hàng xóm đầu tiên sẽ nhận hàng xóm sai và không có lỗi báo. Lấy từ GUIDE mục 2.3, chưa thử riêng.
- **C4.** `results/leak-20261207-233923.json`, tám phép thử đều đúng kỳ vọng:

| phép thử | thấy | chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1.864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17.605 | 17.605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180.000 | 178.136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1.864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180.000 | 178.136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho bốn đường lách:
  1. **Connection pool:** `SET LOCAL` trong transaction, `DISCARD ALL` khi trả connection. *CI:* pool 1 connection, request A đặt chi nhánh X, request B không đặt gì trên cùng connection phải thấy 0 dòng.
  2. **View thường:** `security_invoker = true`, owner không phải superuser hay `BYPASSRLS`. *CI:* quét `pg_class.reloptions` mọi view trên bảng có RLS, truy vấn bằng role `analyst` và khẳng định `foreign_rows` = 0.
  3. **Hàm `SECURITY DEFINER`:** dùng mặc định `INVOKER`. *CI:* liệt kê `pg_proc.prosecdef = true` trên hàm động tới bảng có RLS (phải rỗng hoặc được duyệt), gọi hàm top-k bằng role chi nhánh A và khẳng định 0 dòng lạ.
  4. **Role `BYPASSRLS`:** chỉ cấp cho ETL, ghi vào danh sách audit. *CI:* so `pg_roles` (`rolsuper`, `rolbypassrls`) với danh sách cho phép; role ứng dụng phải `NOBYPASSRLS`.
- **C5.** Cột `plan` của `qdrant`: chi nhánh 10% là **filtered HNSW (xấp xỉ)** vì 17.605 điểm vượt `full_scan_threshold` ~2.560; chi nhánh 1% (1.864 điểm) và 0,2% (358 điểm) là **exact** qua payload index. Ngưỡng này cùng loại luật C2: áp cho Postgres thì chi nhánh 1.864 dòng tránh được fill 0,047. Qdrant không có RLS nên **không tầng nào trong DB bảo đảm filter `branch_id`**. Đề xuất: API gateway là đường duy nhất tới Qdrant (chặn mạng trực tiếp), lấy `branch_id` từ claim JWT và tự chèn filter, không nhận filter từ client. Cái giá: thêm một thành phần phải vận hành và đạt chuẩn an toàn; lỗi gateway làm lộ toàn bộ vì thiếu lớp thứ hai như RLS; cần kiểm thử CI như C4. Collection riêng cho mỗi chi nhánh cô lập mạnh hơn nhưng 100 chi nhánh làm tăng chi phí vận hành và khách có giao dịch ở nhiều chi nhánh phải xoá ở nhiều collection.

## Phần D: cuộc đua giờ cao điểm

Lượt race duy nhất (1/3), dòng tốt nhất trong `results/leaderboard.csv` và `results/race-hv2A202603901-qd-int8-20261207-235136.json`: `qd-int8`, `ef=64`, build mặc định: **QPS 4.667,7**, p99 8,28 ms, recall 0,9504, ghost 0, lỗi 0, `slo_met=True`.

`insert_lag_p99_s` = 0,139 · `erasure_lag_p99_s` = 0,137 · `write_ratio` = 0,996

Năm câu giải thích:
1. **Vì sao Qdrant:** dượt `churn` ở 16 client cho `pg-hnsw` insert lag p99 2,087 s (`ef_search=20`) và 6,142 s (`ef_search=40`), cùng trượt luật 2 s dù ghi gần đủ (2.998 / 3.000), còn `qd-int8` chỉ 0,096 s (`results/churn-*.json`). Cơ chế (suy luận): ở A3, 16 client đã dùng ~3,9/4 lõi của Postgres nên luồng ghi xếp hàng sau đọc; Qdrant dùng ~2 lõi (B1). Không còn núm rẻ hơn để cứu `pg-hnsw`: `ef_search=10` chỉ đạt recall 0,8215 (`sweep.csv`).
2. **Vì sao `ef=64`:** recall 0,9504 trong race (0,9498 trong `sweep.csv`), cách ngưỡng 0,90 là 0,05, lớn hơn dao động giữa các lần build 0,036 ở B2, nên chạy lại trên máy khác vẫn có dư biên. `ef=32` chỉ cách 0,003–0,009 (0,9029 sweep, 0,9091 churn): quá sát.
3. **Vì sao không `ef=128`:** `churn` cho QPS 4.127 so với 4.224 của `ef=64` (thấp hơn 2,3%, nhỏ hơn ngưỡng nhiễu ~5% ở B2) và recall 0,9748 so với 0,9515. Về QPS hai cấu hình không phân biệt được; `ef=64` là điểm cân bằng, `ef=128` cũng bảo vệ được.
4. **Độ tươi và xoá:** insert lag 0,139 s so với giới hạn 2 s (thấp hơn 14 lần), erasure lag 0,137 s, ghost 0, write ratio 0,996: giữ đúng ba cam kết ở GUIDE mục 0 khi 16 client đọc.
5. **Điều race không đo:** cô lập chi nhánh, nên cấu hình này chỉ dùng được cùng gateway ở C5 (`branch.csv`: `qdrant` có fill 1,000 và recall 1,000 ở cả ba chi nhánh). Chưa đo đầu gối của Qdrant (`ramp` chỉ chạy cho `pg-hnsw`); chỉ khẳng định p99 8,28 ms ở 16 client còn dư gần 3 lần so với 25 ms.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn: kết hợp.** Qdrant (`qd-int8`, `ef=64`) phục vụ tra cứu; Postgres giữ bản gốc và lineage `customer_id`; ghi và xoá đi qua Postgres rồi đồng bộ sang Qdrant. Các nhận định pháp lý là **đề xuất** theo docs/LEGAL_NOTES.md, không phải tư vấn pháp lý.

1. **Số đo:** p99 8,28 ms, QPS 4.667,7 ở recall 0,9504 (`leaderboard.csv`); `ef=32` là điểm rẻ nhất đạt 0,90 (5.304 QPS, `sweep.csv`); fill chi nhánh 1% = 1,000 (`branch.csv`). **catch@1% chưa đo trên Qdrant** (`fraud` chỉ hỗ trợ pgvector); pgvector cho 0,8915 (exact) và 0,8685–0,8915 (HNSW recall 0,95–0,99), dùng làm cận.
2. **Cô lập chi nhánh:** gateway duy nhất chèn `branch_id` từ JWT, payload index tạo trước khi nạp (C5); tám phép thử và bốn đường lách đã kiểm ở Postgres (C4). Rủi ro còn lại: lỗi gateway làm lộ toàn bộ (không có lớp thứ hai như RLS); filter của Qdrant chưa có phép thử rò rỉ.
3. **Dữ liệu nhạy cảm và quyền xoá:** lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025 Điều 4 khoản 1 điểm k; khoản 2 đòi phân quyền hạn chế). Đề xuất coi embedding là dữ liệu cá nhân vì gắn `customer_id` và dữ liệu mã hoá vẫn là dữ liệu cá nhân (Luật 91/2025/QH15 Điều 12 khoản 1). Xoá theo `customer_id` qua lineage (Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1); `erasure_lag_p99_s` = 0,137 s so với thời hạn 20 ngày (NĐ 356 Điều 5 khoản 4), nên nút thắt ở quy trình, không ở kỹ thuật. Điều 14 khoản 3 đòi xoá an toàn: Qdrant chỉ đánh dấu xoá rồi optimizer dọn khi gộp segment, Postgres cần VACUUM (31–74 s, `churn-pg-hnsw-*.json`), snapshot và backup còn giữ đến hết chu kỳ, nên phải đặt vòng đời backup. Giữ hồ sơ: Điều 14 khoản 2 loại trừ các trường hợp Điều 19 (như khoản 1 điểm b); thời hạn giữ do luật chuyên ngành quy định, lab không đọc, nên pháp chế quyết từng trường hợp. Khi giữ, bản ghi ở Postgres, vector bị loại khỏi Qdrant (sinh lại được) và thông báo chủ thể (Điều 14 khoản 5).
4. **TT 09/2020/TT-NHNN** (chưa kiểm sửa đổi sau 2020): đề xuất xếp vector vào thông tin cá nhân (Điều 4 khoản 3) và mã hoá đĩa nếu ngân hàng xếp là thông tin hạn chế (Điều 8 khoản 3). Cấp độ tối thiểu 3 (Điều 5 khoản 4 điểm c), cấp 4 nếu từ 10 triệu khách (khoản 5 điểm b). Thêm Qdrant phải có: thiết kế an toàn và báo cáo kiểm thử (Điều 37, 42), sao lưu 24 giờ và thử khôi phục hằng năm (Điều 22), log 3 tháng cộng 1 năm (Điều 26), tài khoản dịch vụ có người chịu trách nhiệm (Điều 28), tách production khỏi dev/test (Điều 20 khoản 3).
5. **Rollback:** giữ collection cũ rồi đổi alias (vài giây, chưa đo); dựng lại từ Postgres thì `qd-int8` build 100K vector mất 7,1 s (`sweep.csv`), tăng theo số vector. Điều 41 đòi phương án khôi phục.
6. **Giới hạn:** PaySim mô phỏng; Cohere chỉ là proxy; closed loop đánh giá thấp đuôi; 100K nằm gọn RAM; một máy, một lượt race; catch chưa đo trên Qdrant.

## Ghi chú dùng AI

Công cụ: Claude Code. **Phần việc AI làm:** (1) cài môi trường và chạy các lệnh của lab (`check_setup.py`, `lab.py` các lệnh `build`, `sweep`, `ramp`, `fraud`, `branch`, `leak`, `churn`, `race`) theo yêu cầu của người học; (2) **soạn văn bản báo cáo A–E** với sự đồng ý của người học; (3) đề xuất cấu hình đua `qd-int8` `ef=64` dựa trên `churn`, người học chấp nhận đề xuất; (4) đề xuất các nhận định pháp lý ở Phần E. **Kiểm tra lại:** mọi con số trong báo cáo được đối chiếu với `results/` bằng script; bảng ngân sách A1 là ước lượng thiết kế do AI đề xuất, không phải số đo; các điểm ghi "suy luận" chưa có thí nghiệm riêng; phần pháp lý chỉ dựa trên docs/LEGAL_NOTES.md, chưa đọc văn bản gốc và chưa kiểm sửa đổi TT 09/2020 sau năm 2020.
