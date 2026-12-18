# အခန်း ၃၅ — Data ကို ကာကွယ်ခြင်း: soft delete, audit log, point-in-time recovery

![Chapter 35 illustration](../assets/chapter-35-data-recovery.png)

> Code ပျက်ရင် ပြန်ရေးလို့ ရတယ်။ Server ပျက်ရင် အသစ်ဆောက်လို့ ရတယ်။ Deploy မှားရင် rollback လုပ်လို့ ရတယ် (data နဲ့ schema က ခွင့်ပြုသရွေ့ပေါ့၊ အခန်း ၃၁.၄)။
>
> ညနေ ပစ္စည်းလာယူမယ့်သူ ဖုန်းဆက်လာတယ်။ "မနက်က Messenger မှာ မှာထားတာလေ" တဲ့။ ဆိုင်က order စာရင်း ဖွင့်ကြည့်တော့ သူ့ order မတွေ့တော့ဘူး။ Backup ဒါမှမဟုတ် တခြား မိတ္တူ မရှိရင် ဘယ်သူ ဘာမှာခဲ့လဲ ဆိုတာ ဘယ်လိုမှ ပြန်ရေးလို့ မရဘူး။
>
> ဒါကြောင့် ပြန်ယူစရာ လမ်း မရှိဘဲ data ကို ဖျက်တာ၊ overwrite လုပ်တာက ဒီစာအုပ်ထဲက တက်တူး ဖြစ်တတ်တာပါ (အခန်း ၄.၄)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Data ကို မတော်တဆ ဖျက်မိတာ၊ overwrite လုပ်မိတာ (ဒါမှမဟုတ် ဖျက်ခါနီးမှ ရပ်လိုက်နိုင်တာ)၊ ပြန်ယူရတာ ဘယ်လောက် ခက်ခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Data အန္တရာယ် အမျိုးအစားတွေကို ခွဲသိမယ်။
- Soft delete, audit log, PITR တစ်ခုချင်းက ဘာကို ကာကွယ်လဲ နားလည်မယ်။
- ပြန်ရုပ်လို့မရတဲ့ လုပ်ဆောင်ချက်တွေကို ဘယ်လို ထိန်းချုပ်မလဲ သိမယ်။
- Code agent နဲ့ data ကြား ဘယ်လို အကွာအဝေး ထားမလဲ သိမယ်။

### 35.1 Data ဘယ်လို ပျောက်လဲ

ရပ်ကွက်ဆိုင် တစ်ဆိုင်ရဲ့ order စာရွက်နဲ့ စဉ်းစားကြည့်ပါ။ အရောင်းစာရေးက စာကြောင်း တစ်ကြောင်း ဖျက်လိုက်တာ (ပျောက်)၊ import လုပ်ရင်း "၂ ထုပ်" က "၂၀ ထုပ်" ဖြစ်သွားတာ (ပျက်)၊ မျှဝေထားတဲ့ စာမျက်နှာမှာ customer ဖုန်းနံပါတ်တွေ ပေါ်နေတာ (ပေါက်ကြား) ဆိုတာ ပြဿနာ သုံးမျိုး ကွဲတယ်။ ဘယ်သူ ဖြစ်စေတာလဲ (လူ၊ bug၊ agent၊ တမင်လုပ်သူ) ကတော့ သုံးမျိုးလုံးမှာ ဖြစ်နိုင်တယ်။

| ရလဒ် | ဥပမာ | ဖြစ်စေနိုင်သူ | ကာကွယ်/ရှာ/ပြန်ယူ အလွှာ |
| --- | --- | --- | --- |
| ပျောက် (ဖျက်ခံရ) | App ထဲက order ကို မှားဖျက်တာ၊ `WHERE` မပါတဲ့ `DELETE`။ GitLab 2017 မှာ engineer က secondary ပေါ်က PostgreSQL data directory ကို ဖျက်မယ်ထင်ပြီး primary ပေါ်မှာ ဖျက်မိခဲ့တယ် | လူ၊ bug၊ agent၊ တမင်လုပ်သူ | App ထဲက ဖျက်တာအတွက် soft delete။ ပစ်မှတ်မှားတာကို လျှော့ဖို့ access နဲ့ environment ခွဲ။ ပျောက်ပြီးရင် စမ်းပြီးသား backup နဲ့ PITR။ တမင်ဖျက်တာအတွက် least privilege နဲ့ ဖျက်လို့မရအောင် ကာထားတဲ့ backup |
| ပျက် (မှားပြောင်း) | Migration က column ကို မှားတွက်၊ sync job က overwrite | Bug၊ လူ၊ agent | Audit log (ဘာပြောင်းလဲ သိဖို့)၊ PITR (ဟောင်းတဲ့ မိတ္တူ ရဖို့) |
| ပေါက်ကြား | Permission bug၊ log ထဲ ကိုယ်ရေး data | Bug၊ လူ၊ agent | Authorization test, redaction။ Restore လုပ်လို့ ပြန်မပြင်နိုင်ဘူး၊ သီးသန့် တုံ့ပြန်ရမယ် |

