# အခန်း ၄၀ — ကျော်ကြားတဲ့ incident case studies

![Chapter 40 illustration](../assets/chapter-40-incident-case-studies.png)

> ဒီအခန်းမှာ incident ငါးခုကို Swiss cheese မျက်လုံးနဲ့ ပြန်ကြည့်မယ်။ တချို့ကို ရှေ့အခန်းတွေမှာ တစ်စိတ်တစ်ပိုင်း တွေ့ခဲ့ပြီးပြီ။ ဒီမှာတော့ **တစ်ခုလုံး** ကို ကြည့်ပြီး ငါးခုကြား **တူညီတဲ့ ပုံစံ** ကို ရှာမယ်။
>
> ဇာတ်လမ်း တစ်ခုချင်းမှာ "ဘယ်သူ မှားလဲ" မမေးဘဲ (အခန်း ၃၇) — **ဘယ်အလွှာတွေ ရှိခဲ့လဲ၊ ဘယ်အပေါက်တွေ တစ်တန်းတည်း ကျခဲ့လဲ** လို့ မေးမယ်။

## ဒီအခန်းပြီးရင်

- Incident ငါးခုရဲ့ အလွှာနဲ့ အပေါက်ကို ခွဲခြမ်းတတ်မယ်။
- Incident တွေကြား ထပ်ခါ ပေါ်တဲ့ ပုံစံ ခြောက်ခုကို မှတ်မိမယ်။
- ကိုယ့် system မှာ အလားတူ အပေါက်ကို ရှာတတ်မယ်။

> **မှတ်ချက်** — ဒီ case တွေကို ကုမ္ပဏီ/အစိုးရ ကိုယ်တိုင် ထုတ်ပြန်တဲ့ postmortem နဲ့ အစီရင်ခံစာတွေကနေ ယူထားတယ်။ အပြင်ကနေ မသိနိုင်တဲ့ အသေးစိတ် ရှိနိုင်တယ်၊ ထုတ်ပြန်သူရဲ့ ရှုထောင့်က ပါနိုင်တယ်။

### 40.1 Knight Capital (2012) — ဟောင်းနေတဲ့ code, အသစ်ဖြစ်လာတဲ့ flag

2012 ဩဂုတ် ၁ ရက်။ Knight Capital က စျေးကွက် ဖွင့်ပြီး မိနစ် ၄၅ အတွင်း ဒေါ်လာ သန်း ၄၆၀ ကျော် ဆုံးရှုံးတယ် (အခန်း ၁၅)။ US SEC ရဲ့ order အရ —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **Code hygiene** | 2003 ကတည်းက မသုံးတော့တဲ့ "Power Peg" code ကို ဖြုတ်မထားခဲ့ |
| **Regression test** | 2005 မှာ ဆက်စပ် code ကို ရွှေ့ပြင်ပြီးနောက် Power Peg ကို ပြန်မစမ်းခဲ့ — ပြန်အသက်ဝင်ရင် order ကို ရပ်မယ့် logic ပျက်နေ |
| **Flag ဒီဇိုင်း** | Code အသစ် (RLP) က "**ယခင်က Power Peg ကို ဖွင့်ဖို့ သုံးခဲ့တဲ့ flag ကို ပြန်သုံး**" ခဲ့ |
| **Deploy** | Technician က server ၈ လုံးထဲက **တစ်လုံး** ကို code အသစ် မကူးခဲ့ |
| **Deploy review** | "ဒုတိယ technician review မရှိ" — "ဒီလို review လိုအပ်တဲ့ **ရေးထားတဲ့ procedure မရှိ**" |
| **Alert** | စျေးကွက် မဖွင့်ခင် "Power Peg disabled" ပါတဲ့ email **၉၇** စောင် — ပုံမှန် မဖတ်ကြ |
| **Incident response** | Code အသစ်ကို မှန်မှန်ကန်ကန် ရောက်ခဲ့တဲ့ server **၇** လုံးကနေ uninstall လုပ်တယ် — **ဒါက ပိုဆိုးစေ** — အဲ့ဒီ server တွေမှာပါ Power Peg ပြန်အသက်ဝင် |

