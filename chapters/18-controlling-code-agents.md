# အခန်း ၁၈ — Code agent ကို စည်းကမ်းထိန်းခြင်း: context, instructions, hooks, sandbox, permission

![Chapter 18 illustration](../assets/chapter-18-agent-boundaries.png)

> Developer တစ်ယောက်က agent ရဲ့ instruction file ကို ခြောက်လလောက် ဖြည့်လာတယ်။ Incident တစ်ခုဖြစ်တိုင်း rule တစ်ခု ထပ်ထည့်တယ်။ "Migration ဖိုင်ကို မပြင်ပါနဲ့"။ "Test ကို မဖျက်ပါနဲ့"။ "Production URL ကို မသုံးပါနဲ့"။ ဖိုင်က စာကြောင်း ၆၀၀ ဖြစ်သွားပြီ။
>
> တစ်နေ့ agent က migration ဖိုင်ကို ပြင်လိုက်တယ်။ အဲဒီ rule က ဖိုင်ရဲ့ စာကြောင်း ၄၁၂ မှာ ရှိတယ်။ Agent ကို မေးတော့ "တောင်းပန်ပါတယ်၊ အဲဒီ rule ကို လွတ်သွားပါတယ်" တဲ့။
>
> Rule တွေက ကာကွယ်မှု မဟုတ်ဘူးလို့ ပြောတာ မဟုတ်ပါဘူး။ ဒါပေမဲ့ ဒီ rule အတွက် instruction တစ်ခုတည်းဆိုတာ အလွှာတစ်ခုပဲ ရှိတာ။ အဲဒီအလွှာမှာလည်း အပေါက်ကြီးကြီး ရှိတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ကိုယ့် agent instruction file ထဲမှာ ရေးထားတဲ့ rule ကို agent က လွတ်သွားတာ၊ ဒါမှမဟုတ် ဖိုင်ကြီးလာလို့ ပြန်ရှင်းခဲ့ရတာ။ ဖိုင်က ဘယ်လောက်ရှည်ခဲ့လဲ၊ ဘယ် rule တွေကို ဘာနဲ့ အစားထိုးခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Code agent ကို ထိန်းတဲ့ အလွှာငါးခု (context, instructions, hooks, sandbox, permission) ကို ခွဲသိမယ်။
- အလွှာတစ်ခုချင်း ဘာကို ကောင်းကောင်းဖမ်းလဲ၊ ဘယ်မှာ အပေါက်ရှိလဲ သိမယ်။
- Instruction file ကို ဖြည့်နေတာထက် rule ကို မှန်တဲ့အလွှာမှာ ထားတာ ဘာလို့ အရေးကြီးလဲ နားလည်မယ်။

### 18.1 အလွှာငါးခု

Code agent ကို ထိန်းတာဟာ Swiss cheese ချပ်တွေကို ထပ်တာပါပဲ။

```mermaid
flowchart LR
  A["Agent"] --> C["Context\nဘာသိလဲ"]
  C --> I["Instructions\nဘာလုပ်ရမလဲ"]
  I --> H["Hooks\nစက်က စစ်"]
  H --> S["Sandbox\nဘယ်အထိ ရောက်နိုင်လဲ"]
  S --> P["Permission\nဘာကို လူ ခွင့်ပြုရမလဲ"]
  P --> W["ပြင်ပကမ္ဘာ\nfiles, prod, network"]
```

| အလွှာ | ဘာလဲ | အမျိုးအစား (အခန်း ၁၇) |
| --- | --- | --- |
| Context | Agent မြင်ရတဲ့ ဖိုင်၊ docs၊ ရာဇဝင် | အသိ |
| Instructions | AGENTS.md ဒါမှမဟုတ် CLAUDE.md၊ prompt၊ skill | Warning (agent က ရွေးပြီး လိုက်) |
| Hooks | Tool မသုံးခင် ဒါမှမဟုတ် သုံးပြီး run တဲ့ script | Control (စက်က စစ်၊ တား) |
| Sandbox | Filesystem, network, process ကန့်သတ်ချက် | Control (ရောက်လို့ကို မရ) |
| Permission | ဘယ် action ကို လူ approve လုပ်ရမလဲ | လူ (human-in-the-loop) |

### 18.2 Context: agent ဘာသိလဲ

