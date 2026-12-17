# အခန်း ၃၀ — Feature flags နဲ့ kill switch

![Chapter 30 illustration](../assets/chapter-30-kill-switch.png)

> အိမ်မှာ main switch ရှိတယ်။ ဝါယာကျွမ်းရင် ပြေးပိတ်ဖို့ပါ။
>
> ဒါပေမဲ့ အဲ့ဒီ main switch ကို ဝါယာကျွမ်းနေတဲ့ အခန်းထဲမှာပဲ တပ်ထားမိရင် ဘာဖြစ်မလဲ။ ဒါမှမဟုတ် တစ်ခါမှ မပိတ်ဖူးလို့ သံချေးတက်နေရင်ရော။
>
> 2019 ဇူလိုင် ၂ ရက်မှာ Cloudflare engineer တွေ kill switch ကို နှိပ်ဖို့ ကြိုးစားတော့ kill switch ရှိတဲ့ control panel ကို ဝင်လို့ မရဘူး။ Control panel ဝင်ဖို့ လိုတဲ့ system ကလည်း အဲ့ဒီ outage ကြောင့်ပဲ ပျက်နေလို့ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ပြဿနာ ဖြစ်နေတုန်း feature တစ်ခုကို ချက်ချင်း ပိတ်ချင်ပေမဲ့ ပိတ်စရာ switch မရှိလို့ (ဒါမှမဟုတ် switch ရှိပေမဲ့ အလုပ်မလုပ်လို့) deploy အသစ် စောင့်ခဲ့ရတဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- Feature flag အမျိုးအစား လေးမျိုးကို ခွဲသိမယ်။
- Kill switch ကောင်း တစ်ခုမှာ ဘာတွေ ရှိရမလဲ သိမယ်။
- Flag system ကိုယ်တိုင်က ဘယ်လို အန္တရာယ် ဖြစ်လာနိုင်လဲ နားလည်မယ်။
- Flag debt ကို စီမံတတ်မယ်။

### 30.1 Flag အမျိုးအစား လေးမျိုး

အခန်း ၁၅ မှာ feature flag ကို small batch အတွက် ပြောခဲ့တယ်။ မပြီးသေးတဲ့ code ကို ပိတ်ထားပြီး merge လုပ်ဖို့ပါ။ Pete Hodgson (2017) က flag တွေကို ဘယ်လောက် ကြာကြာ ရှိမလဲ၊ ဘယ်လောက် dynamic ဖြစ်လဲ ဆိုတာနဲ့ လေးမျိုး ခွဲတယ်။

| အမျိုးအစား | ရည်ရွယ်ချက် | သက်တမ်း | ဥပမာ |
| --- | --- | --- | --- |
| Release | မပြီးသေးတဲ့ code ကို ဘေးကင်းကင်း ship | တိုတို (ပတ်အနည်းငယ်) | `new_checkout_enabled` |
| Experiment | A/B test | ရလဒ် ရတဲ့အထိ | `pricing_page_variant` |
| Ops | Operation အပြုအမူကို ထိန်း၊ kill switch ပါ | အများစု တို၊ kill switch က ရှည် | `recommendations_enabled` |
| Permission | ဘယ် user က ဘာရလဲ | နှစ်ချီ | `beta_tester`, `premium` |

Safety ဘက်က ကြည့်ရင် အမျိုးအစား တစ်ခုချင်းရဲ့ အန္တရာယ်က မတူဘူး။ Release flag ကို ဖြုတ်ဖို့ မေ့ရင် dead code ဖြစ်ကျန်ခဲ့ပြီး Knight Capital (အခန်း ၁၅) လို ပြဿနာမျိုး ပြန်ထွက်လာနိုင်တယ်။ Experiment flag ရဲ့ variant တစ်ခုမှာ bug ရှိရင် user တစ်ဝက်ပဲ ထိလို့ ရှာရခက်တယ်။ Ops flag က လိုတဲ့အချိန် အလုပ်မလုပ်ရင် အခန်းအစက Cloudflare လို ဖြစ်မယ်။ Permission flag ကို မှားဖွင့်မိရင်တော့ data ပေါက်ကြားတဲ့ security ပြဿနာ ဖြစ်တယ်။

### 30.2 Kill switch ဆိုတာ

