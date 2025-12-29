# Selenium Interview Questions - Basics

## Selenium Fundamentals

### Q1: What is Selenium?
**Answer**: Selenium is an open-source test automation framework for web applications. It provides tools to automate web browsers across different platforms.

**Key Points:**
- Open-source and free
- Supports multiple programming languages (Java, Python, C#, Ruby, JavaScript)
- Cross-browser testing (Chrome, Firefox, Safari, Edge)
- Cross-platform support (Windows, macOS, Linux)

---

### Q2: What are the components of Selenium?
**Answer**: 
1. **Selenium WebDriver** - Browser automation API
2. **Selenium IDE** - Record and playback tool
3. **Selenium Grid** - Distributed test execution

---

### Q3: What is Selenium WebDriver?
**Answer**: WebDriver is a web automation framework that directly communicates with web browsers through browser drivers. It provides APIs to interact with web elements and perform browser operations.

**Architecture:**
```
Test Script → WebDriver API → Browser Driver → Browser
```

---

### Q4: Advantages of Selenium?
**Answer**:
✅ Open source and free
✅ Multi-language support
✅ Multi-browser support
✅ Integration with testing frameworks (TestNG, JUnit, pytest)
✅ Parallel execution support
✅ Large community support
✅ Integration with CI/CD tools (Jenkins, Azure DevOps)
✅ Supports Page Object Model

---

### Q5: Limitations of Selenium?
**Answer**:
❌ Only for web applications (not desktop/mobile)
❌ No built-in reporting
❌ Cannot handle CAPTCHA, barcode readers
❌ Cannot handle Windows-based pop-ups
❌ Requires programming knowledge
❌ No official support (community-driven)
❌ Image comparison not supported

---

### Q6: Difference between Selenium 3 and Selenium 4?
**Answer**:

| Feature | Selenium 3 | Selenium 4 |
|---------|-----------|-----------|
| Protocol | JSON Wire Protocol | W3C WebDriver Protocol |
| IDE | Separate installation | Enhanced built-in |
| Relative Locators | Not available | Available |
| New Window/Tab | Complex workaround | Simple API |
| Chrome DevTools | Limited | Full CDP support |
| Documentation | Good | Improved |

**New Features in Selenium 4:**
- Relative locators (above, below, near, etc.)
- New window/tab API
- Chrome DevTools Protocol integration
- Improved Selenium Grid
- Better documentation

---

### Q7: What programming languages does Selenium support?
**Answer**:
- Java
- Python
- C#
- Ruby
- JavaScript (Node.js)
- Kotlin
- Perl

---

### Q8: What browsers does Selenium support?
**Answer**:
- Google Chrome (ChromeDriver)
- Mozilla Firefox (GeckoDriver)
- Microsoft Edge (EdgeDriver)
- Safari (SafariDriver)
- Opera (OperaDriver)
- Internet Explorer (IEDriver - deprecated)

---

## WebDriver Basics

### Q9: What is WebDriver?
**Answer**: WebDriver is an interface in Selenium that defines methods to interact with browsers and web elements.

**Key Methods:**
```java
get(String url)
getTitle()
getCurrentUrl()
getPageSource()
findElement()
findElements()
close()
quit()
```

---

### Q10: What is the difference between driver.close() and driver.quit()?
**Answer**:

| driver.close() | driver.quit() |
|----------------|---------------|
| Closes current window | Closes all windows |
| Session remains active | Terminates session |
| Can still interact with other windows | Cannot interact after quit |
| Single window closure | Complete cleanup |

**Example:**
```java
driver.close();  // Closes only current window
driver.quit();   // Closes all windows and ends session
```

---

### Q11: What is the difference between get() and navigate().to()?
**Answer**:

| get() | navigate().to() |
|-------|----------------|
| Simple navigation | Part of navigation interface |
| Waits for page load | Waits for page load |
| No navigation history | Supports back, forward, refresh |

**Example:**
```java
driver.get("https://www.google.com");

driver.navigate().to("https://www.google.com");
driver.navigate().back();
driver.navigate().forward();
driver.navigate().refresh();
```

---

### Q12: What is the difference between findElement() and findElements()?
**Answer**:

| findElement() | findElements() |
|---------------|----------------|
| Returns single WebElement | Returns List<WebElement> |
| Throws NoSuchElementException | Returns empty list |
| First matching element | All matching elements |

**Example:**
```java
// findElement()
WebElement element = driver.findElement(By.id("username"));

// findElements()
List<WebElement> links = driver.findElements(By.tagName("a"));
System.out.println("Total links: " + links.size());
```

---

### Q13: What is ChromeOptions and why is it used?
**Answer**: ChromeOptions is used to customize Chrome browser behavior:

```java
ChromeOptions options = new ChromeOptions();

// Headless mode
options.addArguments("--headless");

// Disable notifications
options.addArguments("--disable-notifications");

// Maximize window
options.addArguments("--start-maximized");

// Incognito mode
options.addArguments("--incognito");

// Disable extensions
options.addArguments("--disable-extensions");

WebDriver driver = new ChromeDriver(options);
```

---

### Q14: What is headless browser testing?
**Answer**: Headless testing runs browsers without GUI (graphical user interface).

**Advantages:**
- Faster execution
- Less resource consumption
- Suitable for CI/CD pipelines
- Can run on servers without display

**Example:**
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
WebDriver driver = new ChromeDriver(options);
```

---

### Q15: How to maximize browser window?
**Answer**:
```java
// Maximize
driver.manage().window().maximize();

// Fullscreen
driver.manage().window().fullscreen();

// Set specific size
driver.manage().window().setSize(new Dimension(1920, 1080));

// Get current size
Dimension size = driver.manage().window().getSize();
```

---

## Locators

### Q16: What are locators in Selenium?
**Answer**: Locators are used to identify and locate web elements on a webpage.

**8 Types of Locators:**
1. ID
2. Name
3. Class Name
4. Tag Name
5. Link Text
6. Partial Link Text
7. CSS Selector
8. XPath

---

### Q17: Which locator is fastest and why?
**Answer**: **ID locator** is fastest because:
- Browsers have native getElementById() method
- Direct DOM access
- No traversal required
- Unique identifier

---

### Q18: Difference between Absolute and Relative XPath?
**Answer**:

| Absolute XPath | Relative XPath |
|----------------|----------------|
| Starts with / | Starts with // |
| From root (html) | From anywhere |
| /html/body/div/input | //input[@id='user'] |
| Fragile, breaks easily | Robust |
| Long expression | Short expression |
| NOT recommended | RECOMMENDED |

---

### Q19: Difference between CSS Selector and XPath?
**Answer**:

| CSS Selector | XPath |
|-------------|-------|
| Faster | Slower |
| Forward direction only | Both directions |
| Cannot traverse to parent | Can traverse to parent |
| Simpler syntax | More complex |
| Limited text matching | Better text support |

**When to use:**
- **CSS**: Performance-critical, simple locators
- **XPath**: Need parent traversal, complex conditions

---

### Q20: What are Relative Locators in Selenium 4?
**Answer**: Relative locators (Friendly Locators) locate elements based on their position relative to other elements.

**Types:**
```java
// Above
driver.findElement(with(By.tagName("input")).above(passwordField));

// Below
driver.findElement(with(By.tagName("button")).below(usernameField));

// To left of
driver.findElement(with(By.tagName("label")).toLeftOf(inputField));

// To right of
driver.findElement(with(By.tagName("span")).toRightOf(labelField));

// Near (within 50 pixels)
driver.findElement(with(By.tagName("input")).near(submitButton));
```

---

## WebElement Operations

### Q21: What is WebElement?
**Answer**: WebElement represents an HTML element on a webpage. It provides methods to interact with elements.

**Common Methods:**
```java
sendKeys(String)     // Enter text
click()              // Click element
clear()              // Clear text field
getText()            // Get visible text
getAttribute(String) // Get attribute value
isDisplayed()        // Check if visible
isEnabled()          // Check if enabled
isSelected()         // Check if selected (checkbox/radio)
submit()             // Submit form
```

---

### Q22: Difference between getText() and getAttribute()?
**Answer**:

| getText() | getAttribute() |
|-----------|----------------|
| Returns visible text | Returns attribute value |
| text property | Any attribute |
| User-visible content | HTML attribute value |

**Example:**
```html
<input type="text" value="Hello" placeholder="Enter name">
```
```java
element.getText()              // Returns: "" (empty)
element.getAttribute("value")  // Returns: "Hello"
element.getAttribute("placeholder") // Returns: "Enter name"
```

---

### Q23: How to check if an element is displayed/enabled/selected?
**Answer**:
```java
// Check if element is visible
boolean isVisible = element.isDisplayed();

// Check if element is enabled
boolean isEnabled = element.isEnabled();

// Check if checkbox/radio is selected
boolean isSelected = element.isSelected();

// Combined check
if (element.isDisplayed() && element.isEnabled()) {
    element.click();
}
```

---

### Q24: How to handle dropdowns in Selenium?
**Answer**: Use **Select** class for `<select>` dropdowns:

```java
Select dropdown = new Select(driver.findElement(By.id("country")));

// Select by visible text
dropdown.selectByVisibleText("India");

// Select by value
dropdown.selectByValue("IND");

// Select by index
dropdown.selectByIndex(2);

// Get selected option
String selected = dropdown.getFirstSelectedOption().getText();

// Get all options
List<WebElement> options = dropdown.getOptions();

// Check if multi-select
boolean isMultiple = dropdown.isMultiple();
```

---

### Q25: How to handle checkboxes and radio buttons?
**Answer**:
```java
WebElement checkbox = driver.findElement(By.id("terms"));

// Check if selected
if (!checkbox.isSelected()) {
    checkbox.click();  // Select checkbox
}

// Uncheck
if (checkbox.isSelected()) {
    checkbox.click();  // Deselect checkbox
}

// Radio button
WebElement radio = driver.findElement(By.id("male"));
radio.click();  // Select radio button
```

---

### Q26: How to upload a file?
**Answer**:
```java
// For <input type="file">
WebElement uploadElement = driver.findElement(By.id("fileUpload"));
uploadElement.sendKeys("C:\\path\\to\\file.txt");

// Absolute path required
String filePath = System.getProperty("user.dir") + "\\testfile.pdf";
uploadElement.sendKeys(filePath);
```

---

### Q27: How to get all links from a webpage?
**Answer**:
```java
List<WebElement> links = driver.findElements(By.tagName("a"));

System.out.println("Total links: " + links.size());

for (WebElement link : links) {
    String url = link.getAttribute("href");
    String text = link.getText();
    System.out.println(text + " -> " + url);
}
```

---

### Q28: How to perform mouse hover?
**Answer**:
```java
Actions actions = new Actions(driver);
WebElement element = driver.findElement(By.id("menu"));

actions.moveToElement(element).perform();
```

---

### Q29: How to perform right-click?
**Answer**:
```java
Actions actions = new Actions(driver);
WebElement element = driver.findElement(By.id("item"));

actions.contextClick(element).perform();
```

---

### Q30: How to perform double-click?
**Answer**:
```java
Actions actions = new Actions(driver);
WebElement element = driver.findElement(By.id("button"));

actions.doubleClick(element).perform();
```

---

## 🎯 Key Takeaways
- Understand Selenium components and architecture
- Master locator strategies
- Know WebDriver vs WebElement
- Practice with code examples
- Focus on differences between similar concepts

**Next**: [Interview Questions - Intermediate](02-Intermediate-QA.md)
