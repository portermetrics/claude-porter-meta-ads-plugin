---
name: meta-ads-campaign-builder
description: Plan and create new Facebook and Instagram ad campaigns - traffic, leads with instant forms, sales with the pixel, awareness, engagement and catalog ads - as paused drafts the user approves. Use when the user wants to create, launch, set up or draft a Facebook, Meta or Instagram campaign, ad set or ad.
---

# Build a Meta campaign

Four steps: account, plan, approval, creation.

1. **Account.** `list_accounts(query="<name>")`.
2. **Plan.** Call `preview_campaign` with the whole campaign as one structure. It writes nothing and looks up cities, interests, the Page, the pixel and forms by itself, so no other lookup is needed.
3. **Approval.** `ok`: write the plan in your reply (account, objective, budget, audience, placements, ad text and warnings, from `summary_for_user`) and ask for one yes. The user does not see tool results, so a reply that only says the plan is ready shows nothing. `needs_user`: ask only what `problems` lists. `blocked`: apply each `fix`, or explain what cannot be built. When the user already approved this exact plan with its budget in the request, show it and continue.
4. **Creation.** Call `create_campaign`. Send the same structure with the `build_id` and `plan_hash` of the plan. Report the ids and that the campaign is PAUSED.

## Structure

```json
{"campaign": {"name": "Traffic - Colombia", "objective": "TRAFFIC", "special_ad_categories": [],
   "budget": {"mode": "ABO", "daily_amount": 10, "split": "each"}},
 "defaults": {"link": "https://example.com", "cta": "LEARN_MORE"},
 "ad_sets": [{"name": "CO 25-45", "targeting": {"countries": ["CO"], "age_min": 25, "age_max": 45}}],
 "media": {"main": {"url": "https://example.com/image.png"}},
 "ads": [{"name": "Ad 1", "message": "Primary text", "headline": "Headline", "media": "main"}]}
```

- Objectives: `TRAFFIC`, `LEADS`, `SALES`, `AWARENESS`, `ENGAGEMENT`.
- Budgets are the user's number in the account currency: 10 USD is `10`, 50.000 COP is `50000`. Never multiply by 100.
- One ad set per audience. Cities by name and country. Interests by their English name in Meta.
- Several ideas in one ad set for the same audience beat many ad sets with little budget each.
- A public image URL goes straight into `media`. Local files: `references/uploads.md`.

## Before planning

- Credit, loans, insurance, housing, jobs, politics: read the `meta-ads-special-categories` skill. They change who can be targeted.
- Leads need the client's own privacy policy URL. Ask for it; never use another company's.
- App installs, excluding interests and Advantage+ Shopping are not possible here. Say so in the plan.

## Going live

Creating is not launching. Activating spends money and needs its own yes from the user.

## More detail

Read these only when the one-call plan cannot express the request.

- `references/one-call-build.md`: When you create a NEW Meta Ads campaign — campaign, ad sets, ads, lead form, images — and `preview_campaign` is available
- `references/manual-flow.md`: When you build a Meta Ads campaign — campaign, ad sets, ads, lead form — follow this execution policy
- `references/manual-setup-and-ad-sets.md`: The first half of the Meta campaign flow
- `references/manual-ads-and-launch.md`: The second half of the Meta campaign flow
- `references/objective-matrix.md`: Before emitting facebook_ads.adset_create, pick a verified row of this matrix
- `references/leads.md`: When the brief is a LEADS campaign with a native instant form (OUTCOME_LEADS)
- `references/traffic.md`: When the brief is a TRAFFIC campaign sending clicks to an external website (OUTCOME_TRAFFIC)
- `references/sales.md`: When the brief is a SALES campaign (OUTCOME_SALES)
- `references/catalog.md`: When the brief asks for a catalog ad, dynamic product ad (DPA), Advantage+ catalog ad, a product-set carousel, a cover card / portada in front of the products, or to dupl
- `references/params-campaign.md`: When you emit facebook_ads.campaign_create
- `references/params-ad-set.md`: When you emit facebook_ads.adset_create
- `references/params-ad.md`: When you emit facebook_ads.ad_create
- `references/params-lead-form.md`: When you emit facebook_ads.leadform_create
- `references/several-images-or-videos.md`: When the user wants an ad with several images or videos — 'varias imágenes', carousel, dynamic creative / Advantage+, 'que Meta elija', several videos, image + video mixe
- `references/buttons.md`: Before setting cta_type on facebook_ads.ad_create
- `references/uploads.md`: When an ad needs an image or video

## Checklist

- **Before:** Collect objective, conversion location, event, country, audience, schedule, currency, budget level, Facebook Page, Instagram identity, creative, destination and tracking. Confirm special categories before targeting. Check that the selected identities, assets and event are available.
- **During:** Present the full hierarchy, daily or lifetime budget and destination previews. After approval create the campaign paused, with its ad sets and ads inside it. Stop if paused creation cannot be guaranteed. Reuse returned IDs and check for partial creation before retrying.
- **Answer:** Read back IDs, statuses, budgets and destination URLs. Report any missing objects. Require separate approval for activation.
