# Báo cáo Rà soát Đề A/B & Chỉ số Trùng lặp — Toto Piano v0.4-06 (`PIANO-V04-06`)

- **Run ID:** `run-20261222T060307Z-b8922d`
- **Ngày thực hiện:** `2026-12-22` UTC
- **Baseline trực tiếp:** `v0.4-05` (`PIANO-V04-05`, Drive ID `1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA`, `13,362,732` bytes, SHA-256 `91812dbb816a8dba072debd74911f457bd393e5468ddd5a243ec360b72a6d63e` — **giữ nguyên, không chỉnh sửa**)
- **Nguồn gốc tham chiếu `v0.3`:** `PIANO-EVO-20261222-02` (Drive ID `1JayWf_VVPIQpSddsSOuQyDeRsQ9lrDpe`, SHA-256 `5f52e94792a0a2d60d9176d1d3a355841e4bdd146a5af0ef3a1f60c64edd1cd5`)

## 1. Tổng quan chỉ số trùng lặp A ↔ B (9 bài × 10 câu = 90 cặp A/B, tổng 180 câu)

| Chỉ số (trên 90 cặp) | `v0.3` | `v0.4-05` (baseline) | **`v0.4-06` (sau sửa)** | Giảm |
|---|---:|---:|---:|---:|
| Trùng nguyên văn câu hỏi (`prompt`) | 23/90 | 23/90 | **0/90** | −23 |
| Trùng nguyên vẹn dữ liệu hình SVG (`visual`) | 18/90 | 18/90 | **0/90** | −18 |
| Trùng lõi dữ liệu nhạc lý (nốt/phím/tiết tấu/quãng) | 20/90 | 20/90 | **0/90** | −20 |
| Trùng vị trí đáp án A/B/C/D ở cùng số câu (`sameSlot`) | 55/90 | 55/90 | **0/90** | −55 |
| Trùng giá trị đáp án ở cùng số câu (`sameAnsPos`) | 19/90 | 19/90 | **2/90** | −17 |
| Trùng tập giá trị đáp án (`ansSet` — gồm cả phạm vi hẹp) | 51/90 | 51/90 | **46/90** | −5 |

### Phân bố vị trí đáp án đúng `[A, B, C, D]` (toàn bộ 180 câu)
- **`v0.4-05`:** Đề A = `[33, 45, 11, 1]` (**50% rơi vào B, chỉ 1% vào D; riêng `l3_3` 10/10 = 100% ở A!**) | Đề B = `[32, 44, 13, 1]` (**49% rơi vào B; riêng `l3_3` 10/10 = 100% ở A!**)
- **`v0.4-06`:** Đề A = `[21, 21, 24, 24]` | Đề B = `[24, 24, 21, 21]` | **Tổng 180 câu = `[45, 45, 45, 45]` (chính xác 25,0% / 25,0% / 25,0% / 25,0%!)**
- Ghi chú: Với **Đề A**, mọi ID, câu hỏi, hình SVG, giá trị đáp án và giải thích được **giữ nguyên 100%**; chỉ sắp xếp lại thứ tự hiển thị 4 lựa chọn `options` (tối đa 2 câu liên tiếp trùng vị trí) nhằm loại bỏ lỗi đoán mò (đặc biệt `l3_3` trước đây bấm nút A đạt 10/10!).

## 2. Bảng chi tiết từng bài học (`v0.4-05` → `v0.4-06`)

