# အခန်း ၄၀ — ကျော်ကြားတဲ့ incident case studies

![Chapter 40 illustration](../assets/chapter-40-incident-case-studies.png)

> ဒီအခန်းမှာ incident ငါးခုကို Swiss cheese နဲ့ ပြန်ကြည့်မယ်။ တချို့ကို ရှေ့အခန်းတွေမှာ တစ်စိတ်တစ်ပိုင်း တွေ့ခဲ့ပြီးပြီ။ ဒီမှာတော့ တစ်ခုလုံးကို ကြည့်ပြီး ငါးခုကြား တူညီတဲ့ ပုံစံတွေကို ရှာမယ်။
>
> ဇာတ်လမ်း တစ်ခုချင်းမှာ "ဘယ်သူ မှားလဲ" ဆိုတာ မမေးဘဲ (အခန်း ၃၇) ဘယ်အလွှာတွေ ရှိခဲ့လဲ၊ ဘယ်အပေါက်တွေ တစ်တန်းတည်း ကျခဲ့လဲ ဆိုတာကို မေးမယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ဒီ case ငါးခုထဲက တစ်ခုခု ဖြစ်တုန်းက (CrowdStrike, AWS S3 outage စတာ) ကိုယ့်အလုပ် ဒါမှမဟုတ် ကိုယ်သုံးနေတဲ့ service တွေ ဘယ်လို ထိခိုက်ခဲ့လဲ၊ အဲ့ဒီနေ့က ဘာတွေ လုပ်ခဲ့ရလဲ။

## ဒီအခန်းပြီးရင်

- Incident ငါးခုရဲ့ အလွှာနဲ့ အပေါက်တွေကို ခွဲခြမ်းတတ်မယ်။
- Incident တွေကြား ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခုကို မှတ်မိမယ်။
- ကိုယ့် system မှာ အလားတူ အပေါက်တွေကို ရှာတတ်မယ်။

ဒီ case တွေကို ကုမ္ပဏီ ဒါမှမဟုတ် အစိုးရ ကိုယ်တိုင် ထုတ်ပြန်တဲ့ postmortem နဲ့ အစီရင်ခံစာတွေကနေ ယူထားတာပါ။ အပြင်ကနေ မသိနိုင်တဲ့ အသေးစိတ်တွေ ရှိနိုင်သလို ထုတ်ပြန်သူရဲ့ ရှုထောင့်လည်း ပါနိုင်တယ်။

### 40.1 Knight Capital (2012): ဟောင်းနေတဲ့ code နဲ့ ပြန်သုံးလိုက်တဲ့ flag

2012 ဩဂုတ် ၁ ရက်မှာ Knight Capital က စျေးကွက်ဖွင့်ပြီး မိနစ် ၄၅ အတွင်း ဒေါ်လာ သန်း ၄၆၀ ကျော် ဆုံးရှုံးခဲ့တယ် (အခန်း ၁၅)။ US SEC ရဲ့ order အရ အလွှာတွေမှာ ဒီလို ဖြစ်ခဲ့တယ်။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Code hygiene | 2003 ကတည်းက မသုံးတော့တဲ့ "Power Peg" code ကို မဖြုတ်ခဲ့ |
| Regression test | 2005 မှာ ဆက်စပ် code ကို ရွှေ့ပြင်ပြီးနောက် Power Peg ကို ပြန်မစမ်းခဲ့၊ ပြန်အသက်ဝင်ရင် order ကို ရပ်ပေးမယ့် logic ပျက်နေ |
| Flag ဒီဇိုင်း | Code အသစ် (RLP) က ယခင် Power Peg ကို ဖွင့်ဖို့ သုံးခဲ့တဲ့ flag ကို ပြန်သုံး |
| Deploy | Technician က server ၈ လုံးထဲက တစ်လုံးကို code အသစ် မကူးခဲ့ |
| Deploy review | ဒုတိယ technician review မရှိ၊ ဒီလို review လုပ်ရမယ်လို့ ရေးထားတဲ့ procedure မရှိ |
| Alert | စျေးကွက် မဖွင့်ခင် "Power Peg disabled" ပါတဲ့ email ၉၇ စောင် ရောက်ပေမဲ့ ပုံမှန် မဖတ်ကြ |
| Incident response | Code အသစ် မှန်မှန်ကန်ကန် ရောက်ခဲ့တဲ့ server ၇ လုံးကနေ uninstall လုပ်လိုက်တော့ ပိုဆိုးသွား၊ အဲ့ဒီ server တွေမှာပါ Power Peg ပြန်အသက်ဝင် |

