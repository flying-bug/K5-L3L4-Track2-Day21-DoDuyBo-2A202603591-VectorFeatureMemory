# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đỗ Duy Bộ · MSSV: 2A202603591 · Mã học viên (`--team`): 2A202603591

Máy đo: CPU Intel Core i7-11800H @ 2.30GHz, số lõi 8 lõi / 16 luồng, RAM 15,8 GB, hệ điều hành Windows 11 Pro, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): `compose.yaml` (không thêm `compose.small.yaml`)

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (phương án phân bổ thiết kế, không phải số đo benchmark):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Xác thực và kiểm tra quyền | 10 | Kiểm tra danh tính, vai trò, chi nhánh |
| Truy vấn giao dịch và metadata | 15 | Lấy dữ liệu giao dịch cần thiết |
| Tra vector | ≤ 25 (p99) | Tìm giao dịch tương tự |
| Kiểm tra RLS và lọc kết quả | 15 | Đảm bảo không truy cập chéo chi nhánh |
| Tổng hợp và xếp hạng | 15 | Xử lý kết quả, sắp xếp |
| Trả response và dự phòng | 20 | Network, serialization và dao động tải |
| **Tổng** | **100** | |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Trung bình có thể che giấu các truy vấn chậm bất thường. p99 phản ánh độ trễ mà 99% request không vượt qua, phù hợp hơn với hệ thống phê duyệt giao dịch cần đảm bảo trải nghiệm ổn định trong giờ cao điểm.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 13.249 ms, p99 19.357 ms, Recall@10 1.0, Catch@1% 0.8915, AUC 0.9796. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Vì exact search quét toàn bộ (tính khoảng cách tới mọi bản ghi), độ trễ tăng gần tuyến tính theo số bản ghi N. Tại quy mô PaySim hiện tại (N = 100.000 (tập con PaySim, `subset_rows` trong `data/paysim/paysim-stats.json`) dòng), p99 = 19,357 ms, nên ở quy mô này exact search vẫn đáp ứng SLO 25 ms. Giả định độ trễ tăng tuyến tính theo N, quy mô tối đa exact search còn đáp ứng được là N_max ≈ N × 25 / 19,357 ≈ 129.000 dòng. Vượt qua ngưỡng này, hệ thống bắt buộc phải chuyển sang ANN để giữ cam kết độ trễ.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`:

| Concurrency | QPS | p99 (ms) | Little's L |
|---:|---:|---:|---:|
| 8 | 2,364.3 | 7.49 | 7.99 |
| 16 | 2,378.7 | 16.29 | 16.01 |
| 32 | 2,365.3 | 35.57 | 32.05 |
| 64 | 2,258.7 | 78.86 | 64.15 |

Điểm bão hòa xuất hiện khoảng concurrency 8–16. QPS gần như không tăng khi concurrency tăng từ 8 lên 16, trong khi p99 tăng từ 7.49 ms lên 16.29 ms. Ở concurrency 32, p99 đã vượt 25 ms.

Kiểm `L=X*R` so với `conc`: tại concurrency 16, L = 2378.7 × 0.00673 ≈ 16.01, gần bằng concurrency đo được là 16.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: Không nên lấy 2,378.7 QPS làm công suất an toàn tuyệt đối vì đó là kết quả trong môi trường benchmark. Nếu lấy 70% throughput đo tại concurrency 8 làm công suất vận hành mục tiêu: QPS_safe = 2364.3 × 0.7 = 1655.01; Replicas = ⌈2000 / 1655.01⌉ = 2. Vì vậy, đề xuất tối thiểu 2 replica, sau đó load test lại trên môi trường triển khai thật.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (nguồn: `results/sweep.csv`, `results/state.json`). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 60.6 | 371.1 | 847.7 | `ef_search=20` | 0.9064 | 3,332.9 |
| pg-vchordrq | mặc định | 11.2 | 394.4 | 903.5 | `probes=10` | 0.9052 | 1,981.9 |
| qd-int8 | mặc định | 9.1 | 1,064.0 | 651.6 | `ef=32` | 0.9037 | 2,751.1 |

Lưu ý: dung lượng pgvector là `size_mb` của index; Qdrant sử dụng `disk_mb` từ `state.json`. Đây không phải phép so sánh hoàn toàn đồng nhất về phạm vi lưu trữ.

VectorChord so với HNSW (thời gian build và cái giá phải trả): Build VectorChord 11.2 giây, build HNSW 60.6 giây, VectorChord nhanh hơn khoảng 5.4 lần ở benchmark này. Đổi lại, tại recall khoảng 0.90, VectorChord có throughput 1,981.9 QPS, thấp hơn HNSW 3,332.9 QPS. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: `halfvec` sử dụng biểu diễn số thực 16-bit thay vì 32-bit, do đó phần dữ liệu vector lý thuyết giảm khoảng 50% dung lượng. QPS có thể tăng do giảm băng thông bộ nhớ và lượng dữ liệu cần xử lý. Tuy nhiên, hiện chưa có kết quả benchmark halfvec riêng nên chưa thể ghi một tỷ lệ cải thiện thực nghiệm.

**B2.** Ba lần đo lặp tại cấu hình `qd-int8, ef=64` (`results/sweep.csv`, c=8) ghi nhận QPS lần lượt 2,515.6; 2,501.9 và 2,798.9, recall 0.9467; 0.9467 và 0.9463. Lần 1 và 2 có `errors = 8` (bằng số client), lần 3 có `errors = 0`. Chênh lệch QPS giữa lần 1 và 2 khoảng 0.54%, còn lần 3 cao hơn lần thấp nhất khoảng 11.9%. Với ba lần đo này vẫn chưa đủ để ước lượng độ biến thiên ổn định hoặc xác định mức chênh lệch tối thiểu có ý nghĩa giữa các cấu hình. Không thể quy các request lỗi trong những lượt benchmark khác cho timeout nếu chưa đối chiếu log từng client và thời điểm phát sinh lỗi.

Các lượt ramp có dòng `NaN` và lỗi cần được phân tích riêng. Đặc biệt, cần kiểm tra quan hệ giữa lỗi khởi tạo client, thời điểm bắt đầu cửa sổ đo và trạng thái Qdrant sau build; chưa đủ bằng chứng để kết luận optimizer là nguyên nhân.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | exact | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 19.357 |
| HNSW | ef_search=5 | 0.4860 | 0.5006 | 0.8710 | 0.9635 | 1.609 |
| HNSW | ef_search=10 | 0.9643 | 1.0000 | 0.8719 | 0.9756 | 1.725 |
| HNSW | ef_search=20 | 0.9685 | 1.0000 | 0.8765 | 0.9764 | 1.741 |
| HNSW | ef_search=40 | 0.9733 | 1.0000 | 0.8807 | 0.9769 | 1.892 |
| HNSW | ef_search=100 | 0.9786 | 1.0000 | 0.8906 | 0.9793 | 1.998 |
| IVFFlat | probes=1 | 0.8819 | 1.0000 | 0.8915 | 0.9778 | 1.661 |
| IVFFlat | probes=2 | 0.9787 | 1.0000 | 0.8911 | 0.9796 | 1.932 |
| IVFFlat | probes=4 | 0.9989 | 1.0000 | 0.8915 | 0.9796 | 2.356 |
| IVFFlat | probes=8 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 3.104 |
| IVFFlat | probes=32 | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 7.558 |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: Thuật toán HNSW duy trì một hàng đợi ứng viên có kích thước tối đa bằng đúng `ef_search` trong quá trình duyệt đồ thị. Khi truy vấn yêu cầu k = 10 nhưng `ef_search = 5`, hàng đợi chỉ giữ tối đa 5 ứng viên, dẫn đến fill = 5 / 10 = 0,5 (đo được 0,5006). Hệ thống không ném ra exception hay cảnh báo nào mà chỉ âm thầm trả về thiếu bản ghi. Do đó trên production, việc giám sát số dòng thực tế trả về trên mỗi truy vấn (row count / fill rate) là bắt buộc, thay vì chỉ dựa vào HTTP status code hay mã lỗi database.
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: So sánh HNSW `ef_search=5` với `ef_search=100`: recall tăng từ 0.4860 lên 0.9786, catch@1% tăng từ 0.8710 lên 0.8906. So sánh IVFFlat `probes=1` với `probes=4`: recall tăng từ 0.8819 lên 0.9989, catch@1% giữ nguyên 0.8915. Điều này cho thấy recall và khả năng phát hiện gian lận không đồng biến tuyệt đối. Tăng khả năng tìm kiếm hàng xóm gần nhất không nhất thiết tạo ra mức tăng tương ứng trong catch@1%. Recall@10 và Catch@1% đo hai khía cạnh khác nhau: Recall@10 chỉ đánh giá mức trùng khớp hình học (tỉ lệ tìm lại đúng 10 láng giềng gần nhất so với exact search), còn Catch@1% đo hiệu quả nghiệp vụ: khả năng điểm rủi ro từ k-NN xếp được giao dịch gian lận thật lên trên ngưỡng false-positive 1%. Với IVFFlat, khi tăng `probes`, recall tăng rõ rệt nhưng catch@1% gần như đứng yên, chứng tỏ các láng giềng ở biên bị bỏ sót khi probes thấp không làm thay đổi đáng kể tỉ lệ phiếu bầu gian lận: cụm láng giềng lõi đã đủ đại diện để phân loại đúng nhãn giao dịch.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: Exact search có recall tuyệt đối nhưng p99 là 19.357 ms. HNSW `ef_search=100` có recall 0.9786 và p99 1.998 ms. Ở quy mô 100 triệu giao dịch, ANN có lợi thế về khả năng mở rộng vì không cần quét toàn bộ vector cho mỗi truy vấn. Tuy nhiên, cần benchmark trên quy mô tương ứng trước khi khẳng định mức tiết kiệm thực tế.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Phân tích trường `fraud_rate_by_week` trong `data/paysim/paysim-stats.json` cho thấy tỉ lệ gian lận biến động mạnh theo từng tuần (từ mức 0,149% ở tuần 1 lên 2,815% ở tuần 4). Khi phân phối nhãn thay đổi nhanh như vậy (concept drift), các vector lịch sử nằm quá lâu trong index sẽ phản ánh sai xác suất rủi ro hiện tại và gây nhiễu phiếu bầu láng giềng. Từ tốc độ biến động này, hệ thống cần luật độ tươi: cửa sổ trượt đề xuất chỉ giữ vector giao dịch trong 4 tuần gần nhất, kèm tác vụ nền định kỳ xóa các vector quá hạn để hạn chế ảnh hưởng của dữ liệu cũ đến độ chính xác của bộ phân loại. Đây là đề xuất thiết kế cần được kiểm chứng thêm bằng benchmark theo thời gian.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 10% | post-filter | 0.385 | 0.3670 | 1.934 | 0 | HNSW |
| 10% | iterative-strict | 1.000 | 0.9087 | 2.592 | 0 | HNSW |
| 10% | iterative-relaxed | 1.000 | 0.9140 | 2.679 | 0 | HNSW |
| 10% | exact-btree | 1.000 | 1.0000 | 19.078 | 0 | B-tree |
| 10% | rls | 0.385 | 0.3670 | 5.541 | 0 | HNSW |
| 10% | rls-iterative | 1.000 | 0.9087 | 6.219 | 0 | HNSW |
| 10% | qdrant | 1.000 | 0.9933 | 4.955 | 0 | Filtered HNSW |
| 1% | post-filter | 0.049 | 0.0480 | 1.836 | 0 | HNSW |
| 1% | iterative-strict | 1.000 | 0.9007 | 27.868 | 0 | HNSW |
| 1% | iterative-relaxed | 1.000 | 0.9347 | 7.069 | 0 | HNSW |
| 1% | exact-btree | 1.000 | 1.0000 | 3.751 | 0 | B-tree |
| 1% | rls | 0.049 | 0.0480 | 5.476 | 0 | HNSW |
| 1% | rls-iterative | 1.000 | 0.9007 | 29.975 | 0 | HNSW |
| 1% | qdrant | 1.000 | 1.0000 | 4.236 | 0 | Payload exact |
| 0.2% | post-filter | 1.000 | 1.0000 | 2.009 | 0 | B-tree |
| 0.2% | iterative-strict | 1.000 | 1.0000 | 2.169 | 0 | B-tree |
| 0.2% | iterative-relaxed | 1.000 | 1.0000 | 2.066 | 0 | B-tree |
| 0.2% | exact-btree | 1.000 | 1.0000 | 2.073 | 0 | B-tree |
| 0.2% | rls | 1.000 | 1.0000 | 5.955 | 0 | B-tree |
| 0.2% | rls-iterative | 1.000 | 1.0000 | 7.007 | 0 | B-tree |
| 0.2% | qdrant | 1.000 | 1.0000 | 3.466 | 0 | Payload exact |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: Công thức fill kỳ vọng khi lọc sau index (post-filter): fill_kỳ vọng ≈ min(1, `ef_search` × tỉ lệ chi nhánh / k). Đối chiếu `results/branch.csv`: tại các chi nhánh tỉ lệ lớn, fill đo được bám sát công thức (chi nhánh 10% (tỉ lệ thực 0,0978): kỳ vọng 40 × 0,0978 / 10 ≈ 0,39, đo được 0,385; chi nhánh 1% (tỉ lệ thực 0,0104): kỳ vọng 40 × 0,0104 / 10 ≈ 0,042, đo được 0,049). Tuy nhiên, tại chi nhánh nhỏ nhất 0,2%, fill đo được là 1,0, trái ngược hoàn toàn với dự đoán. Cột `plan` cho thấy planner của PostgreSQL đã bỏ index HNSW và chuyển sang `btree bitmap + sort`, vì với tập con quá nhỏ, quét chính xác toàn bộ tập con rẻ hơn và đảm bảo trả về đủ k dòng. Vì sao kiểm thử "0 dòng lạ" chưa đủ: 0 bản ghi sai chi nhánh chỉ chứng minh không rò rỉ dữ liệu, nhưng không đảm bảo tính đầy đủ. Một truy vấn bị tụt fill (chỉ trả về 2–3 dòng thay vì 10) vẫn đạt "0 dòng lạ" nhưng đã làm giảm chất lượng suy luận của mô hình.
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: Tại chi nhánh nhỏ nhất (0.2%), planner chọn `btree bitmap + sort` cho cả post-filter, iterative-strict và iterative-relaxed. Tại chi nhánh 1%, exact-B-tree đạt recall 1.0, fill 1.0, p99 3.751 ms, trong khi iterative-relaxed có p99 7.069 ms. Điều này cho thấy exact-B-tree có thể phù hợp hơn ANN khi phạm vi dữ liệu sau lọc rất nhỏ. Luật chọn đường đề xuất: chi nhánh rất nhỏ ưu tiên exact-B-tree; chi nhánh trung bình benchmark giữa exact-B-tree và iterative ANN; chi nhánh lớn cân nhắc HNSW với iterative scan; luôn kiểm tra execution plan thay vì áp dụng một index cho tất cả tỷ lệ dữ liệu.
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: Tại chi nhánh 1%, iterative-strict recall 0.9007, p99 27.868 ms; iterative-relaxed recall 0.9347, p99 7.069 ms. Iterative-relaxed có recall cao hơn và p99 thấp hơn trong lần benchmark này. Cần sắp xếp lại kết quả bên ngoài vì thứ tự trả về từ quá trình iterative scan có thể không còn đảm bảo thứ tự khoảng cách toàn cục sau khi tiếp tục lấy thêm ứng viên.
- **C4.** Kết quả `leak` (`results/leak-20261208-103156.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| Analyst + SET LOCAL branch | 1,864 | 0 | Đường an toàn |
| Quên đặt branch | 0 | 0 | Fail-closed |
| Pool giữ session context | 17,605 | 17,605 | Rò rỉ session |
| View security_invoker=false | 180,000 | 178,136 | Bỏ qua RLS |
| View security_invoker=true | 1,864 | 0 | Đã sửa |
| Hàm SECURITY DEFINER | 10 | 8 | Rò rỉ top-k |
| Hàm SECURITY INVOKER | 2 | 0 | Đã sửa |
| Role BYPASSRLS | 180,000 | 178,136 | Có quyền vượt RLS |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4:
  1. Connection pool: dùng `SET LOCAL` trong transaction, bảo đảm context không tồn tại xuyên request; kiểm thử hai request liên tiếp trên cùng connection.
  2. View: sử dụng `security_invoker=true`; kiểm thử bằng role analyst và branch khác nhau.
  3. Function: ưu tiên `SECURITY INVOKER`, tránh thực thi truy vấn top-k bằng quyền owner; kiểm tra kết quả bằng nhiều role.
  4. BYPASSRLS: hạn chế role này cho dịch vụ đặc quyền, audit mọi lần sử dụng và không cấp cho tài khoản ứng dụng thông thường.

  Lưu ý: việc thử nghiệm role BYPASSRLS cho kết quả lộ dữ liệu là hành vi đúng theo thiết kế quyền của role, không phải một bản sửa đã hoàn thành.
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: Qdrant phải sử dụng payload filter theo `branch_id` trong chính truy vấn vector, không chỉ lọc kết quả sau khi trả về. Cái giá là phải duy trì payload index và thực hiện lọc trong quá trình tìm kiếm, có thể ảnh hưởng throughput, độ trễ và chi phí bộ nhớ. Trong kết quả đo: chi nhánh 10% filtered HNSW, recall 0.9933; chi nhánh 1% payload-index exact scan, recall 1.0; chi nhánh 0.2% payload-index exact scan, recall 1.0. Đây là minh chứng cho việc Qdrant có thể thay đổi đường tìm kiếm theo kích thước tập dữ liệu sau filter.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: lượt có QPS cao nhất trong 3 lượt race `qd-int8`, `ef=64`: `2026-12-08 15:35:23, 2A202603591, qd-int8, ef=64, qps 3022.9, p99_ms 10.9, recall 0.947, ghosts 0, write_ratio 0.996, slo_met False, failed no_errors, score 0.0` (`results/race-2A202603591-qd-int8-20261208-153523.json`). Cả 3 lượt đều trượt đúng điều kiện `no_errors` (16 lỗi `client ready after the measurement window started`), năm điều kiện còn lại đều đạt

