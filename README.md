# Toto Piano — Vũ Trụ Âm Nhạc (`v0.4 • Sparkle UI` — `PIANO-V04-UI-SPARKLE-01`)

> Bản nháp tích hợp giao diện vũ trụ sáng kính mờ + sóng lấp lánh trên nền **`PIANO-V04-09`** (`SHA-256: 1da42c2e27a3d624e87ecad911d9b4b9fac7c34d25c3cd9835f0b0083d39f1a7`). `DRAFT_ONLY • PRIVATE_ONLY • 0 VNĐ • 100% Offline`.

## Điểm mới (`PIANO-V04-UI-SPARKLE-01`)
- Giao diện sáng kính mờ (`#f4f2fc`, chữ `#1e1b4b`, tím `#8b5cf6`, cyan, hồng) kèm tinh vân mờ, cung quỹ đạo SVG nét đứt và sao 4 cánh lấp lánh.
- **2 đảo vũ trụ tối:** Hero trang Hôm nay (gia sư v2) và Bản đồ kiến thức 8 hành tinh (hành tinh đang học trôi nhẹ).
- **Sidebar kính cố định** (`≥960px`) & **menu ngăn kéo có backdrop** (`<960px`), tối thiểu `44px` vùng chạm.
- **Dashboard dữ liệu thật:** thêm thẻ **Hành trình 8 hành tinh**, giữ trọn kế hoạch `45/60` phút + `Có đàn/Không đàn`, ôn tập `1/3/7` ngày, lịch 7 ngày.
- **Sóng lấp lánh đổi mục (`clip-path circle` + Canvas sprite prerender):** mở từ tọa độ chạm/bấm (hoặc tâm nút với bàn phím), ~`650 ms`, `DPR ≤ 2`, tự giới hạn hạt thích ứng iPad, tôn trọng giảm chuyển động OS/app; tùy chọn đặt trong modal **Âm thanh & Truy cập**.
- Giữ trọn toàn bộ `12` bài / `240` câu hỏi, đa phiên, PDF.js offline `v3.2.146`, `MusicSVG`, `TotoAudio`, Warp v2, import/export JSON.
- Chi tiết QA (`52/52 PASS`), đối chiếu byte-identical và giới hạn: xem [`docs/SPARKLE_UI_INTEGRATION_REPORT.md`](docs/SPARKLE_UI_INTEGRATION_REPORT.md) và thư mục [`preview_screenshots/`](preview_screenshots/).

---

# Toto Piano — Music Universe `v0.4` Final (`Toto-Piano-v0.4` • `PIANO-V04-09`)

Ứng dụng học piano cá nhân hóa bằng tiếng Việt (**100% offline `file://`, không cần máy chủ, không CDN, không API trả phí, `0 VNĐ` chi phí bổ sung, `PRIVATE_ONLY`**).

- **Run ID:** `run-20261222T090441Z-41f603`
- **Baseline kế thừa trực tiếp:** `PIANO-V04-08` (`1F1q0V83I6nbnWB00ZK4YrNApMEobEKZI`, SHA-256 `faeb0c7046fa574917132b31b97cd48d74765c2191cc57447289cdb9c825cd10`) — **đã xác minh nguyên vẹn, không ghi đè**.
- **Nội dung hoàn chỉnh (`Toto-Piano-v0.4`):**
  - **4 Hành tinh / 12 bài học / 240 câu hỏi A–B cân bằng `[60, 60, 60, 60]` (25% mỗi vị trí đáp án, 0 trùng đề):**
    - Hành tinh 1: Đọc nốt & Bàn phím (`1.1` Bàn phím & C4, `1.2` Khóa Sol, `1.3` Khóa Fa)
    - Hành tinh 2: Nhịp & Tiết tấu (`2.1` Trường độ & chấm dôi, `2.2` Nhịp đơn 2/4–3/4–4/4, `2.3` Nhịp kép 6/8 vs 3/4)
    - Hành tinh 3: Quãng & Interval Lab (`3.1` Nửa/một cung & enharmonic, `3.2` Số quãng 1–8, `3.3` Chất lượng P/M/m/A/d, `A4` vs `d5`)
    - **Hành tinh 4 (MỚI ở `PIANO-V04-09`):** Hợp âm trưởng / thứ (`4.1` Major triad `M3+m3`, `4.2` Minor triad `m3+M3`, `4.3` Ứng dụng `C–F–G–Am–Dm–Em` & số ngón hai tay RH `1–3–5` / LH `5–3–1`) + **Triad Lab tương tác** + **`SUP-CHORD-01`** + **`PRAC-06`**.
  - **Tích hợp toàn bộ `PIANO-V04-01..08`:** sửa nhạc lý (`2_3b_8`, `2_1a_10`, `d2`/`A8`), đa phiên học dở + xem kết quả chỉ đọc, ngày địa phương `Asia/Ho_Chi_Minh` + ôn tập ngắt quãng 1/3/7 ngày, xem trước ảnh & PDF nhiều trang offline (`vendor/pdfjs/` `mozilla/pdfjs-dist` v3.2.146 Apache-2.0), cân bằng Đề B, 25 asset gốc `PIANO-ART-001` + 4 chân dung gia sư anime nguyên bản v2 (`640×800` WebP), Warp v2 compositor-only + Animate UI Path C.
