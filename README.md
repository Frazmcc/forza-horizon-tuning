# Tuning Cheat Sheet Workbook Extract (`Tuning Cheat Sheet.xlsx`)

This document is a direct extraction of all non-empty workbook cells from `Tuning Cheat Sheet.xlsx`, plus a plain-English explanation of what the workbook means.

## Workbook Overview

- Workbook: `Tuning Cheat Sheet.xlsx`
- Sheets (4): `Main Sheet`, `Common Upgrades`, `Starter Tuning Settings`, `Tire Compound Rating`

## Plain-English Summary

- The workbook is a Forza Horizon 5 tuning quick-reference with four sheets.
- `Main Sheet` is a navigation/index page with a hyperlink to a full tuning guide and links to three in-workbook topics.
- `Common Upgrades` summarizes common swap/aero/tire/weight patterns by class and race type, plus notes on efficient, neutral, and inefficient upgrade parts.
- `Starter Tuning Settings` is the core baseline-tune table. It gives starting values by class, drivetrain, and use case for alignment, ARBs, springs, ride height, damping, aero, and differential settings. It includes both metric and imperial spring-rate variants.
- `Tire Compound Rating` ranks tire compounds using forward grip, angular grip, dirt grip, and rough penalties (high-speed/rain), with explicit notes that some values are not accurate/unfinished.

## Major Sections and Guidance

1. **Full Tuning Guide link**: a top-level hyperlink to a Google Doc for deeper explanations.
2. **Common Upgrades**: quick build heuristics, e.g., common engine swaps per class/race type, when aero is common/uncommon, common tire compounds, and typical weight reduction choices.
3. **Starter Tuning Settings**: practical baseline tune targets by build archetype (S2 AWD hypercars, S1/S2 supercars, RWD powerbuilds, AWD rally/offroad, FWD, etc.).
4. **Tire Compound Rating**: relative compound behavior guidance to choose grip type vs tradeoffs.

## Extraction Notes / Limitations

- Extraction includes **all non-empty visible cell values** from all sheets.
- Merged-cell ranges are listed for each sheet to preserve layout intent.
- One formula exists (`Main Sheet!A1`) and is preserved verbatim.
- Many rows in each worksheet are blank but still inside formatted ranges (e.g., up to row ~1000); blank rows are omitted for readability.

## Sheet: `Main Sheet`

- Used range: `A1:Z999`
- Merged ranges (4): `A1:C1`, `A4:C4`, `A3:C3`, `A2:C2`

### Non-empty cells

```text
A1='=HYPERLINK("https://docs.google.com/document/d/15RXLp2gUgT9vpQIV0857KrpWZnctGA36RfsnTM-PJ3A","Full Tuning Guide")' | D1='(hover over and click the link)'
A2='Common Upgrades'
A3='Starter Tuning Settings'
A4='Tire Compound Rating'
```

## Sheet: `Common Upgrades`

- Used range: `A1:J1040`
- Merged ranges (5): `F14:H19`, `A21:C25`, `D21:D25`, `F21:H26`, `A14:D19`

### Non-empty cells

