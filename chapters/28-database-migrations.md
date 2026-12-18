# အခန်း ၂၈ — Database နဲ့ migration အန္တရာယ်

![Chapter 28 illustration](../assets/chapter-28-database-migration.png)

> Column နာမည်ပြောင်းတဲ့ migration က စာကြောင်း တစ်ကြောင်းတည်းပါ။
>
> ```sql
> ALTER TABLE users RENAME COLUMN name TO full_name;
> ```
>
> Review ရတယ်။ Test pass တယ်။ Deploy လုပ်တယ်။ Migration က အရင် run တယ်။ App ဗားရှင်းအသစ်က server ဆယ်လုံးပေါ် တစ်လုံးချင်း ရောက်နေတုန်း ဗားရှင်းဟောင်းကို run နေတဲ့ server ကိုးလုံးက `name` column ကို ရှာနေတယ်။ မရှိတော့ဘူး။ Error တက်တယ်။
>
> SQL တစ်ကြောင်းချင်း ကြည့်ရင် မှားတာ မဟုတ်ဘူး။ ဒါပေမဲ့ app ဗားရှင်းဟောင်းက database တစ်ခုတည်းကို မျှသုံးနေတုန်း run လိုက်တော့ ဗားရှင်းဟောင်းနဲ့ မကိုက်တဲ့ ပြောင်းလဲမှု ဖြစ်သွားတယ်။ အစီအစဉ် မှားတာ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Migration တစ်ခုကြောင့် deploy အတွင်း error တက်ခဲ့တာ၊ table lock ကြောင့် app ရပ်သွားခဲ့တာ၊ ဒါမှမဟုတ် backup ကို တကယ် ပြန်ယူကြည့်မှ မရမှန်း သိခဲ့တာ။

## ဒီအခန်းပြီးရင်

- Database ပြောင်းလဲမှုက code ပြောင်းလဲမှုထက် ဘာကြောင့် ပိုအန္တရာယ်ရှိလဲ နားလည်မယ်။
- Expand-contract (parallel change) ပုံစံကို သုံးတတ်မယ်။
- Migration တစ်ခုက database ကို lock နဲ့ ဘယ်လို ပိတ်ဆို့နိုင်လဲ သိမယ်။
- Backup ရှိတာနဲ့ backup ကို ပြန်ယူလို့ရတာ ဘာကွာလဲ နားလည်မယ်။

### 28.1 Database က ဘာကြောင့် ကွာလဲ

အခန်း ၁၁ က ခဲတံ၊ ဘောပင်၊ တက်တူး နဲ့ ကြည့်ရင် ဒီလိုပါ။

| | Code | Database schema နဲ့ data |
| --- | --- | --- |
| ပြန်ရုပ်ပုံ | App build ဟောင်းကို ပြန်တင်လို့ ရတတ်တယ် (ဒါပေမဲ့ release က data ကို ပြောင်းပြီးသားဆိုရင် အဲဒါ ပြန်မလာဘူး) | Column ဖျက်ပြီးရင် အဲဒီ data ကို schema ကနေ ဆက်ဖတ်လို့ မရတော့ဘူး၊ မိတ္တူ ဒါမှမဟုတ် recovery လမ်း လို |
| အခြေအနေ | App server က များသောအားဖြင့် state မသိမ်းဘဲ အသစ်ကနေ စလို့ရ | Stateful၊ data က ရှိနေဆဲ |
| ဗားရှင်း | Server တိုင်း တစ်ချိန်တည်း ပြောင်းစရာ မလို | Database တစ်ခုကို ဗားရှင်းအမျိုးမျိုးက တစ်ပြိုင်နက် သုံး |
| အရွယ်အစား | Deploy ကြာချိန်က data ပမာဏနဲ့ သိပ်မဆိုင် | Data များလေ migration ကြာလေ။ ဆိုင်ဖွင့်ခါစ အော်ဒါ ဆယ်စောင်ကို လိုက်ပြင်တာနဲ့ နှစ်ချီ စုထားတဲ့ အော်ဒါတွေကို လိုက်ပြင်တာ အချိန် မတူ |

