# အခန်း ၃၂ — Config နဲ့ secret အမှားများ

![Chapter 32 illustration](../assets/chapter-32-configuration.png)

> Code ပြောင်းရင် PR ဖွင့်တယ်။ Review ရတယ်။ Test run တယ်။ Canary လုပ်တယ်။
>
> Config ဖိုင်ထဲက `max_connections: 100` ကို `1000` ပြောင်းရင်တော့ dashboard မှာ ပြင်၊ save နှိပ်၊ ပြီးပြီ။
>
> ဘယ်ဟာက production ကို ပိုပြောင်းနိုင်လဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Code တစ်ကြောင်းမှ မပြောင်းဘဲ config, env var ဒါမှမဟုတ် dashboard setting တစ်ခု ပြောင်းလိုက်တာနဲ့ production ပြဿနာ တက်ခဲ့တဲ့ အချိန်။

## ဒီအခန်းပြီးရင်

- Config ပြောင်းလဲမှုက ဘာကြောင့် code ပြောင်းလဲမှုလောက် (ဒါမှမဟုတ် ပိုပြီး) အန္တရာယ်ရှိလဲ နားလည်မယ်။
- Config ကို code လို ကိုင်တွယ်တဲ့ နည်းတွေ သိမယ်။
- Secret နဲ့ certificate ရဲ့ အမှားပုံစံတွေကို သိမယ်။
- Production နဲ့ staging ရောထွေးတာကို ကာကွယ်တတ်မယ်။

### 32.1 Config ဆိုတာ ပုန်းနေတဲ့ deploy

အခန်း ၂၉ မှာ Google SRE ရဲ့ outage အစပျိုးချက် ဇယားကို ပြခဲ့တယ်။ Configuration push က ၃၁%၊ binary push က ၃၇% ဆိုတော့ သိပ်မကွာဘူး။ ဒါပေမဲ့ အဖွဲ့ အများစုမှာ config ပြောင်းလဲမှုကို ကာကွယ်တဲ့ အလွှာက code ထက် အများကြီး နည်းတယ်။

| အလွှာ | Code | Config (အများအားဖြင့်) |
| --- | --- | --- |
| Review | PR + approve | တစ်ခါတစ်ရံ |
| Type check | ရှိ | မရှိ (string ဖြစ်ဖြစ် number ဖြစ်ဖြစ် ဘာမဆို) |
| Test | ရှိ | မရှိ |
| Canary | ရှိ | တစ်ခါတည်း အကုန် |
| Rollback | Deploy ဟောင်း ပြန်တင် | အဟောင်းက ဘာလဲ မှတ်တမ်း မရှိ |
| မှတ်တမ်း | Git history | Dashboard၊ ဘယ်သူ ဘာပြောင်းလဲ မသိ |

"ဒါ code မဟုတ်ပါဘူး၊ setting ပဲ" ဆိုတဲ့ ခံစားချက်က Swiss cheese အလွှာတွေကို ကျော်ခွင့် ပေးလိုက်သလို ဖြစ်သွားတယ်။

Yin et al. (2011) ရဲ့ SOSP paper က commercial နဲ့ open source system တွေက misconfiguration case ၅၄၆ ခုကို ခွဲခြမ်းစိတ်ဖြာထားတယ်။ Parameter အမှားတွေရဲ့ ၃၈.၁ ကနေ ၅၃.၇% ဟာ format ဒါမှမဟုတ် စည်းမျဉ်းကို ရှင်းရှင်းလင်းလင်း ချိုးထားတဲ့ illegal parameter တွေ ဖြစ်တယ်။ ဆိုလိုတာက စက်နဲ့ စစ်လို့ရတဲ့ အမှားတွေပါ။

### 32.2 Cloudflare 2025: ကိုယ်ထုတ်တဲ့ config ကိုလည်း မယုံရ

2025 နိုဝင်ဘာ ၁၈ မှာ Cloudflare ရဲ့ network က နာရီအတော်ကြာ HTTP 5xx error တွေ ပြခဲ့တယ်။ Postmortem အရ ဖြစ်စဉ်က ဒီလိုပါ။

