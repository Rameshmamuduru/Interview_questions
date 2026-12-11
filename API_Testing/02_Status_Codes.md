
## Important status codes:

## P1 – Must know thoroughly

| Status code | Meaning                |
| ----------- | ---------------------- |
| 200         | OK                     |
| 201         | Created                |
| 202         | Accepted               |
| 204         | No Content             |
| 301         | Moved Permanently      |
| 302         | Found                  |
| 304         | Not Modified           |
| 400         | Bad Request            |
| 401         | Unauthorized           |
| 403         | Forbidden              |
| 404         | Not Found              |
| 405         | Method Not Allowed     |
| 409         | Conflict               |
| 415         | Unsupported Media Type |
| 422         | Unprocessable Content  |
| 429         | Too Many Requests      |
| 500         | Internal Server Error  |
| 502         | Bad Gateway            |
| 503         | Service Unavailable    |
| 504         | Gateway Timeout        |

## P2 – Should know

| Status code | Meaning                         |
| ----------- | ------------------------------- |
| 100         | Continue                        |
| 101         | Switching Protocols             |
| 206         | Partial Content                 |
| 307         | Temporary Redirect              |
| 308         | Permanent Redirect              |
| 410         | Gone                            |
| 412         | Precondition Failed             |
| 413         | Content Too Large               |
| 416         | Range Not Satisfiable           |
| 417         | Expectation Failed              |
| 426         | Upgrade Required                |
| 428         | Precondition Required           |
| 431         | Request Header Fields Too Large |
| 451         | Unavailable For Legal Reasons   |
| 501         | Not Implemented                 |
| 505         | HTTP Version Not Supported      |

## P3 – Awareness is sufficient

| Category      | Status codes                                     |
| ------------- | ------------------------------------------------ |
| Informational | 102, 103                                         |
| Success       | 203, 205, 207, 208, 226                          |
| Redirection   | 300, 303, 305, 306                               |
| Client errors | 402, 407, 408, 411, 414, 418, 421, 423, 424, 425 |
| Server errors | 506, 507, 508, 510, 511                          |

**My recommendation:** Master P1 first. Be able to explain the meaning, real-time scenario, expected API behaviour and Rest Assured validation for each code.



====================================================================

# **HTTP Status Codes – Complete SDET Interview Reference**

HTTP status codes are divided into **5 categories**.

| Category | Code range | Meaning       |
| -------- | ---------- | ------------- |
| 1xx      | 100–199    | Informational |
| 2xx      | 200–299    | Success       |
| 3xx      | 300–399    | Redirection   |
| 4xx      | 400–499    | Client errors |
| 5xx      | 500–599    | Server errors |

## **1. 1xx – Informational**

These indicate that the request has been received and processing is continuing.

| Status code | Meaning             | Explanation                               |
| ----------- | ------------------- | ----------------------------------------- |
| 100         | Continue            | Client can continue sending request data  |
| 101         | Switching Protocols | Server agrees to switch protocols         |
| 102         | Processing          | Server is processing the request (WebDAV) |
| 103         | Early Hints         | Server sends preliminary response headers |

SDET priority: Low

Know what this category means. You rarely validate these in ordinary REST API automation.

## **2. 2xx – Success**

These indicate that the request was successfully received, understood and accepted or processed.

SDET priority: Very high

| Status code | Meaning                       | Real-time API example                                            |
| ----------- | ----------------------------- | ---------------------------------------------------------------- |
| 200         | OK                            | GET employee details successfully                                |
| 201         | Created                       | POST creates a new employee                                      |
| 202         | Accepted                      | Payment request accepted for asynchronous processing             |
| 203         | Non-Authoritative Information | Response contains modified information from a transforming proxy |
| 204         | No Content                    | DELETE succeeds without a response body                          |
| 205         | Reset Content                 | Client should reset the view/form                                |
| 206         | Partial Content               | Server returns requested portion of a file                       |
| 207         | Multi-Status                  | Multiple independent operation results (WebDAV)                  |
| 208         | Already Reported              | Resource already reported in a WebDAV response                   |
| 226         | IM Used                       | Server returns an instance manipulation result                   |

**Important differences:**

- **200:** Request succeeded.
- **201:** Resource successfully created.
- **202:** Request accepted, but processing may not be completed.
- **204:** Request succeeded, but there is no response body.

Example:

```
POST /api/employees
```

Expected response:

```
HTTP/1.1 201 Created
```

```
{
  "employeeId": 101,
  "employeeName": "Ramesh"
}
```

## **3. 3xx – Redirection**

These indicate that additional action is needed to complete the request, often by following a redirect.

| Status code | Meaning            | Explanation                                            |
| ----------- | ------------------ | ------------------------------------------------------ |
| 300         | Multiple Choices   | Multiple representations or destinations are available |
| 301         | Moved Permanently  | Resource has permanently moved                         |
| 302         | Found              | Temporary redirection                                  |
| 303         | See Other          | Redirect to another resource, commonly using GET       |
| 304         | Not Modified       | Cached representation can be reused                    |
| 305         | Use Proxy          | Deprecated                                             |
| 306         | Unused             | No longer used                                         |
| 307         | Temporary Redirect | Temporary redirect; preserve HTTP method               |
| 308         | Permanent Redirect | Permanent redirect; preserve HTTP method               |

SDET priority: Medium

