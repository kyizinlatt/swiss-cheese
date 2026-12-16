# အခန်း ၁၀ — Design doc, RFC review နဲ့ ADR

![Chapter 10 illustration](../assets/chapter-10-design-decisions.png)

> — Developer အသစ် တစ်ယောက် code ကို ဖတ်ရင်း ထူးဆန်းတာ တစ်ခု တွေ့တယ်။ Order တွေ ကို database ထဲ တိုက်ရိုက် မရေးဘဲ queue တစ်ခု ကို အရင် ပို့ပြီး ခဏ နေမှ ရေးတယ်။ "ဒါ အလကား ရှုပ်ထွေး နေတာ" လို့ ထင်ပြီး queue ကို ဖြုတ်ပြီး တိုက်ရိုက် ရေးအောင် refactor လုပ်လိုက်တယ်။ Code ပို ရှင်းသွားတယ်၊ test တွေ pass တယ်၊ reviewer လည်း "ကောင်းတယ်" တဲ့။
>
> Black Friday ရောက်တော့ database ပြိုတယ်။ Queue က traffic တက်ချိန် database ကို ကာကွယ်ဖို့ ထည့်ထားတာ — နှစ်နှစ် အရင်က incident တစ်ခု ပြီးမှ။ အဲဒီ အကြောင်း ကို ဘယ်မှာမှ မရေးထားဘူး။ ရေးခဲ့တဲ့ သူ က ကုမ္ပဏီ က ထွက်သွားပြီ။

## ဒီအခန်းပြီးရင်

- **Design doc** (ဒီဇိုင်း စာတမ်း) က code မရေးခင် ဘယ် အမှား ကို ဖမ်းလဲ သိမယ်။
- **RFC review** (အကြံဉာဏ် တောင်းခံ ပြီး review) ကို team တစ်ခု အတွင်း ဘယ်လို လုပ်လဲ မြင်မယ်။
- **ADR** (Architecture Decision Record, ဗိသုကာ ဆုံးဖြတ်ချက် မှတ်တမ်း) က **အနာဂတ် ရဲ့ အမှား** ကို ဘယ်လို ကာကွယ်လဲ နားလည်မယ်။

### 10.1 Code မရေးခင် ဒီဇိုင်း ကို စစ်

အိမ် ဆောက်ရင် အုတ် မချခင် ပုံ ဆွဲတယ်။ ပုံ ပေါ်မှာ နံရံ ရွှေ့တာ ခဲဖျက် တစ်ချက် ပဲ။ အုတ် ချပြီးမှ ရွှေ့ရင် ဖြိုရ၊ ပြန်ဆောက်ရတယ်။

Software မှာ design doc က အိမ်ပုံ ပါ။ Google မှာ Malte Ubl က ဖော်ပြထားတဲ့ အတိုင်း design doc ရဲ့ အဓိက အကျိုး က — **ပြင်ရ ဈေးပေါ်တဲ့ အချိန် မှာ design ပြဿနာ ကို စောစော ဖမ်းတာ** ပါ။ အခန်း ၄ ရဲ့ ဘာသာ နဲ့ ဆိုရင် ဘောပင် ဆုံးဖြတ်ချက် (data model, service boundary, API) ကို ခဲတံ အဆင့် မှာ ပဲ ပြင်တာ။

Google design doc ရဲ့ ပုံမှန် အပိုင်း တွေ —

| အပိုင်း | ဘာ ရေးမလဲ | ဘယ် အမှား ကို ဖမ်းလဲ |
| --- | --- | --- |
| **Context and scope** | ဘာ ဆောက်မလဲ၊ ဘာလို့ | XY problem (အခန်း ၇) |
| **Goals / Non-goals** | ဘာ ရရမလဲ၊ ဘာ **မလုပ်** ဘူးလဲ | Scope creep (အခန်း ၁၄) |
| **Design** | System ပုံ, API, data, code နည်းနည်း | Logic, boundary အမှား |
| **Alternatives considered** | ဘာ တွေ စဉ်းစားခဲ့လဲ၊ ဘာလို့ မရွေးလဲ | Confirmation bias (အခန်း ၃) |
| **Cross-cutting concerns** | Security, privacy, observability | Absence error (အခန်း ၁) |

ဒီ ထဲက **alternatives considered** က အရေးအကြီးဆုံး တစ်ခု ပါ။ ကိုယ် ရွေးတဲ့ design ကို ကာကွယ်ဖို့ မဟုတ်ဘဲ **တခြား နည်း တွေ ကို တကယ် စဉ်းစား ခဲ့လား** ပြဖို့။ Alternative တစ်ခု မှ မရှိရင် ပထမ ဆုံး ခေါင်းထဲ ရောက်လာတဲ့ idea ကို ရွေးခဲ့တာ ဖြစ်နိုင်တယ်။

