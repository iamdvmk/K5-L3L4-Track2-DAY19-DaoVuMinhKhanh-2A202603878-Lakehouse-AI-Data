# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Đào Vũ Minh Khánh
- MSSV: 2A202603878
- Lớp: L3B
- Repo bài nộp: https://github.com/iamdvmk/K5-L3L4-Track2-DAY19-DaoVuMinhKhanh-2A202603878-Lakehouse-AI-Data
- Commit được nộp: 5bbdb76
- Python, hệ điều hành và phiên bản dependency thực tế: python 3.13.17, hệ điều hành window, pytest 8.4.2

## 2. Tóm tắt cách làm

- Ghim manifest (M1): gắn chunk_hash = compute_chunk_hash(text) (SHA-256 của text đã strip) cho chunk v1. Sau đó append_rows để có snap_v1, rồi build_run_manifest ghi run_manifest.json ra đĩa. Manifest ghim snapshot_id cùng model, dimension 64, prompt_version và index_version.
- Đọc snapshot: cập nhật v2 bằng replace_rows_by_key để có snap_v2. Đọc lại manifest từ đĩa, không lấy từ biến trong bộ nhớ, rồi đọc read_rows(snapshot_id=...). Đọc latest để thấy current_snapshot_id vẫn là v2, nghĩa là bảng không bị rollback.
- M2: DirectPathTableReader đọc được 8 dòng nhưng write_rows báo PermissionError. Ghi qua catalog thì có dòng thứ 9 và snapshot mới.
- Xóa logic/vật lý (M3): chunk thu hồi được append ở commit riêng nên nằm trong file data riêng. Quá trình có ba bước: logical_delete chỉ ẩn chunk khỏi latest -> expire_snapshots(keep_last=1) bỏ snapshot cũ khỏi metadata (đọc lại sẽ báo KeyError), nhưng file vẫn còn trên đĩa -> Chỉ remove_orphan_files mới thực sự xóa file.
- Vector theo hash (M4): khóa là (chunk_hash, model_id, dimension). Hàm giữ nguyên mọi hàng cũ và chỉ embed khóa chưa có. Kết quả là 8, 2 và 8 lần gọi, tổng 18 hàng, có cả 64d lẫn 128d.
- M5: partition bucket(4, depot_id) và truncate(2, region), mỗi depot append một lần nên có 4 file. Lọc HN / HN-CG thì bỏ qua 3 file.
- Checkpoint: CP1–CP5 đạt, S1 chưa làm.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

**Hàm đã làm:** `build_run_manifest`, `run_time_travel_proof` trong `lab/src/template.py`
**Commit:** `bcb6bf2` — `CP1`
**Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → `2 passed, 8 deselected in 0.28s`
**Log:** `lab/results/pytest-core.txt`; manifest: `lab/results/run_manifest.json`

#### Cách làm
Tạo catalog/bảng → nạp v1 → ghi manifest → cập nhật v2 → đọc manifest từ đĩa → time travel → kiểm current snapshot

#### Kết quả quan sát

| Đại lượng | Giá trị |
|---|---|
| snap_v1 | 1001 |
| snap_v2 | 1002 |
| Text CHUNK-COD-01A tại snap_v1 | Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi. |
| Text CHUNK-COD-01A tại latest | Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026. |
| current_snapshot sau khi time travel | 1002 |
| Số chunk_hash ở snapshot cũ | 8 |

Nội dung `run_manifest.json`:
```
{
  "run_id": "run-001",
  "table_name": "logix.policy_chunks",
  "snapshot_id": 1001,
  "model_id": "Qwen3-Embedding-0.6B-LocalZeroKey",
  "dimension": 64,
  "prompt_version": "ops-assistant-v2.3",
  "index_version": "cosine-mrl64-v1"
}
```

#### Giải thích
1. Manifest ghim thông tin về phiên bản và cấu hình xử lý của dữ liệu được trỏ đến, và cần đủ cả snapshot + model + dimension + prompt + index là để tái tạo lại câu trả lời cũ của AI cho v1.
2. Đọc manifest từ file trên đĩa thay vì dùng biến trong bộ nhớ là bởi vì trong thực tế, người truy lại lượt chạy là một tiến trình khác vào thời điểm khác, họ chỉ có file manifest đã lưu, không có biến trong bộ nhớ.
3. Dựa vào số current_snapshot ở bảng trên: time travel khác rollback_to_snapshot ở điểm là time_travel là chỉ đọc lại dũ liệu cũ, còn hệ thống vẫn đang sử dụng dữ liệu mới thay vì quay về dùng lại dữ liệu cũ, đọc snapshot 1001 nhưng current vẫn là 1002.

