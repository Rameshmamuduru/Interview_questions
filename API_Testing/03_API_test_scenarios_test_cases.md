# API Testing – Scenario-Based Interview Questions (26–40)

## 26. How do you write test scenarios for a POST API?

A POST API is commonly used to create a new resource. We need to validate successful creation, request data, response data, and database changes.

**Example endpoint:**

```
POST /api/employees
```

Request body:

```
{
  "name": "Ramesh",
  "department": "Testing",
  "salary": 45000
}
```

### Test scenarios

| #  | Test scenario                            | Expected result                                                       |
| -- | ---------------------------------------- | --------------------------------------------------------------------- |
| 1  | Send a valid request.                    | Employee created successfully; expected success status, commonly 201. |
| 2  | Send an empty request body.              | Validation error.                                                     |
| 3  | Remove a mandatory field.                | Validation error.                                                     |
| 4  | Send NULL for a mandatory field.         | Validation error, if NULL is not allowed.                             |
| 5  | Send an empty string.                    | Validation error, if empty values are not allowed.                    |
| 6  | Send an invalid data type.               | Validation error.                                                     |
| 7  | Send minimum allowed field length.       | Request handled according to requirements.                            |
| 8  | Send maximum allowed field length.       | Request handled according to requirements.                            |
| 9  | Send a value exceeding maximum length.   | Validation error.                                                     |
| 10 | Send duplicate employee data.            | Duplicate rejected or handled according to business rules.            |
| 11 | Send invalid authentication token.       | 401 Unauthorized.                                                     |
| 12 | Send a user without required permission. | 403 Forbidden.                                                        |
| 13 | Verify the response body.                | Correct employee details returned.                                    |
| 14 | Verify the response headers.             | Correct Content-Type and other required headers.                      |
| 15 | Verify database insertion.               | Employee record saved correctly.                                      |

**SDET approach:** Validate the response and, where required, query the database to verify that the record was actually created.

---

## 27. What positive and negative scenarios do you cover for a GET API?

GET APIs are used to retrieve information. We validate whether the API returns the correct data for valid requests and handles invalid requests correctly.

**Example endpoint:**

```
GET /api/employees/101
```

### Positive scenarios

| # | Scenario                                  | Expected result                          |
| - | ----------------------------------------- | ---------------------------------------- |
| 1 | Request an existing employee ID.          | 200 OK with employee details.            |
| 2 | Request with valid query parameters.      | Correct filtered records.                |
| 3 | Request with valid sorting parameters.    | Records returned in the requested order. |
| 4 | Request with valid pagination parameters. | Correct page of records returned.        |
| 5 | Request all employees.                    | Expected employee list returned.         |

### Negative scenarios

| # | Scenario                              | Expected result                                          |
| - | ------------------------------------- | -------------------------------------------------------- |
| 1 | Request a non-existing employee ID.   | 404 Not Found, if that is the API contract.              |
| 2 | Pass an invalid employee ID format.   | Validation error, commonly 400.                          |
| 3 | Pass a negative employee ID.          | Validation error.                                        |
| 4 | Pass an invalid query parameter.      | Validation error or documented handling.                 |
| 5 | Pass an invalid page number.          | Validation error or empty result, according to contract. |
| 6 | Pass an invalid sort field.           | Validation error or documented default behavior.         |
| 7 | Send an invalid authentication token. | 401 Unauthorized.                                        |
| 8 | Access without required permission.   | 403 Forbidden.                                           |

**Important:** GET should not modify server resource state.

---

## 28. How do you test mandatory fields?

Mandatory fields are fields that must be provided to complete an operation.

**Example:**

```
{
  "name": "Ramesh",
  "department": "Testing",
  "salary": 45000
}
```

Assume all three fields are mandatory.

### Test scenarios

| # | Scenario                         | Expected result                                   |
| - | -------------------------------- | ------------------------------------------------- |
| 1 | Provide all mandatory fields.    | Request succeeds.                                 |
| 2 | Remove the name field.           | Validation error.                                 |
| 3 | Remove the department field.     | Validation error.                                 |
| 4 | Remove the salary field.         | Validation error.                                 |
| 5 | Send all fields as missing.      | Validation error.                                 |
| 6 | Send NULL for a mandatory field. | Validation error, if NULL is prohibited.          |
| 7 | Send empty values.               | Validation error, if empty values are prohibited. |

