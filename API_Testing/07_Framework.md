## 81. Explain your API automation framework architecture.

My API automation framework is designed using **Java, Rest Assured, TestNG, Maven, and Extent Reports/Allure**.

I follow a layered architecture to separate test cases, reusable methods, configurations and reporting.

### Framework architecture

```text
API Automation Framework
│
├── src/test/java
│   │
│   ├── tests
│   │   ├── EmployeeTests.java
│   │   ├── AuthenticationTests.java
│   │   └── DepartmentTests.java
│   │
│   ├── base
│   │   └── BaseTest.java
│   │
│   ├── specifications
│   │   └── RequestSpecifications.java
│   │
│   ├── endpoints
│   │   └── Routes.java
│   │
│   ├── payloads
│   │   └── EmployeePayload.java
│   │
│   ├── utils
│   │   ├── ConfigReader.java
│   │   ├── TokenManager.java
│   │   ├── ExcelUtils.java
│   │   └── JsonUtils.java
│   │
│   └── listeners
│       └── TestListener.java
│
├── src/test/resources
│   ├── config.properties
│   ├── testdata
│   └── schemas
│
├── logs
├── reports
│
├── testng.xml
└── pom.xml
```

### Main components

| Component | Responsibility |
|---|---|
| Tests | Contains API test cases |
| BaseTest | Common test setup and teardown |
| Specifications | Reusable request/response specifications |
| Routes | Maintains API endpoint paths |
| Payloads | Manages request payloads |
| Utils | Contains reusable utility methods |
| ConfigReader | Reads environment configurations |
| TokenManager | Manages authentication tokens |
| Listeners | Handles test execution events |
| Logs | Stores execution logs |
| Reports | Stores test execution reports |
| TestNG XML | Controls test execution |
| pom.xml | Manages dependencies |

**Interview answer:** My framework follows a modular architecture. I separate test cases, configurations, reusable utilities, payloads, authentication, logging and reporting to improve maintainability and reusability.

---

## 82. How did you design your framework from scratch?

I follow these steps when creating an API automation framework.

| Step | Implementation |
|---|---|
| 1 | Create a Maven project |
| 2 | Add Rest Assured and TestNG dependencies |
| 3 | Create the package structure |
| 4 | Create configuration management |
| 5 | Create BaseTest |
| 6 | Create API routes |
| 7 | Create reusable request specifications |
| 8 | Create request payload management |
| 9 | Implement authentication/token management |
| 10 | Write reusable API methods |
| 11 | Implement test cases and assertions |
| 12 | Add logging |
| 13 | Add TestNG listeners |
| 14 | Integrate Extent Reports or Allure |
| 15 | Configure smoke and regression suites |
| 16 | Integrate with Jenkins |

### Example Maven dependencies

```xml
<dependencies>

    <dependency>
        <groupId>io.rest-assured</groupId>
        <artifactId>rest-assured</artifactId>
        <version>5.5.6</version>
        <scope>test</scope>
    </dependency>

    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.12.0</version>
        <scope>test</scope>
    </dependency>

</dependencies>
```

Use dependency versions compatible with your project.

**Interview answer:** I started with Maven setup and dependencies, then created the package structure, configuration management, BaseTest, reusable specifications, authentication utilities, test cases, logging, reporting and Jenkins integration.

---

## 83. What is the purpose of BaseTest?

`BaseTest` is a parent class that contains common setup and teardown methods required by multiple test classes.

It avoids duplicating common configurations in every test class.

### Example

```java
public class BaseTest {

    @BeforeClass
    public void setup() {

        RestAssured.baseURI =
            ConfigReader.getProperty("baseURI");

    }

    @AfterClass
    public void tearDown() {

        RestAssured.reset();
    }
}
```

### Using BaseTest

```java
public class EmployeeTests extends BaseTest {

    @Test
    public void getEmployees() {

        given()
        .when()
            .get("/api/employees")
        .then()
            .statusCode(200);
    }
}
```