Agent ရဲ့ အမှားအများစုက မသိလို့ ဖြစ်တာပါ။ ရှိပြီးသား function (အခန်း ၁၄)၊ ADR (အခန်း ၁၀)၊ domain rule (အခန်း ၅ က tacit knowledge) တွေကို မသိဘူး။

ကောင်းတဲ့ context မှာ ဘာလို့လုပ်ရလဲ ဆိုတဲ့ ရည်ရွယ်ချက် (PR-FAQ, plan၊ အခန်း ၈) ပါတယ်။ Given–When–Then ဥပမာ (အခန်း ၁၃) ပါတယ်။ "Architecture ဆုံးဖြတ်ချက်တွေက `docs/adr/` မှာ" ဆိုပြီး ဘယ်မှာ ရှာရမလဲ ပါတယ်။ ပြီးတော့ တိုတယ်။ များလွန်းရင် အရေးကြီးတာ ပျောက်သွားတယ်။

Context မှာ အပေါက်သုံးခု ရှိတယ်။ ပထမက ရှည်လွန်းတာ။ Nelson Liu တို့ရဲ့ 2023 လေ့လာမှု "Lost in the Middle" မှာ language model တွေဟာ context ရှည်တဲ့အခါ အစနဲ့ အဆုံးက အချက်အလက်ကို ပိုကောင်းကောင်း သုံးပြီး အလယ်ကဟာကို လွတ်တတ်တယ်လို့ တွေ့တယ်။ အစက ဇာတ်လမ်းရဲ့ စာကြောင်း ၄၁၂ ပေါ့။ ဒုတိယက ဟောင်းနေတာ။ Docs က code နဲ့ မကိုက်တော့ရင် (work-as-imagined၊ အခန်း ၅) agent က docs ကို ယုံပြီး မှားတယ်။ တတိယက compaction။ Session ရှည်လာရင် context ကို အကျဉ်းချုပ် (compact) လုပ်တဲ့အခါ အသေးစိတ်တွေ ပျောက်နိုင်တယ်။ "ဒီ folder ကို မထိနဲ့" ဆိုတာ အကျဉ်းချုပ်ထဲ မပါတော့ရင် agent မသိတော့ဘူး (အခန်း ၂ က အပေါက်ရွေ့တာ)။

### 18.3 Instructions: rule တွေ

Instruction file (AGENTS.md, CLAUDE.md စသည်) က agent ရဲ့ စည်းကမ်းစာအုပ်ပါ။

ဒါပေမဲ့ instruction ဆိုတာ warning poka-yoke (အခန်း ၁၇) ပါ။ Agent က များသောအားဖြင့် လိုက်ပေမဲ့ အာမခံ မရှိဘူး။ များလေ လိုက်နိုင်မှု နည်းလေပါ။ 2025 မှာ Daniel Jaroslawicz တို့ရဲ့ "How Many Instructions Can LLMs Follow at Once?" လေ့လာမှုက model ၂၀ ကို instruction အရေအတွက် တိုးပြီး စမ်းတယ်။ Instruction ၅၀၀ မှာ အကောင်းဆုံး frontier model တွေတောင် ၆၈% လောက်ပဲ လိုက်နိုင်တယ်။ စောစောရေးထားတဲ့ instruction ကို ပိုလိုက်တဲ့ bias လည်း ရှိတယ်။ Rule တစ်ရာလောက် ရှိလာရင် တစ်ခုနဲ့တစ်ခု ဆန့်ကျင်တာတွေ ပေါ်လာပြီး agent က တစ်ခုကို ရွေးရတယ် (အခန်း ၄၁)။ Rule ကို ထည့်ပေမဲ့ ဖြုတ်ဖို့ မေ့တတ်တော့ ဘယ် rule က ဘယ် incident ကြောင့်လဲ မသိတော့ဘူး (rule drift၊ အခန်း ၄၄)။

ကောင်းတဲ့ instruction ရေးချင်ရင် တိုတိုထားပါ။ Rule တိုင်းကို "ဒါမရှိရင် agent ဘာမှားမလဲ" လို့ မေးပြီး အဖြေမရှိရင် ဖြုတ်ပါ။ အရေးကြီးဆုံးကို ထိပ်ဆုံးမှာ ထားပါ။ ဘာလို့လဲ ဆိုတာ ထည့်ပါ။ "Migration ဖိုင် မပြင်နဲ့၊ production မှာ run ပြီးသားမို့ ပြင်ရင် database နဲ့ မကိုက်တော့ဘူး" ဆိုတာက "Migration ဖိုင် မပြင်နဲ့" ထက် ပိုလိုက်ကြတယ်။ အခြေအနေအသစ်မှာ agent ကိုယ်တိုင် ချိန်ဆနိုင်လို့ပါ။ နောက်ဆုံး instruction တစ်ခုတည်းကို မယုံပါနဲ့။ အရေးကြီးတဲ့ rule ကို hook, sandbox, permission နဲ့ ထပ်ထိန်းပါ။

