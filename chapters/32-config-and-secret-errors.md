# အခန်း ၃၂ — Config နဲ့ secret အမှားများ

![Chapter 32 illustration](../assets/chapter-32-configuration.png)

> Code ပြောင်းရင် PR ဖွင့်တယ်။ Review ရတယ်။ Test run တယ်။ Canary လုပ်တယ်။
>
> Config ဖိုင်ထဲက `max_connections: 100` ကို `1000` ပြောင်းရင်တော့ — dashboard မှာ ပြင်၊ save နှိပ်။ ပြီးပြီ။
>
> ဘယ်ဟာက production ကို ပိုပြောင်းနိုင်လဲ။

## ဒီအခန်းပြီးရင်

- Config ပြောင်းလဲမှုက ဘာကြောင့် code ပြောင်းလဲမှုလောက် (ဒါမှမဟုတ် ပိုပြီး) အန္တရာယ် ရှိလဲ နားလည်မယ်။
- Config ကို "code လို" ကိုင်တွယ်တဲ့ နည်းတွေ သိမယ်။
- Secret နဲ့ certificate ရဲ့ အမှား ပုံစံတွေကို သိမယ်။
- Environment ရောထွေးမှု (prod vs staging) ကို ကာကွယ်တတ်မယ်။

### 32.1 Config — ပုန်းနေတဲ့ deploy

အခန်း ၂၉ မှာ Google SRE ရဲ့ outage အစပျိုးချက် ဇယားကို ပြခဲ့တယ် — **configuration push ၃၁%**, binary push ၃၇% နဲ့ သိပ်မကွာဘူး။ ဒါပေမဲ့ အဖွဲ့ အများစုမှာ config ပြောင်းလဲမှုက code ထက် **အလွှာ အများကြီး နည်းတယ်** —

| အလွှာ | Code | Config (အများအားဖြင့်) |
| --- | --- | --- |
| Review | PR + approve | တစ်ခါတစ်ရံ |
| Type check | ✅ | ❌ (string, number — ဘာမဆို) |
| Test | ✅ | ❌ |
| Canary | ✅ | တစ်ခါတည်း အကုန် |
| Rollback | Deploy ဟောင်း | "ဟောင်းက ဘာလဲ" — မှတ်တမ်း မရှိ |
| မှတ်တမ်း | Git history | Dashboard — ဘယ်သူ ဘာပြောင်းလဲ မသိ |

"ဒါ code မဟုတ်ဘူး၊ setting ပဲ" ဆိုတဲ့ ခံစားချက်က Swiss cheese အလွှာတွေကို **ကျော်ဖို့ ခွင့်ပြုချက်** ဖြစ်သွားတယ်။

Configuration error ကို လေ့လာတဲ့ Yin et al. (2011) ရဲ့ SOSP paper က commercial နဲ့ open source system တွေက misconfiguration case ၅၄၆ ခုကို ခွဲခြမ်းစိတ်ဖြာတယ်။ Parameter အမှားတွေရဲ့ ၃၈.၁–၅၃.၇% က **format ဒါမှမဟုတ် စည်းမျဉ်းကို ရှင်းရှင်းလင်းလင်း ချိုးတဲ့** illegal parameter တွေကြောင့် — ဆိုလိုတာက **စက်က စစ်လို့ ရတဲ့** အမှားတွေ။

### 32.2 Cloudflare 2025 — ကိုယ်ထုတ်တဲ့ config ကိုလည်း မယုံရ

2025 နိုဝင်ဘာ ၁၈ မှာ Cloudflare ရဲ့ network က နာရီအတော်ကြာ HTTP 5xx error တွေ ပြခဲ့တယ်။ Postmortem အရ —

1. Database (ClickHouse) ရဲ့ access control ပြောင်းလဲမှုကြောင့် query တစ်ခုက **duplicate row** တွေ ပြန်ပေးလာတယ်။
2. အဲ့ဒီ query ကနေ ထုတ်တဲ့ Bot Management "feature file" က **အရွယ် နှစ်ဆလောက်** ဖြစ်သွားတယ်။
3. ဖိုင်ကို network ရဲ့ စက်တိုင်းဆီ ဖြန့်တယ်။
4. Bot module က feature **၂၀၀** အထိ memory ကြိုယူထားတယ် (ပုံမှန် ~၆၀ ပဲ သုံး)။ ဖိုင်အသစ်က ကန့်သတ်ချက်ကို ကျော်တော့ **panic** — 5xx error။
5. ဖိုင်ကို ၅ မိနစ်တိုင်း ပြန်ထုတ်တယ်။ Update လုပ်ပြီးသား node ပေါ်မှာ query run မှ data မှားတော့ ဖိုင်ကောင်း ဖိုင်ဆိုး တလှည့်စီ ဖြန့်ပြီး network က ကောင်းလိုက် ပျက်လိုက် ဖြစ်တယ် — အစပိုင်း DDoS လို့ သံသယ ဖြစ်စေခဲ့တယ်။

