# Selenium Interview Questions - Scenario Based

## Real-World Testing Scenarios

### Q1: How would you automate a login scenario with validation?
**Answer**:
```java
@Test
public void testLoginScenario() {
    // Navigate to login page
    driver.get("https://example.com/login");
    
    // Enter credentials
    driver.findElement(By.id("username")).sendKeys("testuser");
    driver.findElement(By.id("password")).sendKeys("password123");
    
    // Click login
    driver.findElement(By.id("loginBtn")).click();
    
    // Wait for dashboard
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.urlContains("/dashboard"));
    
    // Verify login success
    Assert.assertTrue(driver.getCurrentUrl().contains("/dashboard"));
    Assert.assertTrue(driver.findElement(By.id("welcomeMsg")).isDisplayed());
    
    // Verify user name
    String displayName = driver.findElement(By.className("user-name")).getText();
    Assert.assertEquals(displayName, "Test User");
}
```

**Better Approach with POM:**
```java
@Test
public void testLoginWithPOM() {
    LoginPage loginPage = new LoginPage(driver);
    HomePage homePage = loginPage.login("testuser", "password123");
    
    Assert.assertTrue(homePage.isLogoutDisplayed());
    Assert.assertEquals(homePage.getWelcomeMessage(), "Welcome, Test User!");
}
```

---

### Q2: How to handle a scenario where element loads after AJAX call?
**Answer**:
```java
public void handleAjaxElement() {
    // Click button that triggers AJAX
    driver.findElement(By.id("loadDataBtn")).click();
    
    // Wait for AJAX to complete
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
    
    // Option 1: Wait for specific element
    WebElement resultElement = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.id("ajaxResult"))
    );
    
    // Option 2: Wait for jQuery AJAX to complete
    wait.until((ExpectedCondition<Boolean>) driver -> {
        JavascriptExecutor js = (JavascriptExecutor) driver;
        return (Boolean) js.executeScript("return jQuery.active == 0");
    });
    
    // Option 3: Wait for loading spinner to disappear
    wait.until(ExpectedConditions.invisibilityOfElementLocated(
        By.className("loading-spinner")
    ));
    
    // Now interact with element
    String result = resultElement.getText();
    System.out.println("AJAX Result: " + result);
}
```

---

### Q3: How to test a form with multiple fields and validations?
**Answer**:
```java
@Test
public void testRegistrationForm() {
    driver.get("https://example.com/register");
    
    // Fill form
    driver.findElement(By.id("firstName")).sendKeys("John");
    driver.findElement(By.id("lastName")).sendKeys("Doe");
    driver.findElement(By.id("email")).sendKeys("john@example.com");
    driver.findElement(By.id("phone")).sendKeys("1234567890");
    
    // Select dropdown
    Select country = new Select(driver.findElement(By.id("country")));
    country.selectByVisibleText("United States");
    
    // Handle checkbox
    WebElement terms = driver.findElement(By.id("agreeTerms"));
    if (!terms.isSelected()) {
        terms.click();
    }
    
    // Submit form
    driver.findElement(By.id("submitBtn")).click();
    
    // Verify success message
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement successMsg = wait.until(
        ExpectedConditions.visibilityOfElementLocated(By.className("success"))
    );
    
    Assert.assertTrue(successMsg.getText().contains("Registration Successful"));
}

@Test
public void testFormValidations() {
    driver.get("https://example.com/register");
    
    // Test empty email validation
    driver.findElement(By.id("email")).clear();
    driver.findElement(By.id("submitBtn")).click();
    
    String emailError = driver.findElement(By.id("emailError")).getText();
    Assert.assertEquals(emailError, "Email is required");
    
    // Test invalid email format
    driver.findElement(By.id("email")).sendKeys("invalid-email");
    driver.findElement(By.id("submitBtn")).click();
    
    emailError = driver.findElement(By.id("emailError")).getText();
    Assert.assertEquals(emailError, "Invalid email format");
}
```

