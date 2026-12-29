# Centrifugal Pump Design

A free web tool that designs centrifugal pump systems. Enter your data, and it sizes the pump, picks the best arrangement and draws the hydraulic profile of the line.

**[Open the tool](https://mahmoudsalah113322-create.github.io/centrifugal-pump-design/)**

![Screenshot of the tool](screenshot.png)

## What it does

- **Pump selection:** type, stages, speed, impeller size, motor and NPSH margin, with a labelled drawing of the pump
- **Arrangement:** compares single, parallel and series pumps by life-cycle cost
- **Operating cases:** checks the pump at normal, lowest, hottest and coldest conditions and at other tank levels
- **Minimum flow:** estimates the lowest safe flow and sizes the bypass
- **Design conditions:** design temperature and pressure kept apart from running values
- **Hydraulic profile:** grade line, pipe elevation, pressure limits and booster stations
- **Piping:** pipe size, schedule and wall thickness
- **Code checks:** each result shows the clause it comes from
- **Vendor curve:** enter a real pump curve to replace the estimates
- **Assumptions list:** shows every value you have not entered or confirmed
- **Pump data sheet:** printable, with document details and a blank column for the vendor
- **Info notes:** every value explains what it means and where it comes from
- English and Arabic, SI and US units, and a report you can copy or download

## How to use it

1. Open the tool and load the example closest to your case.
2. Replace the example values with your own.
3. Read the result, then check anything marked **Review** or **Fail**.
4. Work through the assumptions list.
5. Fill in the document details, then download the report or print the data sheet.

It also works offline: download `index.html` and open it in a browser.

## Standards used

| Standard | Edition | Used for |
|---|---|---|
| API 610 | 12th, 2021 | Pump types, operating range, motor margin, casing pressure |
| ASME B73.1 | 2020 | Chemical process pumps, NPSH margin |
| API RP 686 | 2nd, 2009 | Suction piping, minimum-flow bypass and foundations |
| ASME B31.3 | 2024 | Process piping wall thickness |
| ASME B31.4 | 2019 | Liquid pipeline wall thickness and surge limit |

Newer editions exist for some of these. Use the edition your project names.

## Limits

- The tool is for preliminary design.
- Unless you enter a vendor curve, efficiency, impeller size, NPSH3 and minimum flow are estimates from published correlations.
- The data sheet covers the main blocks of the API 610 and B73.1 forms. It is not the official form.
- Costs are example figures for ranking options. They are not quotes.
- Surge is a quick worst-case estimate, not a transient study.
- Pipe stress and actual nozzle loads are not calculated.

**A qualified engineer must review any design before purchase or construction.**

API and ASME own their standards. This project is independent and does not include the standards themselves.
