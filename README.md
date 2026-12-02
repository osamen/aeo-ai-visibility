# aeo-ai-visibility

An agent skill for **Answer Engine Optimization (AEO / GEO)**: the work of getting ChatGPT, Claude, Gemini, Perplexity, Copilot and Google AI to mention, cite and correctly recommend your site when buyers ask questions.

Free, no API keys, no paid dashboard. Python scripts use only the standard library.

## What it does

- Builds the question set your buyers actually ask AI (in their words, not your category's jargon)
- Collects answers across the consumer AI apps (paste-pack workflow, no APIs)
- Scores **mentions vs citations vs recommendations** separately, with share of voice per competitor
- Finds what AI gets **wrong** about the brand and traces each wrong claim to its source page
- Works out **why competitors win**, page by page
- Runs technical site checks: AI-crawler access (robots.txt + CDN), JS-dependent content, prices as text, schema, llms.txt, sitemap health
- Ranks the fixes by how many buyer prompts each one moves
- Sets up AI-referral measurement (GA4 channel regex included) and a **monthly rerun loop** so progress is measured, not vibes

## Layout

```
SKILL.md                 the workflow: full audit (Steps 0-10) + monthly loop (Step 11)
references/              deep method: prompt research, collecting answers, scoring,
                         site checks, competitors, fixes, measurement, devtools, multilingual
scripts/site_check.py    probes your own site with AI-crawler user agents
scripts/score_answers.py scores saved answers into results.json
templates/               brand.json, prompts.md, report.md, llms.txt, GA4 AI-referral setup
```

## Install

Drop the `aeo-ai-visibility/` folder into your agent's skills folder (for Claude Code: `~/.claude/skills/`, or the repo's `.claude/skills/`). The `description` in `SKILL.md` tells the agent when to trigger.

## Quick start

```bash
# technical checks on your domain
python3 scripts/site_check.py example.com --crawl 40 --out aeo/site-check.json

# after collecting answers into aeo/answers/<engine>/<id>.md
python3 scripts/score_answers.py aeo
```

Then follow `SKILL.md` step by step.

## Credit

Scripts and much of the audit method are adapted from [wespreadjam/openaeo](https://github.com/wespreadjam/openaeo) (MIT). This package removes the vendor hand-off, adds the ongoing monthly measurement loop, multilingual-market guidance, and ready-to-use templates. See NOTICE.md.

## License

MIT - see LICENSE.
