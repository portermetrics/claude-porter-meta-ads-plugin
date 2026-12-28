---
name: meta-ads-audiences
description: Create and use Facebook custom audiences and lookalikes - customer lists, website retargeting, value-based seeds and exclusions. Use when the user wants a lookalike, a retargeting audience, to upload customers to Facebook, or to exclude people from an ad set.
---

# Facebook audiences

- See what exists first: `facebook_ads.customaudience_list`.
- Lookalike: a seed audience plus a country. 1 % (`ratio: 0.01`) for similarity, 3 to 10 % for volume.
- Use an audience in an ad set with `targeting_custom_audiences: [{"id": "..."}]`; for retargeting keep `targeting_advantage_audience: 0`, or Meta expands beyond it.
- **Excluding an interest or behavior does not exist**: Meta removed it from the API. Only audiences can be excluded: build a custom audience of that group and send it in `targeting_excluded_custom_audiences`.
- Uploading customers sends personal data to Meta. Do it only with the user's file and their explicit request.
- Replacing or deleting an audience cannot be undone, and lookalikes built from it are lost.

- `references/lookalikes.md`: Create a lookalike / similar audience on Meta from a custom audience or customer list — 'crear un público similar', 'lookalike 1% of my customers', 'audiencia parecida a
