# fx-trade-reconciliation
FX trade reconciliation and exception management in Excel and Power Query

Problem: Check that internal FX trade records match counterparty confirmations, and track differences until resolved.

What I did:
- Merged internal and counterparty trades using Power Query
- Classified each trade as matched or by break type (missing trade, amount, settlement date, counterparty)
- Built an exception tracker with suggested actions, owner, status and days open
- Analysed breaks by counterparty with a PivotTable
- Built a dashboard with KPIs and recommendations

Results: 21 trades reconciled, 15 matched (71%), 6 breaks identified with actions.

Tools: Excel, Power Query, PivotTables, Data Validation
Data: simulated for practice.

![Dashboard](Dashboard.png)
![Exceptions](Exceptions.png)
