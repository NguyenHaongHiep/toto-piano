## `PIANO-V04-UI-SPARKLE-01` (`v0.4-ui-sparkle-01` — 2026-12-22, Run `run-20261222T130300Z-7830f9`)
- **Nền tảng:** sao chép và xác minh nguyên vẹn baseline `PIANO-V04-09` (`SHA-256: 1da42c2e27a3d624e87ecad911d9b4b9fac7c34d25c3cd9835f0b0083d39f1a7`); giữ nguyên byte `30/30` tệp `assets/`, `4/4` tệp `vendor/pdfjs/`, `8/8` tài liệu lịch sử trong `docs/`.
- **Giao diện mới:** nền `#f4f2fc`, chữ `#1e1b4b`, tím `#8b5cf6` / cyan / hồng, thẻ kính trắng mờ, tinh vân + cung quỹ đạo SVG nét đứt + sao 4 cánh lấp lánh; Hero & Bản đồ kiến thức dùng nền chàm/tím tối kèm hiệu ứng hành tinh đang học trôi nhẹ.
- **Điều hướng:** thay header ngang/bottom nav bằng Sidebar kính cố định (`≥960px`) kèm thẻ tiến độ thật và menu ngăn kéo có backdrop (`<960px`), hỗ trợ `Escape` và chạm backdrop; biểu tượng loa SVG sắc nét.
- **Dashboard:** bổ sung thẻ Hành trình 8 hành tinh dữ liệu thật, cập nhật badge Hero động cho cả 4 hành tinh và nhãn thống kê 12 bài.
- **Chuyển cảnh sóng lấp lánh:** `SparkleTransition` dùng `clip-path: circle(...)` giữ panel cũ phía dưới + canvas `pointer-events: none` vẽ vòng sáng & hạt sao 4 cánh sprite prerender (`DPR ≤ 2`, thích ứng iPad, `650 ms` mặc định, hủy sạch khi bấm nhanh / resize / đổi hướng / ẩn tab / reduced-motion). Thêm tùy chọn trong modal **Âm thanh & Truy cập** (tương thích ngược JSON cũ).
- **Sửa tương phản phát hiện qua kiểm tra ảnh chụp:** `.tutor-bubble`, `.session-timer-pill`, `.step-pill.completed`, `.piano-scroll`, thanh trạng thái PDF.js, `.sheet-page-input`, `.sheet-page-pill`, `.is-active`, khoảng cách modal vừa màn hình `768px`, xóa 3 chấm tròn nhỏ sau chữ hero mobile.
- **QA:** `52/52 PASS, 0 FAIL` (Playwright Chromium `file://` offline, `0` lỗi console/page, `0` yêu cầu mạng ngoài). Giới hạn: chưa test trên iPad Safari thật/Windows Edge thật; không có URL HTTPS xem trước (blocker `PIANO-V04-07`).

---

# Nhật ký Thay đổi (Changelog) — Toto Piano Music Universe

## v0.4 Final (`Toto-Piano-v0.4`) — `PIANO-V04-09` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)

