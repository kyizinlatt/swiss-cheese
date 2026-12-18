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

အခန်း ၂၉ မှာ Google SRE ရဲ့ outage အစပျိုးချက် ဇယားကို ပြခဲ့တယ်။ Google ရဲ့ ၂၀၁၀–၂၀၁၇ postmortem နမူနာထဲမှာ outage ကို စတင်ဖြစ်စေတဲ့ အရာ (trigger) အနေနဲ့ configuration push က ၃၁%၊ binary push က ၃၇% ဆိုတော့ သိပ်မကွာဘူး။ ဒါပေမဲ့ အခန်းအစက team လို အဖွဲ့မျိုးမှာ config ပြောင်းလဲမှုကို ကာကွယ်တဲ့ အလွှာက code ထက် အများကြီး နည်းနေတတ်တယ်။ အောက်က ဇယားက အဲ့ဒီလို အဖွဲ့ရဲ့ ပုံစံကို ပြတာပါ၊ စစ်တမ်းကောက်ထားတဲ့ ကိန်းဂဏန်း မဟုတ်ပါဘူး။

| အလွှာ | Code | Config (အခန်းအစက ပုံစံ) |
| --- | --- | --- |
| Review | PR + approve | တစ်ခါတစ်ရံ |
| Type check | ရှိ | မရှိ (string ဖြစ်ဖြစ် number ဖြစ်ဖြစ် ဘာမဆို) |
| Test | ရှိ | မရှိ |
| Canary | ရှိ | တစ်ခါတည်း အကုန် |
| Rollback | Deploy ဟောင်း ပြန်တင် | အဟောင်းက ဘာလဲ မှတ်တမ်း မရှိ |
| မှတ်တမ်း | Git history | Dashboard၊ ဘယ်သူ ဘာပြောင်းလဲ မသိ |

"ဒါ code မဟုတ်ပါဘူး၊ setting ပဲ" ဆိုတဲ့ ခံစားချက်က Swiss cheese အလွှာတွေကို ကျော်ခွင့် ပေးလိုက်သလို ဖြစ်သွားတယ်။

Yin et al. (2011) ရဲ့ SOSP paper က commercial storage system တစ်ခုနဲ့ open source system လေးခုက misconfiguration case ၅၄၆ ခုကို ခွဲခြမ်းစိတ်ဖြာထားတယ်။ System တစ်ခုချင်းမှာ parameter အမှားတွေရဲ့ ၃၈.၁ ကနေ ၅၃.၇% ဟာ format ဒါမှမဟုတ် စည်းမျဉ်းကို ရှင်းရှင်းလင်းလင်း ချိုးထားတဲ့ illegal parameter တွေ ဖြစ်တယ်။ သက်ဆိုင်ရာ စည်းကမ်းကို checker ထဲ သတ်မှတ်ထားရင် ဖမ်းမိနိုင်တဲ့ အမှားတွေပါ။ ကျန်တာတွေကတော့ စည်းကမ်းနဲ့ ကိုက်ပေမဲ့ လိုချင်တဲ့ ရလဒ် မထွက်တဲ့ တန်ဖိုးတွေပါ။ ဒါမျိုးကို လက်တွေ့ စမ်းကြည့်မှ သိရတယ်။

### 32.2 Cloudflare 2025: ကိုယ်ထုတ်တဲ့ config ကိုလည်း မယုံရ

2025 နိုဝင်ဘာ ၁၈ မှာ Cloudflare ရဲ့ network က နာရီအတော်ကြာ ပြဿနာ တက်ခဲ့တယ်။ Proxy အသစ် (FL2) ကနေ ဖြတ်တဲ့ traffic မှာ HTTP 5xx error တွေ ပြပြီး proxy ဟောင်းမှာတော့ bot score တွေ မှားထွက်ခဲ့တယ်။ Postmortem အရ ဖြစ်စဉ်က ဒီလိုပါ။

