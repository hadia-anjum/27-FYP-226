# Lab 07: Pipeline as Code and Quality Gates
**Roll Number:** areeba-roll-number
**Name:** Areeba Tariq

## 9.1 The URLs
1. **Your SonarQube Cloud project page:** 
   https://sonarcloud.io/project/overview?id=hadia-anjum_27-FYP-226

2. **Your final .github/workflows/ci.yml and sonar-project.properties:** 
   - https://github.com/hadia-anjum/27-FYP-226/blob/main/.github/workflows/ci.yml
   - https://github.com/hadia-anjum/27-FYP-226/blob/main/sonar-project.properties

3. **A run where lint failed and the later stages were skipped:** 
   https://github.com/hadia-anjum/27-FYP-226/actions

4. **The pull request from 7.6 with analyse failed and the merge blocked, plus the screenshot:** 
   https://github.com/hadia-anjum/27-FYP-226/pull/15

5. **The SonarQube Cloud page showing the issue it found in duplicates.js:** 
   https://sonarcloud.io/project/issues?id=hadia-anjum_27-FYP-226

6. **Your review comment from 8.2:** 
   https://github.com/hadia-anjum/27-FYP-226/pull/15

## 9.2 The short answers
- **Before Task 1 your coverage was "100%". Why was that number meaningless, and what made the new one honest?**
  Initial 100% coverage was meaningless because the test suite lacked comprehensive test assertions and didn't cover actual edge cases. Task 1 configuration forced actual code execution analysis, making the coverage metric realistic and honest.

- **Why must lint, test, analyse and package each be required, rather than only package?**
  Each step validates a completely different dimension of code quality: `lint` checks style/syntax rules, `test` verifies functional logic, `analyse` scans for deep bugs/security smells, and `package` verifies compilation. One cannot substitute another.

- **What does sonar.qualitygate.wait=true change? What would the pipeline do without it?**
  It pauses the CI pipeline until SonarQube returns the quality gate status. Without it, the pipeline would finish immediately without waiting for scan verdicts, potentially masking code quality failures.

- **Name the rule that caught pageA.title === pageA.title, and say why ESLint and your tests did not.**
  SonarQube rule `javascript:S1656` (Self-comparison). Standard JS syntax checks and basic unit tests do not catch it because the expression is syntactically valid JavaScript, whereas static analysis detects the logical redundancy.