---

### Q4: How to handle a calendar/date picker?
**Answer**:
```java
public void selectDateFromCalendar(String day, String month, String year) {
    // Click on date picker
    driver.findElement(By.id("datePicker")).click();
    
    // Method 1: Direct JavaScript
    JavascriptExecutor js = (JavascriptExecutor) driver;
    js.executeScript("document.getElementById('datePicker').value='2024-12-25'");
    
    // Method 2: Manual selection
    // Select year
    Select yearDropdown = new Select(driver.findElement(By.className("year")));
    yearDropdown.selectByVisibleText(year);
    
    // Select month
    Select monthDropdown = new Select(driver.findElement(By.className("month")));
    monthDropdown.selectByVisibleText(month);
    
    // Click on day
    driver.findElement(By.xpath("//td[text()='" + day + "']")).click();
}

// Bootstrap date picker
public void selectBootstrapDate(String date) {
    driver.findElement(By.id("datePicker")).click();
    
    // Navigate months
    while (!driver.findElement(By.className("datepicker-switch"))
            .getText().contains("December 2024")) {
        driver.findElement(By.className("next")).click();
    }
    
    // Select day
    driver.findElement(By.xpath("//td[@class='day' and text()='25']")).click();
}
```

---

### Q5: How to handle dynamic tables?
**Answer**:
```java
public void handleDynamicTable() {
    // Get all rows
    List<WebElement> rows = driver.findElements(
        By.xpath("//table[@id='dataTable']/tbody/tr")
    );
    
    System.out.println("Total rows: " + rows.size());
    
    // Iterate through rows
    for (int i = 1; i <= rows.size(); i++) {
        // Get cells in current row
        List<WebElement> cells = driver.findElements(
            By.xpath("//table[@id='dataTable']/tbody/tr[" + i + "]/td")
        );
        
        for (WebElement cell : cells) {
            System.out.print(cell.getText() + "\t");
        }
        System.out.println();
    }
}

public void findAndClickInTable(String searchText) {
    // Find row containing text and click edit button
    WebElement editBtn = driver.findElement(By.xpath(
        "//table[@id='dataTable']//tr[td[text()='" + searchText + "']]//button[text()='Edit']"
    ));
    editBtn.click();
}

public void getSpecificCellData(int row, int column) {
    WebElement cell = driver.findElement(By.xpath(
        "//table[@id='dataTable']/tbody/tr[" + row + "]/td[" + column + "]"
    ));
    System.out.println("Cell data: " + cell.getText());
}

public void sortTableAndVerify(String columnName) {
    // Click on column header to sort
    driver.findElement(By.xpath("//th[text()='" + columnName + "']")).click();
    
    // Get all values from column
    List<WebElement> columnValues = driver.findElements(
        By.xpath("//table[@id='dataTable']/tbody/tr/td[2]")
    );
    
    List<String> actualList = new ArrayList<>();
    for (WebElement value : columnValues) {
        actualList.add(value.getText());
    }
    
    // Verify sorted
    List<String> sortedList = new ArrayList<>(actualList);
    Collections.sort(sortedList);
    
    Assert.assertEquals(actualList, sortedList, "Table is not sorted");
}
```

---

