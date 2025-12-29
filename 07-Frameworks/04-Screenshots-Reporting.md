# Screenshots and Reporting in Selenium

## Taking Screenshots

### Why Take Screenshots?
- Debug test failures
- Evidence of execution
- Bug reporting
- Test documentation

---

## 1. TakesScreenshot Interface

### Basic Screenshot

**Java:**
```java
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import java.io.File;
import java.io.IOException;
import org.apache.commons.io.FileUtils;

public void takeScreenshot(String fileName) throws IOException {
    // Cast driver to TakesScreenshot
    TakesScreenshot ts = (TakesScreenshot) driver;
    
    // Capture screenshot as file
    File source = ts.getScreenshotAs(OutputType.FILE);
    
    // Define destination
    File destination = new File("screenshots/" + fileName + ".png");
    
    // Copy file to destination
    FileUtils.copyFile(source, destination);
    
    System.out.println("Screenshot saved: " + destination.getAbsolutePath());
}
```

**Usage:**
```java
@Test
public void testLogin() {
    driver.get("https://example.com");
    takeScreenshot("loginPage");
    
    driver.findElement(By.id("username")).sendKeys("test");
    takeScreenshot("afterUsername");
}
```

---

### Screenshot on Failure

```java
import org.testng.ITestResult;
import org.testng.annotations.AfterMethod;

@AfterMethod
public void takeScreenshotOnFailure(ITestResult result) throws IOException {
    if (result.getStatus() == ITestResult.FAILURE) {
        String testName = result.getName();
        takeScreenshot(testName + "_failure");
    }
}
```

---

### Screenshot Utility Class

```java
package com.example.utils;

import org.apache.commons.io.FileUtils;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;
import org.openqa.selenium.WebDriver;
import java.io.File;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.Date;

public class ScreenshotUtils {
    
    // Take screenshot with timestamp
    public static String captureScreenshot(WebDriver driver, String testName) {
        String timestamp = new SimpleDateFormat("yyyyMMdd_HHmmss").format(new Date());
        String fileName = testName + "_" + timestamp + ".png";
        
        TakesScreenshot ts = (TakesScreenshot) driver;
        File source = ts.getScreenshotAs(OutputType.FILE);
        String destination = "screenshots/" + fileName;
        File finalDestination = new File(destination);
        
        try {
            FileUtils.copyFile(source, finalDestination);
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        return destination;
    }
    
    // Take screenshot with custom path
    public static void captureScreenshot(WebDriver driver, String path, String fileName) {
        TakesScreenshot ts = (TakesScreenshot) driver;
        File source = ts.getScreenshotAs(OutputType.FILE);
        
        try {
            FileUtils.copyFile(source, new File(path + "/" + fileName + ".png"));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // Get screenshot as Base64 (for reports)
    public static String getBase64Screenshot(WebDriver driver) {
        TakesScreenshot ts = (TakesScreenshot) driver;
        return ts.getScreenshotAs(OutputType.BASE64);
    }
}
```

---

## 2. Element Screenshot (Selenium 4)

```java
import org.openqa.selenium.WebElement;

// Capture specific element
WebElement element = driver.findElement(By.id("logo"));
File screenshot = element.getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(screenshot, new File("element.png"));
```

---

## 3. Full Page Screenshot

```java
import ru.yandex.qatools.ashot.AShot;
import ru.yandex.qatools.ashot.Screenshot;
import javax.imageio.ImageIO;

public void takeFullPageScreenshot(String fileName) {
    Screenshot screenshot = new AShot()
        .shootingStrategy(ShootingStrategies.viewportPasting(1000))
        .takeScreenshot(driver);
    
    try {
        ImageIO.write(screenshot.getImage(), "PNG", 
            new File("screenshots/" + fileName + ".png"));
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

**Maven Dependency:**
```xml
<dependency>
    <groupId>ru.yandex.qatools.ashot</groupId>
    <artifactId>ashot</artifactId>
    <version>1.5.4</version>
