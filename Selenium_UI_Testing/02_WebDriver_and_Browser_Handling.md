# Selenium UI Testing – WebDriver and Browser Handling (16–30)

## 16. How do you launch a browser using Selenium WebDriver?

**Definition:**

We use Selenium WebDriver browser-specific classes to launch browsers.

Common browser classes:

- `ChromeDriver`
- `FirefoxDriver`
- `EdgeDriver`
- `SafariDriver`

**Example – Launch Chrome:**

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class LaunchBrowser {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.get("https://www.google.com");

        System.out.println(driver.getTitle());

        driver.quit();
    }
}
```

**How does it work?**

1. Create a WebDriver reference.
2. Create a browser driver object.
3. Selenium launches the browser.
4. `get()` opens the application URL.
5. `quit()` closes the browser session.

**Launch other browsers:**

```java
WebDriver chrome = new ChromeDriver();

WebDriver firefox = new FirefoxDriver();

WebDriver edge = new EdgeDriver();
```

**Interview Answer:**

We launch a browser using browser-specific WebDriver classes such as ChromeDriver, FirefoxDriver and EdgeDriver. We create the driver object and use `get()` to navigate to the application URL.

---

## 17. What is the difference between `get()` and `navigate().to()`?

Both methods are used to open a URL.

**Example:**

```java
driver.get("https://www.google.com");

driver.navigate().to("https://www.google.com");
```

| `get()`                                                | `navigate().to()`                              |
| ------------------------------------------------------ | ---------------------------------------------- |
| Opens a URL                                            | Opens a URL                                    |
| Direct WebDriver method                                | Uses Navigation interface                      |
| Commonly used for initial navigation                   | Commonly used along with navigation operations |
| Waits for page loading according to page-load strategy | Uses the same WebDriver navigation mechanism   |

**Important:**

Both methods perform URL navigation. There is no major practical difference in normal usage.

The Navigation interface also provides:

```java
driver.navigate().back();

driver.navigate().forward();

driver.navigate().refresh();
```

**Interview Answer:**

Both `get()` and `navigate().to()` are used to open a URL. The main difference is that `navigate()` provides additional browser navigation methods such as back, forward and refresh.

---

## 18. What is the difference between `close()` and `quit()`?

Both methods are used to close browser windows, but their behavior is different.

| `close()`                                        | `quit()`                                                 |
| ------------------------------------------------ | -------------------------------------------------------- |
| Closes the current browser window                | Closes all windows associated with the WebDriver session |
| Session may remain active if other windows exist | Ends the WebDriver session                               |
| Can be used when handling multiple windows       | Commonly used during test cleanup                        |
| Does not necessarily end the session             | Terminates the session                                   |

**Example:**

```java
WebDriver driver = new ChromeDriver();

driver.get("https://www.google.com");

driver.close();
```

This closes the current browser window.

**Using quit():**

```java
WebDriver driver = new ChromeDriver();

driver.get("https://www.google.com");

driver.quit();
```

This closes all browser windows belonging to the session and ends the session.

**Real-time scenario:**

Suppose an application opens a second browser window.

- Use `close()` when you want to close only the current window.
- Use `quit()` when the complete test execution is finished.

**Interview Answer:**

`close()` closes the current browser window, whereas `quit()` closes all windows associated with the WebDriver session and terminates that session.

---

## 19. How do you maximize, minimize, and fullscreen a browser?

Selenium provides the `manage().window()` methods to control browser window size.

**Example:**

```java
WebDriver driver = new ChromeDriver();

driver.manage().window().maximize();

driver.manage().window().minimize();

driver.manage().window().fullscreen();
```

| Method         | Purpose                                  |
| -------------- | ---------------------------------------- |
| `maximize()`   | Maximizes the browser window             |
| `minimize()`   | Minimizes the browser window             |
| `fullscreen()` | Makes the browser occupy the full screen |

**Set a custom window size:**

```java
driver.manage().window().setSize(
    new Dimension(1366, 768)
);
```

**Get current window size:**

```java
Dimension size = driver.manage().window().getSize();

