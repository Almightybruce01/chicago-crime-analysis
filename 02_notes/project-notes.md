# Chicago Crime Trends Analysis

## Project Goal
Analyze how crime has changed across Chicago neighborhoods over the last 5 years and identify areas that are improving or worsening.

## Dataset
Source: Chicago Data Portal  
Dataset: Crimes – 2001 to Present

## Phase 1: Business Question
How have crime trends changed across Chicago neighborhoods over the past 5 years?

Supporting Questions:
- Which neighborhoods improved the most?
- Which worsened the most?
- Which crime types drive these changes?
## Initial Data Review
- Observed missing values in: 
Row 4 has no location

- Columns that may not be needed:
There are x and y coordinates, longitiude and latitude, Block.
I believe there is too many types of location
- Columns needing clarification:
IUCR stands for
Some IUCR numbers have a letter at the end.

## Data Understanding

(Delete the questions after answering them for each field below)
What it represents
Why it matters to the goal
Any assumptions or confusion

Column: Date
Meaning: When the crime occurred
Notes: Appears to include time; may need separation later

# ID
# Case Number
# Date
# Block
# IUCR
# Primary Type
# Description
# Location Description
# Arrest
# Domestic              
# Beat
# District
# Ward
# Community Area
# FBI Code
# X Coordinate
# Y Coordinate
# Year
# Updated On
# Latitude
# Longitude
# Location


## Data Quality Assessment – Load Validation
- Initial import duplicated records due to multiple CSV imports.
- Table was dropped and data reloaded once to ensure correct row counts.
- Post-validation confirmed total rows equal distinct IDs.

## Data Profiling

## Data Profiling Findings
- Total rows: 222177
- Date range: 01/01/2025 - 12/09/2025
- Missing community areas: 2
- Top crime types: Theft, Battery, Criminal Damage, Assault, Motor Vehicle Theft.


- Arrest value consistency
"false"	186823
"true"	35354

## Data Load Reset
- Dropped and recreated crimes_raw table
- Re-imported CSV once
- Verified row counts after load



## Data Profiling Summary
- Total records: 1196193
- Date range: "01/01/2021 01:00:00 AM"	"12/31/2024 12:58:00 PM"
- Years covered: 
"2021"	209622
"2022"	239961
"2023"	263209
"2024"	258861
"2025"	224540

- Missing community areas: 81
- Top crime categories:

"THEFT"	265950
"BATTERY"	212465
"CRIMINAL DAMAGE"	135822
"ASSAULT"	107892
"MOTOR VEHICLE THEFT"	99288
"DECEPTIVE PRACTICE"	82224
"OTHER OFFENSE"	77298
"ROBBERY"	42649
"WEAPONS VIOLATION"	39464
"BURGLARY"	39288
"NARCOTICS"	28756
"CRIMINAL TRESPASS"	22341
"OFFENSE INVOLVING CHILDREN"	8754
"CRIMINAL SEXUAL ASSAULT"	7991
"SEX OFFENSE"	6202
"PUBLIC PEACE VIOLATION"	4167
"HOMICIDE"	3185
"INTERFERENCE WITH PUBLIC OFFICER"	2866
"STALKING"	2408
"ARSON"	2302
"PROSTITUTION"	1082
"CONCEALED CARRY LICENSE VIOLATION"	1015
"LIQUOR LAW VIOLATION"	956
"INTIMIDATION"	838
"KIDNAPPING"	524
"OBSCENITY"	250
"GAMBLING"	72
"HUMAN TRAFFICKING"	66
"PUBLIC INDECENCY"	34
"OTHER NARCOTIC VIOLATION"	26
"NON-CRIMINAL"	18





## Data Cleaning Decisions
- Filtered to records with valid community_area
- Filtered to years 2019–present
- Justification: trend analysis requires consistent geography and time window

## Data Cleaning Summary
- Raw records: 1,196,193
- Clean records: 1,196,112
- Records removed: 81
- Removal reason: Missing community_area (cannot assign to neighborhood)
- Cleaning rule applied:
  WHERE community_area IS NOT NULL AND year >= 2019