အစက ပြဿနာက တတိယအချက်ပါ။ Deploy အတွင်းမှာ ဗားရှင်းနှစ်ခု တစ်ပြိုင်နက် ရှိနေတယ်။ Rolling deploy, canary (အခန်း ၂၉) သုံးရင် ဒါ မလွဲမသွေပါ။ Blue-green (29.5) မှာ traffic ကို တစ်ခါတည်း လွှဲပေမဲ့ database တစ်ခုတည်း မျှသုံးရင် လွှဲချိန်နဲ့ rollback ချိန်မှာ ဗားရှင်းနှစ်ခုလုံးကို schema က ထောက်ပံ့ရတုန်းပဲ။ Rollback (အခန်း ၃၁) လုပ်ရင်လည်း ဗားရှင်းဟောင်းက schema အသစ်နဲ့ တွေ့ရမယ်။

ဒါကြောင့် migration တိုင်းမှာ မေးရမယ့် မေးခွန်းက တစ်ခုပဲ။ App ဗားရှင်းဟောင်းနဲ့ အသစ် နှစ်ခုလုံး ဒီ schema နဲ့ အလုပ်လုပ်လား။ ဖတ်တဲ့ လမ်းရော ရေးတဲ့ လမ်းရော deploy မလုပ်ခင် စမ်းကြည့်ပါ။

### 28.2 Expand-contract

Danilo Sato (2014) က parallel change (expand-contract လို့လည်း ခေါ်တယ်) ကို အဆင့်သုံးဆင့်နဲ့ ရှင်းထားတယ်။ Expand မှာ အသစ်ကို အဟောင်းနဲ့ ဘေးချင်းယှဉ် ထည့်ပြီး နှစ်ခုလုံး အလုပ်လုပ်အောင် ထားတယ်။ Migrate မှာ သုံးသူအားလုံးကို အဟောင်းကနေ အသစ်ဆီ တဖြည်းဖြည်း ရွှေ့တယ်။ Contract မှာ အဟောင်းကို ဘယ်သူမှ မသုံးတော့မှ ဖယ်တယ်။

အစက column rename ကို ဒီလို ခွဲမယ်။

| Deploy | Schema | App |
| --- | --- | --- |
| ၁ (expand) | `full_name` column ထည့် (nullable) | `name` နဲ့ `full_name` နှစ်ခုလုံးကို ရေး၊ `name` ကို ဖတ် |
| ၂ (backfill) | Row ဟောင်းတွေမှာ batch နဲ့ `full_name = name` | မပြောင်း |
| ၃ (migrate) | | `name` ကိုပဲ ရေးတဲ့ app ဟောင်း၊ worker၊ import တွေ မကျန်တော့မှ (ဒါမှမဟုတ် sync လုပ်ထားမှ)၊ row တွေ ကိုက်မကိုက် ပြန်တိုက်ပြီးမှ `full_name` ကို ဖတ်၊ နှစ်ခုလုံး ဆက်ရေး |
| ၄ | `name` က NOT NULL ဆိုရင် nullable လုပ် | `name` ကို ဖတ်သူ မကျန်တော့ကြောင်း စစ်ပြီးမှ `full_name` ကိုပဲ ရေး |
| ၅ (contract) | `name` column ဖျက် | |

စာကြောင်းတစ်ကြောင်းအစား deploy ငါးခါ ဖြစ်သွားတယ်။ ပိုကြာတယ်။ ဒါပေမဲ့ အဆင့် ၁ ကနေ ၄ အထိ ပြန်ရုပ်လို့ရတယ်။ ပြဿနာရှိရင် ရှေ့ deploy ကို ပြန်တင်ရုံပဲ၊ schema က ဗားရှင်းနှစ်ခုလုံးကို ထောက်ပံ့ထားတယ်။ တစ်ခု သတိထားရမှာက အဆင့် ၃ မတိုင်ခင် အဟောင်းကိုပဲ ရေးတဲ့သူ ကျန်နေရင် backfill ပြီးသား row မှာ `name` ပြောင်းပြီး `full_name` က အဟောင်းအတိုင်း ကျန်ခဲ့နိုင်တာပါ။ ဒါကြောင့် အဆင့်တိုင်းကို checkpoint တစ်ခုစီ သဘောထားပါ။