System.out.println(size.getWidth());
System.out.println(size.getHeight());
```

**Interview Answer:**

We use `driver.manage().window()` to control browser window dimensions. Selenium provides maximize, minimize, fullscreen, setSize and getSize methods.

---

## 20. How do you get the current URL and page title?

Selenium provides two methods:

- `getCurrentUrl()` – Returns the current browser URL.
- `getTitle()` – Returns the current page title.

**Example:**

```java
WebDriver driver = new ChromeDriver();

driver.get("https://www.google.com");

String currentURL = driver.getCurrentUrl();

String pageTitle = driver.getTitle();

System.out.println("Current URL: " + currentURL);

System.out.println("Page Title: " + pageTitle);
```

**Real-time validation using TestNG:**

```java
Assert.assertEquals(
    driver.getCurrentUrl(),
    "https://www.google.com/"
);

Assert.assertTrue(
    driver.getTitle().contains("Google")
);
```

**Difference:**

| Method            | Returns            |
| ----------------- | ------------------ |
| `getCurrentUrl()` | Current page URL   |
| `getTitle()`      | Current page title |

**Interview Answer:**

We use `getCurrentUrl()` to retrieve the current browser URL and `getTitle()` to retrieve the title of the current webpage. These methods are commonly used for page navigation and validation.

---

## 21. How do you refresh a browser page?

We can refresh a browser using the Navigation interface.

**Example:**

```java
driver.navigate().refresh();
```

Another approach is using JavaScript:

```java
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("location.reload();");
```

**Real-time scenario:**

Suppose we update an employee's information and want to verify whether the updated information remains after refreshing the page.

Steps:

1. Update employee details.
2. Save the changes.
3. Refresh the browser.
4. Verify the updated information.

**Interview Answer:**

We use `driver.navigate().refresh()` to refresh the current webpage. After refreshing, we can validate whether the application data is displayed correctly.

---

## 22. How do you navigate backward and forward?

Selenium provides Navigation interface methods.

**Example:**

```java
driver.get("https://www.google.com");

driver.navigate().to("https://www.amazon.com");

// Navigate backward
driver.navigate().back();

// Navigate forward
driver.navigate().forward();
```

**Methods:**

| Method      | Purpose                        |
| ----------- | ------------------------------ |
| `back()`    | Navigates to the previous page |
| `forward()` | Navigates to the next page     |
| `refresh()` | Refreshes the current page     |
| `to()`      | Navigates to a specified URL   |

**Real-time scenario:**

1. Open the login page.
2. Navigate to the dashboard.
3. Click Back.
4. Verify the previous page.
5. Click Forward.
6. Verify the dashboard again.

**Interview Answer:**

We use `driver.navigate().back()` to navigate to the previous page and `driver.navigate().forward()` to move to the next page in browser history.

---

## 23. What is the difference between `driver.get()` and `driver.getCurrentUrl()`?

These methods perform different operations.

| `driver.get()`         | `driver.getCurrentUrl()`  |
| ---------------------- | ------------------------- |
| Navigates to a URL     | Retrieves the current URL |
| Accepts a URL as input | Does not accept an input  |
| Returns void           | Returns String            |
| Used for navigation    | Used for validation       |

**Example:**

```java
driver.get("https://www.google.com");

String actualURL = driver.getCurrentUrl();

System.out.println(actualURL);
```

**Remember:**

- `get()` = Open a URL.
- `getCurrentUrl()` = Get the current URL.

**Interview Answer:**

`driver.get()` is used to navigate to a specified URL, whereas `driver.getCurrentUrl()` retrieves the URL of the currently opened webpage.

---

## 24. How do you handle browser cookies?

**Definition:**

Cookies are small pieces of data stored by a browser for a website.

They are commonly used for:

- Session management.
- Authentication.
- User preferences.
- Tracking.

Selenium provides the `Options` and `Cookie` classes to manage browser cookies.

**1. Get all cookies:**

```java
Set<Cookie> cookies =
    driver.manage().getCookies();