#### Giới hạn / khó khăn
Engine mô phỏng bằng JSON, không phải bảng Iceberg thật

### M2 — Direct Path và Catalog

**Hàm đã làm:** `run_direct_vs_catalog_drill` trong `lab/src/template.py`
**Commit:** `ff95c88` — `CP2`
**Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q` → `1 passed, 9 deselected in 0.26s`
**Log:** `lab/results/pytest-core.txt`

#### Cách làm
Nạp 8 chunk v1 qua catalog -> snap_before → tạo DirectPathTableReader trỏ thẳng vào file metadata hiện tại, chỉ đọc được → Thử ghi trực tiếp -> engine phải từ chối → Ghi qua catalog: thêm 1 chunk -> snapshot mới

#### Kết quả quan sát

| Đại lượng | Giá trị |
|---|---|
| direct_read_count | 8 |
| direct_write_blocked | True (lỗi bắt được: PermissionError) |
| catalog_count_after_write | 9 |
| Snapshot trước / sau khi ghi qua catalog | 1001 → 1002 |
| Reader cũ đọc lại sau khi catalog ghi | 8 dòng |

#### Giải thích
1. Direct path chỉ được đọc là vì DirectPathTableReader giống iceberg_scan(path) trong DuckDB: nó đọc một file metadata cố định. Nếu cho phép ghi kiểu này, hai writer có thể cùng tạo metadata mới mà không ai kiểm tra phiên bản, và cập nhật của một bên sẽ bị mất. Ví dụ nếu team 1 cập nhật policy_chunks trước và được chấp nhận thì khi team 2 cập nhật sau cũng được chấp nhận thì cập nhật của team 1 sẽ bị mất.
2. Catalog giữ con trỏ đến metadata hiện hành kèm số version. Lúc commit, nó chạy compare_and_swap: nếu version đã bị người khác tăng lên thì báo lỗi Optimistic concurrency conflict, nếu khớp thì thay file catalog nguyên tử bằng os.replace (có khóa writer).
3. Reader cũ vẫn thấy 8 dòng trong khi catalog đã có 9 là vì reader được tạo từ table.metadata_path trước khi ghi chunk thứ 9. Nếu reader muốn thấy dữ liệu mới thì phải hỏi catalog để lấy con trỏ mới.

#### Giới hạn
Khóa writer + os.replace trên filesystem cục bộ là mô phỏng

### M3 — Delete-But-Still-There

**Hàm đã làm:** `run_delete_but_still_there_drill` trong `lab/src/template.py`
**Commit:** `18cd463` — `CP3`
**Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q` → `2 passed, 8 deselected in 0.69s`
**Log:** `lab/results/pytest-core.txt`

#### Cách làm
 Chunk thu hồi phải append ở commit riêng là để lưu vết; gọi 3 thao tác theo thứ tự nạp corpus xong xóa và tạo snapshot mới, kiểm xem file còn trong snapshot hiện tại và cũ không.

#### Kết quả quan sát
Snapshot trước delete: 1002 · sau delete: 1003 · file thu hồi: `data/part-4e981d83fb.jsonl`

| Sau bước | Latest có chunk? | Snapshot 1002 đọc được? | File thu hồi còn trên đĩa? |
|---|---|---|---|
| logical_delete | False | True | True |
| expire_snapshots(keep_last=1) | False | False (lỗi: `KeyError`) | True |
| remove_orphan_files | False | False | False |

Snapshot bị expire: 1001, 1002 · File bị xóa: `data/part-4e981d83fb.jsonl`