`insert_lag_p99_s`: 0.11 s · `erasure_lag_p99_s`: 0.084 s · `write_ratio`: 0.996

Kết quả churn (nguồn: `results/churn-pg-hnsw-20261208-105430.json`, `results/churn-qd-int8-20261208-144116.json`):

| Chỉ số | pg-hnsw | qd-int8 |
|---|---:|---:|
| QPS | 2,329.1 | 2,466.4 |
| p99 (ms) | 16.97 | 6.76 |
| Recall sau churn | 0.9534 | 0.9490 |
| Insert lag p99 (s) | 2.580 | 0.097 |
| Erasure lag p99 (s) | 2.539 | 0.076 |
| Errors | 0 | 0 |
| Ghost hits | 0 | 0 |
| Maintenance (s) | 34.14 | 0.27 |

Năm câu giải thích, mỗi câu liên hệ số đo Phần A–C:
1. Năng lực tải và đầu gối: `ramp.csv` cho thấy từ 8 lên 16 client, QPS chỉ tăng từ 2,364.3 lên 2,378.7 (khoảng 0.61%), trong khi p99 tăng từ 7.49 ms lên 16.29 ms; vì vậy 16 client đã nằm sát vùng đầu gối tải, còn ở 32 client p99 tăng lên 35.57 ms và vượt ngân sách tra vector 25 ms ở Phần A.
2. Đánh đổi recall–QPS: `sweep.csv` cho thấy ở cấu hình đạt recall tối thiểu khoảng 0.90, pg-hnsw với `ef_search=20` đạt recall 0.9064 và 3,332.9 QPS, trong khi qd-int8 với `ef=32` đạt recall 0.9037 và 2,751.1 QPS; khi tăng độ sâu tìm kiếm, cần đánh giá recall tăng thêm có xứng đáng với throughput giảm hay không, thay vì chỉ chọn cấu hình có QPS cao nhất.
3. Tài nguyên máy khi bão hòa: phép đo `server_cores` đạt khoảng 3.99 khi pg-hnsw bão hòa, cho thấy tải truy vấn đã sử dụng gần 4 lõi CPU; kết quả này phù hợp với quan sát ở `ramp.csv` rằng tăng concurrency sau vùng 8–16 không còn làm QPS tăng tương ứng mà chủ yếu làm p99 cao hơn. (Nguồn: trường `server_cores` trong tệp JSON benchmark pg-hnsw tương ứng.)
4. Ảnh hưởng của lọc chi nhánh: `branch.csv` cho thấy post-filter tại chi nhánh 1% chỉ đạt fill 0.049 và recall 0.0480, trong khi iterative-relaxed đạt fill 1.000 và recall 0.9347; vì vậy hiệu năng race không thể đánh giá tách rời yêu cầu lọc `branch_id`, và cấu hình production phải bảo đảm đủ kết quả sau lọc mà vẫn không có `foreign_rows`.
5. Độ sẵn sàng của client và tính hợp lệ race: thời gian khởi động client khoảng 2.5 giây nằm rất sát cửa sổ chuẩn bị 3 giây; nếu client chưa sẵn sàng trước khi cửa sổ đo bắt đầu thì race ghi nhận lỗi `client ready after the measurement window started`, giải thích vì sao lượt qd-int8 đạt 3,022.9 QPS, p99 10.9 ms, recall 0.947 nhưng vẫn có `slo_met=False` do 16 lỗi client. Cần tăng thời gian warm-up hoặc chờ đủ tín hiệu ready trước khi bắt đầu đo, rồi chạy lại race để có kết quả hợp lệ.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Quyết định kiến trúc đề xuất:** Chọn PostgreSQL + pgvector (HNSW) làm kiến trúc chính cho giai đoạn triển khai đầu; chưa đưa Qdrant vào đường xử lý phê duyệt production. Lý do chính là dữ liệu giao dịch, metadata, quyền chi nhánh và vector có thể được quản lý trong cùng nền tảng PostgreSQL, giúp áp dụng RLS và kiểm soát giao dịch nhất quán. Trong `sweep.csv`, pg-hnsw tại `ef_search=20` đạt recall 0.9064 và 3,332.9 QPS. Tuy nhiên, đây là các phép đo khác nhau và chưa chứng minh cấu hình production đạt mọi SLO cùng lúc. Qdrant có kết quả churn tốt hơn về độ trễ ghi/xóa (insert lag p99 0.097 s, erasure lag p99 0.076 s, không lỗi và không ghost hit), nhưng race hiện tại chưa đạt `no_errors`, đồng thời Qdrant cần một lớp phân quyền và kiểm soát `branch_id` độc lập với RLS của PostgreSQL. Có thể đánh giá lại Qdrant sau khi hoàn thành race hợp lệ và kiểm thử bảo mật xuyên hệ thống.

