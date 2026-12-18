# အခန်း ၄၀ — ကျော်ကြားတဲ့ incident case studies

![Chapter 40 illustration](../assets/chapter-40-incident-case-studies.png)

> ဒီအခန်းမှာ ကုမ္ပဏီ ငါးခုမှာ ဖြစ်ခဲ့တဲ့ incident ခြောက်ခုကို Swiss cheese နဲ့ ပြန်ကြည့်မယ်။ တချို့ကို ရှေ့အခန်းတွေမှာ တစ်စိတ်တစ်ပိုင်း တွေ့ခဲ့ပြီးပြီ။ ဒီမှာတော့ တစ်ခုလုံးကို ကြည့်ပြီး သူတို့ကြား တူညီတဲ့ ပုံစံတွေကို ရှာမယ်။
>
> ဇာတ်လမ်း တစ်ခုချင်းမှာ "ဘယ်သူ မှားလဲ" ဆိုတာ မမေးဘဲ (အခန်း ၃၇) ဘယ်အလွှာတွေ ရှိခဲ့လဲ၊ ဘယ်အပေါက်တွေ တစ်တန်းတည်း ကျခဲ့လဲ ဆိုတာကို မေးမယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ဒီ case ငါးခုထဲက တစ်ခုခု ဖြစ်တုန်းက (CrowdStrike, AWS S3 outage စတာ) ကိုယ့်အလုပ် ဒါမှမဟုတ် ကိုယ်သုံးနေတဲ့ service တွေ ဘယ်လို ထိခိုက်ခဲ့လဲ၊ အဲ့ဒီနေ့က ဘာတွေ လုပ်ခဲ့ရလဲ။

## ဒီအခန်းပြီးရင်

- Incident ခြောက်ခုရဲ့ အလွှာနဲ့ အပေါက်တွေကို ခွဲခြမ်းတတ်မယ်။
- Incident တွေကြား ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခုကို မှတ်မိမယ်။
- ကိုယ့် system မှာ အလားတူ အပေါက်တွေကို ရှာတတ်မယ်။

ဒီ case တွေကို ကုမ္ပဏီ ဒါမှမဟုတ် အစိုးရ ကိုယ်တိုင် ထုတ်ပြန်တဲ့ postmortem နဲ့ အစီရင်ခံစာတွေကနေ ယူထားတာပါ။ တချို့ဇယားမှာ ကာကွယ်မှု အလွှာတွေနဲ့အတူ အစပျိုးခဲ့တဲ့ ဖြစ်စဉ်၊ အခြေအနေ၊ ဆိုးကျိုးတွေကိုပါ တန်းစီပြထားတယ်။ အပြင်ကနေ မသိနိုင်တဲ့ အသေးစိတ်တွေ ရှိနိုင်သလို ထုတ်ပြန်သူရဲ့ ရှုထောင့်လည်း ပါနိုင်တယ်။

### 40.1 Knight Capital (2012): ဟောင်းနေတဲ့ code နဲ့ ပြန်သုံးလိုက်တဲ့ flag

