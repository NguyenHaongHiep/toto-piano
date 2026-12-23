# Ghi chú tương thích v0.4-05 (`PIANO-V04-05`)

> **Mở rộng `sheetBookmarks` (tương thích ngược hoàn toàn với `v0.1–v0.4-04`):**
> Giữ nguyên `schemaVersion: 1` và khóa `toto_piano_state_v1`. Mỗi mục `sheetBookmarks` giữ đủ trường cũ (`id`, `fileName`, `mimeType`, `measureNumber`, `note`, `supplementId`, `createdAt`) và bổ sung các trường tùy chọn: `pageNumber` (số trang, mặc định `1`), `pinX`/`pinY` (tọa độ ghim chưa xoay `[0..1]` hoặc `null`), `sheetKey` (dấu vân tay cục bộ `tên|kích thước|64-byte-hex`), `updatedAt`.
> Dữ liệu **ảnh/PDF nhị phân không bao giờ được lưu vào `localStorage` hoặc JSON export**. Khi nhập JSON cũ, `normalizeSheetBookmarks()` tự bù giá trị mặc định; từ chối nếu `sheetBookmarks` không phải mảng.

---

# Kế hoạch Đồng bộ Local-First & AI Bridge (`v0.4-04` / `PIANO-V04-04`)

> **v0.4-04 Compatibility Note:** Giữ nguyên `schemaVersion: 1` và khóa `localStorage["toto_piano_state_v1"]`. Bổ sung `dateModelVersion: 2`, `preferences.timeZone` (mặc định `'Asia/Ho_Chi_Minh'`), `migrationMeta`, `sessionsByLesson[id].reviewId`, và metadata tùy chọn trên `reviews` (`baseLocalDate`, `createdAt`, `timeZone`, `sourceQuizId`, `completedAt`, `completedLocalDate`, `completedScore`, `completedQuizId`, `attemptCount`, `lastAttemptAt`, `lastAttemptPct`, `legacyDateImported`).
>
> Khi nhập JSON từ `v0.1–v0.4-03`, `mergeAndMigrateState()` tự động: (1) chuẩn hóa `studyDates` (giữ `YYYY-MM-DD`, chuyển đổi ISO UTC/`YYYY/MM/DD`/`DD/MM/YYYY` sang múi giờ, loại bỏ ngày lỗi như `2026-02-31`, bổ sung ngày địa phương từ `quizHistory[].finishedAt`), (2) gộp trùng `reviews` theo khóa `lessonId:intervalDays` (ưu tiên `done: true` không làm sống lại mục đã xong), bù `dueDate` thiếu và gắn cờ `legacyDateImported: true` khi thiếu `timeZone`/`baseLocalDate`, (3) giữ nguyên migrate đa phiên `sessionsByLesson` và `syncUnlockChain()` từ `v0.4-02`.

## 1. Kiến trúc đồng bộ iPad ↔ Windows (Local-First)

Mọi trạng thái học được lưu cục bộ tại khóa `localStorage["toto_piano_state_v1"]`:

```json
{
  "schemaVersion": 1,
  "dateModelVersion": 2,
  "id": "toto-<timestamp>-<random>",
  "updatedAt": "2026-12-21T19:30:00.000Z",
  "revision": 42,
  "preferences": {
    "sessionMinutes": 45,
    "hasPiano": true,
    "reducedMotion": false,
    "timeZone": "Asia/Ho_Chi_Minh"
  },
  "progress": {
    "unlockedLessons": ["l1_1", "l1_2"],
    "completedLessons": ["l1_1"],
    "planet2Unlocked": false,
    "planet3Unlocked": false,
    "planet4Unlocked": false,
    "skillMastery": { "keyboard": { "name": "Bàn phím & C4", "attempts": 2, "lastPct": 80, "best": 80 } },
    "totalMinutes": 2,
    "studyDates": ["2026-12-22"]
  },
  "quizHistory": [],
  "reviews": [
    {
      "id": "toto-...",
      "lessonId": "l1_1",
      "title": "Bài 1.1: Bàn phím & C4",
      "intervalDays": 1,
      "dueDate": "2026-12-23",
      "baseLocalDate": "2026-12-22",
      "createdAt": "2026-12-21T19:30:00.000Z",
      "timeZone": "Asia/Ho_Chi_Minh",
      "sourceQuizId": "toto-...",
      "done": false,
      "completedAt": null,
      "completedLocalDate": null,
      "completedScore": null,
      "completedQuizId": null,
      "attemptCount": 0,
      "lastAttemptAt": null,
      "lastAttemptPct": null,
      "legacyDateImported": false
    }
  ],
  "migrationMeta": { "dateModelVersion": 2, "timeZone": "Asia/Ho_Chi_Minh", "reviewsDeduplicated": 0, "datesMigrated": 0, "datesDropped": 0 },
  "activeSession": { "...mirror của sessionsByLesson[lastActiveLessonId] hoặc null..." },
  "sessionsByLesson": {
    "l1_1": {
      "lessonId": "l1_1",
      "stepIndex": 4,
      "quizForm": "B",
      "draftAnswers": {},
      "interactiveIdx": 0,
      "interactiveDone": {},
      "startedAt": "2026-12-22T17:01:00.000Z",
      "updatedAt": "2026-12-22T17:02:00.000Z",
      "elapsedSec": 45,
      "reviewId": "toto-..."
    }
  },
  "lastActiveLessonId": "l1_1",
  "sheetBookmarks": [],
  "aiDrafts": [],
  "importedAiResults": []
}
```

### Quy trình đang hoạt động hôm nay (0 VNĐ, không cần backend)
1. Trên iPad (hoặc Windows), vào **Tiến độ & AI → Xuất JSON sao lưu** → ứng dụng flush đồng hồ học hiện tại (`elapsedSec`) rồi xuất `.json` đặt tên theo **ngày địa phương** (`toto-piano-sync-rev<N>-YYYY-MM-DD.json`) để lưu vào Google Drive riêng tư.
2. Trên thiết bị còn lại, vào **Tiến độ & AI → Nhập JSON đồng bộ** → ứng dụng kiểm tra chặt schema (`schemaVersion === 1`, `id`, `updatedAt`, `revision`, `progress.unlockedLessons`, `quizHistory`/`reviews`/`progress.studyDates` phải là mảng nếu có), hiển thị trước **Revision, thời gian theo múi giờ địa phương, số phiên học dở, số mục ôn trùng sẽ gộp và số ngày chuẩn hóa/bỏ lỗi** trước khi người dùng xác nhận.

### Đề xuất adapter đồng bộ tự động riêng tư miễn phí (giai đoạn sau — CHƯA TÍCH HỢP)
- **Phương án A (Ưu tiên — 0 VNĐ, không cần admin):** Google Drive `appDataFolder` qua OAuth 2.0 PKCE client riêng tư của chính người dùng. Không hardcode secret trong HTML. Cần HTTPS origin.
- **Phương án B:** Cloudflare Workers + KV Free Tier hoặc Supabase Free Tier kèm xác thực riêng. Vẫn giữ nguyên **Xuất/Nhập JSON cục bộ**.

---

## 2. Giao thức AI Bridge (Google Sheets Queue)

- **Nguyên tắc trung thực:** Ứng dụng tĩnh **không** tự kết nối Google Sheets API, **không** lưu khóa/token, **không** gửi dữ liệu ngầm và **không** giả trạng thái `PENDING/RUNNING/COMPLETED`.
- **Luồng thủ công an toàn:**
  1. Tạo prompt nháp trong **Tiến độ & AI**, sao chép và gửi vào hàng đợi `Toto AI Bridge` (`Tasks`, `Permission = DRAFT_ONLY`).
  2. Dán JSON kết quả vào khung **Nhập kết quả JSON từ AI Bridge**.
- **Schema xác thực đầu vào (`toto_ai_bridge_v1`):**

```json
{
  "schema": "toto_ai_bridge_v1",
  "taskId": "PIANO-NEXT-01",
  "status": "COMPLETED",
  "summary": "Gợi ý ôn tập Khóa Fa (F3–C4) trong 10 phút ở tốc độ 60 BPM.",
  "suggestedExercises": ["Đọc nốt mốc C3-F3-C4", "Chơi tay trái chậm 4 ô nhịp"]
}
```