### 18.4 Hooks: စက်က စစ်

Hook ဆိုတာ agent ရဲ့ lifecycle ထဲက အချိန်တချို့ (tool မသုံးခင်၊ သုံးပြီး၊ task ပြီးချိန်) မှာ အမြဲ run တဲ့ script ပါ။ Claude Code docs အရ hook ရဲ့ အဓိကတန်ဖိုးက deterministic control ပါ။ Agent က run ဖို့ ရွေးမလား ဆိုတာကို မမှီခိုဘဲ action တချို့ကို အမြဲ ဖြစ်စေတယ်။

အစက ဇာတ်လမ်းကို hook နဲ့ ဖြေရှင်းရင် ဒီလိုပါ။

```bash
# PreToolUse hook: ဖိုင်မပြင်ခင် run
# migrations/ အောက်က ရှိပြီးသားဖိုင်ကို ပြင်ရင် ငြင်း
if [[ "$FILE" == migrations/* ]] && git ls-files --error-unmatch "$FILE" >/dev/null 2>&1; then
  echo "Existing migrations are immutable. Create a new migration instead." >&2
  exit 2   # block
fi
```

| အချိန် | ဥပမာ |
| --- | --- |
| Tool မသုံးခင် (PreToolUse) | ဖိုင် path စစ်၊ command ထဲမှာ `rm -rf` ဒါမှမဟုတ် `--force` ပါလား စစ်၊ secret ပါလား စစ်ပြီး တား |
| Tool သုံးပြီး (PostToolUse) | Formatter, type check, lint run ပြီး error ကို agent ဆီ ပြန်ပေး |
| Task ပြီးချိန် (Stop) | Test အကုန် run၊ uncommitted change ရှိလား စစ်၊ မပြီးသေးရင် agent ကို ဆက်လုပ်ခိုင်း |

Hook မှာလည်း အပေါက်ရှိတယ်။ ကြိုမြင်ပြီး pattern ရေးထားတဲ့ အမှားကိုပဲ ဖမ်းတယ်။ ကျော်နည်းလည်း ရှိတယ်။ `rm -rf` ကို တားရင် agent က `find -delete` ကို သုံးနိုင်တယ်။ Hook က command string ကို စစ်နေသရွေ့ ကျော်ဖို့လမ်း အမြဲရှိတယ်၊ ဒါကြောင့် sandbox လိုတယ်။ Hook ကိုယ်တိုင်မှာ bug ရှိနိုင်တယ်။ Path pattern မှားနေရင် ကာကွယ်မှု မရှိဘဲ ရှိတယ်လို့ ထင်နေမယ်။ Hook ကိုလည်း test လုပ်ပါ။

### 18.5 Sandbox: ရောက်လို့ကို မရ

Sandbox ဆိုတာ agent ရဲ့ ပတ်ဝန်းကျင်ကို ကန့်သတ်ထားတာပါ။ Filesystem မှာ project folder ထဲကိုပဲ ရေးနိုင်ပြီး `~/.ssh`, `~/.aws` ကို မမြင်ရဘူး။ Network မှာ package registry, GitHub လို allowlist ထဲက host တွေကိုပဲ ရောက်နိုင်ပြီး production database host ကို မရောက်နိုင်ဘူး။ Credential အနေနဲ့ production key မရှိဘဲ staging key ပဲ ရှိတယ်။ Process က container ဒါမှမဟုတ် VM ထဲမှာ run ပြီး ပျက်ရင် ပစ်ပြီး အသစ်ဖန်တီးလို့ရတယ်။

Sandbox က blast radius (အခန်း ၄) ကို ကန့်သတ်တဲ့ အလွှာပါ။ Agent က context မသိလို့ဖြစ်ဖြစ်၊ instruction လွတ်လို့ဖြစ်ဖြစ်၊ hook ကို ကျော်လို့ဖြစ်ဖြစ်၊ production ကို ရောက်လို့ကို မရရင် production မပျက်ဘူး။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရင် "Production URL ကို မသုံးပါနဲ့" ဆိုတဲ့ rule ထက် production credential ကို agent environment ထဲ မထားတာက အများကြီး ပိုခိုင်မာတယ်။