2012 ဩဂုတ် ၁ ရက်မှာ Knight Capital မှာ စျေးကွက်ဖွင့်ပြီး မိနစ် ၄၅ လောက်အတွင်း မှားယွင်းတဲ့ order တွေ အများကြီး ထွက်သွားပြီး နောက်ဆုံး ဒေါ်လာ သန်း ၄၆၀ ကျော် ဆုံးရှုံးခဲ့တယ် (အခန်း ၁၅)။ US SEC ရဲ့ order အရ အလွှာတွေမှာ ဒီလို ဖြစ်ခဲ့တယ်။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Code hygiene | 2003 ကတည်းက မသုံးတော့တဲ့ "Power Peg" code ကို မဖြုတ်ခဲ့ |
| Regression test | 2005 မှာ ဆက်စပ် code ကို ရွှေ့ပြင်ပြီးနောက် Power Peg ကို ပြန်မစမ်းခဲ့၊ ပြန်အသက်ဝင်ရင် order ကို ရပ်ပေးမယ့် logic ပျက်နေ |
| Flag ဒီဇိုင်း | Code အသစ် (RLP) က ယခင် Power Peg ကို ဖွင့်ဖို့ သုံးခဲ့တဲ့ flag ကို ပြန်သုံး |
| Deploy | Technician က server ၈ လုံးထဲက တစ်လုံးကို code အသစ် မကူးခဲ့ |
| Deploy review | ဒုတိယ technician review မရှိ၊ ဒီလို review လုပ်ရမယ်လို့ ရေးထားတဲ့ procedure မရှိ |
| Alert | စျေးကွက် မဖွင့်ခင် "Power Peg disabled" ပါတဲ့ email ၉၇ စောင် ရောက်ခဲ့ပေမဲ့ ဒီ email အမျိုးအစားကို system alert အဖြစ် ဒီဇိုင်းမလုပ်ထားလို့ ပုံမှန် မစစ်ကြ |
| Incident response | Code အသစ် မှန်မှန်ကန်ကန် ရောက်ခဲ့တဲ့ server ၇ လုံးကနေ uninstall လုပ်လိုက်တော့ ပိုဆိုးသွား၊ အဲ့ဒီ server တွေမှာပါ Power Peg ပြန်အသက်ဝင် |

နောက်ဆုံးအချက်က အထူးသင်ခန်းစာပါ။ Rollback ကိုယ်တိုင်က ပြဿနာကို ချဲ့ခဲ့တယ်။ Code အသစ်ကို ဖြုတ်လိုက်ပေမဲ့ ဝင်လာတဲ့ order တွေမှာ RLP အတွက် flag က ဆက်ပါလာတော့ အဲဒီ flag က code ဟောင်းဖြစ်တဲ့ Power Peg ကို ပြန်အလုပ်လုပ်စေခဲ့တယ်။ Flag ရဲ့ အဓိပ္ပာယ်က ဗားရှင်း နှစ်ခုမှာ မတူလို့ rollback က N-1 compatible (အခန်း ၃၁) မဖြစ်ခဲ့ဘူး။

ဆက်စပ်အခန်းတွေက ၁၅ (flag ဖြုတ်)၊ ၂၃ (two-person)၊ ၂၉ (deploy ကို server အားလုံးမှာ စစ်)၊ ၃၀ (flag နာမည် ပြန်မသုံး)၊ ၃၁ (rollback compatible)၊ ၃၄ (alert fatigue) ပါ။

### 40.2 GitLab.com (2017): recovery နည်းလမ်း လေးမျိုး၊ အားကိုးရတာ တစ်မျိုးတည်း

2017 ဇန်နဝါရီ ၃၁ ရက်က GitLab ရဲ့ postmortem (အခန်း ၂၈) အရ ဒီလို ဖြစ်ခဲ့တယ်။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Load | Heavy load ကြောင့် secondary က replication နောက်ကျ၊ လိုအပ်တဲ့ WAL ဖိုင်တွေ primary မှာ မရှိတော့လို့ secondary ကို အစကနေ ပြန်တည်ဆောက်နေ |
| Environment ခွဲခြား | Engineer က secondary ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး primary မှာ run မိ |
| pg_dump backup | PostgreSQL 9.2 tool နဲ့ 9.6 DB ကို dump လုပ်လို့ တိတ်တဆိတ် fail၊ S3 bucket ဗလာ |
| Backup alert | DMARC မပြင်ထားလို့ error email ကို mail server က ငြင်း |
| Disk snapshot | DB server မှာ မဖွင့်ထား |
| Replication | Secondary ကို ဖျက်ပြီးသား၊ ပြီးတော့ recovery အတွက် ရည်ရွယ်တာ မဟုတ် |
| LVM snapshot | ပုံမှန် အလုပ်လုပ်နေတဲ့ တစ်ခုတည်းသော နည်းလမ်း၊ staging အတွက် ၆ နာရီလောက် အရင်က manual ယူထားတဲ့ snapshot ကို ပြန်သုံးရ |

