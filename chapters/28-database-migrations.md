# အခန်း ၂၈ — Database နဲ့ migration အန္တရာယ်

![Chapter 28 illustration](../assets/chapter-28-database-migration.png)

> Column နာမည် ပြောင်းတဲ့ migration — စာကြောင်း တစ်ကြောင်း။
>
> ```sql
> ALTER TABLE users RENAME COLUMN name TO full_name;
> ```
>
> Review ရတယ်။ Test pass တယ်။ Deploy လုပ်တယ်။ Migration က အရင် run တယ်။ App ဗားရှင်း အသစ်က server ၁၀ လုံးပေါ် တစ်လုံးချင်း ရောက်နေတုန်း **ဗားရှင်း ဟောင်း** ကို run နေတဲ့ server ကိုးလုံးက `name` column ကို ရှာနေတယ်။ မရှိတော့ဘူး။ Error။
>
> Code မှားတာ မဟုတ်ဘူး။ Migration မှားတာ မဟုတ်ဘူး။ **အစီအစဉ်** မှားတာ။

## ဒီအခန်းပြီးရင်

- Database ပြောင်းလဲမှုက code ပြောင်းလဲမှုထက် ဘာကြောင့် ပိုအန္တရာယ် ရှိလဲ နားလည်မယ်။
- Expand-contract (parallel change) ပုံစံကို သုံးတတ်မယ်။
- Migration တစ်ခုက database ကို ဘယ်လို ပိတ်ဆို့နိုင်လဲ (lock) သိမယ်။
- Backup ရှိတာနဲ့ backup **ပြန်ယူလို့ ရတာ** ကွာခြားချက်ကို နားလည်မယ်။

### 28.1 Database က ဘာကြောင့် ကွာလဲ

အခန်း ၁၁ ရဲ့ ခဲတံ/ဘောပင်/တက်တူး နဲ့ ကြည့်ရင် —

| | Code | Database schema/data |
| --- | --- | --- |
| ပြန်ရုတ် | Deploy ဟောင်းကို ပြန်တင် — မိနစ်ပိုင်း | Column ဖျက်ပြီးရင် data ပျောက် — backup ကနေ ပြန်ယူရ |
| အခြေအနေ | Stateless — server အသစ်က အစကနေ စ | Stateful — data က ရှိနေဆဲ |
| ဗားရှင်း | Server တိုင်း တစ်ချိန်တည်း ပြောင်းစရာ မလို | Database တစ်ခုကို ဗားရှင်း အမျိုးမျိုးက တစ်ပြိုင်နက် သုံး |
| အရွယ်အစား | Data ပမာဏ နဲ့ မဆိုင် | Row ၁၀ ခုမှာ ၁ မီလီစက္ကန့်၊ row သန်း ၁၀၀ မှာ နာရီ |

ပွဲဦး scene ပြဿနာက တတိယ အချက်ပါ — **deploy အတွင်း ဗားရှင်း နှစ်ခု တစ်ပြိုင်နက် ရှိတယ်**။ Rolling deploy, canary (အခန်း ၂၉) သုံးရင် ဒါ မလွဲမသွေပါ။ Rollback (အခန်း ၃၁) လုပ်ရင်လည်း ဗားရှင်း ဟောင်းက schema အသစ်ကို တွေ့ရမယ်။

ဒါကြောင့် migration တိုင်း မေးရမယ့် မေးခွန်း —

> **App ဗားရှင်း ဟောင်းနဲ့ အသစ် နှစ်ခုလုံး ဒီ schema နဲ့ အလုပ်လုပ်လား**

### 28.2 Expand-contract

Danilo Sato (2014) က "parallel change" (expand-contract လို့လည်း ခေါ်) ကို အဆင့် သုံးဆင့်နဲ့ ရှင်းထားတယ် —

1. **Expand** — အသစ်ကို အဟောင်းနဲ့ ဘေးချင်းယှဉ် ထည့်။ နှစ်ခုလုံး အလုပ်လုပ်။
2. **Migrate** — သုံးသူ အားလုံးကို အဟောင်းကနေ အသစ်ဆီ တဖြည်းဖြည်း ရွှေ့။
3. **Contract** — အဟောင်းကို ဘယ်သူမှ မသုံးတော့မှ ဖယ်။

ပွဲဦး scene ရဲ့ column rename ကို ဒီလို ခွဲမယ် —

