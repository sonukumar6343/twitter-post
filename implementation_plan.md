# Twitter-to-Teams Keyword Notification Backend

A Node.js + JavaScript backend service that **polls Twitter/X for posts matching user-defined keywords** (e.g. "grow") and **sends formatted notifications to a Microsoft Teams channel** via incoming webhooks.

---

## Architectural Overview

### High-Level Data Flow

```mermaid
flowchart LR
    subgraph Backend["Node.js Backend"]
        Scheduler["⏰ Cron Scheduler"]
        KW["📋 Keyword Manager"]
        TW["🐦 Twitter Service"]
        Dedup["🔁 Dedup Store"]
        Fmt["🎨 Formatter"]
        Teams["📣 Teams Notifier"]
    end

    Twitter["Twitter / X API v2"]
    MSTeams["Microsoft Teams Channel"]

    Scheduler -- triggers poll --> KW
    KW -- returns keyword list --> TW
    TW -- search request --> Twitter
    Twitter -- matching tweets --> TW
    TW -- new tweets --> Dedup
    Dedup -- unseen tweets --> Fmt
    Fmt -- Adaptive Card JSON --> Teams
    Teams -- HTTP POST webhook --> MSTeams
```

### Component Interaction (Sequence Diagram)

```mermaid
sequenceDiagram
    participant Cron as Cron Scheduler
    participant KM as Keyword Manager
    participant TS as Twitter Service
    participant API as Twitter API v2
    participant DS as Dedup Store
    participant FMT as Formatter
    participant TN as Teams Notifier
    participant Teams as MS Teams

    Cron->>KM: getKeywords()
    KM-->>Cron: ["grow", "AAPL", ...]
    loop For each keyword
        Cron->>TS: searchTweets(keyword)
        TS->>API: GET /2/tweets/search/recent?query=keyword
        API-->>TS: tweets[]
        TS->>DS: filterNew(tweets)
        DS-->>TS: unseenTweets[]
        loop For each unseen tweet
            TS->>FMT: formatCard(tweet, keyword)
            FMT-->>TS: adaptiveCard JSON
            TS->>TN: sendNotification(card)
            TN->>Teams: POST webhookUrl (card)
            Teams-->>TN: 200 OK
        end
    end
```

### Boot Sequence

```mermaid
flowchart TD
    A["1. Load .env + validate config"] --> B["2. Create logger"]
    B --> C["3. Init TwitterService"]
    C --> D["4. Init TeamsService"]
    D --> E["5. Init KeywordService"]
    E --> F["6. Init DedupStore"]
    F --> G["7. Create PollJob with all deps"]
    G --> H["8. Start cron scheduler"]
    H --> I["9. Start Express server"]
    I --> J["✅ Listening on port 3000"]
```

### Guiding Principles

| Principle | How It's Applied |
|---|---|
| **Modular** | Each concern (Twitter, Teams, keywords, formatting) is its own module |
| **Configurable** | All secrets/settings in `.env`, no hardcoded values |
| **Resilient** | Retry logic on API calls, graceful error handling, deduplication |
| **Observable** | Structured logging via `winston` with log levels |
| **Testable** | Pure functions where possible; services accept injected dependencies |

---

## Prerequisites & Important Notes

### Twitter/X API Access Required

You need a **Twitter Developer account** with at least **Basic** access tier ($100/month) to use the Recent Search endpoint. The free tier only allows tweet posting, not searching.

### Microsoft Teams Webhook URL

You need to create an **Incoming Webhook** connector on your target Teams channel and copy its URL. In newer Teams versions, this may require creating a **Power Automate Workflow** with the trigger "When a Teams webhook request is received."

### Rate Limits

Twitter Basic tier allows **60 requests/15 min** on recent search. The default polling interval is set to **2 minutes**, which stays well within limits for a moderate number of keywords. If you plan to monitor 10+ keywords, increase the interval.

---

## Folder Structure

