# Kiểm Toán Nhạc Lý Độc Lập — Toto Piano v0.4 (`PIANO-V04-01`)

- **Run ID:** `run-20261222T002003Z-9aaa76`
- **Ngày đối chiếu:** `2026-12-22` UTC (`2026-12-22` Asia/Ho_Chi_Minh)
- **Baseline:** `v0.3` (`PIANO-EVO-20261222-02`, Drive ID `1JayWf_VVPIQpSddsSOuQyDeRsQ9lrDpe`, SHA-256 `5f52e94792a0a2d60d9176d1d3a355841e4bdd146a5af0ef3a1f60c64edd1cd5`).
- **Phạm vi kiểm toán:** Toàn bộ **180 câu kiểm tra (Đề A/B × 9 bài)**, lý thuyết (`theory`), ví dụ (`examples`), bài tương tác (`interactive`), bài tập trong bài (`practice`), 4 khóa bổ trợ (`SUP-*`), 5 tiểu phẩm phòng tập (`PRAC-01`..`PRAC-05`), và engine hiển thị/tính toán SVG (`MusicSVG` & `TotoAudio`).

## 1. Nguồn chuẩn đối chiếu (diễn giải nguyên bản, không sao chép)
1. **Robert Hutchinson — *Music Theory for the 21st-Century Classroom*, §4.6 *Common Rhythmic Notation Errors*** (`https://musictheory.pugetsound.edu/mt21c/CommonRhythmicNotationErrors.html`, GFDL 1.3 — truy cập trực tiếp).
2. **Robert Hutchinson — *Music Theory for the 21st-Century Classroom*, §5.5 *Augmented and Diminished Intervals*** (`https://musictheory.pugetsound.edu/mt21c/AugmentedAndDiminishedIntervals.html`, GFDL 1.3 — truy cập trực tiếp).
3. **Open Music Theory v2 — *Intervals*** (`https://viva.pressbooks.pub/openmusictheory/chapter/intervals/`, CC BY-SA 4.0 — truy cập trực tiếp).
4. **Open Music Theory v2 — *Compound Meter and Time Signatures*** (`https://viva.pressbooks.pub/openmusictheory/chapter/compound-meters-and-time-signatures/`, CC BY-SA 4.0 — xác minh trực tiếp cấu trúc số chỉ nhịp kép, đơn vị phách đen chấm dôi và cách đếm `1 la li 2 la li`).
5. **Open Music Theory v2 — *Simple Meter and Time Signatures*** & ***Other Rhythmic Essentials*** (CC BY-SA 4.0 — đối chiếu cách nhóm đuôi/beaming, quy ước ngoặc đơn phách không đánh lại, và đảo phách).

## 2. Bảng lỗi, điểm mơ hồ và bản vá đã thực hiện trong `PIANO-V04-01`

