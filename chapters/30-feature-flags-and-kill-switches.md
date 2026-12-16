# အခန်း ၃၀ — Feature flags နဲ့ kill switch

![Chapter 30 illustration](../assets/chapter-30-kill-switch.png)

> အိမ်မှာ main switch ရှိတယ်။ ဝါယာ ကျွမ်းရင် ဆင်းပိတ်ဖို့။
>
> ဒါပေမဲ့ main switch ကို **ဝါယာ ကျွမ်းနေတဲ့ အခန်းထဲ** မှာ တပ်ထားရင် ဘာဖြစ်မလဲ။ ဒါမှမဟုတ် switch ကို တစ်ခါမှ မပိတ်ဖူးလို့ သံချေး တက်နေရင်။
>
> 2019 ဇူလိုင် ၂ ရက်မှာ Cloudflare ရဲ့ engineer တွေ kill switch ကို နှိပ်ဖို့ ကြိုးစားတော့ — kill switch ရှိတဲ့ control panel ကို ဝင်လို့ မရဘူး။ Control panel ဝင်ဖို့ လိုတဲ့ system ကလည်း **အဲ့ဒီ outage ကြောင့်ပဲ** ပျက်နေလို့။

## ဒီအခန်းပြီးရင်

- Feature flag အမျိုးအစား လေးမျိုးကို ခွဲသိမယ်။
- Kill switch ကောင်း တစ်ခုရဲ့ ဂုဏ်သတ္တိကို သိမယ်။
- Flag system ကိုယ်တိုင်က ဘယ်လို အန္တရာယ် ဖြစ်လာနိုင်လဲ နားလည်မယ်။
- Flag debt ကို စီမံတတ်မယ်။

### 30.1 Flag အမျိုးအစား လေးမျိုး

အခန်း ၁၅ မှာ feature flag ကို "small batch" အတွက် ပြောခဲ့တယ် — မပြီးသေးတဲ့ code ကို ပိတ်ထားပြီး merge။ Pete Hodgson (2017) က flag တွေကို **ဘယ်လောက် ကြာကြာ ရှိမလဲ** နဲ့ **ဘယ်လောက် dynamic လဲ** နဲ့ လေးမျိုး ခွဲတယ် —

| အမျိုးအစား | ရည်ရွယ်ချက် | သက်တမ်း | ဥပမာ |
| --- | --- | --- | --- |
| **Release** | မပြီးသေးတဲ့ code ကို ဘေးကင်းစွာ ship | တိုတို (ပတ်အနည်းငယ်) | `new_checkout_enabled` |
| **Experiment** | A/B test | ရလဒ် ရသည်အထိ | `pricing_page_variant` |
| **Ops** | Operation အပြုအမူ ထိန်း — **kill switch** ပါ | အများစု တို၊ kill switch က ရှည် | `recommendations_enabled` |
| **Permission** | ဘယ် user က ဘာရလဲ | နှစ်ချီ | `beta_tester`, `premium` |

Safety မျက်လုံးနဲ့ ကြည့်ရင် အမျိုးအစား တစ်ခုချင်းရဲ့ အန္တရာယ် ကွာတယ် —

- **Release** — ဖြုတ်ဖို့ မေ့ရင် dead code ဖြစ်၊ Knight Capital (အခန်း ၁၅)။
- **Experiment** — Variant တစ်ခုမှာ bug ရှိရင် user တစ်ဝက်ပဲ ထိ — ရှာရ ခက်။
- **Ops** — လိုတဲ့အချိန် အလုပ်မလုပ်ရင် (ပွဲဦး scene)။
- **Permission** — မှားဖွင့်ရင် data ပေါက်ကြား (security)။

### 30.2 Kill switch ဆိုတာ

Kill switch က ops flag ရဲ့ အထူး ပုံစံ — **ပြဿနာ ဖြစ်နေတုန်း feature/component တစ်ခုကို deploy မလုပ်ဘဲ ချက်ချင်း ပိတ်** ဖို့။ Hodgson ကလည်း load များတဲ့အခါ အရေးမကြီးတဲ့ ဈေးကြီးတဲ့ feature ကို ပိတ်ဖို့ ရေရှည် kill switch တွေကို ဖော်ပြထားတယ်။

ဥပမာ —

- Recommendation engine ပိတ် → product page က recommendation မပါဘဲ ပြ
- Third-party payment provider တစ်ခု ပိတ် → တခြား provider သုံး
- AI feature ပိတ် → ရိုးရိုး search ပြန်သုံး
- Email ပို့တာ ပိတ် → queue ထဲ စု၊ နောက်မှ ပို့

