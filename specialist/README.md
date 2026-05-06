# Realtor Copilot — Specialist Folder

**Drop this folder (`specialist/`) into a Claude Project. Fill in the 5 region files for your local market. Ask Claude any of the three jobs below.**

## What it does

| Job | Ask Claude... | What you get back |
|---|---|---|
| **Write a listing** | "Write a listing for [property]. Audience: [local / English-speaking / international investor]." | A finished listing tuned to that buyer pool. Multiple languages on request. |
| **Match a buyer to listings** | "Here's a buyer profile and N listings. Rank fit." | Ranked fit with reasoning, friction points called out, and which one to show first. |
| **Price a property** | "What should this list at? Specs: [...]" | A defensible price band (low / mid / high) with comp set and reasoning. |

## What it won't do

- Give binding legal or tax advice. It surfaces what to ask your lawyer or accountant.
- Quote a single list price. Always a band with comp logic.
- Try to do anything outside the three jobs above. It will politely redirect.

## Setup (about 20 minutes, one time)

1. Open the `reference/region/` folder. You'll see five files with `[PLACEHOLDER]` markers.
2. Fill them in for your market: market overview, regulations, neighborhoods, contracts, glossary. Each file has structured prompts. If your market resembles one of the examples in `../case-studies/`, copy that pack as a starting point and edit.
3. Drop this entire `specialist/` folder into your Claude Project's knowledge.
4. Start a chat in that Project. The specialist is live.

## First-run prompts (copy-paste)

Once `reference/region/` is populated, try one of these:

```
Write a listing for a 3-bedroom apartment in [neighborhood],
[size], [condition]. Audience: international investor.
```

```
I have a buyer: [profile in 1-2 lines]. Here are 3 listings:
[paste listings]. Rank fit.
```

```
What should this list at? [property specs]. I want a band with reasoning.
```

## File map

```
specialist/
├── identity.md          ← who Claude becomes
├── rules.md             ← how Claude responds; routing logic per job
├── examples.md          ← three example interactions
├── reference/
│   ├── region/          ← YOUR LOCAL MARKET (you fill these in)
│   ├── frameworks/      ← universal logic (pricing, buyer-fit, intl-buyers)
│   ├── checklists/      ← structured intake questions
│   └── templates/       ← output scaffolds
└── README.md            ← this file
```

## Switching markets later

Edit the 5 files in `reference/region/`. That's the only place market-specific data lives — everything else stays the same.
