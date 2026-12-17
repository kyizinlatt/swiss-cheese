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
> Code မှားတာ မဟုတ်ဘူး။ Migration မှားတာလည်း မဟုတ်ဘူး။ အစီအစဉ် မှားတာ။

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
| ပြန်ရုပ်ပုံ | Deploy ဟောင်းကို ပြန်တင်ရုံ၊ မိနစ်ပိုင်း | Column ဖျက်ပြီးရင် data ပျောက်၊ backup ကနေ ပြန်ယူရ |
| အခြေအနေ | Stateless၊ server အသစ်က အစကနေ စ | Stateful၊ data က ရှိနေဆဲ |
| ဗားရှင်း | Server တိုင်း တစ်ချိန်တည်း ပြောင်းစရာ မလို | Database တစ်ခုကို ဗားရှင်းအမျိုးမျိုးက တစ်ပြိုင်နက် သုံး |
| အရွယ်အစား | Data ပမာဏနဲ့ မဆိုင် | Row ဆယ်ခုမှာ ၁ မီလီစက္ကန့်၊ row သန်း ၁၀၀ မှာ နာရီပိုင်း |

အစက ပြဿနာက တတိယအချက်ပါ။ Deploy အတွင်းမှာ ဗားရှင်းနှစ်ခု တစ်ပြိုင်နက် ရှိနေတယ်။ Rolling deploy, canary (အခန်း ၂၉) သုံးရင် ဒါ မလွဲမသွေပါ။ Rollback (အခန်း ၃၁) လုပ်ရင်လည်း ဗားရှင်းဟောင်းက schema အသစ်နဲ့ တွေ့ရမယ်။

ဒါကြောင့် migration တိုင်းမှာ မေးရမယ့် မေးခွန်းက တစ်ခုပဲ။ App ဗားရှင်းဟောင်းနဲ့ အသစ် နှစ်ခုလုံး ဒီ schema နဲ့ အလုပ်လုပ်လား။

### 28.2 Expand-contract

Danilo Sato (2014) က parallel change (expand-contract လို့လည်း ခေါ်တယ်) ကို အဆင့်သုံးဆင့်နဲ့ ရှင်းထားတယ်။ Expand မှာ အသစ်ကို အဟောင်းနဲ့ ဘေးချင်းယှဉ် ထည့်ပြီး နှစ်ခုလုံး အလုပ်လုပ်အောင် ထားတယ်။ Migrate မှာ သုံးသူအားလုံးကို အဟောင်းကနေ အသစ်ဆီ တဖြည်းဖြည်း ရွှေ့တယ်။ Contract မှာ အဟောင်းကို ဘယ်သူမှ မသုံးတော့မှ ဖယ်တယ်။

အစက column rename ကို ဒီလို ခွဲမယ်။

| Deploy | Schema | App |
| --- | --- | --- |
| ၁ (expand) | `full_name` column ထည့် (nullable) | `name` နဲ့ `full_name` နှစ်ခုလုံးကို ရေး၊ `name` ကို ဖတ် |
| ၂ (backfill) | Row ဟောင်းတွေမှာ batch နဲ့ `full_name = name` | မပြောင်း |
| ၃ (migrate) | | `full_name` ကို ဖတ်၊ နှစ်ခုလုံး ဆက်ရေး |
| ၄ | | `full_name` ကိုပဲ ရေး |
| ၅ (contract) | `name` column ဖျက် | |

စာကြောင်းတစ်ကြောင်းအစား deploy ငါးခါ ဖြစ်သွားတယ်။ ပိုကြာတယ်။ ဒါပေမဲ့ အဆင့်တိုင်းမှာ ပြန်ရုပ်လို့ရတယ်။ ပြဿနာရှိရင် ရှေ့ deploy ကို ပြန်တင်ရုံပဲ၊ schema က ဗားရှင်းနှစ်ခုလုံးကို ထောက်ပံ့ထားတယ်။ တက်တူးအဆင့် (contract) က နောက်ဆုံးမှ လာတယ်။ အဲဒီအချိန်ရောက်ရင် `name` ကို ဘယ်သူမှ မသုံးတော့ကြောင်း log နဲ့ metric နဲ့ သက်သေ ရှိနေပြီ။ အဆင့် ၄ နဲ့ ၅ ကြားမှာ ရက် ဒါမှမဟုတ် ပတ်ပိုင်း ထားလို့ရတယ်၊ ဖျက်ဖို့ လောစရာ မလိုဘူး။

ဒါက အခန်း ၁၅ က small batch နဲ့ အခန်း ၁၁ က "တက်တူးကို ခဲတံအပိုင်းလေးတွေ ခွဲ" ဆိုတာရဲ့ database ဗားရှင်းပါ။

