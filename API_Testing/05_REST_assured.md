# Rest Assured Interview Questions (61–80)

## 61. What is Rest Assured?

**Rest Assured** is a Java library used to automate REST API testing.

It allows us to:

- Send HTTP requests (GET, POST, PUT, PATCH, DELETE).
- Pass headers, parameters, cookies and request bodies.
- Validate status codes, response headers and response bodies.
- Extract response values.
- Perform API chaining.
- Validate JSON schemas.

**Example:**

```
given()
    .baseUri("https://qademo.com")
.when()
    .get("/api/employees")
.then()
    .statusCode(200);
```

**Remember:** Rest Assured is used to automate API testing using Java.

---

## 62. Explain the BDD structure of Rest Assured.

BDD stands for **Behavior-Driven Development**.

Rest Assured follows a readable structure:

```
given()
    .baseUri("https://qademo.com")
    .header("Accept", "application/json")
.when()
    .get("/api/employees")
.then()
    .statusCode(200)
    .contentType("application/json");
```

The structure contains three main parts:

| Part    | Purpose               |
| ------- | --------------------- |
| given() | Prepare the request   |
| when()  | Execute the request   |
| then()  | Validate the response |

**Remember:** Given → When → Then.

---

## 63. What is the difference between `given()`, `when()` and `then()`?

| Method    | Purpose                   | Examples                                  |
| --------- | ------------------------- | ----------------------------------------- |
| `given()` | Configure request details | Headers, body, parameters, authentication |
| `when()`  | Send the HTTP request     | GET, POST, PUT, DELETE                    |
| `then()`  | Validate the response     | Status code, body, headers                |

**Example:**

```
given()
    .header("Content-Type", "application/json")
    .body(requestBody)

.when()
    .post("/api/employees")

.then()
    .statusCode(201)
    .body("employeeName", equalTo("Ramesh"));
```

- `given()` prepares the request.
- `when()` sends the request.
- `then()` validates the response.

---

## 64. What is the difference between `queryParam()` and `pathParam()`?

Both are used to pass parameters to an API, but their purposes are different.

| Path Parameter                   | Query Parameter                          |
| -------------------------------- | ---------------------------------------- |
| Identifies a particular resource | Filters or modifies the result           |
| Part of the URL path             | Appears after `?`                        |
| Usually required by the endpoint | Often optional                           |
| Example: `/employees/101`        | Example: `/employees?department=Testing` |

**Path parameter example:**

```
given()
    .pathParam("id", 101)

.when()
    .get("/api/employees/{id}")

.then()
    .statusCode(200);
```

**Query parameter example:**

```
given()
    .queryParam("department", "Testing")
    .queryParam("page", 1)

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

**Remember:**

- `pathParam()` identifies a resource.
- `queryParam()` filters or provides additional options.

---

## 65. How do you pass headers and cookies?

We use `header()`, `headers()`, `cookie()` and `cookies()` methods.

**Passing a single header:**

```
given()
    .header("Content-Type", "application/json")
    .header("Authorization", "Bearer " + token)

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

**Passing multiple headers:**

```
given()
    .headers(
        "Content-Type", "application/json",
        "Accept", "application/json"
    )

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

**Passing a cookie:**

```
given()
    .cookie("sessionId", "ABC123")

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

**Passing multiple cookies:**

```
given()
    .cookies("sessionId", "ABC123",
             "userType", "admin")

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

**Remember:** Headers carry request metadata; cookies commonly maintain session-related information.

---

## 66. How do you validate response status and body?

We use Rest Assured assertions inside `then()`.

**Status code validation:**

```
given()
.when()
    .get("/api/employees")
.then()
    .statusCode(200);
```

**Response body validation:**

Assume the response is:

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "salary": 45000
}
```

Validation:

```
given()
.when()
    .get("/api/employees/101")
.then()
    .statusCode(200)
    .body("employeeId", equalTo(101))
    .body("employeeName", equalTo("Ramesh"))
    .body("salary", equalTo(45000));
```

**Validating multiple conditions:**

```
.then()
    .statusCode(200)
    .contentType("application/json")
    .header("Content-Type", containsString("application/json"))
    .body("employeeName", notNullValue());
```

**Remember:** Validate status code, response headers, content type and response body.

---

## 67. How do you extract values from a JSON response?

We use the `extract()` method with `path()` or `jsonPath()`.

