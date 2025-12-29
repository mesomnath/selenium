# TestNG Framework

## What is TestNG?

**TestNG** (Test Next Generation) is a testing framework for Java inspired by JUnit and NUnit, designed for test automation with powerful features.

### Key Features:
- Annotations for test configuration
- Grouping and prioritization
- Parallel execution
- Data-driven testing (DataProvider)
- Assertions
- Test reporting
- Dependency management

---

## Setup TestNG

### Maven Dependency

**pom.xml:**
```xml
<dependencies>
    <!-- Selenium -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- TestNG -->
    <dependency>
        <groupId>org.testng</groupId>
        <artifactId>testng</artifactId>
        <version>7.8.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Eclipse Plugin
1. Help → Eclipse Marketplace
2. Search "TestNG"
3. Install "TestNG for Eclipse"

---

## TestNG Annotations

### Execution Order:
```
@BeforeSuite
    @BeforeTest
        @BeforeClass
            @BeforeMethod
                @Test
            @AfterMethod
        @AfterClass
    @AfterTest
@AfterSuite
```

---

### 1. @Test
Marks a method as test case.

```java
import org.testng.annotations.Test;

public class LoginTest {
    
    @Test
    public void testValidLogin() {
        System.out.println("Testing valid login");
        // Test code
    }
    
    @Test
    public void testInvalidLogin() {
        System.out.println("Testing invalid login");
        // Test code
    }
}
```

---

### 2. @BeforeMethod / @AfterMethod
Runs before/after each @Test method.

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.annotations.*;

public class TestExample {
    
    WebDriver driver;
    
    @BeforeMethod
    public void setUp() {
        driver = new ChromeDriver();
        driver.get("https://example.com");
        System.out.println("Browser opened");
    }
    
    @Test
    public void test1() {
        System.out.println("Running Test 1");
    }
    
    @Test
    public void test2() {
        System.out.println("Running Test 2");
    }
    
    @AfterMethod
    public void tearDown() {
        driver.quit();
        System.out.println("Browser closed");
    }
}
```

**Output:**
```
Browser opened
Running Test 1
Browser closed
Browser opened
Running Test 2
Browser closed
```

---

### 3. @BeforeClass / @AfterClass
Runs once before/after all tests in the class.

```java
public class LoginTests {
    
    WebDriver driver;
    
    @BeforeClass
    public void classSetup() {
        driver = new ChromeDriver();
        System.out.println("Class setup - Browser opened");
    }
    
    @Test
    public void test1() {
        driver.get("https://example.com");
        System.out.println("Test 1");
    }
    
    @Test
    public void test2() {
        driver.get("https://example.com/login");
        System.out.println("Test 2");
    }
    
    @AfterClass
    public void classTearDown() {
        driver.quit();
        System.out.println("Class teardown - Browser closed");
    }
}
```

---

### 4. @BeforeTest / @AfterTest
Runs before/after all tests in `<test>` tag in testng.xml.

---

### 5. @BeforeSuite / @AfterSuite
Runs once before/after entire test suite.

```java
public class BaseTest {
    
    @BeforeSuite
    public void suiteSetup() {
        System.out.println("Suite Setup - Database connection, Config load");
    }
    
    @AfterSuite
    public void suiteTearDown() {
        System.out.println("Suite Teardown - Cleanup resources");
    }
}
```

---

## Test Attributes

### 1. priority
Sets test execution order.

```java
@Test(priority = 1)
public void testLogin() {
    System.out.println("Login test - Priority 1");
}

@Test(priority = 2)
public void testDashboard() {
    System.out.println("Dashboard test - Priority 2");
}

@Test(priority = 3)
public void testLogout() {
    System.out.println("Logout test - Priority 3");
}
```

**Note:** Lower priority number runs first.

---

### 2. enabled
Enable/disable test.

```java
@Test(enabled = false)
public void testUnderDevelopment() {
    System.out.println("This test is disabled");
}

@Test(enabled = true)
public void testReady() {
    System.out.println("This test runs");
}
```

---

### 3. description
Test description for reporting.

```java
@Test(description = "Verify user can login with valid credentials")
public void testValidLogin() {
    // Test code
}
```

---

### 4. dependsOnMethods
Test dependency.

```java
@Test
public void testLogin() {
    System.out.println("Login");
}

@Test(dependsOnMethods = "testLogin")
public void testDashboard() {
    System.out.println("Dashboard - depends on login");
}
```

**Note:** If `testLogin` fails, `testDashboard` is skipped.

---

### 5. groups
Group tests together.

