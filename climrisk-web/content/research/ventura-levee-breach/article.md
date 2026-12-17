![Ventura County, 1 December 2026: the levee in five numbers, each with its source](/research/ventura-levee-breach/infographic_key_figures.png)

At 12:45 p.m. on Tuesday 1 December 2026, Calleguas Creek in Ventura County, California, peaked at 25,200 cubic feet per second at the university bridge south of Camarillo. **\[NOAA 2026\]** That afternoon its levees broke in several places. **\[KCLU 2026\]** Water spread over prime strawberry and vegetable farmland. The county's agricultural commissioner puts the farm loss at $756 million across about 25,000 acres, and calls the estimate very early. **\[Pacific Coast Business Times 2026; LA Times 2026\]** The county's full tally is close to $900 million, before most private property in its cities is counted. **\[LA Times 2026\]**

Then we ran the ClimRisk engine on the Oxnard Plain. Four weeks ago in Florida, our flood maps missed the flood completely. This time they did not. The river flood map shows this land under water in floods as common as 1-in-10 years.

And the engine still reported almost no flood loss.

The reason is a single setting. Our model, like many others, assumes that flood defences hold up to a stated standard. For every site in California that standard is a 1-in-500-year flood. The map saw the water. The levee assumption took it away. This piece is about that assumption, because most physical-risk scores contain one and few of them show it.

## The Storm: One Very Wet Day

The storm was short. A low-pressure system deepened off the coast, fed by what NASA describes as leftover moisture from an atmospheric river and "record-warm sea surface temperatures." **\[NASA 2026\]** Rain fell at one to two inches an hour, and more in places. Thousand Oaks, upstream of the breach, took 10.37 inches. Long Beach, with 4.06 inches, and Lancaster, with 4.67, had their wettest days on record. **\[NASA 2026\]**

Two people died in Ventura County. **\[LA Times 2026\]** The governor proclaimed a state of emergency in Los Angeles and Ventura counties the next day. **\[State of California 2026\]** In Long Beach, flooding shut the 710 freeway, the main truck route to the ports, from late Tuesday to Thursday morning. **\[MyNewsLA 2026; ABC7 2026\]**

> **SOURCE — IPCC AR6 WGI, Summary for Policymakers (2021), A.3.1:** "The frequency and intensity of heavy precipitation events have increased since the 1950s over most land area for which observational data are sufficient for trend analysis (high confidence)."

We make no attribution claim about this storm.

## The Creek Did What the County Said It Would

Ventura County publishes a flood guide for this stretch of creek. At 13,000 cubic feet per second, it says, flow is approaching capacity. At 21,000, a levee could fail. At 22,000, "multiple failures should be occurring." **\[Ventura County, site 380\]** On 1 December the creek ran above 22,000 for about an hour.

