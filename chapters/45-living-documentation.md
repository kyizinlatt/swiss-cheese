# အခန်း ၄၅ — Documentation ကို အသက်ရှင်အောင် ထားခြင်း: SSOT, docs-as-code

![Chapter 45 illustration](../assets/chapter-45-living-documentation.png)

> Deploy လုပ်နည်းကို နေရာငါးခုမှာ ရေးထားတယ်။
>
> Wiki မှာ တစ်မျိုး (2023)၊ README မှာ တစ်မျိုး (2024)၊ Slack pinned message မှာ တစ်မျိုး (2025)၊ runbook မှာ တစ်မျိုး (ဘယ်တုန်းကလဲ မသိ)၊ AGENTS.md မှာ တစ်မျိုး (အသစ်ဆုံး၊ ဒါပေမဲ့ agent ပဲ ဖတ်တယ်)။
>
> ငါးခုလုံး နည်းနည်းစီ ကွာနေတယ်။ ဘယ်ဟာ မှန်လဲ။ ည ၂ နာရီ incident ဖြစ်နေတုန်း ဘယ်ဟာကို ဖွင့်မလဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** README ဒါမှမဟုတ် wiki ထဲက ဟောင်းနေတဲ့ ညွှန်ကြားချက်ကို လိုက်လုပ်ပြီး အချိန်ကုန်ခဲ့ရတာ၊ ဒါမှမဟုတ် နေရာနှစ်ခုမှာ မတူတာ ရေးထားလို့ ရှုပ်ခဲ့ရတာ။

## ဒီအခန်းပြီးရင်

- Documentation ထပ်တာ၊ ဟောင်းတာ၊ ပျောက်တာ ဆိုတဲ့ ပျက်ပုံတွေကို သိမယ်။
- Single Source of Truth (SSOT) ကို လက်တွေ့ ချမှတ်တတ်မယ်။
- Docs-as-code နည်းနဲ့ documentation ကို code လို ထိန်းတတ်မယ်။
- လူအတွက် doc နဲ့ agent အတွက် instruction ကို တစ်နေရာတည်းက ထိန်းတတ်မယ်။

### 45.1 Documentation ကလည်း safety layer

Runbook (အခန်း ၃၆)၊ rule (အခန်း ၄၁)၊ design doc (အခန်း ၁၀)၊ onboarding (အခန်း ၄၉)၊ agent instruction (အခန်း ၁၈) တွေ အကုန်လုံး documentation ပါ။ Documentation က ခေါင်းထဲ မှတ်ထားစရာ မလိုအောင် လုပ်ပေးတဲ့ အလွှာပါ။

ဒါပေမဲ့ ဟောင်းနေတဲ့ doc က doc မရှိတာထက် ပိုဆိုးနိုင်တယ်။ ယုံကြည်မှု အပြည့်နဲ့ မှားတဲ့ command ကို run မိတတ်လို့ပါ (အခန်း ၃၆)။ ထပ်နေတဲ့ doc တွေမှာ ဘယ်ဟာ မှန်လဲ မသိဘူး၊ တစ်ခုကို ပြင်ပြီး ကျန်တာ မပြင်ဖြစ်ဘူး။ ရှိပေမဲ့ ရှာမတွေ့တဲ့ doc က မရှိတာနဲ့ အတူတူပါပဲ။

### 45.2 ပျက်ပုံ သုံးမျိုး

| ပုံစံ | အကြောင်း | ဆိုးကျိုး |
| --- | --- | --- |
| ထပ် (duplication) | Wiki, README, Slack, agent file လို နေရာအများမှာ ရေး | ပြင်ရင် တစ်နေရာပဲ ပြင်မိလို့ ကွဲသွား |
| ဟောင်း (staleness) | Code ပြောင်းပေမဲ့ doc မပြောင်း | မှားတဲ့ ညွှန်ကြားချက်ကို ယုံ |
| ပျောက် (discoverability) | ဘယ်မှာ ရှိလဲ မသိ | ဘေးကလူကို မေးရ၊ tribal knowledge (အခန်း ၄၉) |

ဒီသုံးခုက ဆက်စပ်နေတယ်။ ရှာမတွေ့တော့ အသစ်ရေးတယ်၊ ထပ်သွားတယ်။ တစ်ခုကို ပြင်ပြီး တစ်ခုကို မပြင်တော့ ဟောင်းသွားတယ်။ ဘယ်ဟာ ယုံရမလဲ မသိတော့ ဘေးကလူကို ပြန်မေးရတယ်။