Assume the response:

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "salary": 45000
}
```

**Using `path()`:**

```
Response response =
    given()
    .when()
        .get("/api/employees/101");

int id = response.path("employeeId");
String name = response.path("employeeName");
int salary = response.path("salary");

System.out.println(id);
System.out.println(name);
System.out.println(salary);
```

**Using `jsonPath()`:**

```
Response response =
    given()
    .when()
        .get("/api/employees/101");

JsonPath jsonPath = response.jsonPath();

int id = jsonPath.getInt("employeeId");
String name = jsonPath.getString("employeeName");
int salary = jsonPath.getInt("salary");
```

**Using `extract()`:**

```
int employeeId =
    given()
    .when()
        .get("/api/employees/101")
    .then()
        .statusCode(200)
    .extract()
        .path("employeeId");
```

**Remember:** Extraction means retrieving response values so that we can reuse or validate them.

---

## 68. What is JsonPath?

**JsonPath** is an expression language used to navigate and extract specific values from JSON documents.

It helps us access:

- Root-level fields.
- Nested JSON objects.
- Array elements.
- Specific values based on conditions.

Example JSON:

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "address": {
    "city": "Chennai",
    "state": "Tamil Nadu"
  },
  "skills": ["Java", "Selenium", "Rest Assured"]
}
```

| JsonPath        | Result     |
| --------------- | ---------- |
| `employeeId`    | 101        |
| `employeeName`  | Ramesh     |
| `address.city`  | Chennai    |
| `address.state` | Tamil Nadu |
| `skills[0]`     | Java       |
| `skills[1]`     | Selenium   |

**Example:**

```
String city = response.jsonPath().getString("address.city");
```

**Remember:** JsonPath helps us navigate JSON and retrieve specific data.

---

## 69. How do you validate nested JSON fields?

We use dot notation to access nested JSON properties.

Assume the response:

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "address": {
    "city": "Chennai",
    "state": "Tamil Nadu",
    "pincode": 600001
  }
}
```

**Validation using dot notation:**

```
given()
.when()
    .get("/api/employees/101")
.then()
    .statusCode(200)
    .body("address.city", equalTo("Chennai"))
    .body("address.state", equalTo("Tamil Nadu"))
    .body("address.pincode", equalTo(600001));
```

**Extracting nested values:**

```
Response response =
    given()
    .when()
        .get("/api/employees/101");

String city = response.jsonPath().getString("address.city");
String state = response.jsonPath().getString("address.state");
```

**Remember:** Use dot notation to access nested JSON objects.

---

## 70. How do you validate JSON arrays?

We use array indexes, `size()`, `contains()` and Hamcrest matchers.

Assume the response:

```
{
  "employees": [
    {
      "employeeId": 101,
      "employeeName": "Ramesh"
    },
    {
      "employeeId": 102,
      "employeeName": "Kumar"
    }
  ]
}
```

**1. Validate array size:**

```
.then()
    .body("employees.size()", equalTo(2));
```

**2. Validate first element:**

```
.then()
    .body("employees[0].employeeId", equalTo(101))
    .body("employees[0].employeeName", equalTo("Ramesh"));
```

**3. Validate values in an array:**

```
.then()
    .body("employees.employeeName", hasItems("Ramesh", "Kumar"));
```

**4. Validate array is not empty:**

```
.then()
    .body("employees", not(empty()));
```

**5. Extract array values:**

```
Response response =
    given()
    .when()
        .get("/api/employees");

List<String> names =
    response.jsonPath().getList("employees.employeeName");

System.out.println(names);
```

**Remember:** Validate array size, elements, values, ordering (if required) and empty-array behavior.

---

## 71. How do you serialize a Java object into JSON?

**Serialization** means converting a Java object into a JSON request payload.

Rest Assured supports serialization through libraries such as Jackson and Gson.

**Step 1: Create a POJO class.**

```
public class Employee {

    private int employeeId;
    private String employeeName;
    private int salary;

    public Employee() {
    }

    public Employee(int employeeId, String employeeName, int salary) {
        this.employeeId = employeeId;
        this.employeeName = employeeName;
        this.salary = salary;
    }

    public int getEmployeeId() {
        return employeeId;
    }

    public String getEmployeeName() {
        return employeeName;
    }

