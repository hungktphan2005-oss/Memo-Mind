# MemoMind Backend Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Xây dựng REST API backend cho ứng dụng flashcard MemoMind với auth, CRUD deck/card, thuật toán SM-2, và sync API.

**Architecture:** Node.js + Express server với MongoDB (Mongoose). JWT auth (access + refresh token). Thuật toán SM-2 xử lý server-side trong review endpoint.

**Tech Stack:** Node.js, Express, MongoDB, Mongoose, bcryptjs, jsonwebtoken, dotenv, cors

---

## File Structure

```
backend/
├── package.json
├── .env
├── .gitignore
├── src/
│   ├── index.js                    # Entry point, Express app setup
│   ├── config/
│   │   └── db.js                   # MongoDB connection
│   ├── middleware/
│   │   └── auth.js                 # JWT verification middleware
│   ├── models/
│   │   ├── User.js                 # User mongoose model
│   │   ├── Deck.js                 # Deck mongoose model
│   │   └── Card.js                 # Card mongoose model
│   ├── routes/
│   │   ├── auth.js                 # Auth routes
│   │   ├── decks.js                # Deck CRUD routes
│   │   ├── cards.js                # Card CRUD + review routes
│   │   └── sync.js                 # Sync routes
│   ├── controllers/
│   │   ├── authController.js       # Auth logic
│   │   ├── deckController.js       # Deck CRUD logic
│   │   ├── cardController.js       # Card CRUD logic
│   │   └── syncController.js       # Sync logic
│   └── services/
│       └── sm2.js                  # SM-2 algorithm
```

---

### Task 1: Project Setup & Config

**Files:**
- Create: `backend/package.json`
- Create: `backend/.env`
- Create: `backend/.gitignore`
- Create: `backend/src/index.js`
- Create: `backend/src/config/db.js`

- [ ] **Step 1: Initialize project and install dependencies**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
mkdir -p backend/src/config backend/src/middleware backend/src/models backend/src/routes backend/src/controllers backend/src/services
cd backend
npm init -y
npm install express mongoose bcryptjs jsonwebtoken dotenv cors
npm install -D nodemon
```

- [ ] **Step 2: Create .gitignore**

Create `backend/.gitignore`:
```
node_modules/
.env
```

- [ ] **Step 3: Create .env**

Create `backend/.env`:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/memomind
JWT_SECRET=memomind_jwt_secret_key_2026
JWT_REFRESH_SECRET=memomind_jwt_refresh_secret_2026
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
```

- [ ] **Step 4: Create database config**

Create `backend/src/config/db.js`:
```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('MongoDB connected');
  } catch (err) {
    console.error('MongoDB connection error:', err.message);
    process.exit(1);
  }
};

module.exports = connectDB;
```

- [ ] **Step 5: Create Express entry point**

Create `backend/src/index.js`:
```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const connectDB = require('./config/db');

const app = express();

connectDB();

app.use(cors());
app.use(express.json());

app.get('/api/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Routes (will be added in subsequent tasks)

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});

module.exports = app;
```

- [ ] **Step 6: Add scripts to package.json**

Update `backend/package.json` scripts:
```json
{
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  }
}
```

- [ ] **Step 7: Verify server starts**

```bash
cd C:/Users/Admin/Music/2026/MemoMind/backend
npm run dev
# Expected: "MongoDB connected" and "Server running on port 3000"
# Test: curl http://localhost:3000/api/health
# Expected: {"status":"ok","timestamp":"..."}
```

- [ ] **Step 8: Commit**

```bash
cd C:/Users/Admin/Music/2026/MemoMind
git add backend/
git commit -m "feat(backend): init Express server with MongoDB config"
```

---

### Task 2: Mongoose Models

**Files:**
- Create: `backend/src/models/User.js`
- Create: `backend/src/models/Deck.js`
- Create: `backend/src/models/Card.js`

- [ ] **Step 1: Create User model**

Create `backend/src/models/User.js`:
```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    trim: true,
  },
  password: {
    type: String,
    required: true,
    minlength: 6,
  },
  name: {
    type: String,
    required: true,
    trim: true,
  },
}, { timestamps: true });

userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 10);
  next();
});

userSchema.methods.comparePassword = async function (candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password);
};

userSchema.methods.toJSON = function () {
  const obj = this.toObject();
  delete obj.password;
  return obj;
};

module.exports = mongoose.model('User', userSchema);
```

- [ ] **Step 2: Create Deck model**

