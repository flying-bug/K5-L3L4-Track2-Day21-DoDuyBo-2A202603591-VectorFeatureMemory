# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đỗ Duy Bộ · MSSV: 2A202603591 · Mã học viên (`--team`): _(điền)_

Máy đo: CPU _(điền)_, số lõi _(điền)_, RAM _(điền)_, hệ điều hành _(điền)_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _(điền)_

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

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): p50 13.249 ms, p99 19.357 ms, Recall@10 1.0, Catch@1% 0.8915, AUC 0.9796. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Ở quy mô dữ liệu PaySim hiện tại, exact search vẫn có thể đáp ứng ngân sách 25 ms p99. Chưa thể xác định chính xác ngưỡng số lượng giao dịch mà ANN bắt buộc phải sử dụng vì benchmark hiện tại chưa có phép đo exact search trên nhiều quy mô dữ liệu. Khi số lượng vector tăng, cần đo lại chi phí quét toàn bộ, bộ nhớ và p99 trước khi quyết định chuyển sang ANN.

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

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `qd-int8, ef=64`): QPS 2,515.6 và 2,501.9, recall 0.9467 và 0.9467. Đây mới là hai lần đo, không phải ba lần. Chênh lệch QPS khoảng 0.54%. Khác biệt tối thiểu đáng tin giữa hai cấu hình: chưa thể kết luận vì chưa có đủ ba lần lặp và thống kê biến thiên.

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

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: Ở HNSW `ef_search=5`, fill chỉ đạt 0.5006. Điều này cho thấy truy vấn không lấy đủ số lượng láng giềng yêu cầu. Không nên mặc định coi đây là một exception. Đây là vấn đề chất lượng kết quả cần được theo dõi qua: fill rate, recall@k, số kết quả trả về trên mỗi request, tỷ lệ truy vấn thiếu kết quả.
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: So sánh HNSW `ef_search=5` với `ef_search=100`: recall tăng từ 0.4860 lên 0.9786, catch@1% tăng từ 0.8710 lên 0.8906. So sánh IVFFlat `probes=1` với `probes=4`: recall tăng từ 0.8819 lên 0.9989, catch@1% giữ nguyên 0.8915. Điều này cho thấy recall và khả năng phát hiện gian lận không đồng biến tuyệt đối. Tăng khả năng tìm kiếm hàng xóm gần nhất không nhất thiết tạo ra mức tăng tương ứng trong catch@1%.
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: Exact search có recall tuyệt đối nhưng p99 là 19.357 ms. HNSW `ef_search=100` có recall 0.9786 và p99 1.998 ms. Ở quy mô 100 triệu giao dịch, ANN có lợi thế về khả năng mở rộng vì không cần quét toàn bộ vector cho mỗi truy vấn. Tuy nhiên, cần benchmark trên quy mô tương ứng trước khi khẳng định mức tiết kiệm thực tế.
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Chưa có dữ liệu đánh giá theo tuần. Vì vậy, chưa thể định lượng độ trôi. Về thiết kế, cần đo recall, catch@1%, precision và AUC theo từng cửa sổ thời gian. Luật độ tươi cần quy định thời gian lưu giữ, thời gian cập nhật vector và việc loại bỏ giao dịch đã hết thời hạn sử dụng.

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

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: Với `ef_search=40`: chi nhánh 10% kỳ vọng khoảng 40 × 0.1 = 4 kết quả; chi nhánh 1% kỳ vọng khoảng 40 × 0.01 = 0.4 kết quả; chi nhánh 0.2% kỳ vọng khoảng 40 × 0.002 = 0.08 kết quả. Đây là ước lượng đơn giản theo tỷ lệ phân bố, không phải cam kết số lượng kết quả của HNSW. Số đo post-filter: chi nhánh 10% fill 0.385; chi nhánh 1% fill 0.049; chi nhánh 0.2% fill 1.000. Không thể dùng kiểm thử `foreign_rows=0` để kết luận toàn bộ hệ thống an toàn. Một truy vấn không trả dữ liệu lạ trong một lần thử không chứng minh mọi đường truy cập, mọi session và mọi role đều được cô lập đúng.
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

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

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

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. HNSW đạt 2,329.1 QPS và p99 16.97 ms trong bài thử churn.
2. Qdrant INT8 đạt 2,466.4 QPS và p99 6.76 ms, tốt hơn về độ trễ trong lần đo này.
3. Recall sau churn của HNSW là 95.34%, còn Qdrant là 94.90%.
4. Qdrant có insert lag p99 0.097 giây, thấp hơn HNSW 2.580 giây.
5. HNSW cần 34.14 giây VACUUM, trong khi Qdrant cần 0.27 giây optimizer.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): Kết hợp Postgres và Qdrant là một phương án đáng đánh giá thêm, nhưng chưa đủ dữ liệu để kết luận tốt hơn triển khai pgvector đơn thuần.

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): Qdrant INT8 đạt 2,466.4 QPS, p99 6.76 ms trong churn; recall 0.9490. Tại chi nhánh 1%, Qdrant đạt recall 1.0, fill 1.0 và p99 4.236 ms.
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): Postgres sử dụng RLS, `SET LOCAL`, view `security_invoker=true` và function `SECURITY INVOKER`. Các đường rò session, view và function đã được kiểm thử. Role BYPASSRLS vẫn cần kiểm soát đặc biệt.
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): Đã đo được erasure lag p99 0.076 giây trên Qdrant và 2.539 giây trên HNSW. Tuy nhiên, cần đối chiếu thời hạn pháp lý và xác định rõ phạm vi xóa gồm dữ liệu gốc, vector, bản sao lưu và log. Chưa đủ tài liệu để ghi điều khoản pháp luật chính xác.
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): Cần xác định cấp độ hệ thống, phân loại thông tin, mã hóa, sao lưu, khôi phục, nhật ký và tài khoản dịch vụ. Chưa có tài liệu triển khai để xác nhận các biện pháp đã thực hiện.
5. **Rollback** (cách quay lại và thời gian): Cần có kế hoạch chuyển lại engine cũ, duy trì đồng bộ dữ liệu, kiểm thử quyền truy cập và xác nhận khả năng truy vấn trước khi hoàn tất rollback. Chưa có số đo thời gian rollback.
6. **Giới hạn của bằng chứng**: Benchmark mới ở quy mô 95.000 vector, môi trường đo cụ thể; chưa chứng minh khả năng chịu tải 100 triệu giao dịch, chưa có kết quả race và chưa có kiểm thử trên máy khác.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
