# အခန်း ၁၈ — Code agent ကို စည်းကမ်းထိန်းခြင်း: context, instructions, hooks, sandbox, permission

![Chapter 18 illustration](../assets/chapter-18-agent-boundaries.png)

> ဥပမာတစ်ခု စဉ်းစားကြည့်ရအောင်။ Developer တစ်ယောက်က agent ရဲ့ instruction file ကို ခြောက်လလောက် ဖြည့်လာတယ်။ Incident တစ်ခုဖြစ်တိုင်း rule တစ်ခု ထပ်ထည့်တယ်။ "Migration ဖိုင်ကို မပြင်ပါနဲ့"။ "Test ကို မဖျက်ပါနဲ့"။ "Production URL ကို မသုံးပါနဲ့"။ ဖိုင်က စာကြောင်း ၆၀၀ ဖြစ်သွားပြီ။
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
  A["Agent"] --- C["Context\nဘာသိလဲ"]
  A --- I["Instructions\nဘာလုပ်ရမလဲ"]
  A --- H["Hooks\nစက်က စစ်"]
  A --- S["Sandbox\nဘယ်အထိ ရောက်နိုင်လဲ"]
  A --- P["Permission\nဘာကို လူ ခွင့်ပြုရမလဲ"]
```

ဒီငါးခုက တစ်ခုပြီးမှ တစ်ခု အစဉ်လိုက် ဖြတ်ရတဲ့ အဆင့်တွေ မဟုတ်ဘူး၊ ထပ်နေတဲ့ ကာကွယ်မှုတွေပါ။ ဥပမာ Claude Code မှာ shell command တစ်ခုအတွက် permission ကို command မ run ခင် စစ်တယ်၊ sandbox ကန့်သတ်ချက်က run နေတုန်း သက်ရောက်တယ်၊ hook က run ခင်ရော run ပြီးရော ဖြစ်နိုင်တယ်။

| အလွှာ | ဘာလဲ | ဒီအလွှာက ဘာလုပ်ပေးလဲ |
| --- | --- | --- |
| Context | ဒီ task အတွက် agent ကို ပေးထားတဲ့ ဒါမှမဟုတ် သူရှာဖတ်တဲ့ ဖိုင်၊ docs၊ ရာဇဝင် | အသိပေး |
| Instructions | AGENTS.md ဒါမှမဟုတ် CLAUDE.md၊ prompt၊ skill | ကြိုပြောထား (agent က လိုက်ချင်မှ လိုက်) |
| Hooks | သတ်မှတ်ထားတဲ့ event (tool မသုံးခင်၊ သုံးပြီး စသည်) နဲ့ ကိုက်ရင် run တဲ့ script | Event နဲ့ setting ပေါ် မူတည်ပြီး report လုပ် ဒါမှမဟုတ် တား |
| Sandbox | Filesystem, network, process ကန့်သတ်ချက် | သတ်မှတ်ထားတဲ့ နယ်ပယ်အပြင် ရောက်လို့ မရ |
| Permission | ဘယ် action ကို ခွင့်ပြု၊ မေး၊ ငြင်း | လူ ဆုံးဖြတ်တဲ့နေရာ (human-in-the-loop) |

အခန်း ၁၇ က warning နဲ့ control ခွဲပုံနဲ့ နှိုင်းရင် instruction က warning ထက်တောင် ပျော့တယ်၊ sandbox နဲ့ hook ရဲ့ တားတဲ့ event တွေက control ပါ။

### 18.2 Context: agent ဘာသိလဲ

Agent ရဲ့ အမှားတွေရဲ့ အကြောင်းရင်းတစ်ခုက မသိလို့ ဒါမှမဟုတ် ဟောင်းနေတဲ့ အချက်ကို သိထားလို့ပါ။ ရှိပြီးသား function (အခန်း ၁၄)၊ ADR (အခန်း ၁၀)၊ domain rule (အခန်း ၅ က tacit knowledge) တွေကို မသိဘူး။ (တခြား အကြောင်းရင်းတွေကို အခန်း ၁၉ မှာ ကြည့်ပါ။)

ကောင်းတဲ့ context မှာ ဘာလို့လုပ်ရလဲ ဆိုတဲ့ ရည်ရွယ်ချက် (PR-FAQ, plan၊ အခန်း ၈) ပါတယ်။ Given–When–Then ဥပမာ (အခန်း ၁၃) ပါတယ်။ "Architecture ဆုံးဖြတ်ချက်တွေက `docs/adr/` မှာ" ဆိုပြီး ဘယ်မှာ ရှာရမလဲ ပါတယ်။ ပြီးတော့ တိုတယ်။ များလွန်းရင် အရေးကြီးတာ ပျောက်သွားတယ်။

Context မှာ အပေါက်သုံးခု ရှိတယ်။ ပထမက ရှည်လွန်းတာ။ Nelson Liu တို့ရဲ့ "Lost in the Middle" လေ့လာမှုက document အများကြီးထဲက မေးခွန်းဖြေတာနဲ့ key–value ရှာတာ ဆိုတဲ့ အလုပ်နှစ်မျိုးကို စမ်းတယ်။ လိုတဲ့ အချက်ကို input ရဲ့ အလယ်မှာ ထားရင် model တချို့ရဲ့ စွမ်းဆောင်ရည် ကျသွားတာ တွေ့တယ်။ အစက ဇာတ်လမ်းရဲ့ စာကြောင်း ၄၁၂ ကို လွတ်သွားတာ ဒီလို ဖြစ်နိုင်ပါတယ် (သေချာတဲ့ အကြောင်းရင်းတော့ မဟုတ်ဘူး)။ ဒုတိယက ဟောင်းနေတာ။ Docs က code နဲ့ မကိုက်တော့ရင် (work-as-imagined၊ အခန်း ၅) agent က docs ကို ယုံပြီး မှားတယ်။ တတိယက compaction။ Session ရှည်လာရင် conversation ကို အကျဉ်းချုပ် (compact) လုပ်တဲ့အခါ အသေးစိတ်တွေ ပျောက်နိုင်တယ်။ Chat ထဲမှာပဲ ပြောထားတဲ့ "ဒီ folder ကို မထိနဲ့" ဆိုတာ အကျဉ်းချုပ်ထဲ မပါတော့ရင် agent မသိတော့ဘူး (အခန်း ၂ က အပေါက်ရွေ့တာ)။ ဖိုင်ထဲ ရေးထားတဲ့ instruction ကိုတော့ tool ပေါ် မူတည်ပြီး ပြန်ဖတ်နိုင်တယ် (ဥပမာ Claude Code က compaction ပြီးရင် project ရဲ့ `CLAUDE.md` ကို ပြန်ဖတ်တယ်)။

### 18.3 Instructions: rule တွေ

Instruction file (AGENTS.md, CLAUDE.md စသည်) က agent ရဲ့ စည်းကမ်းစာအုပ်ပါ။

ဒါပေမဲ့ instruction က control မဟုတ်ဘူး (အခန်း ၁၇)။ ဒီမှာ မေးခွန်းနှစ်ခု ခွဲရတယ်။ Instruction က agent ဆီ ရောက်ရဲ့လား (context ထဲ ပါလား)။ ရောက်ရင်တောင် agent က လိုက်ရဲ့လား။ Agent က ရေးပေးထားတာကို အခြေခံပြီး လုပ်နိုင်ပေမဲ့ ရေးထားသမျှကို လိုက်မယ်လို့ အာမခံ မရှိဘူး။ 2025 မှာ Daniel Jaroslawicz တို့ရဲ့ "How Many Instructions Can LLMs Follow at Once?" (IFScale) လေ့လာမှုက model ၂၀ ကို စမ်းတယ်။ စာတစ်ပုဒ်ထဲမှာ သတ်မှတ်ထားတဲ့ စကားလုံးတွေ ထည့်ရေးခိုင်းပြီး စကားလုံး အရေအတွက်ကို ၅၀၀ အထိ တိုးကြည့်တယ်။ ၅၀၀ မှာ အမြင့်ဆုံးရတဲ့ model တောင် ၆၉% လောက်ပဲ ထည့်နိုင်ခဲ့တယ်။ ဒီ benchmark မှာ စောစောပါတဲ့ instruction တွေကို တစ်ခါတလေ ပိုလိုက်နိုင်တာလည်း တွေ့တယ်။ Rule တစ်ရာလောက် ရှိလာရင် တစ်ခုနဲ့တစ်ခု ဆန့်ကျင်တာတွေ ပေါ်လာပြီး agent က တစ်ခုကို ရွေးရတယ် (အခန်း ၄၁)။ Rule အသစ်တွေ ထပ်ထည့်လာရင်း မလိုတော့တာတွေ စုပုံလာပြီး ဘယ် rule က ဘယ် incident ကြောင့်လဲ မသိတော့ဘူး (rule debt၊ အခန်း ၄၄)။ အခြေအနေ ပြောင်းသွားပေမဲ့ rule က မလိုက်ပြောင်းတာကတော့ drift ပါ (အခန်း ၄၁)။

ကောင်းတဲ့ instruction ရေးချင်ရင် တိုတိုထားပါ။ Rule တိုင်းကို "ဒါမရှိရင် agent ဘာမှားမလဲ" လို့ မေးပါ။ အဖြေ မသိသေးရင် ချက်ချင်း မဖြုတ်ပါနဲ့။ ဘာကို ကာထားခဲ့လဲ ရှာပြီး အစားထိုးမယ့် စစ်ချက်ကို အရင် စမ်းကြည့်ပါ (အခန်း ၄၄)။ အရေးကြီးဆုံးကို ထိပ်ပိုင်းမှာ ထားရင် ဖတ်ရလည်း လွယ်တယ်။ ဘာလို့လဲ ဆိုတာ ထည့်ပါ။ "Production မှာ run ပြီးသား migration ဖိုင်ကို မပြင်နဲ့၊ အသစ်ရေးပါ" ဆိုတာက ဘယ်ဖိုင်တွေနဲ့ ဆိုင်လဲ (run ပြီးသားလား၊ draft လား) ပိုရှင်းစေတယ်။ (ဥပမာ Flyway လို tool မှာ run ပြီးသား migration ကို ပြင်ရင် checksum မကိုက်လို့ validate မအောင်တော့ဘူး။) အခြေအနေအသစ်မှာ agent က အကြောင်းရင်းနဲ့ ချိန်ဆနိုင်တယ်။ နောက်ဆုံး instruction တစ်ခုတည်းကို မယုံပါနဲ့။ အရေးကြီးတဲ့ rule ကို hook, sandbox, permission နဲ့ ထပ်ထိန်းပါ။

### 18.4 Hooks: စက်က စစ်

Hook ဆိုတာ agent ရဲ့ lifecycle ထဲက event တစ်ခု (tool မသုံးခင်၊ သုံးပြီး စသည်) နဲ့ ကိုက်ရင် run ဖို့ သတ်မှတ်ထားတဲ့ တုံ့ပြန်မှုပါ။ Claude Code docs အရ shell command hook တွေရဲ့ တန်ဖိုးက deterministic control ပါ။ Agent က run ဖို့ ရွေးမလား ဆိုတာကို မမှီခိုဘဲ event ကိုက်တိုင်း run တယ်။ ဒါပေမဲ့ run တာနဲ့ စစ်ချက် မှန်တာ မတူဘူး။ Matcher မကိုက်ရင် run ကို မ run ဘူး၊ script မှာ bug ရှိရင် run ပြီး ဘာမှ မတားဘူး။

အစက ဇာတ်လမ်းကို hook နဲ့ ဖြေရှင်းရင် ဒီလိုပါ။ (Claude Code မှာ `Edit|Write` tool တွေအတွက် PreToolUse hook အဖြစ် register လုပ်ထားတယ်ဆိုပါစို့။ Tool call အချက်အလက်ကို JSON အနေနဲ့ stdin ကနေ ပို့တယ်။)

```bash
#!/usr/bin/env bash
# PreToolUse hook (Edit|Write): ဖိုင်မပြင်ခင် run
# migrations/applied.txt ထဲမှာ production မှာ run ပြီးသား migration စာရင်း ရှိတယ်
file=$(jq -r '.tool_input.file_path // empty')
rel=${file#"$CLAUDE_PROJECT_DIR"/}
if [[ -n "$rel" ]] && grep -qxF "$rel" "$CLAUDE_PROJECT_DIR/migrations/applied.txt"; then
  echo "Applied migrations are immutable. Create a new migration instead." >&2
  exit 2   # block
fi
exit 0
```

Run ပြီးသား migration တစ်ခုကို ပြင်ကြည့်ရင် ငြင်းခံရပြီး draft migration ကို ပြင်ရင် ရလား ဆိုတာ နှစ်မျိုးလုံး စမ်းပါ။ ဒီ hook က agent ရဲ့ edit tool ကိုပဲ ကာတယ်။ Shell command နဲ့ ပြင်တာကို မကာဘူး။ ဒီ rule က merge နဲ့ deploy မှာပါ မှန်ရမယ်ဆိုရင် CI မှာလည်း စစ်ပါ။

| အချိန် | ဥပမာ |
| --- | --- |
| Tool မသုံးခင် (PreToolUse) | ဖိုင် path စစ်၊ command ထဲမှာ `rm -rf` ဒါမှမဟုတ် `--force` ပါလား စစ်၊ secret ပါလား စစ်ပြီး ကိုက်တဲ့ call ကို ငြင်း |
| Tool အောင်မြင်ပြီး (PostToolUse) | Formatter, type check, lint run ပြီး error ကို agent ဆီ ပြန်ပေး။ ပြီးသွားတဲ့ action ကိုတော့ ပြန်မရုပ်နိုင်ဘူး (tool fail ရင် `PostToolUseFailure` ဆိုတဲ့ event သီးသန့် ရှိတယ်) |
| Agent စာပြန်ပြီးတော့မယ့်အချိန် (Stop) | Test run၊ uncommitted change ရှိလား စစ်၊ မပြီးသေးရင် agent ကို ဆက်လုပ်ခိုင်း (ထပ်ခါထပ်ခါ တားလို့ရတဲ့ အကြိမ်ရေ ကန့်သတ်ချက် ရှိတယ်)။ Merge ကို တကယ်တားချင်ရင် CI မှာ ထားပါ |

Hook မှာလည်း အပေါက်ရှိတယ်။ စစ်ဖို့ သတ်မှတ်ထားတဲ့ pattern နဲ့ ကိုက်တဲ့ အမှားကိုပဲ ဖမ်းတယ်။ ကျော်နည်းလည်း ရှိတယ်။ `rm -rf` ကို တားရင် agent က `find -delete` ကို သုံးနိုင်တယ်။ Hook က command string ကို စစ်နေသရွေ့ ကျော်ဖို့လမ်း အမြဲရှိတယ်၊ ဒါကြောင့် sandbox လိုတယ်။ Hook ကိုယ်တိုင်မှာ bug ရှိနိုင်တယ်။ Path pattern မှားနေရင် ကာကွယ်မှု မရှိဘဲ ရှိတယ်လို့ ထင်နေမယ်။ Hook ကိုလည်း test လုပ်ပါ။

### 18.5 Sandbox: ရောက်လို့ကို မရ

Sandbox ဆိုတာ agent ရဲ့ ပတ်ဝန်းကျင်ကို ကန့်သတ်ထားတာပါ။ နမူနာ policy တစ်ခုကို ကြည့်ရအောင်။ Filesystem မှာ project folder ထဲကိုပဲ ရေးနိုင်ပြီး `~/.ssh`, `~/.aws` ကို မဖတ်ရဘူး။ Network မှာ package registry, GitHub လို allowlist ထဲက host တွေကိုပဲ ရောက်နိုင်ပြီး production database host ကို မရောက်နိုင်ဘူး။ ဒါတွေက default မဟုတ်ဘဲ setting နဲ့ ထားရတာပါ။ Tool တစ်ခုချင်းမှာ sandbox က ဘာကို ဖုံးလဲလည်း ကွာတယ် (ဥပမာ Claude Code ရဲ့ Bash sandbox က shell command တွေကို ကန့်သတ်တယ်၊ built-in tool တွေ၊ MCP server တွေကိုတော့ သီးသန့် permission နဲ့ ထိန်းရတယ်)။ ကိုယ့် setup မှာ ဘယ် filesystem၊ network၊ tool လမ်းကြောင်းကို ဖုံးလဲ စစ်ပါ။ Container ဒါမှမဟုတ် VM ထဲမှာ run တာကလည်း သူ့ချည်းသက်သက်နဲ့ credential ကို မဖယ်ပေးဘူး။ Production key မထားဘဲ staging/test key ပဲ ထည့်တာ၊ mount နဲ့ network ကို ကန့်သတ်တာ၊ ပျက်ရင် ပစ်ပြီး အသစ်ဖန်တီးလို့ရအောင် လုပ်တာတွေက သီးခြား ရွေးချယ်ရတဲ့ setting တွေပါ။

Sandbox က blast radius (အခန်း ၄) ကို ကန့်သတ်တဲ့ အလွှာပါ။ Agent က context မသိလို့ဖြစ်ဖြစ်၊ instruction လွတ်လို့ဖြစ်ဖြစ်၊ hook ကို ကျော်လို့ဖြစ်ဖြစ်၊ production ကို တိုက်ရိုက် ရောက်လို့ မရရင် production ကို တိုက်ရိုက် မပြင်နိုင်ဘူး။ ဒါပေမဲ့ agent ပြင်ထားတဲ့ code ကို နောက်မှ merge လုပ်ပြီး deploy လုပ်ရင် production ကို ရောက်သွားနိုင်သေးတယ်။ အဲဒီလမ်းကို review၊ CI၊ release check (အခန်း ၂၅၊ ၂၈) က ထိန်းရတယ်။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရင် "Production URL ကို မသုံးပါနဲ့" ဆိုတဲ့ rule ထက် production credential ကို agent environment ထဲ မထားတာက အများကြီး ပိုခိုင်မာတယ်။

Sandbox ရဲ့ အပေါက်ကတော့ sandbox အတွင်းမှာ ပျက်စီးမှု ဖြစ်နိုင်သေးတာပါ။ Project folder ထဲက ဖိုင်ဖျက်တာ၊ git history ရှုပ်တာ မျိုး။ ဒီအတွက် git နဲ့ backup က ပြန်ထူတဲ့ အလွှာပါ။ "အလုပ်ဖြစ်ဖို့" ဆိုပြီး network ကို အကုန်ဖွင့်ထားရင် sandbox က နာမည်သက်သက်ပဲ ဖြစ်သွားမယ်။ Sandbox ကျော်ဖို့ approval ခဏခဏ ပေးနေရရင်လည်း approval fatigue (အခန်း ၁) ဖြစ်လာမယ်။

### 18.6 Permission: လူက ဘယ်မှာ ဆုံးဖြတ်လဲ

Permission ဆိုတာ agent ရဲ့ action တစ်ခုချင်းကို rule နဲ့ ခွင့်ပြု (allow)၊ လူ့ကို မေး (ask)၊ ငြင်း (deny) လို့ သတ်မှတ်ထားတာပါ။ လူ မေးတဲ့နေရာက human-in-the-loop ပါ။ ဘယ်ဟာကို ဘယ်လို ထားမလဲ ဆိုတာ tool ရဲ့ setting နဲ့ team က ဆုံးဖြတ်ရတယ်။

အခန်း ၁ နဲ့ ၁၁ ကို ပေါင်းပြီး နမူနာ policy တစ်ခု ရေးကြည့်ရင် ဒီလိုပါ။

| Action | Permission |
| --- | --- |
| ခွင့်ပြုထားတဲ့ ဖိုင်တွေ ဖတ်တာ၊ search၊ docs (secret၊ ကိုယ်ရေးကိုယ်တာ data မပါ) | အလိုအလျောက် ခွင့်ပြု |
| Secret ဖိုင်၊ ကိုယ်ရေးကိုယ်တာ data ဖတ်တာ | မေး ဒါမှမဟုတ် ငြင်း |
| Sandbox ထဲ ရေးတာ၊ ပစ်လို့ရတဲ့ local database နဲ့ test run တာ | အလိုအလျောက် ခွင့်ပြု |
| Shared service ကို ချိတ်ထားတဲ့ test run တာ | Action တိုင်း မေး |
| Local branch မှာ git commit | အလိုအလျောက် ဒါမှမဟုတ် session မှာ တစ်ခါ |
| Push၊ PR ဖွင့် | Session မှာ တစ်ခါ ဒါမှမဟုတ် action တိုင်း |
| Sandbox အပြင် network | Host အလိုက် ခွင့်ပြု |
| Production (coding agent အတွက်) | ငြင်း။ Production ပြောင်းလဲမှုကို ခွင့်ပြုထားတဲ့ operator က release လမ်းကြောင်း သီးသန့်ကနေ action တိုင်း approval နဲ့ လုပ် |
| Data ဖျက်၊ ငွေ၊ message ပို့ | Action တိုင်း။ ဘာလဲ၊ ဘယ်မှာလဲ၊ ပြန်ရုပ်လို့ရလား ပြပြီးမှ |

Permission ရဲ့ အပေါက်က approval fatigue ပါ။ မလိုအပ်တဲ့ ခွင့်တောင်းချက်တွေ များလာရင် အရေးကြီးတာကိုပါ မဖတ်ဘဲ ခွင့်ပြုမိနိုင်တယ်။ "Allow all" mode ကို ဖွင့်ချင်စိတ် ပေါ်လာရင် တကယ် ပေါ်လာနေတဲ့ prompt တွေကို ပြန်ကြည့်ပါ၊ မလိုဘဲ မေးနေတာတွေ ပါနိုင်တယ်။ Allow all ကို ဖွင့်မယ့်အစား ဘေးကင်းတာတွေကို allowlist ထဲထည့်ပြီး sandbox နဲ့ ကာကွယ်ပါ။

### 18.7 အလွှာတွေကို ဘယ်လိုပေါင်းမလဲ

အစက ဇာတ်လမ်းရဲ့ rule သုံးခုကို အလွှာငါးခုနဲ့ ခွဲကြည့်ရအောင်။

| Rule | Context | Instruction | Hook | Sandbox | Permission |
| --- | --- | --- | --- | --- | --- |
| Migration မပြင် | ADR မှာ migration ကို immutable လို့ ရေး | တိုတို၊ ဘာလို့လဲ ပါ | ရှိပြီးသား migration ကို ပြင်ရင် ငြင်း | | |
| Test မဖျက် | | ရေးထား | Test အရေအတွက် လျော့ရင် Stop hook က fail | | |
| Prod မထိ | Docs မှာ staging URL ကို ပြ | ရေးထား | | Prod credential၊ prod host မရှိ | Prod action ကို ငြင်း |

Action ကို မှားပြီး လုပ်လိုက်ရင် ပြန်ရုတ်လို့ ရမလား (အခန်း ၁၁) မေးပါ။ ပြန်ရုတ်ရ ခက်လေ အလွှာ ထပ်လေပါ။ ဒါပေမဲ့ အရေအတွက်ထက် ပထမ အလွှာ လွတ်သွားတာကို ဘယ် အလွှာက သီးခြား ဖမ်းမလဲ ဆိုတာ ပိုအရေးကြီးတယ် (hook နဲ့ test rule က တူညီတဲ့ setting တစ်ခုတည်းကို မှီနေရင် အပေါက် တန်းနိုင်တယ်)။ အရေးကြီးဆုံး rule တွေကို instruction တစ်ခုတည်းနဲ့ မထားပါနဲ့။ (ဇယားထဲက test-count hook က အချက်ပြတစ်ခုပဲ။ အရေးကြီးတဲ့ test တစ်ခု ပျောက်ပြီး မဆိုင်တဲ့ test တစ်ခု ဝင်လာရင် အရေအတွက် မပြောင်းဘူး၊ အခန်း ၁၉။ Test diff ကို ဖတ်ပြီး အရေးကြီးတဲ့ behavior အတွက် required check ထားပါ။)

Incident တစ်ခု ဖြစ်တိုင်း rule ထပ်ထည့်မယ့်အစား ဒီမေးခွန်းတွေကို တွဲမေးပါ။ Rule တစ်ခုကို အလွှာ တစ်ခုထက် ပိုနဲ့ ကာလို့ရတယ်။

1. ဘာအချက်အလက် လိုနေခဲ့လဲ (context)။ ဟုတ်ရင် docs ဒါမှမဟုတ် ADR ကို ပြင်ပါ။
2. စက်က အလိုအလျောက် ဘာကို ဖမ်းနိုင်လဲ (hook၊ CI)။
3. ဘယ် access ကို ကန့်သတ်သင့်လဲ (sandbox၊ credential၊ network)။
4. ခြွင်းချက် လိုလာရင် ဘယ်သူ ဆုံးဖြတ်မလဲ (permission)။
5. Agent ကို ကြိုပြီး ဘာပြောထားသင့်လဲ (instruction)။ တိုတို၊ ဘာလို့လဲ ပါပြီး ထိပ်ပိုင်းမှာ ထားပါ။ Control က တားလိုက်တဲ့အခါ ဘာကြောင့်လဲ ရှင်းပြဖို့လည်း instruction က လိုတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ကိုယ့် project မှာ rule တစ်ခုကို instruction ကနေ hook ဒါမှမဟုတ် sandbox ကို ရွှေ့လိုက်တဲ့ ဥပမာ။ ဘာကြောင့် ရွှေ့ဖြစ်လဲ၊ ရွှေ့ပြီးနောက် ဘာပြောင်းသွားလဲ။

### 18.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| အလွှာ | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Context | Shared docs၊ ADR၊ internal search | README၊ ADR | Plan file နဲ့ ADR၊ တိုတို |
| Instructions | Org-wide နဲ့ repo instruction၊ review | Repo AGENTS.md | Global နဲ့ repo၊ စာကြောင်း ၂၀၀ အောက် |
| Hooks | Central policy hook၊ merge requirement က shared gate မှာ | Local မှာ pre-commit (commit ချိန်) နဲ့ agent hook (tool event ချိန်) က စောစော feedback ပေး၊ merge requirement က repo CI မှာ | Migration, secret hook၊ merge မလုပ်ခင် CI check |
| Sandbox | Managed dev environment၊ network policy | Container (test credential ပဲ ထည့်) | Container ဒါမှမဟုတ် cloud sandbox၊ prod key မထား |
| Permission | Org policy၊ audit | Allowlist | Allowlist။ Coding agent ကို prod ငြင်း၊ ပြန်ရုတ်ရခက်တဲ့ တခြား action တွေမှာ အမြဲမေး |

## မှတ်ထားရန်

- Agent ကို ထိန်းတဲ့ အလွှာငါးခုက context, instructions, hooks, sandbox, permission။ တစ်ခုတည်းဆိုရင် အပေါက်ရှိတယ်။
- Context ရှည်ရင် အလယ်ကဟာကို သုံးမိဖို့ ခက်နိုင်တယ်၊ ဟောင်းရင် လွဲတယ်၊ compact လုပ်ရင် chat ထဲက အသေးစိတ် ပျောက်နိုင်တယ်။
- Instructions က control မဟုတ်ဘူး။ အရေအတွက် အရမ်းများလာရင် လိုက်နိုင်မှု ကျနိုင်တယ်။ တိုတိုထား၊ ဘာလို့လဲ ထည့်၊ အရေးကြီးတာကို ထိပ်မှာ ထားပါ။
- Hooks က event ကိုက်တိုင်း run ပေမဲ့ စစ်ဖို့ သတ်မှတ်ထားတာကိုပဲ ဖမ်းတယ်။ Hook ကိုလည်း test လုပ်ပါ။
- Sandbox က setting နဲ့ ဖုံးထားတဲ့ နယ်ပယ်အပြင် ရောက်လို့ မရအောင်လုပ်ပြီး blast radius ကို ကန့်သတ်တယ်။ Prod credential ကို agent environment ထဲ မထားပါနဲ့။ Deploy လမ်းကိုတော့ review နဲ့ CI က ထိန်းရတယ်။
- Permission မှာ မလိုဘဲ မေးတာ များလေ အရေးကြီးတာကို မဖတ်မိနိုင်လေ။
- Incident ဖြစ်ရင် rule ထပ်ထည့်မယ့်အစား context, hook/CI, sandbox, permission, instruction ကို တွဲစဉ်းစားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် agent instruction file ကို ဖွင့်ပါ။ စာကြောင်း ဘယ်နှကြောင်းလဲ၊ rule ဘယ်နှခုလဲ။
2. Rule တစ်ခုချင်းဘေးမှာ C (context ပြင်ရင် ကူမယ်)၊ H (hook/CI နဲ့ ကာလို့ရ)၊ S (sandbox နဲ့ ကာလို့ရ)၊ P (permission နဲ့ ကာလို့ရ)၊ I (instruction လိုသေး)၊ X (မလိုတော့ဟု ထင်) ရေးပါ။ တစ်ခုထက်ပို ရေးလို့ရတယ်။
3. X တွေကို ချက်ချင်း မဖြုတ်ပါနဲ့။ ဘာကို ကာထားခဲ့လဲ ရှာပြီးမှ ဆုံးဖြတ်ပါ (အခန်း ၄၄)။ H၊ S ဒါမှမဟုတ် P တစ်ခုကို ဒီအပတ် အကောင်အထည်ဖော်ပြီး အန္တရာယ်မရှိတဲ့ စမ်းသပ်မှုတစ်ခုနဲ့ တကယ် တားလား ရလဒ်ကို ကြည့်ပါ။
4. Agent environment မှာ production credential ရှိလား စစ်ပါ။ Value မပြဘဲ နာမည်တွေပဲ ကြည့်ပါ (`env | cut -d= -f1 | grep -iE "prod|key|secret|token"`)။ ဒါက ရှာစရာ အရိပ်အမြွက်ပဲ ပေးတယ်။ Agent သုံးတဲ့ tool၊ account တွေမှာ production ကို ဘာနဲ့ ဝင်ခွင့်ပေးထားလဲ ဆိုတာကို access setting ကနေ စစ်ပါ။
## Sources

- Liu, N. F. et al. (2024). [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). *Transactions of the ACL*, 12.
- Jaroslawicz, D. et al. (2025). [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) arXiv:2507.11538.
- Anthropic. [Claude Code — Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide)။
- Anthropic. [Claude Code — Sandboxing](https://code.claude.com/docs/en/sandboxing)၊ [Permissions](https://code.claude.com/docs/en/permissions)။
- Redgate. [Flyway documentation: Validate](https://documentation.red-gate.com/flyway)။
- [AGENTS.md](https://agents.md/) — open format for coding agent instructions.