    public int getSalary() {
        return salary;
    }
}
```

**Step 2: Create an object.**

```
Employee employee = new Employee(101, "Ramesh", 45000);
```

**Step 3: Pass the object as the request body.**

```
given()
    .contentType("application/json")
    .body(employee)

.when()
    .post("/api/employees")

.then()
    .statusCode(201);
```

Rest Assured uses a supported object mapper, such as Jackson, to convert the Java object into JSON.

**JSON generated:**

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "salary": 45000
}
```

**Remember:** Java Object → JSON = Serialization.

---

## 72. What is deserialization?

**Deserialization** means converting a JSON response into a Java object.

It is the reverse of serialization.

**JSON response:**

```
{
  "employeeId": 101,
  "employeeName": "Ramesh",
  "salary": 45000
}
```

**Java POJO:**

```
public class Employee {

    private int employeeId;
    private String employeeName;
    private int salary;

    public int getEmployeeId() {
        return employeeId;
    }

    public String getEmployeeName() {
        return employeeName;
    }

    public int getSalary() {
        return salary;
    }
}
```

**Deserialization using Rest Assured:**

```
Employee employee =
    given()
    .when()
        .get("/api/employees/101")
    .then()
        .statusCode(200)
    .extract()
        .as(Employee.class);

System.out.println(employee.getEmployeeId());
System.out.println(employee.getEmployeeName());
System.out.println(employee.getSalary());
```

**Remember:**

| Operation       | Conversion         |
| --------------- | ------------------ |
| Serialization   | Java Object → JSON |
| Deserialization | JSON → Java Object |

---

## 73. How do you create POJO classes for request payloads?

POJO stands for **Plain Old Java Object**.

We create POJO classes to represent JSON request and response structures using Java fields, constructors, getters and setters.

**Example JSON request:**

```
{
  "employeeName": "Ramesh",
  "salary": 45000,
  "department": {
    "departmentId": 10,
    "departmentName": "Testing"
  }
}
```

**Step 1: Create Department POJO.**

```
public class Department {

    private int departmentId;
    private String departmentName;

    public Department() {
    }

    public Department(int departmentId, String departmentName) {
        this.departmentId = departmentId;
        this.departmentName = departmentName;
    }

    public int getDepartmentId() {
        return departmentId;
    }

    public void setDepartmentId(int departmentId) {
        this.departmentId = departmentId;
    }

    public String getDepartmentName() {
        return departmentName;
    }

    public void setDepartmentName(String departmentName) {
        this.departmentName = departmentName;
    }
}
```

**Step 2: Create Employee POJO.**

```
public class Employee {

    private String employeeName;
    private int salary;
    private Department department;

    public Employee() {
    }

    public Employee(String employeeName, int salary, Department department) {
        this.employeeName = employeeName;
        this.salary = salary;
        this.department = department;
    }

    public String getEmployeeName() {
        return employeeName;
    }

    public int getSalary() {
        return salary;
    }

    public Department getDepartment() {
        return department;
    }
}
```

**Step 3: Create objects and send the request.**

```
Department department = new Department(10, "Testing");

Employee employee =
    new Employee("Ramesh", 45000, department);

given()
    .contentType("application/json")
    .body(employee)

.when()
    .post("/api/employees")

.then()
    .statusCode(201);
```

**Remember:** For nested JSON objects, create separate POJO classes and include them as fields in the parent POJO.

---

## 74. What is the difference between `Response` and `ValidatableResponse`?

| Response                                           | ValidatableResponse                           |
| -------------------------------------------------- | --------------------------------------------- |
| Represents the actual HTTP response                | Provides methods to validate the response     |
| Used to extract response data                      | Used to perform assertions                    |
| Supports `path()`, `jsonPath()`, `getStatusCode()` | Supports `statusCode()`, `body()`, `header()` |
| Can store response for later use                   | Commonly used in the `then()` stage           |

**Response example:**

```
Response response =
    given()
    .when()
        .get("/api/employees/101");

int statusCode = response.getStatusCode();

String name = response.jsonPath().getString("employeeName");

System.out.println(statusCode);
System.out.println(name);
```

**ValidatableResponse example:**

```
ValidatableResponse validatableResponse =
    given()
    .when()
        .get("/api/employees/101")
    .then()
        .statusCode(200)
        .body("employeeName", equalTo("Ramesh"));
```

**Remember:**

- `Response` → Read and extract response data.
- `ValidatableResponse` → Validate response data.

---