Create `backend/src/models/Deck.js`:
```javascript
const mongoose = require('mongoose');

const deckSchema = new mongoose.Schema({
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    index: true,
  },
  name: {
    type: String,
    required: true,
    trim: true,
  },
  description: {
    type: String,
    default: '',
  },
  cardCount: {
    type: Number,
    default: 0,
  },
}, { timestamps: true });

module.exports = mongoose.model('Deck', deckSchema);
```

- [ ] **Step 3: Create Card model**

Create `backend/src/models/Card.js`:
```javascript
const mongoose = require('mongoose');

const cardSchema = new mongoose.Schema({
  deckId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Deck',
    required: true,
    index: true,
  },
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    index: true,
  },
  front: {
    type: String,
    required: true,
  },
  back: {
    type: String,
    required: true,
  },
  easeFactor: {
    type: Number,
    default: 2.5,
  },
  interval: {
    type: Number,
    default: 0,
  },
  repetitions: {
    type: Number,
    default: 0,
  },
  nextReviewDate: {
    type: Date,
    default: Date.now,
  },
  lastReviewDate: {
    type: Date,
    default: null,
  },
}, { timestamps: true });

module.exports = mongoose.model('Card', cardSchema);
```

- [ ] **Step 4: Commit**

```bash
git add backend/src/models/
git commit -m "feat(backend): add User, Deck, Card mongoose models"
```

---

### Task 3: Auth Middleware & Routes

**Files:**
- Create: `backend/src/middleware/auth.js`
- Create: `backend/src/controllers/authController.js`
- Create: `backend/src/routes/auth.js`
- Modify: `backend/src/index.js`

- [ ] **Step 1: Create JWT auth middleware**

Create `backend/src/middleware/auth.js`:
```javascript
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Token không hợp lệ' });
  }

  const token = authHeader.split(' ')[1];
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.userId = decoded.userId;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Token hết hạn hoặc không hợp lệ' });
  }
};

module.exports = auth;
```

- [ ] **Step 2: Create auth controller**

Create `backend/src/controllers/authController.js`:
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');

const generateTokens = (userId) => {
  const accessToken = jwt.sign({ userId }, process.env.JWT_SECRET, {
    expiresIn: process.env.JWT_EXPIRES_IN,
  });
  const refreshToken = jwt.sign({ userId }, process.env.JWT_REFRESH_SECRET, {
    expiresIn: process.env.JWT_REFRESH_EXPIRES_IN,
  });
  return { accessToken, refreshToken };
};

exports.register = async (req, res) => {
  try {
    const { email, password, name } = req.body;

    if (!email || !password || !name) {
      return res.status(400).json({ error: 'Vui lòng điền đầy đủ thông tin' });
    }

    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({ error: 'Email đã được sử dụng' });
    }

    const user = await User.create({ email, password, name });
    const tokens = generateTokens(user._id);

    res.status(201).json({ user, ...tokens });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;

    if (!email || !password) {
      return res.status(400).json({ error: 'Vui lòng điền email và mật khẩu' });
    }

    const user = await User.findOne({ email });
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({ error: 'Email hoặc mật khẩu không đúng' });
    }

    const tokens = generateTokens(user._id);
    res.json({ user, ...tokens });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.refresh = async (req, res) => {
  try {
    const { refreshToken } = req.body;
    if (!refreshToken) {
      return res.status(400).json({ error: 'Refresh token là bắt buộc' });
    }

    const decoded = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
    const user = await User.findById(decoded.userId);
    if (!user) {
      return res.status(401).json({ error: 'User không tồn tại' });
    }

    const tokens = generateTokens(user._id);
    res.json(tokens);
  } catch (err) {
    res.status(401).json({ error: 'Refresh token không hợp lệ' });
  }
};
```

- [ ] **Step 3: Create auth routes**

Create `backend/src/routes/auth.js`:
```javascript
const router = require('express').Router();
const authController = require('../controllers/authController');

router.post('/register', authController.register);
router.post('/login', authController.login);
router.post('/refresh', authController.refresh);

module.exports = router;
```

- [ ] **Step 4: Register auth routes in index.js**

Add to `backend/src/index.js` after `app.use(express.json());`:
```javascript
app.use('/api/auth', require('./routes/auth'));
```

- [ ] **Step 5: Test auth endpoints**

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456","name":"Test User"}'
# Expected: 201 with user object + accessToken + refreshToken

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456"}'
# Expected: 200 with user + tokens

# Duplicate register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"123456","name":"Test User"}'
# Expected: 400 "Email đã được sử dụng"
```

