# Hướng dẫn Khôi phục (Rollback) — `Toto-Piano-v0.4` (`PIANO-V04-09`)

Bản cuối **`Toto-Piano-v0.4` (`PIANO-V04-09`, Run `run-20261222T090441Z-41f603`)** được lưu thành tệp ZIP riêng tư mới trên Google Drive. **Không ghi đè, không xóa, không đổi quyền chia sẻ** của bất kỳ phiên bản nào trước đó:

| Phiên bản | Task ID | Drive File ID | Kích thước (bytes) | SHA-256 |
|---|---|---|---:|---|
| **v0.4-08 (Baseline trực tiếp)** | `PIANO-V04-08` | `1F1q0V83I6nbnWB00ZK4YrNApMEobEKZI` | `13,607,214` | `faeb0c7046fa574917132b31b97cd48d74765c2191cc57447289cdb9c825cd10` |
| **v0.4-07 (Handoff preview / blocker)** | `PIANO-V04-07` | `1p79C8ctvJ6zJBanjtr5xoil4mu_hYezo` | `4,814,003` | `a55647bc6ce505b8182eb9e64f561f9ade5ac0618923c7646c4157872ffdc626` |
| **v0.4-06** | `PIANO-V04-06` | `1ngvnPEpl1RevZSNIJ0fl_e3sL_hSK4I-` | `13,372,134` | `a49b67621a64bdf1bea6c8d2166efc602c2c591f01a01c48e075390ae46df3a4` |
| **v0.4-05** | `PIANO-V04-05` | `1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA` | `13,362,732` | `91812dbb816a8dba072debd74911f457bd393e5468ddd5a243ec360b72a6d63e` |
| **v0.4-04** | `PIANO-V04-04` | `1WhHQ7EF-5jXEQEmqoQdPWLL51kY6fatZ` | `12,937,002` | `36ba1430982aff4424140250e7108e0f05462bf449ca5bafacb752c607025ee6` |
| **v0.4-03** | `PIANO-V04-03` | `1FuSs4SeV9P8JHgiYjiPbiivemhrLQtea` | `12,924,706` | `18fa0f97202408056c5952426ae9272ccf7907ef0f4f0cccc644694e9d50391e` |
| **v0.4-02** | `PIANO-V04-02` | `1mi0Fkk_OTy0Ia96JokjOTtKh3QE2cN1s` | `12,919,135` | `de75bce7c06c05e4844f92923c25f167c86de3a975e6f7715820206a000cd3a3` |
| **v0.4-01** | `PIANO-V04-01` | `17ZH9UXUNkx6PcKKBskQII_lN-ULjCWH_` | `12,909,816` | `ae6dfe459a8afbdc2258c06cdf32752e3d5c620d18aee6f365335e0d11afd325` |
| **v0.3 (Gốc tham chiếu v0.4)** | `PIANO-EVO-20261222-02` | `1JayWf_VVPIQpSddsSOuQyDeRsQ9lrDpe` | `12,906,931` | `5f52e94792a0a2d60d9176d1d3a355841e4bdd146a5af0ef3a1f60c64edd1cd5` |
| **v0.2** | `PIANO-EVO-20261222-01` | `1Xb63mX4-uJ3oRYaJVetK_X5UGm2dCBru` | `12,882,809` | `8bbf7df7ac17802a76fa7e20039d5fcfa8f9c6f7f636e86987feac4d94e12c29` |
| **v0.1 (MVP)** | `PIANO-001` | `1Qk-XuTIU3rYu8L626wHEgMdUxI2A3pv1` | `12,851,268` | `c7054692d99163fa99ffe12c65327bae71932ee6afaf9e9af0cb5e4658b58e20` |

- **Cách rollback về `v0.4-08` (hoặc bản cũ hơn):** Mở tab **Tiến độ & AI** → bấm **Xuất JSON** để sao lưu tiến độ → tải ZIP tương ứng → giải nén sang thư mục riêng và mở `index.html`.
- **Tương thích dữ liệu:** `PIANO-V04-09` giữ nguyên `schemaVersion=1`, `dateModelVersion=2`, khóa `toto_piano_state_v1`, `sessionsByLesson`, `reviews`, `quizHistory`, và `sheetBookmarks`. Dữ liệu cũ `v0.1–v0.4-08` nhập an toàn; trường mới duy nhất là `progress.planet5Unlocked` (mặc định `false`).

---

# Hướng dẫn Khôi phục (Rollback) — `v0.4-08` (`PIANO-V04-08`) về `v0.4-06` và các bản trước

Bản **v0.4-08** (`PIANO-V04-08`, Run `run-20261222T080545Z-6dbaba`) được đóng gói thành một tệp ZIP riêng tư **mới hoàn toàn** trên Google Drive, **không ghi đè, không xóa và không đổi quyền chia sẻ** của bất kỳ phiên bản trước nào.

