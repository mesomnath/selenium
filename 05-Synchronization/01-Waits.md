# Waits in Selenium

## Why Waits are Important?
Modern web applications use AJAX and JavaScript extensively. Elements may load at different times, causing synchronization issues. Waits help handle these timing problems.

## Types of Waits

### 1. Implicit Wait
Waits for a specified time before throwing NoSuchElementException.

**Java:**
```java
import java.time.Duration;

driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait

driver.implicitly_wait(10)  # seconds
```

**Characteristics:**
- Applied globally to all elements
- Waits for element to appear in DOM
- Set once for entire driver lifecycle
- Polling frequency: 500ms (default)

**Example:**
```java
public class ImplicitWaitExample {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        
        // Set implicit wait
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        
        driver.get("https://example.com");
        
        // Will wait up to 10 seconds for element
        WebElement element = driver.findElement(By.id("username"));
        
        driver.quit();
    }
}
```

---

### 2. Explicit Wait
Waits for a specific condition to be met for a particular element.

**Java:**
```java
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.time.Duration;

WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement element = wait.until(
    ExpectedConditions.visibilityOfElementLocated(By.id("username"))
);
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By

wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.visibility_of_element_located((By.ID, "username"))
)
```

**Characteristics:**
- Applied to specific elements
- More flexible than implicit wait
- Can wait for various conditions
- Overrides implicit wait

---

### 3. Fluent Wait
More flexible than explicit wait with custom polling and ignore exceptions.

**Java:**
```java
import org.openqa.selenium.support.ui.FluentWait;
import org.openqa.selenium.support.ui.Wait;
import java.time.Duration;

Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class)
    .ignoring(StaleElementReferenceException.class);

WebElement element = wait.until(driver -> {
    return driver.findElement(By.id("username"));
});
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.common.exceptions import NoSuchElementException, StaleElementReferenceException

wait = WebDriverWait(
    driver, 
    timeout=30,
    poll_frequency=2,
    ignored_exceptions=[NoSuchElementException, StaleElementReferenceException]
)

element = wait.until(lambda d: d.find_element(By.ID, "username"))
```

---

## Expected Conditions

### Common Expected Conditions

**Java:**
```java
import org.openqa.selenium.support.ui.ExpectedConditions;

// Element to be clickable
wait.until(ExpectedConditions.elementToBeClickable(By.id("submit")));

// Visibility of element
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("message")));

// Presence in DOM
wait.until(ExpectedConditions.presenceOfElementLocated(By.id("username")));

// Invisibility of element
wait.until(ExpectedConditions.invisibilityOfElementLocated(By.id("loading")));

// Text to be present
wait.until(ExpectedConditions.textToBePresentInElementLocated(
    By.id("message"), "Success"));

// Title contains
wait.until(ExpectedConditions.titleContains("Dashboard"));

// Title is
wait.until(ExpectedConditions.titleIs("Home Page"));

// URL contains
wait.until(ExpectedConditions.urlContains("/dashboard"));

// URL to be
wait.until(ExpectedConditions.urlToBe("https://example.com/home"));

// Alert is present
wait.until(ExpectedConditions.alertIsPresent());

// Frame to be available
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("frameName"));

// Element to be selected
wait.until(ExpectedConditions.elementToBeSelected(By.id("checkbox")));

// Attribute contains
wait.until(ExpectedConditions.attributeContains(
    By.id("input"), "value", "test"));

// Attribute to be
wait.until(ExpectedConditions.attributeToBe(
    By.id("input"), "disabled", "true"));

// Number of windows to be
wait.until(ExpectedConditions.numberOfWindowsToBe(2));

// Staleness of element
wait.until(ExpectedConditions.stalenessOf(element));
```

**Python:**
```python
from selenium.webdriver.support import expected_conditions as EC

# Element to be clickable
wait.until(EC.element_to_be_clickable((By.ID, "submit")))

# Visibility of element
wait.until(EC.visibility_of_element_located((By.ID, "message")))

# Presence in DOM
wait.until(EC.presence_of_element_located((By.ID, "username")))

# Invisibility of element
wait.until(EC.invisibility_of_element_located((By.ID, "loading")))

# Text to be present
wait.until(EC.text_to_be_present_in_element(
    (By.ID, "message"), "Success"))

# Title contains
wait.until(EC.title_contains("Dashboard"))

# Title is
wait.until(EC.title_is("Home Page"))

# URL contains
wait.until(EC.url_contains("/dashboard"))

# Alert is present
wait.until(EC.alert_is_present())

# Frame available
wait.until(EC.frame_to_be_available_and_switch_to_it("frameName"))

# Element to be selected
wait.until(EC.element_to_be_selected((By.ID, "checkbox")))

# Staleness of element
wait.until(EC.staleness_of(element))
```

---

## Page Load Timeout

**Java:**
```java
// Set page load timeout
driver.manage().timeouts().pageLoadTimeout(Duration.ofSeconds(30));

// Set script timeout
driver.manage().timeouts().scriptTimeout(Duration.ofSeconds(20));
```

**Python:**
```python
# Set page load timeout
driver.set_page_load_timeout(30)

# Set script timeout
driver.set_script_timeout(20)
```

---

## Thread.sleep() vs Waits

### ❌ Thread.sleep() - NOT RECOMMENDED
```java
Thread.sleep(5000); // Sleeps for exactly 5 seconds
```

**Problems:**
- Hard wait - always waits full time
- Slows down test execution
- No dynamic waiting
- Not recommended for Selenium

### ✅ Selenium Waits - RECOMMENDED
- Dynamic waiting
- Proceeds as soon as condition is met
- Better test performance
- Handles synchronization properly