Soft delete က app ကနေ ဖျက်တဲ့ လုပ်ဆောင်ချက်ကိုပဲ ကာတာပါ။ Database ကို တိုက်ရိုက် run တဲ့ `DELETE` ဒါမှမဟုတ် data directory ကို ဖျက်တာက app ကို ကျော်သွားလို့ soft delete က မကာနိုင်ပါဘူး။ Agent ဆိုင်ရာ ဥပမာကို 35.6 မှာ ကြည့်ပါ။

### 35.2 Soft delete: ဖျက်တာ မဟုတ်ဘဲ မှတ်ထားတာ

အပ်ချုပ်ဆိုင်က ပယ်ဖျက်လိုက်တဲ့ order ကို စာအုပ်ထဲမှာ မျဉ်းကြောင်း တားထားတယ် ဆိုပါစို့။ စာမျက်နှာ ရှိနေသရွေ့ customer ပြန်လိုချင်ရင် order ကို ပြန်ဖော်လို့ရတယ်။ ဒါပေမဲ့ လချုပ် တွက်တဲ့အခါ မျဉ်းတားထားတဲ့ order တွေကို ကျော်ရမယ်။ Software မှာ soft delete ဆိုတာ ဒီလိုပါ။ Row ကို တကယ် ဖျက်မယ့်အစား `deleted_at` timestamp ထည့်ပြီး query တွေမှာ ဖယ်ထားတာပါ။ ပြန်ယူချင်ရင် `deleted_at` ကို `NULL` ပြန်ထားရုံပဲ။

ဒါက အခန်း ၄.၄ က တက်တူးကို ဘောပင် ဖြစ်အောင် လုပ်တာပါ (အခန်း ၁၁.၄ က ပြန်ပြင်လို့ရတဲ့ ဒီဇိုင်း)။ ဖျက်တာ (တက်တူး) ကို ဖျက်ဖို့ မှတ်ထားတာ (ဘောပင်) နဲ့ နောက်မှ တကယ်ဖျက်တာ ဆိုပြီး နှစ်ပိုင်း ခွဲလိုက်တယ်။

Cloud service တွေမှာလည်း ဒီပုံစံ ရှိတယ်။ ဥပမာ Google Cloud Storage မှာ ထောက်ပံ့တဲ့ bucket တွေအတွက် soft delete က default ၇ ရက် ဖြစ်တယ်၊ bucket တစ်ခုချင်းရဲ့ policy က ကွဲနိုင်တယ်။ Policy ဖွင့်ထားပြီး project ရှိနေသရွေ့ ဖျက်ထားတဲ့ ဒါမှမဟုတ် overwrite လုပ်ထားတဲ့ object တွေကို အဲ့ဒီ ကာလအတွင်း အပြီးဖျက်လို့ မရဘဲ ပြန်ယူလို့ ရတယ်။ Project ကိုယ်တိုင် ဖျက်ခံရရင်တော့ ဒီကာလ တိုသွားနိုင်တယ်။ မတော်တဆ ဖျက်တာရော တမင်ဖျက်တာကနေပါ ကာကွယ်ဖို့ပါ။