| # | Vị trí / ID | Mức độ | Vấn đề ở `v0.3` | Bản sửa trong `v0.4-01` | Căn cứ |
|---|---|---|---|---|---|
| 1 | **`2_3b_8`** (`l2_3.quizB[7]`) | **P0 — Sai đáp án** (Toto phát hiện) | Đề hỏi **riêng dấu lặng móc đơn ở vị trí số 2** trong nhóm `1 – (2) – 3`, nhưng đáp án lại ghi `"Cả 1 phách lớn (3 phần chia)"` và giải thích tổng cả nhóm. | Sửa `prompt` nhấn rõ `"Riêng dấu lặng móc đơn ở vị trí số 2... của nhịp 6/8"`, `options` chuẩn, **`answer = "1 phần chia (1/3 phách lớn)"`**, `explain` phân biệt rõ riêng dấu lặng (1) vs cả nhóm `1+(2)+3` (3). Kiểm tra SVG `[e, rest e, e, q.]` rõ ràng, không beam xuyên dấu lặng. | OMT v2 *Compound Meter* |
| 2 | **`2_1a_10`** (`l2_1.quizA[9]`) | **P0 — Sai đáp án** | Đề hỏi lặng móc đơn chấm dôi **"dài hơn ... bao nhiêu"**, nhưng đáp án ghi `"Thêm 1/4 phách (bằng 3 móc kép)"` (nhầm **tổng** `3/4` = 3 móc kép với **phần tăng thêm** `1/4` = 1 móc kép). | Đổi option & đáp án đúng thành **`"Thêm 1/4 phách (bằng 1 móc kép)"`**; tách rõ distractors (`Thêm 1/2 phách (bằng 2 móc kép)`, `Thêm 3/4 phách (bằng 3 móc kép)`); `explain` nói rõ tổng = `3/4` (3 móc kép). | OMT v2 *Notating Rhythm* |
| 3 | **`PRAC-05` & `renderGrandStaffSVG`** | **P0 — Lỗi ký âm SVG** | `renderGrandStaffSVG` **không vẽ dấu hóa `♯`, `♭`, `♮`**, khiến `PRAC-05` (*C–F♯ & C–G♭*) hiển thị đầu nốt `E4, F4, G4` không có dấu hóa dù nhãn ghi `Eb4/F#4/Gb4`. Đồng thời `G4` ô 3 sau `G♭4` thiếu dấu bình `♮` hủy giáng trong cùng ô nhịp. | Bổ sung vẽ `♯`, `♭`, `♮` (`ev.natural`) và chuẩn hóa nhãn Unicode (`E♭4`, `F♯4`, `G♭4`, `G♮4`) trong `renderGrandStaffSVG` (và Unicode nhãn trong `renderStaffSVG`). Thêm `"natural": true` cho `G4` ô 3 của `PRAC-05`. | Quy tắc hiệu lực dấu hóa trong ô nhịp |
| 4 | **`2_2b_1`** (`l2_2.quizB[0]`) | **P1 — Mơ hồ đa đáp án** | SVG là 1 nốt trắng chấm dôi (`h.`), nhưng options có cả `3/4` lẫn `6/8` (mà `h.` = 6 móc đơn lấp đầy cả hai!). | Thay distractor `"6/8"` bằng `"2/2"`, nêu rõ `"số chỉ nhịp đơn"`, và giải thích thêm lưu ý về `6/8` ở Bài 2.3. | OMT v2 *Simple vs Compound* |
| 5 | **`2_2b_2`** (`l2_2.quizB[1]`) | **P2 — Lộ đáp án & diễn đạt** | Prompt ghi `"...đúng 2 phách (2/4)?"` — lộ đáp án `(2/4)` và hỏi `"Ô nhịp nào"` khi chỉ có 1 ô. | Sửa prompt thành `"[Đề mới] Số chỉ nhịp đơn nào khớp đúng với ô nhịp bên dưới?"`. | Chất lượng kiểm tra |
| 6 | **`l2_2.interactive[0]`** | **P2 — Mơ hồ yêu cầu** | Prompt nhắc `'1 – 2' rồi '1 & – 2'`, nhưng SVG là `[q, q]` và `targetSteps = [0, 2]`. | Sửa prompt khớp đúng lưới `'1 & 2 &'` (`♩ = 72 BPM`, `♪ = 144 BPM`), chỉ chạm `1` và `2`. | Khớp SVG ↔ dữ liệu |
| 7 | **`l2_1`** (`theory[2]`, `examples[0]`, `interactive[2]`, `practice` ô 4) | **P2 — Thiếu nhất quán đếm nhịp** | Nốt đen chấm dôi (`1,5` phách) gắn nhãn `"1 (2)"` thay vì `"1 (& 2)"` (làm khuất nửa phách đầu). | Chuẩn hóa cả 4 nhãn sang **`"1 (& 2)"`** và cập nhật mô tả `examples[0]`. | OMT v2 *Simple Meter Counting* |
| 8 | **`l2_2.theory[2]` & `2_2a_10.explain`** | **P2 — Bổ sung chuẩn §4.6** | Chưa nhắc rõ quy tắc lộ điểm bắt đầu phách và ranh giới giữa ô `4/4` (phách 3) khi tránh lỗi ghi nhịp. | Thêm ghi chú diễn giải nguyên bản tham chiếu Hutchinson §4.6 (và lưu ý tránh nốt trắng vắt phách 2–3 nếu không chủ đích đảo phách). | Hutchinson §4.6 |
| 9 | **`l2_3.theory[1]` (`compareRhythm`)** | **P2 — Làm rõ trọng âm** | Dùng cùng dấu `>` trên cả 3 phách `3/4` và 2 phách `6/8` dễ gây nhầm `3/4` nhấn đều cả 3 phách. | Bổ sung vào caption: `>` chỉ đánh dấu **đầu mỗi phách** (`3/4`: mạnh 1, nhẹ 2–3; `6/8`: mạnh 1, mạnh vừa 4). | Hutchinson §4.6 & OMT v2 |
| 10 | **`l3_2.examples[2].title`** | **P2 — Lệch tiêu đề / SVG** | Tiêu đề ghi `F4 – D5` nhưng SVG là `F4 – D♭5`. | Sửa tiêu đề thành **`"Ví dụ C: F4 – D♭5 (dấu hóa không làm đổi số quãng 6)"`**. | Nhất quán ký hiệu |
| 11 | **`l3_3.theory[3]`** | **P2 — Không đồng bộ W/H vs T/ST** | Nội dung ghi `W–W–H–W–W–W–H`, còn SVG mini ghi `T–T–ST–T–T–T–ST`. | Ghi rõ `(W = T = 1 cung, H = ST = nửa cung)`. | Nhất quán thuật ngữ |
| 12 | **`l3_1.examples[0].desc`** | **P3 — Diễn đạt dư** | Ghi `"khóa Sol/Fa"` nhưng hình chỉ có Khóa Sol. | Sửa thành `"Khóa Sol"`. | Chính xác minh họa |
| 13 | **`renderPianoSVG` + `1_1b_6`, `1_1b_7`** | **P2 — Anti-leak `aria-label`** | Khi `showLabels === false`, phím đen vẫn lộ `aria-label="Phím đen C#4"` / `F#3`. | Ẩn tên nốt trên phím đen (`"Phím đen đàn piano"`) khi `showLabels === false`. Bổ sung ghi chú enharmonic (`D♭4`, `G♭3`) vào `explain` của `1_1b_6` & `1_1b_7`. | Anti-leak & Enharmonics |
| 14 | **`1_3b_6`** | **P3 — Rõ câu hỏi** | Hỏi `"Nốt nào thấp hơn F3 đúng 1 bước?"` trong khi SVG đang vẽ sẵn `E3`. | Đổi prompt thành `"[Đề mới] Đọc nốt đang hiển thị trên khuông Khóa Fa (thấp hơn F3 đúng 1 bước):"` | Tính rõ ràng |
| 15 | **`2_2b_4.explain`** | **P3 — Ngoại lệ tuplet** | Ghi `"tối đa 8 móc đơn"` chưa nêu giả định chia đôi thông thường. | Bổ sung `"(trong cách chia phách đều thông thường, không dùng liên ba)"`. | Chính xác nhạc lý |
| 16 | **`SUP-RHYTHM-01`** | **P2 — Làm rõ mẫu số** | Thẻ `Móc đơn` ghi `"1/2 phách"` chưa ghi rõ mẫu số. | Đổi thành **`"1/2 phách (mẫu số 4)"`** và `"trong 6/8 = 1/3 phách lớn (nối 3+3)"`. | OMT v2 *Compound Meter* |
| 17 | **`l31a4`, `l31a9`, `l31b3`, `l31b6`** | **P3 — Kết nối `d2` (Hutchinson §5.5)** | Chỉ nêu `0 bán cung (enharmonic)` chưa liên kết tên chính tả diatonic `d2`. | Bổ sung chú thích trong `explain`: `"(xét theo tên chữ ... đây là quãng 2 giảm d2)"`, giữ nguyên đáp án chuẩn. | Hutchinson §5.5 |

