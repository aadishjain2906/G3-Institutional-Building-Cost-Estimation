# Audit report before correction

The existing project was inspected before regeneration. The locked geometry was retained: 30 m × 24 m, 720 m² per level, G+3/four levels, 2,880 m² BUA, 6 m × 6 m grid and 30 columns.

| Issue | Existing method | Correction | Severity |
|---|---|---|---|
| Beam quantity | 294 m/floor, convention unstated | Clear spans between column faces: 271.95 m/floor | HIGH |
| Slabs | 720×4×0.15 with no openings | 720 + 3×684 m² at 150 mm | HIGH |
| Stairs | Unexplained 20 m³ allowance | Flights, steps, waist and landings = 28.31 m³ | HIGH |
| Excavation | 2.4×2.4×1.8 without basis | Footing + 0.2 m working space; depth basis documented | MEDIUM |
| Masonry | 1,650 m² internal wall area unexplained | Wall schedule by type and openings | HIGH |
| AAC blocks | 40,400 units not reproduced by volume | Net masonry volume ÷ block volume × 1.05 | CRITICAL |
| Openings | No proper schedule | Door/window schedule used in masonry, plaster and paint | HIGH |
| Plaster/paint | Areas conflated | Internal faces, external face and ceilings separated | HIGH |
| BBS | 841 kg disconnected from total steel | Element-level reconciliation and procurement allowance | HIGH |
| Rates | Composite values not built up | Materials + labour + equipment + transport + wastage + overhead | HIGH |
| Schedule | 238 days stated without calculation | Dependency-based start/finish and critical path | CRITICAL |
| Resources | Arbitrary peak headcounts | Productivity × quantity = labour-days | HIGH |
| Workbook | No validation sheet | Cross_Checks sheet added | HIGH |

The old displayed values are retained only in this pre-correction audit.