1. Database (ClickHouse) ရဲ့ access control ပြောင်းလဲမှုကြောင့် query တစ်ခုက duplicate row တွေ ပြန်ပေးလာတယ်။
2. အဲ့ဒီ query ကနေ ထုတ်တဲ့ Bot Management "feature file" က အရွယ် နှစ်ဆလောက် ဖြစ်သွားတယ်။
3. ဖိုင်ကို network ထဲက စက်တိုင်းဆီ ဖြန့်လိုက်တယ်။
4. Bot module က feature ၂၀၀ အထိ memory ကြိုယူထားတယ် (ပုံမှန် ၆၀ လောက်ပဲ သုံးတယ်)။ ဖိုင်အသစ်က အဲ့ဒီ ကန့်သတ်ချက်ကို ကျော်သွားတော့ panic ဖြစ်ပြီး 5xx error ပြတယ်။
5. ဖိုင်ကို ၅ မိနစ်တိုင်း ပြန်ထုတ်တယ်။ Update လုပ်ပြီးသား node ပေါ်မှာ query run မှ data မှားတာမို့ ဖိုင်ကောင်းနဲ့ ဖိုင်ဆိုး တလှည့်စီ ဖြန့်မိပြီး network က ကောင်းလိုက် ပျက်လိုက် ဖြစ်နေတယ်။ အစပိုင်းမှာ DDoS လို့တောင် သံသယ ဖြစ်ခဲ့ကြတယ်။

Remediation ရဲ့ ပထမဆုံး အချက်က Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ configuration ဖိုင်တွေကိုလည်း user ထည့်တဲ့ input လိုပဲ ခိုင်ခိုင်မာမာ စစ်ပြီးမှ လက်ခံဖို့ပါ။

ဒါ အရေးကြီးတဲ့ သင်ခန်းစာပါ။ "ငါတို့ system ကိုယ်တိုင် ထုတ်တာပဲ၊ ယုံလို့ရတယ်" ဆိုတဲ့ ယူဆချက်က trust boundary (အခန်း ၂၇) ကို မမြင်အောင် ဖုံးထားတယ်။ Config ကို လူ၊ script၊ pipeline၊ AI ဘယ်သူ ထုတ်ထုတ် စစ်ပြီးမှ သုံးပါ။

### 32.3 Config ကို code လို ကိုင်တွယ်

| အလွှာ | ဘယ်လို |
| --- | --- |
| Git ထဲ သိမ်း | Config ကို repo ထဲ ထားရင် history, review, revert ရတယ် |
| Schema | JSON Schema ဒါမှမဟုတ် typed config class နဲ့ type, range, required field စစ် |
| Validation | "max_connections > 0 နဲ့ ≤ 10,000"၊ "timeout < retry_interval × retries" လို field ကြား ကိုက်ညီမှု |
| Fail-safe load | Config မှားရင် crash မလုပ်ဘဲ အဟောင်းကို ဆက်သုံး၊ alert ပို့ |
| Progressive | Config ကိုလည်း region ဒါမှမဟုတ် host အနည်းငယ်မှာ အရင် canary (အခန်း ၂၉) |
| Diff ဖတ်ရလွယ် | "100 → 1000 (10x)" ဆိုပြီး အပြောင်းအလဲ ပမာဏ ထင်ရှားအောင် |
| Limit ကျော်ရင် ကိုင်တွယ် | Cloudflare မှာဆို 200 ကျော်ရင် panic မဖြစ်ဘဲ ဖိုင်ကို ငြင်းပြီး အဟောင်းကို ဆက်သုံးရမှာ |

Fail-safe load က အထူးအရေးကြီးတယ်။ Config ဆိုး တစ်ခုက system ကို ပျက်စေမယ့်အစား အဲ့ဒီ ပြောင်းလဲမှုကိုပဲ ငြင်းလိုက်ရမယ်။ Cloudflare ရဲ့ remediation ထဲမှာလည်း core proxy module တွေ error ဖြစ်တဲ့အခါ ဘယ်လို ပျက်လဲ (failure mode) ကို ပြန်စစ်ဖို့ ပါတယ်။