တက်တူးအဆင့် (contract) ကတော့ ပြန်ရုပ်လို့ မရဘူး။ `name` ကို ကိုးကားနေတဲ့ build ဟောင်းကို ပြန်တင်လို့ မရတော့ဘူး၊ column ပြန်ထည့်ရင်တောင် တန်ဖိုးဟောင်း ပြန်မလာဘူး။ ဒါကြောင့် နောက်ဆုံးမှ လာတယ်။ အဲဒီ မတိုင်ခင် `name` ကို ဘယ်သူ သုံးလဲ စာရင်း (app၊ worker၊ report၊ import) စစ်ပါ၊ လစဉ် report လို ခဏခဏ မ run တဲ့ job တွေကို စမ်း run ပါ၊ rollback လုပ်မယ့် build က `name` ကို မသုံးတော့ကြောင်း စစ်ပါ။ Log နဲ့ metric ကို ကိုယ်စားပြုနိုင်တဲ့ ကာလ စောင့်ကြည့်တာက ထပ်ဆောင်း သက်သေပါ။ အဆင့် ၄ နဲ့ ၅ ကြားမှာ ရက် ဒါမှမဟုတ် ပတ်ပိုင်း ထားလို့ရတယ်၊ ဖျက်ဖို့ လောစရာ မလိုဘူး။

ဒါက အခန်း ၁၅ က small batch နဲ့ အခန်း ၁၁ က "တက်တူးကို ခဲတံအပိုင်းလေးတွေ ခွဲ" ဆိုတာရဲ့ database ဗားရှင်းပါ။

### 28.3 Backward-compatible migration စည်းကမ်းများ

| လုပ်ချင်တာ | အန္တရာယ် | လုံခြုံတဲ့နည်း |
| --- | --- | --- |
| Column ထည့် | NOT NULL ဖြစ်ပြီး သုံးလို့ရတဲ့ default မရှိရင် အဲဒီ column ကို မထည့်တဲ့ app ဟောင်းရဲ့ INSERT fail | ဗားရှင်းနှစ်ခု တွဲနေတုန်း nullable နဲ့ ထည့်၊ ဒါမှမဟုတ် app က ဘေးကင်းစွာ သုံးနိုင်တဲ့ default နဲ့ ထည့် |
| Column ဖျက် | App ဟောင်းက ဖတ်နေဆဲ | Code က အရင် မသုံးတော့အောင်လုပ်၊ နောက် deploy မှ ဖျက် |
| Column rename | App ဟောင်း ရှာမတွေ့ | Expand-contract (28.2) |
| Type ပြောင်း | Data ပျောက် ဒါမှမဟုတ် ဖြတ်တောက်ခံရ (ဥပမာ ပစ္စည်းကုဒ် `0012` နဲ့ `12` ကို number ပြောင်းရင် နှစ်ခုလုံး `12` ဖြစ်သွား) | Column အသစ်ထည့်၊ backfill၊ အသစ်ကို မဖတ်ခင် ကိုက်မကိုက် စစ်၊ ပြောင်း |
| Table ဖျက် | Data ပျောက်။ Rename အရင်လုပ်ရင်လည်း ခေါ်နေတဲ့သူ ချက်ချင်း ပျက် | App၊ worker၊ report တွေက အရင် မသုံးတော့အောင်လုပ်၊ data ပြန်ယူလို့ရကြောင်း စစ်ပြီးမှ ဖျက် |
| NOT NULL ထည့် | Table တစ်ခုလုံး scan | PostgreSQL 18 ကစပြီး NOT NULL ကို NOT VALID နဲ့ ထည့်ပြီး နောက်မှ VALIDATE လို့ရတယ်။ 17 နဲ့ အောက်မှာ `CHECK (col IS NOT NULL) NOT VALID` ထည့်၊ VALIDATE လုပ်၊ ပြီးမှ `SET NOT NULL` (28.4) |

### 28.4 Lock: migration က database ကို ပိတ်ဆို့တာ