Kill switch က ops flag ရဲ့ အထူးပုံစံပါ။ ပြဿနာ ဖြစ်နေတုန်း feature ဒါမှမဟုတ် component တစ်ခုကို deploy မလုပ်ဘဲ ချက်ချင်း ပိတ်ဖို့ သုံးတယ်။ Hodgson ကလည်း load များတဲ့အခါ မရှိမဖြစ် မဟုတ်တဲ့ ဈေးကြီး feature တွေကို ပိတ်ဖို့ ရေရှည်ထားတဲ့ kill switch တွေအကြောင်း ရေးထားတယ်။

ဥပမာ recommendation engine ကို ပိတ်လိုက်ရင် product page က recommendation မပါဘဲ ဆက်ပြနေမယ်။ Third-party payment provider တစ်ခုကို ပိတ်ရင် တခြား provider ကို ပြောင်းသုံးမယ်။ AI feature ကို ပိတ်ရင် ရိုးရိုး search ကို ပြန်သုံးမယ်။ Email ပို့တာကို ပိတ်ရင် queue ထဲ စုထားပြီး နောက်မှ ပို့မယ်။

Kill switch က rollback (အခန်း ၃၁) ထက် မြန်တယ်။ Build, deploy, canary မလိုဘူး။ ဒါပေမဲ့ ကြိုတင် ဆောက်ထားမှ ရတယ်။ Incident ဖြစ်နေမှ kill switch ကို စဆောက်လို့ မရပါဘူး။

### 30.3 Cloudflare 2019, kill switch ရှိရက်နဲ့

Cloudflare ရဲ့ postmortem အရ အချိန်ဇယားက ဒီလိုပါ (UTC)။

| အချိန် | ဖြစ်ရပ် |
| --- | --- |
| 13:42 | WAF rule အသစ် တစ်ခုကို ကမ္ဘာတစ်ဝှမ်း တစ်ပြိုင်နက် deploy လုပ်၊ outage စ |
| ~13:45 | ပထမ page |
| 14:00 | WAF ကြောင့်ဆိုတာ ဖော်ထုတ်မိ |
| 14:02 | WAF ကို global terminate လုပ်ဖို့ အဆိုပြု |
| 14:07 | Global terminate လုပ် |
| 14:09 | Traffic နဲ့ CPU ပုံမှန် ပြန်ဖြစ် |

Kill switch ရှိတယ်။ နှိပ်ပြီး ၂ မိနစ်အတွင်း ပြန်ကောင်းတယ်။ ဒါဆို ဘာကြောင့် နှောင့်နှေးတာလဲ။ Engineer တွေ internal control panel ဝင်ဖို့ သုံးတဲ့ Cloudflare Access ကိုယ်တိုင် ပျက်နေတယ်။ SRE အချို့ရဲ့ credential တွေက security feature တစ်ခုကြောင့် timeout ဖြစ်နေတယ်။ နောက်ဆုံး ရံဖန်ရံခါမှ သုံးတဲ့ bypass လမ်းကြောင်းကို သုံးခဲ့ရတယ်။

အဲ့ဒီ rule က ဘာကြောင့် နေရာတိုင်းကို တစ်ပြိုင်နက် ရောက်သွားတာလဲ ဆိုတော့ threat တွေကို မြန်မြန် တုံ့ပြန်နိုင်ဖို့ WAF rule တွေကို တခြား software တွေ သုံးတဲ့ staged rollout (dogfood ပြီးမှ canary) ကို ကျော်ခွင့် ပေးထားလို့ပါ။ အခန်း ၂၉ မှာ ပြောခဲ့သလို production ကို ပြောင်းတာမှန်သမျှ progressive ဖြစ်သင့်တယ်။ Remediation ထဲမှာ rule တွေကိုလည်း staged rollout နဲ့ ပို့ဖို့၊ global deploy ကို active attack အတွက် အရေးပေါ် လမ်းကြောင်းအဖြစ်ပဲ ထားဖို့ ပါတယ်။

Cloudflare ရဲ့ 2025 နိုဝင်ဘာ ၁၈ outage (အခန်း ၃၂) remediation ထဲမှာလည်း feature တွေအတွက် global kill switch ပိုများများ ထားဖို့ ပါပြန်တယ်။ Kill switch ရဲ့ တန်ဖိုးကို incident တစ်ခုပြီး တစ်ခု ပြန်သင်နေရတာပါ။

