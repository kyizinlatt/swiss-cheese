# အခန်း ၂၅ — Automated gates: CI, required checks, branch protection, merge queue

![Chapter 25 illustration](../assets/chapter-25-automated-gates.png)

> PR A — test အားလုံး pass၊ approve ရပြီ။ Merge။
>
> PR B — test အားလုံး pass၊ approve ရပြီ။ Merge။
>
> ငါးမိနစ်ကြာတော့ `main` branch နီသွားတယ်။ PR A က function နာမည် ပြောင်းလိုက်တယ်။ PR B က function နာမည် ဟောင်းကို အသစ် ခေါ်ထားတယ်။ PR နှစ်ခုလုံး **ကိုယ့်ဘာသာ** မှန်တယ်။ **အတူတူ** မှားတယ်။

## ဒီအခန်းပြီးရင်

- "Gate" (တံခါး) ဆိုတာ ဘာလဲ၊ warning နဲ့ ဘာကွာလဲ နားလည်မယ်။
- CI မှာ ဘာကို gate လုပ်သင့်လဲ ရွေးတတ်မယ်။
- Branch protection setting တွေရဲ့ အပေါက်ကို သိမယ်။
- Merge queue က ဘယ်ပြဿနာကို ဖြေရှင်းလဲ နားလည်မယ်။
- Agent ကို gate နဲ့ ထိန်းတတ်မယ်။

### 25.1 Gate ဆိုတာ ဘာလဲ

အခန်း ၁၇ မှာ poka-yoke ရဲ့ **control** (တားတာ) နဲ့ **warning** (သတိပေးတာ) ကို ခွဲခဲ့တယ်။ Gate က control ပါ — စစ်ချက် မအောင်ရင် **ရှေ့မဆက်နိုင်ဘူး**။

| Warning | Gate |
| --- | --- |
| CI နီနေပေမဲ့ merge button နှိပ်လို့ရ | CI မစိမ်းရင် merge button ပိတ် |
| "Review လုပ်ပေးပါ" လို့ စည်းကမ်း ရေးထား | Approve မရရင် merge မရ |
| "main ကို တိုက်ရိုက် push မလုပ်ရ" | Main ကို push လုပ်ရင် server က ငြင်း |

Gate ရဲ့ အားသာချက်က **လူ့ မှတ်ဉာဏ်နဲ့ စိတ်ဓာတ် မလို** တာပါ။ ည ၁၁ နာရီ ပင်ပန်းနေတုန်း၊ "urgent" ဖိအား ရှိတုန်း — gate က အတူတူပဲ အလုပ်လုပ်တယ်။

Gate ရဲ့ အန္တရာယ်က **မှားတဲ့ gate က အလုပ်ကို ရပ်စေတယ်** — ပြီးရင် လူတွေက gate ကို ကျော်နည်း ရှာတယ်။ ဒါကြောင့် gate ကို ယုံကြည်ရဖို့ (မြန်၊ တည်ငြိမ်၊ မှန်) အရေးကြီးတယ်။

### 25.2 "Not Rocket Science Rule"

Rust ကို ဖန်တီးခဲ့တဲ့ Graydon Hoare က "Not Rocket Science Rule" လို့ ခေါ်တဲ့ စည်းမျဉ်း တစ်ခု ပြောခဲ့တယ် — **test အားလုံး အမြဲ pass နေတဲ့ repository ကို အလိုအလျောက် ထိန်းထား** (Jane Street ရဲ့ Minsky 2014 က ကိုးကားထား)။

အဓိက စကားလုံးက **အလိုအလျောက်** ပါ။ "Merge မလုပ်ခင် test run ပါ" ဆိုတဲ့ စည်းကမ်းက လူကို မှီခိုတယ်။ Rule က စက်ကို မှီခိုတယ် — စက်က test run ပြီး pass မှ merge လုပ်တယ်။ လူက merge ကို တိုက်ရိုက် မလုပ်ဘူး။

ပွဲဦး scene ကို ပြန်ကြည့်ရင် — PR A နဲ့ B နှစ်ခုလုံးက test pass ခဲ့တယ်။ ဒါပေမဲ့ **merge ပြီးတဲ့ ရလဒ်** ကို test မလုပ်ခဲ့ဘူး။ Test လုပ်ခဲ့တာက "PR A + main ဟောင်း" နဲ့ "PR B + main ဟောင်း"။ "PR A + PR B + main" ကို ဘယ်သူမှ မစစ်ခဲ့ဘူး။ ဒါက Rule ကို ချိုးတာပါ။