### 32.4 Facebook 2021: စစ်ဆေးတဲ့ tool ကိုယ်တိုင်မှာ bug

2021 အောက်တိုဘာ ၄ မှာ Facebook (Meta) ရဲ့ service အားလုံး နာရီအတော်ကြာ ပျက်ခဲ့တယ်။ Meta ရဲ့ engineering blog အရ ပုံမှန် maintenance လုပ်နေရင်း global backbone capacity ကို စစ်ဖို့ ရည်ရွယ်တဲ့ command တစ်ခုက backbone network ရဲ့ connection အားလုံးကို ဖြုတ်ချလိုက်တယ်။ ဒီလို command မျိုးကို တားဖို့ audit tool ရှိပါတယ်။ ဒါပေမဲ့ အဲ့ဒီ tool မှာ bug ရှိနေလို့ မတားနိုင်ခဲ့ဘူး။ Data center တွေနဲ့ ဆက်သွယ်မှု ပြတ်သွားတော့ DNS server တွေက BGP advertisement တွေကို ရုပ်သိမ်းလိုက်ပြီး internet က Facebook ကို ရှာမတွေ့တော့ဘူး။ Engineer တွေ ပြဿနာရှာဖို့ သုံးတဲ့ internal tool တွေလည်း ပျက်နေတယ်။ Remote access မရလို့ data center ကို ကိုယ်တိုင် သွားရပြီး physical security တင်းကျပ်တာကြောင့် ထပ်ကြာသွားတယ်။

Swiss cheese နဲ့ ကြည့်ရင် audit tool က command ကို စစ်တဲ့ အလွှာပါ။ သူ့ bug က အပေါက်ပေါ့။ ဒါဆို tool ကိုယ်တိုင်ကို ဘယ်သူ စစ်လဲ (အခန်း ၁၇ မှာ poka-yoke ကို စမ်းဖို့ ပြောခဲ့သလိုပဲ)။ Internal tool တွေက ပျက်နေတဲ့ system ပေါ်မှာပဲ မှီခိုနေတာက Cloudflare 2019 kill switch ပြဿနာ (အခန်း ၃၀) နဲ့ အတူတူပါ။ Security ကြောင့် recovery နှေးသွားတာကိုတော့ Meta ကိုယ်တိုင် trade-off အဖြစ် ဖော်ပြထားတယ်၊ နေ့စဉ် security အတွက် တန်တယ်တဲ့။ Safety layer တစ်ခု (security) က တခြား layer (recovery) ကို နှေးစေနိုင်တယ် ဆိုတာ အခန်း ၅၂ ရဲ့ cost of safety ပါ။

### 32.5 Environment ရောထွေးခြင်း

အန္တရာယ် အကြီးဆုံး config အမှား တစ်ခုက "ငါ staging မှာ ရှိတယ် ထင်တာ၊ တကယ်က production" ဆိုတာပါ။ GitLab 2017 (အခန်း ၂၈, ၄၀) မှာ secondary လို့ ထင်ပြီး primary ပေါ်မှာ command run မိခဲ့တယ်။

အခန်း ၁၇ ရဲ့ poka-yoke နည်းတွေနဲ့ ကာကွယ်လို့ရတယ်။ Terminal prompt နဲ့ dashboard header ကို production မှာ အနီရောင် ထားပြီး hostname ထဲ `prod` ထည့်ပါ။ Production credential ကို default မထားပါနဲ့၊ ကိုယ့် laptop ရဲ့ `.env` ထဲမှာ production key မထားပါနဲ့။ `kubectl` context ဒါမှမဟုတ် cloud profile ကို production ပြောင်းဖို့ command သီးသန့် သုံးခိုင်းပြီး timeout နဲ့ ပြန်ပြောင်းအောင် ထားပါ။ Destructive command တွေမှာ "ဖျက်မယ့် database နာမည်ကို ရိုက်ပါ" ဆိုပြီး environment ကို ကိုယ်တိုင် ရိုက်ခိုင်းပါ (အခန်း ၂၃ က active input)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Staging ထင်ပြီး production မှာ command run မိခဲ့တာ (ဒါမှမဟုတ် run ခါနီးမှ သတိထားမိခဲ့တာ)၊ ဒါမှမဟုတ် certificate/token သက်တမ်းကုန်လို့ ရုတ်တရက် ပျက်ခဲ့တဲ့ အတွေ့အကြုံ။