Migration မှန်နေပေမဲ့ table ကို lock လုပ်ပြီး အဲဒီ table ကို အားကိုးတဲ့ request တွေ အကုန် စောင့်ရအောင် လုပ်နိုင်တယ်။ PostgreSQL docs အရ `ALTER TABLE` က သီးသန့် မဖော်ပြထားရင် `ACCESS EXCLUSIVE` lock ယူတယ်။ အဲဒီ table ကို ဖတ်တာ၊ ရေးတာ အကုန် စောင့်ရတယ်။ Non-volatile default နဲ့ column ထည့်ရင် (PostgreSQL 11 ကစပြီး) metadata ထဲမှာပဲ သိမ်းလို့ table ကြီးလည်း မြန်တယ်။ ဒါပေမဲ့ table ပြန်ရေးစရာ မလိုတဲ့ operation တောင် lock ရဖို့ စောင့်ရနိုင်တယ်။ Volatile default (`clock_timestamp()` လို) နဲ့ဆိုရင်တော့ table တစ်ခုလုံးနဲ့ index တွေကို ပြန်ရေး (rewrite) ရတယ်။ `CHECK` ဒါမှမဟုတ် `NOT NULL` constraint ထည့်ရင် row တိုင်းကို scan ရတယ်။ `NOT VALID` နဲ့ ထည့်ရင် row ဟောင်းတွေကို စစ်တာ (scan) နောက်ချန်ထားလို့ မြန်မြန် commit လို့ရတယ်၊ row အသစ်တွေကိုတော့ ချက်ချင်း စစ်တယ်။ ထည့်တာကို အရင် commit လုပ်ပြီး `VALIDATE CONSTRAINT` ကို သီးသန့် run ပါ။ အဲဒါက ပိုပေါ့တဲ့ `SHARE UPDATE EXCLUSIVE` lock နဲ့ row ဟောင်းတွေကို စစ်တယ်။ Migration tool က နှစ်ခုကို transaction တစ်ခုတည်းထဲ ပေါင်းထားရင် ပထမ lock အပြင်းကို စစ်နေတုန်း ဆက်ကိုင်ထားမယ်။

ပြဿနာက development database မှာ row တစ်ရာလောက်ပဲ ရှိပြီး တခြား request လည်း မရှိလို့ ဒီကွာခြားချက်ကို မမြင်ရတာပါ။ Production မှာ row သန်းချီ ရှိတာ၊ တစ်ပြိုင်နက် request တွေ၊ ဖွင့်ထားတဲ့ transaction တွေ ရှိတာမှ ပေါ်လာတယ်။ Table သေးသေးမှာတောင် lock ကိုင်ထားတဲ့ transaction ရှိရင် စောင့်ရတယ်။ 29.3 က staging နဲ့ production မတူတဲ့ ပြဿနာပါ။

ကာကွယ်ဖို့ lock timeout သတ်မှတ်ပါ (ဥပမာ `SET lock_timeout = '5s'`)။ Lock တစ်ခု ရဖို့ သတ်မှတ်ချိန်ထက် ပိုစောင့်ရရင် PostgreSQL က အဲဒီ statement ကို ရပ်ပြီး migration ကပဲ fail သွားမယ်။ ဒါပေမဲ့ စောင့်နေတဲ့ စက္ကန့်အနည်းငယ် အတွင်းမှာ နောက်က request တွေ တန်းစီနိုင်သေးတယ်။ Lock ရပြီးနောက် migration ဘယ်လောက်ကြာမလဲကိုလည်း ဒီ setting က မကန့်သတ်ဘူး၊ အဲဒါကို သီးသန့် စစ်ရမယ်။

Migration linter (ဥပမာ Squawk) ထားပါ။ "ဒီ migration က table rewrite လုပ်မယ်"၊ "index ကို `CONCURRENTLY` မပါဘဲ ဆောက်နေတယ်" လို သိပြီးသား SQL ပုံစံတွေကို ထောက်ပြတယ်၊ တကယ့် workload ပေါ်မှာ ဘာဖြစ်မလဲတော့ မပြောနိုင်ဘူး။ CI မှာ fail အောင် required check လုပ်ထားမှ gate ဖြစ်တယ်၊ မဟုတ်ရင် warning ပဲ (အခန်း ၂၅)။ `CREATE INDEX CONCURRENTLY` ကို transaction block ထဲမှာ run လို့ မရဘူးဆိုတာလည်း မှတ်ထားပါ။

