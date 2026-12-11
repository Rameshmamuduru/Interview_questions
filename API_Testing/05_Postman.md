# Postman and Newman – Interview Questions (51–60)

## 51. What are environments and global variables?

In Postman, variables are used to store and reuse values across API requests.

**Environments** allow us to maintain different configurations for different environments, such as Development, QA, UAT, and Production.

**Global variables** can be accessed across requests and collections in the workspace, regardless of the selected environment.

### Example

Suppose we have the same API deployed in three environments.

| Environment | Base URL |
|---|---|
| Development | `https://dev.example.com` |
| QA | `https://qa.example.com` |
| Production | `https://example.com` |

We can create a variable:

```text
baseUrl = https://qa.example.com
```

Then use it in requests:

```http
GET {{baseUrl}}/api/employees
```

When we switch the environment, Postman uses the corresponding `baseUrl`.

### Global variable example

```text
token = eyJhbGciOi...
```

Use it in the Authorization header:

```http
Authorization: Bearer {{token}}
```

**SDET takeaway:** Environments help execute the same collection against different deployments without changing every request.

---

## 52. What is the difference between collection variables and environment variables?

Both are used to store and reuse values, but their scope is different.

| Collection Variables | Environment Variables |
|---|---|
| Belong to a particular collection. | Belong to a selected environment. |
| Available to requests in that collection. | Available to requests using the selected environment. |
| Useful for collection-specific configuration. | Useful for environment-specific configuration. |
| Do not require switching environments. | Values can differ between Dev, QA, UAT, and Production. |

### Collection variable example

```javascript
pm.collectionVariables.set("baseUrl", "https://api.example.com");
```

Retrieve it:

```javascript
pm.collectionVariables.get("baseUrl");
```

### Environment variable example

```javascript
pm.environment.set("baseUrl", "https://qa.example.com");
```

Retrieve it:

```javascript
pm.environment.get("baseUrl");
```

### Important Postman variable scopes

| Variable scope | Purpose |
|---|---|
| Global | Available broadly in the workspace. |
| Collection | Available within a collection. |
| Environment | Available in the selected environment. |
| Data | Values supplied by a CSV or JSON data file during a run. |
| Local | Available temporarily during a request or script execution. |

**Interview takeaway:** Use environment variables for environment-specific values and collection variables for values shared within a collection.

---

## 53. How do you generate and store an authentication token?

In Postman, we generally call the login or authentication API and capture the token from its response.

### Step 1 – Send a login request

```http
POST {{baseUrl}}/auth/login
```

Request body:

```json
{
  "username": "admin",
  "password": "password123"
}
```

### Step 2 – Capture the token

Suppose the response is:

```json
{
  "accessToken": "abc123xyz",
  "tokenType": "Bearer"
}
```

Open the **Scripts → Post-response** section and add:

```javascript
const response = pm.response.json();

pm.environment.set("token", response.accessToken);
```

### Step 3 – Reuse the token

In the next API request, add:

```http
Authorization: Bearer {{token}}
```

Or select the Authorization tab:

- Type: Bearer Token
- Token: `{{token}}`

**SDET validations:**

1. Verify login status code.
2. Verify token is present.
3. Verify token is not empty.
4. Store the token.
5. Reuse it in protected API requests.
6. Verify invalid credentials do not produce a usable token.

**Important:** Do not hardcode real passwords or production tokens in shared collections. Use secure variable handling and avoid exposing secrets in reports or logs.

---

## 54. How do you chain APIs in Postman?

API chaining means using the response of one API as input for another API.

It is commonly used when one operation depends on the result of another operation.

### Real-time example – Employee management

Assume we have three APIs:

1. Login API.
2. Create employee API.
3. Get employee API.

### Step 1 – Login API

```http
POST {{baseUrl}}/auth/login
```

Post-response script:

```javascript
const response = pm.response.json();

pm.environment.set("token", response.accessToken);
```

### Step 2 – Create employee API

```http
POST {{baseUrl}}/employees
```

Authorization:

```http
Authorization: Bearer {{token}}
```

Request body:

```json
{
  "name": "Ramesh",
  "department": "Testing",
  "salary": 45000
}
```

Post-response script:

```javascript
const response = pm.response.json();

pm.environment.set("employeeId", response.employeeId);
```

### Step 3 – Get employee API

```http
GET {{baseUrl}}/employees/{{employeeId}}
```

Authorization:

```http
Authorization: Bearer {{token}}
```

Now the employee ID created in Step 2 is reused in Step 3.

### API chaining flow

```text
Login API
   |
   | Capture access token
   v
Create Employee API
   |
   | Capture employee ID
   v
Get Employee API
   |
   v
Validate Employee Details
```

