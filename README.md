# RevenueGuard 360 | Order-to-Cash Exception Intelligence

**Portfolio project by Sanjiban Das.** An interactive operations and commercial-finance dashboard for a synthetic Indian footwear distributor network. Trace open exceptions from SFA orders to dispatch, ERP invoices, credit notes, and cash application.

## Run locally

Open `index.html` in a current desktop or mobile browser. The dashboard uses HTML, CSS, and JavaScript in one file. It requires no framework, build step, API, or internet connection.

Select **Investigate an exception** for the walkthrough. The demo orders 1,000 pairs, dispatches 920, and invoices all 1,000. At ₹450 per pair, the 80-pair difference produces a proposed ₹36,000 credit before tax. The case shows the three source references and the team's review action.

## Publish on GitHub Pages

1. Create a public repository, for example `RevenueGuard-360`.
2. Extract the ZIP and add the extracted files at the repository root on `main`. Keep `index.html` at the root.
3. In **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/(root)**. Save.
4. Open the URL shown on the Pages settings screen once the deployment completes. Share that URL or use it for the **Open dashboard** button on your portfolio.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Add to the portfolio website

For a native portfolio route, copy `index.html` into the site's static assets at `demos/revenueguard/index.html`, under the directory the host serves publicly (for example, `public` in a Vite site). Add a project card pointing to `/demos/revenueguard/index.html` and redeploy the portfolio. The single HTML file contains all dashboard assets.

Alternatively, point the project card to the published GitHub Pages URL. Suggested card copy:

> Reconcile footwear orders from dispatch to invoice, credit note and payment. Drill into billing exceptions, quantify the rupee impact, and review the evidence and next action.

## Dashboard views

| View | Scope |
|---|---|
| Executive Overview | All exception types, exposure totals, top exception types |
| Order-to-Invoice | Short dispatch overbilling, missing invoices and duplicate invoices |
| Pricing & Schemes | Unit price mismatches and omitted discounts |
| Returns & Credits | Accepted returns awaiting credit and duplicate credit notes |
| Exception Workbench | All cases ranked by impact, with drill-through, owner and next action |

All views support Indian financial year, FYTD or full-year scope, state, distributor, warehouse, SKU and exception type. FYTD covers April through November. FY 2026–27 is partial through 30 November 2026, even in the full-year selection. The two earlier demo years have April–March data. The CSV includes all filtered cases in the active view, independent of pagination.

## Intelligence and next actions

The panel recalculates for each view and filter selection. It identifies the highest-impact exception type, flags cases open for 30 days or more, and highlights repeated cases at a distributor within the leading type. Each card shows an owner, a suggested review timeframe, a next action, and a link to an example order with source evidence. Cards can refer to the same cases, so their amounts should not be added together.

## Data and calculations

- A deterministic generator creates the exception cases and simulated source records in the browser. It models one exception per synthetic order and uses six distributors, five distribution centres and four SKUs. The dataset represents exceptions only and cannot establish a defect rate against all orders.
- **Confirmed billing error** sums the absolute pre-tax correction values in evidenced billing and credit cases. Some corrections favour the customer and others favour the distributor's supplier. The figure measures gross correction exposure.
- **Revenue at risk** uses dispatched quantity times approved unit price for shipped orders awaiting invoice.
- **Cash blocked** is the unpaid balance linked to an open invoice dispute.
- The three exposure categories remain independent. Case age runs from the exception's open date to the selected snapshot.
- Case summaries and next actions come from explicit reconciliation rules. The demo uses no live AI model and takes no action in an ERP.

## Project files

- `index.html` contains the deployable dashboard and complete source.
- `README.md` describes the walkthrough, publishing steps and calculation rules.
- `preview.png` shows the desktop overview and can be reused in the GitHub README or portfolio project card.

<img width="1500" height="1150" alt="preview" src="https://github.com/user-attachments/assets/7a274f42-cb40-462a-9f1c-4b00114ed08f" />

