# Toto Piano — Vũ Trụ Âm Nhạc (`PIANO-V04-UI-SPARKLE-01`)

- **Run ID:** `run-20261222T130300Z-7830f9`
- **Loại bàn giao:** Bản nháp tích hợp riêng tư (`DRAFT_ONLY`, `PRIVATE_ONLY`, chi phí `0 VNĐ`, không triển khai public/production)
- **Baseline:** `PIANO-V04-09` (`1csGd9IiRGSvOm5kLFTxUf4VQc8JjsTeI`), SHA-256: `1da42c2e27a3d624e87ecad911d9b4b9fac7c34d25c3cd9835f0b0083d39f1a7`
- **Ghi chú nguồn tham chiếu:** Liên kết mẫu ChatGPT trong đề bài không được mở/xin quyền/thay đổi chia sẻ; toàn bộ giao diện và chuyển cảnh được triển khai trực tiếp theo đặc tả chi tiết trong nhiệm vụ (`Toto Piano — Vũ Trụ Âm Nhạc`), **không** dùng số liệu mẫu, hồ sơ `"Minh"`, lịch giả hay synth piano mẫu.

## 1. Kiến trúc giao diện mới
- **Nền sáng vũ trụ (`#f4f2fc`) & chữ chàm (`#1e1b4b`)** kết hợp điểm nhấn tím `#8b5cf6`, cyan `#06b6d4` / `#0891b2`, hồng `#ec4899` / `#db2777`.
- **Lớp nền thiên hà nhẹ (`#cosmicBackdrop`, `pointer-events: none`):** 3 vùng tinh vân mờ radial CSS, cung quỹ đạo SVG nét đứt và 5 sao 4 cánh lấp lánh (tự dừng khi tab ẩn hoặc bật giảm chuyển động).
- **Thẻ kính trắng mờ (`rgba(255,255,255,0.90)` + `backdrop-filter: blur(18px)`):** đồng bộ lại độ tương phản trên toàn bộ bảng, badge, callout, review, lịch học, quiz, `.tutor-bubble`, `.session-timer-pill`, `.step-pill.completed`, thanh trạng thái PDF.js, `.sheet-page-input`, `.sheet-page-pill`, `.is-active`, và modal.
- **2 đảo vũ trụ tối (`#130f36 → #241958`):**
  - **Hero trên Dashboard:** tinh vân chàm/tím tối, cung quỹ đạo nét đứt, sao 4 cánh sáng (không che chữ trên cả desktop và mobile), chân dung gia sư v2 (`assets/tutor_v2/` + SVG fallback), badge trạng thái động theo hành tinh mở khóa thật.
  - **Bản đồ kiến thức 8 hành tinh (`.orbit-wrap`):** nền tối vũ trụ, cung quỹ đạo nét đứt, **hành tinh đang học trôi nhẹ** bằng `@keyframes planetFloat` (chỉ `translate3d`, dừng khi giảm chuyển động/tab ẩn).
- **Sidebar kính cố định (`≥960px`) & Menu ngăn kéo có backdrop (`<960px`):** nút mở/đóng `≥44px`, `Escape`/chạm backdrop đóng ngăn kéo và trả focus; hiển thị thẻ tiến độ thật từ `appState.progress` (`completedLessons / 12`).
- **Dashboard (`Hôm nay`):** giữ trọn Hero, thêm thẻ **Hành trình 8 hành tinh (Dữ liệu thật)** liên kết thẳng sang bản đồ chi tiết, giữ Phiên học đang dở, Ôn tập ngắt quãng `1/3/7` ngày, Thống kê thật, **Lịch gợi ý & Kế hoạch 45/60 phút + Có đàn/Không đàn** (dùng trực tiếp `appState.preferences.sessionMinutes` & `hasPiano` sẵn có, không thay đổi schema tiến độ), Lịch 7 ngày qua và Đề xuất cục bộ.

## 2. Chuyển cảnh sóng lấp lánh (`SparkleTransition`)
- Kích hoạt khi đổi giữa các mục chính (`Hôm nay`, `Giáo trình`, `Luyện tập`, `Bản nhạc`, `Tiến độ & AI`, và nhảy hành tinh từ thẻ Hành trình).
- Giữ ảnh chụp tĩnh (clone đã gỡ `id`/event/script) của panel cũ phía dưới (`#sparkleOldLayer`, `z-index: 5`), mở panel mới từ đúng tọa độ chạm/bấm (hoặc tâm nút khi thao tác bàn phím Enter/Space) bằng `clip-path: circle(...)`.
- Canvas `#sparkleCanvas` (`pointer-events: none`, `z-index: 35`) vẽ vòng sóng gradient tím/cyan/hồng và hạt sao 4 cánh dùng **sprite prerender offscreen** (`buildStarSprite`), `DPR ≤ 2`, easing cubic ease-out, thời lượng mặc định **`650 ms`**.
- **Giới hạn hạt thích ứng:** `auto` = `42` trên màn hình cảm ứng/≤1024px/≤4 CPU/RAM thấp, `68` trên desktop; `low` = `28`; `high` = `96`.
- **An toàn hiệu năng & hủy sạch:** không chạy `requestAnimationFrame` nhàn rỗi (`liveParticles = 0` khi kết thúc), hủy tức thì khi bấm nhanh liên tiếp, đổi kích thước/xoay màn hình (`resize` / `orientationchange`), ẩn tab (`visibilitychange`).
- **Reduced motion & tùy chọn:** tôn trọng cả công tắc trong app lẫn OS `prefers-reduced-motion: reduce`; đặt tùy chọn `sparkleEnabled`, `sparkleSpeedMs` (`420 / 650 / 900`), `sparkleDensity` (`auto / low / high`) bên trong modal **Âm thanh & Truy cập** (không có bảng debug nổi che UI).

