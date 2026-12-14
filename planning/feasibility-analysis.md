# Feasibility Analysis

TITLE: Development of a Web- and Android-Based Rent and Utility Billing Management System using React and Flutter for Boarding Houses
TEAM: BankPay

## Items

```csv
# Base inflow: 20 owner accounts x PHP299/month from Year1; 5% annual growth; no Year0 revenue.
# Team assumption: one Technical Lead founder at PHP54000/month; full salary every year under Default.
# Conservative/Default NPV at 10%: PHP-4717001; Year0 investment PHP685480; no payback by Year10.
# Tolerance NPVs: Conservative -4717001; Balanced -6333944; Growth-Oriented -8657199; Aggressive -21103889; no payback.
# Benchmark NPVs: Default -4717001; Conventional -3406007; Accelerated -3604156; none pay back; Conventional has best NPV.
# What-ifs: adoption 25% slower -4836461; price 20% lower -4812569; launch one year later -4755982; Android hire from Year1 -7054764.
# Fees use DTI national registration, annual LGU allowances, Play Console, PayMongo, Supabase/Vercel Pro, and PHP58/USD planning FX.
# Team size, pricing, adoption, legal form, and LGU fees are unspecified; market price/adoption and tax reserve require validation.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue,"20 owner accounts at PHP299/month; 5% annual account growth",71760,1,10,No,
Outflow,Labor and Wages,Labor and wages,"Assumed one founder as Technical Lead at PHP54000/month per STAFF",,0,10,Yes,Technical Lead
Outflow,Operating Expenses,Advertising,"Digital ads budgeted at PHP1000/month for boarding-house owners",12000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual barangay clearance allowance; actual charge varies by LGU",1000,0,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual mayor's permit allowance; actual charge varies by LGU",5000,0,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","National DTI registration PHP2000 plus PHP30 documentary stamp",2030,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Five-year DTI renewal at national scope; current fee assumed",2030,5,5,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Five-year DTI renewal at national scope; current fee assumed",2030,10,10,Yes,
Outflow,Professional Services,Legal,"One-time privacy terms and business setup review; PHP15000 allowance",15000,0,0,Yes,
Outflow,Professional Services,Others,"Annual remote bookkeeping and tax-filing assistance allowance",12000,1,10,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace founder laptop after four years; PHP60000 estimate",60000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Second scheduled four-year ICT replacement; PHP60000 estimate",60000,8,8,Yes,
Outflow,Operating Expenses,Others,"One-time Google Play Console USD25 fee at PHP58/USD",1450,0,0,Yes,
Outflow,Operating Expenses,Others,"Annual domain registration and renewal; PHP1000 estimate",1000,0,10,Yes,
Outflow,Operating Expenses,Others,"Supabase Pro USD25/month at planning PHP58/USD",17400,1,10,Yes,
Outflow,Operating Expenses,Others,"Vercel Pro USD20/month at planning PHP58/USD",13920,1,10,Yes,
Outflow,Communication Expenses,Internet subscription,"Remote founder internet allocation PHP1000/month; no office",12000,0,10,Yes,
Outflow,Financial Expenses,Bank charges,"PayMongo GCash fee 2.23% plus VAT on fee; subscription receipts only",1792,1,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Conservative 8% gross-receipt tax reserve; legal treatment depends on entity",5741,1,10,No,
```
