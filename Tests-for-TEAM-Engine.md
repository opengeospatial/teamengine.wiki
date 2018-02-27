# Unit Tests

Method(s): White Box Testing

## UT-1

**Test name: Unit tests executed by TEAM Engine Maven project**

Requirements:
* TEAM Engine Maven project: https://github.com/opengeospatial/teamengine
* Installation of Maven 3.3+.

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
* Installation of Maven 3.3+.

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
* TEAM Engine SoapUI project: [TEAM-Engine-soapui-project.xml](https://github.com/opengeospatial/teamengine/blob/master/test/TEAM-Engine-soapui-project.xml)
* Installation of SoapUI 5.4+.
* TEAM Engine with test suites for WFS 2.0 version 1.28 and WMS 1.3.0 version 1.23 must be installed on the target system.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Execute SoapUI test suite | There must be no failures |

### ST-FT-2

**Test name: Web browser interface**

Requirements:
* Installation of web browser.
* TEAM Engine with test suites for WFS 2.0 and WMS 1.3.0 must be installed on the target system.

Test execution:

| Step | Action | Assert |
|---|---|---|
| 1 | Execute WFS 2.0 test suite via web browser interface | New HTML and old report must be viewable and no unexpected errors occur |
| 2 | Execute WMS 1.3.0 test suite via web browser interface | Old report must be viewable and no unexpected errors occur |