# JavaScript Executor in Selenium

## What is JavaScript Executor?

**JavaScriptExecutor** is an interface that enables execution of JavaScript code through Selenium WebDriver.

### When to Use:
- Selenium methods don't work
- Hidden elements
- Scrolling
- Modifying element properties
- Bypassing complex interactions

**Import:**
```java
import org.openqa.selenium.JavascriptExecutor;
```

---

## Creating JavascriptExecutor

**Java:**
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
```

**Python:**
```python
# driver.execute_script() is directly available
driver.execute_script("JavaScript code")
```

---

## ExecuteScript Methods

### 1. executeScript()
Executes JavaScript and returns result.

**Java:**
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("JavaScript code");
```

### 2. executeAsyncScript()
Executes asynchronous JavaScript.

---

## Common JavaScript Operations

### 1. Click Element

**Java:**
```java
WebElement element = driver.findElement(By.id("button"));
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("arguments[0].click();", element);
```

**Python:**
```python
element = driver.find_element(By.ID, "button")
driver.execute_script("arguments[0].click();", element)
```

**When to use:**
- Regular click fails
- Element is hidden/overlapped
- ElementClickInterceptedException

---

### 2. Type Text (SendKeys)

**Java:**
```java
WebElement input = driver.findElement(By.id("username"));
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("arguments[0].value='testuser';", input);
```

**Use Case:** When `sendKeys()` is slow or fails.

---

### 3. Scroll Operations

#### Scroll to Bottom of Page
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
```

#### Scroll to Top
```java
js.executeScript("window.scrollTo(0, 0);");
```

#### Scroll to Specific Element
```java
WebElement element = driver.findElement(By.id("footer"));
js.executeScript("arguments[0].scrollIntoView(true);", element);
```

#### Scroll by Pixels
```java
// Scroll down 500 pixels
js.executeScript("window.scrollBy(0, 500);");

// Scroll right 300 pixels
js.executeScript("window.scrollBy(300, 0);");
```

**Example:**
```java
@Test
public void testScroll() {
    driver.get("https://example.com");
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Scroll to bottom
    js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
    Thread.sleep(2000);
    
    // Scroll to element
    WebElement footer = driver.findElement(By.id("footer"));
    js.executeScript("arguments[0].scrollIntoView(true);", footer);
    
    // Click footer link
    driver.findElement(By.linkText("Contact")).click();
}
```

---

### 4. Get Page Information

#### Get Title
```java
String title = (String) js.executeScript("return document.title;");
System.out.println("Title: " + title);
```

#### Get URL
```java
String url = (String) js.executeScript("return document.URL;");
```

#### Get Domain
```java
String domain = (String) js.executeScript("return document.domain;");
```

#### Get Page Height
```java
Long height = (Long) js.executeScript("return document.body.scrollHeight;");
```

---

### 5. Highlight Element

```java
public void highlightElement(WebElement element) {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Save original style
    String originalStyle = element.getAttribute("style");
    
    // Highlight element
    js.executeScript(
        "arguments[0].setAttribute('style', 'border: 3px solid red; background: yellow;');", 
        element
    );
    
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
    
    // Restore original style
    js.executeScript("arguments[0].setAttribute('style', '" + originalStyle + "');", element);
}

// Usage
WebElement button = driver.findElement(By.id("submit"));
highlightElement(button);
button.click();
```

---

### 6. Get Element Properties

```java
WebElement element = driver.findElement(By.id("username"));
JavascriptExecutor js = (JavascriptExecutor) driver;

// Get inner text
String innerText = (String) js.executeScript("return arguments[0].innerText;", element);

// Get value
String value = (String) js.executeScript("return arguments[0].value;", element);

// Get tag name
String tagName = (String) js.executeScript("return arguments[0].tagName;", element);
```

---

### 7. Refresh Page

```java
js.executeScript("location.reload();");

// Or
js.executeScript("history.go(0);");
```

---

### 8. Alert Operations

```java
// Generate alert
js.executeScript("alert('This is an alert');");

// Generate confirm
js.executeScript("confirm('Are you sure?');");

// Generate prompt
js.executeScript("prompt('Enter your name:');");
```

---

### 9. Open New Tab/Window

```java
// Open new tab
js.executeScript("window.open('https://www.google.com','_blank');");

// Open in same window
js.executeScript("window.open('https://www.google.com','_self');");
```

---

### 10. Change Element Properties

#### Make Element Visible
```java
WebElement hiddenElement = driver.findElement(By.id("hidden"));
js.executeScript("arguments[0].style.display='block';", hiddenElement);
```

#### Change Background Color
```java
js.executeScript("arguments[0].style.backgroundColor='yellow';", element);
```

#### Remove Disabled Attribute
```java
WebElement disabledBtn = driver.findElement(By.id("submitBtn"));
js.executeScript("arguments[0].removeAttribute('disabled');", disabledBtn);
```

#### Change Value
```java
WebElement input = driver.findElement(By.id("email"));
js.executeScript("arguments[0].value='new@email.com';", input);
```

---

### 11. Handle Hidden Elements

```java
@Test
public void testHiddenElement() {
    driver.get("https://example.com");
    
    WebElement hiddenElement = driver.findElement(By.id("hiddenField"));
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Make visible
    js.executeScript("arguments[0].style.display='block';", hiddenElement);
    
    // Now interact
    hiddenElement.sendKeys("test data");
    
    // Or set value directly
    js.executeScript("arguments[0].value='direct value';", hiddenElement);
}
```

---

### 12. Get Element Position

```java
WebElement element = driver.findElement(By.id("logo"));
JavascriptExecutor js = (JavascriptExecutor) driver;

