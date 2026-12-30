# BankingTest

Java practice project for banking-style payment and login automation using Selenium, TestNG, and the Page Object Model. The Maven build also includes REST Assured and JSON schema validation libraries for API testing.

> These are learning examples, not a production-ready banking test suite. Review and adapt the target application, authentication, test data, and assertions before running browser tests. Never run payment examples against real accounts or production banking systems.

## Technology stack

| Component | Configured version |
| --- | --- |
| Java | 17 |
| Selenium | 4.29.0 |
| TestNG | 7.10.2 |
| REST Assured / JSON Schema Validator | 5.5.6 |
| Apache POI | 5.4.1 |
| ExtentReports | 5.1.2 |
| Log4j | 2.25.4 |

JUnit 4 and JUnit Jupiter are also declared in `pom.xml`.

## Project structure

```text
src/main/java/Pages/          Payment page objects
src/main/java/pageObjects/    Additional page objects
src/test/java/Tests/          Payment tests and data-provider examples
src/test/java/testBase/       Test setup helpers
src/test/java/testCases/      Login test examples
src/test/java/testData/       Payment test-data factory
testng.xml                   Older suite definition (see limitations)
testng2.xml                  Payment and regression suite
pom.xml                      Dependencies and Maven configuration
```

## Prerequisites and setup

- Install JDK 17 or newer and Maven; ensure `JAVA_HOME` points to a JDK.
- Install Chrome for the current payment tests. Selenium Manager may need network access to resolve a compatible driver.
- Use an authorized sandbox with disposable test accounts and reversible test data.
- In Eclipse, import the folder using **File > Import > Maven > Existing Maven Projects**, then use **Maven > Update Project**. Install the TestNG Eclipse integration to run TestNG classes or suites.

Run commands from this project's root directory:

```powershell
java -version
mvn -version
mvn test-compile
```

`test-compile` compiles source and test code without executing tests.

## Running tests

After adapting the examples to your sandbox, run `Tests.PaymentTest` or `Tests.PaymentTestsUsingDataprovider` through Eclipse's **Run As > TestNG Test**. Use `testng2.xml` to select the payment and regression scenarios.

Maven Surefire is declared, but neither XML suite is selected in the POM. The build also includes the JUnit Jupiter engine, which can cause Surefire to select JUnit Platform rather than TestNG. Configure the TestNG provider and suite explicitly before relying on Maven for suite execution; a successful build with zero tests is not a successful test run.

## Current limitations

- `testng.xml` references `Banking.BankingTest.AppTest`, which is not present in the current source tree.
- `PaymentTest` creates a Chrome driver but does not navigate to an application or close the session itself.
- `PaymentTestsUsingDataprovider` contains a hardcoded public banking URL and commented-out login steps. Replace these with an authorized test environment before execution.
- Review the data-provider assertions: expected status values and `isPaymentConfirmed()` must represent comparable values.
- Page locators and login examples require application-specific review; the repository does not provide a banking backend.

## Results and maintenance

Eclipse TestNG runs normally write results under `test-output/`; Maven runs write under `target/surefire-reports/`. ExtentReports is a dependency, but adding it alone does not enable report generation.

Keep real credentials and financial data out of source control and reports. Existing generated output is historical, not evidence that the current suite passes. Update this README when suite names, setup, or dependencies change.