```text
A1='Class' | B1='Drive-\ntrain' | C1='Race\nType' | D1='Common Engine Swaps' | E1='No\nAero' | F1='Rear \nAero' | G1='Full\nAero' | H1='Common\nTire Compound' | I1='Common\nWeight\nReduction' | J1='Average HP/KG\nUNFINISHED AND\nNOT ACCURATE'
A2='S2' | B2='Any' | C2='Road' | D2='RV12' | E2='Uncommon' | F2='Uncommon' | G2='Common' | H2='Slick+' | I2='Full' | J2=0.9
A3='S1' | B3='Any' | C3='Road' | D3='RV12 - 8.4L V10' | E3='Uncommon' | F3='Uncommon' | G3='Common' | H3='Rally/Race/Slick' | I3='Full' | J3=0.65
A4='A' | B4='Any' | C4='Road' | D4='3.2L i6 - 6.2L V8' | E4='Uncommon' | F4='Common' | G4='Common' | H4='Rally' | I4='Full' | J4=0.45
A5='B' | B5='Any' | C5='Road' | D5='i4 VVT - 3.2L i6' | E5='Common' | F5='Uncommon' | G5='Common' | H5='Street/Drag/Vintage/WW' | I5='Full/Sport' | J5=0.3
A6='S2' | B6='Any' | C6='Dirt' | D6='RV12' | E6='Uncommon' | F6='Uncommon' | G6='Common' | H6='Offroad' | I6='Full' | J6='1+'
A7='S1' | B7='Any' | C7='Dirt' | D7='6.2/7.2L V8 - RV12' | E7='Uncommon' | F7='Uncommon' | G7='Common' | H7='Offroad' | I7='Full' | J7=1
A8='A' | B8='Any' | C8='Dirt' | D8='3.2L i6 - 6.2L V8 - 8.4L V10' | E8='Common' | F8='Common' | G8='Common' | H8='Offroad' | I8='Full' | J8=0.66
A9='B' | B9='Any' | C9='Dirt' | D9='3.2L i6 - 6.2L V8' | E9='Uncommon' | F9='Common' | G9='Uncommon' | H9='Offroad' | I9='Any' | J9=0.33
A10='S1' | B10='Any' | C10='CC' | D10='7.2L V8' | E10='Common' | F10='Uncommon' | G10='Common' | H10='Offroad' | I10='Full' | J10=1
A11='A' | B11='Any' | C11='CC' | D11='6.2/7.2L V8 - 8.4L V10' | E11='Common' | F11='Uncommon' | G11='Uncommon' | H11='Offroad' | I11='Any' | J11=0.66
A12='B' | B12='Any' | C12='CC' | D12='6.2L V8 - 8.4L V10' | E12='Common' | F12='Common' | G12='Uncommon' | H12='Offroad' | I12='Sport/None' | J12=0.33
A14='Efficient Parts:\nCentrifugal Supercharger\nWidebody Kit (most of them)\nRear Tire Width & Profile\nStreet/Sport Transmission (car dependent)\nDif & Anti-roll Bars' | F14='Neutral Parts:\nRim Style/Size\nTrack Width\nClutch (inefficient for M/C users)\nDriveline\nRace/Rally Suspension\nMost Engine Upgrades'
A21='Small PI Increase:\nLighter Driveline\nLighter Rims\nLighter Flywheel' | D21='Small PI Decrease:\nLarger Rim Size\nHeavier Rims\nMore Gears\nCooling (sometimes)\nRollcage (rarely)' | F21='Inefficient Parts:\nFront Tire Width & Profile\nRace Transmission (if adds PI)\nRace Brakes\nRollcage (except for some offroaders)\nCamshaft (most of the time)\nFlywheel'
```

## Sheet: `Starter Tuning Settings`

- Used range: `A1:W1041`
- Merged ranges (13): `W10:W11`, `D16:E16`, `G16:H16`, `D33:E33`, `J16:K16`, `G33:H33`, `P16:W16`, `A18:C18`, `J33:K33`, `P33:W33`, `W27:W28`, `M33:N33`, `M16:N16`

### Non-empty cells

