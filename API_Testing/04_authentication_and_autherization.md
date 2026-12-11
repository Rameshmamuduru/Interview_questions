# API Security Testing – Interview Questions (41–50)

## 41. What is authentication and authorization?

**Authentication** verifies who the user is.

**Authorization** verifies what the authenticated user is allowed to access or perform.

### Example

Consider a banking application.

- Customer logs in using username and password.
- The application verifies the customer's identity. This is authentication.
- The customer can view their own account but cannot access the admin dashboard. This is authorization.

| Authentication | Authorization |
|---|---|
| Verifies user identity. | Verifies user permissions. |
| Answers: Who are you? | Answers: What can you access? |
| Usually happens first. | Happens after authentication. |
| Example: Login with username and password. | Example: Customer can view account details but cannot approve loans. |

**SDET testing scenarios:**

1. Verify valid credentials.
2. Verify invalid credentials.
3. Verify unauthenticated access is rejected.
4. Verify authenticated users can access permitted resources.
5. Verify users cannot access restricted resources.

---

## 42. What is the difference between Basic Auth and Bearer Token authentication?

Both are authentication mechanisms used to access APIs.

| Basic Authentication | Bearer Token Authentication |
|---|---|
| Uses username and password. | Uses an access token. |
| Credentials are Base64-encoded. | Token is sent directly in the Authorization header. |
| Credentials are sent with each authenticated request. | Client sends the token with each authenticated request. |
| Requires HTTPS to protect credentials in transit. | Requires HTTPS to protect the token in transit. |

### Basic Authentication example

```http
GET /api/employees
Authorization: Basic cmFtZXNoOnBhc3N3b3Jk
```

The value represents Base64-encoded username and password.

### Bearer Token example

```http
GET /api/employees
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.example.signature
```

The client sends the access token instead of the username and password.

**SDET testing scenarios:**

- Valid Basic Auth credentials.
- Invalid username.
- Invalid password.
- Valid Bearer token.
- Invalid Bearer token.
- Missing Authorization header.
- Expired Bearer token.

**Important:** Base64 encoding is not encryption. Basic Auth must be protected using HTTPS.

---

## 43. What is JWT? Explain its structure.

**JWT (JSON Web Token)** is a compact token format commonly used to securely transmit claims between parties.

It is often used for API authentication and authorization.

A JWT has three parts:

```text
Header.Payload.Signature
```

### 1. Header

Contains information about the token type and signing algorithm.

Example:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### 2. Payload

Contains claims or information about the user.

Example:

```json
{
  "sub": "101",
  "name": "Ramesh",
  "role": "CUSTOMER",
  "exp": 1797000000
}
```

Common claims:

| Claim | Meaning |
|---|---|
| sub | Subject or user identity. |
| iss | Token issuer. |
| aud | Intended audience. |
| exp | Expiration time. |
| iat | Token issued time. |
| nbf | Token is not valid before this time. |

### 3. Signature

The signature helps verify that the token has not been modified and was signed using the expected signing key.

**JWT example:**

```text
xxxxx.yyyyy.zzzzz
```

- First part – Header.
- Second part – Payload.
- Third part – Signature.

**Important:** A signed JWT is not automatically encrypted. Its header and payload can generally be decoded and read. Never store passwords or sensitive secrets in an ordinary signed JWT payload.

**SDET testing scenarios:**

1. Validate a valid JWT.
2. Validate an invalid JWT.
3. Validate a modified payload.
4. Validate an expired JWT.
5. Validate missing or invalid claims.
6. Verify role and permission claims are enforced by the server.

---

## 44. What is OAuth 2.0?

**OAuth 2.0** is an authorization framework that allows an application to access protected resources on behalf of a user or as an application, without sharing the user's password with that application.

It uses access tokens to grant limited access.

### Real-time example

Suppose an application allows users to sign in using Google.

1. User selects Sign in with Google.
2. User is redirected to Google's authorization service.
3. User grants the requested permission.
4. The application receives an authorization code.
5. The application exchanges the code for tokens.
6. The application uses the access token to access permitted resources.

### Important OAuth 2.0 grant types

| Grant type | Purpose |
|---|---|
| Authorization Code | Commonly used for applications acting on behalf of users. |
| Authorization Code with PKCE | Protects authorization-code flows, especially for public clients. |
| Client Credentials | Used for machine-to-machine access. |
| Device Authorization | Used for devices with limited input capabilities. |
| Refresh Token | Used to obtain new access tokens when permitted by the authorization server. |

**Important:** The Resource Owner Password Credentials grant is deprecated and should not be used for new implementations.

