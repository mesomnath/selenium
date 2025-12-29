# Selenium Interview Questions - Intermediate

## Framework & TestNG (Q1-Q15)

### Q1: What is TestNG?
**Answer**: TestNG is a testing framework inspired by JUnit but with more powerful features.

**Features:**
- Annotations (@Test, @BeforeMethod, @AfterMethod)
- Parallel execution
- Data providers
- Test dependencies
- Grouping
- Reporting
- Parameterization

---

### Q2: Important TestNG annotations?
**Answer**:

| Annotation | Execution Order | Purpose |
|-----------|----------------|---------|
| @BeforeSuite | 1 | Before all tests in suite |
| @BeforeTest | 2 | Before test tag in XML |
| @BeforeClass | 3 | Before first method in class |
| @BeforeMethod | 4 | Before each @Test method |
| @Test | 5 | Actual test method |
| @AfterMethod | 6 | After each @Test method |
| @AfterClass | 7 | After last method in class |
| @AfterTest | 8 | After test tag in XML |
| @AfterSuite | 9 | After all tests in suite |

**Example:**
```java
public class TestNGDemo {
    @BeforeSuite
    public void setupSuite() {
        System.out.println("Before Suite");
    }
    
    @BeforeClass
    public void setupClass() {
        System.out.println("Before Class");
    }
    
    @BeforeMethod
    public void setupMethod() {
        System.out.println("Before Method");
    }
    
    @Test
    public void test1() {
        System.out.println("Test 1");
    }
    
    @Test
    public void test2() {
        System.out.println("Test 2");
    }
    
    @AfterMethod
    public void teardownMethod() {
        System.out.println("After Method");
    }
    
    @AfterClass
    public void teardownClass() {
        System.out.println("After Class");
    }
}
```

---

### Q3: What is testng.xml?
**Answer**: Configuration file to organize and execute TestNG tests.

**Example:**
```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Test Suite">
    <test name="Login Tests">
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>
    
    <test name="Dashboard Tests">
        <classes>
            <class name="tests.DashboardTest"/>
        </classes>
    </test>
</suite>
```

---

### Q4: How to run tests in parallel using TestNG?
**Answer**:

**testng.xml:**
```xml
<suite name="Parallel Suite" parallel="tests" thread-count="3">
    <test name="Test 1">
        <classes>
            <class name="tests.Test1"/>
        </classes>
    </test>
    <test name="Test 2">
        <classes>
            <class name="tests.Test2"/>
        </classes>
    </test>
</suite>
```

**Parallel options:**
- `parallel="tests"` - Test tags in parallel
- `parallel="classes"` - Classes in parallel
- `parallel="methods"` - Methods in parallel

---

### Q5: What is @DataProvider in TestNG?
**Answer**: Annotation to supply test data to test methods.

**Example:**
```java
@DataProvider(name = "loginData")
public Object[][] getData() {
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
    driver.findElement(By.id("login")).click();
}
```

---

### Q6: What are TestNG assertions?
**Answer**: Methods to verify expected vs actual results.

**Hard Assertions (Stop on failure):**
```java
Assert.assertEquals(actual, expected);
Assert.assertTrue(condition);
Assert.assertFalse(condition);
Assert.assertNotNull(object);
Assert.fail("Test failed");
```

**Soft Assertions (Continue on failure):**
```java
SoftAssert softAssert = new SoftAssert();
softAssert.assertEquals(actual1, expected1);
softAssert.assertTrue(condition2);
softAssert.assertAll();  // Must call at end
```

---

### Q7: How to skip a test in TestNG?
**Answer**:

**Method 1: @Test(enabled = false)**
```java
@Test(enabled = false)
public void testSkipped() {
    // This test will be skipped
}
```

**Method 2: throw SkipException**
```java
@Test
public void testConditionalSkip() {
    if (condition) {
        throw new SkipException("Skipping this test");
    }
}
```

---

### Q8: What is test dependency in TestNG?
**Answer**: Make one test depend on another.

```java
@Test
public void testLogin() {
    // Login test
}

@Test(dependsOnMethods = "testLogin")
public void testDashboard() {
    // Runs only if testLogin passes
}
```

---

### Q9: How to group tests in TestNG?
**Answer**:

```java
@Test(groups = {"smoke"})
public void test1() {
    // Smoke test
}

@Test(groups = {"regression"})
public void test2() {
    // Regression test
}

@Test(groups = {"smoke", "regression"})
public void test3() {
    // Both groups
}
```