- **Run ID:** `run-20261222T090441Z-41f603` | **Baseline:** `PIANO-V04-08` (`1F1q0V83I6nbnWB00ZK4YrNApMEobEKZI`, SHA-256 `faeb0c7046fa574917132b31b97cd48d74765c2191cc57447289cdb9c825cd10`).
- **MỚI — Hành tinh 4: Hợp âm ba trưởng & thứ (`C–F–G–Am–Dm–Em`):**
  - `MusicSVG`: thêm `analyzeTriad` (kiểm tra độc lập bậc diatonic + bán cung, bắt lỗi chính tả đồng âm như `D–G♭–A` thay vì `D–F♯–A`, phân biệt `M`/`m`/`dim`/`aug`), `renderTriadStaffSVG` (Khóa Sol/Fa, `harmonic`/`broken`/`both`, tự mở rộng viewBox, nhãn khoảng `M3 (4)` / `m3 (3)` và số ngón có nền halo `#FAF8FF` chống đè vạch, ẩn tuyệt đối khi `hideAltNotes=true`), `renderTriadPianoSVG` (tô phím theo MIDI nên xử lý đúng `B♭`, `E♭`, `A♭`, kèm cung bán cung & số ngón), `renderChordComparisonTableHTML`, `renderDiatonicTriadsTableHTML`.
  - `TotoAudio`: thêm `playChord(notes, mode, stepMs)` (cân bằng âm lượng 3 bè `0.46`, hỗ trợ `harmonic`, `broken`/`arpeggio`, `both`, tự giảm nhạc nền auto-duck).
  - Giáo trình mới (`TotoData`): `l4_1` (Hợp âm ba trưởng `M3+m3`), `l4_2` (Hợp âm ba thứ `m3+M3` & so sánh `C`/`Cm`, `A`/`Am`), `l4_3` (Ứng dụng 6 hợp âm `C–F–G–Am–Dm–Em`, bậc La Mã `I–ii–iii–IV–V–vi`, nốt chung, số ngón `RH 1–3–5` / `LH 5–3–1`, lưu ý `B°` thuộc Hành tinh 5).
  - **60 câu hỏi kiểm tra mới** (30 Form A + 30 Form B hoàn toàn khác nhau, 0 trùng prompt/visual, 0 rò rỉ đáp án, cân bằng `[15, 15, 15, 15]`). Tổng toàn app: **12 bài / 240 câu hỏi**, phân bố đáp án chính xác tuyệt đối **`[60, 60, 60, 60]`**.
  - Thêm **Triad Lab tương tác**, bổ trợ **`SUP-CHORD-01`** (tra cứu & nghe cả 6 hợp âm trên 2 khóa + phím đàn), bài tập **`PRAC-06`** (`Khúc Dạo Sáu Hợp Âm`), 12 thanh thành thạo kỹ năng ở tab Tiến độ.
  - Chuỗi mở khóa tuần tự: `l3_3` (`nextLessonId: 'l4_1'`) ≥80% chỉ mở `l4_1`; `l4_1 → l4_2 → l4_3`; `l4_3` ≥80% bật `planet5Unlocked = true` (chỉ roadmap).
- **Polish QA tích hợp cuối:** nâng nút pill phiên dở khác (`.other-sessions-strip button`) từ `36px` lên `min-height: 44px` (fix toàn bộ touch target trên di động `390×844`), mở rộng lề phải khung quãng `renderTriadStaffSVG` (`78px → 106px`) + halo trắng mờ sau chữ, cập nhật câu gợi ý gia sư Bước 3 cho đúng chế độ Triad/Interval Lab.
- **Bảo toàn nguyên byte:** 38/38 tệp `assets/` (`25` gốc `PIANO-ART-001` + `4` `tutor_v2` WebP + manifest), `vendor/pdfjs/` (4 tệp), các báo cáo lịch sử (`MUSIC_THEORY_AUDIT_v0.4.md`, `QUIZ_B_OVERLAP_AUDIT_v0.4-06.md`, `ANIMATION_AND_TUTOR_V04_08.md`, `SYNC_AND_AI_BRIDGE.md`).
- **Tài liệu mới:** `docs/V04_FINAL_RECONCILIATION_9_TASKS.md` (bảng đối chiếu 9 task `PIANO-V04-01..09` + `PIANO-SKILL-ANIMATE-001`).
- **Chi phí:** `0 VNĐ`, `0` lượt `generate_image`, `0` API trả phí, `PRIVATE_ONLY`.

---

# Changelog — `v0.4-08` (`PIANO-V04-08`, Run `run-20261222T080545Z-6dbaba`)

- **Thêm `assets/tutor_v2/` (4 chân dung WebP `640×800` + `manifest.json`, `216.4 KB` tổng cộng):**
  - `tutor_v2_01_teaching.webp` (`55,452` B) — giảng bài, tay phải chỉ nhẹ.
  - `tutor_v2_02_thinking.webp` (`54,112` B) — suy nghĩ/gợi ý, ngón trỏ chạm nhẹ má, sao 4 cánh.
  - `tutor_v2_03_encouraging.webp` (`55,218` B) — khích lệ, tay đặt lên ngực, ánh mắt dịu.
  - `tutor_v2_04_happy.webp` (`56,860` B) — vui/hoàn thành, nụ cười rạng rỡ, hai tay đan nhẹ, hào quang vàng-xanh.
  - Toàn bộ sinh từ 1 thiết kế gốc (`generate_image` tích hợp sẵn, `3:4` → crop `4:5` `640×800`, 0 chi phí ngoài gói), không sao chép nhân vật nguồn, không text/watermark.
