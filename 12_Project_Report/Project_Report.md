# Pre-Construction Cost Estimation & Construction Planning of a G+3 Institutional Building in Mumbai

**Final corrected self-developed pre-construction estimation and planning case study**

## Executive summary
The locked project is a 30 m × 24 m RCC institutional building with four levels and **2,880 m²** built-up area. After audit, the corrected preliminary RCC quantity is **791.05 m³**, masonry is **529.48 m³**, reinforcement procurement is **82.01 t**, and the recalculated base project cost is **₹46,172,029** including 8% overheads and 5% contingency. Cost is **₹16,032/m²** or **₹1,489/sq.ft**. Dependency-calculated duration is **207 days**.

## 1. Project objectives and scope
The package demonstrates geometry-based quantity takeoff, element-level RCC and reinforcement estimation, wall/opening schedules, detailed budgetary rate analysis, BOQ, dependency-based scheduling, productivity-linked resources and component sensitivity. It is a self-developed case study and does not represent an executed construction project.

## 2. Building configuration
Footprint 30 m × 24 m; floor plate 720 m²; G+3/four levels; 3.6 m floor-to-floor; 6 m × 6 m grid; 6 grid lines along 30 m and 5 along 24 m; 30 column intersections. Conceptual drawings remain in `01_Architectural_Drawings/`.

## 3. Structural and measurement conventions
Columns are measured for full storey height: 30 × 4 × 0.45 × 0.45 × 3.6 = 87.48 m³. Beams use clear spans between column faces: clear span = 6 − 0.225 − 0.225 = 5.55 m; longitudinal = 5 gridlines × 5 spans × 5.55 = 138.75 m; transverse = 6 × 4 × 5.55 = 133.20 m; total = **271.95 m/floor**. This avoids beam-column junction overlap. Footings use 2.0 × 2.0 × 0.45 m; excavation uses 2.4 × 2.4 × 1.8 m because 0.20 m working space is allowed on each side.

## 4. Slab and stair audit
Ground slab area is 720 m². Each of the three upper slabs deducts two 3.0 m × 6.0 m stair openings, giving 684 m² per upper slab. Slab concrete is **415.80 m³**. The staircase is calculated from [ESTIMATION ASSUMPTION] geometry: two cores, four transitions, two flights per transition, ten risers/flight, 180 mm rise, 300 mm tread, 1.5 m flight width, 150 mm waist and 3.0 m × 1.5 m landings. Result: **50.21 m³**.

## 5. Masonry and openings
External gross wall area is 2(30+24)×3.6×4 = 1555.2 m². A door/window schedule totals 167.40 m² of openings, giving external net wall area 1387.80 m² and external masonry 319.19 m³ at 230 mm. Internal walls are scheduled by partition type and netted for an explicit internal opening assumption. Parapets are added separately. Net masonry totals **529.48 m³**. AAC procurement is calculated as net masonry volume ÷ 0.001725 m³/block × 1.05 = **322,292 blocks**, based on an assumed 230×100×75 mm block.

## 6. Finishes and materials
Internal plaster is two faces of net internal wall area; external plaster is one external face; ceiling paint is separate. Flooring is **2772.0 m²**, excluding upper stair openings. Waterproofing is **864.0 m²** comprising terrace, wet areas and upturns. Material planning uses stated factors: cement 6,518 bags, fine aggregate 356.0 t, coarse aggregate 711.9 t, tiles 2910.6 m², paint 2215.5 L. These are [ESTIMATION ASSUMPTION] factors, not laboratory mix design or vendor data.

## 7. BBS and steel reconciliation
The BBS remains representative and is not presented as a complete reinforcement schedule. The element-level estimate uses planning factors: footings 80, columns 150, beams 140, plinth beams 120, slabs 75 and stairs 120 kg/m³. Base steel is **79,617 kg**; a 3% procurement/detailing allowance gives **82,005 kg**. Overall steel intensity is **103.7 kg/m³ RCC**. The reconciliation file explicitly separates BBS representation from total estimated reinforcement.

## 8. Detailed rate analysis
Major rates are built from material, labour, equipment, transport, wastage, overhead and other/loss components. The source status is **[ASSUMED RATE — VERIFY CURRENT MUMBAI MARKET]**. CPWD DSR 2023 is cited as a benchmark/reference context; no unverified item number is claimed. Replace assumed rates with the applicable Mumbai SOR or quotations before commercial use.

## 9. BOQ and cost summary
Direct cost is **₹40,716,075**. Overheads are **8% of direct cost = ₹3,257,286**. Subtotal is **₹43,973,361**. Contingency is **5% of subtotal = ₹2,198,668**. Final base estimate is **₹46,172,029**. All BOQ amounts are quantity × rate in the corrected BOQ CSV and workbook.

## 10. Schedule and critical path
The forward-pass schedule calculates **207 days**. Critical path: **1-2-3-4-5-9-11-13-17**. It is the chain of mobilization → preparation → excavation/PCC → foundations → ground frame → masonry → plaster → flooring → testing/completion. Masonry, MEP, waterproofing, doors, painting and external works overlap only after their stated predecessors.

## 11. Resource planning
Resource demand is linked to quantity/productivity assumptions. For example, masonry labour-days = masonry volume ÷ 1.2 m³ per crew-day; plaster labour-days = plaster area ÷ 18 m² per crew-day; reinforcement labour-days = steel tonnes ÷ 0.18 t per crew-day. These are [ESTIMATION ASSUMPTION] planning factors, not measured site productivity.

## 12. Sensitivity, risk and QC
Sensitivity changes only affected components: steel affects steel cost, cement affects cement planning component, labour affects labour component, duration affects time-dependent overheads, and area scales quantity-driven packages. Risks include steel/cement volatility, monsoon, design changes, quantity variation, transport and labour availability. QC checks cover excavation, PCC, reinforcement, formwork, concrete, masonry, plaster, waterproofing, flooring and painting. Use current applicable IS 456, IS 875, IS 1786 and project specifications without inventing clause references.

## 13. Limitations and final recommendation
No soil report, structural analysis, IFC drawings, MEP design, sanctioned plan, quotations or site measurements were available. Stair geometry, wall layouts, productivity, rates and material factors are assumptions. The project is suitable as an auditable academic portfolio case study only. Before commercial use, replace assumptions with approved design documents, current Mumbai rates, geotechnical information, detailed schedules and engineer review.

## References
CPWD DSR index: https://cpwd.gov.in/AllCirculars.aspx?Type=36  
BIS IS 456 record: https://lims.bis.gov.in/home/search_is_number/?is_number__doc_no=456  
BIS IS 875 record: https://standardsbis.bsbedge.com/BIS_SearchStandard.aspx?Standard_Number=IS+875&id=0
