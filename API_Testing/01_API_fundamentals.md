# API Testing – 15 Core Interview Questions

## 1. What is API testing, and why is it required?

**API testing** is the process of testing an application's Application Programming Interface (API) to verify that it works correctly.

An API allows two software systems to communicate. API testing checks whether the API accepts the correct request, performs the expected operation, and returns the correct response.

**Why is API testing required?**

- To verify backend functionality and business logic.
- To validate HTTP status codes, headers, and response data.
- To test positive, negative, and boundary scenarios.
- To verify that data is correctly saved, updated, or deleted in the database.
- To identify security, performance, and reliability issues.
- To find defects without depending on the user interface.

**Example:**

Send `GET /employees/101`.

Verify:
- Status code is `200 OK`.
- Employee details are returned correctly.
- The response contains the expected employee ID and name.

---

## 2. What is the difference between API testing and UI testing?

| API Testing | UI Testing |
|---|---|
| Tests backend APIs and business logic. | Tests application screens and user interactions. |
| Sends requests directly to endpoints. | Interacts with buttons, forms, menus, and pages. |
| Usually faster. | Usually slower because a browser or app is involved. |
| Does not require the user interface. | Requires the user interface. |
| Tools: Postman, REST Assured. | Tools: Selenium, Playwright, Appium. |

**Example – Employee registration:**

- **API testing:** Send a `POST /employees` request and verify the response and database record.
- **UI testing:** Open the registration page, enter employee details, click Submit, and verify the confirmation.

**Interview takeaway:** API testing validates backend behavior; UI testing validates the application from the user's perspective.

---

## 3. What is the difference between SOAP and REST APIs?

| SOAP | REST |
|---|---|
| SOAP is a communication protocol. | REST is an architectural style. |
| Uses XML message format. | Commonly uses JSON, but supports other formats. |
| Has a strict message structure. | Generally more flexible. |
| Uses SOAP envelopes. | Uses HTTP methods such as GET, POST, PUT, PATCH, and DELETE. |
| Commonly described using WSDL. | Commonly described using OpenAPI/Swagger. |

**Example:**

SOAP request and response messages are XML-based.

A REST API may return JSON:

```json
{
  "employeeId": 101,
  "name": "Ramesh"
}
```

**Interview takeaway:** SOAP is a protocol with a formal messaging structure; REST is an architectural style commonly used with HTTP.

---

## 4. Explain GET, POST, PUT, PATCH, and DELETE.

These are common HTTP methods used to perform operations on resources.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data. | `GET /employees/101` |
| POST | Create a resource or submit data for processing. | `POST /employees` |
| PUT | Replace a resource representation. | `PUT /employees/101` |
| PATCH | Partially update a resource. | `PATCH /employees/101` |
| DELETE | Delete a resource. | `DELETE /employees/101` |

**Example request bodies:**

**POST – Create an employee**

```json
{
  "name": "Ramesh",
  "department": "Testing",
  "salary": 45000
}
```

**PUT – Replace the employee representation**

```json
{
  "name": "Ramesh",
  "department": "Development",
  "salary": 50000
}
```

**PATCH – Update only the salary**

```json
{
  "salary": 50000
}
```

**Interview takeaway:**
- GET – Read
- POST – Create or submit
- PUT – Replace
- PATCH – Partially update
- DELETE – Remove

---

## 5. What is the difference between PUT and PATCH?

| PUT | PATCH |
|---|---|
| Generally replaces the resource representation. | Applies a partial modification. |
| Usually sends the complete representation expected by the API. | Usually sends only the fields to change. |
| Repeating the same request should have the same intended effect. | Idempotency depends on the patch operation. |

**Existing employee:**

```json
{
  "name": "Ramesh",
  "department": "Testing",
  "salary": 45000
}
```

**PATCH request – Change only salary**

```json
{
  "salary": 50000
}
```

**PUT request – Send the complete representation**

