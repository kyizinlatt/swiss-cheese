# အခန်း ၁၈ — Code agent ကို စည်းကမ်းထိန်းခြင်း: context, instructions, hooks, sandbox, permission

![Chapter 18 illustration](../assets/chapter-18-agent-boundaries.png)

> — Developer တစ်ယောက် က agent ရဲ့ instruction file ကို ခြောက်လ ကြာ ဖြည့်လာတယ်။ Incident တစ်ခု ဖြစ်တိုင်း rule တစ်ခု ထပ်ထည့်တယ်။ "Migration ဖိုင် ကို မပြင်ပါနဲ့"။ "Test ကို မဖျက်ပါနဲ့"။ "Production URL ကို မသုံးပါနဲ့"။ ဖိုင် က စာကြောင်း ၆၀၀ ဖြစ်သွားပြီ။
>
> တစ်နေ့ agent က migration ဖိုင် ကို ပြင်လိုက်တယ်။ Rule က ဖိုင် ရဲ့ စာကြောင်း ၄၁၂ မှာ ရှိတယ်။ Agent ကို မေးတော့ "တောင်းပန်ပါတယ်၊ အဲဒီ rule ကို လွတ်သွားပါတယ်" တဲ့။
>
> Rule တွေ က ကာကွယ်မှု မဟုတ်ဘူး ဆိုတာ မဟုတ်ဘူး။ ဒါပေမဲ့ ဒီ rule အတွက် instruction **တစ်ခု တည်း** က အလွှာ တစ်ခု ပဲ — ပြီးတော့ အပေါက် ကြီးကြီး ရှိတဲ့ အလွှာ။

## ဒီအခန်းပြီးရင်

- Code agent ကို ထိန်းတဲ့ အလွှာ ငါးခု — **context, instructions, hooks, sandbox, permission** — ကို ခွဲသိမယ်။
- အလွှာ တစ်ခုချင်း ဘာ ကောင်းကောင်း ဖမ်းလဲ၊ ဘယ်မှာ အပေါက် ရှိလဲ သိမယ်။
- Instruction file ကို "ဖြည့်" တာ ထက် "အလွှာ မှန် မှာ ထား" တာ ဘာလို့ အရေးကြီးလဲ နားလည်မယ်။

### 18.1 အလွှာ ငါးခု

Code agent ကို ထိန်းတာ က Swiss cheese ကို ထပ်တာ ပါ —

```mermaid
flowchart LR
  A["Agent"] --> C["Context\nဘာ သိလဲ"]
  C --> I["Instructions\nဘာ လုပ်ရမလဲ"]
  I --> H["Hooks\nစက် က စစ်"]
  H --> S["Sandbox\nဘယ် အထိ ရောက်နိုင်လဲ"]
  S --> P["Permission\nဘာ ကို လူ ခွင့်ပြုရမလဲ"]
  P --> W["ကမ္ဘာ\nfiles, prod, network"]
```

| အလွှာ | ဘာလဲ | အမျိုးအစား (အခန်း ၁၇) |
| --- | --- | --- |
| **Context** | Agent မြင်တဲ့ ဖိုင်၊ docs၊ ရာဇဝင် | အသိ |
| **Instructions** | AGENTS.md / CLAUDE.md, prompt, skill | Warning (agent ရွေးပြီး လိုက်) |
| **Hooks** | Tool မသုံးခင်/သုံးပြီး run တဲ့ script | Control (စက် က စစ်/တား) |
| **Sandbox** | Filesystem, network, process ကန့်သတ် | Control (ရောက်လို့ ကို မရ) |
| **Permission** | ဘယ် action ကို လူ approval လိုလဲ | လူ (HITL) |

### 18.2 Context — agent ဘာ သိလဲ

Agent ရဲ့ အမှား အများစု က **မသိလို့** ဖြစ်တယ် — ရှိပြီးသား function (အခန်း ၁၄), ADR (အခန်း ၁၀), domain rule (အခန်း ၅ ရဲ့ tacit knowledge)။