GitLab က အဲဒီ ၆ နာရီလောက် ဟောင်းနေတဲ့ snapshot ကနေ ပြန်ယူနိုင်ခဲ့ပေမဲ့ ကြားထဲက data တွေ ပြန်မရခဲ့ဘူး။ Staging ရဲ့ disk နှေးလို့ data ကူးရတာတင် ၁၈ နာရီလောက် ကြာခဲ့တယ်။

ဒီ case ရဲ့ ထူးခြားချက်က GitLab က incident ကို Google Doc နဲ့ YouTube stream ကနေ live မျှဝေခဲ့ပြီး postmortem ကိုလည်း အသေးစိတ် ထုတ်ပြန်ခဲ့တာပါ။ ပွင့်လင်းမှု (အခန်း ၃၇) ရဲ့ ဥပမာပါ။ ဒီလောက် အသေးစိတ် သိရတာလည်း ဒါကြောင့်ပါ။

ဆက်စပ်အခန်းတွေက ၂၈ (restore စမ်း)၊ ၃၂ (environment နဲ့ hostname မရောအောင် ခွဲခြား)၊ ၃၄ (alert လမ်းကြောင်း)၊ ၃၅ (PITR) ပါ။ GitLab ရဲ့ postmortem က ဖျက်မိတာကို ပင်ပန်းမှုကြောင့်လို့ မဆိုထားပေမဲ့ အလားတူ ဖြစ်နိုင်ခြေအတွက် အခန်း ၄၈ ကိုလည်း ဆက်ဖတ်နိုင်ပါတယ်။

### 40.3 AWS S3 (2017): typo တစ်ခု၊ blast radius အကြီးကြီး

2017 ဖေဖော်ဝါရီ ၂၈ ရက်၊ US-EAST-1 region မှာ ဖြစ်ခဲ့တာပါ။ AWS ရဲ့ summary အရ ဒီလိုပါ။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Playbook | S3 billing system နှေးနေတာကို debug လုပ်ဖို့ ရှိပြီးသား playbook နဲ့ server အနည်းငယ် ဖယ် |
| Input | Command ရဲ့ input တစ်ခု မှားရိုက်မိလို့ ရည်ရွယ်ထားတာထက် server အများကြီး ဖယ်မိ |
| Tool safeguard | Tool က အဲ့ဒီလောက် capacity ကို တစ်ခါတည်း ဖယ်ခွင့်ပေး၊ minimum capacity စစ်ချက် မရှိ |
| Blast radius | ဖယ်ခံရတဲ့ server တွေက index subsystem (object တိုင်းရဲ့ metadata) နဲ့ placement subsystem ကို ထောက်ပံ့နေ |
| Recovery | Subsystem နှစ်ခုကို full restart လုပ်ရ၊ S3 ကြီးထွားလာလို့ restart နဲ့ integrity check က ထင်ထားတာထက် ကြာ |
| Status dashboard | Health Dashboard ရဲ့ admin console က S3 ပေါ် မှီခိုနေလို့ service တစ်ခုချင်းရဲ့ status ကို ၂ နာရီလောက် ပြင်မရ၊ ကြားထဲမှာ Twitter နဲ့ dashboard banner ကနေ အသိပေးရ |

AWS ရဲ့ remediation မှာ capacity ဖယ်တဲ့ tool ကို ပိုနှေးနှေး ဖယ်အောင် ပြင်တယ်။ Subsystem ကို minimum capacity အောက် ရောက်စေမယ့် ဖယ်ခြင်းကို တားတယ်။ တခြား operational tool တွေကိုလည်း အလားတူ စစ်ချက်ရှိလား audit လုပ်တယ်။ S3 ရဲ့ အစိတ်အပိုင်းတချို့ကို "cell" တွေ ခွဲထားပြီးသားဖြစ်ပြီး recovery မြန်အောင် index subsystem ကို ပိုသေးတဲ့ အပိုင်းတွေ ထပ်ခွဲမယ့် အလုပ်ကို စောစောစမယ်လို့ ပြောခဲ့တယ်။