**SDET takeaway:** API chaining helps automate end-to-end workflows without manually copying values between requests.

---

## 55. How do you write assertions in Postman?

Assertions are used to validate whether an API response meets the expected result.

Postman provides the `pm.test()` and `pm.expect()` methods for writing assertions.

### Example response

```json
{
  "employeeId": 101,
  "name": "Ramesh",
  "department": "Testing"
}
```

### 1. Validate status code

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

### 2. Validate response time

```javascript
pm.test("Response time is below 2000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

### 3. Validate response body

```javascript
pm.test("Employee name is correct", function () {
    const response = pm.response.json();

    pm.expect(response.name).to.eql("Ramesh");
});
```

### 4. Validate a field is not null

```javascript
pm.test("Employee ID is not null", function () {
    const response = pm.response.json();

    pm.expect(response.employeeId).to.not.be.null;
});
```

### 5. Validate response header

```javascript
pm.test("Content-Type is JSON", function () {
    pm.expect(pm.response.headers.get("Content-Type"))
        .to.include("application/json");
});
```

### 6. Validate data type

```javascript
pm.test("Employee ID is a number", function () {
    const response = pm.response.json();

    pm.expect(response.employeeId).to.be.a("number");
});
```

### 7. Validate response contains a field

```javascript
pm.test("Response contains employee name", function () {
    const response = pm.response.json();

    pm.expect(response).to.have.property("name");
});
```

**SDET takeaway:** Validate status codes, response time, headers, field values, data types, mandatory fields, and business rules.

---

## 56. What is a pre-request script?

A pre-request script is JavaScript that executes before Postman sends the API request.

It is commonly used to prepare request data and generate dynamic values.

### Common uses

- Generate random test data.
- Set timestamps.
- Generate unique email addresses.
- Create or update variables.
- Generate request signatures when required.
- Prepare authentication-related values.

### Example 1 – Generate a random email

```javascript
const randomNumber = Math.floor(Math.random() * 100000);

pm.environment.set(
    "email",
    "user" + randomNumber + "@example.com"
);
```

Use in the request body:

```json
{
  "name": "Ramesh",
  "email": "{{email}}"
}
```

### Example 2 – Generate a timestamp

```javascript
const currentTime = new Date().toISOString();

pm.environment.set("timestamp", currentTime);
```

**SDET takeaway:** A pre-request script prepares the request before execution.

---

## 57. What is the difference between pre-request and post-response scripts?

| Pre-request Script | Post-response Script |
|---|---|
| Executes before the request is sent. | Executes after the response is received. |
| Prepares request data. | Validates response data. |
| Generates dynamic values. | Captures values from the response. |
| Sets variables for the request. | Stores response values for subsequent requests. |
| Can prepare authentication-related information. | Can validate authentication responses and store tokens. |

### Pre-request script example

```javascript
const randomNumber = Math.floor(Math.random() * 10000);

pm.environment.set("employeeName", "Employee" + randomNumber);
```

### Post-response script example

```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

const response = pm.response.json();

pm.environment.set("employeeId", response.employeeId);
```

### Execution flow

```text
Pre-request Script
       |
       v
Send API Request
       |
       v
Receive API Response
       |
       v
Post-response Script
       |
       v
Assertions and Variable Storage
```

**Interview takeaway:** Pre-request scripts prepare data; post-response scripts validate and process the response.

---

## 58. How do you execute a collection using Newman?

**Newman** is Postman's command-line collection runner.

It allows us to execute Postman collections from the command line and integrate API tests into CI/CD pipelines.

### Step 1 – Install Newman

```bash
npm install -g newman
```

Verify installation:

```bash
newman -v
```

### Step 2 – Export the collection

In Postman:

1. Open the collection.
2. Select the collection's menu.
3. Select Export.
4. Save the collection as a JSON file.

Example:

```text
QA_DemoApp_API_Testing.postman_collection.json
```

### Step 3 – Export the environment

Export the required environment as JSON.

Example:

```text
QA_Demo.postman_environment.json
```

### Step 4 – Execute the collection

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json
```