- **Fallback an toàn:** `TUTOR_ASSETS` giữ `fallbackSrc` trỏ về 4 SVG `PIANO-ART-001` nguyên byte trong `assets/tutor/`.
- **Cập nhật `index.html` (chỉ CSS, `TotoAudio` warp SFX, `TUTOR_ASSETS`, `setTutor`, `renderTutorDock`, `launchWarpToTarget`, `renderModalOnly`, `data-reduced-motion`, `tab-hidden`, version string `0.4-08`):**
  - Áp dụng **Animate UI Path C** motion tokens (`HANDOFF_PIANO_V04_08.md`), `@property --glass-blur-level`, khóa `is-settled` tránh phát lại animation khi re-render modal đang mở.
  - Bọc `7/7` `:hover` trong `@media (hover: hover) and (pointer: fine)`; `:active` press scale `0.97` (nút) / `0.985` (thẻ hành tinh, đáp án quiz); `0` `transition: all`; `0` hover scale.
  - Xếp chồng 4 ảnh gia sư `grid-area: 1 / 1` + crossfade `150ms` + `blur(2px)` + `aria-live="polite"` + rung khích lệ nhẹ `±3px` (tắt khi reduced motion).
  - Thêm hiệu ứng trượt nhẹ chuyển bước (`study-step-enter`) chỉ khi người học bấm chuyển bước (không chạy khi mới mở/khôi phục phiên).
  - Nâng cấp **Warp v2** compositor-only (`translate3d`/`scale`/`opacity`, 6 lớp + nebula bloom + thanh tiến trình), focus ngay nút `Bỏ qua`, hỗ trợ `Escape`, nút bật/tắt âm du hành ngay trên HUD, chặn double-trigger, hàm `TotoAudio.stopWarpSfx()` cắt âm mượt `60ms`, và tạm dừng loop bằng `visibilitychange` (`body.tab-hidden`).
  - **Sửa lỗi QA:** xóa thẻ `</div>` dư trong `renderLessonView` để `.tutor-dock` bám đúng cột phải (desktop) và xếp trên cùng (mobile); rút gọn chú thích ảnh hero thành 1 dòng `Gia sư Thiên Hà • Sẵn sàng`.
- **Bảo toàn nguyên byte:** 25/25 `assets/` gốc (`PIANO-ART-001`), 4/4 `vendor/pdfjs/`, inline script 1 (`MusicSVG`), inline script 3 (`TotoData`, 9 bài / 180 câu hỏi), các báo cáo kiểm toán cũ.
- **Không đổi:** `schemaVersion`, khóa `localStorage`, logic nhạc lý, phiên học đa bài, lịch ôn 1/3/7 ngày, PDF.js offline.

---

# Nhật ký Thay đổi (Changelog) — Toto Piano Music Universe

## v0.4-06 — `PIANO-V04-06` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)