1. **Loại thông tin theo Điều 4 Thông tư 09/2020/TT-NHNN.** Dữ liệu giao dịch gắn với khách hàng được xếp ít nhất là thông tin cá nhân theo khoản 3, vì định nghĩa này nêu rõ thông tin định danh khách hàng và thông tin về giao dịch. Đồng thời, đề xuất của hệ thống là xếp dữ liệu giao dịch thẻ, dữ liệu định danh và vector liên kết khách hàng vào nhóm thông tin bí mật theo khoản 4 nếu quy chế của tổ chức quy định đây là thông tin hạn chế tiếp cận. Như vậy, trong thiết kế này nên áp dụng cả hai nhãn: thông tin cá nhân theo bản chất dữ liệu và thông tin bí mật theo chính sách phân quyền nội bộ. Khi đã được phân loại là thông tin bí mật, tài sản thông tin phải được mã hóa hoặc có biện pháp bảo vệ tương đương trong quá trình tạo lập, trao đổi và lưu trữ theo Điều 8 khoản 3.
2. **Cấp độ hệ thống theo Điều 5.** Cần xác định chính xác đây là hệ thống cung cấp dịch vụ trực tuyến cho khách hàng hay một hệ thống backend nội bộ hỗ trợ nhân viên/nghiệp vụ phê duyệt. Nếu đây là thành phần backend nội bộ, nhưng phục vụ khách hàng và yêu cầu vận hành 24/7, không chấp nhận dừng không có kế hoạch trước, thì đáp ứng tiêu chí cấp độ 3 tại khoản 4 điểm c. Nếu hệ thống xử lý hoặc lưu trữ dữ liệu của từ 10 triệu khách hàng trở lên, hệ thống đáp ứng tiêu chí cấp độ 4 tại khoản 5 điểm b, bất kể đã đáp ứng tiêu chí cấp độ 3 hay chưa. Số lượng 95.000 vector trong benchmark không chứng minh hệ thống có dưới 10 triệu khách hàng; cần đếm số khách hàng trong phạm vi hệ thống thực tế.
3. **Kết luận cấp độ có điều kiện.** Với thông tin hiện có của lab, chưa có bằng chứng xác nhận yêu cầu vận hành 24/7 hoặc số lượng khách hàng thực tế. Vì vậy, chưa thể kết luận cấp độ chính thức. Đề xuất giả định thiết kế để lập kế hoạch là cấp độ 3 nếu backend phục vụ quy trình phê duyệt liên tục 24/7 và phạm vi dữ liệu dưới 10 triệu khách hàng; phải nâng đánh giá lên cấp độ 4 nếu đạt ngưỡng 10 triệu khách hàng. Nếu có nhiều hệ thống thành phần, áp dụng khoản 7 Điều 5: cấp độ chung lấy theo cấp độ cao nhất trong các thành phần cấu thành.
4. **Cô lập chi nhánh và quyền truy cập.** Các kiểm thử leak phát hiện rò rỉ khi pool giữ session context (17.605 dòng khác chi nhánh), view `security_invoker=false` (178.136 dòng khác chi nhánh) và hàm `SECURITY DEFINER` (8 dòng khác chi nhánh). Vì vậy, production phải dùng transaction-scoped context (`SET LOCAL`), view `security_invoker=true`, ưu tiên `SECURITY INVOKER`, hạn chế `BYPASSRLS` và có kiểm thử CI cho từng đường truy cập. Nếu sau này bổ sung Qdrant, bắt buộc lọc `branch_id` ngay trong vector query và kiểm thử quyền độc lập.
5. **Xóa dữ liệu, vận hành và rollback.** Churn cho thấy pg-hnsw có insert lag p99 2.580 s và erasure lag p99 2.539 s, trong khi qd-int8 lần lượt là 0.097 s và 0.076 s; đây là độ trễ kỹ thuật của bài đo, không phải thời hạn pháp lý. Quy trình xóa phải bao phủ vector, payload, metadata, cache, bản sao và các bản ghi liên quan; đồng thời phải đối chiếu nghĩa vụ lưu trữ hồ sơ giao dịch theo quy định chuyên ngành trước khi xóa. Cần có backup/restore, audit, giám sát, kiểm thử khôi phục và kế hoạch rollback về engine cũ; hiện chưa có số đo RTO rollback nên không cam kết thời gian cụ thể.

