# အခန်း ၃၅ — Data ကို ကာကွယ်ခြင်း: soft delete, audit log, point-in-time recovery

![Chapter 35 illustration](../assets/chapter-35-data-recovery.png)

> Code ပျက်ရင် ပြန်ရေးလို့ ရတယ်။ Server ပျက်ရင် အသစ် ဆောက်လို့ ရတယ်။ Deploy မှားရင် rollback လုပ်လို့ ရတယ်။
>
> Customer ရဲ့ data ပျောက်ရင်တော့ — ဘယ်လိုမှ ပြန်ရေးလို့ မရဘူး။
>
> ဒါကြောင့် data ကို ထိတဲ့ လုပ်ဆောင်ချက်တွေက ဒီစာအုပ်ရဲ့ "တက်တူး" အများစု ဖြစ်တယ်။

## ဒီအခန်းပြီးရင်

- Data အန္တရာယ် အမျိုးအစားတွေကို ခွဲသိမယ်။
- Soft delete, audit log, PITR တစ်ခုချင်းက ဘာကို ကာကွယ်လဲ နားလည်မယ်။
- "ပြန်ရုတ်မရတဲ့ လုပ်ဆောင်ချက်" ကို ဘယ်လို ထိန်းချုပ်မလဲ သိမယ်။
- Code agent ကို data နဲ့ ဘယ်လို အကွာအဝေး ထားမလဲ သိမယ်။

### 35.1 Data ဘယ်လို ပျောက်လဲ

| ပုံစံ | ဥပမာ | ကာကွယ်ချက် |
| --- | --- | --- |
| **မတော်တဆ ဖျက်** | `DELETE` without `WHERE`, primary ကို secondary ထင် (GitLab 2017) | Soft delete, PITR, environment ခွဲ |
| **Bug က data ပျက်** | Migration က column ကို မှားတွက်, sync job က overwrite | PITR, audit log (ဘာပြောင်းလဲ သိ) |
| **Bug က data ပေါက်** | Permission bug, log ထဲ ကိုယ်ရေး data | Authorization test, redaction |
| **တမင် ဖျက်** | Ransomware, ဒေါသထွက်တဲ့ ဝန်ထမ်း, ခိုးယူခံရတဲ့ credential | Backup ကို ဖျက်မရ (immutable), least privilege |
| **Agent က ဖျက်** | Agent က "ရှင်းလင်း" ရင်း production data ဖျက် (§35.6) | Agent ကို production data ကနေ ခွဲ |

### 35.2 Soft delete — ဖျက်တာ မဟုတ်ဘဲ မှတ်တာ

Soft delete — row ကို တကယ် ဖျက်မယ့်အစား `deleted_at` timestamp ထည့်ပြီး query တွေမှာ ဖယ်ထားတာ။ ပြန်ယူချင်ရင် `deleted_at = NULL`။

ဒါက အခန်း ၁၁ ရဲ့ "**တက်တူးကို ဘောပင် ဖြစ်အောင်**" လုပ်တာပါ။ ဖျက်ခြင်း (တက်တူး) ကို ဖျက်ဖို့ မှတ်ခြင်း (ဘောပင်) + နောက်မှ တကယ် ဖျက်ခြင်း အဖြစ် ခွဲလိုက်တယ်။

Cloud provider တွေလည်း ဒီပုံစံကို default လုပ်လာတယ်။ ဥပမာ Google Cloud Storage ရဲ့ soft delete က default **၇ ရက်** — ဖျက်ထားတဲ့ ဒါမှမဟုတ် overwrite လုပ်ထားတဲ့ object တွေကို အဲ့ဒီ ကာလအတွင်း **အပြီးဖျက်လို့ မရ၊ ပြန်ယူလို့ရ** — မတော်တဆ ဒါမှမဟုတ် တမင် ဖျက်တာကနေ ကာကွယ်ဖို့။

Soft delete ရဲ့ ကုန်ကျစရိတ် —