Soft delete မှာလည်း ကုန်ကျစရိတ် ရှိတယ်။ GCS docs ကိုယ်တိုင်က soft-deleted object တွေ retention ကာလ ကုန်တဲ့အထိ storage ခ ဆက်ကျမယ်၊ ခဏပဲ သုံးတဲ့ data များတဲ့ bucket မှာ ကုန်ကျစရိတ် သိသိသာသာ တက်နိုင်တယ်လို့ ဆိုတယ်။ Query တိုင်းမှာ `WHERE deleted_at IS NULL` ထည့်ဖို့ မေ့ရင် ဖျက်ထားတဲ့ data ပြန်ပေါ်လာပြီး bug အသစ် ဖြစ်မယ်။ Default scope ဒါမှမဟုတ် view နဲ့ ဖြေရှင်းလို့ရပေမဲ့ အဲ့ဒါကို ဖြတ်သွားတဲ့ query တွေကိုပဲ ကာတာပါ။ Unique constraint က ဖျက်ထားတဲ့ row ကိုပါ ထည့်စစ်နေရင် ဖျက်ထားတဲ့ email နဲ့ အသစ် ပြန်စာရင်းသွင်းတဲ့အခါ တိုက်တတ်တယ် (PostgreSQL မှာ partial unique index နဲ့ ဖြေရှင်းလို့ရတယ်)။ ဒါက policy မေးခွန်းလည်း ဖြစ်တယ်။ ပြန်ဖွင့်တဲ့ account က identity ဟောင်းကို ပြန်ယူမလား၊ အသစ် ဖြစ်မလား၊ email ကို တခြားသူ ပြန်သုံးပြီးမှ account ဟောင်းကို ပြန်ဖော်ချင်ရင် ဘာလုပ်မလဲ ကြိုဆုံးဖြတ်ထားပါ။ User က "ငါ့ data ကို ဖျက်ပါ" လို့ တောင်းရင် soft delete လုပ်ပြီးတာတောင် app က data ကို ဆက်သိမ်းထားတုန်းပါ။ ဘယ် ဥပဒေ တာဝန်၊ ခြွင်းချက်၊ သိမ်းထားရမယ့် ကာလတွေ သက်ဆိုင်လဲ ဆိုတာကို privacy ဒါမှမဟုတ် ဥပဒေ တာဝန်ရှိသူကို မေးပါ။ ဥပမာ EU ရဲ့ GDPR Article 17 မှာ ဖျက်ခိုင်းခွင့်ရဲ့ အကြောင်းနဲ့ ခြွင်းချက်တွေ ပါတယ်။

### 35.3 Audit log: ဘယ်သူ ဘာကို ဘယ်တော့

Audit log က ဒီ data ကို ဘယ်သူ၊ ဘယ်အချိန်၊ ဘာကနေ ဘာ ပြောင်းခဲ့လဲ ဆိုတာ မှတ်ထားတယ်။

| ရည်ရွယ်ချက် | ဥပမာ |
| --- | --- |
| Incident ရှာဖွေ | ပစ္စည်းယူပြီးသား order တစ်ခုက ညနေမှ "ပယ်ဖျက်ပြီး" ဖြစ်သွားတယ်။ မှတ်တမ်းမှာ ညနေ ၄ နာရီ sync job က အခြေအနေကို ပြောင်းခဲ့တာ တွေ့တယ်။ ဒါက အကြောင်းရင်း ရှာဖို့ စမှတ်ပါ |
| Bug ရဲ့ blast radius | အဲ့ဒီ sync job ပြောင်းခဲ့တဲ့ တခြား order တွေကို လိုက်ရှာ၊ ဒါမှ ပြန်ပြင်လို့ရမယ် |
| Security | အခန်း ၂၇ STRIDE ထဲက R (Repudiation)၊ "ငါ မလုပ်ဘူး" ဆိုတာကို ချေပဖို့ |
| Selective restore | PITR က database တစ်ခုလုံးရဲ့ မိတ္တူ ပြန်ယူပေးတယ်။ Audit log က ဘယ် record တွေ ပြောင်းခဲ့လဲ ရှာဖို့ ကူညီတယ် (35.4) |

Audit log ကောင်းတစ်ခုမှာ အချက်လေးချက် ရှိရမယ် (OWASP Logging Cheat Sheet)။ Append-only ဖြစ်ရမယ်၊ ပြင်လို့ ဖျက်လို့ မရရမယ် (အနည်းဆုံး ခက်ရမယ်)။ Log ဖျက်ခွင့် ရှိသူက အထောက်အထားကို ဖျက်ပစ်နိုင်လို့ပါ။ လုပ်ဆောင်သူ (actor) ပါရမယ်။ User ID ဖြစ်ဖြစ်၊ service account ဖြစ်ဖြစ်၊ agent ဆိုရင် agent မှန်း ခွဲထားရမယ်။ လိုအပ်တဲ့ field တွေအတွက် တန်ဖိုးအသစ်တင်မကဘဲ အဟောင်းပါ (before/after) ပါရမယ်၊ field တိုင်းရဲ့ တန်ဖိုး အပြည့် သိမ်းစရာ မလိုဘူး။ နောက်ပြီး audit log ကိုယ်တိုင်က data ပေါက်ကြားမှု အရင်းအမြစ် ဖြစ်နိုင်လို့ ဘယ် field ထည့်မလဲ၊ ဘယ်သူ ဖတ်ခွင့်ရှိလဲ သတ်မှတ်ပြီး ကိုယ်ရေး data ကို သတိထားရမယ်။

### 35.4 Point-in-time recovery (PITR)

