# Rebuilt Futures — Deal Analyzer

A Claude Cowork plugin for creative-finance real estate acquisitions. Drop in an address, get back a complete deal package: PropStream pull, ARV from live comps, rent comps, five exit strategies, two capital stack models (Bryce/Morby and Monique), risk ranking, deal grade, and a sequenced action plan — all written to a Google Doc.

Built for the Rebuilt Futures thesis: think like Pace Morby (subject-to, creative structure), Jamil Damji (wholesale, deal grading, speed to cash), and Jerry Norton (novation, wholetail, seller-equity max), with a Munger inversion lens on what kills the deal.

## What it does

The plugin ships one skill — `deal-analyzer` — that runs an 11-step workflow:

1. Pulls property data from PropStream (via Chrome, using your saved login)
2. Pulls 5 sale comps and computes conservative / average / aggressive ARV
3. Pulls 5 rental comps, runs DSCR check
4. Computes deal math (MAO, equity, retail spread)
5. Analyzes all five exits: Wholesale/Wholetail, Novation, Subject-To, Wrap/Lease-Option, BRRRR
6. Models the Bryce/Morby capital stack (two-leg close, preferred-equity carry)
7. Models the Monique capital stack (single close, second-lien carry)
8. Ranks eight categories of risk
9. Assigns a deal grade — Great / Good / Pass
10. Writes a sequenced action plan assuming you're raising 100% of the capital
11. Outputs everything to a Google Doc

Auto-detects property type and switches methodology for multifamily, industrial, retail, and other commercial assets.

## Trigger phrases

- "Analyze [address]"
- "Run a deal analysis on [address]"
- "Should I buy [address]?"
- "Comp [address] and tell me how to structure it"

## Install

In Cowork: Settings → Plugins → Add Plugin → GitHub → enter `<your-username>/rebuilt-futures`.