```json
{
  "name": "Ramesh",
  "department": "Development",
  "salary": 50000
}
```

**Important:** Whether omitted fields are reset, preserved, or rejected depends on the API contract. Always validate the documented behavior.

---

## 6. What is idempotency? Which HTTP methods are idempotent?

An operation is **idempotent** when making the same request multiple times has the same intended effect on the server as making it once.

**Example:**

If we send the following request repeatedly:

```http
PUT /employees/101
```

```json
{
  "name": "Ramesh",
  "department": "Testing"
}
```

The employee should remain in the same intended state after each request.

| HTTP Method | Idempotent? | Explanation |
|---|---|---|
| GET | Yes | Retrieves data without changing server state. |
| HEAD | Yes | Retrieves headers without the response body. |
| OPTIONS | Yes | Requests communication options without changing resource state. |
| PUT | Yes | Replacing a resource with the same representation has the same intended effect. |
| DELETE | Yes | Repeated deletion has the same intended effect on resource state, even if response codes differ. |
| POST | Generally no | Repeated requests may create multiple resources or repeat an action. |
| PATCH | Depends | Depends on the patch operation. |

**SDET testing example:**

1. Send a POST request to create an employee.
2. Send the same POST request again.
3. Check whether duplicate employee records are created.
4. Verify the expected behavior against the API contract.

---

## 7. What is the difference between synchronous and asynchronous APIs?

| Synchronous API | Asynchronous API |
|---|---|
| Client waits for the operation to finish and receive the result. | Client does not need to wait for the complete operation. |
| Response usually contains the final result. | Initial response may indicate that processing has been accepted. |
| Suitable for operations that finish quickly. | Suitable for long-running operations. |

**Synchronous example:**

Client sends:

```http
GET /employees/101
```

Server returns employee details immediately:

```http
200 OK
```

**Asynchronous example:**

Client submits a large report-generation request:

```http
POST /reports
```

Server responds:

```http
202 Accepted
```

The report is processed in the background. The client can check its status using a job ID or receive a notification when it is ready.

**SDET testing considerations:**
- Verify the initial response.
- Verify job or request ID.
- Verify processing status.
- Verify the final result.
- Verify timeout and failure handling.

---

## 8. What are HTTP headers?

**HTTP headers** are additional information sent along with an HTTP request or response.

They describe how the request or response should be handled.

**Common request headers:**

| Header | Purpose |
|---|---|
| Content-Type | Specifies the format of the request body. |
| Accept | Specifies the response format the client can accept. |
| Authorization | Sends authentication credentials or tokens. |
| User-Agent | Identifies the client application. |

**Common response headers:**

| Header | Purpose |
|---|---|
| Content-Type | Specifies the response body format. |
| Cache-Control | Defines caching behavior. |
| Set-Cookie | Sends cookies to the client. |
| Location | Identifies a resource URL, commonly used in redirects. |

**Example:**

```http
POST /employees
Content-Type: application/json
Accept: application/json
Authorization: Bearer <token>
```

**SDET validations:**
- Verify Content-Type.
- Verify Authorization behavior.
- Verify required headers.
- Verify response headers such as Cache-Control and Location.

---

## 9. What is the difference between path parameters and query parameters?

| Path Parameters | Query Parameters |
|---|---|
| Identify a particular resource. | Commonly filter, sort, or paginate resources. |
| Form part of the URL path. | Appear after `?` in the URL. |
| Usually required to identify the resource. | Often optional, depending on the API. |

**Path parameter example:**

```http
GET /employees/101
```

Here, `101` identifies the employee.

**Query parameter example:**

```http
GET /employees?department=Testing
```

Here, `department=Testing` filters employees.

**Combined example:**

```http
GET /employees/101/transactions?year=2026
```

- `101` – Path parameter.
- `year=2026` – Query parameter.

**SDET validations:**
- Verify valid and invalid path parameter values.
- Verify missing required path parameters.
- Verify query parameter filters.
- Verify multiple query parameters.
- Verify boundary values and invalid formats.

