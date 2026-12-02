# GA4 "AI assistants" channel

Admin -> Data display -> Channel groups -> create a new channel group.
Add a channel named "AI assistants" with condition "Source matches regex":

    chatgpt\.com|chat\.openai\.com|perplexity\.ai|gemini\.google\.com|copilot\.microsoft\.com|claude\.ai|you\.com|phind\.com

Move it above "Referral". ChatGPT also tags many links with
`utm_source=chatgpt.com` or `utm_source=openai` (cited sources often carry
`utm_source=openai`): add "Session source matches regex `chatgpt\.com|openai`"
to the same channel.

Other tools: in PostHog break down `$referring_domain` by the same list; in
Plausible/Fathom/Vercel filter the referrer or source by these domains.

Two honest caveats:
- Many AI visits arrive with no referrer and no tag (copied links, app
  traffic), so this undercounts.
- Google AI Mode and AI Overview clicks arrive as ordinary Google organic
  search. Analytics and Search Console cannot split them out; measure those
  surfaces by the saved answers, not traffic.