### What can we maintain in BaseTest?

- Environment configuration initialization.
- Common test setup.
- Common test teardown.
- Request specification initialization.
- Authentication setup, when appropriate.
- Common test-level initialization.

**Remember:** BaseTest provides common setup and teardown functionality for test classes.

---

## 84. How do you manage environment-specific configurations?

I use a properties file to maintain environment-specific details.

For example:

### config.properties

```properties
baseURI=https://qademo.com
username=testuser
password=testpassword
timeout=5000
```

For multiple environments, I maintain separate files:

```text
src/test/resources/config/
    dev.properties
    qa.properties
    uat.properties
    prod.properties
```

### Example: ConfigReader

```java
public class ConfigReader {

    private static Properties properties;

    public static void loadConfig(String environment)
            throws IOException {

        properties = new Properties();

        FileInputStream fis =
            new FileInputStream(
                "src/test/resources/config/"
                + environment + ".properties"
            );

        properties.load(fis);
    }

    public static String getProperty(String key) {

        return properties.getProperty(key);
    }
}
```

### Loading QA configuration

```java
ConfigReader.loadConfig("qa");

String baseURI =
    ConfigReader.getProperty("baseURI");
```

### Running from Maven

```bash
mvn test -Denv=qa
```

The framework can read the environment using:

```java
String environment =
    System.getProperty("env", "qa");
```

**Important:** Do not commit real passwords, access tokens or other secrets to source control. Use Jenkins credentials or environment variables for sensitive values.

**Remember:** Maintain separate configuration files and select the environment dynamically.

---

## 85. How do you manage request payloads?

I manage request payloads using three common approaches.

### Approach 1: JSON files

Store JSON files inside test resources.

`src/test/resources/payloads/createEmployee.json`

```json
{
  "employeeName": "Ramesh",
  "salary": 45000,
  "departmentId": 10
}
```

Read the payload:

```java
String payload =
    new String(
        Files.readAllBytes(
            Paths.get("src/test/resources/payloads/createEmployee.json")
        ),
        StandardCharsets.UTF_8
    );
```

Pass it to the API:

```java
given()
    .contentType("application/json")
    .body(payload)
.when()
    .post("/api/employees")
.then()
    .statusCode(201);
```

### Approach 2: POJO classes

```java
Employee employee =
    new Employee("Ramesh", 45000, 10);

given()
    .contentType("application/json")
    .body(employee)
.when()
    .post("/api/employees")
.then()
    .statusCode(201);
```

### Approach 3: Dynamic JSON creation

```java
Map<String, Object> payload = new HashMap<>();

payload.put("employeeName", "Ramesh");
payload.put("salary", 45000);
payload.put("departmentId", 10);
```

**When do we use each approach?**

| Approach | Suitable for |
|---|---|
| JSON files | Static or reusable payloads |
| POJO | Structured request objects |
| HashMap | Dynamic payload creation |

**Remember:** JSON files, POJOs and Maps are common ways to manage request payloads.

---

## 86. How do you manage authentication tokens?

I use a reusable TokenManager utility class.

The token is generated using the login API and stored for subsequent API requests.

### Step 1: Create TokenManager

```java
public class TokenManager {

    private static String token;

    public static String getToken() {

        if (token == null) {

            Response response =
                given()
                    .contentType("application/json")
                    .body("{\"username\":\"testuser\","
                        + "\"password\":\"testpassword\"}")

                .when()
                    .post("/api/auth/login");

            response.then().statusCode(200);

            token =
                response.jsonPath().getString("accessToken");
        }

        return token;
    }
}
```

### Step 2: Use the token

```java
given()
    .header("Authorization",
        "Bearer " + TokenManager.getToken())

.when()
    .get("/api/employees")

.then()
    .statusCode(200);
```

### Real-time considerations

- Generate a token when required.
- Reuse it while it is valid.
- Refresh or regenerate expired tokens.
- Avoid generating a token before every test unnecessarily.
- Never print sensitive tokens in logs.
- In parallel execution, use thread-safe token handling and avoid sharing user-specific tokens incorrectly.