Sandbox ရဲ့ အပေါက်ကတော့ sandbox အတွင်းမှာ ပျက်စီးမှု ဖြစ်နိုင်သေးတာပါ။ Project folder ထဲက ဖိုင်ဖျက်တာ၊ git history ရှုပ်တာ မျိုး။ ဒီအတွက် git နဲ့ backup က ပြန်ထူတဲ့ အလွှာပါ။ "အလုပ်ဖြစ်ဖို့" ဆိုပြီး network ကို အကုန်ဖွင့်ထားရင် sandbox က နာမည်သက်သက်ပဲ ဖြစ်သွားမယ်။ Sandbox ကျော်ဖို့ approval ခဏခဏ ပေးနေရရင်လည်း approval fatigue (အခန်း ၁) ဖြစ်လာမယ်။

### 18.6 Permission: လူက ဘယ်မှာ ဆုံးဖြတ်လဲ

Permission ဆိုတာ agent ရဲ့ action တချို့ကို လူ approve လုပ်မှ ရအောင် ထားတာပါ (human-in-the-loop)။

အခန်း ၁ နဲ့ ၁၁ ကို ပေါင်းကြည့်ရင် ဒီလိုပါ။

| Action | Permission |
| --- | --- |
| ဖတ်တာ (file, search, docs) | အလိုအလျောက် ခွင့်ပြု |
| Sandbox ထဲ ရေးတာ၊ test run တာ | အလိုအလျောက် ခွင့်ပြု |
| Local branch မှာ git commit | အလိုအလျောက် ဒါမှမဟုတ် session မှာ တစ်ခါ |
| Push၊ PR ဖွင့် | Session မှာ တစ်ခါ ဒါမှမဟုတ် action တိုင်း |
| Sandbox အပြင် network | Host အလိုက် ခွင့်ပြု |
| Production၊ data ဖျက်၊ ငွေ၊ message ပို့ | Action တိုင်း။ ဘာလဲ၊ ဘယ်မှာလဲ၊ ပြန်ရုပ်လို့ရလား ပြပြီးမှ |

Permission ရဲ့ အပေါက်က approval fatigue ပါ။ အန္တရာယ်မရှိတာကို မမေးမှ အန္တရာယ်ရှိတာကို မေးတဲ့အခါ လူက တကယ်ဖတ်မယ်။ "Allow all" mode ကို ဖွင့်ချင်စိတ် ပေါ်လာရင် permission setting က မေးလွန်းနေပြီ ဆိုတဲ့ အချက်ပြပါ။ Allow all ကို ဖွင့်မယ့်အစား ဘေးကင်းတာတွေကို allowlist ထဲထည့်ပြီး sandbox နဲ့ ကာကွယ်ပါ။

### 18.7 အလွှာတွေကို ဘယ်လိုပေါင်းမလဲ

အစက ဇာတ်လမ်းရဲ့ rule သုံးခုကို အလွှာငါးခုနဲ့ ခွဲကြည့်ရအောင်။

| Rule | Context | Instruction | Hook | Sandbox | Permission |
| --- | --- | --- | --- | --- | --- |
| Migration မပြင် | ADR မှာ migration ကို immutable လို့ ရေး | တိုတို၊ ဘာလို့လဲ ပါ | ရှိပြီးသား migration ကို ပြင်ရင် ငြင်း | | |
| Test မဖျက် | | ရေးထား | Test အရေအတွက် လျော့ရင် Stop hook က fail | | |
| Prod မထိ | Docs မှာ staging URL ကို ပြ | ရေးထား | | Prod credential၊ prod host မရှိ | Prod action ကို ငြင်း |

Rule က တစ်လမ်းသွား (အခန်း ၁၁) ဖြစ်လေ အလွှာများများ ထပ်လေပါ။ အရေးကြီးဆုံး rule တွေကို instruction တစ်ခုတည်းနဲ့ မထားပါနဲ့။

Incident တစ်ခု ဖြစ်တိုင်း rule ထပ်ထည့်မယ့်အစား ဒီအစဉ်နဲ့ မေးပါ။

