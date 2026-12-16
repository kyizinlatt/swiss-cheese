# အခန်း ၅၂ — Cost of safety: ကာကွယ်မှု များလွန်းရင်လည်း အမှားဖြစ်တယ်

![Chapter 52 illustration](../assets/chapter-52-safety-cost.png)

> Production မှာ payment ပျက်နေတယ်။ ပြင်နည်း သိပြီ — config တစ်ကြောင်း။
>
> ဒါပေမဲ့ —
>
> - Change ticket ဖွင့်ရမယ် (၁၅ မိနစ်)
> - Approver ၂ ယောက် — တစ်ယောက်က ခွင့်ယူထား
> - CI pipeline — ၄၀ မိနစ်
> - Change freeze ကာလ — VP ခွင့်ပြုချက် လို
>
> ပြင်ဖို့ တစ်မိနစ်။ ပြင်ခွင့် ရဖို့ နှစ်နာရီ။ အဲဒီ နှစ်နာရီအတွင်း customer ထောင်ချီ ငွေပေးလို့ မရဘူး။
>
> Postmortem မှာ မေးခွန်း — "ကာကွယ်မှု တွေက ဘယ်သူ့ကို ကာကွယ်နေတာလဲ"။

## ဒီအခန်းပြီးရင်

- Safety layer ကိုယ်တိုင်က အမှား ဖြစ်စေတဲ့ ပုံစံတွေကို သိမယ်။
- "Speed vs safety" ဆိုတာ အမြဲ trade-off မဟုတ်ကြောင်း နားလည်မယ်။
- ကာကွယ်မှု ပမာဏကို risk နဲ့ ဘယ်လို ချိန်မလဲ ဆုံးဖြတ်တတ်မယ်။
- Agent workflow မှာ ကာကွယ်မှု များလွန်းတဲ့ လက္ခဏာကို မြင်မယ်။

### 52.1 ဒီ စာအုပ်ရဲ့ အန္တရာယ်

အခန်း ၅၁ ခန်းလုံး layer ထပ်ဖို့ ပြောခဲ့တယ်။ ဒီ စာအုပ်ကို ဖတ်ပြီး layer **ကုန်သမျှ** ထည့်ရင် — အပေါ်က scene ရောက်မယ်။

Layer တိုင်းမှာ **ကုန်ကျစရိတ်** ရှိတယ်၊ ပြီးတော့ အဲဒီ ကုန်ကျစရိတ် အချို့က **safety ကိုယ်တိုင်ကို** ထိခိုက်တယ် —

| Layer များလွန်းရင် | ဘာ ဖြစ်လဲ | အခန်း |
| --- | --- | --- |
| Approval များ | Approval fatigue → rubber-stamp | ၁, ၂၃ |
| Alert များ | Alert fatigue → တကယ့် alert ကို လွတ် | ၁, ၃၄ |
| Process နှေး | Batch ကြီး → change တစ်ခုစီ risk မြင့် | ၁၅, ၃၃ |
| Process ကျော်ရ ခက် | Workaround, shadow process → မြင်ရ မရ | ၄၁, ၄၃ |
| Rule များ | Rule debt → အရေးကြီးတဲ့ rule ကို မမြင် | ၄၄ |
| Incident မှာ process | ပြင်ဖို့ နှေး → impact ကြီး | ၃၁, ၃၆ |
| Agent rule များ | Instruction လိုက်နိုင်မှု ကျ | ၁၈ |

ဆိုလိုတာ — **safety layer တစ်ခုစီမှာ အပေါက် ရှိသလို layer များလွန်းတာ ကိုယ်တိုင်က အပေါက် ဖောက်တယ်**။

### 52.2 Speed နဲ့ stability — trade-off မဟုတ်

"ပိုမြန်ရင် ပိုပျက်မယ်" လို့ ထင်ကြတယ်။ DORA research က ဒီ ယူဆချက်ကို ဆန့်ကျင်တယ် —

> "DORA's research has repeatedly demonstrated that speed and stability are not tradeoffs."

ထိပ်တန်း performer တွေက metric အားလုံးမှာ ကောင်းပြီး အနိမ့်ဆုံး performer တွေက အားလုံးမှာ ညံ့တယ်လို့ ဆိုတယ်။

ဘာလို့လဲ — ဒီ စာအုပ်ရဲ့ အယူအဆတွေနဲ့ ရှင်းရင် —

- **Batch သေး** (အခန်း ၁၅) — မြန်မြန် ထုတ်တာက change တစ်ခုစီ သေးစေတယ် → ပျက်ရင် blast radius သေး၊ ဘာ ပျက်လဲ ရှာလွယ်၊ rollback လွယ်။
- **Automation** (အခန်း ၂၅, ၂၉) — မြန်စေသလို လူ့ အမှားကိုလည်း ဖယ်တယ်။
- **Feedback မြန်** — ပျက်တာကို မြန်မြန် သိ၊ မြန်မြန် ပြင် (အခန်း ၃၁, ၃၄)။

