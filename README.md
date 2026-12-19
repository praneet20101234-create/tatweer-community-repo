# Vortex for Liwa hosts

**Tatweer Edition 2 · Community track ("From visitors to opportunity") · Al Dhafra, UAE**

Liwa Festival brings thousands of visitors to Al Dhafra. The desert camps, lodges and chalets that host them pay their biggest running cost on cooling: empty chalets cooled for days before check-in, tent walls open during service, doors held open by guests. Cooling also links to water: Al Dhafra's power and water systems are closely tied, with paired power and desalination at Shuweihat and a large reverse osmosis plant at Mirfa 2.

Vortex reads a host's TAQA bill from a photo, shows how much went to cooling, what that cost in AED, and an estimate of the desalinated water and brine linked to it, then sends the manager a weekly WhatsApp **Heat Plan** with three simple actions. The next bill becomes a weather-adjusted **Savings Statement**. No hardware, no installer. Hosts welcome more visitors for less money, and the money saved stays in Al Dhafra.

The app opens on **Liwa Dune Lodge**, a sample desert camp with 12 chalets. Its biggest waste: "Empty chalet cooled for 3 days before check-in".

**Live demo:** https://jazzy-puppy-8bd48d.netlify.app (pick Liwa Dune Lodge in the Site menu) · **Video:** https://www.youtube.com/watch?v=nGyN_-2Phjk · **Deck:** [docs/deck.pdf](docs/deck.pdf)

> All buildings, bills and readings in the app are sample data. No real person's bill is stored in this repository. This is the same Vortex codebase the team entered in the Environment track, framed and defaulted for visitor hosts.

## Proof

- Tested with real people on 15 Dec 2026. What they said and what we changed: [docs/proof.md](docs/proof.md).
- Existing alternatives and why they fall short: [docs/alternatives.md](docs/alternatives.md).
- The Al Dhafra problem: [docs/problem.md](docs/problem.md). Factors and their sources: [docs/sources.md](docs/sources.md).

## What it does

The app opens on one home page. Scan and Ask sit in the header; the detail screens are one click away in the footer.

| Screen | What it does | Key |
|---|---|---|
| **Home** | The latest bill, a 3D building with every room labelled by temperature and cooling hours, three actions to tick, and what they save. "Send it to WhatsApp" shows the weekly **Heat Plan** (owner or tenant, English or Arabic). | `1` |
| **Scan a bill** | Upload a bill photo or PDF. A vision model reads kWh, AED and month; the server computes cooling share and estimated water, brine and CO2 from fixed factors. | `2` |
| **Ask** | One chatbot, two voices: money for the owner, comfort for the tenant. Answers Arabic in Arabic. | `3` |
| **Daily load** | 24-hour load curve (cooling vs other), 12 months of bills, and the bill surprise alert. | `4` |
| **Every room** | Rooms ranked by waste, with the cause and the AED a fix is worth. | `5` |
| **Savings statement** | Baseline vs actual, adjusted for cooling degree days (IPMVP Option C). Uses sample readings. | `6` |
| **Emissions report** | Scope 2 report for UAE Federal Decree-Law No. 11 of 2024, plus water and brine. Export to PDF. | `7` |

**Demo Mode:** press `Ctrl+Shift+D` (or `Cmd+Shift+D`), or open `/?demo=1`. Every bill read and chat reply then uses cached answers instantly with no network. The app also falls back to cached answers if the API key is missing or the network drops.

Deep links: `/?tab=scan`, `/?tab=ask`, `/?tab=ledger`, and so on.

## Run it

```bash
npm install
cp .env.example .env.local   # add ANTHROPIC_API_KEY to read real bills
npm run dev                  # http://localhost:3000
```

`npm run build:demo` writes `dist/vortex-demo.html`: the whole app in one offline file with Demo Mode on.

## How it is built

- Next.js 15 (App Router) + TypeScript, Tailwind CSS v4, shadcn-style UI, Lucide icons
- 3D twin: three.js via @react-three/fiber and drei; charts: Recharts
- Bill reading and chat: Anthropic API
  - `POST /api/scan-bill`: image or PDF in, JSON out (`utility`, `billing_month`, `kwh`, `amount_aed`, `cooling_share_pct`, `cooling_kwh`, `water_litres`, `brine_litres`, `co2_kg`, `confidence`)
  - `POST /api/chat`: streamed text, role-aware prompt built from the building's data
- The model only reads numbers from the bill. Footprints come from fixed factors in `src/lib/factors.ts`, with sources in [docs/sources.md](docs/sources.md).

## How Vortex keeps going

Free for homes and small hosts. **Ledger** at AED 500 per site per month for camps, lodges and hotels that must report emissions under Decree-Law 11. **Autopilot** (roadmap): BMS control paid from a share of verified savings. Facility-management partners resell and keep part of our share.

**Future roadmap (not in this MVP):** Autopilot (BMS control, shared savings), Away Mode, Green Points, tenant bill split.

## Data and consent

Bills are collected only with consent. Names and account numbers are masked, and only kWh, AED and billing month are kept. Tester bills and photos are never committed.

## AI tools used

Declared in [docs/ai-tools.md](docs/ai-tools.md).

## Team

Praneet Ganapuram (lead, product) · Daksh Sudharshan (lead engineer) · Arush Gupta (business, partnerships, frontend) · Aarav Jain (user testing, demo, frontend)

## Licence

[MIT](LICENSE)