### 32.6 Secret နဲ့ certificate အမှားများ

Secret ဆိုတာ password, API key, token, certificate တွေပါ။ အမှားပုံစံတွေက ဒီလိုပါ။

| ပုံစံ | ဥပမာ | Layer |
| --- | --- | --- |
| ပေါက်ကြား | Commit, log, error message ထဲ ပါသွား | Secret scan (အခန်း ၂၇), log redaction |
| သက်တမ်းကုန် | Certificate, token expire | ရက် ၃၀၊ ၇၊ ၁ ကြိုသတိပေးတဲ့ expiry monitoring |
| Rotation က ပျက်စေ | Key အသစ်ပြောင်းပြီး service တစ်ခုက အဟောင်းကို ဆက်သုံး | Key နှစ်ခုလုံး တစ်ပြိုင်နက် လက်ခံတဲ့ ကာလ (အခန်း ၃၁) |
| Environment မှား | Staging key ကို production မှာ သုံး | Key prefix (`sk_live_`, `sk_test_`) နဲ့ startup မှာ စစ် |
| Scope ကျယ်လွန်း | Read ပဲ လိုတာကို admin key ပေး | Least privilege |

သက်တမ်းကုန်တဲ့ certificate က အထူးစိတ်ဝင်စားစရာပါ။ ဘယ်သူမှ ဘာမှ မပြောင်းဘဲ ပျက်သွားတာမို့လို့ပါ။ အခန်း ၂၇ က Equifax မှာ traffic စစ်တဲ့ စက်ရဲ့ certificate က ၁၀ လလောက် သက်တမ်းကုန်နေပြီး encrypted traffic ကို မစစ်ဘဲ လွှတ်နေခဲ့တယ်။ ဒါ outage မဟုတ်ဘဲ layer တစ်ခု အသံတိတ် ပျက်နေတာပါ။ ဘယ်သူမှ မသိတော့ ပိုဆိုးတယ်။

ကာကွယ်ဖို့ certificate နဲ့ token တိုင်းကို ဘယ်မှာ သုံးလဲ၊ ဘယ်တော့ ကုန်လဲ၊ ဘယ်သူ ပိုင်လဲ ဆိုပြီး inventory လုပ်ထားပါ။ ACME/Let's Encrypt လို အလိုအလျောက် renew ကို သုံးပါ။ Manual renew ဆိုရင် နောက်ဆုံး ဘယ်သူမှ မမှတ်မိတော့ဘူး။ Alert ကိုလည်း renew အောင်မြင်တာအပေါ် မထားဘဲ "ကုန်ရက် ၁၄ ရက်အတွင်း ရောက်နေပြီ" ဆိုတာအပေါ် ထားပါ။ အခန်း ၂၈ မှာ backup ရှိမရှိကို monitor လုပ်သလိုပါပဲ။

### 32.7 Code agent နဲ့ config/secret

Agent က `.env` ကို ဖတ်တတ်တယ်။ Agent ရဲ့ context ထဲ secret ရောက်သွားရင် log, transcript, ပြင်ပ service တွေဆီ ရောက်သွားနိုင်တယ်။ Agent ရဲ့ workspace ထဲ production secret မထားပါနဲ့၊ deny rule နဲ့ `.env*` ဖတ်တာကို ပိတ်ပါ (အခန်း ၁၈)။

Agent က test fail လို့ timeout ကို တိုးလိုက်တာ၊ limit ကို ဖြုတ်လိုက်တာမျိုး config ကို "ပြင်" တတ်တယ်။ Config ဖိုင် ပြောင်းလဲမှုကို code လိုပဲ review လုပ်ပါ။ "အလုပ်ဖြစ်အောင်" ဆိုပြီး URL နဲ့ key ကို code ထဲ hardcode လုပ်တတ်တာလည်း ရှိတယ်၊ secret scan နဲ့ instruction နဲ့ ကာပါ။ Agent ကို production context ဒါမှမဟုတ် credential ရှိနေတဲ့ shell ထဲမှာ မ run ပါနဲ့။

