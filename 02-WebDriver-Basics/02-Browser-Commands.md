# Browser Commands in Selenium

## WebDriver Browser Commands

Browser commands are methods that control the browser window and retrieve browser-level information.

---

## Navigation Commands

### 1. get()
Navigates to a specified URL and waits for page to load.

**Java:**
```java
driver.get("https://www.google.com");
```

**Python:**
```python
driver.get("https://www.google.com")
```

**Characteristics:**
- Waits for page load complete
- Most commonly used
- Blocks until page loaded

---

### 2. navigate() Methods

#### navigate().to()
```java
driver.navigate().to("https://www.google.com");
```
- Same as get() but part of Navigation interface
- Allows access to back(), forward(), refresh()

#### navigate().back()
```java
driver.navigate().back();
```
- Goes to previous page in browser history
- Like clicking browser back button

#### navigate().forward()
```java
driver.navigate().forward();
```
- Goes to next page in browser history
- Like clicking browser forward button

#### navigate().refresh()
```java
driver.navigate().refresh();
```
- Reloads current page
- Like pressing F5

**Complete Example:**
```java
// Navigate to Google
driver.get("https://www.google.com");

// Navigate to Amazon
driver.navigate().to("https://www.amazon.com");

// Go back to Google
driver.navigate().back();

// Go forward to Amazon
driver.navigate().forward();

// Refresh current page
driver.navigate().refresh();
```

---

## Page Information Commands

### 1. getTitle()
Returns the title of current page.

```java
String title = driver.getTitle();
System.out.println("Page Title: " + title);

// Verify title
Assert.assertEquals(title, "Google");
```

**Use Case:**
- Page verification
- Test assertions
- Page identification

---

### 2. getCurrentUrl()
Returns current page URL.

```java
String currentUrl = driver.getCurrentUrl();
System.out.println("Current URL: " + currentUrl);

// Verify navigation
Assert.assertTrue(currentUrl.contains("google"));
```

**Use Case:**
- Verify navigation successful
- Check URL parameters
- Validate redirects

---

### 3. getPageSource()
Returns HTML source code of current page.

```java
String pageSource = driver.getPageSource();
System.out.println("Page Source Length: " + pageSource.length());

// Check if text exists
if (pageSource.contains("Login")) {
    System.out.println("Login text found");
}
```

**Use Case:**
- Verify text in source
- Debug page content
- Validate dynamic content loaded

---

## Window Management Commands

### 1. Window Size Commands

#### maximize()
```java
driver.manage().window().maximize();
```
- Maximizes browser window
- Most commonly used
- Should be in setup method

#### fullscreen()
```java
driver.manage().window().fullscreen();
```
- Opens browser in fullscreen mode
- F11 equivalent

#### minimize()
```java
driver.manage().window().minimize();  // Selenium 4
```
- Minimizes browser window
- New in Selenium 4

#### setSize()
```java
import org.openqa.selenium.Dimension;

Dimension dimension = new Dimension(1920, 1080);
driver.manage().window().setSize(dimension);
```
- Sets specific window size
- Useful for responsive testing

#### getSize()
```java
Dimension size = driver.manage().window().getSize();
System.out.println("Width: " + size.width);
System.out.println("Height: " + size.height);
```
- Gets current window size

---

### 2. Window Position Commands

#### setPosition()
```java
import org.openqa.selenium.Point;

Point position = new Point(100, 150);
driver.manage().window().setPosition(position);
```
- Sets window position on screen

#### getPosition()
```java
Point position = driver.manage().window().getPosition();
System.out.println("X: " + position.x);
System.out.println("Y: " + position.y);
```
- Gets current window position

---

## Window Handle Commands

### 1. getWindowHandle()
Returns handle (ID) of current window.

```java
String windowHandle = driver.getWindowHandle();
System.out.println("Current Window Handle: " + windowHandle);
```

**Use Case:**
- Store main window reference
- Switch between windows

---

### 2. getWindowHandles()
Returns handles of all open windows/tabs.

```java
Set<String> windowHandles = driver.getWindowHandles();
System.out.println("Total Windows: " + windowHandles.size());

for (String handle : windowHandles) {
    System.out.println("Window Handle: " + handle);
}
```

**Use Case:**
- Handle multiple windows
- Switch to popup windows

---

### 3. switchTo().window()
Switches focus to specified window.

```java
// Store main window
String mainWindow = driver.getWindowHandle();

// Click link that opens new window
driver.findElement(By.linkText("Open New Window")).click();

// Get all windows
Set<String> allWindows = driver.getWindowHandles();

// Switch to new window
for (String window : allWindows) {
    if (!window.equals(mainWindow)) {
        driver.switchTo().window(window);
        System.out.println("Switched to: " + driver.getTitle());
    }
}

// Switch back to main window
driver.switchTo().window(mainWindow);
```

---

## Browser Control Commands

### 1. close()
Closes current browser window.

```java
driver.close();
```

**Behavior:**
- Closes only current window
- If last window, ends session
- Focus lost if multiple windows

**When to use:**
- Close popup windows
- Close specific tabs

---

### 2. quit()
Closes all browser windows and ends session.

```java
driver.quit();
```

**Behavior:**
- Closes all windows
- Ends WebDriver session
- Releases resources
- Should be in teardown method

**When to use:**
- End of test execution
- In finally or @AfterMethod

---

### close() vs quit() Example