**Example – Missing mandatory field:**

```
{
  "department": "Testing",
  "salary": 45000
}
```

Expected: API should reject the request because `name` is missing.

**SDET validation:**

- Validate the HTTP status code.
- Validate the error message.
- Validate the error field name.
- Verify that invalid data was not inserted into the database.

---

## 29. How do you test NULL, empty and missing fields?

These are three different conditions.

| Condition | Meaning                               | Example             |
| --------- | ------------------------------------- | ------------------- |
| NULL      | Field is present but has no value.    | `"name": null`      |
| Empty     | Field is present with an empty value. | `"name": ""`        |
| Missing   | Field is not included in the request. | No `name` property. |

### Example 1 – NULL

```
{
  "name": null
}
```

### Example 2 – Empty

```
{
  "name": ""
}
```

### Example 3 – Missing

```
{
  "department": "Testing"
}
```

### Test scenarios

| # | Scenario              | Expected result                             |
| - | --------------------- | ------------------------------------------- |
| 1 | Send NULL.            | Accept or reject according to requirements. |
| 2 | Send empty string.    | Accept or reject according to requirements. |
| 3 | Remove the field.     | Apply mandatory-field validation.           |
| 4 | Send whitespace only. | Validate according to business rules.       |
| 5 | Send valid data.      | Request succeeds.                           |

**Important:** Do not assume NULL, empty, and missing are equivalent. The API contract should define how each is handled.

---

## 30. How do you test minimum and maximum field lengths?

We validate whether a field accepts values within the permitted length and rejects values outside the limits.

**Example requirement:**

Employee name:

- Minimum length: 3 characters.
- Maximum length: 50 characters.

### Test scenarios

| # | Input length  | Expected result                |
| - | ------------- | ------------------------------ |
| 1 | 0 characters  | Reject if empty is prohibited. |
| 2 | 1 character   | Reject.                        |
| 3 | 2 characters  | Reject.                        |
| 4 | 3 characters  | Accept.                        |
| 5 | 4 characters  | Accept.                        |
| 6 | 49 characters | Accept.                        |
| 7 | 50 characters | Accept.                        |
| 8 | 51 characters | Reject.                        |

**Example:**

```
{
  "name": "Ram"
}
```

This contains 3 characters and should be accepted.

**SDET validations:**

- Verify minimum boundary.
- Verify maximum boundary.
- Verify values below minimum.
- Verify values above maximum.
- Check whether spaces and special characters count toward the length.

---

## 31. How do you test invalid data types?

We validate whether the API accepts only the expected data type for each field.

**Example expected request:**

```
{
  "name": "Ramesh",
  "salary": 45000,
  "active": true
}
```

Expected types:

| Field  | Expected type |
| ------ | ------------- |
| name   | String        |
| salary | Number        |
| active | Boolean       |

### Test scenarios

| # | Scenario                            | Expected result                         |
| - | ----------------------------------- | --------------------------------------- |
| 1 | Send name as a string.              | Accept.                                 |
| 2 | Send name as a number.              | Reject or handle according to contract. |
| 3 | Send salary as a number.            | Accept.                                 |
| 4 | Send salary as a string.            | Reject or handle according to contract. |
| 5 | Send active as a Boolean.           | Accept.                                 |
| 6 | Send active as a string.            | Reject or handle according to contract. |
| 7 | Send an array instead of an object. | Reject if an object is expected.        |
| 8 | Send an object instead of a string. | Reject if a string is expected.         |

**Example invalid request:**

```
{
  "name": 12345,
  "salary": "forty-five-thousand",
  "active": "yes"
}
```

**Expected result:** API should return a validation error according to its contract.

---

## 32. How do you test duplicate records?

Duplicate testing verifies whether the API prevents or correctly handles duplicate data.

**Example:** An employee registration API should not allow duplicate employee email addresses if email must be unique.

Endpoint:

```
POST /api/employees
```

Request:

```
{
  "name": "Ramesh",
  "email": "ramesh@example.com"
}
```

### Test scenarios