| Bài | Prompt | Visual SVG | Core Data | AnsSet | SameSlot | SameAnsPos | Phân bố A `[A,B,C,D]` | Phân bố B `[A,B,C,D]` |
|---|---:|---:|---:|---:|---:|---:|:---:|:---:|
| `l1_1` | 0→**0** | 1→**0** | 1→**0** | 2→**0** | 7→**0** | 2→**0** | `[2, 2, 3, 3]` | `[3, 3, 2, 2]` |
| `l1_2` | 0→**0** | 7→**0** | 7→**0** | 7→**6** | 5→**0** | 0→**0** | `[2, 3, 2, 3]` | `[2, 2, 3, 3]` |
| `l1_3` | 0→**0** | 8→**0** | 8→**0** | 8→**6** | 6→**0** | 0→**0** | `[3, 2, 3, 2]` | `[3, 3, 2, 2]` |
| `l2_1` | 0→**0** | 1→**0** | 1→**0** | 3→**3** | 4→**0** | 1→**1** | `[2, 3, 2, 3]` | `[2, 3, 2, 3]` |
| `l2_2` | 0→**0** | 1→**0** | 1→**0** | 2→**2** | 5→**0** | 0→**0** | `[3, 2, 3, 2]` | `[3, 2, 3, 2]` |
| `l2_3` | 0→**0** | 0→**0** | 2→**0** | 2→**2** | 4→**0** | 1→**1** | `[2, 2, 3, 3]` | `[3, 3, 2, 2]` |
| `l3_1` | 3→**0** | 0→**0** | 0→**0** | 10→**10** | 7→**0** | 4→**0** | `[3, 2, 3, 2]` | `[3, 2, 3, 2]` |
| `l3_2` | 10→**0** | 0→**0** | 0→**0** | 10→**10** | 7→**0** | 5→**0** | `[2, 3, 2, 3]` | `[2, 3, 2, 3]` |
| `l3_3` | 10→**0** | 0→**0** | 0→**0** | 7→**7** | 10→**0** | 6→**0** | `[2, 2, 3, 3]` | `[3, 3, 2, 2]` |

## 3. Thừa nhận minh bạch giới hạn phạm vi nốt (Hành tinh 1)

- **`l1_2` (Khóa Sol: `C4–F5`):** Phạm vi giáo trình chỉ gồm **11 cao độ diatonic** (`C4, D4, E4, F4, G4, A4, B4, C5, D5, E5, F5`). Đề A đã dùng **10/11** cao độ (chỉ dư `D4`). Vì vậy, khi giữ đúng độ khó không thêm dòng kẻ phụ ngoài bài học, **việc lặp lại tên nốt đơn ở tầng `ansSet` (6/10: `F5, A4, C5, D5, E4, C4`) là bất khả kháng về mặt toán học**. Thay đổi ở `v0.4-06`: **0/10 trùng hình SVG đơn**, **0/10 trùng mảng nốt** — thay bằng ngữ cảnh 2–3 nốt có vòng khoanh nét đứt (`highlightRing: true`) trên nốt cần đọc, 1 câu đọc cặp 2 nốt (`F4 → G4`), 1 câu `D4` (ngoài Đề A), 1 câu Skip (`E4→G4` bỏ tên nốt khỏi prompt), 1 câu Step đi xuống (`D5→C5` bỏ tên nốt khỏi prompt).
- **`l1_3` (Khóa Fa: `G2–C4`):** Phạm vi giáo trình chỉ gồm **11 cao độ diatonic** (`G2, A2, B2, C3, D3, E3, F3, G3, A3, B3, C4`). Đề A đã dùng **10/11** cao độ (chỉ dư `B3`). **6/10 đáp án nốt đơn (`D3, G2, C4, A2, F3, C3`) lặp tên nốt do giới hạn phạm vi.** Thay đổi ở `v0.4-06`: **0/10 trùng hình SVG đơn**, **0/10 trùng mảng nốt** — thay bằng ngữ cảnh 2–3 nốt có vòng khoanh nét đứt, 2 câu đọc cặp 2 nốt (`F3 → E3`, `G3 → A3`), 1 câu `B3` (ngoài Đề A), 1 câu Skip (`C3→E3` bỏ tên nốt khỏi prompt).
- **`l3_1` & `l3_2` (`ansSet = 10/10`):** Các câu đều hỏi trên tập đáp án cố định theo bản chất bài học (`0/1/2/3 bán cung`, `Quãng 1–8`), nhưng **cặp nốt/phím nguồn có `0/10` trùng lặp**, **câu hỏi có `0/10` trùng lặp**, **thứ tự vị trí đáp án `sameSlot = 0/10`**, và **`sameAnsPos = 0/10`** (giảm từ `4/10` và `5/10`).

## 4. Danh sách thay đổi chính trên Đề B