```
twitter-teams-notifier/
├── .env.example            # Template for environment variables
├── .env                    # Actual env vars (git-ignored)
├── .gitignore
├── package.json
├── README.md
│
├── src/
│   ├── index.js            # Application entry point
│   ├── app.js              # Express app setup (health-check server)
│   │
│   ├── config/
│   │   └── index.js        # Centralized config loader from .env
│   │
│   ├── services/
│   │   ├── twitterService.js    # Twitter API v2 search integration
│   │   ├── teamsService.js      # MS Teams webhook sender
│   │   └── keywordService.js    # Keyword CRUD & storage
│   │
│   ├── jobs/
│   │   └── pollJob.js      # Cron-scheduled polling orchestrator
│   │
│   ├── formatters/
│   │   └── teamsCard.js    # Adaptive Card JSON builder
│   │
│   ├── store/
│   │   └── dedupStore.js   # In-memory (+ optional file) seen-tweet tracker
│   │
│   ├── utils/
│   │   ├── logger.js       # Winston logger setup
│   │   └── retry.js        # Generic retry wrapper with exponential backoff
│   │
│   ├── routes/
│   │   └── keywordRoutes.js # REST API for managing keywords at runtime
│   │
│   └── middleware/
│       └── errorHandler.js  # Global Express error handler
│
└── tests/
    ├── twitterService.test.js
    ├── teamsService.test.js
    ├── teamsCard.test.js
    ├── dedupStore.test.js
    └── pollJob.test.js
```

---

## Detailed Component Design

---

### 1. Project Scaffolding

#### `package.json`

```json
{
  "name": "twitter-teams-notifier",
  "version": "1.0.0",
  "description": "Monitor Twitter for keyword-based posts and notify Microsoft Teams",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js",
    "test": "jest --verbose"
  }
}
```

**Dependencies:**

| Package | Purpose |
|---|---|
| `twitter-api-v2` | Official Twitter API v2 client |
| `axios` | HTTP client for Teams webhook POST |
| `node-cron` | Cron-based job scheduler |
| `express` | Lightweight HTTP server for health check + keyword API |
| `dotenv` | Load `.env` into `process.env` |
| `winston` | Structured logging |
| `nodemon` (dev) | Auto-restart on file changes |
| `jest` (dev) | Unit testing framework |

#### `.env.example`

```env
# Twitter API v2 credentials
TWITTER_BEARER_TOKEN=your_twitter_bearer_token_here

# Microsoft Teams Incoming Webhook URL
TEAMS_WEBHOOK_URL=https://your-org.webhook.office.com/webhookb2/...

# Polling interval (cron expression, default: every 2 minutes)
POLL_CRON=*/2 * * * *

# Comma-separated initial keywords
KEYWORDS=grow,AAPL

# Server port for health-check & keyword management API
PORT=3000

# Log level
LOG_LEVEL=info
```

#### `.gitignore`

```
node_modules/
.env
*.log
data/
dist/
```

---

### 2. Config Module — `src/config/index.js`

**Responsibilities:**
- Load `dotenv` and export a frozen config object
- Validate that all required env vars are present at startup
- Throw descriptive errors for missing credentials

```js
// Pseudocode of the exported config shape:
module.exports = {
  twitter: {
    bearerToken: process.env.TWITTER_BEARER_TOKEN,  // required
  },
  teams: {
    webhookUrl: process.env.TEAMS_WEBHOOK_URL,        // required
  },
  poll: {
    cron: process.env.POLL_CRON || '*/2 * * * *',
  },
  keywords: (process.env.KEYWORDS || '').split(',').map(k => k.trim()).filter(Boolean),
  port: parseInt(process.env.PORT, 10) || 3000,
  logLevel: process.env.LOG_LEVEL || 'info',
};
```

**Validation logic:**
- If `TWITTER_BEARER_TOKEN` is missing → throw `Error('TWITTER_BEARER_TOKEN is required')`
- If `TEAMS_WEBHOOK_URL` is missing → throw `Error('TEAMS_WEBHOOK_URL is required')`

---

### 3. Services

#### `src/services/twitterService.js` — Twitter API v2 Integration

**Responsibilities:**
- Initialize `TwitterApi` client with Bearer Token (app-only auth)
- Expose `searchRecentTweets(keyword, sinceId?)` that calls the v2 Recent Search endpoint
- Return normalized tweet objects
- Handle pagination if > 10 results
- Use `retry()` wrapper on API calls

