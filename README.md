# Geopolitics Breaking News Alert System

**AI-powered geopolitical monitoring for any region - track military actions, diplomatic developments, and conflicts with real-time Telegram alerts**

Monitor India, China, Middle East, Russia-Ukraine, or any geopolitical region with this flexible n8n workflow that combines RSS aggregation, intelligent filtering, and AI-powered urgency scoring.

---

## 🎯 What Problem Does This Solve?

**Traditional news monitoring is overwhelming:**
- 200+ articles per hour from multiple news sources
- 95% irrelevant to your region of interest
- No urgency prioritization - everything looks equally important
- Manual filtering wastes hours each day
- Critical breaking news gets buried in noise

**This workflow solves it:**
- ✅ Filters 200+ articles down to 3-5 relevant ones automatically
- ✅ AI scores urgency (1-10) so you see what matters most
- ✅ Single consolidated Telegram alert with all breaking news
- ✅ Switch regions by changing one config file
- ✅ Duplicate detection prevents alert fatigue

---

## 📖 How It Works

```
1. Schedule Trigger (every 30 min) → Fetches articles from 6 RSS feeds
2. Config Loader → Loads region-specific keywords and scoring rules
3. Smart Filter → Keeps only articles matching primary AND secondary keywords
4. Duplicate Check → Skips already-analyzed articles (saves AI costs)
5. AI Analyzer → GPT-4o-mini scores geopolitical urgency (1-10)
6. Alert Decision → If score >= threshold, send to Telegram
7. Consolidated Message → All breaking news in single alert block
```

**Example Output:**
```
🚨 Breaking Geopolitical Alert (India)

🔴 SCORE 9/10 - Military Action
India-Pakistan border skirmish reported in Kashmir sector

🟠 SCORE 7/10 - Trade/Economic
India announces new tariffs on Chinese electronics imports

🟡 SCORE 6/10 - Defense Agreements
India-US sign $2B defense equipment deal
```

---

## ✨ Key Features

- 🌍 **Multi-Region Support** - Monitor India, China, Middle East, Russia-Ukraine, or any region
- 🤖 **AI-Powered Scoring** - GPT-4o-mini analyzes geopolitical urgency (1-10 scale)
- 🎯 **Smart Filtering** - Primary + secondary keyword logic reduces noise by 95%
- 📰 **Multi-Source RSS** - Aggregates from 6 international news sources (NYT, BBC, Al Jazeera, etc.)
- 🔄 **Duplicate Detection** - Persistent storage prevents re-analysis and API waste
- 📊 **Consolidated Alerts** - Single Telegram message with all breaking news
- ⏰ **Real-Time Monitoring** - 30-minute intervals (configurable)
- 💾 **Config-Driven** - Switch regions by changing Google Drive JSON file
- 💰 **Cost Efficient** - ~$0.10/day in OpenAI costs (GPT-4o-mini)
- 🔒 **Production Ready** - Tested end-to-end with India and China configs

---

## 🚀 Quick Start

### Prerequisites
- n8n (self-hosted or cloud) with Data Tables feature
- OpenAI API key (GPT-4o-mini)
- Telegram Bot token
- Google Drive account (for config storage)

### Setup Steps

1. **Create n8n Data Table** (`analyzed_articles` for duplicate tracking)
2. **Upload config to Google Drive** (choose region, share publicly, get file ID)
3. **Import workflow** into n8n (22 nodes)
4. **Configure nodes** (Google Drive URL, RSS feeds, Data Table links)
5. **Add credentials** (OpenAI, Telegram)
6. **Set schedule** (15min-daily based on your monitoring needs)
7. **Test & activate** workflow

**Time:** 45-60 minutes | **Cost:** ~$3-5/month

**📖 Complete setup guide:** [SETUP_GUIDE.md](./SETUP_GUIDE.md) - Detailed instructions with Data Table setup, troubleshooting, and examples

---

## 🌍 Supported Regions

### Included Configs

| Region | Config File | Primary Keywords | Use Case |
|--------|-------------|------------------|----------|
| **India** | `india_geopolitics_config.json` | india, indian, modi, delhi | India-Pakistan tensions, LAC conflicts, QUAD developments |
| **China** | `china_regional_config.json` | china, chinese, beijing, taiwan | Taiwan Strait, South China Sea, Belt & Road |
| **Middle East** | `middle_east_conflict_config.json` | israel, palestine, iran, gaza | Israel-Palestine conflict, Iran tensions |
| **Russia-Ukraine** | `russia_ukraine_config.json` | russia, ukraine, putin, zelensky | Front line updates, NATO developments |

