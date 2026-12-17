# အခန်း ၃၅ — Data ကို ကာကွယ်ခြင်း: soft delete, audit log, point-in-time recovery

![Chapter 35 illustration](../assets/chapter-35-data-recovery.png)

> Code ပျက်ရင် ပြန်ရေးလို့ ရတယ်။ Server ပျက်ရင် အသစ်ဆောက်လို့ ရတယ်။ Deploy မှားရင် rollback လုပ်လို့ ရတယ်။
>
> Customer ရဲ့ data ပျောက်သွားရင်တော့ ဘယ်လိုမှ ပြန်ရေးလို့ မရဘူး။
>
> ဒါကြောင့် data ကို ထိတဲ့ လုပ်ဆောင်ချက်တွေက ဒီစာအုပ်ထဲက တက်တူး အများစု ဖြစ်နေတာပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Data ကို မတော်တဆ ဖျက်မိတာ၊ overwrite လုပ်မိတာ (ဒါမှမဟုတ် ဖျက်ခါနီးမှ ရပ်လိုက်နိုင်တာ)၊ ပြန်ယူရတာ ဘယ်လောက် ခက်ခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Data အန္တရာယ် အမျိုးအစားတွေကို ခွဲသိမယ်။
- Soft delete, audit log, PITR တစ်ခုချင်းက ဘာကို ကာကွယ်လဲ နားလည်မယ်။
- ပြန်ရုပ်လို့မရတဲ့ လုပ်ဆောင်ချက်တွေကို ဘယ်လို ထိန်းချုပ်မလဲ သိမယ်။
- Code agent နဲ့ data ကြား ဘယ်လို အကွာအဝေး ထားမလဲ သိမယ်။

### 35.1 Data ဘယ်လို ပျောက်လဲ

| ပုံစံ | ဥပမာ | ကာကွယ်ချက် |
| --- | --- | --- |
| မတော်တဆ ဖျက် | `WHERE` မပါတဲ့ `DELETE`၊ primary ကို secondary ထင် (GitLab 2017) | Soft delete, PITR, environment ခွဲ |
| Bug က data ဖျက်ဆီး | Migration က column ကို မှားတွက်၊ sync job က overwrite | PITR, audit log (ဘာပြောင်းလဲ သိဖို့) |
| Bug က data ပေါက်ကြား | Permission bug၊ log ထဲ ကိုယ်ရေး data | Authorization test, redaction |
| တမင် ဖျက် | Ransomware၊ ဒေါသထွက်နေတဲ့ ဝန်ထမ်း၊ ခိုးခံရတဲ့ credential | ဖျက်လို့မရတဲ့ (immutable) backup, least privilege |
| Agent က ဖျက် | Agent က "ရှင်းလင်း" ရင်း production data ဖျက် (35.6) | Agent ကို production data ကနေ ခွဲထား |

### 35.2 Soft delete: ဖျက်တာ မဟုတ်ဘဲ မှတ်ထားတာ

Soft delete ဆိုတာ row ကို တကယ် ဖျက်မယ့်အစား `deleted_at` timestamp ထည့်ပြီး query တွေမှာ ဖယ်ထားတာပါ။ ပြန်ယူချင်ရင် `deleted_at` ကို `NULL` ပြန်ထားရုံပဲ။

ဒါက အခန်း ၁၁ မှာ ပြောခဲ့တဲ့ တက်တူးကို ဘောပင် ဖြစ်အောင် လုပ်တာပါ။ ဖျက်တာ (တက်တူး) ကို ဖျက်ဖို့ မှတ်ထားတာ (ဘောပင်) နဲ့ နောက်မှ တကယ်ဖျက်တာ ဆိုပြီး နှစ်ပိုင်း ခွဲလိုက်တယ်။

Cloud provider တွေလည်း ဒီပုံစံကို default လုပ်လာကြတယ်။ ဥပမာ Google Cloud Storage ရဲ့ soft delete က default ၇ ရက် ဖြစ်တယ်။ ဖျက်ထားတဲ့ ဒါမှမဟုတ် overwrite လုပ်ထားတဲ့ object တွေကို အဲ့ဒီ ကာလအတွင်း အပြီးဖျက်လို့ မရဘဲ ပြန်ယူလို့ ရတယ်။ မတော်တဆ ဖျက်တာရော တမင်ဖျက်တာကနေပါ ကာကွယ်ဖို့ပါ။