| # | Scenario                                              | Expected result                                                 |
| - | ----------------------------------------------------- | --------------------------------------------------------------- |
| 1 | Register a new email address.                         | Employee created.                                               |
| 2 | Register the same email again.                        | Duplicate rejected according to business rules.                 |
| 3 | Register the same email with different letter casing. | Behavior follows case-sensitivity rules.                        |
| 4 | Register the same email with leading/trailing spaces. | API normalizes or rejects according to rules.                   |
| 5 | Register different email addresses.                   | Both records created.                                           |
| 6 | Send duplicate requests concurrently.                 | Unique constraint/business rule prevents unintended duplicates. |

**SDET database validation:**

After sending the duplicate request, query the database:

```
SELECT email, COUNT(*)
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

Expected: No duplicate email records when uniqueness is required.

---

## 33. How do you validate nested JSON objects?

Nested JSON objects are objects inside other JSON objects.

**Example response:**

```
{
  "employeeId": 101,
  "name": "Ramesh",
  "address": {
    "city": "Chennai",
    "state": "Tamil Nadu",
    "pincode": "600001"
  }
}
```

### What should we validate?

- Verify the parent object exists.
- Verify nested object exists.
- Verify nested field values.
- Verify nested field data types.
- Verify mandatory nested fields.
- Verify NULL and missing nested fields.
- Verify invalid nested structures.

**REST Assured example:**

```
given()
.when()
    .get("/employees/101")
.then()
    .statusCode(200)
    .body("employeeId", equalTo(101))
    .body("name", equalTo("Ramesh"))
    .body("address.city", equalTo("Chennai"))
    .body("address.state", equalTo("Tamil Nadu"))
    .body("address.pincode", equalTo("600001"));
```

**Important:** REST Assured uses dot notation to access nested JSON fields.

---

## 34. How do you validate an array in a JSON response?

A JSON array contains multiple values or objects.

**Example response:**

```
{
  "department": "Testing",
  "employees": [
    {
      "employeeId": 101,
      "name": "Ramesh"
    },
    {
      "employeeId": 102,
      "name": "Kumar"
    }
  ]
}
```

### What should we validate?

| # | Validation                               | Example                                   |
| - | ---------------------------------------- | ----------------------------------------- |
| 1 | Array exists.                            | `employees` exists.                       |
| 2 | Array is not null.                       | `employees != null`                       |
| 3 | Array size.                              | Expected 2 records.                       |
| 4 | Array is empty or non-empty as expected. | Validate empty result behavior.           |
| 5 | Validate individual elements.            | First employee ID is 101.                 |
| 6 | Validate each object's fields.           | Every employee has an ID and name.        |
| 7 | Validate duplicates.                     | Employee IDs should be unique.            |
| 8 | Validate order.                          | Check order if API contract specifies it. |

**REST Assured example:**

```
given()
.when()
    .get("/departments/Testing/employees")
.then()
    .statusCode(200)
    .body("employees.size()", equalTo(2))
    .body("employees[0].employeeId", equalTo(101))
    .body("employees[0].name", equalTo("Ramesh"))
    .body("employees[1].employeeId", equalTo(102));
```

**Important:** Array indexes start from zero.

---

## 35. How do you test pagination?

Pagination divides a large set of records into smaller pages.

**Example endpoint:**

```
GET /employees?page=1&size=10
```

Here:

- `page=1` – First page.
- `size=10` – Maximum 10 records per page.

### Test scenarios

| #  | Scenario                             | Expected result                                                 |
| -- | ------------------------------------ | --------------------------------------------------------------- |
| 1  | Request first page.                  | First set of records returned.                                  |
| 2  | Request second page.                 | Next set of records returned.                                   |
| 3  | Request last page.                   | Remaining records returned.                                     |
| 4  | Request page beyond available pages. | Empty result or documented error.                               |
| 5  | Send page size as zero.              | Validation or documented default behavior.                      |
| 6  | Send negative page number.           | Validation error.                                               |
| 7  | Send very large page size.           | Enforce maximum page-size rules.                                |
| 8  | Verify total count.                  | Correct total record count.                                     |
| 9  | Verify page size.                    | Returned records do not exceed requested size.                  |
| 10 | Compare consecutive pages.           | No unintended duplicate or missing records in a stable dataset. |

**REST Assured example:**

```
given()
    .queryParam("page", 1)
    .queryParam("size", 10)
.when()
    .get("/employees")
.then()
    .statusCode(200)
    .body("data.size()", lessThanOrEqualTo(10));