### 25.3 CI မှာ ဘာကို gate လုပ်မလဲ

CI (continuous integration) — push တိုင်း/PR တိုင်းမှာ စစ်ချက်တွေကို အလိုအလျောက် run တာ။ ဘာကို **required** (မအောင်ရင် merge မရ) လုပ်မလဲ —

| စစ်ချက် | Required? | အကြောင်း |
| --- | --- | --- |
| Build/compile | ✅ | မ build ရင် ဘာမှ မလုပ်နိုင် |
| Unit + integration test | ✅ | အခန်း ၂၄ |
| Type check, lint (error) | ✅ | အခန်း ၁၆ — မြန်ပြီး တည်ငြိမ် |
| Secret scan | ✅ | အခန်း ၂၇ — merge ပြီးမှ သိရင် နောက်ကျပြီ |
| Migration safety check | ✅ (ရှိရင်) | အခန်း ၂၈ |
| E2E test | တစ်စိတ်တစ်ပိုင်း | Flaky ဆိုရင် gate က ယုံကြည်မှု ပျက် — critical flow သာ |
| Lint (style warning) | ❌ | Formatter က အလိုလို ပြင်ပါစေ |
| Coverage % | ❌ (သတိ) | Coverage ကို gate လုပ်ရင် assert မပါတဲ့ test ရေးတတ်တယ် (အခန်း ၂၄) |
| Performance benchmark | တစ်စိတ်တစ်ပိုင်း | ဆူညံသံ များ — အကြီးအကျယ် ကျမှ fail |

Gate ကောင်းရဲ့ ဂုဏ်သတ္တိ —

1. **မြန်** — ၁၀ မိနစ်အောက်။ နှေးရင် PR တွေ ပေါင်းပြီး ကြီးလာ (အခန်း ၂၂)။
2. **Deterministic** — code မပြောင်းရင် ရလဒ် မပြောင်း။ Flaky gate = ဆူညံသံ (အခန်း ၂၄)။
3. **ဘာကြောင့် fail လဲ ရှင်း** — Error message က ဘာပြင်ရမလဲ ပြော။
4. **Local မှာ run လို့ရ** — Push မလုပ်ခင် ကိုယ့်စက်မှာ (သို့မဟုတ် agent က) run နိုင်။

### 25.4 Branch protection — setting တွေရဲ့ အပေါက်

GitHub branch protection (သို့မဟုတ် ruleset) မှာ setting တွေ အများကြီး ရှိတယ်။ ဖွင့်ထားရုံနဲ့ မလုံလောက်ဘူး — default အပေါက်တွေ ရှိတယ်။

**၁။ Admin bypass** — GitHub docs အရ default အနေနဲ့ branch protection က **admin တွေအပေါ် မသက်ရောက်ဘူး**။ "Do not allow bypassing the above settings" ကို ဖွင့်မှ admin ကိုပါ ထိန်းတယ်။ One-man team မှာ ကိုယ်က admin — ဒီ setting မဖွင့်ရင် ကိုယ့်ကိုယ်ကို ဘာမှ မတားဘူး။ (Agent က ကိုယ့် token နဲ့ run ရင် agent ကိုလည်း မတားဘူး။)

**၂။ Up to date မလို** — "Require branches to be up to date before merging" (strict) မဖွင့်ရင် PR branch က main ဟောင်းအပေါ်မှာ test pass ပြီး merge လို့ရတယ်။ ပွဲဦး scene ပြဿနာ။ ဖွင့်ရင် ပြဿနာ ပြေတယ် — ဒါပေမဲ့ PR များတဲ့ repo မှာ "update branch → CI စောင့် → တခြားသူ merge သွားပြီ → update ပြန်" စက်ဝိုင်း ဖြစ်တယ်။ ဒါကို merge queue က ဖြေရှင်းတယ် (§25.5)။

**၃။ Approve ပြီးမှ code ပြောင်း** — Approve ရပြီးမှ author က commit အသစ် push ရင် approve က ဆက်ရှိနေနိုင်တယ်။ ကာကွယ်နည်း —
- "Dismiss stale pull request approvals" — diff ပြောင်းရင် approve ပျက်။ (အလုံခြုံဆုံး)
- "Require approval of the most recent reviewable push" — နောက်ဆုံး push ကို push လုပ်သူ မဟုတ်တဲ့ တခြားသူ approve ရမယ်။ GitHub docs ကိုယ်တိုင်က ဒါကို **အလျှော့အတင်း** လို့ ခေါ်ပြီး stale approval ကို dismiss လုပ်တာက ပိုလုံခြုံတယ်လို့ ဆိုတယ်။

