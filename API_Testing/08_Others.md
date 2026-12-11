## **8. API + Database Testing**

This is an important area when the interviewer expects backend testing knowledge.

| No. | Interview question                                                                  |
| --- | ----------------------------------------------------------------------------------- |
| 101 | How do you validate API response data against the database?                         |
| 102 | How do you verify that a POST API inserts a record into the database?               |
| 103 | How do you verify that a PUT API updates the correct database record?               |
| 104 | How do you validate that DELETE removes or deactivates a record?                    |
| 105 | How do you connect Java with MySQL using JDBC?                                      |
| 106 | What is the difference between Statement and PreparedStatement?                     |
| 107 | What is ResultSet?                                                                  |
| 108 | How do you validate stored procedures using JDBC?                                   |
| 109 | What is the difference between `execute()`, `executeQuery()` and `executeUpdate()`? |
| 110 | How do you automate stored procedures with IN and OUT parameters?                   |
| 111 | How do you validate database functions?                                             |
| 112 | How do you test database triggers?                                                  |
| 113 | How do you validate primary and foreign keys?                                       |
| 114 | How do you test transaction rollback?                                               |
| 115 | How do you validate data consistency across multiple tables?                        |

## **9. API Security Testing**

| No. | Interview question                                        |
| --- | --------------------------------------------------------- |
| 116 | What is SQL injection?                                    |
| 117 | How do you test an API for SQL injection?                 |
| 118 | What is broken authentication?                            |
| 119 | What is broken object-level authorization (BOLA)?         |
| 120 | How do you test unauthorized access to resources?         |
| 121 | How do you validate sensitive data exposure?              |
| 122 | What is CORS?                                             |
| 123 | How do you test rate limiting and brute-force protection? |
| 124 | What is input validation testing?                         |
| 125 | What are common OWASP API Security risks?                 |

## **10. Performance and CI/CD**

| No. | Interview question                                             |
| --- | -------------------------------------------------------------- |
| 126 | What is the difference between load, stress and spike testing? |
| 127 | What is response time?                                         |
| 128 | What is throughput?                                            |
| 129 | What are concurrent users?                                     |
| 130 | How do you identify a slow API?                                |
| 131 | What is the purpose of JMeter?                                 |
| 132 | How do you execute API tests in Jenkins?                       |
| 133 | How do you trigger tests after a deployment?                   |
| 134 | How do you publish automation reports in Jenkins?              |
| 135 | How do you investigate an API failure in a CI pipeline?        |

# **11. Real-time scenario-based interview questions**

These questions are especially useful for experienced candidates. Interviewers want to understand how you approach actual problems, not just definitions.

| No. | Scenario                                                                                                                                                 |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 136 | A POST API returns 201, but the record is not inserted into the database. How do you investigate?                                                        |
| 137 | A GET API returns duplicate records. How do you identify the issue?                                                                                      |
| 138 | An API works in Postman but fails in Rest Assured. How do you debug it?                                                                                  |
| 139 | An API returns 500 intermittently. How do you investigate?                                                                                               |
| 140 | A token works for one API but fails for another. What do you check?                                                                                      |
| 141 | An API returns correct data, but the response time is very high. What do you do?                                                                         |
| 142 | Two users update the same record simultaneously. How do you test this?                                                                                   |
| 143 | A payment API times out, but the payment may have been processed. How do you verify the result?                                                          |
| 144 | A DELETE API returns 200, but the record still exists. Is it a defect? How do you investigate?                                                           |
| 145 | An API returns 400 for valid input. How do you debug it?                                                                                                 |
| 146 | A field is added to the response. How do you ensure existing automation tests do not break unnecessarily?                                                |
| 147 | Your API automation suite passes locally but fails in Jenkins. How do you investigate?                                                                   |
| 148 | An API creates duplicate orders when the client retries a request. How do you test this?                                                                 |
| 149 | A transaction debits one account but fails to credit the other. What validations do you perform?                                                         |
| 150 | Your automation suite has 200 tests, and 20 are failing. How do you identify whether they are product defects, environment issues or test-script issues? |

## **Recommended preparation priority**

For a 4+ years API Testing / SDET interview, I would prioritize the following:

| Priority | Topics                                                       |
| -------- | ------------------------------------------------------------ |
| P1       | API fundamentals, HTTP methods, status codes, test scenarios |
| P1       | Rest Assured + Java + TestNG                                 |
| P1       | Framework architecture and real-time project explanation     |
| P1       | API chaining, authentication, JSON validation                |
| P1       | API + DB testing using JDBC and SQL                          |
| P2       | Postman, Newman, reporting                                   |
| P2       | Security testing and performance basics                      |
| P2       | Jenkins and CI/CD                                            |
| P2       | Real-time debugging scenarios                                |