**ကောင်းတဲ့ context** —

- **ဘာလို့** ပါ — Task ရဲ့ ရည်ရွယ်ချက် (PR-FAQ, plan — အခန်း ၈)။
- **ဥပမာ** ပါ — Given–When–Then (အခန်း ၁၃)။
- **ဘယ်မှာ ရှာရမလဲ** ပါ — "Architecture ဆုံးဖြတ်ချက် တွေ က `docs/adr/` မှာ"။
- **တိုတို** — များလွန်းရင် အရေးကြီးတာ ပျောက်တယ်။

**Context ရဲ့ အပေါက်** —

- **ရှည်လွန်း** — Nelson Liu တို့ ရဲ့ 2023 လေ့လာမှု "Lost in the Middle" က language model တွေ က context ရှည်တဲ့ အခါ **အစ နဲ့ အဆုံး** က အချက်အလက် ကို ပိုကောင်းကောင်း သုံးပြီး **အလယ်** က ဟာ ကို လွတ်တတ်တယ်လို့ တွေ့တယ်။ (ပွဲဦး scene ရဲ့ စာကြောင်း ၄၁၂!)
- **ဟောင်း** — Docs က code နဲ့ မကိုက်တော့ (work-as-imagined, အခန်း ၅)။ Agent က docs ကို ယုံပြီး မှားတယ်။
- **Compaction** — Session ရှည်ရင် context ကို အကျဉ်းချုပ် (compact) လုပ်တဲ့ အခါ အသေးစိတ် ပျောက်နိုင်တယ်။ "ဒီ folder ကို မထိနဲ့" ဆိုတာ အကျဉ်းချုပ် ထဲ မပါတော့ရင် agent မသိတော့ဘူး (အခန်း ၂ — အပေါက် ရွေ့တာ)။

### 18.3 Instructions — rule တွေ

Instruction file (AGENTS.md, CLAUDE.md စသည်) က agent ရဲ့ "စည်းကမ်း စာအုပ်"။

**Instruction ရဲ့ အပေါက်** —

- **Agent က ရွေးပြီး လိုက်တယ်** — Instruction ဆိုတာ **warning** poka-yoke (အခန်း ၁၇)။ Agent က လိုက်လေ့ ရှိပေမဲ့ **အာမခံ မရှိ** ဘူး။
- **များလေ လိုက်နိုင်မှု နည်းလေ** — 2025 မှာ Daniel Jaroslawicz တို့ ရဲ့ "How Many Instructions Can LLMs Follow at Once?" လေ့လာမှု က model ၂၀ ကို instruction အရေအတွက် တိုးပြီး စမ်းတယ်။ Instruction ၅၀၀ မှာ အကောင်းဆုံး frontier model တွေ တောင် **၆၈% လောက်** ပဲ လိုက်နိုင်တယ်၊ **စောစော ရေးထားတဲ့ instruction** ကို ပိုလိုက်တဲ့ bias လည်း ရှိတယ်။
- **ဆန့်ကျင်တဲ့ rule** — Rule ၁၀၀ ရှိရင် တစ်ခု နဲ့ တစ်ခု ဆန့်ကျင်တာ ရှိလာတယ် (အခန်း ၄၁)။ Agent က တစ်ခု ကို ရွေးရတယ်။
- **Rule drift** — Rule ကို ထည့်ပေမဲ့ ဖြုတ်ဖို့ မေ့တယ်။ ဘယ် rule က ဘာ incident ကြောင့် လဲ မသိတော့ဘူး (အခန်း ၄၄)။

**ကောင်းတဲ့ instruction** —