**Giới hạn bằng chứng:** Benchmark hiện mới ở quy mô khoảng 95.000 vector; chưa có race hợp lệ đạt `no_errors`, chưa kiểm chứng ở quy mô 100 triệu giao dịch và chưa có thử nghiệm production. Các lựa chọn trên là quyết định kiến trúc đề xuất cho giai đoạn đầu, không phải kết luận chứng nhận tuân thủ hay bảo đảm hiệu năng production.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: **Công cụ đã sử dụng:** ChatGPT được sử dụng để hướng dẫn thực hiện Lab 21, giải thích các khái niệm kỹ thuật như SLO, p99, ANN, HNSW, IVFFlat, RLS, Qdrant và hỗ trợ phân tích, trình bày kết quả benchmark trong báo cáo. Claude Code (Claude Opus) dùng để chạy các lệnh `lab.py` (churn, sweep, race), chẩn đoán lỗi kết nối `localhost` (dùng `PGHOSTADDR=127.0.0.1`) và lỗi client khởi động muộn khi chạy 16 client, đối chiếu số trong bản nháp với `results/` và chép bản nháp vào báo cáo. 

**Phần tự kiểm tra:** Tự đối chiếu các số liệu trong báo cáo với những tệp kết quả thực nghiệm trong thư mục `results/`, bao gồm `sweep.csv`, `ramp.csv`, `fraud.csv`, `branch.csv`, `leaderboard.csv` và các tệp JSON tương ứng. Kiểm tra lại các phép tính QPS, p99, Recall@10, Catch@1%, fill rate, số replica và các kết quả kiểm thử RLS. Những nhận xét về hiệu năng và lựa chọn kiến trúc được đối chiếu với số liệu thực nghiệm, không chỉ dựa trên nội dung AI gợi ý.

**Trách nhiệm:** Người thực hiện tự kiểm tra, đánh giá và chịu trách nhiệm về nội dung cũng như kết quả được trình bày trong báo cáo.
