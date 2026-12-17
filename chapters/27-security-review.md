# အခန်း ၂၇ — Security review: SAST, dependency scan, secret scan, threat modeling

![Chapter 27 illustration](../assets/chapter-27-security-review.png)

> 2017 မတ်လ ၈ ရက်လောက်မှာ US-CERT က Apache Struts framework ရဲ့ အားနည်းချက်တစ်ခုကို ကြေညာတယ်။ ၁၀ ရက်နေ့မှာ attacker တွေက Equifax ရဲ့ system ကို scan လုပ်နေကြပြီ။
>
> Equifax မှာ patch လုပ်ဖို့ လုပ်ငန်းစဉ် ရှိတယ်။ Vulnerability scan လည်း ရှိတယ်။ Network traffic စစ်တဲ့ စက်လည်း ရှိတယ်။
>
> ဒါပေမဲ့ သတိပေးစာက ခေတ်မမီတော့တဲ့ စာရင်းဆီ ရောက်သွားတယ်။ Scan က အဲဒီ portal မှာ အားနည်းချက်ကို မတွေ့ခဲ့ဘူး။ Traffic စစ်တဲ့ စက်ရဲ့ certificate က ဆယ်လလောက် သက်တမ်းကုန်နေခဲ့တယ်။
>
> အလွှာသုံးခု၊ အပေါက်သုံးခု၊ တစ်တန်းတည်း။ လူ သန်း ၁၄၅ ကျော်ရဲ့ ကိုယ်ရေးအချက်အလက် ပေါက်ကြားခဲ့တယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Secret တစ်ခု commit ထဲ ပါသွားခဲ့တာ၊ dependency alert ကို ကြာကြာ ပစ်ထားမိခဲ့တာ၊ ဒါမှမဟုတ် security tool တစ်ခု ရှိပေမဲ့ တကယ် အလုပ်မလုပ်နေတာ တွေ့ခဲ့တာ။ ဘယ်လိုသိလိုက်လဲ၊ ဘာလုပ်ခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Security review ရဲ့ အလွှာလေးခု (SAST, dependency, secret, threat modeling) က ဘာကို ဖမ်းလဲ သိမယ်။
- Tool တစ်ခုချင်းရဲ့ အပေါက်ကို နားလည်မယ်။
- STRIDE နဲ့ ရိုးရှင်းတဲ့ threat modeling လုပ်တတ်မယ်။
- Code agent ကြောင့် ပေါ်လာတဲ့ security အန္တရာယ်အသစ်တွေကို သိမယ်။

> သတိပြုရန်: ဒီအခန်းက security အလွှာတွေကို ဘယ်လို စဉ်းစားမလဲ ပြတာပါ။ ကိုယ့် system အတွက် အတိအကျ ဘာလုပ်ရမလဲ ဆိုတာ security ကျွမ်းကျင်သူနဲ့ တိုင်ပင်ပါ။ ငွေ၊ ကျန်းမာရေး၊ ကိုယ်ရေး data ကိုင်တွယ်ရင် အထူးသဖြင့်ပါ။

### 27.1 Equifax: Swiss cheese ရဲ့ ဥပမာ အပြည့်

US GAO (2018) အစီရင်ခံစာအရ Equifax breach ကို အလွှာလိုက် ကြည့်ရင် ဒီလိုပါ။

| အလွှာ | ရှိလား | အပေါက် |
| --- | --- | --- |
| Vulnerability သတိပေးချက် ဖြန့်ဝေတာ | ရှိ | လက်ခံသူစာရင်း ခေတ်မမီလို့ patch လုပ်ရမယ့် admin တွေ မရ |
| Vulnerability scan | ရှိ | အဲဒီ portal မှာ မတွေ့ |
| Network traffic စစ်ဆေးတာ | ရှိ | Certificate ဆယ်လလောက် သက်တမ်းကုန်လို့ encrypted traffic ကို မစစ်ဘဲ လွှတ် |

