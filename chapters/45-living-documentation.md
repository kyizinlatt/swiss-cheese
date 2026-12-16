# အခန်း ၄၅ — Documentation ကို အသက်ရှင်အောင် ထားခြင်း: SSOT, docs-as-code

![Chapter 45 illustration](../assets/chapter-45-living-documentation.png)

> Deploy လုပ်နည်း —
>
> - Wiki မှာ တစ်မျိုး (2023)
> - README မှာ တစ်မျိုး (2024)
> - Slack pinned message မှာ တစ်မျိုး (2025)
> - Runbook မှာ တစ်မျိုး (ဘယ်တုန်းက မသိ)
> - AGENTS.md မှာ တစ်မျိုး (အသစ်ဆုံး — ဒါပေမဲ့ agent ကပဲ ဖတ်)
>
> ငါးခုလုံး နည်းနည်းစီ ကွာတယ်။ ဘယ်ဟာ မှန်လဲ။ ည ၂ နာရီ incident မှာ ဘယ်ဟာကို ဖွင့်မလဲ။

## ဒီအခန်းပြီးရင်

- Documentation ပျက်တဲ့ ပုံစံ (ထပ်, ဟောင်း, ပျောက်) ကို သိမယ်။
- Single Source of Truth (SSOT) ကို လက်တွေ့ ချမှတ်တတ်မယ်။
- Docs-as-code နည်းနဲ့ documentation ကို code လို ထိန်းတတ်မယ်။
- လူအတွက် doc နဲ့ agent အတွက် instruction ကို တစ်နေရာတည်းက ထိန်းတတ်မယ်။

### 45.1 Documentation ကလည်း safety layer

Runbook (အခန်း ၃၆), rule (အခန်း ၄၁), design doc (အခန်း ၁၀), onboarding (အခန်း ၄၉), agent instruction (အခန်း ၁၈) — ဒါတွေ အကုန် documentation ပါ။ Documentation က **ခေါင်းထဲ မှတ်ထားစရာ မလိုအောင်** လုပ်ပေးတဲ့ အလွှာ — ဒါပေမဲ့ —

- **ဟောင်းနေတဲ့ doc** က doc မရှိတာထက် **ပိုဆိုး** နိုင်တယ် — ယုံကြည်မှု အပြည့်နဲ့ မှားတဲ့ command run (အခန်း ၃၆)
- **ထပ်နေတဲ့ doc** — ဘယ်ဟာ မှန်လဲ မသိ; တစ်ခုကို ပြင်ပြီး ကျန်တာ မပြင်
- **ပျောက်နေတဲ့ doc** — ရှိပေမဲ့ ရှာမတွေ့ = မရှိ

### 45.2 ပျက်ပုံ သုံးမျိုး

| ပုံစံ | အကြောင်း | ဆိုးကျိုး |
| --- | --- | --- |
| **ထပ် (duplication)** | နေရာ အများမှာ ရေး — wiki, README, Slack, agent file | ပြင်ရင် တစ်နေရာပဲ ပြင် → ကွဲ |
| **ဟောင်း (staleness)** | Code ပြောင်း, doc မပြောင်း | မှားတဲ့ ညွှန်ကြားချက်ကို ယုံ |
| **ပျောက် (discoverability)** | ဘယ်မှာ ရှိလဲ မသိ | "ဘေးက လူကို မေး" — tribal knowledge (အခန်း ၄၉) |

ဒီ သုံးခု ဆက်စပ်တယ် — ရှာမတွေ့ရင် အသစ် ရေးတယ် (ထပ်) → တစ်ခုကို ပြင်ပြီး တစ်ခု မပြင် (ဟောင်း) → ဘယ်ဟာ ယုံရမလဲ မသိ → ဘေးက လူကို မေး။

### 45.3 Single Source of Truth (SSOT)

SSOT — အချက်အလက် တစ်ခုကို **တစ်နေရာတည်း** မှာ ရေးပြီး ကျန်နေရာတွေက **link** ပဲ လုပ်။

Google ရဲ့ *Software Engineering at Google* (ch. 10 Documentation) — ခေါင်းစဉ် တစ်ခုချင်းအတွက် **canonical document** (ပင်မ document) တစ်ခု သတ်မှတ်ပြီး ထပ်နေတာတွေကို ပေါင်း ဒါမှမဟုတ် deprecate လုပ်ဖို့ အကြံပြုတယ်။

လက်တွေ့ —

| အချက်အလက် | SSOT | ကျန်နေရာ |
| --- | --- | --- |
| Deploy လုပ်နည်း | `docs/deploy.md` (repo ထဲ) | Wiki → link; AGENTS.md → "ကြည့် docs/deploy.md"; Slack → link |
| Config တန်ဖိုး | Config schema (code) | Doc က schema ကနေ generate |
| API | OpenAPI spec | Doc site က spec ကနေ generate |
| Runbook | `runbooks/` (repo) | Alert ထဲ link (အခန်း ၃၄) |
| Team rule | `CONTRIBUTING.md` / `AGENTS.md` | Onboarding → link |