for (Cookie cookie : cookies) {
    System.out.println(cookie.getName());
    System.out.println(cookie.getValue());
}
```

**2. Get a specific cookie:**

```java
Cookie cookie =
    driver.manage().getCookieNamed("sessionId");

System.out.println(cookie);
```

**3. Add a cookie:**

```java
Cookie cookie = new Cookie(
    "username",
    "Ramesh"
);

driver.manage().addCookie(cookie);
```

**4. Delete all cookies:**

```java
driver.manage().deleteAllCookies();
```

**Important:**

You generally need to navigate to the website's domain before adding or reading its cookies.

**Real-time testing scenario:**

Suppose a banking application uses session cookies.

We can:

1. Log in to the application.
2. Retrieve the session cookie.
3. Verify that the cookie exists.
4. Delete the session cookie.
5. Refresh the page.
6. Verify whether the application redirects to login.

**Interview Answer:**

Selenium provides methods such as `getCookies()`, `getCookieNamed()`, `addCookie()`, `deleteCookieNamed()` and `deleteAllCookies()` to manage browser cookies. They are useful for testing session management and authentication behavior.

---

## 25. How do you delete a specific cookie?

Selenium provides the `deleteCookieNamed()` method to delete a particular cookie.

**Example:**

```java
driver.manage().deleteCookieNamed("sessionId");
```

**Complete example:**

```java
driver.get("https://example.com");

Set<Cookie> cookies =
    driver.manage().getCookies();

System.out.println("Before deletion: " + cookies.size());

driver.manage().deleteCookieNamed("sessionId");

Cookie cookie =
    driver.manage().getCookieNamed("sessionId");

Assert.assertNull(
    cookie,
    "Session cookie was not deleted"
);
```

**Other cookie deletion methods:**

| Method                    | Purpose                           |
| ------------------------- | --------------------------------- |
| `deleteCookie(cookie)`    | Deletes a specified Cookie object |
| `deleteCookieNamed(name)` | Deletes a cookie by name          |
| `deleteAllCookies()`      | Deletes all cookies               |

**Interview Answer:**

We use `driver.manage().deleteCookieNamed("cookieName")` to delete a specific cookie. We can verify the deletion by retrieving that cookie and checking whether it returns null.

---

## 26. How do you configure browser options?

**Definition:**

Browser options allow us to customize browser behavior before launching the browser.

Selenium provides browser-specific options classes.

Examples:

- `ChromeOptions`
- `FirefoxOptions`
- `EdgeOptions`

**Example – Chrome options:**

```java
ChromeOptions options = new ChromeOptions();

options.addArguments("--start-maximized");

WebDriver driver = new ChromeDriver(options);

driver.get("https://example.com");
```

**Common Chrome options:**

| Option                        | Purpose                                                    |
| ----------------------------- | ---------------------------------------------------------- |
| `--start-maximized`           | Starts browser maximized                                   |
| `--headless=new`              | Runs without visible UI                                    |
| `--incognito`                 | Opens incognito mode                                       |
| `--disable-notifications`     | Disables browser notifications                             |
| `--ignore-certificate-errors` | Ignores certificate errors in controlled test environments |

**Disable notifications:**

```java
ChromeOptions options = new ChromeOptions();

options.addArguments("--disable-notifications");

WebDriver driver = new ChromeDriver(options);
```

**Configure Firefox:**

```java
FirefoxOptions options = new FirefoxOptions();

options.addArguments("-private");

WebDriver driver = new FirefoxDriver(options);
```

**Real-time framework example:**

We can centralize browser configuration in a `DriverFactory` class.

```java
public class DriverFactory {

    public static WebDriver createDriver() {

        ChromeOptions options = new ChromeOptions();

        options.addArguments("--start-maximized");

        return new ChromeDriver(options);
    }
}
```

**Interview Answer:**

We configure browser behavior using browser-specific options classes such as ChromeOptions, FirefoxOptions and EdgeOptions. These options allow us to configure headless mode, browser arguments, notifications and other browser settings before launching the browser.

---

## 27. How do you run Selenium tests in Chrome headless mode?

**Definition:**

Headless mode executes browser automation without displaying the browser window.

**Example:**

```java
ChromeOptions options = new ChromeOptions();

