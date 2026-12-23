# Gia sư Anime v2 & Hoạt ảnh Du hành — `PIANO-V04-08` (`v0.4-08`)

## 1. Bộ chân dung gia sư anime nữ nguyên bản (`assets/tutor_v2/`)
Thiết kế nhân vật cô giáo âm nhạc thiên hà nguyên bản (tóc xanh tím ánh cyan/lavender, kẹp trăng khuyết vàng + nốt móc đơn bạc, áo blazer xanh navy viền vàng, trâm khóa Sol vàng). Giữ cố định 100% khung hình, ánh sáng và nền tinh vân `#10132F` trên cả 4 biểu cảm để chuyển đổi mượt mà không nhảy vị trí.

| Tệp | Kích thước | Dung lượng | SHA-256 |
|---|---|---|---|
| `assets/tutor_v2/tutor_v2_01_teaching.webp` | `640×800` WebP | `55,452` B | `11df8c5627cf026d...` |
| `assets/tutor_v2/tutor_v2_02_thinking.webp` | `640×800` WebP | `54,112` B | `e596f99a2468af62...` |
| `assets/tutor_v2/tutor_v2_03_encouraging.webp` | `640×800` WebP | `55,218` B | `0fdbce727ab22c2e...` |
| `assets/tutor_v2/tutor_v2_04_happy.webp` | `640×800` WebP | `56,860` B | `50c60ea60293ac44...` |

- **Tổng dung lượng bổ sung:** `221,642` bytes (`216.4 KB`).
- **Fallback:** 4 tệp SVG gốc (`assets/tutor/tutor_01..04.svg`) được giữ nguyên byte và gắn qua `data-fallback` + `onerror`.

## 2. Quy tắc Animate UI Path C đã áp dụng (HTML/CSS/JS thuần)
- **Motion tokens** trong `:root`: `--ease-out`, `--ease-soft`, `--ease-in-out`, `--ease-away`, `--ease-color`, `--ease-enter`, `--ease-leave`, `--dur-*`, `--scale-press: 0.97`, `--scale-choice: 0.985`, `--motion-travel`.
- **Celestial Glass Modals:** Đăng ký `@property --glass-blur-level`, không animate `opacity` chồng lên `backdrop-filter`; thêm lớp `.is-settled` tránh phát lại hoạt ảnh khi bấm nút bên trong modal đang mở.
- **In-place Expression Swap:** Xếp chồng cả 4 lớp `.tutor-layer` tại `grid-area: 1 / 1`, crossfade `opacity` + `blur(2px)` `150ms`; nội dung thoại mờ nhẹ (không scale chữ), đặt trong `aria-live="polite"`.
- **Hover & Press:** Toàn bộ `7/7` `:hover` nằm trong `@media (hover: hover) and (pointer: fine)`; `0` `transition: all`; `0` hover scale; nhấn `:active` dùng `0.97` / `0.985`.
- **Warp v2 (Compositor-only):** 6 lớp `translate3d`/`scale`/`opacity`, cổng điều kiện `≥80%` + người học tự bấm, `Bỏ qua` focus ngay + `Escape`, bật/tắt âm du hành ngay trên HUD (`TotoAudio.stopWarpSfx()`), chặn double-trigger, tạm dừng khi ẩn tab (`document.visibilitychange`).
- **Giảm chuyển động:** Đồng bộ cả `@media (prefers-reduced-motion: reduce)` và công tắc trong app (`data-reduced-motion="true"`, `--motion-travel: 0`).