- **Cách mở:** Giải nén toàn bộ thư mục `Toto-Piano-Music-Universe/` giữ nguyên cấu trúc `assets/` & `vendor/`, rồi mở `index.html` bằng Safari (iPad/macOS), Edge/Chrome (Windows). Dữ liệu học tập lưu cục bộ (`localStorage`), đồng bộ thủ công qua Xuất/Nhập JSON.
- **Tình trạng web preview (`PIANO-V04-07`):** **Chưa có URL HTTPS preview từ xa** (hosting blocker 0 đ / `PRIVATE_ONLY` — xem `docs/V04_FINAL_RECONCILIATION_9_TASKS.md`). Bản phát hành chuẩn là gói ZIP riêng tư này.
- **Giới hạn trung thực:** Hành tinh 5–8 ở trạng thái roadmap (chưa có bài học); chưa kiểm thử trên phần cứng iPad Safari / Windows Edge thật (đã QA tự động Chromium headless `48/48 PASS` + kiểm tra trực quan ảnh chụp màn hình); không có mic/MIDI/OCR; không XP/huy hiệu.

---

# Toto Piano — Music Universe **v0.4-08** (`PIANO-V04-08` Draft)

> **Cập nhật v0.4-08 (Run `run-20261222T080545Z-6dbaba`):**
> - **Nâng cấp chân dung gia sư anime nữ nguyên bản (`assets/tutor_v2/`):** 4 trạng thái đồng nhất (`teaching`, `thinking`, `encouraging`, `happy`), độ phân giải `640×800` **WebP** (tổng chỉ `221,642` bytes / `216.4 KB`, chỉ +1.6% dung lượng gói), ánh sáng xanh tím tinh vân huyền bí phù hợp mood tổng thể, không chữ/watermark/logo. **Bảo toàn nguyên byte** 25/25 asset gốc `PIANO-ART-001` (kèm fallback SVG tự động qua `onerror`).
> - **Hiệu ứng chuyển nét tại chỗ (Animate UI Path C):** Xếp chồng cả 4 ảnh gia sư trong cùng 1 ô CSS grid (`grid-area: 1 / 1`), crossfade `opacity` + `filter: blur(2px)` `150ms` (0 nhảy khung), hộp thoại chữ chỉ mờ nhẹ không phóng to/thu nhỏ, rung khích lệ nhẹ `±3px` khi chọn nhầm phím, vòng hào quang viền đổi sắc êm theo cảm xúc.
> - **Chuyển cảnh Du hành (Warp v2) compositor-only:** Đủ 6 lớp (nền warp portrait/landscape, tinh vân bloom, sao xa, vệt tốc độ, phi thuyền Voyager + vệt động cơ thở nhẹ, sao gần), thanh tiến trình mượt, giữ nguyên cổng điều kiện `≥80%` + người học tự bấm. Có nút **Bỏ qua** (tự focus ngay + phím `Escape`), nút **Âm du hành Bật/Tắt** ngay trong màn du hành (dừng âm mượt `stopWarpSfx()`), chặn double-trigger, tạm dừng vòng lặp khi tab ẩn (`visibilitychange`).
> - **Chuẩn chuyển động & Celestial Glass:** Bộ token Animate UI Path C (`--ease-out`/`--ease-soft`/`--motion-travel`), `@property --glass-blur-level` tránh nháy mờ modal trên iPad Safari, toàn bộ 7 luật `:hover` được bọc trong `@media (hover: hover) and (pointer: fine)`, `0` `transition: all`, chế độ **Giảm chuyển động** (cả OS `prefers-reduced-motion` lẫn công tắc trong app) chuyển Warp sang crossfade tĩnh êm.
> - **Sửa lỗi bố cục phát hiện khi QA:** Xóa thẻ `</div>` dư trong `renderLessonView` (đảm bảo thanh gia sư nằm đúng cột phải ở desktop và trên đầu không chồng lấn ở mobile).
> - **Kế thừa trọn vẹn:** `v0.4-01..06` (`MusicSVG`, `TotoData` 180 câu, `vendor/pdfjs` v3.2.146 Apache-2.0 **nguyên byte**). **0 VNĐ chi phí phát sinh.**
>
> **Xem thêm:** `docs/ANIMATION_AND_TUTOR_V04_08.md` và `docs/QA_REPORT.md`.