---

## Wait Strategies - Best Practices

### 1. Recommended Approach
```java
// Set implicit wait (one-time, globally)
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

// Use explicit wait for specific scenarios
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("result")));
```

### 2. Custom Wait Conditions
```java
// Java - Custom expected condition
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

// Wait until element attribute changes
wait.until((ExpectedCondition<Boolean>) driver -> {
    WebElement element = driver.findElement(By.id("status"));
    return element.getAttribute("class").contains("completed");
});

// Wait for AJAX to complete
wait.until((ExpectedCondition<Boolean>) driver -> {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    return js.executeScript("return jQuery.active == 0").toString().equals("true");
});

// Wait for element count
wait.until((ExpectedCondition<Boolean>) driver -> {
    List<WebElement> elements = driver.findElements(By.className("item"));
    return elements.size() >= 5;
});
```

```python
# Python - Custom wait condition
def element_has_class(locator, class_name):
    def _predicate(driver):
        element = driver.find_element(*locator)
        return class_name in element.get_attribute("class")
    return _predicate

wait.until(element_has_class((By.ID, "status"), "completed"))

# Wait for AJAX
def ajax_complete(driver):
    return driver.execute_script("return jQuery.active == 0")

wait.until(ajax_complete)
```

---

## Complete Examples

### Java Example
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.time.Duration;

public class WaitExample {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        
        // Implicit wait
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        
        driver.get("https://example.com");
        
        // Explicit wait
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));
        
        // Wait for element to be visible
        WebElement username = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.id("username"))
        );
        username.sendKeys("testuser");
        
        // Wait for element to be clickable
        WebElement submitButton = wait.until(
            ExpectedConditions.elementToBeClickable(By.id("submit"))
        );
        submitButton.click();
        
        // Wait for text to appear
        wait.until(ExpectedConditions.textToBePresentInElementLocated(
            By.id("message"), "Success")
        );
        
        // Wait for URL to change
        wait.until(ExpectedConditions.urlContains("/dashboard"));
        
        System.out.println("Login successful!");
        
        driver.quit();
    }
}
```

### Python Example
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import time

driver = webdriver.Chrome()

# Implicit wait
driver.implicitly_wait(10)

driver.get("https://example.com")

# Explicit wait
wait = WebDriverWait(driver, 20)

# Wait for element to be visible
username = wait.until(
    EC.visibility_of_element_located((By.ID, "username"))
)
username.send_keys("testuser")

# Wait for element to be clickable
submit_button = wait.until(
    EC.element_to_be_clickable((By.ID, "submit"))
)
submit_button.click()

# Wait for text to appear
wait.until(
    EC.text_to_be_present_in_element((By.ID, "message"), "Success")
)

# Wait for URL to change
wait.until(EC.url_contains("/dashboard"))

print("Login successful!")

driver.quit()
```

---

## 📝 Interview Questions

### Q1: What are the types of waits in Selenium?
**Answer**: Three types:
1. **Implicit Wait** - Global wait for all elements
2. **Explicit Wait** - Wait for specific condition
3. **Fluent Wait** - Explicit wait with custom polling and exception handling

### Q2: Difference between Implicit and Explicit Wait?
**Answer**:
| Implicit Wait | Explicit Wait |
|---------------|---------------|
| Applied globally | Applied to specific elements |
| Waits for element presence | Waits for specific conditions |
| Set once | Can be used multiple times |
| Less flexible | More flexible |
| Cannot wait for conditions | Can wait for multiple conditions |

### Q3: When should you use Fluent Wait?
**Answer**: Use Fluent Wait when:
- Need custom polling frequency
- Want to ignore specific exceptions
- Need more control over wait behavior
- Default polling (500ms) is not suitable

### Q4: What is the default polling frequency in Explicit Wait?
**Answer**: 500 milliseconds (0.5 seconds)

### Q5: Can you use Implicit and Explicit Wait together?
**Answer**: While technically possible, it's NOT recommended because:
- Can cause unpredictable wait times
- Explicit wait can override implicit wait
- May lead to longer wait times than expected
- Best practice: Use one consistently

### Q6: What happens when wait time expires?
**Answer**: 
- **Implicit Wait**: Throws NoSuchElementException
- **Explicit Wait**: Throws TimeoutException
- Should always handle these exceptions in try-catch blocks

### Q7: What is the difference between presence and visibility?
**Answer**:
- **Presence** (`presenceOfElementLocated`): Element is in DOM (may not be visible)
- **Visibility** (`visibilityOfElementLocated`): Element is visible on page (height & width > 0)

### Q8: How to wait for an element to disappear?
**Answer**:
```java
wait.until(ExpectedConditions.invisibilityOfElementLocated(By.id("loading")));
```

### Q9: What are ExpectedConditions?
**Answer**: ExpectedConditions is a class providing predefined wait conditions like:
- elementToBeClickable()
- visibilityOfElementLocated()
- presenceOfElementLocated()
- textToBePresentInElement()
- alertIsPresent()

### Q10: How to create custom wait condition?
**Answer**:
```java
wait.until((ExpectedCondition<Boolean>) driver -> {
    // Your custom condition
    return driver.findElement(By.id("status")).getText().equals("Ready");
});
```

---

## 🎯 Practice Exercise
1. Implement all three types of waits in a single test
2. Create custom wait condition to check if text color changes
3. Wait for multiple elements to appear
4. Handle TimeoutException gracefully
5. Create a reusable wait utility class with common wait methods

**Next**: [Handling Alerts](../06-Advanced/01-Alerts.md)