```js
const { TwitterApi } = require('twitter-api-v2');
const { retry } = require('../utils/retry');
const logger = require('../utils/logger');

class TwitterService {
  constructor(bearerToken) {
    this.client = new TwitterApi(bearerToken).readOnly;
  }

  /**
   * Search recent tweets for a keyword
   * @param {string} keyword - The search keyword
   * @param {string|null} sinceId - Only return tweets after this ID
   * @returns {Promise<Array<{id, text, authorUsername, createdAt, url}>>}
   */
  async searchRecentTweets(keyword, sinceId = null) {
    return retry(async () => {
      const params = {
        'tweet.fields': 'created_at,author_id',
        'expansions': 'author_id',
        'user.fields': 'username',
        'max_results': 10,
      };
      if (sinceId) params.since_id = sinceId;

      const result = await this.client.v2.search(keyword, params);

      // Normalize results into a clean array
      const users = {};
      if (result.includes?.users) {
        for (const user of result.includes.users) {
          users[user.id] = user.username;
        }
      }

      return (result.data?.data || []).map(tweet => ({
        id: tweet.id,
        text: tweet.text,
        authorUsername: users[tweet.author_id] || 'unknown',
        createdAt: tweet.created_at,
        url: `https://twitter.com/i/status/${tweet.id}`,
      }));
    }, { maxAttempts: 3, baseDelay: 2000 });
  }
}

module.exports = TwitterService;
```

---

#### `src/services/teamsService.js` — MS Teams Webhook Sender

**Responsibilities:**
- Accept an Adaptive Card JSON payload
- POST it to the Teams Incoming Webhook URL via `axios`
- Rate-limit outgoing messages (100ms delay between sends)
- Use `retry()` wrapper with 3 attempts

```js
const axios = require('axios');
const { retry } = require('../utils/retry');
const logger = require('../utils/logger');

class TeamsService {
  constructor(webhookUrl) {
    this.webhookUrl = webhookUrl;
  }

  /**
   * Send an Adaptive Card to the Teams channel
   * @param {Object} cardPayload - The full Adaptive Card message payload
   */
  async sendCard(cardPayload) {
    return retry(async () => {
      const response = await axios.post(this.webhookUrl, cardPayload, {
        headers: { 'Content-Type': 'application/json' },
        timeout: 10000,
      });
      logger.info('Notification sent to Teams successfully');
      return response.data;
    }, { maxAttempts: 3, baseDelay: 1000 });
  }
}

module.exports = TeamsService;
```

---

#### `src/services/keywordService.js` — Keyword CRUD & Storage

**Responsibilities:**
- Manage an in-memory keyword list, seeded from `.env` config
- CRUD operations: `getAll()`, `add(keyword)`, `remove(keyword)`, `exists(keyword)`
- Persist to `data/keywords.json` so keywords survive restarts

```js
const fs = require('fs');
const path = require('path');
const logger = require('../utils/logger');

const DATA_FILE = path.join(__dirname, '../../data/keywords.json');

class KeywordService {
  constructor(initialKeywords = []) {
    this.keywords = this._loadFromDisk() || [...initialKeywords];
  }

  getAll() {
    return [...this.keywords];
  }

  add(keyword) {
    const normalized = keyword.trim().toLowerCase();
    if (!this.keywords.includes(normalized)) {
      this.keywords.push(normalized);
      this._saveToDisk();
      logger.info(`Keyword added: ${normalized}`);
    }
    return this.getAll();
  }

  remove(keyword) {
    const normalized = keyword.trim().toLowerCase();
    this.keywords = this.keywords.filter(k => k !== normalized);
    this._saveToDisk();
    logger.info(`Keyword removed: ${normalized}`);
    return this.getAll();
  }

  exists(keyword) {
    return this.keywords.includes(keyword.trim().toLowerCase());
  }

  _loadFromDisk() { /* Read data/keywords.json if it exists */ }
  _saveToDisk()   { /* Write this.keywords to data/keywords.json  */ }
}

module.exports = KeywordService;
```

---

### 4. Poll Job — `src/jobs/pollJob.js`

The **heart of the application** — runs on a cron schedule and ties all services together.

```js
const cron = require('node-cron');
const logger = require('../utils/logger');