**testng.xml:**
```xml
<suite name="Suite">
    <test name="Smoke Tests">
        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>
        <classes>
            <class name="tests.TestClass"/>
        </classes>
    </test>
</suite>
```

---

### Q10: How to set test priority in TestNG?
**Answer**:

```java
@Test(priority = 1)
public void firstTest() {
    // Runs first
}

@Test(priority = 2)
public void secondTest() {
    // Runs second
}

@Test  // Default priority = 0
public void defaultPriorityTest() {
    // Runs before priority 1 & 2
}
```

---

## Data-Driven Testing (Q11-Q15)

### Q11: What is Data-Driven Testing?
**Answer**: Testing approach where test data is separated from test logic and stored externally (Excel, CSV, Database).

**Benefits:**
- Reusability
- Multiple test scenarios with same script
- Easy maintenance
- Non-technical users can add test data

---

### Q12: How to read data from Excel in Selenium?
**Answer**: Use Apache POI library.

**pom.xml:**
```xml
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>5.2.3</version>
</dependency>
```

**Code:**
```java
import org.apache.poi.xssf.usermodel.*;
import java.io.FileInputStream;

public class ExcelUtils {
    public static Object[][] getExcelData(String filePath, String sheetName) {
        try {
            FileInputStream fis = new FileInputStream(filePath);
            XSSFWorkbook workbook = new XSSFWorkbook(fis);
            XSSFSheet sheet = workbook.getSheet(sheetName);
            
            int rowCount = sheet.getLastRowNum();
            int colCount = sheet.getRow(0).getLastCellNum();
            
            Object[][] data = new Object[rowCount][colCount];
            
            for (int i = 0; i < rowCount; i++) {
                XSSFRow row = sheet.getRow(i + 1);
                for (int j = 0; j < colCount; j++) {
                    data[i][j] = row.getCell(j).getStringCellValue();
                }
            }
            
            workbook.close();
            fis.close();
            
            return data;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
```

**Usage:**
```java
@DataProvider(name = "excelData")
public Object[][] getData() {
    return ExcelUtils.getExcelData("testdata.xlsx", "Sheet1");
}

@Test(dataProvider = "excelData")
public void testWithExcel(String username, String password) {
    // Test logic
}
```

---

### Q13: Difference between @Parameters and @DataProvider?
**Answer**:

| @Parameters | @DataProvider |
|-------------|---------------|
| Data from testng.xml | Data from method |
| Simple values | Complex data structures |
| Limited flexibility | More flexible |
| Suite level | Method level |

**@Parameters Example:**
```xml
<test name="Test">
    <parameter name="browser" value="chrome"/>
    <classes>
        <class name="tests.LoginTest"/>
    </classes>
</test>
```
```java
@Parameters("browser")
@Test
public void test(String browser) {
    System.out.println("Browser: " + browser);
}
```

---

### Q14: How to implement data-driven testing without TestNG?
**Answer**: Can use JUnit with Parameterized tests or custom framework.

**JUnit 5 @ParameterizedTest:**
```java
@ParameterizedTest
@CsvSource({
    "user1, pass1",
    "user2, pass2",
    "user3, pass3"
})
public void testLogin(String username, String password) {
    // Test logic
}
```

---

### Q15: How to handle multiple test data sources?
**Answer**: Create separate DataProvider for each source.

```java
@DataProvider(name = "excelData")
public Object[][] getExcelData() {
    return ExcelUtils.readExcel("data.xlsx");
}

@DataProvider(name = "csvData")
public Object[][] getCsvData() {
    return CsvUtils.readCsv("data.csv");
}

@DataProvider(name = "dbData")
public Object[][] getDbData() {
    return DatabaseUtils.fetchData("SELECT * FROM users");
}

@Test(dataProvider = "excelData")
public void testWithExcel(String user, String pass) {
    // Test
}
```

---

## Selenium Grid & CI/CD (Q16-Q25)

### Q16: What is Selenium Grid?
**Answer**: Tool for parallel and distributed test execution across multiple machines and browsers.

**Architecture:**
```
Hub (4444) - Central point
    ├── Node 1 (Chrome, Firefox)
    ├── Node 2 (Chrome, Edge)
    └── Node 3 (Safari)
```

---

### Q17: How to set up Selenium Grid 4?
**Answer**:

**Standalone Mode:**
```bash
java -jar selenium-server-4.x.jar standalone
```