### 45.3 Single Source of Truth (SSOT)

SSOT ဆိုတာ အချက်အလက် တစ်ခုကို တစ်နေရာတည်းမှာ ရေးပြီး ကျန်နေရာတွေကနေ link ပဲ လုပ်တာပါ။

Google ရဲ့ *Software Engineering at Google* (ch. 10 Documentation) က ခေါင်းစဉ် တစ်ခုချင်းအတွက် canonical document (ပင်မ document) တစ်ခု သတ်မှတ်ပြီး ထပ်နေတာတွေကို ပေါင်းဖို့ ဒါမှမဟုတ် deprecate လုပ်ဖို့ အကြံပြုတယ်။

လက်တွေ့မှာ ဒီလို ခွဲလို့ရတယ်။

| အချက်အလက် | SSOT | ကျန်နေရာ |
| --- | --- | --- |
| Deploy လုပ်နည်း | Repo ထဲက `docs/deploy.md` | Wiki, Slack က link လုပ်၊ AGENTS.md က "docs/deploy.md ကို ကြည့်" |
| Config တန်ဖိုး | Config schema (code) | Doc ကို schema ကနေ generate |
| API | OpenAPI spec | Doc site ကို spec ကနေ generate |
| Runbook | Repo ထဲက `runbooks/` | Alert ထဲမှာ link (အခန်း ၃၄) |
| Team rule | `CONTRIBUTING.md` ဒါမှမဟုတ် `AGENTS.md` | Onboarding က link လုပ် |

အကောင်းဆုံး SSOT က config schema, type, OpenAPI spec, test လို code ကိုယ်တိုင်ပါ။ ဒါတွေ မမှန်ရင် build fail မှာမို့ ဟောင်းဖို့ ခက်တယ်။ Doc ကို code ကနေ generate လုပ်နိုင်ရင် ဟောင်းဖို့ မဖြစ်နိုင်တော့ဘူး။

### 45.4 Docs-as-code