နောက်ဆုံးအချက်က အထူးသင်ခန်းစာပါ။ Rollback ကိုယ်တိုင်က ပြဿနာကို ချဲ့ခဲ့တယ်။ Code အသစ်ကို ဖွင့်တဲ့ flag က ဖွင့်ထားဆဲ ဖြစ်နေပြီး code အသစ်ကို ဖြုတ်လိုက်တော့ ကျန်ခဲ့တာက flag နဲ့ code ဟောင်း၊ ဆိုလိုတာ Power Peg ပါ။ Flag ရဲ့ အဓိပ္ပာယ်က ဗားရှင်း နှစ်ခုမှာ မတူလို့ rollback က N-1 compatible (အခန်း ၃၁) မဖြစ်ခဲ့ဘူး။

ဆက်စပ်အခန်းတွေက ၁၅ (flag ဖြုတ်)၊ ၂၃ (two-person)၊ ၂၉ (deploy ကို server အားလုံးမှာ စစ်)၊ ၃၀ (flag နာမည် ပြန်မသုံး)၊ ၃၁ (rollback compatible)၊ ၃၄ (alert fatigue) ပါ။

### 40.2 GitLab.com (2017): backup ငါးမျိုး၊ တစ်ခုမှ အလုပ်မဖြစ်

2017 ဇန်နဝါရီ ၃၁ ရက်က GitLab ရဲ့ postmortem (အခန်း ၂၈) အရ ဒီလို ဖြစ်ခဲ့တယ်။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Load | Heavy load ကြောင့် replication ပျက်၊ ပြန်တည်ဆောက်နေ |
| Environment ခွဲခြား | Engineer က secondary ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး primary မှာ run မိ |
| pg_dump backup | PostgreSQL 9.2 tool နဲ့ 9.6 DB ကို dump လုပ်လို့ တိတ်တဆိတ် fail၊ S3 bucket ဗလာ |
| Backup alert | DMARC မပြင်ထားလို့ error email ကို mail server က ငြင်း |
| Disk snapshot | DB server မှာ မဖွင့်ထား |
| Replication | Secondary ကို ဖျက်ပြီးသား၊ ပြီးတော့ recovery အတွက် ရည်ရွယ်တာ မဟုတ် |
| LVM snapshot | Staging အတွက် ၆ နာရီလောက် အရင်က manual လုပ်ထားတဲ့ snapshot က ကံကောင်းလို့ ရှိနေ |

ဒီ case ရဲ့ ထူးခြားချက်က GitLab က incident ကို Google Doc နဲ့ YouTube stream ကနေ live မျှဝေခဲ့ပြီး postmortem ကိုလည်း အသေးစိတ် ထုတ်ပြန်ခဲ့တာပါ။ ပွင့်လင်းမှု (အခန်း ၃၇) ရဲ့ ဥပမာပါ။ ဒီလောက် အသေးစိတ် သိရတာလည်း ဒါကြောင့်ပါ။

ဆက်စပ်အခန်းတွေက ၂၈ (restore စမ်း)၊ ၃၂ (prod နဲ့ staging)၊ ၃၄ (alert လမ်းကြောင်း)၊ ၃၅ (PITR)၊ ၄၈ (ပင်ပန်းမှု) ပါ။

### 40.3 AWS S3 (2017): typo တစ်ခု၊ blast radius အကြီးကြီး