## 75. What is request and response specification?

Specifications allow us to create reusable common configurations instead of repeating the same code in every test.

There are two types:

1. Request Specification
2. Response Specification

### A. Request Specification

Used to define common request details:

- Base URI
- Headers
- Authentication
- Content type
- Common parameters

**Example:**

```
RequestSpecification requestSpec =
    new RequestSpecBuilder()
        .setBaseUri("https://qademo.com")
        .setContentType("application/json")
        .addHeader("Accept", "application/json")
        .build();
```

Using it:

```
given()
    .spec(requestSpec)

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

### B. Response Specification

Used to define common response validations.

**Example:**

```
ResponseSpecification responseSpec =
    new ResponseSpecBuilder()
        .expectStatusCode(200)
        .expectContentType("application/json")
        .build();
```

Using it:

```
given()
    .spec(requestSpec)

.when()
    .get("/api/employees")

.then()
    .spec(responseSpec);
```

**Remember:** Specifications improve code reusability and reduce duplication in API frameworks.

---

## 76. How do you implement API chaining in Rest Assured?

API chaining means using the response of one API as input for another API.

**Example real-time scenario:**

1. Create an employee.
2. Extract the generated employee ID.
3. Use that ID in the GET API.
4. Validate the employee details.

**Step 1: Create an employee.**

```
Response response =
    given()
        .contentType("application/json")
        .body("{\"employeeName\":\"Ramesh\",\"salary\":45000}")

    .when()
        .post("/api/employees");

response.then().statusCode(201);
```

**Step 2: Extract employee ID.**

```
int employeeId = response.jsonPath().getInt("employeeId");
```

**Step 3: Pass the extracted ID to the next API.**

```
given()
    .pathParam("id", employeeId)

.when()
    .get("/api/employees/{id}")

.then()
    .statusCode(200)
    .body("employeeId", equalTo(employeeId))
    .body("employeeName", equalTo("Ramesh"));
```

**Complete flow:**

```
POST /employees
       |
       v
Create Employee
       |
       v
Extract employeeId
       |
       v
GET /employees/{employeeId}
       |
       v
Validate Employee Details
```

**Remember:** API chaining connects multiple APIs by passing dynamic values from one response to another request.

---

## 77. How do you validate response time?

We use `time()` to get the response time in milliseconds.

**Example:**

```
long responseTime =
    given()
    .when()
        .get("/api/employees")
    .then()
        .statusCode(200)
    .extract()
        .time();

System.out.println("Response Time: " + responseTime + " ms");
```

**Validate response time:**

```
long responseTime =
    given()
    .when()
        .get("/api/employees")
    .then()
        .statusCode(200)
    .extract()
        .time();

Assert.assertTrue(
    responseTime < 2000,
    "API response time exceeded 2 seconds"
);
```

**Using a time unit:**

```
long responseTime =
    given()
    .when()
        .get("/api/employees")
    .then()
        .extract()
        .timeIn(TimeUnit.SECONDS);
```

**Important:** The acceptable response time should come from the API's performance requirement or SLA. A single response-time assertion is not a complete load or performance test.

**Remember:** `time()` returns response time in milliseconds by default.

---

## 78. How do you validate JSON schema?

JSON Schema validates the structure of a JSON response.

It checks:

- Required properties.
- Data types.
- Property formats.
- Nested objects.
- Arrays.
- Additional properties, if restricted by the schema.

**Step 1: Add the JSON schema validator dependency.**

```
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>json-schema-validator</artifactId>
    <version>5.5.6</version>
    <scope>test</scope>
</dependency>
```

Use a version compatible with the Rest Assured version in your project.

**Step 2: Create a schema file.**

File location:

`src/test/resources/employee-schema.json`

```
{
  "type": "object",
  "required": [
    "employeeId",
    "employeeName",
    "salary"
  ],
  "properties": {
    "employeeId": {
      "type": "integer"
    },
    "employeeName": {
      "type": "string"
    },
    "salary": {
      "type": "integer"
    }
  }
}
```

**Step 3: Validate the schema.**

```
given()
.when()
    .get("/api/employees/101")
.then()
    .statusCode(200)
    .body(
        matchesJsonSchemaInClasspath("employee-schema.json")
    );