**Cross-cutting concerns** ကလည်း checklist လို အလုပ်လုပ်တယ်။ "Security" ဆိုတဲ့ ခေါင်းစဉ် အလွတ် ရှိနေရင် ဖြည့်ရမှာ ပေါ့။ Template မှာ မပါရင် မေ့သွားမယ် (lapse)။

**အရွယ်အစား** — Ubl အရ project ကြီး အတွက် စာမျက်နှာ ၁၀–၂၀၊ အလုပ် သေး အတွက် ၁–၃ မျက်နှာ "mini design doc"။ **ဘယ်အချိန် မရေးနဲ့** — အဖြေ က သိသာ နေရင်၊ trade-off မရှိဘဲ "ဒီလို လုပ်မယ်" စာရင်း ပဲ ဖြစ်နေရင်၊ prototype နဲ့ စမ်းကြည့်တာ က ပိုမြန်ပြီး ပိုသင်ယူ ရမယ် ဆိုရင်။

### 10.2 RFC — အားလုံး ကို အကြံဉာဏ် တောင်း

**RFC** (Request for Comments) ဆိုတာ မူလ က Internet စံ (HTTP, TCP/IP) တွေ ကို ရေးတဲ့ ပုံစံ ကနေ လာတယ်။ ကုမ္ပဏီ တွေ မှာ design doc ကို **ကျယ်ကျယ် ပြန့်ပြန့် review ခံ** တဲ့ process ကို ခေါ်တယ်။

Uber မှာ Gergely Orosz ရေးခဲ့တဲ့ အတိုင်း engineer တွေ ထောင်ချီ ရှိလာတဲ့ အခါ RFC process က —

- Design ကို **တာဝန်ရှိသူ အားလုံး** (ထိခိုက်မယ့် team, security, infrastructure) မြင်အောင် လုပ်တယ်။
- "ဒါ ကျွန်တော် တို့ team မှာ လုပ်ပြီးသား" ဆိုတာ စောစော သိရတယ် (prior art, အခန်း ၁၄)။
- ဆုံးဖြတ်ချက် ကို **ရေးထား** လို့ နောက်မှ ပြန်ကြည့် နိုင်တယ်။

**RFC ရဲ့ အန္တရာယ်** — Process ကြီးလာရင် —

- လူ အများကြီး comment ပေးပြီး ဘယ်သူ မှ **ဆုံးဖြတ်** မပေးဘူး (diffusion of responsibility, အခန်း ၁)။ RFC တိုင်း မှာ **ဆုံးဖြတ်သူ တစ်ယောက်** (DRI, အခန်း ၄၇) နာမည် ပါရမယ်။
- Review က "ဘာ ညံ့လဲ" ကို ပဲ ရှာပြီး "ဘာ အရေးကြီးလဲ" ကို မခွဲဘူး။ Comment တိုင်း က **blocker** (မဖြေရှင်းဘဲ မသွားရ) လား **suggestion** (ဖြေရှင်းရင် ကောင်း) လား ရှင်းရမယ်။
- RFC ကို approve ပြီး **ဘယ်တော့မှ ပြန်မကြည့်** ဘူး။ Code က design နဲ့ လွဲသွားပေမဲ့ doc က update မဖြစ်ဘူး (work-as-imagined vs work-as-done, အခန်း ၅)။

### 10.3 ADR — ဆုံးဖြတ်ချက် ကို မှတ်ထား

ပွဲဦး scene ရဲ့ ပြဿနာ က design doc မရှိလို့ မဟုတ်ဘူး (ရှိခဲ့ရင်တောင် ဘယ်မှာ ရှိမှန်း မသိ)။ **"ဘာလို့"** ဆိုတာ code နား မှာ မရှိလို့ ပါ။

2011 မှာ Michael Nygard က **Architecture Decision Record (ADR)** ကို အဆိုပြုခဲ့တယ်။ သူ ဖြေရှင်းချင်တဲ့ ပြဿနာ က — လူ အသစ် တွေ က အရင် ဆုံးဖြတ်ချက် ရဲ့ အကြောင်း ကို မသိတဲ့ အခါ **ရွေးစရာ နှစ်ခု ပဲ** ကျန်တယ် —

1. **မျက်စိ မှိတ် လက်ခံ** — နားမလည်ပေမဲ့ မထိရဲဘူး။ အကြောင်းရင်း မရှိတော့တဲ့ ဆုံးဖြတ်ချက် ဟောင်း တွေ ဆက်ရှိနေတယ်။
2. **မျက်စိ မှိတ် ပြောင်း** — နားမလည်ဘဲ ပြောင်းလိုက်တယ်။ ပွဲဦး scene လို ပြဿနာ ပြန်ပေါ်တယ်။