Long x = (Long) js.executeScript("return arguments[0].getBoundingClientRect().left;", element);
Long y = (Long) js.executeScript("return arguments[0].getBoundingClientRect().top;", element);

System.out.println("X: " + x + ", Y: " + y);
```

---

### 13. Zoom Page

```java
// Zoom in (150%)
js.executeScript("document.body.style.zoom='150%';");

// Zoom out (50%)
js.executeScript("document.body.style.zoom='50%';");

// Reset (100%)
js.executeScript("document.body.style.zoom='100%';");
```

---

### 14. Navigate

```java
// Navigate to URL
js.executeScript("window.location='https://www.google.com';");

// Go back
js.executeScript("history.back();");

// Go forward
js.executeScript("history.forward();");
```

---

## Complete Examples

### Example 1: Scroll and Click

```java
@Test
public void testScrollAndClick() {
    driver.get("https://example.com/long-page");
    
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Scroll to bottom
    js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
    
    // Wait for element
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement loadMoreBtn = wait.until(
        ExpectedConditions.presenceOfElementLocated(By.id("loadMore"))
    );
    
    // Scroll to element
    js.executeScript("arguments[0].scrollIntoView(true);", loadMoreBtn);
    
    // Click using JavaScript
    js.executeScript("arguments[0].click();", loadMoreBtn);
}
```

---

### Example 2: Infinite Scroll

```java
@Test
public void testInfiniteScroll() {
    driver.get("https://example.com/infinite-scroll");
    
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Get initial height
    Long lastHeight = (Long) js.executeScript("return document.body.scrollHeight");
    
    while (true) {
        // Scroll to bottom
        js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
        
        // Wait for new content to load
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        
        // Get new height
        Long newHeight = (Long) js.executeScript("return document.body.scrollHeight");
        
        // Break if no more content
        if (newHeight.equals(lastHeight)) {
            break;
        }
        
        lastHeight = newHeight;
    }
    
    System.out.println("Reached end of page");
}
```

---

### Example 3: Handle Overlapping Element

```java
@Test
public void testOverlappingElement() {
    driver.get("https://example.com");
    
    WebElement cookieBanner = driver.findElement(By.id("cookieBanner"));
    WebElement submitBtn = driver.findElement(By.id("submit"));
    
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Regular click fails due to cookie banner
    // Use JavaScript click
    js.executeScript("arguments[0].click();", submitBtn);
    
    // Or remove cookie banner
    js.executeScript("arguments[0].remove();", cookieBanner);
    submitBtn.click();  // Now regular click works
}
```

---

### Example 4: Draw Border

```java
public void drawBorder(WebElement element) {
    JavascriptExecutor js = (JavascriptExecutor) driver;
    js.executeScript("arguments[0].style.border='3px solid red'", element);
}

@Test
public void testDrawBorder() {
    driver.get("https://example.com/form");
    
    WebElement username = driver.findElement(By.id("username"));
    WebElement password = driver.findElement(By.id("password"));
    
    // Highlight fields
    drawBorder(username);
    drawBorder(password);
    
    username.sendKeys("testuser");
    password.sendKeys("testpass");
}
```

---

### Example 5: Get All Links

```java
@Test
public void testGetAllLinks() {
    driver.get("https://example.com");
    
    JavascriptExecutor js = (JavascriptExecutor) driver;
    
    // Get all links
    List<WebElement> links = (List<WebElement>) js.executeScript(
        "return document.getElementsByTagName('a');"
    );
    
    System.out.println("Total links: " + links.size());
    
    for (WebElement link : links) {
        String href = link.getAttribute("href");
        String text = link.getText();
        System.out.println(text + " - " + href);
    }
}
```

---

## Python Examples

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com")

# Click element
element = driver.find_element(By.ID, "button")
driver.execute_script("arguments[0].click();", element)

# Scroll to bottom
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")

# Scroll to element
footer = driver.find_element(By.ID, "footer")
driver.execute_script("arguments[0].scrollIntoView(true);", footer)

# Get title
title = driver.execute_script("return document.title;")
print(f"Title: {title}")

# Highlight element
driver.execute_script(
    "arguments[0].style.border='3px solid red';", 
    element
)

# Set value
input_field = driver.find_element(By.ID, "username")
driver.execute_script("arguments[0].value='testuser';", input_field)

# Generate alert
driver.execute_script("alert('Hello from Python!');")

driver.quit()
```

---

## Utility Class

