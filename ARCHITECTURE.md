# Architecture Documentation

**Geopolitics Breaking News Alert System**

---

## Overview

This workflow uses a **hybrid modular architecture** combining:
- **Dynamic configuration** via Google Drive JSON files (keywords, scoring, AI prompts, Telegram routing)
- **Manual setup** for RSS feeds and schedule triggers (n8n platform design-time requirements)

The system monitors any geopolitical region by switching the config file URL - no code changes required.

---

## Visual Workflow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  SCHEDULE TRIGGER (Manual Setup)                 │
│                       Every 30 minutes                           │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│            LOAD CONFIG FROM GOOGLE DRIVE (HTTP Request)          │
│  • Fetches JSON: keywords, scoring rules, AI role, chat ID     │
│  • Example: india_geopolitics_config.json                       │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
                   ┌─────────┴─────────┐
                   │  6 RSS FEED NODES │
                   │   (Manual URLs)    │
                   │                    │
                   │ • NYT World        │
                   │ • Times of India   │
                   │ • Al Jazeera       │
                   │ • BBC World        │
                   │ • SCMP             │
                   │ • NDTV             │
                   └─────────┬─────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│                            MERGE                                 │
│              Combines all RSS feed outputs                       │
│                     (~200 articles)                              │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│                      RSS CLEANUP (Code Node)                     │
│  • Strips HTML from contentSnippet                              │
│  • Normalizes to 5 fields: link, title, contentSnippet,        │
│    pubDate, source                                              │
│  • Reduces data size by 60-75%                                  │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│               DYNAMIC FILTER (Code Node - Config-Driven)         │
│  • Checks config.primary_keywords (must match at least one)     │
│  • Checks config.secondary_keywords (must match at least one)   │
│  • Logic: (hasPrimary) AND (hasSecondary)                       │
│  • Attaches config object to each passing article               │
│                     (~5-7 articles)                              │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│             CHECK FOR DUPLICATES (Data Table Query)              │
│  • Queries analyzed_articles table by article link              │
│  • Filters out already-analyzed articles                        │
│  • Prevents duplicate AI analysis (saves API costs)             │
│                     (~3-5 new articles)                          │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│        DYNAMIC AI PROMPT GENERATOR (Code Node - Config-Driven)   │
│  • Builds system prompt from config.ai_role                     │
│  • Injects config.scoring_criteria into prompt                  │
│  • Sets alert threshold from config.alert_threshold             │
│  • Generates complete system prompt dynamically                 │
└────────────────────────────┬────────────────────────────────────┘
                             ↓
┌─────────────────────────────────────────────────────────────────┐
│           BREAKING NEWS ANALYZER (AI Agent - GPT-4o-mini)        │
│  • Uses dynamically generated system prompt                     │
│  • Scores articles 1-10 based on geopolitical urgency          │
│  • Returns: score, category, reasoning, should_alert (bool)    │
│  • ⚠️ STRIPS config object from output                          │
└────────────────┬────────────────────────┬───────────────────────┘
                 ↓                        ↓
      ┌──────────────────┐    ┌──────────────────────┐
      │ RE-ATTACH CONFIG │    │ RECORD ANALYZED      │
      │   (Code Node)    │    │   ARTICLE            │
      │                  │    │ (Data Table Insert)  │
      │ • Re-fetches     │    │                      │
      │   config from    │    │ • Saves article link │
      │   Google Drive   │    │   with timestamp     │
      │ • Re-attaches to │    │ • Used for duplicate │
      │   each item      │    │   detection          │
      └────────┬─────────┘    └──────────┬───────────┘
               ↓                         ↓
      ┌──────────────────┐    ┌──────────────────────┐
      │    IF NODE       │    │ CLEANUP OLD RECORDS  │
      │ (should_alert?)  │    │  (Data Table Query)  │
      │                  │    │                      │
      │ • Checks if      │    │ • Deletes articles   │
      │   should_alert   │    │   older than 7 days  │
      │   === true       │    │ • Keeps database     │
      └────────┬─────────┘    │   manageable         │
               ↓              └──────────────────────┘
      ┌──────────────────┐
      │ AGGREGATE ALERTS │
      │   (Code Node)    │
      │                  │
      │ • Consolidates   │
      │   multiple alerts│
      │ • Builds single  │
      │   Telegram msg   │
      │ • Groups by score│
      └────────┬─────────┘
               ↓
      ┌──────────────────┐
      │ SEND TELEGRAM    │
      │     ALERT        │
      │                  │
      │ • chatId from    │
      │   config file    │
      │ • HTML formatted │
      │ • Single message │
      └──────────────────┘