1. Database (ClickHouse) ရဲ့ access control ပြောင်းလဲမှုကြောင့် query တစ်ခုက အရင်က မမြင်ရတဲ့ table တွေရဲ့ metadata ကိုပါ မြင်လာတယ်။ Query က database နာမည်နဲ့ စစ်ထုတ်ထားတာ မရှိတော့ duplicate လို ဖြစ်နေတဲ့ row တွေ ပြန်ပေးလာတယ်။ Query က ရလဒ် ကျဉ်းကျဉ်းပဲ ထွက်မယ်လို့ ယူဆထားခဲ့တာပါ။
2. အဲ့ဒီ query ကနေ ထုတ်တဲ့ Bot Management "feature file" ရဲ့ ဖိုင်အရွယ်က နှစ်ဆ ဖြစ်သွားတယ်။
3. ဖိုင်ကို network ထဲက စက်တိုင်းဆီ ဖြန့်လိုက်တယ်။
4. Bot module က feature ၂၀၀ အထိ memory ကြိုယူထားတယ် (ပုံမှန် ၆၀ လောက်ပဲ သုံးတယ်)။ ဖိုင်မှားထဲက feature အရေအတွက်က ၂၀၀ ကျော်သွားတော့ panic ဖြစ်ပြီး 5xx error ပြတယ်။
5. ဖိုင်ကို ငါးမိနစ် တစ်ခါ ပြန်ထုတ်တယ်။ ထုတ်တိုင်း query က ဘယ် database စက်ဆီ ရောက်လဲပေါ် မူတည်ပြီး ဖိုင်မှန်လည်း ထွက်နိုင်တယ်၊ ဖိုင်မှားလည်း ထွက်နိုင်တယ်။ ဒါကြောင့် network က ကောင်းလိုက် ပျက်လိုက် ဖြစ်နေတယ်။ နောက်ဆုံး စက်တိုင်းက ဖိုင်မှား ထုတ်လာတော့ ဆက်တိုက် ပျက်နေတယ်။ အစပိုင်းမှာ DDoS လို့တောင် သံသယ ဖြစ်ခဲ့ကြပေမဲ့ နောက်ဆုံး Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ config ဖိုင်မှားကြောင့် ဖြစ်မှန်း သိရတယ်။

Engineer တွေက ဖိုင်ဖြန့်တာကို ရပ်၊ ကောင်းမှန်းသိတဲ့ ဖိုင်ဟောင်းကို ပြန်ထည့်ပြီး proxy ကို restart လုပ်ပြီးမှ ပြန်ကောင်းလာတယ်။ Remediation ရဲ့ ပထမဆုံး အချက်က Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ configuration ဖိုင်တွေကိုလည်း user ထည့်တဲ့ input လိုပဲ ခိုင်ခိုင်မာမာ စစ်ပြီးမှ လက်ခံဖို့ပါ။

ဒါ အရေးကြီးတဲ့ သင်ခန်းစာပါ။ "ငါတို့ system ကိုယ်တိုင် ထုတ်တာပဲ၊ ယုံလို့ရတယ်" ဆိုတဲ့ ယူဆချက်က trust boundary (အခန်း ၂၇) ကို မမြင်အောင် ဖုံးထားတယ်။ Config ကို လူ၊ script၊ pipeline၊ AI ဘယ်သူ ထုတ်ထုတ် စစ်ပြီးမှ သုံးပါ။

### 32.3 Config ကို code လို ကိုင်တွယ်

| အလွှာ | ဘယ်လို |
| --- | --- |
| Git ထဲ သိမ်း | Secret မဟုတ်တဲ့ setting, schema, ဥပမာ ဖိုင်နဲ့ "ဘယ် secret ကို သုံးမလဲ" ဆိုတဲ့ ညွှန်းချက်ကို repo ထဲ ထားရင် history, review, revert ရတယ်။ Password, key လို တကယ့် secret တန်ဖိုးကိုတော့ Git ထဲ မထည့်ဘဲ secret store ထဲ ထားပါ |
| Schema | JSON Schema ဒါမှမဟုတ် typed config class နဲ့ type, range, required field စစ် |
| Validation | Field ကြား ကိုက်ညီမှု။ ဥပမာ ဆိုင်ရဲ့ order app မှာ "တစ်ခါမှာ အနည်းဆုံး ၅ ခု ယူရမယ်" လို့ သတ်မှတ်ထားရင် "အများဆုံး" ကို ၃ ခုလို့ ထားလို့ မရဘူး (`min_items_per_order ≤ max_items_per_order`)။ ကိုယ့် app ရဲ့ အပေါ်ဆုံး ကန့်သတ်ချက်ကိုလည်း ကိုယ့် system တိုင်းပြီးမှ သတ်မှတ်ပါ |
| Fail-safe load | Run နေတဲ့ service က config အသစ်ကို ပြန်ဖတ်တဲ့အခါ မှားနေရင် crash မလုပ်ဘဲ ငြင်း၊ ဘေးကင်းမှန်း သိတဲ့ အဟောင်းကို ဆက်သုံး၊ alert ပို့ |
| Progressive | Config ကိုလည်း region ဒါမှမဟုတ် host အနည်းငယ်မှာ အရင် canary (အခန်း ၂၉) |
| Diff ဖတ်ရလွယ် | "100 → 1000 (10x)" ဆိုပြီး အပြောင်းအလဲ ပမာဏ ထင်ရှားအောင် |
| Limit ကျော်ရင် ကိုင်တွယ် | Cloudflare မှာဆို engineer တွေက ဖိုင်ဟောင်းကို လက်နဲ့ ပြန်ထည့်ခဲ့ရတယ်။ ဒီအခန်းက အကြံပြုတဲ့ ပုံစံကတော့ ၂၀၀ ကျော်ရင် panic မဖြစ်ဘဲ ဖိုင်အသစ်ကို အလိုအလျောက် ငြင်းပြီး အဟောင်းကို ဆက်သုံးတာပါ |