### 28.3 Backward-compatible migration စည်းကမ်းများ

| လုပ်ချင်တာ | အန္တရာယ် | လုံခြုံတဲ့နည်း |
| --- | --- | --- |
| Column ထည့် | NOT NULL ဖြစ်ပြီး default မပါရင် app ဟောင်းရဲ့ INSERT fail | Nullable ဒါမှမဟုတ် default နဲ့ ထည့် |
| Column ဖျက် | App ဟောင်းက ဖတ်နေဆဲ | Code က အရင် မသုံးတော့အောင်လုပ်၊ နောက် deploy မှ ဖျက် |
| Column rename | App ဟောင်း ရှာမတွေ့ | Expand-contract (28.2) |
| Type ပြောင်း | Data ပျောက် ဒါမှမဟုတ် ဖြတ်တောက်ခံရ | Column အသစ်ထည့်၊ backfill၊ ပြောင်း |
| Table ဖျက် | Data ပျောက် | Rename လုပ်၊ ရက်အနည်းငယ် စောင့်၊ backup ပြီးမှ ဖျက် |
| NOT NULL ထည့် | Table တစ်ခုလုံး scan | Constraint ကို NOT VALID နဲ့ ထည့်ပြီး နောက်မှ VALIDATE (28.4) |

### 28.4 Lock: migration က database ကို ပိတ်ဆို့တာ

Migration မှန်နေပေမဲ့ table ကို lock လုပ်ပြီး app တစ်ခုလုံး ရပ်သွားစေနိုင်တယ်။ PostgreSQL docs အရ `ALTER TABLE` က သီးသန့် မဖော်ပြထားရင် `ACCESS EXCLUSIVE` lock ယူတယ်။ အဲဒီ table ကို ဖတ်တာ၊ ရေးတာ အကုန် စောင့်ရတယ်။ Non-volatile default နဲ့ column ထည့်ရင် metadata ထဲမှာပဲ သိမ်းလို့ table ကြီးလည်း မြန်တယ်။ Volatile default (`clock_timestamp()` လို) နဲ့ဆိုရင်တော့ table တစ်ခုလုံးနဲ့ index တွေကို ပြန်ရေး (rewrite) ရတယ်။ `CHECK` ဒါမှမဟုတ် `NOT NULL` constraint ထည့်ရင် row တိုင်းကို scan ရတယ်။ `NOT VALID` နဲ့ ထည့်ရင် scan ကို ကျော်ပြီး ချက်ချင်း commit လို့ရတယ်၊ ပြီးမှ `VALIDATE CONSTRAINT` က ပိုပေါ့တဲ့ `SHARE UPDATE EXCLUSIVE` lock နဲ့ row ဟောင်းတွေကို စစ်တယ်။

ပြဿနာက development database မှာ row တစ်ရာလောက်ပဲ ရှိလို့ ဒီကွာခြားချက်ကို မမြင်ရတာပါ။ Production မှာ row သန်းချီ ရှိမှ ပေါ်လာတယ်။ အခန်း ၄ က စမ်းတဲ့ ပတ်ဝန်းကျင်နဲ့ တကယ့်ပတ်ဝန်းကျင် မတူတဲ့ ပြဿနာပါ။

ကာကွယ်ဖို့ lock timeout သတ်မှတ်ပါ (`SET lock_timeout = '5s'`)။ Lock မရရင် app ကို ပိတ်ဆို့ထားမယ့်အစား migration ကပဲ fail သွားမယ်။ Migration linter ထားပါ။ "ဒီ migration က table rewrite လုပ်မယ်"၊ "index ကို `CONCURRENTLY` မပါဘဲ ဆောက်နေတယ်" ဆိုတာကို CI မှာ gate အနေနဲ့ သတိပေးပါ (အခန်း ၂၅)။ Staging မှာ production အရွယ်အစား data (anonymized) နဲ့ စမ်းပါ။ Backfill ကို `UPDATE users SET ...` တစ်ခါတည်း မလုပ်ဘဲ ၁,၀၀၀ ခုစီ batch နဲ့ ကြားမှာ အနားပေးပြီး လုပ်ပါ။

### 28.5 Backup: ရှိတာနဲ့ ပြန်ယူလို့ရတာ

2017 ဇန်နဝါရီ ၃၁ မှာ GitLab.com ရဲ့ engineer တစ်ယောက်က secondary database ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး primary မှာ command run မိတယ် (အသေးစိတ်ကို အခန်း ၄၀ မှာ)။ 300 GB လောက် ပျောက်တယ်။ ပြီးတော့ backup တွေ ဘယ်လိုဖြစ်နေလဲ ကြည့်တော့ GitLab ရဲ့ postmortem အရ ဒီလိုပါ။

