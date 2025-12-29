# Selenium Interview Questions - Advanced

## Synchronization & Waits

### Q1: What are the types of waits in Selenium?
**Answer**: Three types:

**1. Implicit Wait**
```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```
- Global wait for all elements
- Waits for element presence in DOM
- Set once, applies to all findElement() calls

**2. Explicit Wait**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("element")));
```
- Waits for specific condition
- Applied to specific elements
- More flexible than implicit wait

**3. Fluent Wait**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class);
```
- Customizable polling frequency
- Can ignore specific exceptions
- Most flexible

---

### Q2: Difference between Implicit and Explicit Wait?
**Answer**:

| Implicit Wait | Explicit Wait |
|---------------|---------------|
| Global (all elements) | Specific elements |
| Once per driver | Multiple times |
| Only waits for presence | Waits for various conditions |
| Less flexible | More flexible |
| 500ms polling (default) | Customizable polling |

---

### Q3: Can you use Implicit and Explicit Wait together?
**Answer**: **Not recommended**. Reasons:
- Can cause unpredictable wait times
- Explicit wait may override implicit wait
- Total wait = Implicit + Explicit (in worst case)
- May lead to longer execution time

**Best Practice**: Choose one and use consistently.

---

### Q4: What are ExpectedConditions?
**Answer**: Predefined conditions to wait for:

```java
// Element conditions
ExpectedConditions.visibilityOfElementLocated()
ExpectedConditions.presenceOfElementLocated()
ExpectedConditions.elementToBeClickable()
ExpectedConditions.invisibilityOfElementLocated()

// Text conditions
ExpectedConditions.textToBePresentInElement()
ExpectedConditions.textToBePresentInElementValue()

// Alert conditions
ExpectedConditions.alertIsPresent()

// Frame conditions
ExpectedConditions.frameToBeAvailableAndSwitchToIt()

// URL/Title conditions
ExpectedConditions.urlContains()
ExpectedConditions.titleIs()
ExpectedConditions.titleContains()

// Other conditions
ExpectedConditions.stalenessOf()
ExpectedConditions.numberOfWindowsToBe()
ExpectedConditions.attributeContains()
```

---

### Q5: Difference between presenceOfElementLocated() and visibilityOfElementLocated()?
**Answer**:

| presenceOfElementLocated | visibilityOfElementLocated |
|-------------------------|---------------------------|
| Element in DOM | Element visible on page |
| May not be visible | Must be visible |
| height/width can be 0 | height & width > 0 |
| May be hidden | Must be displayed |

---

### Q6: How to create custom wait condition?
**Answer**:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

// Custom condition - wait for text to change
wait.until((ExpectedCondition<Boolean>) driver -> {
    WebElement element = driver.findElement(By.id("status"));
    return element.getText().equals("Completed");
});

// Wait for element attribute
wait.until((ExpectedCondition<Boolean>) driver -> {
    WebElement element = driver.findElement(By.id("button"));
    return element.getAttribute("disabled") == null;
});

// Wait for AJAX to complete (jQuery)
wait.until((ExpectedCondition<Boolean>) driver -> {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    return js.executeScript("return jQuery.active == 0").toString().equals("true");
});
```

---

## Advanced Element Handling

### Q7: How to handle dynamic elements?
**Answer**:

**1. Use contains()**
```java
// XPath
driver.findElement(By.xpath("//input[contains(@id, 'username')]"));

// CSS
driver.findElement(By.cssSelector("input[id*='username']"));
```

**2. Use starts-with()**
```java
driver.findElement(By.xpath("//input[starts-with(@id, 'user_')]"));
```

**3. Use Explicit Wait**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.presenceOfElementLocated(By.id("dynamicId")));
```

**4. Relative Locators (Selenium 4)**
```java
driver.findElement(with(By.tagName("input")).above(referenceElement));
```

---

### Q8: How to handle StaleElementReferenceException?
**Answer**: Occurs when element is no longer attached to DOM.

**Solutions:**