![Calleguas Creek flow on 1 December 2026 against Ventura County's own flood thresholds. Source: NOAA/NWS gauge CLLC1 (preliminary); Ventura County flood hazard report, site 380.](/research/ventura-levee-breach/chart_hydrograph.png)

It has happened before. The same guide records multiple levee failures here in 1980, at 25,300 cubic feet per second, and in 1983, at 25,900. **\[Ventura County, site 380\]** The county's 2005 flood plan was blunt about why.

> **SOURCE — Flood Mitigation Plan for Ventura County (2005), section 3.4.2:** "the channel has insufficient capacity for the 50- and 100-year flows, leading to levee breaks and extensive storm damage of the year-round agricultural crops."

The public works director says this storm went well past the 100-year event that most flood works are designed for. **\[KCLU 2026\]** That may be right for the rain. At the gauge, though, the flow was no higher than in 1980 or 1983. For anyone holding assets on this plain, the second fact matters more. Three documented failure years since 1980 is not a freak event. It is a frequency.

From space, the break is easy to see. The satellite passed over five days later. Pale bands that were not there on 26 November run through the fields beside the creek, consistent with fresh sand and silt, and the channel itself has turned from green to bare.

![Oxnard Plain and Calleguas Creek, Sentinel-2 true colour, 26 November 2026 (before). Contains modified Copernicus Sentinel-2 data (2026).](/research/ventura-levee-breach/s2_before.png)

![Oxnard Plain and Calleguas Creek, Sentinel-2 true colour, 6 December 2026, five days after the breach. Contains modified Copernicus Sentinel-2 data (2026).](/research/ventura-levee-breach/s2_after.png)

## What the Engine Saw, and What It Threw Away

Our river flood layer comes from the European Commission's Joint Research Centre. It is deliberately undefended: it shows where water would go with no levees at all. Near Las Posas Road and Hueneme Road, where farmers are now counting losses, it shows 61% of the land within two kilometres flooded in a 1-in-10-year event. **\[ClimRisk engine 2026\]**

Next comes the defence layer. We use FLOPROS, the standard global database, which gives California river protection of 1-in-500 years. Its authors say plainly that such figures are often proxies.

> **SOURCE — Scussolini et al. (2016), FLOPROS, abstract:** "The policy layer and the model layer can be considered adequate proxies for actual protection standards included in the design layer..."

One number covers the whole state. It is applied to a farm levee in Camarillo and to the concrete channel of the Los Angeles River alike. It is too generous for both. The county says the first cannot carry a 50-year flow. The second, on its lower reach in Long Beach, was rebuilt to a 133-year design. **\[Los Angeles County Public Works\]**

We checked how far this reaches. Our asset register holds 105 industrial records across the Los Angeles basin and the Oxnard Plain, which merge into 83 separate sites. At 23 of them, the undefended map shows at least 10 centimetres of water in a 1-in-100-year flood. With the default setting, the engine shows no flood loss at any of the 23 until a 1-in-500-year event. **\[ClimRisk engine 2026\]**

![Undefended river flood depth at nine sites in the register. Source: ClimRisk engine; JRC CEMS-GloFAS v2.1.2; Climate TRACE v6 / EPA GHGRP 2023.](/research/ventura-levee-breach/chart_undefended_depth.png)

We have no report of damage at any site in that chart, and we do not suggest there was any.

## What the Setting Is Worth

We took one site, a large greenhouse complex near Camarillo, about 2.5 kilometres west of the creek gauge. The register has no value for it, so we ran the engine per $100 million of assets and changed nothing but the defence standard. All figures are present values of expected flood loss from 2026 to 2050.

At the default of 1-in-500, the mean loss is $0.7 million. The median and the 95th percentile are both zero. At 1-in-50, the mean is $6.8 million and the 95th percentile $29.7 million. At 1-in-25, they are $12.7 million and $41.2 million. At 1-in-10, they are $29.8 million and $67.2 million. **\[ClimRisk engine 2026\]**

![Modelled flood loss per $100m of assets at an Oxnard Plain greenhouse site, by assumed flood protection. Source: ClimRisk engine; JRC; FLOPROS v1.](/research/ventura-levee-breach/chart_defence_sensitivity.png)

The county's own plan puts this reach below 1-in-50. On that evidence, our default understated the mean loss at least nine times over. A lender reading the 95th percentile would have seen a zero.

The same test matters for heavy industry. At the Carson refinery, which we value at $9.1 billion from its capacity, the mean flood loss is $67 million at the default and $212 million at a 133-year standard. The 95th percentile goes from zero to $1.64 billion. **\[ClimRisk engine 2026\]** Those are modelled losses, sensitive to a map cell showing about half a metre of water. They are a reason to check the site, not a forecast.

## One Storm, Three Bills

Three loss figures are now in circulation, and they differ more than tenfold.

Aon's early view was hundreds of millions of dollars of economic loss across Southern California and western Mexico. **\[Business Insurance 2026\]** Ventura County alone is near $900 million. **\[LA Times 2026\]** AccuWeather's preliminary estimate is $8 billion to $12 billion, mostly business interruption and other indirect costs, and it also covers Arizona and southern Nevada. **\[AccuWeather 2026\]**

They measure different things, so none has to be wrong. What they share is that little of the money will come from insurers. Federal flood insurance take-up is below 2% in the affected counties. **\[Marsh Re via Business Insurance 2026\]** The county's Farm Bureau says no viable insurance programme exists for these crop types. **\[Agri-Pulse 2026\]** The farm loss alone is nearly a third of the county's $2.4 billion in annual farm revenue. **\[Agri-Pulse 2026\]**

So the bill moves. It reaches growers first, then their lenders, through operating loans due after a lost winter season. It reaches landowners through fields that cannot be replanted until contamination tests are done. It reaches the county through levees and roads, at more than $83 million so far. **\[LA Times 2026\]** And it reaches buyers, because the Oxnard Plain grows vegetables when other regions cannot. **\[Pacific Coast Business Times 2026\]**

## The Scenario View: Flood Is Not the Biggest Number, But It Is the Wrong One

Carbon still dominates for heavy industry, and California already has a price. The latest auction cleared at $32.88 a tonne. **\[CARB 2026\]** The engine uses the World Bank's April 2026 figure of $29.10, and assumes the plants pay it on about a tenth of their emissions at first because of free allocation.

For the Carson refinery, the mean loss to 2050 is $641 million under NGFS Current Policies (median $553 million, 95th percentile $1.17 billion). Under Delayed Transition it is $1.56 billion (median $1.42 billion, 95th percentile $2.82 billion). Flood is $67 million of either. In the delayed case the carbon bill is $535 million after modelled abatement, or $710 million with emissions unabated, and stranded capital is $956 million. The Haynes power station in Long Beach shows the same order, at a mean of $159 million and $316 million (medians $16 million and $279 million, 95th percentiles $550 million and $724 million). **\[ClimRisk engine 2026\]**

![Mean present value of loss 2026–2050 by component and NGFS scenario, Carson refinery and Haynes power station. Source: ClimRisk engine; NGFS Phase 5; JRC; World Bank.](/research/ventura-levee-breach/chart_engine_ngfs.png)

The defence setting changes that ranking in one case. Under Current Policies, moving Carson from a 500-year to a 133-year standard lifts flood from about a tenth of the total to about a quarter.

## What Investors, Lenders and Operators Should Do

First, ask for the undefended number. Any physical-risk vendor that uses defences has one. If the defended and undefended losses are far apart, the score is a levee rating, not a flood rating.

Second, ask where the protection standard comes from. A figure for a whole state or country is a placeholder. The local flood agency usually knows better, and often publishes it. Ours was a web search away.

Third, for agricultural and real-estate lenders, look at failure history before return periods. A levee that broke in 1980 and 1983 is telling you its standard.

Fourth, for operators behind levees, find out the flow at which your local agency expects trouble and watch that gauge. Calleguas Creek crossed 13,000 cubic feet per second almost two hours before its peak.

## Method and Limitations

River depths are from JRC CEMS-GloFAS global maps v2.1.2, at about 90 metres, averaged within 250 metres of each site. They can overstate as well as understate: KatRisk data put water in the breach area generally below one foot, **\[Insurance Business 2026\]** while water near Las Posas Road was reported about 12 feet deep in places. **\[KCLU 2026\]** Damage uses the JRC industrial curve for North America, which was not built for greenhouses. The engine has no crop-loss function, so it would have missed most of the county's bill even with the right levee setting. The county's capacity statement dates from 2005, and later works may have changed it. We did not inspect any levee. Refinery and power-plant values are benchmarks from capacity. NOAA gauge data are preliminary. Business interruption is not modelled.

## How ClimRisk Measured This

We ran the hazard screen across our asset register from Oxnard to Huntington Beach, then the four-stage Risk Analyst on three sites: physical hazards with flood defences, carbon pricing in force, NGFS Phase 5 scenarios, and a Monte Carlo loss distribution with 3,000 draws and a 7% discount rate. Values are present values for 2026–2050 in US dollars. We then repeated the flood runs with the protection standard set to 133, 100, 50, 25 and 10 years. The satellite scenes are Copernicus Sentinel-2. In Florida our map was wrong. In California the map was right, and we told it not to worry.