class PollJob {
  /**
   * @param {TwitterService} twitterService
   * @param {TeamsService} teamsService
   * @param {KeywordService} keywordService
   * @param {DedupStore} dedupStore
   * @param {Object} formatter - { buildCard(tweet, keyword) }
   */
  constructor(twitterService, teamsService, keywordService, dedupStore, formatter) {
    this.twitterService = twitterService;
    this.teamsService = teamsService;
    this.keywordService = keywordService;
    this.dedupStore = dedupStore;
    this.formatter = formatter;
  }

  start(cronExpression) {
    logger.info(`Poll job started with cron: ${cronExpression}`);
    // Run immediately on startup, then on schedule
    this.execute();
    cron.schedule(cronExpression, () => this.execute());
  }

  async execute() {
    const keywords = this.keywordService.getAll();
    logger.info(`Polling for ${keywords.length} keyword(s): ${keywords.join(', ')}`);

    for (const keyword of keywords) {
      try {
        const sinceId = this.dedupStore.getLastSeenId(keyword);
        const tweets = await this.twitterService.searchRecentTweets(keyword, sinceId);
        const newTweets = this.dedupStore.filterNew(keyword, tweets);

        logger.info(`Keyword "${keyword}": found ${tweets.length} tweets, ${newTweets.length} new`);

        for (const tweet of newTweets) {
          const card = this.formatter.buildCard(tweet, keyword);
          await this.teamsService.sendCard(card);
          // Small delay to avoid Teams throttling
          await new Promise(resolve => setTimeout(resolve, 100));
        }
      } catch (err) {
        logger.error(`Error polling keyword "${keyword}": ${err.message}`);
        // Continue with next keyword — don't crash the whole loop
      }
    }
  }
}

module.exports = PollJob;
```

---

### 5. Formatter — `src/formatters/teamsCard.js`

Builds a rich **Adaptive Card** (schema v1.4) for each tweet notification.

**Card Preview:**

```
┌─────────────────────────────────────────┐
│ 🐦 Twitter Alert: "grow"               │
├─────────────────────────────────────────┤
│ @elonmusk                               │
│ "Grow is revolutionizing the fintech…"  │
│                                          │
│ 📅 2026-02-17 14:05 UTC                 │
│ 🔗 View on Twitter                      │
└─────────────────────────────────────────┘
```

```js
/**
 * Build an Adaptive Card payload for a tweet notification
 * @param {Object} tweet - { id, text, authorUsername, createdAt, url }
 * @param {string} keyword - The keyword that triggered the match
 * @returns {Object} Full message payload for Teams webhook
 */
function buildCard(tweet, keyword) {
  return {
    type: 'message',
    attachments: [
      {
        contentType: 'application/vnd.microsoft.card.adaptive',
        content: {
          $schema: 'http://adaptivecards.io/schemas/adaptive-card.json',
          type: 'AdaptiveCard',
          version: '1.4',
          body: [
            {
              type: 'TextBlock',
              text: `🐦 Twitter Alert: "${keyword}"`,
              weight: 'Bolder',
              size: 'Medium',
              color: 'Accent',
            },
            {
              type: 'TextBlock',
              text: `@${tweet.authorUsername}`,
              isSubtle: true,
              spacing: 'Small',
            },
            {
              type: 'TextBlock',
              text: tweet.text,
              wrap: true,
              spacing: 'Medium',
            },
            {
              type: 'TextBlock',
              text: `📅 ${new Date(tweet.createdAt).toUTCString()}`,
              isSubtle: true,
              size: 'Small',
              spacing: 'Medium',
            },
          ],
          actions: [
            {
              type: 'Action.OpenUrl',
              title: '🔗 View on Twitter',
              url: tweet.url,
            },
          ],
        },
      },
    ],
  };
}

module.exports = { buildCard };
```

---

### 6. Deduplication Store — `src/store/dedupStore.js`

Prevents re-notifying about the same tweet across polling cycles.

**Strategy:** Track `sinceId` per keyword + a sliding-window `Set` of seen tweet IDs.

```js
const logger = require('../utils/logger');

const MAX_SEEN_SIZE = 10000;

class DedupStore {
  constructor() {
    this.lastSeenIds = {};        // { keyword: latestTweetId }
    this.seenTweets = new Set();  // rolling window of all seen tweet IDs
  }

  /**
   * Get the last seen tweet ID for a keyword (for since_id param)
   */
  getLastSeenId(keyword) {
    return this.lastSeenIds[keyword] || null;
  }