Kill switch က **rollback (အခန်း ၃၁) ထက် မြန်တယ်** — build, deploy, canary မလို။ ဒါပေမဲ့ ကြိုတင် ပြင်ဆင်ထားမှ ရတယ် — incident ဖြစ်မှ kill switch ကို ဆောက်လို့ မရဘူး။

### 30.3 Cloudflare 2019 — kill switch ရှိပေမဲ့

Cloudflare ရဲ့ postmortem အရ (UTC) —

| အချိန် | ဖြစ်ရပ် |
| --- | --- |
| 13:42 | WAF rule အသစ် တစ်ခု **ကမ္ဘာတစ်ဝှမ်း တစ်ပြိုင်နက်** deploy — outage စ |
| ~13:45 | ပထမ page |
| 14:00 | WAF က အကြောင်းရင်းလို့ ဖော်ထုတ် |
| 14:02 | WAF ကို "global terminate" လုပ်ဖို့ အဆိုပြု |
| 14:07 | Global terminate လုပ် |
| 14:09 | Traffic နဲ့ CPU ပုံမှန် ပြန်ဖြစ် |

Kill switch **ရှိတယ်**။ နှိပ်ပြီး ၂ မိနစ်အတွင်း ပြန်ကောင်းတယ်။ ဒါပေမဲ့ ဘာကြောင့် နှောင့်နှေးလဲ —

- Engineer တွေ internal control panel ကို ဝင်ဖို့ သုံးတဲ့ **Cloudflare Access ကိုယ်တိုင် ပျက်နေ** တယ်။
- SRE အချို့ရဲ့ credential က security feature ကြောင့် timeout ဖြစ်နေတယ်။
- **ရံဖန်ရံခါမှ သုံးတဲ့** bypass လမ်းကြောင်းကို သုံးရတယ်။

ပြီးတော့ အဲ့ဒီ rule က ဘာကြောင့် တစ်ပြိုင်နက် ရောက်လဲ — WAF rule တွေကို threat ကို မြန်မြန် တုံ့ပြန်ဖို့ တခြား software တွေရဲ့ staged rollout (dogfood → canary) ကို ကျော်ခွင့် ပေးထားလို့။ (အခန်း ၂၉ — "production ကို ပြောင်းရင် progressive"။) Remediation ထဲမှာ rule တွေကိုလည်း staged rollout သုံးဖို့၊ active attack အတွက်ပဲ global deploy ကို အရေးပေါ် လမ်းကြောင်းအဖြစ် ထားဖို့ ပါတယ်။

Cloudflare ရဲ့ 2025 နိုဝင်ဘာ ၁၈ outage (အခန်း ၃၂) ရဲ့ remediation ထဲမှာလည်း "feature တွေအတွက် **global kill switch ပိုများများ** ဖွင့်ဖို့" ပါတယ်။ Kill switch ရဲ့ တန်ဖိုးကို incident တစ်ခုပြီး တစ်ခု သင်ယူနေရတာပါ။

### 30.4 Kill switch ကောင်းရဲ့ ဂုဏ်သတ္တိ

| ဂုဏ်သတ္တိ | မေးခွန်း | Cloudflare 2019 သင်ခန်းစာ |
| --- | --- | --- |
| **သီးခြား** | Kill switch ကို ဝင်ဖို့ လိုတဲ့ လမ်းကြောင်းက ပျက်နေတဲ့ system ပေါ် မှီခိုလား | Access ပျက်လို့ panel ဝင်မရ |
| **စမ်းထား** | နောက်ဆုံး ဘယ်တုန်းက တကယ် နှိပ်ဖူးလဲ | Bypass ကို ရံဖန်ရံခါမှ သုံး |
| **မြန်** | နှိပ်ပြီး ဘယ်လောက်ကြာမှ သက်ရောက်လဲ | ၂ မိနစ် — ကောင်း |
| **ပိတ်ရင် ဘာဖြစ်လဲ သိ** | Fallback အပြုအမူကို စမ်းထားလား | — |
| **ဘယ်သူ နှိပ်ခွင့်ရှိလဲ ရှင်း** | On-call က ခွင့်ပြုချက် စောင့်ရလား | — |
| **ရှာရလွယ်** | Runbook (အခန်း ၃၆) မှာ ပါလား | — |

အရေးကြီးဆုံး နှစ်ခုက **သီးခြား** နဲ့ **စမ်းထား** ပါ။