</dependency>
```

---

## TestNG Reports

### Default HTML Report

TestNG automatically generates reports in `test-output/` folder:
- `index.html` - Main report
- `emailable-report.html` - Email-friendly report

**Features:**
- Test summary
- Pass/Fail counts
- Execution time
- Stack traces

---

### Custom TestNG Report

```java
import org.testng.ITestContext;
import org.testng.ITestListener;
import org.testng.ITestResult;

public class CustomReportListener implements ITestListener {
    
    @Override
    public void onTestStart(ITestResult result) {
        System.out.println("Test Started: " + result.getName());
    }
    
    @Override
    public void onTestSuccess(ITestResult result) {
        System.out.println("✓ Test Passed: " + result.getName());
    }
    
    @Override
    public void onTestFailure(ITestResult result) {
        System.out.println("✗ Test Failed: " + result.getName());
        
        // Take screenshot
        WebDriver driver = ((BaseTest) result.getInstance()).getDriver();
        ScreenshotUtils.captureScreenshot(driver, result.getName());
    }
    
    @Override
    public void onTestSkipped(ITestResult result) {
        System.out.println("⊘ Test Skipped: " + result.getName());
    }
    
    @Override
    public void onFinish(ITestContext context) {
        System.out.println("\n========== Test Summary ==========");
        System.out.println("Total Tests: " + context.getAllTestMethods().length);
        System.out.println("Passed: " + context.getPassedTests().size());
        System.out.println("Failed: " + context.getFailedTests().size());
        System.out.println("Skipped: " + context.getSkippedTests().size());
        System.out.println("==================================\n");
    }
}
```

**Use in test:**
```java
@Listeners(CustomReportListener.class)
public class LoginTest extends BaseTest {
    // Tests
}
```

---

## Extent Reports

### Setup

**Maven Dependency:**
```xml
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>5.0.9</version>
</dependency>
```

---

### Extent Report Manager

```java
package com.example.reports;

import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.ExtentTest;
import com.aventstack.extentreports.reporter.ExtentSparkReporter;
import com.aventstack.extentreports.reporter.configuration.Theme;

public class ExtentManager {
    
    private static ExtentReports extent;
    private static ExtentTest test;
    
    public static ExtentReports createInstance(String fileName) {
        ExtentSparkReporter sparkReporter = new ExtentSparkReporter(fileName);
        
        sparkReporter.config().setTheme(Theme.DARK);
        sparkReporter.config().setDocumentTitle("Automation Report");
        sparkReporter.config().setReportName("Test Execution Report");
        sparkReporter.config().setTimeStampFormat("yyyy-MM-dd HH:mm:ss");
        
        extent = new ExtentReports();
        extent.attachReporter(sparkReporter);
        
        extent.setSystemInfo("OS", System.getProperty("os.name"));
        extent.setSystemInfo("Java Version", System.getProperty("java.version"));
        extent.setSystemInfo("Selenium Version", "4.15.0");
        extent.setSystemInfo("Browser", "Chrome");
        
        return extent;
    }
    
    public static ExtentReports getInstance() {
        if (extent == null) {
            createInstance("reports/ExtentReport.html");
        }
        return extent;
    }
}
```

---

### Extent Test Listener

```java
package com.example.listeners;

import com.aventstack.extentreports.ExtentReports;
import com.aventstack.extentreports.ExtentTest;
import com.aventstack.extentreports.Status;
import com.aventstack.extentreports.markuputils.ExtentColor;
import com.aventstack.extentreports.markuputils.MarkupHelper;
import com.example.reports.ExtentManager;
import com.example.utils.ScreenshotUtils;
import org.testng.ITestContext;
import org.testng.ITestListener;
import org.testng.ITestResult;

public class ExtentTestListener implements ITestListener {
    
    private static ExtentReports extent = ExtentManager.getInstance();
    private static ThreadLocal<ExtentTest> extentTest = new ThreadLocal<>();
    
    @Override
    public void onTestStart(ITestResult result) {
        ExtentTest test = extent.createTest(result.getMethod().getMethodName());
        extentTest.set(test);
    }
    