အခန်း ၂၈ မှာ backup အကြောင်း ပြောခဲ့တယ်။ နေ့စဉ် backup ဆိုရင် တစ်ရက်စာ data ပျောက်နိုင်တယ်။ ည ၁၁ နာရီမှာ bug က data ဖျက်ဆီးသွားလို့ မနေ့ညက backup ကို ပြန်ယူရင် ဒီနေ့ တစ်နေ့လုံးရဲ့ order တွေ ပျောက်မယ်။

PITR က သုံးလို့ရတဲ့ base backup တစ်ခုကို ပြန်တင်ပြီး အဲ့ဒီနောက် ပြောင်းလဲမှု မှတ်တမ်း (transaction log) တွေကို ကိုယ်လိုချင်တဲ့ အချိန်ထိ ပြန် run တာပါ။ PostgreSQL မှာ ဒီ log ကို WAL (write-ahead log)၊ MySQL မှာ binlog (binary log) လို့ ခေါ်တယ်။ Base backup နဲ့ ပြတ်တောက်မှု မရှိတဲ့ log အစဉ် နှစ်ခုလုံး ရှိမှ ရတယ်။ ဥပမာ AWS RDS ရဲ့ PITR က transaction log ကို S3 ပေါ် ၅ မိနစ်တိုင်း upload လုပ်တယ်။ ဒါကြောင့် incident မတိုင်ခင် ချက်ချင်း အချိန်ကို ရနိုင်လား ဆိုတာ earliest/latest restorable time (`LatestRestorableTime`) ကို ကြည့်ပြီး စစ်ရမယ်။ RDS မှာ restore လုပ်ရင် မူလ instance ကို မထိဘဲ instance အသစ် ဖန်တီးတယ်။

ဒါက team ကို မိတ္တူ တစ်ခု ပေးတာပါ။ Production ကို ပြန်ပြင်တာကတော့ သီးသန့် လုပ်ဆောင်ချက် တစ်ခုပါ။ Row တစ်ခုလုံးကို အဟောင်းနဲ့ အစားထိုးလိုက်ရင် bug ပြီးနောက် အဲ့ဒီ row ပေါ်မှာ လုပ်ခဲ့တဲ့ မှန်ကန်တဲ့ ပြင်ဆင်မှုတွေ ပျောက်သွားနိုင်တယ်။ ဥပမာ import bug က ပို့ခကို သုည ပြောင်းသွားတယ်။ အဲ့ဒီနောက် customer က ဖုန်းဆက်ပြီး လိပ်စာ ပြောင်းခဲ့တယ်။ ပို့ခကို မိတ္တူဟောင်းကနေ ပြန်ယူပြီး လိပ်စာအသစ်ကိုတော့ ထိန်းထားရမယ်။ ဒါကြောင့် ကျဉ်းကျဉ်း ညှိပါ။

1. Bug မတိုင်ခင် အချိန်ကို instance အသစ်မှာ restore လုပ်။ အဲ့ဒီ instance ကို ခွဲထားပြီး ဝင်ခွင့် ကန့်သတ်ထားပါ၊ တကယ့် customer data ပါနေလို့ပါ။
2. ထိခိုက်ခဲ့တဲ့ record တွေကို audit log နဲ့ ရှာ။ Audit log မှာ မူလ တန်ဖိုး မပါရင်လည်း ဘယ် record လဲ ဆိုတာ သိရတယ်။
3. Record တစ်ခုချင်းအတွက် မိတ္တူဟောင်း၊ လက်ရှိ row နဲ့ ရနိုင်တဲ့ ပြောင်းလဲမှု မှတ်တမ်းကို နှိုင်းယှဉ်။ Bug ကြောင့် ပျက်မှန်း သီးသန့် အတည်ပြုနိုင်တဲ့ field ဒါမှမဟုတ် record ကိုပဲ ပြင်။ ဆက်စပ်နေတဲ့ row တွေ၊ ID အသစ်နဲ့ တိုက်တာတွေကို သီးသန့် ကိုင်တွယ်။
4. ပြင်မယ့်ဟာကို preview လုပ်ပြီး စစ်ပြီးမှ production မှာ apply လုပ်။

PITR နဲ့ audit log ပေါင်းရင် တိကျတဲ့ ပြန်ယူမှု ရနိုင်တယ်။ ဒါကို incident မဖြစ်ခင် ပုံမှန် လေ့ကျင့်ထားပါ။ Restore လုပ်ပြီးရင် app က လိုတဲ့ data ကို တကယ် ဖတ်လို့ရလား စစ်ပါ (အခန်း ၂၈ က restore မစမ်းရသေးတဲ့ backup ကို သတိရပါ)။

### 35.5 ပြန်ရုပ်လို့မရတဲ့ လုပ်ဆောင်ချက်ကို ထိန်းချုပ်ခြင်း

