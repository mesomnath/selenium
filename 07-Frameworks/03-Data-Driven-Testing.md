# Data-Driven Testing in Selenium

## What is Data-Driven Testing?

**Data-Driven Testing (DDT)** is a testing approach where test data is separated from test scripts. The same test logic runs with multiple sets of data.

### Benefits:
- Reduce code duplication
- Test multiple scenarios
- Easy maintenance
- Reusable test scripts
- Better test coverage

---

## Data Sources

### 1. Excel Files (Apache POI)
### 2. CSV Files
### 3. Database (JDBC)
### 4. JSON Files
### 5. TestNG DataProvider
### 6. Properties Files

---

## 1. Excel Files (Apache POI)

### Setup

**Maven Dependencies:**
```xml
<dependencies>
    <!-- Apache POI for Excel -->
    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi</artifactId>
        <version>5.2.3</version>
    </dependency>
    <dependency>
        <groupId>org.apache.poi</groupId>
        <artifactId>poi-ooxml</artifactId>
        <version>5.2.3</version>
    </dependency>
</dependencies>
```

---

### Excel Utility Class

```java
package com.example.utils;

import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import java.io.FileInputStream;
import java.io.IOException;

public class ExcelUtils {
    
    private Workbook workbook;
    private Sheet sheet;
    
    // Load Excel file
    public ExcelUtils(String filePath, String sheetName) {
        try {
            FileInputStream fis = new FileInputStream(filePath);
            workbook = new XSSFWorkbook(fis);
            sheet = workbook.getSheet(sheetName);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // Get row count
    public int getRowCount() {
        return sheet.getLastRowNum() + 1;
    }
    
    // Get column count
    public int getColumnCount() {
        return sheet.getRow(0).getLastCellNum();
    }
    
    // Get cell data
    public String getCellData(int rowNum, int colNum) {
        Cell cell = sheet.getRow(rowNum).getCell(colNum);
        
        if (cell == null) {
            return "";
        }
        
        switch (cell.getCellType()) {
            case STRING:
                return cell.getStringCellValue();
            case NUMERIC:
                return String.valueOf((int) cell.getNumericCellValue());
            case BOOLEAN:
                return String.valueOf(cell.getBooleanCellValue());
            default:
                return "";
        }
    }
    
    // Get all data as 2D array
    public Object[][] getAllData() {
        int rows = getRowCount();
        int cols = getColumnCount();
        
        Object[][] data = new Object[rows - 1][cols];  // Exclude header
        
        for (int i = 1; i < rows; i++) {  // Start from 1 to skip header
            for (int j = 0; j < cols; j++) {
                data[i - 1][j] = getCellData(i, j);
            }
        }
        
        return data;
    }
    
    // Close workbook
    public void close() {
        try {
            workbook.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

### Excel Test Data

**testdata.xlsx:**

| Username | Password | ExpectedResult |
|----------|----------|----------------|
| validuser | validpass | Success |
| invaliduser | wrongpass | Error |
| admin | admin123 | Success |
| user1 | pass1 | Error |

---

### Test Using Excel Data

```java
package com.example.tests;

import com.example.utils.ExcelUtils;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.*;

public class LoginTest {
    
    WebDriver driver;
    ExcelUtils excel;
    
    @BeforeClass
    public void setUp() {
        driver = new ChromeDriver();
        excel = new ExcelUtils("src/test/resources/testdata.xlsx", "LoginData");
    }
    
    @Test
    public void testLogin() {
        int rows = excel.getRowCount();
        
        for (int i = 1; i < rows; i++) {  // Skip header row
            String username = excel.getCellData(i, 0);
            String password = excel.getCellData(i, 1);
            String expected = excel.getCellData(i, 2);
            
            // Navigate to login
            driver.get("https://example.com/login");
            
            // Enter credentials
            driver.findElement(By.id("username")).sendKeys(username);
            driver.findElement(By.id("password")).sendKeys(password);
            driver.findElement(By.id("loginBtn")).click();
            
            // Verify result
            if (expected.equals("Success")) {
                Assert.assertTrue(driver.getCurrentUrl().contains("dashboard"),
                    "Login failed for user: " + username);
            } else {
                Assert.assertTrue(
                    driver.findElement(By.className("error")).isDisplayed(),
                    "Error not shown for invalid user: " + username);
            }
            
            System.out.println("Test completed for: " + username);
        }
    }
    
    @AfterClass
    public void tearDown() {
        excel.close();
        driver.quit();
    }
}
```

---

## 2. TestNG DataProvider

### Simple DataProvider

```java
@DataProvider(name = "loginData")
public Object[][] getLoginData() {
    return new Object[][] {
        {"user1", "pass1", "Success"},
        {"user2", "wrongpass", "Error"},
        {"admin", "admin123", "Success"},
        {"invalid", "invalid", "Error"}
    };
}

