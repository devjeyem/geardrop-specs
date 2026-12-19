# Feasibility Analysis

TITLE: Development of a web-first student equipment and lab-tool sharing platform using React, Node.js, and Supabase for verified university students
TEAM: VisiCore

## Items

```csv
# Exploration summary (10% discount rate, Year 0-10 horizon, PHP):
# Baseline (Conservative 5%, Default benchmark): NPV PHP +720,189; first net-positive Year 2; sustained payback Year 8.
# Best tolerance & benchmark: Conservative (5%) + Conventional Tech (NPV PHP +1,893,196; payback Year 6), then Accelerated Tech (NPV PHP +912,426; payback Year 8).
# Higher tolerances with added roles turn NPV negative under Default: Balanced 8% (-PHP 1.64M), Growth-Oriented 14% (-PHP 3.11M), Aggressive 20% (-PHP 7.73M).
# Key sensitivity: HEI campus adoption rate and pricing drive viability most; 25% slower adoption (-PHP 1.84M NPV), 20% lower price (-PHP 1.33M), or 1-year launch delay (-PHP 1.44M) flip NPV negative.
# Team size sensitivity: a 2-founder team improves NPV to PHP +2.11M (payback Year 6), while hiring a 4th role early flips NPV to -PHP 1.29M.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue,Campus SaaS pilot: 2 HEIs x PHP 5000 a month,120000,1,1,No,
Inflow,Core Inflows,Subscription revenue,Campus SaaS early rollout: 6 HEIs x PHP 6000 a month,432000,2,3,No,
Inflow,Core Inflows,Subscription revenue,Campus SaaS regional expansion: 15 HEIs x PHP 6500 a month,1170000,4,5,No,
Inflow,Core Inflows,Subscription revenue,Campus SaaS national HEIs: 30 HEIs x PHP 7000 a month,2520000,6,10,No,
Inflow,Core Inflows,Setup fees,Pilot campus onboarding and DPA setup: 2 HEIs x PHP 15000,30000,1,1,No,
Inflow,Core Inflows,Setup fees,Early HEI onboarding and moderator setup: 4 HEIs x PHP 15000,60000,2,3,No,
Inflow,Core Inflows,Setup fees,Multi-campus onboarding and DPA setup: 6 HEIs x PHP 18000,108000,4,10,No,
Inflow,Enterprise Sales,Enterprise customization,Custom university SSO/LMS reporting: 2 HEIs x PHP 120000,240000,5,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","DTI national registration, barangay, mayor permit, BIR books",8000,0,0,Yes,
Outflow,Intangible Assets,Computer software,Domain registration and DNS/SSL setup (free cloud tiers),2500,0,0,Yes,
Outflow,Professional Services,Legal,"Data Privacy Act notice, acceptable-use policy, campus MOU review",15000,0,0,Yes,
Outflow,Operating Expenses,Printing/Publication,"Pilot campus launch posters, QR standees, and policy handouts",3000,0,0,Yes,
Outflow,Materials and Supplies,Office supplies,Initial pilot coordination supplies and documentation,2000,0,0,Yes,
Outflow,Personnel Services,Honoraria,Core team stopgap honoraria: 3 members x PHP 5000 a month,180000,1,3,Yes,
Outflow,Labor and Wages,Labor and wages,Full-time core team salaries after honoraria period,,4,10,Yes,Business Lead;Technical Lead;Web Developer
Outflow,Equipment and Machinery,ICT equipment,Work laptops for full-time team: 3 units x PHP 45000,135000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,4-year laptop replacement cycle: 3 units x PHP 48000,144000,8,8,Yes,
Outflow,Intangible Assets,Computer software,"Supabase Pro, Render Starter Node.js API, and domain renewal",25000,1,2,Yes,
Outflow,Intangible Assets,Computer software,"Scaled Supabase Pro, Render Standard API, Google Workspace",66000,3,5,No,
Outflow,Intangible Assets,Computer software,"Multi-campus Supabase compute, Render Pro API, Workspace, logs",120000,6,10,No,
Outflow,Communication Expenses,Internet subscription,Remote-work fiber internet allowance: 3 members x PHP 1000/mo,36000,1,3,Yes,
Outflow,Communication Expenses,Internet subscription,Full-time remote fiber internet allowance: 3 members x PHP 1500/mo,54000,4,10,Yes,
Outflow,Communication Expenses,Telephone and mobile,Mobile data and call allowance for campus support: 3 x PHP 500/mo,18000,1,10,Yes,
Outflow,Operating Expenses,Advertising,Targeted Facebook/TikTok/community ads for PH HEI outreach,24000,1,3,No,
Outflow,Operating Expenses,Advertising,Digital campaigns for nationwide HEI and student-affairs adoption,60000,4,10,No,
Outflow,Traveling Expenses,Local,"Local campus visits, demos, and pilot onboarding travel",18000,1,3,No,
Outflow,Traveling Expenses,Local,"Regional HEI demos, MOU signings, and moderator onboarding",48000,4,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual barangay clearance, mayor permit renewal, and FSIC",12000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",BIR 3% non-VAT percentage tax on Year 1 pilot revenue,4500,1,1,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",BIR 3% non-VAT percentage tax on early rollout revenue,14760,2,3,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",BIR 3% percentage tax on regional expansion revenue,38340,4,5,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses",BIR percentage/income tax reserve on national HEI revenue,130000,6,10,No,
Outflow,Professional Services,Auditing,Retained freelance bookkeeper/CPA for BIR quarterly & annual filings,24000,1,3,Yes,
Outflow,Professional Services,Auditing,CPA bookkeeping and annual financial audit for HEI procurement,48000,4,10,Yes,
Outflow,Financial Expenses,Bank charges,Corporate bank maintenance and PESONet/InstaPay billing fees,6000,1,10,No,
```