---

## 10. What is content negotiation?

**Content negotiation** is the process by which a client and server determine the format of the response.

The client commonly uses the `Accept` header to specify the response format it can accept.

**Example request:**

```http
GET /employees/101
Accept: application/json
```

The server returns:

```http
Content-Type: application/json
```

```json
{
  "employeeId": 101,
  "name": "Ramesh"
}
```

If the client requests a format that the server cannot provide, the server may return:

```http
406 Not Acceptable
```

**Important headers:**

- `Accept` – Format the client can accept.
- `Content-Type` – Format of the request or response body.

**SDET validations:**
- Send `Accept: application/json`.
- Verify the response Content-Type.
- Send an unsupported Accept format.
- Verify the expected behavior, such as `406 Not Acceptable`.

---

## 11. What is the difference between request payload and response payload?

| Request Payload | Response Payload |
|---|---|
| Data sent by the client to the server. | Data returned by the server to the client. |
| Used to submit information or request an operation. | Used to provide the result of the operation. |
| Commonly sent with POST, PUT, and PATCH. | Returned by the server when the response includes a body. |

**Request payload example:**

```http
POST /employees
Content-Type: application/json
```

```json
{
  "name": "Ramesh",
  "salary": 45000
}
```

**Response payload example:**

```http
201 Created
```

```json
{
  "employeeId": 101,
  "name": "Ramesh",
  "salary": 45000,
  "message": "Employee created successfully"
}
```

**SDET validations:**
- Verify request fields and values.
- Verify mandatory and optional fields.
- Verify response fields and data types.
- Verify response values against the submitted data.
- Verify the corresponding database record when required.

---

## 12. What is the difference between HTTP and HTTPS?

| HTTP | HTTPS |
|---|---|
| Hypertext Transfer Protocol. | Hypertext Transfer Protocol Secure. |
| Data is not encrypted by HTTP itself. | Uses TLS to protect data in transit. |
| Does not provide TLS-based server authentication. | TLS supports server authentication. |
| Commonly uses port 80 by default. | Commonly uses port 443 by default. |

**Example:**

HTTP:

```text
http://example.com/api/employees
```

HTTPS:

```text
https://example.com/api/employees
```

HTTPS provides:
- Encryption of data in transit.
- Server authentication through certificates.
- Protection against undetected modification in transit.

**SDET testing considerations:**
- Verify APIs use HTTPS in environments where it is required.
- Verify certificate validity.
- Verify secure handling of authentication tokens.
- Verify sensitive data is not exposed in URLs or logs.

---

## 13. Explain the HTTP request-response lifecycle.

The HTTP request-response lifecycle explains how a client sends a request to a server and receives a response.

**Steps:**

1. **Client sends a request:** The application sends an HTTP request to the API endpoint.
2. **DNS resolution:** The domain name is resolved to an IP address, if needed.
3. **Connection establishment:** The client establishes a network connection. HTTPS also performs a TLS handshake.
4. **Request reaches the server:** The server receives the HTTP method, URL, headers, and body.
5. **Authentication and validation:** The server checks authentication, authorization, and request data.
6. **Business logic execution:** The application performs the requested operation.
7. **Database interaction:** The application may read, insert, update, or delete database records.
8. **Server creates the response:** The server prepares a status code, headers, and possibly a response body.
9. **Client receives the response:** The client validates and processes the response.

**Example:**

```http
POST /employees
```

Request:

```json
{
  "name": "Ramesh",
  "salary": 45000
}
```

Possible response:

```http
201 Created
```

```json
{
  "employeeId": 101,
  "name": "Ramesh",
  "salary": 45000
}
```

**SDET testing responsibilities:**
- Validate status code.
- Validate response headers.
- Validate response body.
- Validate response time.
- Validate database changes.
- Validate error handling.

---

## 14. What is API versioning?

**API versioning** is the practice of maintaining different versions of an API when its functionality or contract changes.

