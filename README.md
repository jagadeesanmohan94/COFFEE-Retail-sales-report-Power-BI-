COFFEE Shop Retails SALES Report


Dashboard Link: 
https://api.addins.store.office.com/addinstemplate/en-US/e8a96101-f101-4101-b101-08453862b101/WA200003233/none/Microsoft-Power-BI-Storytelling.pptx?exportTime=1766569925683&reportUrl=https%253A%252F%252Fapp.powerbi.com%252Fgroups%252Fme%252Freports%252F14ed22cc-5042-4185-9edc-a14e5c3f38a9%252F5266ccb08dbb32d0c0bb%253FbookmarkGuid%253D56a1dd75-2ede-4008-a320-dcc3070fccfb%2526bookmarkUsage%253D1%2526ctid%253D76a2ae5a-9f00-4f6b-95ed-5d33d77c4d61%2526portalSessionId%253D75f16b2f-b672-4cbe-99f9-c6b32c8157c4%2526fromEntryPoint%253Dexport

Dashboard 


![Image](https://github.com/user-attachments/assets/a1ecdde3-dba0-4f41-ad01-9734af143a8d)


Professional summary 	
	
Performance: Sales $753K, COGS $330K, Total Expenses $211K, Profit $238K for the selected period (03‑01‑2022 to 19‑11‑2023).	
Margins (based on cards): Gross Margin ≈ 56%; Operating Margin ≈ 31.6%.	
Product mix: Espresso and Coffee lead both Sales and Profit across regions; Tea trails.	
Target alignment: Most states cluster close to the diagonal in the “Actual vs Target” scatter—indicating broadly on‑plan delivery, with a few over/under‑achievers.	
Data check: Profit card (238K) is higher than Sales – COGS – Expenses (753 – 330 – 211 = 212K). Investigate reconciliation (returns/discounts/other income/expense mapping/filters).	
	
	
	
2) One‑by‑one viewpoints from the report	

![Image](https://github.com/user-attachments/assets/4c8959e0-444b-4d14-8a6a-65e5abc2ba9c)
	
A) Date context	
	
A top‑right date slicer constrains the view to 03‑01‑2022 → 19‑11‑2023.	
Ensure the intended format (dd‑mm‑yyyy vs mm‑dd‑yyyy) to avoid accidental filtering.	
	
B) KPI Cards	
	
1. Sales ($753K)	