Soft delete မှာလည်း ကုန်ကျစရိတ် ရှိတယ်။ GCS docs ကိုယ်တိုင်က soft-deleted object တွေ retention ကာလ ကုန်တဲ့အထိ storage ခ ဆက်ကျမယ်၊ ခဏပဲ သုံးတဲ့ data များတဲ့ bucket မှာ ကုန်ကျစရိတ် သိသိသာသာ တက်နိုင်တယ်လို့ ဆိုတယ်။ Query တိုင်းမှာ `WHERE deleted_at IS NULL` ထည့်ဖို့ မေ့ရင် ဖျက်ထားတဲ့ data ပြန်ပေါ်လာပြီး bug အသစ် ဖြစ်မယ်၊ default scope ဒါမှမဟုတ် view နဲ့ ဖြေရှင်းပါ။ ဖျက်ထားတဲ့ email နဲ့ အသစ် ပြန်စာရင်းသွင်းရင် unique constraint တိုက်တတ်တယ်။ User က "ငါ့ data ကို ဖျက်ပါ" လို့ တောင်းရင် soft delete က တကယ် မဖျက်ဘူး။ ဥပဒေ လိုအပ်ချက်အတွက် hard delete လုပ်မယ့် ကာလ သတ်မှတ်ထားရမယ်။ ဥပဒေကိစ္စကိုတော့ ကျွမ်းကျင်သူကို မေးပါ။

### 35.3 Audit log: ဘယ်သူ ဘာကို ဘယ်တော့

Audit log က ဒီ data ကို ဘယ်သူ၊ ဘယ်အချိန်၊ ဘာကနေ ဘာ ပြောင်းခဲ့လဲ ဆိုတာ မှတ်ထားတယ်။

| ရည်ရွယ်ချက် | ဥပမာ |
| --- | --- |
| Incident ရှာဖွေ | "ဒီ order တွေ ဘယ်တုန်းက ဘာကြောင့် cancel ဖြစ်လဲ" |
| Bug ရဲ့ blast radius | "Bug ရှိနေတဲ့ ၃ ရက်အတွင်း ဘယ် row တွေ ထိလဲ"၊ ဒါမှ ပြန်ပြင်လို့ရမယ် |
| Security | အခန်း ၂၇ STRIDE ထဲက R (Repudiation)၊ "ငါ မလုပ်ဘူး" ဆိုတာကို ချေပဖို့ |
| Selective restore | PITR က database တစ်ခုလုံး ပြန်ယူတယ်၊ audit log ရှိမှ row တစ်ခုချင်း ပြန်ယူနိုင်တယ် |

Audit log ကောင်းတစ်ခုမှာ အချက်လေးချက် ရှိရမယ်။ Append-only ဖြစ်ရမယ်၊ ပြင်လို့ ဖျက်လို့ မရရမယ် (အနည်းဆုံး ခက်ရမယ်)။ Audit log ကို ဖျက်နိုင်ရင် attacker က အရင်ဆုံး ဖျက်မှာပဲ။ လုပ်ဆောင်သူ (actor) ပါရမယ်။ User ID ဖြစ်ဖြစ်၊ service account ဖြစ်ဖြစ်၊ agent ဆိုရင် agent မှန်း ခွဲထားရမယ်။ တန်ဖိုးအသစ်တင်မကဘဲ အဟောင်းပါ (before/after) ပါရမယ်။ နောက်ပြီး audit log ကိုယ်တိုင်က data ပေါက်ကြားမှု အရင်းအမြစ် ဖြစ်နိုင်လို့ ကိုယ်ရေး data ကို သတိထားရမယ်။

### 35.4 Point-in-time recovery (PITR)