| Backup နည်း | အခြေအနေ |
| --- | --- |
| `pg_dump` (S3 သို့) | တိတ်တဆိတ် fail နေတယ်။ PostgreSQL 9.2 tool နဲ့ 9.6 database ကို dump လုပ်နေလို့ပါ။ Error email ကို DMARC မပြင်ထားလို့ mail server က ငြင်းတယ်။ S3 bucket ဗလာ |
| Azure disk snapshot | NFS server တွေမှာ ဖွင့်ထားပြီး database server မှာ မဖွင့်ထား |
| Replication | Secondary ကို ဖျက်ထားပြီးပြီ။ Replication က failover အတွက်ပါ၊ recovery အတွက် မဟုတ် |
| LVM snapshot | Staging ကို data ကူးဖို့ လုပ်ထားတာ။ ခြောက်နာရီလောက် အရင်က manual snapshot တစ်ခု ကံကောင်းလို့ ရှိနေ |

ခြောက်နာရီလောက် အရင်က LVM snapshot ကနေ ပြန်ယူရတယ်။ Staging ရဲ့ နှေးတဲ့ disk ကနေ ကူးရလို့ ၁၈ နာရီလောက် ကြာတယ်။ Project ၅,၀၀၀ လောက်၊ comment ၅,၀၀၀ လောက်၊ user account ၇၀၀ လောက်ရဲ့ data ပျောက်တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာက backup အလွှာ ငါးခု ရှိပေမဲ့ တစ်ခုမှ ရည်ရွယ်ထားတဲ့အတိုင်း အလုပ်မလုပ်ခဲ့ဘူး ဆိုတာပါ။ Equifax (အခန်း ၂၇) နဲ့ အတူတူပဲ၊ အလွှာရှိတာနဲ့ အလွှာအလုပ်လုပ်တာ မတူဘူး။ အဓိကအပေါက်က failure ကို အသံတိတ်စေတဲ့ အပေါက် (email ငြင်းခံရတာ) ပါ၊ ဘယ်သူမှ မသိခဲ့ဘူး။

Backup ကို ယုံကြည်ရဖို့ ဒီလိုလုပ်ပါ။