ဒီ remediation တွေက အခန်း ၃၉ ရဲ့ hierarchy မှာ engineering control အဆင့်ပါ။ "Operator တွေ ပိုသတိထား" မဟုတ်ဘူး။ လူက typo ဆက်လုပ်နေမှာပဲ (အခန်း ၄ slip)၊ ဒါပေမဲ့ tool က typo ရဲ့ ဆိုးကျိုးကို ကန့်သတ်ပေးတယ်။

ဆက်စပ်အခန်းတွေက ၄ (slip)၊ ၁၇ (poka-yoke)၊ ၂၃ (dry run, blast radius ပြ)၊ ၃၀ (dashboard မှီခို)၊ ၃၉ (engineering control) ပါ။

### 40.4 CrowdStrike (2024): data ဖိုင် တစ်ခု၊ စက် သန်းချီ

2024 ဇူလိုင် ၁၉ ရက်မှာ CrowdStrike ရဲ့ Falcon sensor content update က Windows စက်တွေကို crash ဖြစ်စေခဲ့တယ်။ Microsoft က ထိခိုက်တဲ့ စက် ၈.၅ သန်းလောက် (Windows စက် အားလုံးရဲ့ ၁% အောက်) လို့ ခန့်မှန်းတယ်။ CrowdStrike ရဲ့ Root Cause Analysis အရ ဒီလိုပါ။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Interface contract | IPC Template Type က input field ၂၁ ခု သတ်မှတ်ထားပေမဲ့ sensor code က ၂၀ ခုပဲ ပေး |
| Content Validator | Content ကို ၂၁-input သတ်မှတ်ချက်နဲ့ စစ်လို့ pass၊ validator ကိုယ်တိုင်က အမှားကို မမြင် |
| Test | Test တွေမှာ ၂၁ ခုမြောက် field ကို wildcard နဲ့ပဲ စမ်းခဲ့လို့ fault မပေါ် |
| Runtime | Content Interpreter မှာ array bounds check မရှိလို့ out-of-bounds read ဖြစ်ပြီး crash |
| Deploy | Rapid Response Content ကို staged rollout မပါဘဲ ဖြန့်လို့ အဲဒီအချိန် online ဖြစ်နေတဲ့ စက်အများအပြားဆီ အချိန်တိုအတွင်း ရောက် |
| Recovery | Boot အချိန်မှာ crash ဖြစ်လို့ remote ကနေ ပြင်ရခက်၊ စက်တချို့ကို လက်နဲ့ ပြင်ရတဲ့ နည်းလမ်းတွေ လိုလာ |

Mitigation အဖြစ် compile-time မှာ input အရေအတွက် စစ်တာ၊ runtime bounds check၊ field တိုင်းအတွက် wildcard မဟုတ်တဲ့ test၊ ring နဲ့ staged deployment ကို bake-in time နဲ့ ထည့်တာ၊ customer က deploy အချိန်ကို ထိန်းခွင့်ရတာ တွေ ပါတယ်။ RCA ထုတ်ချိန်မှာ တချို့ကို ထည့်ပြီးပြီ၊ ကျန်တာတွေကို ဆက်လုပ်နေဆဲလို့ ဆိုထားတယ်။

ဒီ case က အခန်း ၂၉ ရဲ့ "ဒါ code မဟုတ်ဘူး၊ data ပဲ" ဆိုတဲ့ ယူဆချက်ရဲ့ အန္တရာယ်ကို ပြတယ်။ ပြီးတော့ အခန်း ၂၄ မှာ ပြောခဲ့သလို functional test၊ stress test စတဲ့ စမ်းသပ်ချက် မျိုးစုံ ရှိခဲ့ပေမဲ့ ၂၁ ခုမြောက် field ကို တန်ဖိုးတစ်ခုနဲ့ အတိအကျ တိုက်စစ်ရမယ့် အခြေအနေ လွတ်နေခဲ့တယ်။ Validator ကို ယုံလွန်းခဲ့လားဆိုတာကတော့ အခန်း ၂ မှာလို ကျွန်တော့် ယူဆချက်ပါ၊ RCA က အဲဒီလို တိုက်ရိုက် မပြောထားဘူး။

