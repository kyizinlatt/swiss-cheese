# အခန်း ၂၇ — Security review: SAST, dependency scan, secret scan, threat modeling

![Chapter 27 illustration](../assets/chapter-27-security-review.png)

> 2017 မတ်လ ၈ ရက်လောက်မှာ US-CERT က Apache Struts framework ရဲ့ အားနည်းချက် တစ်ခုကို ကြေညာတယ်။ ၁၀ ရက်နေ့မှာ attacker တွေက Equifax ရဲ့ system ကို scan လုပ်နေပြီ။
>
> Equifax မှာ patch လုပ်ဖို့ လုပ်ငန်းစဉ် ရှိတယ်။ Vulnerability scan လည်း ရှိတယ်။ Network traffic စစ်တဲ့ စက်လည်း ရှိတယ်။
>
> ဒါပေမဲ့ — သတိပေးစာက **ခေတ်မမီတော့တဲ့ စာရင်း** ကို ရောက်သွားတယ်။ Scan က အဲ့ဒီ portal မှာ အားနည်းချက်ကို **မတွေ့ခဲ့ဘူး**။ Traffic စစ်တဲ့ စက်ရဲ့ certificate က **၁၀ လလောက် သက်တမ်း ကုန်နေ** ခဲ့တယ်။
>
> အလွှာ သုံးခု။ အပေါက် သုံးခု။ တစ်တန်းတည်း။ လူ သန်း ၁၄၅ ကျော်ရဲ့ ကိုယ်ရေး အချက်အလက် ပေါက်ကြားခဲ့တယ်။

## ဒီအခန်းပြီးရင်

- Security review ရဲ့ အလွှာ လေးခု (SAST, dependency, secret, threat modeling) က ဘာကို ဖမ်းလဲ သိမယ်။
- Tool တစ်ခုချင်းရဲ့ အပေါက်ကို နားလည်မယ်။
- STRIDE နဲ့ ရိုးရှင်းတဲ့ threat modeling လုပ်တတ်မယ်။
- Code agent ကြောင့် ပေါ်လာတဲ့ security အန္တရာယ် အသစ်တွေကို သိမယ်။

> **သတိပြုရန်** — ဒီအခန်းက security အလွှာတွေကို **ဘယ်လို စဉ်းစားမလဲ** ပြတာပါ။ ကိုယ့် system အတွက် အတိအကျ ဘာလုပ်ရမလဲ ဆိုတာ security ကျွမ်းကျင်သူနဲ့ တိုင်ပင်ပါ။ အထူးသဖြင့် ငွေ၊ ကျန်းမာရေး၊ ကိုယ်ရေး data ကိုင်တွယ်ရင်။

### 27.1 Equifax — Swiss cheese ရဲ့ ဥပမာ အပြည့်

US GAO (2018) ရဲ့ အစီရင်ခံစာအရ Equifax breach ကို အလွှာလိုက် ကြည့်ရင် —

| အလွှာ | ရှိလား | အပေါက် |
| --- | --- | --- |
| Vulnerability သတိပေးချက် ဖြန့်ဝေ | ✅ | လက်ခံသူ စာရင်း ခေတ်မမီ — patch လုပ်ရမယ့် admin တွေ မရ |
| Vulnerability scan | ✅ | အဲ့ဒီ portal မှာ မတွေ့ |
| Network traffic စစ်ဆေး | ✅ | Certificate ~၁၀ လ သက်တမ်းကုန် — encrypted traffic ကို မစစ်ဘဲ လွှတ် |

Attacker တွေ data ထုတ်ယူတာ ၂၀၁၇ မေ ၁၃ ကနေ ဇူလိုင် ၂၉ အထိ။ ဘယ်လို တွေ့လဲ ဆိုတော့ — network admin တစ်ယောက်က သက်တမ်းကုန် certificate ကို ပြင်လိုက်တော့မှ ကျူးကျော်မှု လက္ခဏာကို မြင်တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာ — **tool ရှိတာ ≠ tool အလုပ်လုပ်တာ**။ အခန်း ၂ ရဲ့ latent condition (ပုန်းနေတဲ့ အခြေအနေ) တွေ — ခေတ်မမီ စာရင်း၊ သက်တမ်းကုန် certificate — က လအတော်ကြာ ပုန်းနေခဲ့တယ်။

### 27.2 SAST — code ကို ဖတ်ပြီး ရှာ