### Q6: How to handle file downloads?
**Answer**:
```java
public void testFileDownload() {
    // Set Chrome preferences for download
    String downloadPath = System.getProperty("user.dir") + "/downloads";
    
    ChromeOptions options = new ChromeOptions();
    Map<String, Object> prefs = new HashMap<>();
    prefs.put("download.default_directory", downloadPath);
    prefs.put("download.prompt_for_download", false);
    prefs.put("safebrowsing.enabled", true);
    options.setExperimentalOption("prefs", prefs);
    
    WebDriver driver = new ChromeDriver(options);
    
    // Click download button
    driver.findElement(By.id("downloadBtn")).click();
    
    // Wait for file to download
    String fileName = "sample.pdf";
    File downloadedFile = new File(downloadPath + "/" + fileName);
    
    int timeout = 30;
    while (timeout > 0 && !downloadedFile.exists()) {
        Thread.sleep(1000);
        timeout--;
    }
    
    // Verify file exists
    Assert.assertTrue(downloadedFile.exists(), "File not downloaded");
    Assert.assertTrue(downloadedFile.length() > 0, "File is empty");
}

// Alternative: Check Chrome downloads
public boolean isFileDownloaded(String fileName) {
    driver.get("chrome://downloads/");
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    String script = "return document.querySelector('downloads-manager')"
        + ".shadowRoot.querySelector('#downloadsList downloads-item')"
        + ".shadowRoot.querySelector('#file-link').text";
    
    String downloadedFileName = (String) js.executeScript(script);
    return downloadedFileName.contains(fileName);
}
```

---

### Q7: How to handle auto-complete/suggestions?
**Answer**:
```java
public void selectFromAutoComplete(String searchText, String optionText) {
    // Enter text in search box
    WebElement searchBox = driver.findElement(By.id("searchBox"));
    searchBox.sendKeys(searchText);
    
    // Wait for suggestions to appear
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.visibilityOfElementLocated(
        By.className("suggestions")
    ));
    
    // Get all suggestions
    List<WebElement> suggestions = driver.findElements(
        By.xpath("//div[@class='suggestions']//li")
    );
    
    // Select matching option
    for (WebElement suggestion : suggestions) {
        if (suggestion.getText().equals(optionText)) {
            suggestion.click();
            break;
        }
    }
}

// Google search auto-complete
public void googleAutoComplete(String searchText, String selectOption) {
    driver.get("https://www.google.com");
    
    driver.findElement(By.name("q")).sendKeys(searchText);
    
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.visibilityOfElementLocated(
        By.xpath("//ul[@role='listbox']//li")
    ));
    
    List<WebElement> suggestions = driver.findElements(
        By.xpath("//ul[@role='listbox']//li//div[@class='wM6W7d']")
    );
    
    for (WebElement suggestion : suggestions) {
        if (suggestion.getText().contains(selectOption)) {
            suggestion.click();
            break;
        }
    }
}
```

---

### Q8: How to handle infinite scrolling?
**Answer**:
```java
public void scrollInfinitelyUntilElementFound(String elementText) {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    boolean found = false;
    long lastHeight = (Long) js.executeScript("return document.body.scrollHeight");
    
    while (!found) {
        // Scroll to bottom
        js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
        
        // Wait for new content to load
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        
        // Check if element exists
        List<WebElement> elements = driver.findElements(
            By.xpath("//*[contains(text(), '" + elementText + "')]")
        );
        
        if (!elements.isEmpty()) {
            found = true;
            elements.get(0).click();
            break;
        }
        
        // Check if reached bottom
        long newHeight = (Long) js.executeScript("return document.body.scrollHeight");
        if (newHeight == lastHeight) {
            break;  // No more content
        }
        lastHeight = newHeight;
    }
}

// Load all items by scrolling
public void loadAllItemsByScrolling() {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    long lastHeight = 0;
    long newHeight = (Long) js.executeScript("return document.body.scrollHeight");
    
    while (lastHeight != newHeight) {
        lastHeight = newHeight;
        js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
        
        // Wait for content to load
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        
        newHeight = (Long) js.executeScript("return document.body.scrollHeight");
    }
    
    System.out.println("All content loaded");
}
```

---