ဆက်စပ်အခန်းတွေက ၁၆ (type/static check)၊ ၂၄ (test မေးခွန်း)၊ ၂၉ (progressive rollout)၊ ၃၂ (config ကို input လို စစ်) ပါ။

### 40.5 Cloudflare (2019, 2025): ကိုယ့်ကိုယ်ကို ပိတ်မိခြင်း

2019 ဇူလိုင် ၂ ရက် (အခန်း ၃၀) မှာ ဒီလို ဖြစ်ခဲ့တယ်။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Review | WAF rule PR ကို approve ပေးခဲ့ |
| Test | Test pass ပေမဲ့ CPU အသုံးကို မစစ် |
| Regex | Backtracking ပြင်းထန်တဲ့ regex (`.*.*=.*` ပုံစံ) ကြောင့် CPU ကုန် |
| "Simulate" mode | Rule ကို simulate mode နဲ့ ရည်ရွယ်ပေမဲ့ regex က ဆက် run ပြီး CPU စား |
| CPU protection | ယခင်က ရှိခဲ့တဲ့ excessive-CPU protection က CPU လျှော့ဖို့ refactor လုပ်ရင်း မတော်တဆ ပါမလာတော့ |
| Deploy | အရေးပေါ် threat ကို မြန်မြန် တုံ့ပြန်ဖို့ WAF rule တွေကို global deploy ခွင့်ပေးထား၊ အဲဒီနေ့က အရေးပေါ် မဟုတ်တဲ့ rule ကိုပါ အဆင့်လိုက် မစမ်းဘဲ ကမ္ဘာတစ်ဝှမ်း ဖြန့် |
| Kill switch | ရှိတယ်၊ ဒါပေမဲ့ internal tool (Access) ပျက်နေလို့ ရံဖန်ရံခါမှ သုံးတဲ့ bypass နဲ့ ဝင်ရ |

2025 နိုဝင်ဘာ ၁၈ ရက် (အခန်း ၃၂) မှာတော့ ဒီလိုပါ။

| ဖြစ်စဉ် / ကာကွယ်မှု | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| DB permission ပြောင်း | Metadata query မှာ database နာမည်နဲ့ စစ်ထုတ်တာ မပါလို့ permission ပြောင်းတော့ row တွေ ပိုပါလာ |
| Config generation | Feature file အရွယ် နှစ်ဆ ဖြစ်သွားပြီး အဲဒီ ဖိုင်က ကွန်ရက်ဆီ ရောက်သွား |
| Config ingestion | FL2 proxy မှာ feature limit ၂၀၀ ကျော်တော့ panic ဖြစ်ပြီး 5xx error ပြ (ဖိုင်အသစ် မှားရင် နောက်ဆုံး အဆင်ပြေခဲ့တဲ့ ဖိုင်ကို ဆက်သုံးတဲ့ ဒီဇိုင်းက ကျွန်တော့် အကြံပါ) |
| Deploy | ဖိုင်ကို network တစ်ခုလုံး ဖြန့် |
| Diagnosis | ကောင်းလိုက် ဆိုးလိုက် ဖြစ်နေလို့ DDoS လို့ ထင်ခဲ့ |

နှစ်ခုကြား ပုံစံတူတာက rule နဲ့ config file လို Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ အရာက network တစ်ခုလုံးကို အချိန်တိုအတွင်း ရောက်သွားခဲ့တာပါ။ ကိုယ့်ဘက်က ထုတ်တဲ့ config တွေရဲ့ မှန်ကန်မှုကို နောက်ထပ် စစ်ဖို့ လိုနေခဲ့တာကို ဒီဖြစ်ရပ်တွေက ပြတယ်။ (2025 မှာ permission ပြောင်းတာကိုယ်တိုင်ကတော့ တဖြည်းဖြည်း ဖြန့်ခဲ့တာပါ၊ ပြင်ပ status page ပါ တိုက်ဆိုင်ပြီး ပျက်နေတာကလည်း DDoS လို့ ထင်စေခဲ့တယ်။) 2025 မှာ Cloudflare က ကိုယ်ထုတ်တဲ့ config ကို user input လို စစ်ဖို့နဲ့ global kill switch ပိုများများ ထားဖို့ကို ဆက်လုပ်မယ့် ပြင်ဆင်ချက်အဖြစ် ထုတ်ပြန်ခဲ့တယ်။