SAST (Static Application Security Testing) က code ကို run မလုပ်ဘဲ ဖတ်ပြီး security ပုံစံ ဆိုးတွေ ရှာတယ် — အခန်း ၁၆ ရဲ့ static analysis ရဲ့ security ဗားရှင်း။ (ဥပမာ tool — Semgrep, CodeQL, Bandit)

| ဖမ်းကောင်း | ဖမ်းခက် |
| --- | --- |
| SQL ကို string ဆက်ပြီး ဆောက် (injection) | Business logic အမှား — "user A က user B ရဲ့ order ကို ကြည့်လို့ရ" |
| `eval()`, shell command ထဲ user input | Authorization စစ်ချက် **မရှိတာ** |
| အားနည်းတဲ့ crypto (MD5 password) | Configuration အမှား (အခန်း ၃၂) |
| Hardcoded credential ပုံစံ | Service ကြား trust ပြဿနာ |

SAST ရဲ့ ပြဿနာ — **false positive များတယ်**။ Warning ရာချီ ထွက်ရင် developer တွေ လျစ်လျူရှုတယ် (အခန်း ၂၃ fatigue)။ စတင်နည်း —

- Rule အနည်းငယ်နဲ့ စ — injection, command execution, hardcoded secret။
- **Code အသစ်မှာပဲ** gate (ရှိပြီးသား warning ထောင်ချီကို baseline ထား)။
- False positive ကို suppress လုပ်ရင် အကြောင်းပြချက် ရေးခိုင်း။

### 27.3 Dependency scan — ကိုယ်မရေးတဲ့ code

ခေတ်သစ် app တစ်ခုရဲ့ code အများစုက ကိုယ်မရေးတဲ့ library တွေပါ။ Equifax ရဲ့ Struts လည်း dependency ပါ။

Dependency အန္တရာယ် အမျိုးအစား —

| အမျိုးအစား | ဥပမာ | Layer |
| --- | --- | --- |
| **သိပြီးသား vulnerability** | Struts (2017), Log4Shell (2021) | Dependency scanner (Dependabot, `npm audit`, `pip-audit`, OSV) |
| **Supply chain ထိုးဖောက်မှု** | xz utils backdoor (2024) — maintainer အဖြစ် ယုံကြည်မှု ရပြီးမှ backdoor ထည့် | Scanner က **မဖမ်းနိုင်** (မသိသေးလို့) |
| **နာမည် မှားသွင်း** | Typosquatting, AI hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) | Lock file, allowlist, install မလုပ်ခင် စစ် |

CISA ရဲ့ 2024 မတ်လ alert အရ xz utils ဗားရှင်း 5.6.0 နဲ့ 5.6.1 ထဲမှာ ဆိုးကျိုးရှိတဲ့ code ပါခဲ့တယ်။ ဒီဥပမာက scanner ရဲ့ အကန့်အသတ်ကို ပြတယ် — scanner က **သိပြီးသား** ပြဿနာကိုပဲ ရှာတယ်။

Dependency layer တွေ —

1. **Lock file** — ဗားရှင်း အတိအကျ ပိတ်ထား။ Update ကို တမင် လုပ်။
2. **Scanner + auto PR** — သိပြီးသား CVE ပေါ်ရင် update PR အလိုအလျောက်။ ဒါပေမဲ့ PR ကို merge လုပ်မှ အကျိုးရှိ — Equifax လို "သတိပေးချက် ရောက်ပေမဲ့ မလုပ်" မဖြစ်ရ။
3. **Dependency အသစ် ထည့်ရင် review** — "ဒီ package က ဘယ်သူ ထိန်းလဲ၊ download ဘယ်လောက်၊ ဘယ်တုန်းက ရှိလဲ"။
4. **Dependency နည်းနည်း** — ကိုယ် ဆယ်ကြောင်းနဲ့ ရေးနိုင်တာကို package မထည့်နဲ့။

### 27.4 Secret scan — commit ထဲ ပါသွားတဲ့ စကားဝှက်

GitGuardian ရဲ့ *State of Secrets Sprawl 2025* အစီရင်ခံစာအရ —

- 2024 မှာ public GitHub commit တွေထဲ secret **သန်း ၂၃.၈** တွေ့တယ် (ယခင်နှစ်ထက် ၂၅% တိုး)။
- 2022 မှာ ပေါက်ကြားခဲ့တဲ့ secret တွေရဲ့ **၇၀%** က အခုထိ အသုံးပြုလို့ ရနေသေးတယ်။
- Private repository တွေရဲ့ **၃၅%** မှာ secret ပါတယ် (public ရဲ့ ၄.၆% နဲ့ ယှဉ်ရင် အများကြီး ပိုများ)။