**Hub-Node Mode:**
```bash
# Start Hub
java -jar selenium-server-4.x.jar hub

# Start Node
java -jar selenium-server-4.x.jar node --hub http://localhost:4444
```

---

### Q18: How to run tests on Grid?
**Answer**:

```java
import org.openqa.selenium.remote.RemoteWebDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import java.net.URL;

ChromeOptions options = new ChromeOptions();
WebDriver driver = new RemoteWebDriver(
    new URL("http://localhost:4444"), 
    options
);

driver.get("https://www.google.com");
driver.quit();
```

---

### Q19: Selenium Grid 3 vs Grid 4?
**Answer**:

| Feature | Grid 3 | Grid 4 |
|---------|--------|--------|
| Architecture | Separate Hub & Node | Standalone/Distributed |
| Docker Support | Limited | Full support |
| UI Dashboard | Basic | Enhanced |
| Observability | Limited | Better logging |
| Session Queue | No | Yes |

---

### Q20: How to integrate Selenium with Jenkins?
**Answer**:

**Steps:**
1. Install Jenkins
2. Install Maven/Gradle
3. Create Jenkins job
4. Configure SCM (Git)
5. Add build steps
6. Configure post-build actions

**Jenkinsfile:**
```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/repo.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
    post {
        always {
            junit '**/target/surefire-reports/*.xml'
            publishHTML([
                reportDir: 'target/surefire-reports',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
        }
    }
}
```

---

### Q21: How to run Selenium in Docker?
**Answer**:

**Using Docker Hub images:**
```bash
# Pull image
docker pull selenium/standalone-chrome

# Run container
docker run -d -p 4444:4444 selenium/standalone-chrome
```

**In test code:**
```java
WebDriver driver = new RemoteWebDriver(
    new URL("http://localhost:4444"), 
    new ChromeOptions()
);
```

**Docker Compose:**
```yaml
version: '3'
services:
  chrome:
    image: selenium/node-chrome:latest
    depends_on:
      - hub
    environment:
      - SE_EVENT_BUS_HOST=hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      
  hub:
    image: selenium/hub:latest
    ports:
      - "4444:4444"
```

---

### Q22: What is CI/CD in testing?
**Answer**: Continuous Integration/Continuous Deployment

**CI:** Automatically build and test code on every commit
**CD:** Automatically deploy to production

**Benefits:**
- Early bug detection
- Faster feedback
- Automated testing
- Consistent environment

---

### Q23: How to generate reports in Selenium?
**Answer**:

**1. TestNG Reports (Built-in)**
```xml
<!-- testng.xml -->
<suite name="Suite">
    <listeners>
        <listener class-name="org.testng.reporters.EmailableReporter"/>
    </listeners>
</suite>
```

**2. Extent Reports**
```java
ExtentReports extent = new ExtentReports();
ExtentSparkReporter spark = new ExtentSparkReporter("report.html");
extent.attachReporter(spark);

ExtentTest test = extent.createTest("Test Name");
test.pass("Step passed");
test.fail("Step failed");

extent.flush();
```

**3. Allure Reports**
```xml
<dependency>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-testng</artifactId>
    <version>2.24.0</version>
</dependency>
```
```java
@Test
public void test() {
    Allure.step("Step 1");
    // Test logic
}
```

---

### Q24: Best practices for CI/CD with Selenium?
**Answer**:

✅ **DO:**
- Run tests in headless mode
- Use Docker containers
- Parallel execution
- Proper reporting
- Version control
- Separate test environments

**Example headless:**
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
WebDriver driver = new ChromeDriver(options);
```

---

### Q25: How to handle test failures in CI/CD?
**Answer**:

**1. Retry Failed Tests**
```xml
<suite name="Suite">
    <test name="Test">
        <classes>
            <class name="tests.LoginTest">
                <methods>
                    <include name="testLogin" invocation-count="3"/>
                </methods>
            </class>
        </classes>
    </test>
</suite>
```

**2. Screenshot on Failure**
```java
@AfterMethod
public void afterMethod(ITestResult result) {
    if (result.getStatus() == ITestResult.FAILURE) {
        takeScreenshot(result.getName());
    }
}
```

**3. Email Notifications**
```java
// Jenkins email plugin
// Configure in post-build actions
```

---

## 🎯 Key Takeaways
- Master TestNG annotations and execution flow
- Understand parallel execution
- Know data-driven testing approaches
- Selenium Grid for distributed testing
- CI/CD integration is essential
- Proper reporting and failure handling

**Next**: [Complete Tutorial Index](../README.md)