Remediation ရဲ့ ပထမ အချက် —

> Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ configuration ဖိုင်တွေကို **user ထည့်တဲ့ input လိုပဲ** ခိုင်မာစွာ စစ်ပြီးမှ လက်ခံ

ဒါ အရေးကြီးတဲ့ သင်ခန်းစာပါ။ "ငါတို့ system က ထုတ်တာ — ယုံလို့ရတယ်" ဆိုတဲ့ ယူဆချက်က **trust boundary** (အခန်း ၂၇) ကို မမြင်စေတယ်။ Config ကို ဘယ်သူ ထုတ်ထုတ် — လူ၊ script၊ pipeline၊ AI — **စစ်ပြီးမှ** သုံး။

### 32.3 Config ကို code လို ကိုင်တွယ်

| အလွှာ | ဘယ်လို |
| --- | --- |
| **Git ထဲ** | Config ကို repo ထဲ သိမ်း — history, review, revert ရ |
| **Schema** | JSON Schema, typed config class — type, range, required field |
| **Validation** | "max_connections > 0 နဲ့ ≤ 10,000"၊ "timeout < retry_interval × retries" (field ကြား ကိုက်ညီမှု) |
| **Fail-safe load** | Config မှားရင် **ဟောင်းကို ဆက်သုံး** — crash မလုပ်နဲ့၊ alert ပို့ |
| **Progressive** | Config ကိုလည်း canary — region/host အနည်းငယ် အရင် (အခန်း ၂၉) |
| **Diff ကို လူ ဖတ်ရလွယ်** | "100 → 1000 (10x)" — အပြောင်းအလဲ ပမာဏ ထင်ရှား |
| **Limit ကို ကျော်ရင် ကိုင်တွယ်** | Cloudflare — 200 ကျော်ရင် panic မဟုတ်ဘဲ ဖိုင်ကို ငြင်း၊ ဟောင်းကို ဆက်သုံး |

"Fail-safe load" က အထူး အရေးကြီးတယ်။ Config ဆိုး တစ်ခုက system ကို **ပျက်** စေမယ့်အစား **ပြောင်းလဲမှုကို ငြင်း** စေရမယ်။ Cloudflare ရဲ့ remediation ထဲမှာလည်း core proxy module တွေရဲ့ error condition failure mode ကို ပြန်စစ်ဖို့ ပါတယ်။

### 32.4 Facebook 2021 — စစ်ဆေးတဲ့ tool ကိုယ်တိုင် bug

2021 အောက်တိုဘာ ၄ မှာ Facebook (Meta) ရဲ့ service အားလုံး နာရီအတော်ကြာ ပျက်ခဲ့တယ်။ Meta ရဲ့ engineering blog အရ —

- ပုံမှန် maintenance အတွင်း **global backbone capacity ကို စစ်ဖို့** ရည်ရွယ်တဲ့ command တစ်ခုက backbone network ရဲ့ connection အားလုံးကို ဖြုတ်လိုက်တယ်။
- ဒီလို command ကို တားဖို့ **audit tool** ရှိတယ် — ဒါပေမဲ့ အဲ့ဒီ tool မှာ bug ရှိလို့ မတားခဲ့ဘူး။
- Data center တွေနဲ့ ဆက်သွယ်မှု ပြတ်တော့ DNS server တွေက BGP advertisement တွေကို ရုပ်သိမ်း — internet က Facebook ကို ရှာမတွေ့တော့ဘူး။
- Engineer တွေ ပြဿနာ ရှာဖို့ သုံးတဲ့ **internal tool တွေလည်း ပျက်** တယ်။ Remote access မရလို့ data center ကို ကိုယ်တိုင် သွားရတယ် — physical security တင်းကျပ်လို့ အချိန်ကြာတယ်။