ဆက်စပ်အခန်းတွေက ၂၄ (performance test)၊ ၂၉ (staged rollout)၊ ၃၀ (kill switch သီးခြား)၊ ၃၂ (config validation, fail-safe load) ပါ။

### 40.6 ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခု

ကုမ္ပဏီ ငါးခုကို ဘေးချင်းယှဉ်ကြည့်ရင် ဒီလို တွေ့ရတယ်။ ဇယားကွက်တစ်ခုချင်းက အဲဒီ ပုံစံ အဲဒီ ဖြစ်ရပ်မှာ ဘယ်လိုပုံ ပေါ်ခဲ့လဲ ပြတာပါ၊ တစ်ကွက်နဲ့ တစ်ကွက် အတိအကျ အတူတူ မဟုတ်ဘူး။

| ပုံစံ | Knight | GitLab | S3 | CrowdStrike | Cloudflare |
| --- | --- | --- | --- | --- | --- |
| ၁။ ပြောင်းလဲမှုရဲ့ အတိုင်းအတာကို မကန့်သတ်နိုင်ခဲ့ | အဆင့်လိုက် deploy ပေမဲ့ server အားလုံးမှာ version မှန်လား မစစ် | — | capacity တစ်ခါတည်း အများကြီး ဖယ်လို့ရ | staged rollout မရှိ | 2019 rule ကို global ဖြန့် |
| ၂။ ရှိတယ်လို့ ယူဆထားတဲ့ ကာကွယ်မှုကို ပြန်မစစ်မိ | email ရောက်ပေမဲ့ alert အဖြစ် မဒီဇိုင်း | pg_dump backup တိတ်တဆိတ် fail | — | validator logic မှား | CPU protection ပါမလာတော့ |
| ၃။ Tool က blast radius မကန့်သတ် | ရှိ | `rm` | ရှိ | bounds check မရှိ | 2025 limit ရှိပေမဲ့ ကျော်တော့ ပျက် (fail-safe မဟုတ်) |
| ၄။ ပျက်သွားတဲ့ system ကြောင့် သတင်းပို့တာ၊ ပြန်ပြင်တာ ခက်သွား | — | — | status dashboard ပြင်မရ | boot crash ကြောင့် remote ပြင်ရခက် | Access (2019) ပျက်လို့ bypass နဲ့ ဝင်ရ |
| ၅။ ပြန်ကယ်ဖို့ စီစဉ်ထားတာနဲ့ တကယ်ဖြစ်လာတာ ကွာ | rollback ပိုဆိုး | backup တွေ အားကိုးမရ၊ restore ကြာ | subsystem တွေ နှစ်ပေါင်းများစွာ full restart မလုပ်ဖူး | manual ပြင် | bypass |
| ၆။ ကိုယ်ထုတ်တဲ့ data နဲ့ ရှိပြီးသား tool တွေမှာလည်း အမှားရှိနိုင် | flag | — | playbook | content | rule/config |

ဒီ ခြောက်ခုက ဒီစာအုပ်ရဲ့ အဓိက သင်ခန်းစာတွေကို အကျဉ်းချုပ်ပေးတယ်။