- **`l1_1`:**
  - `1_1b_8`: giữ hình `C4+C5`, đổi câu hỏi sang nhận diện khoảng cách **`1 quãng tám (Octave)`** (không trùng đáp án `C5` với `1_1a_8`).
  - `1_1b_9`: thay `F3` (trùng `1_1a_9`) bằng cặp phím trắng sát nhau **`E4 – F4`** (ranh giới cụm 2 và 3 phím đen).
  - `1_1b_10`: tắt `showLabels: false` (loại bỏ ngoại lệ lộ nhãn phím cũ!), chuyển sang **`G4`** (chấm xanh `C4`) hỏi số ngón tay phải ở vị trí Đô giữa (**`Ngón 5`** — bám sát `l1_1.theory[2]`).
  - Bảo toàn ghi chú đồng âm (`D♭4`, `G♭3`) ở `1_1b_6`, `1_1b_7` từ `v0.4-01`.
- **`l1_2`:** Loại bỏ hoàn toàn **7/10** hình nốt đơn trùng (`1_2b_2, 3, 5, 7, 8, 9, 10`); thay `1_2b_6` sang Step đi xuống `D5→C5`; bỏ lộ tên nốt khỏi prompt `1_2b_4`, `1_2b_6`; đổi `1_2b_9` sang đọc cặp `F4 → G4`.
- **`l1_3`:** Loại bỏ hoàn toàn **8/10** hình nốt đơn trùng (`1_3b_2, 3, 5, 6, 7, 8, 9, 10`); bỏ lộ tên nốt khỏi prompt `1_3b_4`; đổi `1_3b_6` sang đọc cặp `F3 → E3` và `1_3b_9` sang đọc cặp `G3 → A3`.
- **`l2_1`:** Sửa `2_1b_6` (trùng `2_1a_6` `[rest:h]`) thành ô `4/4` `[nốt trắng + lặng trắng]`; sửa `2_1b_9` (trùng nội bộ `2_1b_3` `[q., e]`) thành ô `4/4` `[trắng chấm dôi + đen]`. Bảo toàn `2_1a_10` (`1 móc kép`).
- **`l2_2`:** Sửa `2_2b_6` (trùng `2_2a_5` `3/4 [q, q, q]`) thành `3/4 [đen, 2 móc đơn, đen]`. Bảo toàn `2_2b_1`, `2_2b_2`.
- **`l2_3`:** Nâng cấp `2_3b_1` (2 ô so sánh `3/4` vs `6/8`), `2_3b_6` (2 ô `3/4` nhấn `1–3–5` + `[q, q, q]`), `2_3b_7` (`[3 móc đơn + đen + móc đơn]`), `2_3b_10` (2 ô `[6 móc đơn 3+3 + 2 đen chấm dôi]`). Bảo toàn `2_3b_8` (`1 phần chia (1/3 phách lớn)`).
- **`l3_1`:** Viết mới 10 prompt đa dạng (`3→0` trùng), sắp lại thứ tự câu (`sameAnsPos: 4→0`), bảo toàn ghi chú `d2` ở `l31b3`, `l31b6`.
- **`l3_2`:** Viết mới 10 prompt đa dạng (`10→0` trùng), sắp lại thứ tự câu (`sameAnsPos: 5→0`).
- **`l3_3`:** Viết mới 10 prompt đa dạng (`10→0` trùng), sắp lại thứ tự câu (`sameAnsPos: 6→0`), xóa triệt để lỗi 100% đáp án ở nút A (`[10,0,0,0]` → Đề A `[2,2,3,3]`, Đề B `[3,3,2,2]`).

## 5. Bảo toàn quy tắc kiểm tra & chống lộ đáp án
- Mỗi đề đủ **10 câu**, 4 lựa chọn + nút **"Chưa biết"**.
- **0/180** câu lộ tên nốt/số chỉ nhịp/mã quãng trong `aria-label` hoặc `<text>` của SVG.
- Ngưỡng qua bài giữ nguyên: **7/10 (70%) KHÔNG mở khóa**; **8/10 (80%) MỞ KHÓA**; lưu lịch sử `quizHistory` đầy đủ; nút **Làm đề kiểm tra mới (khác đề)** đổi luân phiên `A ↔ B`.