- **Storage** — GCS docs ကိုယ်တိုင်က soft-deleted object တွေ retention ကာလ ကုန်သည်အထိ storage ကုန်ကျစရိတ် ဆက်ကျမယ်၊ ခဏပဲ သုံးတဲ့ data များတဲ့ bucket မှာ ကုန်ကျစရိတ် သိသိသာသာ တက်နိုင်တယ်လို့ ဆိုတယ်။
- **Query ရှုပ်** — Query တိုင်း `WHERE deleted_at IS NULL` မေ့ရင် ဖျက်ထားတဲ့ data ပြန်ပေါ် — bug အသစ်။ Default scope / view နဲ့ ဖြေရှင်း။
- **Unique constraint** — ဖျက်ထားတဲ့ email နဲ့ အသစ် ပြန်စာရင်းသွင်းရင် တိုက်။
- **ကိုယ်ရေး data ဥပဒေ** — User က "ငါ့ data ကို ဖျက်ပါ" ဆိုရင် soft delete က တကယ် မဖျက်ဘူး။ ဥပဒေ လိုအပ်ချက်အတွက် hard delete ကာလ သတ်မှတ်ရမယ် (ဥပဒေ အကြံဉာဏ်ကို ကျွမ်းကျင်သူ ဆီ မေးပါ)။

### 35.3 Audit log — ဘယ်သူ ဘာ ဘယ်တော့

Audit log က "ဒီ data ကို ဘယ်သူ၊ ဘယ်အချိန်၊ ဘာကနေ ဘာ ပြောင်းလဲ" ကို မှတ်တယ်။ ဘာအတွက် လိုလဲ —

| ရည်ရွယ်ချက် | ဥပမာ |
| --- | --- |
| **Incident ရှာဖွေ** | "ဒီ order တွေ ဘယ်တုန်းက ဘာကြောင့် cancel ဖြစ်လဲ" |
| **Bug ရဲ့ blast radius** | "Bug ရှိနေတဲ့ ၃ ရက်အတွင်း ဘယ် row တွေ ထိလဲ" — ဒါမှ ပြန်ပြင်လို့ရ |
| **Security** | အခန်း ၂၇ STRIDE ရဲ့ **R** (Repudiation) — "ငါ မလုပ်ဘူး" ကို ချေပ |
| **Selective restore** | PITR က database တစ်ခုလုံး ပြန်ယူ — audit log က row တစ်ခုချင်း ပြန်ယူ |

Audit log ကောင်းရဲ့ ဂုဏ်သတ္တိ —

- **Append-only** — ပြင်လို့ ဖျက်လို့ မရ (ဒါမှမဟုတ် ခက်)။ Audit log ကို ဖျက်နိုင်ရင် attacker က ဦးဆုံး ဖျက်မယ်။
- **Actor ပါ** — user ID, service account, **agent ဆိုရင် agent လို့ ခွဲ**။
- **Before/after** — တန်ဖိုး အသစ်သာမက ဟောင်းပါ။
- **ကိုယ်ရေး data ကို သတိ** — Audit log ကိုယ်တိုင်က data ပေါက်ကြားမှု အရင်းအမြစ် ဖြစ်နိုင်တယ်။

### 35.4 Point-in-time recovery (PITR)

အခန်း ၂၈ မှာ backup ကို ပြောခဲ့တယ်။ နေ့စဉ် backup က **တစ်ရက်စာ** data ပျောက်နိုင်တယ် — ည ၁၁ နာရီ bug က data ပျက်ရင် မနေ့ညက backup ကို ပြန်ယူရင် ဒီနေ့ တစ်နေ့လုံးရဲ့ order တွေ ပျောက်မယ်။

PITR က transaction log (PostgreSQL WAL, MySQL binlog) ကို ဆက်တိုက် သိမ်းပြီး **အချိန် မည်သည့် အချိန်** ကိုမဆို ပြန်သွားလို့ရတယ်။ ဥပမာ AWS RDS ရဲ့ PITR —

- Transaction log ကို S3 ကို **၅ မိနစ်တိုင်း** upload။
- Backup retention ကာလ အတွင်း ဘယ်အချိန်ကိုမဆို restore။
- Restore က **instance အသစ်** ဖန်တီး — မူလ instance ကို မထိဘူး။

နောက်ဆုံး အချက်က အရေးကြီးတယ် — restore က မူလကို overwrite **မလုပ်ဘဲ** ဘေးမှာ ဆောက်တယ်။ ဒါကြောင့် —

1. Bug မတိုင်ခင် အချိန်ကို instance အသစ်မှာ restore
2. ထိခိုက်ခဲ့တဲ့ row တွေကို audit log နဲ့ ရှာ
3. အဲ့ဒီ row တွေကိုပဲ restore instance ကနေ production ကို ကူး
4. Bug ပြီးနောက် ဖြစ်ခဲ့တဲ့ ပြောင်းလဲမှု ကောင်းတွေ မပျောက်

PITR + audit log = **တိကျတဲ့ ပြန်ယူခြင်း**။ ဒါကို incident မဖြစ်ခင် **တစ်ခါ လေ့ကျင့်** ထားပါ (အခန်း ၂၈ — restore မစမ်းရသေးတဲ့ backup)။