```java
@Test
public void testMultipleWindows() {
    // Open main window
    driver.get("https://example.com");
    String mainWindow = driver.getWindowHandle();
    
    // Open new window
    driver.findElement(By.id("openWindow")).click();
    
    // Switch to new window
    Set<String> windows = driver.getWindowHandles();
    for (String window : windows) {
        if (!window.equals(mainWindow)) {
            driver.switchTo().window(window);
        }
    }
    
    // Close only new window
    driver.close();
    
    // Switch back to main window
    driver.switchTo().window(mainWindow);
    
    // Continue testing...
}

@AfterMethod
public void teardown() {
    // Close all windows
    if (driver != null) {
        driver.quit();
    }
}
```

---

## Timeout Commands

### 1. Implicit Wait
```java
import java.time.Duration;

driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```
- Global wait for all elements
- Applied once per driver instance

---

### 2. Page Load Timeout
```java
driver.manage().timeouts().pageLoadTimeout(Duration.ofSeconds(30));
```
- Maximum time to wait for page load
- Throws TimeoutException if exceeded

---

### 3. Script Timeout
```java
driver.manage().timeouts().scriptTimeout(Duration.ofSeconds(20));
```
- Timeout for asynchronous JavaScript execution
- Used with executeAsyncScript()

---

## Complete Example

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.Dimension;
import org.openqa.selenium.Point;
import io.github.bonigarcia.wdm.WebDriverManager;
import java.time.Duration;

public class BrowserCommandsDemo {
    public static void main(String[] args) {
        WebDriverManager.chromedriver().setup();
        WebDriver driver = new ChromeDriver();
        
        try {
            // Set timeouts
            driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
            driver.manage().timeouts().pageLoadTimeout(Duration.ofSeconds(30));
            
            // Window management
            driver.manage().window().maximize();
            
            // Navigation
            driver.get("https://www.google.com");
            System.out.println("Title: " + driver.getTitle());
            System.out.println("URL: " + driver.getCurrentUrl());
            
            // Navigate to different site
            driver.navigate().to("https://www.amazon.com");
            System.out.println("Navigated to: " + driver.getTitle());
            
            // Go back
            driver.navigate().back();
            System.out.println("Back to: " + driver.getTitle());
            
            // Go forward
            driver.navigate().forward();
            System.out.println("Forward to: " + driver.getTitle());
            
            // Refresh
            driver.navigate().refresh();
            System.out.println("Page refreshed");
            
            // Window size
            Dimension size = driver.manage().window().getSize();
            System.out.println("Window Size: " + size.width + "x" + size.height);
            
            // Set custom size
            driver.manage().window().setSize(new Dimension(1366, 768));
            
            // Window position
            Point position = driver.manage().window().getPosition();
            System.out.println("Window Position: " + position.x + ", " + position.y);
            
            // Get window handle
            String windowHandle = driver.getWindowHandle();
            System.out.println("Window Handle: " + windowHandle);
            
            // Get page source length
            int sourceLength = driver.getPageSource().length();
            System.out.println("Page Source Length: " + sourceLength);
            
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            // Always quit in finally block
            driver.quit();
        }
    }
}
```

---

## Best Practices

### ✅ DO:
1. Always call `driver.quit()` in finally block or @AfterMethod
2. Maximize window at start: `driver.manage().window().maximize()`
3. Set implicit wait once: `driver.manage().timeouts().implicitlyWait()`
4. Use meaningful variable names for window handles
5. Verify navigation with assertions

### ❌ DON'T:
1. Forget to quit driver (causes memory leaks)
2. Use close() when you mean quit()
3. Set extremely high page load timeout
4. Navigate without verifying page loaded
5. Mix get() and navigate().to() unnecessarily

---

## 📝 Interview Questions

### Q1: What is the difference between get() and navigate().to()?
**Answer**: Both navigate to URL, but:
- `get()`: Simple navigation method
- `navigate().to()`: Part of Navigation interface with back(), forward(), refresh()
- Functionally equivalent for basic navigation

### Q2: Difference between close() and quit()?
**Answer**:
| close() | quit() |
|---------|--------|
| Closes current window | Closes all windows |
| Session may continue | Ends session |
| For specific window | For cleanup |

### Q3: How to maximize browser window?
**Answer**:
```java
driver.manage().window().maximize();
```
Should be called in setup method before tests run.

### Q4: How to get current page title and URL?
**Answer**:
```java
String title = driver.getTitle();
String url = driver.getCurrentUrl();
```

### Q5: What are different timeout types?
**Answer**:
1. **Implicit Wait**: Wait for elements
2. **Page Load Timeout**: Wait for page to load
3. **Script Timeout**: Wait for async scripts

### Q6: How to handle multiple windows?
**Answer**:
```java
String mainWindow = driver.getWindowHandle();
Set<String> allWindows = driver.getWindowHandles();
for (String window : allWindows) {
    driver.switchTo().window(window);
}
```

### Q7: How to refresh a page?
**Answer**: Three ways:
```java
driver.navigate().refresh();
driver.get(driver.getCurrentUrl());
driver.findElement(By.tagName("body")).sendKeys(Keys.F5);
```

### Q8: How to set specific window size?
**Answer**:
```java
driver.manage().window().setSize(new Dimension(1920, 1080));
```

### Q9: What is the purpose of getPageSource()?
**Answer**: Returns HTML source of current page. Used for:
- Debugging
- Verifying text in source
- Checking dynamic content loaded

### Q10: When should you use quit() vs close()?
**Answer**:
- **Use quit()**: End of test, in @AfterMethod, cleanup
- **Use close()**: Closing specific popup/window, continue testing

---

## 🎯 Practice Exercise
1. Write a test that navigates through 3 websites using back/forward
2. Create a method to handle multiple windows
3. Test different window sizes for responsive design
4. Implement proper teardown with quit()
5. Create assertions for title and URL verification

**Next**: [Navigation Commands](03-Navigation-Commands.md)