It helps developers introduce changes without breaking existing applications that depend on the older API.

**Example:**

Version 1:

```http
GET /api/v1/employees
```

Version 2:

```http
GET /api/v2/employees
```

Suppose version 1 returns:

```json
{
  "employeeId": 101,
  "name": "Ramesh"
}
```

Version 2 introduces additional fields or a changed response structure:

```json
{
  "id": 101,
  "fullName": "Ramesh",
  "department": "Testing"
}
```

**Common versioning approaches:**

1. URI versioning – `/api/v1/employees`
2. Query parameter versioning – `/api/employees?version=1`
3. Header versioning – Version specified in a request header.
4. Media type versioning – Version specified through the Accept media type.

**SDET testing considerations:**
- Verify older versions continue to work as promised.
- Verify new versions return the expected contract.
- Verify backward compatibility.
- Verify deprecated versions behave according to the deprecation policy.

---

## 15. What is the difference between REST API and GraphQL?

| REST API | GraphQL |
|---|---|
| Uses resource-based endpoints. | Commonly uses a single endpoint. |
| Server defines the response structure for each endpoint. | Client specifies the fields it needs. |
| Different resources may require multiple requests. | Related data can often be requested in one query. |
| Commonly uses HTTP methods such as GET and POST. | Uses GraphQL queries, mutations, and subscriptions, commonly over HTTP. |
| Commonly documented using OpenAPI/Swagger. | Commonly described using a GraphQL schema. |

**REST example:**

```http
GET /employees/101
```

The server returns the response structure defined by the API.

**GraphQL example:**

```graphql
query {
  employee(id: 101) {
    name
    salary
  }
}
```

The client requests only the `name` and `salary` fields.

**GraphQL operations:**

- Query – Retrieve data.
- Mutation – Create, update, or delete data.
- Subscription – Receive updates over time, commonly through a persistent connection.

**SDET testing considerations:**
- Validate query results.
- Validate mutations and database changes.
- Test invalid fields and arguments.
- Validate authorization.
- Validate GraphQL errors and partial responses.

---

# Quick Revision – Important Points

| Topic | Remember |
|---|---|
| API testing | Validates backend functionality and business logic. |
| API vs UI | Backend testing vs user-interface testing. |
| SOAP vs REST | Protocol vs architectural style. |
| GET | Retrieve data. |
| POST | Create or submit data. |
| PUT | Replace a resource. |
| PATCH | Partially update a resource. |
| DELETE | Delete a resource. |
| Idempotency | Repeated requests have the same intended server-state effect. |
| Synchronous API | Client waits for the result. |
| Asynchronous API | Processing can continue in the background. |
| HTTP headers | Additional request/response information. |
| Path parameter | Identifies a resource. |
| Query parameter | Filters, sorts, or paginates data. |
| Content negotiation | Client and server agree on representation format. |
| Request payload | Data sent to the server. |
| Response payload | Data returned by the server. |
| HTTPS | HTTP protected using TLS. |
| Request-response lifecycle | Client request → server processing → response. |
| API versioning | Maintains multiple API contract versions. |
| GraphQL | Client specifies the data fields it needs. |

# Practical SDET Preparation Checklist

- [ ] Explain all five HTTP methods with examples.
- [ ] Understand PUT vs PATCH.
- [ ] Understand idempotency.
- [ ] Identify important request and response headers.
- [ ] Understand path and query parameters.
- [ ] Validate request and response payloads.
- [ ] Understand HTTP status codes.
- [ ] Test positive, negative, and boundary scenarios.
- [ ] Validate API responses against database records.
- [ ] Understand authentication and authorization.
- [ ] Understand synchronous and asynchronous API behavior.
- [ ] Understand API versioning and backward compatibility.
- [ ] Practice REST API automation using REST Assured and TestNG.

**Interview tip:** Do not just memorize definitions. Explain each concept using a real API example and mention how you would validate it as an SDET.
