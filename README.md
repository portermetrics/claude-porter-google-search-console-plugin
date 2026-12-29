# Google Search Console by Porter Metrics

See your site the way Google Search sees it. Claude compares pages and queries, explains lost clicks and points to the pages one step away from the first page.

## What you can ask

- "Which pages lost clicks this month, and why?"
- "Which queries are in positions 5 to 20 with many impressions?"
- "Is this URL indexed?"
- "Compare mobile and desktop CTR."
- "Give me an SEO report for my client."
- "Connect my Search Console site."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `find-drop`, `query-opportunities` and `page-check`.
- **Skills:** search console reporting, search console audit and search console page check, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `page-performance-analyzer`, `seo-internal-links`, `seo-page-prioritization`, `serp-analysis`, `google-serp-scraper`, `seo-brief-writer`, `seo-topic-research`.
- **Agents:** an analyst. It does not change anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Search Console API with the access you grant when you sign in. Through it, Claude can:

- **Read** sites, search performance and the index status of a page.
- **Delete** a sitemap from Search Console, when you ask. Deleting cannot be undone.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-google-search-console --marketplace portermetrics/claude-porter-google-search-console-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the Search Console site you want to use.

Support: support@portermetrics.com