---

# Toto Piano — Music Universe **v0.4-06** (`PIANO-V04-06` Draft)

> **Cập nhật v0.4-06 (Run `run-20261222T060307Z-b8922d`):** Rà soát và nâng cấp bộ **Đề B tương đương trên cả 9 bài (180 câu)** — giảm trùng lặp hình SVG/lõi dữ liệu/prompt từ `18–23/90` về **`0/90`**, xóa bỏ ngoại lệ lộ nhãn phím `1_1b_10`, đổi ngữ cảnh đa nốt (`highlightRing`) cho `l1_2`/`l1_3` (thừa nhận minh bạch 6/10 trùng tên nốt đơn do phạm vi chỉ 11 nốt `C4–F5`/`G2–C4`), và **cân bằng tuyệt đối vị trí đáp án `[A,B,C,D] = [45,45,45,45]`** (xóa lỗi cũ `l3_3` 10/10 nút A). Kế thừa nguyên vẹn `v0.4-01..05`, 25 asset `PIANO-ART-001` và `vendor/pdfjs/`. **0 VNĐ chi phí phát sinh.**
>
> **Báo cáo chi tiết:** Xem `docs/QUIZ_B_OVERLAP_AUDIT_v0.4-06.md` và `docs/QA_REPORT.md`.

---

# Toto Piano — Music Universe **v0.4-05** (`PIANO-V04-05` Draft)

> **Cập nhật v0.4-05 (Run `run-20261222T050253Z-0894b8`):** Nâng cấp toàn diện **Thư viện bản nhạc** — xem ảnh (PNG/JPEG/WebP/GIF, đơn & đa ảnh) và **PDF nhiều trang offline** (`vendor/pdfjs/`, `mozilla/pdfjs-dist` v3.2.146 Apache-2.0, **không CDN**, `isEvalSupported: false`), có fallback **PDF gốc (Native)** + **Mở riêng ↗**, zoom/pan chạm & xoay `0°–270°`, ngăn mục lục thumbnail, chế độ **Mở rộng**, ghim ô nhịp theo trang/tọa độ, kiểm định chữ ký tệp/lỗi/mật khẩu, và thu hồi Object URL nghiêm ngặt. Kế thừa nguyên vẹn `v0.4-01..04` và 25 asset `PIANO-ART-001`. **0 VNĐ chi phí phát sinh.**
>
> **Cách mở:** Giải nén toàn bộ thư mục (giữ `index.html`, `assets/`, `vendor/`) rồi mở `index.html` trực tiếp (offline `file://`). Không cần cài npm hay chạy server.
>
> **Lưu ý riêng tư & giới hạn:** Tệp ảnh/PDF chỉ giữ trong RAM của phiên hiện tại (không lưu vào `localStorage`, không upload, không OCR giả); chỉ **dấu ô nhịp** (trang, tọa độ, số ô, ghi chú, khóa bổ trợ) được lưu bền vững. Đã kiểm chứng trên headless Chromium (`file://`); **chưa kiểm trên iPad Safari hoặc Windows Edge vật lý**.