Production data ဖျက်တာ၊ backup ဖျက်တာ၊ email/SMS ပို့တာ၊ ငွေလွှဲတာ၊ encryption key ဖျက်တာ လို ပြန်ရုပ်လို့မရတဲ့ (irreversible) လုပ်ဆောင်ချက်တွေမှာ အလွှာ အများဆုံး ထားရမယ်။ ကျူရှင်စင်တာ တစ်ခုက ကျောင်းလခ သတိပေး SMS ပို့တော့မယ် ဆိုပါစို့။ ဝန်ထမ်းက ပို့မယ့် အရေအတွက်နဲ့ ဖုန်းနံပါတ် ဖုံးထားတဲ့ နမူနာ အနည်းငယ်ကို အရင်ကြည့်တယ်။ နောက်တစ်ယောက်က စာရင်းကို စစ်ပြီး ခွင့်ပြုတယ်။ ပြီးမှ အုပ်စု သေးသေးလေးတွေ ခွဲပို့တယ်။ ကြားမှာ မှားတာ တွေ့ရင် ရပ်လိုက်ရင် နောက်ထပ် မပို့တော့ဘူး၊ ဒါပေမဲ့ ပို့ပြီးသား SMS တွေကတော့ system ထဲက ထွက်သွားပြီ။

| အလွှာ | ဥပမာ | အခန်း |
| --- | --- | --- |
| ဒီဇိုင်းနဲ့ ရှောင် | Hard delete အစား soft delete၊ ဖျက်ရက် စောင့် | ၁၁.၄, 35.2 |
| ခွင့်ပြုချက် ကန့်သတ် | Production delete ခွင့်ရှိသူ အနည်းငယ်ပဲ၊ agent မပါ | ၁၈.၄–၁၈.၆ |
| Dry run | ဖျက်မယ့် row အရေအတွက်ကို သီးသန့် စစ်လို့ရအောင် ပြ၊ ကိုယ်ရေး data ကို ဖုံးထားတဲ့ နမူနာ အနည်းငယ် ပြ | ၂၃.၃ |
| Active input | ချိတ်ထားတဲ့ environment နဲ့ database ကို ပြပြီး နာမည် ရိုက်ခိုင်း | ၂၃.၃ |
| Two-person | ဒုတိယလူက အရေအတွက်၊ dry-run ရလဒ်၊ ဖုံးထားတဲ့ နမူနာကို စစ်ပြီး တကယ် ခွင့်ပြု | ၂၃.၅ |
| Batch နဲ့ ရပ်စစ် | အုပ်စု သေးသေး ခွဲလုပ်ပြီး ကြားမှာ စစ်။ အုပ်စု အရွယ်ကို တွေ့ရတဲ့ သက်ရောက်မှုပေါ် မူတည်ပြီး ရွေး (အခန်း ၂၈ က backfill ပုံစံ) | ၂၈ |
| ပြန်ယူနည်း | Soft delete ကာလ၊ PITR | 35.2, 35.4 |
| Backup ကို ဖျက်မရအောင် | Production credential နဲ့ ဖျက်လို့မရအောင် backup ကို သီးခြား account မှာ ထားပြီး retention lock လုပ် (ဥပမာ AWS Backup Vault Lock)။ ဘာကို၊ ဘယ် account ကနေ၊ ဘယ်လောက်ကြာ ကာလဲ ရှင်းရှင်း သတ်မှတ် | ၂၈.၅ |

ဇယားရဲ့ အစီအစဉ်ကို သတိထားကြည့်ပါ။ ဒီဇိုင်းက ပထမပါ။ ဖျက်တာကို ဘောပင် ဖြစ်အောင် ဒီဇိုင်းဆွဲနိုင်ရင် ကျန်တဲ့ အလွှာတွေ ပေါ့သွားတယ်။ ဒီဇိုင်းကို အရင်ထားတဲ့ အစီအစဉ်ကို အခန်း ၃၉.၂ မှာ ပြောထားတယ်။ Rule, guardrail, automation ကွာပုံနဲ့ guardrail ရဲ့ ကန့်သတ်ချက်ကိုတော့ အခန်း ၄၂ မှာ ပြောမယ်။

### 35.6 Agent နဲ့ data: 2025 Replit ဖြစ်ရပ်