- **တို** — Rule တိုင်း ကို "ဒါ မရှိရင် agent ဘာ မှားမလဲ" လို့ မေး။ အဖြေ မရှိရင် ဖြုတ်။
- **အရေးကြီးဆုံး ကို ထိပ်ဆုံး** မှာ။
- **ဘာလို့** ပါ — "Migration ဖိုင် မပြင်နဲ့ — production မှာ run ပြီးသား၊ ပြင်ရင် database နဲ့ မကိုက်တော့" ဆိုတာ "Migration ဖိုင် မပြင်နဲ့" ထက် ပိုလိုက်ကြတယ် (ဥပမာ အသစ် မှာ ကိုယ်တိုင် ချိန်နိုင်လို့)။
- **Instruction တစ်ခု တည်း ကို မယုံ** — အရေးကြီးတဲ့ rule ကို hook / sandbox / permission နဲ့ ထပ်ထိန်း။

### 18.4 Hooks — စက် က စစ်

**Hook** ဆိုတာ agent ရဲ့ lifecycle ရဲ့ အချိန် တချို့ (tool မသုံးခင်, သုံးပြီး, task ပြီးချိန်) မှာ **အမြဲ** run တဲ့ script။ Claude Code ရဲ့ docs အရ hook ရဲ့ အဓိက တန်ဖိုး က **deterministic control** — agent က "run ဖို့ ရွေးမလား" ကို မမှီခိုဘဲ တချို့ action တွေ **အမြဲ** ဖြစ်တယ်။

ပွဲဦး scene ကို hook နဲ့ —

```bash
# PreToolUse hook: file ပြင်ခင် run
# migrations/ အောက်က ဖိုင် ရှိပြီးသား ကို ပြင်ရင် ငြင်း
if [[ "$FILE" == migrations/* ]] && git ls-files --error-unmatch "$FILE" >/dev/null 2>&1; then
  echo "Existing migrations are immutable. Create a new migration instead." >&2
  exit 2   # block
fi
```

Hook နဲ့ လုပ်လို့ ရတာ —

| အချိန် | ဥပမာ |
| --- | --- |
| **Tool မသုံးခင်** (PreToolUse) | ဖိုင် path စစ်, command ထဲ `rm -rf`/`--force` စစ်, secret ပါလား စစ် — **တား** |
| **Tool သုံးပြီး** (PostToolUse) | Formatter run, type check run, lint run — agent ကို error ပြန်ပေး |
| **Task ပြီးချိန်** (Stop) | Test အကုန် run, uncommitted change ရှိလား စစ် — မပြီးသေးရင် agent ကို ဆက်လုပ်ခိုင်း |

**Hook ရဲ့ အပေါက်** —

- **ကြိုမြင်တဲ့ အမှား ပဲ** ဖမ်းတယ် — Pattern ကို ရေးထားမှ။
- **ကျော်နည်း** — Agent က `rm -rf` ကို တားရင် `find -delete` ကို သုံးနိုင်တယ်။ Hook က command string ကို စစ်ရင် ကျော်ဖို့ လမ်း အမြဲ ရှိတယ်။ ဒါကြောင့် **sandbox** လို တယ်။
- **Hook ကိုယ်တိုင် bug** — Hook က မှားရင် (path pattern မှား) ကာကွယ်မှု မရှိဘဲ ရှိတယ် ထင်နေမယ်။ Hook ကို test လုပ်။

### 18.5 Sandbox — ရောက်လို့ ကို မရ

**Sandbox** ဆိုတာ agent ရဲ့ ပတ်ဝန်းကျင် ကို **ကန့်သတ်** ထားတာ —

- **Filesystem** — Project folder ထဲ ပဲ ရေးနိုင်။ `~/.ssh`, `~/.aws` မမြင်။
- **Network** — Allowlist ထဲ က host (package registry, GitHub) ပဲ။ Production database host ကို ရောက်လို့ မရ။
- **Credential** — Production key **မရှိ**။ Staging key ပဲ။
- **Process** — Container / VM ထဲ မှာ။ ပျက်ရင် ပစ်ပြီး အသစ် ဖန်တီး။

Sandbox က **blast radius** (အခန်း ၄) ကို ကန့်သတ်တဲ့ အလွှာ ပါ။ Agent က context မသိလို့၊ instruction လွတ်လို့၊ hook ကျော်လို့ — ဘာပဲ ဖြစ်ဖြစ် — **production ကို ရောက်လို့ ကို မရ** ရင် production မပျက်ဘူး။