  /**
   * Filter out already-seen tweets and update tracking state
   * @param {string} keyword
   * @param {Array} tweets - Array of tweet objects with `id` property
   * @returns {Array} Only the tweets that haven't been seen before
   */
  filterNew(keyword, tweets) {
    const newTweets = tweets.filter(t => !this.seenTweets.has(t.id));

    // Mark all as seen
    for (const tweet of newTweets) {
      this.seenTweets.add(tweet.id);
    }

    // Update lastSeenId to the highest ID (most recent tweet)
    if (tweets.length > 0) {
      this.lastSeenIds[keyword] = tweets[0].id;
    }

    // Prune if set is too large
    this.prune();

    return newTweets;
  }

  /**
   * Keep the seen set under MAX_SEEN_SIZE by removing oldest entries
   */
  prune() {
    if (this.seenTweets.size > MAX_SEEN_SIZE) {
      const excess = this.seenTweets.size - MAX_SEEN_SIZE;
      const iterator = this.seenTweets.values();
      for (let i = 0; i < excess; i++) {
        this.seenTweets.delete(iterator.next().value);
      }
      logger.debug(`Pruned ${excess} entries from dedup store`);
    }
  }
}

module.exports = DedupStore;
```

---

### 7. Utilities

#### `src/utils/logger.js` — Winston Logger

```js
const winston = require('winston');
const config = require('../config');

const logger = winston.createLogger({
  level: config.logLevel,
  format: winston.format.combine(
    winston.format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss' }),
    winston.format.printf(({ timestamp, level, message }) =>
      `${timestamp} [${level.toUpperCase()}] ${message}`
    )
  ),
  transports: [
    new winston.transports.Console(),
    new winston.transports.File({ filename: 'app.log', maxsize: 5242880, maxFiles: 3 }),
  ],
});

module.exports = logger;
```

#### `src/utils/retry.js` — Exponential Backoff Retry

```js
/**
 * Retry a function with exponential backoff
 * @param {Function} fn - Async function to retry
 * @param {Object} options
 * @param {number} options.maxAttempts - Maximum retry attempts (default: 3)
 * @param {number} options.baseDelay - Base delay in ms (default: 1000)
 * @returns {Promise<*>} Result of the function
 */
async function retry(fn, { maxAttempts = 3, baseDelay = 1000 } = {}) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxAttempts) {
        throw err;
      }
      const delay = baseDelay * Math.pow(2, attempt - 1);
      console.warn(`Attempt ${attempt} failed, retrying in ${delay}ms...`);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}

module.exports = { retry };
```

---

### 8. HTTP Server & Routes

#### `src/app.js` — Express App

```js
const express = require('express');
const keywordRoutes = require('./routes/keywordRoutes');
const errorHandler = require('./middleware/errorHandler');

function createApp(keywordService) {
  const app = express();
  app.use(express.json());

  // Health check
  app.get('/health', (req, res) => {
    res.json({
      status: 'ok',
      uptime: process.uptime(),
      keywords: keywordService.getAll(),
      timestamp: new Date().toISOString(),
    });
  });

  // Keyword management API
  app.use('/api/keywords', keywordRoutes(keywordService));

  // Global error handler
  app.use(errorHandler);

  return app;
}

module.exports = createApp;
```

#### `src/routes/keywordRoutes.js` — REST Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/keywords` | List all active keywords |
| `POST` | `/api/keywords` | Add a new keyword `{ "keyword": "tesla" }` |
| `DELETE` | `/api/keywords/:keyword` | Remove a keyword |

```js
const express = require('express');

function keywordRoutes(keywordService) {
  const router = express.Router();

  // GET /api/keywords — list all
  router.get('/', (req, res) => {
    res.json({ keywords: keywordService.getAll() });
  });

  // POST /api/keywords — add a keyword
  router.post('/', (req, res) => {
    const { keyword } = req.body;
    if (!keyword || typeof keyword !== 'string') {
      return res.status(400).json({ error: 'keyword (string) is required' });
    }
    const updated = keywordService.add(keyword);
    res.status(201).json({ message: 'Keyword added', keywords: updated });
  });

  // DELETE /api/keywords/:keyword — remove a keyword
  router.delete('/:keyword', (req, res) => {
    const updated = keywordService.remove(req.params.keyword);
    res.json({ message: 'Keyword removed', keywords: updated });
  });

  return router;
}

module.exports = keywordRoutes;
```

