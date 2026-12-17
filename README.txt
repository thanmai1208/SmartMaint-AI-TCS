# SmartMaint AI synthetic manufacturing dataset

All files in this package are synthetic demonstration data generated for the TCS manufacturing hackathon prototype. They are not real TCS or factory operational records.

## Files
- machines.csv: machine master and production line criticality
- spare_parts.csv: spare-part master and machine mapping
- inventory.csv: current stock, supplier lead time, safety stock and ordering constraints
- consumption.csv: 365 days of daily spare-part consumption
- machine_telemetry.csv: daily vibration, temperature and operating hours
- maintenance_history.csv: maintenance events and downtime

## Relationships
- machines.machine_id joins to spare_parts.machine_id and machine_telemetry.machine_id
- spare_parts.part_id joins to inventory.part_id and consumption.part_id
- maintenance_history.machine_id joins to machines.machine_id

## Important
The synthetic records are suitable for demonstrating data pipelines, forecasting experiments, anomaly detection and inventory calculations. Model performance on synthetic data does not establish real-world factory performance. Validate on plant data before operational deployment.