    @Override
    public void onTestSuccess(ITestResult result) {
        extentTest.get().log(Status.PASS, 
            MarkupHelper.createLabel(result.getName() + " PASSED", ExtentColor.GREEN));
    }
    
    @Override
    public void onTestFailure(ITestResult result) {
        extentTest.get().log(Status.FAIL, 
            MarkupHelper.createLabel(result.getName() + " FAILED", ExtentColor.RED));
        
        extentTest.get().log(Status.FAIL, result.getThrowable());
        
        // Add screenshot
        WebDriver driver = ((BaseTest) result.getInstance()).getDriver();
        String screenshotPath = ScreenshotUtils.captureScreenshot(driver, result.getName());
        
        try {
            extentTest.get().addScreenCaptureFromPath(screenshotPath);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    
    @Override
    public void onTestSkipped(ITestResult result) {
        extentTest.get().log(Status.SKIP, 
            MarkupHelper.createLabel(result.getName() + " SKIPPED", ExtentColor.ORANGE));
    }
    
    @Override
    public void onFinish(ITestContext context) {
        extent.flush();
    }
}
```

---

### Using Extent Reports in Tests

```java
package com.example.tests;

import com.aventstack.extentreports.ExtentTest;
import com.aventstack.extentreports.Status;
import com.example.listeners.ExtentTestListener;
import org.testng.Assert;
import org.testng.annotations.Listeners;
import org.testng.annotations.Test;

@Listeners(ExtentTestListener.class)
public class LoginTest extends BaseTest {
    
    @Test
    public void testValidLogin() {
        ExtentTest test = ExtentTestListener.getTest();
        
        test.log(Status.INFO, "Starting login test");
        test.log(Status.INFO, "Navigating to login page");
        driver.get("https://example.com/login");
        
        test.log(Status.INFO, "Entering username");
        driver.findElement(By.id("username")).sendKeys("testuser");
        
        test.log(Status.INFO, "Entering password");
        driver.findElement(By.id("password")).sendKeys("testpass");
        
        test.log(Status.INFO, "Clicking login button");
        driver.findElement(By.id("loginBtn")).click();
        
        test.log(Status.INFO, "Verifying successful login");
        Assert.assertTrue(driver.getCurrentUrl().contains("dashboard"));
        
        test.log(Status.PASS, "Login test completed successfully");
    }
}
```

---

## Allure Reports

### Setup

**Maven Dependency:**
```xml
<dependency>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-testng</artifactId>
    <version>2.24.0</version>
</dependency>
```

**allure.properties:**
```properties
allure.results.directory=target/allure-results
```

---

### Using Allure Annotations

```java
import io.qameta.allure.*;
import org.testng.annotations.Test;

@Epic("User Management")
@Feature("Login")
public class LoginTest {
    
    @Test
    @Story("Valid Login")
    @Description("Test login with valid credentials")
    @Severity(SeverityLevel.CRITICAL)
    public void testValidLogin() {
        login("validuser", "validpass");
    }
    
    @Step("Login with username: {username} and password: {password}")
    public void login(String username, String password) {
        driver.findElement(By.id("username")).sendKeys(username);
        driver.findElement(By.id("password")).sendKeys(password);
        driver.findElement(By.id("loginBtn")).click();
    }
    
    @Attachment(value = "Screenshot", type = "image/png")
    public byte[] saveScreenshot() {
        return ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
    }
}
```

**Generate Report:**
```bash
allure serve target/allure-results
```

---

## Complete Example with All Features

### BaseTest

```java
package com.example.base;

import com.example.utils.ScreenshotUtils;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.ITestResult;
import org.testng.annotations.*;
import java.io.IOException;

public class BaseTest {
    
    protected WebDriver driver;
    
    @BeforeClass
    public void setUp() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
    }
    
    @AfterMethod
    public void takeScreenshotOnFailure(ITestResult result) {
        if (result.getStatus() == ITestResult.FAILURE) {
            ScreenshotUtils.captureScreenshot(driver, result.getName() + "_FAILED");
        }
    }
    
    @AfterClass
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
    
    public WebDriver getDriver() {
        return driver;
    }
}
```

---

### Test with Screenshots and Reporting

```java
package com.example.tests;

import com.aventstack.extentreports.Status;
import com.example.base.BaseTest;
import com.example.listeners.ExtentTestListener;
import com.example.utils.ScreenshotUtils;
import org.openqa.selenium.By;
import org.testng.Assert;
import org.testng.annotations.Listeners;
import org.testng.annotations.Test;

@Listeners(ExtentTestListener.class)
public class CompleteTest extends BaseTest {
    