**1. Re-find the element**
```java
try {
    element.click();
} catch (StaleElementReferenceException e) {
    element = driver.findElement(By.id("elementId"));
    element.click();
}
```

**2. Use Explicit Wait**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.refreshed(
    ExpectedConditions.elementToBeClickable(By.id("element"))
));
```

**3. Use Fluent Wait with ignore**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(10))
    .pollingEvery(Duration.ofMillis(500))
    .ignoring(StaleElementReferenceException.class);
```

---

### Q9: How to handle NoSuchElementException?
**Answer**:

**1. Use Waits**
```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```

**2. Verify locator is correct**
```java
// Test in browser console
$x("//your/xpath")
```

**3. Check if element is in iframe**
```java
driver.switchTo().frame("frameName");
```

**4. Use try-catch**
```java
try {
    WebElement element = driver.findElement(By.id("element"));
} catch (NoSuchElementException e) {
    System.out.println("Element not found");
}
```

---

### Q10: How to scroll to an element?
**Answer**:

**1. Using JavaScript Executor**
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
WebElement element = driver.findElement(By.id("footer"));

// Scroll into view
js.executeScript("arguments[0].scrollIntoView(true);", element);

// Scroll by pixels
js.executeScript("window.scrollBy(0, 500)");

// Scroll to bottom
js.executeScript("window.scrollTo(0, document.body.scrollHeight)");
```

**2. Using Actions Class**
```java
Actions actions = new Actions(driver);
actions.moveToElement(element).perform();
```

---

## Alerts, Windows, Frames

### Q11: How to handle alerts in Selenium?
**Answer**:
```java
// Switch to alert
Alert alert = driver.switchTo().alert();

// Get alert text
String alertText = alert.getText();

// Accept alert (OK button)
alert.accept();

// Dismiss alert (Cancel button)
alert.dismiss();

// Enter text in prompt
alert.sendKeys("Text");

// With wait
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(5));
wait.until(ExpectedConditions.alertIsPresent());
Alert alert = driver.switchTo().alert();
```

---

### Q12: Types of alerts in Selenium?
**Answer**:

**1. Simple Alert**
```javascript
alert("This is an alert!");
```
```java
alert.accept();
```

**2. Confirmation Alert**
```javascript
confirm("Are you sure?");
```
```java
alert.accept();   // OK
alert.dismiss();  // Cancel
```

**3. Prompt Alert**
```javascript
prompt("Enter your name:");
```
```java
alert.sendKeys("John");
alert.accept();
```

---

### Q13: How to handle multiple windows/tabs?
**Answer**:
```java
// Get current window handle
String mainWindow = driver.getWindowHandle();

// Click on link that opens new window
driver.findElement(By.linkText("Open New Window")).click();

// Get all window handles
Set<String> allWindows = driver.getWindowHandles();

// Switch to new window
for (String window : allWindows) {
    if (!window.equals(mainWindow)) {
        driver.switchTo().window(window);
        break;
    }
}

// Perform actions in new window
String newWindowTitle = driver.getTitle();

// Close new window
driver.close();

// Switch back to main window
driver.switchTo().window(mainWindow);
```

**Selenium 4 - Simplified**
```java
// Open new tab
driver.switchTo().newWindow(WindowType.TAB);

// Open new window
driver.switchTo().newWindow(WindowType.WINDOW);
```

---

### Q14: How to handle iframes?
**Answer**:
```java
// Switch by index
driver.switchTo().frame(0);

// Switch by name or ID
driver.switchTo().frame("frameName");

// Switch by WebElement
WebElement frameElement = driver.findElement(By.id("frameId"));
driver.switchTo().frame(frameElement);

// Switch to parent frame
driver.switchTo().parentFrame();

// Switch to default content
driver.switchTo().defaultContent();

// Check number of frames
List<WebElement> frames = driver.findElements(By.tagName("iframe"));
System.out.println("Total frames: " + frames.size());
```

---

## Actions Class

### Q15: What is Actions class in Selenium?
**Answer**: Actions class handles complex user interactions like mouse and keyboard events.

**Common Operations:**
```java
Actions actions = new Actions(driver);