#### Giải thích
1. Sau `logical_delete`, `CHUNK-RECALL-01` biến mất khỏi snapshot hiện hành (`1003`) nhưng dữ liệu vẫn còn "lộ" vì thao tác xóa logic chỉ tạo snapshot mới bỏ tham chiếu tới file thu hồi, không sửa snapshot cũ (`1002`) và không xóa file vật lý `data/part-4e981d83fb.jsonl` trên đĩa. Liên hệ M1: bất kỳ `run_manifest.json` nào đang ghim snapshot `1002` vẫn có thể time travel để đọc lại nguyên vẹn chunk thu hồi. Do đó với dữ liệu bắt buộc gỡ bỏ (pháp lý, PII, chính sách thu hồi), chỉ xóa logic là chưa đủ.
2. `expire_snapshots(keep_last=1)` chỉ gỡ các snapshot cũ (`1001`, `1002`) khỏi metadata của bảng, nên truy vấn qua catalog bằng `read_rows(snapshot_id=1002)` bị chặn và ném `KeyError`; tuy nhiên file vật lý `data/part-4e981d83fb.jsonl` vẫn nằm trên đĩa (người có quyền truy cập trực tiếp storage vẫn đọc được). Chỉ khi chạy `remove_orphan_files()`, engine mới quét các file trong `data/` không còn được snapshot sống nào (`1003`) tham chiếu rồi xóa thật khỏi ổ đĩa (`unlink`).
3. Phải append `CHUNK-RECALL-01` ở một commit riêng để chunk này nằm trong một data file tách biệt (`data/part-4e981d83fb.jsonl`). Nhờ vậy, khi xóa logic, snapshot `1003` loại hẳn manifest của file này và sau khi `expire_snapshots`, nó không còn bị snapshot nào tham chiếu nên trở thành file mồ côi để `remove_orphan_files()` xóa được. Nếu `CHUNK-RECALL-01` nằm chung file với 8 chunk khác còn đang dùng, `logical_delete` chỉ ghi thêm file `position_deletes`, còn file data gốc vẫn được snapshot `1003` tham chiếu nên sẽ không bị xóa vật lý (trong thực tế cần rewrite/compaction file data trước rồi mới expire và xóa orphan).
4. Tồn tại sự đánh đổi trực tiếp giữa khả năng tái lập ở M1 và yêu cầu xóa thật dữ liệu ở M3: sau khi `expire_snapshots` và `remove_orphan_files`, hệ thống không thể time travel về các snapshot đã hết hạn (`1001`, `1002`), nên mọi `run_manifest.json` ghim các snapshot đó sẽ không còn tái lập được dữ liệu đầu vào cũ. Trong thực tế, cần quy định rõ chính sách lưu giữ (retention) giữa nhu cầu audit/tái lập AI và nghĩa vụ xóa vật lý dữ liệu thu hồi.

#### Giới hạn
Ở bài này, chunk thu hồi nằm riêng một file.

### M4 — Hash-Keyed Incremental Re-Embed

**Hàm đã làm:** `reembed_incremental` trong `lab/src/template.py` (drill `run_hash_keyed_reembed_drill` có sẵn)
**Commit:** `f512e85` — `CP4`
**Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q` → `2 passed, 8 deselected in 0.14s`
**Log:** `lab/results/pytest-core.txt`

#### Cách làm
Dùng khóa tổng hợp (chunk_hash, model_id, dimension) thay vì chunk_id, và chỉ append chứ không ghi đè (result = list(existing_embeddings)).

#### Kết quả quan sát

| Lượt | Input | Dimension | Số lần gọi embed | Chunk được embed mới | Tổng hàng |
|---|---|---|---|---|---|
| 1 | v1 | 64 | 8 | 8 chunk | 8 |
| 2 | v2 | 64 | 2 | `CHUNK-COD-01A, CHUNK-COD-01B` | 10 |
| 3 | v2 | 128 | 8 | 8 chunk | 18 |

Hash thay đổi giữa v1 và v2: `CHUNK-COD-01A 0c8eea1358c7 -> 1c44ea8e5317`, `CHUNK-COD-01B 39e80c9e665e -> 5e3cdbd2a06a`
Số hàng theo dimension cuối cùng: 64d = 10, 128d = 8

#### Giải thích
1. Ở lượt 2, trong `logix_corpus_v2_update.json` chỉ có 2 chunk thay đổi nội dung nên đổi `chunk_hash` là `CHUNK-COD-01A` (`0c8eea1358c7` → `1c44ea8e5317`) và `CHUNK-COD-01B` (`39e80c9e665e` → `5e3cdbd2a06a`). 6 chunk còn lại không đổi text nên khóa tổng hợp `(chunk_hash, model_id, 64)` đã có sẵn trong `existing_keys`, hàm bỏ qua không gọi `embedder.embed()`, nhờ đó chỉ phát sinh đúng 2 lần gọi.
2. Ở lượt 3, khóa tổng hợp gồm đủ 3 thành phần `(chunk_hash, model_id, dimension)`. Dù 8 chunk của v2 đã có vector ở `dimension=64`, nhưng khi nâng lên `dimension=128` thì chưa có khóa `(chunk_hash, model_id, 128)` nào trong `existing_keys`, nên hệ thống phải gọi `embedder.embed()` đủ 8 lần.
3. Có 10 hàng 64d cho corpus 8 chunk là vì `reembed_incremental` giữ nguyên toàn bộ `existing_embeddings` (`result = list(existing_embeddings)`) và chỉ append hàng mới chứ không ghi đè (8 hàng v1 + 2 hàng đổi ở v2 = 10). Hai hàng thừa là vector 64d bản v1 của `CHUNK-COD-01A` (`0c8eea1358c7`) và `CHUNK-COD-01B` (`39e80c9e665e`); chúng vẫn dùng được khi cần đối chiếu hoặc tái lập truy vấn cho snapshot cũ `snap_v1` theo đúng `chunk_hash`.
4. Việc giữ 64d và 128d cùng tồn tại trên các hàng riêng giúp chạy backfill 128d và chuyển đổi (cutover) mà không gián đoạn luồng đang phục vụ 64d, đồng thời rollback được ngay nếu bản 128d có vấn đề. Liên hệ M1: `run_manifest.json` đang ghim `dimension: 64` (`index_version: "cosine-mrl64-v1"`), nên việc không ghi đè mất các hàng 64d đảm bảo vẫn tái lập được lượt chạy cũ ở M1.

#### Giới hạn
`DeterministicMrlEmbedder` chỉ là test double tạo vector xác định từ hash của token (cắt tiền tố từ vector 1024 chiều rồi chuẩn hóa L2) để kiểm soát `call_count`, không tải model Qwen nên vector không mang ngữ nghĩa thật và 128d không phải MRL huấn luyện thật. Ngoài ra, kết quả embedding trong lab lưu bằng `list` trong bộ nhớ chứ không ghi xuống bảng Iceberg hay vector DB như môi trường production.

### M5 — Partition Pruning

**Hàm đã làm:** `run_partition_pruning_drill` trong `lab/src/template.py`
**Commit:** `4542abc` — `CP5`
**Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q` → `1 passed, 9 deselected in 0.25s`
**Log:** `lab/results/pytest-core.txt`

