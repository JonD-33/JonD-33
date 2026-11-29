# Hi, I'm FJD

Testing software is a hobby of mine, and healthcare tech is the corner of it I find most interesting. These are fun passion projects I build in my spare time to learn how health systems work and how to test them.

Everything here uses synthetic or public test data only. None of it holds real patient information.

## Healthcare side projects

### [FHIR API Test Suite](https://github.com/JonD-33/fhir-api-test-suite)
[![tests](https://github.com/JonD-33/fhir-api-test-suite/actions/workflows/tests.yml/badge.svg)](https://github.com/JonD-33/fhir-api-test-suite/actions)

Tests for a FHIR server, the standard health apps use to share records. They create, search and update fake patients and lab results. 26 tests in Python. A couple of surprises were found in how the server handles bad data.

### [HL7 v2 Message Validator](https://github.com/JonD-33/hl7-message-validator)
[![tests](https://github.com/JonD-33/hl7-message-validator/actions/workflows/tests.yml/badge.svg)](https://github.com/JonD-33/hl7-message-validator/actions)

A small Python tool that checks the messages hospitals send for admissions and lab results, and points to the exact field that's wrong. 108 tests.

### [OpenEMR Clinic Workflow UI Tests](https://github.com/JonD-33/openemr-playwright-tests)
[![tests](https://github.com/JonD-33/openemr-playwright-tests/actions/workflows/tests.yml/badge.svg)](https://github.com/JonD-33/openemr-playwright-tests/actions)

Playwright tests that walk a fake patient through a clinic visit in OpenEMR, an open-source health record system, in three browsers. 5 OpenEMR bugs were found along the way, including a pop-up that randomly gets stuck about 1 in 90 times.

### [Synthea Patient Data Pipeline](https://github.com/JonD-33/synthea-patient-data-pipeline)
[![tests](https://github.com/JonD-33/synthea-patient-data-pipeline/actions/workflows/tests.yml/badge.svg)](https://github.com/JonD-33/synthea-patient-data-pipeline/actions)

Cleans up 1,142 synthetic patients and works out hospital stats like readmission rates and length of stay. 45 tests, and a fun finding: almost every readmission followed a planned cancer treatment stay.

## Tools I've been playing with

Python · pytest · pandas · TypeScript · Playwright · Postman · SQL · Docker · GitHub Actions

## Other projects

- [Playwright cross-browser regression](https://github.com/JonD-33/playwright-cross-browser-regression): tests for a practice store in three browsers.
- [Playwright QA automation](https://github.com/JonD-33/Playwright-QA-Automation-project): a Python test that signs in to a practice store and checks the cart.
- [API testing basics](https://github.com/JonD-33/api-testing-basics): a Postman collection against a public practice API.
- [Web scraper](https://github.com/JonD-33/web-scraper): a Python script that collects quotes from a practice site.
- [Downloads organizer](https://github.com/JonD-33/downloads-organizer): a Python script that sorts files into folders by type.
