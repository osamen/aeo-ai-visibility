# Prompt set

Discovery prompts never name the brand. Branded prompts (b01-b05) stay
separate and are only used for the accuracy check, never the visibility
score. `type`: best, persona, alternatives, vs, price, howto. `words`:
category or buyer. In multilingual markets add a `lang` column and keep
equivalent prompts on the same id (`p07-ar`, `p07-en`).

| id | prompt | type | words |
|---|---|---|---|
| p01 | best authentication API for B2B SaaS | best | category |
| p02 | what should i use for login and SSO in my saas app | best | buyer |
| p03 | auth for a 10 person startup that needs enterprise SSO | persona | buyer |
| p04 | alternatives to Keystone | alternatives | buyer |
| p05 | Keystone vs Gatehouse for a next.js app | vs | category |
| p06 | cheapest auth provider with SAML | price | buyer |
| p07 | how do i add SAML SSO to a next.js app | howto | buyer |
| b01 | what is Acme Auth | branded | - |
| b02 | how much does Acme Auth cost | branded | - |
| b03 | does Acme Auth support SAML | branded | - |
| b04 | Acme Auth vs Keystone | branded | - |
| b05 | is Acme Auth good for a small saas team | branded | - |