Attacker တွေ data ထုတ်ယူတာ 2017 မေ ၁၃ ကနေ ဇူလိုင် ၂၉ အထိ ကြာတယ်။ Network admin တစ်ယောက်က သက်တမ်းကုန် certificate ကို ပြင်လိုက်မှ ကျူးကျော်မှု လက္ခဏာကို မြင်ခဲ့တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာက tool ရှိတာနဲ့ tool အလုပ်လုပ်တာ မတူဘူး ဆိုတာပါ။ ခေတ်မမီတဲ့ စာရင်း၊ သက်တမ်းကုန် certificate လို အခန်း ၂ က latent condition (ပုန်းနေတဲ့ အခြေအနေ) တွေက လအတော်ကြာ ပုန်းနေခဲ့တယ်။

### 27.2 SAST: code ကို ဖတ်ပြီး ရှာ

SAST (Static Application Security Testing) က code ကို run မလုပ်ဘဲ ဖတ်ပြီး security ပုံစံဆိုးတွေကို ရှာတယ်။ အခန်း ၁၆ က static analysis ရဲ့ security ဗားရှင်းပါ။ Semgrep, CodeQL, Bandit လို tool တွေ ရှိတယ်။

| ဖမ်းကောင်းတာ | ဖမ်းခက်တာ |
| --- | --- |
| SQL ကို string ဆက်ပြီး ဆောက်တာ (injection) | "User A က user B ရဲ့ order ကို ကြည့်လို့ရ" လို business logic အမှား |
| `eval()`၊ shell command ထဲကို user input ထည့်တာ | Authorization စစ်ချက် မရှိတာ |
| အားနည်းတဲ့ crypto (MD5 password) | Configuration အမှား (အခန်း ၃၂) |
| Hardcoded credential ပုံစံ | Service ကြား trust ပြဿနာ |

SAST ရဲ့ ပြဿနာက false positive များတာပါ။ Warning ရာချီ ထွက်ရင် developer တွေ လျစ်လျူရှုလာတယ် (အခန်း ၂၃ fatigue)။ ဒါကြောင့် injection, command execution, hardcoded secret လို rule အနည်းငယ်နဲ့ စပါ။ ရှိပြီးသား warning ထောင်ချီကို baseline ထားပြီး code အသစ်မှာပဲ gate လုပ်ပါ။ False positive ကို suppress လုပ်ရင် အကြောင်းပြချက် ရေးခိုင်းပါ။

### 27.3 Dependency scan: ကိုယ်မရေးတဲ့ code

ခေတ်သစ် app တစ်ခုရဲ့ code အများစုက ကိုယ်မရေးတဲ့ library တွေပါ။ Equifax က Struts လည်း dependency တစ်ခုပါ။

| အမျိုးအစား | ဥပမာ | ကာကွယ်တဲ့ အလွှာ |
| --- | --- | --- |
| သိပြီးသား vulnerability | Struts (2017)၊ Log4Shell (2021) | Dependency scanner (Dependabot, `npm audit`, `pip-audit`, OSV) |
| Supply chain ထိုးဖောက်မှု | xz utils backdoor (2024)၊ maintainer အဖြစ် ယုံကြည်မှုရပြီးမှ backdoor ထည့် | Scanner က မဖမ်းနိုင် (မသိသေးလို့) |
| နာမည်မှား သွင်းတာ | Typosquatting၊ AI hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) | Lock file၊ allowlist၊ install မလုပ်ခင် စစ် |

CISA ရဲ့ 2024 မတ်လ alert အရ xz utils ဗားရှင်း 5.6.0 နဲ့ 5.6.1 ထဲမှာ ဆိုးကျိုးရှိတဲ့ code ပါခဲ့တယ်။ ဒီဥပမာက scanner ရဲ့ အကန့်အသတ်ကို ပြတယ်။ Scanner က သိပြီးသား ပြဿနာကိုပဲ ရှာတယ်။