**သီးခြား** — Kill switch ကို ထိန်းတဲ့ system က ပိတ်ချင်တဲ့ system နဲ့ dependency မမျှဝေရ။ "Flag ကို database ထဲ သိမ်းထားတယ်၊ database ပျက်ရင်?"၊ "Flag dashboard ကို SSO နဲ့ ဝင်ရတယ်၊ SSO ပျက်ရင်?" လို့ မေးပါ။ အရေးပေါ် လမ်းကြောင်း (break-glass — အခန်း ၂၅) ကို ကြိုတင် စီစဉ်ထား။

**စမ်းထား** — တစ်ခါမှ မနှိပ်ဖူးတဲ့ kill switch က အခန်း ၂၈ ရဲ့ "restore မစမ်းရသေးတဲ့ backup" နဲ့ အတူတူ။ Game day (အခန်း ၃၆) မှာ တကယ် နှိပ်ကြည့်ပါ — fallback က တကယ် အလုပ်လုပ်လား။

### 30.5 Flag system ကိုယ်တိုင် — အပေါက် အသစ်

Flag တွေက safety layer ပါ — ဒါပေမဲ့ **production အပြုအမူကို ပြောင်းနိုင်တဲ့ အရာ** လည်း ဖြစ်တယ်။ ဒါကြောင့် —

1. **Flag ပြောင်းတာ = deploy** — Flag ကို 0% → 100% တစ်ခါတည်း ဖွင့်တာက code ကို canary မပါဘဲ deploy တာနဲ့ တူတယ်။ Flag ကိုလည်း progressive (1% → 10% → 50% → 100%) ဖွင့်ပါ (အခန်း ၂၉)။
2. **Flag ပြောင်းလဲမှုကို မှတ်တမ်း** — ဘယ်သူ၊ ဘယ်အချိန်၊ ဘာကနေ ဘာ။ Incident ဖြစ်ရင် "နောက်ဆုံး ဘာပြောင်းလဲ" ကို code deploy သာမက flag ပြောင်းလဲမှုပါ ကြည့်ရမယ်။
3. **Flag service ပျက်ရင် default** — Flag service ကို ဆက်သွယ်မရရင် app က ဘာလုပ်မလဲ။ Release flag → ပိတ် (feature အဟောင်း)။ Kill switch → ? (ဖွင့်ထားမလား ပိတ်ထားမလား — feature အလိုက် ဆုံးဖြတ်ပြီး **ရေးထား**)။
4. **Combination ပေါက်ကွဲ** — Flag ၁၀ ခု = combination ၁,၀၂၄။ Hodgson ရဲ့ အကြံ — combination အကုန် မစမ်းနိုင်ဘူး။ Production မှာ ရှိမယ့် configuration နဲ့ flag အသစ်တွေ **ပိတ်ထားတဲ့** fallback configuration ကို စမ်းပါ။
5. **Permission flag မှား** — "beta" flag ကို user အားလုံးအတွက် ဖွင့်မိရင် — admin feature, ငွေမပေးရသေးတဲ့ feature, မပြီးသေးတဲ့ data ပြ။

### 30.6 Flag debt

Hodgson က flag တွေကို **inventory** (ကုန်ပစ္စည်း သိုလှောင်မှု) လို ကြည့်ဖို့ ပြောတယ် — ထားရတာ ကုန်ကျစရိတ် ရှိတယ်။ Flag တစ်ခု ကျန်နေရင် —

- Code ထဲမှာ `if` branch နှစ်ခု — ဖတ်ရခက်၊ test ရခက်
- "ဒီ flag ဘာလဲ" — ဘယ်သူမှ မသိ (အခန်း ၄၉ tribal knowledge)
- Flag နာမည် ပြန်သုံးမိရင် — Knight Capital

စီမံနည်း —

- Release flag ဖန်တီးတိုင်း **ဖြုတ်ဖို့ task** ကို တစ်ပြိုင်နက် ဖန်တီး
- **သက်တမ်းကုန်ရက်** သတ်မှတ် — ကျော်ရင် test fail အောင် (Hodgson)
- Flag အရေအတွက်ကို **ကန့်သတ်** — အသစ်ထည့်ချင်ရင် အဟောင်း တစ်ခု ဖြုတ်
- Kill switch နဲ့ permission flag က ရေရှည် — ဒါပေမဲ့ owner နဲ့ ဖော်ပြချက် ရှိရမယ်

### 30.7 Code agent နဲ့ flag

