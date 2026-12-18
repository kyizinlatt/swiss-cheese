# အခန်း ၂၉ — Deploy pipeline: staging, canary, blue-green, progressive rollout

![Chapter 29 illustration](../assets/chapter-29-progressive-rollout.png)

> ဟင်းအိုး အကြီးကြီး ချက်ပြီးရင် ဧည့်သည် တစ်ရာကို မကျွေးခင် ဇွန်းတစ်ဇွန်း မြည်းကြည့်တယ်။
>
> ကိုယ့်လျှာ တစ်ခုတည်းနဲ့ မြည်းရင် ကိုယ့်အရသာနဲ့ပဲ ဆုံးဖြတ်မိတယ်။ ဧည့်သည်တွေအတွက် ငံလွန်းလား မသေချာဘူး။
>
> ပိုကောင်းတဲ့နည်းက ပထမ စားပွဲတစ်ဝိုင်းကို အရင်ကျွေးပြီး "ဟင်းချို ငံလား" လို့ မေးတာပါ။ ငံတယ်ဆိုရင် နောက်စားပွဲတွေကို ခဏစောင့်ခိုင်းပြီး ဟင်းအိုးကို ပြင်တယ်။ အဆင်ပြေမှ နောက်စားပွဲတွေ၊ ပြီးမှ အကုန်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Staging မှာ အဆင်ပြေပေမဲ့ production မှာမှ ပေါ်လာတဲ့ ပြဿနာ၊ ဒါမှမဟုတ် user အကုန်ကို တစ်ခါတည်း ဖြန့်လိုက်လို့ အကုန်လုံး ထိခိုက်ခဲ့တာ။ အဆင့်လိုက် ဖြန့်ခဲ့ရင် ဘယ်လောက် သက်သာမလဲ။

## ဒီအခန်းပြီးရင်

- ပြောင်းလဲမှုက ဘာကြောင့် outage ရဲ့ အဓိကအစ ဖြစ်လဲ သိမယ်။
- Staging, canary, blue-green, progressive rollout တစ်ခုချင်းက ဘယ်အပေါက်ကို ပိတ်လဲ နားလည်မယ်။
- Canary ကို ဘယ်လို အဓိပ္ပာယ်ရှိအောင် စစ်ရမလဲ သိမယ်။
- One-man team အတွက် အလွယ်ဆုံး progressive rollout ကို ရွေးတတ်မယ်။

### 29.1 ပြောင်းလဲမှုက incident ရဲ့ အဓိကအစ

Google ရဲ့ *Site Reliability Engineering* စာအုပ်က SRE အဖွဲ့ တွေ့ရှိချက်အရ outage တွေရဲ့ ၇၀% လောက်က live system ကို ပြောင်းလဲမှုကြောင့်လို့ ဆိုတယ်။ SRE Workbook က Google ရဲ့ 2010–2017 postmortem နမူနာ ထောင်ချီကို ခွဲခြမ်းစိတ်ဖြာထားတယ်။ အဲဒီ နမူနာထဲမှာ outage အစပျိုးချက် (trigger) တွေက ဒီလိုပါ။

| အစပျိုးချက် | % |
| --- | --- |
| Binary push (code deploy) | ၃၇% |
| Configuration push | ၃၁% |
| User behavior ပြောင်းတာ | ၉% |
| Processing pipeline | ၆% |
| တခြား လေးမျိုး (service provider change, performance decay, capacity management, hardware) | ပေါင်း ၁၇% |

ဇယားထဲက trigger နှစ်မျိုး (code push နဲ့ config push) ပေါင်းရင် ၆၈% ရှိတယ်။ SRE Introduction ရဲ့ ၇၀% နဲ့ တိုင်းပုံ မတူလို့ တိုက်ရိုက် မယှဉ်ပါနဲ့၊ ဒါပေမဲ့ ဦးတည်ချက် တူတယ်။ Deploy ကို ဘယ်လို လုပ်လဲ ဆိုတာ ဂရုစိုက်ရမယ့် အရေးကြီးတဲ့ နေရာတစ်ခုပါ။