**SDET testing scenarios:**

- Verify successful authorization.
- Verify invalid client credentials.
- Verify invalid authorization code.
- Verify invalid redirect URI.
- Verify requested scopes.
- Verify access token permissions.
- Verify refresh token behavior.

---

## 45. What is the difference between access token and refresh token?

Both are tokens used in authentication and authorization workflows, but they serve different purposes.

| Access Token | Refresh Token |
|---|---|
| Used to access protected APIs. | Used to obtain a new access token. |
| Usually short-lived. | Usually has a longer lifetime. |
| Sent to resource APIs. | Sent to the authorization server's token endpoint. |
| Grants access according to its permissions and scope. | Helps maintain a session without asking the user to log in again. |

### Example flow

**Step 1 – User logs in**

```http
POST /auth/login
```

**Step 2 – Server returns tokens**

```json
{
  "accessToken": "access_token_value",
  "refreshToken": "refresh_token_value"
}
```

**Step 3 – Client accesses an API**

```http
GET /api/accounts
Authorization: Bearer access_token_value
```

**Step 4 – Access token expires**

The API rejects the expired access token.

**Step 5 – Client requests a new access token**

```http
POST /auth/refresh
```

The client sends the refresh token according to the API contract.

**Step 6 – Server issues a new access token**

The client uses the new access token to access protected APIs.

**SDET testing scenarios:**

1. Verify valid access token.
2. Verify expired access token.
3. Verify valid refresh token.
4. Verify expired refresh token.
5. Verify invalid refresh token.
6. Verify refresh token rotation, if supported.
7. Verify revoked refresh tokens cannot be reused.

---

## 46. How do you test an API with an expired token?

An expired token is a token whose validity period has ended.

The API should reject an expired token when the endpoint requires authentication.

### Example

```http
GET /api/accounts
Authorization: Bearer expired_token
```

Expected response:

```http
401 Unauthorized
```

Example response body:

```json
{
  "message": "Token has expired"
}
```

### Test scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Send an expired token. | 401 Unauthorized. |
| 2 | Send a valid token. | Request succeeds if authorized. |
| 3 | Send an expired token with a valid refresh token. | Obtain a new access token through the refresh flow. |
| 4 | Send an expired token with an invalid refresh token. | Refresh request rejected. |
| 5 | Send a malformed token. | Authentication rejected. |
| 6 | Send a token with an invalid signature. | Authentication rejected. |

**REST Assured example:**

```java
given()
    .header("Authorization", "Bearer " + expiredToken)
.when()
    .get("/api/accounts")
.then()
    .statusCode(401);
```

**Important:** The exact error response should follow the API's authentication contract.

---

## 47. How do you test an API without an authorization header?

This is a test to verify whether the API properly protects resources from unauthenticated access.

### Example

```http
GET /api/accounts
```

No Authorization header is provided.

Expected response for a protected endpoint:

```http
401 Unauthorized
```

### Test scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Send request without Authorization header. | 401 Unauthorized. |
| 2 | Send an empty Authorization header. | Authentication rejected. |
| 3 | Send an invalid token. | Authentication rejected. |
| 4 | Send a malformed Authorization header. | Authentication rejected. |
| 5 | Send a valid token. | Request succeeds if authorized. |
| 6 | Access a public endpoint without a token. | Request succeeds if the endpoint is public. |

**REST Assured example:**

```java
given()
.when()
    .get("/api/accounts")
.then()
    .statusCode(401);
```

**SDET takeaway:** Verify both protected endpoints and public endpoints. Do not expect every API to require authentication.

---

## 48. How do you test role-based access control?

**RBAC (Role-Based Access Control)** means users receive permissions based on their assigned roles.

### Example – Banking application

Assume the application has three roles:

| Role | Permissions |
|---|---|
| CUSTOMER | View own account and transaction details. |
| STAFF | View customer details and perform permitted servicing operations. |
| ADMIN | Manage users and perform administrative operations. |

### Test scenarios

| # | Role | Action | Expected result |
|---|---|---|---|
| 1 | CUSTOMER | View own account. | Allowed. |
| 2 | CUSTOMER | Access admin dashboard. | 403 Forbidden. |
| 3 | STAFF | View permitted customer details. | Allowed. |
| 4 | STAFF | Perform restricted admin operation. | 403 Forbidden. |
| 5 | ADMIN | Access user-management API. | Allowed. |
| 6 | Unauthenticated user | Access protected API. | 401 Unauthorized. |
| 7 | User with modified role claim | Access restricted API. | Rejected unless the server validates the claim against trusted authorization data. |