2017 ဖေဖော်ဝါရီ ၂၈ ရက်၊ US-EAST-1 region မှာ ဖြစ်ခဲ့တာပါ။ AWS ရဲ့ summary အရ ဒီလိုပါ။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Playbook | S3 billing system နှေးနေတာကို debug လုပ်ဖို့ ရှိပြီးသား playbook နဲ့ server အနည်းငယ် ဖယ် |
| Input | Command ရဲ့ input တစ်ခု မှားရိုက်မိလို့ ရည်ရွယ်ထားတာထက် server အများကြီး ဖယ်မိ |
| Tool safeguard | Tool က အဲ့ဒီလောက် capacity ကို တစ်ခါတည်း ဖယ်ခွင့်ပေး၊ minimum capacity စစ်ချက် မရှိ |
| Blast radius | ဖယ်ခံရတဲ့ server တွေက index subsystem (object တိုင်းရဲ့ metadata) နဲ့ placement subsystem ကို ထောက်ပံ့နေ |
| Recovery | Subsystem နှစ်ခုကို full restart လုပ်ရ၊ S3 ကြီးထွားလာလို့ restart နဲ့ integrity check က ထင်ထားတာထက် ကြာ |
| Status dashboard | Health Dashboard ရဲ့ admin console က S3 ပေါ် မှီခိုနေလို့ ၂ နာရီလောက် status update မပေးနိုင် |

AWS ရဲ့ remediation မှာ capacity ဖယ်တဲ့ tool ကို ပိုနှေးနှေး ဖယ်အောင် ပြင်တယ်။ Subsystem ကို minimum capacity အောက် ရောက်စေမယ့် ဖယ်ခြင်းကို တားတယ်။ တခြား operational tool တွေကိုလည်း အလားတူ စစ်ချက်ရှိလား audit လုပ်တယ်။ Recovery မြန်အောင် service ကို "cell" သေးသေးလေးတွေ ခွဲတယ်။

ဒီ remediation တွေက အခန်း ၃၉ ရဲ့ hierarchy မှာ engineering control အဆင့်ပါ။ "Operator တွေ ပိုသတိထား" မဟုတ်ဘူး။ လူက typo ဆက်လုပ်နေမှာပဲ (အခန်း ၄ slip)၊ ဒါပေမဲ့ tool က typo ရဲ့ ဆိုးကျိုးကို ကန့်သတ်ပေးတယ်။

ဆက်စပ်အခန်းတွေက ၄ (slip)၊ ၁၇ (poka-yoke)၊ ၂၃ (dry run, blast radius ပြ)၊ ၃၀ (dashboard မှီခို)၊ ၃၉ (engineering control) ပါ။

### 40.4 CrowdStrike (2024): data ဖိုင် တစ်ခု၊ စက် သန်းချီ

2024 ဇူလိုင် ၁၉ ရက်မှာ CrowdStrike ရဲ့ Falcon sensor content update က Windows စက်တွေကို crash ဖြစ်စေခဲ့တယ်။ Microsoft က ထိခိုက်တဲ့ စက် ၈.၅ သန်းလောက် (Windows စက် အားလုံးရဲ့ ၁% အောက်) လို့ ခန့်မှန်းတယ်။ CrowdStrike ရဲ့ Root Cause Analysis အရ ဒီလိုပါ။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Interface contract | IPC Template Type က input field ၂၁ ခု သတ်မှတ်ထားပေမဲ့ sensor code က ၂၀ ခုပဲ ပေး |
| Content Validator | Content ကို ၂၁-input သတ်မှတ်ချက်နဲ့ စစ်လို့ pass၊ validator ကိုယ်တိုင်က အမှားကို မမြင် |
| Test | Test တွေမှာ ၂၁ ခုမြောက် field ကို wildcard နဲ့ပဲ စမ်းခဲ့လို့ fault မပေါ် |
| Runtime | Content Interpreter မှာ array bounds check မရှိလို့ out-of-bounds read ဖြစ်ပြီး crash |
| Deploy | Rapid Response Content ကို staged rollout မပါဘဲ တစ်ပြိုင်နက် ဖြန့် |
| Recovery | Boot အချိန်မှာ crash ဖြစ်လို့ remote ကနေ ပြင်ရခက်၊ စက်အများစုကို လက်နဲ့ ပြင်ရ |

Mitigation အဖြစ် compile-time မှာ input အရေအတွက် စစ်တာ၊ runtime bounds check၊ field တိုင်းအတွက် wildcard မဟုတ်တဲ့ test၊ ring နဲ့ staged deployment ကို bake-in time နဲ့ ထည့်တာ၊ customer က deploy အချိန်ကို ထိန်းခွင့်ရတာ တွေ လုပ်ခဲ့တယ်။