Fail-safe load က အထူးအရေးကြီးတယ်။ Config ဆိုး တစ်ခုက system ကို ပျက်စေမယ့်အစား အဲ့ဒီ ပြောင်းလဲမှုကိုပဲ ငြင်းလိုက်ရမယ်။ Cloudflare ရဲ့ remediation ထဲမှာလည်း core proxy module တွေ error ဖြစ်တဲ့အခါ ဘယ်လို ပျက်လဲ (failure mode) ကို ပြန်စစ်ဖို့ ပါတယ်။

ဒါပေမဲ့ အခြေအနေ သုံးမျိုး ခွဲစဉ်းစားရမယ်။ ပထမက run နေတဲ့ service က config အသစ် ပြန်ဖတ်တာပါ။ ဘေးကင်းမှန်း သိတဲ့ နောက်ဆုံး တန်ဖိုး ရှိရင် အဲ့ဒါကို ဆက်သုံးပြီး alert ပို့လို့ရတယ်။ ဒုတိယက app စတင်တဲ့အချိန် သုံးလို့ရတဲ့ config မရှိတာပါ။ ဒါဆို ရှင်းရှင်းလင်းလင်း error ပြပြီး မစတာ ပိုကောင်းတယ်။ တတိယက အဟောင်းကိုယ်တိုင် သက်တမ်းကုန်နေတာ၊ ပယ်ဖျက်ထားတာ (revoke)၊ လက်ရှိ deploy နဲ့ မကိုက်တာ ဖြစ်နိုင်တာပါ (အခန်း ၃၁ မှာ rollback က ပိုဆိုးစေတဲ့ ဥပမာတွေ ရှိတယ်)။ ဒီလိုဆိုရင် team က ကြိုသတ်မှတ်ထားတဲ့ safe mode နဲ့ ဆက်သွားမလား၊ ရပ်မလား ဆုံးဖြတ်ရမယ်။ Alert ဘယ်သူ့ဆီ ရောက်မလဲ၊ ဆက်သုံးတာ ဘေးကင်းလား ဘယ်သူ ဆုံးဖြတ်မလဲ ဆိုတာ ကြိုရေးထားပါ။

### 32.4 Facebook 2021: စစ်ဆေးတဲ့ tool ကိုယ်တိုင်မှာ bug

2021 အောက်တိုဘာ ၄ မှာ Facebook, Instagram, WhatsApp အပါအဝင် Meta ရဲ့ service တွေ နာရီတော်တော်ကြာ ပျက်ခဲ့တယ် (Cloudflare ရဲ့ တိုင်းတာချက်အရ `facebook.com` ရဲ့ DNS ကို UTC ၁၅:၅၀ လောက်ကနေ ၂၁:၂၀ လောက်ထိ ရှာမတွေ့ခဲ့ဘူး)။ Meta ရဲ့ engineering blog အရ ပုံမှန် maintenance လုပ်နေရင်း global backbone capacity ကို စစ်ဖို့ ရည်ရွယ်တဲ့ command တစ်ခုက backbone network ရဲ့ connection အားလုံးကို ဖြုတ်ချလိုက်တယ်။ ဒီလို command မျိုးကို တားဖို့ audit tool ရှိပါတယ်။ ဒါပေမဲ့ အဲ့ဒီ tool မှာ bug ရှိနေလို့ မတားနိုင်ခဲ့ဘူး။ Data center တွေနဲ့ ဆက်သွယ်မှု ပြတ်သွားတော့ DNS server တွေက BGP advertisement တွေကို ရုပ်သိမ်းလိုက်တယ်။ DNS server တွေ ကိုယ်တိုင်က run နေသေးပေမဲ့ အပြင်ကနေ ရောက်လို့ မရတော့ဘဲ internet က Facebook ကို ရှာမတွေ့တော့ဘူး။ DNS မရတော့ engineer တွေ ပြဿနာရှာဖို့ သုံးတဲ့ internal tool အများကြီးလည်း ပျက်သွားတယ်။ ပုံမှန် ဝင်တဲ့လမ်းရော အရေးပေါ်သုံးတဲ့ out-of-band လမ်းရော မရတော့လို့ data center ကို ကိုယ်တိုင် သွားရတယ်။ စက်တွေဆီ ရောက်ဖို့ physical security နဲ့ system security တင်းကျပ်တာကြောင့် ထပ်ကြာသွားတယ်။