ဒါပေမဲ့ သတိ — ဒါက **correlation** (ဆက်စပ်မှု)။ "မြန်အောင် လုပ်လိုက်ရင် အလိုလို stable ဖြစ်မယ်" လို့ မဆိုလိုဘူး။ မြန်ပြီး stable ဖြစ်တဲ့ အဖွဲ့တွေမှာ **အဲဒီ နှစ်ခုလုံးကို ဖြစ်စေတဲ့ practice** (small batch, automation, test) ရှိတယ်။ Test, pipeline မရှိဘဲ ပိုမြန်အောင် တွန်းရင် ပိုပျက်မှာပဲ။

### 52.3 100% က မှားတဲ့ ပန်းတိုင်

Google SRE book ရဲ့ "Embracing Risk" အခန်းက —

- **"100% is probably never the right reliability target"**
- Reliability တစ်ဆင့် တိုးဖို့ ကုန်ကျစရိတ်က အရင် အဆင့်ထက် **အဆ ၁၀၀ လောက်** ပိုနိုင်တယ်။
- User တွေက reliability အလွန်မြင့်တာနဲ့ အဆမတန် မြင့်တာကို **မခွဲခြားနိုင်** တတ်ဘူး — သူတို့ ဖုန်း၊ wifi က အရင် ပျက်တယ်။

**Error budget** (အခန်း ၃၄) က ဒီ trade-off ကို **ဒေတာနဲ့** ဆုံးဖြတ်ပေးတယ် —

- Budget ကျန်သေးရင် — မြန်မြန် ထုတ်၊ စမ်း၊ risk ယူ
- Budget ကုန်ရင် — release ရပ်၊ reliability ကို အာရုံစိုက်

ဒါက "safety လုံလောက်ပြီလား" ကို ခံစားချက် (ဒါမှမဟုတ် အရင်ဆုံး ကျယ်ကျယ် အော်တဲ့ လူ) နဲ့ မဆုံးဖြတ်ဘဲ **ကြိုသဘောတူထားတဲ့ နံပါတ်** နဲ့ ဆုံးဖြတ်တာ။

### 52.4 ETTO — အမြဲ ချိန်ညှိနေရ

Hollnagel ရဲ့ ETTO (Efficiency-Thoroughness Trade-Off — အခန်း ၅) — အချိန်နဲ့ အရင်းအမြစ် အမြဲ အကန့်အသတ်ရှိလို့ လူတိုင်း မြန်မှုနဲ့ သေချာမှု ကြား **အမြဲ** ချိန်ညှိနေရတယ်။

ဒီ အခန်းရဲ့ အဓိက အချက် — ချိန်ညှိမှုကို **ဖျောက်လို့ မရဘူး**။ ရွေးလို့ ရတာက —

| | ချိန်ညှိမှုကို လူ တစ်ဦးချင်း ဖိအားအောက် လုပ် | ချိန်ညှိမှုကို ကြိုတင် ဒီဇိုင်းထဲ ထည့် |
| --- | --- | --- |
| ဘယ်အချိန် | Deadline နေ့, ည ၃ နာရီ | အေးအေးဆေးဆေး ရှိချိန် |
| ဘယ်သူ | ပင်ပန်းနေတဲ့ engineer | အဖွဲ့ — ဒါမှမဟုတ် ကိုယ် (အေးဆေးချိန်) |
| ရလဒ် | တစ်ခါ တစ်မျိုး, မမြင်ရ | တသမတ်တည်း, မြင်ရ |
| ဥပမာ | "ဒီတစ်ခါ test ကျော်လိုက်မယ်" | "ခဲတံ change ကို CI ပဲ; တက်တူး ကို checklist + တစ်ည" |

### 52.5 Risk နဲ့ ချိန်ခြင်း

ကာကွယ်မှု တစ်ခု ထည့်သင့်လား — ကြမ်းကြမ်း စဉ်းစားနည်း —

```text
ထည့်သင့် ≈  (ဖြစ်နိုင်ခြေ × ဖြစ်ရင် ဆုံးရှုံးမှု × ဒီ layer ဖမ်းနိုင်ခြေ)
          >  (layer ရဲ့ ကုန်ကျစရိတ် + layer က ဖန်တီးတဲ့ risk အသစ်)
```

နံပါတ် အတိအကျ ရဖို့ ခက်ပေမဲ့ ညာဘက်ကို မေ့တတ်တာ ပြဿနာ —

- **Layer ရဲ့ ကုန်ကျစရိတ်** — အချိန်၊ လူ့ အာရုံ၊ ငွေ
- **Layer က ဖန်တီးတဲ့ risk** — fatigue, batch ကြီး, workaround, incident မှာ နှေး