```java
@Test(groups = "smoke")
public void testCriticalFlow() {
    System.out.println("Smoke test");
}

@Test(groups = "regression")
public void testDetailedFlow() {
    System.out.println("Regression test");
}

@Test(groups = {"smoke", "regression"})
public void testCommon() {
    System.out.println("Part of both groups");
}
```

**Run specific group in testng.xml:**
```xml
<suite name="Suite">
    <test name="Smoke Tests">
        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>
        <classes>
            <class name="com.example.TestClass"/>
        </classes>
    </test>
</suite>
```

---

### 6. timeOut
Set maximum execution time.

```java
@Test(timeOut = 5000)  // 5 seconds
public void testPageLoad() {
    driver.get("https://example.com");
    // Fails if takes more than 5 seconds
}
```

---

### 7. expectedExceptions
Expect specific exception.

```java
@Test(expectedExceptions = NoSuchElementException.class)
public void testElementNotFound() {
    driver.findElement(By.id("nonexistent"));
}
```

---

### 8. invocationCount
Run test multiple times.

```java
@Test(invocationCount = 3)
public void testMultipleTimes() {
    System.out.println("Running test");
}
```

**Output:**
```
Running test
Running test
Running test
```

---

## Assertions

TestNG provides assertion methods to validate test results.

### Common Assertions:

```java
import org.testng.Assert;

@Test
public void testAssertions() {
    // Verify equality
    Assert.assertEquals(actual, expected);
    Assert.assertEquals(actual, expected, "Error message");
    
    // Verify true/false
    Assert.assertTrue(condition);
    Assert.assertFalse(condition);
    
    // Verify null/not null
    Assert.assertNull(object);
    Assert.assertNotNull(object);
    
    // Verify same/not same
    Assert.assertSame(obj1, obj2);
    Assert.assertNotSame(obj1, obj2);
    
    // Fail test
    Assert.fail("Test failed intentionally");
}
```

### Example:

```java
@Test
public void testLogin() {
    driver.get("https://example.com/login");
    
    driver.findElement(By.id("username")).sendKeys("testuser");
    driver.findElement(By.id("password")).sendKeys("testpass");
    driver.findElement(By.id("loginBtn")).click();
    
    // Verify title
    String actualTitle = driver.getTitle();
    Assert.assertEquals(actualTitle, "Dashboard", "Title mismatch");
    
    // Verify URL
    String currentUrl = driver.getCurrentUrl();
    Assert.assertTrue(currentUrl.contains("dashboard"), "Not redirected to dashboard");
    
    // Verify element present
    WebElement welcomeMsg = driver.findElement(By.id("welcome"));
    Assert.assertNotNull(welcomeMsg, "Welcome message not found");
    Assert.assertTrue(welcomeMsg.isDisplayed(), "Welcome message not visible");
}
```

---

## testng.xml Configuration

**testng.xml:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Selenium Test Suite" parallel="tests" thread-count="2">
    
    <!-- Smoke Tests -->
    <test name="Smoke Tests">
        <classes>
            <class name="com.example.tests.LoginTest"/>
            <class name="com.example.tests.DashboardTest"/>
        </classes>
    </test>
    
    <!-- Regression Tests -->
    <test name="Regression Tests">
        <classes>
            <class name="com.example.tests.UserManagementTest"/>
            <class name="com.example.tests.ReportingTest"/>
        </classes>
    </test>
    
</suite>
```

### Run from testng.xml:
Right-click on testng.xml → Run As → TestNG Suite

---

## Complete Example

```java
package com.example.tests;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.*;

public class LoginTest {
    
    WebDriver driver;
    String baseUrl = "https://example.com";
    
    @BeforeClass
    public void setUp() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
        System.out.println("Browser setup complete");
    }
    
    @BeforeMethod
    public void navigateToLogin() {
        driver.get(baseUrl + "/login");
        System.out.println("Navigated to login page");
    }
    
    @Test(priority = 1, description = "Verify login with valid credentials")
    public void testValidLogin() {
        driver.findElement(By.id("username")).sendKeys("validuser");
        driver.findElement(By.id("password")).sendKeys("validpass");
        driver.findElement(By.id("loginBtn")).click();
        
        String actualUrl = driver.getCurrentUrl();
        Assert.assertTrue(actualUrl.contains("dashboard"), 
            "Failed to navigate to dashboard");
        
        System.out.println("Valid login test passed");
    }
    
    @Test(priority = 2, description = "Verify login with invalid credentials")
    public void testInvalidLogin() {
        driver.findElement(By.id("username")).sendKeys("invaliduser");
        driver.findElement(By.id("password")).sendKeys("wrongpass");
        driver.findElement(By.id("loginBtn")).click();
        
        WebElement errorMsg = driver.findElement(By.className("error-message"));
        Assert.assertTrue(errorMsg.isDisplayed(), "Error message not displayed");
        
        String errorText = errorMsg.getText();
        Assert.assertEquals(errorText, "Invalid credentials", 
            "Incorrect error message");
        
        System.out.println("Invalid login test passed");
    }
    
    @Test(priority = 3, enabled = false, description = "Test under development")
    public void testForgotPassword() {
        System.out.println("This test is disabled");
    }
    
    @AfterMethod
    public void clearCookies() {
        driver.manage().deleteAllCookies();
        System.out.println("Cookies cleared");
    }
    
    @AfterClass
    public void tearDown() {
        if (driver != null) {
            driver.quit();
            System.out.println("Browser closed");
        }
    }
}
```

---

## Parallel Execution

### testng.xml:
```xml
<suite name="Parallel Suite" parallel="methods" thread-count="3">
    <test name="Tests">
        <classes>
            <class name="com.example.tests.Test1"/>
            <class name="com.example.tests.Test2"/>
        </classes>
    </test>
