# Navigation Commands in Selenium

## Browser Navigation Methods

The WebDriver `navigate()` interface provides methods to control browser navigation.

---

## 1. navigate().to()

Navigates to a specific URL.

**Java:**
```java
driver.navigate().to("https://www.google.com");
```

**Python:**
```python
driver.get("https://www.google.com")
```

### Difference: get() vs navigate().to()

**Java:**
```java
// Both achieve the same result
driver.get("https://www.google.com");
driver.navigate().to("https://www.google.com");
```

**Key Differences:**
- `get()`: Waits for page to load completely
- `navigate().to()`: Part of navigation interface, same behavior as get()
- Functionally identical in most cases

---

## 2. navigate().back()

Navigates back to previous page (browser back button).

**Java:**
```java
driver.get("https://www.google.com");
driver.findElement(By.name("q")).sendKeys("Selenium");
driver.findElement(By.name("q")).submit();

// Go back to Google homepage
driver.navigate().back();
```

**Python:**
```python
driver.get("https://www.google.com")
driver.find_element(By.NAME, "q").send_keys("Selenium")
driver.find_element(By.NAME, "q").submit()

# Go back
driver.back()
```

**Use Cases:**
- Testing browser back button functionality
- Navigating through multi-page workflows
- Returning to previous state

---

## 3. navigate().forward()

Navigates forward (browser forward button).

**Java:**
```java
driver.get("https://www.google.com");
driver.navigate().to("https://www.selenium.dev");

// Go back
driver.navigate().back();  // Now at Google

// Go forward
driver.navigate().forward();  // Back at Selenium
```

**Python:**
```python
driver.get("https://www.google.com")
driver.get("https://www.selenium.dev")

driver.back()     # At Google
driver.forward()  # At Selenium
```

**Use Cases:**
- Testing forward navigation
- Returning to page after going back

---

## 4. navigate().refresh()

Refreshes/reloads current page (F5 or Ctrl+R).

**Java:**
```java
driver.get("https://www.example.com");

// Make some changes
driver.findElement(By.id("input")).sendKeys("test");

// Refresh page
driver.navigate().refresh();

// Input field will be cleared after refresh
```

**Python:**
```python
driver.get("https://www.example.com")

# Make changes
driver.find_element(By.ID, "input").send_keys("test")

# Refresh
driver.refresh()
```

**Use Cases:**
- Refreshing dynamic content
- Testing page reload behavior
- Clearing form data
- Reloading AJAX content

---

## Complete Navigation Example

**Java:**
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.testng.Assert;
import org.testng.annotations.Test;

public class NavigationTest {
    
    @Test
    public void testNavigation() throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        
        // Navigate to first page
        driver.navigate().to("https://www.google.com");
        System.out.println("Current URL: " + driver.getCurrentUrl());
        Assert.assertEquals(driver.getCurrentUrl(), "https://www.google.com/");
        
        Thread.sleep(2000);
        
        // Navigate to second page
        driver.navigate().to("https://www.selenium.dev");
        System.out.println("Current URL: " + driver.getCurrentUrl());
        Assert.assertTrue(driver.getCurrentUrl().contains("selenium.dev"));
        
        Thread.sleep(2000);
        
        // Go back to Google
        driver.navigate().back();
        System.out.println("After back: " + driver.getCurrentUrl());
        Assert.assertEquals(driver.getCurrentUrl(), "https://www.google.com/");
        
        Thread.sleep(2000);
        
        // Go forward to Selenium
        driver.navigate().forward();
        System.out.println("After forward: " + driver.getCurrentUrl());
        Assert.assertTrue(driver.getCurrentUrl().contains("selenium.dev"));
        
        Thread.sleep(2000);
        
        // Refresh page
        driver.navigate().refresh();
        System.out.println("After refresh: " + driver.getCurrentUrl());
        
        driver.quit();
    }
}
```

---

## Navigation with Verification

**Java:**
```java
public class NavigationWithVerification {
    
    @Test
    public void testNavigationFlow() {
        driver.get("https://example.com");
        String firstPage = driver.getCurrentUrl();
        
        // Navigate to second page
        driver.findElement(By.linkText("About")).click();
        String secondPage = driver.getCurrentUrl();
        
        // Verify we're on different page
        Assert.assertNotEquals(firstPage, secondPage);
        
        // Go back
        driver.navigate().back();
        Assert.assertEquals(driver.getCurrentUrl(), firstPage);
        
        // Go forward
        driver.navigate().forward();
        Assert.assertEquals(driver.getCurrentUrl(), secondPage);
    }
    