နောက်ဆုံး အချက်က အထူး သင်ခန်းစာ — **rollback ကိုယ်တိုင်က ပြဿနာကို ချဲ့ခဲ့တယ်**။ ဘာကြောင့်လဲ — flag (အသစ် code ကို ဖွင့်တဲ့) က ဖွင့်ထားဆဲ၊ code အသစ်ကို ဖြုတ်တော့ ကျန်ခဲ့တာက flag + code ဟောင်း = Power Peg။ Rollback က N-1 compatible (အခန်း ၃၁) မဖြစ်ခဲ့ဘူး — flag ရဲ့ အဓိပ္ပာယ်က ဗားရှင်း နှစ်ခုမှာ မတူလို့။

**ဆက်စပ် အခန်း** — ၁၅ (flag ဖြုတ်), ၂၃ (two-person), ၂၉ (deploy ကို server အားလုံး စစ်), ၃၀ (flag နာမည် ပြန်မသုံး), ၃၁ (rollback compatible), ၃၄ (alert fatigue)

### 40.2 GitLab.com (2017) — backup ငါးမျိုး, တစ်ခုမှ မရ

2017 ဇန်နဝါရီ ၃၁။ GitLab ရဲ့ postmortem အရ (အခန်း ၂၈) —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **Load** | Replication က heavy load ကြောင့် ပျက် — ပြန်တည်ဆောက်နေ |
| **Environment ခွဲခြား** | Engineer က secondary ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး **primary** မှာ run |
| **pg_dump backup** | PostgreSQL 9.2 tool နဲ့ 9.6 DB — **တိတ်တဆိတ် fail**; S3 bucket ဗလာ |
| **Backup alert** | Error email ကို DMARC မပြင်ထားလို့ mail server ငြင်း |
| **Disk snapshot** | DB server မှာ မဖွင့်ထား |
| **Replication** | Secondary ကို ဖျက်ထားပြီ; ပြီးတော့ recovery အတွက် မဟုတ် |
| **LVM snapshot** | Staging အတွက် လုပ်ထားတာ — ~၆ နာရီ အရင် manual snapshot **ကံကောင်းလို့** ရှိ |

ဒီ case ရဲ့ ထူးခြားချက် — GitLab က incident ကို **live** (Google Doc, YouTube stream) မျှဝေခဲ့ပြီး postmortem ကိုလည်း အသေးစိတ် ထုတ်ပြန်ခဲ့တယ်။ ဒါ blameless/ပွင့်လင်းမှု (အခန်း ၃၇) ရဲ့ ဥပမာပါ — ဒါကြောင့်လည်း ဒီလောက် အသေးစိတ် သိရတာ။

**ဆက်စပ် အခန်း** — ၂၈ (restore စမ်း), ၃၂ (prod vs staging), ၃၄ (alert လမ်းကြောင်း), ၃၅ (PITR), ၄၈ (ပင်ပန်းမှု)

### 40.3 AWS S3 (2017) — typo တစ်ခု, blast radius ကြီး

2017 ဖေဖော်ဝါရီ ၂၈၊ US-EAST-1။ AWS ရဲ့ summary အရ —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **Playbook** | S3 billing system နှေးတာကို debug — **ရှိပြီးသား playbook** နဲ့ server အနည်းငယ် ဖယ်ဖို့ |
| **Input** | Command ရဲ့ input တစ်ခု **မှားရိုက်** — ရည်ရွယ်ထားတာထက် server အများကြီး ဖယ် |
| **Tool safeguard** | Tool က အဲ့ဒီလောက် capacity ကို **တစ်ခါတည်း** ဖယ်ခွင့်ပြု; minimum capacity စစ်ချက် မရှိ |
| **Blast radius** | ဖယ်ခံရတဲ့ server တွေက index subsystem (object တိုင်းရဲ့ metadata) နဲ့ placement subsystem ကို ထောက်ပံ့ |
| **Recovery** | Subsystem နှစ်ခုကို full restart လုပ်ရ — S3 ကြီးထွားလာလို့ restart နဲ့ integrity check က **ထင်ထားတာထက် ကြာ** |
| **Status dashboard** | Health Dashboard ရဲ့ admin console က **S3 ပေါ် မှီခို** — ~၂ နာရီ status update မရ |

Remediation —

- Capacity ဖယ်တဲ့ tool ကို **ပိုနှေးနှေး** ဖယ်အောင် ပြင်
- Subsystem ကို **minimum capacity အောက်** ရောက်စေမယ့် ဖယ်ခြင်းကို တား
- တခြား operational tool တွေကိုလည်း အလားတူ စစ်ချက်အတွက် audit
- Service ကို သေးတဲ့ "**cell**" တွေအဖြစ် ခွဲ — recovery မြန်အောင်

