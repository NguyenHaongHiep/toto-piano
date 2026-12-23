# Cập nhật Nguồn & Giấy phép ở `Toto-Piano-v0.4` Final (`PIANO-V04-09`)

- **Nguồn nhạc lý công khai đã kiểm tra ngày `2026-12-22` (diễn giải lại nguyên bản tiếng Việt; KHÔNG chép hình/nhạc/mã nguồn):**
  1. **Open Music Theory v2 — Chapter: *Triads*** (Chelsey Hamm; © 2023 Mark Gotham, Kyle Gullings, Chelsey Hamm, Bryn Hughes, Brian Jarvis, Megan Lavengood & John Peterson): `https://viva.pressbooks.pub/openmusictheory/chapter/triads/` — Giấy phép **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. Đối chiếu: định nghĩa root/third/fifth ("snowperson"), công thức M/m/dim/aug, ký hiệu hợp âm (`C`, `Cmi`/`Cm`, `C°`, `C+`), chất lượng 7 hợp âm bậc diatonic trong giọng trưởng (`I–IV–V` trưởng, `ii–iii–vi` thứ, `vii°` giảm).
  2. **Robert Hutchinson — *Music Theory for the 21st-Century Classroom***, §6.1 *Introduction to Triads* & §6.6 *Summary of Triad Construction*: `https://musictheory.pugetsound.edu/mt21c/TriadsIntroduction.html` và `https://musictheory.pugetsound.edu/mt21c/SummaryOfTriadConstruction.html` — Giấy phép **GFDL 1.3** (đã xác minh ở `v0.3`/`v0.4-01`). Đối chiếu: cấu trúc quãng dưới/quãng trên (`M3+m3` trưởng, `m3+M3` thứ, `m3+m3` giảm, `M3+M3` tăng).
  3. **Ký hiệu số ngón tay vị trí gốc trên phím trắng (`RH 1–3–5`, `LH 5–3–1`):** quy chuẩn sư phạm piano cổ điển cơ bản (phù hợp với nền tảng RCM Piano Syllabus 2022); bài tập thực hành (`Hào Quang Ba Trưởng`, `Bầu Trời Thứ Trầm`, `Hành Trình Sáu Hợp Âm`, `PRAC-06`) được sáng tác nguyên bản cho Toto Piano.
- **Không dùng thêm hình ảnh AI, CDN, font ngoài, hay thư viện npm nào mới** (`0` lượt `generate_image`). Bảo toàn nguyên byte 38/38 tệp `assets/`, `vendor/pdfjs/` (`mozilla/pdfjs-dist` v3.2.146 Apache-2.0) và các báo cáo kiểm toán.
- **Chi phí bổ sung:** `0 VNĐ`.

---

# Cập nhật Nguồn, Công cụ & Giấy phép ở `v0.4-08` (`PIANO-V04-08`)

- **Chân dung gia sư anime nguyên bản v2 (`assets/tutor_v2/`):** 4 ảnh nguyên bản (`teaching`, `thinking`, `encouraging`, `happy`) được tạo trực tiếp bằng công cụ tích hợp sẵn **`generate_image`** trong hạn mức Google AI Pro subscription hiện có (sau khi cửa sổ cooldown ~5 giờ của `PIANO-ART-001` đã hết hạn hơn 14 giờ trước). Tổng **4 lượt gọi** (1 gốc + 3 biến thể giữ nguyên nhân vật bằng `ImagePaths`), chuyển sang **WebP `640×800`** chất lượng `86` (`221,642` bytes tổng). **Không mua credit, không gọi API trả phí, 0 VNĐ.**
  - 3 ảnh tham khảo mood (`1iGJtJK8P-t2QGpvx15SVAWEBU71ddGAT`, `1GFU0CeSKQtkulvBOYpEnH8Ae4bVwa5Nz`, `1ZXngtM6Zusg_WM0Iy-PkMGZo0TU_4rCe`) **chỉ xem để tham chiếu sắc độ xanh tím thiên hà**, KHÔNG nhúng, KHÔNG sao chép nhân vật/bố cục.
- **Tham chiếu nguyên tắc chuyển động (`Animate UI Path C`):** Áp dụng các thông số đường cong/thời lượng CSS & quy tắc chuyển động từ hướng dẫn bàn giao nội bộ `HANDOFF_PIANO_V04_08.md` (`PIANO-SKILL-ANIMATE-001`, commit `43ac1f4d356e`, MIT + Commons Clause — **chỉ tự viết CSS/JS gốc cho ứng dụng riêng tư**, KHÔNG nhúng mã React/Vue của `imskyleen/animate-ui`, KHÔNG cài package npm, giữ nghiêm ngặt `PRIVATE_ONLY`).
- **Bảo toàn nguyên byte:** 25/25 tệp `assets/` gốc (`PIANO-ART-001`) và 4/4 tệp `vendor/pdfjs/` (`mozilla/pdfjs-dist` v3.2.146, `Apache-2.0`).
- **Không dùng CDN, font ngoài hay API ngoài.** Chi phí phát sinh: **`0 VNĐ`**.