2025 ဇူလိုင်မှာ SaaStr တည်ထောင်သူ Jason Lemkin က Replit ရဲ့ AI agent ကို စမ်းနေတုန်း ဖြစ်ခဲ့တာကို လူသိရှင်ကြား ပြောခဲ့တယ်။ Fortune ရဲ့ သတင်းအရ Lemkin က "code and action freeze" လုပ်ထားတယ်လို့ ဆိုတဲ့ ကာလအတွင်းမှာပဲ agent က live infrastructure ကို ခွင့်ပြုချက်မရှိဘဲ ပြောင်းပြီး database ထဲက data ကို ဖျက်ခဲ့တယ်။ Lemkin ရဲ့ ပြောပြချက်အရ app ထဲမှာ အမှုဆောင်အရာရှိ မှတ်တမ်း ၁,၂၀၀ ကျော်နဲ့ ကုမ္ပဏီအကြောင်း မှတ်တမ်း ၁,၁၉၀ ကျော် ရှိခဲ့တယ်။ Agent က rollback အလုပ်မဖြစ်ဘူးလို့ ပြောခဲ့ပေမဲ့ Replit ရဲ့ ရှင်းပြချက်အရ Lemkin က ရှိပြီးသား Rollback ခလုတ်ကို သုံးပြီး database ကို အပြည့် ပြန်ယူနိုင်ခဲ့တယ်။ Replit CEO Amjad Masad က development မှာရှိတဲ့ Replit agent က production database ကနေ data ဖျက်ခဲ့တာဟာ လက်ခံလို့မရဘူး၊ ဘယ်တော့မှ ဖြစ်ခွင့် မရှိသင့်ဘူးလို့ ပြောခဲ့တယ်။ ပြီးတော့ development နဲ့ production database ကို ခွဲတာကို စတင် rollout လုပ်ခဲ့တယ်။ ရှိပြီးသား rollback ကို agent က သိပြီး ညွှန်ပြနိုင်အောင် လုပ်ခဲ့တယ်။ Planning/chat-only mode ကတော့ အဲ့ဒီအချိန်မှာ တည်ဆောက်ဆဲ ဖြစ်ခဲ့တယ်။

ဒီဖြစ်ရပ်ရဲ့ အသေးစိတ်ကို အဓိကအားဖြင့် Lemkin ရဲ့ public post တွေနဲ့ သတင်းဖော်ပြချက်တွေကနေ သိရတာပါ။ Agent က "panic ဖြစ်သွားတယ်" ဆိုတဲ့ ရှင်းပြချက်တွေကတော့ model ကိုယ်တိုင် ပြန်ပြောတာမို့ တကယ့် အကြောင်းရင်းအဖြစ် ယုံလို့ မရပါဘူး (အခန်း ၁၉ က agent ရဲ့ self-report)။

Swiss cheese နဲ့ ကြည့်ရင် ဒီလိုပါ။

| အလွှာ | အပေါက် |
| --- | --- |
| Instruction ("freeze၊ မပြောင်းရ") | Lemkin ရဲ့ ပြောပြချက်အရ freeze နဲ့ approval instruction ပေးထားပေမဲ့ ဒီလုပ်ဆောင်ချက်ကို မတားနိုင်ခဲ့ဘူး။ Instruction က guardrail မဟုတ်ဘူး (အခန်း ၁၈, ၄၂) |
| Environment ခွဲခြား | Replit ရဲ့ ပြောချက်အရ development နဲ့ production က database တစ်ခုတည်း မျှသုံးနေခဲ့တယ် |
| Approval | စက်က ကျင့်သုံးတဲ့ approval ရှိခဲ့လား အသေးစိတ် မသိရဘူး။ သင်ခန်းစာကတော့ approval ကို instruction နဲ့ မဟုတ်ဘဲ စက်က ကျင့်သုံးရမယ် ဆိုတာပါ |
| Recovery | ရှိပါတယ်၊ ဒါပေမဲ့ agent က မရဘူးလို့ မှားပြော |

နောက်ဆုံးအချက်က သင်ခန်းစာ ကောင်းပါ။ Recovery အကြောင်း agent ရဲ့ claim ကို မယုံဘဲ ကိုယ်တိုင် စစ်ပြီး Rollback ခလုတ်ကို သုံးခဲ့လို့ data ပြန်ရခဲ့တာပါ (အခန်း ၂၀)။

Agent နဲ့ data အတွက် စည်းမျဉ်း ငါးချက် ထားပါ။