ဒီ case က အခန်း ၂၉ ရဲ့ "ဒါ code မဟုတ်ဘူး၊ data ပဲ" ဆိုတဲ့ ယူဆချက်ရဲ့ အန္တရာယ်ကို ပြတယ်။ ပြီးတော့ အခန်း ၂၄ မှာ ပြောခဲ့သလို test အများကြီး ရှိပေမဲ့ wildcard ဆိုတဲ့ မေးခွန်း တစ်မျိုးတည်းကိုပဲ ထပ်ခါထပ်ခါ မေးခဲ့တာပါ။

ဆက်စပ်အခန်းတွေက ၁၆ (type/static check)၊ ၂၄ (test မေးခွန်း)၊ ၂၉ (progressive rollout)၊ ၃၂ (config ကို input လို စစ်) ပါ။

### 40.5 Cloudflare (2019, 2025): ကိုယ့်ကိုယ်ကို ပိတ်မိခြင်း

2019 ဇူလိုင် ၂ ရက် (အခန်း ၃၀) မှာ ဒီလို ဖြစ်ခဲ့တယ်။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| Review | WAF rule PR ကို approve ပေးခဲ့ |
| Test | Test pass ပေမဲ့ CPU အသုံးကို မစစ် |
| Regex | Backtracking ပြင်းထန်တဲ့ regex (`.*.*=.*` ပုံစံ) ကြောင့် CPU ကုန် |
| "Simulate" mode | Rule ကို simulate mode နဲ့ ရည်ရွယ်ပေမဲ့ regex က ဆက် run ပြီး CPU စား |
| CPU protection | ယခင်က ရှိခဲ့တဲ့ excessive-CPU protection ကို ဖယ်ထားခဲ့ |
| Deploy | Threat ကို တုံ့ပြန်ဖို့ WAF rule တွေကို staged rollout ကျော်ခွင့် ပေးထားလို့ ကမ္ဘာတစ်ဝှမ်း တစ်ပြိုင်နက် ရောက် |
| Kill switch | ရှိတယ်၊ ဒါပေမဲ့ internal tool (Access) ပျက်နေလို့ ရံဖန်ရံခါမှ သုံးတဲ့ bypass နဲ့ ဝင်ရ |

2025 နိုဝင်ဘာ ၁၈ ရက် (အခန်း ၃၂) မှာတော့ ဒီလိုပါ။

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| DB permission ပြောင်း | ClickHouse query က duplicate row ပြန်ပေး |
| Config generation | Feature file အရွယ် နှစ်ဆ ဖြစ်သွားပေမဲ့ ထုတ်တဲ့ pipeline က မစစ် |
| Config ingestion | Feature limit ၂၀၀ ကျော်တော့ ဖိုင်ကို ငြင်းပြီး အဟောင်း ဆက်သုံးမယ့်အစား panic ဖြစ် |
| Deploy | ဖိုင်ကို network တစ်ခုလုံး ဖြန့် |
| Diagnosis | ကောင်းလိုက် ဆိုးလိုက် ဖြစ်နေလို့ DDoS လို့ ထင်ခဲ့ |

နှစ်ခုကြား ပုံစံတူတာက rule နဲ့ config file လို Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ အရာကို ယုံပြီး network တစ်ခုလုံးကို တစ်ပြိုင်နက် ပို့ခဲ့တာပါ။ 2025 remediation ရဲ့ ပထမအချက်က ကိုယ်ထုတ်တဲ့ config ကို user input လို စစ်ဖို့၊ ဒုတိယက global kill switch ပိုများများ ထားဖို့ပါ။

ဆက်စပ်အခန်းတွေက ၂၄ (performance test)၊ ၂၉ (staged rollout)၊ ၃၀ (kill switch သီးခြား)၊ ၃၂ (config validation, fail-safe load) ပါ။

### 40.6 ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခု

ငါးခုကို ဘေးချင်းယှဉ်ကြည့်ရင် ဒီလို တွေ့ရတယ်။