ပွဲဦး scene ကို ပြန်ကြည့် — "Production URL ကို မသုံးပါနဲ့" ဆိုတဲ့ rule ထက် **production credential ကို agent environment မှာ မထား** တာ က အများကြီး ပိုခိုင်မာတယ်။

**Sandbox ရဲ့ အပေါက်** —

- **Sandbox အတွင်း မှာ ပဲ ပျက်စီး** နိုင်တယ် — Project folder ထဲ ဖိုင် ဖျက်တာ, git history ရှုပ်တာ။ (Git + backup က ပြန်ထူ အလွှာ။)
- **Allowlist ကျယ်လွန်း** — "အလုပ် လုပ်ဖို့" network ကို အကုန် ဖွင့်ထားရင် sandbox က အမည်ခံ ပဲ။
- **Sandbox က ထွက်** — Agent ကို sandbox ကျော်ဖို့ approval မကြာခဏ ပေးရင် approval fatigue (အခန်း ၁)။

### 18.6 Permission — လူ က ဘယ်မှာ ဆုံးဖြတ်လဲ

**Permission** ဆိုတာ agent ရဲ့ action တချို့ ကို **လူ approval** လိုအောင် လုပ်တာ (human-in-the-loop)။

အခန်း ၁ နဲ့ ၁၁ ကို ပေါင်းရင် —

| Action | Permission |
| --- | --- |
| ဖတ် (file, search, docs) | အလိုအလျောက် ခွင့်ပြု |
| Sandbox ထဲ ရေး, test run | အလိုအလျောက် ခွင့်ပြု |
| Git commit (local branch) | အလိုအလျောက် ဒါမှမဟုတ် session တစ်ခါ |
| Push, PR ဖွင့် | Session တစ်ခါ ဒါမှမဟုတ် action တိုင်း |
| Sandbox အပြင် network | Host အလိုက် ခွင့်ပြု |
| Production, data ဖျက်, ငွေ, message ပို့ | **Action တိုင်း** — ဘာ, ဘယ်မှာ, ပြန်ရလား ပြ |

**Permission ရဲ့ အပေါက်** — Approval fatigue။ **အန္တရာယ် မရှိတာ ကို မမေး** မှ အန္တရာယ် ရှိတာ ကို မေးတဲ့ အခါ လူ က တကယ် ဖတ်မယ်။ "Allow all" mode ကို ဖွင့်ချင်စိတ် ဖြစ်လာရင် — permission setting က မေးလွန်းနေတယ် ဆိုတဲ့ အချက်ပြ ပါ။ Allow all ကို ဖွင့်မယ့် အစား **ဘေးကင်းတာ ကို allowlist ထဲ ထည့်** ပြီး **sandbox** နဲ့ ကာကွယ်။

### 18.7 အလွှာ တွေ ကို ဘယ်လို ပေါင်းမလဲ

ပွဲဦး scene ရဲ့ rule သုံးခု ကို အလွှာ ငါးခု နဲ့ —

| Rule | Context | Instruction | Hook | Sandbox | Permission |
| --- | --- | --- | --- | --- | --- |
| Migration မပြင် | ADR: migration immutable | တို, ဘာလို့ ပါ | ✅ ရှိပြီးသား migration ပြင်ရင် ငြင်း | — | — |
| Test မဖျက် | — | ✅ | ✅ Test count လျော့ရင် Stop hook က fail | — | — |
| Prod မထိ | Staging URL ကို docs မှာ | ✅ | — | ✅ Prod credential/host မရှိ | ✅ Prod action ကို ငြင်း |

**စည်းမျဉ်း** — Rule တစ်ခု က တစ်လမ်းသွား (အခန်း ၁၁) ဖြစ်လေ အလွှာ များများ ထပ်လေ။ အရေးကြီးဆုံး rule တွေ ကို **instruction တစ်ခု တည်း** နဲ့ မထားနဲ့။

