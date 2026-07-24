# JMeter Parameterization Assignment

## Objective
Demonstrate Parameterization in Apache JMeter using CSV Data Set Config and OpenWeatherMap API.

## Technologies Used
- Apache JMeter 5.6.3
- OpenWeatherMap API
- CSV Data Set Config
- HTTP Request Defaults
- HTTP Header Manager
- Response Assertion
- JSON Assertion
- Debug Sampler

## Project Structure

```
JMeter-Parameterization-Assignment
├── HTMLReport
├── Results
├── Screenshots
├── TestData
└── TestPlan
```

## Test Data

The CSV file contains:

- City
- Country
- API Key
- City ID

Each virtual user reads one row from the CSV file.

## Steps Performed

1. Created Test Plan
2. Added Thread Group
3. Added CSV Data Set Config
4. Configured HTTP Request Defaults
5. Created Weather By City request
6. Created Weather By ID request
7. Added HTTP Header Manager
8. Added Response Assertion
9. Added JSON Assertion
10. Added Debug Sampler
11. Added View Results Tree
12. Added Summary Report
13. Added Aggregate Report
14. Generated HTML Dashboard

## Outcome

Parameterization was successfully implemented using CSV Data Set Config. Multiple requests executed using different input values from the CSV file, and an HTML Dashboard report was generated.           