Google SWE book ရဲ့ အဓိက အယူအဆက documentation ကို code လို ဆက်ဆံဖို့ပါ။ Doc ကို repo ထဲ ထားရင် Git history နဲ့ `git blame` ရတယ် (အခန်း ၄၄ ရဲ့ Chesterton's fence ကို ဖြေဖို့ အသုံးဝင်တယ်)။ Doc တိုင်းမှာ ပိုင်ရှင် ရှိရမယ်။ Doc ပြောင်းလဲမှုကို PR နဲ့ review လုပ်ရမယ်။ Doc ပြဿနာကို issue အဖြစ် ဖွင့်ရမယ်။ Code ပြောင်းရင် doc ကို PR တစ်ခုတည်းမှာ ပြင်ရမယ်။

နောက်ဆုံးအချက်က အရေးအကြီးဆုံးပါ။ Code နဲ့ doc ကို PR တစ်ခုတည်းမှာ ပြင်ရင် review လုပ်သူက နှစ်ခုလုံးကို တစ်ပြိုင်နက် ကြည့်ရတယ်။ PR template (အခန်း ၂၂) မှာ "Doc ပြင်ပြီးပြီလား" checkbox ထည့်ထားပါ။

Doc ခေတ်မီမီလား သိဖို့ Google SWE book က doc ရဲ့ owner နဲ့ နောက်ဆုံး review ရက်ကို metadata အဖြစ် မှတ်ပြီး ၃ လလောက် မထိရင် reminder ပို့တဲ့ နည်းကို ဖော်ပြတယ်။

```markdown
---
owner: platform-team
last_reviewed: 2026-10-01
---
# Deploy လုပ်နည်း
```

CI မှာ `last_reviewed` ၆ လ ကျော်ရင် warning ပြအောင် လုပ်ထားရင် ဒါက guardrail (အခန်း ၄၂) ဖြစ်သွားပြီး "doc ကို ခေတ်မီအောင် ထားပါ" ဆိုတဲ့ rule ထက် ပိုခိုင်တယ်။

မလိုတော့တဲ့ doc ကိုတော့ ဖြုတ်ပါ၊ ဒါမှမဟုတ် "obsolete၊ X ကို ကြည့်ပါ" လို့ မှတ်ပြီး လက်ရှိ အချက်အလက် ရှိရာကို ညွှန်ပါ။

### 45.5 Doc ကို စမ်းသပ်ခြင်း

Code ကို test လုပ်သလို doc ကိုလည်း စမ်းလို့ရတယ်။ CI မှာ ပျက်နေတဲ့ link တွေကို စစ်လို့ရတယ်။ Doc ထဲက command နဲ့ code sample တွေကို doctest ဒါမှမဟုတ် `mdx` test နဲ့ CI မှာ တကယ် run လို့ရတယ်။ Game day (အခန်း ၃၆) မှာ runbook ကို တကယ် လိုက်လုပ်ကြည့်ပြီး ဘယ်အဆင့် မှားနေလဲ ရှာလို့ရတယ်။ Onboarding (အခန်း ၄၉) မှာ လူသစ်က doc ကို လိုက်လုပ်ရင်း ပိတ်မိတဲ့ နေရာတွေကို doc bug အဖြစ် ဖွင့်ခိုင်းလို့ရတယ်။ Agent ကို doc တစ်ခုတည်း ပေးပြီး task လုပ်ခိုင်းလို့လည်း ရတယ်၊ agent ပိတ်မိရင် doc ထဲမှာ ချန်ထားခဲ့တာ ရှိနေတယ်။

နောက်ဆုံးအချက်က စိတ်ဝင်စားစရာပါ။ Agent က ရေးထားတာကိုပဲ သိတယ်။ လူသစ်ထက်တောင် tribal knowledge နည်းတယ်။ ဒါကြောင့် agent က doc ကို အကောင်းဆုံး စမ်းပေးနိုင်သူ ဖြစ်နိုင်တယ်။ Agent ပိတ်မိတဲ့ နေရာမှာ လူသစ်လည်း ပိတ်မိမှာပဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ကို README ဒါမှမဟုတ် AGENTS.md ပဲ ပေးပြီး project ကို run ခိုင်းလိုက်တော့ ဘယ်နေရာမှာ ပိတ်မိသွားလဲ၊ အဲ့ဒါက doc ထဲက ဘာချန်ထားခဲ့မှန်း ပြခဲ့လဲ။

### 45.6 လူ့ doc နဲ့ agent instruction ကို တစ်နေရာတည်းက

AGENTS.md ဆိုတာ "agent အတွက် README" လို့ ဖော်ပြတဲ့ open format ပါ။ Build နဲ့ test command၊ code style၊ testing၊ security သတိပြုချက် စတာတွေ ထည့်ဖို့ အကြံပြုထားပြီး coding agent အများအပြားက ဖတ်တယ်။ Monorepo မှာ subproject တစ်ခုချင်းစီမှာ AGENTS.md ထားလို့ရပြီး agent က အနီးဆုံး ဖိုင်ကို ဖတ်တယ်။

ပြဿနာက AGENTS.md နဲ့ README, CONTRIBUTING, wiki တွေ ထပ်လာတာပါ။ "Test run နည်း" ကို README မှာ တစ်မျိုး၊ AGENTS.md မှာ တစ်မျိုး ရေးထားမယ်။ တစ်ခုကို ပြင်ပြီး တစ်ခုကို မပြင်တော့ လူနဲ့ agent က မတူတဲ့ ညွှန်ကြားချက်ကို လိုက်လုပ်နေကြမယ်။

ဒါကို ဖြေရှင်းဖို့ agent file ကနေ link လုပ်လို့ရတယ်။ ဥပမာ AGENTS.md ထဲမှာ "Build/test အတွက် `CONTRIBUTING.md#testing` ကို ကြည့်ပါ" လို့ ရေးတာပေါ့ (agent က အဲ့ဖိုင်ကို ဖတ်နိုင်ရင်)။ ပိုကောင်းတာက command တွေကို `make test`, `make check` လို script ထဲ ထည့်လိုက်တာပါ။ Doc နှစ်ခုလုံးမှာ command တစ်ကြောင်းတည်းပဲ ရေးပြီး အသေးစိတ်က Makefile ထဲမှာ ရှိတယ်၊ SSOT က code ဖြစ်သွားတယ်။ AGENTS.md ထဲမှာတော့ "hook က X ကို တားတယ်"၊ handoff ပုံစံ လို agent အတွက်ပဲ သီးသန့် လိုတာတွေကို ထားပါ။ Global instruction (ကိုယ့်ကိုယ်ပိုင် အလေ့အထ) နဲ့ project instruction (repo အလိုက်) ကိုလည်း ထပ်မနေအောင် ခွဲထားပါ (အခန်း ၅၃)။

Command ကို script ထဲ ထည့်တာက အကောင်းဆုံးပါ။ Doc က "ဘာကို run ရမလဲ" ပဲ ပြောပြီး "ဘယ်လို" က code ထဲမှာ ရှိတယ်။ Code ပြောင်းရင် doc ပြောင်းစရာ မလိုဘူး။ Agent ရော လူရော command တူတူကို run ကြတယ်။

### 45.7 Code agent ကို doc ထိန်းခိုင်း

Doc ထိန်းတာက ပျင်းစရာ ကောင်းတော့ agent ရဲ့ အားသာချက်နဲ့ ကိုက်တယ်။ Instruction ထဲမှာ "Behavior ပြောင်းရင် ဆက်စပ် doc ကို PR တစ်ခုတည်းမှာ ပြင်ပါ" လို့ ထည့်ထားပါ။ "ဒီ doc ထဲက command တွေ ခုထိ အလုပ်လုပ်လား run ကြည့်ပါ" ဆိုပြီး ဟောင်းနေတာ ရှာခိုင်းပါ။ "Deploy အကြောင်း ရေးထားတဲ့ နေရာ အကုန်ရှာပြီး ကွဲနေတာတွေ စာရင်းလုပ်ပါ" ဆိုပြီး ထပ်နေတာ ရှာခိုင်းပါ။ Schema နဲ့ code ကနေ reference doc ထုတ်ခိုင်းပါ။

သတိထားရမှာက agent က doc ကို မှန်မမှန် မစစ်ဘဲ ယုံချင်စရာ ကောင်းအောင် ရေးတတ်တာပါ (အခန်း ၁၉ ရဲ့ hallucination)။ Agent ရေးတဲ့ doc ထဲက command တွေကို run ကြည့်ပြီးမှ merge လုပ်ပါ (အခန်း ၂၀)။

### 45.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| SSOT | Doc platform + canonical link | Repo ထဲ `docs/` | Repo ထဲ `docs/` + AGENTS.md |
| Docs-as-code | Owner, review, freshness metadata | PR template checkbox | Agent ကို PR တိုင်း doc ပြင်ခိုင်း |
| Test | Link check, sample run, runbook drill | Link check | Link check + agent test |
| Freshness | Auto reminder | Quarter တစ်ခါ review | `last_reviewed` + CI warning |
| Agent နဲ့ လူ | Shared script, agent-specific section | Makefile | Makefile + AGENTS.md က link |

## မှတ်ထားရန်

- Doc ဟာ safety layer ပါ၊ ဒါပေမဲ့ ဟောင်းနေတဲ့ doc က မရှိတာထက် ဆိုးနိုင်တယ်။
- Doc တွေ ထပ်တာ၊ ဟောင်းတာ၊ ပျောက်တာ ဆိုပြီး ပျက်တယ်။
- SSOT ဆိုတာ တစ်နေရာတည်းမှာ ရေးပြီး ကျန်တာ link လုပ်တာပါ။ အကောင်းဆုံး SSOT က schema, spec, Makefile လို code ပါ။
- Docs-as-code မှာ version control, owner, review, issue ရှိပြီး code နဲ့ PR တစ်ခုတည်းမှာ ပြင်တယ်။ Freshness metadata နဲ့ CI warning ထားပါ။
- Doc ကို link, sample, drill, လူသစ်, agent နဲ့ စမ်းပါ။ Tribal knowledge မရှိတဲ့ agent က အကောင်းဆုံး tester ပါ။
- AGENTS.md နဲ့ README မထပ်အောင် command ကို script ထဲ ထည့်ပါ၊ agent file ကနေ link လုပ်ပါ၊ agent အတွက်သီးသန့်ကိုပဲ ထားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project မှာ "test run နည်း" ကို ဘယ်နှနေရာမှာ ရေးထားလဲ ရှာပါ။ ကွဲနေလား။ တစ်နေရာ (ဒါမှမဟုတ် Makefile) ကို SSOT လုပ်ပါ။
2. Agent ကို README နဲ့ AGENTS.md ပဲ ပေးပြီး project ကို clone ကနေ test pass အထိ လုပ်ခိုင်းပါ။ ဘယ်မှာ ပိတ်မိလဲ။ Doc bug အဖြစ် ပြင်ပါ။
3. Runbook တစ်ခုကို staging မှာ စာအတိုင်း လိုက်လုပ်ကြည့်ပါ။ ဘယ်အဆင့်တွေ ဟောင်းနေလဲ။
## Sources

- Winters, T., Manshreck, T. & Wright, H. (eds.) (2020). [Software Engineering at Google, Chapter 10: Documentation](https://abseil.io/resources/swe-book/html/ch10.html). O'Reilly.
- [AGENTS.md](https://agents.md/) — open format for guiding coding agents.