**Remember:** TokenManager centralizes authentication token generation and reuse.

---

## 87. How do you implement reusable methods?

I create utility or service classes for commonly repeated operations.

For example, instead of writing GET request logic in every test, I create a reusable method.

### Example: ApiUtils

```java
public class ApiUtils {

    public static Response getRequest(
            String endpoint,
            String token) {

        return given()
                .header("Authorization", "Bearer " + token)
            .when()
                .get(endpoint);
    }

    public static Response postRequest(
            String endpoint,
            Object payload,
            String token) {

        return given()
                .header("Authorization", "Bearer " + token)
                .contentType("application/json")
                .body(payload)
            .when()
                .post(endpoint);
    }
}
```

### Using reusable methods

```java
@Test
public void getEmployeeTest() {

    Response response =
        ApiUtils.getRequest(
            "/api/employees/101",
            TokenManager.getToken()
        );

    response.then().statusCode(200);
}
```

### Common reusable methods

| Method | Purpose |
|---|---|
| getRequest() | Execute GET |
| postRequest() | Execute POST |
| putRequest() | Execute PUT |
| patchRequest() | Execute PATCH |
| deleteRequest() | Execute DELETE |
| getToken() | Generate authentication token |
| getPayload() | Read JSON payload |
| getConfig() | Read configuration |

**Remember:** Reusable methods reduce duplicate code and improve maintainability.

---

## 88. How do you implement logging?

I use SLF4J with Log4j2 to maintain execution logs.

Logging helps us understand:
- Which test case was executed.
- Which API endpoint was called.
- What operation was performed.
- Whether the test passed or failed.
- What exception occurred.

### Example

```java
private static final Logger log =
    LoggerFactory.getLogger(EmployeeTests.class);

@Test
public void getEmployeeTest() {

    log.info("Starting get employee test");

    Response response =
        given()
        .when()
            .get("/api/employees/101");

    log.info("Response status: {}",
        response.getStatusCode());

    Assert.assertEquals(
        response.getStatusCode(), 200
    );

    log.info("Get employee test completed");
}
```

### Common logging levels

| Level | Purpose |
|---|---|
| TRACE | Very detailed execution information |
| DEBUG | Debugging information |
| INFO | Normal execution information |
| WARN | Unexpected but recoverable situations |
| ERROR | Errors and failures |

**Remember:** Logging helps with debugging, troubleshooting and execution tracking.

---

## 89. How do you capture request and response logs?

Rest Assured provides built-in logging filters.

### Log all request details

```java
given()
    .log().all()

.when()
    .get("/api/employees")

.then()
    .statusCode(200)
    .log().all();
```

### Log request details

```java
given()
    .log().method()
    .log().uri()
    .log().headers()
    .log().body()
.when()
    .post("/api/employees");
```

### Log response details

```java
given()
.when()
    .get("/api/employees")
.then()
    .log().status()
    .log().headers()
    .log().body();
```

### Log only when validation fails

```java
given()
.when()
    .get("/api/employees")
.then()
    .log().ifValidationFails()
    .statusCode(200);
```

### Save logs to a file

We can configure Log4j2 to write logs into:

```text
logs/test_logging.log
```

For a framework, I prefer centralized logging using filters or reusable methods instead of repeating logging statements in every test.

**Security consideration:** Mask passwords, authorization tokens, cookies and sensitive personal data before storing request/response logs.

**Remember:** Rest Assured logging helps capture request and response details for debugging.

---

## 90. How do you generate Extent Reports or Allure Reports?

Reporting helps us understand test execution results.

It provides:
- Total test cases.
- Passed tests.
- Failed tests.
- Skipped tests.
- Execution details.
- Failure information.

### A. Extent Reports

Add the Extent Reports dependency.

```xml
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>5.1.2</version>
</dependency>
```