```java
public class JavaScriptUtils {
    
    private WebDriver driver;
    private JavascriptExecutor js;
    
    public JavaScriptUtils(WebDriver driver) {
        this.driver = driver;
        this.js = (JavascriptExecutor) driver;
    }
    
    // Click element
    public void clickElement(WebElement element) {
        js.executeScript("arguments[0].click();", element);
    }
    
    // Send keys
    public void sendKeys(WebElement element, String text) {
        js.executeScript("arguments[0].value='" + text + "';", element);
    }
    
    // Scroll to element
    public void scrollToElement(WebElement element) {
        js.executeScript("arguments[0].scrollIntoView(true);", element);
    }
    
    // Scroll to bottom
    public void scrollToBottom() {
        js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
    }
    
    // Scroll to top
    public void scrollToTop() {
        js.executeScript("window.scrollTo(0, 0);");
    }
    
    // Get page title
    public String getTitle() {
        return (String) js.executeScript("return document.title;");
    }
    
    // Refresh page
    public void refresh() {
        js.executeScript("location.reload();");
    }
    
    // Generate alert
    public void generateAlert(String message) {
        js.executeScript("alert('" + message + "');");
    }
    
    // Highlight element
    public void highlightElement(WebElement element) {
        String originalStyle = element.getAttribute("style");
        js.executeScript(
            "arguments[0].setAttribute('style', 'border: 3px solid red; background: yellow;');",
            element
        );
        
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        
        js.executeScript("arguments[0].setAttribute('style', '" + originalStyle + "');", element);
    }
    
    // Make element visible
    public void makeVisible(WebElement element) {
        js.executeScript("arguments[0].style.display='block';", element);
    }
    
    // Get inner text
    public String getInnerText(WebElement element) {
        return (String) js.executeScript("return arguments[0].innerText;", element);
    }
    
    // Zoom page
    public void zoomPage(String percentage) {
        js.executeScript("document.body.style.zoom='" + percentage + "%';");
    }
}
```

**Usage:**
```java
JavaScriptUtils jsUtils = new JavaScriptUtils(driver);

jsUtils.scrollToBottom();
jsUtils.clickElement(button);
jsUtils.highlightElement(element);
jsUtils.zoomPage("150");
```

---

## When to Use JavaScript Executor

### ✅ Use JavaScript Executor:
1. Element is hidden but needs interaction
2. ElementClickInterceptedException
3. Scrolling requirements
4. Modifying page/element properties
5. Regular Selenium methods fail
6. Performance-critical operations

### ❌ Avoid JavaScript Executor:
1. When regular Selenium works fine
2. For standard element interactions
3. If explicit waits can solve the issue
4. Breaking application validation logic

---

## Best Practices

### ✅ DO:
1. **Use as last resort**
```java
// Try regular click first
try {
    element.click();
} catch (Exception e) {
    // Use JavaScript as fallback
    js.executeScript("arguments[0].click();", element);
}
```

2. **Cast driver properly**
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
```

3. **Handle return types**
```java
String title = (String) js.executeScript("return document.title;");
Long height = (Long) js.executeScript("return document.body.scrollHeight;");
```

---

### ❌ DON'T:
1. **Don't overuse**
```java
// Bad - JavaScript for everything
js.executeScript("arguments[0].click();", element);

// Good - Use regular methods first
element.click();
```

2. **Don't skip waits**
```java
// Bad
js.executeScript("arguments[0].click();", element);

// Good
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement el = wait.until(ExpectedConditions.elementToBeClickable(By.id("btn")));
js.executeScript("arguments[0].click();", el);
```

---

## 📝 Interview Questions

### Q1: What is JavaScriptExecutor?
**Answer**: Interface to execute JavaScript code in Selenium WebDriver.

### Q2: When to use JavaScriptExecutor?
**Answer**: When regular Selenium methods fail, for hidden elements, scrolling, or modifying properties.

### Q3: How to click using JavaScript?
**Answer**:
```java
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("arguments[0].click();", element);
```

### Q4: How to scroll to bottom?
**Answer**:
```java
js.executeScript("window.scrollTo(0, document.body.scrollHeight);");
```

### Q5: How to scroll to element?
**Answer**:
```java
js.executeScript("arguments[0].scrollIntoView(true);", element);
```

### Q6: How to get page title using JavaScript?
**Answer**:
```java
String title = (String) js.executeScript("return document.title;");
```

### Q7: How to handle hidden elements?
**Answer**:
```java
js.executeScript("arguments[0].style.display='block';", hiddenElement);
```

### Q8: How to refresh page using JavaScript?
**Answer**:
```java
js.executeScript("location.reload();");
```

### Q9: Difference between click() and JavaScript click()?
**Answer**:
- `click()` - Native Selenium, respects visibility
- JavaScript click - Bypasses visibility, clicks hidden elements

### Q10: How to send text using JavaScript?
**Answer**:
```java
js.executeScript("arguments[0].value='text';", element);
```

---

## 🎯 Practice Exercise
1. Scroll to page bottom and top
2. Click hidden element using JavaScript
3. Highlight element before interaction
4. Handle infinite scroll
5. Get page height and scroll position

**Next**: [TestNG Framework](../07-Frameworks/01-TestNG.md)