SRE စာအုပ်က ပြောင်းလဲမှု စီမံခန့်ခွဲဖို့ automation သုံးခု အကြံပြုတယ်။ တစ်ဖြည်းဖြည်း ဖြန့်တာ (progressive rollout)၊ ပြဿနာကို မြန်မြန်နဲ့ တိကျစွာ ရှာတာ (observability၊ အခန်း ၃၄)၊ လုံခြုံစွာ ပြန်ရုပ်တာ (rollback၊ အခန်း ၃၁)။ ဒီအခန်းက ပထမအချက်ပါ။

### 29.2 Pipeline ရဲ့ အလွှာများ

ဒါက ဥပမာ pipeline တစ်ခုပါ (blue-green ဆိုရင် 29.5 လို တစ်ခါတည်း လွှဲတာလည်း ဖြစ်နိုင်တယ်)။ အဆင့်တိုင်း မတိုးခင် စစ်တယ်၊ အလိုအလျောက် ဆက်မသွားဘူး။

```mermaid
flowchart LR
    A[Merge] --> B[Artifact တစ်ခုပဲ build]
    B --> C[Staging]
    C --> D["Canary ~1–5%"]
    D --> G1{စစ်}
    G1 -- အောင် --> E["Progressive 10% → 50%"]
    E --> G2{စစ်}
    G2 -- အောင် --> F[100%]
    F --> V["ရည်ရွယ်တဲ့ စက်တိုင်း ဗားရှင်းအသစ် run နေလား စစ်"]
    G1 -. မရှင်း .-> H[ဒီအဆင့်မှာ ရပ်စောင့်]
    G2 -. မရှင်း .-> H
    G1 -. ပြဿနာ .-> R[Rollback]
    G2 -. ပြဿနာ .-> R
```

| အလွှာ | ဘာဖမ်းလဲ | ဘာမဖမ်းလဲ |
| --- | --- | --- |
| Build once | "Staging မှာ စမ်းခဲ့တဲ့ binary/image နဲ့ production ကို တင်တာ မတူ" ဆိုတဲ့ ပြဿနာ | Environment config နဲ့ runtime dependency ကွာတာ |
| Staging | Deploy ကိုယ်တိုင် အလုပ်ဖြစ်လား၊ config, migration, ပြင်ပ service ချိတ်ဆက်မှု | တကယ့် traffic၊ data အရွယ်၊ user အပြုအမူ |
| Canary | တကယ့် traffic မှာမှ ပေါ်တဲ့ ပြဿနာ၊ တိုက်ရိုက် ထိတဲ့ user ကို နည်းအောင် ထိန်း | Canary ဆီ မရောက်တဲ့ user အမျိုးအစား၊ အချိန်ကြာမှ ပေါ်တဲ့ ပြဿနာ၊ မျှသုံးတဲ့ database ကို နှေးစေတာလို အုပ်စုနှစ်ခုလုံး ထိတာ |
| Progressive | Load များမှ ပေါ်တဲ့ ပြဿနာ၊ blast radius ကို အဆင့်လိုက် ထိန်း | မျှသုံးတဲ့ dependency ကနေ ပျံ့တာ၊ အချိန်ကြာမှ ပေါ်တာ |

Traffic ၅% ပေးတာက တိုက်ရိုက် ထိတာကိုပဲ ကန့်သတ်တယ်။ Canary က မျှသုံးတဲ့ database ကို နှေးစေရင်၊ ဗားရှင်းဟောင်း မဖတ်နိုင်တဲ့ data ရေးရင် အုပ်စုနှစ်ခုလုံး ထိနိုင်တယ်။ အဲဒီအခါ canary နဲ့ control နှိုင်းယှဉ်တာ ညီနေပေမဲ့ service တစ်ခုလုံး ကျနေနိုင်လို့ service တစ်ခုလုံးရဲ့ health ကိုလည်း ကြည့်ပါ။