### Basic implementation

```java
public class ExtentManager {

    public static ExtentReports extent;

    public static ExtentReports getInstance() {

        if (extent == null) {

            ExtentSparkReporter spark =
                new ExtentSparkReporter(
                    "reports/API_Report.html"
                );

            extent = new ExtentReports();
            extent.attachReporter(spark);
        }

        return extent;
    }
}
```

### Creating a test report

```java
ExtentReports extent =
    ExtentManager.getInstance();

ExtentTest test =
    extent.createTest("Get Employee API");

test.pass("Status code validated successfully");

extent.flush();
```

In a real framework, connect TestNG listeners to Extent Reports so that pass, fail and skip events are captured automatically.

### B. Allure Reports

Add the Allure TestNG dependency and configure the compatible Allure Maven plugin.

Example TestNG dependency:

```xml
<dependency>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-testng</artifactId>
    <version>2.29.1</version>
    <scope>test</scope>
</dependency>
```

Annotate tests:

```java
@Epic("Employee API")
@Feature("Employee Management")
@Test
public void getEmployeeTest() {

    given()
    .when()
        .get("/api/employees/101")
    .then()
        .statusCode(200);
}
```

Generate the report:

```bash
mvn clean test
allure serve target/allure-results
```

The Allure command-line tool must be installed and available in PATH.

**Difference:**

| Extent Reports | Allure Reports |
|---|---|
| HTML reporting library | Test reporting framework |
| Flexible custom reporting | Structured test reports |
| Integrates with TestNG | Integrates with TestNG |
| Supports logs and custom details | Supports steps, labels, attachments and history |

**Remember:** TestNG listeners can connect test execution events with reporting tools.

---

## 91. How do you implement TestNG DataProviders?

DataProvider allows us to execute the same test with multiple sets of input data.

### Example

```java
@DataProvider(name = "employeeData")
public Object[][] getEmployeeData() {

    return new Object[][] {
        {101, "Ramesh"},
        {102, "Kumar"},
        {103, "Ravi"}
    };
}
```

### Using DataProvider

```java
@Test(dataProvider = "employeeData")
public void getEmployeeTest(
        int employeeId,
        String employeeName) {

    given()
        .pathParam("id", employeeId)

    .when()
        .get("/api/employees/{id}")

    .then()
        .statusCode(200)
        .body("employeeName", equalTo(employeeName));
}
```

### DataProvider from Excel or CSV

We can also read test data from:
- Excel files.
- CSV files.
- JSON files.
- Database tables.

**Remember:** DataProvider supports data-driven testing by executing one test method with multiple input combinations.

---

## 92. How do you execute tests in parallel?

TestNG supports parallel execution through `testng.xml`.

### Example testng.xml

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="API Suite" parallel="tests" thread-count="3">

    <test name="Employee Tests">
        <classes>
            <class name="tests.EmployeeTests"/>
        </classes>
    </test>

    <test name="Department Tests">
        <classes>
            <class name="tests.DepartmentTests"/>
        </classes>
    </test>

    <test name="Authentication Tests">
        <classes>
            <class name="tests.AuthenticationTests"/>
        </classes>
    </test>