1. Restore ကို ပုံမှန် စမ်းပါ။ Backup ကို တကယ်ပြန်ယူပြီး app ကို run ကြည့်ပါ။ Restore မစမ်းရသေးတဲ့ backup က backup မဟုတ်သေးဘူး။
2. Fail အသိပေးချက်ကို မစောင့်ဘဲ backup အသစ် ရှိကြောင်းကို monitor လုပ်ပါ။ "နောက်ဆုံး အောင်မြင်တဲ့ backup က ၂၄ နာရီထက် ဟောင်းနေရင် alert" ဆိုပြီး ထားပါ။ Fail notification ကိုယ်တိုင် fail နိုင်တယ်။ မရှိတာကို စောင့်ကြည့်တာက ပိုခိုင်တယ် (dead man's switch)။
3. Restore အချိန်ကို တိုင်းပါ။ Backup ရှိပေမဲ့ ပြန်ယူဖို့ ၁၈ နာရီ ကြာရင် လက်ခံနိုင်လား။
4. Point-in-time recovery (အခန်း ၃၅) သုံးပါ။ နေ့စဉ် backup ဆိုရင် တစ်ရက်စာ data ပျောက်နိုင်တယ်။ WAL ဒါမှမဟုတ် binlog archive နဲ့ မိနစ်အဆင့် ပြန်ယူလို့ရတယ်။
5. Backup ကို ဖျက်လို့မရအောင် ထားပါ။ Production credential နဲ့ backup ကို ဖျက်လို့ရရင် attacker ဒါမှမဟုတ် မှားနေတဲ့ script က နှစ်ခုလုံးကို ဖျက်နိုင်တယ်။

### 28.6 Code agent နဲ့ database

Agent နဲ့ database က အန္တရာယ်အမြင့်ဆုံး ပေါင်းစပ်မှုတစ်ခုပါ။ Agent က test pass အောင် schema ကို ပြင်တတ်တယ်၊ column ဖျက်တာ၊ constraint ဖြုတ်တာမျိုး။ Development DB ကို reset ဒါမှမဟုတ် drop လုပ်တာ agent အတွက် ပုံမှန်ပါ၊ environment variable မှားရင် production ဖြစ်သွားနိုင်တယ်။ Row တစ်ရာပဲ ရှိတဲ့ local DB မှာ migration စမ်းပြီး "အလုပ်ဖြစ်တယ်" လို့ ပြောမယ် (28.4)။

ကာကွယ်ဖို့ agent ကို production DB credential လုံးဝ မပေးပါနဲ့။ Read replica တောင် ကိုယ်ရေး data ပါရင် သတိထားပါ။ Migration ဖိုင်တွေကို CODEOWNERS (အခန်း ၂၂) နဲ့ migration linter gate နဲ့ ထိန်းပါ။ Agent instruction ထဲမှာ "Migration တိုင်းအတွက် app ဟောင်းနဲ့ အသစ် နှစ်ခုလုံး အလုပ်လုပ်လား၊ ဘာ lock ယူလဲ၊ rollback ဘယ်လိုလုပ်မလဲ ရေးပြပါ" လို့ ထည့်ပါ။ `DROP`, `TRUNCATE`, `WHERE` မပါတဲ့ `DELETE` ကို hook နဲ့ တားပါ (အခန်း ၁၈)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က local မှာ database reset လုပ်တာ၊ migration ကို ပြင်တာ၊ ဒါမှမဟုတ် ဖျက်တဲ့ SQL ကို run ဖို့ ကြိုးစားတာ တွေ့ခဲ့ရင်။ ဘယ် environment မှာလဲ၊ ဘာက တားလိုက်လဲ။

### 28.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Expand-contract | စည်းကမ်းနဲ့ tooling | Rename, drop မှာ | Rename, drop မှာ agent ကို ခိုင်း |
| Migration review | DBA CODEOWNERS နဲ့ linter | Linter နဲ့ senior review | Linter နဲ့ နောက်နေ့ ကိုယ်တိုင် ပြန်ဖတ် |
| Lock | Lock timeout default၊ online schema tool | Lock timeout | Lock timeout |
| Backup | PITR နဲ့ လစဉ် restore drill | Managed DB PITR နဲ့ သုံးလတစ်ခါ restore | Managed DB PITR နဲ့ တစ်ခါတော့ restore စမ်း |
| Monitor | "Last backup age" alert | Provider dashboard | Provider alert ဖွင့် |

One-man team အတွက် အလွယ်ဆုံးအကြံက provider က backup နဲ့ PITR ပေးတဲ့ managed database သုံးပြီး တစ်ခါတော့ restore ကို တကယ် စမ်းကြည့်ဖို့ပါ။ ပထမဆုံး restore ကို incident နေ့ကျမှ မလုပ်ပါစေနဲ့။

## မှတ်ထားရန်

- Deploy အတွင်း app ဗားရှင်းနှစ်ခု တစ်ပြိုင်နက် ရှိတယ်။ Schema က နှစ်ခုလုံးကို ထောက်ပံ့ရမယ်။
- Expand, migrate, contract ဆိုတဲ့ အစဉ်နဲ့ သွားပါ။ ဖျက်တဲ့ contract အဆင့်ကို နောက်ဆုံး၊ သက်သေရှိမှ လုပ်ပါ။
- Migration မှန်ပေမဲ့ lock ကြောင့် app ရပ်နိုင်တယ်။ Lock timeout, linter, production အရွယ် data နဲ့ ကာကွယ်ပါ။
- GitLab မှာ backup ငါးမျိုး ရှိပေမဲ့ တစ်ခုမှ အလုပ်မလုပ်ခဲ့ဘူး။ Restore မစမ်းရသေးတဲ့ backup က backup မဟုတ်သေးဘူး။
- Failure notification ကို မစောင့်ဘဲ backup ရှိကြောင်းကို monitor လုပ်ပါ။
- Agent ကို production DB credential မပေးပါနဲ့။ ဖျက်တဲ့ SQL ကို hook နဲ့ တားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး migration ငါးခုကို ကြည့်ပါ။ App ဗားရှင်းဟောင်းနဲ့ အလုပ်လုပ်ပါ့မလား။
2. Database backup ကို ဒီအပတ်အတွင်း သီးသန့် environment မှာ တကယ် restore လုပ်ကြည့်ပါ။ ဘယ်လောက်ကြာလဲ၊ ဘာအခက်အခဲ တွေ့လဲ။
3. နောက်ဆုံး backup ဘယ်တုန်းကလဲ ဆိုတာကို ဘယ်သူ ဘယ်လို သိလဲ။ Backup ရပ်သွားရင် ဘယ်နှရက်ကြာမှ သိမလဲ။
## Sources

- Sato, D. (2014). [ParallelChange](https://martinfowler.com/bliki/ParallelChange.html). martinfowler.com.
- PostgreSQL Documentation. [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