Build once, deploy many ဆိုတာ artifact (container image, binary) ကို တစ်ခါပဲ build ပြီး staging, canary, production အကုန်မှာ တူညီတဲ့ artifact ကို သုံးတာပါ။ Environment တစ်ခုချင်းအတွက် ပြန် build ရင် staging မှာ စမ်းခဲ့တာနဲ့ production ရောက်တာ မတူနိုင်တော့ဘူး။ Google Cloud Deploy လို tool တွေက release တစ်ခုကို environment တစ်ခုကနေ နောက်တစ်ခုဆီ promote လုပ်တဲ့ ပုံစံနဲ့ ဒါကို လုပ်တယ်။ ဒါက ဘယ် binary/image ကို စမ်းပြီး ဘယ်ဟာကို တင်လဲ ထိန်းပေးတာပါ၊ environment config နဲ့ dependency တွေကတော့ ကွာနိုင်သေးတယ်။

### 29.3 Staging ရဲ့ ကန့်သတ်ချက်

Staging က အသုံးဝင်တယ်၊ ဒါပေမဲ့ production မဟုတ်ဘူး။ Data အရွယ်အစား မတူဘူး (row ၁,၀၀၀ နဲ့ သန်း ၁၀၀၊ အခန်း ၂၈ lock)။ Traffic ပုံစံ မတူဘူး (တစ်ယောက်တည်း click တာနဲ့ တစ်စက္ကန့် ထောင်ချီ)။ Feature flag, secret, limit လို config တွေ မတူဘူး (အခန်း ၃၂)။ ပြင်ပ service ကလည်း sandbox API နဲ့ တကယ့် API ကွာတယ်။

Staging မှာ အောင်ရင် "deploy လုပ်လို့ရပြီ" လို့ မဟုတ်ဘဲ "canary စလို့ရပြီ" လို့ နားလည်ပါ။

### 29.4 Canary

Google SRE Workbook က canary ကို service တစ်ခုမှာ ပြောင်းလဲမှုကို တစ်စိတ်တစ်ပိုင်း၊ အချိန်ကန့်သတ်ပြီး deploy လုပ်ကာ အကဲဖြတ်တာလို့ အဓိပ္ပာယ်ဖွင့်တယ်။ ပြောင်းလဲမှု ရတဲ့အပိုင်းက canary၊ ကျန်တာက control ပါ။

Canary ကို အဓိပ္ပာယ်ရှိအောင် လုပ်ဖို့ အချက်ငါးချက် ရှိတယ်။

ပထမ၊ canary နဲ့ control ကို သီးခြား နှိုင်းယှဉ်ပါ။ စုစုပေါင်း (aggregate) monitoring က canary ရဲ့ error ကို ဖုံးထားနိုင်တယ်။ Workbook ရဲ့ ဥပမာအရ traffic ၅% ရတဲ့ canary မှာ request ၂၀% fail ဖြစ်နေရင် (control မှာ error မရှိဘူး ဆိုရင်) စုစုပေါင်း error rate မှာ ၁% လောက်ပဲ တိုးတယ်။ Dashboard ရဲ့ threshold ပေါ် မူတည်ပြီး စုစုပေါင်းမှာ ဒီ spike ကို မြင်ဖို့ ခက်နိုင်တယ်။

ဒုတိယ၊ metric ကို သေချာရွေးပါ။ ကိုယ့် service မှာ user ထိခိုက်တာကို ပြနိုင်တဲ့ metric နည်းနည်း ရွေးပါ။ HTTP status code, latency လို SLI (အခန်း ၃၄) တွေက စမှတ်ကောင်းပါ။ Workbook ရဲ့ ဥပမာ service မှာ system တစ်ခုလုံးရဲ့ CPU က ဆူညံပြီး canary ကို flaky ဖြစ်စေတယ်။ Metric အရေအတွက်ကိုလည်း နည်းနည်းပဲ ထားပါ (Workbook က ဒါဇင်တစ်ခုထက် မပိုဖို့ အကြံပြုတယ်)။ 404 လို 400-level code တွေက user အပြုအမူကြောင့် ဖြစ်နိုင်သလို တကယ့် regression လည်း ဖြစ်နိုင်တယ်။ ဆူညံလို့ ဖယ်မယ်ဆိုရင် URL တွေ အလုပ်လုပ်နေလား ပြင်ပကနေ သီးသန့် စစ်တာ (black-box monitoring) နဲ့ တွဲထားပါ။

