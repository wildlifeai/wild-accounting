# Using the Finance and Performance Cockpit

A plain-English guide to the dashboard: what it shows, where the numbers come from, and how to
change a budget or a Xero transaction so the dashboard reflects it. It is written for anyone
with access. Tasks only the GM can do are marked **GM**.

## Opening it

**<https://script.google.com/a/macros/wildlife.ai/s/AKfycbxCjtIS-xnIdySCtFF7vibrW0qhhnMcnzFs0GCPK0SXrzFzV5-WZtNnpkyTWfbLdAqs/exec>**

Sign in with your `wildlife.ai` Google account and bookmark it. The link never changes.

You see the projects you have been given access to. To get access, or access to more projects,
ask the GM.

**GM:** access lives in the **Cockpit Settings** sheet in the Budgets Drive folder, on its
`Permissions` tab: one row per person, their email in column A and the projects they may see in
column B, comma separated, or `*` for everything. A project lead sees only their projects'
figures and health findings, plus the warnings that mean every number on screen is stale.

The line under **Refresh now** ("synced 30 Sep 2026, 9:14 am", New Zealand time) says when the
data was last pulled. It refreshes itself roughly every 6 hours; click the button to pull the
latest immediately. A refresh takes about a minute, and a progress bar shows which phase it is
in (`Reading WW_25_TOI (6 of 9)`, `Fetching Xero Invoices, page 2`).

## Four tabs

- **Overview**: the organisation-wide picture, with a runway chart you can regroup and filter
  (below).