**အကောင်းဆုံး SSOT က code ကိုယ်တိုင်** — config schema, type, OpenAPI spec, test။ ဒါတွေက **မမှန်ရင် build fail** လို့ ဟောင်းဖို့ ခက်တယ်။ Doc ကို code ကနေ generate လုပ်နိုင်ရင် — ဟောင်းဖို့ မဖြစ်နိုင်တော့ဘူး။

### 45.4 Docs-as-code

Google SWE book ရဲ့ အဓိက အယူအဆ — **documentation ကို code လို ဆက်ဆံ** —

| Code လို | ဘယ်လို |
| --- | --- |
| **Version control** | Doc ကို repo ထဲ — Git history, `git blame` (အခန်း ၄၄ Chesterton) |
| **Owner** | Doc တိုင်းမှာ ပိုင်ရှင် |
| **Review** | Doc ပြောင်းလဲမှုကို PR နဲ့ review |
| **Bug tracking** | Doc ပြဿနာကို issue အဖြစ် |
| **Code နဲ့ အတူ ပြောင်း** | Code ပြောင်းရင် doc ကို **တူညီတဲ့ PR** မှာ ပြင် |

နောက်ဆုံး အချက်က အရေးအကြီးဆုံး — code နဲ့ doc ကို PR တစ်ခုတည်းမှာ ပြင်ရင် review က နှစ်ခုလုံးကို တစ်ပြိုင်နက် ကြည့်တယ်။ PR template (အခန်း ၂၂) မှာ "Doc ပြင်ပြီးပြီလား" checkbox ထည့်။

**Freshness** — Google SWE book က doc ရဲ့ owner နဲ့ **နောက်ဆုံး review ရက်** ကို မှတ်ပြီး ~၃ လ ထိမထားရင် reminder ပို့တဲ့ metadata ကို ဖော်ပြတယ်။

```markdown
---
owner: @platform-team
last_reviewed: 2026-10-01
---
# Deploy လုပ်နည်း
```

CI မှာ `last_reviewed` ၆ လ ကျော်ရင် warning — ဒါက guardrail (အခန်း ၄၂) — "doc ကို ခေတ်မီအောင် ထားပါ" rule ထက် ပိုခိုင်တယ်။

**Deprecate** — မလိုတော့တဲ့ doc ကို ဖြုတ် ဒါမှမဟုတ် "obsolete — ကြည့် X" လို့ မှတ်ပြီး လက်ရှိ အချက်အလက် ရှိရာကို ညွှန်။

### 45.5 Doc ကို စမ်းသပ်ခြင်း

Code ကို test လုပ်သလို doc ကိုလည်း —

- **Link check** — CI မှာ ပျက်နေတဲ့ link ရှာ (ဒီစာအုပ်ကိုယ်တိုင်လည်း commit တိုင်း link စစ်တယ်)
- **Code sample run** — Doc ထဲက command/code ကို CI မှာ တကယ် run (doctest, `mdx` test)
- **Runbook drill** — Game day (အခန်း ၃၆) မှာ runbook ကို တကယ် လိုက်လုပ်ကြည့် — ဘယ် အဆင့် မှားလဲ
- **လူသစ် test** — Onboarding (အခန်း ၄၉) — လူသစ်က doc ကို လိုက်လုပ်ပြီး ပိတ်မိတဲ့ နေရာကို doc bug အဖြစ် file
- **Agent test** — Agent ကို doc တစ်ခုတည်းနဲ့ task လုပ်ခိုင်း — agent ပိတ်မိရင် doc မှာ ချန်ထားတာ ရှိ

နောက်ဆုံး အချက် စိတ်ဝင်စားစရာ — agent က **ရေးထားတာကိုပဲ** သိတယ်။ လူသစ်ထက်တောင် tribal knowledge နည်းတယ်။ ဒါကြောင့် agent က doc ရဲ့ **အကောင်းဆုံး tester** ဖြစ်နိုင်တယ် — agent ပိတ်မိတဲ့ နေရာက လူသစ်လည်း ပိတ်မိမယ်။

### 45.6 လူ doc နဲ့ agent instruction — တစ်နေရာ

AGENTS.md က "agent အတွက် README" လို့ ဖော်ပြတဲ့ open format — build/test command, code style, testing, security သတိပြုချက် စတာတွေ ထည့်ဖို့ အကြံပြုတယ်။ Coding agent အများအပြားက ဖတ်တယ်။ Monorepo မှာ subproject တစ်ခုချင်း AGENTS.md ထားနိုင်ပြီး agent က **အနီးဆုံး** ဖိုင်ကို ဖတ်တယ်။

ပြဿနာ — AGENTS.md နဲ့ README, CONTRIBUTING, wiki က **ထပ်** လာတယ်။ "Test run နည်း" ကို README မှာ တစ်မျိုး၊ AGENTS.md မှာ တစ်မျိုး။ တစ်ခု ပြင်ပြီး တစ်ခု မပြင် — **လူ နဲ့ agent က မတူတဲ့ ညွှန်ကြားချက်** ကို လိုက်နာ။