တတိယ၊ အချိန်ကို ချိန်ပါ။ Release ကြိမ်နှုန်းနဲ့ ကိုက်ရမယ်၊ canary တစ်ခုပြီးမှ တစ်ခု run ရင် နေ့စဉ် release လုပ်တဲ့ service မှာ တစ်ပတ် canary ထားလို့ မဖြစ်ဘူး။ ကိုယ်စားပြုနိုင်လောက်အောင် ကြာရမယ်။ အချိန်ထက် သက်ဆိုင်တဲ့ request ဘယ်နှခု ဖြတ်သွားပြီလဲ ကြည့်ပါ။ Traffic နည်းလို့ မရောက်သေးရင် မတိုးဘဲ ဆက်စောင့်ပါ။ Performance ပြဿနာက load များမှ ပေါ်တတ်လို့ load အမြင့်ဆုံး အချိန်ပါရင် ပိုကောင်းတယ်။

စတုတ္ထ၊ အဆင့်လိုက် သွားပါ။ အသေးကနေစပြီး crash, request fail လို ရှင်းလင်းဆုံး signal ကို ကြည့်ပါ။ အောင်မှ ပိုကြီးတဲ့ အုပ်စုကို ဖြန့်ပါ။ တစ်ချိန်မှာ canary တစ်ခုပဲ run ပါ၊ နှစ်ခု ထပ်နေရင် ဘယ်ပြောင်းလဲမှုကြောင့် signal ပေါ်လဲ ခွဲရ ခက်တယ်။

ပဉ္စမ၊ before/after နှိုင်းယှဉ်တာကို ရှောင်ပါ။ Deploy မတိုင်ခင် တစ်နာရီနဲ့ ပြီးနောက် တစ်နာရီကို နှိုင်းယှဉ်ရင် နေ့ရဲ့ အချိန်၊ ရက်သတ္တပတ်ရဲ့ နေ့ ကြောင့် ဆူညံတယ်။ တစ်ချိန်တည်းမှာ canary နဲ့ control ကို နှိုင်းယှဉ်တာက ပိုယုံရတယ်။

### 29.5 Blue-green

Martin Fowler (2010) ဖော်ပြတဲ့ blue-green မှာ production environment နှစ်ခု (blue, green) ထားတယ်။ တစ်ခုက live ဖြစ်နေတယ်။ ဗားရှင်းအသစ်ကို ကျန်တစ်ခုမှာ တင်ပြီး စမ်းတယ်။ Router ကို ပြောင်းပြီး traffic လွှဲတယ်။

| အားသာချက် | အားနည်းချက် |
| --- | --- |
| Traffic ကို router နဲ့ မြန်မြန် ပြန်လွှဲလို့ရ (ဗားရှင်းအသစ် ရေးပြီးသား data ကတော့ ပြန်မလာ၊ 31.4) | Environment နှစ်စုံ ထားရလို့ resource ပိုလိုနိုင် |
| တကယ့် production infrastructure မှာ စမ်းပြီးမှ လွှဲ | Traffic အကုန်လွှဲတဲ့ ပုံစံမှာ 0% ကနေ 100% တစ်ခါတည်း၊ canary လို အဆင့်လိုက် မဟုတ် |
| Traffic အကုန်လွှဲတဲ့ ပုံစံမှာ ဗားရှင်းနှစ်ခု traffic ရောမနေ | Database ကို မျှသုံးထားရင် schema က နှစ်ခုလုံးကို ထောက်ပံ့ရ |