### Step 5 – Execute with an environment

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json \
-e QA_Demo.postman_environment.json
```

On Windows PowerShell, the same command can be entered on one line:

```powershell
newman run QA_DemoApp_API_Testing.postman_collection.json -e QA_Demo.postman_environment.json
```

### Useful Newman options

| Command option | Purpose |
|---|---|
| `-e` | Select environment file. |
| `-d` | Supply a data file. |
| `-r` | Specify report formats. |
| `--iteration-count` | Specify the number of iterations. |
| `--folder` | Execute a specific folder. |
| `--timeout-request` | Set request timeout. |

**SDET takeaway:** Newman allows Postman collections to run automatically without opening the Postman application.

---

## 59. How do you run data-driven testing using CSV or JSON?

Data-driven testing means executing the same test with multiple sets of input data.

In Postman, we can use CSV or JSON files with Collection Runner or Newman.

### Example – CSV data-driven testing

Create a file named:

```text
employees.csv
```

Content:

```csv
name,department,salary
Ramesh,Testing,45000
Kumar,Development,55000
Ravi,Testing,40000
Priya,HR,50000
```

### Step 1 – Create a POST request

```http
POST {{baseUrl}}/employees
```

Request body:

```json
{
  "name": "{{name}}",
  "department": "{{department}}",
  "salary": {{salary}}
}
```

### Step 2 – Execute using Newman

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json \
-e QA_Demo.postman_environment.json \
-d employees.csv
```

Newman executes the request once for each CSV row.

### JSON data-driven testing

Create:

```text
employees.json
```

Content:

```json
[
  {
    "name": "Ramesh",
    "department": "Testing",
    "salary": 45000
  },
  {
    "name": "Kumar",
    "department": "Development",
    "salary": 55000
  },
  {
    "name": "Ravi",
    "department": "Testing",
    "salary": 40000
  }
]
```

Execute:

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json \
-e QA_Demo.postman_environment.json \
-d employees.json
```

### Data-driven execution flow

```text
CSV / JSON File
       |
       v
Newman Reads First Row
       |
       v
Executes API Request
       |
       v
Runs Assertions
       |
       v
Reads Next Row
       |
       v
Repeats Until All Rows Are Completed
```

**SDET takeaway:** Data-driven testing helps validate the same API using multiple positive, negative, and boundary test data sets.

---

## 60. How do you generate HTML reports using Newman?

Newman supports different reporters for generating test execution reports.

One commonly used option is the HTML Extra reporter.

### Step 1 – Install the HTML Extra reporter

```bash
npm install -g newman-reporter-htmlextra
```

### Step 2 – Execute Newman with the HTML Extra reporter

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json \
-e QA_Demo.postman_environment.json \
-r cli,htmlextra
```

### Step 3 – Generate a report with a custom name

```bash
newman run QA_DemoApp_API_Testing.postman_collection.json \
-e QA_Demo.postman_environment.json \
-r cli,htmlextra \
--reporter-htmlextra-export reports/API_Test_Report.html
```

### Report contents

The HTML report can display:

- Total requests executed.
- Total assertions.
- Passed assertions.
- Failed assertions.
- Request and response information, depending on reporter settings.
- Execution details.
- Failed test information.

### Example report structure

```text
API_Test_Report.html

    Collection Summary
        Total Requests
        Total Assertions
        Passed
        Failed

    Request Details
        Request Name
        HTTP Status Code
        Response Time

    Assertion Details
        Assertion Name
        Pass / Fail
        Failure Information
```

Open the generated HTML file in a browser to view the report.

### Real-time CI/CD usage

A typical execution flow:

```text
Developer Pushes Code
        |
        v
Jenkins Pipeline Starts
        |
        v
Newman Executes Collection
        |
        v
Assertions Are Executed
        |
        v
HTML Report Is Generated
        |
        v
Report Is Published in Jenkins
```

**SDET takeaway:** Newman HTML reports provide execution visibility and can be integrated into Jenkins or other CI/CD pipelines.

---

# Quick Revision – Questions 51–60

| Question | Main concept |
|---|---|
| 51 | Environments and global variables. |
| 52 | Collection variables vs environment variables. |
| 53 | Generate and store authentication tokens. |
| 54 | API chaining using response values. |
| 55 | Assertions using `pm.test()` and `pm.expect()`. |
| 56 | Pre-request scripts. |
| 57 | Pre-request vs post-response scripts. |
| 58 | Execute collections using Newman. |
| 59 | Data-driven testing using CSV and JSON. |
| 60 | Generate HTML reports using Newman. |

# Practical SDET Checklist

- [ ] Create Development, QA, and Production environments.
- [ ] Understand all Postman variable scopes.
- [ ] Generate and store authentication tokens.
- [ ] Chain login, create, and GET APIs.
- [ ] Write status code and response body assertions.
- [ ] Write header and response-time assertions.
- [ ] Generate dynamic test data using pre-request scripts.
- [ ] Capture response values using post-response scripts.
- [ ] Export collections and environments.
- [ ] Execute collections using Newman.
- [ ] Run CSV-based data-driven tests.
- [ ] Run JSON-based data-driven tests.
- [ ] Generate HTML Extra reports.
- [ ] Integrate Newman execution with Jenkins.

**Interview tip:** Be prepared to demonstrate a complete Postman workflow: login → capture token → create a resource → capture its ID → retrieve the resource → validate the response → execute the collection using Newman → publish the HTML report.