### 30.4 Kill switch ကောင်းမှာ ဘာရှိရမလဲ

| ဂုဏ်သတ္တိ | မေးခွန်း | Cloudflare 2019 သင်ခန်းစာ |
| --- | --- | --- |
| သီးခြား | Kill switch ဝင်တဲ့ လမ်းကြောင်းက ပျက်နေတဲ့ system ပေါ် မှီခိုလား | Access ပျက်လို့ panel ဝင်မရ |
| စမ်းထား | နောက်ဆုံး ဘယ်တုန်းက တကယ် နှိပ်ဖူးလဲ | Bypass ကို ရံဖန်ရံခါမှ သုံး |
| မြန် | နှိပ်ပြီး ဘယ်လောက်ကြာမှ သက်ရောက်လဲ | ၂ မိနစ်၊ ကောင်းတယ် |
| ပိတ်ရင် ဘာဖြစ်လဲ သိ | Fallback အပြုအမူကို စမ်းထားလား | — |
| ဘယ်သူ နှိပ်ခွင့်ရှိလဲ ရှင်း | On-call က ခွင့်ပြုချက် စောင့်ရလား | — |
| ရှာရလွယ် | Runbook (အခန်း ၃၆) ထဲမှာ ပါလား | — |

အရေးအကြီးဆုံးက သီးခြားဖြစ်တာနဲ့ စမ်းထားတာ နှစ်ခုပါ။

သီးခြားဆိုတာ kill switch ကို ထိန်းတဲ့ system က ပိတ်ချင်တဲ့ system နဲ့ dependency မမျှဝေရဘူး။ "Flag ကို database ထဲ သိမ်းထားတယ်၊ database ပျက်ရင် ဘယ်လိုလုပ်မလဲ"၊ "Flag dashboard ကို SSO နဲ့ ဝင်ရတယ်၊ SSO ပျက်ရင်ရော" ဆိုပြီး မေးကြည့်ပါ။ Break-glass လို့ခေါ်တဲ့ အရေးပေါ် လမ်းကြောင်း (အခန်း ၂၅) ကို ကြိုစီစဉ်ထားပါ။

စမ်းထားဆိုတာကတော့ တစ်ခါမှ မနှိပ်ဖူးတဲ့ kill switch က အခန်း ၂၈ က restore မစမ်းရသေးတဲ့ backup နဲ့ အတူတူပဲ။ Game day (အခန်း ၃၆) မှာ တကယ် နှိပ်ကြည့်ပြီး fallback က တကယ် အလုပ်လုပ်လား စစ်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Kill switch၊ config flag ဒါမှမဟုတ် env var တစ်ခုကို တကယ် ပြောင်းကြည့်မှ မထင်ထားတာ ဖြစ်သွားတာ (ဥပမာ ပိတ်လိုက်ရင် fallback မရှိလို့ page တစ်ခုလုံး ပျက်သွားတာ၊ restart မလုပ်မချင်း မသက်ရောက်တာ) မျိုး ကြုံဖူးလား။

### 30.5 Flag system ကိုယ်တိုင်က အပေါက်အသစ်

Flag တွေက safety layer ဖြစ်သလို production အပြုအမူကို ပြောင်းနိုင်တဲ့ အရာလည်း ဖြစ်တယ်။ ဒါကြောင့် သတိထားစရာ ငါးချက် ရှိတယ်။

