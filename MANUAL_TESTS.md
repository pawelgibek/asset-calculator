# Manual Test Cases — Asset Calculator

## 1. Document information

| Field | Value |
|---|---|
| Application | Asset Calculator |
| Test type | Manual functional and release smoke testing |
| Test environment | Windows, JDK 25 or newer, project Maven Wrapper |
| Build artifact | `target\asset-calculator-0.0.1-SNAPSHOT.jar` |
| Input convention | Enter one value per line; percentages use a period as the decimal separator |

These cases focus on running the packaged application and verifying complete user workflows. Detailed business rules, parsing, calculations, and individual console responses are covered by the automated JUnit tests.

## 2. Initial portfolio reference

Unless a case says otherwise, start with a fresh application process. The default portfolio is worth **100,000 USD**:

| Asset | Unit price | Target allocation | Current allocation |
|---|---:|---:|---:|
| IBM | 150 USD | 20% | 10% |
| MSFT | 90 USD | 20% | 20% |
| ORCL | 220 USD | 20% | 30% |
| AAPL | 450 USD | 20% | 20% |
| HD | 70 USD | 20% | 20% |

## 3. Test cases

### MAN-01 — Launch the packaged application

| Field | Description |
|---|---|
| Objective | Verify the application can be built and the resulting JAR starts as an interactive console application. |
| Priority | P1 — High |
| Type | Build and startup smoke test |
| Preconditions | JDK 25 or newer is installed and available on `PATH`. The tester has a terminal open in the project root. |
| Test data | None. |

| Step | Action | Expected result |
|---:|---|---|
| 1 | Run `mvnw.cmd package`. | Maven completes successfully and creates `target\asset-calculator-0.0.1-SNAPSHOT.jar`. |
| 2 | Run `java -jar target\asset-calculator-0.0.1-SNAPSHOT.jar`. | The Java process starts without an exception and remains open, waiting for console input. |
| 3 | Inspect the initial screen. | The screen shows a portfolio value of 100000 USD, all five configured assets, the portfolio table, the available asset symbols, the `REBALANCE` and `EXIT` commands, and the input prompt. |
| 4 | Enter `EXIT`. | The application displays its exit message and the process terminates. |

**Postconditions:** The application process is stopped. No portfolio state is expected to be saved.

**Execution record:** Status: __________  Tester: __________  Date: __________  Build/version: __________  Notes: __________

### MAN-02 — Change a target and rebalance in one session

| Field | Description |
|---|---|
| Objective | Verify a user can change a target, rebalance the portfolio, and see the resulting allocation and unallocated funds in one running session. |
| Priority | P1 — High |
| Type | End-to-end functional workflow |
| Preconditions | MAN-01 has passed, or a successful packaged JAR is available. Start a fresh process so the initial portfolio values are restored. |
| Test data | Asset: `IBM`; new target allocation: `10`. |

| Step | Action | Expected result |
|---:|---|---|
| 1 | Launch the JAR with `java -jar target\asset-calculator-0.0.1-SNAPSHOT.jar`. | The application displays the initial portfolio and waits at the main prompt. |
| 2 | Enter `IBM` at the main prompt. | The application asks for a new target percentage for IBM. |
| 3 | Enter `10`. | The update is accepted. IBM's target is 10%, while its current allocation remains 10%. The portfolio table is displayed again and the application returns to the main prompt. |
| 4 | Enter `REBALANCE`. | The application reports that the portfolio was rebalanced and displays an updated table and summary. |
| 5 | Verify the updated allocations. | Current allocations match target allocations: IBM 10%, MSFT 20%, ORCL 20%, AAPL 20%, and HD 20%. The total target allocation is 90%. |
| 6 | Verify the summary. | The summary shows 90% total target allocation, 10% unallocated allocation, and 10000.00 USD unallocated funds. |
| 7 | Enter `EXIT`. | The application displays its exit message and the process terminates. |

**Postconditions:** The process is stopped. Changes made during the test are discarded when the process ends.

**Execution record:** Status: __________  Tester: __________  Date: __________  Build/version: __________  Notes: __________

### MAN-03 — Disable the console using a runtime property

| Field | Description |
|---|---|
| Objective | Verify the packaged application honors the console-enabled command-line property and exits without opening an interactive session. |
| Priority | P2 — Medium |
| Type | Runtime configuration smoke test |
| Preconditions | A successful packaged JAR is available at `target\asset-calculator-0.0.1-SNAPSHOT.jar`. The tester has a terminal open in the project root. |
| Test data | Runtime property: `--asset-calculator.console.enabled=false`. |

| Step | Action | Expected result |
|---:|---|---|
| 1 | Run `java -jar target\asset-calculator-0.0.1-SNAPSHOT.jar --asset-calculator.console.enabled=false`. | The Spring Boot application starts with the console runner disabled. |
| 2 | Wait for the process to finish. Do not enter console input. | The process exits on its own and does not wait for input. |
| 3 | Inspect the console output. | No portfolio table, asset-selection prompt, or interactive command prompt is displayed. No startup exception is reported. |

**Postconditions:** The application process is stopped.

**Execution record:** Status: __________  Tester: __________  Date: __________  Build/version: __________  Notes: __________

## 4. Automated-test coverage boundary

The JUnit suite already verifies allocation boundaries and total limits, malformed input, case-insensitive commands and asset lookup, calculations and rounding, table output, rebalance summaries, end-of-input handling, initial portfolio data, and Spring console enablement. Those individual checks are not repeated here. The manual cases verify the packaged executable and a complete multi-step user workflow.
