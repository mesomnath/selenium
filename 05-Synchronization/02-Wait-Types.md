# Wait Types Comparison

## Overview of Waits in Selenium

Synchronization is critical in Selenium to handle dynamic web pages. Selenium provides three types of waits:

1. **Implicit Wait**
2. **Explicit Wait**
3. **Fluent Wait**

---

## Comparison Table

| Feature | Implicit Wait | Explicit Wait | Fluent Wait |
|---------|--------------|---------------|-------------|
| **Scope** | Global (all elements) | Specific element | Specific element |
| **Configuration** | Once per driver | Per condition | Per condition |
| **Polling Interval** | Fixed (default) | Fixed (default 500ms) | Customizable |
| **Exception Handling** | No | Yes | Yes (ignore specific) |
| **Custom Conditions** | No | Yes | Yes |
| **Timeout Message** | Generic | Customizable | Customizable |
| **Recommendation** | ❌ Avoid | ✅ Recommended | ✅ Advanced cases |

---

## 1. Implicit Wait

### Definition
Global wait applied to **all** `findElement()` and `findElements()` calls.

### Syntax
**Java:**
```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```

**Python:**
```python
driver.implicitly_wait(10)
```

### Characteristics
- **Scope**: Applies to entire WebDriver instance
- **When to use**: Simple scripts, static pages
- **Limitation**: Cannot wait for specific conditions (visibility, clickability)

### Example
```java
WebDriver driver = new ChromeDriver();
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

driver.get("https://example.com");

// This will wait up to 10 seconds if element not immediately found
driver.findElement(By.id("username")).sendKeys("test");
driver.findElement(By.id("password")).sendKeys("pass");
```

### ⚠️ Drawbacks
- Cannot specify element state (visible, clickable)
- Conflicts with explicit waits
- Not suitable for AJAX/dynamic content
- Less control

---

## 2. Explicit Wait

### Definition
Waits for a **specific condition** on a **specific element**.

### Syntax
**Java:**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("element"))
);
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.visibility_of_element_located((By.ID, "element"))
)
```

### Characteristics
- **Scope**: Applied to specific elements
- **Condition-based**: Waits for specific state
- **Polling**: Checks every 500ms by default
- **When to use**: Dynamic pages, AJAX, conditional elements

### Common Expected Conditions
```java
// Element presence
ExpectedConditions.presenceOfElementLocated(By.id("id"))

// Element visibility
ExpectedConditions.visibilityOfElementLocated(By.id("id"))

// Element clickable
ExpectedConditions.elementToBeClickable(By.id("id"))

// Text present
ExpectedConditions.textToBePresentInElementLocated(By.id("id"), "text")

// Title
ExpectedConditions.titleContains("title")

// URL
ExpectedConditions.urlContains("url")

// Alert present
ExpectedConditions.alertIsPresent()

// Frame available
ExpectedConditions.frameToBeAvailableAndSwitchToIt("frame")

// Element selection state
ExpectedConditions.elementToBeSelected(element)

// Invisibility
ExpectedConditions.invisibilityOfElementLocated(By.id("id"))

// Staleness
ExpectedConditions.stalenessOf(element)
```

### Example
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

// Wait for element to be clickable
WebElement loginBtn = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("loginBtn"))
);
loginBtn.click();

// Wait for text to appear
wait.until(ExpectedConditions.textToBePresentInElementLocated(
    By.id("message"), "Welcome"
));

// Wait for element to disappear
wait.until(ExpectedConditions.invisibilityOfElementLocated(
    By.className("loading-spinner")
));
```

### ✅ Advantages
- Precise control
- Specific conditions
- Better error messages
- Recommended for modern web apps

---

## 3. Fluent Wait

### Definition
Advanced wait with **custom polling interval** and **exception handling**.

### Syntax
**Java:**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(5))
    .ignoring(NoSuchElementException.class)
    .withMessage("Custom timeout message");

WebElement element = wait.until(driver -> 
    driver.findElement(By.id("element"))
);
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.common.exceptions import NoSuchElementException

wait = WebDriverWait(driver, 30, poll_frequency=5, 
                     ignored_exceptions=[NoSuchElementException])
element = wait.until(lambda d: d.find_element(By.ID, "element"))
```

### Characteristics
- **Polling Interval**: Customizable (how often to check)
- **Exception Ignoring**: Ignore specific exceptions
- **Custom Message**: Better debugging
- **When to use**: Complex scenarios, slow-loading elements

### Example
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class)
    .ignoring(StaleElementReferenceException.class)
    .withMessage("Element not found after 30 seconds");

WebElement element = wait.until(driver -> {
    WebElement el = driver.findElement(By.id("dynamicElement"));
    if (el.isDisplayed()) {
        return el;
    }
    return null;
});
```

### ✅ Advantages
- Maximum control
- Custom polling
- Exception handling
- Custom conditions

---

## Side-by-Side Comparison

### Scenario 1: Basic Element Wait

**Implicit Wait:**
```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
driver.findElement(By.id("username")).sendKeys("test");
```

**Explicit Wait:**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement username = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("username"))
);
username.sendKeys("test");
```

**Fluent Wait:**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(10))
    .pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class);

WebElement username = wait.until(driver -> 
    driver.findElement(By.id("username"))
);
username.sendKeys("test");
```

---

### Scenario 2: Wait for Clickable Button