Swiss cheese နဲ့ ကြည့်ရင် audit tool က command ကို စစ်တဲ့ အလွှာပါ။ သူ့ bug က အပေါက်ပေါ့။ ဒါဆို tool ကိုယ်တိုင်ကို ဘယ်သူ စစ်လဲ (poka-yoke ရဲ့ သဘောကို အခန်း ၁၇ မှာ၊ စစ်တဲ့ hook ကိုယ်တိုင်ကို test ရေးဖို့ကို အခန်း ၁၈.၄ မှာ ကြည့်ပါ)။ ဥပမာ "backbone ကို အကုန်ဖြုတ်မယ့် command" ကို နမူနာအနေနဲ့ ထည့်ပြီး audit tool က တကယ် တားလား test တစ်ခု ထားလို့ရတယ်။ ပြန်ပြင်ဖို့ သုံးမယ့် ကိရိယာတွေကိုယ်တိုင် ထိသွားတာကတော့ Cloudflare 2019 kill switch ပြဿနာ (အခန်း ၃၀) နဲ့ ဆင်တယ်။ Security ကြောင့် recovery နှေးသွားတာကိုတော့ ဆောင်းပါးရေးသူ Janardhan က trade-off အဖြစ် ဖော်ပြထားတယ်။ နေ့စဉ်မှာ ခွင့်မရှိသူ ဝင်ဖို့ ခက်စေတာက ဒီလို incident မှာ recovery ပိုကြာစေတာထက် တန်တယ်လို့ သူ ယုံကြည်တယ်တဲ့။ Safety layer တစ်ခု (security) က တခြား layer (recovery) ကို နှေးစေနိုင်တယ် ဆိုတာ အခန်း ၅၂ ရဲ့ cost of safety ပါ။

### 32.5 Environment ရောထွေးခြင်း

"ငါ staging မှာ ရှိတယ် ထင်တာ၊ တကယ်က production" ဆိုတဲ့ အမှားက လုပ်လိုက်တဲ့အရာကို တကယ်သုံးနေတဲ့ data ပေါ် ရောက်သွားစေနိုင်တယ်။ ဆိုင်က ပို့မယ့်စာကို စမ်းတဲ့ group ထဲ ပို့မယ်ထင်ပြီး customer တွေ ရှိတဲ့ group ထဲ တန်းပို့မိတာမျိုးပါ။ Group နှစ်ခု ပုံစံတူနေတော့ နာမည်ကို မကြည့်မိရင် လွဲလွယ်တယ်။ စမ်းတဲ့ group ကို တခြား account နဲ့ သီးသန့် ဖွင့်ထားရင်တော့ ဒီလို လွဲဖို့ ပိုခက်သွားတယ်။ ဆင်တူတဲ့ အမှားက database ထဲမှာလည်း ဖြစ်တယ်။ GitLab 2017 (အခန်း ၂၈, ၄၀) မှာ engineer က database ရဲ့ secondary ပေါ်မှာ data ဖျက်မယ်ထင်ပြီး တကယ်တမ်း primary ပေါ်မှာ command run မိခဲ့တယ်။ Secondary က staging မဟုတ်ပါဘူး၊ production database အစုထဲက တခြား စက်တစ်လုံးပါ။ ပစ်မှတ် မှားတဲ့ ပုံစံကတော့ အတူတူပဲ။