## 3. Tương thích dữ liệu & bảo toàn tệp gốc
- Giữ nguyên `localStorage["toto_piano_state_v1"]`, `schemaVersion = 1`, `window.MusicSVG`, `window.TotoAudio`, toàn bộ `12` bài / `240` câu hỏi A–B.
- Nhập JSON cũ (`v0.4-09` không có `sparkle*`) tự điền mặc định `sparkleEnabled: true`, `sparkleSpeedMs: 650`, `sparkleDensity: "auto"`.
- Kiểm tra SHA-256 nguyên byte: **`30/30`** tệp `assets/`, **`4/4`** tệp `vendor/pdfjs/`, **`8/8`** tài liệu lịch sử trong `docs/` khớp 100% baseline `PIANO-V04-09`.
- Kiểm tra tĩnh: `4/4` `<script>` đạt `node --check`, `0` `transition: all`, `0` `toISOString().slice(0,10)`, `0` CDN/font tải ngoài mạng.

## 4. Kết quả QA (`Playwright Chromium headless file:// offline`)
- **Tổng:** **`52/52 PASS, 0 FAIL`**
- **0 console errors, 0 page errors, 0 external HTTP/HTTPS requests.**
- **4 viewport (`1366×768`, `1180×820`, `820×1180`, `390×844`):** `0px` tràn ngang, `0` nút/select `<44px`.
- **Drawer mobile/iPad portrait:** mở kèm backdrop mờ, đóng bằng `Escape` và chạm backdrop.
- **Sóng lấp lánh:** kiểm chứng `clip-path`, pixel canvas khác 0, tọa độ pointer chính xác (`±0px`), tọa độ bàn phím = tâm nút + giữ focus, `DPR = 2`, kết thúc không rAF nhàn rỗi, bấm nhanh liên tiếp sạch, resize/visibilitychange hủy sạch, app & OS reduced-motion và tắt sóng bỏ qua hoàn toàn canvas.
- **Hồi quy chức năng:** cổng `≥80%` (7/10 khóa `l1_2`, 8/10 mở chỉ `l1_2` + tạo 3 lịch ôn), Warp v2 (focus `Bỏ qua`, `Escape`, `stopWarpSfx`), **bắt đầu 3.3 + 3 nháp → xem kết quả chỉ đọc 1.1 → reload `F5` giữ nguyên bước 5 & 3 nháp + lịch sử 1.1**, PDF.js `v3.2.146` offline 2 trang + xoay `90°` + trang 2 + thu hồi object URL, nhập JSON cũ `v0.4-09`, `TotoAudio` (`C4` & hợp âm), `MusicSVG`.
- **Ảnh preview kiểm tra trực quan:** lưu trong `preview_screenshots/` (đã xem toàn bộ và sửa 5 lỗi tương phản/bố cục phát hiện khi rà soát: `.tutor-bubble`, `.session-timer-pill`, `.step-pill.completed`, `.piano-scroll`, thanh PDF.js/page pills/active button, nút loa SVG sắc nét, bố cục modal vừa `768px`, bỏ chấm tròn nhỏ trong hero mobile).

## 5. Giới hạn đã biết (nêu trung thực)
- **Chưa kiểm thử trên iPad Safari thật và Windows Edge thật** (mọi kết quả đều trên Playwright Chromium giả lập viewport `820×1180`, `1180×820`, `390×844`, `1366×768`).
- **Không có URL xem trước HTTPS công khai/từ xa** (giữ nguyên kết quả blocker hosting `0 VNĐ` / `PRIVATE_ONLY` của `PIANO-V04-07`, không tự triển khai lại).
- **Chưa tải liên kết ChatGPT prototype gốc** (không đổi quyền chia sẻ; bám đặc tả văn bản trong task).
- Lưu ý kế thừa từ `PIANO-V04-09`: Hành tinh 5–8 vẫn là roadmap; ghi chú nhỏ ở `v0.4-06` (`renderRhythmSVG` lược dấu `>` ở `2_3b_6`).