---

# Toto Piano — Music Universe (`v0.4-04`, `PIANO-V04-04` Draft)

Ứng dụng học piano & nhạc lý tuần tự **iPad-first**, chạy **100% offline (`file://`)**, không thư viện ngoài, không API trả phí, **0 VNĐ chi phí phát sinh**.

- **Mã nhiệm vụ:** `PIANO-V04-04` (P1 — Ôn tập ngắt quãng và ngày địa phương)
- **Run ID:** `run-20261222T030620Z-f7a958`
- **Baseline trực tiếp:** `v0.4-03` (`PIANO-V04-03`, Drive ID `1FuSs4SeV9P8JHgiYjiPbiivemhrLQtea`, `12,924,706` bytes, SHA-256 `18fa0f97202408056c5952426ae9272ccf7907ef0f4f0cccc644694e9d50391e`) — **giữ nguyên bản cũ, không ghi đè**.
- **Chuỗi gốc trước đó:** `v0.4-02` (`1mi0Fkk_OTy0Ia96JokjOTtKh3QE2cN1s`), `v0.4-01` (`17ZH9UXUNkx6PcKKBskQII_lN-ULjCWH_`), `v0.3` (`1JayWf_VVPIQpSddsSOuQyDeRsQ9lrDpe`, SHA-256 `5f52e94792a0a2d60d9176d1d3a355841e4bdd146a5af0ef3a1f60c64edd1cd5`), `v0.2` (`1Xb63mX4-uJ3oRYaJVetK_X5UGm2dCBru`), `v0.1` (`1Qk-XuTIU3rYu8L626wHEgMdUxI2A3pv1`).
- **Tài nguyên đồ họa (`assets/`):** Giữ **nguyên byte 25 tệp asset** từ `PIANO-ART-001` (`1QAPIXpoKT0JVbNsqa_9kJIrtI_cUEaT7`). **0 lượt gọi `generate_image`**.

## Điểm mới chính trong `v0.4-04` (`PIANO-V04-04`)
- **Ngày địa phương (`Asia/Ho_Chi_Minh` mặc định) thay hoàn toàn UTC slice:**
  - Loại bỏ toàn bộ `toISOString().slice(0, 10)` và `getUTCDate()/getUTCDay()` khỏi logic ngày học (`studyDates`), lịch 7 ngày qua, lập lịch ôn `+1/+3/+7`, tính quá hạn/đến hạn, tên tệp xuất JSON và hiển thị lịch sử kiểm tra.
  - Bổ sung bộ chọn **Múi giờ ngày học & lịch ôn** (`#timeZoneSelect` tại **Tiến độ & AI**, mặc định `Asia/Ho_Chi_Minh`, hỗ trợ múi giờ thiết bị và các múi giờ chuẩn IANA).
  - Các mốc thời gian lưu trong JSON vẫn giữ chuẩn ISO 8601 UTC (`finishedAt`, `createdAt`, `updatedAt`, `completedAt`) để không mơ hồ khi đổi múi giờ; mọi phép tính ngày lịch dùng số học lịch thuần `Date.UTC(y, m-1, d + n)` miễn nhiễm DST, qua năm (`2026→2027`) và năm nhuận (`2028-02-29`).
