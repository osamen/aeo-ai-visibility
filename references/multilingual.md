# Multilingual markets

In markets where buyers ask in more than one language (for example buyers
who ask in both Arabic and English), the prompt set and the testing both
change.

## Prompt set

- Build the prompt set per language, don't translate it. Buyers ask different
  things in each language, and the engines cite different sources for each.
- Test industry jargon against normal buyer language in each language and
  script ("كمبوند" vs "compound", "تقسيط" vs "installment plan"). Buyers
  rarely use vendor terms; the category-vs-buyer-words split applies per
  language, so tag `words` as usual and report the gap per language.
- Include transliteration variants buyers actually type (Arabic words in
  Latin script, Franco-Arab) as their own prompts when they are common - the
  answers and cited sources can differ completely.
- Keep the same ids across languages where prompts are equivalent
  (`p07-ar`, `p07-en`) so the report can compare language by language.

## Testing

- Run each prompt in its own language. Don't let the engine translate; buyers
  don't.
- Country still matters on top of language: an Arabic prompt asked from Cairo
  and from Riyadh can get different answers and different cited sources. Use
  the country spot check from `references/collecting-answers.md`.
- Note which language each cited source is in. If the engines cite
  English-language sources for Arabic questions because nothing good exists
  in Arabic, that is an open goal: the first clear Arabic page on the
  question can own it.

## Scoring and reporting

- Score mentions, citations and recommendations per language, never pooled.
  A brand can be visible in one language and invisible in the other.
- Name matching needs aliases in every script: add Arabic and transliterated
  spellings of the brand and of each competitor to `aliases` in
  `aeo/brand.json`, or the scorer misses mentions.

## Content fixes

- The pages you build (Step 9) must exist in the language of the prompts you
  lost. An English comparison page does not fix an Arabic "X vs Y" loss.
- Keep facts (prices, payment plans, project names) identical across language
  versions; engines blend sources across languages and inconsistent numbers
  become "wrong facts" findings.