Swiss cheese မျက်လုံးနဲ့ —

- **Audit tool** = command ကို စစ်တဲ့ အလွှာ။ Bug = အပေါက်။ **Tool ကိုယ်တိုင်ကို ဘယ်သူ စစ်လဲ** (အခန်း ၁၇ — poka-yoke ကို စမ်း)။
- **Internal tool တွေ ပျက်နေတဲ့ system ပေါ် မှီခို** = Cloudflare 2019 kill switch ပြဿနာ (အခန်း ၃၀) နဲ့ အတူတူ။
- **Security ကြောင့် recovery နှေး** — Meta ကိုယ်တိုင် ဒါကို trade-off လို့ ဖော်ပြတယ် — နေ့စဉ် security အတွက် တန်တယ်။ Safety layer တစ်ခု (security) က တခြား layer (recovery) ကို နှေးစေနိုင်တယ် — အခန်း ၅၂ cost of safety။

### 32.5 Environment ရောထွေးခြင်း

အန္တရာယ် အကြီးဆုံး config အမှား တစ်ခုက **"ငါ staging မှာ ရှိတယ် ထင်တာ၊ တကယ်တော့ production"** ပါ။ GitLab 2017 (အခန်း ၂၈, ၄၀) — secondary လို့ ထင်ပြီး primary မှာ command run မိတယ်။

ကာကွယ်နည်း (အခန်း ၁၇ poka-yoke) —

- **မြင်သာအောင်** — Terminal prompt, dashboard header ကို production မှာ **အနီရောင်**။ Hostname မှာ `prod` ထည့်။
- **Credential ခွဲ** — Production credential ကို default မထား။ ကိုယ့် laptop ရဲ့ `.env` မှာ production key မထား။
- **Context တမင် ပြောင်းရ** — `kubectl` context, cloud profile ကို production သို့ ပြောင်းဖို့ command သီးသန့် + timeout နဲ့ ပြန်ပြောင်း။
- **Destructive command မှာ environment ကို ရိုက်ခိုင်း** — "ဖျက်မယ့် database နာမည် ရိုက်ပါ" (အခန်း ၂၃ active input)။

### 32.6 Secret နဲ့ certificate အမှားများ

Secret (password, API key, token, certificate) ရဲ့ အမှား ပုံစံ —

| ပုံစံ | ဥပမာ | Layer |
| --- | --- | --- |
| **ပေါက်ကြား** | Commit ထဲ, log ထဲ, error message ထဲ | Secret scan (အခန်း ၂၇), log redaction |
| **သက်တမ်းကုန်** | Certificate, token expire | Expiry monitoring — ရက် ၃၀/၇/၁ ကြိုသတိပေး |
| **Rotation က ပျက်စေ** | Key အသစ် ပြောင်းပြီး service တစ်ခုက ဟောင်းကို ဆက်သုံး | Key နှစ်ခု တစ်ပြိုင်နက် လက်ခံ ကာလ (အခန်း ၃၁) |
| **Environment မှား** | Staging key ကို production မှာ | Key prefix (`sk_live_`, `sk_test_`) + startup မှာ စစ် |
| **Scope ကျယ်လွန်း** | Read ပဲ လိုတာကို admin key | Least privilege |

**သက်တမ်းကုန် certificate** က အထူး စိတ်ဝင်စားစရာ — ဘယ်သူမှ ဘာမှ မပြောင်းဘဲ ပျက်တယ်။ အခန်း ၂၇ ရဲ့ Equifax မှာ traffic စစ်တဲ့ စက်ရဲ့ certificate က ~၁၀ လ သက်တမ်းကုန်နေပြီး encrypted traffic ကို မစစ်ဘဲ လွှတ်ခဲ့တယ် — ဒါက outage မဟုတ်ဘဲ **အသံတိတ် layer ပျက်ခြင်း** ပါ။ ပိုဆိုးတယ် — ဘယ်သူမှ မသိဘူး။

ကာကွယ်နည်း —

