# Clearterm: a credit decision desk for B2B sellers

A clickable concept of the workspace a credit analyst uses to decide how much credit a business buyer gets, and to show why.

**Live demo:** https://pragyapanda.github.io/credit-decision-prototype/

## Start here

Picture a supplier that lets business customers pay 30, 60 or 90 days after delivery. How much should a new customer be allowed to owe at once? That ceiling is the credit limit. Too low loses the sale, too high risks never getting paid. Many tools answer with one black box score that nobody can explain to sales or an auditor.

Clearterm tests whether a short chain of plain policy rules can suggest a limit an analyst can read, adjust and defend. Big limits need a second approver (a senior person who also signs off), and every step goes in an audit trail, a record of who decided what and why.

### What to look for in 2 minutes

1. Search `bright` under New application and see two data providers' records merged or flagged.
2. Open Brightwater Logistics, request €300,000 on 60 day terms and read the rule by rule explanation of the suggested limit.
3. Send it for approval, switch "Acting as" to Tomas Ekberg to give the second approval, then open Portfolio.

![Limit suggestion for Brightwater Logistics, with six policy rules listed in order and the euro amount after each one](docs/screenshots/limit-suggestion-rules.png)

## At a glance

| | |
|---|---|
| Role | Concept prototype based on a product I led. Rebuilt from scratch with invented data; the original product is private. |
| Status | Clickable prototype. Single HTML file, no backend, state resets on reload. |
| Tools | Built with Claude Code. Plain HTML, CSS and JavaScript, no build step. Screenshots taken with Playwright. |
| Case study | [Credit risk platform](https://pragya-panda.pages.dev/work/credit-risk-platform/) |

<table>
<tr>
<td width="50%"><img src="docs/screenshots/search-merged-providers.png" alt="Search results for 'bright': Brightwater Logistics merged from two providers on its registration number, and Brightwater Marine Services flagged as a possible duplicate"></td>
<td width="50%"><img src="docs/screenshots/second-approval.png" alt="Case page acting as the Head of credit, showing the stage tracker at Second approval, the proposed €300,000 limit with approve, send back and decline buttons, and the audit trail"></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/portfolio-exposure.png" alt="Portfolio view with totals for limits, exposure, over limit buyers, open cases and overdue approvals, a bar chart of exposure against limit per buyer, cases by stage and a list of overdue approvals"></td>
<td width="50%"><img src="docs/screenshots/mobile-suggestion.png" alt="Phone sized view of the suggested limit for Brightwater Logistics: €300,000, with each rule stacked in a single column" width="260"></td>
</tr>
</table>

## Problem

The user is a credit analyst at a company that sells to other businesses on credit terms (pay in 30, 60 or 90 days). Every new buyer and every limit increase lands on their desk.

The pain is time and inconsistency. Analysts copy data by hand from several providers that disagree on names and numbers. Two analysts looking at the same buyer can reach different limits, and nobody can say afterwards which policy rule drove the number. Sales waits days for an answer, and when a big limit needs a second signature it often sits in someone's inbox with no one noticing.

## Users and non users

The prototype is built for the credit analyst (makes the call on most cases), the head of credit (second approver on large or unusual limits, owns the policy), and the sales rep who asks for the limit and only needs a clear yes, no or "how much".

It's not built for the buyer. Buyers never see this tool, and a self service application portal would be a different product. It's also not built for collections teams chasing overdue invoices, or for finance leaders who want provisioning and bad debt reporting. They'd read the portfolio view but it isn't designed for them.

## Key decisions and tradeoffs

<!-- DRAFT: replace with your own words -->

### Explainable rules instead of a black box score

The suggestion is a short chain of policy rules, each showing the amount before and after it. I rejected a single model score with a recommended limit. It may predict a little better, but analysts can't defend it to sales, the head of credit can't change policy without a data scientist, and an auditor can't reconstruct the decision. The cost is that rules are blunt and need someone to own them.

### Merge provider records, but only flag lookalikes

Records that share a registration number are merged automatically, and the UI says which provider each field came from. Records that only look similar (same name stem, same address) are flagged and never merged. I rejected fuzzy auto merging because attaching a limit to the wrong legal entity is worse than a few seconds of analyst checking.

### Second approval triggered by policy, not by habit

A second approver is needed above €250,000 or when the analyst overrides the suggestion by more than 20%. Everything else the analyst approves alone. I rejected "everything gets two signatures" because it doubles the queue and teaches approvers to click through. The submitter can't give their own second approval.

### Suggest, don't decide

The rules produce a suggestion. The analyst always sets the final number, and overrides need a written reason that goes into the audit trail. Full automation was rejected for a first release: trust has to be earned with a visible track record before anyone lets the system approve on its own.

### Configuration per workspace

Thresholds and rule factors sit in one policy object so each selling company can tune them. A rule editor UI is out of scope here, but the data shape assumes one will exist.

## What's faked

Everything you see is simulated. "Provider Alpha" and "Provider Beta" are two hardcoded lists in the page, not API calls. All companies, people, registration numbers, scores and balances are invented. There's no login: the "Acting as" switcher stands in for roles and permissions. There's no persistence, so a reload resets everything. The rule factors are plausible placeholders, not a real credit policy. Dates on seeded cases are relative to when you open the page so the overdue list always has something in it.

## Out of scope, on purpose

A rule editor for the head of credit. Ongoing monitoring of existing buyers (alerts when a score drops). Integration with an ERP for live exposure. Multiple currencies. Buyer facing application forms. Notifications by email or chat. Each of these matters in a real product, but none of them changes whether the core decision loop makes sense, which is what this prototype is for.

## Success metrics

The north star is median time from application to decision, for cases that end in a decision. It captures what sales feels and what analysts spend.

Supporting metrics:

1. Share of cases decided within analyst authority without a second approval (shows whether the thresholds are set right).
2. Override rate on suggestions, and how many overrides the second approver reverses (shows whether the rules are trusted and sensible).
3. Approvals past the two day target, per week.

Counter metric: share of approved buyers more than 30 days past due within six months. Faster decisions that create bad debt are not a win.

<!-- DRAFT: replace with your own words -->
The [case study](https://pragya-panda.pages.dev/work/credit-risk-platform/) covers results from the original product, which went live seven months after discovery started; every number in this prototype is simulated.

## What I'd test next

Whether analysts read the rule breakdown or only the number (watch five analysts work real cases). Whether a lower second approval threshold slows decisions more than it reduces losses. Whether sales wants to see the rule breakdown or only the outcome.

## What I learned

<!-- DRAFT: replace with your own words -->
Discovery and a design sprint with the credit team traced the lost time to data collection, policy checks and approval routing, not to the credit judgement itself. That's why this prototype spends its effort on merging provider records, explaining each rule and routing second approvals. On the original, starting with a manual approval flow and automating step by step, with a full audit trail, meant nobody had to trust automation before it had a record. Splitting the work into two phases is how we fit a live product into seven months: core admin, applications and rules first, then analytics, signals and AI support.

## Run locally

Open `index.html` in a browser. No install, no server.