```

---

## Node-by-Node Breakdown

### 1. Schedule Trigger (Manual Setup)
**Type:** n8n-nodes-base.scheduleTrigger
**Function:** Initiates workflow at configured intervals
**Configuration:** 30 minutes (recommended for active conflicts)

**Why Manual?** n8n Schedule Trigger doesn't support dynamic intervals from config files. The `schedule_interval` field in config serves as documentation only.

---

### 2. Load Config from Google Drive
**Type:** n8n-nodes-base.httpRequest
**Function:** Fetches regional configuration JSON from publicly shared Google Drive file

**URL Format:**
```
https://drive.usercontent.google.com/download?id=[FILE_ID]&export=download
```

**Output Example:**
```json
{
  "config_id": "india_geopolitics",
  "config_name": "India Geopolitical Alerts",
  "ai_role": "geopolitical news analyst for India",
  "alert_threshold": 6,
  "telegram_chat_id": "7264285025",
  "primary_keywords": ["india", "indian", "modi", ...],
  "secondary_keywords": ["military", "conflict", ...],
  "scoring_criteria": [...]
}
```

---

### 3. RSS Feed Nodes (6 nodes)
**Type:** n8n-nodes-base.rssFeedRead
**Function:** Fetches articles from international news sources

**India Config Sources:**
- NYT World: `https://rss.nytimes.com/services/xml/rss/nyt/World.xml`
- Times of India: `https://timesofindia.indiatimes.com/rssfeedstopstories.cms`
- Al Jazeera: `https://www.aljazeera.com/xml/rss/all.xml`
- BBC World: `http://feeds.bbci.co.uk/news/world/rss.xml`
- SCMP: `https://www.scmp.com/rss/3/feed`
- NDTV: `http://feeds.feedburner.com/NDTV-LatestNews`

**Why Manual?** RSS Feed nodes require URLs configured at design-time (n8n UI), not runtime (config file). This is an n8n platform limitation.

**Output:** ~200 articles per execution

---

### 4. Merge
**Type:** n8n-nodes-base.merge
**Function:** Combines outputs from all 6 RSS feeds into single stream

---

### 5. RSS Cleanup (Code Node)
**Type:** n8n-nodes-base.code
**Function:** Normalizes RSS data and reduces size

**Transformations:**
- Strips HTML tags from `contentSnippet`
- Keeps only 5 fields: `link`, `title`, `contentSnippet`, `pubDate`, `source`
- Removes unnecessary metadata (creator, categories, etc.)

**Impact:** 60-75% data reduction

---

### 6. Dynamic Filter (Code Node)
**Type:** n8n-nodes-base.code
**Function:** Filters articles based on config keywords

**Logic:**
```javascript
const hasPrimary = primaryKeywords.some(kw => text.includes(kw.toLowerCase()));
const hasSecondary = secondaryKeywords.some(kw => text.includes(kw.toLowerCase()));

if (hasPrimary && hasSecondary) {
  // Article passes filter
}
```

**Filtering Rules:**
- **Primary keywords:** Article MUST mention at least one (e.g., "india", "indian", "modi")
- **Secondary keywords:** Article MUST mention at least one (e.g., "military", "conflict", "trade deal")
- **Combined:** Both conditions required (AND logic)

