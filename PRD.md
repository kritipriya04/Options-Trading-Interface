# PRD: Progressive-Disclosure Option Chain

**Author:** [Your Name] | **Status:** Concept / Case Study | **Date:** Aug 2026

## 1. Problem

Nubra's option chain surfaces professional-grade data — tick-level OI, IV, Greeks, multi-strike views — which is a strength for experienced options traders but a wall of unfamiliar numbers for someone placing their first F&O trade. When a new user can't parse what they're looking at, they either:
- Abandon the trade screen entirely, or
- Trade without understanding the risk (bad for them and bad for platform trust)

## 2. Goal

Let a first-time F&O trader read and act on the option chain confidently within their first session, without removing the depth power users rely on.

## 3. Target user

"Rohan" — 24, has used Nubra for equity delivery for 2 months, wants to try his first options trade after seeing a YouTube video, has never seen a live option chain before.

## 4. Proposed solution

Add a **Simple / Advanced toggle** at the top of the option chain screen.

- **Simple (default) view** — Strike price, Last Traded Price, and a plain-language "Sentiment" tag (Bullish / Bearish / Neutral, derived from OI + price action) — 3 columns only.
- **Advanced view** — current full chain: OI, change in OI, IV, volume, Greeks, bid/ask spread — unchanged for existing power users.
- A one-time tooltip on first visit: *"New to options? Start with Simple view."*
- Tapping any strike in Simple view opens a plain-language card: "This means you're betting the price goes above ₹X by [expiry]. Max loss: your premium. Max gain: unlimited."

## 5. Out of scope

- Changing the Advanced view's data or layout — power users should see zero disruption.
- Options strategy recommendations or robo-advice (regulatory complexity, separate project).

## 6. Success metrics

- % of first-time F&O users who place a trade within their first session (target: increase from baseline)
- % of new users who switch from Simple → Advanced within 30 days (signals graduation, a healthy sign)
- Drop-off rate on the option chain screen for users < 30 days old

## 7. Risks / open questions

- Does "Sentiment" tag oversimplify to the point of being misleading? Needs compliance review before real build.
- Where does this toggle live — per-session default or a permanent account setting?

## 8. Competitor benchmark

See [`competitor-analysis.md`](./competitor-analysis.md).

## 9. Mockup

See [`wireframe.html`](./wireframe.html) — open in browser, click "Simple / Advanced" to toggle.