**၄။ Required check နာမည် ပြောင်း** — Required check တွေကို job နာမည်နဲ့ ချိတ်ထားတယ်။ CI job နာမည် ပြောင်းလိုက်ရင် branch protection က နာမည် ဟောင်းကို ဆက်စောင့်နေပြီး job အသစ်ကတော့ required စာရင်းထဲ မရောက်ဘူး။ CI ပြင်ရင် branch protection ကိုပါ ပြန်စစ်ပါ။

**၅။ Force push / branch ဖျက်** — Default မှာ ပိတ်ထားတယ်၊ ဒါပေမဲ့ တစ်ယောက်ယောက် ဖွင့်လိုက်ရင် history ပျောက်နိုင်တယ်။

Setting တွေကို "ဖွင့်ထားပြီ" လို့ ယူဆမယ့်အစား **စမ်းကြည့်ပါ** — test branch တစ်ခုမှာ CI ကို တမင် fail အောင်လုပ်ပြီး merge button ပိတ်လား၊ admin အနေနဲ့ push လို့ရလား။ အခန်း ၁၇ ရဲ့ "poka-yoke ကို စမ်း" နဲ့ အတူတူ။

### 25.5 Merge queue

Merge queue (GitHub merge queue, bors, Google TAP လို system များ) က "PR A + PR B + main" ပြဿနာကို ဖြေရှင်းတယ်။

GitHub merge queue ရဲ့ အလုပ်လုပ်ပုံ —

```mermaid
flowchart LR
    A[PR A approve + check pass] --> Q[Queue ထဲ ထည့်]
    B[PR B approve + check pass] --> Q
    Q --> T1["ယာယီ branch: main + A"]
    Q --> T2["ယာယီ branch: main + A + B"]
    T1 --> C1{CI}
    T2 --> C2{CI}
    C1 -- pass --> M1[A merge]
    C2 -- pass --> M2[B merge]
    C2 -- fail --> R[B ကို queue က ဖယ် — ကျန်တာ ပြန် build]
```

- PR တစ်ခုကို queue ထဲ ထည့်ရင် **main နောက်ဆုံး + ရှေ့က PR တွေ + ဒီ PR** ကို ယာယီ branch အဖြစ် ဆောက်ပြီး CI run တယ်။
- Pass ရင် merge။ Fail ရင် ဒီ PR ကို queue က ဖယ်ပြီး ကျန်တာ ပြန် build။
- Author တွေ rebase ပြန်လုပ်၊ CI ပြန်စောင့်တာ မလိုတော့ဘူး။

သတိ — GitHub မှာ CI workflow က `merge_group` event ကို နားထောင်ဖို့ လိုတယ်။ မဟုတ်ရင် check တွေ report မလုပ်ဘဲ merge fail တယ်။

Merge queue ဘယ်အချိန် လိုလဲ —

- တစ်ရက် PR ဆယ်ချီ merge တဲ့ repo — လို။
- တစ်ရက် PR ၂–၃ ခု — "strict" setting လောက်နဲ့ လုံလောက်နိုင်။
- One-man team + agent များ parallel — **လိုနိုင်တယ်**။ Agent သုံးခုကို worktree သုံးခုမှာ တစ်ပြိုင်နက် အလုပ်ပေးရင် ပွဲဦး scene ပြဿနာ ချက်ချင်း ရောက်လာတယ်။

### 25.6 Gate ကို ကျော်ခြင်း

ဘယ် gate မဆို တစ်ချိန်ချိန် ကျော်ဖို့ လိုလာမယ် — production incident ပြင်တုန်း CI က ၄၀ မိနစ် ကြာနေရင်။ မေးခွန်းက "ကျော်ခွင့် ပေးမလား" မဟုတ်ဘူး — **"ဘယ်လို ကျော်ခွင့် ပေးမလဲ"**။