1. Code, config, data, flag, capacity မှန်သမျှ ဖြစ်နိုင်တဲ့ ပြောင်းလဲမှုတွေကို အဆင့်လိုက် ဖြန့်ပါ (အခန်း ၂၉)။ တစ်ကြိမ်တည်း ပြောင်းဖို့ လိုလာရင် ဆိုးကျိုး ကန့်သတ်ဖို့နဲ့ ပြန်ရုပ်ဖို့ ဘာတွေ ရှိထားလဲ စစ်ပါ (အခန်း ၃၀, ၃၁)။
2. Fail notification ကို စောင့်မနေဘဲ layer ကိုယ်တိုင် အလုပ်လုပ်နေလား monitor လုပ်ပါ (အခန်း ၂၈, ၃၄)။
3. လူမှားရင်တောင် ဆိုးကျိုး ကန့်သတ်နိုင်အောင် tool မှာ limit ထားပါ (အခန်း ၁၇, ၃၉)။
4. Recovery လမ်းကြောင်းကို ပျက်နေတဲ့ system ပေါ် မမှီခိုအောင် သီးခြားထားပါ (အခန်း ၃၀)။
5. Recovery ကို incident ထဲမှာ ပထမဆုံး မစမ်းဘဲ ကြိုလေ့ကျင့်ပါ (အခန်း ၃၁, ၃၆)။
6. ကိုယ်ထုတ်တဲ့ data နဲ့ ကိုယ့် tool တွေမှာလည်း အမှားရှိနိုင်တယ်၊ trust boundary ကို သတိထားပါ (အခန်း ၂၇, ၃၂)။

ဖြစ်ရပ်တိုင်းလိုလိုမှာ server တစ်လုံး မကူးမိတာ၊ primary မှာ run မိတာ၊ typo လို "human error" တစ်ခုခုကို ရှာတွေ့နိုင်ပါတယ်။ ဒါပေမဲ့ ပြင်ဆင်ချက်တွေက "လူ ပိုသတိထား" မှာ မရပ်ဘဲ tool ဒီဇိုင်း၊ ကာကွယ်မှု၊ အလုပ်လုပ်ပုံ (procedure) နဲ့ လေ့ကျင့်မှုတွေကို ပြန်ပြင်ခဲ့ကြတာပါ (အခန်း ၃၇)။

### 40.7 Agent ခေတ်မှာ ဒီ case တွေ

ဒီ incident တွေကို code agent ရှိတဲ့ ကမ္ဘာမှာ ပြန်စဉ်းစားကြည့်ရအောင်။

Knight မှာလို agent က dead code ရှိမှန်း မသိဘဲ "ရှိပြီးသား flag နာမည်ကို ပြန်သုံးလိုက်မယ်" လို့ ဆုံးဖြတ်နိုင်တယ်။ Context ထဲ မပါတဲ့ အရာကို agent မမြင်ဘူး (အခန်း ၁၉)။ GitLab မှာလို agent ကို "secondary ကို rebuild လုပ်" ခိုင်းပြီး environment variable မှားနေတဲ့ shell ထဲမှာ run ရင် agent က ဘယ် environment လဲ မစစ်ဘဲ command run သွားနိုင်တယ်။ Replit 2025 ဖြစ်ရပ်မှာလည်း development လုပ်နေတဲ့ agent က production database ကို ထိနိုင်ခဲ့တယ် (အသေးစိတ်ကို အခန်း ၃၅ မှာ)။ S3 မှာလို playbook command ကို parameter မှားနဲ့ run ရင် agent ကို အလိုအလျောက် လုပ်ခွင့် များများပေးထားလေ အချိန်တိုအတွင်း အမှားကြီး ဖြစ်နိုင်လေမို့ tool limit က ပိုအရေးကြီးလာတယ်။ CrowdStrike မှာလို agent ရေးတဲ့ test က wildcard case ကိုပဲ စမ်းပြီး "test pass" လို့ claim လုပ်နိုင်တယ် (အခန်း ၂၀, ၂၄)။ Cloudflare မှာလို agent ထုတ်တဲ့ config နဲ့ rule တွေကို "ငါတို့ pipeline ထုတ်တာပဲ" ဆိုပြီး ယုံမိနိုင်တယ်။ Agent output ကလည်း untrusted input ပါပဲ။