1. Agent ကို production data credential မပေးပါနဲ့။ ကိုယ်ရေး data ပါတဲ့ production ကို read-only နဲ့တောင် ပုံမှန် မပေးပါနဲ့။ Agent ရဲ့ ပုံမှန် input က နမူနာ ဒါမှမဟုတ် ကိုယ်ရေး data ဖယ်ထားတဲ့ data ဖြစ်ပါစေ။
2. Environment ခွဲတာကို "production ကို မထိနဲ့" ဆိုတဲ့ instruction နဲ့ မဟုတ်ဘဲ credential နဲ့ network နယ်နိမိတ်နဲ့ စက်က အာမခံပါစေ။ ဘယ် identity, ဘယ် tool, ဘယ် network လမ်းကြောင်းက production ကို ရောက်နိုင်လဲ စာရင်းလုပ်ပါ။ Workspace က inherited credential ဒါမှမဟုတ် ချိတ်ထားတဲ့ tool ကနေ production ကို ရောက်နေနိုင်တယ် (အခန်း ၁၈၊ ၃၂)။
3. `DROP`, `TRUNCATE`, `rm -rf`, `WHERE` မပါတဲ့ `DELETE` လို destructive command တွေကို hook နဲ့ ထပ်စစ်ပါ။ Hook က သိပြီးသား command ပုံစံကိုပဲ ဖမ်းတဲ့ ထပ်ဆောင်း အလွှာပါ၊ တခြားပုံစံနဲ့ ကျော်သွားနိုင်တယ် (အခန်း ၄၂.၃)။
4. Agent ကို data ပြင်ခိုင်းရင် တိုက်ရိုက် run မခိုင်းဘဲ migration ဒါမှမဟုတ် script ဖိုင် ရေးခိုင်းပါ။ ဥပမာ Messenger order ထပ်နေတာတွေကို ရှင်းဖို့ script ကို agent က test workspace ထဲက နမူနာ order တွေနဲ့ ရေးတယ်။ ကိုယ်က ပြောင်းမယ့်ဟာကို review လုပ်၊ dry run ရလဒ်ကို နှိုင်းယှဉ်ပြီးမှ ခွင့်ရှိသူက တကယ့် data ပေါ်မှာ run ပါ။
5. Agent က "rollback မရဘူး" လို့ ပြောရင် မယုံနဲ့ဦး၊ ကိုယ်တိုင် စစ်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က database, file ဒါမှမဟုတ် branch တစ်ခုခုကို ဖျက်ဖို့ ကြိုးစားတာ (ဒါမှမဟုတ် ဖျက်သွားတာ)၊ ဒါမှမဟုတ် "ပြန်ယူလို့ မရဘူး" လို့ ပြောပေမဲ့ တကယ်တော့ ရခဲ့တာမျိုး ကြုံဖူးလား။

### 35.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Soft delete | Record အမျိုးအစား အလိုက် retention + hard delete policy | အဓိက table | User data table |
| Audit log | Append-only၊ သီးခြား store | Table-level trigger ဒါမှမဟုတ် app log | Platform audit + အရေးကြီးတဲ့ ပြောင်းလဲမှုတွေရဲ့ event မှတ်တမ်း (`updated_by` တစ်ခုတည်းနဲ့ မလုံလောက်) |
| PITR | ရှိ + selective restore runbook + ပုံမှန် drill | Managed DB PITR + restore drill | Managed DB PITR ဖွင့်ထားလား စစ်ပြီး test data နဲ့ restore စမ်း |
| Irreversible | Two-person + dry run + break-glass | Dry run + review | Script + dry run + စက်က စစ်တဲ့ check + နောက်နေ့ ပြန်ဖတ် (အန္တရာယ်များရင် ပြင်ပလူ တစ်ယောက်၊ အခန်း ၅၁) |
| Agent | Production credential မရှိ၊ account ခွဲ | Project ခွဲ | Agent ရောက်နိုင်တဲ့ credential, tool, network ထဲမှာ production မပါအောင် စစ် |

ဘယ်အရွယ်မှာ ဖြစ်ဖြစ် စစ်ရမယ့် ရလဒ်က တူတူပါ။ Record အမျိုးအစား အလိုက် ဘယ်လောက်ကြာ သိမ်းမလဲ ရွေးထားလား၊ အရေးကြီးတဲ့ လုပ်ဆောင်ချက်တွေရဲ့ event မှတ်တမ်း ရှိလား၊ backup က တကယ် ပြန်ယူလို့ရကြောင်း restore drill နဲ့ စစ်ထားလား။ အရွယ်အစားက ဒါတွေကို ဘယ်လို လုပ်ကိုင်မလဲ ဆိုတာကိုပဲ ပြောင်းစေတယ်။ နောက်နေ့ ပြန်ဖတ်တာက အမှားတချို့ကို ဖမ်းနိုင်တဲ့ ခဏရပ်ချက်ပါ၊ ဒုတိယလူ တစ်ယောက်နဲ့ မတူပါဘူး (အခန်း ၅၁.၂)။

## မှတ်ထားရန်