- **Project tracking**: one project or several, their funding sources and milestones quarter
  by quarter, as an actual-and-forecast grid or as a timeline. See
  [Tracking and forecasting](#tracking-and-forecasting-quarterly).
- **Health**: sheet, Xero-coding and system problems found on the last refresh. The tab carries
  a badge: red when a number on screen is wrong right now, amber when one may be, nothing when
  clean. Each finding says what is wrong, where, the amount at stake and what to do, with a
  link to the sheet. [Health checks](HEALTH_CHECKS.md) explains every one. Under the findings,
  [Quarter close](#quarter-close) gives the accountant what to post for a finished quarter.
- **Performance**: the strategy's KPIs, for people with full access only. See
  [The Performance tab](#the-performance-tab).

Each tab's controls sit in a ribbon of dropdown boxes, grouped and named underneath. The title
under the ribbon names what was chosen, so a screenshot says what it is, and the **?** at its
right opens a short reminder of what is on screen; this guide has the rest.

## What you're looking at (Overview)

The ribbon at the top has three groups. **Filter** (financial years, projects, funding
sources) and **Show** (secured, proposed, brought forward) apply to everything on the tab, the
chart and its table. **Group by** changes the chart's lines and the table's rows. The title under the ribbon
names what was chosen, and the **?** at its right explains the chart and the table. Under the
line come the chart, then **Show as a table**, folded until you open it.

A person who sees only some projects is not shown the runway, which is the whole
organisation's position, so their Overview has cards instead: totals for the years ticked of
**expected cost** (actual spend for the months gone, plus the plan for the rest), secured
funding, actual spent, the **unsecured gap** (expected cost not yet covered by secured funding)
and the **gap after pipeline** (what is still uncovered once applications are counted at their
probability), or the **surplus** where income covers the cost.

1. **Runway**: income minus spend, walked month by month, Xero actuals to last month and the
   plan from this month on. The chart draws the months from the start of the first year
   ticked to the end of the last; each line's label still says when it goes short, even after
   them. Its first two lines name the months it runs, the grouping, and what Show and Filter
   picked, so a screenshot of the chart alone says what it shows. The vertical rule is today, labelled with the *net position*, income received minus spend to
   date; shaded months are budget, and a hollow dot is where a line goes below zero. Of the
   months gone, the lines are drawn only through the chart's first month and each quarter end
   (June, September, December and March), because the accountant posts the grant release
   journals only at quarter ends, so the actuals of the months between jump; every budget month
   is drawn. The month of the working capital the lines start from and the last month of
   actuals, whose position labels today's rule, are always drawn too. The months skipped still
   count, so the lines, the month each goes short and the table are the same either way. The
   three lines are secured money only, the probability-weighted pipeline, and every application
   landing. Each line's label at the right edge gives the months until cumulative spend
   overtakes cumulative income and the month it goes short. "Beyond *month*" means no shortfall
   before the last budgeted month, which is not the same as safe: the budgets may simply stop
   there. Because it is the whole organisation's position, only people with access to every
   project see it.

   **Working capital** makes it the actual runway: current assets including bank, less current
   liabilities, as the Treasurer works it out. Current liabilities include the bills still to
   pay, GST, PAYE and accruals, and the grant money received but not yet released (the chart
   already counts that as income as it is spent). Working capital differs from equity only by
   fixed and non-current items. It lives on the `Reserves` tab of the **Cockpit Settings**
   sheet, which keeps that name, one row per quarter end, and each refresh writes the last
   quarter end's row from the section totals of Xero's Balance Sheet: *Bank* plus *Current
   Assets*, less *Current Liabilities*, plus the releases [Quarter close](#quarter-close) says
   are still to post. The accountant posts the releases at each quarter end, so that last part
   is usually nothing; until they are posted, the liability still holds money already spent.
   No account is named, so a liability renamed or added in Xero still counts. Its column C
   shows each part, to check against Xero. A Balance Sheet without those sections writes
   nothing and raises **F8**. To correct a figure, type your own row for the same date: the
   refresh never overwrites a row it did not write. The latest row is used: with every project
   and source shown, grouped by status and **Brought forward** ticked, all three lines start
   from it, so **Secured only** is working capital plus secured funding against the plan, and
   the label at today reads "position ..., from working capital at" its date. That view is the
   organisation's money, which cannot go below $0, so its axis stops at $0: a line that goes
   short runs along the bottom from its hollow dot, and the readout still says how far short it
   is. Any narrower view,
   filtered or grouped, is funded money only, because working capital belongs to no one
   project. With no row, every view is funded money only.

   **Brought forward**, the last box under Show, is ticked to begin with: each line carries
   everything before the years ticked, so the chart opens where the money stands. Untick it to
   see each year alone: every line starts at $0 as the first year ticked begins, so it shows
   that year's funding against its spend, and its label says "behind from" the month spend
   overtakes funding, or "ahead to" the last month.

   **Work that goes ahead only if funded**, such as a new role or a next stage, is a proposed
   sheet marked `Goes ahead: only if funded`. Its cost counts only where its funding does: not
   on **Secured only** or in the unsecured gap, at its probability in expected cost, the gap
   after pipeline and the weighted line, and in full on the line where every application
   lands. Every other sheet's cost counts on every line, as work planned whatever lands, so
   the chart's *cumulative spend* is that work alone.

   **Group by** changes the chart and the table's rows. **Status** draws the three lines above. **Project**,
   **Funding source** or **Milestone** draws one line per group, counting applications at their
   probability (secured money only if *Proposed* is unticked); the lines add up to the
   organisation's. The largest groups are named and the rest share an "Other" line. Hover a
   drawn month, or move between drawn months with the arrow keys, for every line's value in it.
2. **Show as a table**, under the chart: income, cost and surplus for each financial year
   ticked, from exactly what the ribbon picks, so it agrees with the chart. Its rows follow
   **Group by**: by project when grouped by status or by project, otherwise by funding source or
   milestone, then the total, named **Organisation** when every project and source is shown.
   The current year has four columns: the **Budget** the board approved, **Actual** from Xero to
   the end of last month, the **Forecast** to 31 March (actuals so far, then the plan with each
   application at its probability) and the forecast less the budget. When the `Board budget`
   tab has quarter rows for the year (see **GM** below), a fifth, **Budget to** the end of the
   quarter before this one, sits beside the actual: the quarter rows added up to that quarter.
   There is no **Budget to** column in a year's first quarter. It runs to the quarter end,
   while the actual runs to last month, so between quarter ends the actual holds a month or
   two more. A later year is a draft on
   **Secured** money, **Expected** and **Full** (every application won), and the line under the
   table gives its fundraising target, expected income above secured. With **Brought forward**
   ticked, each group opens a year with **Brought forward**, where it stands as the year begins
   (its income less its cost, from the first month the plan holds), and closes with
   **Carried forward**, that plus the year's surplus. The organisation's starts from
   the working capital, so its rows read **Working capital brought forward** and **Working
   capital carried forward**, the second being the working capital at the year's end, and its
   budget columns are the working capital the board's budget expected at the end of the year
   before and of this one, and under **Budget to**, the working capital its `Organisation` row
   for that quarter gives.

   By project, a project's income is what its funders give it, so its surplus adds to reserves
   and its loss draws on them, as the Treasurer sets it out. General shows only its own income
   and cost, so its deficit draws on them too. The margin each project passes to General (see
   [General and Reserves](#general-and-reserves)) goes back to that project in this table
   only, and where a source funds several projects, each gets back the share its own income
   gave. It moves money between projects and nets to zero, so the Organisation's rows are the
   same either way, and the chart, its readout and Project tracking still show it. A project's
   rows are the same whether or not General is ticked. The budget columns show only by project
   with every funding source ticked, since the board's budget is for whole projects.

   **GM:** the budget the board approved lives on the `Board budget` tab of **Cockpit
   Settings**: one row per financial year (`26/27`) and project, with its income and cost, and
   on a row named `Organisation` the working capital the budget expected at year end, in its
   fifth column. Keep the year before's `Organisation` row too: it is this year's Brought
   forward budget. The page reads the tab each time it loads, so a correction shows without a
   refresh.

   For **Budget to**, add quarter rows: the same columns, with the quarter (`Q1` to `Q4`) in the
   seventh column, G, and that quarter's income and cost, so a row with G blank stays the whole
   year. A tab made before this column has no heading over it; type `Quarter` in G1 if you
   like, since the column is read by position. A project's budget to date needs a row for every
   quarter so far, or it stays blank rather than short. For the whole organisation, with every
   project and source shown, the column uses the `Organisation`'s own quarter rows where it has
   them, with their income and cost, and the working capital the budget expected at each
   quarter end in column E. Otherwise it adds up the projects shown, and stays blank when one
   of them has a budget for the year but not a row for every quarter so far, rather than show
   a short total. A year with whole-year rows only has no **Budget to** column: the cockpit
   never splits a year into quarters itself.

On the chart grouped by project, General's line includes every project's margin: the income its
funding sources pay for its work, less what the work costs, which is what pays for General. A
project's line nets to zero over each source's life, dipping while it spends ahead of a
tranche. The table under it returns each margin to its project, as above. Grouped
by milestone, the margins appear as lines named like `SPY_26_UOA (margin)`; a source with no
income for its project work, such as a cost General carries for a project, shows there as a
negative margin.

## Where each number comes from

| On the dashboard | Comes from | Lives where |
|---|---|---|
| Budget (Cost and Income per milestone) | The funding source's **`Budget` tab** | Budgets Drive |
| Secured vs proposed | Which **folder** the budget sits in (`secured/` or `proposed/`) | Budgets Drive |
| Which project a line counts toward | The **`Project` column** on the `Budget` tab; blank means the budget's own project folder | Budgets Drive |
| General's income from other projects, the `(margin)` rows | Each source's **margin**: the income on its lines not tagged General less their cost, from actuals so far and what is left. Its **`Contribution policy`** is the margin it is expected to leave, which health check G1 holds it to | `Budget` and `Forecast` tabs, and Xero |
| Actual spent and received | **Approved Xero transactions and the accountant's posted journals**, counted as Xero's P&L counts them, split by the *Projects* and *Funding source* tracking categories. A sheet marked `Income recognition: as spent` earns its income as it spends instead | Xero |
| Milestone-level actuals | The **product/service** code on each Xero line (`WW_25_TOI_002` and so on) | Xero |
| Quarterly forecasts | The funding source's own **`Forecast` tab** | Budgets Drive |

## How to change what the dashboard shows

After any change below, the dashboard updates at the next 6-hourly refresh, or right away if you
click **Refresh now**.

- **A budgeted amount is wrong**: open that funding source's sheet, go to the **`Budget` tab**,
  and edit the `Cost`, `Income`, `Start` or `End` for the line. Change the `Budget` tab only for a
  genuine re-budget; routine changes of timing belong on the `Forecast` tab.
- **A line should count toward a different project**, such as a `WW_25_TOI` line that is really
  General overhead: set the **`Project`** column on that line to the project's exact Xero
  *Projects* name, for example `General`. Leave it blank for lines that belong to the budget's
  own project folder.
- **An actual looks wrong or missing**: the figure comes straight from Xero, so it is almost
  always a coding issue. See [Coding transactions in Xero](#coding-transactions-in-xero).
- **A proposal has been won**: move its sheet from `proposed/` to `secured/`. The folder is the
  status; the secured forecast counts `secured/` only, the proposed forecast counts both, and a
  sheet in `secured/` counts in full whatever its `Probability` says. Then add its item codes to
  Xero's Products and Services, so its spend can be coded.
- **A funding source has finished**: see [Archiving a funding source](#archiving-a-funding-source).

## General and Reserves

`Reserves` is General's one budget sheet, in General's `secured/` folder: the **full cost** of
every General cost, a line per cost per year, whoever ends up paying it. A grant that pays part
of a General cost has its line tagged `Project: General` with the **same `Milestone` name** as the
`Reserves` line, and the cockpit takes it off `Reserves` month by month, inside the quarters
`Reserves` holds that milestone in (whole quarters, as a Forecast entry spreads over its quarter).
Nothing is retyped: when the grant's plan moves, what is left for `Reserves` moves with it.

- Every view counts the cost once, at `Reserves`' full cost. An application comes off `Reserves`
  only where its money counts: not on *Secured only*, at its probability on the expected line,
  and in full where every application lands.
- In Project tracking, `Reserves`' rows show what is left for `Reserves` to pay, so they compare
  with what Xero codes to `Reserves`. Hover a quarter for its full cost and who pays what. Only
  secured sheets come off there: an application shows beside `Reserves` until it is won.
- More paid than `Reserves` holds in a month is **H1**. A General line on a milestone `Reserves`
  has no line for is **H2**, and counts on top of `Reserves`.
- What every project's funding leaves after its costs, its margin, is General's income: see
  [What you're looking at](#what-youre-looking-at-overview).

The `Reserves` source is not the Cockpit Settings `Reserves` tab, which holds the working capital
the runway starts from.

## Tracking and forecasting (quarterly)

The **Project tracking** tab replaces the old "Budget, Actual, Forecast Tracking" tab that used
to live in each sheet. You no longer keep one per funding source, and you no longer copy Xero
into each sheet by hand.

Tick a **project**, or several. The tab shows every funding source with a milestone on them,
each under its own heading with a 📄 link to its sheet and its own subtotals; click the heading
to fold its milestones away and back. With several projects, a source's milestones from each
sit under its one heading and each names its project. General also gathers the `(margin)` rows,
under *Margins from other projects*, except from a project ticked beside it, whose own rows
already hold that income. The ribbon narrows what is shown, in both views:

- **View**: Actual and forecast, with its Cost / Income / Net measure, or Timeline, with its
  optional columns.
- **Filter**: the quarters, from and to (the default runs from this financial year's first
  quarter to the last quarter any source in the project budgets), funding sources and
  milestones.
- **Show**: secured or proposed money, and finished milestones; untick those to drop the ones
  with nothing in the quarters shown and over before them.

Quarters follow our **financial year (April to March)**: Q1 is Apr to Jun, Q2 Jul to Sep, Q3 Oct
to Dec, Q4 Jan to Mar, labelled like `25/26 Q1`.

**Actual and forecast** has milestones down the side and quarters across the top. A first
**"Before"** column lumps every quarter earlier than the first shown, so the totals on the right
are always the whole funding source. The **Cost / Income / Net** box switches what the grid
shows; Net is income minus cost, so whether each milestone pays for itself. Each cell shows:

- the **budget** for that quarter, from the `Budget` tab, small underneath;
- for quarters already finished, what was actually spent, from Xero;
- for quarters to come, the **forecast** from the funding source's `Forecast` tab, or the budget
  where no forecast was written ("budget, no override").

**Timeline** draws a bar across the quarters each milestone runs, green when the money paying
for it is secured and amber when proposed. Hover a quarter for its budget, and its actual once
the quarter has begun. Optional **Cost**, **Income** and **Profit and loss** columns total the
quarters shown, per milestone and per source.

**To change a forecast, edit the funding source's own `Forecast` tab**, not the dashboard; the
grid is read-only and picks the change up at the next refresh. On the Overview, the timeline and
the runway the plan works like this:

- **Months already gone are what Xero shows.** A forecast only shapes the months to come.
- **A row left entirely blank means "what is left of the budget"**: the budget minus what has
  been spent so far, spread over the line's remaining months in the `Budget` tab's shape. So an
  untouched `Forecast` tab is fine, and an underspend rolls forward on its own. A line whose end
  date has passed plans nothing more: if the work is late, type it into a later quarter.
- **Once a row has any number, that row is the plan** for every quarter the tab has a column for,
  and its blank cells count as `0`, so a row that starts in Oct-Dec needs nothing typed in the
  quarters before it. Quarters the tab has no column for keep the budget.
- **Leave a Revenue row blank when income follows the spend**, as a grant's does: it then follows
  the milestone's cost forecast at the budget's income-to-cost ratio, and never takes the funding
  source past its budgeted income. Type a Revenue row only when the money arrives on its own
  timetable, such as a contract paid per milestone.

The grid itself still shows the budget as each quarter's baseline, and the forecast or the budget
for quarters to come, so it stays the place to compare against what was agreed.

The `Comments` column on the `Forecast` tab appears beside each milestone: use it to say why a
forecast differs from the budget.

**Nothing from Xero is dropped.** Money coded to a product/service that is not a budget milestone
appears as its own **"(unbudgeted)"** row, and anything with no product/service at all lands in
an **"Unassigned"** row, so the totals always reconcile to Xero. The one exception: a source's
grid starts at the earlier of its `Funding start` and its first budget line, so spend dated
before then, such as a renamed Xero option's history, is left out of the grid. The Overview and
the runway still count it.

The totals on the right are **Budget**, **Actual to date**, **Expected** (actual for past quarters
plus the forecast for the rest) and **Variance** (Expected minus Budget: red is heading over,
green under). Review this once a quarter with the project leads: what actually landed, then
adjust the `Forecast` tabs.

## Quarter close

At the bottom of the **Health** tab, pick a finished quarter. Refresh after the quarter's
bills, receipts and pay runs are in Xero, so both tables read the closed quarter.

- **Grant income to release or defer**, for every grant marked `Income recognition: as spent`,
  by project: what it spent in the quarter, the income its spend earned to the quarter's end,
  and the income Xero's P&L shows for it to the same date. **To post** is the difference:
  *release* moves that much from income received in advance into income, *defer* the reverse.
  It is cumulative, so a release missed in an earlier quarter shows until it is posted; once
  the journal is in and the cockpit refreshed, the row reads *nothing*.
- **Spend expected but not in Xero**: milestones on secured sheets that spent at least $100
  less in the quarter than the grid expected (the `Forecast` row, or the budget where there is
  none), with the `Forecast` comment. Accrue the ones where the work was done and the bill has
  not arrived; for work that slipped, move the amount to a later quarter on the `Forecast` tab.
  The comment is where a project lead tells the accountant which it is.

## The Performance tab

Only people with `*` on the `Permissions` tab see it. It shows the strategy's KPIs by pou: each
quarter of this financial year, the year to date and last year's figure from the Statement of
Service Performance, with who each is reported to and who owns it. A KPI with no value yet is listed under its pou as not measured,
and **What changed this year** lists the KPIs added, changed, carried for the Statement of
Service Performance, or retired. Three are worked out by the cockpit: **earned income share**
(income on the sales and services accounts in Xero over all income), **income concentration**
(the largest funder's share of income, by each sheet's `Funder`) and **months of runway** (the
secured line's, as at the last refresh).

**All income** for the first two is every income line of the financial year, the total of
Xero's P&L. That includes lines with no Projects tag and lines on an archived project, which the
Overview's totals leave out, so the two can differ. A line with no Funding source counts in all
income under **No funding source**, which is never named the largest funder, since interest,
sales and donations with no tracking all land there. An archived source counts under its own
name, since its sheet, which named the funder, is gone. A grant marked `Income recognition: as spent` counts the income its spend
has earned, as everywhere in the cockpit, which matches Xero once the quarter's releases are
posted.

**Income by funder**, under the Toitūtanga table, lists each funder's income this financial year
to date and its share of all income, largest first, with a bar for the share and all income at
the foot. Its first row is income concentration. **No funding source** has its own row after
the funders, whatever its size. A funder whose income nets to nothing is left out.

The values come from the **Performance** sheet in the Budgets folder, read at each refresh. Its
`KPIs` tab has one row per KPI: its pou, unit, cadence, who it is reported to (`Board`, `SSP`
or funding source codes), status, owner, whether the cockpit works it out, and whether its year
to date adds up the quarters (`sum`) or takes the latest (`latest`). Its `Values` tab has one
row per KPI per period: `26/27 Q2` for a quarter, `26/27` for a whole year, with the value and
a link to the evidence. After each quarter, health check P1 lists each owner's quarterly KPIs
with no value for it.

## Coding transactions in Xero

Every number on the dashboard depends on how transactions are coded when they are entered. For
a transaction to reach the right place, each line needs:

- the **Projects** tracking category, for example `Wildlife Watcher`;
- the **Funding source** tracking category, for example `WW_25_TOI`, spelt exactly like the
  budget sheet's file name;
- the **product/service** item for the milestone, for example `WW_25_TOI_002`.

Only **approved** invoices and bills count. Drafts and anything awaiting approval are left out,
as they are from Xero's own reports; the Health tab says how many are waiting (F6). Payroll
posts through Xero Payroll as bills, so salary lines need the same three tags.

The accountant's **posted manual journals** count too, as Xero's P&L counts them, so each journal
line needs the Projects and Funding source tags. Journals cannot carry an item code, so they land
on the funding source rather than a milestone. A refund coded to an expense account lowers that
spend. A grant paid upfront and released by journal as it is spent is marked
`Income recognition: as spent` on its sheet, and then earns its income from its own spend; D8
names any the journals defer that are not marked.

The Health tab reports what is missing: spend with no Projects tag (D1), no Funding source tag
(D2), no item code (D3), a Funding source with no budget sheet (D4), and spend still arriving
after a grant has ended (D6), which is usually a stale repeating template. **Show the lines**
under each lists the transactions to fix in Xero. All but D4 look at this financial year only,
since earlier years' books are closed.

## Archiving a funding source

When a grant has finished and been reported, rename its sheet with the `Z_ARCH_` prefix and move
it to the project's `archived/` folder, whenever in the year it ends. At the next refresh its sheet
leaves Project tracking, the timeline and the Health tab, but its money stays in the financial year
it was spent or earned in: the cockpit takes the source's Xero actuals as its plan for those
months, so the year's totals, the runway and the board's finance still include it, and it never
shows as spend with no budget beside it. It counts under its own name, as secured. Keep its item
codes unchanged in Xero, so historical actuals still reconcile.

**Keep only archived funding-source sheets in `archived/`.** The cockpit treats Xero money tagged
with the name of a sheet there that is shaped like a funding source (`WW_25_TOI`, with or without
`Z_ARCH_`) as archived, and ignores anything else, so other old files do no harm, but they belong
in `Z_ARCH_old_budgets`.

## If a project looks off

1. Click **Refresh now** in case you are looking at stale data.
2. Read the **Health** tab. Most wrong numbers are already named there, with the fix.
3. Check the sheet's `Budget` tab totals make sense: `Cost`, `Income` and the dates.
4. Check the Xero coding for that project and funding source.
5. Early in a month? Last month counts as actual from the first, but until its books are closed
   in Xero only what has been posted shows, so totals dip and settle once the month is closed.
6. Still stuck? Ask the GM, who can see in the Apps Script editor's **Executions** log exactly
   what the last refresh read.