ADR က ဆုံးဖြတ်ချက် တစ်ခု ကို **တစ်မျက်နှာ နှစ်မျက်နှာ** နဲ့ မှတ်တယ် —

```markdown
# ADR-007: Order ရေးတာ ကို queue ကနေ ဖြတ်မယ်

## Status
Accepted (2024-03-12)

## Context
Black Friday 2023 မှာ order traffic ၂၀ ဆ တက်ပြီး database connection
ကုန်လို့ checkout ၄၀ မိနစ် ပျက်ခဲ့တယ် (incident #142)။

## Decision
Order ကို database ထဲ တိုက်ရိုက် မရေးဘဲ queue ကို အရင် ပို့ပြီး
worker က တစ်စက္ကန့် ၅၀၀ ထက် မပိုဘဲ ရေးမယ်။

## Consequences
+ Traffic တက်ရင် database မပြို။ Order နောက်ကျရုံ ပဲ။
- Order confirm ဖြစ်ဖို့ စက္ကန့် အနည်းငယ် ကြာနိုင်။
- Queue ကို monitor လုပ်ရမယ်။
```

Nygard ရဲ့ rule တချို့ —

- **Repository ထဲမှာ** code နဲ့ အတူ ထား (`docs/adr/` လို)။ Wiki မှာ ထားရင် ပျောက်တယ်။
- **နံပါတ် စဉ်** နဲ့ ထား၊ နံပါတ် ကို **ဘယ်တော့မှ ပြန်မသုံးနဲ့**။
- ဆုံးဖြတ်ချက် ပြောင်းရင် ADR ဟောင်း ကို **မဖျက်နဲ့** — "Superseded by ADR-015" လို့ status ပြောင်း။ ဘာလို့ ပြောင်းခဲ့လဲ ဆိုတဲ့ ရာဇဝင် က ကိုယ်တိုင် တန်ဖိုး ရှိတယ်။
- **တို** ထား၊ စာပိုဒ် အပြည့် နဲ့ ရေး။

ပွဲဦး scene မှာ ADR-007 ရှိခဲ့ရင် developer အသစ် က queue ကို ဖြုတ်ခင် "ဒါ ဘာလို့ ရှိတာလဲ" ရှာရင် တွေ့မှာ။ Code ထဲ မှာ comment တစ်ကြောင်း (`// See ADR-007`) ရှိရင် ပိုကောင်း။

### 10.4 Code agent ခေတ် မှာ ADR

ADR က agent ခေတ် မှာ **ပိုအရေးကြီး** လာတယ်။

- Agent က code ကို refactor လုပ်ရင် "ဒါ အလကား ရှုပ်ထွေး နေတာ" လို့ ပွဲဦး scene ရဲ့ developer လို ထင်နိုင်တယ်။ Agent က **ပိုမြန်မြန်**၊ **ပိုယုံကြည်မှု ရှိရှိ** ဖြုတ်ပစ်မယ်။
- Agent မှာ "ဒီ code ကို ဘယ်သူ ရေးခဲ့လဲ၊ သွားမေးမယ်" ဆိုတဲ့ ရွေးစရာ မရှိဘူး။ **ရေးထားတာ ပဲ** ရှိတယ်။
- ဒါကြောင့် ADR (နဲ့ ADR ကို ညွှန်တဲ့ code comment) က agent အတွက် **ခေါင်းထဲက အသိ** (tacit knowledge, အခန်း ၅) ကို ပေးတဲ့ လမ်း ပါ။

လက်တွေ့ —

