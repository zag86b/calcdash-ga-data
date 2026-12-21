# Economy dashboard source health

Checked 2026-12-21T12:25:30.520Z · feed fetched 2026-12-21T12:25:27.893Z · 41/55 indicators OK.

| Indicator | Source | Down 24h+ | Error |
| --- | --- | --- | --- |
| us_cpi (CPI inflation) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CPIAUCSL&cosd=2020-12-21 |
| us_gdp (GDP growth (annualised)) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=A191RL1Q225SBEA&cosd=2020-12-21 |
| us_production (Industrial production) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=INDPRO&cosd=2020-12-21 |
| us_sentiment (Consumer sentiment) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=UMCSENT&cosd=2020-12-21 |
| us_unemployment (Unemployment rate) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=UNRATE&cosd=2020-12-21 |
| us_payrolls (Jobs added (payrolls)) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=PAYEMS&cosd=2020-12-21 |
| us_wages (Average hourly earnings) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CES0500000003&cosd=2020-12-21 |
| us_fed_rate (Fed funds rate (upper)) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=DFEDTARU&cosd=2020-12-21 |
| us_treasury10 (10-year Treasury yield) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS10&cosd=2020-12-21 |
| us_mortgage30 (30-year fixed mortgage rate) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=MORTGAGE30US&cosd=2020-12-21 |
| us_house_prices (House price growth) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CSUSHPINSA&cosd=2020-12-21 |
| us_housing_starts (Housing starts) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=HOUST&cosd=2020-12-21 |
| us_gasoline (Petrol at the pump) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=GASREGW&cosd=2020-12-21 |
| us_debt (Federal debt) | FRED | **yes** | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=GFDEGDQ188S&cosd=2020-12-21 |

A source failing two days running usually means its series code or file format changed: fix it in `api/_lib/economy-core.js`.
