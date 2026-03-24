# Daily AI News Digest Workflow — n8n Template

## What it does
Every morning, automatically fetches top tech & AI news from RSS feeds, uses AI to summarize the 5 most important stories, and delivers a polished digest to Telegram — with zero human effort after setup.

## Use case
- Stay informed without spending time reading multiple sources
- Share a daily digest with your audience (newsletter prep)
- Create content ideas by scanning what's trending

## Workflow steps
1. **Trigger**: Daily at 8am (cron)
2. **Fetch**: Reads TechCrunch RSS + AI/venture capital feeds
3. **AI Summarize**: GPT-4o-mini picks top 5 stories, writes punchy summaries
4. **Deliver**: Sends formatted markdown digest to Telegram

## Required credentials
- n8n (free cloud or self-hosted)
- OpenAI API key (for GPT-4o-mini summarization — ~$0.01/day)
- Telegram Bot Token (create via @BotFather)
- RSS feed URLs (included, free)

## Estimated setup time
20–30 minutes to first digest.

## Revenue potential
- Use as a **lead magnet** for a newsletter (people sign up for daily digest)
- Flip into a **paid newsletter** at $5–10/month after building audience
- **Affiliate** AI tools, courses, and SaaS within the digest content