Staging မှာ စမ်းစရာ နှစ်ခုရှိတယ်။ Scan၊ rewrite ကြာချိန်အတွက် production နဲ့ အရွယ်တူ data (anonymized ဒါမှမဟုတ် synthetic)၊ lock အတွက် တစ်ပြိုင်နက် ဖတ်/ရေးနေတာ ဒါမှမဟုတ် ဖွင့်ထားတဲ့ transaction ပါ။ Backfill ကို `UPDATE users SET ...` တစ်ခါတည်း မလုပ်ဘဲ batch လေးတွေ ခွဲပါ (ဥပမာ ၁,၀၀၀ ခုနဲ့ စမ်းကြည့်)။ Batch တစ်ခုချင်း commit ပြီးမှ နောက်တစ်ခု လုပ်ပြီး ကြားမှာ အနားပေးပါ။ Batch အရွယ်ကို contention နဲ့ replica lag တိုင်းပြီး ညှိပါ။

### 28.5 Backup: ရှိတာနဲ့ ပြန်ယူလို့ရတာ

2017 ဇန်နဝါရီ ၃၁ မှာ GitLab.com ရဲ့ engineer တစ်ယောက်က secondary database ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး primary မှာ command run မိတယ် (အသေးစိတ်ကို အခန်း ၄၀ မှာ)။ Primary ကနေ data 300 GB လောက် ဖျက်မိသွားတယ်။ ပြီးတော့ ပြန်ယူစရာ လမ်းတွေ ဘယ်လိုဖြစ်နေလဲ ကြည့်တော့ GitLab ရဲ့ postmortem အရ ဒီလိုပါ။

| ကာကွယ်ချက် | အခြေအနေ |
| --- | --- |
| `pg_dump` (S3 သို့) | တိတ်တဆိတ် fail နေတယ်။ PostgreSQL 9.2 tool နဲ့ 9.6 database ကို dump လုပ်နေလို့ပါ။ S3 bucket ဗလာ |
| Backup fail အကြောင်းကြားစနစ် | Error email ကို DMARC မပြင်ထားလို့ mail server က ငြင်းတယ်၊ ဘယ်သူမှ မသိ |
| Azure disk snapshot | NFS server တွေမှာ ဖွင့်ထားပြီး database server မှာ မဖွင့်ထား |
| Replication | Standby က ပင်မစက်ပျက်ရင် လွှဲသုံးဖို့ပါ။ ဒီဖြစ်ရပ်မှာ replication ရပ်သွားပြီး standby ကို ပြန်ဆောက်ဖို့ ရှင်းထားပြီးသားမို့ အဲဒီကနေ ပြန်မယူနိုင် |
| LVM snapshot | Staging ကို data ကူးဖို့ ပုံမှန် လုပ်ထားတာ (၂၄ နာရီလောက် အရင်က တစ်ခု)။ ဒီလမ်းက အလုပ်လုပ်ခဲ့တယ်။ ခြောက်နာရီလောက် အရင်က manual snapshot တစ်ခုလည်း ကံကောင်းလို့ ရှိနေ |