![Image](https://github.com/user-attachments/assets/54cb14a1-de4e-4649-915a-62cd887a50d9)
	
	
Definition: Sum of invoice line Quantity × Unit Price, net of returns/discounts.	
Use a single currency and ensure tax handling (include/exclude consistently).	
	
2. COGS ($330K)	


![Image](https://github.com/user-attachments/assets/a39bba7e-2b98-455c-bcb8-40ab8f0efead)
	
	
Definition: Sum of Quantity × Unit Cost at sale time; or cost roll‑up from product master.	
Check for cost changes over time (moving average or last purchase cost).	
	
3. Total Expenses ($211K)	

![Image](https://github.com/user-attachments/assets/73b7034e-7321-48e0-86b0-2b4f7a3d8ff3)
	
Definition: Operating expenses (e.g., rent, utilities, marketing, labor) for the same period/scope.	
Confirm whether delivery costs are in COGS or Operating Expenses to avoid double counting.	
	
4. Profit ($238K)	

![Image](https://github.com/user-attachments/assets/a07b251a-0a6c-401d-bc61-b8ce2190f429)
	
	
Intended definition: Sales – COGS – Total Expenses.	
Sanity check: 753 – 330 – 211 = 212K ≠ 238K. Likely reasons:	
Some expense classes excluded from the card.	
Other income added (e.g., rebates).	
Filters differ across the four cards.	
Returns/allowances posted as negative expenses or positive sales.	
	
C) Sales & Profit by Product Type (two bar charts by region)

![Image](https://github.com/user-attachments/assets/a73300b5-f650-4af6-8988-3452bb2a01fa)

![Image](https://github.com/user-attachments/assets/17e3eb53-4b25-476d-86a3-091e1c4c8dbb)
	
Product ordering (visible): Espresso highest, then Coffee, Herbal Tea, Tea lowest.	
Approximate labels on bars show Sales around $0.16M–$0.20M per product in the selected region panes, with Profit labels around $0.05M–$0.07M.	
Insight:	
Espresso shows the strongest contribution and likely higher margin density (profit per unit or per $ of sales).	
Tea underperforms; review pricing, cost, or promotional support.	
Compare the left vs right panes (two regions): the ranking is similar; subtle differences suggest region mix effects (e.g., Herbal Tea stronger in one region).	
	
Actions	


	
Deep‑dive margin for Espresso vs Tea (price‑cost spread, discounting, wastage).	
Consider regional bundles/promos where a lower performer has a natural cross‑sell with a leader.	
	
D) Profit Actual vs Target — States (scatter)	
	

    ![Image](https://github.com/user-attachments/assets/c7c8d292-415f-4c2d-9649-337686830a6d)

The diagonal line is the “on‑target” reference (Budget Profit = Actual Profit).	
Above the line: states exceeded target; below: missed target.	
Distribution:	
Many points track close to the diagonal ⇒ planning realism and steady execution.	
A few outliers above the line (high achievement) at the top‑right; some underperformers in the 5K–10K profit band.	
	
Actions	
	
Replicate the playbooks from top‑right outliers (pricing, assortment, staffing).	
For underperformers, break down variance by volume vs price vs mix vs cost.	
	
    ![Image](https://github.com/user-attachments/assets/e8ed772b-a2e2-4d9e-ac35-a5524ba547fa)


3 Data Modeling	
	✅ Assumptions (so the measures work as-is)
	
	You have these tables imported:
	Sales, Products, Stores, Expenses, ProfitTargets, and a proper Calendar/Date table.
	Relationships:
	Sales[ProductID] → Products[ProductID] (Many-to-one)
	Sales[StoreID] → Stores[StoreID] (Many-to-one)
	Expenses[StoreID] → Stores[StoreID] (Many-to-one)
	Sales[TranDate] → Calendar[Date] (Many-to-one; active)
	Do not enforce RI between ProfitTargets[State] and Stores[State]; keep as separate dimension or map via TREATAS.
	Discounts are positive numbers that reduce sales.
	If you track Sales[UnitCostAtSale], use that for COGS (preferred). Otherwise use Products[UnitCost].
	
	
	
	1) Total Sales (respects filters: date, store, product, etc.)
	
	DAX
	SalesValue :=
	SUMX (
	Sales,
	( Sales[Quantity] * COALESCE ( Sales[UnitPrice], 0 ) )
	- COALESCE ( Sales[Discount], 0 )
	)
	Show more lines
	
	Works with slicers automatically (via relationships). No date hardcoding required.
	
	
	
	2) COGS (using Product master cost)
	
	Option A – using current product cost (matches your Access query):
	
	DAX
	COGSValue :=
	SUMX (
	Sales,
	Sales[Quantity] * COALESCE ( RELATED ( Products[UnitCost] ), 0 )
	)
	Show more lines
	
	Option B – preferred if you track historical cost:
	
	DAX
	COGSValue :=
	SUMX (
	Sales,
	Sales[Quantity] * COALESCE ( Sales[UnitCostAtSale], RELATED ( Products[UnitCost] ), 0 )
	)
	Show more lines
	
	
	3) Total Expenses
	
	DAX
	ExpenseValue :=
	SUM ( Expenses[Amount] )
	Show more lines
	
	If you need the expense measure to respect the same date slicer bound to Calendar, use an inactive relationship from Expenses[ExpenseDate] to Calendar[Date] and a measure with USERELATIONSHIP:
	
	DAX
	ExpenseValue :=
	CALCULATE (
	SUM ( Expenses[Amount] ),
	USERELATIONSHIP ( Expenses[ExpenseDate], 'Calendar'[Date] )
	)
	Show more lines
	
	
	4) Profit (single measure)
	
	DAX
	ProfitValue :=
	[SalesValue] - [COGSValue] - [ExpenseValue]
	``
	Show more lines
	
	
	5) Sales & Profit by Product Type and Region
	
	Use these measures directly in a clustered bar visual with:
	
	Axis: Products[ProductType]
	Legend or small multiples: Stores[Region] (or put Region on the visual axis with ProductType in the legend)
	
	DAX
	SalesValue :=
	SUMX (
	Sales,
	( Sales[Quantity] * COALESCE ( Sales[UnitPrice], 0 ) )
	- COALESCE ( Sales[Discount], 0 )
	)
	
	ProfitValue :=
	
	[SalesValue] - [COGSValue]
	
	Show more lines
	
	These will automatically aggregate by ProductType and Region based on the visual’s grouping context.
	
	
	
	6) Profit by State – Actual vs Target (for the scatter)
	
	Actual Profit (X‑axis):
	
	DAX
	ActualProfit :=
	[ProfitValue]
	``
	Show more lines
	
	Budget Profit (Y‑axis): Align target month to sales month and state to store state. If you do not have relationships from ProfitTargets to Calendar and Stores, use TREATAS:
	
	DAX
	BudgetProfit :=
	VAR vMonthsInContext =
	VALUES ( 'Calendar'[MonthStart] ) -- MonthStart = first day of month in your Calendar
	VAR vStatesInContext =
	VALUES ( Stores[State] )
	RETURN
	CALCULATE (
	SUM ( ProfitTargets[BudgetProfit] ),
	TREATAS ( vMonthsInContext, ProfitTargets[TargetMonth] ),
	TREATAS ( vStatesInContext, ProfitTargets[State] )
	)
	Show more lines
	
	Notes:
	
	Create a column Calendar[MonthStart] := DATE( Calendar[Year], Calendar[MonthNum], 1 ).
	If you prefer relationships:
	Create inactive relationship ProfitTargets[TargetMonth] → Calendar[Date]
	No relationship for State (use TREATAS for State only), then:
	
	DAX
	BudgetProfit :=
	CALCULATE (
	SUM ( ProfitTargets[BudgetProfit] ),
	USERELATIONSHIP ( ProfitTargets[TargetMonth], 'Calendar'[Date] ),
	TREATAS ( VALUES ( Stores[State] ), ProfitTargets[State] )
	)
	Show more lines
	
	Scatter setup:
	
	X‑axis: ActualProfit
	Y‑axis: BudgetProfit
	Details: Stores[State]
	Add a constant line y = x using Analytics pane (or create a measure for reference if needed).
	
	
	
	7) Helpful guardrails (to avoid common DAX pitfalls)
	
	Use COALESCE to avoid BLANK() in arithmetic.
	Prefer SUMX row‑by‑row multiplication for Sales/COGS to avoid mismatched grain.
	Ensure only one active Date relationship (Sales ↔ Calendar). Use USERELATIONSHIP for other date columns.
	If discounts can exceed line revenue, clamp if your business rules require it:
	DAX
	SalesValue :=
	SUMX (
	Sales,
	VAR LineGross = Sales[Quantity] * COALESCE ( Sales[UnitPrice], 0 )
	VAR Disc = COALESCE ( Sales[Discount], 0 )
	RETURN MAX ( 0, LineGross - Disc ) -- optional clamp
	)
	Show more lines
	
	
	
	8) Optional: Month alignment helper columns
	
	In Calendar:
	
	DAX
	MonthStart :=
	DATE ( 'Calendar'[Year], 'Calendar'[MonthNum], 1 )
	Show more lines
	
	In Sales (if you prefer pushing month to fact):
	
	DAX
	SalesMonth :=
	DATE ( YEAR ( Sales[TranDate] ), MONTH ( Sales[TranDate] ), 1 )
	``
	Show more lines
	
	Then you can use TREATAS(VALUES(Sales[SalesMonth]), ProfitTargets[TargetMonth]) in BudgetProfit.
	
	
	
	9) Quick validation checklist
	
	Does ActualProfit change when you filter date, state, region, product type? (It should.)
	Does BudgetProfit follow the filtered months and states? If not, your TREATAS/relationships need adjustment.
	Do your bar charts match totals from table visuals grouped by ProductType and Region? If totals differ, check relationships and measure definitions.
	
4) Reconciliation checklist (to resolve the Profit mismatch)	
	
1. Card filters: Confirm all four cards use identical date, store, and product filters.	
2. Returns/discounts: Ensure credits reduce Sales (not Expenses).	
3. Other income: If present, separate it and decide whether to include in the Profit card.	
4. Expense mapping: Verify labor/freight not duplicated across COGS and OPEX.	
5. Cost source: Prefer transactional cost over current product cost for historical accuracy.	
	
	
	
5) Recommendations (quick wins)	
	
Add Profit Margin % and Gross Margin % KPI cards.	
Add Region and State slicers with sync across pages.	
Use tooltips showing YoY growth and variance to budget.	
Add a Top/Bottom 5 States table with variance and achievement %.	
Create a Data Validation page listing counts (transactions, stores, products) within slicer range.	
