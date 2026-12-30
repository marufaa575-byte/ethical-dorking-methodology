# Ethical OSINT & Google Dorking Methodology | নৈতিক OSINT ও গুগল ডর্কিং পদ্ধতি

Educational guide covering **authorization & scope**, **passive research methodology**, **Google dorking ethics**, and **responsible disclosure** (*Tech Bangladesh 2.0 - Class 112*).

> See [CHECKLIST.md](./CHECKLIST.md) for the pre-research ethical & methodological checklist.

---

## 1. Authorization & Scope | অনুমতি ও কাজের সীমা

### English
- Always define clear **rules of engagement (RoE)** and **written authorization** before researching any private organization or system.
- Clearly list in-scope domains/assets and out-of-scope systems (third-party vendors, production databases, user accounts).
- Stick strictly to publicly available, indexed information unless explicit permission is granted.

### বাংলা
- যেকোনো প্রতিষ্ঠান বা সিস্টেম নিয়ে গবেষণার আগে অবশ্যই **লিখিত অনুমতি (Authorization)** এবং **কাজের সীমা (Scope)** নির্ধারণ করুন।
- কোন ডোমেইন বা রিসোর্সগুলো গবেষণার আওতায় (in-scope) এবং কোনগুলো বাইরে (out-of-scope) তা স্পষ্টভাবে নথিভুক্ত করুন।
- স্পষ্ট অনুমতি না থাকলে শুধুমাত্র জনসাধারণের জন্য উন্মুক্ত (publicly available) তথ্যের মধ্যেই সীমাবদ্ধ থাকুন।

---

## 2. Legal & Ethical Boundaries (Passive vs. Active) | আইনগত ও নৈতিক সীমানা

| Aspect / দিক | Passive Research (প্যাসিভ গবেষণা) | Active Research (অ্যাক্টিভ গবেষণা) |
| :--- | :--- | :--- |
| **Interaction** | No direct interaction with target servers | Sends direct requests/scans to target systems |
| **Examples** | Reading public docs, search engines, WHOIS, DNS records | Port scanning, directory brute-forcing, vulnerability probing |
| **Permission** | Generally safe on public info (still respect privacy/ToS) | **Requires explicit written permission** |
| **Risk** | Minimal / zero disruption | High risk of disruption, lockouts, or legal violations |

---

## 3. Safe Passive Research Methodology | নিরাপদ প্যাসিভ গবেষণা পদ্ধতি

1. **Define Objective:** Clarify what question you are answering (e.g., verifying public documentation or learning search operators).
2. **Collect from Public Sources:** Use standard search engines, official documentation, public GitHub repos, and public registries.
3. **Verify & Cross-check:** Confirm information across multiple authoritative sources.
4. **Minimize Data Exposure:** Never download, copy, or redistribute leaked credentials or personal data.
5. **Document Findings:** Record date, source URL, exact query, and purpose in your research log.

---

## 4. Google Dorking Ethics | গুগল ডর্কিং-এর নৈতিকতা

Search operators help refine public queries for learning and security hygiene audits of **your own** assets.

| Category | Operator / Example | Ethical Use (Safe) | What to Avoid (Unethical/Illegal) |
| :--- | :--- | :--- | :--- |
| **Domain filter** | `site:example.com` | Finding public pages on your own domain or official docs | Scraping unauthorized private portals |
| **Title search** | `intitle:"documentation"` | Locating guides, manuals, or release notes | Hunting exposed admin login panels |
| **File type** | `filetype:pdf "cybersecurity"` | Finding public whitepapers and educational PDFs | Searching for leaked invoices, backups, or databases |
| **URL filter** | `inurl:security` | Finding official `security.txt` or disclosure policies | Searching for misconfigured configs or credentials |
| **Exact phrase** | `"responsible disclosure policy"` | Learning how organizations handle reports | Searching for exposed passwords, API keys, or PII |

---

## 5. Documentation & Research Log Template | ডকুমেন্টেশন ও রিসার্চ লগ টেমপ্লেট

```markdown
### Research Log Entry
- **Date (UTC):** YYYY-MM-DD
- **Researcher:** Name / Handle
- **Authorization / Scope:** Public docs only / Written permission ref #
- **Objective:** What are you trying to verify?
- **Query / Source Used:** e.g., site:example.com "security policy"
- **Observations (Non-sensitive):** High-level summary without copying PII/secrets
- **Next Step / Escalation:** None / Report via official security contact
```

---

## 6. Responsible Disclosure Steps | রেসপন্সিবল ডিসক্লোজার ধাপসমূহ

1. **Stop immediately** upon encountering exposed sensitive data or misconfigurations. Do not explore further or download files.
2. **Check official reporting channels** (`security.txt`, bug bounty program, or official `security@` contact).
3. **Write a concise, factual report** with: what was observed, where (URL), date/time, and minimal non-sensitive proof.
4. **Do NOT demand payment or threaten public exposure.**
5. **Keep details private** until the organization confirms the issue is resolved.

---

## 7. Educational Disclaimer | শিক্ষামূলক দায়মুক্তি ঘোষণা

**English:** This repository is created strictly for **educational purposes** as part of *Tech Bangladesh 2.0 (Class 112)*. It promotes lawful, ethical OSINT practices and does not encourage unauthorized access, data scraping, or exploitation.

**বাংলা:** এই রিপোজিটরিটি শুধুমাত্র **শিক্ষামূলক উদ্দেশ্যে** (*Tech Bangladesh 2.0 - Class 112*) তৈরি করা হয়েছে। এটি আইনসম্মত ও নৈতিক OSINT চর্চাকে উৎসাহিত করে এবং কোনো ধরনের অননুমোদিত প্রবেশাধিকার বা ক্ষতিকর কার্যক্রম সমর্থন করে না। 112)