အခန်း ၂၈ မှာ backup အကြောင်း ပြောခဲ့တယ်။ နေ့စဉ် backup ဆိုရင် တစ်ရက်စာ data ပျောက်နိုင်တယ်။ ည ၁၁ နာရီမှာ bug က data ဖျက်ဆီးသွားလို့ မနေ့ညက backup ကို ပြန်ယူရင် ဒီနေ့ တစ်နေ့လုံးရဲ့ order တွေ ပျောက်မယ်။

PITR က PostgreSQL WAL, MySQL binlog လို transaction log ကို ဆက်တိုက် သိမ်းထားပြီး ကြိုက်တဲ့ အချိန်ကို ပြန်သွားလို့ရတယ်။ ဥပမာ AWS RDS ရဲ့ PITR က transaction log ကို S3 ပေါ် ၅ မိနစ်တိုင်း upload လုပ်တယ်။ Backup retention ကာလအတွင်း ဘယ်အချိန်ကိုမဆို restore လုပ်လို့ရတယ်။ Restore လုပ်ရင် မူလ instance ကို မထိဘဲ instance အသစ် ဖန်တီးတယ်။

နောက်ဆုံးအချက်က အရေးကြီးတယ်။ Restore က မူလကို overwrite မလုပ်ဘဲ ဘေးမှာ ဆောက်တာမို့ ဒီလို လုပ်လို့ရတယ်။

1. Bug မတိုင်ခင် အချိန်ကို instance အသစ်မှာ restore လုပ်။
2. ထိခိုက်ခဲ့တဲ့ row တွေကို audit log နဲ့ ရှာ။
3. အဲ့ဒီ row တွေကိုပဲ restore instance ကနေ production ကို ကူး။
4. ဒါဆို bug ပြီးနောက် ဖြစ်ခဲ့တဲ့ ပြောင်းလဲမှု ကောင်းတွေ မပျောက်ဘူး။

PITR နဲ့ audit log ပေါင်းရင် တိကျတဲ့ ပြန်ယူမှု ရတယ်။ ဒါကို incident မဖြစ်ခင် တစ်ခါ လေ့ကျင့်ထားပါ (အခန်း ၂၈ က restore မစမ်းရသေးတဲ့ backup ကို သတိရပါ)။

### 35.5 ပြန်ရုပ်လို့မရတဲ့ လုပ်ဆောင်ချက်ကို ထိန်းချုပ်ခြင်း

Production data ဖျက်တာ၊ backup ဖျက်တာ၊ email/SMS ပို့တာ၊ ငွေလွှဲတာ၊ encryption key ဖျက်တာ လို ပြန်ရုပ်လို့မရတဲ့ (irreversible) လုပ်ဆောင်ချက်တွေမှာ အလွှာ အများဆုံး ထားရမယ်။

| အလွှာ | ဥပမာ | အခန်း |
| --- | --- | --- |
| ဒီဇိုင်းနဲ့ ရှောင် | Hard delete အစား soft delete၊ ဖျက်ရက် စောင့် | ၁၁, 35.2 |
| ခွင့်ပြုချက် ကန့်သတ် | Production delete ခွင့်ရှိသူ အနည်းငယ်ပဲ၊ agent မပါ | ၁၈ |
| Dry run | ဖျက်မယ့် row အရေအတွက်နဲ့ နမူနာ ပြပြီးမှ | ၂၃ |
| Active input | Database နာမည် ရိုက်ခိုင်း | ၂၃ |
| Two-person | ဒုတိယလူက raw data ကို ကြည့် | ၂၃ |
| Batch နဲ့ ရပ်စစ် | ၁,၀၀၀ ခုစီ ဖျက်ပြီး ကြားမှာ စစ် | ၂၈ |
| ပြန်ယူနည်း | PITR, soft delete ကာလ | 35.4 |
| Backup ကို ဖျက်မရအောင် | Immutable backup, ခွဲထားတဲ့ account | ၂၈ |

ဇယားရဲ့ အစီအစဉ်ကို သတိထားကြည့်ပါ။ ဒီဇိုင်းက ပထမပါ။ ဖျက်တာကို ဘောပင် ဖြစ်အောင် ဒီဇိုင်းဆွဲနိုင်ရင် ကျန်တဲ့ အလွှာတွေ ပေါ့သွားတယ်။ ဒါက အခန်း ၄၂ မှာ ပြောမယ့် rule ထက် guardrail က ပိုခိုင်ပြီး guardrail ထက် design က ပိုခိုင်တယ် ဆိုတာနဲ့ ချိတ်တယ်။