ခြောက်နာရီလောက် အရင်က LVM snapshot ကနေ ပြန်ယူရတယ်။ Staging ရဲ့ disk နှေးလို့ staging ကနေ production ကို ကူးတာတင် ၁၈ နာရီလောက် ကြာတယ်။ GitLab ရဲ့ ခန့်မှန်းချက်အရ project ၅,၀၀၀ လောက်နဲ့ comment ၅,၀၀၀ လောက်ရဲ့ database ပြောင်းလဲမှုတွေ ပျောက်ပြီး user account အသစ် ၇၀၀ လောက် ဆုံးရှုံးခဲ့တယ်။ Git repository နဲ့ wiki တွေကတော့ ကျန်ခဲ့တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာက ကာကွယ်ချက် ငါးခု (backup နည်း လေးခုနဲ့ အကြောင်းကြားစနစ်) ရှိပေမဲ့ staging အတွက် ကူးထားတဲ့ LVM မိတ္တူ တစ်ခုကလွဲရင် ကျန်တာ ရည်ရွယ်ထားတဲ့အတိုင်း အလုပ်မလုပ်ခဲ့ဘူး ဆိုတာပါ။ Equifax (အခန်း ၂၇) နဲ့ အတူတူပဲ၊ အလွှာရှိတာနဲ့ အလွှာအလုပ်လုပ်တာ မတူဘူး။ အဓိက အပေါက်တစ်ခုက failure ကို အသံတိတ်စေတဲ့ အပေါက် (email ငြင်းခံရတာ) ပါ၊ ဘယ်သူမှ မသိခဲ့ဘူး။ Restore ကို ပုံမှန် စမ်းဖို့ တာဝန်ရှိသူ မရှိတာကလည်း ပြန်ယူတာကို နှေးစေခဲ့တယ်။

Backup ကို ယုံကြည်ရဖို့ ဒီလိုလုပ်ပါ။