#### Cách làm
Tạo bảng `logix.policy_chunks` với `partition_spec={"depot_buckets": 4, "region_truncate": 2}` (tương ứng `bucket(4, depot_id)` và `truncate(2, region)`). Gom 8 chunk từ `logix_corpus_v1.json` theo `depot_id` rồi gọi `table.append_rows` riêng cho từng nhóm (4 bưu cục → 4 data file và 4 manifest riêng) để mỗi file có partition summary tách biệt, tránh gộp chung mọi bucket/prefix vào cùng một file. Sau đó gọi `table.explain_pruning(region_prefix="HN", depot_id="HN-CG")` để thu plan (`total_files`, `files_scanned`, `files_pruned`) và `matched_chunk_ids`.

#### Kết quả quan sát
Điều kiện lọc: `depot_id = HN-CG` → bucket 1; `region_prefix = HN` → prefix HN

| File (bưu cục) | region → prefix | bucket | Số dòng | QUET / BO QUA | Lý do |
|---|---|---|---|---|---|
| DN-HC | DN | 3 | 2 | BO QUA | Lệch cả prefix (`DN ≠ HN`) và bucket (`3 ≠ 1`) |
| HN-CG | HN | 1 | 2 | QUET | Khớp cả prefix (`HN`) và bucket (`1`) |
| HN-DD | HN | 0 | 2 | BO QUA | Khớp prefix (`HN`) nhưng lệch bucket (`0 ≠ 1`) |
| SG-Q1 | SG | 0 | 2 | BO QUA | Lệch cả prefix (`SG ≠ HN`) và bucket (`0 ≠ 1`) |

Plan: total = 4, scanned = 1, pruned = 3, matched = `CHUNK-COD-01A, CHUNK-COD-01B`

Đối chứng:

| Điều kiện lọc | Scanned | Pruned | Matched |
|---|---|---|---|
| HN + HN-CG | 1 | 3 | `CHUNK-COD-01A, CHUNK-COD-01B` |
| Chỉ region HN | 2 | 2 | `CHUNK-COD-01A, CHUNK-COD-01B, CHUNK-CUS-02A, CHUNK-CUS-02B` |
| Chỉ depot HN-DD | 2 | 2 | `CHUNK-CUS-02A, CHUNK-CUS-02B` |