- Certificate/token တိုင်းကို **inventory** — ဘယ်မှာ သုံးလဲ၊ ဘယ်တော့ ကုန်လဲ၊ ဘယ်သူ ပိုင်လဲ။
- **အလိုအလျောက် renew** (ACME/Let's Encrypt လို)။ Manual renew = နောက်ဆုံး ဘယ်သူမှ မမှတ်မိ။
- Renew **fail** ကို alert — renew success ကို မဟုတ်ဘဲ "ကုန်ရက် ၁၄ ရက် အတွင်း" ကို alert (အခန်း ၂၈ "backup ရှိကြောင်း" monitor နဲ့ တူ)။

### 32.7 Code agent နဲ့ config/secret

- **Agent က `.env` ကို ဖတ်တယ်** — Agent ရဲ့ context ထဲ secret ရောက်ရင် log, transcript, ပြင်ပ service ဆီ ရောက်နိုင်တယ်။ Agent ရဲ့ workspace မှာ production secret မထားနဲ့။ Deny rule နဲ့ `.env*` ဖတ်ခြင်းကို ပိတ်ပါ (အခန်း ၁၈)။
- **Agent က config ကို "ပြင်" တယ်** — Test fail လို့ timeout ကို တိုး၊ limit ကို ဖြုတ်။ Config ဖိုင် ပြောင်းလဲမှုကို code လို review။
- **Agent က hardcode လုပ်တယ်** — "အလုပ်ဖြစ်အောင်" URL, key ကို code ထဲ တိုက်ရိုက်။ Secret scan + instruction။
- **Agent ကို config schema ရေးခိုင်း** — ဒါက အသုံးဝင်တယ်။ "ဒီ config ဖိုင်အတွက် schema နဲ့ validation (range, cross-field) ရေး၊ CI မှာ စစ်"။
- **Agent ကို environment မှားမှာ** — Agent ကို production context/credential ရှိတဲ့ shell မှာ run မနေပါနဲ့။

### 32.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Config ဘယ်မှာ | Config service + Git + schema + canary | Git + schema | Git + typed config class |
| Validation | Schema + semantic + fail-safe load | Schema | Startup မှာ validate, မှားရင် မစ |
| Progressive config | ✅ | Flag နဲ့ | Flag နဲ့ |
| Environment | Separate account/project, prod အနီရောင် | Separate project | Separate project, laptop မှာ prod key မထား |
| Secret | Vault, auto-rotate, inventory | Managed secret store | Platform secret store, agent ကို ပိတ် |
| Cert | Auto-renew + expiry alert | Auto-renew | Platform managed |

## မှတ်ထားရန်

- Config push ~၃၁% — code နဲ့ သိပ်မကွာ။ ဒါပေမဲ့ အလွှာ နည်းတယ်။ **Config = code**။
- Config အမှား အများစု — စက်က စစ်လို့ရ (format, range)။ Schema + validation။
- ကိုယ်ထုတ်တဲ့ config ကိုလည်း user input လို စစ် (Cloudflare 2025)။ မှားရင် **ငြင်း**၊ crash မလုပ်။
- စစ်တဲ့ tool ကိုယ်တိုင်ကို စစ် (Facebook 2021)။ Recovery tool က ပျက်နေတဲ့ system ပေါ် မမှီခိုစေနဲ့။
- Prod vs staging — မြင်သာ, credential ခွဲ, context တမင် ပြောင်း။
- Secret — ပေါက်, ကုန်, rotate, environment, scope။ Cert ကုန်ရက်ကို alert။
- Agent workspace မှာ production secret မထား။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Production ကို ပြောင်းနိုင်တဲ့ config တွေ (env var, dashboard setting, config file, flag) စာရင်းလုပ်ပါ။ §32.1 ဇယားရဲ့ ဘယ်အလွှာ ရှိလဲ။
2. App ကို config မှားမှား (ဥပမာ `max_connections: -1`) နဲ့ စကြည့်ပါ။ Crash လား၊ ငြင်းလား၊ အသံတိတ် လက်ခံလား။
3. ကိုယ့် certificate/token တွေ ဘယ်တော့ ကုန်မလဲ — ကြည့်ဖို့ ဘယ်လောက် ကြာလဲ။ ကြာရင် inventory လုပ်ပါ။

## Sources

- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Yin, Z. et al. (2011). [An Empirical Study on Configuration Errors in Commercial and Open Source Systems](https://doi.org/10.1145/2043556.2043572). *SOSP 2011*.
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/). Cloudflare Blog.
- Janardhan, S. (2021). [More details about the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/). Engineering at Meta.
- US GAO (2018). [GAO-18-559](https://www.gao.gov/assets/700/694347.pdf) (ကြည့် — အခန်း ၂၇)။
