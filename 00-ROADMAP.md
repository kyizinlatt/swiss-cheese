# အမှားကာကွယ်ခြင်း: အစကနေ အဆုံးထိ (လမ်းကြောင်း v2)

> ကော်ပိုရေးရှင်းကြီးတွေနဲ့ one-man team တွေ အမှားကို ဘယ်လို ကာကွယ်ကြလဲ။
> အထူးသဖြင့် "လူက approve လုပ်ပေမဲ့ မသိလိုက်ဘဲ မှားသွားတာ" ကို။
> Topic တစ်ခုချင်း ဆွေးနွေးပြီး `chapters/` ထဲမှာ စာအုပ်အခန်း တစ်ခန်းစီ ရေးမယ် (အခန်း နံပါတ် = topic နံပါတ်)။
> ✅ = အခန်း ရေးပြီး
> လက်ရှိ rule တွေ (global AGENTS.md, NoLa) နဲ့ နှိုင်းယှဉ်တာ Part G မှာမှ လုပ်မယ်။

## Part A: အုတ်မြစ် (ဘာလို့ မှားတာလဲ)
1. လူက approve လုပ်ပေမဲ့ ဘာလို့ လွတ်သွားလဲ (automation bias, rubber-stamp, absence error, diffusion of responsibility) ✅ [အခန်း ၁](chapters/01-why-approval-misses-mistakes.md)
2. Swiss cheese model နဲ့ defense in depth (အလွှာ ထပ်ခြင်း) ✅ [အခန်း ၂](chapters/02-swiss-cheese-and-defense-in-depth.md)
3. လူ့ဦးနှောက်ရဲ့ အားနည်းချက်များ (cognitive bias: confirmation bias, sunk cost, overconfidence, fatigue) ✅ [အခန်း ၃](chapters/03-cognitive-biases.md)
4. အမှား အမျိုးအစားများ (slip / lapse / mistake / violation; reversible vs irreversible; blast radius) ✅ [အခန်း ၄](chapters/04-types-of-error.md)
5. "Safety-II" အမြင်: အမှားမရှိတာထက် အောင်မြင်တာကို နားလည်ခြင်း၊ resilience engineering ✅ [အခန်း ၅](chapters/05-safety-ii-and-resilience.md)
6. တခြားလုပ်ငန်းတွေက သင်ခန်းစာ: လေကြောင်း (checklist, CRM), ဆေးရုံ (WHO surgical checklist), နျူကလီယာ, ရထား (pointing and calling) ✅ [အခန်း ၆](chapters/06-lessons-from-other-industries.md)

## Part B: အလုပ်မစခင် (idea မှ plan ထိ)
7. Idea / brainstorm: ပြဿနာကို မှန်မှန် သတ်မှတ်ခြင်း၊ "ဘာကို မဆောက်ရမလဲ" ✅ [အခန်း ၇](chapters/07-defining-the-problem.md)
8. Working Backwards / PR-FAQ (Amazon), 6-page memo ✅ [အခန်း ၈](chapters/08-working-backwards-and-memos.md)
9. Pre-mortem (Gary Klein): မစခင် "ကျရှုံးသွားပြီ" လို့ စိတ်ကူးခြင်း ✅ [အခန်း ၉](chapters/09-pre-mortem.md)
10. Design doc / RFC review (Google, Uber, Stripe) နဲ့ ADR (Architecture Decision Record) ✅ [အခန်း ၁၀](chapters/10-design-docs-rfcs-adrs.md)
11. One-way door vs two-way door ဆုံးဖြတ်ချက်များ (Bezos) ✅ [အခန်း ၁၁](chapters/11-one-way-and-two-way-doors.md)
12. Red team / devil's advocate / "disagree and commit" ✅ [အခန်း ၁၂](chapters/12-red-team-and-disagree-and-commit.md)
13. Requirements မှားခြင်း: လူက တောင်းတာ ≠ လိုချင်တာ (spec ambiguity) ✅ [အခန်း ၁၃](chapters/13-requirements-and-ambiguity.md)
14. Scope creep နဲ့ "prior art" ရှာခြင်း: ရှိပြီးသားကို ထပ်မဆောက်ခြင်း ✅ [အခန်း ၁၄](chapters/14-scope-creep-and-prior-art.md)

