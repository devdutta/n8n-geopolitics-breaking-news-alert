# Use Cases & Customization Guide

**How to adapt the Geopolitics Breaking News Alert System for different regions and monitoring scenarios**

---

## Table of Contents

1. [Included Regional Configs](#included-regional-configs)
2. [Creating Custom Configs](#creating-custom-configs)
3. [Config File Structure](#config-file-structure)
4. [Customizing Filter Conditions](#customizing-filter-conditions)
5. [Customizing Scoring Mechanism](#customizing-scoring-mechanism)
6. [Selecting RSS Feeds](#selecting-rss-feeds)
7. [Alert Delivery Customization](#alert-delivery-customization)
8. [Real-World Examples](#real-world-examples)

---

## Included Regional Configs

### 1. India Geopolitical Monitoring
**File:** `india_geopolitics_config.json`
**Status:** ✅ Ready to use (fully tested)

**What It Monitors:**
- India-Pakistan border tensions
- India-China LAC (Line of Actual Control) conflicts
- QUAD developments (India-US-Japan-Australia)
- India's defense deals and military agreements
- Trade deals and tariff announcements
- Diplomatic visits and treaties

**Primary Keywords:** india, indian, delhi, modi, jaishankar
**Secondary Keywords:** military, skirmish, strike, missile, conflict, kashmir, border, tariff, trade deal, sanction, diplomat, treaty

**Alert Threshold:** Score >= 6
**Recommended RSS Feeds:**
- New York Times World
- Times of India
- Al Jazeera
- BBC World
- South China Morning Post
- NDTV

---

### 2. China Regional Monitoring
**File:** `china_regional_config.json`
**Status:** Template (tested logic, needs region-specific RSS feeds)

**What It Monitors:**
- Taiwan Strait tensions and military exercises
- South China Sea territorial disputes
- Belt & Road Initiative developments
- US-China trade war updates
- Hong Kong political developments
- China's diplomatic relations with neighbors

**Primary Keywords:** china, chinese, beijing, xi jinping, taiwan
**Secondary Keywords:** military, strait, south china sea, sanctions, trade war, hong kong, belt and road, territorial, naval

**Alert Threshold:** Score >= 6
**Recommended RSS Feeds:**
- South China Morning Post
- BBC Asia
- Al Jazeera Asia
- Reuters World
- NYT Asia
- Nikkei Asia

---

### 3. Middle East Conflict Monitoring
**File:** `middle_east_conflict_config.json`
**Status:** Template

**What It Monitors:**
- Israel-Palestine conflict updates
- Iran nuclear program and sanctions
- Regional alliances and diplomatic shifts
- Military strikes and airstrikes
- Hezbollah and Hamas activities
- Ceasefire negotiations

**Primary Keywords:** israel, palestine, iran, saudi, gaza, lebanon, hezbollah, hamas
**Secondary Keywords:** airstrike, missile, conflict, ceasefire, nuclear, sanctions, strike

**Alert Threshold:** Score >= 6
**Recommended RSS Feeds:**
- Al Jazeera Middle East
- BBC Middle East
- Reuters Middle East
- Times of Israel
- Haaretz
- Middle East Eye

---

### 4. Russia-Ukraine War Monitoring
**File:** `russia_ukraine_config.json`
**Status:** Template

**What It Monitors:**
- Front line updates and territorial changes
- Missile strikes and military operations
- NATO involvement and military aid
- Sanctions and economic measures
- Diplomatic negotiations
- Crimea and Donbas developments

**Primary Keywords:** russia, russian, ukraine, ukrainian, putin, zelensky
**Secondary Keywords:** missile, strike, nato, sanctions, front line, crimea, donbas, military aid

**Alert Threshold:** Score >= 6
**Recommended RSS Feeds:**
- BBC Europe
- Reuters Europe
- Kyiv Independent
- Guardian Europe
- Politico Europe
- France 24

---

## Creating Custom Configs

### Step 1: Define Your Monitoring Goal

**Ask yourself:**
- What region or conflict am I monitoring?
- What types of events are most important?
- Who needs to be alerted?
- How urgent should alerts be? (threshold)

**Example:** Monitor North Korea for missile launches and nuclear tests

---

### Step 2: Identify Primary Keywords

**Primary keywords = Geographic/Entity identifiers**

These ensure articles are about your region of interest.

**Guidelines:**
- 3-7 keywords is ideal
- Include country names, leader names, capital cities
- Include both singular and plural forms if needed
- Use lowercase (filter is case-insensitive)

**Examples:**

**North Korea:**
```json
"primary_keywords": [
  "north korea",
  "north korean",
  "pyongyang",
  "kim jong un",
  "dprk"
]
```

**Taiwan:**
```json
"primary_keywords": [
  "taiwan",
  "taiwanese",
  "taipei",
  "tsai ing-wen"
]
```

**Africa (Sahel Region):**
```json
"primary_keywords": [
  "mali",
  "niger",
  "burkina faso",
  "sahel",
  "ecowas"
]
```

---

### Step 3: Identify Secondary Keywords

**Secondary keywords = Topic/event type filters**

These ensure articles are about geopolitically relevant events, not general news.

**Guidelines:**
- 10-20 keywords is ideal
- Focus on events that matter for your use case
- Include military, diplomatic, economic, and conflict terms
- Consider regional-specific terms

**Categories to consider:**

**Military:**
- military, missile, strike, drone, airstrike, combat, troops, naval, air force

**Diplomatic:**
- diplomat, treaty, agreement, summit, visit, alliance, partnership

**Economic:**
- tariff, sanction, trade deal, embargo, economic, investment

**Conflict:**
- conflict, tension, clash, skirmish, border, dispute, escalation

**Example for North Korea:**
```json
"secondary_keywords": [
  "missile",
  "nuclear",
  "launch",
  "test",
  "icbm",
  "military",
  "sanctions",
  "deterrence",
  "provocation",
  "armistice",
  "dmz",
  "denuclearization"
]
```

---

### Step 4: Define Scoring Criteria

**Scoring criteria = How AI prioritizes urgency**

Structure: 5 score ranges from 5 to 10

**Template:**
```json
"scoring_criteria": [
  {
    "score_min": 9,
    "score_max": 10,
    "category": "HIGHEST PRIORITY CATEGORY",
    "description": "Most urgent events for your use case"
  },
  {
    "score_min": 8,
    "score_max": 9,
    "category": "HIGH PRIORITY CATEGORY",
    "description": "Very important events"
  },
  {
    "score_min": 7,
    "score_max": 8,
    "category": "MEDIUM-HIGH PRIORITY",
    "description": "Important developments"
  },
  {
    "score_min": 6,
    "score_max": 7,
    "category": "MEDIUM PRIORITY",
    "description": "Notable events"
  },
  {
    "score_min": 5,
    "score_max": 6,
    "category": "INFORMATIONAL",
    "description": "Background developments"
  }
]
```

**Example for North Korea:**
```json
"scoring_criteria": [
  {
    "score_min": 9,
    "score_max": 10,
    "category": "Nuclear/ICBM Activity",
    "description": "Nuclear tests, ICBM launches, long-range missile tests"
  },
  {
    "score_min": 8,
    "score_max": 9,
    "category": "Military Provocation",
    "description": "Short-range missile launches, military drills near DMZ, naval incidents"
  },
  {
    "score_min": 7,
    "score_max": 8,
    "category": "Sanctions/Diplomacy",
    "description": "New sanctions, diplomatic breakthroughs, denuclearization talks"
  },
  {
    "score_min": 6,
    "score_max": 7,
    "category": "Regional Tensions",
    "description": "Statements from leaders, alliance developments, joint military exercises"
  },
  {
    "score_min": 5,
    "score_max": 6,
    "category": "Background News",
    "description": "Analyst commentary, historical context, non-urgent developments"
  }
]
```

---

### Step 5: Set Alert Threshold

**Alert threshold = Minimum score to trigger Telegram alert**

**Recommendations:**
- **Score >= 6:** Balanced (1-3 alerts per day) - Recommended for most use cases
- **Score >= 7:** Higher threshold (0-2 alerts per day) - For busy professionals
- **Score >= 8:** Only critical events (0-1 alerts per day) - For executives
- **Score >= 5:** Lower threshold (3-5 alerts per day) - For researchers

**Example:**
```json
"alert_threshold": 6
```

---

### Step 6: Configure Other Settings

```json
{
  "config_id": "unique_identifier_lowercase",
  "config_name": "Human-Readable Name",
  "ai_role": "geopolitical news analyst specializing in [REGION]",
  "alert_threshold": 6,
  "telegram_chat_id": "YOUR_TELEGRAM_CHAT_ID",
  "retention_days": 7,
  "schedule_interval": "30min"
}
```

**Field Explanations:**
- `config_id`: Unique identifier (lowercase, no spaces)
- `config_name`: Display name for documentation
- `ai_role`: Defines AI's analytical perspective
- `telegram_chat_id`: Get from Telegram Bot (send `/getid` to @userinfobot)
- `retention_days`: How long to remember analyzed articles (7 days recommended)
- `schedule_interval`: Documentation only (set in n8n Schedule Trigger node)

---

## Config File Structure

**Complete Template:**
```json
{
  "config_id": "your_use_case",
  "config_name": "Your Use Case Name",
  "ai_role": "geopolitical news analyst specializing in [YOUR REGION]",
  "alert_threshold": 6,
  "telegram_chat_id": "YOUR_CHAT_ID",
  "retention_days": 7,
  "schedule_interval": "30min",
  "primary_keywords": [
    "keyword1",
    "keyword2",
    "keyword3"
  ],
  "secondary_keywords": [
    "military",
    "conflict",
    "trade deal",
    "sanction"
  ],
  "scoring_criteria": [
    {
      "score_min": 9,
      "score_max": 10,
      "category": "Category Name",
      "description": "What events fall in this range"
    },
    {
      "score_min": 8,
      "score_max": 9,
      "category": "Category Name",
      "description": "What events fall in this range"
    },
    {
      "score_min": 7,
      "score_max": 8,
      "category": "Category Name",
      "description": "What events fall in this range"
    },
    {
      "score_min": 6,
      "score_max": 7,
      "category": "Category Name",
      "description": "What events fall in this range"
    },
    {
      "score_min": 5,
      "score_max": 6,
      "category": "Category Name",
      "description": "What events fall in this range"
    }
  ]
}
```

---

## Customizing Filter Conditions

### Current Logic: PRIMARY AND SECONDARY

**Formula:**
```
hasPrimary AND hasSecondary = Article passes filter
```

**Example:**
- Article mentions "India" (primary) ✅
- Article mentions "military strike" (secondary) ✅
- **Result:** Article passes filter

---

### Advanced Filtering Options

#### Option 1: Require Multiple Primary Keywords (Tighter Focus)

**Use Case:** Monitor only articles about India-China relations specifically

**Modification (in Dynamic Filter node):**
```javascript
// Require BOTH "india" AND "china" in primary keywords
const hasIndia = text.includes("india");
const hasChina = text.includes("china");

if (hasIndia && hasChina && hasSecondary) {
  // Article passes
}
```

---

#### Option 2: Exclude Keywords (Noise Reduction)

**Use Case:** Exclude sports, entertainment, unrelated topics

**Add to config:**
```json
"exclude_keywords": [
  "cricket",
  "bollywood",
  "film",
  "movie",
  "election poll",
  "weather"
]
```

**Modification (in Dynamic Filter node):**
```javascript
const hasExcluded = excludeKeywords.some(kw => text.includes(kw.toLowerCase()));

if (hasPrimary && hasSecondary && !hasExcluded) {
  // Article passes
}
```

---

#### Option 3: Require Specific Secondary Combos

**Use Case:** Only alert for "military + border" events, not general military news

**Modification:**
```javascript
const hasMilitary = text.includes("military");
const hasBorder = text.includes("border");

if (hasPrimary && hasMilitary && hasBorder) {
  // Article passes
}
```

---

## Customizing Scoring Mechanism

### Adjusting Score Ranges

**Scenario:** You want more granular scoring (1-10 instead of 5-10)

**Solution:** Add more criteria ranges:
```json
"scoring_criteria": [
  {
    "score_min": 9,
    "score_max": 10,
    "category": "Critical",
    "description": "..."
  },
  {
    "score_min": 7,
    "score_max": 9,
    "category": "High",
    "description": "..."
  },
  {
    "score_min": 5,
    "score_max": 7,
    "category": "Medium",
    "description": "..."
  },
  {
    "score_min": 3,
    "score_max": 5,
    "category": "Low",
    "description": "..."
  },
  {
    "score_min": 1,
    "score_max": 3,
    "category": "Informational",
    "description": "..."
  }
]
```

---

### Context-Specific Scoring

**Scenario:** Different events have different urgency for your use case

**Example: Investment Monitoring**

Instead of geopolitical urgency, score based on market impact:

```json
"scoring_criteria": [
  {
    "score_min": 9,
    "score_max": 10,
    "category": "Market-Moving Event",
    "description": "Sanctions, trade wars, major policy changes affecting stock markets"
  },
  {
    "score_min": 7,
    "score_max": 9,
    "category": "Sector Impact",
    "description": "Industry-specific developments, defense contracts, tech restrictions"
  },
  {
    "score_min": 5,
    "score_max": 7,
    "category": "Background News",
    "description": "Political developments with delayed economic impact"
  }
]
```

**AI Role:**
```json
"ai_role": "financial analyst specializing in geopolitical risk assessment for emerging markets"
```

---

## Selecting RSS Feeds

### General Guidelines

1. **Geographic Coverage:** Choose feeds covering your target region
2. **Multiple Perspectives:** Mix Western, regional, and local sources
3. **Credibility:** Use established news organizations
4. **RSS Availability:** Ensure feeds are publicly accessible
5. **Update Frequency:** Feeds should update every 30-60 minutes

---

### RSS Feed Finder

**International News (Multi-Region):**
- New York Times World: `https://rss.nytimes.com/services/xml/rss/nyt/World.xml`
- BBC World: `http://feeds.bbci.co.uk/news/world/rss.xml`
- Al Jazeera: `https://www.aljazeera.com/xml/rss/all.xml`
- Reuters World: `http://feeds.reuters.com/Reuters/worldNews`

**Asia-Pacific:**
- South China Morning Post: `https://www.scmp.com/rss/3/feed`
- Nikkei Asia: `https://asia.nikkei.com/rss/feed/nar`
- Straits Times Asia: `https://www.straitstimes.com/news/asia/rss.xml`

**Middle East:**
- Al Jazeera Middle East: `https://www.aljazeera.com/xml/rss/middle-east.xml`
- Times of Israel: `https://www.timesofisrael.com/feed/`
- Middle East Eye: `https://www.middleeasteye.net/rss`

**Europe:**
- BBC Europe: `http://feeds.bbci.co.uk/news/world/europe/rss.xml`
- Politico Europe: `https://www.politico.eu/rss`
- France 24: `https://www.france24.com/en/rss`

**Africa:**
- BBC Africa: `http://feeds.bbci.co.uk/news/world/africa/rss.xml`
- AllAfrica: `https://allafrica.com/tools/headlines/rdf/latest/headlines.rdf`

**Regional/Local (India Example):**
- Times of India: `https://timesofindia.indiatimes.com/rssfeedstopstories.cms`
- NDTV: `http://feeds.feedburner.com/NDTV-LatestNews`
- Hindustan Times: `https://www.hindustantimes.com/feeds/rss/rssfeed.xml`

---

### Testing RSS Feeds

**Before adding to workflow:**
1. Open feed URL in browser
2. Verify XML/RSS format
3. Check update frequency (recent `pubDate` values)
4. Ensure feed is not paywalled

---

## Alert Delivery Customization

### Current: Telegram Only

**Default Setup:**
- Telegram Bot API
- Single consolidated message per execution
- HTML formatting with emojis

---

### Extension: Add Slack Alerts

**Steps:**
1. Create Slack App and get Webhook URL
2. Add Slack node after "Aggregate Alerts"
3. Use `config.slack_webhook_url` field

**Config Addition:**
```json
{
  "telegram_chat_id": "7264285025",
  "slack_webhook_url": "https://hooks.slack.com/services/YOUR/WEBHOOK/URL",
  "alert_channels": ["telegram", "slack"]
}
```

**Workflow Modification:**
Add Switch node after Aggregate Alerts:
- If `alert_channels` includes "telegram" → Send Telegram
- If `alert_channels` includes "slack" → Send Slack

---

### Extension: Add Email Alerts

**Steps:**
1. Add SMTP credentials to n8n
2. Add Email node after "Aggregate Alerts"
3. Use `config.email_recipients` field

**Config Addition:**
```json
{
  "email_recipients": ["analyst1@company.com", "analyst2@company.com"],
  "email_subject": "Breaking Geopolitical Alert - {config_name}"
}
```

---

### Extension: Add WhatsApp (via Twilio)

**Steps:**
1. Set up Twilio WhatsApp sandbox
2. Add Twilio node after "Aggregate Alerts"
3. Use `config.whatsapp_number` field

**Config Addition:**
```json
{
  "whatsapp_number": "+1234567890"
}
```

---

### Severity-Based Routing

**Use Case:** Send critical alerts (score 9-10) via SMS, others via Telegram

**Implementation:**
1. Add IF node after "Re-attach Config"
2. Condition: `score >= 9`
3. True path → SMS node (Twilio)
4. False path → Telegram node

---

## Real-World Examples

### Example 1: Corporate Security Team

**Goal:** Monitor geopolitical risks affecting supply chain

**Region:** China + Taiwan + South China Sea

**Config:**
```json
{
  "config_id": "supply_chain_risk",
  "config_name": "Supply Chain Geopolitical Risk",
  "ai_role": "supply chain risk analyst specializing in Asia-Pacific geopolitics",
  "alert_threshold": 7,
  "telegram_chat_id": "security_team_chat",
  "primary_keywords": [
    "china", "taiwan", "south china sea", "strait", "semiconductor"
  ],
  "secondary_keywords": [
    "sanctions", "export control", "trade war", "military exercise",
    "blockade", "tensions", "tariff", "chip"
  ]
}
```

**RSS Feeds:**
- SCMP, Nikkei Asia, Bloomberg Asia, Reuters Asia

---

### Example 2: Investment Research Firm

**Goal:** Track geopolitical events affecting emerging market investments

**Region:** India + Pakistan + Bangladesh

**Config:**
```json
{
  "config_id": "south_asia_investment",
  "config_name": "South Asia Investment Risk",
  "ai_role": "investment analyst specializing in South Asian geopolitical risk",
  "alert_threshold": 6,
  "email_recipients": ["research@firm.com"],
  "primary_keywords": [
    "india", "pakistan", "bangladesh", "sri lanka", "nepal"
  ],
  "secondary_keywords": [
    "sanctions", "investment", "policy", "border", "trade",
    "currency", "default", "imf", "election"
  ],
  "scoring_criteria": [
    {
      "score_min": 9,
      "score_max": 10,
      "category": "Market-Moving",
      "description": "Events likely to cause immediate market impact"
    },
    ...
  ]
}
```

---

### Example 3: News Organization

**Goal:** Monitor breaking news for editorial coverage

**Region:** Global conflicts (multi-region)

**Config:**
```json
{
  "config_id": "newsroom_alerts",
  "config_name": "Newsroom Breaking Alerts",
  "ai_role": "news editor assessing breaking news urgency",
  "alert_threshold": 8,
  "slack_webhook_url": "...",
  "primary_keywords": [
    "conflict", "war", "crisis", "urgent", "breaking"
  ],
  "secondary_keywords": [
    "airstrike", "missile", "casualties", "military", "ceasefire",
    "sanctions", "nuclear", "coup"
  ]
}
```

**Delivery:** Slack (immediate) + Email digest (daily)

---

## Testing Your Custom Config

### Validation Checklist

- [ ] Config JSON is valid (use JSONLint.com)
- [ ] Primary keywords are lowercase
- [ ] Secondary keywords cover key event types
- [ ] Scoring criteria has 5 ranges (no gaps)
- [ ] Alert threshold is reasonable (6-8 recommended)
- [ ] Telegram chat ID is correct
- [ ] RSS feeds are region-appropriate
- [ ] Config uploaded to Google Drive and shared publicly
- [ ] File ID extracted correctly

---

### Test Procedure

1. **Upload config to Google Drive**
2. **Update workflow HTTP Request node URL**
3. **Update 6 RSS Feed node URLs**
4. **Clear `analyzed_articles` Data Table** (for fresh test)
5. **Run workflow manually (Test Workflow)**
6. **Verify:**
   - Config loaded correctly
   - Articles filtered (3-7 articles pass)
   - AI scores match expectations
   - Telegram alert received (if score >= threshold)

---

## Need Help?

**Questions or custom config assistance:**
- GitHub Issues: [Create an issue](https://github.com/devdutta/n8n-geopolitics-breaking-news-alert/issues)
- Email: devjothi@gmail.com

**Share your config:**
If you create a useful regional config, consider submitting a pull request to help others!

---

**Happy monitoring! 🌍**