ဒီ remediation တွေက အခန်း ၃၉ ရဲ့ hierarchy မှာ **engineering control** အဆင့် — "operator တွေ ပိုသတိထား" မဟုတ်ဘူး။ Typo ကို လူက ဆက်လုပ်မယ် (အခန်း ၄ slip)၊ ဒါပေမဲ့ tool က typo ရဲ့ ဆိုးကျိုးကို ကန့်သတ်တယ်။

**ဆက်စပ် အခန်း** — ၄ (slip), ၁၇ (poka-yoke), ၂၃ (dry run, blast radius ပြ), ၃၀ (dashboard မှီခို), ၃၉ (engineering control)

### 40.4 CrowdStrike (2024) — data ဖိုင်, စက် သန်းချီ

2024 ဇူလိုင် ၁၉။ CrowdStrike ရဲ့ Falcon sensor content update က Windows စက်တွေကို crash ဖြစ်စေတယ်။ Microsoft က ထိခိုက်တဲ့ စက် **~၈.၅ သန်း** (Windows စက် အားလုံးရဲ့ ၁% အောက်) လို့ ခန့်မှန်းတယ်။ CrowdStrike ရဲ့ Root Cause Analysis အရ —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **Interface contract** | IPC Template Type က input field **၂၁** ခု သတ်မှတ်ထား၊ sensor code က **၂၀** ခုပဲ ပေး |
| **Content Validator** | Content ကို ၂၁-input သတ်မှတ်ချက်နဲ့ စစ် — **pass** (validator ကိုယ်တိုင်က အမှားကို မမြင်) |
| **Test** | Test တွေမှာ ၂၁ ခုမြောက် field ကို **wildcard** နဲ့ပဲ စမ်းခဲ့ — fault မပေါ် |
| **Runtime** | Content Interpreter မှာ array bounds check မရှိ — out-of-bounds read → crash |
| **Deploy** | Rapid Response Content ကို **တစ်ပြိုင်နက်** ဖြန့် — staged rollout မရှိ |
| **Recovery** | Crash က boot အချိန်မှာ — remote ကနေ ပြင်ဖို့ ခက်; စက် အများစုကို လက်နဲ့ ပြင်ရ |

Mitigation —

- Compile-time input count စစ်ချက်
- Runtime bounds check
- Field တိုင်းအတွက် non-wildcard test
- **Ring** နဲ့ staged deployment + bake-in time; customer က deploy အချိန် ထိန်းခွင့်

ဒီ case က အခန်း ၂၉ ရဲ့ "**code မဟုတ်ဘူး, data ပဲ**" ဆိုတဲ့ ယူဆချက်ရဲ့ အန္တရာယ်ကို ပြတယ်။ ပြီးတော့ အခန်း ၂၄ — test အများကြီး ရှိပေမဲ့ **wildcard** ဆိုတဲ့ မေးခွန်း **တစ်မျိုးတည်း** ကိုပဲ မေးခဲ့တယ်။

**ဆက်စပ် အခန်း** — ၁၆ (type/static check), ၂၄ (test မေးခွန်း), ၂၉ (progressive rollout), ၃၂ (config ကို input လို စစ်)

### 40.5 Cloudflare (2019, 2025) — ကိုယ့်ကိုယ်ကို ပိတ်မိခြင်း

**2019 ဇူလိုင် ၂** (အခန်း ၃၀) —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **Review** | WAF rule PR ကို approve |
| **Test** | Test pass — ဒါပေမဲ့ **CPU အသုံး** ကို မစစ် |
| **Regex** | Backtracking ပြင်းထန်တဲ့ regex (`.*.*=.*` ပုံစံ) — CPU ကုန် |
| **"Simulate" mode** | Rule ကို simulate mode နဲ့ ရည်ရွယ်ပေမဲ့ regex က ဆက် run — CPU စား |
| **CPU protection** | ယခင်က ရှိခဲ့တဲ့ excessive-CPU protection ကို **ဖယ်ထားခဲ့** |
| **Deploy** | WAF rule တွေက threat တုံ့ပြန်ဖို့ staged rollout ကို **ကျော်ခွင့်** — ကမ္ဘာတစ်ဝှမ်း တစ်ပြိုင်နက် |
| **Kill switch** | ရှိ — ဒါပေမဲ့ internal tool (Access) ပျက်နေလို့ ရံဖန်ရံခါမှ သုံးတဲ့ bypass နဲ့ ဝင်ရ |