**Reversibility** (ခဲတံ/ဘောပင်/တက်တူး — အခန်း ၄, ၁၁) က အလွယ်ဆုံး ချိန်ခွင်ပါ —

| | ခဲတံ | ဘောပင် | တက်တူး |
| --- | --- | --- | --- |
| ဆုံးရှုံးမှု | သေး — ပြန်ရုတ် | အလယ် | ကြီး — ပြန်မရ |
| ကာကွယ်မှု | **ပေါ့** — CI, auto | အလယ် | **လေး** — checklist, ၂ ယောက်, စောင့် |
| များလွန်းတဲ့ လက္ခဏာ | UI text ပြင်ဖို့ approval ၂ ခု | — | — |
| နည်းလွန်းတဲ့ လက္ခဏာ | — | — | `DROP TABLE` ကို CI pass ရုံနဲ့ |

Team အများစုရဲ့ ပြဿနာ — process **တစ်မျိုးတည်း** နဲ့ change အားလုံး ကိုင်လို့ ခဲတံ change မှာ လေးလွန်းပြီး တက်တူး change မှာ ပေါ့လွန်းတယ် (အခန်း ၄)။

### 52.6 အရေးပေါ် လမ်း (break-glass)

အပေါ်က scene ရဲ့ ပြဿနာ — **ပုံမှန် process ကို incident မှာပါ သုံး** တာ။

Break-glass (မှန်ခွဲ) လမ်း — အရေးပေါ်မှာ ပုံမှန် control ကို **မှတ်တမ်း တင်ပြီး** ကျော်ခွင့် (အခန်း ၁၇) —

- **ကျော်လို့ ရ** — approval တစ်ယောက်, ဒါမှမဟုတ် incident commander ခွင့်ပြုချက်
- **မှတ်တမ်း အပြည့်** — ဘယ်သူ, ဘာ, ဘာလို့, ဘယ်အချိန်
- **နောက်မှ review** — break-glass သုံးတိုင်း postmortem ထဲ ပါ
- **အသုံး များရင် signal** — break-glass ကို မကြာခဏ သုံးရရင် ပုံမှန် process က လေးလွန်းတယ် (ဒါမှမဟုတ် incident များလွန်းတယ်)

Rollback ကို break-glass မလိုအောင် **ပုံမှန် လမ်းကနေ မြန်မြန်** လုပ်လို့ ရအောင် ဒီဇိုင်းဆွဲတာ အကောင်းဆုံး (အခန်း ၃၁) — ပြန်ရုတ်တာ က ပြင်တာထက် အမြဲ risk နည်းလို့။

### 52.7 ကာကွယ်မှု များလွန်းတဲ့ လက္ခဏာ

| လက္ခဏာ | ဘာကို ပြလဲ |
| --- | --- |
| Approval ကို ၁ မိနစ်အတွင်း ပေး (ဖတ်ချိန် မရှိ) | Approval က ritual — ဖယ်၊ ဒါမှမဟုတ် risk-based ပြောင်း |
| Alert/warning ကို "dismiss all" | Signal-to-noise နိမ့် |
| Break-glass ကို အပတ်တိုင်း သုံး | ပုံမှန် process လေးလွန်း |
| "Process ကို ကျော်ပြီး ..." ဆိုတဲ့ နည်း Slack မှာ ပျံ့ | Shadow process — normalization of deviance (အခန်း ၄၃) |
| Deploy frequency ကျ, release ကြီးလာ | Batch ကြီး |
| ဘယ်သူမှ "ဒီ rule ဘာလို့ ရှိလဲ" မဖြေနိုင် | Rule debt (အခန်း ၄၄) |
| Engineer က "ဒီ process ကြောင့် ပြင်ချင်စိတ် မရှိ" | Small fix တွေ မလုပ်တော့ — latent condition များ |

နောက်ဆုံး အတန်း အရေးကြီးတယ် — process လေးလွန်းရင် **သေးသေးလေး ပြင်ရမယ့် အရာတွေကို မပြင်တော့ဘူး**။ Typo, warning, flaky test — "ticket ဖွင့်ရမှာ ပျင်းလို့" — ပြီးတော့ ဒါတွေ စုလာတယ်။

### 52.8 Agent workflow မှာ

Agent အတွက် ကာကွယ်မှု များလွန်းတာ ပုံစံ —

