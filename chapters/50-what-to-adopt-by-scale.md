# အခန်း ၅၀ — Big company vs startup vs one-man team: ဘယ်ဟာ ယူသင့်၊ ဘယ်ဟာ မယူသင့်

![Chapter 50 illustration](../assets/chapter-50-team-scale.png)

> Startup တစ်ခုရဲ့ CTO က ကုမ္ပဏီကြီး တစ်ခုက ပြောင်းလာတယ်။ ပထမ လမှာ —
>
> - PR တိုင်း approve ၂ ယောက်
> - Deploy တိုင်း change ticket
> - အပတ်စဉ် CAB meeting
> - Feature တိုင်း ၁၀ မျက်နှာ design doc
>
> Engineer ၆ ယောက်ပဲ ရှိတယ်။ သုံးလ ကြာတော့ deploy က တစ်ရက် ၅ ကြိမ်ကနေ တစ်ပတ် တစ်ကြိမ် ဖြစ်သွားတယ်။ Release တစ်ခုစီ ကြီးလာတယ်။ Incident ပိုများလာတယ်။
>
> သူ ပြောတယ် — "ဟိုမှာ အလုပ်ဖြစ်တာပဲ။ ဘာလို့ ဒီမှာ မဖြစ်တာလဲ"။

## ဒီအခန်းပြီးရင်

- တခြား အဖွဲ့ရဲ့ practice ကို ကူးတဲ့အခါ **"ဘာ"** ထက် **"ဘာလို့"** ကို ကူးတတ်မယ်။
- Practice တစ်ခုကို ယူမလား၊ ပြင်ယူမလား၊ မယူဘူးလား ဆုံးဖြတ်တဲ့ မေးခွန်းတွေ ရမယ်။
- အရွယ်အစား သုံးမျိုး တစ်ခုစီရဲ့ အားသာချက်ကို ကျန်နှစ်ခုက ဘယ်လို သင်ယူနိုင်လဲ မြင်မယ်။

### 50.1 Cargo cult — ပုံစံ ကူးပြီး လေယာဉ် မဆင်း

Richard Feynman က 1974 Caltech ဘွဲ့နှင်းသဘင် မိန့်ခွန်း "Cargo Cult Science" မှာ ဒီ ပုံကို ပြောခဲ့တယ် — ကျွန်းသားတွေက စစ်အတွင်း လေယာဉ်တွေ ပစ္စည်း သယ်လာတာ မြင်ဖူးလို့ ပြေးလမ်း လုပ်၊ ဘေးမှာ မီးဖို၊ သစ်သား နားကြပ် တပ်ထားတဲ့ လူ ထိုင်ဖို့ တဲ ဆောက်တယ် — "But it doesn't work. No airplanes land."

(Feynman ကိုယ်တိုင်က ဒါကို ဥပမာ အဖြစ် ပြောတာ — သမိုင်း အသေးစိတ် တိကျမှုအတွက် မဟုတ်ပါ။)

Software မှာ cargo cult —

| ကူးတာ (ပုံစံ) | ကျန်ခဲ့တာ (အနှစ်) |
| --- | --- |
| PR approve ၂ ယောက် | Reviewer က ဘာ စစ်ရမလဲ ဆိုတဲ့ ရည်ရွယ်ချက် (အခန်း ၂၃) |
| CAB meeting | Blast radius အလိုက် ခွဲခြားမှု (အခန်း ၃၃) |
| Design doc template | တစ်လမ်းသွား ဆုံးဖြတ်ချက်ကို ကြိုစဉ်းစားဖို့ (အခန်း ၁၀, ၁၁) |
| Postmortem template | Blameless ယဉ်ကျေးမှု (အခန်း ၃၇, ၄၆) |
| SRE on-call ratio | Load များရင် စနစ်ကို ပြင်တဲ့ feedback (အခန်း ၄၈) |

အပေါ်က CTO ရဲ့ ပြဿနာက — ကုမ္ပဏီကြီးမှာ အဲဒီ process တွေ ရှိတဲ့ **အကြောင်းရင်း** (team ရာနဲ့ချီ၊ system ကြား dependency၊ regulatory) က startup မှာ မရှိဘူး။ ပုံစံ ကူးလာပေမဲ့ ကုန်ကျစရိတ် (နှေး, batch ကြီး) ပဲ ပါလာတယ်။ DORA research ကလည်း heavyweight approval က change fail rate ကို လျှော့တဲ့ အထောက်အထား မတွေ့ဘဲ release ကို ကြီးစေတယ်လို့ ဆိုတယ် (အခန်း ၃၃)။