- [ ] **Step 6: Commit**

```bash
git add backend/src/middleware/ backend/src/controllers/authController.js backend/src/routes/auth.js backend/src/index.js
git commit -m "feat(backend): add JWT auth (register, login, refresh)"
```

---

### Task 4: Deck CRUD Routes

**Files:**
- Create: `backend/src/controllers/deckController.js`
- Create: `backend/src/routes/decks.js`
- Modify: `backend/src/index.js`

- [ ] **Step 1: Create deck controller**

Create `backend/src/controllers/deckController.js`:
```javascript
const Deck = require('../models/Deck');
const Card = require('../models/Card');

exports.getAll = async (req, res) => {
  try {
    const decks = await Deck.find({ userId: req.userId }).sort({ updatedAt: -1 });
    res.json(decks);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.create = async (req, res) => {
  try {
    const { name, description } = req.body;
    if (!name) {
      return res.status(400).json({ error: 'Tên bộ thẻ là bắt buộc' });
    }

    const deck = await Deck.create({
      userId: req.userId,
      name,
      description: description || '',
    });
    res.status(201).json(deck);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.update = async (req, res) => {
  try {
    const { name, description } = req.body;
    const deck = await Deck.findOneAndUpdate(
      { _id: req.params.id, userId: req.userId },
      { name, description },
      { new: true }
    );
    if (!deck) {
      return res.status(404).json({ error: 'Bộ thẻ không tồn tại' });
    }
    res.json(deck);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.remove = async (req, res) => {
  try {
    const deck = await Deck.findOneAndDelete({ _id: req.params.id, userId: req.userId });
    if (!deck) {
      return res.status(404).json({ error: 'Bộ thẻ không tồn tại' });
    }
    await Card.deleteMany({ deckId: deck._id });
    res.json({ message: 'Đã xóa bộ thẻ' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

- [ ] **Step 2: Create deck routes**

Create `backend/src/routes/decks.js`:
```javascript
const router = require('express').Router();
const auth = require('../middleware/auth');
const deckController = require('../controllers/deckController');

router.use(auth);

router.get('/', deckController.getAll);
router.post('/', deckController.create);
router.put('/:id', deckController.update);
router.delete('/:id', deckController.remove);

module.exports = router;
```

- [ ] **Step 3: Register deck routes in index.js**

Add to `backend/src/index.js` after auth route:
```javascript
app.use('/api/decks', require('./routes/decks'));
```

- [ ] **Step 4: Test deck endpoints**

```bash
# Get token first from login, then:
TOKEN="<paste_access_token_here>"

# Create deck
curl -X POST http://localhost:3000/api/decks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name":"Tiếng Anh TOEIC","description":"Từ vựng TOEIC 600"}'
# Expected: 201 with deck object

# Get all decks
curl http://localhost:3000/api/decks -H "Authorization: Bearer $TOKEN"
# Expected: array with the created deck
```

- [ ] **Step 5: Commit**

```bash
git add backend/src/controllers/deckController.js backend/src/routes/decks.js backend/src/index.js
git commit -m "feat(backend): add deck CRUD endpoints"
```

---

### Task 5: Card CRUD & SM-2 Review Routes

**Files:**
- Create: `backend/src/services/sm2.js`
- Create: `backend/src/controllers/cardController.js`
- Create: `backend/src/routes/cards.js`
- Modify: `backend/src/index.js`

- [ ] **Step 1: Create SM-2 algorithm service**

Create `backend/src/services/sm2.js`:
```javascript
/**
 * SuperMemo SM-2 Algorithm
 * @param {number} quality - User rating 0-5
 * @param {number} repetitions - Current repetition count
 * @param {number} easeFactor - Current ease factor
 * @param {number} interval - Current interval in days
 * @returns {{ repetitions, easeFactor, interval, nextReviewDate }}
 */
function sm2(quality, repetitions, easeFactor, interval) {
  if (quality < 0 || quality > 5) {
    throw new Error('Quality must be between 0 and 5');
  }

  let newRepetitions = repetitions;
  let newInterval = interval;
  let newEaseFactor = easeFactor;

  if (quality >= 3) {
    if (newRepetitions === 0) {
      newInterval = 1;
    } else if (newRepetitions === 1) {
      newInterval = 6;
    } else {
      newInterval = Math.round(newInterval * newEaseFactor);
    }
    newRepetitions++;
  } else {
    newRepetitions = 0;
    newInterval = 1;
  }

  newEaseFactor = newEaseFactor + (0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02));
  if (newEaseFactor < 1.3) {
    newEaseFactor = 1.3;
  }

  const nextReviewDate = new Date();
  nextReviewDate.setDate(nextReviewDate.getDate() + newInterval);

  return {
    repetitions: newRepetitions,
    easeFactor: Math.round(newEaseFactor * 100) / 100,
    interval: newInterval,
    nextReviewDate,
  };
}