- Agent instruction file (AGENTS.md / CLAUDE.md) ထဲမှာ "Architecture ပြောင်းရင် `docs/adr/` ကို အရင် ဖတ်ပါ" လို့ ထည့်။
- Agent ကို design ဆုံးဖြတ်ချက် ချခိုင်းပြီးရင် ADR draft ရေးခိုင်း — ဒါပေမဲ့ **Context** အပိုင်း ကို ကိုယ်တိုင် စစ် (agent က incident #142 ကို မသိဘူး)။
- ADR ဟောင်း နဲ့ ဆန့်ကျင်တဲ့ change ကို agent လုပ်ရင် ရပ်ပြီး မေးခိုင်း။

### 10.5 Design review ကို ထိရောက် အောင်

Design doc ရှိရုံ နဲ့ မလုံလောက်ဘူး။ Review လုပ်ပုံ က အရေးကြီးတယ် —

- **စာ ဖတ်ပြီးမှ meeting** (အခန်း ၈ ရဲ့ study hall)။
- **မေးခွန်း ကောင်း တွေ** —
  - "ဒါ မှားရင် ဘယ်လို သိမလဲ" (observability)
  - "ပြန်ရုတ်ချင်ရင် ဘယ်လို လုပ်မလဲ" (reversibility, အခန်း ၄)
  - "၁၀ ဆ scale ဖြစ်ရင် ဘာ ကျိုးမလဲ"
  - "ဘယ်သူ့ data ကို ဘယ်သူ မြင်နိုင်လဲ" (privacy)
  - "Alternatives မှာ ပိုရိုးရှင်းတဲ့ ဟာ ဘာလို့ မရွေးလဲ"
- **Pre-mortem** (အခန်း ၉) ကို design review ထဲ ထည့်။
- **Blocker vs suggestion** ကို ခွဲ။ ဘာ ကြောင့် blocker လဲ ဆိုတာ "ဒါ ဘာ ကို ချိုးဖောက် လဲ" (requirement, security policy, ADR) နဲ့ ပြ။

### 10.6 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Design doc | Template, ၁၀–၂၀ မျက်နှာ | ၁–၃ မျက်နှာ mini | Plan file ထဲ section တစ်ခု |
| Review | RFC, architecture review board | Tech lead + ထိခိုက်တဲ့ သူ | Agent ကို "alternative ၃ ခု + အားနည်းချက်" ခိုင်း, နောက်နေ့ ပြန်ဖတ် |
| ADR | Repo တိုင်း မှာ `docs/adr/` | အဓိက ဆုံးဖြတ်ချက် တွေ ပဲ | "Locked decisions" ဖိုင် တစ်ခု, code comment က ညွှန် |
| အန္တရာယ် | Process နှေး, doc ဟောင်း | ရေးဖို့ အချိန် မရှိ | ကိုယ့် ခေါင်းထဲ ပဲ ရှိ — agent က မသိ |

## မှတ်ထားရန်

- **Design doc** — ပြင်ရ ဈေးပေါ်တဲ့ အချိန် မှာ design ကို စစ်။ **Alternatives considered** နဲ့ **non-goals** ကို မကျော်နဲ့။
- **RFC** — ထိခိုက်တဲ့ သူ အားလုံး ကို မြင်စေ၊ ဒါပေမဲ့ **ဆုံးဖြတ်သူ တစ်ယောက်** ရှိရမယ်။ Blocker vs suggestion ခွဲ။
- **ADR** — "ဘာလို့" ကို code နား မှာ မှတ်။ မျက်စိ မှိတ် လက်ခံ / မျက်စိ မှိတ် ပြောင်း ကို ကာကွယ်။ ဟောင်း ကို မဖျက်နဲ့၊ superseded လုပ်။
- Agent က ရေးထားတာ ပဲ သိတယ်။ ADR က agent ကို ခေါင်းထဲက အသိ ပေးတဲ့ လမ်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

ကိုယ့် codebase ထဲက "ဒါ ဘာလို့ ဒီလို လုပ်ထားတာလဲ" လို့ တစ်ခါ တစ်ခါ မေးခံရတဲ့ (ဒါမှမဟုတ် ကိုယ့်ကိုယ်ကို မေးမိတဲ့) နေရာ တစ်ခု ကို ရှာပါ။

1. အဲဒီ ဆုံးဖြတ်ချက် အတွက် ADR တစ်ခု ရေးပါ — Context, Decision, Consequences။ ၁၅ မိနစ် ထက် မပိုစေနဲ့။
2. Context ကို မသိရင် (မှတ်မိသူ မရှိရင်) — "Context: မသိ။ ဖြုတ်ခင် ___ ကို စစ်ပါ" လို့ ရေးပါ။ ဒါလည်း အသုံးဝင်တယ်။
3. Code ထဲမှာ `// See docs/adr/NNN` comment ထည့်ပါ။
4. Agent ကို ဒီ code ကို "ရိုးရှင်းအောင် refactor လုပ်ပါ" လို့ ခိုင်းကြည့်ပါ။ ADR ကို ဖတ်ပြီး ရပ်လား၊ ဖြုတ်ပစ်လား။

## Sources

- Ubl, M. (2020). [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/). Industrial Empathy.
- Orosz, G. [Scaling Engineering Teams via RFCs: Writing Things Down](https://blog.pragmaticengineer.com/scaling-engineering-teams-via-writing-things-down-rfcs/). The Pragmatic Engineer.
- Nygard, M. (2011). [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions). Cognitect.
- Fowler, M. [Architecture Decision Record](https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html)။
