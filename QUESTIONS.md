# Questions for Human

## [Q1] Is this fork intended to become the actively maintained version, or is it a personal deployment?
Status: OPEN
Priority: HIGH
Context: The upstream maintainer (AsyncFuncAI) is shifting to AsyncReview. This fundamentally changes what is worth building. If this fork is the new home, we should rebrand, remove the "shifting to AsyncReview" notice, and invest in differentiation. If it's a personal deployment, focus on stability. Everything else depends on this answer.

## [Q2] Do you have infrastructure/budget for a hosted demo?
Status: OPEN
Priority: HIGH
Context: The single highest-leverage thing for adoption is letting people try it without setup. Current barrier: clone repo, get API keys, configure .env, run Docker -- filters out 95% of potential users. Even a rate-limited free tier (5 wikis/day, public repos, Gemini Flash) would be transformative. Alternative: one-click Railway/Render deploy buttons.

## [Q3] What is the target user for this fork? Individual devs, DevRel teams, or enterprises?
Status: OPEN
Priority: MEDIUM
Context: Each path leads to different priorities. Individual devs: "understand any codebase fast," optimize for speed and free tiers. DevRel teams: slides/workshop features become the killer differentiator, add branding and export. Enterprises: SSO, usage tracking, team workspaces, bring-your-own-key.

## [Q4] Are the /slides and /workshop features considered ready, or experimental?
Status: OPEN
Priority: MEDIUM
Context: These pages exist at /[owner]/[repo]/slides and /[owner]/[repo]/workshop but are NOT mentioned anywhere in the README or UI navigation. If they work, they should be prominently featured -- generating presentations from a codebase is a genuinely novel capability no competitor offers. If half-baked, they should be finished or removed.

## [Q5] Would you accept a breaking refactor of the provider streaming code?
Status: OPEN
Priority: LOW
Context: simple_chat.py (751 lines) and websocket_wiki.py (915 lines) are ~90% identical -- approximately 1,000 lines of pure duplication. A ProviderAdapter refactor would cut the code in half and make adding new providers trivial (currently requires editing 4+ places). Large diff touching core streaming path though.