Fowler ကိုယ်တိုင် database ကို စိန်ခေါ်မှုအဖြစ် ထောက်ပြတယ်။ Database refactoring ကို အရင်တင်ပြီး ဗားရှင်းနှစ်ခုလုံး ထောက်ပံ့အောင်လုပ်၊ ပြီးမှ app ကို တင်ရတယ်။ အခန်း ၂၈ က expand-contract နဲ့ အတူတူပါပဲ။ ဗားရှင်းအသစ် live ဖြစ်နေတုန်း ဖြစ်ခဲ့တဲ့ transaction တွေကို rollback လုပ်ရင် ဘယ်လို ကိုင်တွယ်မလဲ ဆိုတာလည်း စဉ်းစားရတယ်။ ဒါကြောင့် rollback မှာ မေးခွန်း နှစ်ခု သီးသန့် ရှိတယ်။ Traffic ကို environment ဟောင်းဆီ ပြန်လွှဲလို့ ရလား။ Environment ဟောင်းက အခု database ထဲ ရောက်နေပြီ၊ ပြင်ပကို ပို့ပြီးသား state ကို ကိုင်တွယ်နိုင်လား (31.4)။

Blue-green နဲ့ canary ကို ပေါင်းသုံးလို့လည်း ရတယ်။ Green ကို traffic ၅% ပဲ အရင်ပို့တာမျိုးပါ။

### 29.6 Progressive rollout: code မဟုတ်တာတွေပါ

Progressive rollout ကို code deploy မှာတင် မဟုတ်ဘဲ ခွဲဖြန့်လို့ရတဲ့ production ပြောင်းလဲမှု အားလုံးမှာ default အဖြစ် သုံးသင့်တယ်။ Config ပြောင်းလဲမှု (အခန်း ၃၂၊ 29.1 က Google postmortem နမူနာမှာ trigger ၃၁%)၊ feature flag ဖွင့်တာ (အခန်း ၃၀၊ 1% ကနေ 10%၊ 100%)၊ antivirus signature, ML model, rule file လို data နဲ့ content update၊ region တစ်ခုချင်း ပြောင်းတဲ့ infrastructure ပြောင်းလဲမှု အကုန်ပါ။

2024 ဇူလိုင် ၁၉ ရက် (UTC) CrowdStrike incident (အခန်း ၂, ၄၀) က ဒါကို ပြတယ်။ Falcon sensor အတွက် Rapid Response Content လို့ခေါ်တဲ့ config update တစ်ခုကြောင့် အဲဒီအချိန် online ဖြစ်ပြီး update ရခဲ့တဲ့ Windows စက်တွေ ပျက်ကျတယ်။ Update က code မဟုတ်ဘဲ content ဖြစ်ပေမဲ့ ရှိပြီးသား sensor က အဲဒါကို ဖတ်ပုံကြောင့် ပျက်တာပါ။ Microsoft က ထိခိုက်တဲ့ စက် ၈.၅ သန်းလောက် ရှိမယ်လို့ ခန့်မှန်းတယ်။ CrowdStrike ရဲ့ Preliminary Post Incident Review မှာ နောက်ပိုင်း ဒီ content တွေကို canary deployment နဲ့ အဆင့်လိုက် ဖြန့်မယ်လို့ ကတိပြုခဲ့တယ်။

"ဒါ code မဟုတ်ဘူး၊ data ပဲ" ဆိုတာ progressive rollout ကို ကျော်ဖို့ အကြောင်းပြချက် မဖြစ်သင့်ဘူး။ Production ရဲ့ အပြုအမူကို ပြောင်းနိုင်ရင် progressive rollout လိုတယ်။ Incident အတွင်း ပြန်ရုပ်တာ၊ kill switch ပိတ်တာ (အခန်း ၃၀) လို recovery လုပ်ဆောင်ချက်တွေကတော့ အစီအစဉ်ဆွဲထားတဲ့ rollout နဲ့ မတူဘဲ မြန်တဲ့ လမ်း (31.3) ရှိနိုင်တယ်။ ခွဲဖြန့်လို့ မရတဲ့ မျှသုံး ပြောင်းလဲမှုဆိုရင် အခန်း ၂၈ လို ကိုက်ညီတဲ့ အဆင့်လေးတွေ ခွဲပြီး design လုပ်ပါ။