### 50.2 ကူးခင် မေးရမယ့် မေးခွန်း ငါးခု

Practice တစ်ခု ကို ယူချင်ရင် —

1. **ဒါ ဘယ် အမှားကို ဖမ်းဖို့လဲ** — အမှား အမျိုးအစား (အခန်း ၄) ကို နာမည်တပ်နိုင်လား။ မတပ်နိုင်ရင် ritual ဖြစ်နိုင်တယ်။
2. **ဒီ အမှား ကိုယ့်ဆီမှာ ဖြစ်ဖူးလား၊ ဖြစ်နိုင်လား** — Incident/near-miss data (အခန်း ၃၈) ထဲမှာ ရှိလား။
3. **ကိုယ့်ဆီမှာ ဒီ အပေါက်ကို ဖုံးထားတဲ့ layer ရှိပြီးလား** — Swiss cheese — အပေါက်တူ layer ထပ်တာ အကျိုး နည်း (အခန်း ၂)။
4. **ကုန်ကျစရိတ် ဘယ်လောက်လဲ** — အချိန်, လူ, ဖိအား, batch size (အခန်း ၅၂)။
5. **ဘယ်လို ပိုပေါ့တဲ့ ပုံစံ ရှိလဲ** — rule အစား guardrail, လူ အစား automation (အခန်း ၄၂)။

ဒီ မေးခွန်းတွေရဲ့ ရလဒ်က **ယူ / ပြင်ယူ / မယူ** သုံးမျိုး။

### 50.3 ကုမ္ပဏီကြီးဆီက — ယူ၊ ပြင်ယူ၊ မယူ

| Practice | ဆုံးဖြတ်ချက် | အကြောင်း |
| --- | --- | --- |
| Blameless postmortem | **ယူ** | ကုန်ကျစရိတ် နည်း၊ သင်ယူမှု အများကြီး (အခန်း ၃၇) |
| Staged rollout / feature flag | **ယူ** | Blast radius ကို ချုံ့; tool တွေ ဈေးပေါပြီ (အခန်း ၁၅, ၃၀) |
| CODEOWNERS / DRI | **ယူ** | Ownership ကို ရှင်းစေ; file တစ်ခုပဲ (အခန်း ၄၇) |
| Automated gate (CI) | **ယူ** | တစ်ခါ ဆောက်၊ အမြဲ အလုပ်လုပ် (အခန်း ၂၅) |
| Checklist (pre-deploy, migration) | **ယူ** | လေကြောင်း/ဆေးရုံ သက်သေ (အခန်း ၆) |
| Design doc / RFC | **ပြင်ယူ** | တစ်လမ်းသွား ဆုံးဖြတ်ချက်အတွက်ပဲ; ၁ မျက်နှာ (အခန်း ၁၀, ၁၁) |
| Incident command system | **ပြင်ယူ** | Role ကို ယူ (IC, comms), ceremony ကို ချုံ့ (အခန်း ၃၆) |
| SLO / error budget | **ပြင်ယူ** | User-facing path တစ်ခု နှစ်ခုအတွက် စ (အခန်း ၃၄) |
| Approve ၂ ယောက် | **ပြင်ယူ** | High-risk path (migration, auth, payment) အတွက်ပဲ |
| CAB / weekly change meeting | **မယူ** | Peer review + automation က ပိုထိရောက် (အခန်း ၃၃) |
| Change freeze ရှည် | **မယူ** | Batch ကြီး၊ freeze ပြီးမှ incident (အခန်း ၃၃) |
| ဘယ်သူမှ မဖတ်တဲ့ policy doc ထူထူ | **မယူ** | Rule debt (အခန်း ၄၄) |

### 50.4 Startup ဆီက — ကုမ္ပဏီကြီး သင်ယူနိုင်တာ

Startup တွေမှာ ကုမ္ပဏီကြီး အားကျရမယ့် အချက်တွေ ရှိတယ် —