1. ဒါ context ပြဿနာလား (agent မသိလို့လား)။ ဟုတ်ရင် docs ဒါမှမဟုတ် ADR ကို ပြင်ပါ။
2. Hook နဲ့ တားလို့ရလား။ ရရင် hook ရေးပါ။
3. Sandbox နဲ့ ရောက်လို့မရအောင် လုပ်လို့ရလား။ ရရင် credential ဒါမှမဟုတ် network ကို ဖယ်ပါ။
4. ဒါတွေ မရမှ instruction ထည့်ပါ။ တိုတို၊ ဘာလို့လဲ ပါပြီး ထိပ်ပိုင်းမှာ ထားပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ကိုယ့် project မှာ rule တစ်ခုကို instruction ကနေ hook ဒါမှမဟုတ် sandbox ကို ရွှေ့လိုက်တဲ့ ဥပမာ။ ဘာကြောင့် ရွှေ့ဖြစ်လဲ၊ ရွှေ့ပြီးနောက် ဘာပြောင်းသွားလဲ။

### 18.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| အလွှာ | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Context | Shared docs၊ ADR၊ internal search | README၊ ADR | Plan file နဲ့ ADR၊ တိုတို |
| Instructions | Org-wide နဲ့ repo instruction၊ review | Repo AGENTS.md | Global နဲ့ repo၊ စာကြောင်း ၂၀၀ အောက် |
| Hooks | Central policy hook | Pre-commit နဲ့ agent hook | Migration, secret, test-count hook |
| Sandbox | Managed dev environment၊ network policy | Container | Container ဒါမှမဟုတ် cloud sandbox၊ prod key မထား |
| Permission | Org policy၊ audit | Allowlist | Allowlist နဲ့ တစ်လမ်းသွားကိစ္စမှာ အမြဲမေး |

## မှတ်ထားရန်

- Agent ကို ထိန်းတဲ့ အလွှာငါးခုက context, instructions, hooks, sandbox, permission။ တစ်ခုတည်းဆိုရင် အပေါက်ရှိတယ်။
- Context ရှည်ရင် အလယ်က ပျောက်တယ်၊ ဟောင်းရင် လွဲတယ်၊ compact လုပ်ရင် ပျောက်တယ်။
- Instructions က warning ပါ။ များလေ လိုက်နိုင်မှု နည်းလေ။ တိုတိုထား၊ ဘာလို့လဲ ထည့်၊ အရေးကြီးတာကို ထိပ်မှာ ထားပါ။
- Hooks က deterministic ဖြစ်ပေမဲ့ ကြိုမြင်တာကိုပဲ ဖမ်းတယ်။ Hook ကိုလည်း test လုပ်ပါ။
- Sandbox က ရောက်လို့ကို မရအောင်လုပ်ပြီး blast radius ကို ကန့်သတ်တယ်။ Prod credential ကို agent environment ထဲ မထားပါနဲ့။
- Permission မှာ ဘေးကင်းတာကို မမေးမှ အန္တရာယ်ရှိတာကို လူက တကယ်ဖတ်မယ်။
- Incident ဖြစ်ရင် rule ထပ်ထည့်မယ့်အစား context, hook, sandbox, instruction အစဉ်နဲ့ စဉ်းစားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် agent instruction file ကို ဖွင့်ပါ။ စာကြောင်း ဘယ်နှကြောင်းလဲ၊ rule ဘယ်နှခုလဲ။
2. Rule တစ်ခုချင်းဘေးမှာ C (context ပြင်ရင် မလိုတော့)၊ H (hook နဲ့ အစားထိုးလို့ရ)၊ S (sandbox နဲ့ အစားထိုးလို့ရ)၊ I (instruction ပဲ ဖြစ်ရမယ်)၊ X (မလိုတော့) ရေးပါ။
3. X တွေကို ဖြုတ်ပါ။ H ဒါမှမဟုတ် S တစ်ခုကို ဒီအပတ် အကောင်အထည်ဖော်ပါ။
4. Agent environment မှာ production credential ရှိလား စစ်ပါ။ Value မပြဘဲ နာမည်တွေပဲ ကြည့်ပါ (`env | cut -d= -f1 | grep -iE "prod|key|secret|token"`)။
## Sources

- Liu, N. F. et al. (2024). [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). *Transactions of the ACL*, 12.
- Jaroslawicz, D. et al. (2025). [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) arXiv:2507.11538.
- Anthropic. [Claude Code — Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide)။
- [AGENTS.md](https://agents.md/) — open format for coding agent instructions.