### 29.7 အလိုအလျောက် ရပ်ခြင်း

Canary ကို လူက dashboard ကြည့်ပြီး ဆုံးဖြတ်ရင် ပြဿနာတွေ ရှိတယ်။ ည ၂ နာရီ deploy မှာ လူ မကြည့်နိုင်ဘူး။ "နည်းနည်း မြင့်နေတာ ပုံမှန်ပါပဲ" ဆိုပြီး စိုးရိမ်စရာ signal ကို ပယ်ချမိတတ်တယ်။ ထပ်ခါထပ်ခါ လုပ်ရတော့ (ဥပမာ deploy ဆယ်ခုမြောက်လောက်ကျရင်) dashboard ကို တကယ် မကြည့်တော့ဘူး (fatigue)။

ပိုကောင်းတာက canary analysis ကို အလိုအလျောက် လုပ်တာပါ။ Evidence မရှိရင်၊ မရှင်းရင် rollout ကို ဆက်မတိုးဘဲ ရပ်စောင့်တာ (hold) က default ပါ။ Error rate ဒါမှမဟုတ် latency က control ထက် threshold ကျော်ပြီး ပြဿနာ ရှင်းရင် rollout ကို အလိုအလျောက် ရပ်ပါစေ။ ပြန်ရုပ်တာ (rollback) ကိုပါ အလိုအလျောက် လုပ်မယ်ဆိုရင် အဲဒီ recovery က ဘေးကင်းပြီး စမ်းထားပြီးသား ဖြစ်မှ လုပ်ပါ (rollback ကို ပျက်စေတတ်တဲ့ အရာတွေ၊ 31.4)။ ကျန်တဲ့ကိစ္စတွေမှာ evidence ကို တာဝန်ရှိသူဆီ ပို့ပြီး ဆုံးဖြတ်ခိုင်းပါ။ Workbook ရဲ့ ဥပမာမှာလည်း ရပ်ပြီး rollback လုပ်တာ၊ ဒါမှမဟုတ် လူကို ခေါ်ပြီး ပြဿနာရှာတာ နှစ်မျိုး ရှိတယ်။

SRE စာအုပ်ကလည်း ထပ်ခါထပ်ခါ လုပ်ရတဲ့ အလုပ်မှာ လူကို loop ထဲက ဖယ်လိုက်တာက ပင်ပန်းမှုနဲ့ အာရုံမစိုက်မှုကို ရှောင်နိုင်တယ်လို့ ဆိုတယ်။ Progressive rollout၊ ပြဿနာ မြန်မြန် ရှာတာ၊ ဘေးကင်းစွာ ပြန်ရုပ်တာ သုံးခုကို အတူ automate လုပ်ရင် release မြန်နှုန်းနဲ့ safety နှစ်ခုလုံး တိုးတယ်လို့လည်း ဆိုတယ်။

### 29.8 Code agent နဲ့ deploy

Agent ကို production deploy ခွင့် မပေးပါနဲ့၊ ပေးရင်တောင် pipeline ကနေပဲ ပေးပါ။ Agent က PR ပြင်ဆင်တယ်၊ protected merge (required check နဲ့ လူ approval၊ အခန်း ၂၅) ကနေ ဝင်တယ်၊ ပြီးမှ pipeline က canary နဲ့ progressive ကို ကိုင်တွယ်ပြီး deploy လုပ်ပါစေ။ Production ကို ရေးခွင့်ရှိတာ pipeline ရဲ့ identity ပဲ ဖြစ်ပါစေ။ Agent က production context မှာ `kubectl apply` ကို တိုက်ရိုက် run တာဟာ pipeline ရဲ့ အလွှာအားလုံးကို ကျော်တာပါ။

