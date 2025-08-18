Evalyo supports competitive programming by compiling and judging code submissions against test data, managing contests and problem sets, and publishing results and standings.

## Requirements Overview
The overall goal of Evalyo is to provide a reliable, extensible online judge system that enables fair, automated evaluation of programming solutions and supports the growth of competitive programming communities.

### Features

**Create and submit problem**
1. Teacher create problems with name, description (in Markdown), type and group, zip file contains testcases, points, restrictions.
2. Evalyo publish the problem.
3. Student select problem, type in their source code then submit.
4. Evalyo judge the source code and return result (WA/AC/TLE/...).
5. Teacher check submission of students.

**Create, join and manage contest**
1. Teacher create contest with start date, end date, problems and assign points.
2. Evalyo publishes the contest.
3. Student join contest by finishing problems in predefined time and get the point base on difficuties
4. Evalyo update ranking of students.

### Basic requirement
ID | Requirement | Explanation
-- | -- | --
R1 | Code Compilation | The system must compile and run submissions as fast as possible with resources constraint.
R2 | Automated Judging | Each submission must be executed and compared against predefined test cases to verify correctness and performance.
R3 | Multi-language Support | Evalyo should support commonly used languages (C++, Python, Java, etc.) to accommodate diverse student needs.
R4 | Contest Management | Evalyo must provide tools to create, schedule, and manage programming contests with configurable rules.
R5 | Problem Database | A structured repository is required to store and manage problems, statements, constraints, and test data.
R6 | Result Publishing | The system must automatically calculate scores, rankings, and standings, and publish them in real time.
R7 | User Accounts | Each participant needs an account to submit solutions, track progress, and join contests.
R8 | Security Sandbox | Submissions must run in an isolated environment to prevent malicious code from affecting the system.
R9 | Scalability | The system must handle many users and submissions simultaneously without performance degradation.
R10 | Extensibility | The platform should allow adding new judging features, languages, or integrations without major redesign.
