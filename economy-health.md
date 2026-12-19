# Economy dashboard source health

Checked 2026-12-19T10:22:42.587Z · feed fetched 2026-12-19T10:22:39.881Z · 41/55 indicators OK.

| Indicator | Source | Down 24h+ | Error |
| --- | --- | --- | --- |
| us_cpi (CPI inflation) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CPIAUCSL&cosd=2020-12-19 |
| us_gdp (GDP growth (annualised)) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=A191RL1Q225SBEA&cosd=2020-12-19 |
| us_production (Industrial production) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=INDPRO&cosd=2020-12-19 |
| us_sentiment (Consumer sentiment) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=UMCSENT&cosd=2020-12-19 |
| us_unemployment (Unemployment rate) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=UNRATE&cosd=2020-12-19 |
| us_payrolls (Jobs added (payrolls)) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=PAYEMS&cosd=2020-12-19 |
| us_wages (Average hourly earnings) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CES0500000003&cosd=2020-12-19 |
| us_fed_rate (Fed funds rate (upper)) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=DFEDTARU&cosd=2020-12-19 |
| us_treasury10 (10-year Treasury yield) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=DGS10&cosd=2020-12-19 |
| us_mortgage30 (30-year fixed mortgage rate) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=MORTGAGE30US&cosd=2020-12-19 |
| us_house_prices (House price growth) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=CSUSHPINSA&cosd=2020-12-19 |
| us_housing_starts (Housing starts) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=HOUST&cosd=2020-12-19 |
| us_gasoline (Petrol at the pump) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=GASREGW&cosd=2020-12-19 |
| us_debt (Federal debt) | FRED | no | HTTP 403 for https://fred.stlouisfed.org/graph/fredgraph.csv?id=GFDEGDQ188S&cosd=2020-12-19 |

A source failing two days running usually means its series code or file format changed: fix it in `api/_lib/economy-core.js`.
