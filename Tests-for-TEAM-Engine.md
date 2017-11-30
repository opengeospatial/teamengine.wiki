# Unit Tests

Method(s): White Box Testing

## UT-1

**Test name: Unit tests executed by TEAM Engine Maven project**

Requirements:
* TEAM Engine Maven project: https://github.com/opengeospatial/teamengine
* Installation of Maven 3.3.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Clone Maven project and execute Maven with ```mvn clean install``` | There must be no failures |

# Integration Tests

Method(s): White Box Testing, Gray Box Testing, Black Box Testing

## IT-1

**Test name: Integration tests executed by TEAM Engine Maven project**

Requirements:
* TEAM Engine Maven project: https://github.com/opengeospatial/teamengine
* Installation of Maven 3.3.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Clone Maven project and execute Maven with ```mvn clean install``` | There must be no failures |

# System Tests

Method(s): Black Box Testing

## Functional Tests

### ST-FT-1

**Test name: TEAM Engine SoapUI project**

Requirements:
* TEAM Engine SoapUI project: TEAM-Engine-soapui-project.xml.zip
* Installation of SoapUI 5.3.
* TEAM Engine with test suites for WFS 2.0 version 1.26 and WMS 1.3.0 version 1.23 must be installed on the target system.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Execute SoapUI test suite | There must be no failures |

### ST-FT-2

**Test name: TEAM Engine Selenium project**

Requirements:
* TEAM Engine Selenium project: TEAM-Engine-Selenium.html.zip
* Installation of Firefox with Katalon Recorder plugin installed.
* TEAM Engine with test suites for WFS 2.0 version 1.26 and WMS 1.3.0 version 1.23 must be installed on the target system.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Execute Selenium test suite | There must be no failures |