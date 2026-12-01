# Observed image costs

The AtlasCloud catalog's `price.actual.base_price` is not the billed price for every setting. Quote budgets from the observed column, and add a row when a model or setting is new.

| Date | Provider and model | Settings | Catalog base price | Observed billing | Source |
| --- | --- | --- | --- | --- | --- |
| 2026-11-10 | AtlasCloud `openai/gpt-image-2/edit` | 2048x1152, quality `high`, PNG, 1-3 reference images | $0.006 per image | About $0.20 per image (owner-reported: 4 images, about $0.80) | Owner-reported, one edit round |
| 2026-11-19 | AtlasCloud `openai/gpt-image-2/edit` | 1024x1024, quality `medium`, PNG, 1-2 reference images | $0.006 per image | $0.072-$0.074 per image with one reference, $0.088 with two (`price` field of the finished prediction; 4 of 9 jobs charged when read, 5 still pending) | Prediction results, nine concept and view edits |
| 2026-11-22 | AtlasCloud `openai/gpt-image-2/edit` | 1024x1536 or 1536x1024, quality `medium`, PNG, 2 reference images | $0.006 per image | $0.073-$0.074 per image (`price` field of the finished prediction, 4 of 4 jobs) | Prediction results, three arena concepts |

Codex built-in image generation draws on the Codex plan's credits and does not expose a per-image price.
