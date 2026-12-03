# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Đào Vũ Minh Khánh
- MSSV: 2A202603878
- Lớp: L3B
- Repo bài nộp: https://github.com/iamdvmk/K5-L3L4-Track2-DAY19-DaoVuMinhKhanh-2A202603878-Lakehouse-AI-Data
- Commit được nộp:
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
{
  "run_id": "run-001",
  "table_name": "logix.policy_chunks",
  "snapshot_id": 1001,
  "model_id": "Qwen3-Embedding-0.6B-LocalZeroKey",
  "dimension": 64,
  "prompt_version": "ops-assistant-v2.3",
  "index_version": "cosine-mrl64-v1"
}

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
1. Sau logical_delete dữ liệu thu hồi vẫn "lộ" là do snapshot cũ vẫn còn giữ dữ liệu và vẫn còn trong ổ đĩa. Liên hệ với manifest ở M1 — một run_manifest ghim snapshot 1001 sẽ đọc được toàn bộ dữ liệu. Với dữ liệu phải gỡ bỏ (pháp lý, PII), chỉ xóa logic là chưa đủ.
2. Expire_snapshots chỉ gỡ snapshot khỏi metadata, nên catalog không cho đọc nữa, nhưng file data vẫn nằm trên đĩa. remove_orphan_files quét những file không còn snapshot sống nào tham chiếu tới rồi mới xóa thật (unlink).
3. Để nó nằm trong một file riêng. Nhờ vậy, sau khi expire, file đó không còn được snapshot nào tham chiếu và trở thành file mồ côi. Nếu chunk nằm chung file với 8 chunk khác vẫn đang dùng, file đó sẽ không bị xóa.
4. Sau khi expire thì không time travel về các snapshot đó được nữa, nên manifest nào đang ghim chúng sẽ không tái lập được, nên khả năng tái lập (CP1) đối lập với yêu cầu xóa thật dữ liệu.

#### Giới hạn
ở bài này, chunk thu hồi nằm riêng một file.

### M4 — Hash-Keyed Incremental Re-Embed

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Số lần gọi lần lượt là 8, 2 và 8; tổng 18 hàng vector, đồng thời có 64d và 128d.

### M5 — Partition Pruning

Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Plan có 4 file, bỏ qua ít nhất 2 file và trả đúng CHUNK-COD-01A, CHUNK-COD-01B.

### Stretch S1: v2→v3 (tùy chọn, +5)

Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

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

## 6. Tự đánh giá và sử dụng AI

- CP1–CP5: đều đạt theo docs/RUBRIC.md. Số liệu khớp: 1.5%/2.0% với current là v2; 8 dòng/chặn ghi/9 dòng; ba trạng thái của M3; 8/2/8 với 18 hàng; 4 file, bỏ 3, trả đúng COD-01A/01B. Như vậy đạt điều kiện ≥75 và M1/M3/M4 đều đầy đủ.
- Chưa đạt: S1 (+5) chưa làm, 2 test stretch không đạt. Log hiện đang ở dạng UTF-16.
- Phần AI : Sử dụng claude hỏi khái niệm, gợi ý code. Tôi tự chạy test, tự ghi số liệu để điền báo cáo. Claude gợi ý khung báo cáo còn tôi tự điền các số liệu và giải thích.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