```

Static import:

```
import static io.restassured.module.jsv.JsonSchemaValidator.matchesJsonSchemaInClasspath;
```

**Remember:** Normal JSON assertions validate specific values; JSON Schema validation checks the overall response structure and data types.

---

## 79. How do you upload a file through an API?

Rest Assured provides the `multiPart()` method to upload files.

**Example:**

```
File file = new File("src/test/resources/resume.pdf");

given()
    .multiPart("file", file)

.when()
    .post("/api/employees/upload")

.then()
    .statusCode(200);
```

Here:

- `file` is the multipart form field name expected by the API.
- `file` object represents the local file.
- `multiPart()` attaches the file to the request.

**Validating the upload response:**

```
given()
    .multiPart("file", file)

.when()
    .post("/api/employees/upload")

.then()
    .statusCode(200)
    .body("message", equalTo("File uploaded successfully"));
```

The endpoint, field name, status code and response message must match the actual API contract.

**Remember:** Use `multiPart()` to upload files.

---

## 80. How do you test APIs with multipart form data?

Multipart form data is used when an API accepts multiple types of data in one request, such as:

- Text fields.
- Files.
- Images.
- Documents.

**Example scenario:** Employee registration with a profile photo.

Request contains:

| Field        | Value       |
| ------------ | ----------- |
| employeeName | Ramesh      |
| department   | Testing     |
| profilePhoto | profile.jpg |

**Rest Assured example:**

```
File photo = new File("src/test/resources/profile.jpg");

given()
    .multiPart("employeeName", "Ramesh")
    .multiPart("department", "Testing")
    .multiPart("profilePhoto", photo)

.when()
    .post("/api/employees/register")

.then()
    .statusCode(201);
```

### Multipart API test scenarios

| Test Scenario                    | Expected Result                       |
| -------------------------------- | ------------------------------------- |
| Upload valid file                | File uploaded successfully            |
| Upload without file              | Validation error if file is mandatory |
| Upload invalid file type         | File type rejected                    |
| Upload file exceeding size limit | File size rejected                    |
| Upload empty file                | Handled according to API contract     |
| Missing mandatory text field     | Validation error                      |
| Invalid text field               | Validation error                      |
| Upload multiple files            | All supported files uploaded          |
| Upload duplicate file            | Handled according to business rules   |
| Upload without authentication    | 401 or applicable authorization error |

**Important:** Do not manually set the multipart `Content-Type` header in ordinary Rest Assured multipart requests. Let the HTTP client generate the boundary.

**Remember:** `multiPart()` supports both file uploads and multipart form fields.

---

# Quick Revision – Questions 61–80

| Topic                  | Important Method / Concept       |
| ---------------------- | -------------------------------- |
| Rest Assured           | Java API automation library      |
| BDD                    | Given → When → Then              |
| Request preparation    | `given()`                        |
| Request execution      | `when()`                         |
| Response validation    | `then()`                         |
| Path parameter         | `pathParam()`                    |
| Query parameter        | `queryParam()`                   |
| Headers                | `header()`, `headers()`          |
| Cookies                | `cookie()`, `cookies()`          |
| Response extraction    | `extract()`                      |
| JSON navigation        | `JsonPath`                       |
| Nested JSON            | Dot notation                     |
| JSON arrays            | Index, `size()`, `hasItems()`    |
| Serialization          | Java Object → JSON               |
| Deserialization        | JSON → Java Object               |
| POJO                   | Java class representing JSON     |
| Response               | Actual HTTP response             |
| ValidatableResponse    | Response assertions              |
| Request specification  | Reusable request configuration   |
| Response specification | Reusable response validation     |
| API chaining           | Extract and reuse dynamic values |
| Response time          | `time()`                         |
| JSON schema            | `matchesJsonSchemaInClasspath()` |
| File upload            | `multiPart()`                    |

## Practical SDET Checklist

- Send GET, POST, PUT, PATCH and DELETE requests.
- Pass path parameters and query parameters.
- Pass headers, cookies and authentication tokens.
- Validate status codes, headers and response bodies.
- Extract response values using JsonPath.
- Validate nested JSON objects and arrays.
- Create POJO classes for request payloads.
- Perform serialization and deserialization.
- Create reusable request and response specifications.
- Implement API chaining.
- Validate response time against requirements.
- Validate JSON schemas.
- Upload files and test multipart form data.

**Next step:** Practise questions 71–80 in your Rest Assured framework, especially POJO serialization, deserialization, specifications, API chaining and JSON Schema validation.