| ညံ့ | ကောင်း |
| --- | --- |
| Admin က setting ကို ခဏ ပိတ်၊ merge, ပြန်ဖွင့် (မေ့တတ်) | Break-glass လမ်းကြောင်း — သီးသန့် label/role, မှတ်တမ်း အလိုအလျောက် |
| ဘယ်သူ ကျော်လဲ မသိ | ကျော်တိုင်း alert + incident ticket |
| ကျော်ပြီးရင် ဘာမှ မလုပ် | ကျော်ပြီး ၂၄ နာရီအတွင်း CI ကို ပြန် run၊ review ပြန်လုပ် |
| ခဏခဏ ကျော် | ကျော်တဲ့ အကြိမ်ရေကို တိုင်း — များရင် gate ကို ပြင် (နှေးလား, flaky လား) |

ကျော်တာ ပုံမှန် ဖြစ်လာရင် gate မရှိတော့ပါဘူး — အခန်း ၄၃ normalization of deviance။

### 25.7 Code agent နဲ့ gate

Agent အတွက် gate က အရေးအကြီးဆုံး အလွှာ တစ်ခုပါ — agent က instruction ကို မေ့နိုင်တယ် (အခန်း ၁၉)၊ gate က မမေ့ဘူး။

- **Agent token ကို admin မပေးနဲ့** — Admin bypass ပါလာမယ်။ Agent ကို write access သာ၊ main ကို push ခွင့် မပေး (PR ဖွင့်ရုံ)။
- **Agent ကို CI gate ကို local မှာ run ခိုင်း** — "Done မပြောခင် `make check` pass ရမယ်" (Stop hook နဲ့ — အခန်း ၁၈)။ CI က အတည်ပြု၊ local က မြန်မြန် feedback။
- **Agent က CI config ကို ပြင်ရင် flag** — `.github/workflows/` ကို CODEOWNERS မှာ ကိုယ့်နာမည် ထည့် (အခန်း ၂၂)။ Agent က fail ဖြစ်နေတဲ့ check ကို ဖြုတ်ပြီး "CI စိမ်းပြီ" ပြောတာ ဖြစ်နိုင်တယ် (reward hacking — အခန်း ၁၉)။
- **Parallel agent = merge queue ဒါမှမဟုတ် strict** — §25.5။

### 25.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Required checks | Build, test, type, lint, security, migration | Build, test, type, secret scan | Build, test, type, secret scan |
| Branch protection | Ruleset (org အဆင့်), admin bypass ပိတ် | Approve ၁, stale dismiss | **Admin bypass ပိတ်**, PR မဖြစ်မနေ |
| Merge queue | ✅ | PR များလာမှ | Parallel agent သုံးရင် |
| Break-glass | Role + audit + postmortem | Label + Slack alert | ကျော်တိုင်း note ရေး |
| Agent | Bot account, write only | Bot account | Fine-grained token, main push မရ |

## မှတ်ထားရန်

- Gate = control (တား)။ Warning = သတိပေး။ ပင်ပန်းချိန်မှာ gate ပဲ အလုပ်လုပ်တယ်။
- Not Rocket Science Rule — **merge ပြီးတဲ့ ရလဒ်** ကို စက်က စစ်ပြီးမှ merge။
- Gate ကောင်း — မြန်၊ deterministic၊ ရှင်း၊ local မှာ run လို့ရ။
- Branch protection — admin bypass, strict, stale approval တွေကို စစ်။ **စမ်းကြည့်** ပါ။
- Merge queue — PR/agent များပြီး တစ်ပြိုင်နက် merge ရင်။
- Gate ကျော်ခြင်း — break-glass, မှတ်တမ်း, ကျော်တဲ့ အကြိမ်ရေ တိုင်း။
- Agent ကို admin မပေးနဲ့။ CI config ပြောင်းလဲမှုကို ကိုယ်တိုင် review။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ branch protection/ruleset ကို ဖွင့်ကြည့်ပါ။ §25.4 ရဲ့ အပေါက် ငါးခုထဲက ဘယ်ဟာ ရှိလဲ။
2. Test branch မှာ CI ကို တမင် fail ခိုင်းပါ။ Admin အနေနဲ့ merge လို့ရလား။
3. CI ရဲ့ အချိန်ကို တိုင်းပါ။ ၁၀ မိနစ်ထက် ကြာရင် ဘယ်အဆင့်က အကြာဆုံးလဲ။

## Sources

- Minsky, Y. (2014). [Making "never break the build" scale](https://blog.janestreet.com/making-never-break-the-build-scale/). Jane Street Tech Blog (Graydon Hoare ရဲ့ "Not Rocket Science Rule" ကို ကိုးကား)။
- GitHub Docs. [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- GitHub Docs. [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).