@Test(dataProvider = "loginData")
public void testLogin(String username, String password, String expectedResult) {
    driver.get("https://example.com/login");
    
    driver.findElement(By.id("username")).sendKeys(username);
    driver.findElement(By.id("password")).sendKeys(password);
    driver.findElement(By.id("loginBtn")).click();
    
    if (expectedResult.equals("Success")) {
        Assert.assertTrue(driver.getCurrentUrl().contains("dashboard"));
    } else {
        Assert.assertTrue(driver.findElement(By.className("error")).isDisplayed());
    }
}
```

---

### DataProvider with Excel

```java
@DataProvider(name = "excelData")
public Object[][] getExcelData() {
    ExcelUtils excel = new ExcelUtils("src/test/resources/testdata.xlsx", "LoginData");
    Object[][] data = excel.getAllData();
    excel.close();
    return data;
}

@Test(dataProvider = "excelData")
public void testWithExcelData(String username, String password, String expected) {
    // Test logic
}
```

---

## 3. CSV Files

### CSV Utility

```java
package com.example.utils;

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class CSVUtils {
    
    public static Object[][] readCSV(String filePath) {
        List<String[]> records = new ArrayList<>();
        
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line;
            boolean firstLine = true;
            
            while ((line = br.readLine()) != null) {
                if (firstLine) {
                    firstLine = false;  // Skip header
                    continue;
                }
                
                String[] values = line.split(",");
                records.add(values);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        // Convert List to 2D array
        Object[][] data = new Object[records.size()][];
        for (int i = 0; i < records.size(); i++) {
            data[i] = records.get(i);
        }
        
        return data;
    }
}
```

---

### CSV Test Data

**testdata.csv:**
```csv
Username,Password,ExpectedResult
validuser,validpass,Success
invaliduser,wrongpass,Error
admin,admin123,Success
```

---

### Test Using CSV

```java
@DataProvider(name = "csvData")
public Object[][] getCSVData() {
    return CSVUtils.readCSV("src/test/resources/testdata.csv");
}

@Test(dataProvider = "csvData")
public void testLoginWithCSV(String username, String password, String expected) {
    driver.get("https://example.com/login");
    
    driver.findElement(By.id("username")).sendKeys(username);
    driver.findElement(By.id("password")).sendKeys(password);
    driver.findElement(By.id("loginBtn")).click();
    
    // Verify
}
```

---

## 4. JSON Files

### JSON Dependency

```xml
<dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
    <version>2.10.1</version>
</dependency>
```

---

### JSON Test Data

**testdata.json:**
```json
[
    {
        "username": "validuser",
        "password": "validpass",
        "expectedResult": "Success"
    },
    {
        "username": "invaliduser",
        "password": "wrongpass",
        "expectedResult": "Error"
    }
]
```

---

### JSON Utility

```java
package com.example.utils;

import com.google.gson.Gson;
import com.google.gson.reflect.TypeToken;
import java.io.FileReader;
import java.io.IOException;
import java.lang.reflect.Type;
import java.util.List;

public class JSONUtils {
    
    public static List<LoginData> readJSON(String filePath) {
        Gson gson = new Gson();
        
        try (FileReader reader = new FileReader(filePath)) {
            Type listType = new TypeToken<List<LoginData>>(){}.getType();
            return gson.fromJson(reader, listType);
        } catch (IOException e) {
            e.printStackTrace();
            return null;
        }
    }
}

// Data model
class LoginData {
    String username;
    String password;
    String expectedResult;
    
    // Getters and setters
}
```

---

## 5. Database (JDBC)

### JDBC Setup

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>
```

---

### Database Utility

```java
package com.example.utils;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class DatabaseUtils {
    
    private static final String URL = "jdbc:mysql://localhost:3306/testdb";
    private static final String USER = "root";
    private static final String PASSWORD = "password";
    
    public static Object[][] getTestData(String query) {
        List<Object[]> records = new ArrayList<>();
        
        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(query)) {
            
            ResultSetMetaData metaData = rs.getMetaData();
            int columnCount = metaData.getColumnCount();
            
            while (rs.next()) {
                Object[] row = new Object[columnCount];
                for (int i = 0; i < columnCount; i++) {
                    row[i] = rs.getObject(i + 1);
                }
                records.add(row);
            }
            
        } catch (SQLException e) {
            e.printStackTrace();
        }
        
        // Convert to 2D array
        Object[][] data = new Object[records.size()][];
        return records.toArray(data);
    }
}
```

---

### Test Using Database

```java
@DataProvider(name = "dbData")
public Object[][] getDBData() {
    String query = "SELECT username, password, expected_result FROM login_test_data";
    return DatabaseUtils.getTestData(query);
}

@Test(dataProvider = "dbData")
public void testLoginWithDB(String username, String password, String expected) {
    // Test logic
}
```

---

## Complete Data-Driven Framework

### Project Structure
```
src/
├── main/java/
│   └── com/example/
│       ├── pages/
│       │   └── LoginPage.java
│       └── utils/
│           ├── ExcelUtils.java
│           ├── CSVUtils.java
│           └── DatabaseUtils.java
├── test/java/
│   └── com/example/tests/
│       └── LoginTest.java
└── test/resources/
    ├── testdata.xlsx
    ├── testdata.csv
    └── testdata.json
```

---

### Page Object Model

```java
package com.example.pages;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;

public class LoginPage {
    
    WebDriver driver;
    
    // Locators
    By usernameField = By.id("username");
    By passwordField = By.id("password");
    By loginButton = By.id("loginBtn");
    By errorMessage = By.className("error");
    
    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }
    
    public void login(String username, String password) {
        driver.findElement(usernameField).sendKeys(username);
        driver.findElement(passwordField).sendKeys(password);
        driver.findElement(loginButton).click();
    }
    
    public boolean isErrorDisplayed() {
        return driver.findElement(errorMessage).isDisplayed();
    }
}
```

---

### Complete Test

```java
package com.example.tests;

import com.example.pages.LoginPage;
import com.example.utils.ExcelUtils;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.*;

public class DataDrivenLoginTest {
    
    WebDriver driver;
    LoginPage loginPage;
    
    @BeforeClass
    public void setUp() {
        driver = new ChromeDriver();
        driver.manage().window().maximize();
        loginPage = new LoginPage(driver);
    }
    
    @DataProvider(name = "loginTestData")
    public Object[][] getTestData() {
        ExcelUtils excel = new ExcelUtils(
            "src/test/resources/testdata.xlsx", 
            "LoginData"
        );
        Object[][] data = excel.getAllData();
        excel.close();
        return data;
    }
    
    @Test(dataProvider = "loginTestData")
    public void testLogin(String username, String password, String expectedResult) {
        driver.get("https://example.com/login");
        
        // Perform login
        loginPage.login(username, password);
        
        // Verify result
        if (expectedResult.equalsIgnoreCase("Success")) {
            String currentUrl = driver.getCurrentUrl();
            Assert.assertTrue(currentUrl.contains("dashboard"),
                "Login failed for user: " + username);
            System.out.println("✓ Login successful for: " + username);
        } else {
            Assert.assertTrue(loginPage.isErrorDisplayed(),
                "Error message not shown for: " + username);
            System.out.println("✓ Error displayed for invalid user: " + username);
        }
    }
    
    @AfterClass
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

---

## 📝 Interview Questions

### Q1: What is Data-Driven Testing?
**Answer**: Testing approach where test data is separated from test logic, allowing same test to run with multiple data sets.

### Q2: What are common data sources for DDT?
**Answer**: Excel, CSV, JSON, Database, XML, TestNG DataProvider, Properties files.

### Q3: What is Apache POI?
**Answer**: Java library to read/write Microsoft Office files (Excel, Word, PowerPoint).

### Q4: How to read Excel in Selenium?
**Answer**: Use Apache POI:
```java
FileInputStream fis = new FileInputStream("file.xlsx");
Workbook workbook = new XSSFWorkbook(fis);
Sheet sheet = workbook.getSheet("SheetName");
```

### Q5: What is TestNG DataProvider?
**Answer**: Annotation that supplies data to test methods:
```java
@DataProvider(name = "data")
public Object[][] getData() {
    return new Object[][] { {"user1", "pass1"}, {"user2", "pass2"} };
}
```

### Q6: Advantages of Data-Driven Testing?
**Answer**:
- Reusable test scripts
- Easy maintenance
- Better test coverage
- Reduced code duplication
- Non-technical users can modify test data

### Q7: How to handle multiple data sources?
**Answer**: Create utility classes for each source (ExcelUtils, CSVUtils, DBUtils) and use DataProvider.

### Q8: Difference between hardcoded data and DDT?
**Answer**:
- **Hardcoded**: Data in test code, difficult to maintain
- **DDT**: Data in external files, easy to maintain and modify

### Q9: How to skip header row in Excel?
**Answer**: Start loop from index 1:
```java
for (int i = 1; i < rowCount; i++) { }
```

### Q10: Can we use multiple DataProviders in one class?
**Answer**: Yes, with different names:
```java
@Test(dataProvider = "data1")
@Test(dataProvider = "data2")
```

---

## 🎯 Practice Exercise
1. Create Excel file with test data
2. Implement ExcelUtils class
3. Create data-driven login test
4. Use TestNG DataProvider with Excel
5. Implement CSV and JSON data sources

**Next**: [Screenshots and Reporting](04-Screenshots-Reporting.md)