// Mouse hover
actions.moveToElement(element).perform();

// Right-click
actions.contextClick(element).perform();

// Double-click
actions.doubleClick(element).perform();

// Drag and drop
actions.dragAndDrop(sourceElement, targetElement).perform();

// Click and hold
actions.clickAndHold(element).perform();

// Release
actions.release().perform();

// Key press
actions.keyDown(Keys.CONTROL).click(element).keyUp(Keys.CONTROL).perform();

// Composite actions
actions.moveToElement(menu)
       .click()
       .moveToElement(submenu)
       .click()
       .perform();
```

---

### Q16: How to perform drag and drop?
**Answer**:
```java
Actions actions = new Actions(driver);
WebElement source = driver.findElement(By.id("draggable"));
WebElement target = driver.findElement(By.id("droppable"));

// Method 1: dragAndDrop
actions.dragAndDrop(source, target).perform();

// Method 2: clickAndHold, moveToElement, release
actions.clickAndHold(source)
       .moveToElement(target)
       .release()
       .perform();

// Method 3: dragAndDropBy (offset)
actions.dragAndDropBy(source, 100, 200).perform();
```

---

### Q17: How to handle keyboard events?
**Answer**:
```java
Actions actions = new Actions(driver);

// Single key press
actions.sendKeys(Keys.ENTER).perform();

// Key combination
actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform();

// Copy-Paste
actions.keyDown(Keys.CONTROL).sendKeys("c").keyUp(Keys.CONTROL).perform();
actions.keyDown(Keys.CONTROL).sendKeys("v").keyUp(Keys.CONTROL).perform();

// Tab key
actions.sendKeys(Keys.TAB).perform();

// Arrow keys
actions.sendKeys(Keys.ARROW_DOWN).perform();

// Function keys
actions.sendKeys(Keys.F5).perform();  // Refresh
```

---

## JavaScript Executor

### Q18: What is JavaScriptExecutor?
**Answer**: Interface to execute JavaScript code through Selenium WebDriver.

**Use Cases:**
- Click hidden elements
- Scroll page
- Change element attributes
- Get element properties
- Handle AJAX calls

---

### Q19: How to use JavaScriptExecutor?
**Answer**:
```java
JavascriptExecutor js = (JavascriptExecutor) driver;

// Click element
WebElement element = driver.findElement(By.id("button"));
js.executeScript("arguments[0].click();", element);

// Enter text
js.executeScript("arguments[0].value='Hello';", element);

// Scroll
js.executeScript("window.scrollBy(0, 500)");
js.executeScript("arguments[0].scrollIntoView(true);", element);

// Get page title
String title = js.executeScript("return document.title;").toString();

// Highlight element
js.executeScript("arguments[0].style.border='3px solid red'", element);

// Get element text (hidden)
String text = js.executeScript("return arguments[0].innerText;", element).toString();

// Change attribute
js.executeScript("arguments[0].setAttribute('value', 'newValue')", element);

// Refresh page
js.executeScript("location.reload()");

// Navigate
js.executeScript("window.location='https://www.google.com'");

// Check if page loaded
Boolean pageLoaded = (Boolean) js.executeScript(
    "return document.readyState").equals("complete");

// Wait for AJAX (jQuery)
Boolean ajaxComplete = (Boolean) js.executeScript(
    "return jQuery.active == 0");
```

---

### Q20: When to use JavaScriptExecutor?
**Answer**:

**Use JS Executor when:**
- Element not clickable (overlapped)
- Element not visible
- Need to scroll
- Direct DOM manipulation needed
- Bypass Selenium limitations

**Example - Click hidden element:**
```java
// Regular click fails
element.click();  // ElementNotInteractableException

// JS Executor works
js.executeScript("arguments[0].click();", element);
```

---

## Screenshots & Reporting

### Q21: How to take screenshots in Selenium?
**Answer**:
```java
import org.apache.commons.io.FileUtils;
import org.openqa.selenium.OutputType;
import org.openqa.selenium.TakesScreenshot;