Dependency အတွက် အလွှာလေးခု ထားပါ။ Lock file နဲ့ ဗားရှင်းအတိအကျ ပိတ်ထားပြီး update ကို တမင်လုပ်ပါ။ Scanner နဲ့ auto PR ထားပြီး သိပြီးသား CVE ပေါ်ရင် update PR အလိုအလျောက် ဖွင့်ပါစေ။ ဒါပေမဲ့ PR ကို merge လုပ်မှ အကျိုးရှိတယ်၊ Equifax လို သတိပေးချက် ရောက်ပေမဲ့ မလုပ်ဘဲ မနေပါနဲ့။ Dependency အသစ် ထည့်ရင် ဘယ်သူ ထိန်းလဲ၊ download ဘယ်လောက်လဲ၊ ဘယ်တုန်းက ရှိလဲ review လုပ်ပါ။ နောက်ဆုံး dependency ကို နည်းနည်းပဲ ထားပါ။ ဆယ်ကြောင်းနဲ့ ကိုယ်တိုင်ရေးနိုင်တာကို package မထည့်ပါနဲ့။

### 27.4 Secret scan: commit ထဲ ပါသွားတဲ့ စကားဝှက်

GitGuardian ရဲ့ *State of Secrets Sprawl 2025* အစီရင်ခံစာအရ 2024 မှာ public GitHub commit တွေထဲမှာ secret သန်း ၂၃.၈ တွေ့တယ်၊ ယခင်နှစ်ထက် ၂၅% တိုးတယ်။ 2022 မှာ ပေါက်ကြားခဲ့တဲ့ secret တွေရဲ့ ၇၀% က အခုထိ သုံးလို့ရနေသေးတယ်။ Private repository တွေရဲ့ ၃၅% မှာ secret ပါတယ်၊ public ရဲ့ ၄.၆% နဲ့ ယှဉ်ရင် အများကြီး ပိုများတယ်။

နောက်ဆုံးအချက်က စိတ်ဝင်စားစရာပါ။ "Private repo ပဲ၊ ကိစ္စမရှိဘူး" ဆိုတဲ့ ယုံကြည်ချက်က secret ကို code ထဲ ထည့်ဖို့ ပိုလွယ်စေတယ်။ Private repo ကလည်း ပေါက်ကြားနိုင်တယ်။ အလုပ်ထွက်သွားတဲ့ ဝန်ထမ်း၊ ခိုးခံရတဲ့ laptop၊ repo ကို မတော်တဆ public လုပ်မိတာ။

| အချိန် | အလွှာ |
| --- | --- |
| ရေးနေစဉ် | `.env` ကို `.gitignore` ထဲထည့်၊ secret manager သုံး |
| Commit မလုပ်ခင် | Pre-commit hook (gitleaks, detect-secrets) |
| Push လုပ်ချိန် | GitHub push protection၊ secret ပုံစံ တွေ့ရင် push ကို ငြင်း |
| CI | Secret scan ကို required check လုပ် (အခန်း ၂၅) |
| ပေါက်သွားပြီ | ချက်ချင်း rotate (ပြောင်း)။ Commit ကို ဖျက်ရုံ မလုံလောက်၊ history, fork, cache ထဲမှာ ကျန်နေတယ် |

အရေးကြီးဆုံးက secret ပေါက်ရင် ဖျက်တာ မဟုတ်ဘဲ ပြောင်းရတာပါ။ ၇၀% က နှစ်နှစ်ကြာအောင် သုံးလို့ရနေတာ ဒီအဆင့်ကို မလုပ်ကြလို့ပါ။

### 27.5 Threat modeling: STRIDE

Tool တွေက ရှိပြီးသား code ကို စစ်တယ်။ Threat modeling ကတော့ design အဆင့်မှာ "ဘယ်လို တိုက်ခိုက်ခံရနိုင်လဲ" လို့ မေးတယ်။ အခန်း ၉ က pre-mortem ရဲ့ security ဗားရှင်းပါ။

Microsoft ရဲ့ STRIDE က မေးခွန်းခြောက်ခု ပေးတယ်။