**2025 နိုဝင်ဘာ ၁၈** (အခန်း ၃၂) —

| အလွှာ | ဘာဖြစ်ခဲ့လဲ |
| --- | --- |
| **DB permission ပြောင်း** | ClickHouse query က duplicate row ပြန်ပေး |
| **Config generation** | Feature file အရွယ် နှစ်ဆ — ထုတ်တဲ့ pipeline က မစစ် |
| **Config ingestion** | Feature limit ၂၀၀ ကျော်တော့ **panic** — ငြင်းပြီး ဟောင်းကို ဆက်သုံး မလုပ် |
| **Deploy** | ဖိုင်က network တစ်ခုလုံး ဖြန့် |
| **Diagnosis** | ကောင်း/ဆိုး တလှည့်စီ — DDoS လို့ ထင်ခဲ့ |

နှစ်ခုကြား ပုံစံ — **Cloudflare ကိုယ်တိုင် ထုတ်တဲ့ အရာ** (rule, config file) ကို **ယုံကြည်ပြီး** network တစ်ခုလုံးကို တစ်ပြိုင်နက် ပို့ခဲ့တယ်။ 2025 remediation ရဲ့ ပထမ အချက် — ကိုယ်ထုတ်တဲ့ config ကို user input လို စစ်; ဒုတိယ — global kill switch ပိုများများ။

**ဆက်စပ် အခန်း** — ၂၄ (performance test), ၂၉ (staged rollout), ၃၀ (kill switch သီးခြား), ၃၂ (config validation, fail-safe load)

### 40.6 ထပ်ခါ ပေါ်တဲ့ ပုံစံ ခြောက်ခု

ငါးခုကို ဘေးချင်းယှဉ်ကြည့်ရင် —

| ပုံစံ | Knight | GitLab | S3 | CrowdStrike | Cloudflare |
| --- | --- | --- | --- | --- | --- |
| **၁။ တစ်ပြိုင်နက် အကုန်** (progressive rollout မရှိ) | ✓ | — | ✓ (capacity တစ်ခါတည်း) | ✓ | ✓ |
| **၂။ အသံတိတ် ပျက်နေတဲ့ အလွှာ** | ✓ email ၉၇ | ✓ backup | — | ✓ validator pass | ✓ CPU protection ဖယ်ထား |
| **၃။ Tool က blast radius မကန့်သတ်** | ✓ | ✓ `rm` | ✓ | ✓ bounds check | ✓ panic |
| **၄။ Recovery tool က ပျက်နေတဲ့ system ပေါ် မှီခို** | — | — | ✓ dashboard | ✓ boot crash | ✓ (2019) Access |
| **၅။ Recovery ကို မစမ်းဖူး / ထင်တာထက် ကြာ** | ✓ rollback ပိုဆိုး | ✓ restore | ✓ restart | ✓ manual | ✓ bypass |
| **၆။ "ဒါ code မဟုတ်ဘူး/ ငါတို့ ဟာ" — ယုံကြည်လွန်း** | ✓ flag | — | ✓ playbook | ✓ content | ✓ rule/config |

ဒီ ခြောက်ခုက ဒီစာအုပ်ရဲ့ အဓိက သင်ခန်းစာတွေကို အကျဉ်းချုပ်ပါတယ် —

1. **Production ကို ပြောင်းရင် progressive** — code, config, data, flag, capacity အကုန် (အခန်း ၂၉)
2. **"ရှိကြောင်း" ကို monitor** — fail notification ကို မစောင့်နဲ့၊ layer ကိုယ်တိုင် အလုပ်လုပ်ကြောင်း စစ် (အခန်း ၂၈, ၃၄)
3. **Tool မှာ limit** — လူ မှားရင်တောင် ဆိုးကျိုး ကန့်သတ် (အခန်း ၁၇, ၃၉)
4. **Recovery လမ်းကြောင်း သီးခြား** — ပျက်နေတဲ့ system ပေါ် မမှီခို (အခန်း ၃၀)
5. **Recovery ကို လေ့ကျင့်** — incident မှာ ပထမဆုံး မစမ်းနဲ့ (အခန်း ၃၁, ၃၆)
6. **ကိုယ့်ဟာ ကိုယ်လည်း မယုံ** — trust boundary (အခန်း ၂၇, ၃၂)