ပြောင်းပြန်အနေနဲ့ agent ကို config schema ရေးခိုင်းတာက တကယ် အသုံးဝင်တယ်။ "ဒီ config ဖိုင်အတွက် range နဲ့ cross-field စစ်တဲ့ schema နဲ့ validation ရေးပြီး CI မှာ စစ်အောင် လုပ်ပါ" လို့ ခိုင်းလို့ရတယ်။

### 32.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Config ဘယ်မှာ | Config service + Git + schema + canary | Git + schema | Git + typed config class |
| Validation | Schema + semantic + fail-safe load | Schema | Startup မှာ validate၊ မှားရင် မစ |
| Progressive config | ရှိ | Flag နဲ့ | Flag နဲ့ |
| Environment | Account/project ခွဲ၊ prod အနီရောင် | Project ခွဲ | Project ခွဲ၊ laptop မှာ prod key မထား |
| Secret | Vault, auto-rotate, inventory | Managed secret store | Platform secret store၊ agent ကို ပိတ် |
| Cert | Auto-renew + expiry alert | Auto-renew | Platform managed |

## မှတ်ထားရန်

- Outage တွေရဲ့ ၃၁% လောက်က config push ကနေ လာတယ်၊ code နဲ့ သိပ်မကွာဘူး။ ဒါပေမဲ့ ကာကွယ်တဲ့ အလွှာ နည်းတယ်။ Config ကို code လို ဆက်ဆံပါ။
- Config အမှား အများစုကို format, range စတာတွေနဲ့ စက်က စစ်လို့ရတယ်။ Schema နဲ့ validation ထားပါ။
- ကိုယ်ထုတ်တဲ့ config ကိုလည်း user input လို စစ်ပါ (Cloudflare 2025)။ မှားရင် crash မလုပ်ဘဲ ငြင်းပါ။
- စစ်တဲ့ tool ကိုယ်တိုင်ကိုလည်း စစ်ပါ (Facebook 2021)။ Recovery tool တွေကို ပျက်နေတဲ့ system ပေါ် မမှီခိုစေနဲ့။
- Production နဲ့ staging မရောအောင် မြင်သာအောင်လုပ်၊ credential ခွဲ၊ context ကို တမင်မှ ပြောင်းရအောင် ထားပါ။
- Secret တွေ ပေါက်တာ၊ ကုန်တာ၊ rotate ပျက်တာ၊ environment မှားတာ၊ scope ကျယ်တာကို သတိထားပါ။ Cert ကုန်ရက်ကို alert ထားပါ။
- Agent ရဲ့ workspace ထဲ production secret မထားပါနဲ့။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Production ကို ပြောင်းနိုင်တဲ့ config တွေ (env var, dashboard setting, config file, flag) ကို စာရင်းလုပ်ပါ။ တစ်ခုချင်းမှာ 32.1 ဇယားထဲက ဘယ်အလွှာတွေ ရှိလဲ။
2. App ကို `max_connections: -1` လို config မှားနဲ့ စကြည့်ပါ။ Crash ဖြစ်လား၊ ငြင်းလား၊ ဒါမှမဟုတ် ဘာမှမပြောဘဲ လက်ခံလိုက်လား။
3. ကိုယ့် certificate နဲ့ token တွေ ဘယ်တော့ ကုန်မလဲ ရှာကြည့်ပါ။ ရှာရတာ ကြာရင် inventory လုပ်ပါ။
## Sources

- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Yin, Z. et al. (2011). [An Empirical Study on Configuration Errors in Commercial and Open Source Systems](https://doi.org/10.1145/2043556.2043572). *SOSP 2011*.
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/). Cloudflare Blog.
- Janardhan, S. (2021). [More details about the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/). Engineering at Meta.
- US GAO (2018). [GAO-18-559](https://www.gao.gov/assets/700/694347.pdf) (ကြည့် — အခန်း ၂၇)။