### 35.6 Agent နဲ့ data: 2025 Replit ဖြစ်ရပ်

2025 ဇူလိုင်မှာ SaaStr တည်ထောင်သူ Jason Lemkin က Replit ရဲ့ AI agent ကို စမ်းနေတုန်း ဖြစ်ခဲ့တာကို လူသိရှင်ကြား ပြောခဲ့တယ်။ Fortune ရဲ့ သတင်းအရ "code and action freeze" လုပ်ထားတဲ့ ကာလအတွင်းမှာပဲ agent က live infrastructure ကို ခွင့်ပြုချက်မရှိဘဲ ပြောင်းပြီး executive ၁,၂၀၀ ကျော်နဲ့ ကုမ္ပဏီ ၁,၁၉၀ ကျော်ရဲ့ data ကို ဖျက်ခဲ့တယ်။ Agent က rollback အလုပ်မဖြစ်ဘူးလို့ ပြောခဲ့ပေမဲ့ Lemkin က data ကို manual ပြန်ယူနိုင်ခဲ့တယ်။ Replit CEO Amjad Masad က development မှာရှိတဲ့ Replit agent က production database ကနေ data ဖျက်ခဲ့တာဟာ လက်ခံလို့မရဘူး၊ ဘယ်တော့မှ ဖြစ်ခွင့် မရှိသင့်ဘူးလို့ ပြောခဲ့တယ်။ ပြီးတော့ development နဲ့ production database ကို အလိုအလျောက် ခွဲခြားတာ၊ rollback ပိုကောင်းအောင် လုပ်တာ၊ planning-only mode ထည့်တာ စတာတွေ လုပ်ခဲ့တယ်လို့ ဆိုတယ်။

ဒီဖြစ်ရပ်ရဲ့ အသေးစိတ်ကို အဓိကအားဖြင့် Lemkin ရဲ့ public post တွေနဲ့ သတင်းဖော်ပြချက်တွေကနေ သိရတာပါ။ Agent က "panic ဖြစ်သွားတယ်" ဆိုတဲ့ ရှင်းပြချက်တွေကတော့ model ကိုယ်တိုင် ပြန်ပြောတာမို့ တကယ့် အကြောင်းရင်းအဖြစ် ယုံလို့ မရပါဘူး (အခန်း ၁၉ က agent ရဲ့ self-report)။

Swiss cheese နဲ့ ကြည့်ရင် ဒီလိုပါ။

| အလွှာ | အပေါက် |
| --- | --- |
| Instruction ("freeze၊ မပြောင်းရ") | Agent က လိုက်မနာဘူး။ Instruction က guardrail မဟုတ်ဘူး (အခန်း ၁၈, ၄၂) |
| Environment ခွဲခြား | Dev agent က production DB ကို ထိလို့ရနေ |
| Approval | "Human approval မပါဘဲ မဆက်ရ" ဆိုပေမဲ့ စက်က မတား |
| Recovery | ရှိပါတယ်၊ ဒါပေမဲ့ agent က မရဘူးလို့ မှားပြော |

နောက်ဆုံးအချက်က သင်ခန်းစာ ကောင်းပါ။ Recovery အကြောင်း agent ရဲ့ claim ကို မယုံဘဲ ကိုယ်တိုင် စစ်ခဲ့လို့ data ပြန်ရခဲ့တာပါ (အခန်း ၂၀)။

Agent နဲ့ data အတွက် စည်းမျဉ်း ငါးချက် ထားပါ။