## 3. Kết quả rà soát đủ 180 câu hỏi (Đề A/B × 9 bài)

| Bài | Đề A (10 câu) | Đề B (10 câu) | Trùng A↔B | Trạng thái sau kiểm toán |
|---|---|---|---|---|
| `l1_1` Bàn phím & C4 | 10/10 đúng | 10/10 đúng (sửa `1_1b_6`, `1_1b_7`, aria phím đen) | **1 cặp** (`F3`) — chuyển giao `PIANO-V04-06` | **ĐẠT nhạc lý** |
| `l1_2` Khóa Sol | 10/10 đúng | 10/10 đúng (`1_2b_1` “treo dưới dòng 1” = `D4`, đúng) | **7 cặp** — chuyển giao `PIANO-V04-06` | **ĐẠT nhạc lý** |
| `l1_3` Khóa Fa | 10/10 đúng | 10/10 đúng (sửa prompt `1_3b_6`; `1_3b_1` “trên đỉnh dòng 5” = `B3`, đúng) | **8 cặp** — chuyển giao `PIANO-V04-06` | **ĐẠT nhạc lý** |
| `l2_1` Trường độ & lặng | 9/10 đúng → **đã sửa `2_1a_10`** (10/10) | 10/10 đúng (`2_1b_8` đã ghi rõ lý thuyết) | 0 | **ĐẠT nhạc lý** |
| `l2_2` Nhịp đơn 2/4–4/4 | 10/10 đúng (bổ sung §4.6 ở `2_2a_10`) | 8/10 sạch → **đã sửa `2_2b_1`, `2_2b_2`** (+ §4.6 note `2_2b_4`) (10/10) | 0 | **ĐẠT nhạc lý** |
| `l2_3` Nhịp kép 6/8 | 10/10 đúng (`1 la li 2 la li` đã xác minh OMT v2) | 9/10 đúng → **đã sửa `2_3b_8`** (10/10) | 0 | **ĐẠT nhạc lý** |
| `l3_1` Bán cung / Enharmonic | 10/10 đúng (+ note `d2` ở `l31a4`, `l31a9`) | 10/10 đúng (+ note `d2` ở `l31b3`, `l31b6`) | 0 | **ĐẠT nhạc lý** |
| `l3_2` Số quãng 1–8 | 10/10 đúng (dòng/khe verified) | 10/10 đúng (dòng/khe verified) | 0 | **ĐẠT nhạc lý** |
| `l3_3` Chất lượng quãng | 10/10 đúng (`P/M/m/A/d` & bán cung verified) | 10/10 đúng (`P/M/m/A/d` & bán cung verified) | 0 | **ĐẠT nhạc lý** |