- **Hoàn thiện ôn tập ngắt quãng `1 / 3 / 7` ngày (IES Rec. 5):**
  - Thẻ **Ôn tập ngắt quãng** ngay trên màn hình **Hôm nay** với 4 trạng thái rõ ràng: **`overdue` (Quá hạn X ngày)**, **`due` (Đến hạn hôm nay)**, **`upcoming` (Sắp tới • còn X ngày)** và **`done` (Đã hoàn thành)** trong mục gập lại.
  - Chỉ đánh dấu **đúng một mục ôn** (`done: true`, kèm `completedLocalDate`, `completedScore`, `completedQuizId`) khi kết quả kiểm tra lý thuyết đạt **`≥80%`**; chưa đạt thì giữ nguyên `due`/`overdue`, tăng `attemptCount`, và **không** khóa lại bài đã mở.
  - Bảo toàn `reviewId` trong `sessionsByLesson` khi tải lại trang (`F5`) giữa phiên ôn hoặc bấm **Làm đề kiểm tra mới (khác đề)**.
  - **Không nhân bản** nhiệm vụ khi ôn lại, hoàn thành chu kỳ hoặc reload (`scheduleInitialReviews` kiểm tra trùng trên toàn bộ `done` lẫn chưa `done`). Không chốt sớm các mục `upcoming`.
  - **Không phạt kỹ năng thực hành:** Phòng luyện tập và bài thực hành ghi rõ **`Tự chọn • Không trừ điểm`**, không khóa bài học.
- **Lịch gợi ý buổi học 7 ngày động:**
  - Cập nhật trực tiếp theo mục ôn quá hạn/đến hạn/sắp tới, bài chính tiếp theo, chế độ **`45/60 phút`** và **`Có đàn / Không đàn`**, hiển thị 3 khối buổi học hôm nay và lịch 7 ngày tới theo ngày địa phương.
- **Tương thích ngược & Migration nhập JSON (`v0.1–v0.4-03` → `v0.4-04`):**
  - Giữ nguyên `schemaVersion = 1` và `localStorage["toto_piano_state_v1"]` (bổ sung `dateModelVersion: 2`, `preferences.timeZone`, `migrationMeta` và các trường metadata tùy chọn trên `reviews`).
  - `normalizeReviewsState()` & `normalizeStudyDates()` gộp trùng `reviews` (ưu tiên `done: true` không làm sống lại mục đã xong), chuẩn hóa ISO timestamp/`DD/MM/YYYY`/`YYYY/MM/DD`, bù `dueDate` thiếu, loại bỏ ngày lỗi (`2026-02-31`), trích bổ sung ngày địa phương từ `quizHistory[].finishedAt`, và kiểm tra kiểu mảng khi nhập JSON.
- **Kế thừa trọn vẹn:** Sửa nhạc lý 180 câu & khuông kép có dấu hóa (`PIANO-V04-01`), bảo toàn đa phiên & chế độ xem kết quả chỉ đọc (`PIANO-V04-02`), thuật toán `computeInterval` (`d2`, `A8`) & khuông SVG tự mở rộng `viewBox` (`PIANO-V04-03`).

## Cách mở sử dụng
1. Giải nén toàn bộ thư mục `Toto-Piano-Music-Universe/` giữ nguyên `index.html` + `assets/`.
2. Mở trực tiếp `index.html` bằng Safari/Chrome/Edge (`file://` offline).
3. Chạm **🔇 Âm thanh** ở góc trên để bật Web Audio (mặc định tắt để an toàn trên Safari iPad).

## Tài liệu đi kèm
- `CHANGELOG.md` — Chi tiết thay đổi từng phiên bản.
- `docs/QA_REPORT.md` — Kết quả kiểm thử Node + Playwright Chromium (`v0.4-04`, **40/40 PASS** qua `00:00–06:59`, chuyển ngày, năm nhuận, review 1/3/7, legacy import, 4 viewport) & giới hạn thực tế.
- `docs/ROLLBACK.md` — Hướng dẫn khôi phục về `v0.4-03` / `v0.4-02` / `v0.4-01` / `v0.3` / `v0.2` / `v0.1`.
- `docs/SYNC_AND_AI_BRIDGE.md` — Đặc tả JSON đồng bộ (`dateModelVersion: 2`, `timeZone`, `reviews`, migration) & AI Bridge.
- `docs/MUSIC_THEORY_AUDIT_v0.4.md` — Kiểm toán 180 câu hỏi kế thừa từ `PIANO-V04-01`.
- `docs/SOURCES_AND_LICENSES.md` — Nguồn công khai và tình trạng giấy phép.
