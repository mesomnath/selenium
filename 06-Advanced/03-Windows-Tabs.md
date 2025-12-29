# Handling Windows and Tabs

## Window Handles

Each browser window or tab has a unique identifier called a **window handle**.

**Key Concepts:**
- Every window/tab has a unique alphanumeric ID
- Selenium operates on currently focused window
- To switch windows, use window handle

---

## Window Handle Methods

### 1. getWindowHandle()
Returns handle of current window.

**Java:**
```java
String mainWindowHandle = driver.getWindowHandle();
System.out.println("Current Window Handle: " + mainWindowHandle);
```

**Output:** `CDwindow-EA5B5D8F6F5F4F7B9B8C9D9E9F9G9H9I`

---

### 2. getWindowHandles()
Returns handles of all open windows/tabs.

**Java:**
```java
Set<String> allWindowHandles = driver.getWindowHandles();
System.out.println("Total Windows: " + allWindowHandles.size());

for (String handle : allWindowHandles) {
    System.out.println(handle);
}
```

---

### 3. switchTo().window()
Switches to specified window.

**Java:**
```java
driver.switchTo().window(windowHandle);
```

---

## Switching Between Windows

### Basic Window Switch

**Java:**
```java
// Get current window handle
String mainWindow = driver.getWindowHandle();

// Click link that opens new window
driver.findElement(By.linkText("Open New Window")).click();

// Get all window handles
Set<String> allWindows = driver.getWindowHandles();

// Switch to new window
for (String windowHandle : allWindows) {
    if (!windowHandle.equals(mainWindow)) {
        driver.switchTo().window(windowHandle);
        break;
    }
}

// Now you're in new window
System.out.println("New Window Title: " + driver.getTitle());

// Switch back to main window
driver.switchTo().window(mainWindow);
```

**Python:**
```python
# Get current window
main_window = driver.current_window_handle

# Open new window
driver.find_element(By.LINK_TEXT, "Open New Window").click()

# Get all windows
all_windows = driver.window_handles

# Switch to new window
for window in all_windows:
    if window != main_window:
        driver.switch_to.window(window)
        break

# Work in new window
print(f"New Window Title: {driver.title}")

# Switch back
driver.switch_to.window(main_window)
```

---

## Complete Window Handling Example

**Java:**
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.Test;
import java.util.Set;

public class WindowHandlingTest {
    
    @Test
    public void testMultipleWindows() {
        WebDriver driver = new ChromeDriver();
        driver.get("https://example.com");
        
        // Store main window handle
        String mainWindow = driver.getWindowHandle();
        System.out.println("Main Window: " + driver.getTitle());
        
        // Click link to open new window
        driver.findElement(By.linkText("Contact Us")).click();
        
        // Get all window handles
        Set<String> allWindows = driver.getWindowHandles();
        System.out.println("Total Windows: " + allWindows.size());
        
        // Switch to new window
        for (String windowHandle : allWindows) {
            if (!windowHandle.equals(mainWindow)) {
                driver.switchTo().window(windowHandle);
                System.out.println("Switched to: " + driver.getTitle());
                break;
            }
        }
        
        // Perform actions in new window
        driver.findElement(By.id("name")).sendKeys("Test User");
        driver.findElement(By.id("email")).sendKeys("test@example.com");
        
        // Close new window
        driver.close();
        
        // Switch back to main window
        driver.switchTo().window(mainWindow);
        System.out.println("Back to: " + driver.getTitle());
        
        // Verify we're on main window
        Assert.assertEquals(driver.getTitle(), "Example Domain");
        
        driver.quit();
    }
}
```

---

## Handling Multiple Windows

**Java:**
```java
@Test
public void testMultipleWindows() {
    driver.get("https://example.com");
    
    String mainWindow = driver.getWindowHandle();
    
    // Open multiple windows
    driver.findElement(By.linkText("Window 1")).click();
    driver.findElement(By.linkText("Window 2")).click();
    driver.findElement(By.linkText("Window 3")).click();
    
    // Get all windows
    Set<String> allWindows = driver.getWindowHandles();
    System.out.println("Total Windows: " + allWindows.size());
    
    // Switch to each window
    for (String windowHandle : allWindows) {
        driver.switchTo().window(windowHandle);
        System.out.println("Window Title: " + driver.getTitle());
        
        // Perform action based on title
        if (driver.getTitle().contains("Window 2")) {
            driver.findElement(By.id("button")).click();
        }
    }
    
    // Close all except main
    for (String windowHandle : allWindows) {
        if (!windowHandle.equals(mainWindow)) {
            driver.switchTo().window(windowHandle);
            driver.close();
        }
    }
    
    // Switch back to main
    driver.switchTo().window(mainWindow);
}
```

---

## Switching by Title or URL

**Java:**
```java
public void switchToWindowByTitle(String title) {
    Set<String> allWindows = driver.getWindowHandles();
    
    for (String windowHandle : allWindows) {
        driver.switchTo().window(windowHandle);
        if (driver.getTitle().equals(title)) {
            return;
        }
    }
    throw new RuntimeException("Window with title '" + title + "' not found");
}