-Community Area -Year -Total Crime 

"1"	"2021"	3391
"1"	"2022"	4060
"1"	"2023"	4646
"1"	"2024"	4344
"1"	"2025"	3551
"10"	"2021"	1203
"10"	"2022"	1275
"10"	"2023"	1282
"10"	"2024"	1267
"10"	"2025"	1057
"11"	"2021"	846
"11"	"2022"	1084
"11"	"2023"	1146
"11"	"2024"	1050
"11"	"2025"	841
"12"	"2021"	480
"12"	"2022"	618
"12"	"2023"	538
"12"	"2024"	542
"12"	"2025"	396
"13"	"2021"	705
"13"	"2022"	994
"13"	"2023"	932
"13"	"2024"	1045
"13"	"2025"	944
"14"	"2021"	1870
"14"	"2022"	2197
"14"	"2023"	2571
"14"	"2024"	2475
"14"	"2025"	2206
"15"	"2021"	2548
"15"	"2022"	3032
"15"	"2023"	3540
"15"	"2024"	3211
"15"	"2025"	2853
"16"	"2021"	2238
"16"	"2022"	2618
"16"	"2023"	2832
"16"	"2024"	2715
"16"	"2025"	2204
"17"	"2021"	1539
"17"	"2022"	1622
"17"	"2023"	1776
"17"	"2024"	1710
"17"	"2025"	1326
"18"	"2021"	519
"18"	"2022"	666
"18"	"2023"	713
"18"	"2024"	670
"18"	"2025"	625
"19"	"2021"	3658
"19"	"2022"	4112
"19"	"2023"	4979
"19"	"2024"	4711
"19"	"2025"	3725
"2"	"2021"	3019
"2"	"2022"	3974
"2"	"2023"	4024
"2"	"2024"	3772
"2"	"2025"	3082
"20"	"2021"	1274
"20"	"2022"	1325
"20"	"2023"	1622
"20"	"2024"	1463
"20"	"2025"	1091
"21"	"2021"	1601
"21"	"2022"	1998
"21"	"2023"	2224
"21"	"2024"	2414
"21"	"2025"	2054
"22"	"2021"	3626
"22"	"2022"	4121
"22"	"2023"	5248
"22"	"2024"	5454
"22"	"2025"	4268
"23"	"2021"	6125
"23"	"2022"	6153
"23"	"2023"	6988
"23"	"2024"	7043
"23"	"2025"	5847
"24"	"2021"	5669
"24"	"2022"	7256
"24"	"2023"	8019
"24"	"2024"	8000
"24"	"2025"	6520
"25"	"2021"	11754
"25"	"2022"	12288
"25"	"2023"	12690
"25"	"2024"	12950
"25"	"2025"	11229
"26"	"2021"	4353
"26"	"2022"	4025
"26"	"2023"	4010
"26"	"2024"	3773
"26"	"2025"	3166
"27"	"2021"	3755
"27"	"2022"	3804
"27"	"2023"	4234
"27"	"2024"	3865
"27"	"2025"	3604
"28"	"2021"	6960
"28"	"2022"	9531
"28"	"2023"	10415
"28"	"2024"	10956
"28"	"2025"	9783
"29"	"2021"	6694
"29"	"2022"	6775
"29"	"2023"	7147
"29"	"2024"	6604
"29"	"2025"	6117
"3"	"2021"	3225
"3"	"2022"	3885
"3"	"2023"	4612
"3"	"2024"	4496
"3"	"2025"	3958
"30"	"2021"	3341
"30"	"2022"	3847
"30"	"2023"	4444
"30"	"2024"	4268
"30"	"2025"	3513
"31"	"2021"	2228
"31"	"2022"	2865
"31"	"2023"	3076
"31"	"2024"	3172
"31"	"2025"	2517
"32"	"2021"	5608
"32"	"2022"	8064
"32"	"2023"	8803
"32"	"2024"	9322
"32"	"2025"	8167
"33"	"2021"	1842
"33"	"2022"	2529
"33"	"2023"	2721
"33"	"2024"	2737
"33"	"2025"	2290
"34"	"2021"	930
"34"	"2022"	1153
"34"	"2023"	1148
"34"	"2024"	1102
"34"	"2025"	1086
"35"	"2021"	2285
"35"	"2022"	2798
"35"	"2023"	3177
"35"	"2024"	2896
"35"	"2025"	2728
"36"	"2021"	593
"36"	"2022"	762
"36"	"2023"	982
"36"	"2024"	882
"36"	"2025"	749
"37"	"2021"	561
"37"	"2022"	646
"37"	"2023"	726
"37"	"2024"	705
"37"	"2025"	650
"38"	"2021"	2814
"38"	"2022"	3436
"38"	"2023"	3844
"38"	"2024"	3818
"38"	"2025"	3169
"39"	"2021"	1328
"39"	"2022"	1827
"39"	"2023"	2066
"39"	"2024"	2095
"39"	"2025"	1928
"4"	"2021"	1704
"4"	"2022"	2023
"4"	"2023"	2217
"4"	"2024"	2028
"4"	"2025"	1805
"40"	"2021"	1966
"40"	"2022"	2249
"40"	"2023"	2586
"40"	"2024"	2456
"40"	"2025"	2295
"41"	"2021"	1721
"41"	"2022"	2136
"41"	"2023"	2462
"41"	"2024"	2421
"41"	"2025"	2399
"42"	"2021"	2880
"42"	"2022"	3249
"42"	"2023"	3731
"42"	"2024"	3797
"42"	"2025"	3485
"43"	"2021"	7479
"43"	"2022"	8335
"43"	"2023"	8787
"43"	"2024"	8509
"43"	"2025"	7668
"44"	"2021"	5375
"44"	"2022"	6081
"44"	"2023"	6382
"44"	"2024"	5858
"44"	"2025"	5075
"45"	"2021"	1133
"45"	"2022"	1180
"45"	"2023"	1199
"45"	"2024"	1125
"45"	"2025"	982
"46"	"2021"	3704
"46"	"2022"	4406
"46"	"2023"	4384
"46"	"2024"	3912
"46"	"2025"	3525
"47"	"2021"	329
"47"	"2022"	350
"47"	"2023"	342
"47"	"2024"	294
"47"	"2025"	239
"48"	"2021"	1330
"48"	"2022"	1337
"48"	"2023"	1542
"48"	"2024"	1344
"48"	"2025"	1264
"49"	"2021"	5421
"49"	"2022"	5957
"49"	"2023"	6109
"49"	"2024"	5633
"49"	"2025"	5013
"5"	"2021"	1028
"5"	"2022"	1381
"5"	"2023"	1497
"5"	"2024"	1383
"5"	"2025"	1144
"50"	"2021"	938
"50"	"2022"	958
"50"	"2023"	1098
"50"	"2024"	1122
"50"	"2025"	1034
"51"	"2021"	1468
"51"	"2022"	1780
"51"	"2023"	2067
"51"	"2024"	1890
"51"	"2025"	1755
"52"	"2021"	1016
"52"	"2022"	1165
"52"	"2023"	1476
"52"	"2024"	1300
"52"	"2025"	1333
"53"	"2021"	3559
"53"	"2022"	3403
"53"	"2023"	3608
"53"	"2024"	3702
"53"	"2025"	3094
"54"	"2021"	1125
"54"	"2022"	1273
"54"	"2023"	1286
"54"	"2024"	1186
"54"	"2025"	1026
"55"	"2021"	618
"55"	"2022"	618
"55"	"2023"	773
"55"	"2024"	802
"55"	"2025"	731
"56"	"2021"	1571
"56"	"2022"	1953
"56"	"2023"	2287
"56"	"2024"	2406
"56"	"2025"	1930
"57"	"2021"	677
"57"	"2022"	1006
"57"	"2023"	1028
"57"	"2024"	1117
"57"	"2025"	1040
"58"	"2021"	1803
"58"	"2022"	2116
"58"	"2023"	2312
"58"	"2024"	2241
"58"	"2025"	1857
"59"	"2021"	716
"59"	"2022"	873
"59"	"2023"	970
"59"	"2024"	1024
"59"	"2025"	884
"6"	"2021"	4771
"6"	"2022"	5873
"6"	"2023"	6567
"6"	"2024"	6820
"6"	"2025"	5694
"60"	"2021"	1279
"60"	"2022"	1562
"60"	"2023"	1629
"60"	"2024"	1644
"60"	"2025"	1620
"61"	"2021"	3552
"61"	"2022"	3807
"61"	"2023"	4442
"61"	"2024"	4101
"61"	"2025"	3390
"62"	"2021"	705
"62"	"2022"	876
"62"	"2023"	1069
"62"	"2024"	1056
"62"	"2025"	882
"63"	"2021"	1704
"63"	"2022"	1968
"63"	"2023"	2377
"63"	"2024"	2504
"63"	"2025"	2102
"64"	"2021"	938
"64"	"2022"	1008
"64"	"2023"	1248
"64"	"2024"	1096
"64"	"2025"	985
"65"	"2021"	1272
"65"	"2022"	1615
"65"	"2023"	1860
"65"	"2024"	1995
"65"	"2025"	1633
"66"	"2021"	4646
"66"	"2022"	4843
"66"	"2023"	5279
"66"	"2024"	5311
"66"	"2025"	4467
"67"	"2021"	4990
"67"	"2022"	4773
"67"	"2023"	4806
"67"	"2024"	4643
"67"	"2025"	4038
"68"	"2021"	4768
"68"	"2022"	4745
"68"	"2023"	5107
"68"	"2024"	5221
"68"	"2025"	4715
"69"	"2021"	5663
"69"	"2022"	5970
"69"	"2023"	6757
"69"	"2024"	6510
"69"	"2025"	5796
"7"	"2021"	3017
"7"	"2022"	3553
"7"	"2023"	3936
"7"	"2024"	4310
"7"	"2025"	3674
"70"	"2021"	1817
"70"	"2022"	2001
"70"	"2023"	2434
"70"	"2024"	2422
"70"	"2025"	1883
"71"	"2021"	6076
"71"	"2022"	6315
"71"	"2023"	6880
"71"	"2024"	6638
"71"	"2025"	5760
"72"	"2021"	804
"72"	"2022"	900
"72"	"2023"	1017
"72"	"2024"	914
"72"	"2025"	936
"73"	"2021"	2571
"73"	"2022"	2942
"73"	"2023"	3245
"73"	"2024"	3069
"73"	"2025"	2671
"74"	"2021"	507
"74"	"2022"	540
"74"	"2023"	547
"74"	"2024"	548
"74"	"2025"	498
"75"	"2021"	1767
"75"	"2022"	1781
"75"	"2023"	1969
"75"	"2024"	2011
"75"	"2025"	1759
"76"	"2021"	1464
"76"	"2022"	1847
"76"	"2023"	1880
"76"	"2024"	1699
"76"	"2025"	1602
"77"	"2021"	2476
"77"	"2022"	2900
"77"	"2023"	3349
"77"	"2024"	3568
"77"	"2025"	2856
"8"	"2021"	8404
"8"	"2022"	10643
"8"	"2023"	11187
"8"	"2024"	11422
"8"	"2025"	10500
"9"	"2021"	248
"9"	"2022"	303
"9"	"2023"	294
"9"	"2024"	282
"9"	"2025"	255


## Analysis Findings

### Overall Trends
- Total crime increased from 2021 to 2024, then declined in 2025.
- Most community areas followed a similar rise-and-fall pattern.

### High-Crime Areas
- The top 10 community areas consistently accounted for a disproportionate share of total crime.
- These areas showed sharper increases during peak years.

### Improving Areas
- Some communities show a steady decline after 2023.
- These areas may reflect effective policing or demographic shifts.

### Worsening Areas
- A few communities continued rising even when citywide crime declined.




## Final Insights

- Crime increased across most community areas between 2021 and 2024.
- A decline is visible in 2025, suggesting a possible post-peak correction.
- The top 10 community areas consistently account for the highest crime volumes.
- Trends are not uniform, indicating localized factors affect crime levels.