// Take screenshot
TakesScreenshot ts = (TakesScreenshot) driver;
File source = ts.getScreenshotAs(OutputType.FILE);
File destination = new File("./screenshots/test.png");
FileUtils.copyFile(source, destination);

// Reusable method
public static void takeScreenshot(WebDriver driver, String fileName) {
    try {
        TakesScreenshot ts = (TakesScreenshot) driver;
        File source = ts.getScreenshotAs(OutputType.FILE);
        FileUtils.copyFile(source, new File("./screenshots/" + fileName + ".png"));
    } catch (Exception e) {
        System.out.println("Exception: " + e.getMessage());
    }
}
```

---

### Q22: How to take screenshot of specific element?
**Answer**:
```java
// Selenium 4
WebElement element = driver.findElement(By.id("logo"));
File source = element.getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(source, new File("element.png"));

// Selenium 3 - Crop from full screenshot
BufferedImage fullImg = ImageIO.read(sourceFile);
Point location = element.getLocation();
int width = element.getSize().getWidth();
int height = element.getSize().getHeight();
BufferedImage elementImg = fullImg.getSubimage(
    location.getX(), location.getY(), width, height);
ImageIO.write(elementImg, "png", new File("element.png"));
```

---

### Q23: How to capture screenshot on test failure?
**Answer**:

**TestNG**
```java
import org.testng.ITestResult;
import org.testng.annotations.AfterMethod;

@AfterMethod
public void takeScreenshotOnFailure(ITestResult result) {
    if (result.getStatus() == ITestResult.FAILURE) {
        String fileName = result.getName() + "_" + 
                          System.currentTimeMillis();
        takeScreenshot(driver, fileName);
    }
}
```

**JUnit 5**
```java
@AfterEach
public void afterEach(TestInfo testInfo) {
    if (testFailed) {
        takeScreenshot(driver, testInfo.getDisplayName());
    }
}
```

---

## Browser-Specific Questions

### Q24: How to handle SSL certificate errors?
**Answer**:
```java
// Chrome
ChromeOptions options = new ChromeOptions();
options.setAcceptInsecureCerts(true);
WebDriver driver = new ChromeDriver(options);

// Firefox
FirefoxOptions options = new FirefoxOptions();
options.setAcceptInsecureCerts(true);
WebDriver driver = new FirefoxDriver(options);
```

---

### Q25: How to disable browser notifications?
**Answer**:
```java
// Chrome
ChromeOptions options = new ChromeOptions();
options.addArguments("--disable-notifications");

// Firefox
FirefoxOptions options = new FirefoxOptions();
options.addPreference("dom.webnotifications.enabled", false);

WebDriver driver = new ChromeDriver(options);
```

---

### Q26: How to run tests in incognito/private mode?
**Answer**:
```java
// Chrome - Incognito
ChromeOptions options = new ChromeOptions();
options.addArguments("--incognito");

// Firefox - Private
FirefoxOptions options = new FirefoxOptions();
options.addArguments("--private");

// Edge - InPrivate
EdgeOptions options = new EdgeOptions();
options.addArguments("--inprivate");
```

---

### Q27: How to set browser window size?
**Answer**:
```java
// Maximize
driver.manage().window().maximize();

// Fullscreen
driver.manage().window().fullscreen();

// Specific size
driver.manage().window().setSize(new Dimension(1920, 1080));

// Get current size
Dimension size = driver.manage().window().getSize();
System.out.println("Width: " + size.width + ", Height: " + size.height);

// Chrome option
ChromeOptions options = new ChromeOptions();
options.addArguments("--window-size=1920,1080");
```

---

## 🎯 Key Takeaways
- Master synchronization strategies
- Understand advanced element handling
- Practice with Actions class and JavaScript Executor
- Know how to handle windows, frames, alerts
- Screenshot and error handling techniques

**Next**: [Interview Questions - Scenario Based](04-Scenario-Based-QA.md)