### Q9: How to handle broken links on a page?
**Answer**:
```java
public void findBrokenLinks() {
    // Get all links
    List<WebElement> links = driver.findElements(By.tagName("a"));
    System.out.println("Total links: " + links.size());
    
    int brokenLinks = 0;
    
    for (WebElement link : links) {
        String url = link.getAttribute("href");
        
        if (url == null || url.isEmpty()) {
            System.out.println("URL is empty");
            continue;
        }
        
        try {
            HttpURLConnection connection = (HttpURLConnection) 
                new URL(url).openConnection();
            connection.setRequestMethod("HEAD");
            connection.connect();
            
            int responseCode = connection.getResponseCode();
            
            if (responseCode >= 400) {
                System.out.println("Broken Link: " + url + 
                    " - Response Code: " + responseCode);
                brokenLinks++;
            } else {
                System.out.println("Valid Link: " + url + 
                    " - Response Code: " + responseCode);
            }
            
        } catch (Exception e) {
            System.out.println("Exception for URL: " + url + 
                " - " + e.getMessage());
            brokenLinks++;
        }
    }
    
    System.out.println("Total broken links: " + brokenLinks);
}
```

---

### Q10: How to verify images are loaded correctly?
**Answer**:
```java
public void verifyImagesLoaded() {
    List<WebElement> images = driver.findElements(By.tagName("img"));
    System.out.println("Total images: " + images.size());
    
    JavascriptExecutor js = (JavascriptExecutor) driver;
    int brokenImages = 0;
    
    for (WebElement image : images) {
        // Check if image is displayed
        if (!image.isDisplayed()) {
            System.out.println("Image not displayed: " + 
                image.getAttribute("src"));
            brokenImages++;
            continue;
        }
        
        // Check if naturalWidth > 0 (image loaded)
        Boolean imageLoaded = (Boolean) js.executeScript(
            "return arguments[0].complete && " +
            "typeof arguments[0].naturalWidth != 'undefined' && " +
            "arguments[0].naturalWidth > 0", image);
        
        if (!imageLoaded) {
            System.out.println("Broken Image: " + 
                image.getAttribute("src"));
            brokenImages++;
        }
    }
    
    System.out.println("Total broken images: " + brokenImages);
    Assert.assertEquals(brokenImages, 0, "Found broken images");
}
```

---

### Q11: How to handle browser authentication pop-up?
**Answer**:
```java
// Method 1: Pass credentials in URL
public void handleAuthPopup() {
    String username = "admin";
    String password = "admin123";
    String url = "https://the-internet.herokuapp.com/basic_auth";
    
    String authUrl = "https://" + username + ":" + password + "@" +
        url.replace("https://", "");
    
    driver.get(authUrl);
    
    // Verify login
    String pageText = driver.findElement(By.tagName("p")).getText();
    Assert.assertTrue(pageText.contains("Congratulations"));
}

// Method 2: Using Alert (if applicable)
public void handleAuthAlert() {
    driver.get("https://example.com");
    
    Alert alert = driver.switchTo().alert();
    alert.authenticateUsing(new UserAndPassword("username", "password"));
}

// Method 3: AutoIT (Windows only)
// Create AutoIT script to handle Windows authentication dialog
```

---