module.exports = sm2;
```

- [ ] **Step 2: Create card controller**

Create `backend/src/controllers/cardController.js`:
```javascript
const Card = require('../models/Card');
const Deck = require('../models/Deck');
const sm2 = require('../services/sm2');

exports.getByDeck = async (req, res) => {
  try {
    const cards = await Card.find({
      deckId: req.params.deckId,
      userId: req.userId,
    }).sort({ createdAt: -1 });
    res.json(cards);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.create = async (req, res) => {
  try {
    const { front, back } = req.body;
    if (!front || !back) {
      return res.status(400).json({ error: 'Mặt trước và mặt sau là bắt buộc' });
    }

    const deck = await Deck.findOne({ _id: req.params.deckId, userId: req.userId });
    if (!deck) {
      return res.status(404).json({ error: 'Bộ thẻ không tồn tại' });
    }

    const card = await Card.create({
      deckId: req.params.deckId,
      userId: req.userId,
      front,
      back,
    });

    await Deck.findByIdAndUpdate(req.params.deckId, { $inc: { cardCount: 1 } });

    res.status(201).json(card);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.update = async (req, res) => {
  try {
    const { front, back } = req.body;
    const card = await Card.findOneAndUpdate(
      { _id: req.params.id, userId: req.userId },
      { front, back },
      { new: true }
    );
    if (!card) {
      return res.status(404).json({ error: 'Thẻ không tồn tại' });
    }
    res.json(card);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.remove = async (req, res) => {
  try {
    const card = await Card.findOneAndDelete({ _id: req.params.id, userId: req.userId });
    if (!card) {
      return res.status(404).json({ error: 'Thẻ không tồn tại' });
    }
    await Deck.findByIdAndUpdate(card.deckId, { $inc: { cardCount: -1 } });
    res.json({ message: 'Đã xóa thẻ' });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.getReviewCards = async (req, res) => {
  try {
    const cards = await Card.find({
      deckId: req.params.deckId,
      userId: req.userId,
      nextReviewDate: { $lte: new Date() },
    }).sort({ nextReviewDate: 1 });
    res.json(cards);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.submitReview = async (req, res) => {
  try {
    const { quality } = req.body;
    if (quality === undefined || quality < 0 || quality > 5) {
      return res.status(400).json({ error: 'Quality phải từ 0-5' });
    }

    const card = await Card.findOne({ _id: req.params.id, userId: req.userId });
    if (!card) {
      return res.status(404).json({ error: 'Thẻ không tồn tại' });
    }

    const result = sm2(quality, card.repetitions, card.easeFactor, card.interval);

    card.repetitions = result.repetitions;
    card.easeFactor = result.easeFactor;
    card.interval = result.interval;
    card.nextReviewDate = result.nextReviewDate;
    card.lastReviewDate = new Date();
    await card.save();

    res.json(card);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

- [ ] **Step 3: Create card routes**

Create `backend/src/routes/cards.js`:
```javascript
const router = require('express').Router();
const auth = require('../middleware/auth');
const cardController = require('../controllers/cardController');

router.use(auth);

// Cards within a deck
router.get('/decks/:deckId/cards', cardController.getByDeck);
router.post('/decks/:deckId/cards', cardController.create);

// Review
router.get('/decks/:deckId/review', cardController.getReviewCards);

// Individual card operations
router.put('/cards/:id', cardController.update);
router.delete('/cards/:id', cardController.remove);
router.post('/cards/:id/review', cardController.submitReview);

module.exports = router;
```

- [ ] **Step 4: Register card routes in index.js**

Add to `backend/src/index.js` after deck route:
```javascript
app.use('/api', require('./routes/cards'));
```

- [ ] **Step 5: Test card and review endpoints**

```bash
TOKEN="<paste_access_token_here>"
DECK_ID="<paste_deck_id_here>"

# Create card
curl -X POST http://localhost:3000/api/decks/$DECK_ID/cards \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"front":"Hello","back":"Xin chào"}'
# Expected: 201 with card object, easeFactor=2.5, interval=0, repetitions=0

CARD_ID="<paste_card_id_here>"

# Get review cards
curl http://localhost:3000/api/decks/$DECK_ID/review \
  -H "Authorization: Bearer $TOKEN"
# Expected: array with the card (nextReviewDate <= now)

# Submit review
curl -X POST http://localhost:3000/api/cards/$CARD_ID/review \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"quality":4}'
# Expected: card with updated SM-2 values (interval=1, repetitions=1)
```

- [ ] **Step 6: Commit**

```bash
git add backend/src/services/sm2.js backend/src/controllers/cardController.js backend/src/routes/cards.js backend/src/index.js
git commit -m "feat(backend): add card CRUD, SM-2 review, and review endpoints"
```

---

### Task 6: Sync Routes

**Files:**
- Create: `backend/src/controllers/syncController.js`
- Create: `backend/src/routes/sync.js`
- Modify: `backend/src/index.js`

- [ ] **Step 1: Create sync controller**

Create `backend/src/controllers/syncController.js`:
```javascript
const Deck = require('../models/Deck');
const Card = require('../models/Card');

exports.push = async (req, res) => {
  try {
    const { decks = [], cards = [], deletedDeckIds = [], deletedCardIds = [] } = req.body;

    const results = { decks: [], cards: [] };

    // Upsert decks
    for (const deck of decks) {
      if (deck.serverId) {
        const updated = await Deck.findOneAndUpdate(
          { _id: deck.serverId, userId: req.userId },
          { name: deck.name, description: deck.description, cardCount: deck.cardCount },
          { new: true }
        );
        if (updated) results.decks.push(updated);
      } else {
        const created = await Deck.create({
          userId: req.userId,
          name: deck.name,
          description: deck.description || '',
          cardCount: deck.cardCount || 0,
        });
        results.decks.push({ ...created.toObject(), localId: deck.localId });
      }
    }

    // Upsert cards
    for (const card of cards) {
      if (card.serverId) {
        const updated = await Card.findOneAndUpdate(
          { _id: card.serverId, userId: req.userId },
          {
            front: card.front,
            back: card.back,
            easeFactor: card.easeFactor,
            interval: card.interval,
            repetitions: card.repetitions,
            nextReviewDate: card.nextReviewDate,
            lastReviewDate: card.lastReviewDate,
          },
          { new: true }
        );
        if (updated) results.cards.push(updated);
      } else {
        const deck = await Deck.findOne({ _id: card.deckServerId, userId: req.userId });
        if (!deck) continue;

        const created = await Card.create({
          deckId: deck._id,
          userId: req.userId,
          front: card.front,
          back: card.back,
          easeFactor: card.easeFactor || 2.5,
          interval: card.interval || 0,
          repetitions: card.repetitions || 0,
          nextReviewDate: card.nextReviewDate || new Date(),
          lastReviewDate: card.lastReviewDate || null,
        });
        results.cards.push({ ...created.toObject(), localId: card.localId });
      }
    }

    // Delete
    for (const id of deletedDeckIds) {
      await Deck.findOneAndDelete({ _id: id, userId: req.userId });
      await Card.deleteMany({ deckId: id });
    }
    for (const id of deletedCardIds) {
      await Card.findOneAndDelete({ _id: id, userId: req.userId });
    }

    res.json(results);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.pull = async (req, res) => {
  try {
    const since = req.query.since ? new Date(req.query.since) : new Date(0);

    const decks = await Deck.find({
      userId: req.userId,
      updatedAt: { $gt: since },
    });

    const cards = await Card.find({
      userId: req.userId,
      updatedAt: { $gt: since },
    });

    res.json({ decks, cards, serverTime: new Date().toISOString() });
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

- [ ] **Step 2: Create sync routes**

Create `backend/src/routes/sync.js`:
```javascript
const router = require('express').Router();
const auth = require('../middleware/auth');
const syncController = require('../controllers/syncController');

router.use(auth);

router.post('/push', syncController.push);
router.get('/pull', syncController.pull);

module.exports = router;
```

- [ ] **Step 3: Register sync routes in index.js**

Add to `backend/src/index.js` after card route:
```javascript
app.use('/api/sync', require('./routes/sync'));
```

- [ ] **Step 4: Commit**

```bash
git add backend/src/controllers/syncController.js backend/src/routes/sync.js backend/src/index.js
git commit -m "feat(backend): add sync push/pull endpoints"
```

---