options.addArguments("--headless=new");

WebDriver driver = new ChromeDriver(options);

driver.get("https://www.google.com");

System.out.println(driver.getTitle());

driver.quit();
```

**Normal execution vs headless execution:**

| Normal Mode                        | Headless Mode                 |
| ---------------------------------- | ----------------------------- |
| Browser window is visible          | Browser window is not visible |
| Useful for debugging               | Useful for CI/CD              |
| Tester can observe actions         | Executes in background        |
| Requires graphical browser display | Does not require visible UI   |

**Real-time Jenkins scenario:**

When a developer pushes code:

1. Jenkins starts the automation pipeline.
2. Selenium launches Chrome in headless mode.
3. Regression test cases execute.
4. TestNG generates results.
5. Reports are published.

**Interview Answer:**

We use ChromeOptions with the `--headless=new` argument to execute Selenium tests without displaying the browser UI. It is commonly used in Jenkins and other CI/CD environments.

---

## 28. How do you handle browser notifications?

Browser notifications are permission popups that ask whether a website can display notifications.

Examples:

- Allow notifications.
- Block notifications.

We can configure ChromeOptions to disable notifications before launching Chrome.

**Example:**

```java
ChromeOptions options = new ChromeOptions();

options.addArguments("--disable-notifications");

WebDriver driver = new ChromeDriver(options);

driver.get("https://example.com");
```

**Alternative using Chrome preferences:**

```java
Map<String, Object> prefs = new HashMap<>();

prefs.put("profile.default_content_setting_values.notifications", 2);

ChromeOptions options = new ChromeOptions();

options.setExperimentalOption("prefs", prefs);

WebDriver driver = new ChromeDriver(options);
```

Here:

- `1` = Allow notifications.
- `2` = Block notifications.

**Real-time scenario:**

Suppose a website displays a notification permission popup during login.

We configure the browser to block notifications so the popup does not interrupt the automation flow.

**Interview Answer:**

We can handle browser notifications using ChromeOptions. For example, `--disable-notifications` or Chrome preferences can be configured to block notification permission prompts during automation.

---

## 29. How do you handle SSL certificate errors in a test environment?

**Definition:**

An SSL certificate error occurs when the browser cannot establish trust in a website's SSL/TLS certificate.

Common reasons:

- Expired certificate.
- Self-signed certificate.
- Certificate hostname mismatch.
- Untrusted certificate authority.

For controlled test environments, we can configure browser options to accept insecure certificates.

**Example:**

```java
ChromeOptions options = new ChromeOptions();

options.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(options);

driver.get("https://example.com");
```

**Another approach:**

```java
ChromeOptions options = new ChromeOptions();

options.addArguments("--ignore-certificate-errors");

WebDriver driver = new ChromeDriver(options);
```

**Real-time scenario:**

Suppose the QA environment uses a self-signed certificate.

The browser displays a certificate warning, which prevents normal automation.

We can configure the test browser to accept insecure certificates in that controlled environment.

**Important security point:**

Do not use this configuration in production testing to hide real certificate problems. SSL certificate validation is an important security check and should be tested separately.

**Interview Answer:**

We can use `options.setAcceptInsecureCerts(true)` to allow the browser to access test environments with untrusted certificates. This should only be used in controlled environments and should not replace proper SSL certificate validation.

---

## 30. How do you execute JavaScript using Selenium?

**Definition:**

Selenium provides the `JavascriptExecutor` interface to execute JavaScript code directly in the browser.

It is useful when normal WebDriver interactions are insufficient.

**Example:**

```java
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("window.scrollBy(0, 500)");
```

**Common JavaScript operations:**

### 1. Scroll down

```java
js.executeScript("window.scrollBy(0, 500)");
```

### 2. Scroll to the bottom

```java
js.executeScript(
    "window.scrollTo(0, document.body.scrollHeight)"
);
```

### 3. Scroll to an element

```java
WebElement element = driver.findElement(
    By.id("submit")
);