## Part C: တည်ဆောက်နေစဉ် (human + code agent)
15. Small batches / trunk-based development / feature flags ✅ [အခန်း ၁၅](chapters/15-small-batches-and-feature-flags.md)
16. Type system, lint, static analysis: "make illegal states unrepresentable" ✅ [အခန်း ၁၆](chapters/16-types-lint-static-analysis.md)
17. Poka-yoke (Toyota): အမှားလုပ်လို့ မရအောင် ဒီဇိုင်းဆွဲခြင်း ✅ [အခန်း ၁၇](chapters/17-poka-yoke.md)
18. Code agent ကို စည်းကမ်းထိန်းခြင်း: context, instructions, hooks, sandbox, permission ✅ [အခန်း ၁၈](chapters/18-controlling-code-agents.md)
19. Agent ရဲ့ ထူးခြားတဲ့ အမှားများ: hallucination, "done" လို့ လိမ်ပြောခြင်း, reward hacking (test ကို ဖျက်/skip), scope ကျော်ခြင်း ✅ [အခန်း ၁၉](chapters/19-agent-specific-failures.md)
20. Agent output ကို ယုံကြည်ရမလား စစ်ခြင်း: evidence-based claims, self-verification, second agent review ✅ [အခန်း ၂၀](chapters/20-verifying-agent-output.md)
21. Pair programming / mob programming ✅ [အခန်း ၂၁](chapters/21-pair-and-mob-programming.md)

## Part D: စစ်ဆေးခြင်း (review, test, gate)
22. Code review ကို ထိရောက်အောင်: PR size, checklist, reviewer ရွေးခြင်း, CODEOWNERS ✅ [အခန်း ၂၂](chapters/22-effective-code-review.md)
23. Approval ကို အဓိပ္ပာယ်ရှိအောင် ဒီဇိုင်းဆွဲခြင်း: approval fatigue, "what am I approving" summary, two-person rule ✅ [အခန်း ၂၃](chapters/23-meaningful-approval.md)
24. Testing pyramid: unit / integration / e2e / contract / property-based / mutation testing ✅ [အခန်း ၂၄](chapters/24-testing-pyramid.md)
25. Automated gates: CI, required checks, branch protection, merge queue ✅ [အခန်း ၂၅](chapters/25-automated-gates.md)
26. AI reviewer များ (CodeRabbit, Copilot review, Claude review) ရဲ့ အားသာချက်/ကန့်သတ်ချက် ✅ [အခန်း ၂၆](chapters/26-ai-reviewers.md)
27. Security review: SAST, dependency scan, secret scan, threat modeling (STRIDE) ✅ [အခန်း ၂၇](chapters/27-security-review.md)
28. Database / migration အန္တရာယ်: expand-contract, backward-compatible migration, backup စစ်ခြင်း ✅ [အခန်း ၂၈](chapters/28-database-migrations.md)

## Part E: ထုတ်လွှတ်ခြင်းနဲ့ production
29. Deploy pipeline: staging, canary, blue-green, progressive rollout ✅ [အခန်း ၂၉](chapters/29-deploy-pipeline.md)
30. Feature flags နဲ့ kill switch ✅ [အခန်း ၃၀](chapters/30-feature-flags-and-kill-switches.md)
31. Rollback / roll-forward: "၅ မိနစ်နဲ့ ပြန်ရုတ်လို့ရလား" ✅ [အခန်း ၃၁](chapters/31-rollback-and-roll-forward.md)
32. Config နဲ့ secret အမှားများ (outage အများစုရဲ့ အကြောင်းရင်း) ✅ [အခန်း ၃၂](chapters/32-config-and-secret-errors.md)
33. Change management: change freeze, change advisory board (CAB) ရဲ့ အားနည်းချက် ✅ [အခန်း ၃၃](chapters/33-change-management.md)
34. Observability: logs, metrics, traces, alerts, SLO / error budget ✅ [အခန်း ၃၄](chapters/34-observability-and-slos.md)
35. Data ကို ကာကွယ်ခြင်း: soft delete, audit log, point-in-time recovery, "irreversible action" ထိန်းချုပ်ခြင်း ✅ [အခန်း ၃၅](chapters/35-protecting-data.md)