```text
A1='Class' | B1='Drive-\ntrain' | C1='General Car\n& Race Type' | D1='Front\nCamber' | E1='Rear\nCamber' | F1='Front\nARB' | G1='Rear\nARB' | H1='Front\nSpring' | I1='Rear\nSpring' | J1='Front\nRide\nHeight\n' | K1='Rear\nRide\nHeight\n' | L1='Front\nRe-\nbound\n' | M1='Rear\nRe-\nbound\n' | N1='Front\nBump' | O1='Rear\nBump' | P1='Front\nAero' | Q1='Rear\nAero' | R1='Front\nDif\nAccel\n' | S1='Front\nDif\nDecel\n' | T1='Rear\nDif\nAccel\n' | U1='Rear\nDif\nDecel\n' | V1='Center\nDif' | W1='Notes'
A2='S2' | B2='AWD' | C2='Hyper/ETT' | D2=0 | E2=0 | F2=1 | G2=65 | H2=65 | I2='65+' | J2='Max' | K2='Max-0 to 1' | L2=12 | M2=12 | N2=4 | O2=4 | P2='Max' | Q2='Front' | R2=100 | S2=0 | T2=100 | U2=0 | V2=75 | W2='Rally suspension recommended'
A3='S1-S2' | B3='AWD' | C3='Supercars' | D3=-0.3 | E3=-0.3 | F3=1 | G3=65 | H3=75 | I3='75+' | J3='Max' | K3='Max-0 to 1' | L3=8 | M3=8 | N3=3 | O3='3+' | P3='Max' | Q3='Front -' | R3=100 | S3=0 | T3=100 | U3=0 | V3=75
A4='S1-S2' | B4='RWD' | C4='Supercars' | D4=-0.6 | E4=-0.3 | F4='1 to 10' | G4=65 | H4=75 | I4=75 | J4='Max' | K4='Max-0 to 2' | L4=8 | M4=8 | N4=3 | O4=3 | P4='Max' | Q4='Front to max' | R4='-' | S4='-' | T4=75 | U4=5 | V4='-'
A5='S1-S2' | B5='RWD' | C5='Powerbuilds' | D5=-0.6 | E5=-0.3 | F5='1 to 15' | G5=65 | H5=75 | I5=75 | J5='Max' | K5='Max-0 to 2' | L5=8 | M5=8 | N5=3 | O5=3 | P5='Max' | Q5='Max' | R5='-' | S5='-' | T5=75 | U5=5 | V5='-'
A6='B-A' | B6='RWD' | C6='Powerbuilds' | D6=-1 | E6=-0.5 | F6='1 to 25' | G6='40 to 65' | H6=75 | I6=75 | J6='Max' | K6='Min+' | L6=8 | M6=8 | N6=3 | O6=3 | P6='Max' | Q6='Max' | R6='-' | S6='-' | T6=50 | U6=15 | V6='-'
A7='B-A' | B7='RWD' | C7='Sportcars' | D7=-1 | E7=-0.5 | F7='1 to 10' | G7=65 | H7=75 | I7=75 | J7='Max' | K7='Max-0 to 2' | L7=8 | M7=8 | N7=3 | O7=3 | P7='Max' | Q7='Front' | R7='-' | S7='-' | T7='30 to 60' | U7='10 to 25' | V7='-'
A8='B-A' | B8='AWD' | C8='Sportcars' | D8=-0.5 | E8=-0.5 | F8=1 | G8=65 | H8=75 | I8=75 | J8='Max' | K8='Max-0 to 1' | L8=8 | M8=8 | N8=3 | O8=3 | P8='Max' | Q8='Min' | R8=100 | S8=0 | T8=100 | U8=10 | V8=70 | W8='More centered dif is common'
A9='B-A' | B9='FWD' | C9='Any' | D9=-0.3 | E9=-1.2 | F9=1 | G9=65 | H9='Max' | I9='Max' | J9='Max' | K9='Min' | L9=20 | M9=20 | N9=3.5 | O9=5 | P9='Max' | Q9='Min' | R9='30 to 60' | S9='0 to 30' | T9='-' | U9='-' | V9='-' | W9='Rally suspension recommended'
A10='S1-S2' | B10='AWD' | C10='Any' | D10=0 | E10=0.5 | F10='1 to 65' | G10=65 | H10='Min' | I10='Front' | J10='Max' | K10='Max' | L10=12 | M10=12 | N10=3 | O10=3 | P10='Max' | Q10='Front to Max' | R10=100 | S10='0+' | T10=100 | U10='0+' | V10=65 | W10="Some dirt cars need lots of decel\nSofter ARB's can be viable"
A11='A' | B11='AWD' | C11='Any' | D11=0 | E11=0.5 | F11='10 to 65' | G11=65 | H11='Min' | I11='Front' | J11='Max' | K11='Max' | L11=12 | M11=12 | N11=3 | O11=3 | P11='Max' | Q11='Front to Min' | R11=100 | S11='0+' | T11=100 | U11='0+' | V11=65
A12='A-S1' | B12='AWD' | C12='Rally/Offroader' | D12=0 | E12=0.5 | F12='10 to 65' | G12='10 to 65' | H12='Min' | I12='Front' | J12='Max' | K12='Max' | L12=10 | M12=10 | N12=2 | O12=2 | P12='Max' | Q12='Front - +' | R12=100 | S12='5+' | T12=100 | U12='25+' | V12=60 | W12='50+ Decel on some old SUVs'
A13='A' | B13='AWD' | C13='Older Cars' | D13=0 | E13=0.5 | F13='1 to 65' | G13=65 | H13='Min' | I13='Front' | J13='Max' | K13='Max' | L13='12 to 20' | M13='12 to 20' | N13='3 to 6' | O13='3 to 6' | P13='Max' | Q13='Front to Min' | R13=100 | S13='0+' | T13=100 | U13='0+' | V13=65 | W13='Also cars with bad suspension'
A14='B' | B14='AWD' | C14='Any' | D14=0 | E14=0.5 | F14='1 to 65' | G14=65 | H14='Min' | I14='Front' | J14='Max' | K14='Max' | L14=8 | M14=8 | N14=2 | O14=2 | P14='-' | Q14='Min' | R14=100 | S14='0+' | T14=100 | U14='0+' | V14=65
A15='B-S1' | B15='AWD' | C15='Any' | D15=0 | E15='0 to 1' | F15='1 to 65' | G15='10 to 65' | H15='Min' | I15='Front' | J15='Max' | K15='Max' | L15='8 to 12' | M15='8 to 12' | N15='2 to 4' | O15='2 to 4' | P15='-' | Q15='Min' | R15=100 | S15='5+' | T15=100 | U15='25+' | V15=60 | W15='50+ Decel on some old SUVs'
D16='Road' | G16='Dirt' | J16='Cross Country (CC)' | M16='Dirt / CC' | P16='Common starter values for FH5 tuning - Metric units'
A18='Imperial Conversion:'
A19='S2' | B19='AWD' | C19='Hyper/ETT' | D19=0 | E19=0 | F19=1 | G19=65 | H19=360 | I19='360+' | J19='Max' | K19='Max-0 to 0.4' | L19=12 | M19=12 | N19=4 | O19=4 | P19='Max' | Q19='Front' | R19=100 | S19=0 | T19=100 | U19=0 | V19=75 | W19='Rally suspension recommended'
A20='S1-S2' | B20='AWD' | C20='Supercars' | D20=-0.3 | E20=-0.3 | F20=1 | G20=65 | H20=420 | I20='420+' | J20='Max' | K20='Max-0 to 0.4' | L20=8 | M20=8 | N20=3 | O20='3+' | P20='Max' | Q20='Front -' | R20=100 | S20=0 | T20=100 | U20=0 | V20=75
A21='S1-S2' | B21='RWD' | C21='Supercars' | D21=-0.6 | E21=-0.3 | F21='1 to 10' | G21=65 | H21=420 | I21=420 | J21='Max' | K21='Max-0 to 0.8' | L21=8 | M21=8 | N21=3 | O21=3 | P21='Max' | Q21='Front to max' | R21='-' | S21='-' | T21=75 | U21=5 | V21='-'
A22='S1-S2' | B22='RWD' | C22='Powerbuilds' | D22=-0.6 | E22=-0.3 | F22='1 to 15' | G22=65 | H22=420 | I22=420 | J22='Max' | K22='Max-0 to 0.8' | L22=8 | M22=8 | N22=3 | O22=3 | P22='Max' | Q22='Max' | R22='-' | S22='-' | T22=75 | U22=5 | V22='-'
A23='B-A' | B23='RWD' | C23='Powerbuilds' | D23=-1 | E23=-0.5 | F23='1 to 25' | G23='40 to 65' | H23=420 | I23=420 | J23='Max' | K23='Min+' | L23=8 | M23=8 | N23=3 | O23=3 | P23='Max' | Q23='Max' | R23='-' | S23='-' | T23=50 | U23=15 | V23='-'
A24='B-A' | B24='RWD' | C24='Sportcars' | D24=-1 | E24=-0.5 | F24='1 to 10' | G24=65 | H24=420 | I24=420 | J24='Max' | K24='Max-0 to 0.8' | L24=8 | M24=8 | N24=3 | O24=3 | P24='Max' | Q24='Front' | R24='-' | S24='-' | T24='30 to 60' | U24='10 to 25' | V24='-'
A25='B-A' | B25='AWD' | C25='Sportcars' | D25=-0.5 | E25=-0.5 | F25=1 | G25=65 | H25=420 | I25=420 | J25='Max' | K25='Max-0 to 0.4' | L25=8 | M25=8 | N25=3 | O25=3 | P25='Max' | Q25='Min' | R25=100 | S25=0 | T25=100 | U25=10 | V25=70 | W25='More centered dif is common'
A26='B-A' | B26='FWD' | C26='Any' | D26=-0.3 | E26=-1.2 | F26=1 | G26=65 | H26='Max' | I26='Max' | J26='Max' | K26='Min' | L26=20 | M26=20 | N26=3.5 | O26=5 | P26='Max' | Q26='Min' | R26='30 to 60' | S26='0 to 30' | T26='-' | U26='-' | V26='-' | W26='Rally suspension recommended'
A27='S1-S2' | B27='AWD' | C27='Any' | D27=0 | E27=0.5 | F27='1 to 65' | G27=65 | H27='Min' | I27='Front' | J27='Max' | K27='Max' | L27=12 | M27=12 | N27=3 | O27=3 | P27='Max' | Q27='Front to Max' | R27=100 | S27='0+' | T27=100 | U27='0+' | V27=65 | W27="Some dirt cars need lots of decel\nFeel free to use softer ARB's"
A28='A' | B28='AWD' | C28='Any' | D28=0 | E28=0.5 | F28='10 to 65' | G28=65 | H28='Min' | I28='Front' | J28='Max' | K28='Max' | L28=12 | M28=12 | N28=3 | O28=3 | P28='Max' | Q28='Front to Min' | R28=100 | S28='0+' | T28=100 | U28='0+' | V28=65
A29='A-S1' | B29='AWD' | C29='Rally/Offroader' | D29=0 | E29=0.5 | F29='10 to 65' | G29='10 to 65' | H29='Min' | I29='Front' | J29='Max' | K29='Max' | L29=10 | M29=10 | N29=2 | O29=2 | P29='Max' | Q29='Front - +' | R29=100 | S29='5+' | T29=100 | U29='25+' | V29=60 | W29='50+ Decel on some old SUVs'
A30='A' | B30='AWD' | C30='Older Cars' | D30=0 | E30=0.5 | F30='1 to 65' | G30=65 | H30='Min' | I30='Front' | J30='Max' | K30='Max' | L30='12 to 20' | M30='12 to 20' | N30='3 to 6' | O30='3 to 6' | P30='Max' | Q30='Front to Min' | R30=100 | S30='0+' | T30=100 | U30='0+' | V30=65 | W30='Also cars with bad suspension'
A31='B' | B31='AWD' | C31='Any' | D31=0 | E31=0.5 | F31='1 to 65' | G31=65 | H31='Min' | I31='Front' | J31='Max' | K31='Max' | L31=8 | M31=8 | N31=2 | O31=2 | P31='-' | Q31='Min' | R31=100 | S31='0+' | T31=100 | U31='0+' | V31=65
A32='B-S1' | B32='AWD' | C32='Any' | D32=0 | E32='0 to 1' | F32='1 to 65' | G32='10 to 65' | H32='Min' | I32='Front' | J32='Max' | K32='Max' | L32='8 to 12' | M32='8 to 12' | N32='2 to 4' | O32='2 to 4' | P32='-' | Q32='Min' | R32=100 | S32='5+' | T32=100 | U32='25+' | V32=60 | W32='50+ Decel on some old SUVs'
D33='Road' | G33='Dirt' | J33='Cross Country (CC)' | M33='Dirt / CC' | P33='Common starter values for FH5 tuning - Hillbilly units'
```