#### `src/middleware/errorHandler.js` — Global Error Handler

```js
const logger = require('../utils/logger');

function errorHandler(err, req, res, next) {
  logger.error(`Unhandled error: ${err.message}`);
  logger.error(err.stack);
  res.status(500).json({
    error: 'Internal server error',
    message: process.env.NODE_ENV === 'development' ? err.message : undefined,
  });
}

module.exports = errorHandler;
```

---

### 9. Entry Point — `src/index.js`

```js
require('dotenv').config();
const config = require('./config');
const logger = require('./utils/logger');
const TwitterService = require('./services/twitterService');
const TeamsService = require('./services/teamsService');
const KeywordService = require('./services/keywordService');
const DedupStore = require('./store/dedupStore');
const { buildCard } = require('./formatters/teamsCard');
const PollJob = require('./jobs/pollJob');
const createApp = require('./app');

async function main() {
  logger.info('🚀 Starting Twitter-to-Teams Notifier...');

  // 1. Initialize services
  const twitterService = new TwitterService(config.twitter.bearerToken);
  const teamsService = new TeamsService(config.teams.webhookUrl);
  const keywordService = new KeywordService(config.keywords);
  const dedupStore = new DedupStore();

  logger.info(`Loaded ${keywordService.getAll().length} keyword(s): ${keywordService.getAll().join(', ')}`);

  // 2. Create and start the poll job
  const pollJob = new PollJob(
    twitterService, teamsService, keywordService, dedupStore, { buildCard }
  );
  pollJob.start(config.poll.cron);

  // 3. Start the HTTP server
  const app = createApp(keywordService);
  app.listen(config.port, () => {
    logger.info(`✅ Server listening on http://localhost:${config.port}`);
    logger.info(`   Health check: http://localhost:${config.port}/health`);
    logger.info(`   Keywords API: http://localhost:${config.port}/api/keywords`);
  });
}

main().catch(err => {
  console.error('Fatal error during startup:', err);
  process.exit(1);
});
```

---

## Tests

### Test File Overview

| Test File | What It Tests |
|---|---|
| `twitterService.test.js` | Mock `TwitterApi`, verify normalized tweet output, empty results, `since_id` pass-through |
| `teamsService.test.js` | Mock `axios.post`, verify card delivery, retry on 429 |
| `teamsCard.test.js` | Verify card output matches Adaptive Card schema, keyword/tweet data embedded |
| `dedupStore.test.js` | `filterNew()` removes seen tweets, `prune()` enforces size limit, `getLastSeenId()` per keyword |
| `pollJob.test.js` | Inject mock services, verify `execute()` orchestration, error isolation per keyword |

### Running Tests

```bash
cd twitter-teams-notifier
npm test
```

All tests use mocked API clients — **no real API keys needed** for testing.

---

## Verification Plan

### Automated Tests

```bash
cd d:\Ajit\twitter-teams-notifier
npm install
npm test
```

Expected: All 5 test files pass with 100% of defined test cases green.

### Manual E2E Verification

**Step 1: Start the server**
```bash
npm run dev
```
Expected: Console shows `Server listening on port 3000` and `Poll job started`.

**Step 2: Health check**
```bash
curl http://localhost:3000/health
```
Expected: `{ "status": "ok", "uptime": ..., "keywords": ["grow", ...] }`

**Step 3: Add a keyword via API**
```bash
curl -X POST http://localhost:3000/api/keywords -H "Content-Type: application/json" -d "{\"keyword\": \"tesla\"}"
```
Expected: `{ "message": "Keyword added", "keywords": ["grow", "aapl", "tesla"] }`

**Step 4: Wait for a poll cycle (≤ 2 minutes)**
Watch the logs. Expected: `Polling for keyword: grow`, `Found X new tweets`, `Notification sent to Teams`.

**Step 5: Verify in Microsoft Teams**
Open the Teams channel. Expected: Adaptive Card notifications appear with tweet content, author, timestamp, and a link.

**Step 6: Verify deduplication**
Wait for the next cycle. Expected: Previously notified tweets are NOT sent again.