- **Nguồn gốc (Baseline):** Bản nháp riêng tư mới xây trực tiếp từ **`v0.4-05`** (`PIANO-V04-05`, Drive ID `1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA`, `13,362,732` bytes, SHA-256 `91812dbb816a8dba072debd74911f457bd393e5468ddd5a243ec360b72a6d63e` — giữ nguyên, không chỉnh sửa).
- **Bảo toàn nền tảng:** Giữ **nguyên byte 25/25 asset `PIANO-ART-001`**, **4/4 tệp `vendor/pdfjs/`** (`pdfjs-dist` v3.2.146 Apache-2.0), **`docs/MUSIC_THEORY_AUDIT_v0.4.md`**, **`docs/SYNC_AND_AI_BRIDGE.md`**, và hai khối `<script>` **`MusicSVG`** & **`TotoAudio`**. Giữ nguyên mọi sửa lỗi `v0.4-01..05`. **0 VNĐ chi phí phát sinh.**
- **Cải thiện toàn diện Đề B & cân bằng vị trí đáp án trên 180 câu (xem `docs/QUIZ_B_OVERLAP_AUDIT_v0.4-06.md`):**
  - **Trùng prompt A ↔ B:** `23/90` → **`0/90`** (`l3_1`: 3→0, `l3_2`: 10→0, `l3_3`: 10→0).
  - **Trùng nguyên vẹn dữ liệu hình SVG A ↔ B:** `18/90` → **`0/90`** (`l1_1`: 1→0, `l1_2`: 7→0, `l1_3`: 8→0, `l2_1`: 1→0, `l2_2`: 1→0).
  - **Trùng lõi dữ liệu nhạc lý A ↔ B:** `20/90` → **`0/90`** (thêm `l2_3`: 2→0).
  - **Trùng vị trí đáp án cùng số câu (`sameSlot`):** `55/90` → **`0/90`**.
  - **Trùng giá trị đáp án cùng số câu (`sameAnsPos`):** `19/90` → **`2/90`** (`l3_1`: 4→0, `l3_2`: 5→0, `l3_3`: 6→0, `l1_1`: 2→0).
  - **Cân bằng phân bố đáp án `[A, B, C, D]`:** từ lệch nghiêm trọng (`v0.4-05`: Đề A `[33,45,11,1]`, Đề B `[32,44,13,1]`, riêng **`l3_3` 10/10 ở nút A!**) sang Đề A `[21,21,24,24]`, Đề B `[24,24,21,21]` — tổng 180 câu **`[45,45,45,45]` (chính xác 25% mỗi nút)**. Đề A giữ nguyên 100% ID, prompt, SVG, đáp án và giải thích (chỉ đảo thứ tự hiển thị `options`).
  - **Từng bài nổi bật:** `l1_1` (`1_1b_8` hỏi khoảng cách `1 quãng tám`, `1_1b_9` thay `F3` bằng `E4–F4`, `1_1b_10` tắt `showLabels: false` và chuyển sang `G4` hỏi `Ngón 5`); `l1_2` & `l1_3` (ngữ cảnh 2–3 nốt có `highlightRing: true`, đọc cặp `F4→G4`, `F3→E3`, `G3→A3`, thừa nhận minh bạch 6/10 trùng tên nốt đơn do phạm vi chỉ gồm 11 nốt `C4–F5`/`G2–C4`); `l2_1` (`2_1b_6`, `2_1b_9`); `l2_2` (`2_2b_6`); `l2_3` (`2_3b_1`, `2_3b_6`, `2_3b_7`, `2_3b_10`); `l3_1..l3_3` (viết mới 30 prompt, đảo thứ tự câu).
  - **Schema & compat JSON:** Giữ nguyên `schemaVersion = 1`, `localStorage["toto_piano_state_v1"]`, chỉ đổi nhãn xuất JSON sang `version: '0.4-06'`.

---

## v0.4-05 (`PIANO-V04-05`, Run `run-20261222T050253Z-0894b8`, `2026-12-22`) — Thư viện bản nhạc: Xem ảnh & PDF nhiều trang offline

- **Baseline:** `v0.4-04` (`PIANO-V04-04`, Drive ID `1WhHQ7EF-5jXEQEmqoQdPWLL51kY6fatZ`, SHA-256 `36ba1430982aff4424140250e7108e0f05462bf449ca5bafacb752c607025ee6`). Giữ nguyên byte 25 asset `PIANO-ART-001`, 3 khối script nhạc lý (`MusicSVG`, `TotoAudio`, `TotoData`) và `docs/MUSIC_THEORY_AUDIT_v0.4.md`.
- **[P1] Trình xem ảnh & PDF nhiều trang hoàn toàn offline (không CDN):**
  - Tích hợp cục bộ `mozilla/pdfjs-dist` v3.2.146 (`legacy` UMD, **Apache-2.0**, `vendor/pdfjs/pdf.min.js` + `pdf.worker.min.js` + `LICENSE`) tải qua GitHub API chính thức và nạp theo yêu cầu bằng classic `<script>` trên `file://` (tránh lỗi CORS của ES module / Web Worker trên `file://`).
  - **Bảo mật PDF.js (CVE-2024-4367):** bắt buộc truyền `isEvalSupported: false`, `enableScripting: false`, `enableXfa: false`, `disableAutoFetch: true`, `disableStream: true`, `useWorkerFetch: false`, `useSystemFonts: true`.
  - Hỗ trợ **PDF nhiều trang**, **1 ảnh đơn** (PNG/JPEG/WebP/GIF), và **bộ nhiều ảnh bản nhạc** (tự sắp xếp theo số tự nhiên `page2` trước `page10`). Hỗ trợ kéo-thả tệp (`drag & drop`).
  - **Fallback kép:** nút **PDF gốc (Native)** (`<object type="application/pdf">`) + nút **Mở riêng ↗** bằng Blob URL; tự động chuyển về PDF gốc nếu thiếu thư mục `vendor/pdfjs/`.
