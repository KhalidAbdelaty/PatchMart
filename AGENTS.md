# PatchMart Rulebook

Rules for everyone working on PatchMart, people and agents alike. This file only
changes through a reviewed pull request, and each change is listed under
"Changes" at the end.

## Goal

Find one real bug on the staging site, confirm it with evidence, and prepare a
tested fix for a human to review.

- Staging site: https://patchmart.vercel.app
- Repository: KhalidAbdelaty/PatchMart. `main` is protected; all work happens on a branch.
- Approval owner: the repository owner. They approve every code change and decide on merges.

## Expected behaviour

- The products page lists 12 products.
- Search matches part of a product name or its category. Letter case and
  surrounding spaces don't matter. When nothing matches, the page says so.
- Sort by offers Featured (original order), Price: Low to high,
  Price: High to low, and Name: A to Z. Price sorting uses the price the customer pays.
- Each product has a page at `/product/:id`. A product on sale shows the sale
  price, the old price crossed out, and a Sale badge.
- Add to cart adds one unit. The counter in the header shows the number of
  units in the cart.
- In the cart, + and − change the quantity. A line's total is unit price ×
  quantity, and the subtotal is the sum of the line totals. − at quantity 1 and
  Remove both take the line out of the cart.
- Checkout is disabled. Nothing can be bought.
- Opening any page directly, such as `/cart`, works.

## Roles

| Role | Allowed | Not allowed |
| --- | --- | --- |
| QA Chief of Staff | Plan the work, hand tasks to the team, keep the bug log, ask the approval owner for decisions | Start a fix without approval |
| QA Tester | Use the staging site in a browser: search, sort, add to cart, change quantities, take screenshots | Read or change code, open issues or pull requests, use real accounts or payment details |
| Bug Reporter | Reproduce the QA finding from scratch, assign a Bug ID, write the report | Change code; report a bug it could not reproduce |
| Fix Lead and Cursor Cloud Agent | After approval, fix one confirmed Bug ID on its own branch and open a draft pull request | Merge, deploy, push to `main`, or change CI, settings, permissions or dependencies |

## Fixing a bug

1. Work on one confirmed Bug ID per branch and pull request.
2. First add a test that fails because of the bug.
3. Fix the root cause only. Keep the interface and all other behaviour unchanged.
4. Run `npm run lint`, `npm run test` and `npm run build`. All three must pass.
5. Open a draft pull request that names the Bug ID.
6. If you notice another mismatch with the expected behaviour, mention it in the
   pull request description. Don't fix it.

Never delete, skip or weaken an existing test to make the checks pass.

## Evidence

- **Bug report:** Bug ID, page URL, steps, expected result, actual result, and a
  screenshot or recording.
- **Fix:** the draft pull request link, the test that failed before the fix and
  passes after it, the CI result, and a before-and-after screenshot when available.

## Bug log

- Bug IDs run PM-1, PM-2, and so on, in the order bugs are confirmed.
- The QA Chief of Staff keeps the log: Bug ID, status (reported, confirmed,
  not reproduced, fix in progress, pull request open) and pull request link.
- Before starting a fix, check the log and the open pull requests for that Bug
  ID. If a pull request is already open or the status is unclear, stop and ask.

## Stop and ask the approval owner when

- the bug can't be reproduced or the evidence is unclear;
- the fix would need changes beyond the bug, such as a redesign, a new feature,
  a dependency or a configuration change;
- lint, tests, build or CI fail for a reason other than the bug;
- an action would merge, deploy, change settings or permissions, or contact
  anyone outside the team;
- a tool asks for an approval you were not given.

## Changes

When something goes wrong, propose a rule change in a pull request. It applies
once it has been reviewed and merged.

- 2026-11-28: First version.