js.executeScript(
    "arguments[0].scrollIntoView(true)",
    element
);
```

### 4. Click an element using JavaScript

```java
WebElement element = driver.findElement(
    By.id("submit")
);

js.executeScript(
    "arguments[0].click()",
    element
);
```

### 5. Enter text using JavaScript

```java
WebElement element = driver.findElement(
    By.id("username")
);

js.executeScript(
    "arguments[0].value='Ramesh'",
    element
);
```

### 6. Get page title

```java
String title = (String) js.executeScript(
    "return document.title"
);
```

**What is `arguments[0]`?**

It represents the first Java argument passed to the JavaScript code.

Example:

```java
js.executeScript(
    "arguments[0].click()",
    element
);
```

Here:

- `arguments[0]` refers to the `element`.
- `click()` executes the JavaScript click operation on that element.

**Real-time scenario:**

Suppose a button is present at the bottom of a long page and is not visible.

We can scroll to the element using JavaScript and then interact with it.

**Important interview point:**

Prefer normal WebDriver interactions such as `click()` and `sendKeys()` first. Use JavaScriptExecutor when there is a genuine need, because JavaScript interactions can bypass normal user interaction behavior and hide UI issues.

**Interview Answer:**

JavascriptExecutor is an interface provided by Selenium that allows us to execute JavaScript directly in the browser. We commonly use it for scrolling, retrieving page information and handling special interaction scenarios.

---

# Quick Revision – Questions 16–30

| No. | Question                     | Key Method / Concept                       |
| --: | ---------------------------- | ------------------------------------------ |
|  16 | Launch browser               | `new ChromeDriver()`                       |
|  17 | `get()` vs `navigate().to()` | Both open URLs                             |
|  18 | `close()` vs `quit()`        | Current window vs complete session         |
|  19 | Browser window control       | `maximize()`, `minimize()`, `fullscreen()` |
|  20 | Current URL and title        | `getCurrentUrl()`, `getTitle()`            |
|  21 | Refresh page                 | `navigate().refresh()`                     |
|  22 | Backward and forward         | `back()`, `forward()`                      |
|  23 | `get()` vs `getCurrentUrl()` | Navigate vs retrieve                       |
|  24 | Cookies                      | `getCookies()`, `addCookie()`              |
|  25 | Delete cookie                | `deleteCookieNamed()`                      |
|  26 | Browser options              | `ChromeOptions`, `FirefoxOptions`          |
|  27 | Headless mode                | `--headless=new`                           |
|  28 | Notifications                | `--disable-notifications`                  |
|  29 | SSL errors                   | `setAcceptInsecureCerts(true)`             |
|  30 | JavaScript execution         | `JavascriptExecutor`                       |

## Practical methods you should know

```java
driver.get(url);
driver.navigate().to(url);
driver.navigate().back();
driver.navigate().forward();
driver.navigate().refresh();

driver.close();
driver.quit();

driver.manage().window().maximize();
driver.manage().window().minimize();
driver.manage().window().fullscreen();

driver.getCurrentUrl();
driver.getTitle();

driver.manage().getCookies();
driver.manage().deleteCookieNamed("sessionId");

JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("window.scrollBy(0,500)");
```

## Practice checklist

- [ ] Launch Chrome, Firefox and Edge.
- [ ] Understand `get()` and `navigate().to()`.
- [ ] Practice `close()` and `quit()` with multiple windows.
- [ ] Practice browser window operations.
- [ ] Retrieve and validate URL and title.
- [ ] Practice browser navigation.
- [ ] Add, retrieve and delete cookies.
- [ ] Configure ChromeOptions.
- [ ] Execute tests in headless mode.
- [ ] Handle browser notifications.
- [ ] Configure SSL certificate handling.
- [ ] Practice JavascriptExecutor methods.