- **[P1] Chọn trang, zoom/pan chạm, xoay `0°–270°` & mở rộng toàn màn hình:**
  - Nút `‹` / `›`, ô nhập số trang trực tiếp, dải nút nhanh (≤12 trang), **ngăn Mục lục (Thumbnails)** thu gọn được (dựng tối đa 24 thumbnail PDF lazy để tiết kiệm RAM iPad).
  - Zoom `50%–300%` (`−`, đặt lại `100%`, `+`, **Vừa ngang**, **Vừa trang**), kéo-thả pan bằng Pointer Events, chụm 2 ngón pinch-zoom, `Ctrl/Cmd + Wheel` trên Windows, phím tắt (`←/→`, `+/−`, `0`, `R`, `M`, `Esc`).
  - Xoay `0°/90°/180°/270°`, tôn trọng cả metadata `/Rotate` sẵn có của PDF. Tự động refit khi xoay iPad (`resize` / `orientationchange`), trang dài luôn bắt đầu từ **đỉnh trang (`panY = 0`)**.
  - Chế độ **Mở rộng** phủ toàn viewport (`100dvh`, an toàn trên iPad Safari không phụ thuộc Fullscreen API).
- **[P1] Đánh dấu & ghim ô nhịp theo trang/tọa độ:**
  - Chế độ **Ghim ô nhịp** chạm thẳng lên trang để đặt pin tọa độ chuẩn hóa `(pinX, pinY)` theo hệ chưa xoay; khi xoay `90°/180°/270°` hay zoom/pan, pin vẫn bám đúng ô nhịp!
  - Hỗ trợ **Sửa**, **Xóa**, **Lọc** (`Tất cả` / `Bản đang mở` / `Trang hiện tại`), **Xem Tr.X** (nhảy thẳng tới trang & nháy sáng tôn trọng `prefers-reduced-motion`), và liên kết **Ôn bổ trợ → Quay lại đúng Trang & Ô nhịp**.
  - Prompt AI Bridge (`generateAiPrompt('sheet')`) bổ sung số trang.
- **[P1] Kiểm định định dạng cục bộ & vòng đời Object URL:**
  - Kiểm tra **chữ ký magic bytes** (`%PDF-`, PNG, JPEG, WebP, GIF), tệp rỗng `0 byte`, giới hạn cứng `100 MB` (cảnh báo mềm `>25 MB`), chặn **SVG** (tránh mã kịch bản ẩn), cảnh báo nếu đuôi tệp lệch magic bytes, xử lý lỗi ảnh hỏng (`<img> onerror`) và **PDF lỗi cấu trúc / PDF có mật khẩu** (mở khóa cục bộ, không lưu mật khẩu).
  - Bộ đếm `sheetActiveUrls` đảm bảo **thu hồi `URL.revokeObjectURL()`** ngay khi đổi tệp, bấm **Đóng**, hoặc `pagehide` / `beforeunload`.
- **Polish sau kiểm thử hình ảnh Playwright:** thêm `.sheet-loading-overlay[hidden] { display: none !important; }`, khóa tuần tự `pdfRenderSeq` loại bỏ race condition khi đổi trang nhanh, thu gọn khung chọn tệp (`.has-file`) để tối ưu vùng hiển thị trên iPad, và căn đỉnh trang (`panY=0`).
- **Tương thích dữ liệu cũ:** giữ `schemaVersion = 1` & `toto_piano_state_v1`, tự chuẩn hóa `sheetBookmarks` từ `v0.1–v0.4-04` (mặc định `pageNumber: 1, pinX: null, pinY: null, sheetKey: ''`) và từ chối JSON nếu `sheetBookmarks` không phải mảng.

---

# Changelog — Toto Piano: Music Universe

## v0.4-04 — `PIANO-V04-04` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)

- **Nguồn gốc (Baseline):** Bản nháp riêng tư mới xây từ **`v0.4-03`** (`PIANO-V04-03`, Drive ID `1FuSs4SeV9P8JHgiYjiPbiivemhrLQtea`, `12,924,706` bytes, SHA-256 `18fa0f97202408056c5952426ae9272ccf7907ef0f4f0cccc644694e9d50391e`). Giữ nguyên 100% các ZIP trước (`v0.4-03`, `v0.4-02`, `v0.4-01`, `v0.3`, `v0.2`, `v0.1`, `PIANO-ART-001`).
- **Asset & mã nguồn nhạc lý:** Giữ **nguyên byte 25 asset** từ `PIANO-ART-001` (`0` lượt `generate_image`, `0` CDN ngoài, **0 VNĐ**). Giữ nguyên **nguyên byte 3 khối `<script>` đầu** (`MusicSVG`, `TotoAudio`, `TotoData`), bảo toàn 100% sửa lỗi `PIANO-V04-01`, `PIANO-V04-02`, `PIANO-V04-03`.
- **Schema & tương thích:** Giữ nguyên `schemaVersion = 1`, `localStorage["toto_piano_state_v1"]`, `sessionsByLesson`, `lastActiveLessonId`, `activeSession` mirror. Bổ sung `dateModelVersion: 2`, `preferences.timeZone` (mặc định `'Asia/Ho_Chi_Minh'`), `migrationMeta`, `sessionsByLesson[id].reviewId`, và metadata tùy chọn trên `reviews` (`baseLocalDate`, `createdAt`, `timeZone`, `sourceQuizId`, `completedAt`, `completedLocalDate`, `completedScore`, `completedQuizId`, `attemptCount`, `lastAttemptAt`, `lastAttemptPct`, `legacyDateImported`).