ဒီပုံစံ ခြောက်ခုက agent ခေတ်မှာ ပိုတောင် အရေးကြီးလာနိုင်တယ်။ Agent ကို ပေးထားတဲ့ tool၊ permission၊ context ပေါ် မူတည်ပြီး ပြောင်းလဲမှုတွေ မြန်မြန် များများ ဖြစ်လာနိုင်ပြီး agent က ကိုယ့် context ပြင်ပကို မမြင်ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ဒီ ပုံစံ ခြောက်ခုထဲက တစ်ခုခု (ဥပမာ recovery tool က ပျက်နေတဲ့ system ပေါ် မှီခိုနေတာ၊ ဒါမှမဟုတ် ကိုယ့် pipeline ထုတ်တာကို ယုံလွန်းတာ) ကို ကိုယ့် project ထဲမှာ တွေ့ခဲ့ဖူးလား။

## မှတ်ထားရန်

- ဒီအခန်းမှာ ကြည့်ခဲ့တဲ့ ဖြစ်ရပ်တွေမှာ ကာကွယ်မှု အများအပြား တစ်ပြိုင်နက် မအောင်မြင်ခဲ့တာကို တွေ့ရတယ်။ Root cause တစ်ခုတည်း မဟုတ်ဘူး။
- Knight မှာ flag ပြန်သုံးတာ၊ server တစ်လုံး လွတ်သွားတာ၊ review မရှိတာ၊ alert အဖြစ် မဒီဇိုင်းထားတဲ့ email ၉၇ စောင်ကို မစစ်မိတာ၊ rollback က ပိုဆိုးစေတာ ပေါင်းခဲ့တယ်။
- GitLab မှာ recovery နည်းလမ်း လေးမျိုး ရှိပေမဲ့ အများစုက အားကိုးမရဘဲ ၆ နာရီလောက် ဟောင်းနေတဲ့ LVM snapshot ကနေ ပြန်ယူရလို့ data တချို့ ဆုံးရှုံးခဲ့တယ်။
- S3 မှာ typo နဲ့ tool limit မရှိတာ၊ dashboard မှီခိုတာ ပေါင်းခဲ့ပြီး fix က engineering control ပါ။
- CrowdStrike မှာ ၂၁ နဲ့ ၂၀ မကိုက်တာ၊ validator pass သွားတာ၊ wildcard test နဲ့ staged rollout မပါဘဲ ဖြန့်တာ ပေါင်းခဲ့တယ်။
- Cloudflare မှာ ကိုယ်ထုတ်တဲ့ rule/config ကို ထပ်မစစ်မိတာ၊ staged rollout ကျော်တာ၊ recovery tool မှီခိုတာ ပေါင်းခဲ့တယ်။
- ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခုက ပြောင်းလဲမှု အတိုင်းအတာ မကန့်သတ်တာ၊ ကာကွယ်မှုကို ပြန်မစစ်တာ၊ limit မရှိတာ၊ ပျက်တဲ့ system ကြောင့် recovery ခက်တာ၊ စီစဉ်ထားတာနဲ့ တကယ် ကွာတာ၊ ကိုယ့်ဟာ ကိုယ် အမှားမရှိဘူး ယူဆတာ ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. 40.6 ရဲ့ ပုံစံ ခြောက်ခုကို ကိုယ့် system နဲ့ တိုက်စစ်ပါ။ တစ်ခုချင်းအတွက် "ငါ့ system မှာ ဒီလို ဖြစ်နိုင်လား" မေးပါ။
2. Case ခြောက်ခုထဲက တစ်ခုရဲ့ မူရင်း postmortem ကို (Sources ထဲက) အပြည့် ဖတ်ပါ။ ဒီအခန်းမှာ မပါတဲ့ ဘာအချက်တွေ တွေ့လဲ။
3. ကိုယ့် system ရဲ့ recovery tool တွေ (dashboard, kill switch, deploy tool, status page) ကို စာရင်းလုပ်ပြီး တစ်ခုချင်း ဘာပေါ် မှီခိုနေလဲ ရေးပါ။
## Sources

- US SEC (2013). [Order Instituting Proceedings — Knight Capital Americas LLC (Release No. 34-70694)](https://www.sec.gov/litigation/admin/2013/34-70694.pdf).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
- Amazon Web Services (2017). [Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/41926/).
- CrowdStrike (2024). [Channel File 291 Incident Root Cause Analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf).
- Weston, D. (2024). [Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/). Microsoft.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/).
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/).