Agent ကို deploy ရလဒ် စစ်ခိုင်းလို့တော့ ရတယ်။ "Canary run နေတုန်း၊ မတိုးခင် canary နဲ့ control ရဲ့ error rate ကို ဗားရှင်း label၊ အချိန်ကာလ တူတူ၊ request နဲ့ fail အရေအတွက်၊ ပြန်ဖွင့်ကြည့်လို့ရတဲ့ source၊ မရှိတဲ့ data တို့နဲ့ ပြပါ" (အခန်း ၂၀)။

Agent ကို pipeline ပြင်ခိုင်းရင် "မြန်အောင်" ဆိုပြီး canary step ကို ဖြုတ်တာ မဖြစ်ပါစေနဲ့။ `.github/workflows/deploy*` ကို CODEOWNERS (အခန်း ၂၂) မှာ owner သတ်မှတ်ပြီး code owner review ကို required လုပ်ပါ။ နာမည်ကွဲတဲ့ workflow၊ ခေါ်သုံးတဲ့ script၊ canary gate ကို သတ်မှတ်တဲ့ ဖိုင်တွေလည်း ပါအောင် ထည့်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Feature flag ကို % နဲ့ တဖြည်းဖြည်း ဖွင့်လိုက်လို့ ပြဿနာကို user နည်းနည်းပဲ ထိတုန်း မိခဲ့တာ၊ ဒါမှမဟုတ် config ကို တစ်ခါတည်း အကုန် ပြောင်းလိုက်လို့ အကုန် ထိခဲ့တာ။

### 29.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

အောက်က ဇယားက ဖြစ်နိုင်တဲ့ setup ဥပမာတွေပါ။

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Staging | Production နဲ့ ဆင်တူ၊ anonymized data | Staging environment | PR တိုင်းအတွက် preview deploy (စောစော စစ်ဖို့ပါ၊ production config၊ migration၊ deploy လမ်းကြောင်းကို မစမ်းနိုင်) |
| Canary | Automated canary analysis၊ region အလိုက် | Platform ရဲ့ traffic split | Platform ရဲ့ gradual rollout (ရှိရင်) ဒါမှမဟုတ် feature flag % (flag က feature ကို ဖွင့်တာ၊ code တင်တာ မဟုတ်) |
| ပြဿနာတက်ရင် ပြန်နည်း | Blue-green | Platform ပေးရင် blue-green | Platform ရဲ့ instant rollback (ဗားရှင်းဟောင်း ပြန်တင်) |
| Config နဲ့ data | Code နဲ့ အတူ progressive | Flag နဲ့ | Flag နဲ့ |
| ပြဿနာ သိပြီး ရပ်ပုံ | Automated analysis က ဆက်မတိုးအောင် ရပ် | Alert က သိစေ၊ အဆင့်တိုင်း လူ ဆုံးဖြတ်မှ တိုး | Alert က သိစေ၊ အဆင့်တိုင်း ကိုယ်တိုင် ဆုံးဖြတ်မှ တိုး၊ ဆုံးဖြတ်လောက်အောင် request မရောက်သေးရင် စောင့် |

One-man team အတွက် လွယ်တဲ့ progressive rollout တစ်ခုက flag system ရှိရင် feature flag ကို % နဲ့ ဖွင့်တာပါ (အခန်း ၃၀)။ Deploy infrastructure ရှုပ်ရှုပ်ထွေးထွေး မလိုဘဲ (ဥပမာ) "user ၅% ကိုပဲ ပြ" လို့ ရတယ်။ ဒါပေမဲ့ flag က code တင်တာကို မထိန်းဘဲ feature ဖွင့်တာကိုပဲ ထိန်းတယ်။ Binary အသစ်၊ startup မှာ run တာ၊ background job၊ database ပြောင်းလဲမှုက user အကုန်ဆီ ရောက်ပြီးသား ဖြစ်နိုင်တယ်။ ဒါကြောင့် မေးခွန်း နှစ်ခု မေးပါ။ "အသစ်တင်ထားတဲ့ code ကို ဘယ်စက်တွေ run နေပြီလဲ။" "Feature အသစ်ကို ဘယ်သူတွေ သုံးလို့ရပြီလဲ။" ပြီးတော့ deploy ကို ကိုယ်ကြည့်နိုင်တဲ့ အချိန်မှာပဲ လုပ်ပါ။ ည အိပ်ခါနီး၊ ခရီးမထွက်ခင် မလုပ်ပါနဲ့။