### Hoàn thiện ôn tập ngắt quãng & ngày địa phương (`PIANO-V04-04`)
1. **[P1] Ngày địa phương (`Asia/Ho_Chi_Minh` / múi giờ người dùng) thay hoàn toàn UTC slice:**
   - Loại bỏ toàn bộ `toISOString().slice(0, 10)` và `getUTCDate()/getUTCDay()` khỏi logic ngày học, lịch 7 ngày qua, lập lịch ôn, tên tệp JSON xuất sao lưu và bảng lịch sử kiểm tra.
   - Bổ sung bộ hàm `isValidTimeZone`, `getUserTimeZone`, `getDeviceTimeZone`, `getLocalDateParts` (`hourCycle: 'h23'`), `parseYmd`, `addDaysYmd`, `diffDaysYmd`, `dayOfWeekYmd`, `normalizeLegacyDateStr`, `formatLocalDateTime`.
   - Thêm `<select id="timeZoneSelect">` (`≥44px`) tại **Tiến độ & AI**; giữ thời gian lưu gốc ISO UTC (`finishedAt`/`updatedAt`/`createdAt`) và hiển thị theo múi giờ người dùng.
2. **[P1] Hoàn thiện chu kỳ ôn tập ngắt quãng `1 / 3 / 7` ngày (IES Rec. 5):**
   - Bổ sung thẻ **Ôn tập ngắt quãng** trên màn hình **Hôm nay** phân tách rõ 4 trạng thái động: **`overdue` (Quá hạn X ngày)**, **`due` (Đến hạn hôm nay)**, **`upcoming` (Sắp tới • còn X ngày)**, **`done` (Đã hoàn thành)** trong `<details>` lịch sử.
   - `evaluateReviewOnQuizSubmit()` chỉ đánh dấu **đúng 1 mục** `due`/`overdue` khi quiz lý thuyết đạt **`≥80%`**; điểm `<80%` giữ nguyên trạng thái đến hạn/quá hạn, tăng `attemptCount` và **không** khóa lại bài cũ.
   - `scheduleInitialReviews()` kiểm tra trùng trên toàn bộ mục (cả `done` lẫn chưa `done`), đảm bảo **0 nhân bản** khi ôn lại, hoàn thành chu kỳ hoặc reload. Không chốt sớm các mục `upcoming`.
   - Lưu `reviewId` trên `sessionsByLesson[lessonId]` để tải lại trang giữa phiên ôn hoặc bấm **Làm đề kiểm tra mới (khác đề)** vẫn gắn đúng mục ôn; hiển thị `#activeReviewBanner` trong Study Flow và `#reviewOutcomeBanner` ở trang Kết quả.
   - Giữ nguyên chuẩn mở khóa lý thuyết `≥80%`, gắn nhãn rõ **`Tự chọn • Không trừ điểm`** trên Phòng luyện tập & Lịch buổi học (không phạt kỹ năng thực hành).
3. **[P1] Lịch gợi ý buổi học 7 ngày động:**
   - Thay hộp văn bản tĩnh bằng `buildSuggestedSchedule()` với 3 khối buổi học (`reviewMin`/`coreMin`/`practiceMin` tự co giãn theo **`45/60 phút`** và **`Có đàn / Không đàn`**) cùng lưới 7 ngày tới theo ngày địa phương (`data-schedule-date`).
