# Realtor Copilot

**A free AI assistant for real estate agents. Writes listings, ranks buyer fit, and builds defensible price bands — tuned to your local market in about 20 minutes.**

> **v2 has shipped.** This is v1. v2 adds two more jobs (showing notes from dictation + local-services lookup), a welcome menu, sharpened buyer-fit reasoning, and a fourth case study (Lisbon). Migration is clean — your v1 region files drop into v2 unchanged. **→ [github.com/NFTYoginis/realtor-copilot-v2](https://github.com/NFTYoginis/realtor-copilot-v2)**

---

## What it does

Three jobs that eat your week:

| Job | Ask it... | What you get back |
|---|---|---|
| **Write a listing** | "Write a listing for this 3-bed apartment in [neighborhood], [size], [condition]. Audience: international investor." | A finished listing tuned to that buyer pool. Multiple languages on request. |
| **Match a buyer to listings** | "Here's my buyer's profile. Here are 4 listings I'm considering showing them. Rank them." | Ranked fit with reasoning, friction points called out, and which one to show first. |
| **Price a property** | "What should this list at? Specs: [...]" | A defensible price band (low / mid / high) with comp set and the reasoning behind every adjustment. |

It won't:

- Give binding legal or tax advice. It surfaces what to ask your lawyer or accountant about.
- Quote a single list price. Always a band with comps.
- Try to do anything outside those three jobs.

## Who it's for

Working residential real estate agents — anywhere in the world. You're the expert in the room. This is your second pair of eyes for the work that takes hours and doesn't really need to.

You don't need to know how to code. You don't need to install anything. If you can use Claude in a web browser, you can use this.

## Setup (about 20 minutes, one time)

1. **Download this repo.** Click the green "Code" button at the top of the page → Download ZIP. Unzip it.
2. **Open the `specialist/reference/region/` folder.** You'll see five files with placeholders.
3. **Fill them in for your market.** Market overview, regulations, neighborhoods, contract norms, glossary. Each file has structured prompts. If your market is similar to one of the examples in `case-studies/`, copy that pack as a starting point and edit.
4. **Create a Project in Claude.** Go to claude.ai → Projects → New Project. Upload the entire `specialist/` folder.
5. **Start a chat in that Project. You're live.**

## Try it

Once your region is filled in, start a chat in your Claude Project and try one of these:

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

## Already populated for these markets

The `case-studies/` folder contains three fully populated regions you can use as-is or as a starting template for a similar market:

| Market | Notable traits |
|---|---|
| **Jerusalem, Israel** | Multi-language (Hebrew + English), strong international diaspora flow, complex title types (Tabu vs. Khevra Meshakenet). |
| **Novato / Marin County, CA** | English-monolingual U.S. suburban market — proves the architecture works without any foreign-buyer dependency. |
| **Khao Lak, Thailand** | Coastal resort, foreign-buyer-dominant, leasehold/freehold structure, multi-language (English / German / Russian / Mandarin). |

To use one as-is: copy the contents of `case-studies/[market]/region/` over `specialist/reference/region/`, then upload the `specialist/` folder to your Claude Project.

## Adding your market as a new example

If you populate this for a new market and want to share it back so the next agent in your geography has a head start, see `CONTRIBUTING.md`. New region case studies are the most welcome contribution.

## How this is built

Plain markdown files in folders. No code, no install, no API keys, no monthly cost beyond your existing Claude subscription. Each file has one job; the structure is the documentation.

The architecture is called **Interpretable Context Methodology (ICM)** — folders as architecture. If you're a developer or curious about the mechanics, the routing logic in `specialist/rules.md` and the framework files in `specialist/reference/frameworks/` show how each request gets only the files it needs.

## License

MIT — see `LICENSE`. Free to use, modify, share, and sell what you build with it.