| Startup အားသာချက် | ဘာလို့ safety အတွက် ကောင်းလဲ | ကုမ္ပဏီကြီး ဘယ်လို ယူမလဲ |
| --- | --- | --- |
| **Batch သေး, deploy မကြာခဏ** | Change တစ်ခုစီ blast radius သေး; ဘာ ပျက်လဲ ရှာလွယ် (အခန်း ၁၅) | Trunk-based, CAB ကို automation နဲ့ အစားထိုး |
| **Feedback loop တို** | Dev က prod ပြဿနာကို ကိုယ်တိုင် မြင် | "You build it, you run it" |
| **Hierarchy ပါး** | Junior က CTO ကို တိုက်ရိုက် ပြောရဲ (အခန်း ၄၆) | Skip-level, anonymous channel |
| **Rule နည်း** | Rule debt နည်း (အခန်း ၄၄) | Rule ကို expiry date နဲ့ |

Startup ရဲ့ အားနည်းချက် —

- **"နောက်မှ"** — test, backup, monitoring ကို "scale ဖြစ်မှ" လို့ ရွှေ့ — ပြီးတော့ data ပျောက်မှ သတိရ (အခန်း ၃၅)
- **Hero** — founder/early engineer တစ်ယောက် bus factor = 1 (အခန်း ၄၈, ၄၉)
- **ပြန်မရနိုင်တဲ့ အမှား ကို နှစ်လမ်းသွား လို ကိုင်** — "Move fast" ကို data migration, security မှာပါ သုံး (အခန်း ၁၁)

Startup အတွက် အဓိက စည်းမျဉ်း — **နှစ်လမ်းသွား ကို မြန်မြန်၊ တစ်လမ်းသွား ကို ဖြည်းဖြည်း**။ Backup restore test, prod data access, secret management — ဒီ သုံးခုက startup အသေးဆုံး မှာတောင် "နောက်မှ" မဖြစ်သင့်ဘူး။

### 50.5 One-man team ဆီက — ကျန်နှစ်ခု သင်ယူနိုင်တာ

One-man team နဲ့ agent ရဲ့ အားသာချက် —

- **Context တစ်ခုတည်း** — handoff seam မရှိ (အခန်း ၄၇)
- **Automation ကို ချက်ချင်း ထည့်နိုင်** — meeting မလို၊ hook တစ်ခု ရေးလိုက်ရုံ
- **Agent instruction file** — rule တွေကို စာနဲ့ ရေးပြီး agent က ချက်ချင်း လိုက်နာ — ကုမ္ပဏီကြီးတွေ team agreement ကို ဒီလို ရေးကြည့်လို့ ရ

ကုမ္ပဏီကြီးတွေ သင်ယူနိုင်တာ — "ဒါကို automation/hook တစ်ခု နဲ့ ဖြေရှင်းလို့ ရလား" ဆိုတဲ့ မေးခွန်းကို meeting မခေါ်ခင် မေးတာ။

One-man team ရဲ့ အားနည်းချက် — **ဒုတိယလူ မရှိ**။ Review, pre-mortem, red team (အခန်း ၉, ၁၂), psychological safety ကိုယ်တိုင် — ဒါတွေက လူ နှစ်ယောက် လိုတဲ့ layer တွေ။ ဒါကို နောက်အခန်း (၅၁) မှာ အသေးစိတ် ကြည့်မယ်။

### 50.6 အရွယ် ပြောင်းတဲ့ အချိန်

အန္တရာယ် အများဆုံး က အရွယ် **ပြောင်းနေချိန်** —

| အပြောင်း | ပျောက်တတ်တာ | ထည့်ရမှာ |
| --- | --- | --- |
| ၁ ယောက် → ၃–၅ ယောက် | ခေါင်းထဲက အသိ (tribal knowledge) | README, AGENTS.md, CODEOWNERS (အခန်း ၄၅, ၄၉) |
| ၅ → ၂၀ | "လူတိုင်း အကုန် သိ" | Ownership (DRI), on-call rotation, postmortem (အခန်း ၃၆, ၄၇) |
| ၂၀ → ၁၀၀+ | Team ကြား context | Service catalog, design doc for cross-team, SLO (အခန်း ၁၀, ၃၄) |
| ကုမ္ပဏီကြီး → spin-off | Platform team က ပေးတဲ့ guardrail | ဘာ guardrail က အလိုအလျောက် ရခဲ့လဲ စာရင်း — အသစ်မှာ ကိုယ်တိုင် ဆောက် |