- **Kiểm tra bài tập / thực hành:** Toàn bộ `events` / `staff` / `rhythmSvg` của 9 bài + `PRAC-01..05` đều cộng **đủ phách từng ô**, `demoNotes` khớp 100%, không còn beam vượt ranh giới phách trong nhịp đơn/kép (trừ ô sai cố ý `2_2a_10`), mọi dấu hóa trên `PRAC-05` hiển thị chính xác.

## 4. Hạng mục ghi nhận chuyển giao (giữ ngoài phạm vi `PIANO-V04-01`)
- **`PIANO-V04-06` (Cải thiện đề B & retest):** Hành tinh 1 hiện có trùng lặp nội dung giữa Đề A và Đề B (`l1_1`: 1 câu `F3`, `l1_2`: 7/10 nốt, `l1_3`: 8/10 nốt). Chưa chỉnh bộ câu Hành tinh 1 trong task 01 để tránh chồng lấn phạm vi.
- **`PIANO-V04-03` (Interval Lab: thuật toán & SVG):** `computeInterval` trả mã `'ENH'` cho cặp 0 bán cung khác chữ (vd. `C♯4–D♭4`, `E♯4–F4`) thay vì đồng thời trả/hiện nhãn `d2`; kiểm tra thêm các trường hợp biên như dấu kép/chênh bậc diatonic âm/quãng đi xuống (`startMidi` ở `l3_3` thử thách 1 & 2 hiện chấp nhận cả quãng đi xuống hợp lệ như `E♭3–G3` cho `M3` từ `G3`).
- **Tối ưu audio (để task riêng nếu cần):** `playDemoSequence` (P1/P3) phát `demoNotes` theo chu kỳ đều 1 phách đen thay vì tính riêng trường độ `h`/`w` của từng nốt.