| ပုံစံ | Knight | GitLab | S3 | CrowdStrike | Cloudflare |
| --- | --- | --- | --- | --- | --- |
| ၁။ Progressive rollout မရှိဘဲ တစ်ပြိုင်နက် အကုန် | ရှိ | — | ရှိ (capacity တစ်ခါတည်း) | ရှိ | ရှိ |
| ၂။ အသံတိတ် ပျက်နေတဲ့ အလွှာ | email ၉၇ စောင် | backup | — | validator pass | CPU protection ဖယ်ထား |
| ၃။ Tool က blast radius မကန့်သတ် | ရှိ | `rm` | ရှိ | bounds check မရှိ | panic |
| ၄။ Recovery tool က ပျက်နေတဲ့ system ပေါ် မှီခို | — | — | dashboard | boot crash | Access (2019) |
| ၅။ Recovery ကို မစမ်းဖူး၊ ထင်တာထက် ကြာ | rollback ပိုဆိုး | restore | restart | manual ပြင် | bypass |
| ၆။ "ဒါ code မဟုတ်ဘူး၊ ငါတို့ဟာပဲ" ဆိုပြီး ယုံလွန်း | flag | — | playbook | content | rule/config |

ဒီ ခြောက်ခုက ဒီစာအုပ်ရဲ့ အဓိက သင်ခန်းစာတွေကို အကျဉ်းချုပ်ပေးတယ်။

1. Code, config, data, flag, capacity မှန်သမျှ production ကို ပြောင်းရင် progressive လုပ်ပါ (အခန်း ၂၉)။
2. Fail notification ကို စောင့်မနေဘဲ layer ကိုယ်တိုင် အလုပ်လုပ်နေလား monitor လုပ်ပါ (အခန်း ၂၈, ၃၄)။
3. လူမှားရင်တောင် ဆိုးကျိုး ကန့်သတ်နိုင်အောင် tool မှာ limit ထားပါ (အခန်း ၁၇, ၃၉)။
4. Recovery လမ်းကြောင်းကို ပျက်နေတဲ့ system ပေါ် မမှီခိုအောင် သီးခြားထားပါ (အခန်း ၃၀)။
5. Recovery ကို incident ထဲမှာ ပထမဆုံး မစမ်းဘဲ ကြိုလေ့ကျင့်ပါ (အခန်း ၃၁, ၃၆)။
6. ကိုယ့်ဟာ ကိုယ်လည်း မယုံပါနဲ့၊ trust boundary ကို သတိထားပါ (အခန်း ၂၇, ၃၂)။

ငါးခုလုံးမှာ server တစ်လုံး မကူးမိတာ၊ primary မှာ run မိတာ၊ typo လို "human error" တစ်ခုခုကို ရှာတွေ့နိုင်ပါတယ်။ ဒါပေမဲ့ remediation တွေက လူကို ပြင်တာ မဟုတ်ဘဲ system ကို ပြင်တာပါ (အခန်း ၃၇)။

### 40.7 Agent ခေတ်မှာ ဒီ case တွေ

ဒီ incident တွေကို code agent ရှိတဲ့ ကမ္ဘာမှာ ပြန်စဉ်းစားကြည့်ရအောင်။

Knight မှာလို agent က dead code ရှိမှန်း မသိဘဲ "ရှိပြီးသား flag နာမည်ကို ပြန်သုံးလိုက်မယ်" လို့ ဆုံးဖြတ်နိုင်တယ်။ Context ထဲ မပါတဲ့ အရာကို agent မမြင်ဘူး (အခန်း ၁၉)။ GitLab မှာလို agent ကို "secondary ကို rebuild လုပ်" ခိုင်းပြီး environment variable မှားနေတဲ့ shell ထဲမှာ run ရင် agent က hostname ကို သတိထားမိဖို့ လူထက်တောင် နည်းတယ်။ Replit 2025 (အခန်း ၃၅) က ဒါမျိုးပါ။ S3 မှာလို playbook command ကို parameter မှားနဲ့ run ရင် agent က လူထက် မြန်မြန် run သွားမှာမို့ tool limit က ပိုအရေးကြီးလာတယ်။ CrowdStrike မှာလို agent ရေးတဲ့ test က wildcard case ကိုပဲ စမ်းပြီး "test pass" လို့ claim လုပ်နိုင်တယ် (အခန်း ၂၀, ၂၄)။ Cloudflare မှာလို agent ထုတ်တဲ့ config နဲ့ rule တွေကို "ငါတို့ pipeline ထုတ်တာပဲ" ဆိုပြီး ယုံမိနိုင်တယ်။ Agent output ကလည်း untrusted input ပါပဲ။