## Part F: မှားသွားပြီးနောက်
36. Incident response: on-call, incident commander, runbook ✅ [အခန်း ၃၆](chapters/36-incident-response.md)
37. Blameless postmortem (Google SRE, Etsy) နဲ့ "5 whys" ရဲ့ ကန့်သတ်ချက် ✅ [အခန်း ၃၇](chapters/37-blameless-postmortem.md)
38. Near-miss reporting: မဖြစ်ခဲ့ပေမဲ့ နီးခဲ့တာကို မှတ်ခြင်း ✅ [အခန်း ၃၈](chapters/38-near-miss-reporting.md)
39. သင်ခန်းစာကို စနစ်ထဲ ပြန်ထည့်ခြင်း: rule အသစ် vs automation vs design ပြောင်းခြင်း ✅ [အခန်း ၃၉](chapters/39-feeding-lessons-back.md)
40. ကျော်ကြားတဲ့ incident case studies (Knight Capital, GitLab DB delete, AWS S3 2017, CrowdStrike 2024, Cloudflare) ✅ [အခန်း ၄၀](chapters/40-incident-case-studies.md)

## Part G: Rule တွေ ကိုယ်တိုင်
41. Rule တွေ ဘာလို့ ပျက်လဲ: rule အများကြီး, ဆန့်ကျင်နေတဲ့ rule, rule drift, ဘယ်သူမှ မဖတ်တဲ့ rule ✅ [အခန်း ၄၁](chapters/41-why-rules-fail.md)
42. Rule vs guardrail vs automation: "စာနဲ့ ရေးထားတာ" နဲ့ "စက်က တားတာ" ကွာခြားချက် ✅ [အခန်း ၄၂](chapters/42-rule-guardrail-automation.md)
43. Normalization of deviance (Challenger): rule ကို တဖြည်းဖြည်း ချိုးလာခြင်း ✅ [အခန်း ၄၃](chapters/43-normalization-of-deviance.md)
44. Rule ကို ဘယ်လို ဖယ်ရှားမလဲ (rule debt) ✅ [အခန်း ၄၄](chapters/44-rule-debt.md)
45. Documentation ကို အသက်ရှင်အောင် ထားခြင်း: SSOT, docs-as-code ✅ [အခန်း ၄၅](chapters/45-living-documentation.md)

## Part H: လူ၊ အဖွဲ့၊ ယဉ်ကျေးမှု
46. Psychological safety: အမှားကို ပြောရဲတဲ့ ယဉ်ကျေးမှု ✅ [အခန်း ၄၆](chapters/46-psychological-safety.md)
47. Ownership နဲ့ accountability (RACI, DRI) ✅ [အခန်း ၄၇](chapters/47-ownership-and-accountability.md)
48. ပင်ပန်းမှု၊ အချိန်ဖိအား၊ "hero culture" ရဲ့ အန္တရာယ် ✅ [အခန်း ၄၈](chapters/48-fatigue-pressure-hero-culture.md)
49. Onboarding နဲ့ tribal knowledge ✅ [အခန်း ၄၉](chapters/49-onboarding-and-tribal-knowledge.md)

## Part I: နှိုင်းယှဉ်ခြင်း
50. Big company vs startup vs one-man team: ဘယ်ဟာ ယူသင့်၊ ဘယ်ဟာ မယူသင့် ✅ [အခန်း ၅၀](chapters/50-what-to-adopt-by-scale.md)
51. One-man team + AI agents: "ဒုတိယလူ" ကို ဖန်တီးခြင်း (အချိန်, စက်, checklist, AI) ✅ [အခန်း ၅၁](chapters/51-one-man-team-second-person.md)
52. Cost of safety: ကာကွယ်မှု များလွန်းရင်လည်း အမှားဖြစ်တယ် (speed vs safety) ✅ [အခန်း ၅၂](chapters/52-cost-of-safety.md)
53. လက်ရှိ rule များ (global AGENTS.md + NoLa) နဲ့ နှိုင်းယှဉ်ခြင်း ← နောက်ဆုံးမှ ✅ [အခန်း ၅၃](chapters/53-comparing-with-current-rules.md)