</suite>
```

### Parallel execution options

| Option | Meaning |
|---|---|
| `parallel="tests"` | Executes test tags in parallel |
| `parallel="classes"` | Executes classes in parallel |
| `parallel="methods"` | Executes test methods in parallel |
| `parallel="instances"` | Executes test class instances in parallel |

### Important considerations

- Avoid shared mutable test data.
- Use independent test accounts where required.
- Use unique test data.
- Avoid static mutable response or token variables.
- Use `ThreadLocal` when thread-specific state is needed.
- Ensure tests do not depend on execution order.

**Remember:** TestNG parallel execution reduces execution time, but the framework must be thread-safe.

---

## 93. How do you handle flaky API tests?

A flaky test is a test that sometimes passes and sometimes fails without any relevant application change.

### Common causes

| Cause | Example |
|---|---|
| Network issues | Temporary connection failure |
| Timing issues | Backend processing not completed |
| Shared test data | Multiple tests update the same employee |
| Token expiration | Token expires during execution |
| Environment instability | QA server temporarily unavailable |
| Test dependency | One test expects another test's data |

### How I handle flaky tests

1. Identify the actual failure reason.
2. Check request and response logs.
3. Verify the API environment.
4. Use independent test data.
5. Avoid hardcoded or expired tokens.
6. Use polling for asynchronous operations.
7. Configure timeouts appropriately.
8. Retry only transient failures.
9. Fix the root cause rather than hiding the failure.

**Example:** If an API creates a resource asynchronously, I use polling to check whether the resource is available instead of immediately assuming that it is ready.

**Remember:** First identify and fix the root cause. Do not use retries as a replacement for proper debugging.

---

## 94. How do you implement retry mechanisms?

Retry mechanisms execute a failed test again based on a defined policy.

TestNG provides `IRetryAnalyzer`.

### Step 1: Create RetryAnalyzer

```java
public class RetryAnalyzer implements IRetryAnalyzer {

    private int retryCount = 0;

    private static final int maxRetryCount = 2;

    @Override
    public boolean retry(ITestResult result) {

        if (retryCount < maxRetryCount) {

            retryCount++;

            return true;
        }

        return false;
    }
}
```

### Step 2: Apply it to a test

```java
@Test(retryAnalyzer = RetryAnalyzer.class)
public void getEmployeeTest() {

    given()
    .when()
        .get("/api/employees/101")
    .then()
        .statusCode(200);
}
```

### Execution

```text
First execution  → Failed
Second execution → Failed
Third execution  → Passed
```

### Important considerations

- Limit the retry count.
- Retry only suitable transient failures.
- Capture the original failure.
- Report retry attempts.
- Do not retry every assertion failure.
- Be especially careful with POST, payment and other non-idempotent operations.

**Remember:** `IRetryAnalyzer` is a TestNG mechanism for retrying failed test methods.

---

## 95. How do you manage test dependencies?

Test dependencies mean one test requires another test to execute first.

TestNG provides `dependsOnMethods` and `dependsOnGroups`.

### Example: dependsOnMethods

```java
@Test
public void createEmployee() {

    // Create employee
}

@Test(dependsOnMethods = "createEmployee")
public void getEmployee() {

    // Retrieve created employee
}

@Test(dependsOnMethods = "getEmployee")
public void updateEmployee() {

    // Update employee
}
```

Execution flow:

```text
Create Employee
       |
       v
Get Employee
       |
       v
Update Employee
```

### Example: dependsOnGroups

```java
@Test(groups = "authentication")
public void loginTest() {
    // Login
}

@Test(
    dependsOnGroups = "authentication",
    groups = "employee"
)
public void getEmployeeTest() {
    // Get employee
}
```

### Real-time recommendation

For independent API tests, I prefer not to depend on the execution order of other test methods.

Instead, I create the required data through reusable API methods or setup methods and clean it up afterward.

**Remember:** Use TestNG dependencies when execution order is genuinely required, but keep tests independent whenever possible.

---

## 96. How do you organize test classes and utility classes?

I separate test classes from reusable framework components.

### Example package structure

```text
src/test/java
│
├── tests
│   ├── EmployeeTests.java
│   ├── DepartmentTests.java
│   └── AuthenticationTests.java
│
├── base
│   └── BaseTest.java
│
├── endpoints
│   └── Routes.java
│
├── payloads
│   └── EmployeePayload.java
│
├── services
│   └── EmployeeService.java
│
├── specifications
│   └── RequestSpecifications.java
│
├── utils
│   ├── ConfigReader.java
│   ├── TokenManager.java
│   ├── JsonUtils.java
│   └── ExcelUtils.java
│
└── listeners
    └── TestListener.java