### Q12: How to test responsive design (different screen sizes)?
**Answer**:
```java
@Test
public void testResponsiveDesign() {
    // Desktop view
    driver.manage().window().setSize(new Dimension(1920, 1080));
    Assert.assertTrue(isElementDisplayed(By.id("desktop-menu")));
    
    // Tablet view
    driver.manage().window().setSize(new Dimension(768, 1024));
    Assert.assertTrue(isElementDisplayed(By.id("tablet-menu")));
    
    // Mobile view
    driver.manage().window().setSize(new Dimension(375, 667));
    Assert.assertTrue(isElementDisplayed(By.id("mobile-menu")));
}

// Test with multiple resolutions
@Test
public void testMultipleResolutions() {
    Map<String, Dimension> resolutions = new HashMap<>();
    resolutions.put("Desktop", new Dimension(1920, 1080));
    resolutions.put("Laptop", new Dimension(1366, 768));
    resolutions.put("Tablet", new Dimension(768, 1024));
    resolutions.put("Mobile", new Dimension(375, 667));
    
    for (Map.Entry<String, Dimension> entry : resolutions.entrySet()) {
        driver.manage().window().setSize(entry.getValue());
        System.out.println("Testing on: " + entry.getKey());
        
        // Perform your tests
        takeScreenshot(driver, "screenshot_" + entry.getKey());
    }
}

// Use Chrome DevTools for device emulation
public void emulateDevice() {
    Map<String, Object> deviceMetrics = new HashMap<>();
    deviceMetrics.put("width", 375);
    deviceMetrics.put("height", 667);
    deviceMetrics.put("mobile", true);
    deviceMetrics.put("deviceScaleFactor", 2);
    
    Map<String, Object> mobileEmulation = new HashMap<>();
    mobileEmulation.put("deviceMetrics", deviceMetrics);
    mobileEmulation.put("userAgent", "Mozilla/5.0...");
    
    ChromeOptions options = new ChromeOptions();
    options.setExperimentalOption("mobileEmulation", mobileEmulation);
    
    WebDriver driver = new ChromeDriver(options);
}
```

---

### Q13: How to handle cookie management?
**Answer**:
```java
public void handleCookies() {
    driver.get("https://example.com");
    
    // Add cookie
    Cookie cookie = new Cookie("username", "testuser");
    driver.manage().addCookie(cookie);
    
    // Get all cookies
    Set<Cookie> cookies = driver.manage().getCookies();
    System.out.println("Total cookies: " + cookies.size());
    
    for (Cookie c : cookies) {
        System.out.println(c.getName() + " = " + c.getValue());
    }
    
    // Get specific cookie
    Cookie userCookie = driver.manage().getCookieNamed("username");
    System.out.println("Username cookie: " + userCookie.getValue());
    
    // Delete specific cookie
    driver.manage().deleteCookieNamed("username");
    
    // Delete all cookies
    driver.manage().deleteAllCookies();
    
    // Verify cookie deleted
    Cookie deletedCookie = driver.manage().getCookieNamed("username");
    Assert.assertNull(deletedCookie, "Cookie should be deleted");
}

// Accept cookie consent banner
public void acceptCookieBanner() {
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    
    try {
        WebElement acceptBtn = wait.until(
            ExpectedConditions.elementToBeClickable(
                By.xpath("//button[contains(text(), 'Accept')]")
            )
        );
        acceptBtn.click();
    } catch (TimeoutException e) {
        System.out.println("Cookie banner not found");
    }
}
```

---

### Q14: How to parallelize test execution across browsers?
**Answer**:

**TestNG XML:**
```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Cross Browser Suite" parallel="tests" thread-count="3">
    <test name="Chrome Test">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>
    
    <test name="Firefox Test">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>
    
    <test name="Edge Test">
        <parameter name="browser" value="edge"/>
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>
</suite>
```

**Base Test Class:**
```java
public class BaseTest {
    protected WebDriver driver;
    
    @BeforeMethod
    @Parameters("browser")
    public void setup(String browser) {
        switch (browser.toLowerCase()) {
            case "chrome":
                WebDriverManager.chromedriver().setup();
                driver = new ChromeDriver();
                break;
            case "firefox":
                WebDriverManager.firefoxdriver().setup();
                driver = new FirefoxDriver();
                break;
            case "edge":
                WebDriverManager.edgedriver().setup();
                driver = new EdgeDriver();
                break;
            default:
                throw new IllegalArgumentException("Invalid browser: " + browser);
        }
        
        driver.manage().window().maximize();
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    }
    
    @AfterMethod
    public void teardown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

---

## 🎯 Key Takeaways
- Understand real-world testing scenarios
- Handle dynamic content and AJAX
- Master table, form, and file handling
- Know cross-browser and parallel testing
- Practice with complete examples

**Previous**: [Interview Questions - Advanced](03-Advanced-QA.md)