    @Test
    public void testRefreshPage() {
        driver.get("https://example.com/form");
        
        // Fill form
        driver.findElement(By.id("name")).sendKeys("Test User");
        driver.findElement(By.id("email")).sendKeys("test@example.com");
        
        // Verify values entered
        String name = driver.findElement(By.id("name")).getAttribute("value");
        Assert.assertEquals(name, "Test User");
        
        // Refresh page
        driver.navigate().refresh();
        
        // Verify form is cleared
        name = driver.findElement(By.id("name")).getAttribute("value");
        Assert.assertEquals(name, "", "Form should be cleared after refresh");
    }
}
```

---

## Python Example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
import time

driver = webdriver.Chrome()

# Navigate to page
driver.get("https://www.google.com")
print(f"Current URL: {driver.current_url}")

time.sleep(2)

# Navigate to another page
driver.get("https://www.selenium.dev")
print(f"Current URL: {driver.current_url}")

time.sleep(2)

# Go back
driver.back()
print(f"After back: {driver.current_url}")

time.sleep(2)

# Go forward
driver.forward()
print(f"After forward: {driver.current_url}")

time.sleep(2)

# Refresh
driver.refresh()
print(f"After refresh: {driver.current_url}")

driver.quit()
```

---

## Navigation with History

**Java:**
```java
public void testBrowserHistory() {
    List<String> visitedPages = new ArrayList<>();
    
    // Visit multiple pages
    String[] urls = {
        "https://www.google.com",
        "https://www.facebook.com",
        "https://www.twitter.com"
    };
    
    for (String url : urls) {
        driver.navigate().to(url);
        visitedPages.add(driver.getCurrentUrl());
        System.out.println("Visited: " + driver.getCurrentUrl());
    }
    
    // Navigate back through history
    for (int i = urls.length - 1; i > 0; i--) {
        driver.navigate().back();
        System.out.println("Back to: " + driver.getCurrentUrl());
    }
    
    // Navigate forward through history
    for (int i = 0; i < urls.length - 1; i++) {
        driver.navigate().forward();
        System.out.println("Forward to: " + driver.getCurrentUrl());
    }
}
```

---

## Real-World Scenarios

### 1. E-commerce Product Navigation
```java
@Test
public void testProductNavigation() {
    // Go to homepage
    driver.get("https://example-shop.com");
    
    // Go to category page
    driver.findElement(By.linkText("Electronics")).click();
    String categoryPage = driver.getCurrentUrl();
    
    // Click on product
    driver.findElement(By.className("product-item")).click();
    String productPage = driver.getCurrentUrl();
    
    // Go back to category
    driver.navigate().back();
    Assert.assertEquals(driver.getCurrentUrl(), categoryPage);
    
    // Return to product
    driver.navigate().forward();
    Assert.assertEquals(driver.getCurrentUrl(), productPage);
}
```

---

### 2. Form Submission and Refresh
```java
@Test
public void testFormRefresh() {
    driver.get("https://example.com/contact");
    
    // Fill form
    driver.findElement(By.id("name")).sendKeys("John Doe");
    driver.findElement(By.id("email")).sendKeys("john@example.com");
    driver.findElement(By.id("message")).sendKeys("Test message");
    
    // Save data before refresh
    String nameBeforeRefresh = driver.findElement(By.id("name"))
        .getAttribute("value");
    
    // Refresh page
    driver.navigate().refresh();
    
    // Verify form is cleared
    String nameAfterRefresh = driver.findElement(By.id("name"))
        .getAttribute("value");
    
    Assert.assertNotEquals(nameBeforeRefresh, nameAfterRefresh);
    Assert.assertEquals(nameAfterRefresh, "");
}
```

---

### 3. Multi-Step Checkout
```java
@Test
public void testCheckoutNavigation() {
    // Add product to cart
    driver.get("https://example-shop.com/product/123");
    driver.findElement(By.id("addToCart")).click();
    
    // Go to cart
    driver.navigate().to("https://example-shop.com/cart");
    String cartUrl = driver.getCurrentUrl();
    
    // Proceed to checkout
    driver.findElement(By.id("checkout")).click();
    String checkoutUrl = driver.getCurrentUrl();
    
    // Go back to cart
    driver.navigate().back();
    Assert.assertEquals(driver.getCurrentUrl(), cartUrl);
    
    // Return to checkout
    driver.navigate().forward();
    Assert.assertEquals(driver.getCurrentUrl(), checkoutUrl);
    
    // Fill shipping info
    driver.findElement(By.id("address")).sendKeys("123 Main St");
    
    // User clicks back button by mistake
    driver.navigate().back();
    
    // Navigate forward again
    driver.navigate().forward();
    
    // Verify data is preserved (or cleared, depending on implementation)
    String address = driver.findElement(By.id("address"))
        .getAttribute("value");
    System.out.println("Address after navigation: " + address);
}
```