### Add Your Own Region

See [USE_CASES.md](./USE_CASES.md) for instructions on creating custom regional configs.

---

## 📊 Performance & Cost

**Typical Usage (India config, 30min interval):**
- **Articles Processed:** ~200 per execution
- **Filtered Articles:** ~5-7 per execution (95% reduction)
- **AI Analyzed:** ~3-5 articles (after duplicates)
- **Alerts Sent:** ~1-3 per execution (score >= 6)
- **OpenAI Cost:** ~$0.10 per day (GPT-4o-mini)
- **Execution Time:** ~30-60 seconds per run

---

## 🎨 Enhancement Ideas

**Extend Alert Delivery:**
- **Slack Integration** - Send alerts to Slack channels for team collaboration
- **WhatsApp Business API** - Deliver breaking news via WhatsApp messages
- **Email Notifications** - Send digest emails with daily/weekly summaries
- **Discord Webhooks** - Post alerts to Discord servers
- **Microsoft Teams** - Integrate with Teams channels
- **SMS Alerts** - Critical alerts via Twilio/AWS SNS for mobile delivery
- **Push Notifications** - Browser/mobile push notifications via OneSignal

**Other Enhancements:**
- **Multi-Channel Config** - Define alert destinations per region in config file
- **Severity-Based Routing** - Send critical alerts (score 9-10) to SMS, others to Telegram
- **Alert Digest Mode** - Option for single daily summary instead of real-time alerts
- **Custom Scoring Models** - Switch between GPT-4o-mini, GPT-4o, Claude per config
- **Webhook Integration** - Trigger other workflows or external systems on breaking news
- **Dashboard Integration** - Connect to Grafana/Metabase for visual monitoring

---

## 📁 Repository Structure

```
geopolitics-breaking-news-alert/
├── README.md                                    # This file
├── WORKFLOW_SUBMISSION.md                       # Full documentation for n8n Creators Hub
├── USE_CASES.md                                 # How to customize for other use cases
├── ARCHITECTURE.md                              # Technical architecture and data flow
├── Geopolitics_Breaking_News_Alert.json         # Clean workflow JSON (ready to import)
├── workflow-screenshot.png                      # Workflow screenshot with sticky note
└── configs/
    ├── india_geopolitics_config.json            # India monitoring (ready to use)
    ├── china_regional_config.json               # China/Taiwan monitoring (template)
    ├── middle_east_conflict_config.json         # Middle East monitoring (template)
    └── russia_ukraine_config.json               # Russia-Ukraine war (template)
```

---

## 🛠️ Technical Stack

- **Workflow Platform:** n8n
- **AI Model:** OpenAI GPT-4o-mini
- **Storage:** n8n Data Tables (for duplicate tracking)
- **Config Storage:** Google Drive (publicly shared JSON)
- **Alerts:** Telegram Bot API (extensible to Slack, WhatsApp, Email, etc.)
- **RSS Sources:** NYT, TOI, Al Jazeera, BBC, SCMP, NDTV (configurable)

---

## 📚 Documentation

- **[SETUP_GUIDE.md](./SETUP_GUIDE.md)** - Complete step-by-step setup with Data Table creation, troubleshooting
- **[WORKFLOW_SUBMISSION.md](./WORKFLOW_SUBMISSION.md)** - Overview, features, requirements for n8n Creators Hub
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Technical architecture, data flow, node breakdown
- **[USE_CASES.md](./USE_CASES.md)** - How to customize for different regions and use cases

---

## 🤝 Contributing

Want to add a new regional config? Contributions welcome!

1. Create a new config JSON following the template
2. Test with appropriate RSS feeds
3. Submit pull request with:
   - Config file in `/configs` folder
   - Brief description of use case
   - Recommended RSS feeds

---

## 📧 Support

For questions, issues, or feature requests:
- **GitHub Issues:** [Create an issue](https://github.com/devdutta/n8n-geopolitics-breaking-news-alert/issues)
- **n8n Community:** [@devdutta](https://community.n8n.io/u/devdutta)
- **Email:** devjothi@gmail.com

---

## 📄 License

MIT License - Free to use, modify, and distribute

---

## 🎉 Acknowledgments

- Built with [n8n](https://n8n.io) - workflow automation platform
- Powered by [OpenAI GPT-4o-mini](https://openai.com) - AI scoring engine
- Inspired by the need for signal over noise in geopolitical monitoring

---

**⭐ If you find this workflow useful, please star the repository and share your feedback!**

---

**Status:** Production Ready ✅
**Last Updated:** 27 October 2025
**Version:** 1.0