## Sheet: `Tire Compound Rating`

- Used range: `A1:G1034`
- Merged ranges (1): `A11:B12`

### Non-empty cells

```text
A1='Tire Compound' | B1='Forward\nGrip' | C1='Angular\nGrip' | D1='Dirt\nGrip' | E1='Highspeed\nPenalty' | F1='Rain\nPenalty' | G1='ax:'
A2='Vintage White Wall (WW)' | B2=11.6 | C2=0 | D2='Bad' | E2='Great?' | F2='Bad'
A3='Drag' | B3=9 | C3=0 | D3='Worst' | E3='Good?' | F3='Worst'
A4='Street' | B4=11.4 | C4=1 | D4='Bad' | E4='Best' | F4='Great'
A5='Vintage Race' | B5=11 | C5=2 | D5='Bad' | E5='Great?' | F5='Bad'
A6='Offroad (CC)' | B6=11.2 | C6=2 | D6='Best' | E6='Bad' | F6='Bad'
A7='Drift' | B7=11.6 | C7=4 | D7='Worst' | E7='Best' | F7='Bad'
A8='Rally' | B8=10.6 | C8=3 | D8='OK' | E8='Great?' | F8='Great'
A9='Semi-Slick (Race)' | B9=10.5 | C9=3.5 | D9='Bad' | E9='Best' | F9='Best'
A10='Regular Slick' | B10=10.6 | C10=5 | D10='Worst' | E10='Best' | F10='Bad'
A11='This is not accurate'
A13='incase you wanted\nto know how bad\nsnow tires are' | B13=12 | C13=1 | D13='Bad' | E13='Bad' | F13='Bad' | G13='best\nsnow\ngrip!!!'
A14='or sport' | B14=11 | C14=2 | D14='Bad' | E14='Best' | F14='Great'
```