1. Flag ပြောင်းတာကလည်း deploy တစ်မျိုးပါပဲ။ Flag ကို 0% ကနေ 100% တစ်ခါတည်း ဖွင့်တာဟာ code ကို canary မပါဘဲ deploy လုပ်တာနဲ့ တူတယ်။ Flag ကိုလည်း 1%, 10%, 50%, 100% ဆိုပြီး progressive ဖွင့်ပါ (အခန်း ၂၉)။
2. Flag ပြောင်းလဲမှုကို မှတ်တမ်းတင်ပါ။ ဘယ်သူ၊ ဘယ်အချိန်၊ ဘာကနေ ဘာပြောင်းလဲ။ Incident ဖြစ်ရင် "နောက်ဆုံး ဘာပြောင်းခဲ့လဲ" ဆိုတာ code deploy တင်မကဘဲ flag ပြောင်းလဲမှုတွေပါ ကြည့်ရမယ်။
3. Flag service ပျက်ရင် default ဘာဖြစ်မလဲ ဆုံးဖြတ်ထားပါ။ Flag service ကို ဆက်သွယ်မရရင် app က ဘာလုပ်မလဲ။ Release flag ဆိုရင် ပိတ်ပြီး feature အဟောင်းကို သုံးတာ သဘာဝကျတယ်။ Kill switch ဆိုရင်တော့ ဖွင့်ထားမလား ပိတ်ထားမလား feature အလိုက် ဆုံးဖြတ်ပြီး ရေးထားရမယ်။
4. Combination တွေ ပေါက်ကွဲလာတယ်။ Flag ၁၀ ခုဆိုရင် combination ၁,၀၂၄ ခု ရှိတယ်။ Hodgson က အကုန်စမ်းလို့ မရဘူးလို့ ပြောတယ်။ Production မှာ တကယ်ရှိမယ့် configuration နဲ့ flag အသစ်တွေ ပိတ်ထားတဲ့ fallback configuration ကို စမ်းပါ။
5. Permission flag မှားတာ။ "beta" flag ကို user အားလုံးအတွက် ဖွင့်မိရင် admin feature တွေ၊ ငွေမပေးရသေးတဲ့ feature တွေ၊ မပြီးသေးတဲ့ data တွေ ပေါ်ကုန်မယ်။

### 30.6 Flag debt

Hodgson က flag တွေကို inventory (သိုလှောင်ထားတဲ့ ကုန်ပစ္စည်း) လို ကြည့်ဖို့ ပြောတယ်။ ထားထားရတာကိုက ကုန်ကျစရိတ် ရှိတယ်။ Flag တစ်ခု ကျန်နေရင် code ထဲမှာ `if` branch နှစ်ခု ဖြစ်နေပြီး ဖတ်ရခက်၊ test ရခက်တယ်။ ကြာလာရင် "ဒီ flag က ဘာလဲ" ဘယ်သူမှ မသိတော့ဘူး (အခန်း ၄၉ က tribal knowledge)။ Flag နာမည်ကို ပြန်သုံးမိရင်တော့ Knight Capital ဖြစ်ပြီ။

စီမံပုံကတော့ release flag တစ်ခု ဖန်တီးတိုင်း ဖြုတ်ဖို့ task ကိုပါ တစ်ခါတည်း ဖန်တီးထားပါ။ Hodgson အကြံပေးသလို သက်တမ်းကုန်ရက် သတ်မှတ်ပြီး ကျော်သွားရင် test fail အောင် လုပ်ထားလို့ရတယ်။ Flag အရေအတွက်ကိုလည်း ကန့်သတ်ထားပါ၊ အသစ်ထည့်ချင်ရင် အဟောင်း တစ်ခု ဖြုတ်ရမယ်။ Kill switch နဲ့ permission flag တွေကတော့ ရေရှည်ရှိမှာမို့ owner နဲ့ ဖော်ပြချက် ရှိရပါမယ်။

### 30.7 Code agent နဲ့ flag

Flag ကိစ္စမှာ agent တွေက အသုံးဝင်သလို အန္တရာယ်လည်း ရှိတယ်။

အသုံးဝင်တဲ့ဘက်က agent ရဲ့ ပြောင်းလဲမှု အသစ်တိုင်းကို flag နောက်မှာ ထားခိုင်းလို့ရတယ်။ Instruction ထဲမှာ "Behavior အသစ်ကို `flag_<name>` နောက်မှာ ထား၊ default ပိတ်" လို့ ရေးထားရင် agent ရေးတဲ့ code ကို production မှာ user အနည်းငယ်နဲ့ စမ်းလို့ရတယ်။ Flag ဖြုတ်တဲ့ အလုပ်ကလည်း ပျင်းစရာကောင်းပြီး စက်ပိုင်းဆိုင်ရာ ဆန်တော့ agent ကို ခိုင်းဖို့ သင့်တော်တယ်။ "`flag_x` က 100% ဖြစ်တာ ရက် ၃၀ ကျော်ပြီ၊ ဖြုတ်ပြီး dead branch ကို ဖယ်ပါ" ဆိုပြီး ခိုင်းလို့ရတယ်။

