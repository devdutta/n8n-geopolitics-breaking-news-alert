# Complete Setup Guide

**Geopolitics Breaking News Alert System - Detailed Configuration Instructions**

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Create n8n Data Table](#step-1-create-n8n-data-table)
3. [Step 2: Upload Config to Google Drive](#step-2-upload-config-to-google-drive)
4. [Step 3: Import Workflow](#step-3-import-workflow)
5. [Step 4: Configure Workflow Nodes](#step-4-configure-workflow-nodes)
6. [Step 5: Add Credentials](#step-5-add-credentials)
7. [Step 6: Set Schedule Trigger](#step-6-set-schedule-trigger)
8. [Step 7: Test Workflow](#step-7-test-workflow)
9. [Step 8: Activate Workflow](#step-8-activate-workflow)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, ensure you have:

- **n8n instance** (self-hosted or cloud) with version 1.0+
- **n8n Data Tables** feature enabled
- **OpenAI API key** (for GPT-4o-mini)
- **Telegram Bot** token and chat ID
- **Google Drive** account (free)

**Estimated Setup Time:** 45-60 minutes

---

## Step 1: Create n8n Data Table

The workflow uses one Data Table to track analyzed articles and prevent duplicate alerts.

### 1.1 Create the Data Table

1. **Open n8n UI**
2. **Navigate to:** Data → Data Tables
3. **Click:** "Create Data Table" (or "+" button)
4. **Table Name:** `analyzed_articles`

### 1.2 Add Columns

Add the following columns to the `analyzed_articles` table:

| Column Name | Type | Required | Description |
|-------------|------|----------|-------------|
| `article_link` | TEXT | Yes | Full URL of the analyzed article |
| `analyzed_at` | DATETIME | Yes | Timestamp when article was analyzed |

**Column Details:**

**Column 1: article_link**
- Type: TEXT
- Required: Yes
- Purpose: Stores the unique article URL to check for duplicates

**Column 2: analyzed_at**
- Type: DATETIME
- Required: Yes
- Default: NOW() (current timestamp)
- Purpose: Tracks when article was analyzed (used for 7-day cleanup)

### 1.3 Verify Data Table Creation

After creating the table:
- ✅ Table name is exactly `analyzed_articles` (case-sensitive)
- ✅ Two columns exist: `article_link` (TEXT) and `analyzed_at` (DATETIME)
- ✅ Table is empty (no rows needed for initial setup)

**Note:** The workflow will automatically populate this table as it analyzes articles.

---

## Step 2: Upload Config to Google Drive

The workflow loads regional configurations (keywords, scoring rules, alert settings) from a Google Drive JSON file.

### 2.1 Choose Your Regional Config

Select one of the pre-built configs from the `/configs` folder:

- **`india_geopolitics_config.json`** - India monitoring (ready to use)
- **`china_regional_config.json`** - China/Taiwan monitoring
- **`middle_east_conflict_config.json`** - Israel-Palestine-Iran monitoring
- **`russia_ukraine_config.json`** - Russia-Ukraine war monitoring

**For first setup, we recommend starting with `india_geopolitics_config.json`**

### 2.2 Upload to Google Drive

1. **Open Google Drive** (drive.google.com)
2. **Create a folder** (optional): "n8n-configs"
3. **Upload the config file:**
   - Click "New" → "File Upload"
   - Select `india_geopolitics_config.json`
4. **Wait for upload to complete**

### 2.3 Share the File Publicly

1. **Right-click the uploaded file** → "Share"
2. **Click "Change to anyone with the link"**
3. **Set permission to:** Viewer
4. **Click "Done"**

### 2.4 Extract File ID

1. **Right-click the file** → "Get link"
2. **Copy the share URL** - it looks like:
   ```
   https://drive.google.com/file/d/15tO_RUnFTDkANVocx0es7k9PZ-VxFLgc/view?usp=sharing
   ```
3. **Extract the File ID** (the part between `/d/` and `/view`):
   ```
   15tO_RUnFTDkANVocx0es7k9PZ-VxFLgc
   ```
4. **Save this File ID** - you'll need it in Step 4

### 2.5 Construct the Direct Download URL

Use this format:
```
https://drive.usercontent.google.com/download?id=YOUR_FILE_ID&export=download
```

**Example:**
```
https://drive.usercontent.google.com/download?id=15tO_RUnFTDkANVocx0es7k9PZ-VxFLgc&export=download
```

**⚠️ Important:** Use `drive.usercontent.google.com`, NOT `drive.google.com` (the latter returns HTML, not JSON)

---

## Step 3: Import Workflow

### 3.1 Download Workflow JSON

Download `Geopolitics_Breaking_News_Alert.json` from the GitHub repository.

### 3.2 Import into n8n

1. **Open n8n UI**
2. **Click:** Workflows → "Import from File"
3. **Select:** `Geopolitics_Breaking_News_Alert.json`
4. **Click:** "Import"

### 3.3 Verify Import

After import, you should see:
- ✅ 22 nodes on the canvas
- ✅ Yellow sticky note on the left (workflow documentation)
- ✅ Schedule Trigger at the top
- ✅ Connections between nodes

**If you see errors:** Some nodes may show warnings because credentials are not yet configured. This is expected - we'll fix it in Step 5.

---

## Step 4: Configure Workflow Nodes

### 4.1 Update Google Drive Config URL

1. **Locate node:** "Load Config from Google Drive" (HTTP Request node)
2. **Double-click to open**
3. **Update URL field** with your Google Drive URL from Step 2.5:
   ```
   https://drive.usercontent.google.com/download?id=YOUR_FILE_ID&export=download
   ```
4. **Click "Test step"** to verify:
   - ✅ Returns JSON (not HTML)
   - ✅ Contains `config_id`, `primary_keywords`, `secondary_keywords`, etc.
5. **Click "Save"**

### 4.2 Update RSS Feed Nodes (6 nodes)

The workflow includes 6 RSS Feed nodes. Update them based on your chosen region.

**For India Geopolitics Config (default):**

| Node Name | Feed URL |
|-----------|----------|
| **NYT RSS Feed** | `https://rss.nytimes.com/services/xml/rss/nyt/World.xml` |
| **TOI RSS Feed** | `https://timesofindia.indiatimes.com/rssfeedstopstories.cms` |
| **Al Jazeera RSS Feed** | `https://www.aljazeera.com/xml/rss/all.xml` |
| **BBC RSS Feed** | `http://feeds.bbci.co.uk/news/world/rss.xml` |
| **SCMP RSS Feed** | `https://www.scmp.com/rss/3/feed` |
| **NDTV RSS Feed** | `http://feeds.feedburner.com/NDTV-LatestNews` |

**Steps for each RSS node:**
1. Double-click the node
2. Update the **URL** field
3. Click "Save"

**For other regions:** See the config file's recommended RSS feeds or refer to [USE_CASES.md](./USE_CASES.md#selecting-rss-feeds)

### 4.3 Link Data Table Nodes

**Three nodes need to be linked to your Data Table:**

**Node 1: "Check for Duplicates"**
1. Double-click node
2. **Data Table** dropdown → Select `analyzed_articles`
3. Verify **Operation** is set to "Row Does Not Exist"
4. Click "Save"

**Node 2: "Record Analyzed Article"**
1. Double-click node
2. **Data Table** dropdown → Select `analyzed_articles`
3. Verify **Operation** is set to "Insert"
4. Click "Save"

**Node 3: "Cleanup Old Records"**
1. Double-click node
2. **Data Table** dropdown → Select `analyzed_articles`
3. Verify **Operation** is set to "Delete"
4. Click "Save"

---

## Step 5: Add Credentials

### 5.1 Add OpenAI Credential

1. **Locate node:** "OpenAI Chat Model"
2. **Double-click to open**
3. **Credential dropdown** → Click "Create New Credential"
4. **Enter your OpenAI API Key**
   - Get from: https://platform.openai.com/api-keys
   - Format: `sk-proj-...`
5. **Test the credential** (optional but recommended)
6. **Click "Save"**

### 5.2 Add Telegram Credential

1. **Locate node:** "Send Breaking News Alert" (Telegram node)
2. **Double-click to open**
3. **Credential dropdown** → Click "Create New Credential"
4. **Enter your Telegram Bot Token**
   - Get from: Chat with @BotFather on Telegram
   - Send: `/newbot` and follow instructions
   - Format: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`
5. **Click "Save"**

### 5.3 Verify Chat ID in Config

The Telegram **Chat ID** is configured in your Google Drive config file.

**To get your Telegram Chat ID:**
1. Start a chat with your bot on Telegram
2. Send any message to the bot
3. Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
4. Look for `"chat":{"id":123456789}`
5. Update your config file's `telegram_chat_id` field with this number

---

## Step 6: Set Schedule Trigger

The Schedule Trigger determines how often the workflow runs.

### 6.1 Configure Schedule

1. **Locate node:** "Every 30 Minutes" (Schedule Trigger)
2. **Double-click to open**
3. **Choose your interval based on use case:**

| Use Case | Recommended Interval | Why |
|----------|---------------------|-----|
| Active military conflicts | 15-30 minutes | Real-time monitoring needed |
| Routine geopolitical monitoring | 1-3 hours | Balanced updates |
| Background intelligence gathering | Daily (9 AM) | Digest mode |
| Low-priority regions | Weekly | Minimal noise |

4. **Set the interval:**
   - **Minutes:** Set to 30 (or 15 for more frequent)
   - **Hours:** Set to 1, 2, or 3 for hourly intervals
   - **Custom Cron:** Use for specific times (e.g., `0 9 * * *` for 9 AM daily)
5. **Click "Save"**

**Note:** The `schedule_interval` field in the config file is for documentation only. The actual schedule must be set here in the workflow.

---

## Step 7: Test Workflow

Before activating, test the workflow to ensure everything works.

### 7.1 Clear Data Table (Optional - For Fresh Test)

If you want to see articles being analyzed (not blocked by duplicates):

1. **Go to:** Data → Data Tables → `analyzed_articles`
2. **Delete all rows** (if any exist)
3. This ensures fresh articles will be analyzed during testing

### 7.2 Run Test Execution

1. **Click "Test Workflow"** button (top-right)
2. **Monitor execution:**
   - Watch nodes execute one by one
   - Green checkmarks = success
   - Red X = error (click to see details)

### 7.3 Verify Each Stage

**Stage 1: Config Loading**
- ✅ "Load Config from Google Drive" returns JSON
- ✅ Contains `primary_keywords`, `secondary_keywords`, `scoring_criteria`

**Stage 2: RSS Aggregation**
- ✅ 6 RSS Feed nodes return articles (~30-40 articles each)
- ✅ "Merge" node combines all feeds (~200 total articles)

**Stage 3: Filtering**
- ✅ "RSS Cleanup Node" normalizes data
- ✅ "Dynamic Filter" reduces to ~5-7 relevant articles
- ✅ Articles match your keywords (check filtered output)

**Stage 4: Duplicate Check**
- ✅ "Check for Duplicates" passes new articles
- ✅ If all blocked, clear Data Table and re-test

**Stage 5: AI Scoring**
- ✅ "Breaking News Analyzer" scores each article (1-10)
- ✅ Returns: `score`, `category`, `reasoning`, `should_alert`
- ✅ Check OpenAI usage dashboard (should see API calls)

**Stage 6: Alert**
- ✅ If score >= threshold (default 6), alert proceeds
- ✅ "Aggregate Alerts" consolidates messages
- ✅ "Send Breaking News Alert" sends to Telegram

### 7.4 Check Telegram

- ✅ Open Telegram and check your chat with the bot
- ✅ Should see consolidated alert message with breaking news
- ✅ Message format: Score, Category, Title, Link

**Example:**
```
🚨 Breaking Geopolitical Alert (India)

🔴 SCORE 9/10 - Military Action
India-Pakistan border skirmish in Kashmir
https://example.com/article1

🟠 SCORE 7/10 - Trade/Economic
India announces tariffs on Chinese imports
https://example.com/article2
```

### 7.5 Verify Data Table

1. **Go to:** Data → Data Tables → `analyzed_articles`
2. **Check rows:**
   - ✅ New rows added for analyzed articles
   - ✅ `article_link` contains article URLs
   - ✅ `analyzed_at` contains timestamps

---

## Step 8: Activate Workflow

Once testing is successful, activate the workflow.

### 8.1 Activate

1. **Click the toggle** in top-right corner (OFF → ON)
2. **Confirm activation**
3. **Verify status:** Workflow shows "Active" badge

### 8.2 Monitor Initial Executions

1. **Go to:** Workflow → Executions (tab at bottom)
2. **Watch first few scheduled runs:**
   - ✅ Executions complete successfully
   - ✅ No errors in execution logs
   - ✅ Telegram alerts received as expected

### 8.3 Adjust if Needed

**Too many alerts?**
- Increase `alert_threshold` in config file (from 6 to 7 or 8)
- Re-upload config to Google Drive (same file ID)
- Workflow will use new threshold on next execution

**Too few alerts?**
- Lower `alert_threshold` in config file (from 6 to 5)
- Or expand `secondary_keywords` to capture more topics

**No articles passing filter?**
- Check RSS feeds are returning data
- Verify keywords match article content (case-insensitive)
- See [Troubleshooting](#troubleshooting) below

---

## Troubleshooting

### Issue: "Data Table not found" error

**Symptom:** Workflow fails at "Check for Duplicates" node

**Solution:**
1. Verify Data Table name is exactly `analyzed_articles` (case-sensitive)
2. Re-link Data Table in all 3 nodes (Check Duplicates, Record Article, Cleanup)
3. Ensure Data Table is in the same n8n project as workflow

---

### Issue: "Load Config from Google Drive" returns HTML

**Symptom:** Dynamic Filter fails with "Cannot read properties of undefined"

**Solution:**
1. Check URL format: Must use `drive.usercontent.google.com`, NOT `drive.google.com`
2. Correct URL format:
   ```
   https://drive.usercontent.google.com/download?id=FILE_ID&export=download
   ```
3. Verify file is shared publicly (Anyone with the link → Viewer)
4. Test URL in browser - should download JSON, not show Google Drive page

---

### Issue: No articles pass "Dynamic Filter"

**Symptom:** ~200 articles from RSS, but 0 pass filter

**Solution:**
1. Check `primary_keywords` in config file match article language
   - Example: International news uses "India" not "Bharat"
2. Check `secondary_keywords` are not too restrictive
   - Must have at least one match (e.g., "military" OR "trade")
3. Test manually: Read a few article titles from RSS output
   - Do they contain at least one primary AND one secondary keyword?
4. Adjust keywords in config file and re-upload to Google Drive

---

### Issue: All articles blocked by "Check for Duplicates"

**Symptom:** Filter passes articles, but duplicate check blocks all

**Solution:**
- **Expected behavior** if workflow ran recently (articles already analyzed)
- Wait for next RSS feed update (~30-60 minutes) for new articles
- **For testing:** Clear `analyzed_articles` Data Table to force re-analysis
- **For production:** This is normal and saves AI costs (no re-analysis)

---

### Issue: OpenAI API errors (rate limit, quota, auth)

**Symptom:** "Breaking News Analyzer" node fails

**Solution:**
1. **Rate limit error:** Reduce workflow frequency (30min → 1hr)
2. **Quota exceeded:** Check OpenAI billing dashboard, add credits
3. **Auth error:** Verify API key is valid and has GPT-4o-mini access
4. **Model not available:** Ensure you have access to `gpt-4o-mini` model

---

### Issue: Telegram alert not received

**Symptom:** Workflow succeeds, but no Telegram message

**Solution:**
1. Check `should_alert` field in Breaking News Analyzer output
   - If `false`, score was below threshold (expected behavior)
2. Verify `telegram_chat_id` in config file is correct
   - Should be numeric (e.g., `7264285025`)
   - Get from @userinfobot or `/getUpdates` API
3. Check Telegram Bot token is valid (send test message via API)
4. Ensure bot is not blocked by user

---

### Issue: RSS Feed node returns no data

**Symptom:** Specific RSS Feed node returns 0 articles

**Solution:**
1. Test RSS URL in browser - should return XML
2. Check feed is not paywalled or requires authentication
3. Some feeds may be temporarily down - disable node or use alternative
4. Verify URL is correct (no typos)

---

### Issue: Workflow execution very slow (>2 minutes)

**Symptom:** Execution takes longer than expected

**Solution:**
1. Check internet connection speed (fetching 6 RSS feeds)
2. Reduce number of RSS feeds (disable some nodes)
3. OpenAI API may be slow during peak hours (check status.openai.com)
4. Data Table queries are fast - likely RSS or AI causing delay

---

## Next Steps

### Switching to a Different Region

To monitor a different region (e.g., China instead of India):

1. **Upload new config** to Google Drive (e.g., `china_regional_config.json`)
2. **Update HTTP Request node** URL with new file ID
3. **Update 6 RSS Feed node URLs** for region-appropriate sources
4. **Clear `analyzed_articles` Data Table** (optional, for fresh start)
5. **Test workflow** to verify new config works
6. **Activate**

**Time required:** ~15 minutes

### Running Multiple Regions Simultaneously

To monitor multiple regions at once:

1. **Duplicate the workflow** (right-click workflow → Duplicate)
2. **Rename** (e.g., "Geopolitics Alert - China")
3. **Configure for different region** (config file, RSS feeds)
4. **Use different Telegram chat** (update `telegram_chat_id` in config)
5. **Activate both workflows**

**Benefits:**
- Monitor India + China + Middle East in parallel
- Separate alert channels per region
- Independent schedules per region

### Extending to Other Alert Channels

See [USE_CASES.md - Alert Delivery Customization](./USE_CASES.md#alert-delivery-customization) for instructions on:
- Adding Slack alerts
- Adding WhatsApp alerts
- Adding Email notifications
- Severity-based routing (SMS for critical, Telegram for others)

---

## Cost Estimate

**Monthly costs (30-minute intervals):**
- **OpenAI API:** $3-5/month (GPT-4o-mini at ~5 articles per execution)
- **Telegram:** Free
- **Google Drive:** Free
- **n8n hosting:** Varies (free self-hosted, or $20+/month cloud)

**Total:** ~$3-5/month for API costs

---

## Support

If you encounter issues not covered here:
- **GitHub Issues:** [Create an issue](https://github.com/devdutta/n8n-geopolitics-breaking-news-alert/issues)
- **Email:** devjothi@gmail.com
- **n8n Community:** @devdutta

---

**Setup Complete! Your geopolitical monitoring system is now running. 🎉**