- **Permission prompt များလွန်း** (အခန်း ၁၈) — "Allow?" ကို ၅၀ ကြိမ် နှိပ်ရရင် ၅၁ ကြိမ်မြောက်ကို မဖတ်ဘဲ နှိပ် — approval fatigue။ ပိုဆိုးတာ — စိတ်ပျက်ပြီး permission **အကုန် ပိတ်** (skip all) လိုက်တယ်။ Layer များလွန်းလို့ layer **သုည** ဖြစ်သွားတာ။
- **AGENTS.md ရှည်လွန်း** — Instruction များလေ လိုက်နိုင်မှု ကျလေ (Jaroslawicz 2025 — အခန်း ၁၈)။ အရေးကြီးတဲ့ rule ၅ ခု ကို မနည်း ၂၀၀ ထဲ မြှုပ်ထား။
- **Sandbox တင်းလွန်း** — Agent က test run လို့ မရလို့ "test ကို skip" ဖြစ်သွား၊ ဒါမှမဟုတ် ကိုယ်က agent အလုပ်ကို sandbox ပြင်ပ လက်နဲ့ လုပ်။
- **AI reviewer ဆူညံ** (အခန်း ၂၆) — Comment ၃၀ ထဲ အသုံးဝင်တာ ၂ ခု — ကျန်တာ မဖတ်တော့။

ပြင်နည်း — **ခဲတံ action ကို အလိုအလျောက် ခွင့်ပြု၊ တက်တူး action မှာပဲ မေး**။ Read, test run, lint — ခွင့်ပြု။ `rm -rf`, `git push --force`, prod DB, secret — မေး (ဒါမှမဟုတ် တား)။ Prompt နည်းလေ ကျန်တဲ့ prompt ကို ဖတ်လေ။

### 52.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| အများဆုံး မှား | များလွန်း — CAB, freeze, approval | နည်းလွန်း — backup, prod access | နှစ်မျိုးလုံး — permission skip all **သို့မဟုတ်** prompt ၅၀ |
| ချိန်ခွင် | Error budget, risk tier | Reversibility | Reversibility + ကိုယ့် အချိန် |
| Break-glass | Formal, audited | IC ခွင့်ပြုချက် | မှတ်တမ်း + နောက်နေ့ review |
| များလွန်း signal | Deploy frequency ကျ, shadow process | Founder က "process ကြောင့် နှေး" | Permission ကို ပိတ်ချင်စိတ် |

## မှတ်ထားရန်

- Layer တိုင်းမှာ ကုန်ကျစရိတ် ရှိ — အချို့က safety ကိုယ်တိုင်ကို ထိ (fatigue, batch ကြီး, workaround)။
- DORA — speed နဲ့ stability က trade-off မဟုတ်; နှစ်ခုလုံးကို ဖြစ်စေတဲ့ practice (small batch, automation) ရှိလို့။
- 100% က မှားတဲ့ ပန်းတိုင်။ Error budget နဲ့ ဒေတာ အခြေခံ ဆုံးဖြတ်။
- ETTO ကို ဖျောက်လို့ မရ — ဖိအားအောက် တစ်ဦးချင်း မဟုတ်ဘဲ ကြိုတင် ဒီဇိုင်းထဲ ထည့်။
- Reversibility နဲ့ ချိန် — ခဲတံ ပေါ့, တက်တူး လေး။ Process တစ်မျိုးတည်း မသုံးနဲ့။
- Break-glass — ကျော်လို့ရ, မှတ်တမ်း, review; အသုံးများရင် process လေးလွန်း signal။
- Agent — prompt နည်းလေ ဖတ်လေ; ခဲတံ auto, တက်တူး မေး။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် process ထဲက "ဒီ step ဘာ အမှားကို ဖမ်းခဲ့ဖူးလဲ" ကို မဖြေနိုင်တဲ့ step တစ်ခု ရှာပါ။ ဖယ်ရင် ဘာ ဖြစ်မလဲ (Chesterton's fence — အခန်း ၄၄) စဉ်းစားပြီး ဆုံးဖြတ်ပါ။
2. Production fix တစ်ကြောင်း ကို ပုံမှန် process နဲ့ ထုတ်ရင် ဘယ်လောက် ကြာလဲ တိုင်းပါ။ Incident မှာ အဲဒီ အချိန် လက်ခံနိုင်လား။
3. Agent session တစ်ခုမှာ permission prompt ဘယ်နှခု ပေါ်လဲ ရေတွက်ပါ။ ဘယ်ဟာတွေကို auto-allow လုပ်လို့ ရလဲ၊ ဘယ်ဟာ တကယ် မေးသင့်လဲ ခွဲပါ။

## Sources

- DORA. [DORA's software delivery metrics: the four keys](https://dora.dev/guides/dora-metrics-four-keys/).
- Alvidrez, M. (2016). [Embracing Risk](https://sre.google/sre-book/embracing-risk/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Hollnagel, E. (2009). *The ETTO Principle: Efficiency-Thoroughness Trade-Off*. Ashgate. အကျဉ်း: [Wikipedia](https://en.wikipedia.org/wiki/Efficiency%E2%80%93thoroughness_trade-off_principle)။
- Jaroslawicz, D. et al. (2025). [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) arXiv:2507.11538.