---

### 4. Testing Dynamic Content Refresh
```java
@Test
public void testDynamicContentRefresh() {
    driver.get("https://example.com/news");
    
    // Get initial article count
    List<WebElement> articlesBeforeRefresh = driver.findElements(
        By.className("article"));
    int countBefore = articlesBeforeRefresh.size();
    
    // Wait some time (in real scenario, new articles might be published)
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
    
    // Refresh page
    driver.navigate().refresh();
    
    // Get article count after refresh
    List<WebElement> articlesAfterRefresh = driver.findElements(
        By.className("article"));
    int countAfter = articlesAfterRefresh.size();
    
    System.out.println("Articles before refresh: " + countBefore);
    System.out.println("Articles after refresh: " + countAfter);
}
```

---

## Navigation Utility Methods

**Java:**
```java
public class NavigationUtils {
    
    // Navigate to URL with verification
    public static void navigateToUrl(WebDriver driver, String url) {
        driver.navigate().to(url);
        
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        wait.until(ExpectedConditions.urlContains(url));
        
        System.out.println("Navigated to: " + driver.getCurrentUrl());
    }
    
    // Navigate back with verification
    public static void navigateBack(WebDriver driver, String expectedUrl) {
        driver.navigate().back();
        
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        wait.until(ExpectedConditions.urlToBe(expectedUrl));
        
        System.out.println("Navigated back to: " + driver.getCurrentUrl());
    }
    
    // Navigate forward with verification
    public static void navigateForward(WebDriver driver, String expectedUrl) {
        driver.navigate().forward();
        
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        wait.until(ExpectedConditions.urlToBe(expectedUrl));
        
        System.out.println("Navigated forward to: " + driver.getCurrentUrl());
    }
    
    // Refresh and wait for element
    public static void refreshAndWait(WebDriver driver, By locator) {
        driver.navigate().refresh();
        
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        wait.until(ExpectedConditions.presenceOfElementLocated(locator));
        
        System.out.println("Page refreshed");
    }
}
```

---

## 📝 Interview Questions

### Q1: What is navigate() in Selenium?
**Answer**: Navigate is an interface providing methods for browser navigation:
- `to()` - Navigate to URL
- `back()` - Go to previous page
- `forward()` - Go to next page
- `refresh()` - Reload current page

### Q2: Difference between get() and navigate().to()?
**Answer**: 
- Functionally, both navigate to a URL
- `get()` is simpler, direct method
- `navigate().to()` is part of navigation interface
- Behavior is identical in most cases

### Q3: How to go back to previous page?
**Answer**: `driver.navigate().back();`

### Q4: How to refresh a page in Selenium?
**Answer**: `driver.navigate().refresh();`

### Q5: What happens to filled form data after refresh?
**Answer**: Form data is typically cleared/reset to default values after refresh.

### Q6: Can we use navigate() on a new browser instance?
**Answer**: No, you must first navigate to a page using `get()` or `navigate().to()`.

### Q7: How to navigate forward?
**Answer**: `driver.navigate().forward();`

### Q8: Does navigate().back() work on the first page?
**Answer**: No effect if there's no previous page in history.

### Q9: Difference between refresh() and navigate().to(currentURL)?
**Answer**: 
- `refresh()` - Reloads page from cache (if applicable)
- `navigate().to(currentURL)` - Fresh request to server

### Q10: How to navigate through multiple pages?
**Answer**:
```java
driver.navigate().to("page1.com");
driver.navigate().to("page2.com");
driver.navigate().to("page3.com");
driver.navigate().back();    // to page2
driver.navigate().back();    // to page1
driver.navigate().forward(); // to page2
```

---

## 🎯 Practice Exercise
1. Navigate between multiple pages
2. Test back and forward navigation
3. Refresh page and verify state
4. Navigate through e-commerce checkout flow
5. Test form data after page refresh

**Next**: [Web Element Interactions](../04-WebElements/01-WebElement-Interactions.md)