4. **[P1] Migration & kiểm tra dữ liệu nhập JSON cũ:**
   - `normalizeReviewsState()` & `normalizeStudyDates()` gộp mục ôn trùng (`lessonId:intervalDays`, ưu tiên `done: true`), chuẩn hóa ISO timestamp / `YYYY/MM/DD` / `DD/MM/YYYY`, bù `dueDate` bị thiếu, loại ngày không hợp lệ (`2026-02-31`), trích bổ sung ngày địa phương từ `quizHistory[].finishedAt`.
   - Hộp xác nhận nhập JSON (`#importConfirmBox`) hiển thị trước số mục ôn, số mục trùng sẽ gộp, số ngày chuẩn hóa/bỏ lỗi và cảnh báo dữ liệu cũ `v0.1–v0.4-03`; từ chối sạch nếu `reviews` hoặc `progress.studyDates` không phải mảng.
5. **Polish giao diện:** Xếp dọc thứ/ngày trong `.schedule-day-head` tránh ngắt chữ `"Hôm nay"` trên màn hình `1180×820`; căn gọn nút **Đổi múi giờ tại Tiến độ & AI** (`≥44px`); bổ sung CSS `.badge-cyan`.
6. **Ghi nhận chuyển giao:** Không sửa vượt phạm vi (`Sheet Library` xem trước ảnh/PDF → `PIANO-V04-05`, trùng lặp đề A/B Hành tinh 1 → `PIANO-V04-06`, preview HTTPS riêng tư → `PIANO-V04-07`, gia sư/hoạt ảnh du hành → `PIANO-V04-08`, Hành tinh 4 → `PIANO-V04-09`).

---

## v0.4-03 — `PIANO-V04-03` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)

- **Nguồn gốc (Baseline):** Bản nháp riêng tư mới xây từ **`v0.4-02`** (`PIANO-V04-02`, Drive ID `1mi0Fkk_OTy0Ia96JokjOTtKh3QE2cN1s`, `12,919,135` bytes, SHA-256 `de75bce7c06c05e4844f92923c25f167c86de3a975e6f7715820206a000cd3a3`). Giữ nguyên 100% các ZIP trước (`v0.4-02`, `v0.4-01`, `v0.3`, `v0.2`, `v0.1`, `PIANO-ART-001`).
- **Asset & chi phí:** Giữ **nguyên byte 25 asset** từ `PIANO-ART-001` (`0` lượt `generate_image`, `0` CDN ngoài, **0 VNĐ**). Giữ nguyên toàn bộ sửa lỗi nhạc lý `PIANO-V04-01` và đa phiên/bảo toàn nháp `PIANO-V04-02`.
- **Schema & tương thích:** Giữ nguyên `schemaVersion = 1`, `localStorage["toto_piano_state_v1"]`, `sessionsByLesson`, `lastActiveLessonId`, `activeSession` mirror (chỉ đổi nhãn `version: '0.4-03'`).

### Sửa lỗi & cải tiến Interval Lab (`PIANO-V04-03`)
1. **[P0] Sửa `computeInterval(noteA, noteB)` & `INT_QUALITY_TABLE`:**
   - Bổ sung `13: 'A'` vào `INT_QUALITY_TABLE[8]`.
   - `C♯4–D♭4` (và các cặp enharmonic khác tên chữ `E♯4–F4`, `E4–F♭4`, `B♯3–C4`, `F♯4–G♭4`, cả hai chiều) trả về **`short: 'd2'`, `quality: 'd'`, `generic: 2`, `semitones: 0`, `isEnharmonic: true`, `inScope: true`**, khớp 100% metadata `shortCode: 'd2'` trên toàn bộ 60 câu Hành tinh 3 (trước đây trả `'ENH'`).
   - **`C4–C♯5`** (và `C♯5–C4`, `C♭4–C5`) trả về **`short: 'A8'`, `quality: 'A'`, `generic: 8`, `semitones: 13`, `isCompound: false`, `inScope: true`** — sửa lỗi cũ kiểm tra `semitones > 12` khiến `A8` bị gọi nhầm là quãng ghép.
   - Phân loại độc lập theo `generic` (diatonic) và `semitones` (chromatic), quy định rõ 3 nhóm ngoài phạm vi: `compound` (`generic > 8`, vd. `C4–D♭5` = Quãng 9), `spelling_inversion` (`stepDiff < 0`, vd. `C♭4–B♯3`, `E♯4–F♭4`), và `doubly_altered` (`ddN`/`AAN`, vd. `C♯4–C♭5` = `dd8`, `C♭4–C♯5` = `AA8`).
   - Bổ sung `first`, `second`, `direction`, `directionVi`, `directionEn`, `classification`, `isCompound`, `scopeNote`.
   - Bổ sung hàng `13` (`A8 (C4–C♯5)`) và chú thích phân biệt `d2` / `A8` / quãng ghép vào `renderIntervalQualityTableHTML()`.