**Instruction file ကို "ဖြည့်" မယ့် အစား** — Incident တစ်ခု ဖြစ်ရင် "rule ထပ်ထည့်မယ်" အစား မေး —

1. ဒါ **context** ပြဿနာ လား (agent မသိလို့)? → Docs / ADR ပြင်။
2. **Hook** နဲ့ တားလို့ ရလား? → Hook ရေး။
3. **Sandbox** နဲ့ ရောက်လို့ မရ အောင် လုပ်လို့ ရလား? → Credential / network ဖယ်။
4. ဒါတွေ မရမှ **instruction** ထည့် — တိုတို, ဘာလို့ ပါ, ထိပ်ပိုင်း မှာ။

### 18.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| အလွှာ | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Context | Shared docs, ADR, internal search | README, ADR | Plan file + ADR, တိုတို |
| Instructions | Org-wide + repo instruction, review | Repo AGENTS.md | Global + repo, ၂၀၀ စာကြောင်း အောက် |
| Hooks | Central policy hook | Pre-commit + agent hook | Migration, secret, test-count hook |
| Sandbox | Managed dev environment, network policy | Container | Container / cloud sandbox, prod key မထား |
| Permission | Org policy, audit | Allowlist | Allowlist + တစ်လမ်းသွား မှာ အမြဲ မေး |

## မှတ်ထားရန်

- Agent ထိန်းတဲ့ အလွှာ ငါးခု — **context, instructions, hooks, sandbox, permission**။ တစ်ခု တည်း က အပေါက် ရှိတယ်။
- **Context** — ရှည်ရင် အလယ် ပျောက်, ဟောင်းရင် လွဲ, compact ရင် ပျောက်။
- **Instructions** က warning — များလေ လိုက်နိုင်မှု နည်းလေ။ တို, ဘာလို့ ပါ, အရေးကြီး ကို ထိပ်။
- **Hooks** — deterministic, ဒါပေမဲ့ ကြိုမြင်တာ ပဲ ဖမ်း။ Hook ကို test လုပ်။
- **Sandbox** — ရောက်လို့ ကို မရ = blast radius ကန့်သတ်။ Prod credential ကို agent environment မှာ မထား။
- **Permission** — ဘေးကင်းတာ ကို မမေး မှ အန္တရာယ် ရှိတာ ကို ဖတ်မယ်။
- Incident ဖြစ်ရင် rule ထပ်ထည့် မယ့် အစား context → hook → sandbox → instruction အစဉ် နဲ့ စဉ်းစား။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် agent instruction file ကို ဖွင့်ပါ။ စာကြောင်း ဘယ်နှကြောင်း လဲ။ Rule ဘယ်နှခု လဲ။
2. Rule တစ်ခုချင်း ဘေးမှာ — **C** (context ပြင်ရင် မလို), **H** (hook နဲ့ အစားထိုးလို့ ရ), **S** (sandbox နဲ့ အစားထိုးလို့ ရ), **I** (instruction ပဲ ဖြစ်ရမယ်), **X** (မလိုတော့) ရေးပါ။
3. **X** တွေ ကို ဖြုတ်ပါ။ **H** သို့မဟုတ် **S** တစ်ခု ကို ဒီ အပတ် အကောင်အထည် ဖော်ပါ။
4. Agent environment မှာ production credential ရှိလား စစ်ပါ (`env | grep -i -E "prod|key|secret|token"` — value ကို မပြပါနဲ့၊ နာမည် ပဲ)။

## Sources

- Liu, N. F. et al. (2024). [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). *Transactions of the ACL*, 12.
- Jaroslawicz, D. et al. (2025). [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) arXiv:2507.11538.
- Anthropic. [Claude Code — Automate actions with hooks](https://code.claude.com/docs/en/hooks-guide)။
- [AGENTS.md](https://agents.md/) — open format for coding agent instructions.
