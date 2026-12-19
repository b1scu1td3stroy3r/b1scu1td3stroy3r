# Hi, I'm Terry 👋 (`b1scu1td3stroy3r`)

```text
 ____  _                _ _   ____            _                                
| __ )(_)___  ___ _   _(_) |_|  _ \  ___  ___| |_ _ __ ___  _   _  ___ _ __ 
|  _ \| / __|/ __| | | | | __| | | |/ _ \/ __| __| '__/ _ \| | | |/ _ \ '__|
| |_) | \__ \ (__| |_| | | |_| |_| |  __/\__ \ |_| | | (_) | |_| |  __/ |   
|____/|_|___/\___|\__,_|_|\__|____/ \___||___/\__|_|  \___/ \__, |\___|_|   
                                                            |___/            
```

**I'm a final-year Computing & IT student at The Open University (MBCS) who builds application security tools, mostly around insecure deserialisation and web recon.** Yes, they're all named after biscuits.

<p align="center">
  <a href="https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/writeups.html"><img src="https://img.shields.io/badge/%F0%9F%93%9D%20WRITE--UPS-HACK_THE_BOX-00aa44?style=for-the-badge" alt="Hack The Box write-ups"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/terry-white-mbcs-78781b394/"><img src="https://img.shields.io/badge/LINKEDIN-TERRY_WHITE-0077B5?style=for-the-badge" alt="LinkedIn"></a>&nbsp;&nbsp;<a href="https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/arcade.html"><img src="https://img.shields.io/badge/%F0%9F%8E%AE%20ARCADE-PLAY-333333?style=for-the-badge" alt="Biscuit arcade"></a>
</p>

---

## 🔍 Start here: crumbtrail + crumble

Two Python tools that work as a pair. One finds the host worth your evening; the other tells you whether the blob you found there is dangerous.

### [crumbtrail](https://github.com/b1scu1td3stroy3r/crumbtrail): recon-to-signal triage for bug bounty

Takes a program's scope, enumerates hosts passively, then checks headers, TLS, CORS and signs of deserialisation. The output is a ranked shortlist with reasons, not a dump of every host. Watch mode reports only what changed since the last run.

### [crumble](https://github.com/b1scu1td3stroy3r/crumble): deserialisation blob triage

Identifies and decodes serialised data from Python, PHP, Java, .NET, Ruby and Node, then gives a severity verdict. It **never deserialises or executes the blob**, so it's safe to point at a hostile one. Standard library only.

```text
$ python -m crumble 'gASV...'
crumble — deserialisation blob triage
============================================================
encoding : base64  (40 bytes)
format   : pickle  (90% — pickle protocol 4 opcode (0x80))
structure: 15 opcodes; invokes REDUCE; 1 global(s) referenced
classes  : posix.system
danger   :
    ![ call opcode + dangerous global = arbitrary code on load
    ![ references posix.system

VERDICT [CRITICAL] Python pickle that invokes a dangerous global — arbitrary code on unpickle.
next     : If the server unpickles this input, it's RCE. Confirm the sink deserialises untrusted data.
```

---

## 🍪 Flagship app: [Biscuit CRM](https://github.com/b1scu1td3stroy3r/Biscuit-CRM)

**[Live app](https://biscuit-crm-six.vercel.app)** · TypeScript, Next.js, React, Tailwind CSS, IndexedDB

An open-source, local-first CRM with **no central database**. Company data stays in the browser and the client's own Google Workspace or Microsoft 365, so there's no vendor-held copy to breach.

- **Offline-first:** changes are stored in the browser's IndexedDB and queued in an outbox for syncing.
- **Operations:** a `Lead → Sales → Procurement → Logistics → Support` pipeline and Gantt scheduling, with role-based permissions.
- **Integrations:** Google and Microsoft Entra ID sign-in, Companies House lookups, and CSV imports mapped for QuickBooks and Xero exports.

---

## 🧰 The rest of the biscuit tin

| Tool | What it does | Built with |
| :--- | :--- | :--- |
| **[bourbon](https://github.com/b1scu1td3stroy3r/bourbon)** | Inspects TLS certificate chains and SANs, and flags lookalike domains | Node.js, no dependencies |
| **[jaffacake](https://github.com/b1scu1td3stroy3r/jaffacake)** | Local-only CTF tracker that exports HTML write-ups | Node.js / SQLite |
| **[hobnobber](https://github.com/b1scu1td3stroy3r/hobnobber)** | Correlates public Git metadata and generates search pivots for OSINT | Python |
| **[pink-wafer](https://github.com/b1scu1td3stroy3r/pink-wafer)** | Finds and hides data in images and audio, in the browser | HTML5 / Typed Arrays |

**Early tools:** [shortbread](https://github.com/b1scu1td3stroy3r/shortbread) (HTTP security header checker), [custard-cream](https://github.com/b1scu1td3stroy3r/custard-cream) (string decoder and hash identifier) and [jammy-dodger](https://github.com/b1scu1td3stroy3r/jammy-dodger) (Java deserialisation demo and stream checker).

---

## 🎯 Skills, with receipts

| Skill | Where to see it |
| :--- | :--- |
| Deserialisation analysis | [crumble](https://github.com/b1scu1td3stroy3r/crumble), [jammy-dodger](https://github.com/b1scu1td3stroy3r/jammy-dodger) |
| Recon and attack surface triage | [crumbtrail](https://github.com/b1scu1td3stroy3r/crumbtrail), [hobnobber](https://github.com/b1scu1td3stroy3r/hobnobber) |
| IDOR, PCAP analysis, Linux capabilities | [HTB: Cap](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/cap.html) |
| API enumeration, Windows kiosk breakout | [HTB: Touch](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/touch.html) |
| TypeScript and web app development | [Biscuit CRM](https://github.com/b1scu1td3stroy3r/Biscuit-CRM) |
| Canvas games in plain JavaScript | [The arcade](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/arcade.html) |

---

## 🎮 Tea break

I also build browser games, all biscuit-based. [Visit the arcade](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/arcade.html), or [defend the firewall in b1scu1td3stroy3r](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/b1scu1td3stroy3r.html).

---

## 📬 Connect & Verify
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/terry-white-mbcs-78781b394/)
[![Credly](https://img.shields.io/badge/Credly-Verified_Badges-FF6B00?style=flat&logo=credly&logoColor=white)](https://www.credly.com/users/terry_white)
[![Hack The Box](https://img.shields.io/badge/b1scu1td3stroy3r-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://app.hackthebox.com/public/users/2571595)
[![CTFtime](https://img.shields.io/badge/CTFtime-b1scu1td3stroy3r-E63946?style=flat&logo=flag&logoColor=white)](https://ctftime.org/user/237405)
[![GitHub](https://img.shields.io/badge/GitHub-b1scu1td3stroy3r-181717?style=flat&logo=github&logoColor=white)](https://github.com/b1scu1td3stroy3r)
[![Codecademy](https://img.shields.io/badge/Codecademy-Verified_Skills-1F425B?style=flat&logo=codecademy&logoColor=white)](https://www.codecademy.com/users/b1scu1td3stroy3r/achievements)