## မှတ်ထားရန်

- Google SRE အဖွဲ့ရဲ့ တွေ့ရှိချက်အရ outage ၇၀% လောက်က live system ပြောင်းလဲမှုကြောင့်ပါ။ Google postmortem နမူနာမှာ code နဲ့ config push က trigger ၆၈%။
- Build once, deploy many။ နေရာတိုင်းမှာ artifact တူတူကို သုံးပါ။
- Staging အောင်ရင် canary စလို့ရပြီလို့ပဲ ဆိုလိုတယ်။ Production မဟုတ်ဘူး။
- Canary ကို control နဲ့ သီးခြား နှိုင်းယှဉ်ပါ။ SLI metric သုံး၊ load ပါတဲ့ အချိန်ရွေး၊ အဆင့်လိုက် သွားပါ။ စုစုပေါင်း metric က canary error ကို ဖုံးတယ်။
- Blue-green က traffic ပြန်လွှဲတာ မြန်တယ်၊ ဒါပေမဲ့ database မျှသုံးရင် ဗားရှင်းနှစ်ခုလုံးကို ထောက်ပံ့ရမယ်၊ ရေးပြီးသား data က ပြန်မလာဘူး။
- Config, flag, data, content ဘာပဲဖြစ်ဖြစ် ခွဲဖြန့်လို့ရတဲ့ production ပြောင်းလဲမှုကို progressive လုပ်ပါ။
- Evidence မရှင်းရင် ရပ်စောင့်တာကို default ထားပါ။ ရှင်းတဲ့ ပြဿနာမှာ အလိုအလျောက် ရပ်ပါ၊ rollback ကို အလိုအလျောက် လုပ်မယ်ဆိုရင် စမ်းထားပြီးမှ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် deploy pipeline ကို 29.2 ဇယားနဲ့ ကြည့်ပါ။ ဘယ်အလွှာ မရှိလဲ။
2. နောက်ဆုံး config ပြောင်းလဲမှု သုံးခုက progressive ဖြစ်ခဲ့လား၊ တစ်ခါတည်း 100% လား။
3. Monitoring dashboard ကို ဖွင့်ပြီး ဒီ deploy ရဲ့ error rate ကို ဗားရှင်းဟောင်းရဲ့ error rate နဲ့ သီးခြား ကြည့်လို့ရလား စစ်ပါ။
4. မကြာသေးခင်က ပြောင်းလဲမှု တစ်ခု ရွေးပါ။ ပထမ အုပ်စု ဘယ်သူလဲ၊ ဗားရှင်းတစ်ခုချင်းရဲ့ request အရေအတွက် ဘယ်လောက်လဲ၊ ဘယ်ရလဒ်ဆိုရင် ရပ်စောင့်မလဲ၊ ဆက်မလဲ၊ ပြန်ရုပ်မလဲ ချရေးပါ။
## Sources

- Beyer, B., Jones, C., Petoff, J. & Murphy, N. R. (eds.) (2016). [Site Reliability Engineering, Introduction](https://sre.google/sre-book/introduction/). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Chapter 16: Canarying Releases](https://sre.google/workbook/canarying-releases/). O'Reilly.
- Fowler, M. (2010). [BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html). martinfowler.com.
- CrowdStrike (2024). [Falcon Content Update Preliminary Post Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/).
- Microsoft (2024). [Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/).
- Google Cloud. [Cloud Deploy overview](https://docs.cloud.google.com/deploy/docs/overview).
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