| Deploy | Schema | App |
| --- | --- | --- |
| ၁ (expand) | `full_name` column ထည့် (nullable) | `name` နဲ့ `full_name` **နှစ်ခုလုံး** ကို ရေး၊ `name` ကို ဖတ် |
| ၂ (backfill) | Row ဟောင်းတွေမှာ `full_name = name` (batch နဲ့) | မပြောင်း |
| ၃ (migrate) | — | `full_name` ကို ဖတ်၊ နှစ်ခုလုံး ဆက်ရေး |
| ၄ | — | `full_name` ကိုပဲ ရေး |
| ၅ (contract) | `name` column ဖျက် | — |

Deploy ငါးခါ — စာကြောင်း တစ်ကြောင်း အစား။ ပိုကြာတယ်။ ဒါပေမဲ့ —

- **အဆင့်တိုင်းမှာ ပြန်ရုတ်လို့ ရတယ်** — ပြဿနာ ရှိရင် ရှေ့ deploy ကို ပြန်တင်။ Schema က ဗားရှင်း နှစ်ခုလုံးကို ထောက်ပံ့ထားတယ်။
- **တက်တူး အဆင့် (contract) က နောက်ဆုံးမှ** — အဲ့ဒီအချိန် ရောက်ရင် `name` ကို ဘယ်သူမှ မသုံးတော့ကြောင်း log/metric နဲ့ သက်သေ ရှိပြီ။
- **အဆင့် ၄ နဲ့ ၅ ကြား အချိန်** — ရက်/ပတ် ထားနိုင်တယ်။ "ဖျက်ဖို့ လောစရာ မလို"။

ဒါက အခန်း ၁၅ ရဲ့ small batch နဲ့ အခန်း ၁၁ ရဲ့ "တက်တူးကို ခဲတံ အပိုင်းလေးတွေ အဖြစ် ခွဲ" ရဲ့ database ဗားရှင်းပါ။

### 28.3 Backward-compatible migration စည်းကမ်းများ

| လုပ်ချင်တာ | အန္တရာယ် | လုံခြုံတဲ့ နည်း |
| --- | --- | --- |
| Column ထည့် | NOT NULL + default မပါရင် app ဟောင်းရဲ့ INSERT fail | Nullable သို့မဟုတ် default နဲ့ ထည့် |
| Column ဖျက် | App ဟောင်း ဖတ်နေဆဲ | Code က အရင် မသုံးတော့ → နောက် deploy မှ ဖျက် |
| Column rename | App ဟောင်း ရှာမတွေ့ | Expand-contract (§28.2) |
| Type ပြောင်း | Data ပျောက်/ဖြတ် | Column အသစ် + backfill + ပြောင်း |
| Table ဖျက် | Data ပျောက် | Rename → ရက်အနည်းငယ် စောင့် → backup ပြီးမှ ဖျက် |
| NOT NULL ထည့် | Table တစ်ခုလုံး scan | Constraint ကို NOT VALID နဲ့ ထည့် → နောက်မှ VALIDATE (§28.4) |

### 28.4 Lock — migration က database ကို ပိတ်ဆို့ခြင်း

Migration တစ်ခုက မှန်နေပေမဲ့ **table ကို lock လုပ်ပြီး app တစ်ခုလုံး ရပ်** စေနိုင်တယ်။ PostgreSQL docs အရ —

- `ALTER TABLE` က သီးသန့် မဖော်ပြထားရင် **`ACCESS EXCLUSIVE`** lock ယူတယ် — အဲ့ဒီ table ကို ဖတ်တာ ရေးတာ အကုန် စောင့်ရ။
- **Non-volatile default** နဲ့ column ထည့်ရင် metadata ထဲပဲ သိမ်းလို့ table ကြီးလည်း မြန်တယ်။ **Volatile default** (`clock_timestamp()` လို) နဲ့ဆိုရင် table တစ်ခုလုံးနဲ့ index တွေကို ပြန်ရေး (rewrite) ရတယ်။
- `CHECK`/`NOT NULL` constraint ထည့်ရင် row တိုင်းကို scan ရတယ်။ `NOT VALID` နဲ့ ထည့်ရင် scan ကျော်ပြီး ချက်ချင်း commit လို့ရ၊ ပြီးမှ `VALIDATE CONSTRAINT` က ပိုပေါ့တဲ့ `SHARE UPDATE EXCLUSIVE` lock နဲ့ row ဟောင်းတွေကို စစ်တယ်။

ပြဿနာက — **development database မှာ row ၁၀၀ ပဲ ရှိလို့** ဒီကွာခြားချက်ကို မမြင်ရဘူး။ Production မှာ row သန်းချီ ရှိမှ ပေါ်တယ်။ ဒါက အခန်း ၄ ရဲ့ "စမ်းတဲ့ ပတ်ဝန်းကျင် နဲ့ တကယ့် ပတ်ဝန်းကျင် မတူ" ပြဿနာပါ။