**Config Attachment:** Attaches config object to each passing article for downstream use

**Output:** ~5-7 articles per execution (95% reduction)

---

### 7. Check for Duplicates (Data Table Query)
**Type:** n8n-nodes-base.n8nDataTable
**Function:** Prevents re-analyzing same articles

**Query:** Checks if article link exists in `analyzed_articles` table

**Benefits:**
- Prevents duplicate Telegram alerts
- Saves OpenAI API costs (skips AI analysis)
- Reduces execution time

**Output:** ~3-5 new articles

---

### 8. Dynamic AI Prompt Generator (Code Node)
**Type:** n8n-nodes-base.code
**Function:** Builds system prompt dynamically from config

**Generated Prompt Structure:**
```
You are a ${config.ai_role}.

Scoring Criteria:
- 9-10: Military Action - Missile strikes, combat, border clashes
- 8-9: Conflict Updates - Escalations, casualties, tactical developments
- 7-8: Trade/Economic - Tariffs, sanctions, major trade deals
...

If score >= ${config.alert_threshold}, set should_alert = true.
```

**Output:** Adds `systemPrompt` field to each article

---

### 9. Breaking News Analyzer (AI Agent)
**Type:** @n8n/n8n-nodes-langchain.agent
**AI Model:** GPT-4o-mini
**Function:** Scores geopolitical urgency (1-10 scale)

**Structured Output:**
```json
{
  "score": 9,
  "category": "Military Action",
  "reasoning": "Border skirmish with casualties reported",
  "should_alert": true
}
```

**⚠️ Important:** AI Agent strips all non-output fields, including `config` object!

**Cost:** ~$0.002 per article analysis

---

### 10. Re-attach Config (Code Node)
**Type:** n8n-nodes-base.code
**Function:** Retrieves config and re-attaches to each item

**Why Needed?** Breaking News Analyzer strips config object. Downstream nodes (Telegram) need `telegram_chat_id` from config.

**Implementation:** Re-fetches config from "Load Config from Google Drive" node output

---

### 11. Record Analyzed Article (Data Table Insert)
**Type:** n8n-nodes-base.n8nDataTable
**Function:** Stores analyzed article link for duplicate detection

**Table:** `analyzed_articles`
**Fields:** `article_link`, `analyzed_at`

---

### 12. Cleanup Old Records (Data Table Query)
**Type:** n8n-nodes-base.n8nDataTable
**Function:** Deletes articles older than 7 days

**Query:**
```sql
DELETE FROM analyzed_articles
WHERE analyzed_at < NOW() - INTERVAL '7 days'
```

**Retention:** Hardcoded to 7 days (acceptable for all regions)

---

### 13. IF Node (should_alert check)
**Type:** n8n-nodes-base.if
**Function:** Routes only high-priority alerts to Telegram

**Condition:** `should_alert === true` (score >= threshold)

---

### 14. Aggregate Alerts (Code Node)
**Type:** n8n-nodes-base.code
**Function:** Consolidates multiple alerts into single Telegram message

**Format:**
```
🚨 Breaking Geopolitical Alert (India)

🔴 SCORE 9/10 - Military Action
[Title]
[Link]

🟠 SCORE 7/10 - Trade/Economic
[Title]
[Link]
```

---

### 15. Send Telegram Alert
**Type:** n8n-nodes-base.telegram
**Function:** Sends consolidated alert to Telegram

**Dynamic Chat ID:** `={{ $json.config.telegram_chat_id }}`
**Format:** HTML (supports bold, links, emojis)

---

## Configuration Flow

### How Config Propagates Through Workflow

