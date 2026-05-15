You are performing a comprehensive code review of this repository. Systematically analyze the entire codebase and produce a structured report covering the following dimensions:

1. **Bugs & Correctness**
   - Logic errors, off-by-one errors, null/undefined handling
   - Race conditions, unhandled promise rejections, missing error boundaries
   - Incorrect assumptions about input types or ranges

2. **Security**
   - Injection vulnerabilities (SQL, command, XSS)
   - Insecure defaults, hardcoded secrets, improper auth/authz checks
   - Unsafe deserialization, exposed sensitive data in logs or responses

3. **Performance & Scalability**
   - N+1 queries, missing indexes, inefficient loops or data structures
   - Unnecessary re-renders, memory leaks, blocking I/O
   - Opportunities for caching, batching, or lazy loading

4. **Architecture & Design**
   - Separation of concerns, layering violations, God objects/functions
   - Tight coupling, missing abstractions, over-engineering
   - Adherence to the project's apparent design patterns (note deviations)

5. **Code Quality & Maintainability**
   - Dead code, duplicate logic (DRY violations), overly complex functions
   - Inconsistent naming conventions, misleading variable/function names
   - Functions/classes doing too much (SRP violations)

6. **Error Handling**
   - Silent failures, swallowed exceptions, missing fallbacks
   - Inconsistent error propagation strategies across the codebase

7. **Testing Gaps**
   - Untested critical paths, missing edge case coverage
   - Flaky test patterns, tests that don't actually assert meaningful behavior

8. **Dependencies & Configuration**
   - Outdated or vulnerable packages, unused dependencies
   - Misconfigured environment handling, missing validation of env vars

For each finding:
- Cite the specific file and line number(s)
- Explain WHY it's a problem (impact)
- Provide a concrete fix or recommendation

Start by mapping the repo structure to understand the architecture before diving into individual files. Prioritize findings by severity: Critical → High → Medium → Low.