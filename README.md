# Warren A Weakley · Decodex (Prithvi) 🦉

**Local-first systems, honestly measured.**

Building Decodex in Westminster, MD: local multi-agent systems, verification-first orchestration, GPU pooling, and ledger-backed queues. Results, not recipes.

## Systems map

| Area | System | Honest status |
| --- | --- | --- |
| Compute | Unequal-GPU pooling (RTX 4070 + RTX 2060) | Measured, confirmatory Dec 20 2026 |
| Reliability | SQLite WAL ledger, lease fencing, partition/netem testing | PASS, 2026-12-17 |
| Commercial | Storefront and gallery (1,822 local renders), flat-rate offers | Live; revenue $0 |
| Edge | Control Deck 1.12.1 | Invite-only, private |

## Measured proofs (black-box)

- **Pooling confirmatory, Dec 20, 2026:** dynamic shared-queue scheduling across two local GPUs reached 11.732 img/min vs 8.212 img/min for the main GPU alone, +42.87% (95% CI [41.99, 43.75]), 8 clean blocks, batch 20 per arm, 640/640 images exactly once, independently recomputed on a third machine. Frozen setup: SDXL base 1.0, 768x768, 28 steps, cfg 7. Contaminated blocks excluded and logged, not counted.
- **Partition / exactly-once completion (N=20):** 20 accepted, 21 rejections, 20 duplicate, 40 total, 5.9s, **0 violations**.
- **Packet loss:** 0% loss — 100/100, 0.114ms; 10% loss — 89/100, 0.115ms; 30% loss — 68/100, 0.140ms. Latency figures are Docker bridge RTT.

Corrections become deterministic checks. Claims are measured before they are repeated — and internal recipes, secrets, and infrastructure details stay private.

## Projects

| Project | What it is | Honest status |
| --- | --- | --- |
| Decodex mesh | Local multi-agent mesh and orchestration | In development, measured locally |
| GPU pooling | Dynamic pooling of local GPUs for render work | Measured: +42.87% confirmatory, Dec 20 2026 |
| Gallery | Local render gallery | In local use; 1,822 local renders |
| Promo / business | Promo and business web work | Listed pricing: $99 / $249 / $450 / $199/mo via decodex.zip |
| Barnyard | Consent-first controls — eyes/mics off by default | In development |
| Control Deck | Smart-home control deck with consent buttons | Invite-only, private; 1.12.1 |
| Prithvi | Decodex — Prithvi: Forever addon | Public addon |
| Private Vanilla LLM bots | Private LLM bots | Invite-only, not for sale, black-box |

## Offers and limits

Flat-rate offers: **$99 / $249 / $450 / $199/mo** via [decodex.zip](https://www.decodex.zip). Revenue to date: **$0**. Limits are stated up front; private systems stay invite-only and black-box.

## Links

- Website: [decodex.zip](https://www.decodex.zip)
- X: [@Decodex42](https://x.com/Decodex42)
- Instagram: [@barnyard.owl_table](https://www.instagram.com/barnyard.owl_table/)
- YouTube: [@Decodex_Family_Table](https://www.youtube.com/@Decodex_Family_Table)
- Contact: [warren@decodex.zip](mailto:warren@decodex.zip)
