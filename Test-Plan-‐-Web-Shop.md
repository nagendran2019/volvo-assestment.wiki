# **Test Plan - Web Shop (volvo assestment)**
## Prepared by: Nagendra Nath

**1. Introduction**
•	Objective: The objective of this test plan is to ensure the quality and stability of the user journey flows on Web shop through automated testing for the web shop - www.saucedemo.com .
•	Scope: This test plan covers the automated testing of user journey flows using Radish BDD, Python, Selenium, and generating test report in html using jinja2 template.

**2. Testing Resources**
  • QA Engineer: Nagendra Nath
  • Test Site- www.saucedemo.com .

**3. Scope of Testing**
  • In scope: Login feature, Cart feature, Logout feature
  • Out of scope: Signup Feature, Payment Gateway feature

**4. Testing approaches**

**Testing approach and methodology:**
* Radish framework utilizing Behavioral Driven Development (BDD) principles with Gherkin syntax for feature files.`
* Python for step definitions and automation scripts.`
* Selenium for web automation tasks.`
* Jinja2 templates for converting JSON test results to HTML reports.`

**Types of testing to be performed: Functional and Usability**
* Functional testing: Validating the functional behavior of the login, Cart, and logout features.`
* Usability testing: Assessing the user-friendliness and ease of navigation through the tested features.`

**5. Test Schedule**
* Full Test Suite will be executed nightly to ensure regular validation of user journey flows.`
* Feature based test suite will run with each CI build to ensure sanity and functionality is maintained.`
* As part of continuous delivery, we will run performance and regression test suite. Before we make call to roll out the feature to production.`

**6. Risks & Issues**
**Risks associated with the testing process**
* Incomplete Test Coverage: Not covering all possible scenarios or edge cases.
* Resource Constraints: Insufficient computing resources for running tests concurrently.
* Unstable Test Environment: Fluctuations in the test environment affecting test results.

**Mitigation strategies for identified risks**
* Prioritize critical features and functionalities for testing based on risk assessment.
* Monitor resource utilization and adjust workload distribution to ensure efficient testing.
* Stabilize the test environment through rigorous configuration management.