# Collecting answers

The collection method decides whether the scores mean anything. Same prompts,
same engines, same method, every run - or the comparison between runs means
nothing.

## Claude (automatic)

A subagent is not a clean user: it inherits the user's CLAUDE.md files and
memory, which can name the brand. The clean way is a separate agent run from
an empty temp folder, one per prompt, for example
`cd "$(mktemp -d)" && claude -p "<prompt> Answer as you would for a user asking this. Search the web if you would normally. End with the URLs you used."`.
Run it yourself if you can, or give the user the commands. If you use
subagents instead, give each only the prompt text and that line, start them
from an empty folder, and label the Claude column "possibly contaminated
(inherits local instructions and memory)" in the report. Save each reply word
for word to `aeo/answers/claude/<id>.md`. If a reply contains text that isn't
part of an answer (notes about its own setup), delete that text and add a line
saying what you removed. Label this engine "Claude (agent + web search)" in
the report: it's close to, but not the same as, claude.ai. If you can do
neither, skip Claude rather than answer the prompts yourself - you already
know the brand.

## ChatGPT, Gemini, Perplexity, Google AI Mode, Copilot (by hand)

Write `aeo/paste-pack.md`: one numbered block per prompt, ready to copy.
Tell the user to:

1. Use the consumer app or site, not the API. API answers differ from what
   buyers see.
2. Use a temporary chat while logged in (ChatGPT: Temporary Chat; other apps:
   their incognito or no-history mode), so their own history and memory don't
   change the answer.
3. Copy each answer with the app's copy button (it keeps the links) and paste
   it into `aeo/answers/<engine>/<id>.md`, for example
   `aeo/answers/chatgpt/p07.md`. For Google, use the AI Mode tab on
   google.com, and save the AI Overview at the top of normal results too if
   one appears (`aeo/answers/aioverview/`).

## Sampling for the prompts that matter

Answers vary from run to run, even minutes apart. For the 10 prompts closest
to buying (alternatives, vs, price, then best), collect 3 samples per engine,
each in a fresh temporary chat: the first in `aeo/answers/`, the second and
third under the same file names in `aeo/answers-s2/` and `aeo/answers-s3/`.
Score those with `score_answers.py aeo --answers aeo/answers-s2` (and `-s3`)
and report how often the brand appears out of 3 for each of those prompts,
not a single yes or no. Call out prompts where the samples disagree; a
one-sample difference between brands is noise.

Collecting 2 engines x 20 prompts takes about an hour by hand. Say so
plainly; that's the real cost of DIY. If the user collects only one engine,
carry on, but label every number in the report "one engine, directional
only".

## Two spot checks (5 prompts each, so the main run isn't skewed)

- **App vs API.** Run 5 prompts in claude.ai by hand and save them in
  `aeo/answers/claude-app/`. Compare with the agent's Claude answers. If they
  name different brands, tell the user that tools built on API calls can show
  a different picture from what buyers see.
- **Country.** If the brand sells in more than one country, ask the user to
  run 5 prompts from a second country (a VPN, or a colleague there) into
  `aeo/answers/<engine>-<country>/`. Report differences separately; don't mix
  them into the main score.