ပြီးတော့ — ငါးခုလုံးမှာ **"human error" တစ်ခု** ကို ရှာတွေ့နိုင်တယ် (server တစ်လုံး မကူး, primary မှာ run, typo, ...)။ ဒါပေမဲ့ remediation တွေက လူကို မပြင်ဘဲ **system** ကို ပြင်တယ် (အခန်း ၃၇)။

### 40.7 Agent ခေတ်မှာ ဒီ case တွေ

ဒီ incident တွေကို code agent နဲ့ ပြန်စဉ်းစားကြည့် —

- **Knight** — Agent က "flag နာမည် ရှိပြီးသားကို ပြန်သုံးလိုက်မယ်" လို့ ဆုံးဖြတ်နိုင်တယ် — dead code ရှိမှန်း မသိ။ Agent က context ထဲ မပါတဲ့ အရာကို မမြင် (အခန်း ၁၉)။
- **GitLab** — Agent ကို "secondary ကို rebuild လုပ်" ခိုင်းရင် environment variable မှားနေတဲ့ shell မှာ — agent က hostname ကို "သတိထားမိ" ဖို့ ပိုနည်း။ Replit 2025 (အခန်း ၃၅)။
- **S3** — Agent က playbook command ကို parameter မှားနဲ့ — လူထက် **မြန်မြန်** run။ Tool limit က ပိုအရေးကြီး။
- **CrowdStrike** — Agent ရေးတဲ့ test က wildcard case ပဲ စမ်းနိုင် — "test pass" claim (အခန်း ၂၀, ၂၄)။
- **Cloudflare** — Agent ထုတ်တဲ့ config/rule ကို "ငါတို့ pipeline က ထုတ်တာ" လို့ ယုံ — ဒါပေမဲ့ agent output ကလည်း **untrusted input** ပါ။

ပုံစံ ခြောက်ခုက agent ခေတ်မှာ **ပိုအရေးကြီး** လာတယ် — agent က လူထက် မြန်တယ်၊ ပြောင်းလဲမှု များတယ်၊ ကိုယ့် context ပြင်ပကို မမြင်ဘူး။

## မှတ်ထားရန်

- Incident တိုင်းမှာ အလွှာ အများ, အပေါက် အများ, တစ်တန်းတည်း။ "Root cause" တစ်ခု မဟုတ်။
- Knight — flag ပြန်သုံး + server တစ်လုံး လွတ် + review မရှိ + alert ၉၇ + rollback ပိုဆိုး။
- GitLab — backup ငါးမျိုး, အသံတိတ် fail, ကံကောင်းလို့ snapshot။
- S3 — typo + tool limit မရှိ + dashboard မှီခို။ Fix = engineering control။
- CrowdStrike — ၂၁ vs ၂၀, validator pass, wildcard test, တစ်ပြိုင်နက် ဖြန့်။
- Cloudflare — ကိုယ်ထုတ်တာ ကိုယ်ယုံ, staged rollout ကျော်, recovery tool မှီခို။
- ပုံစံ ခြောက်ခု — တစ်ပြိုင်နက်, အသံတိတ်, limit မရှိ, recovery မှီခို, recovery မစမ်း, ယုံလွန်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. §40.6 ပုံစံ ခြောက်ခုကို ကိုယ့် system နဲ့ စစ်ပါ။ တစ်ခုချင်း — "ငါ့ system မှာ ဒီလို ဖြစ်နိုင်လား"။
2. Case ငါးခုထဲက တစ်ခုရဲ့ မူရင်း postmortem ကို အပြည့် ဖတ်ပါ (Sources)။ ဒီအခန်းမှာ မပါတဲ့ အချက် ဘာတွေ့လဲ။
3. ကိုယ့် system ရဲ့ "recovery tool" (dashboard, kill switch, deploy tool, status page) တွေ စာရင်းလုပ်ပြီး တစ်ခုချင်း ဘာပေါ် မှီခိုလဲ ရေးပါ။

## Sources

- US SEC (2013). [Order Instituting Proceedings — Knight Capital Americas LLC (Release No. 34-70694)](https://www.sec.gov/litigation/admin/2013/34-70694.pdf).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
- Amazon Web Services (2017). [Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/41926/).
- CrowdStrike (2024). [Channel File 291 Incident Root Cause Analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf).
- Weston, D. (2024). [Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/). Microsoft.
- Graham-Cumming, J. (2019). [Details of the Cloudflare outage on July 2, 2019](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/).
- Prince, M. (2025). [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/).