```

**SDET validations:**

- Current page.
- Page size.
- Total records.
- Total pages.
- Data correctness.
- Duplicate or missing records across pages.

---

## 36. How do you test sorting and filtering?

### A. Sorting

Sorting arranges records in ascending or descending order.

**Example:**

```
GET /employees?sortBy=salary&order=asc
```

Expected: Employees returned from lowest salary to highest salary.

**Test scenarios:**

| # | Scenario                       | Expected result                            |
| - | ------------------------------ | ------------------------------------------ |
| 1 | Sort salary ascending.         | Lowest to highest.                         |
| 2 | Sort salary descending.        | Highest to lowest.                         |
| 3 | Sort by employee name.         | Correct alphabetical order.                |
| 4 | Use an invalid sort field.     | Validation or documented default behavior. |
| 5 | Use an invalid sort direction. | Validation or documented default behavior. |

### B. Filtering

Filtering returns records matching specified conditions.

**Example:**

```
GET /employees?department=Testing
```

Expected: Only employees from the Testing department.

**Test scenarios:**

| # | Scenario                             | Expected result                                                          |
| - | ------------------------------------ | ------------------------------------------------------------------------ |
| 1 | Filter by an existing department.    | Matching employees returned.                                             |
| 2 | Filter by a non-existing department. | Empty result.                                                            |
| 3 | Filter by salary.                    | Matching salary records returned.                                        |
| 4 | Apply multiple filters.              | Records satisfy all specified conditions, according to the API contract. |
| 5 | Pass invalid filter values.          | Validation or documented handling.                                       |

**REST Assured example:**

```
given()
    .queryParam("department", "Testing")
    .queryParam("sortBy", "salary")
    .queryParam("order", "asc")
.when()
    .get("/employees")
.then()
    .statusCode(200);
```

---

## 37. How do you test an API when the response contains dynamic values?

Dynamic values change every time the API is called or depend on the current environment.

**Examples:**

- Employee ID.
- Transaction ID.
- Timestamp.
- Generated token.
- Order ID.

**Example response:**

```
{
  "employeeId": 5821,
  "name": "Ramesh",
  "createdAt": "2026-12-11T10:30:00Z"
}
```

We should not hardcode values such as `employeeId` or `createdAt` when they are generated dynamically.

### How do we validate them?

| Dynamic field      | Validation                                                 |
| ------------------ | ---------------------------------------------------------- |
| Employee ID        | Not null, valid type, valid format, unique where required. |
| Transaction ID     | Not null and follows expected format.                      |
| Timestamp          | Valid date/time format and acceptable time range.          |
| Token              | Not null and usable for the required operation.            |
| Generated order ID | Verify it identifies the created order.                    |

**REST Assured example:**

```
Response response =
    given()
    .when()
        .post("/employees");

int employeeId = response.jsonPath().getInt("employeeId");