```

### Responsibilities

| Package | Responsibility |
|---|---|
| tests | Test methods and assertions |
| base | Common setup and teardown |
| endpoints | API endpoint paths |
| payloads | Request payload creation |
| services | Reusable API operations |
| specifications | Request/response specifications |
| utils | Common helper methods |
| listeners | TestNG execution events |

**Remember:** Keep test logic, API operations and utility logic separate.

---

## 97. How do you handle test data creation and cleanup?

I create the required test data before execution and clean it up after the test where appropriate.

### Example: Create, validate and delete employee

```java
@Test
public void employeeLifecycleTest() {

    // Create employee
    Response createResponse =
        given()
            .contentType("application/json")
            .body("{\"employeeName\":\"Ramesh\","
                + "\"salary\":45000}")

        .when()
            .post("/api/employees");

    createResponse.then().statusCode(201);

    int employeeId =
        createResponse.jsonPath().getInt("employeeId");

    // Get employee
    given()
        .pathParam("id", employeeId)

    .when()
        .get("/api/employees/{id}")

    .then()
        .statusCode(200);

    // Delete employee
    given()
        .pathParam("id", employeeId)

    .when()
        .delete("/api/employees/{id}")

    .then()
        .statusCode(204);
}
```

### Common approaches

| Approach | Purpose |
|---|---|
| API setup | Create test data through APIs |
| Database setup | Insert test data where permitted |
| `@BeforeMethod` | Prepare data before a test |
| `@AfterMethod` | Clean up test data after a test |
| Unique test data | Avoid conflicts between tests |
| Test data files | Maintain reusable input data |

**Important:** Cleanup should run even when an assertion fails. Use TestNG teardown methods such as `@AfterMethod(alwaysRun = true)` and retain created resource IDs for cleanup.

**Remember:** Create → Execute → Validate → Cleanup.

---

## 98. How do you avoid hardcoding test data?

I maintain test data separately from test logic.

### Common approaches

1. Properties files for configuration.
2. JSON files for request payloads.
3. Excel and CSV for data-driven tests.
4. TestNG DataProviders.
5. Database for test data.
6. Faker libraries for generating dynamic data.

### Example: Dynamic email using Java

```java
String email =
    "ramesh" + System.currentTimeMillis() + "@test.com";
```

### Example: Faker

```java
Faker faker = new Faker();

String name = faker.name().fullName();

String email = faker.internet().emailAddress();

int salary = faker.number().numberBetween(20000, 80000);
```

### Passing dynamic data

```java
Map<String, Object> payload = new HashMap<>();

payload.put("employeeName", name);
payload.put("email", email);
payload.put("salary", salary);

given()
    .contentType("application/json")
    .body(payload)
.when()
    .post("/api/employees")
.then()
    .statusCode(201);
```

**Remember:** Keep test data external or generate it dynamically instead of hardcoding values in test methods.

---

## 99. How do you integrate your framework with Jenkins?

Jenkins is a CI/CD automation tool used to execute API automation tests automatically.

### Integration flow

```text
Developer Pushes Code to Git
             |
             v
       Jenkins Job
             |
             v
       Checkout Code
             |
             v
        Maven Build
             |
             v
      Execute TestNG
             |
             v
       Rest Assured
             |
             v
       API Execution
             |
             v
      Generate Reports
             |
             v
      Publish Reports
             |
             v
       Build Result
