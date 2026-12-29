# Meta Ads by Porter Metrics

Know which Meta ads earn their budget on Facebook and on Instagram. Ask Claude to compare campaigns, placements and audiences, catch creatives that are wearing out, and turn a brief into a paused campaign you approve.

## What you can ask

- "Does Facebook or Instagram give me cheaper purchases?"
- "Which placements and ages waste budget in my Meta ads?"
- "Are my Reels ads worn out?"
- "Plan a lead campaign for Bogotá, 20 dollars a day."
- "Raise the budget of my best campaign to 50 dollars."
- "Meta says error 2490392. What do I change?"
- "Connect my Meta ad account."
- "Send last month's spend by campaign to my Google Sheet every Monday."
- "Create a dashboard I can share with my client."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `creative-fatigue`, `new-campaign`, `fix-error`, `report` and `export`.
- **Skills:** reporting, account audit, campaign building, editing, audiences, special ad categories, error fixing, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `ad-creative-test-plan`, `meta-ad-library-scraper`, `meta-ads-dashboard`, `meta-ads-utm-builder`, `meta-ads-video-script-writer`.
- **Agents:** an analyst, a campaign planner and a change reviewer. The analyst changes something only after you approve that exact change; the others never do.

## What it can do in your account

The plugin connects to Porter's server, which uses Meta's official Marketing API with the access you grant when you sign in with Facebook. Through it, Claude can:

- **Read** accounts, campaigns, ads, audiences, lead forms, leads and performance.
- **Create** campaigns, ad sets, ads, audiences, lead forms, automated rules and tests. New campaigns are created paused.
- **Change** budgets, targeting, names and status, including activating ads, which **spends money**.
- **Delete** campaigns, ad sets, ads, audiences, images, videos and rules. Deleting cannot be undone.
- **Send** to Meta the images, videos and customer lists you ask to upload.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before launching ads or deleting anything. You can keep approval on for every change in your connector settings.

## Data

Your questions about ads go to Porter's server, and Porter queries Meta to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-meta-ads --marketplace portermetrics/claude-porter-meta-ads-plugin
```

Sign in to Porter, or create your account there, and ask "connect my Meta ad account". You need access to the ad account in Meta.

Support: support@portermetrics.com
