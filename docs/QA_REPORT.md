# Báo cáo QA Cuối cùng — `Toto-Piano-v0.4` (`PIANO-V04-09`)

- **Run ID:** `run-20261222T090441Z-41f603` | **Môi trường:** Chromium Playwright headless, giao thức `file://` hoàn toàn offline (`timezone_id='UTC'` để xác nhận app luôn tính theo `Asia/Ho_Chi_Minh`).
- **Kết quả tự động:** **`48/48 PASS, 0 FAIL`**.
- **Cú pháp JS:** `4/4` inline `<script>` qua `node --check`.
- **Vệ sinh CSS/JS:** `0` `transition: all`, `0` `toISOString().slice(0,10)`, `0` lỗi console, `0` lỗi runtime, `0` yêu cầu HTTP/HTTPS ra ngoài.
- **Toàn vẹn tài nguyên:** `38/38` tệp `assets/` (`25` gốc `PIANO-ART-001` + `4` `tutor_v2` WebP + manifest), `vendor/pdfjs/` (`4` tệp) và 4 báo cáo kiểm toán cũ khớp SHA-256 100% với `PIANO-V04-08`.
- **Cân bằng ngân hàng câu hỏi:** `12` bài học / **`240` câu hỏi A–B**, `0` trùng ID, **`0` trùng prompt A/B ở cả 12 bài**, phân bố đáp án chính xác **`[60, 60, 60, 60]`** (25% mỗi vị trí A/B/C/D).
- **Kiểm tra trực quan (Screenshots):** Đã mở và rà soát trực tiếp ảnh chụp `02_curriculum_p4`, `03_l4_1_theory`, `05_l4_1_triad_lab_treble`, `06_l4_1_triad_lab_bass`, `08_l4_1_quizA`, `10_l4_3_examples_progression`, `11_l4_3_results_passed`, `12_sup_chord_01`, `13_progress_12_skills`, `15_mobile_390_triad_lab`. Đã sửa 3 điểm polish (nút `Bài 3.3 (B4/5)` `36px -> 44px`, halo nhãn quãng/số ngón + mở rộng lề phải `renderTriadStaffSVG`, câu gợi ý gia sư Bước 3 theo đúng chế độ Lab) trước lượt chạy cuối `48/48 PASS`.

