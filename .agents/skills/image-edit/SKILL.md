---
name: image-edit
description: Generate or edit raster images - concepts, reference sheets, isolated parts, UI art, textures, opening frames, faithful edits of an accepted image. In a Codex session, uses Codex's own built-in image generation; in Claude Code, the media-runner agent and every other non-Codex agent, uses the AtlasCloud API directly. Use for any image generation or image editing request.
---

# Image generation and editing

The provider depends on which agent is doing the work:

- **Codex**: Codex's own built-in image generation. AtlasCloud only when Codex itself reports that its credits or usage limit are exhausted.
- **Claude Code, the `media-runner` agent or any other agent that is not Codex**: AtlasCloud, directly. Do not try Codex first, and there is nothing to prove about Codex credits.

An explicit choice of provider or model by the user for a task wins over both, in either direction.

For what to ask for (exploration versus a faithful edit, camera, labelling takes), read `image-reference-workflow`. This skill covers where the job runs.

## In a Codex session

Use the built-in image tool directly, then copy the selected output from `$CODEX_HOME/generated_images/` into the project. Do not use its API-key CLI fallback.

Move to AtlasCloud only when Codex reports that its credits or usage limit are exhausted. A weak result, a refusal, a rate limit or a network error is not exhaustion. Retry or report those; they do not authorize a paid job. When you do move, say so, follow the AtlasCloud section below for the remaining images, and do not regenerate ones Codex already delivered.

## In Claude Code and other agents: AtlasCloud

Use [atlascloud-generation](../atlascloud-generation/SKILL.md) for the mechanics: live schema, upload, one receipt per job, recovery and download.

- **Model.** Default to `openai/gpt-image-2/edit` for edits and reference-led generation, the same family Codex uses, unless the user or the repository names another. Confirm it in the live catalog before the first job.
- **Cost.** Before the first job, say what the images will cost, using [observed prices](references/costs.md), not the catalog base price. The request for the images already authorizes the jobs; do not ask again for a small batch. If the batch is estimated above US$5, stop and ask first.
- **Key.** `ATLASCLOUD_API_KEY` from the environment, else the repository workspace's ignored `.env.atlascloud`, else `~/.config/mr-pak/atlascloud.env`. Never print it or write it to a tracked file.

Record the observed charge in `references/costs.md` when a model or setting is new.

## Codex from another agent, on request only

When the user explicitly asks a non-Codex agent to make an image with Codex, call the helper, which runs one non-interactive Codex job and copies the results into the folder you name. It is not part of the normal route.

```bash
node <this skill>/scripts/codex_image.mjs \
  --prompt-file brief.txt --ref accepted/front.png \
  --out path/to/task/folder --name robot-side --count 1
```

Pass each accepted reference with `--ref`; for an edit, the prompt states only the change. `--dry-run` prints the command without calling Codex. Outputs are numbered and never overwrite an existing file. The helper prints the delivered paths as JSON; on failure it saves Codex's transcript to a log in the system temp folder and prints its path.

| Exit | Meaning | Do |
| --- | --- | --- |
| 0 | Images delivered | Review them |
| 20 | Codex itself reported its credits or usage limit exhausted | Tell the user. The user chose Codex, so move the task to AtlasCloud, this session's normal route, only if they agree |
| 21 | Codex finished without producing an image, including when it says its image tool is unavailable | Read the saved log; fix the prompt or report |
| 22 | Rate limit, timeout or network error | Wait and retry; do not switch provider |
| 23 | Codex is not installed or not signed in | Tell the user |

## Either route

- Edit from the accepted file itself, never from a description of it. State what must stay unchanged.
- Add no style words the brief does not contain; they redesign the asset.
- Review every image at full size against the brief: identity, framing, missing or added parts, the requested change. Keep rejected takes with a one-line reason.
- Put outputs where the repository keeps that task's media. Record which provider and model made each image.
- A generated image is a candidate. The user accepts or rejects it.