2. **[P0] Sửa cắt hình SVG trong `renderIntervalStaffSVG`:**
   - Tính biên dọc động (`bottomLineY` & `height` / `viewBox`) cho mọi đầu nốt, đường kẻ phụ, dấu hóa `♯/♭/♮`, cung nối giai điệu, dấu ngoặc hòa âm và nhãn nốt: `C3` Khóa Sol tự mở rộng `viewBox` lên `356×204` (thay vì cắt tại `cy=167 > h=156`); `B4` Khóa Fa tự đẩy `bottomLineY` và mở rộng lên `356×210` (thay vì `cy=-8 < 0`).
   - Xếp nốt chuẩn ký âm cho quãng 2 hòa âm (nốt thấp trái, nốt cao phải) và so le dấu hóa khi sát nhau (`C♯4–D♭4` hòa âm không chồng lấn).
3. **[P1] Interval Lab UX, hướng phát âm & chuẩn chạm `≥44px`:**
   - `triggerIntervalWalk` phát giai điệu theo đúng thứ tự `first → second` (`A → B`, tôn trọng quãng đi xuống); hòa âm phát đồng thời; `walk` chạy đủ bước bán cung `low → high`.
   - Bàn phím SVG Interval Lab tự mở rộng quãng tám khi nốt chọn vượt phạm vi mặc định (`C4–C♯5` hiện rõ phím `C♯5` và đủ 14 chấm `0..13`; `G4–B4` Khóa Fa hiện rõ phím `B4`).
   - Bổ sung nhãn hướng, phạm vi, `scopeNote`, `aria-live="polite"`; nâng chiều cao `.ilab-note-row select` (`40→44px`) và `[data-pick-slot]` (`28→44px`).
4. **Ghi nhận chuyển giao:** Không sửa vượt phạm vi (`reviewQueue` ngày địa phương → `PIANO-V04-04`, xem trước ảnh/PDF → `PIANO-V04-05`, trùng lặp đề A/B Hành tinh 1 → `PIANO-V04-06`, preview HTTPS riêng tư → `PIANO-V04-07`, gia sư/hoạt ảnh du hành → `PIANO-V04-08`, Hành tinh 4 → `PIANO-V04-09`).

---

## v0.4-02 — `PIANO-V04-02` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)
- Tách chế độ xem kết quả chỉ đọc (`ui.lessonViewMode = 'results'`), lưu đa phiên `sessionsByLesson`, bảo vệ nháp bằng modal xác nhận, đồng hồ `⏱ MM:SS` và migration `v0.1–v0.4-01`.

## v0.4-01 — `PIANO-V04-01` (`2026-12-22` UTC / `2026-12-22` Asia/Ho_Chi_Minh)
- Rà soát 180 câu hỏi theo OMT v2 & Hutchinson §4.6/§5.5; áp dụng 17 bản sửa gồm `2_3b_8`, `2_1a_10`, vẽ đủ `♯/♭/♮` trong `renderGrandStaffSVG` & `PRAC-05`, chống lộ nhãn phím đen khi `showLabels === false`.

## v0.3 — `PIANO-EVO-20261222-02` (`2026-12-21` UTC / `2026-12-22` Asia/Ho_Chi_Minh)
- Bổ sung Hành tinh 3: Quãng & Interval Lab (`3.1`, `3.2`, `3.3`, 60 câu Quiz), `PRAC-05`, Reopen Completed Lesson modal, reduced-motion SVG animations, sửa tràn `.study-layout`.

## v0.2 — `PIANO-EVO-20261222-01` (`2026-12-21` UTC / `2026-12-22` Asia/Ho_Chi_Minh)
- Bổ sung Hành tinh 2: Nhịp & Tiết tấu (`2.1`, `2.2`, `2.3`), engine ký âm tiết tấu vector SVG, metronome 3 mức trọng âm, `PRAC-04` (`6/8`), nâng cấp `SUP-RHYTHM-01`, và `syncUnlockChain()`.

## v0.1 — `PIANO-001` (`2026-12-21` UTC)
- Giao bản MVP đầu tiên với Hành tinh 1 (`1.1`, `1.2`, `1.3`), 4 khóa bổ trợ, Phòng luyện tập (`PRAC-01..03`), Thư viện bản nhạc cục bộ, AI Bridge JSON draft/import, Local-first Sync JSON, và tích hợp `PIANO-ART-001`.