ကာကွယ်နည်း —

- **Lock timeout** သတ်မှတ် — `SET lock_timeout = '5s'`။ Lock မရရင် migration fail — app ကို ပိတ်ဆို့ထားမယ့်အစား။
- **Migration linter** — "ဒီ migration က table rewrite လုပ်မယ်"၊ "index ကို `CONCURRENTLY` မပါဘဲ ဆောက်နေတယ်" ကို CI မှာ သတိပေး (gate — အခန်း ၂၅)။
- **Production-sized data နဲ့ စမ်း** — Staging မှာ production အရွယ်အစား (anonymized) data။
- **Backfill ကို batch နဲ့** — `UPDATE users SET ...` တစ်ခါတည်း အစား ၁,၀၀၀ ခုစီ၊ ကြားမှာ အနားပေး။

### 28.5 Backup — ရှိတာ vs ပြန်ယူလို့ ရတာ

2017 ဇန်နဝါရီ ၃၁ မှာ GitLab.com ရဲ့ engineer တစ်ယောက်က secondary database ရဲ့ data directory ကို ဖျက်ဖို့ ရည်ရွယ်ပြီး **primary** မှာ command run မိတယ် (အသေးစိတ် — အခန်း ၄၀)။ ~300 GB ပျောက်တယ်။ ပြီးတော့ backup တွေ ဘယ်လို ဖြစ်နေလဲ ကြည့်တော့ — GitLab ရဲ့ postmortem အရ —

| Backup နည်း | အခြေအနေ |
| --- | --- |
| `pg_dump` (S3 သို့) | **တိတ်တဆိတ် fail နေ** — PostgreSQL 9.2 tool နဲ့ 9.6 database ကို dump လို့။ Error email ကို DMARC မပြင်ထားလို့ mail server က ငြင်း။ S3 bucket **ဗလာ** |
| Azure disk snapshot | NFS server တွေမှာ ဖွင့်ထား၊ **database server မှာ မဖွင့်** |
| Replication | Secondary ကို ဖျက်ထားပြီ — ပြီးတော့ replication က failover အတွက်၊ recovery အတွက် မဟုတ် |
| LVM snapshot | Staging ကို data ကူးဖို့ လုပ်ထားတာ — ~၆ နာရီ အရင်က manual snapshot တစ်ခု ရှိနေ **ကံကောင်းလို့** |

နောက်ဆုံး ~၆ နာရီ အရင်က LVM snapshot ကနေ ပြန်ယူတယ်။ Staging ရဲ့ နှေးတဲ့ disk ကနေ ကူးရလို့ ~၁၈ နာရီ ကြာတယ်။ Project ~၅,၀၀၀၊ comment ~၅,၀၀၀၊ user account ~၇၀၀ ရဲ့ data ပျောက်တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာ — backup layer **ငါးခု** ရှိပေမဲ့ တစ်ခုမှ ရည်ရွယ်ထားတဲ့ အတိုင်း အလုပ် မလုပ်ခဲ့ဘူး။ Equifax (အခန်း ၂၇) နဲ့ အတူတူ — **layer ရှိ ≠ layer အလုပ်လုပ်**။ ပြီးတော့ အဓိက အပေါက်က **failure ကို အသံတိတ်** ဖြစ်စေတဲ့ အပေါက် (email ငြင်းခံရ) ပါ — ဘယ်သူမှ မသိဘူး။

Backup ကို ယုံကြည်ရဖို့ —