အခန်း ၁၇ ရဲ့ poka-yoke နည်းတွေနဲ့ ကာကွယ်လို့ရတယ်။ တကယ် တားပေးတဲ့ အလွှာက environment အလိုက် ခွဲထားတဲ့ permission ပါ။ Production credential ကို default မထားပါနဲ့၊ ကိုယ့် laptop ရဲ့ `.env` ထဲမှာ production key မထားပါနဲ့။ Context ရွေးတာက ပစ်မှတ်ကို ပြောင်းလိုက်တာပါ (`kubectl config use-context` ဆိုရင် kubeconfig ထဲက current context ကို ပြောင်းတယ်)။ ဒါကြောင့် production ကို ထိဖို့ workflow သီးသန့် သုံးပါ။ Platform က ခွင့်ပြုရင် အချိန်ကန့်သတ်ထားတဲ့ production access ကို သုံးပါ။ အဲ့ဒီလို အလိုအလျောက် ပြန်ပိတ်တာက tool တွေမှာ ပါပြီးသား မဟုတ်ဘဲ သီးသန့် စီစဉ်ရတာပါ။ Terminal prompt နဲ့ dashboard header ကို production မှာ အနီရောင် ထားတာ၊ hostname ထဲ `prod` ထည့်တာက လူ သတိထားမိအောင် ကူညီတဲ့ သတိပေးချက်ပါ (အခန်း ၁၇.၂ က တားတာနဲ့ သတိပေးတာ ကွာပုံ)။ Destructive command တွေမှာ တကယ် ချိတ်ထားတဲ့ account, environment, database ကို ဖတ်ရလွယ်အောင် ပြပြီးမှ "ဖျက်မယ့် database နာမည်ကို ရိုက်ပါ" ဆိုပြီး ကိုယ်တိုင် ရိုက်ခိုင်းပါ (အခန်း ၂၃ က active input)။ Environment နှစ်ခုမှာ database နာမည် တူနေနိုင်လို့ နာမည် ရိုက်ခိုင်းရုံနဲ့ မလုံလောက်ပါဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Staging ထင်ပြီး production မှာ command run မိခဲ့တာ (ဒါမှမဟုတ် run ခါနီးမှ သတိထားမိခဲ့တာ)၊ ဒါမှမဟုတ် certificate/token သက်တမ်းကုန်လို့ ရုတ်တရက် ပျက်ခဲ့တဲ့ အတွေ့အကြုံ။

### 32.6 Secret နဲ့ certificate အမှားများ

Secret ဆိုတာ password, API key, token နဲ့ certificate ရဲ့ private key လို လျှို့ဝှက်ထားရမယ့် credential တွေပါ။ Certificate ကိုယ်တိုင်ကတော့ လျှို့ဝှက်ချက် မဟုတ်ဘဲ သက်တမ်း ပါတဲ့ မှတ်ပုံတင်ကတ်လို identity စာရွက်ပါ။ ဒါပေမဲ့ သက်တမ်းကုန်ရင် ပျက်တဲ့ ပုံစံ တူလို့ ဒီမှာ အတူ ပြောပါမယ်။ အမှားပုံစံတွေက ဒီလိုပါ။

| ပုံစံ | ဥပမာ | Layer |
| --- | --- | --- |
| ပေါက်ကြား | Commit, log, error message ထဲ ပါသွား | Commit မတိုင်ခင် secret scan (အခန်း ၂၇)၊ log ထဲ မရောက်ခင် redaction။ တကယ့် key ပေါက်သွားပြီဆိုရင် credential ပိုင်ရှင် ဒါမှမဟုတ် security တာဝန်ရှိသူကို ချက်ချင်း ပြောပါ |
| သက်တမ်းကုန် | Certificate, token expire | Expiry monitoring (ဥပမာ ရက် ၃၀၊ ၇၊ ၁ မှာ ကြိုသတိပေး။ ဘယ်လောက် ကြိုရမလဲက သက်တမ်း၊ renew နည်း၊ team တုံ့ပြန်ချိန်ပေါ် မူတည်တယ်) |
| Rotation က ပျက်စေ | Key အသစ်ပြောင်းပြီး service တစ်ခုက အဟောင်းကို ဆက်သုံး | စီစဉ်ထားတဲ့ rotation ဆိုရင် provider ခွင့်ပြုပြီး ဘေးကင်းသလောက် key နှစ်ခုလုံး လက်ခံတဲ့ ကာလ ထားလို့ရတယ် (အခန်း ၃၁)။ Key ပေါက်တယ် သံသယရှိရင်တော့ credential ပိုင်ရှင်က ဆုံးဖြတ်ရမယ် |
| Environment မှား | ဆိုင်ရဲ့ checkout မှာ payment provider ရဲ့ test mode key ကို production မှာ သုံးမိတော့ app က order ကို လက်ခံပေမဲ့ ငွေ တကယ် မဝင်ဘူး | Startup မှာ app က ဘယ် account, ဘယ် mode ကို မျှော်လင့်လဲ စစ်ပါ။ Stripe လို provider မှာ key prefix (`sk_live_`, `sk_test_`) က signal တစ်ခုပါ၊ ဒါပေမဲ့ account မှားတာ၊ scope မှားတာကိုတော့ မဖမ်းနိုင်ဘူး |
| Scope ကျယ်လွန်း | ပစ္စည်းအရေအတွက် ကြည့်ရုံပဲ လိုတဲ့ stock စာရင်း screen ကို admin key ပေး | Least privilege |