public void switchToWindowByUrl(String url) {
    Set<String> allWindows = driver.getWindowHandles();
    
    for (String windowHandle : allWindows) {
        driver.switchTo().window(windowHandle);
        if (driver.getCurrentUrl().contains(url)) {
            return;
        }
    }
    throw new RuntimeException("Window with URL containing '" + url + "' not found");
}

// Usage
switchToWindowByTitle("Contact Us");
switchToWindowByUrl("example.com/contact");
```

---

## New Tab (Selenium 4)

**Java:**
```java
// Open new tab (Selenium 4)
driver.switchTo().newWindow(WindowType.TAB);

// Open new window
driver.switchTo().newWindow(WindowType.WINDOW);
```

**Complete Example:**
```java
@Test
public void testNewTab() {
    driver.get("https://www.google.com");
    String mainTab = driver.getWindowHandle();
    
    // Open new tab
    driver.switchTo().newWindow(WindowType.TAB);
    driver.get("https://www.facebook.com");
    
    System.out.println("New Tab: " + driver.getTitle());
    
    // Switch back to main tab
    driver.switchTo().window(mainTab);
    System.out.println("Main Tab: " + driver.getTitle());
}
```

**Python (Selenium 4):**
```python
from selenium.webdriver.common.window import WindowType

# Open new tab
driver.switch_to.new_window(WindowType.TAB)
driver.get("https://www.example.com")

# Open new window
driver.switch_to.new_window(WindowType.WINDOW)
driver.get("https://www.example.com")
```

---

## Child Window Pattern

**Java:**
```java
@Test
public void testChildWindow() {
    driver.get("https://example.com");
    
    // Parent window
    String parentWindow = driver.getWindowHandle();
    System.out.println("Parent: " + driver.getTitle());
    
    // Open child window
    driver.findElement(By.id("openWindow")).click();
    
    // Switch to child
    Set<String> allWindows = driver.getWindowHandles();
    for (String window : allWindows) {
        if (!window.equals(parentWindow)) {
            driver.switchTo().window(window);
            break;
        }
    }
    
    // Work in child window
    System.out.println("Child: " + driver.getTitle());
    String childData = driver.findElement(By.id("data")).getText();
    
    // Close child
    driver.close();
    
    // Switch back to parent
    driver.switchTo().window(parentWindow);
    
    // Use data from child window
    driver.findElement(By.id("result")).sendKeys(childData);
}
```

---

## Python Example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com")

# Save main window
main_window = driver.current_window_handle
print(f"Main Window: {driver.title}")

# Open new window
driver.find_element(By.LINK_TEXT, "Open Window").click()

# Get all windows
all_windows = driver.window_handles
print(f"Total Windows: {len(all_windows)}")

# Switch to new window
for window in all_windows:
    if window != main_window:
        driver.switch_to.window(window)
        print(f"New Window: {driver.title}")
        break

# Work in new window
driver.find_element(By.ID, "search").send_keys("test")

# Close new window
driver.close()

# Switch back to main
driver.switch_to.window(main_window)
print(f"Back to: {driver.title}")

driver.quit()
```

---

## Real-World Scenarios

### 1. Pop-up Window Authentication
```java
@Test
public void testPopupAuth() {
    driver.get("https://example.com");
    
    String mainWindow = driver.getWindowHandle();
    
    // Click login (opens popup)
    driver.findElement(By.id("loginPopup")).click();
    
    // Wait for popup
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.numberOfWindowsToBe(2));
    
    // Switch to popup
    Set<String> windows = driver.getWindowHandles();
    for (String window : windows) {
        if (!window.equals(mainWindow)) {
            driver.switchTo().window(window);
            break;
        }
    }
    
    // Login in popup
    driver.findElement(By.id("username")).sendKeys("testuser");
    driver.findElement(By.id("password")).sendKeys("testpass");
    driver.findElement(By.id("loginBtn")).click();
    
    // Close popup
    driver.close();
    
    // Back to main
    driver.switchTo().window(mainWindow);
    
    // Verify logged in
    wait.until(ExpectedConditions.presenceOfElementLocated(
        By.id("userProfile")));
}
```

---

### 2. Social Media Share
```java
@Test
public void testSocialShare() {
    driver.get("https://example.com/article");
    
    String mainWindow = driver.getWindowHandle();
    
    // Click Facebook share (opens new window)
    driver.findElement(By.className("fb-share")).click();
    
    // Switch to Facebook window
    switchToWindowByUrl("facebook.com");
    
    // Verify share page loaded
    Assert.assertTrue(driver.getTitle().contains("Facebook"));
    
    // Close share window
    driver.close();
    
    // Back to article
    driver.switchTo().window(mainWindow);
}
```

---