အန္တရာယ်ဘက်ကတော့ agent က flag ကို ကိုယ်တိုင် ဖွင့်ခွင့်ရှိရင် progressive rollout ကို ကျော်သွားနိုင်တယ်။ ဒါကြောင့် agent ကို production flag ပြောင်းခွင့် မပေးပါနဲ့၊ ပေးရင်လည်း staging နဲ့ dev မှာပဲ ပေးပါ။ Agent က "ရှိပြီးသား `new_flow` ကို ယူသုံးလိုက်မယ်" ဆိုပြီး flag နာမည်ကို ပြန်သုံးတတ်တယ်၊ ဒါကြောင့် instruction ထဲမှာ flag နာမည် ပြန်မသုံးရဘူးလို့ ထည့်ပါ။ Flag ဖြုတ်တဲ့အခါ ဘယ် branch ကို ချန်ထားမလဲ agent မှားနိုင်လို့ diff ကို သေချာ review လုပ်ပါ။

### 30.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Flag system | Internal platform, audit log | SaaS flag service | SaaS free tier ဒါမှမဟုတ် env var + config ဖိုင် |
| Kill switch | Critical dependency တိုင်း၊ game day မှာ စမ်း | Payment, third party, AI feature | ဈေးကြီးတဲ့ API (AI, SMS) နဲ့ payment |
| သီးခြား | Out-of-band control plane | Flag service ရဲ့ break-glass | Env var ပြောင်းပြီး restart လုပ်နည်းကို မှတ်ထား |
| Progressive | % rollout အလိုအလျောက် | % rollout | % rollout (SaaS) ဒါမှမဟုတ် user ID allowlist |
| Debt | Expiry + lint | ဖြုတ်ဖို့ task | Agent ကို လစဉ် ဖြုတ်ခိုင်း |

One-man team အတွက် အရေးအကြီးဆုံး kill switch က ငွေကုန်တဲ့ feature တွေအတွက်ပါ။ AI API၊ SMS၊ email တွေကို bug တစ်ခုကြောင့် loop ထဲက ခေါ်နေမိရင် ညတစ်ညတည်းနဲ့ ဒေါ်လာ ထောင်ချီ ကုန်သွားနိုင်တယ်။ Kill switch ထားပြီး provider ဘက်မှာလည်း spending limit သတ်မှတ်ထားပါ။

## မှတ်ထားရန်

- Flag မှာ release, experiment, ops (kill switch), permission ဆိုပြီး လေးမျိုးရှိပြီး အန္တရာယ်တွေ မတူဘူး။
- Kill switch က deploy မလိုဘဲ ချက်ချင်း ပိတ်ဖို့ပါ။ Rollback ထက် မြန်ပေမဲ့ ကြိုဆောက်ထားမှ ရတယ်။
- Kill switch ကောင်းဟာ ပျက်နေတဲ့ system ပေါ် မမှီခိုဘဲ သီးခြားဖြစ်ရမယ်၊ တကယ်လည်း စမ်းထားရမယ်။
- Flag ပြောင်းတာလည်း deploy ပါပဲ။ Progressive ဖွင့်ပါ၊ မှတ်တမ်းတင်ပါ၊ flag service ပျက်ရင် default ကို ဆုံးဖြတ်ထားပါ။
- Flag တွေက inventory ပါ။ ဖြုတ်ရက်၊ အရေအတွက် ကန့်သတ်ချက်၊ owner ရှိရမယ်။
- Agent ကို production flag ပြောင်းခွင့် မပေးပါနဲ့။ Flag ဖြုတ်တဲ့ အလုပ်ကိုတော့ ခိုင်းပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် system ရဲ့ third-party dependency တွေကို စာရင်းလုပ်ပါ။ တစ်ခုချင်း ပျက်ရင် kill switch ရှိလား၊ fallback က ဘာလဲ။
2. Kill switch တစ်ခုကို ဒီအပတ်ထဲ staging မှာ တကယ် နှိပ်ကြည့်ပါ။ ဘယ်လောက်ကြာမှ သက်ရောက်လဲ၊ fallback အလုပ်လုပ်လား။
3. Flag dashboard ဒါမှမဟုတ် config ကို ဝင်ဖို့ လိုတဲ့ system တွေကို စာရင်းလုပ်ပါ။ ဘယ်ဟာ ပျက်ရင် flag ကို ပြောင်းလို့ မရတော့မလဲ။
## Sources

- Hodgson, P. (2017). [Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html). martinfowler.com.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/). Cloudflare Blog.
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/). Cloudflare Blog.
