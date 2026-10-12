Authors: Joshua Cochran, Nicholas Norman, Lei Qiu, Steven Meyer

(Originally Created September 27th, 2026)

# Requirements Metric #1:
Engineering Area: Requirements

Quality Characteristic: Self-Completeness

Metric Name: Requirements Completeness Ratio (RCR)

Source/Basis: [ISO/IEC/IEEE 29148:2018](https://www.iso.org/obp/ui/#iso:std:iso-iec-ieee:29148:ed-2:v1:en),[ NASA—How to Write a Good Requirement](https://www.nasa.gov/reference/appendix-c-how-to-write-a-good-requirement/)

Definition: The Requirements Completeness Ratio is the percentage of in-scope feature requirements that contain enough information for another team member to understand, implement, and verify the requirement without relying on undocumented assumptions.

Measurement Method:
The team will review each feature requirement recorded as a GitHub issue. A requirement is complete only when it contains all of the following:
- a unique identifier;
- an identifiable user, actor, or system component;
- the required behavior or outcome;
- the purpose or rationale;
- objective acceptance or verification criteria; 
- relevant assumptions and constraints, or an explicit statement that none are known.

Two team members will review questionable cases. A requirement missing any required element will be classified as incomplete.

Formula:
RCR = (Number of complete feature requirements / Total number of feature requirements) × 100%

Collection/Tracking Method:
Requirements will be maintained as GitHub issues using a standard feature-requirement template. The team will record the issue ID, checklist result, missing elements, reviewer, and review date in a requirements-metrics spreadsheet or CSV file.

Measurement Frequency:
The metric will be recalculated whenever a requirement is created or substantially modified and summarized weekly. This frequency provides rapid feedback while requirements are still being refined.

Desired Direction or Expected Behavior:
RCR should increase over time and reach 100% for all requirements marked “Ready for Development.” A temporary decline may occur when new draft requirements are introduced.

Potential Conflicts:
Requiring complete documentation increases the effort needed to create and maintain GitHub issues. An excessively rigid template could also slow early exploration or cause the team to document assumptions before they have been validated.
Initial Hypothesis: The initial completeness ratio will be low because several current feature issues are either empty or contain implementation suggestions without explicit actors, rationale, and acceptance criteria. Introducing a standard issue template should substantially improve the ratio during the next two iterations.

Initial Baseline: 
The initial Requirements Completeness Ratio is 0% (0/5 × 100%). The assessment includes five original feature requirements: Issues #6, #7, #8, #20, and #21. Administrative, setup, metric-related, and low-level implementation tasks are excluded. Issue #33 is treated as documentation for the existing sell feature to avoid duplicate counting. Issues #20 and #21 have no descriptions, while Issues #6, #7, and #8 lack explicit rationale, objective acceptance or verification criteria, and assumptions or constraints.

# Requirements Metric #2:
Engineering Area: Requirements

Quality Characteristic: Unambiguity

Metric Name: Requirements Smell Incidence (RSI)

Source/Basis: [10.1016/j.jss.2016.02.047](https://doi.org/10.1016/j.jss.2016.02.047).[ Open manuscript](https://arxiv.org/abs/1611.08847) 

Definition:
Requirements Smell Incidence is the percentage of documented feature requirements containing at least one confirmed linguistic indicator of ambiguity or unverifiability.

Measurement Method:
Each non-empty requirement description will be checked for the following smell categories:
- subjective or vague expressions, such as “easy,” “appropriate,” or “some”;
- unclear pronouns or references, such as “it,” “they,” or “this” without a clear antecedent;
- optional or weak language, such as “may,” “can,” or “should”;
- open-ended expressions, such as “etc.” or “something like”;
- non-verifiable comparative or superlative language;
- unresolved terms such as TBD or TBR.

A keyword scan will identify candidates, after which a team member will review each candidate to remove false positives. A requirement is counted once even if it contains multiple smells. Empty descriptions are handled by the Completeness Ratio and excluded from the RSI denominator.

Formula:
RSI = (Number of documented requirements with at least one confirmed smell / Total number of documented requirements) × 100%

Collection/Tracking Method:
The descriptions of feature-related GitHub issues will be scanned using a small script or repeatable spreadsheet checklist. The team will retain the issue ID, detected phrase, smell category, reviewer decision, and resolution status.

Measurement Frequency:
The scan will run whenever a requirement description changes and as part of a weekly requirements review.

Desired Direction or Expected Behavior:
RSI should decrease toward 0%. It may temporarily increase when new draft requirements are added, but requirements should have no unresolved smells before being marked ready for development.

Potential Conflicts:
Automated smell detection can produce false positives because words may be acceptable in a particular context. Removing all flexible language may also overconstrain the design or make requirements less natural to read. Therefore, detected smells must be reviewed rather than removed automatically.

Initial Hypothesis:
The initial smell incidence will be high because the existing requirements were written informally. Rewriting them with explicit actors, outcomes, and acceptance criteria should reduce RSI during subsequent iterations.

Initial Baseline: 
The provisional Requirements Smell Incidence is 66.7% (2/3 × 100%). The assessment includes the three feature requirements with non-empty descriptions: Issues #6, #7, and #8. Issues #6 and #8 contain weak or open-ended wording, such as “should” and “something like.” Issue #7 contains “some user id,”.

# Requirements Metric #3:
Engineering Area: Requirements

Quality Characteristic: Traceability

Metric Name: Forward Requirements Traceability Coverage (FRTC)

Source/Basis: [NASA SWE-052—Bidirectional Traceability](https://swehb.nasa.gov/spaces/7150/pages/16450285/SWE-052+-+Bidirectional+Traceability+Between+Higher+Level+Requirements+and+Software+Requirements),[ NASA Requirements Verification Matrix](https://www.nasa.gov/reference/appendix-d-requirements-verification-matrix/),[ ISO/IEC/IEEE 29148:2018](https://www.iso.org/obp/ui/#iso:std:iso-iec-ieee:29148:ed-2:v1:en) 

Definition:
Forward Requirements Traceability Coverage is the percentage of in-scope feature requirements that have an explicit and verified link to the pull request implementing the requirement.

Measurement Method:
The team will enumerate all feature-requirement issues and inspect the Development or Activity section of each issue. A requirement is traced when:
- at least one implementing pull request explicitly references the requirement issue;
- the pull request identifies the relevant implementation changes;
- the link is confirmed as representing the implementation of that requirement.
Administrative, metric-planning, documentation-only, and low-level implementation tasks will not be counted as feature requirements.

Formula:
FRTC = (Number of feature requirements linked to an implementing pull request / Total number of feature requirements) × 100%

Collection/Tracking Method:
Pull requests will reference requirements using Closes #<issue-number> or an equivalent explicit link. A traceability table will retain the requirement ID, pull-request number, implementation status, associated tests, and review date. 

Measurement Frequency:
FRTC will be updated whenever a feature pull request is opened or merged and summarized.

Desired Direction or Expected Behavior:
Coverage should increase toward 100% as requirements are implemented. It may temporarily decrease whenever new requirements are introduced before their implementation begins.

Potential Conflicts:
Maintaining traceability requires additional documentation and review effort. A 100% link rate also does not prove that the implementation is correct or sufficiently tested; it only proves that the relationships are recorded.

Initial Hypothesis:
FRTC will increase from its current partial coverage to 100% after the remaining authentication and Stripe requirements are refined and implemented.

Initial Baseline: 
The initial Forward Requirements Traceability Coverage is 60% (3/5 × 100%). Issue #6 is linked to PR #15 for sell functionality, Issue #7 is linked to PR #18 for purchase-history functionality, and Issue #8 is linked to PR #14 for purchase functionality.

# Design Metric #1:
Engineering Area: Design

My first metric is for Implementation
It evaluates the complexity of the implemented Python source code in our textbook marketplace
Quality Characteristic: Reliability
Cyclomatic complexity doesn’t measure whether our software is reliable.
It does measure control-flow complexity
It is being used as an indicator of potential reliability risk.

Metric Name
McCabe Cyclomatic Complexity (CC)

Source / Basis
The metric was introduced by Thomas J. McCabe
McCabe, T. J. (1976). “A Complexity Measure.” IEEE Transactions on Software Engineering, SE-2(4), 308–320. DOI: 10.1109/TSE.1976.233837.
Will use Radon 6.0.1 to calculate the metric
Radon is a python static-analysis tool
https://radon.readthedocs.io/en/stable/

Definition
Cyclomatic complexity measures the number of linearly independent execution paths through a program’s control-flow graph
Can be understood as the number of decision points plus one
Conditional statements, loops, exception-handling branches, control flow constructs can increase cyclomatic complexity of a function
If the value is higher, it represents more control-flow paths that must be reasoned about and verified
Will be using to identify implementation areas whos increasing control-flow complexity may present greater reliability risk

 Measurement Method
 Using Radon 6.0.1 to perform static analysis on the Python source files contained in the flaskr directory
Use command radon cc flaskr -s -a –show-closures
The cc command calculates cyclomatic complexity
The -s displays each numerical complexity score
-a reports the average complexity of the analyzed blocks
--show-closures is necessary for this project because the Flask route functions are defined as nested functions inside create_app()
Will record:
Cyclomatic complexity of each reported function
Average cyclomatic complexity across all reported blocks
The function with the highest cyclomatic complexity and its value
The Radon complexity rank associated with the results

Formula

E = number of edges in the control-flow graph
N = number of nodes in the control-flow graph
P = number of connected components

Can be used for single connected structured program
D is the number of decision points
Collection / Tracking Method
Radon will be used as the automated collection tool
Each measurement will be performed against the committed project source using the same command
The metrics will be collected using GitHub Actions and saved to a metrics branch in a metrics json file

Measurement Frequency
Will measure after changes are merged into main that modify the Python implementation
Results will be recorded at least once per development iteration
Measuring after implementation changes will be better than after every commit
Limited changes such as documentation or non python files wouldn’t affect this matric

Desired Direction or Expected Behavior
We expect the cyclomatic complexity to remain low and stable as our project develops
It does not need to decreases
Adding new functionality may introduce additional decision paths which increase complexity
Large or continuous increasing complexity of individual functions will indicate a need to review the implementation

Initial baseline average 2.46, largest complex function was 7

Potential Conflicts
Cyclomatic complexity may conflict with robustness and sufficiency
Improving robustness may require additional validation or other changes that could reduce failures caused by invalid input while also increasing the number of control-flow paths making the score higher
Adding functionality necessary to make implementation better may introduce new branches
Therefore, increasing complexity will not immediately be reasoned as decrease in software quality

Initial Hypothesis
We predict the project’s average cyclomatic complexity will increase gradually during further development stages as new functionality is implemented
The starting baseline 2.46 is within our basic beginning functionality and will require additional validation, error handling, decision logic as it develops
We do expect a controlled increase, but will evaluate higher complexity and address how to handle those as needed.

Initial Baseline:
Initial baseline average 2.46, largest complex function was 7

# Design Metric #2:
Engineering Area: Design

Quality Characteristic: Security

Metric Name: Dependency Vulnerability scanning

Source/Basis: Safety (company) https://www.getsafety.com/

Definition: The tool will scan the dependencies within our project and report any vulnerabilities found within.

Measurement Method: The tool can be ran through the CLI.

Formula: There is no formula for the metric. The vulnerabilities are assessed using a security policy. Safety provides their own policy by default.

Collection/Tracking Method: Results can be scraped from the CLI output.

Measurement Frequency: We can run the tool whenever a new dependency is added to the project.

Desired Direction or Expected Behavior: This metric should help us in ensuring that our project is safe from malicious packages
Potential Conflicts: Since this tool measures our dependencies in isolation, I do not believe there are any conflicts with other metrics.

Initial Hypothesis: We believe it is important to have a security layer in place to analyze the dependencies

Initial Baseline: 
Tested 110 dependencies for security issues using policy fetched from Safety Platform
6 vulnerabilities found, 6 ignored due to policy.
0 fixes suggested, resolving 0 vulnerabilities.

# Design Metric #3:
Engineering Area: Design

Quality Characteristic: Sufficiency

Metric Name: Code churn measurement

Source/Basis: https://github.com/flacle/truegitcodechurn

Definition: The tool will measure code churn in our repo, defined by how often existing code is changed or refactored. If code churn is high, then this could reflect poor design decisions.

Measurement Method: The code churn can be measured with a Python script.

Formula: The script looks at commits per author for a given date range on the current branch. For each commit it bookkeeps the files that were changed along with the LOC for each file. LOC are kept in a sparse structure and changes per LOC are taken into account as the program loops. When a change to the same LOC is detected it updates this separately to bookkeep the true code churn. Result is a print with aggregated contribution and churn per author for a given period in time.

Collection/Tracking Method: Collection and tracking can take place with GitHub Actions.

Measurement Frequency: The insights could be gathered every sprint (in our case, once a week).

Desired Direction or Expected Behavior: We are expecting that our code churn will be higher in the beginning and lower toward the end of my project.

Potential Conflicts: It is often the case that code needs to be changed. If we are measuring code churn only, implying that code shouldn’t be changed, we could disincentivize developers from making needed changes.

Initial Hypothesis: We are hoping that this metric could lead us to be more mindful of our design choices.

Initial Baseline: 
Contribution: 898t
Churn: -31

# Implementation Metric #1:
Engineering Area: Implementation

Quality Characteristic: Understandability

Metric Name: Pylint

Source/Basis: https://www.pylint.org/

Definition: The tool grades the coding style of our repository. The default coding style used by Pylint is close to Guido’s style guide.

Measurement Method: Pylint tests Python source code files and reports a score out of 10.

Formula: Pylint does not provide the algorithm which is used to determine the code score.

Collection/Tracking Method: On each pull request, if the code changes includes Python source code, we can run the tool and review the score.

Measurement Frequency: We can perform measurements upon each pull request if the pull request includes Python source code.

Desired Direction or Expected Behavior: We are expecting that our pylint score will increase over time.

Potential Conflicts: This could affect speed of development.

Initial Hypothesis: We hypothesize that keeping a score > 8.0 will make our codebase more maintainable and easier to contribute to.

Initial Baseline:
Your code has been rated at 5.91/10.

# Implementation Metric #2:
Engineering Area
Implementation

Quality Characteristic
Response time shows evidence about how efficiently the implementation processes a defined application request.
We are focusing on the amount of elapsed time required for the application to process and return the /purchase page under a controlled workload

Metric Name
Median Application Response Time
Will be reported in milliseconds

Source / Basis
Using Python’s time.perf_counter() to measure elapsed execution time
Python documents perf_counter() as a performance counter with the highest available resolution for measuring short durations
https://docs.python.org/3/library/time.html?utm_source=chatgpt.com#time.perf_counter
Requests are generated using Flask’s test client

Definition
Response time represents the elapsed time between initiating a defined request and receiving the completed response from the application
The metric for our project is defined as the median elapsed response time for GET /purchase under a controlled database workload of 1k unsold textbook records
Median of five independent run medians

Measurement Method
A repeatable Python script will create a temporary SQLite database containing one user and exactly 1000 unsold textbook listings
For each run:
Create a fresh temporary database containing the controlled dataset
Create the Eagle10 Flask application configured to use that database
Create a Flask test client
Execute 5 unmeasured GET /purchase requests as warm-up
Execute 30 additional GET /purchase requests
 Surround each measured request with calls to time.perf_counter()
Convert each elapsed duration from seconds to milliseconds
Calculate the median of the 30 measured response times

Formula
For each request
  
 = response time for request  in milliseconds
 = perf_counter() immediately before the request
 = perf_counter() immediately after the response is returned
For each run
 
The final metric is
 
Collection / Tracking Method
A python measurement script will automate database creation, request generation, timing, and calculation of each run’s statistics
Script uses:
Python sqlite3 to create the controlled database
Flask’s test client to issue application requests
Python time.perf_counter() to collect elapsed times
Python statistics.median() to calculate the median
The five run medians and final median will be retained with the project measurements to compare future values with baseline
Measurements will retained in GitHub Actions in /metrics

Measurement Frequency
Response time will be measured after changes merged into main that could affect /purchase request or its supporting database operations and at least once per development iteration
Avoid redundant measurements to non-necessary changes like documentation edits, etc.
Desired Direction or Expected Behavior
Desire for the response time to stay low and stable under the 1000 textbook workload
Lower response indicates more efficient processing under otherwise equivalent conditions
Small increase is not immediately undesirable if new functionality performs necessary additional work
Large or sustained increases relative to the 2.977 ms baseline will require the implementation be examined for efficiency problems
Potential Conflicts
May conflict with sufficiency, robustness, reliability, and security
Adding validation, error handling, or security controls may increase processing time while improving other characteristics
Response-time changes should be interpreted alongside the functionality and quality improvements responsible for those changes

Initial Hypothesis:
We predict that median response time will increases moderately as the project gains additional functionality but should remain stable when measured under the same controlled workload
Future development will most likely introduce processing, filtering, validation, and other things that will increase from the baseline
Expect it to be controlled and not a large decrease in response time

Initial Baseline:
Our initial run medians were 2.977, 2.977, 2.905, 3.012, and 2.995 ms, baseline of 2.977ms
Measurement environment for initial baseline – Python 3.14.5, Flask 3.1.3, Werkzeug 3.1.8

# Implementation Metric #3:
Engineering Area
 Implementation

Quality Characteristic
Robustness

Metric Name
Robustness Failure Rate

Source / Basis
This metric is based on established robustness-testing research from Carnegie Mellon University’s Software Engineering Institute (SEI)
They describe robustness testing as evaluating software behavior in the presence of invalid inputs and stressful environmental conditions
Cohen, J. B., Plakosh, D., & Keeler, K. (2005). Robustness Testing of Software-Intensive Systems: Explanation and Guide. Carnegie Mellon University, Software Engineering Institute, CMU/SEI-2005-TN-015. DOI: 10.1184/R1/6583508.v1.
Kropp, N. P., Koopman, P. J., & Siewiorek, D. P. (1998). Automated Robustness Testing of Off-the-Shelf Software Components. Proceedings of the 28th International Symposium on Fault-Tolerant Computing (FTCS-28).

Definition
Robustness Failure Rate measures the percentage of a fixed set of invalid or exceptional input tests that our project implementation fails to handle in a controlled manner
Robustness failure occurs when a defined invalid-input test causes an unhandled exception, HTTP 5xx server failure, or an inappropriate persistent database change
The metric only evaluates the defined robustness test suite, not every possible robustness failure

Measurement Method
A Python measurement script eagle_robustness.py uses Flask’s test client and a temporary SQLite database containing a known initial state of one valid user, textbook and no purchases
The script executes the same 12 predefined invalid-input tests against the /review, /payment, /successful-transaction, and /sell interfaces

 Formula
 
RFR = robustness failure rate
F = number of robustness tests resulting in failure
T = total number of robustness tests executed

Collection / Tracking Method
The eagle_robustness.py script automates creation of the controlled temporary database, execution of the 12 robustness cases, classification of each case, and calculation of the final failure rate
The same script and test suite will be reused for subsequent measurements for comparison

Measurement Frequency
Measure after changes merged into main that affect application input handling, Flask routes, validation, or database interactions, at least once per development iteration
Should use the same 12-case test suite and controlled database

Desired Direction or Expected Behavior
We expect it to decrease as the development progresses and invalid input handling improves
Initial 50%
Value of 0% would indicate all cases defined are being handled successfully
0% would not mean completely robust, just no failure in the defined test suite

Potential Conflicts
Improving robustness could conflict with efficiency and implementation complexity
Additional validation, exception handling, and database state verification can increase execution time or introduce more branches into the implementation, increasing cyclomatic complexity

Initial Hypothesis
The Robustness Failure Rate is expected to decrease from the initial 50% baseline as we develop and make improvements
As error handling  is added, fewer cases in the fixed robustness suite should produce unhandled exceptions or inappropriate database changes
 We expect a substantial decrease at the project develops

Initial Baseline:

Initial measurement produced:
12 tests executed
6 passed
6 failed
50% initial robustness failure rate

# Testing Metric #1: Code Coverage
Engineering Area: 
Testing

Quality Characteristic:
Code Coverage

Metric Name:
Code Coverage

Source/Basis:
pytest-cov plugin for pytest, https://pypi.org/project/pytest-cov/

Definition:
Code coverage measures how many lines of code are run or missed when the tests are run.

Measurement Method:
The value will be determined by the pytest-cov plugin for pytest. It will display an output of total statements, missed statements, and coverage percentage for each file and in total. We will use the total percentage as the metric.

Formula:
The formula that is used by pytest-cov is (run statements) / total statements, rounded down to 0 decimal points.
Collection/Tracking Method:
The measurements will be pulled from a GitHub Actions workflow using pytest-cov and left as a comment on the associated pull request as well as being stored in a separate metrics branch.

Measurement Frequency:
This metric will be collected on every pull request creation and change.
Desired Direction or Expected Behavior:
The metric should decrease as the project gets bigger and more tests are added. It should stabilize at around 75%. When features are added, a developer should write corresponding tests and make sure code coverage stays at the target range.

Potential Conflicts:
Keeping code coverage high requires more testing. This will conflict with any time management metrics because testing requires more time to write. Currently, we are not tracking any time management metrics, so there does not seem to be a conflict of interest.

Initial Hypothesis:
The initial hypothesis is that the code coverage will start high, because there are no tests currently written. It will take 1-2 sprints to fully cover the existing code, then as more code is added, it will decrease because the developers will write tests along with features.

Initial Baseline:
The initial baseline is 0% code coverage because there are currently no tests.

# Process/Delivery Metric #1: Rework Rate
Engineering Area:
Process / Delivery

Quality Characteristic:
Development

Metric Name:
Rework Rate

Source/Basis:
This is found in followup_commits in Sayedhassan Khatoonabadi, Diego Elias Costa, Suhaib Mujahid, and Emad Shihab. 2023. Understanding the Helpfulness of Stale Bot for Pull-Based Development: An Empirical Study of 20 Large Open-Source Projects. ACM Trans. Softw. Eng. Methodol. 33, 2, Article 36 (February 2024), 43 pages. https://doi.org/10.1145/3624739

Definition:
The Rework Rate is the median number of follow-up commits after an initial pull request.
Measurement Method:
A GitHub workflow will be run over all closed pull requests since the last workflow run.

Formula:
Rework Rate = median # of follow up commits

Collection/Tracking Method:
The measurements will be pulled from a GitHub Actions workflow and stored in a separate metrics branch.

Measurement Frequency:
This metric will be collected at 00:00 AM EDT every other Monday as a scheduled workflow. This will correspond with 1 measurement for 2 sprints. This provides time for enough pull requests to be made and reviewed so that the metric has meaningful values.

Desired Direction or Expected Behavior:
The desired rework rate will be a median <= 1.

Potential Conflicts:
Keeping the rework rate at <= 1 requires more time spent ensuring the code meets the quality metrics. This will conflict with any time management metrics. Currently, we are not tracking any time management metrics, so there does not seem to be a conflict of interest.

Initial Hypothesis:
The initial hypothesis is that this metric will start high because everyone will be following multiple quality metrics, but will stabilize around a rework rate of 1 or 2 as the project continues because everyone will be familiar with the code quality metrics.

Initial Baseline:
The initial baseline is 0.875. 7 follow up commits / 8 closed pull requests.

# Process/Delivery Metric #2: Test Pass Rate
Engineering Area:
Process / Delivery

Quality Characteristic:
Testing

Metric Name:
Test Pass Rate

Source/Basis:
The source is pytest framework, https://docs.pytest.org/en/stable/

Definition:
Test Pass Rate measures the percentage of tests that are successfully run on a pull request.

Measurement Method:
The pytest command will be run on each pull request by a GitHub actions workflow.

Formula:
The value will be calculated by calculating (successful tests) / (total tests), which will both be given by pytest. Total tests = failed tests + successful tests.

Collection/Tracking Method:
The measurements will be pulled from a GitHub Actions workflow using pytest and left as a comment on the associated pull request as well as being stored in a separate metrics branch.

Measurement Frequency:
This metric will be collected on every pull request creation and change.

Desired Direction or Expected Behavior:
The pass rate should stay at 100% over the course of the project. For each feature added, a developer should add tests and make sure the new tests and all other tests are passing. If there is some failing test, it must be dealt with before a merge.

Potential Conflicts:
Keeping the test pass rate at 100% requires more test fixing and code fixing for any failed tests. This will conflict with any time management metrics because testing requires more time to write. Currently, we are not tracking any time management metrics, so there does not seem to be a conflict of interest.

Initial Hypothesis:
The initial hypothesis is that this metric will go from undefined, with no tests, to 100%, because it is a requirement for merge.

Initial Baseline:
The initial baseline is 0% code coverage because there are currently no tests.

# Metric Portfolio Summary
Quality Aspects Observed
- Requirements: RCR, RSI, and FRTC assess completeness, clarity, and links to implementation.
- Code quality: Cyclomatic complexity, code churn, and Pylint help identify maintainability concerns.
- Security: Dependency scanning identifies known vulnerabilities in third-party packages.
- Performance and robustness: Response time and robustness failure rate assess processing efficiency and invalid-input handling.
- Testing and process: Code coverage, test pass rate, and rework rate show testing progress and follow-up changes during development.

Likely Tradeoffs
- Additional validation may improve robustness while increasing complexity and response time.
- Refactoring and security fixes may improve quality while temporarily increasing churn and rework.
- Better documentation and more thorough testing require additional development and review effort.

Limitations
- High coverage, passing tests, and traceability do not guarantee correct or complete functionality.
- Dependency scanning does not detect every security weakness in application code.
- Performance and robustness results apply only to the selected workloads and test cases.
- Usability, accessibility, user satisfaction, architectural quality, and delivery time or cost are not directly measured.