1. **Restore ကို ပုံမှန် စမ်း** — Backup ကို တကယ် ပြန်ယူပြီး app ကို run ကြည့်။ Restore မစမ်းရသေးတဲ့ backup က **backup မဟုတ်သေးဘူး**။
2. **Fail ကြောင်း အသိပေးချက်ကို မစောင့်ဘဲ "backup အသစ် ရှိကြောင်း" ကို monitor** — "နောက်ဆုံး အောင်မြင်တဲ့ backup ၂၄ နာရီ ထက် ဟောင်းနေရင် alert"။ Fail notification က fail နိုင်တယ်။ မရှိတာကို စောင့်ကြည့်တာက ပိုခိုင်တယ် (dead man's switch)။
3. **Restore အချိန်ကို တိုင်း** — Backup ရှိပေမဲ့ ပြန်ယူဖို့ ၁၈ နာရီ ကြာရင် လက်ခံနိုင်လား။
4. **Point-in-time recovery** (အခန်း ၃၅) — နေ့စဉ် backup က တစ်ရက်စာ data ပျောက်နိုင်တယ်။ WAL/binlog archive နဲ့ မိနစ်အဆင့် ပြန်ယူ။
5. **Backup ကို ဖျက်လို့ မရအောင်** — Production credential နဲ့ backup ကို ဖျက်လို့ ရရင် attacker (ဒါမှမဟုတ် မှားတဲ့ script) က နှစ်ခုလုံး ဖျက်နိုင်တယ်။

### 28.6 Code agent နဲ့ database

Agent နဲ့ database က အန္တရာယ် အမြင့်ဆုံး ပေါင်းစပ်မှု တစ်ခုပါ —

- Agent က "test pass အောင်" schema ကို ပြင်တတ်တယ် — column ဖျက်၊ constraint ဖြုတ်။
- Agent က development DB ကို reset/drop လုပ်တာ ပုံမှန် — environment variable မှားရင် production ဖြစ်နိုင်တယ်။
- Agent က migration ကို row ၁၀၀ ပဲ ရှိတဲ့ local DB မှာ စမ်းပြီး "အလုပ်ဖြစ်တယ်" ပြောမယ် (§28.4)။

ကာကွယ်နည်း —

- **Agent ကို production DB credential လုံးဝ မပေးနဲ့**။ Read replica တောင် ကိုယ်ရေး data ပါရင် သတိ။
- Migration ဖိုင်တွေကို CODEOWNERS (အခန်း ၂၂) + migration linter (gate)။
- Agent instruction — "Migration တိုင်းမှာ (၁) app ဟောင်း/အသစ် နှစ်ခုလုံး အလုပ်လုပ်လား (၂) lock ဘာယူလဲ (၃) rollback နည်း ရေးပြ"။
- `DROP`, `TRUNCATE`, `DELETE` without `WHERE` ကို hook နဲ့ တား (အခန်း ၁၈)။

### 28.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Expand-contract | စည်းကမ်း + tooling | Rename/drop မှာ | Rename/drop မှာ — agent ကို ခိုင်း |
| Migration review | DBA CODEOWNERS + linter | Linter + senior review | Linter + နောက်နေ့ ကိုယ်တိုင် |
| Lock | Lock timeout default, online schema tool | Lock timeout | Lock timeout |
| Backup | PITR + restore drill လစဉ် | Managed DB PITR + quarterly restore | Managed DB PITR + **တစ်ခါ restore စမ်း** |
| Monitor | "Last backup age" alert | Provider dashboard | Provider alert ဖွင့် |

One-man team အတွက် အလွယ်ဆုံး အကြံ — managed database (provider က backup/PITR ပေး) သုံးပြီး **တစ်ခါတော့ restore ကို တကယ် စမ်း** ပါ။ ပထမဆုံး restore ကို incident နေ့မှာ မလုပ်ပါစေနဲ့။

## မှတ်ထားရန်

- Deploy အတွင်း app ဗားရှင်း နှစ်ခု တစ်ပြိုင်နက် ရှိတယ်။ Schema က နှစ်ခုလုံးကို ထောက်ပံ့ရမယ်။
- Expand → migrate → contract။ Contract (ဖျက်ခြင်း) က နောက်ဆုံး၊ သက်သေ ရှိမှ။
- Migration မှန်ပေမဲ့ lock ကြောင့် app ရပ်နိုင်တယ်။ Lock timeout, linter, production အရွယ် data။
- GitLab — backup ငါးမျိုး၊ တစ်ခုမှ မအလုပ်လုပ်။ **Restore မစမ်းရသေးတဲ့ backup = backup မဟုတ်သေး**။
- Failure notification ထက် "backup ရှိကြောင်း" ကို monitor။
- Agent ကို production DB credential မပေး။ Destructive SQL ကို hook နဲ့ တား။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး migration ၅ ခုကို ကြည့်ပါ။ App ဗားရှင်း ဟောင်းနဲ့ အလုပ်လုပ်ပါ့မလား။
2. Database backup ကို ဒီအပတ်အတွင်း တကယ် restore လုပ်ကြည့်ပါ (သီးသန့် environment မှာ)။ ဘယ်လောက် ကြာလဲ။ ဘာ အခက်အခဲ တွေ့လဲ။
3. "နောက်ဆုံး backup ဘယ်တုန်းကလဲ" ကို ဘယ်သူ ဘယ်လို သိလဲ။ Backup ရပ်သွားရင် ဘယ်နှရက်ကြာမှ သိမလဲ။

## Sources

- Sato, D. (2014). [ParallelChange](https://martinfowler.com/bliki/ParallelChange.html). martinfowler.com.
- PostgreSQL Documentation. [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html).
- GitLab (2017). [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/).