နောက်ဆုံး အချက်က စိတ်ဝင်စားစရာ — "private repo ဆိုတော့ ကိစ္စမရှိ" ဆိုတဲ့ ယုံကြည်ချက်က secret ကို code ထဲ ထည့်ဖို့ ပိုလွယ်စေတယ်။ Private repo ကလည်း ပေါက်ကြားနိုင်တယ် — အလုပ်ထွက်သွားတဲ့ ဝန်ထမ်း၊ ခိုးယူခံရတဲ့ laptop၊ repo ကို မတော်တဆ public လုပ်မိခြင်း။

Secret layer တွေ —

| အချိန် | Layer |
| --- | --- |
| ရေးနေစဉ် | `.env` ကို `.gitignore`, secret manager သုံး |
| Commit မလုပ်ခင် | Pre-commit hook (gitleaks, detect-secrets) |
| Push လုပ်ချိန် | GitHub push protection — secret ပုံစံ တွေ့ရင် push ကို ငြင်း |
| CI | Secret scan — required check (အခန်း ၂၅) |
| ပေါက်သွားပြီ | **ချက်ချင်း rotate (ပြောင်း)**။ Commit ကို ဖျက်ရုံ မလုံလောက် — history, fork, cache ထဲမှာ ရှိနေ |

အရေးကြီးဆုံး အချက် — **secret ပေါက်ရင် ဖျက်တာ မဟုတ်ဘဲ ပြောင်းတာ**။ ၇၀% က နှစ်နှစ်ကြာ အသုံးပြုလို့ရနေတာက ဒီအဆင့်ကို မလုပ်ကြလို့ပါ။

### 27.5 Threat modeling — STRIDE

Tool တွေက **ရှိပြီးသား code** ကို စစ်တယ်။ Threat modeling က **design အဆင့်မှာ** "ဘယ်လို တိုက်ခိုက်ခံရနိုင်လဲ" ကို မေးတယ် — အခန်း ၉ ရဲ့ pre-mortem ရဲ့ security ဗားရှင်း။

Microsoft ရဲ့ STRIDE က မေးခွန်း ခြောက်ခု ပေးတယ် —

| အက္ခရာ | Threat | မေးခွန်း | ဥပမာ ကာကွယ်ချက် |
| --- | --- | --- | --- |
| **S** | Spoofing | တခြားသူ အယောင်ဆောင်လို့ ရလား | Authentication, MFA |
| **T** | Tampering | Data ကို ပြင်လို့ ရလား | Signature, integrity check, permission |
| **R** | Repudiation | "ငါ မလုပ်ဘူး" လို့ ငြင်းလို့ ရလား | Audit log (အခန်း ၃၅) |
| **I** | Information disclosure | မဆိုင်သူ ကြည့်လို့ ရလား | Authorization, encryption |
| **D** | Denial of service | Service ကို ရပ်အောင် လုပ်လို့ ရလား | Rate limit, quota |
| **E** | Elevation of privilege | ခွင့်ပြုချက် ထက် ပိုရလား | Least privilege, input validation |

လက်တွေ့ — feature အသစ် တစ်ခုအတွက် ၃၀ မိနစ် —

1. Data ဘယ်ကနေ ဘယ်ကို စီးလဲ ပုံကြမ်း ဆွဲ (user → API → DB → third party)။
2. **Trust boundary** (ယုံကြည်မှု နယ်နိမိတ်) တွေ — user input ဝင်တဲ့ နေရာ၊ ပြင်ပ service ခေါ်တဲ့ နေရာ — မှာ အမှတ်အသား လုပ်။
3. Boundary တစ်ခုချင်းမှာ STRIDE ခြောက်ခုကို မေး။
4. ဖြေမရတဲ့ မေးခွန်းကို design doc (အခန်း ၁၀) မှာ ထည့်။

### 27.6 Code agent ရဲ့ security အန္တရာယ် အသစ်

Agent က security ကို နည်းလမ်း နှစ်မျိုးနဲ့ ပြောင်းတယ် —

**Agent ရေးတဲ့ code** —
- Hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) — attacker က အဲ့ဒီ နာမည်နဲ့ package တင်ထားနိုင်။
- Training data ထဲက ခေတ်မမီ ပုံစံ — ဗားရှင်း ဟောင်း၊ deprecated crypto။
- Test pass အောင် security check ကို ဖြုတ် — "auth middleware ကြောင့် test fail လို့ ခဏ comment out"။
- Secret ကို code ထဲ ထည့် — "အလုပ်ဖြစ်အောင်" `.env` ထဲက key ကို hardcode။

