# Working Notes: State and Local Data Sharing Examples

*updated August, 2026*

# Background

Sharing data between state government programs (or even between federal programs and states) has the potential to help states increase the uptake of benefits programs by surfacing unenrolled but potentially eligible recipients and by identifying opportunities to streamline or even automate benefits enrollment.

Despite these advantages, data sharing strategies that include personal information must involve care and nuance. States have laws and regulations that protect the privacy of program participants, and those not only vary from state to state, they may also vary between agencies within a state.

Additionally, recent efforts by the federal government to use benefits data for unintended purposes means that states have additional reason to be cautious about undertaking data sharing efforts.

That said, many states have successfully shared administrative data between agencies using a variety of methods to ensure the privacy of recipients and applicants.

# Landscape

Sharing administrative data to increase benefits uptake can include use cases like:

* Streamlined benefits eligibility  
* Automatic benefits enrollment  
* Research and policy making  
* Targeted outreach opportunities for unenrolled people  
* Improved program operations based on administrative metrics  
* Reduced administrative burden and costs  
* Fraud detection  
* Predictive analytics

This document focuses on use cases that involve the sharing of individuals’ information (versus the kind of aggregate data often used by researchers) and does not represent a full landscape analysis of states that share benefits-related data between agencies. Its goal is to present specific data sharing examples that represent various geographies, goals, and methods.

In addition to these examples (below), there are some nationwide trends and programs worth noting:

* According to a [2023 report from  Benefits Data Trust and Center for Health Care Strategies](https://medicaidfoodsecuritynetwork.org/wp-content/uploads/2024/07/Data-Coordination-at-SNAP-and-Medicaid-Agencies.pdf), 43 of 47 states reported that they share data across Medicaid and SNAP programs (most share enrollment status and demographic, household, financial and qualitative information between agencies).  
* As of 2024  “at least 35 WIC state agencies periodically…receive data on Medicaid and/or SNAP enrollees”, per the [Center on Budget and Policy Priorities](https://www.cbpp.org/research/food-assistance/wic-coordination-with-medicaid-and-snap-1). (The table below has a few specific examples that represent different data sharing mechanisms.)  
* [Medicaid’s Express Lane Eligibility](https://www.medicaid.gov/medicaid/enrollment-strategies/express-lane-eligibility-medicaid-and-chip-coverage) program allows states to use data from designated benefits programs and/or income tax data to automatically qualify and enroll eligible children into Medicaid and CHIP.  
* The IRS is in the process of [launching a product](https://drive.google.com/file/d/1LhK1KrY9Stu0TS9RkOqDMmkMMTI5HjAV/view?usp=drive_link) that will enable private sector and state electronic tax systems to pre-populate filers’ data with explicit permission (e.g., pin, AGI).  
* [Code for America reports](https://codeforamerica.org/explore/benefits-enrollment-field-guide/) that 34 states offer integrated benefits application systems (as of 2024).

# 

# Data sharing legislation and examples

The table below shows some concrete examples of benefits-related data sharing and legislation but is not intended to be a comprehensive list.

## Systems-driven: administrative data sharing

| State | Goal | Summary/Method | Outcome(s) |
| :---- | :---- | :---- | :---- |
| Maryland | [Maryland HB1321](https://mgaleg.maryland.gov/2026RS/Chapters_noln/CH_595_hb1321t.pdf) requires the state Department of Education to inform waitlisted Child Care Scholarship Program applicants of other income-based assistance programs and tax credits | Implementation is currently underway |  |
| California | Outreach to non-filers missing tax credits | [Legislation allows CA’s Franchise Tax board to disclose limited filing information to social services/health agencies](https://law.justia.com/codes/california/code-rtc/division-2/part-10-2/chapter-7/article-2/section-19551-3/). Specifically prohibits disclosing *federal* tax information. |  |
| California | Identify people at risk for not receiving anti-poverty tax credits | [De-identify data via “hashed linkage” to join safety-net enrollment data with state tax filing data](https://capolicylab.org/connecting-families-to-benefits-using-linked-data-a-toolkit/) | [Ability to measure CA EITC and CTC “take-up gap”](https://capolicylab.org/measuring-the-caleitc-take-up-gap-among-calfresh-enrollees/) [Increase federal stimulus payments to Californians](https://capolicylab.org/increasing-stimulus-payment-take-up-in-california-results-from-a-phone-and-email-campaign/) |
| Hawaii | Increase SNAP and WIC enrollment | [Pilot created governance framework and data dictionary; agencies conducted test data exchanges](https://digitalgovernmenthub.org/wp-content/uploads/2023/12/HI-Impact-Report-Designed_v3.pdf) | [Develop data matching logistics](https://digitalgovernmenthub.org/wp-content/uploads/2023/08/Attachment-B-Hawaii-Project-Framework-Data-Sharing-FINAL-9.30.22.pdf) Sharing agreement reached but no data matched during grant period |
| Illinois | Increase uptake of state-level tax credits | Use [IRS data](https://www.irs.gov/government-entities/governmental-liaisons/state-information-sharing) to [identify Illinois residents likely eligible for state EITC and pre-populate a state tax return](https://www.newamerica.org/chicago/briefs/tax-filing-without-the-headaches/) | Over 2 years, 46% of outreach mailers resulted in a refund. |
| Illinois | Streamline enrollment for I-PASS assist (toll reduction program) | [I-PASS application](https://getipass.com/ipass-assist#applyToday) securely sends SSN to Dept of Revenue to verify income eligibility |  |
| Kansas | Increase participation in SNAP and WIC | [Automatically push information from SNAP and WIC backend systems into a shared data lake](https://aphsa.org/wp-content/uploads/2024/08/KS-Impact-Report-Designed_v5.pdf) to use for targeted outreach | In seven target counties: 57 of 135 applications linked to WIC data matching enrolled in SNAP 36% of households enrolled in WIC reside in the 7 targeted counties |
| New Jersey | Identify and automatically enroll children into Sun Bucks (federal summer EBT) | [Statistical pattern finding using data from several agencies to find unenrolled children.](https://www.govtech.com/artificial-intelligence/n-j-uses-ai-to-find-kids-eligible-for-summer-food-benefit) | In 2024, 106k children identified (\$12.8M in benefits)  |
| New Jersey | Increase SNAP and WIC enrollment | [Extract and match WIC and SNAP participant data and load to data warehouse](https://digitalgovernmenthub.org/wp-content/uploads/2023/12/NJ-Impact-Report-Designed_v4.pdf) | 19,000 additional children dually enrolled Data dashboard used to identify policy/program improvements |
| New Mexico | Increase WIC enrollment | [SNAP, TANF, and Medicaid applications automatically evaluated for WIC eligibility and referred](https://thewichub.org/new-mexico-wic-and-snap-integration/) | Between May and August of 2022, New Mexico WIC received 27,335 automatic referrals with 3,160 potential new participants |
| New York | [Share Unemployment Insurance (UI) data](https://dol.ny.gov/unemployment-insurance-ui-data-sharing) for various purposes (e.g., program evaluation, program delivery) | [Options](https://dol.ny.gov/ui-information-sharing-faqs-frequently-asked-questions): De-identified individual data Aggregate data | N/A: this example references a broad data-sharing program, not a specific use case |
| New York City | Streamline benefits applications | [Benefits app](https://medium.com/nyc-opportunity/the-benefits-engine-a-case-study-of-personalized-benefits-recommendations-for-new-yorkers-0cd48b48976f) opt-in to learn about other benefits. Built on [Screening Application Programming Interface (API)](https://screeningapidocs.cityofnewyork.us/overview), which does not receive personal data. | Assesses potential eligibility for 31 City, State, and Federal programs (including SNAP, Cash Assistance, WIC, HEAP, and more) against criteria maintained by NYC Opportunity and participating governmental agencies |
| North Carolina | Reduce benefits administrative burden and costs | Consolidate benefits administration into a system ([FAST](https://ncfastcctraining.nc.gov/Curam/logon.jsp)) that shares client data across nine programs | Unclear: many [technical, training, and usability challenges over the years](https://sites.ncleg.gov/ped/wp-content/uploads/sites/11/2022/06/NCFAST_ChildWelfare_Presentation.pdf); [began cloud migration in 2022](https://www.ncacdss.org/wp-content/uploads/Migration-of-Econimic-Benefits-and-Child-Welfare-Platform-into-AWS-Cloud-and-What-is-Next-NCFAST.pdf) |
| Oregon | Reporting and research | [Tax system (GenTax) database tables copied to a separate server accessible to researchers](https://www.oregon.gov/dor/programs/gov-research/Documents/Data%20analytics%20-%20Report%20Public%20-%20FINAL.pdf) | Custom reports; more recently, [Oregon planned to use the research server to securely store optional race data for filers](https://www.oregon.gov/dor/Documents/Status%20of%20the%20Implementation%20of%20Senate%20Bill%201%20Legislative%20Report.pdf) |