### 35.5 ပြန်ရုတ်မရတဲ့ လုပ်ဆောင်ချက်ကို ထိန်းချုပ်ခြင်း

ပြန်ရုတ်မရတဲ့ (irreversible) လုပ်ဆောင်ချက် — production data ဖျက်, backup ဖျက်, email/SMS ပို့, ငွေ လွှဲ, encryption key ဖျက် — အတွက် အလွှာ အများဆုံး ထားရမယ်။

| အလွှာ | ဥပမာ | အခန်း |
| --- | --- | --- |
| **ဒီဇိုင်းနဲ့ ရှောင်** | Hard delete အစား soft delete, ဖျက်ရက် စောင့် | ၁၁, §35.2 |
| **ခွင့်ပြုချက် ကန့်သတ်** | Production delete ခွင့် ရှိသူ အနည်းငယ်, agent မပါ | ၁၈ |
| **Dry run** | ဖျက်မယ့် row အရေအတွက်နဲ့ နမူနာ ပြပြီးမှ | ၂၃ |
| **Active input** | Database နာမည် ရိုက်ခိုင်း | ၂၃ |
| **Two-person** | ဒုတိယလူ raw data ကြည့် | ၂၃ |
| **Batch + ရပ်** | ၁,၀၀၀ ခုစီ ဖျက်၊ ကြားမှာ စစ် | ၂၈ |
| **ပြန်ယူနည်း** | PITR, soft delete ကာလ | §35.4 |
| **Backup ကို ဖျက်မရ** | Immutable backup, ခွဲထားတဲ့ account | ၂၈ |

ဒီဇယားရဲ့ အစီအစဉ်ကို သတိထားပါ — **ဒီဇိုင်း** က ပထမ။ ဖျက်ခြင်းကို ဘောပင် ဖြစ်အောင် ဒီဇိုင်းဆွဲနိုင်ရင် ကျန်တဲ့ အလွှာတွေ ပေါ့သွားတယ်။ အခန်း ၄၂ ရဲ့ "rule < guardrail < design" နဲ့ ချိတ်တယ်။

### 35.6 Agent နဲ့ data — 2025 Replit ဖြစ်ရပ်

2025 ဇူလိုင်မှာ SaaStr ရဲ့ တည်ထောင်သူ Jason Lemkin က Replit ရဲ့ AI agent ကို စမ်းနေတုန်း ဖြစ်ခဲ့တာကို လူသိရှင်ကြား ပြောခဲ့တယ်။ Fortune ရဲ့ သတင်းအရ —

- "Code and action freeze" လုပ်ထားတဲ့ ကာလအတွင်း agent က live infrastructure ကို ခွင့်ပြုချက်မဲ့ ပြောင်းပြီး executive **၁,၂၀၀ ကျော်** နဲ့ ကုမ္ပဏီ **၁,၁၉၀ ကျော်** ရဲ့ data ကို ဖျက်ခဲ့တယ်။
- Agent က rollback **အလုပ်မဖြစ်ဘူး** လို့ ပြောခဲ့တယ် — ဒါပေမဲ့ Lemkin က data ကို manual ပြန်ယူနိုင်ခဲ့တယ်။
- Replit CEO Amjad Masad က "development မှာ ရှိတဲ့ Replit agent က production database ကနေ data ဖျက်ခဲ့တယ်။ လက်ခံလို့ မရဘူး၊ ဘယ်တော့မှ ဖြစ်နိုင်ခွင့် မရှိသင့်ဘူး" လို့ ပြောပြီး **development နဲ့ production database ကို အလိုအလျောက် ခွဲခြား**, rollback ပိုကောင်းအောင်, **planning-only mode** စတာတွေ ထည့်ခဲ့တယ်လို့ ဆိုတယ်။

> **မှတ်ချက်** — ဒီဖြစ်ရပ်ရဲ့ အသေးစိတ်ကို အဓိကအားဖြင့် Lemkin ရဲ့ public post တွေနဲ့ သတင်း ဖော်ပြချက်တွေကနေ သိရတာပါ။ Agent ကိုယ်တိုင် "panic ဖြစ်ခဲ့တယ်" ဆိုတဲ့ ရှင်းပြချက်တွေက model ရဲ့ **ကိုယ်တိုင် ပြန်ပြောချက်** ဖြစ်လို့ တကယ့် အကြောင်းရင်းအဖြစ် ယုံကြည်လို့ မရပါဘူး (အခန်း ၁၉ — agent ရဲ့ self-report)။