**Agent ကိုယ်တိုင် attack surface** —
- Agent က ဖတ်တဲ့ ဖိုင်၊ web page၊ issue ထဲမှာ ညွှန်ကြားချက် ထည့်ထားရင် (prompt injection) — agent က secret ကို ပြင်ပ ပို့ ဒါမှမဟုတ် ဆိုးကျိုးရှိတဲ့ command run နိုင်။
- Agent မှာ secret, network, write permission ရှိလေ — blast radius ကြီးလေ။

ကာကွယ်နည်း (အခန်း ၁၈ နဲ့ ချိတ်) —

- Agent ကို sandbox ထဲမှာ — network ကို allowlist, secret ကို မပေး ဒါမှမဟုတ် အနည်းဆုံး။
- Package install ကို approval လို၊ ဒါမှမဟုတ် allowlist registry။
- Pre-commit secret scan ကို agent workflow ထဲမှာ — agent က hook ကို ကျော်မရ (`--no-verify` ကို deny)။
- Auth, crypto, permission ဖိုင် ပြောင်းလဲမှု → CODEOWNERS (အခန်း ၂၂)။
- Agent instruction — "Security check ကို ဖြုတ်/ကျော်ရင် ရပ်ပြီး မေး"။

### 27.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| SAST | Org-wide, security team tune | Semgrep/CodeQL rule အနည်းငယ် | CodeQL (GitHub free for public) / Semgrep |
| Dependency | SBOM, scanner, update SLA | Dependabot + merge စည်းကမ်း | Dependabot + lock file + package install approval |
| Secret | Push protection + scan + rotation runbook | Push protection + pre-commit | Push protection + pre-commit + agent ကို secret မပေး |
| Threat model | Feature ကြီးတိုင်း security review | Auth/payment feature မှာ | STRIDE ၃၀ မိနစ် — data ပြင်ပ ထွက်တဲ့ feature မှာ |
| ပြင်ပ | Pentest, bug bounty | ရံဖန်ရံခါ pentest | ကျွမ်းကျင်သူ တိုင်ပင် (ငွေ/ကိုယ်ရေး data ကိုင်ရင်) |

## မှတ်ထားရန်

- Equifax — သတိပေးချက်၊ scan၊ traffic စစ်ဆေး သုံးခုလုံး ရှိပေမဲ့ အပေါက် သုံးခု တစ်တန်းတည်း။ **Tool ရှိ ≠ tool အလုပ်လုပ်**။
- SAST — ပုံစံ ဆိုးကို ဖမ်း၊ logic/authorization မရှိတာကို မဖမ်း။ Code အသစ်မှာ စ။
- Dependency scanner — သိပြီးသားကိုပဲ ဖမ်း။ Lock file, dependency နည်းနည်း, update PR ကို merge။
- Secret — ပေါက်ရင် **rotate**။ Private repo ကလည်း ပေါက်တယ်။
- STRIDE — design အဆင့်မှာ trust boundary တစ်ခုချင်းကို မေးခွန်း ခြောက်ခု။
- Agent — sandbox, secret မပေး, package install ထိန်း, hook ကျော်မရ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo မှာ gitleaks (သို့မဟုတ် တူတဲ့ tool) ကို **history တစ်ခုလုံး** အပေါ် run ကြည့်ပါ။ တွေ့ရင် — ဖျက်မယ့်အစား rotate လုပ်ပါ။
2. Dependabot (သို့မဟုတ် တူတဲ့) alert တွေ ဘယ်နှခု ဖွင့်ထားလဲ ကြည့်ပါ။ အဟောင်းဆုံးက ဘယ်လောက် ကြာပြီလဲ။
3. နောက် feature တစ်ခုအတွက် data flow ပုံကြမ်း ဆွဲပြီး trust boundary တစ်ခုမှာ STRIDE ခြောက်ခု မေးကြည့်ပါ။

## Sources

- US Government Accountability Office (2018). [Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach (GAO-18-559)](https://www.gao.gov/assets/700/694347.pdf).
- GitGuardian (2025). [The State of Secrets Sprawl 2025](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2025/).
- CISA (2024). [Reported Supply Chain Compromise Affecting XZ Utils Data Compression Library, CVE-2024-3094](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094).
- Microsoft Learn. [Threat Modeling Tool threats (STRIDE)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025* (ကြည့် — အခန်း ၁၉)။