1. Restore ကို ပုံမှန် စမ်းပါ။ Backup ကို သီးခြား environment မှာ တကယ်ပြန်ယူပြီး app ကို run ကြည့်ပါ။ App တက်လာရုံနဲ့ မလုံလောက်ဘူး၊ နောက်ဆုံး ဘောင်ချာကို ဖွင့်ကြည့်၊ နေ့စဉ် စုစုပေါင်းကို တိုက်ကြည့်ပြီး ပြန်ယူလို့ရတဲ့ နောက်ဆုံး အရောင်းကို မှတ်ပါ။ Backup ရှိတယ်ဆိုတာနဲ့ ပြန်ယူပြီး လိုတဲ့ data ရမရ၊ ဘယ်လောက်ကြာမလဲ ဆိုတာ မတူဘူး၊ စမ်းမှ သိမယ်။
2. Fail အသိပေးချက်ကို မစောင့်ဘဲ backup အသစ် ရှိကြောင်းကို monitor လုပ်ပါ။ "နောက်ဆုံး အောင်မြင်တဲ့ backup က သတ်မှတ်ချိန်ထက် ဟောင်းနေရင် alert" ဆိုပြီး ထားပါ (ဥပမာ နေ့စဉ် backup ဆိုရင် ၂၄ နာရီကျော်ရင်)။ သတ်မှတ်ချိန်ကို backup schedule နဲ့ လက်ခံနိုင်တဲ့ data ဆုံးရှုံးမှုပေါ် မူတည်ပြီး ထားပါ။ Alert က လူတစ်ယောက်ဆီ တကယ် ရောက်လား စမ်းပါ။ Fail notification ကိုယ်တိုင် fail နိုင်တယ်။ မရှိတာကို စောင့်ကြည့်တာက ပိုခိုင်တယ် (dead man's switch)။
3. Restore အချိန်ကို တိုင်းပါ။ Backup ရှိပေမဲ့ GitLab လို ကူးတာတင် ၁၈ နာရီ ကြာရင် လက်ခံနိုင်လား။
4. Point-in-time recovery (PITR၊ အခန်း ၃၅) သုံးပါ။ နေ့စဉ် backup ပဲ ရှိရင် နောက်ဆုံး backup အောင်မြင်ပြီး ပြန်ယူလို့ရတယ် ဆိုရင်တောင် တစ်ရက်လောက်စာ data ပျောက်နိုင်တယ်။ PITR က base backup နဲ့ WAL ဒါမှမဟုတ် binlog archive ကို သုံးပြီး မှားတဲ့အချိန် မတိုင်ခင် အချိန်တစ်ခုကို ရွေးပြီး ပြန်ယူတာပါ။ ဒါပေမဲ့ ရှိတဲ့ backup နဲ့ log ကာလ အတွင်းမှာပဲ ရွေးလို့ရတယ်၊ ပြန်ယူတာ ဘယ်လောက်ကြာမလဲကလည်း သီးသန့် ကိစ္စပါ။
5. Backup ကို ဖျက်ဖို့ ခက်အောင် ထားပါ။ Production credential နဲ့ backup ကို ဖျက်လို့ရရင် attacker ဒါမှမဟုတ် မှားနေတဲ့ script က နှစ်ခုလုံးကို ဖျက်နိုင်တယ်။ App သုံးတဲ့ account ကို backup ဖျက်ခွင့် မပေးပါနဲ့။ မိတ္တူကို ဘယ်လောက်ကြာ ဖျက်မရအောင် ထားနိုင်လဲ (AWS Backup Vault Lock လို) သုံးနေတဲ့ စနစ်မှာ စစ်ပါ။

### 28.6 Code agent နဲ့ database

Agent နဲ့ database က အန္တရာယ်ကြီးနိုင်တဲ့ ပေါင်းစပ်မှုပါ။ ဖြစ်နိုင်တဲ့ ဥပမာတွေ ကြည့်ပါ။ Test fail နေတာကို pass အောင် agent က column ဖျက်တာ၊ constraint ဖြုတ်တာမျိုး schema ကို ပြင်သွားနိုင်တယ် (reward hacking၊ 19.4)။ Development DB ကို reset ဒါမှမဟုတ် drop လုပ်ခိုင်းထားတဲ့ agent က environment variable မှားနေရင် production ကို ထိသွားနိုင်တယ်။ Row တစ်ရာပဲ ရှိတဲ့ local DB မှာ migration စမ်းပြီး "အလုပ်ဖြစ်တယ်" လို့ ပြောနိုင်တယ် (28.4)။

ကာကွယ်ဖို့ အခိုင်မာဆုံးက agent ကို production DB credential လုံးဝ မပေးဘဲ production database ကို ရောက်လို့ မရတဲ့ သီးသန့် environment မှာ ထားတာပါ။ Read replica တောင် ကိုယ်ရေး data ပါရင် သတိထားပါ။ Migration ဖိုင် path ကို CODEOWNERS (အခန်း ၂၂) မှာ owner သတ်မှတ်ပြီး branch protection မှာ code owner approval ကို required လုပ်ပါ၊ migration linter ကိုလည်း required check လုပ်ပါ။ Agent instruction ထဲမှာ "Migration တိုင်းအတွက် app ဟောင်းနဲ့ အသစ် နှစ်ခုလုံး အလုပ်လုပ်လား၊ ဘာ lock ယူလဲ၊ rollback ဘယ်လိုလုပ်မလဲ ရေးပြပါ" လို့ ထည့်ပါ။ `DROP`, `TRUNCATE`, `WHERE` မပါတဲ့ `DELETE` ကို hook နဲ့လည်း တားပါ (အခန်း ၁၈)။ Hook က သူမြင်ရတဲ့ command ကိုပဲ စစ်နိုင်တယ်၊ database ခွင့် နယ်နိမိတ် မဟုတ်ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က local မှာ database reset လုပ်တာ၊ migration ကို ပြင်တာ၊ ဒါမှမဟုတ် ဖျက်တဲ့ SQL ကို run ဖို့ ကြိုးစားတာ တွေ့ခဲ့ရင်။ ဘယ် environment မှာလဲ၊ ဘာက တားလိုက်လဲ။

### 28.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Expand-contract | စည်းကမ်းနဲ့ tooling | Rename, drop မှာ | Rename, drop မှာ agent ကို ခိုင်း |
| Migration review | DBA CODEOWNERS နဲ့ linter | Linter နဲ့ senior review | Linter နဲ့ နောက်နေ့ ကိုယ်တိုင် ပြန်ဖတ် |
| Lock | Lock timeout default၊ online schema tool | Lock timeout | Lock timeout |
| Backup | PITR နဲ့ restore drill (ဥပမာ လစဉ်) | Managed DB PITR နဲ့ restore (ဥပမာ သုံးလတစ်ခါ) | Managed DB PITR နဲ့ restore ကို အနည်းဆုံး တစ်ခါ စမ်း၊ setup ပြောင်းတိုင်း ထပ်စမ်း |
| Monitor | "Last backup age" alert | Provider dashboard နဲ့ backup age alert | Provider alert ဖွင့်၊ ကိုယ့်ဆီ တကယ် ရောက်လား စမ်း |

One-man team အတွက် အလွယ်ဆုံးအကြံက provider က backup နဲ့ PITR ပေးတဲ့ managed database သုံးတာပါ။ ဒါပေမဲ့ PITR တကယ် ဖွင့်ထားလား၊ history ဘယ်လောက်ကြာ သိမ်းလဲ၊ ပြန်ယူလို့ရတဲ့ နောက်ဆုံးအချိန် (latest restorable time) ဘယ်တုန်းလဲ စစ်ပါ။ ပြီးရင် restore ကို အနည်းဆုံး တစ်ခါ တကယ် စမ်းပြီး restore setup ပြောင်းတိုင်း ထပ်စမ်းပါ။ ပထမဆုံး restore ကို incident နေ့ကျမှ မလုပ်ပါစေနဲ့။

## မှတ်ထားရန်

- Rolling deploy နဲ့ canary မှာ app ဗားရှင်းနှစ်ခု တစ်ပြိုင်နက် ရှိနိုင်တယ်၊ rollback ချိန်ကိုလည်း ထည့်စဉ်းစားပါ။ Database တစ်ခုတည်း မျှသုံးရင် schema က နှစ်ခုလုံးကို ထောက်ပံ့ရမယ်။
- Expand, migrate, contract ဆိုတဲ့ အစဉ်နဲ့ သွားပါ။ ဖျက်တဲ့ contract အဆင့်ကို နောက်ဆုံး၊ သက်သေရှိမှ လုပ်ပါ။
- Migration မှန်ပေမဲ့ lock ကြောင့် table ကို သုံးတဲ့ request တွေ ရပ်နိုင်တယ်။ Lock timeout, required linter, staging မှာ data အရွယ်နဲ့ တစ်ပြိုင်နက် load နဲ့ စမ်းတာနဲ့ ကာကွယ်ပါ။
- GitLab မှာ ကာကွယ်ချက် ငါးခု ရှိပေမဲ့ staging အတွက် ကူးထားတဲ့ မိတ္တူ တစ်ခုပဲ အသုံးဝင်ခဲ့တယ်။ Restore မစမ်းရသေးတဲ့ backup က ပြန်ယူလို့ရမှန်း သက်သေ မရှိသေးဘူး။
- Failure notification ကို မစောင့်ဘဲ backup ရှိကြောင်းကို monitor လုပ်ပါ။
- Agent ကို production DB credential မပေးဘဲ သီးသန့် environment မှာ ထားပါ။ ဖျက်တဲ့ SQL ကို hook နဲ့လည်း တားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး migration ငါးခုကို ကြည့်ပါ။ App ဗားရှင်းဟောင်းနဲ့ အလုပ်လုပ်ပါ့မလား။
2. Database backup ကို ဒီအပတ်အတွင်း သီးသန့် environment မှာ တကယ် restore လုပ်ကြည့်ပါ။ ဘယ်လောက်ကြာလဲ၊ ဘာအခက်အခဲ တွေ့လဲ။
3. နောက်ဆုံး backup ဘယ်တုန်းကလဲ ဆိုတာကို ဘယ်သူ ဘယ်လို သိလဲ။ Backup ရပ်သွားရင် ဘယ်နှရက်ကြာမှ သိမလဲ။
## Sources

- Sato, D. (2014). [ParallelChange](https://martinfowler.com/bliki/ParallelChange.html). martinfowler.com.
- PostgreSQL Documentation. [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)၊ [ALTER TABLE (17)](https://www.postgresql.org/docs/17/sql-altertable.html)၊ [PostgreSQL 18 release notes](https://www.postgresql.org/docs/release/18.0/).
- PostgreSQL Documentation. [Client Connection Defaults (`lock_timeout`)](https://www.postgresql.org/docs/current/runtime-config-client.html)၊ [Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)၊ [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)၊ [Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html).
- Squawk. [Rules overview](https://squawkhq.com/docs/rules).
- AWS Documentation. [Restoring a DB instance to a specified time (Amazon RDS)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)၊ [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