နောက်ဆုံး အတန်း သတိထား — ကုမ္ပဏီကြီးက လာတဲ့ လူတွေ မမြင်ရတဲ့ guardrail (platform က ပေးတဲ့ backup, secret scanning, access control) ကို "အလိုလို ရှိတာ" လို့ ထင်တတ်တယ်။ Startup မှာ ဒါတွေ **မရှိဘူး** — ပြီးတော့ ceremony (meeting, approval) ကိုပဲ ကူးလာတယ်။ အမှန်က **မမြင်ရတဲ့ guardrail ကို ကူး၊ မြင်ရတဲ့ ceremony ကို ချန်** သင့်တယ်။

### 50.7 အနှစ်ချုပ် — အရွယ် သုံးမျိုး

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| အားသာ | Layer များ၊ specialist, platform guardrail | မြန်၊ batch သေး၊ hierarchy ပါး | Context တစ်ခု၊ automation မြန် |
| အားနည်း | Ceremony, seam, rule debt, approval fatigue | "နောက်မှ", hero, တစ်လမ်းသွား ပေါ့ဆ | ဒုတိယလူ မရှိ, bus factor 1 |
| ကျန်သူတွေ ယူသင့်တာ | Postmortem, staged rollout, checklist, ownership | Small batch, feedback loop, ပြောရဲမှု | Automation-first, agent instruction file |
| ကျန်သူတွေ မယူသင့်တာ | CAB, freeze ရှည်, policy doc ထူ | "Test နောက်မှ", backup မစစ် | "ငါ တစ်ယောက်တည်း စစ်ပြီးပြီ" |

## မှတ်ထားရန်

- Cargo cult — ပုံစံ ကူးပြီး အနှစ် ကျန်ခဲ့ရင် လေယာဉ် မဆင်း။ "ဘာ" ထက် "ဘာလို့" ကို ကူး။
- ကူးခင် မေးခွန်း ၅ ခု — ဘယ် အမှား၊ ကိုယ့်ဆီ ဖြစ်နိုင်လား၊ ဖုံးပြီးသား layer ရှိလား၊ ကုန်ကျစရိတ်၊ ပိုပေါ့တဲ့ ပုံစံ။
- ကုမ္ပဏီကြီးဆီက — postmortem, staged rollout, ownership, gate, checklist ကို ယူ; CAB, freeze ကို မယူ။
- Startup — နှစ်လမ်းသွား မြန်မြန်၊ တစ်လမ်းသွား ဖြည်းဖြည်း။ Backup, prod access, secret က "နောက်မှ" မဟုတ်။
- One-man team — automation-first က အားသာ; ဒုတိယလူ မရှိတာ အားနည်း။
- အရွယ် ပြောင်းချိန် အန္တရာယ် အများဆုံး — မမြင်ရတဲ့ guardrail ကို ကူး၊ မြင်ရတဲ့ ceremony ကို ချန်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် အဖွဲ့ရဲ့ process တစ်ခုကို ရွေးပါ။ "ဒါ ဘယ် အမှားကို ဖမ်းဖို့လဲ" ကို တစ်ကြောင်းတည်း ရေးနိုင်လား။ မရေးနိုင်ရင် ဖြုတ်ဖို့ စဉ်းစားပါ (အခန်း ၄၄)။
2. 50.3 ဇယားထဲက "ယူ" အတန်းတွေထဲက ကိုယ့်ဆီ မရှိသေးတာ တစ်ခု ရွေးပြီး အပေါ့ဆုံး ပုံစံနဲ့ စပါ။
3. ကိုယ့် platform / hosting က **အလိုလို** ပေးနေတဲ့ guardrail တွေ (backup, encryption, access log) ကို စာရင်း လုပ်ပါ။ Platform ပြောင်းရင် ဘယ်ဟာ ပျောက်မလဲ။

## Sources

- Feynman, R. P. (1974). [Cargo Cult Science](https://calteches.library.caltech.edu/51/2/CargoCult.htm). Caltech commencement address.
- DORA. [Capabilities: Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/).
- Reason, J. (2000). [Human error: models and management](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/). *BMJ*, 320.