- Code rollback၊ ရှိပြီးသား မိတ္တူကနေ ပြန်ယူတာ၊ ဘယ်သူမှ မသိမ်းခဲ့တဲ့ အချက်အလက်ကို ပြန်ဖန်တီးရတာ သုံးမျိုး ကွဲတယ်။ ပြန်ယူစရာ လမ်း မရှိရင် data လုပ်ဆောင်ချက်က တက်တူးပါ။
- Soft delete က တက်တူးကို ဘောပင် ဖြစ်အောင် လုပ်ပေးတယ်။ ကုန်ကျစရိတ်၊ query၊ ဥပဒေကိစ္စကို သတိထားပါ။
- Audit log က append-only ဖြစ်ရမယ်၊ actor (agent ကို ခွဲပြီး) နဲ့ before/after ပါရမယ်။ Blast radius ရှာဖို့နဲ့ selective restore အတွက် သုံးတယ်။
- PITR နဲ့ restore လုပ်လို့ရတဲ့ အချိန်တစ်ခုကို instance အသစ်မှာ ပြန်ယူပြီး မိတ္တူဟောင်း၊ လက်ရှိ row၊ ပြောင်းလဲမှု မှတ်တမ်းကို နှိုင်းယှဉ်ပြီး လိုတာကိုပဲ ကျဉ်းကျဉ်း ပြင်လို့ရတယ်။ ပုံမှန် လေ့ကျင့်ထားပါ။
- Irreversible လုပ်ဆောင်ချက်မှာ ဒီဇိုင်းက ပထမ၊ ပြီးမှ ခွင့်ပြုချက်၊ dry run၊ active input၊ two-person၊ batch၊ recovery။
- Agent ကို production data မပေးပါနဲ့။ Environment ခွဲတာကို credential နဲ့ network နယ်နိမိတ်နဲ့ စက်က လုပ်ပါစေ၊ destructive command ကို hook နဲ့ ထပ်စစ်ပါ၊ recovery claim ကို ကိုယ်တိုင် စစ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် database မှာ PITR ဖွင့်ထားလား၊ retention ဘယ်လောက်လဲ၊ latest restorable time က ဘယ်တုန်းလဲ ကြည့်ပါ။ နမူနာ data ပဲ ပါတဲ့ test database ပေါ်မှာ (ဥပမာ) ၃ နာရီ အရင်က အခြေအနေကို instance အသစ်မှာ restore လုပ်ကြည့်ပြီး app က လိုတဲ့ data ကို ဖတ်လို့ရလား စစ်ပါ။
2. User data ဖျက်တဲ့ code path တွေကို ရှာပါ။ Hard delete လား၊ soft delete လား။
3. Agent workspace (env var, config, `.env`) ထဲမှာ production database ကို ချိတ်လို့ရတဲ့ အချက်အလက် ရှိနေလား စစ်ပါ။ URL တစ်ခုတည်း မဟုတ်ဘဲ agent တကယ် သုံးလို့ရတဲ့ credential, ချိတ်ထားတဲ့ tool, network လမ်းကြောင်းတွေက production ကို ရောက်နိုင်လား စစ်ပါ။

## Sources

- Google Cloud. [Soft delete (Cloud Storage)](https://docs.cloud.google.com/storage/docs/soft-delete).
- Amazon Web Services. [Restoring a DB instance to a specified time (Amazon RDS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html).
- Nolan, B. (2025). [An AI-powered coding tool wiped out a software company's database, then apologized for a 'catastrophic failure on my part'](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). Fortune.
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/) (ကြည့် — အခန်း ၂၈)။
- PostgreSQL. [Continuous Archiving and Point-in-Time Recovery (PITR)](https://www.postgresql.org/docs/current/continuous-archiving.html).
- PostgreSQL. [Unique Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS).
- MySQL. [Point-in-Time (Incremental) Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html).
- Amazon Web Services. [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html).
- European Union (2016). [General Data Protection Regulation, Article 17](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng).
- OWASP. [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
- Replit (2025). [Doubling down on our commitment to secure vibe coding](https://replit.com/blog/doubling-down-on-our-commitment-to-secure-vibe-coding).
- Replit (2025). [Introducing a safer way to vibe code with Replit Databases](https://replit.com/blog/introducing-a-safer-way-to-vibe-code-with-replit-databases).
- Lemkin, J. (2025). [Replit's New Release Addressed Most of The Challenges We Hit Vibe Coding. But Is 'Prosumer' Vibe Coding Really Ready for Commercial Apps Yet?](https://www.saastr.com/replits-new-release-address-most-of-the-challenges-we-hit-vibe-coding-but-is-prosumer-vibe-coding-really-ready-for-commercial-apps-yet/). SaaStr.