```

### Step 1: Create Jenkins job

- Open Jenkins.
- Create a new Pipeline or Freestyle project.
- Configure the Git repository.
- Configure Maven/JDK where required.

### Step 2: Execute Maven tests

```bash
mvn clean test
```

### Step 3: Execute a particular TestNG suite

```bash
mvn clean test -Dsurefire.suiteXmlFiles=testng.xml
```

### Step 4: Publish reports

Configure Jenkins to publish:
- TestNG/JUnit XML results.
- Extent HTML report.
- Allure report, using the appropriate Jenkins integration.

### Example Jenkins Pipeline

```groovy
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/username/APIFramework.git'
            }
        }

        stage('Execute API Tests') {
            steps {
                bat 'mvn clean test'
            }
        }

        stage('Publish Test Results') {
            steps {
                junit 'target/surefire-reports/*.xml'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reports/**',
                             allowEmptyArchive: true
        }
    }
}
```

For Windows Jenkins agents, `bat` is appropriate. For Linux agents, use `sh`.

**Remember:** Jenkins automatically checks out code, executes Maven tests and publishes test results.

---

## 100. How do you execute smoke and regression suites separately?

I use TestNG groups to categorize test cases.

### Step 1: Assign groups to test methods

```java
@Test(groups = {"smoke", "regression"})
public void getEmployeeTest() {
    // GET employee
}

@Test(groups = {"regression"})
public void updateEmployeeTest() {
    // UPDATE employee
}

@Test(groups = {"regression"})
public void deleteEmployeeTest() {
    // DELETE employee
}

@Test(groups = {"smoke", "regression"})
public void loginTest() {
    // Login
}
```

### Step 2: Create Smoke Suite

`smoke.xml`

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="Smoke Suite">

    <test name="Smoke Tests">

        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>

        <packages>
            <package name="tests.*"/>
        </packages>

    </test>

</suite>
```

### Step 3: Create Regression Suite

`regression.xml`

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="Regression Suite">

    <test name="Regression Tests">

        <groups>
            <run>
                <include name="regression"/>
            </run>
        </groups>

        <packages>
            <package name="tests.*"/>
        </packages>

    </test>

</suite>
```

### Step 4: Execute separately

**Smoke execution:**

```bash
mvn clean test -Dsurefire.suiteXmlFiles=smoke.xml
```

**Regression execution:**

```bash
mvn clean test -Dsurefire.suiteXmlFiles=regression.xml
```

### Difference between smoke and regression

| Smoke Testing | Regression Testing |
|---|---|
| Covers critical functionality | Covers broader application functionality |
| Smaller test suite | Larger test suite |
| Faster execution | Takes more time |
| Checks build stability | Checks existing functionality after changes |
| Often executed after a new build | Often executed before releases and after significant changes |

**Remember:** TestNG groups allow us to categorize and execute smoke and regression suites separately.

---

# Quick Revision – Questions 81–100

| Question | Important Concept |
|---|---|
| 81 | Framework architecture |
| 82 | Framework development steps |
| 83 | BaseTest |
| 84 | Properties files and environments |
| 85 | JSON, POJO, HashMap |
| 86 | TokenManager |
| 87 | Reusable methods |
| 88 | SLF4J + Log4j2 |
| 89 | Rest Assured logging |
| 90 | Extent Reports / Allure |
| 91 | TestNG DataProvider |
| 92 | Parallel execution |
| 93 | Flaky test handling |
| 94 | IRetryAnalyzer |
| 95 | dependsOnMethods / dependsOnGroups |
| 96 | Package structure |
| 97 | Test data creation and cleanup |
| 98 | Dynamic test data |
| 99 | Jenkins integration |
| 100 | TestNG groups |

## Practical SDET Framework Checklist

- [ ] Build a Maven-based Rest Assured framework.
- [ ] Implement BaseTest.
- [ ] Create ConfigReader for QA/UAT/Dev.
- [ ] Create reusable request and response specifications.
- [ ] Implement POJO and JSON payload management.
- [ ] Implement TokenManager.
- [ ] Create reusable GET/POST/PUT/PATCH/DELETE methods.
- [ ] Implement SLF4J and Log4j2.
- [ ] Capture request and response logs.
- [ ] Integrate TestNG listeners.
- [ ] Generate Extent or Allure reports.
- [ ] Implement DataProviders.
- [ ] Execute tests in parallel.
- [ ] Implement retry handling for transient failures.
- [ ] Implement test data creation and cleanup.
- [ ] Integrate with Jenkins.
- [ ] Configure separate smoke and regression suites.
