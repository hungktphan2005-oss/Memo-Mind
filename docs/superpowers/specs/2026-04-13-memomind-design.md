# MemoMind - Ứng dụng Học tập qua Flashcard

## Tổng quan

Ứng dụng flashcard tương tự Anki/Quizlet, cho phép tạo bộ thẻ từ vựng và tự động lên lịch ôn tập dựa trên thuật toán SM-2. Hỗ trợ đồng bộ chéo thiết bị qua backend Node.js + MongoDB.

## Kiến trúc

### Android App (Kotlin + Jetpack Compose)
- **Pattern**: MVVM + Repository
- **Local DB**: Room (offline-first, sync khi có mạng)
- **Network**: Retrofit + OkHttp
- **DI**: Hilt
- **Navigation**: Jetpack Navigation Compose
- **Background**: WorkManager (nhắc nhở học hàng ngày)
- **TTS**: Android built-in TextToSpeech API (không cần Google Cloud TTS)

### Backend (Node.js + Express + MongoDB)
- **Auth**: JWT (access token + refresh token)
- **Database**: MongoDB với Mongoose
- **API**: RESTful
- **Port**: 3000

## Data Models

### MongoDB Collections

**User**
```
{
  _id: ObjectId,
  email: String (unique),
  password: String (bcrypt hashed),
  name: String,
  createdAt: Date,
  updatedAt: Date
}
```

**Deck**
```
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  name: String,
  description: String,
  cardCount: Number,
  createdAt: Date,
  updatedAt: Date
}
```

**Card**
```
{
  _id: ObjectId,
  deckId: ObjectId (ref: Deck),
  userId: ObjectId (ref: User),
  front: String,
  back: String,
  easeFactor: Number (default: 2.5),
  interval: Number (default: 0, ngày),
  repetitions: Number (default: 0),
  nextReviewDate: Date (default: now),
  lastReviewDate: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Room Entities (Android)
Mirror các model trên + thêm:
- `syncStatus`: enum (SYNCED, PENDING_UPLOAD, PENDING_DELETE)
- `serverId`: String? (map với _id từ MongoDB)

## Thuật toán SM-2

```
Input: quality (0-5, user tự đánh giá)

if quality >= 3: // đúng
  if repetitions == 0: interval = 1
  else if repetitions == 1: interval = 6
  else: interval = round(interval * easeFactor)
  repetitions++
else: // sai
  repetitions = 0
  interval = 1

easeFactor = easeFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
if easeFactor < 1.3: easeFactor = 1.3

nextReviewDate = today + interval days
```

Quality levels hiển thị cho user:
- 0: Hoàn toàn không nhớ
- 1: Sai, nhưng nhận ra đáp án
- 2: Sai, nhưng dễ nhớ lại
- 3: Đúng, nhưng khó nhớ
- 4: Đúng, hơi do dự
- 5: Hoàn hảo

## API Endpoints

### Auth
- `POST /api/auth/register` - Đăng ký
- `POST /api/auth/login` - Đăng nhập
- `POST /api/auth/refresh` - Refresh token

### Decks
- `GET /api/decks` - Lấy tất cả deck của user
- `POST /api/decks` - Tạo deck mới
- `PUT /api/decks/:id` - Cập nhật deck
- `DELETE /api/decks/:id` - Xóa deck

### Cards
- `GET /api/decks/:deckId/cards` - Lấy tất cả card trong deck
- `POST /api/decks/:deckId/cards` - Tạo card mới
- `PUT /api/cards/:id` - Cập nhật card
- `DELETE /api/cards/:id` - Xóa card

### Review
- `GET /api/decks/:deckId/review` - Lấy cards cần ôn tập (nextReviewDate <= now)
- `POST /api/cards/:id/review` - Submit kết quả ôn tập (quality 0-5)

### Sync
- `POST /api/sync/push` - Push local changes lên server
- `GET /api/sync/pull?since=timestamp` - Pull changes từ server

## Màn hình Android

1. **LoginScreen** - Đăng nhập/đăng ký
2. **HomeScreen** - Danh sách decks, thống kê tổng quan (cards cần ôn hôm nay)
3. **DeckDetailScreen** - Chi tiết deck, danh sách cards, nút bắt đầu ôn tập
4. **AddEditCardScreen** - Thêm/sửa card (front + back), nút TTS preview
5. **ReviewScreen** - Hiển thị card front → tap để lật → chọn quality (0-5)
6. **StatsScreen** - Thống kê tiến độ học (streak, cards learned, accuracy)

## WorkManager - Nhắc nhở

- `DailyReviewReminder`: Chạy mỗi ngày lúc 8h sáng
  - Kiểm tra số card cần ôn tập
  - Nếu > 0: gửi notification "Bạn có X thẻ cần ôn tập hôm nay!"
- `SyncWorker`: Chạy mỗi 30 phút khi có mạng
  - Đồng bộ local changes lên server

## Theme & UI
- Material 3 với Dynamic Color
- Dark mode support
- Color scheme: Tím/xanh dương làm primary
- Card flip animation khi ôn tập

## Cấu trúc thư mục

### Android
```
app/src/main/java/com/example/memomind/
├── di/                  # Hilt modules
├── data/
│   ├── local/           # Room DB, DAOs, Entities
│   ├── remote/          # Retrofit API, DTOs
│   └── repository/      # Repository implementations
├── domain/
│   ├── model/           # Domain models
│   ├── repository/      # Repository interfaces
│   └── usecase/         # Use cases
├── ui/
│   ├── theme/           # Material 3 theme
│   ├── navigation/      # Nav graph
│   ├── auth/            # Login/Register screens
│   ├── home/            # Home screen
│   ├── deck/            # Deck detail, add/edit card
│   ├── review/          # Review screen
│   └── stats/           # Statistics screen
├── worker/              # WorkManager workers
├── util/                # SM-2 algorithm, extensions
└── MemoMindApp.kt       # Application class
```

### Backend
```
backend/
├── src/
│   ├── config/          # DB, auth config
│   ├── middleware/       # Auth middleware
│   ├── models/          # Mongoose models
│   ├── routes/          # Express routes
│   ├── controllers/     # Route handlers
│   ├── services/        # Business logic
│   └── index.js         # Entry point
├── package.json
└── .env
```