သက်တမ်းကုန်တဲ့ certificate က အထူးစိတ်ဝင်စားစရာပါ။ ဘယ်သူမှ ဘာမှ မပြောင်းဘဲ ပျက်သွားတာမို့လို့ပါ။ ဆိုင် ဖွင့်လို့ရနေတယ်၊ ကောင်တာမှာ ဘာမှ မသိသာဘူး၊ နောက်မှ ပြန်ကြည့်တော့ CCTV က မနေ့ကတည်းက မသိမ်းတော့ဘူး ဆိုတာမျိုးပါ။ အခန်း ၂၇ က Equifax မှာ traffic စစ်တဲ့ စက်ရဲ့ certificate သက်တမ်းကုန်နေလို့ online dispute portal ရဲ့ encrypted traffic ကို မစစ်နိုင်ခဲ့ဘူး။ ဘယ်လောက် ကြာကြာ ကုန်နေခဲ့လဲ ဆိုတာကိုတော့ US GAO အစီရင်ခံစာ (၁၀ လလောက်) နဲ့ US အောက်လွှတ်တော် ကော်မတီ အစီရင်ခံစာ (၁၉ လ) မှာ မတူဘဲ ဖော်ပြထားတယ်။ နှစ်စောင်လုံးမှာ certificate လဲပြီးမှ စာဝှက်ထားတဲ့ traffic ကို ပြန်စစ်နိုင်ခဲ့တယ်လို့ ဖော်ပြထားတယ်။ GAO အရ သံသယဖြစ်စရာ လှုပ်ရှားမှုကို အဲ့ဒီနောက်မှ တွေ့ခဲ့တာပါ။ ဒါ outage မဟုတ်ဘဲ layer တစ်ခု အသံတိတ် ပျက်နေတာပါ။ Portal ကို နောက်မှ တမင် ပိတ်ခဲ့တာက containment အတွက်ပါ၊ certificate ကြောင့် ပျက်တာ မဟုတ်ပါဘူး။ စစ်တဲ့ အလွှာ ပျက်နေတာကို အချိန်မီ မသိခဲ့တော့ ပိုဆိုးတယ်။