```
1. Load Config from Google Drive
   → Output: { config_id, primary_keywords, secondary_keywords, ... }

2. Dynamic Filter
   → Input: RSS articles + config (from Google Drive node)
   → Output: Filtered articles + config (attached to each item)

3. Check for Duplicates
   → Input: Filtered articles + config
   → Output: New articles + config (passes through)

4. Dynamic AI Prompt Generator
   → Input: New articles + config
   → Output: Articles + systemPrompt + config

5. Breaking News Analyzer (AI Agent)
   → Input: Articles + systemPrompt + config
   → Output: Articles + AI analysis (score, category, should_alert)
   → ⚠️ CONFIG STRIPPED HERE!

6. Re-attach Config
   → Input: Articles + AI analysis (no config)
   → Action: Retrieves config from Google Drive node
   → Output: Articles + AI analysis + config ✅

7. IF Node → Aggregate Alerts → Telegram
   → Input: Articles + AI analysis + config
   → Action: Uses config.telegram_chat_id dynamically
```

---

## Data Flow Example

**Input (RSS Feed):**
```json
{
  "title": "India-Pakistan border clash in Kashmir",
  "link": "https://example.com/article",
  "contentSnippet": "Indian and Pakistani troops exchanged fire...",
  "pubDate": "2025-10-27T10:30:00Z",
  "creator": "John Doe",
  "categories": ["World", "Asia"],
  ...
}
```

**After RSS Cleanup:**
```json
{
  "title": "India-Pakistan border clash in Kashmir",
  "link": "https://example.com/article",
  "contentSnippet": "Indian and Pakistani troops exchanged fire...",
  "pubDate": "2025-10-27T10:30:00Z",
  "source": "NYT RSS Feed"
}
```

**After Dynamic Filter:**
```json
{
  "title": "India-Pakistan border clash in Kashmir",
  "link": "https://example.com/article",
  "contentSnippet": "Indian and Pakistani troops exchanged fire...",
  "pubDate": "2025-10-27T10:30:00Z",
  "source": "NYT RSS Feed",
  "config": {
    "config_id": "india_geopolitics",
    "alert_threshold": 6,
    "telegram_chat_id": "7264285025",
    ...
  }
}
```

**After Breaking News Analyzer:**
```json
{
  "score": 9,
  "category": "Military Action",
  "reasoning": "Border skirmish with troop casualties",
  "should_alert": true
}
```

**After Re-attach Config:**
```json
{
  "score": 9,
  "category": "Military Action",
  "reasoning": "Border skirmish with troop casualties",
  "should_alert": true,
  "config": {
    "config_id": "india_geopolitics",
    "alert_threshold": 6,
    "telegram_chat_id": "7264285025",
    ...
  },
  "title": "India-Pakistan border clash in Kashmir",
  "link": "https://example.com/article"
}
```

---

## What's Dynamic vs. Manual

### ✅ Fully Dynamic (Config-Driven)

1. **Keyword Filtering**
   - Primary keywords: From `config.primary_keywords`
   - Secondary keywords: From `config.secondary_keywords`
   - Zero code changes to switch regions

2. **AI System Prompts**
   - AI role: From `config.ai_role`
   - Scoring criteria: From `config.scoring_criteria`
   - Alert threshold: From `config.alert_threshold`

3. **Telegram Routing**
   - Chat ID: From `config.telegram_chat_id`
   - Allows different regions to alert different chats

### ⚠️ Manual Setup Required

1. **RSS Feed URLs**
   - Must be configured in n8n UI (6 nodes)
   - Reference config file for recommended sources
   - Platform limitation: RSS nodes need design-time URLs

2. **Schedule Interval**
   - Must be configured in Schedule Trigger node
   - `config.schedule_interval` is documentation only

3. **Cleanup Retention**
   - Hardcoded to 7 days
   - Acceptable default for all regions

---

## Performance Optimization

### 1. RSS Cleanup (60-75% Reduction)
- Strips HTML and unnecessary fields
- Reduces downstream processing load

### 2. Duplicate Detection (80% AI Cost Savings)
- Prevents re-analyzing same articles
- Typical: 3-5 new articles out of 200

