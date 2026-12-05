# Observed image costs

The AtlasCloud catalog's `price.actual.base_price` is not the billed price for every setting. Quote budgets from the observed column, and add a row when a model or setting is new.

| Date | Provider and model | Settings | Catalog base price | Observed billing | Source |
| --- | --- | --- | --- | --- | --- |
| 2026-11-10 | AtlasCloud `openai/gpt-image-2/edit` | 2048x1152, quality `high`, PNG, 1-3 reference images | $0.006 per image | About $0.20 per image (owner-reported: 4 images, about $0.80) | Owner-reported, one edit round |
| 2026-11-19 | AtlasCloud `openai/gpt-image-2/edit` | 1024x1024, quality `medium`, PNG, 1-2 reference images | $0.006 per image | $0.072-$0.074 per image with one reference, $0.088 with two (`price` field of the finished prediction; 4 of 9 jobs charged when read, 5 still pending) | Prediction results, nine concept and view edits |
| 2026-11-22 | AtlasCloud `openai/gpt-image-2/edit` | 1024x1536 or 1536x1024, quality `medium`, PNG, 2 reference images | $0.006 per image | $0.073-$0.074 per image (`price` field of the finished prediction, 4 of 4 jobs) | Prediction results, three arena concepts |
| 2026-12-01 | AtlasCloud `openai/gpt-image-2/text-to-image` | 1536x864, quality `medium`, PNG, no reference | $0.004 per image | $0.037 per image (`price` field of the finished prediction, 1 of 3 jobs charged when read) | Prediction results, three opening-frame candidates |
| 2026-12-01 | AtlasCloud `openai/gpt-image-2/edit` | 1024x1536 or 1536x1024, quality `medium`, PNG, 1 reference image | $0.006 per image | $0.058-$0.061 per image (`price` field of the finished prediction, 2 of 2 jobs) | Prediction results, one clothing edit and one prop edit |
| 2026-12-05 | AtlasCloud `openai/gpt-image-2/edit` | 1152x2048, quality `medium`, PNG, 1 reference image | $0.006 per image | $0.058 per image (`price` 0.057878 on all 6 finished predictions, 6 of 6 charged) | Prediction results, six main-screen art-direction edits |
| 2026-12-05 | AtlasCloud `openai/gpt-image-2/edit` | 1152x2048, quality `medium`, PNG, 3 reference images | $0.006 per image | $0.080 per image (`price` 0.080486 on all 3 finished predictions, 3 of 3 charged) | Prediction results, three main-screen blend edits |
| 2026-12-05 | AtlasCloud `openai/gpt-image-2/edit` | 1152x2048, quality `medium`, PNG, 2 reference images | $0.006 per image | $0.069 per image (`price` 0.069182 on all 8 finished predictions, 8 of 8 charged) | Prediction results, eight app-screen style edits |

Codex built-in image generation draws on the Codex plan's credits and does not expose a per-image price.