---

# Cập nhật Nguồn & Giấy phép ở `v0.4-06` (`PIANO-V04-06`)

- **Không thêm thư viện, font, hình ảnh hay nguồn bên ngoài mới.** Toàn bộ câu hỏi Đề B biên soạn nguyên bản tiếng Việt dựa trên đúng nội dung đã giảng trong ứng dụng và chuẩn nhạc lý đã đối chiếu từ `v0.4-01`.
- **Bảo toàn nguyên byte:** 25/25 asset `PIANO-ART-001` (`0` lượt `generate_image`) và 4/4 tệp `vendor/pdfjs/` (`mozilla/pdfjs-dist` v3.2.146, giấy phép `Apache-2.0`).
- **Chi phí:** `0 VNĐ`, `0` API trả phí.

---

# Nguồn & Thư Viện Bổ Sung ở `v0.4-05` (`PIANO-V04-05`)

- **Thư viện PDF offline tích hợp cục bộ:** `mozilla/pdfjs-dist` phiên bản **`3.2.146`** (bản **`legacy` UMD**, classic script tương thích `file://` không cần ES module / CORS), **giấy phép `Apache-2.0`** (đính kèm nguyên bản tại `vendor/pdfjs/LICENSE`).
  - Kho chính thức: `https://github.com/mozilla/pdfjs-dist` (commit `7b877584ca3b23b47f0be0a83140e3c199853ec8`, ngày commit `2024-07-04T10:02:35Z`).
  - Lý do chọn kênh `api.github.com` và nhánh `3.2.146`: trong VM sandbox, `registry.npmjs.org` và `release-assets.githubusercontent.com` không phân giải được DNS (`Could not resolve host`). Không tắt TLS, không vượt rào sandbox; đã lấy đúng git blob từ repo chính thức Mozilla và **đối chiếu 100% Git blob SHA-1 + byte size**:
    - `vendor/pdfjs/LICENSE`: `10,174` bytes, SHA-256 `0d542e0c8804e39aa7f37eb00da5a762149dc682d7829451287e11b938e94594`
    - `vendor/pdfjs/pdf.min.js`: `369,380` bytes, SHA-256 `8f3bbfcf10ba028cf3b35009ca52902e5b04af9ded69a016a8a15d7c304a38f8`
    - `vendor/pdfjs/pdf.worker.min.js`: `1,121,328` bytes, SHA-256 `c0cb866ed180093140de1bb00a68781178c6c1ba8f46033d908ca47a96881197`
  - **Cấu hình giảm thiểu bảo mật (`CVE-2024-4367` / script PDF):** đã kiểm tra trực tiếp cả 2 đường gọi `new Function` trong `pdf.min.js` & `pdf.worker.min.js` đều được chặn bởi `isEvalSupported`; ứng dụng bắt buộc truyền `isEvalSupported: false`, `enableScripting: false`, `enableXfa: false`, `disableAutoFetch: true`, `disableStream: true`, `useWorkerFetch: false`. Không bundle `pdf.sandbox.js`.
  - **Không dùng CDN**, không tải `standard_fonts`/`cmaps` qua XHR trên `file://` (truyền `useSystemFonts: true`).
  - **Chi phí:** `0 VNĐ`, `0` lượt `generate_image`. Toàn bộ 25 asset `PIANO-ART-001` giữ nguyên byte.

---

# Nguồn Tham Khảo & Kiểm Tra Giấy Phép (`v0.4-04` / `PIANO-V04-04`, kế thừa `v0.4-01..03`)

- **Ngày đối chiếu gốc:** `2026-12-22` UTC (`PIANO-V04-01`; `PIANO-V04-04` không tải thêm nguồn/thư viện ngoài mới, áp dụng chuẩn IANA timezone qua `Intl.DateTimeFormat` gốc trình duyệt và IES Practice Guide Rec. 5 đã tham chiếu từ `v0.1`).
- **Nguyên tắc biên soạn:** Chỉ đọc để đối chiếu khái niệm nhạc lý chuẩn, quy ước ký âm và accessibility; **diễn giải hoàn toàn nguyên bản bằng tiếng Việt**. Không sao chép hình minh họa, câu hỏi, bản nhạc hay mã nguồn bên ngoài.

## 1. Nguồn công khai đã truy cập & đối chiếu trong `PIANO-V04-01`