**Explicit Wait (Best):**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement button = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("submitBtn"))
);
button.click();
```

**Implicit Wait (Not Recommended):**
```java
// Cannot check clickability, only presence
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
driver.findElement(By.id("submitBtn")).click();  // May fail if not clickable
```

---

### Scenario 3: Wait for Text to Appear

**Explicit Wait:**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.textToBePresentInElementLocated(
    By.id("message"), "Success"
));
```

**Fluent Wait:**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(10))
    .pollingEvery(Duration.ofSeconds(1));

wait.until(driver -> {
    String text = driver.findElement(By.id("message")).getText();
    return text.contains("Success");
});
```

---

## Performance Comparison

**Test: Wait for element that appears after 5 seconds**

| Wait Type | Polling Interval | Total Checks | Time Wasted |
|-----------|------------------|--------------|-------------|
| Implicit Wait | Default | Many | High |
| Explicit Wait | 500ms (default) | ~10 | Low |
| Fluent Wait (2s poll) | 2s | ~3 | Very Low |

---

## Best Practices

### ✅ DO:

1. **Use Explicit Waits**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.elementToBeClickable(By.id("btn")));
```

2. **Avoid Mixing Waits**
```java
// DON'T mix implicit and explicit
// driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
// WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

// DO: Use only explicit waits
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
```

3. **Use Fluent Wait for Custom Scenarios**
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(5))
    .ignoring(StaleElementReferenceException.class);
```

---

### ❌ DON'T:

1. **Don't use Thread.sleep()**
```java
// Bad
Thread.sleep(5000);

// Good
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("element")));
```

2. **Don't rely only on Implicit Wait**
```java
// Bad
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

// Good
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.elementToBeClickable(By.id("btn")));
```

---

## Decision Tree

```
Need to wait for element?
│
├─ Simple script, static page?
│  └─ Use Implicit Wait (not recommended for production)
│
├─ Dynamic content, AJAX, specific condition?
│  └─ Use Explicit Wait ✅ (RECOMMENDED)
│
└─ Need custom polling or exception handling?
   └─ Use Fluent Wait
```

---

## Complete Example: All Three Waits

```java
public class WaitComparison {
    
    // Implicit Wait Example
    @Test
    public void testImplicitWait() {
        WebDriver driver = new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        
        driver.get("https://example.com");
        driver.findElement(By.id("username")).sendKeys("test");
        
        driver.quit();
    }
    
    // Explicit Wait Example
    @Test
    public void testExplicitWait() {
        WebDriver driver = new ChromeDriver();
        driver.get("https://example.com");
        
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        
        WebElement username = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.id("username"))
        );
        username.sendKeys("test");
        
        WebElement submitBtn = wait.until(
            ExpectedConditions.elementToBeClickable(By.id("submit"))
        );
        submitBtn.click();
        
        wait.until(ExpectedConditions.textToBePresentInElementLocated(
            By.id("message"), "Success"
        ));
        
        driver.quit();
    }
    
    // Fluent Wait Example
    @Test
    public void testFluentWait() {
        WebDriver driver = new ChromeDriver();
        driver.get("https://example.com");
        
        Wait<WebDriver> wait = new FluentWait<>(driver)
            .withTimeout(Duration.ofSeconds(30))
            .pollingEvery(Duration.ofSeconds(2))
            .ignoring(NoSuchElementException.class)
            .ignoring(StaleElementReferenceException.class)
            .withMessage("Element not found");
        
        WebElement element = wait.until(driver -> {
            WebElement el = driver.findElement(By.id("dynamicElement"));
            return el.isDisplayed() ? el : null;
        });
        
        element.click();
        
        driver.quit();
    }
}
```

---

## 📝 Interview Questions

### Q1: What are different types of waits in Selenium?
**Answer**: Three types:
1. **Implicit Wait** - Global wait for all elements
2. **Explicit Wait** - Specific condition for specific element
3. **Fluent Wait** - Explicit wait with custom polling and exception handling

### Q2: Difference between Implicit and Explicit Wait?
**Answer**:
- **Implicit**: Global, simple, less control
- **Explicit**: Specific element, condition-based, more control, recommended

### Q3: When to use Fluent Wait?
**Answer**: When you need custom polling interval or want to ignore specific exceptions.

### Q4: Can we use Implicit and Explicit waits together?
**Answer**: Not recommended. It can cause unpredictable wait times and conflicts.

### Q5: What is default polling interval for Explicit Wait?
**Answer**: 500 milliseconds

### Q6: How to change polling interval in Explicit Wait?
**Answer**: Use Fluent Wait:
```java
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(5));
```

### Q7: Which wait is recommended?
**Answer**: Explicit Wait with `WebDriverWait` and `ExpectedConditions`

### Q8: What is the problem with Thread.sleep()?
**Answer**: 
- Fixed wait time (wastes time)
- No condition checking
- Makes tests slower
- Not recommended

### Q9: How to wait for element to disappear?
**Answer**:
```java
wait.until(ExpectedConditions.invisibilityOfElementLocated(By.id("loader")));
```

### Q10: What happens if element is not found within wait time?
**Answer**: `TimeoutException` is thrown.

---

## 🎯 Practice Exercise
1. Compare performance of all three waits
2. Use Explicit Wait for dynamic content
3. Implement Fluent Wait with custom polling
4. Handle StaleElementReferenceException with Fluent Wait
5. Test wait behavior with slow-loading page

**Next**: [Handling Alerts](../06-Advanced/01-Alerts.md)
