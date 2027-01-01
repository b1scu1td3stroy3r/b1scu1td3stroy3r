<p align="center"><img src="banner.svg" width="100%" alt="Animated terminal banner: a pixel biscuit rolls across, leaves the name BiscuitDestroyer in ASCII art, then gets eaten"></p>

# Hi, I'm Terry 👋 (`b1scu1td3stroy3r`)

**I'm a final-year Computing & IT student at The Open University (MBCS) who builds application security tools, mostly around insecure deserialisation and web recon.** Yes, they're all named after biscuits.

🔨 **Currently building:** [crumble](https://github.com/b1scu1td3stroy3r/crumble), which now [runs in your browser](https://b1scu1td3stroy3r.github.io/crumble/). New here? Start with [how to tell if a serialised blob is dangerous](https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/serialised-blobs.html).

<p align="center">
  <a href="https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/writeups.html"><img src="https://img.shields.io/badge/%F0%9F%93%9D%20WRITE--UPS-READ-00aa44?style=for-the-badge" alt="Write-ups"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/terry-white-mbcs-78781b394/"><img src="https://img.shields.io/badge/LINKEDIN-TERRY_WHITE-0077B5?style=for-the-badge" alt="LinkedIn"></a>&nbsp;&nbsp;<a href="https://b1scu1td3stroy3r.github.io/b1scu1td3stroy3r/arcade.html"><img src="https://img.shields.io/badge/%F0%9F%8E%AE%20ARCADE-PLAY-333333?style=for-the-badge" alt="Biscuit arcade"></a>
</p>

---

## 🔍 Start here: crumble + crumbtrail

Two Python tools that work as a pair. crumble tells you whether a blob is dangerous; crumbtrail finds the hosts worth checking.

### [crumble](https://github.com/b1scu1td3stroy3r/crumble): deserialisation blob triage

Identifies and decodes serialised data from Python, PHP, Java, .NET, Ruby and Node, then gives a severity verdict. It **never deserialises or executes the blob**, so it's safe to point at a hostile one. Standard library only.

**[Try it in your browser](https://b1scu1td3stroy3r.github.io/crumble/)** · **[Check pull requests with the GitHub Action](https://github.com/marketplace/actions/crumble-check)**

[![crumble identifies a Python pickle that would run a shell command and rates it critical](https://raw.githubusercontent.com/b1scu1td3stroy3r/crumble/master/docs/crumble.gif)](https://b1scu1td3stroy3r.github.io/crumble/)

### [crumbtrail](https://github.com/b1scu1td3stroy3r/crumbtrail): recon-to-signal triage for bug bounty

Takes a program's scope, enumerates hosts passively, then checks headers, TLS, CORS and signs of deserialisation. The output is a ranked shortlist with reasons, not a dump of every host. Watch mode reports only what changed since the last run.

Every redirect is checked against your scope before it's followed, so a target can't bounce it onto a host you're not allowed to touch.

---

## 🌍 Open-source contributions

| Project | Contribution | Status |
| :--- | :--- | :--- |
| **[NVIDIA Container Toolkit](https://github.com/NVIDIA/nvidia-container-toolkit)** | [#2225](https://github.com/NVIDIA/nvidia-container-toolkit/pull/2225): require absolute paths for `ldconfig` in the config | Approved, awaiting merge |
| **[Kubernetes](https://github.com/kubernetes/kubernetes)** | [#145585](https://github.com/kubernetes/kubernetes/pull/145585): correct the field names reported in validation errors | In review |

---

## 🍪 Flagship app: [Biscuit CRM](https://github.com/b1scu1td3stroy3r/Biscuit-CRM)

**[Live app](https://biscuitcrm.app)** · TypeScript, Next.js, React, Tailwind CSS, IndexedDB

An open-source, local-first CRM with **no central database**. Company data stays in the browser and the client's own Google Workspace or Microsoft 365, so there's no vendor-held copy to breach.

- **Offline-first:** changes are stored in the browser's IndexedDB and queued in an outbox for syncing.
- **Operations:** a `Lead → Sales → Procurement → Logistics → Support` pipeline and Gantt scheduling, with role-based permissions.
- **Integrations:** Google and Microsoft Entra ID sign-in, Companies House lookups, and CSV imports mapped for QuickBooks and Xero exports.

---

## 🧰 The rest of the biscuit tin

| Tool | What it does | Built with |
| :--- | :--- | :--- |
| **[gingernut](https://github.com/b1scu1td3stroy3r/gingernut)** | Replays one user's requests as another to find broken access control | Python |
| **[bourbon](https://github.com/b1scu1td3stroy3r/bourbon)** | Inspects TLS certificate chains and SANs, and flags lookalike domains | Node.js, no dependencies |
| **[jaffacake](https://github.com/b1scu1td3stroy3r/jaffacake)** | Early prototype of a local-only CTF tracker | Node.js / SQLite |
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
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--0580--8717-A6CE39?style=flat&logo=orcid&logoColor=white)](https://orcid.org/0009-0001-0580-8717)
[![Credly](https://img.shields.io/badge/Credly-Verified_Badges-FF6B00?style=flat&logo=credly&logoColor=white)](https://www.credly.com/users/terry_white)
[![Hack The Box](https://img.shields.io/badge/b1scu1td3stroy3r-9FEF00?style=flat&logo=hackthebox&logoColor=black)](https://app.hackthebox.com/public/users/2571595)
[![CTFtime](https://img.shields.io/badge/CTFtime-b1scu1td3stroy3r-E63946?style=flat&logo=flag&logoColor=white)](https://ctftime.org/user/237405)
[![GitHub](https://img.shields.io/badge/GitHub-b1scu1td3stroy3r-181717?style=flat&logo=github&logoColor=white)](https://github.com/b1scu1td3stroy3r)
[![Codecademy](https://img.shields.io/badge/Codecademy-Verified_Skills-1F425B?style=flat&logo=codecademy&logoColor=white)](https://www.codecademy.com/users/b1scu1td3stroy3r/achievements)