### 3. Payment Gateway Window
```java
@Test
public void testPaymentWindow() {
    driver.get("https://example-shop.com/checkout");
    
    String mainWindow = driver.getWindowHandle();
    
    // Click Pay Now (opens payment gateway in new window)
    driver.findElement(By.id("payNow")).click();
    
    // Switch to payment window
    Set<String> windows = driver.getWindowHandles();
    for (String window : windows) {
        driver.switchTo().window(window);
        if (driver.getTitle().contains("Payment Gateway")) {
            break;
        }
    }
    
    // Enter payment details
    driver.findElement(By.id("cardNumber")).sendKeys("4111111111111111");
    driver.findElement(By.id("cvv")).sendKeys("123");
    driver.findElement(By.id("submitPayment")).click();
    
    // Wait for success and close
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.presenceOfElementLocated(
        By.className("payment-success")));
    
    driver.close();
    
    // Back to shop
    driver.switchTo().window(mainWindow);
    
    // Verify order confirmation
    wait.until(ExpectedConditions.presenceOfElementLocated(
        By.id("orderConfirmation")));
}
```

---

## Window Utility Methods

**Java:**
```java
public class WindowUtils {
    
    // Switch to window by title
    public static void switchToWindowByTitle(WebDriver driver, String title) {
        Set<String> windows = driver.getWindowHandles();
        for (String window : windows) {
            driver.switchTo().window(window);
            if (driver.getTitle().equals(title)) {
                return;
            }
        }
        throw new NoSuchWindowException("Window with title '" + title + "' not found");
    }
    
    // Switch to window by partial title
    public static void switchToWindowByPartialTitle(WebDriver driver, String partialTitle) {
        Set<String> windows = driver.getWindowHandles();
        for (String window : windows) {
            driver.switchTo().window(window);
            if (driver.getTitle().contains(partialTitle)) {
                return;
            }
        }
        throw new NoSuchWindowException("Window containing '" + partialTitle + "' not found");
    }
    
    // Switch to window by URL
    public static void switchToWindowByUrl(WebDriver driver, String url) {
        Set<String> windows = driver.getWindowHandles();
        for (String window : windows) {
            driver.switchTo().window(window);
            if (driver.getCurrentUrl().contains(url)) {
                return;
            }
        }
        throw new NoSuchWindowException("Window with URL containing '" + url + "' not found");
    }
    
    // Close all windows except main
    public static void closeAllWindowsExceptMain(WebDriver driver, String mainWindow) {
        Set<String> windows = driver.getWindowHandles();
        for (String window : windows) {
            if (!window.equals(mainWindow)) {
                driver.switchTo().window(window);
                driver.close();
            }
        }
        driver.switchTo().window(mainWindow);
    }
    
    // Get window count
    public static int getWindowCount(WebDriver driver) {
        return driver.getWindowHandles().size();
    }
    
    // Wait for window count
    public static void waitForWindowCount(WebDriver driver, int count, int timeout) {
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(timeout));
        wait.until(ExpectedConditions.numberOfWindowsToBe(count));
    }
}
```

**Usage:**
```java
// Switch by title
WindowUtils.switchToWindowByTitle(driver, "Contact Us");

// Switch by partial title
WindowUtils.switchToWindowByPartialTitle(driver, "Contact");

// Switch by URL
WindowUtils.switchToWindowByUrl(driver, "example.com/contact");

// Close all except main
String mainWindow = driver.getWindowHandle();
WindowUtils.closeAllWindowsExceptMain(driver, mainWindow);

// Wait for new window
WindowUtils.waitForWindowCount(driver, 2, 10);
```

---

## 📝 Interview Questions

### Q1: How to handle multiple windows in Selenium?
**Answer**:
```java
String mainWindow = driver.getWindowHandle();
Set<String> allWindows = driver.getWindowHandles();
for (String window : allWindows) {
    if (!window.equals(mainWindow)) {
        driver.switchTo().window(window);
        break;
    }
}
```

### Q2: What is window handle?
**Answer**: Unique alphanumeric identifier for each browser window/tab.

### Q3: Difference between getWindowHandle() and getWindowHandles()?
**Answer**:
- `getWindowHandle()` - Returns current window handle (String)
- `getWindowHandles()` - Returns all window handles (Set<String>)

### Q4: How to switch to specific window by title?
**Answer**:
```java
Set<String> windows = driver.getWindowHandles();
for (String window : windows) {
    driver.switchTo().window(window);
    if (driver.getTitle().equals("My Title")) {
        break;
    }
}
```

### Q5: How to close specific window?
**Answer**:
```java
driver.switchTo().window(windowHandle);
driver.close();  // Closes current window
driver.switchTo().window(mainWindow);  // Switch back
```

### Q6: Difference between close() and quit()?
**Answer**:
- `close()` - Closes current window only
- `quit()` - Closes all windows and ends session

### Q7: How to open new tab in Selenium 4?
**Answer**:
```java
driver.switchTo().newWindow(WindowType.TAB);
```

### Q8: How to wait for new window to open?
**Answer**:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.numberOfWindowsToBe(2));
```

### Q9: Can we get window handle before window opens?
**Answer**: No, window handle is generated only after window opens.

### Q10: What exception occurs if window is not found?
**Answer**: `NoSuchWindowException`

---

## 🎯 Practice Exercise
1. Switch between two windows
2. Handle multiple windows (more than 2)
3. Switch to window by title
4. Close all windows except main
5. Open new tab and switch (Selenium 4)

**Next**: [Actions Class](04-Actions-Class.md)