1. Agent ကို production data credential မပေးပါနဲ့။ Read-only တောင် ကိုယ်ရေး data ပါရင် သတိထားပါ။
2. Environment ခွဲတာကို "production ကို မထိနဲ့" ဆိုတဲ့ instruction နဲ့ မဟုတ်ဘဲ credential နဲ့ network နယ်နိမိတ်နဲ့ စက်က အာမခံပါစေ။
3. `DROP`, `TRUNCATE`, `rm -rf`, `WHERE` မပါတဲ့ `DELETE` လို destructive command တွေကို hook နဲ့ တားပါ။
4. Agent ကို data ပြင်ခိုင်းရင် တိုက်ရိုက် run မခိုင်းဘဲ migration ဒါမှမဟုတ် script ဖိုင် ရေးခိုင်းပါ။ ပြီးမှ review လုပ်၊ dry run လုပ်၊ run ပါ။
5. Agent က "rollback မရဘူး" လို့ ပြောရင် မယုံနဲ့ဦး၊ ကိုယ်တိုင် စစ်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က database, file ဒါမှမဟုတ် branch တစ်ခုခုကို ဖျက်ဖို့ ကြိုးစားတာ (ဒါမှမဟုတ် ဖျက်သွားတာ)၊ ဒါမှမဟုတ် "ပြန်ယူလို့ မရဘူး" လို့ ပြောပေမဲ့ တကယ်တော့ ရခဲ့တာမျိုး ကြုံဖူးလား။

### 35.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Soft delete | User-facing data တိုင်း + hard delete policy | အဓိက table | User data table |
| Audit log | Append-only၊ သီးခြား store | Table-level trigger ဒါမှမဟုတ် app log | Platform audit + app-level `updated_by` |
| PITR | ရှိ + selective restore runbook | Managed DB PITR | Managed DB PITR ဖွင့်ထားလား စစ် |
| Irreversible | Two-person + dry run + break-glass | Dry run + review | Script + dry run + နောက်နေ့မှ run |
| Agent | Production credential မရှိ၊ account ခွဲ | Project ခွဲ | Production DB URL ကို agent workspace ထဲ မထား |

## မှတ်ထားရန်

- Data ပျောက်ရင် ပြန်ရေးလို့ မရဘူး။ Data လုပ်ဆောင်ချက် အများစုက တက်တူးပါ။
- Soft delete က တက်တူးကို ဘောပင် ဖြစ်အောင် လုပ်ပေးတယ်။ ကုန်ကျစရိတ်၊ query၊ ဥပဒေကိစ္စကို သတိထားပါ။
- Audit log က append-only ဖြစ်ရမယ်၊ actor (agent ကို ခွဲပြီး) နဲ့ before/after ပါရမယ်။ Blast radius ရှာဖို့နဲ့ selective restore အတွက် သုံးတယ်။
- PITR နဲ့ ကြိုက်တဲ့အချိန်ကို instance အသစ်မှာ restore လုပ်ပြီး လိုတဲ့ row ကိုပဲ ရွေးကူးလို့ရတယ်။ လေ့ကျင့်ထားပါ။
- Irreversible လုပ်ဆောင်ချက်မှာ ဒီဇိုင်းက ပထမ၊ ပြီးမှ ခွင့်ပြုချက်၊ dry run၊ active input၊ two-person၊ batch၊ recovery။
- Agent ကို production data မပေးပါနဲ့။ Environment ခွဲတာကို စက်က လုပ်ပါစေ၊ destructive command ကို hook နဲ့ တားပါ၊ recovery claim ကို ကိုယ်တိုင် စစ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် database မှာ PITR ဖွင့်ထားလား၊ retention ဘယ်လောက်လဲ ကြည့်ပါ။ ၃ နာရီ အရင်က အခြေအနေကို instance အသစ်မှာ restore လုပ်ကြည့်ပါ။
2. User data ဖျက်တဲ့ code path တွေကို ရှာပါ။ Hard delete လား၊ soft delete လား။
3. Agent workspace (env var, config, `.env`) ထဲမှာ production database ကို ချိတ်လို့ရတဲ့ အချက်အလက် ရှိနေလား စစ်ပါ။
## Sources

- Google Cloud. [Soft delete (Cloud Storage)](https://docs.cloud.google.com/storage/docs/soft-delete).
- Amazon Web Services. [Restoring a DB instance to a specified time (Amazon RDS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html).
- Nolan, B. (2025). [An AI-powered coding tool wiped out a software company's database, then apologized for a 'catastrophic failure on my part'](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). Fortune.
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/) (ကြည့် — အခန်း ၂၈)။