    @Test(priority = 1)
    public void testHomePage() {
        ExtentTestListener.getTest().log(Status.INFO, "Opening home page");
        driver.get("https://example.com");
        
        ScreenshotUtils.captureScreenshot(driver, "homepage");
        
        String title = driver.getTitle();
        ExtentTestListener.getTest().log(Status.INFO, "Page title: " + title);
        
        Assert.assertEquals(title, "Example Domain");
        ExtentTestListener.getTest().log(Status.PASS, "Title verified");
    }
    
    @Test(priority = 2)
    public void testLogin() {
        ExtentTestListener.getTest().log(Status.INFO, "Testing login flow");
        
        driver.get("https://example.com/login");
        ScreenshotUtils.captureScreenshot(driver, "login_page");
        
        driver.findElement(By.id("username")).sendKeys("testuser");
        driver.findElement(By.id("password")).sendKeys("testpass");
        ScreenshotUtils.captureScreenshot(driver, "credentials_entered");
        
        driver.findElement(By.id("loginBtn")).click();
        ScreenshotUtils.captureScreenshot(driver, "after_login");
        
        Assert.assertTrue(driver.getCurrentUrl().contains("dashboard"));
        ExtentTestListener.getTest().log(Status.PASS, "Login successful");
    }
}
```

---

## 📝 Interview Questions

### Q1: How to take screenshot in Selenium?
**Answer**:
```java
TakesScreenshot ts = (TakesScreenshot) driver;
File source = ts.getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(source, new File("screenshot.png"));
```

### Q2: When to take screenshots?
**Answer**: On test failure, after critical steps, before/after actions, for documentation.

### Q3: How to take screenshot on test failure?
**Answer**: Use `@AfterMethod` with `ITestResult`:
```java
@AfterMethod
public void screenshot(ITestResult result) {
    if (result.getStatus() == ITestResult.FAILURE) {
        takeScreenshot(result.getName());
    }
}
```

### Q4: What is Extent Reports?
**Answer**: Popular HTML reporting library for test automation with screenshots, logs, and charts.

### Q5: How to attach screenshot to Extent Report?
**Answer**:
```java
test.addScreenCaptureFromPath(screenshotPath);
```

### Q6: What is Allure Report?
**Answer**: Flexible, modern reporting framework with detailed test execution information.

### Q7: How to take element screenshot in Selenium 4?
**Answer**:
```java
WebElement element = driver.findElement(By.id("logo"));
File screenshot = element.getScreenshotAs(OutputType.FILE);
```

### Q8: What is TestNG default report?
**Answer**: `test-output/index.html` - Generated automatically after test execution.

### Q9: How to generate Allure report?
**Answer**: `allure serve target/allure-results`

### Q10: Difference between TakesScreenshot and AShot?
**Answer**:
- **TakesScreenshot**: Viewport screenshot (visible area)
- **AShot**: Full page screenshot (including scrollable area)

---

## 🎯 Practice Exercise
1. Implement screenshot utility class
2. Take screenshot on test failure
3. Configure Extent Reports
4. Create custom test listener
5. Generate Allure report with screenshots

---

**🎉 Congratulations! You've completed the Selenium Testing course!**

**Next Steps:**
- Review [Interview Questions](../08-Interview-Questions/00-Top-100-QA.md)
- Build real-world automation framework
- Practice with live projects
- Explore CI/CD integration