Assert.assertTrue(employeeId > 0);
Assert.assertNotNull(response.jsonPath().getString("createdAt"));
```

**Important:** Capture dynamic values from one response and reuse them in subsequent API requests.

---

## 38. How do you test an API that returns a large response?

Large responses may contain thousands of records or a large amount of data.

We need to validate correctness as well as performance and resource handling.

### Test scenarios

| # | Scenario                     | Expected result                                       |
| - | ---------------------------- | ----------------------------------------------------- |
| 1 | Request a large dataset.     | API returns the expected response.                    |
| 2 | Validate response time.      | Within the agreed performance limit.                  |
| 3 | Validate record count.       | Expected number of records.                           |
| 4 | Validate selected records.   | Important records have correct values.                |
| 5 | Validate response structure. | Required fields and data types are correct.           |
| 6 | Verify pagination.           | Data is divided correctly into pages.                 |
| 7 | Test maximum page size.      | API handles the documented limit.                     |
| 8 | Test concurrent requests.    | API remains stable under expected load.               |
| 9 | Test timeout behavior.       | Appropriate handling when the request takes too long. |

**SDET approach:**

- Avoid manually checking every record.
- Validate record counts and important fields.
- Use loops or data-driven assertions where appropriate.
- Validate pagination and performance.
- Use load-testing tools when performance testing is required.

---

## 39. How do you test rate limiting?

Rate limiting controls how many requests a client can send within a specific period.

**Example:**

An API allows 100 requests per minute for a particular client.

If the client exceeds the limit, the API may return:

```
429 Too Many Requests
```

### Test scenarios

| # | Scenario                                 | Expected result                                        |
| - | ---------------------------------------- | ------------------------------------------------------ |
| 1 | Send requests below the limit.           | Requests succeed.                                      |
| 2 | Send requests up to the limit.           | Requests handled according to the limit policy.        |
| 3 | Exceed the configured limit.             | 429 Too Many Requests, if configured.                  |
| 4 | Check rate-limit headers.                | Correct limit information is returned if supported.    |
| 5 | Check Retry-After header.                | Correct retry guidance is returned if supported.       |
| 6 | Wait for the rate-limit window to reset. | Requests are accepted again according to policy.       |
| 7 | Test different clients or API keys.      | Limits are applied according to the configured policy. |

**Common headers:**

- `Retry-After`
- `RateLimit-Limit`
- `RateLimit-Remaining`
- `RateLimit-Reset`

The exact header names depend on the API implementation.

**SDET approach:** Send controlled repeated requests, capture status codes and headers, verify the configured threshold, and verify recovery after the limit window.

---

## 40. How do you test backward compatibility after an API change?

Backward compatibility means existing clients should continue working when a new API change is introduced, according to the API's compatibility policy.

**Example:**

Old API response:

```
{
  "employeeId": 101,
  "name": "Ramesh"
}
```

New API response:

```
{
  "employeeId": 101,
  "name": "Ramesh",
  "department": "Testing"
}
```

Adding an optional field is generally backward-compatible if existing clients can ignore it.

### Test scenarios

| # | Scenario                                        | Expected result                                              |
| - | ----------------------------------------------- | ------------------------------------------------------------ |
| 1 | Execute existing API requests.                  | Existing requests continue working.                          |
| 2 | Validate existing response fields.              | Existing fields remain compatible.                           |
| 3 | Validate existing field data types.             | No unexpected type changes.                                  |
| 4 | Validate existing status codes.                 | Existing behavior remains compatible.                        |
| 5 | Validate existing authentication.               | Existing supported authentication flow works.                |
| 6 | Test old API consumers against the new release. | No unexpected breaking changes.                              |
| 7 | Validate new optional fields.                   | New fields are returned according to the contract.           |
| 8 | Validate removed or renamed fields.             | Changes follow the documented versioning/deprecation policy. |

**SDET approach:**

1. Keep existing API regression tests.
2. Execute them against the updated API.
3. Compare the old and new API contracts.
4. Validate existing request and response behavior.
5. Verify that existing consumers are not broken.

**Important:** Removing fields, changing data types, making optional fields mandatory, or changing existing behavior can introduce breaking changes.

---

# Quick Revision – Questions 26–40

| Question | Main concept                                                   |
| -------- | -------------------------------------------------------------- |
| 26       | POST API – Creation and validation scenarios.                  |
| 27       | GET API – Positive and negative scenarios.                     |
| 28       | Mandatory fields – Missing required fields.                    |
| 29       | NULL vs Empty vs Missing.                                      |
| 30       | Minimum and maximum length – Boundary testing.                 |
| 31       | Invalid data types – Type validation.                          |
| 32       | Duplicate records – Uniqueness validation.                     |
| 33       | Nested JSON – Object-level validation.                         |
| 34       | JSON arrays – Size, elements, duplicates, and order.           |
| 35       | Pagination – Page, size, total count.                          |
| 36       | Sorting and filtering – Data ordering and selection.           |
| 37       | Dynamic values – Capture and validate generated values.        |
| 38       | Large responses – Data correctness and performance.            |
| 39       | Rate limiting – Request threshold and HTTP 429.                |
| 40       | Backward compatibility – Existing functionality after changes. |

# Practical SDET Checklist

- Write positive and negative POST scenarios.
- Write positive and negative GET scenarios.
- Validate mandatory fields.
- Test NULL, empty, missing, and whitespace values.
- Perform boundary-value testing.
- Validate data types.
- Test duplicate records.
- Validate nested JSON objects.
- Validate JSON arrays.
- Test pagination.
- Test sorting and filtering.
- Capture and reuse dynamic values.
- Validate large responses.
- Test rate limiting.
- Perform backward compatibility testing.
- Validate API changes against the database when required.

**Interview tip:** For every API scenario, explain three things: what input you send, what response you expect, and what additional validation you perform (such as database validation).s