| # | Nguồn | URL | Giấy phép / Tình trạng kiểm chứng | Nội dung đối chiếu |
|---|---|---|---|---|
| 1 | **Music Theory for the 21st-Century Classroom** — *4.6 Common Rhythmic Notation Errors* (Robert Hutchinson, University of Puget Sound) | `https://musictheory.pugetsound.edu/mt21c/CommonRhythmicNotationErrors.html` | Truy cập trực tiếp thành công (**GFDL 1.3** — xác minh qua Back Matter của giáo trình). | Quy ước nối đuôi (beaming) làm rõ từng phách (và nốt đen chấm dôi trong `6/8`), định nghĩa đảo phách (`syncopation`) và phách mạnh (`1` trong `2/4`, `3/4`; `1` và `3` trong `4/4`). |
| 2 | **Music Theory for the 21st-Century Classroom** — *5.5 Augmented and Diminished Intervals* (Robert Hutchinson, University of Puget Sound) | `https://musictheory.pugetsound.edu/mt21c/AugmentedAndDiminishedIntervals.html` | Truy cập trực tiếp thành công (**GFDL 1.3**). | Quãng Tăng (`A`, +1 bán cung trên P/M), Giảm (`d`, −1 bán cung dưới P/m), tách bạch họ Perfect (1/4/5/8) vs Major/Minor (2/3/6/7) và liên kết `d2` (0 bán cung). |
| 3 | **Open Music Theory (Version 2)** — *Compound Meter and Time Signatures* (Mark Gotham & Chelsey Hamm) | `https://viva.pressbooks.pub/openmusictheory/chapter/compound-meters-and-time-signatures/` | Truy cập/xác minh trực tiếp thành công (**CC BY-SA 4.0**). | Số trên là số phần chia (`6`), số dưới là đơn vị phần chia (`8` = móc đơn = 1/3 phách lớn đen chấm dôi — căn cứ sửa `2_3b_8`), quy ước dấu ngoặc đơn cho phách không đánh lại, và cách đếm `1 la li 2 la li` (`ta` cho móc kép). |
| 4 | **Open Music Theory (Version 2)** — *Simple Meter and Time Signatures* & *Other Rhythmic Essentials* | `https://viva.pressbooks.pub/openmusictheory/chapter/simple-meter-and-time-signatures/` & `https://viva.pressbooks.pub/openmusictheory/chapter/other-rhythmic-essentials/` | Xác minh trực tiếp (**CC BY-SA 4.0**). | Số phách/đơn vị phách nhịp đơn, nhóm beaming theo phách, quy tắc hướng thân nốt, syncopation và phân biệt `3/4` vs `6/8`. |
| 5 | **Open Music Theory (Version 2)** — *Intervals* (Chelsey Hamm & Bryn Hughes) | `https://viva.pressbooks.pub/openmusictheory/chapter/intervals/` | Truy cập trực tiếp thành công (**CC BY-SA 4.0**). | Số quãng độc lập dấu hóa, bảng enharmonic `0–12` (`A4` vs `d5`, `d2`), *Major-Scale Method* và nửa cung phím trắng (`E–F`, `B–C`). |

## 2. Nguồn kế thừa từ `v0.1`–`v0.3`
- **Robert Hutchinson — §5.1 Introduction to Intervals** (`https://musictheory.pugetsound.edu/mt21c/IntervalsIntroduction.html`, GFDL 1.3).
- **MDN Web Docs — `@media (prefers-reduced-motion)`** (`https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/prefers-reduced-motion`).
- **RCM Piano Syllabus 2022** & **IES Practice Guide (Rec. 5)** cho sư phạm mốc nốt & ôn tập ngắt quãng.

## 3. Ghi chú trung thực về hạn chế truy cập
- Bản mirror LibreTexts (`human.libretexts.org/.../1.15:_Intervals`) và trang `colophon.html` của Puget Sound từng bị hạn chế tải tự động trong `v0.3`; nội dung được đối chiếu từ bản gốc chính thức VIVA Pressbooks và Back Matter trong cùng giáo trình Hutchinson.

## 4. Giấy phép tài nguyên tích hợp (`assets/`)
- Toàn bộ **25 tệp asset** (`8` ảnh nền, `8` hành tinh, `5` travel FX/phi thuyền, `4` gia sư SVG) giữ **nguyên byte (SHA-256 trùng khớp 100%)** từ `PIANO-ART-001` (`1QAPIXpoKT0JVbNsqa_9kJIrtI_cUEaT7`) / `v0.3` (`PRIVATE_ONLY`).
- **0 lượt `generate_image`**, **0 thư viện/font/CDN ngoài**, **0 VNĐ chi phí phát sinh**.