**Important interview differences:**

| 301                                            | 302                                            | 307                      | 308                      |
| ---------------------------------------------- | ---------------------------------------------- | ------------------------ | ------------------------ |
| Permanent redirect                             | Temporary redirect                             | Temporary redirect       | Permanent redirect       |
| Method may change depending on client handling | Method may change depending on client handling | Method must be preserved | Method must be preserved |

Example:

An API endpoint has moved from:

```
GET /api/v1/employees
```

To:

```
GET /api/v2/employees
```

The old endpoint might return a redirect if the API design supports it.

## **4. 4xx – Client Errors**

These indicate that the request has an issue, such as invalid input, missing authentication or insufficient permissions.

SDET priority: Very high

| Status code | Meaning                         | Real-time API example                                               |
| ----------- | ------------------------------- | ------------------------------------------------------------------- |
| 400         | Bad Request                     | Invalid request format or parameters                                |
| 401         | Unauthorized                    | Missing or invalid authentication credentials                       |
| 402         | Payment Required                | Reserved for future use; sometimes used by payment-related services |
| 403         | Forbidden                       | Authenticated user lacks permission                                 |
| 404         | Not Found                       | Employee ID does not exist                                          |
| 405         | Method Not Allowed              | POST used where only GET is allowed                                 |
| 406         | Not Acceptable                  | Server cannot provide an acceptable response representation         |
| 407         | Proxy Authentication Required   | Proxy authentication required                                       |
| 408         | Request Timeout                 | Server timed out waiting for request                                |
| 409         | Conflict                        | Duplicate employee or conflicting resource state                    |
| 410         | Gone                            | Resource is permanently unavailable                                 |
| 411         | Length Required                 | Content-Length header required                                      |
| 412         | Precondition Failed             | Conditional request requirement failed                              |
| 413         | Content Too Large               | Request body exceeds allowed size                                   |
| 414         | URI Too Long                    | Request URI exceeds supported length                                |
| 415         | Unsupported Media Type          | Unsupported Content-Type                                            |
| 416         | Range Not Satisfiable           | Requested file range is invalid                                     |
| 417         | Expectation Failed              | Server cannot meet Expect header requirement                        |
| 418         | I'm a teapot                    | Joke status code, not normal business API behaviour                 |
| 421         | Misdirected Request             | Request sent to a server unable to produce a response               |
| 422         | Unprocessable Content           | Request format is valid, but its instructions cannot be processed   |
| 423         | Locked                          | Resource is locked (WebDAV)                                         |
| 424         | Failed Dependency               | Dependent operation failed (WebDAV)                                 |
| 425         | Too Early                       | Server refuses a potentially replayable request                     |
| 426         | Upgrade Required                | Client must switch to another protocol                              |
| 428         | Precondition Required           | Server requires a conditional request                               |
| 429         | Too Many Requests               | API rate limit exceeded                                             |
| 431         | Request Header Fields Too Large | Request headers are too large                                       |
| 451         | Unavailable For Legal Reasons   | Resource unavailable due to legal restrictions                      |

### **Most important 4xx differences**

**401 vs 403**

| 401                                  | 403                                            |
| ------------------------------------ | ---------------------------------------------- |
| Authentication is missing or invalid | Access is not permitted                        |
| User needs valid credentials         | User may be authenticated but lacks permission |

Example:

- No valid token → 401.
- Customer token tries to access an admin-only API → 403.

**400 vs 422**

| 400                                                              | 422                                                                           |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Request cannot be processed due to a client-side request problem | Request is syntactically valid but contains semantically invalid instructions |

Example:

- Malformed JSON → 400.
- Valid JSON with an invalid business value, such as a negative premium amount → 422, if that is the API's documented contract.

**404 vs 410**

- 404: Resource not found, or its existence is not being disclosed.
- 410: Resource is known to be permanently gone.

**409 vs 422**

- 409: Request conflicts with the current resource state, such as creating a duplicate record.
- 422: Request content is understood but cannot be processed.

## **5. 5xx – Server Errors**

These indicate that the server failed to fulfil an apparently valid request.

SDET priority: Very high

| Status code | Meaning                         | Real-time API example                                     |
| ----------- | ------------------------------- | --------------------------------------------------------- |
| 500         | Internal Server Error           | Unexpected application exception                          |
| 501         | Not Implemented                 | Server does not support the required functionality        |
| 502         | Bad Gateway                     | Gateway receives an invalid response from upstream server |
| 503         | Service Unavailable             | Server temporarily unavailable or overloaded              |
| 504         | Gateway Timeout                 | Gateway did not receive an upstream response in time      |
| 505         | HTTP Version Not Supported      | Server does not support HTTP version                      |
| 506         | Variant Also Negotiates         | Server negotiation configuration issue                    |
| 507         | Insufficient Storage            | Server cannot store the representation (WebDAV)           |
| 508         | Loop Detected                   | Infinite loop detected (WebDAV)                           |
| 510         | Not Extended                    | Further extensions are required                           |
| 511         | Network Authentication Required | Network access authentication required                    |

### **Most important 5xx differences**

| Status code | Difference                                     |
| ----------- | ---------------------------------------------- |
| 500         | Unexpected error within the server/application |
| 502         | Gateway received an invalid upstream response  |
| 503         | Service temporarily unavailable                |
| 504         | Gateway/upstream timeout                       |