</suite>
```

**parallel options:**
- `methods` - Run test methods in parallel
- `tests` - Run `<test>` tags in parallel
- `classes` - Run test classes in parallel
- `instances` - Run instances in parallel

---

## DataProvider

Provides data to test methods.

```java
@DataProvider(name = "loginData")
public Object[][] getLoginData() {
    return new Object[][] {
        {"user1", "pass1"},
        {"user2", "pass2"},
        {"user3", "pass3"}
    };
}

@Test(dataProvider = "loginData")
public void testLogin(String username, String password) {
    driver.findElement(By.id("username")).sendKeys(username);
    driver.findElement(By.id("password")).sendKeys(password);
    driver.findElement(By.id("loginBtn")).click();
    
    System.out.println("Testing with: " + username + " / " + password);
}
```

**Runs 3 times with different data.**

---

## Listeners

### ITestListener Example:

```java
import org.testng.ITestListener;
import org.testng.ITestResult;

public class TestListener implements ITestListener {
    
    @Override
    public void onTestStart(ITestResult result) {
        System.out.println("Test Started: " + result.getName());
    }
    
    @Override
    public void onTestSuccess(ITestResult result) {
        System.out.println("Test Passed: " + result.getName());
    }
    
    @Override
    public void onTestFailure(ITestResult result) {
        System.out.println("Test Failed: " + result.getName());
        // Take screenshot
    }
    
    @Override
    public void onTestSkipped(ITestResult result) {
        System.out.println("Test Skipped: " + result.getName());
    }
}
```

**Use listener:**
```java
@Listeners(TestListener.class)
public class LoginTest {
    // Test methods
}
```

---

## Reports

TestNG generates HTML reports automatically.

**Location:** `test-output/index.html`

**Features:**
- Test summary
- Passed/Failed/Skipped counts
- Execution time
- Stack traces for failures

---

## 📝 Interview Questions

### Q1: What is TestNG?
**Answer**: Testing framework for Java with annotations, grouping, parallel execution, and reporting.

### Q2: Advantages of TestNG over JUnit?
**Answer**:
- Flexible test configuration
- Grouping and prioritization
- Data-driven testing (DataProvider)
- Parallel execution
- Better reporting
- Dependency management

### Q3: What are TestNG annotations?
**Answer**: @Test, @BeforeMethod, @AfterMethod, @BeforeClass, @AfterClass, @BeforeTest, @AfterTest, @BeforeSuite, @AfterSuite

### Q4: Execution order of annotations?
**Answer**: @BeforeSuite → @BeforeTest → @BeforeClass → @BeforeMethod → @Test → @AfterMethod → @AfterClass → @AfterTest → @AfterSuite

### Q5: How to prioritize tests?
**Answer**: Use `@Test(priority = 1)`. Lower number = higher priority.

### Q6: How to skip a test?
**Answer**: Use `@Test(enabled = false)` or throw `SkipException`.

### Q7: What is testng.xml?
**Answer**: Configuration file to organize and run test suites.

### Q8: How to group tests?
**Answer**: Use `@Test(groups = "smoke")` and configure in testng.xml.

### Q9: What is DataProvider?
**Answer**: Supplies test data to test methods for data-driven testing.

### Q10: How to run tests in parallel?
**Answer**: Set `parallel="methods"` or `"tests"` in testng.xml suite tag.

---

## 🎯 Practice Exercise
1. Create test class with all annotations
2. Implement test priority and dependencies
3. Create testng.xml for test suite
4. Implement DataProvider for data-driven testing
5. Add test listeners for reporting

**Next**: [Page Object Model](02-Page-Object-Model.md)