#### Giải thích
1. `explain_pruning` quyết định quét hay bỏ qua dựa trên partition summary (`depot_buckets` và `region_prefixes`) lưu trong từng entry của file manifest, và bước kiểm tra này diễn ra **trước khi mở file data** `.jsonl`. Engine tính `target_bucket = bucket_transform(depot_id, 4)` và `target_prefix = truncate_transform(region_prefix, 2)`; chỉ file thỏa `bucket_ok and prefix_ok` mới bị mở ra đọc, các file khác được bỏ qua ngay ở tầng metadata.
2. File `HN-DD` có `region = HN-CENTRAL` → prefix `HN` khớp điều kiện vùng, nhưng `bucket(4, "HN-DD") = 0 ≠ 1` nên `bucket_ok` là `False` và file vẫn bị bỏ qua. So với đối chứng "Chỉ region HN" (`scanned = 2, pruned = 2`, phải quét cả `HN-CG` và `HN-DD`), việc kết hợp thêm `bucket(4, depot_id)` giúp cắt tỉa tiếp các bưu cục khác trong cùng vùng Hà Nội (giảm `scanned` từ 2 xuống 1).
3. Ở đối chứng "Chỉ depot HN-DD", file thứ hai bị quét là `SG-Q1` vì `bucket(4, "SG-Q1") = 0`, bị va chạm hash (cùng bucket `0` với `HN-DD`) trong khi truy vấn không lọc theo `region_prefix`. Điều này cho thấy partition pruning ở tầng manifest chỉ loại được các file chắc chắn không khớp, không đảm bảo mọi dòng bên trong file được quét đều khớp; engine vẫn bắt buộc lọc lại theo từng dòng (`r["depot_id"] == depot_id`) sau khi mở file để loại bỏ 2 dòng của `SG-Q1`.
4. Nếu append cả 8 chunk trong 1 lần (chỉ tạo 1 data file), partition summary trong manifest của file đó sẽ chứa toàn bộ `depot_buckets = [0, 1, 3]` và `region_prefixes = ["DN", "HN", "SG"]`. Khi lọc `HN` + `HN-CG`, file duy nhất này vẫn khớp cả hai điều kiện nên plan sẽ là `total = 1, scanned = 1, pruned = 0`, mất hoàn toàn tác dụng pruning.

#### Giới hạn
`bucket_transform` trong lab dùng hàm băm MD5 (`md5[:4] % N`) để ổn định chứ không phải Murmur3 32-bit x86 chuẩn của Apache Iceberg production. Partition summary được lưu dưới dạng list đơn giản trong manifest JSON (và bài lab phải gom tay theo `depot_id` rồi append 4 lần thay vì writer tự phân vùng), đồng thời dữ liệu chỉ gồm 4 file nhỏ nên mới quan sát được cơ chế cắt tỉa ở mức plan chứ chưa đo được lợi ích hiệu năng I/O thực tế.

### Stretch S1: v2→v3 (tùy chọn, +5)

Không làm

## 4. Quyết định kỹ thuật

- Quyết định: dùng khóa tổng hợp (chunk_hash, model_id, dimension) thay vì chunk_id, và chỉ append chứ không ghi đè (result = list(existing_embeddings)).
- Đầu vào / đầu ra: danh sách chunk kèm các hàng vector cũ. Đầu ra là các hàng cũ cộng với hàng mới cho những khóa chưa có.
- Ảnh hưởng đến kết quả:
Nếu khóa theo chunk_id, v2 sẽ không nhận ra text đã đổi.
Nếu khóa không có dimension, lúc chuyển sang 128 sẽ có 0 lần gọi.
Nếu ghi đè thay vì append, sẽ mất 64d trong lúc cutover.
- Đánh đổi: số hàng tăng dần theo thời gian, nên cần dọn vector cũ sau khi cutover xong.Ngoài ra, chỉ cần đổi khoảng trắng bên trong text là hash đổi và phải embed lại.
- Production so với mô phỏng: production lưu vector trong bảng Iceberg hoặc vector DB, gọi model thật tốn tiền và thời gian. Lab chỉ dùng list trong bộ nhớ và call_count.

## 5. Khó khăn và cách xử lý

Numpy 2.0.2 không được trên Python 3.13 nên bài lab này tôi chọn sử dụng Numpy >= 2.1 để thay thế.

## 6. Tự đánh giá và sử dụng AI

- CP1–CP5: đều đạt theo docs/RUBRIC.md. Số liệu khớp: 1.5%/2.0% với current là v2; 8 dòng/chặn ghi/9 dòng; ba trạng thái của M3; 8/2/8 với 18 hàng; 4 file, bỏ 3, trả đúng COD-01A/01B. Như vậy đạt điều kiện ≥75 và M1/M3/M4 đều đầy đủ.
- Chưa đạt: S1 (+5) chưa làm, 2 test stretch không đạt. Log hiện đang ở dạng UTF-16.
- Phần AI : Sử dụng claude hỏi khái niệm, gợi ý code. Tôi tự chạy test, tự ghi số liệu để điền báo cáo. Claude gợi ý khung báo cáo còn tôi tự điền các số liệu và giải thích.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
