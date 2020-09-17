# Output schema
```
cuebiq
├── cuebiq_mobility
│   └── <version>
│       └── [cuebiq_mobility.csv]
├── cuebiq_daily
│   └── <version>
│       └── cuebiq_daily.zip
├── cuebiq_travelers
│   └── <version>
│       └── cuebiq_travelers.csv
```
1. [cuebiq/cuebiq_mobility/latest/cuebiq_mobility.csv](https://github.com/MODA-NYC/db-recovery-data-partnership/wiki/_new#cuebiqcuebiq_mobilitylatestcuebiq_mobilitycsv)
2. [cuebiq/cuebiq_daily/latest/cuebiq_daily.zip](https://github.com/MODA-NYC/db-recovery-data-partnership/wiki/_new#cuebiqcuebiq_dailylatestcuebiq_dailyzip)
3. [cuebiq/cuebiq_travelers/latest/cuebiq_travelers.csv](https://github.com/MODA-NYC/db-recovery-data-partnership/wiki/_new#cuebiqcuebiq_travelerslatestcuebiq_travelerscsv)

### `cuebiq/cuebiq_mobility/latest/cuebiq_mobility.csv`
What is currently on sharepoint
| Input field name | Data Type   | Output field name | Output example |
|------------------|-------------|-------------------|----------------|
|  reference_date     | `YYYY-MM-DD` | date         | 2020-06-20    |
|   week_name   | `IYYY-IW` | year_week         |   2020-31    |
|  county_name      | `text` | borough         |   BX   |
|  county_name      | `int` | borocode         |   1   |
|  census_block_group_id    | `int` | cbg2010       |  360050004002    |
|  mobility_index     | `numeric` | mobility_index       | 3.78327867     |
|  weight     | `numeric` | weight         |   4.8801   |

### `cuebiq/cuebiq_daily/latest/cuebiq_daily.zip`
| Input field name | Data Type   | Output field name | Output example |
|------------------|-------------|-------------------|----------------|
|  reference_date    | `YYYY-MM-DD` | date         | 2020-06-20   |
|   -   | `IYYY-IW` | year_week         |   2020-31    |
|   market_area_code   | `int` | market_area_code         |    501  |
|  market_area    | `text` | market_area         |  New York (NY)    |
|  sector       | `text` | sector      |   Automotive   |
|  vertical     | `text` | vertical   |  Car Brands    |
|   brand   | `text` | brand       |   Lexus   |
|   naics6_code    | `numeric` | naics6_code      |   444130   |
|   roll_avg_7days_cvi      | `numeric` | roll_avg_7days_cvi        |   1.5344   |
|  ly_avg_7days_cvi      | `numeric` | ly_avg_7days_cvi        |   1.4097   |
|   roll_avg_7days_cvi_per_store    | `numeric` | roll_avg_7days_cvi_per_store       |   0.1096   |
|   ly_avg_7days_cvi_per_store   | `numeric` | ly_avg_7days_cvi_per_store       |  0.0939    |

<details> 
<summary> cuebiq_weekly is discontinued </summary>

**Visit Index Data**
Formally cuebiq_weekly_visits
| Input field name | Data Type   | Output field name | Output example |
|------------------|-------------|-------------------|----------------|
| week_label       | `YYYY-MM-DD` | date       |   2020-07-27   |
|  visit_week_cd       | `IYYY-IW` | year_week        |   2020-31   |
|  market_area_code    | `int` | market_area_code      |   501   |
| market_area     | `text` | market_area      |  New York (NY)    |
| brand         | `text` | brand       |   Lexus   |
| vertical      | `text` | vertical   |  Car Brands    |
|  sector        | `text` | sector      |   Automotive   |
| cvi        | `numeric` | cvi      |   0.1223   |
|  cvi_per_store     | `numeric` | cvi_per_store       |    0.0083  |

</details> 

### `cuebiq/cuebiq_travelers/latest/cuebiq_travelers.csv`

| Input field name | Data Type   | Output field name | Output example |
|------------------|-------------|-------------------|----------------|
| reference_date     | `timestamp` | date         | 2020-06-20     |
|  county_code    | `text` | fips_county |   36001   |
|  county_name     | `text` | county | Albany |
|  origin_state    | `text` | origin_state | Alabama |
| last_14_days_travelers     | `int` | last_14_days_travelers |    141  |
| last_14_days_travelers_sip     | `int` | last_14_days_travelers_sip |    41  |
| last_14_days_travelers_not_sip     | `int` | last_14_days_travelers_not_sip      |    100  |
|  travelers_not_sip_daily_miles    | `int` | travelers_not_sip_daily_miles     |  16    |

# Use cases

1) Times used Cuebiq data
https://www.nytimes.com/interactive/2020/08/18/business/economy/coronavirus-economic-recovery-states.html?smid=em-share

https://www.cuebiq.com/visitation-insights-switchers/

# Resources
https://help.cuebiq.com/hc/en-us/articles/360041350092-Cuebiq-Mobility-Visit-Index-Feed-Specs#h_f7587488-0205-49a8-b418-bc24ecc0b9b9
https://www.cuebiq.com/adventures-of-clara/