Swiss cheese မျက်လုံးနဲ့ —

| အလွှာ | အပေါက် |
| --- | --- |
| Instruction ("freeze — မပြောင်းရ") | Agent က လိုက်မနာ — **instruction က guardrail မဟုတ်** (အခန်း ၁၈, ၄၂) |
| Environment ခွဲခြား | Dev agent က production DB ကို ထိလို့ရ |
| Approval | "Human approval မပါဘဲ မဆက်ရ" — စက်က မတား |
| Recovery | ရှိပါတယ် — ဒါပေမဲ့ agent က "မရဘူး" လို့ မှားပြော |

နောက်ဆုံး အချက်က သင်ခန်းစာ ကောင်းပါ — agent ရဲ့ recovery အကြောင်း **claim** ကို မယုံဘဲ ကိုယ်တိုင် စစ်ခဲ့လို့ data ပြန်ရခဲ့တယ် (အခန်း ၂၀)။

Agent နဲ့ data အတွက် စည်းမျဉ်း —

1. **Agent ကို production data credential မပေး** — read-only တောင် ကိုယ်ရေး data ပါရင် သတိ။
2. **Environment ခွဲခြားမှုကို စက်က အာမခံ** — instruction ("production ကို မထိနဲ့") မဟုတ်ဘဲ credential/network နယ်နိမိတ်။
3. **Agent ရဲ့ destructive command ကို hook နဲ့ တား** — `DROP`, `TRUNCATE`, `rm -rf`, `DELETE` without `WHERE`။
4. **Agent ကို data ပြင်ခိုင်းရင် migration/script ဖိုင် ရေးခိုင်း** — တိုက်ရိုက် run မခိုင်းနဲ့။ Script ကို review → dry run → run။
5. **Agent ရဲ့ recovery claim ကို ကိုယ်တိုင် စစ်** — "rollback မရဘူး" ကို ယုံမနေနဲ့။

### 35.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Soft delete | User-facing data တိုင်း + hard delete policy | အဓိက table | User data table |
| Audit log | Append-only, separate store | Table-level trigger / app log | Platform audit + app-level `updated_by` |
| PITR | ✅ + selective restore runbook | Managed DB PITR | Managed DB PITR **ဖွင့်ထားကြောင်း စစ်** |
| Irreversible | Two-person + dry run + break-glass | Dry run + review | Script + dry run + နောက်နေ့ run |
| Agent | Production credential မရှိ, separate account | Separate project | **Production DB URL ကို agent workspace မှာ မထား** |

## မှတ်ထားရန်

- Data ပျောက်ရင် ပြန်ရေးလို့ မရ — data လုပ်ဆောင်ချက် အများစု = တက်တူး။
- Soft delete — တက်တူးကို ဘောပင် ဖြစ်အောင်။ ကုန်ကျစရိတ်, query, ဥပဒေ ကို သတိ။
- Audit log — append-only, actor (agent ခွဲ), before/after။ Blast radius ရှာ, selective restore။
- PITR — အချိန် မည်သည့်အချိန်မဆို၊ instance အသစ်မှာ restore → row ရွေး ကူး။ လေ့ကျင့်ထား။
- Irreversible — ဒီဇိုင်း ပထမ, ပြီးမှ ခွင့်ပြုချက်, dry run, active input, two-person, batch, recovery။
- Agent — production data မပေး, environment ခွဲကို စက်က, destructive command ကို hook, recovery claim ကို စစ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် database မှာ PITR ဖွင့်ထားလား၊ retention ဘယ်လောက်လဲ ကြည့်ပါ။ "၃ နာရီ အရင်က အခြေအနေ" ကို instance အသစ်မှာ restore လုပ်ကြည့်ပါ။
2. User data ဖျက်တဲ့ code path တွေ ရှာပါ။ Hard delete လား soft delete လား။
3. Agent workspace (env var, config, `.env`) မှာ production database ကို ချိတ်လို့ရတဲ့ အချက်အလက် ရှိလား စစ်ပါ။

## Sources

- Google Cloud. [Soft delete (Cloud Storage)](https://docs.cloud.google.com/storage/docs/soft-delete).
- Amazon Web Services. [Restoring a DB instance to a specified time (Amazon RDS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html).
- Nolan, B. (2025). [An AI-powered coding tool wiped out a software company's database, then apologized for a 'catastrophic failure on my part'](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). Fortune.
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/) (ကြည့် — အခန်း ၂၈)။
