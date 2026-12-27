# TrackBee Skills for Claude and Codex

Use your TrackBee data to compare advertising spend with Shopify sales, see where shoppers drop out, and check whether your ads are reaching new people. The plugin includes 19 skills. Five can turn the results into interactive reports.

## Installation

Claude and Codex load the same 19 skills from [skills](./skills/). Each client has its own marketplace entry. The TrackBee Insights connection is configured separately.

**Already using Claude?** The repository moved to [trackbee-skills](https://github.com/EC-Solutions-Software/trackbee-skills). Existing Claude installs keep the same plugin and marketplace names. No reinstall is needed.

For a new Claude Code installation, run these commands in Claude Code.

```text
/plugin marketplace add EC-Solutions-Software/trackbee-skills
/plugin install trackbee-claude-plugin@trackbee-claude-plugin
```

For Codex, run these commands in a terminal.

```sh
codex plugin marketplace add EC-Solutions-Software/trackbee-skills
codex plugin add trackbee-skills@trackbee
```

## Requirements

Answers to questions work in any client with the TrackBee Insights connection. The five reports are HTML pages, built with a shell and file tools: Claude Code, Claude Cowork, Claude Desktop with file tools, or Codex. Without them, as in a claude.ai chat without file tools, you get the figures in chat.

## Connect your store

1. Connect [TrackBee Insights](https://docs.trackbee.ai/docs/insights-mcp) in your client. Sign in on TrackBee's authorization page and approve the connection there. The plugin never needs your sign-in details in chat.
2. Ask "Which stores can I access?" and choose your store.
3. Ask a question, or start with `/discover-insights`. For example, "How much revenue did my ad platforms claim last month compared with Shopify, and where did those claims overlap?"

Your TrackBee permissions, plan and connected accounts determine which figures are available. Klaviyo campaign reviews also require a Klaviyo connection.

## Reports

| Command | What it shows |
| --- | --- |
| `/daily-store-pulse` | Yesterday against the same weekday last week, TrackBee's anomaly check, this month against the same days last month, the last 14 days and yesterday's top campaigns |
| `/analyze-ad-performance` | ROAS and CPA for the top Meta, Google Ads, TikTok and Pinterest campaigns by spend, each connected platform's own campaign figures, plus revenue and ad spend for the last 7 days against the 7 days before |
| `/attribution` | Shopify orders against what each platform attributes, orders and revenue by channel, the top conversion paths and the conversion funnel over the last 28 days |
| `/creatives-report` | The top ads of the last 7 days by spend, ad text for one top-spend Meta and TikTok campaign, Google Performance Max asset groups, and campaign results for Google Ads, Snapchat and Microsoft Advertising. Pinterest returns no ad text, and the page shows no images |
| `/growth-report` | This week against last week: revenue, orders, customer mix, marketing efficiency, channel profit and the funnel |

Each report covers one store. Ask for another store to get its page.

## Other skills

- **Start and troubleshoot** with `/discover-insights`, `/check-tracking-setup` and `/get-help-faq`.
- **Investigate ad performance** with `/performance`, `/find-undervalued-ads`, `/scale-ads-profitably` and `/diagnose-audience-health`.
- **Review creative** with `/audit-creatives` and `/audit-klaviyo-campaign-creatives`.
- **Explore sales and tracking** with `/store-funnel`, `/overtracking` and `/discuss-artifact`.
- **Save store goals or submit feedback** with `/tailor-insights` and `/product-feedback`.

## How the report pages work

A report page shows TrackBee's answers as they are, in TrackBee's style.

1. **Get the data.** Your client requests the store's figures through the authorized TrackBee Insights connection.
2. **Build the page.** The assistant puts those answers, unchanged, into `reporting/template.html` together with the report's `sections.json`. The page formats them and shows the change between two periods as a percentage (percentage points for rates), and no change when the periods differ in length or TrackBee marks one as incomplete or not compared. A figure TrackBee did not return is shown as such, with TrackBee's reason when it gives one. Campaign, ad and conversion path tables are top lists of what TrackBee returns first, not every row.
3. **View it.** The page is one file that loads nothing from the network. Select a column header to sort a table, and switch between light and dark.

The page holds your store's data, so keep it private.

## Refreshes and optional actions

Reports run once. Saving a Live Artifact or scheduling a refresh requires approval and client support. A refresh retrieves current data for the approved stores and updates the report. The plugin does not change campaigns or ad budgets.

TrackBee records operational usage. Saving goals changes shared store settings. Feedback is sent only on request. A Klaviyo visual review shares selected public image URLs with TrackBee after confirmation.

[Privacy policy](https://www.trackbee.io/privacy-policy) · [Setup and support](https://docs.trackbee.ai/docs/insights-mcp#support)

Proprietary software. See [LICENSE](./LICENSE).
