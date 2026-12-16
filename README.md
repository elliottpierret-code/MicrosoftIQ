<div align="center">

# My Microsoft IQ

**See your own Microsoft IQ as a 3D sphere and build it yourself in Copilot Chat or Cowork.**

One Copilot Cowork skill reads three months of your Microsoft 365 signals (mail, meetings, Teams chats, files, skills and memories). It turns them into a standalone, interactive HTML app: your customers, people, programmes and topics, drawn as a living sphere.

[**▶ Open the anonymized demo**](demo/index.html) · [**⬇ Download the skill**](dist/my-microsoft-iq-skill.zip) · [Install it](#install-it-in-copilot-cowork) · [How it works](docs/how-it-works.md) · [Privacy](docs/privacy-and-anonymization.md)

</div>

---

## Contents

- [What is Microsoft IQ?](#what-is-microsoft-iq)
- [What this project is](#what-this-project-is)
- [Overview of the app](#overview-of-the-app)
- [Install it in Copilot Cowork](#install-it-in-copilot-cowork)
- [Build your own sphere](#build-your-own-sphere)
- [Repository layout](#repository-layout)
- [Privacy and data](#privacy-and-data)
- [FAQ](#faq)
- [Disclaimer](#disclaimer)

---

## What is Microsoft IQ?

Every company has access to the same frontier models. What makes an AI answer useful is the **context around the model**: how your people work, your customers, your decisions, your data and your rules.

**Microsoft IQ** is Microsoft's enterprise context platform, announced at Microsoft Ignite in November 2026. It is built from four complementary layers:

| Layer | What it brings to Copilot and agents |
|---|---|
| **Work IQ** | How people work: emails, meetings, chats, documents, collaboration, past decisions, and memory that carries across sessions. It also covers CRM and ERP data through Business Applications. |
| **Fabric IQ** | The state of the business: governed data, Power BI semantic models, business entities, relationships and rules. |
| **Foundry IQ** | Curated institutional knowledge: policies, authoritative documents and knowledge bases. |
| **Web IQ** | Timely context from the web: news, images and videos. |

Microsoft IQ also includes more than 350 third-party connectors. It always honours the permissions and controls that are already in place.

You already use Work IQ every day: it grounds Microsoft Copilot, Copilot Cowork, Autopilot and the agents you build in Copilot Studio.

**My Microsoft IQ makes that invisible layer visible**, using *your own* signals.

Sources:
- [Introducing the new Microsoft IQ (Azure Blog)](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- [What's new in Work IQ at Ignite 2026 (Microsoft 365 Blog)](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)
- [Bringing trusted Fabric IQ context to wherever people and agents work (Fabric blog)](https://community.fabric.microsoft.com/blog/fbc_fabricupdatesblogs/bringing-trusted-fabric-iq-context-to-wherever-people-and-agents-work/5423049)

---

## What this project is

| | |
|---|---|
| **A Copilot Cowork skill** (`skill/my-microsoft-iq`) | Collects your signals read-only, drafts and curates the story, fetches profile photos, and builds the app. |
| **An app engine** (`skill/my-microsoft-iq/assets/engine.html`) | The fixed design: the 3D sphere, 11 chapters, the Explore prompt bar and the Anonymized switch. The skill only fills its data slots. |
| **A shareable demo** (`demo/index.html`) | A 100% anonymized sphere: fictitious customers and people, no photos, no switch. Use it to show the idea before anyone runs the skill. |

The output is **one self-contained HTML file**, about 1 to 2 MB. It works offline, has no server and makes no external calls.

---

## Overview of the app

A cover (**Copilot → IQ → Agent 365**) opens a story in 11 chapters around the sphere. Press `Space`, click or press `→` to dive in.

| # | Chapter | What you see |
|---|---|---|
| 1 | **Same models** | Claude, Copilot and Gemini: everyone has the same brains. |
| 2 | **My Microsoft IQ** | Your signals in one view: Outlook, Teams and OneDrive tiles, a week-by-week chart, then the key findings. |
| 3 | **Beyond Microsoft 365** | Connected systems with their logos, such as Salesforce, ServiceNow, Jira, Workday, SAP or HubSpot. |
| 4 | **Context** | The full sphere: customers, people, programmes and topics, linked by real signals. |
| 5 | **One item** | One customer or programme in depth: who, what, when, and why it matters. |
| 6 | **Memory** | What you told Copilot and what it remembers. |
| 7 | **Skills library** | Your Cowork skills, one line each. |
| 8 | **Copilot and agents** | Four rings: Microsoft Copilot, Autopilot, Copilot Cowork and Copilot Studio. |
| 9 | **Why it matters** | From context to grounded answers. |
| 10 | **Connector or Microsoft IQ** | The difference between plugging in a source and having a context layer. |
| 11 | **Explore** | The sphere in full screen, with a Copilot prompt bar. |

**Explore.**
- The prompt bar offers three suggested prompts, taken from your own questions and top entities.
- Press the send arrow to run a prompt. The sphere moves left and lights up the signals that were used.
- A compact card on the right shows the answer, **what was used**, **why**, and **the value** it brings.
- Click a signal in the card to open its details.

All answers are computed locally from the data inside the app. No live Copilot call is made.

**Views and shortcuts:**

| Key | Action |
|---|---|
| `→` `Space` | Next chapter |
| `W` | Week, month or 3 months |
| `/` | Find a customer, person or topic |
| `L` | Legend |
| `I` | Hide the panel to give the sphere the whole screen |
| `F` | Full screen |
| `A` | Anonymized switch (personal app only) |
| `S` | Customer-safe mode |
| `?` | Help |

**Create your own Sphere.** The button at the bottom of the left rail downloads this skill. Anyone who sees your app can build their own.

---

## Install it in Copilot Cowork

### Requirements

- A Microsoft 365 account with **Microsoft 365 Copilot** and access to **Copilot Cowork**.
- The skill reads *your own* mail, calendar, Teams chats, files, contacts and profile photos through Microsoft Graph, with your permissions. Nothing is sent, posted or deleted.

### Option A: let Cowork install it (easiest)

1. Download [`dist/my-microsoft-iq-skill.zip`](dist/my-microsoft-iq-skill.zip), or click **Create your own Sphere** in any My Microsoft IQ app.
2. Open **Copilot Cowork**, attach the zip and ask:
   > *Install this skill in my Cowork skills.*
3. Approve the save. The skill lands in your OneDrive under `Documents/Cowork/Skills/my-microsoft-iq/`.

### Option B: install it by hand

1. Unzip `my-microsoft-iq-skill.zip`.
2. In **OneDrive**, open `Documents/Cowork/Skills/`, creating it if needed.
3. Upload the whole `my-microsoft-iq` folder. You should end up with:
   ```
   Documents/Cowork/Skills/my-microsoft-iq/SKILL.md
   Documents/Cowork/Skills/my-microsoft-iq/assets/engine.html
   Documents/Cowork/Skills/my-microsoft-iq/scripts/...
   Documents/Cowork/Skills/my-microsoft-iq/references/...
   ```
4. Start a **new** Cowork conversation. `my-microsoft-iq` now appears in your skills list.

> The folder name must stay exactly `my-microsoft-iq`, with `SKILL.md` at its root.

---

## Build your own sphere

In a new Cowork conversation, ask one of these:

> *Make my Microsoft IQ*
> *Build the Microsoft IQ app with my data*
> *Regenerate my Microsoft IQ with this week*

The skill then runs eight steps:

1. **Set up** its scripts.
2. **Collect** 13 weeks plus the current week of your signals, read-only and resumable. On a busy mailbox this can take up to about 30 minutes.
3. **Digest** them and write a first draft of the story.
4. **Curate**: Copilot picks your customers, your closest colleagues (8 to 14), your programmes, four recent questions and the relations between them.
5. **Fetch** Microsoft 365 profile photos for you and your in-company colleagues.
6. **Build** the app. Every number is computed, never typed.
7. **Test** it with a headless browser when one is available: anonymization, photos, Explore and the download button.
8. **Deliver** `microsoft-iq-<first>-<last>.html` and a zip to your OneDrive `Documents/Cowork` folder. The curation is saved so the next run starts from it.

**Your app vs. the demo:**

| | Your app (built by the skill) | Shared demo (`demo/`) |
|---|---|---|
| Data | Your real Work IQ | Fictitious |
| Photos | You and your colleagues | None |
| Anonymized switch, top right | ✅ swap every real name live for a demo | Not needed, always anonymized |
| Create your own Sphere | ✅ | ✅ |

Re-run the skill any time to refresh the data. The design stays the same.

---

## Repository layout

```
my-microsoft-iq/
├─ README.md
├─ CHANGELOG.md
├─ LICENSE
├─ demo/
│  └─ index.html            ← 100% anonymized demo (works with GitHub Pages)
├─ dist/
│  └─ my-microsoft-iq-skill.zip   ← the skill, ready to install
├─ docs/
│  ├─ how-it-works.md
│  └─ privacy-and-anonymization.md
└─ skill/
   └─ my-microsoft-iq/
      ├─ SKILL.md           ← instructions Cowork follows
      ├─ assets/engine.html ← the app, with __MIQ_*__ data slots
      ├─ scripts/           ← collect, photos, digest, draft, build, test
      └─ references/        ← data contract, anonymization, troubleshooting
```

**Host the demo with GitHub Pages:** go to *Settings → Pages → Deploy from a branch → `main` / root*. The demo is then served at `https://<owner>.github.io/<repo>/demo/`.

**Rebuild the zip after you edit the skill:**
```bash
cd skill && zip -r ../dist/my-microsoft-iq-skill.zip my-microsoft-iq -x "*/__pycache__/*"
```

---

## Privacy and data

- **Read-only.** The skill never sends, posts, accepts, moves or deletes anything.
- **Your data only.** It reads the signed-in user's signals, trimmed by their own permissions.
- **Private life stays out.** A built-in filter drops health, family, pay, HR, job search, identity papers and personal appointments. Private and confidential meetings are never read.
- **No evaluation of people.** The app shows how much you work with someone, never a score or ranking.
- **Local file.** The app is a static HTML file with no external calls. You decide where it goes.
- **Anonymized mode** replaces customers, people, record numbers and amounts with fictitious names and values. Check it before every demo.

**Never commit a personal app** (`microsoft-iq-<you>.html`), its `entities.json` or `story.json`, or any photo to a public repository. The `.gitignore` blocks the usual names.

Details: [docs/privacy-and-anonymization.md](docs/privacy-and-anonymization.md)

---

## FAQ

**Does it call Copilot live from the app?**
No. Explore answers are built from the data inside the file, so the app works offline and in front of customers.

**Can I build someone else's sphere?**
No. The skill reads only the signed-in user's data. Send them the skill instead.

**Can I change the design?**
Yes: edit `skill/my-microsoft-iq/assets/engine.html` and keep its `__MIQ_*__` slots. Every app built afterwards uses the new design.

**Something failed during the build.**
See [`skill/my-microsoft-iq/references/troubleshooting.md`](skill/my-microsoft-iq/references/troubleshooting.md). Collection is resumable: just ask Cowork to continue.

---

## Disclaimer

This is a community demo project, **not an official Microsoft product**, and it comes with no support or warranty. Product names and logos (Microsoft, Copilot, Salesforce, ServiceNow, Jira, Claude, Gemini and others) belong to their respective owners and are used only to identify the products. The data in the demo is fictitious.