| အက္ခရာ | Threat | မေးခွန်း | ဥပမာ ကာကွယ်ချက် |
| --- | --- | --- | --- |
| S | Spoofing | တခြားသူ အယောင်ဆောင်လို့ ရလား | Authentication၊ MFA |
| T | Tampering | Data ကို ပြင်လို့ ရလား | Signature၊ integrity check၊ permission |
| R | Repudiation | "ငါ မလုပ်ဘူး" လို့ ငြင်းလို့ ရလား | Audit log (အခန်း ၃၅) |
| I | Information disclosure | မဆိုင်သူ ကြည့်လို့ ရလား | Authorization၊ encryption |
| D | Denial of service | Service ကို ရပ်အောင် လုပ်လို့ ရလား | Rate limit၊ quota |
| E | Elevation of privilege | ခွင့်ပြုထားတာထက် ပိုရလား | Least privilege၊ input validation |

လက်တွေ့မှာ feature အသစ်တစ်ခုအတွက် မိနစ် ၃၀ လောက်ပေးပါ။ Data ဘယ်ကနေ ဘယ်ကို စီးလဲ (user, API, DB, third party) ပုံကြမ်းဆွဲပါ။ User input ဝင်တဲ့နေရာ၊ ပြင်ပ service ခေါ်တဲ့နေရာ လို trust boundary (ယုံကြည်မှု နယ်နိမိတ်) တွေကို အမှတ်အသားလုပ်ပါ။ Boundary တစ်ခုချင်းမှာ STRIDE ခြောက်ခုကို မေးပါ။ ဖြေမရတဲ့ မေးခွန်းတွေကို design doc (အခန်း ၁၀) ထဲ ထည့်ပါ။

### 27.6 Code agent ရဲ့ security အန္တရာယ်အသစ်

Agent က security ကို နည်းလမ်းနှစ်မျိုးနဲ့ ပြောင်းတယ်။

ပထမက agent ရေးတဲ့ code ပါ။ Hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) ကို attacker က အဲဒီနာမည်နဲ့ package တင်ထားနိုင်တယ်။ Training data ထဲက ဗားရှင်းဟောင်း၊ deprecated crypto လို ခေတ်မမီတဲ့ ပုံစံတွေ ပါလာတတ်တယ်။ Test pass အောင် security check ကို ဖြုတ်တတ်တယ်၊ "auth middleware ကြောင့် test fail လို့ ခဏ comment out လုပ်ထားတယ်" ဆိုတာမျိုး။ အလုပ်ဖြစ်အောင်ဆိုပြီး `.env` ထဲက key ကို code ထဲ hardcode လုပ်တတ်တယ်။

ဒုတိယက agent ကိုယ်တိုင် attack surface ဖြစ်နေတာပါ။ Agent ဖတ်တဲ့ ဖိုင်၊ web page၊ issue ထဲမှာ ညွှန်ကြားချက် ထည့်ထားရင် (prompt injection) agent က secret ကို ပြင်ပ ပို့တာ၊ ဆိုးကျိုးရှိတဲ့ command run တာ လုပ်နိုင်တယ်။ Agent မှာ secret, network, write permission ရှိလေ blast radius ကြီးလေပါ။

ကာကွယ်ဖို့ (အခန်း ၁၈ နဲ့ ချိတ်ပြီး) agent ကို sandbox ထဲမှာ ထားပါ၊ network ကို allowlist လုပ်ပြီး secret ကို မပေးပါနဲ့ ဒါမှမဟုတ် အနည်းဆုံးပဲ ပေးပါ။ Package install ကို approval လိုအောင် ဒါမှမဟုတ် allowlist registry ကနေပဲ ရအောင် ထားပါ။ Agent workflow ထဲမှာ pre-commit secret scan ထားပြီး agent က hook ကို ကျော်လို့မရအောင် `--no-verify` ကို deny လုပ်ပါ။ Auth, crypto, permission ဖိုင် ပြောင်းလဲမှုကို CODEOWNERS (အခန်း ၂၂) နဲ့ ထိန်းပါ။ Agent instruction ထဲမှာ "Security check ကို ဖြုတ်ဖို့ ဒါမှမဟုတ် ကျော်ဖို့ လိုလာရင် ရပ်ပြီး မေးပါ" လို့ ထည့်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က secret ကို hardcode လုပ်တာ၊ security check ကို ဖြုတ်တာ၊ ဒါမှမဟုတ် ကိုယ်မသိတဲ့ package ကို ထည့်သွင်းတာ တွေ့ခဲ့ရင်။ ဘယ်အလွှာက ဖမ်းလိုက်လဲ။