| Phiên bản | Task ID | Drive File ID | SHA-256 |
|---|---|---|---|
| **v0.4-06 (Baseline trực tiếp)** | `PIANO-V04-06` | `1ngvnPEpl1RevZSNIJ0fl_e3sL_hSK4I-` | `a49b67621a64bdf1bea6c8d2166efc602c2c591f01a01c48e075390ae46df3a4` |
| **v0.4-07 (Handoff preview / blocker)** | `PIANO-V04-07` | `1p79C8ctvJ6zJBanjtr5xoil4mu_hYezo` | `a55647bc6ce505b8182eb9e64f561f9ade5ac0618923c7646c4157872ffdc626` |
| **Skill Animate UI v2.5.2 (Codex ZIP)** | `PIANO-SKILL-ANIMATE-001` | `1OMJ855c6WWTFrxG0wJNpyU-uUro6z5Fj` | `353dae5d11ab249103745b6c2e7ab4ede8282b5a76a06c4952d7dd21ad596abb` |

- **Cách quay về `v0.4-06`:** Xuất JSON sao lưu trong tab **Tiến độ & AI**, tải ZIP `1ngvnPEpl1RevZSNIJ0fl_e3sL_hSK4I-`, giải nén thư mục riêng và mở `index.html`.
- **Tương thích `localStorage`:** `v0.4-08` **không thay đổi** `schemaVersion`, khóa `toto_piano_state_v1`, `sessionsByLesson`, `reviews`, `quizHistory`, hay `sheetBookmarks`. Chuyển qua lại giữa `v0.4-06` và `v0.4-08` an toàn 100%.
- **Fallback riêng lẻ cho ảnh gia sư:** Toàn bộ 4 tệp SVG gốc `assets/tutor/tutor_01..04.svg` vẫn nằm nguyên byte trong ZIP; xóa hoặc không tải được WebP sẽ tự chuyển về SVG cũ.

---

# Hướng dẫn Khôi phục (Rollback) — `v0.4-06` (`PIANO-V04-06`) về các bản trước

Bản **v0.4-06** (`PIANO-V04-06`) được đóng gói thành một tệp ZIP riêng tư **mới hoàn toàn** trên Google Drive, **không ghi đè, không xóa và không thay đổi quyền chia sẻ** của bất kỳ phiên bản trước nào:

| Phiên bản | Task ID | Drive File ID | SHA-256 |
|---|---|---|---|
| **v0.4-05 (Baseline trực tiếp)** | `PIANO-V04-05` | `1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA` | `91812dbb816a8dba072debd74911f457bd393e5468ddd5a243ec360b72a6d63e` |
| **v0.4-04** | `PIANO-V04-04` | `1WhHQ7EF-5jXEQEmqoQdPWLL51kY6fatZ` | `36ba1430982aff4424140250e7108e0f05462bf449ca5bafacb752c607025ee6` |
| **v0.4-03** | `PIANO-V04-03` | `1FuSs4SeV9P8JHgiYjiPbiivemhrLQtea` | `18fa0f97202408056c5952426ae9272ccf7907ef0f4f0cccc644694e9d50391e` |
| **v0.4-02** | `PIANO-V04-02` | `1mi0Fkk_OTy0Ia96JokjOTtKh3QE2cN1s` | `de75bce7c06c05e4844f92923c25f167c86de3a975e6f7715820206a000cd3a3` |
| **v0.4-01** | `PIANO-V04-01` | `17ZH9UXUNkx6PcKKBskQII_lN-ULjCWH_` | `ae6dfe459a8afbdc2258c06cdf32752e3d5c620d18aee6f365335e0d11afd325` |
| **v0.3** | `PIANO-EVO-20261222-02` | `1JayWf_VVPIQpSddsSOuQyDeRsQ9lrDpe` | `5f52e94792a0a2d60d9176d1d3a355841e4bdd146a5af0ef3a1f60c64edd1cd5` |
| **v0.2** | `PIANO-EVO-20261222-01` | `1Xb63mX4-uJ3oRYaJVetK_X5UGm2dCBru` | `8bbf7df7ac17802a76fa7e20039d5fcfa8f9c6f7f636e86987feac4d94e12c29` |
| **v0.1 (MVP gốc)** | `PIANO-001` | `1Qk-XuTIU3rYu8L626wHEgMdUxI2A3pv1` | `c7054692d99163fa99ffe12c65327bae71932ee6afaf9e9af0cb5e4658b58e20` |
| **Art Pack (25 assets)** | `PIANO-ART-001` | `1QAPIXpoKT0JVbNsqa_9kJIrtI_cUEaT7` | `f7f72107521cafb1273ad4a29aa19910e77eaac3d16d26b775e5018bab1760a3` |

## Cách khôi phục an toàn
1. Vào tab **Tiến độ & AI** → bấm **Xuất JSON sao lưu** để giữ lại lịch sử học, lịch ôn, phiên dở và dấu ô nhịp.
2. Tải tệp ZIP `v0.4-05` (`1MNGUZDorX8E0iOP4Vbn5WSZWsjNXB6KA`) — hoặc bản cũ hơn — từ Google Drive riêng tư.
3. Giải nén vào thư mục tách biệt và mở `index.html`.
4. **Tương thích `localStorage`:** `v0.4-06` giữ nguyên `schemaVersion = 1` và khóa `toto_piano_state_v1`. `quizHistory` lưu nội dung câu trả lời bằng chuỗi text (không phụ thuộc vị trí mảng `options`), nên toàn bộ lịch sử cũ/mới đọc chéo an toàn giữa `v0.4-05` và `v0.4-06`. Không đổi cấu trúc `sessionsByLesson`, `reviews`, `sheetBookmarks`.
5. Không có thao tác server hay production nào bị ảnh hưởng.