ကာကွယ်ဖို့ certificate နဲ့ token တိုင်းကို ဘယ်မှာ သုံးလဲ၊ ဘယ်တော့ ကုန်လဲ၊ ဘယ်သူ ပိုင်လဲ ဆိုပြီး inventory လုပ်ထားပါ။ ACME သုံးလို့ရတဲ့ TLS certificate ဆိုရင် (Let's Encrypt လို) သက်တမ်းတိုးတာကို အလိုအလျောက် လုပ်ထားလို့ရတယ်။ Token နဲ့ စက်ပစ္စည်းထဲက certificate တွေမှာတော့ သက်တမ်းတိုးနည်းကို သီးသန့် ကြည့်ရမယ်။ လက်နဲ့ renew ရတာဆိုရင် ပိုင်ရှင်နဲ့ ရက်ကို inventory ထဲ ရေးထားပါ။ Alert နှစ်မျိုး ခွဲထားပါ။ Renew job ပျက်ရင် သိရအောင် ထားပါ။ Service က လက်ရှိ ဘယ် certificate သုံးနေပြီး ဘယ်တော့ ကုန်မလဲ ဆိုတာကိုလည်း သီးသန့် စောင့်ကြည့်ပါ (အထက် ဇယားက ရက် ၃၀၊ ၇၊ ၁ လိုမျိုး)။ Certificate အသစ် ထုတ်ပြီးသွားပေမဲ့ service က အဟောင်းကို ဆက်သုံးနေနိုင်လို့ပါ။ အခန်း ၂၈ မှာ backup job ကို မယုံဘဲ backup တကယ် ရှိမရှိကို သီးသန့် monitor လုပ်သလိုပါပဲ။

### 32.7 Code agent နဲ့ config/secret

Agent က `.env` ကို ဖတ်တတ်တယ်။ Agent ရဲ့ context ထဲ secret ရောက်သွားရင် log, transcript, ပြင်ပ service တွေဆီ ရောက်သွားနိုင်တယ်။ Secret က ဖိုင်ကနေတင် မဟုတ်ဘဲ agent ရဲ့ process environment ဒါမှမဟုတ် ချိတ်ထားတဲ့ service တွေကနေလည်း ရောက်နိုင်တယ်။ ဒါကြောင့် အဓိက အလွှာက agent ရဲ့ workspace နဲ့ process ကို test အတွက် လိုတဲ့ credential လောက်ပဲ ပေးထားတာပါ။ Production secret မထားပါနဲ့။ Tool က ထောက်ပံ့ရင် deny rule နဲ့ `.env*` ဖတ်တာကို ပိတ်တာက ထပ်ဆောင်း အလွှာပါ။ Deny rule က tool ထိန်းချုပ်တဲ့ လမ်းကိုပဲ ပိတ်တာပါ (အခန်း ၁၈.၄–၁၈.၅ က hook နဲ့ sandbox ကွာပုံ)။ Boundary တကယ် အလုပ်လုပ်လား ဆိုတာကို အတု secret တန်ဖိုးတွေနဲ့ စမ်းကြည့်ပါ၊ လိုရင် tool ဒါမှမဟုတ် security တာဝန်ရှိသူနဲ့ တိုင်ပင်ပါ။

Agent က test fail လို့ timeout ကို တိုးလိုက်တာ၊ limit ကို ဖြုတ်လိုက်တာမျိုး config ကို "ပြင်" တတ်တယ်။ ဥပမာ အင်တာနက် နှေးတဲ့အခါ order status စာမျက်နှာ test fail နေလို့ agent က စောင့်ချိန်ကို တိုးလိုက်တယ်၊ test pass သွားတယ်။ ဒါပေမဲ့ ဝယ်သူက error မမြင်ခင် ပိုကြာကြာ စောင့်ရတော့တာပဲ ရလိုက်တယ်။ Config ဖိုင် ပြောင်းလဲမှုကို code လိုပဲ review လုပ်ပြီး "ဝယ်သူအတွက် ဘာပိုကောင်းလာလဲ" လို့ မေးပါ။ "အလုပ်ဖြစ်အောင်" ဆိုပြီး URL နဲ့ key ကို code ထဲ hardcode လုပ်တတ်တာလည်း ရှိတယ်။ Key အတွက်က secret scan နဲ့ instruction နဲ့ ကာပါ။ URL သာမန်တစ်ခုက secret scan ကို ဖြတ်သွားမှာမို့ review မှာ "ဒီ URL က ဘယ် environment ကို ညွှန်လဲ" ဆိုတာ သီးသန့် မေးပါ။ Agent ကို production context ဒါမှမဟုတ် credential ရှိနေတဲ့ shell ထဲမှာ မ run ပါနဲ့။

ပြောင်းပြန်အနေနဲ့ agent ကို config schema ရေးခိုင်းတာက တကယ် အသုံးဝင်တယ်။ "ဒီ config ဖိုင်အတွက် range နဲ့ cross-field စစ်တဲ့ schema နဲ့ validation ရေးပြီး CI မှာ စစ်အောင် လုပ်ပါ" လို့ ခိုင်းလို့ရတယ်။ Schema pass ဖြစ်ပေမဲ့ behavior ကို မလိုချင်တဲ့ဘက် ပြောင်းစေနိုင်လို့ setting အရေးကြီးတွေအတွက် behavior test ကိုလည်း သီးသန့် ထားပါ။

### 32.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Config ဘယ်မှာ | Config service + Git (secret မဟုတ်တာ) + schema + canary | Git (secret မဟုတ်တာ) + schema | Git (secret မဟုတ်တာ) + typed config class |
| Validation | Schema + semantic + fail-safe load | Schema | Startup မှာ validate၊ မှားရင် မစ |
| Progressive config | Region/host အလိုက် canary | User အုပ်စု ဒါမှမဟုတ် instance တစ်ခုချင်း ခွဲဖွင့်လို့ရတဲ့ flag (global flag တစ်ခုက နေရာတိုင်း တစ်ပြိုင်နက် ပြောင်းတာပဲ) | Test instance ဒါမှမဟုတ် platform ရဲ့ rollout။ အုပ်စု သေးသေးကို ကြည့်ပြီးမှ ချဲ့ (အခန်း ၂၉) |
| Environment | Account/project ခွဲ၊ permission ခွဲ၊ prod အနီရောင် | Project ခွဲ၊ access ခွဲ | Project ခွဲ၊ laptop မှာ prod key မထား |
| Secret | Vault, rotation တာဝန်ရှိသူ, inventory | Managed secret store + rotation တာဝန်ရှိသူ | Platform secret store၊ agent ကို ပိတ် |
| Cert | Auto-renew + လက်ရှိသုံးနေတဲ့ cert ရဲ့ expiry alert | Auto-renew + renew ပျက်ရင် ဘယ်သူ ကိုင်လဲ | Platform က ကိုင်တဲ့ cert + ကိုယ်တိုင် ကိုင်ရမယ့် cert စာရင်း |

ဘယ်အရွယ်မှာ ဖြစ်ဖြစ် တူတဲ့ မေးခွန်းက လက်ရှိ ဘယ် credential, ဘယ် certificate ကို တကယ် သုံးနေလဲ၊ renew ပျက်ရင် ဘယ်သူ ကိုင်မလဲ ဆိုတာပါ။

## မှတ်ထားရန်

- Google ရဲ့ postmortem နမူနာမှာ outage တွေရဲ့ ၃၁% လောက်က config push ကနေ စတယ်၊ binary push နဲ့ သိပ်မကွာဘူး။ ဒါပေမဲ့ ကာကွယ်တဲ့ အလွှာ နည်းနေတတ်တယ်။ Config ကို code လို ဆက်ဆံပါ။
- သတ်မှတ်ထားတဲ့ ပုံစံ ဒါမှမဟုတ် စည်းကမ်းနဲ့ မကိုက်တဲ့ တန်ဖိုးတွေကို checker က ဖမ်းပေးနိုင်တယ်။ စည်းကမ်းနဲ့ ကိုက်ပေမဲ့ လိုချင်တဲ့ ရလဒ် မထွက်တာမျိုးကို လက်တွေ့ စမ်းပြီး ကြည့်ရတယ်။
- ကိုယ်ထုတ်တဲ့ config ကိုလည်း user input လို စစ်ပါ (Cloudflare 2025)။ Run နေတဲ့ service မှာ config အသစ် မှားရင် crash မလုပ်ဘဲ ငြင်းပါ။
- စစ်တဲ့ tool ကိုယ်တိုင်ကိုလည်း စစ်ပါ (Facebook 2021)။ Recovery tool တွေကို ပျက်နေတဲ့ system ပေါ် မမှီခိုစေနဲ့။
- Production နဲ့ staging မရောအောင် မြင်သာအောင်လုပ်၊ credential ခွဲ၊ context ကို တမင်မှ ပြောင်းရအောင် ထားပါ။
- Secret တွေ ပေါက်တာ၊ ကုန်တာ၊ rotate ပျက်တာ၊ environment မှားတာ၊ scope ကျယ်တာကို သတိထားပါ။ Cert ကုန်ရက်ကို alert ထားပါ။
- Agent ရဲ့ workspace ထဲ production secret မထားပါနဲ့။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Production ကို ပြောင်းနိုင်တဲ့ config တွေ (env var, dashboard setting, config file, flag) ကို စာရင်းလုပ်ပါ။ ဒါက ဖတ်ရုံပဲ၊ ဘာမှ မပြောင်းပါနဲ့။ တစ်ခုချင်းမှာ 32.1 ဇယားထဲက ဘယ်အလွှာတွေ ရှိလဲ။
2. ကိုယ့်စက်ပေါ်က စမ်းသုံးတဲ့ app နဲ့ အတု data ကို သုံးပါ။ အပေါင်းကိန်းပဲ ဖြစ်ရမယ့် setting တစ်ခု (ဥပမာ `max_items_per_order`) ကို `-1` ထားပြီး app ကို စကြည့်ပါ။ App က စတင်ချိန်မှာ ရှင်းရှင်းလင်းလင်း ငြင်းသင့်တယ်။ Live reload ရှိရင် run နေတုန်း အဲ့ဒီ တန်ဖိုး ထည့်ကြည့်ပါ။ ငြင်းပြီး မှန်တဲ့ တန်ဖိုးဟောင်းကို ဆက်သုံးသင့်တယ်။ Crash ဖြစ်လား၊ ငြင်းလား၊ ဒါမှမဟုတ် ဘာမှမပြောဘဲ လက်ခံလိုက်လား။
3. ကိုယ့် service တွေ လက်ရှိ သုံးနေတဲ့ certificate နဲ့ token တွေ ဘယ်တော့ ကုန်မလဲ၊ ဘယ်သူ ပိုင်လဲ ရှာကြည့်ပါ။ တစ်ခုခုရဲ့ ပိုင်ရှင်ကို ရှာမတွေ့ရင် inventory လုပ်ပါ။

## Sources

- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Yin, Z. et al. (2011). [An Empirical Study on Configuration Errors in Commercial and Open Source Systems](https://doi.org/10.1145/2043556.2043572). *SOSP 2011*.
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/). Cloudflare Blog.
- Janardhan, S. (2021). [More details about the October 4 outage](https://engineering.fb.com/2021/10/05/networking-traffic/outage-details/). Engineering at Meta.
- US GAO (2018). [GAO-18-559](https://www.gao.gov/assets/700/694347.pdf) (ကြည့် — အခန်း ၂၇)။
- US House Committee on Oversight and Government Reform, Majority Staff (2018). [The Equifax Data Breach](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf).
- Cloudflare (2021). [Understanding How Facebook Disappeared from the Internet](https://blog.cloudflare.com/october-2021-facebook-outage/). Cloudflare Blog.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/). Cloudflare Blog.
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/).
- Kubernetes. [kubectl config use-context](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_config/kubectl_config_use-context/).
- Stripe. [API keys](https://docs.stripe.com/keys).
- Let's Encrypt (2023). [Improving Resiliency and Reliability for Let's Encrypt with ARI](https://letsencrypt.org/2023/03/23/improving-resliiency-and-reliability-with-ari).