### 27.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| SAST | Org-wide၊ security team က tune | Semgrep ဒါမှမဟုတ် CodeQL rule အနည်းငယ် | CodeQL (public repo အတွက် GitHub မှာ အခမဲ့) ဒါမှမဟုတ် Semgrep |
| Dependency | SBOM၊ scanner၊ update SLA | Dependabot နဲ့ merge စည်းကမ်း | Dependabot၊ lock file၊ package install approval |
| Secret | Push protection၊ scan၊ rotation runbook | Push protection နဲ့ pre-commit | Push protection၊ pre-commit၊ agent ကို secret မပေး |
| Threat model | Feature ကြီးတိုင်း security review | Auth, payment feature မှာ | Data ပြင်ပထွက်တဲ့ feature မှာ STRIDE မိနစ် ၃၀ |
| ပြင်ပ | Pentest၊ bug bounty | ရံဖန်ရံခါ pentest | ငွေ ဒါမှမဟုတ် ကိုယ်ရေး data ကိုင်ရင် ကျွမ်းကျင်သူ တိုင်ပင် |

## မှတ်ထားရန်

- Equifax မှာ သတိပေးချက်၊ scan၊ traffic စစ်ဆေးတာ သုံးခုလုံး ရှိပေမဲ့ အပေါက်သုံးခု တစ်တန်းတည်း ဖြစ်သွားတယ်။ Tool ရှိတာနဲ့ tool အလုပ်လုပ်တာ မတူဘူး။
- SAST က ပုံစံဆိုးတွေကို ဖမ်းတယ်၊ logic အမှားနဲ့ authorization မရှိတာကို မဖမ်းဘူး။ Code အသစ်ကနေ စပါ။
- Dependency scanner က သိပြီးသားကိုပဲ ဖမ်းတယ်။ Lock file ထား၊ dependency နည်းနည်းထား၊ update PR ကို merge လုပ်ပါ။
- Secret ပေါက်ရင် rotate လုပ်ပါ။ Private repo ကလည်း ပေါက်တယ်။
- STRIDE နဲ့ design အဆင့်မှာ trust boundary တစ်ခုချင်းကို မေးခွန်းခြောက်ခု မေးပါ။
- Agent ကို sandbox ထဲထား၊ secret မပေး၊ package install ကို ထိန်း၊ hook ကို ကျော်မရအောင် လုပ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo မှာ gitleaks (ဒါမှမဟုတ် တူတဲ့ tool) ကို history တစ်ခုလုံးပေါ် run ကြည့်ပါ။ တွေ့ရင် ဖျက်မယ့်အစား rotate လုပ်ပါ။
2. Dependabot (ဒါမှမဟုတ် တူတဲ့ tool) alert ဘယ်နှခု ဖွင့်ထားလဲ ကြည့်ပါ။ အဟောင်းဆုံးက ဘယ်လောက် ကြာပြီလဲ။
3. နောက် feature တစ်ခုအတွက် data flow ပုံကြမ်းဆွဲပြီး trust boundary တစ်ခုမှာ STRIDE ခြောက်ခု မေးကြည့်ပါ။
## Sources

- US Government Accountability Office (2018). [Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach (GAO-18-559)](https://www.gao.gov/assets/700/694347.pdf).
- GitGuardian (2025). [The State of Secrets Sprawl 2025](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2025/).
- CISA (2024). [Reported Supply Chain Compromise Affecting XZ Utils Data Compression Library, CVE-2024-3094](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094).
- Microsoft Learn. [Threat Modeling Tool threats (STRIDE)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025* (ကြည့် — အခန်း ၁၉)။