**REST Assured example:**

```java
given()
    .header("Authorization", "Bearer " + customerToken)
.when()
    .get("/api/admin/users")
.then()
    .statusCode(403);
```

**SDET takeaway:** Test every important role against both permitted and restricted operations.

---

## 49. How do you validate token expiration?

Token expiration validation checks whether an API accepts tokens only during their valid period.

JWT commonly uses the `exp` claim to represent the expiration time.

### Example JWT payload

```json
{
  "sub": "101",
  "role": "CUSTOMER",
  "exp": 1797000000
}
```

The `exp` value is a Unix timestamp representing the token's expiration time.

### Test scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Use a token before expiration. | Accepted if otherwise valid. |
| 2 | Use a token after expiration. | Rejected, commonly with 401. |
| 3 | Use a token without an expiration claim. | Behavior follows the security policy. |
| 4 | Use a token with an invalid expiration value. | Rejected. |
| 5 | Use a token that is not yet valid according to `nbf`. | Rejected until valid, if `nbf` is enforced. |
| 6 | Use a token with a modified expiration claim. | Signature validation should reject the modified token. |

### SDET validation approach

1. Obtain a valid token.
2. Decode its payload for inspection.
3. Read the `exp` claim.
4. Compare expiration time with the current time.
5. Call the protected API before expiration.
6. Call it again after expiration.
7. Verify the expected authentication response.

**Important:** Decoding a JWT does not verify its signature. The API server must validate the signature and relevant claims.

---

## 50. How do you test whether one user can access another user's data?

This is an important API security test.

It verifies that one authenticated user cannot access another user's private information without permission.

This type of vulnerability is commonly associated with **Broken Object Level Authorization (BOLA)**, previously known as IDOR (Insecure Direct Object Reference).

### Example – Banking application

Assume:

- Customer A has account ID 101.
- Customer B has account ID 102.

Customer A should only be able to access account 101.

**Customer A's request:**

```http
GET /api/accounts/101
Authorization: Bearer customer_A_token
```

Expected:

```http
200 OK
```

Now Customer A tries to access Customer B's account:

```http
GET /api/accounts/102
Authorization: Bearer customer_A_token
```

Expected: Access should be denied, commonly with `403 Forbidden` or `404 Not Found`, depending on the API's security design.

### Test scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Customer A accesses their own account. | Allowed. |
| 2 | Customer A accesses Customer B's account. | Denied. |
| 3 | Customer B accesses their own account. | Allowed. |
| 4 | Customer A changes the account ID in the URL. | Access to another user's account denied. |
| 5 | Customer A changes the user ID in query parameters. | Access denied. |
| 6 | Customer A changes the user ID in the request body. | Access denied. |
| 7 | Customer A accesses another user's transaction history. | Access denied. |
| 8 | Unauthenticated user accesses an account. | 401 Unauthorized. |

### REST Assured example

```java
given()
    .header("Authorization", "Bearer " + customerAToken)
.when()
    .get("/api/accounts/102")
.then()
    .statusCode(403);
```

**SDET takeaway:** Never trust the user ID or account ID supplied by the client. The server must verify that the authenticated user is authorized to access the requested resource.

---

# Quick Revision – Questions 41–50

| Question | Main concept |
|---|---|
| 41 | Authentication = Who are you? Authorization = What can you access? |
| 42 | Basic Auth vs Bearer Token. |
| 43 | JWT = Header + Payload + Signature. |
| 44 | OAuth 2.0 = Authorization framework. |
| 45 | Access token vs Refresh token. |
| 46 | Expired token testing. |
| 47 | Missing Authorization header testing. |
| 48 | Role-Based Access Control (RBAC). |
| 49 | Token expiration validation using `exp`. |
| 50 | BOLA/IDOR – Prevent access to another user's data. |

# Practical SDET Security Testing Checklist

- [ ] Test valid and invalid authentication.
- [ ] Test Basic Authentication.
- [ ] Test Bearer Token authentication.
- [ ] Understand JWT structure and claims.
- [ ] Test invalid JWT signatures.
- [ ] Understand OAuth 2.0 flows.
- [ ] Test access and refresh tokens.
- [ ] Test expired tokens.
- [ ] Test missing Authorization headers.
- [ ] Test role-based access control.
- [ ] Test token expiration and validity.
- [ ] Test access to another user's resources.
- [ ] Verify sensitive information is not exposed.
- [ ] Verify authorization is enforced on every protected resource.

**Interview tip:** For security-related questions, explain the attack scenario, the request you send, the expected response, and how you confirm that unauthorized access is prevented.