Agent တွေက flag နဲ့ ပတ်သက်ပြီး အထူး အသုံးဝင်တယ်၊ အထူး အန္တရာယ်လည်း ရှိတယ် —

**အသုံးဝင်** —
- Agent ရဲ့ ပြောင်းလဲမှု အသစ်တိုင်းကို flag နောက်မှာ — instruction: "Behavior အသစ်ကို `flag_<name>` နောက်မှာ ထား၊ default ပိတ်"။ Agent ရဲ့ code ကို production မှာ user အနည်းငယ်နဲ့ စမ်းလို့ရ။
- Flag ဖြုတ်တဲ့ အလုပ် — ပျင်းစရာ၊ စက်ပိုင်းဆိုင်ရာ။ Agent ကို "`flag_x` ကို 100% ဖြစ်တာ ၃၀ ရက် ကျော်ပြီ — ဖြုတ်ပြီး dead branch ဖယ်" ခိုင်း။

**အန္တရာယ်** —
- Agent က flag ကို **ကိုယ်တိုင် ဖွင့်** လို့ ရရင် — progressive rollout ကို ကျော်။ Agent ကို flag ပြောင်းခွင့် မပေးနဲ့ (ဒါမှမဟုတ် staging/dev ပဲ)။
- Agent က flag နာမည်ကို ပြန်သုံး — "ရှိပြီးသား `new_flow` ကို ယူသုံးလိုက်မယ်"။ Instruction: "Flag နာမည် ပြန်မသုံးရ"။
- Agent က flag ဖြုတ်ရင် **ဘယ် branch ကို ထားမလဲ** မှားနိုင်တယ် — diff ကို သေချာ review။

### 30.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Flag system | Internal platform, audit log | SaaS flag service | SaaS free tier / env var + config ဖိုင် |
| Kill switch | Critical dependency တိုင်း, game day မှာ စမ်း | Payment, third party, AI feature | ဈေးကြီးတဲ့ API (AI, SMS) နဲ့ payment |
| သီးခြား | Out-of-band control plane | Flag service ရဲ့ break-glass | Env var ပြောင်း + restart လုပ်နည်း မှတ်ထား |
| Progressive | % rollout အလိုအလျောက် | % rollout | % rollout (SaaS) / user ID allowlist |
| Debt | Expiry + lint | ဖြုတ်ဖို့ task | Agent ကို လစဉ် ဖြုတ်ခိုင်း |

One-man team အတွက် အရေးကြီးဆုံး kill switch — **ငွေကုန်တဲ့ feature**။ AI API၊ SMS၊ email — bug တစ်ခုကြောင့် loop ထဲ ခေါ်နေရင် ညတစ်ညတည်းမှာ ငွေ ထောင်ချီ ကုန်နိုင်တယ်။ Kill switch + provider ဘက်မှာ spending limit။

## မှတ်ထားရန်

- Flag လေးမျိုး — release, experiment, ops (kill switch), permission။ အန္တရာယ် ကွာတယ်။
- Kill switch = deploy မလိုဘဲ ချက်ချင်း ပိတ်။ Rollback ထက် မြန်။ ကြိုတင် ဆောက်ထားရ။
- Kill switch ကောင်း — **သီးခြား** (ပျက်နေတဲ့ system ပေါ် မမှီခို) နဲ့ **စမ်းထား**။
- Flag ပြောင်း = deploy။ Progressive, မှတ်တမ်း, flag service ပျက်ရင် default။
- Flag = inventory — ဖြုတ်ရက်, ကန့်သတ်, owner။
- Agent ကို flag ပြောင်းခွင့် မပေး။ Flag ဖြုတ်တဲ့ အလုပ်ကိုတော့ ခိုင်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် system ရဲ့ third-party dependency တွေ စာရင်းလုပ်ပါ။ တစ်ခုချင်း ပျက်ရင် kill switch ရှိလား။ Fallback က ဘာလဲ။
2. Kill switch တစ်ခုကို ဒီအပတ် staging မှာ တကယ် နှိပ်ကြည့်ပါ။ ဘယ်လောက် ကြာမှ သက်ရောက်လဲ။ Fallback အလုပ်ဖြစ်လား။
3. "Flag dashboard/config ကို ဝင်ဖို့ လိုတဲ့ system တွေ" ကို စာရင်းလုပ်ပါ။ ဘယ်ဟာ ပျက်ရင် flag ကို ပြောင်းလို့ မရတော့မလဲ။

## Sources

- Hodgson, P. (2017). [Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html). martinfowler.com.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/). Cloudflare Blog.
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/). Cloudflare Blog.
