# Calculation methods

All calculations are preliminary planning estimates, not certified engineering designs.

- UPS: required rated kW = load / target utilization; kVA = rated kW / power factor. Check both ratings, redundancy, transient loads and battery autonomy separately.
- Cooling: (IT load + other heat gains) × (1 + reserve fraction). 1 kW ≈ 3412.142 BTU/h. Does not model airflow, humidity, climate or redundancy.
- Energy: average facility kW × operating hours × tariff.
- Import: purchase cost × (1 + combined logistics and clearance allowance) × markup multiplier × (1 + sales VAT rate). This simplified commercial estimate excludes detailed customs valuation, import VAT recovery and tariff classification. All amounts must use the same currency.
- PUE: total facility energy / IT energy, measured over the same period and boundary.
- Rack capacity: floor((available rack units − reserved units) / device units). Check weight, depth, power and cooling separately.
- TCO: initial capital cost + annual operating cost × years; no discounting or inflation.

## Manual verification cases

| Module | Inputs | Expected |
|---|---|---|
| UPS | 10 kW, 0.9 PF, 80% utilization | 12.5 kW, 13.89 kVA |
| Cooling | 10 kW IT, 2 kW other, 20% reserve | 14.4 kW |
| Energy | 10 kW, 720 h, 30 per kWh | 7200 kWh, 216000 currency |
| Import | 10000, 20%, 1.2, 16% | 12000 landed, 14400 net, 16704 gross |
| PUE | 15000, 10000 | 1.5 |
| Rack | 42U, 6U reserved, 2U device | 18 devices |
| TCO | 10000, 2000/year, 5 years | 20000 |

These are expected results for manual testing; they do not constitute a completed automated test run.