| Kiểm thử | Kết quả | Chi tiết |
|---|---|---|
| `fresh_boot_version` | **PASS** | 0.4-09 |
| `fresh_boot_12_lessons` | **PASS** | 12 |
| `fresh_boot_only_l1_1_unlocked` | **PASS** | ['l1_1'] |
| `tutor_v2_hero_webp` | **PASS** | 640x800 WebP loaded |
| `all_240_quiz_integrity` | **PASS** | total=240 errs=[] |
| `all_240_slot_balance_60_each` | **PASS** | [60, 60, 60, 60] |
| `all_12_lessons_zero_prompt_overlap` | **PASS** | {'l1_1': {'A': 10, 'B': 10, 'pOverlap': 0}, 'l1_2': {'A': 10, 'B': 10, 'pOverlap': 0}, 'l1_3': {'A': 10, 'B': 10, 'pOver |
| `regression_v04_01_p0_fixes` | **PASS** | ['1 phần chia (1/3 phách lớn)', 'Thêm 1/4 phách (bằng 1 móc kép)'] |
| `regression_v04_03_computeInterval` | **PASS** | [{'short': 'd2', 'semi': 0, 'enh': True}, {'short': 'A8', 'semi': 13, 'cmp': False}, 'A4', 'd5'] |
| `triad_math_engine` | **PASS** | {'C': ['M', 'C', True], 'Am': ['m', 'Am', True], 'Bdim': ['dim', 'B°', False], 'Caug': ['aug', 'C+', False], 'enhBad': [ |
| `audio_playChord_and_assets_lists` | **PASS** | ['SUP-BASS-01', 'SUP-RHYTHM-01', 'SUP-EAR-01', 'SUP-TECH-01', 'SUP-CHORD-01'] |
| `migration_l3_3_unlocks_ONLY_l4_1` | **PASS** | ['l1_1', 'l1_2', 'l1_3', 'l2_1', 'l2_2', 'l2_3', 'l3_1', 'l3_2', 'l3_3', 'l4_1'] |
| `migration_tz_asia_hcm` | **PASS** | ['Asia/Ho_Chi_Minh', 2] |
| `curriculum_p4_playable` | **PASS** | P4 lessons & SUP-CHORD-01 visible |
| `regression_v04_02_readonly_results_preserves_l3_3` | **PASS** | rev 12->12 |
| `l4_1_theory_svg_no_clip` | **PASS** | [] |
| `l4_1_examples_svg_no_clip` | **PASS** | [] |
| `triad_lab_rejects_wrong_chord` | **PASS** | ✗ 3 nốt đang chọn (F4–G♯4–B4) chưa xếp theo 2 quãng 3 liên tiếp (vị trí gốc). Mẹ |
| `triad_lab_accepts_F_major` | **PASS** | ✓ Chuẩn xác! F4–A4–C5 là hợp âm Fa trưởng (M3 + m3 = 4 + 3 ST). |
| `triad_lab_rejects_enharmonic_Gb4_for_D_major` | **PASS** | ✗ 3 nốt đang chọn (D4–G♭4–A4) chưa xếp theo 2 quãng 3 liên tiếp (vị trí gốc). Nghe giống hợp âm ba t |
| `triad_lab_accepts_D_major_sharp` | **PASS** | ✓ Chính xác tuyệt đối! D4–F♯4–A4 có M3 (4 ST) ở dưới + m3 (3 ST) ở trên = D trưở |
| `triad_lab_bass_svg_no_clip` | **PASS** | [] |
| `l4_1_practice_non_gating` | **PASS** | non-gating badge shown |
| `l4_1_quizA_zero_svg_leaks` | **PASS** | [] |
| `l4_1_quizA_svg_no_clip` | **PASS** | [] |
| `l4_1_quizA_7_10_stays_locked` | **PASS** | ['l1_1', 'l1_2', 'l1_3', 'l2_1', 'l2_2', 'l2_3', 'l3_1', 'l3_2', 'l3_3', 'l4_1'] |
| `l4_1_retest_switches_to_form_B` | **PASS** | B |
| `l4_1_quizB_zero_svg_leaks` | **PASS** | [] |
| `l4_1_quizB_8_10_unlocks_l4_2_and_reviews` | **PASS** | [['l1_1', 'l1_2', 'l1_3', 'l2_1', 'l2_2', 'l2_3', 'l3_1', 'l3_2', 'l3_3', 'l4_1', 'l4_2'], 3] |
| `warp_v2_to_l4_2` | **PASS** | {'overlay': True, 'layers': 5, 'skipFocused': True, 'label': 'Đang du hành sang Bài 4.2: Hợp âm ba thứ'} |
| `l4_2_quizA_zero_svg_leaks` | **PASS** | [] |
| `l4_2_8_10_unlocks_l4_3` | **PASS** | ['l1_1', 'l1_2', 'l1_3', 'l2_1', 'l2_2', 'l2_3', 'l3_1', 'l3_2', 'l3_3', 'l4_1', 'l4_2', 'l4_3'] |
| `l4_3_7_10_keeps_planet5_locked` | **PASS** | False |
| `l4_3_quizB_zero_svg_leaks` | **PASS** | [] |
| `l4_3_8_10_unlocks_planet5_roadmap` | **PASS** | True |
| `sup_chord_01_all_6_chords_ok` | **PASS** | [] |
| `prac_06_renders_cleanly` | **PASS** | [] |
| `progress_view_12_skills` | **PASS** | 12 skill bars rendered |
| `regression_v04_05_pdfjs_offline_2p_rotate_revoke` | **PASS** | ['pdfjs', 2, 2, 90, 0] |
| `viewport_1180x820_curriculum_ok` | **PASS** | {'overflow': 0, 'smallBtns': []} |
| `viewport_820x1180_curriculum_ok` | **PASS** | {'overflow': 0, 'smallBtns': []} |
| `viewport_390x844_curriculum_ok` | **PASS** | {'overflow': 0, 'smallBtns': []} |
| `viewport_1366x768_curriculum_ok` | **PASS** | {'overflow': 0, 'smallBtns': []} |
| `viewport_390x844_triad_lab_ok` | **PASS** | {'overflow': 0, 'smallBtns': []} |
| `reduced_motion_respected` | **PASS** | True |
| `zero_console_errors` | **PASS** | [] |
| `zero_page_errors` | **PASS** | [] |
| `zero_external_requests` | **PASS** | [] |

## Giới hạn Trung thực & Lưu ý Bàn giao
1. **Chưa kiểm thử trên phần cứng thật iPad Safari & Windows Edge** (âm thanh loa thật Web Audio, cử chỉ pinch 2 ngón vật lý, hiệu năng WebKit `@property`/`backdrop-filter`).
2. **Không có URL preview HTTPS từ xa** (giữ nguyên blocker hosting 0 đ / `PRIVATE_ONLY` của `PIANO-V04-07`).
3. **Chi tiết nhỏ còn tồn từ `v0.4-06`:** `renderRhythmSVG` (giữ nguyên để tránh hồi quy Hành tinh 2) chưa vẽ ký hiệu `>` cho thuộc tính `accent: true` trên câu `2_3b_6`.
4. **Hành tinh 5–8:** ở trạng thái roadmap (chưa xây nội dung bài học).

---

# Báo cáo QA — Toto Piano Music Universe **v0.4-08** (`PIANO-V04-08`)

- **Run ID:** `run-20261222T080545Z-6dbaba`
- **Môi trường:** Headless Chromium (Playwright Python), mở trực tiếp **`file://` offline** (0 server, 0 internet).
- **Tổng kết:** **`33/33 PASS`**, `0` console error (trên app thật), `0` page error, `0` external HTTP/HTTPS request.
- **Kiểm tra thị giác trực tiếp:** Đã mở và rà soát cả **11 ảnh chụp màn hình**, bao gồm **mid-animation frames** cho modal Celestial Glass (`02_modal_audio_mid.png`), trượt bước học (`04_step_slide_and_swap_mid.png`), crossfade chữ/ảnh gia sư (`06a_tutor_swap_mid.png`), chuyển cảnh Warp v2 (`09_warp_mid_land.png`), và Warp giảm chuyển động iPad dọc (`11_warp_reduced_portrait.png`).
- **Lỗi thật phát hiện & đã sửa ngay trong phiên QA:**
  1. Thẻ `</div>` dư trong `renderLessonView` làm `.tutor-dock` rơi xuống hàng dưới thay vì cột phải (`y=1499`) → đã sửa, xác minh `sideBySide: true` (`dockLeft=914 >= cardRight=898`) trên desktop và `dockBottom=417 <= mainTop=433` trên mobile (`0px` chồng lấn).
  2. Chú thích dưới ảnh hero bị rớt 1 chữ xuống dòng 2 → rút gọn thành `Gia sư Thiên Hà • Sẵn sàng` kèm `white-space: nowrap`.

| Hạng mục kiểm thử | Trạng thái | Chi tiết |
|---|---|---|
| `orig_25_assets_byte_identical` | **PASS** | checked=25, mismatches=[] |
| `vendor_pdfjs_4_byte_identical` | **PASS** | checked=4, mismatches=[] |
| `doc_preserved_MUSIC_THEORY_AUDIT_v0.4.md` | **PASS** |  |
| `doc_preserved_QUIZ_B_OVERLAP_AUDIT_v0.4-06.md` | **PASS** |  |
| `doc_preserved_SYNC_AND_AI_BRIDGE.md` | **PASS** |  |
| `css_no_transition_all` | **PASS** |  |
| `css_property_glass_blur` | **PASS** |  |
| `css_all_hover_gated` | **PASS** | ungated=0 |
| `boot_tutor_v2_meta` | **PASS** | v2 |
| `viewport_today_ipad_land` | **PASS** | overflow=0px, badBtns=[], hero=[{'src': 'assets/tutor_v2/tutor_v2_01_teaching.webp', 'ok': True, 'nw': 640, 'nh': 800}] |
| `viewport_today_ipad_port` | **PASS** | overflow=0px, badBtns=[], hero=[{'src': 'assets/tutor_v2/tutor_v2_01_teaching.webp', 'ok': True, 'nw': 640, 'nh': 800}] |
| `viewport_today_mobile` | **PASS** | overflow=0px, badBtns=[], hero=[{'src': 'assets/tutor_v2/tutor_v2_01_teaching.webp', 'ok': True, 'nw': 640, 'nh': 800}] |
| `viewport_today_desktop` | **PASS** | overflow=0px, badBtns=[], hero=[{'src': 'assets/tutor_v2/tutor_v2_01_teaching.webp', 'ok': True, 'nw': 640, 'nh': 800}] |
| `modal_no_replay_on_rerender` | **PASS** |  |
| `tutor_dock_4_layer_stack` | **PASS** | pos={'dockLeft': 914, 'cardRight': 898, 'dockTop': 156, 'cardTop': 156, 'sideBySide': True}, layers=4 |
| `step_enter_anim_and_thinking` | **PASS** | mid_cls=True, mood=thinking, bub_transform=none |
| `tutor_encouraging_on_mistake` | **PASS** | {'mood': 'encouraging', 'nudge': True} |
| `tutor_happy_on_correct` | **PASS** | happy |
| `mobile_study_dock_no_overlap` | **PASS** | {'overflow': 0, 'dockBottom': 417, 'mainTop': 433, 'noOverlap': True} |
| `quiz_7_10_locked_no_warp` | **PASS** | {'unlocked': ['l1_1'], 'hasWarpBtn': False, 'warpOverlay': False, 'mood': 'encouraging'} |
| `quiz_8_10_unlocked_gated_warp` | **PASS** | {'unlocked': ['l1_1', 'l1_2'], 'hasWarpBtn': True, 'warpOverlay': False, 'mood': 'happy'} |
| `warp_v2_overlay_focus_assets` | **PASS** | {'overlays': 1, 'focusedSkip': True, 'skipH': 44, 'sfxH': 44, 'imgs': [{'src': 'assets/backgrounds/bg_warp_16x9.png', 'ok': True}, {'src': ' |
| `warp_sfx_toggle_works` | **PASS** | {'txt': '🔇 Âm du hành: Tắt', 'st': False, 'act': True} -> {'txt': '🔊 Âm du hành: Bật', 'st': True} |
| `warp_escape_skip_lands_l1_2` | **PASS** | {'overlayGone': True, 'warpActive': False, 'lesson': 'l1_2'} |
| `reduced_motion_in_app_toggle` | **PASS** | {'attr': 'true', 'travel': '0', 'bodyCls': True} |
| `visibility_tab_hidden_css_rule` | **PASS** | tutor-frame::after playState=paused |
| `reduced_motion_os_media` | **PASS** | {'eff': True, 'travel': '0'} |
| `warp_reduced_motion_portrait` | **PASS** | {'hasReducedCls': True, 'noStreaks': True, 'bgAnim': 'none', 'bgSrc': 'assets/backgrounds/bg_warp_portrait.png'} |
| `regressions_v04_01_to_06` | **PASS** | ver=0.4-08, q238='1 phần chia (1/3 phách lớn)', d2=enharmonic_simple, A8=13:false, A4, d5, tz=Asia/Ho_Chi_Minh, dmv=2, pdfjs=3.2.146 (lazy o |
| `zero_console_errors_real_app` | **PASS** | [] |
| `tutor_webp_to_svg_fallback` | **PASS** | {'src': 'assets/tutor/tutor_01_teaching.svg', 'ok': True} |
| `zero_page_errors` | **PASS** | [] |
| `zero_external_requests` | **PASS** | [] |

## Giới hạn trung thực (chưa kiểm thử thực tế)
- **Chưa kiểm thử** trên thiết bị **iPad Safari vật lý** (iOS WebKit `@property`, `backdrop-filter`, hiệu năng cuộn cảm ứng, Safari Web Audio đầu ra loa) và **Windows Edge**.
- **Web Audio đầu ra loa vật lý** chưa nghe trực tiếp (headless kiểm tra trạng thái kích hoạt `activated`, toggle `sfxEnabled` Bật↔Tắt trên Warp HUD và `stopWarpSfx()`).
- **Preview HTTPS từ xa** vẫn bị chặn ở task `PIANO-V04-07` (`PRIVATE_ONLY`, 0 VND); gói `v0.4-08` sẵn sàng mở offline `file://` hoặc đẩy thủ công lên Vercel Drop (bật Vercel Auth miễn phí).

---

# Báo cáo Kiểm thử (QA Report) — Toto Piano v0.4-06 (`PIANO-V04-06`)

- **Run ID:** `run-20261222T060307Z-b8922d`
- **Ngày kiểm thử:** `2026-12-22` UTC
- **Baseline trực tiếp:** `v0.4-05` (`PIANO-V04-05`, Drive ID `1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA`, `13,362,732` bytes, SHA-256 `91812dbb816a8dba072debd74911f457bd393e5468ddd5a243ec360b72a6d63e` — **đã xác minh, không chỉnh sửa**).
- **Môi trường kiểm thử:** Node.js v22 + Linux headless Chromium (Playwright), tải trực tiếp qua `file://` (100% offline, chặn mọi request `http://`/`https://`).
- **Chưa kiểm thử thực tế (giới hạn trung thực):** **iPad Safari vật lý** và **Windows Edge vật lý** chưa khả dụng trong VM headless.

## 1. Kiểm định tĩnh & toàn vẹn tài nguyên
- **Cú pháp JavaScript (`node --check`):** **4/4** khối `<script>` nội tuyến hợp lệ.
- **Bảo toàn nền tảng:** **`script[0]` (`MusicSVG`)** và **`script[1]` (`TotoAudio`)** **byte-identical** với `v0.4-05`; **25/25** asset `PIANO-ART-001`, **4/4** tệp `vendor/pdfjs/`, `docs/MUSIC_THEORY_AUDIT_v0.4.md` và `docs/SYNC_AND_AI_BRIDGE.md` **byte-identical** (0 lượt `generate_image`, 0 thư viện ngoài mới).
- **Kiểm định dữ liệu 180 câu (`TotoData` + `MusicSVG.computeInterval`):** **0 lỗi** — đủ 180 ID duy nhất, 4 lựa chọn khác nhau + `"Chưa biết"`, mọi câu nhịp đúng tổng phách (trừ 8 câu cố ý thiếu/thừa phách), mọi câu `l3_1`/`l3_2`/`l3_3` khớp chính xác `semitones`, `generic`, `short`, **0 trùng lặp nội bộ trong Đề B**.
- **Bảo toàn Đề A:** Đề A của cả 9 bài giữ nguyên 100% ID, prompt, hình SVG, giá trị đáp án và giải thích (chỉ đảo thứ tự hiển thị 4 lựa chọn để cân bằng `[A,B,C,D]`).

## 2. Chỉ số trùng lặp A ↔ B (`v0.3` / `v0.4-05` → `v0.4-06`)
- Xem đầy đủ tại `docs/QUIZ_B_OVERLAP_AUDIT_v0.4-06.md`:
  - `prompt`: `23/90` → **`0/90`**
  - `visual SVG`: `18/90` → **`0/90`**
  - `core data`: `20/90` → **`0/90`**
  - `sameSlot`: `55/90` → **`0/90`**
  - `sameAnsPos`: `19/90` → **`2/90`**
  - Phân bố toàn bộ 180 câu `[A,B,C,D]`: Đề A `[21,21,24,24]`, Đề B `[24,24,21,21]`, tổng **`[45,45,45,45]`**.

## 3. Kiểm thử E2E Playwright (`file://` offline)
| Nhóm kiểm thử | Kết quả | Bằng chứng chính |
|---|---|---|
| Render đủ 180 câu trong DOM thật | **PASS** | `rendered = 180/180`, tất cả có 5 nút (4 lựa chọn + `"Chưa biết"`), SVG hợp lệ (`outOfBox = 0`). |
| Anti-leak DOM / ARIA / `<text>` (180 câu) | **PASS** | `0/180` câu lộ tên nốt/số chỉ nhịp/mã quãng; kể cả **`1_1b_10`** (trước đây `showLabels: true`) nay **`0` nhãn lộ**! (Lần regex đầu bắt nhầm chuỗi phạm vi khung ngoài `"từ C3 đến C5"`; đã kiểm riêng xác nhận toàn bộ phím & `<text>` sạch 100%.) |
| Ngưỡng mở khóa `7/10` vs `8/10` & `"Chưa biết"` | **PASS** | `l1_1` Đề A: `7/10 (70%)` (gồm 1 `"Chưa biết"`) → **`l1_2` VẪN KHÓA**, lưu lịch sử. Bấm làm đề mới → chuyển sang **Đề B**. Đề B `8/10 (80%)` → **`l1_2` MỞ KHÓA**, lịch sử giữ đủ 2 lượt, tự tạo 3 mục ôn `+1/+3/+7`, tải lại trang vẫn giữ nguyên. |
| Hành tinh 3 `l3_3` mở khóa Hành tinh 4 & luân phiên A↔B | **PASS** | `l3_3` Đề A `7/10` → **`planet4Unlocked = false`**. Đề B `8/10` → **`planet4Unlocked = true`**, lịch sử 2 lượt; bấm làm đề khác → quay vòng về **Đề A**. |
| Chống đoán mò nút A (`slot 0`) trên `l3_3` | **PASS** | Trước đây bấm nút A đạt **10/10** ở cả A và B; nay Đề A chỉ đạt **`2/10`** (FAIL), Đề B chỉ đạt **`3/10`** (FAIL). |
| Vòng khoanh nét đứt (`highlightRing`) | **PASS** | `l1_2` Đề B: **6/6** vòng; `l1_3` Đề B: **6/6** vòng. |
| Responsive 4 viewport & nút chạm `≥44px` | **PASS** | `1180×820`, `820×1180`, `390×844`, `1366×768`: **`overflow = 0px`**, **100% nút `.quiz-opt` ≥ 44px**. |
| Hồi quy `v0.4-01..05` | **PASS** | `2_3b_8` (`1 phần chia`), `2_1a_10` (`1 móc kép`), `2_2b_1`, `2_2b_2`, `d2` (`0st`), `A8` (`13st, isCompound=false`), múi giờ `Asia/Ho_Chi_Minh`, `vendor/pdfjs/pdf.min.js` tải offline (`3.2.146`), nhập trạng thái cũ `v0.4-05` giữ nguyên `quizHistory`, `sheetBookmarks`, `sessionsByLesson` (`l3_3`), `unlockedLessons`. |
| Mạng & console | **PASS** | **`0` request HTTP/HTTPS ngoài**, **`0` console error**, **`0` uncaught page error**. |

## 4. Kiểm tra ảnh chụp trực quan (11 ảnh)
Đã mở & rà soát trực quan 11 ảnh chụp màn hình: kết quả `7/10` (chưa mở), kết quả `8/10` (đã mở), `l1_1` Đề B câu 8–10, `l1_2` Đề B câu 1–2 (`highlightRing` trên `F5`), `l1_2` Đề B câu 9–10 (`F4→G4`, `E4→C4*`), `l1_3` Đề B câu 5–7 (`C4*`, `F3→E3`), `l2_1` Đề B câu 6 (`4/4` trắng + lặng trắng trên dòng 3), `l2_3` Đề B câu 6 (`2+2+2 | q q q`), `l2_3` Đề B câu 10 (`3+3 | q. q.`), `l3_3` Đề B (`F4–E5`, hiển thị `Giữ 8 phiên dở khác`), và mobile `390×844` (2×2 nút lựa chọn + `"Chưa biết"` rõ nét).

## 5. Giới hạn & ghi nhận trung thực
- **Phạm vi nốt `l1_2` / `l1_3`:** Do phạm vi giáo trình chỉ gồm 11 nốt (`C4–F5` và `G2–C4`) và Đề A đã dùng 10/11 nốt, **6/10** đáp án nốt đơn ở Đề B tái dùng tên nốt (nhưng trong ngữ cảnh đa nốt hoàn toàn mới, **0/10** trùng hình SVG/mảng nốt).
- **Ghi chú hiển thị dấu nhấn `>` (từ `MusicSVG` cũ):** `renderRhythmSVG` giữ nguyên byte từ `v0.4-05` hiện chưa vẽ ký hiệu `>` cho thuộc tính `accent: true` (ở `2_3b_6` câu hỏi vẫn nêu rõ `"Trọng âm 1–3–5"` và hình 2 ô `2+2+2 | q q q` thể hiện rõ nhịp `3/4`). Ghi nhận để cân nhắc cải tiến ở bản sau nếu cần.
- **Thiết bị vật lý:** Chưa thử trên iPad Safari thật và Windows Edge thật.
