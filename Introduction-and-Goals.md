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

## Quality Goals
Priority | Quality Goal | Scenario
-- | -- | --
1 | Performance | A contest with 2000 concurrent users and 10,000 submissions per hour is processed without queue delays longer than 5 seconds.
1 | Performance | Each submission must be compiled and judged within 2 seconds for standard problems (time limit 1s, memory 256MB).
1 | Performance | Leaderboard updates are visible to participants within 1 second after a submission is judged.
2 | Reliability | The system remains available during a 3-hour contest even if one judge worker crashes; submissions are automatically reassigned.
2 | Reliability | No more than 0.1% of judged submissions should fail due to internal errors (not user code).
2 | Reliability | After an unexpected server restart, all queued submissions are recovered and judged correctly.
3 | Security | Submissions run in isolated sandboxes; malicious code cannot access host OS, network, or other users’ data.
3 | Security | Accounts are protected with secure authentication; brute-force login attempts are detected and blocked.
3 | Security | Problem data and test cases are accessible only to authorized contest admins.
4 | Operability | Contest admins can create, configure, and launch a new contest (with problems, schedule, and scoring rules) within 30 minutes through the admin interface.
4 | Operability | Monitoring dashboards show real-time worker load, submission queue length, and system health.
4 | Operability | Logs and error reports are automatically generated for failed submissions and accessible to admins.
5 | Maintainability | New programming language support can be added by implementing a single configuration and sandbox runner, without touching the core judge logic.
5 | Maintainability | Code changes are covered by automated unit and integration tests, ensuring regression detection before deployment.
5 | Maintainability | Documentation for setup, deployment, and problem creation is kept updated so a new admin can operate the system in under 2 hours of training.

## Stakeholders
Role | Description | Goal / Intention
-- | -- | --
Contest Participant | High school or university student submitting solutions during contests | Wants fast and fair judging, real-time feedback, and accurate standings.
Problem Setter | Creates and uploads problems, statements, and test cases | Wants tools to manage problem data easily and ensure problems are judged correctly.
Contest Admin | Organizes tournaments and manages users, problems, and system configuration | Wants reliable contest control, scheduling, and monitoring features.
System Operator | Maintains servers, sandboxes, and infrastructure | Wants stability, scalability, and clear monitoring to avoid failures during contests.
Developer | Contributes to extending or customizing the judge system | Wants maintainable codebase, test coverage, and extensibility for new features.
Spectator | Follows contests and leaderboards online | Wants accurate and real-time standings without delays.
School / Organization | Provides contests for students | Wants a trustworthy system to host competitions that run smoothly and fairly.