ဒီပုံစံ ခြောက်ခုက agent ခေတ်မှာ ပိုတောင် အရေးကြီးလာတယ်။ Agent က လူထက် မြန်တယ်၊ ပြောင်းလဲမှု ပိုများတယ်၊ ကိုယ့် context ပြင်ပကို မမြင်ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ဒီ ပုံစံ ခြောက်ခုထဲက တစ်ခုခု (ဥပမာ recovery tool က ပျက်နေတဲ့ system ပေါ် မှီခိုနေတာ၊ ဒါမှမဟုတ် ကိုယ့် pipeline ထုတ်တာကို ယုံလွန်းတာ) ကို ကိုယ့် project ထဲမှာ တွေ့ခဲ့ဖူးလား။

## မှတ်ထားရန်

- Incident တိုင်းမှာ အလွှာ အများ၊ အပေါက် အများ တစ်တန်းတည်း ကျတာပါ။ Root cause တစ်ခုတည်း မဟုတ်ဘူး။
- Knight မှာ flag ပြန်သုံးတာ၊ server တစ်လုံး လွတ်သွားတာ၊ review မရှိတာ၊ email ၉၇ စောင် လျစ်လျူရှုတာ၊ rollback က ပိုဆိုးစေတာ ပေါင်းခဲ့တယ်။
- GitLab မှာ backup ငါးမျိုး ရှိပေမဲ့ အသံတိတ် fail နေပြီး ကံကောင်းလို့ snapshot တစ်ခု ကျန်ခဲ့တယ်။
- S3 မှာ typo နဲ့ tool limit မရှိတာ၊ dashboard မှီခိုတာ ပေါင်းခဲ့ပြီး fix က engineering control ပါ။
- CrowdStrike မှာ ၂၁ နဲ့ ၂၀ မကိုက်တာ၊ validator pass သွားတာ၊ wildcard test နဲ့ တစ်ပြိုင်နက် ဖြန့်တာ ပေါင်းခဲ့တယ်။
- Cloudflare မှာ ကိုယ်ထုတ်တာ ကိုယ်ယုံတာ၊ staged rollout ကျော်တာ၊ recovery tool မှီခိုတာ ပေါင်းခဲ့တယ်။
- ထပ်ခါပေါ်တဲ့ ပုံစံ ခြောက်ခုက တစ်ပြိုင်နက် အကုန်၊ အသံတိတ် ပျက်တာ၊ limit မရှိတာ၊ recovery မှီခိုတာ၊ recovery မစမ်းဖူးတာ၊ ယုံလွန်းတာ ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. 40.6 ရဲ့ ပုံစံ ခြောက်ခုကို ကိုယ့် system နဲ့ တိုက်စစ်ပါ။ တစ်ခုချင်းအတွက် "ငါ့ system မှာ ဒီလို ဖြစ်နိုင်လား" မေးပါ။
2. Case ငါးခုထဲက တစ်ခုရဲ့ မူရင်း postmortem ကို (Sources ထဲက) အပြည့် ဖတ်ပါ။ ဒီအခန်းမှာ မပါတဲ့ ဘာအချက်တွေ တွေ့လဲ။
3. ကိုယ့် system ရဲ့ recovery tool တွေ (dashboard, kill switch, deploy tool, status page) ကို စာရင်းလုပ်ပြီး တစ်ခုချင်း ဘာပေါ် မှီခိုနေလဲ ရေးပါ။
## Sources

- US SEC (2013). [Order Instituting Proceedings — Knight Capital Americas LLC (Release No. 34-70694)](https://www.sec.gov/litigation/admin/2013/34-70694.pdf).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
- Amazon Web Services (2017). [Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/41926/).
- CrowdStrike (2024). [Channel File 291 Incident Root Cause Analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf).
- Weston, D. (2024). [Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/). Microsoft.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/).
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/).