ဖြေရှင်းနည်း —

| နည်း | ဘယ်လို |
| --- | --- |
| **Agent file က link လုပ်** | AGENTS.md — "Build/test: ကြည့် `CONTRIBUTING.md#testing`" (agent က ဖိုင်ကို ဖတ်နိုင်ရင်) |
| **Command ကို script ထဲ** | `make test`, `make check` — doc နှစ်ခုလုံးက command တစ်ကြောင်းတည်း; အသေးစိတ်က Makefile (SSOT = code) |
| **Agent-only အကြောင်းအရာ** | AGENTS.md မှာ agent အတွက်သာ သီးသန့် — "hook က X ကို တားတယ်", "handoff ပုံစံ" |
| **Global vs project** | Global (ကိုယ့် ကိုယ်ပိုင် အလေ့အထ) vs project (repo အလိုက်) — ထပ်မနေအောင် ခွဲ (အခန်း ၅၃) |

**"Command ကို script ထဲ"** က အကောင်းဆုံး — doc က "ဘာကို run ရမလဲ" ပဲ ပြော၊ "ဘယ်လို" က code ထဲ။ Code က ပြောင်းရင် doc မပြောင်းရ။ Agent ရော လူရော command တူတူ run။

### 45.7 Code agent ကို doc ထိန်းခိုင်း

Doc ထိန်းတာ ပျင်းစရာ — agent ရဲ့ အားသာချက်နဲ့ ကိုက်တယ် —

- **PR တိုင်း doc ပြင်ခိုင်း** — Instruction: "Behavior ပြောင်းရင် ဆက်စပ် doc ကို တူညီတဲ့ PR မှာ ပြင်"
- **ဟောင်းနေတာ ရှာခိုင်း** — "ဒီ doc ထဲက command တွေ ခုထိ အလုပ်လုပ်လား run ကြည့်"
- **ထပ်နေတာ ရှာခိုင်း** — "deploy အကြောင်း ရေးထားတဲ့ နေရာ အကုန် ရှာ၊ ကွဲနေတာ စာရင်းလုပ်"
- **Doc generate** — Schema/code ကနေ reference doc

သတိ — agent က doc ကို **ယုံကြည်ရ ပုံပေါ်အောင်** ရေးတယ်၊ မှန်/မမှန် မစစ်ဘဲ (အခန်း ၁၉ hallucination)။ Agent ရေးတဲ့ doc ထဲက command ကို run ကြည့်ပြီးမှ merge (အခန်း ၂၀)။

### 45.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| SSOT | Doc platform + canonical link | Repo `docs/` | Repo `docs/` + AGENTS.md |
| Docs-as-code | Owner, review, freshness metadata | PR template checkbox | Agent ကို PR တိုင်း doc ပြင်ခိုင်း |
| Test | Link check, sample run, runbook drill | Link check | Link check + agent test |
| Freshness | Auto reminder | Quarterly review | `last_reviewed` + CI warning |
| Agent/လူ | Shared script, agent-specific section | Makefile | Makefile + AGENTS.md က link |

## မှတ်ထားရန်

- Doc = safety layer — ဒါပေမဲ့ ဟောင်းနေတဲ့ doc က မရှိတာထက် ဆိုးနိုင်။
- ပျက်ပုံ — ထပ်, ဟောင်း, ပျောက်။
- SSOT — တစ်နေရာ, ကျန်တာ link။ အကောင်းဆုံး SSOT = code (schema, spec, Makefile)။
- Docs-as-code — version control, owner, review, issue, code နဲ့ PR တူ။ Freshness metadata + CI warning။
- Doc ကို test — link, sample, drill, လူသစ်, agent။ Agent = tribal knowledge မရှိတဲ့ အကောင်းဆုံး tester။
- AGENTS.md vs README — command ကို script ထဲ, agent file က link, agent-only ကိုသာ ထား။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project မှာ "test run နည်း" ကို ဘယ်နှနေရာမှာ ရေးထားလဲ ရှာပါ။ ကွဲနေလား။ တစ်နေရာ (ဒါမှမဟုတ် Makefile) ကို SSOT လုပ်ပါ။
2. Agent ကို README + AGENTS.md ပဲ ပေးပြီး "ဒီ project ကို clone ကနေ test pass ထိ" ခိုင်းပါ။ ဘယ်မှာ ပိတ်မိလဲ — doc bug အဖြစ် ပြင်ပါ။
3. Runbook တစ်ခုကို staging မှာ စာအတိုင်း လိုက်လုပ်ပါ။ ဘယ် အဆင့် ဟောင်းနေလဲ။

## Sources

- Winters, T., Manshreck, T. & Wright, H. (eds.) (2020). [Software Engineering at Google, Chapter 10: Documentation](https://abseil.io/resources/swe-book/html/ch10.html). O'Reilly.
- [AGENTS.md](https://agents.md/) — open format for guiding coding agents.
