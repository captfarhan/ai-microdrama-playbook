---
name: ai-microdrama-playbook
description: "Use when developing AI micro-drama stories, outlines, budgets or promo clips for the Indonesian market. Research first."
version: 1.0.0
license: MIT
metadata:
  tags: [microdrama, short-drama, dracin, storytelling, indonesia, ai-video, screenwriting, tiktok]
---

# AI Micro-Drama Playbook (Indonesian market)

Story development, feasibility and distribution for vertical micro-dramas produced with AI video tools. Default market: Indonesia. Reply in Indonesian unless the person asks otherwise.

## When to use
- Ideas, loglines, synopses or episode outlines for a micro-drama / short drama / dracin.
- Feasibility, budget, timeline or model choice for an AI drama production.
- Analysing why a drama hit (structure, tropes).
- Checking whether a premise is original.
- Promoting a finished series: clip plan, hook captions, picking the episodes most likely to go viral.

## Standing rules
- **Research first, then create.** Back recommendations with current data, cite sources inline as (Outlet). Never invent stats.
- Every stat carries its scope the first time: period, region, and the original data owner when a news outlet relays it ("Owl & Co. via Hollywood Reporter"). Flag single-source claims.
- Give **3 distinct options**, mark one ⭐ with a one-line reason, and offer concrete next steps. Don't build downstream artifacts until one is picked.
- For a "harsh truth"/outlook question, give the verdict first, then evidence. Separate market growth from producer profitability.
- **Originality = plot, not title.** Never claim 100% originality (KBM/TikTok content is mostly unindexed). See `docs/03-cek-orisinalitas.md`.
- Prices go stale fast. Quote them with the route and date, and tell the person to re-check.
- Tool vendor blogs are vendor content: take the method, not the tool recommendation.

## Procedure
0. **Feasibility first** when the ask is a production target (duration + deadline + budget). Do the math in `docs/04-budget-produksi.md` before ideating. Reframe long-form as N episodes x ~90 s. Be honest that the bottleneck is human review/edit time, not money.
1. **Research:** 6-8 searches (Indonesian + English) on app charts, winning tropes, audience data, similar local hits; read the 4-5 best sources.
2. **Synopses (3 options):** title, genre mix, 1-sentence logline, 2-4 paragraph synopsis with named characters and local detail, the episode 1 hook (first 3 s), 2-3 cliffhanger beats, "kenapa laku" line naming the segment.
3. **Audit** each option against `docs/01-framework-cerita.md` (7-layer pattern + StoryBrand gap-fill: guide character + visible plan/countdown).
4. **Apply AI production constraints** (below).
5. **Title check:** search the title in quotes plus its pattern; judge genre signal, hook/countdown, distinctiveness, hashtag-ability.
6. **Originality check** on the chosen premise (element table with 🔴/🟠/🟡, ending overlap = highest perception risk).
7. **Episode outline** per `docs/02-outline-episode.md` and `templates/outline-episode.md`: world rules → logic audit → per-act table → countdown pacing → rhythm check. Sync any audit fix back into the synopsis.
8. Next steps to offer: story bible → character/location reference sheets → scripts for the first 10 episodes as video prompts.

## Format rules
- 9:16, 1-3 min per episode (target ~90 s), 60-120 episodes, cliffhanger on every episode.
- Coin model: early episodes free, paywall around ep 10-15 right after the biggest act-1 twist.
- Rage beat + small payoff every 3-5 episodes; one clip-able iconic line every ~10 episodes.

## AI production constraints
- Core cast 4-5, each with a reference sheet. 3-5 locations.
- Favour close-ups and dialogue; avoid crowds, fight choreography, complex hand action.
- Location reference images: deep focus, no people.
- AI-friendly genres: horror/mystic, dialogue-heavy domestic drama.
- Sensitivity: avoid villains coded with religious symbols and worship rituals as the plot resolution; let the hero win through evidence and public exposure.

## Budget quick math
finished s = minutes x 60 → generated s = finished x retake factor (x1.3-1.5 tight shot list, up to x4 at ~25% editorial yield) → cost = generated s x $/s per model. Model mix: cheap model ~80% of shots, premium 10-20%. Always state the retake factor as an assumption. Price snapshot (Nov 2026, re-check) in `docs/04-budget-produksi.md`.

## Distribution quick rules
- Sell the conflict, not the AI.
- Clip flood: 3-8 clips/day from ONE title; netizen-voice top caption describing the situation; no logo at second 0; one context-free moment per clip.
- Build a clip bank before release (3-5 moments per episode). Boost only organic winners. Test at clip level.
- TikTok Drama Center basics and specs: `docs/05-distribusi.md`. Viral clip picking: `docs/06-audit-klip-viral.md`.

## Files
- `docs/01-framework-cerita.md` format, hook, cliffhanger, paywall, 7-layer pattern, local cues, market context
- `docs/02-outline-episode.md` outline method
- `docs/03-cek-orisinalitas.md` plot-level originality check
- `docs/04-budget-produksi.md` feasibility math, model mix, price snapshot
- `docs/05-distribusi.md` clip flood, clip station, hooks, Drama Center
- `docs/06-audit-klip-viral.md` ranking episodes for promo clips
- `templates/outline-episode.md` fill-in outline

When installed standalone, copy the repo's `docs/` and `templates/` folders next to this SKILL.md so the paths resolve.