### 3. Simplified AI Prompt (30% Token Reduction)
- Concise scoring criteria
- Structured output reduces parsing

### 4. Batch Alerting (Single Telegram Message)
- Consolidates multiple alerts
- Reduces notification fatigue

---

## Security & Production Considerations

### Google Drive Config Security
- **Public Sharing:** Required for HTTP Request access
- **Risk:** Config visible to anyone with link
- **Mitigation:** No sensitive data in config (only keywords, thresholds)
- **Credentials:** Never store API keys in config - use n8n credential system

### Telegram Bot Security
- **Bot Token:** Stored in n8n credentials (encrypted)
- **Chat ID:** Public identifier (low risk)
- **Recommendation:** Use private Telegram channel for alerts

### Data Table Storage
- **Retention:** 7 days (complies with GDPR)
- **Data:** Only article links and timestamps (no content)

---

## Switching Regions

### Method: Change HTTP Request URL

**India → China:**
1. Upload `china_regional_config.json` to Google Drive
2. Update HTTP Request node URL with new file ID
3. Update 6 RSS Feed node URLs (Asia-Pacific sources)
4. Test workflow

**Estimated Time:** 15 minutes

---

## Cost Analysis

**Per Execution (30 minutes):**
- RSS Fetching: Free
- Duplicate Check: Negligible
- AI Analysis: $0.01 (~5 articles × $0.002 each)
- Telegram: Free (1 message)

**Daily Cost:** ~$0.10 (20 executions)
**Monthly Cost:** ~$3.00

**Cost Optimization:**
- Use GPT-4o-mini (10x cheaper than GPT-4o)
- Duplicate detection saves 80% AI calls
- Consolidated alerts reduce Telegram API calls

---

## Scalability

**Current Capacity:**
- **Articles Processed:** 200 per execution
- **AI Analysis:** 5 articles per execution
- **Telegram Messages:** 1 per execution
- **Execution Time:** 30-60 seconds

**Scaling Options:**
- **More RSS Feeds:** Add up to 20 feeds (merge node limit)
- **Higher Frequency:** Reduce interval to 15 minutes
- **Multiple Regions:** Clone workflow per region
- **Parallel Execution:** Run India + China + Middle East simultaneously

---

## Future Enhancement Ideas

### Multi-Channel Alerts
- Add Slack, WhatsApp, Email nodes
- Config field: `alert_channels: ["telegram", "slack"]`
- Route based on severity: Score 9-10 → SMS, others → Telegram

### Advanced Scoring
- Multiple AI models per config
- Sentiment analysis integration
- Trend detection (compare with historical data)

### Dashboard Integration
- Real-time monitoring via Grafana
- Historical trend analysis
- Cost attribution per region

---

## Troubleshooting

**Issue:** HTTP Request returns HTML instead of JSON

**Solution:** Use `drive.usercontent.google.com/download?id=...&export=download` URL, not `drive.google.com/file/d/.../view`

---

**Issue:** No articles pass Dynamic Filter

**Solution:** Check config keywords match article language. Example: India articles use "India" not "Bharat" in international news.

---

**Issue:** All articles blocked by duplicate check

**Solution:** Clear `analyzed_articles` Data Table for testing, or wait for new articles (7-day retention).

---

## Summary

This hybrid architecture balances **dynamic configuration** (keywords, AI prompts, routing) with **manual setup** (RSS feeds, schedule) to create a flexible, multi-region geopolitical monitoring system that:

- ✅ Works within n8n's free plan
- ✅ Maintains visual debugging (separate RSS nodes)
- ✅ Follows low-code principles
- ✅ Scales to multiple regions
- ✅ Costs <$5/month

**Switch regions in 2 steps:**
1. Change HTTP Request URL (Google Drive file ID)
2. Update 6 RSS Feed node URLs

Everything else (keywords, AI prompts, Telegram routing) updates automatically. ✅
