# Locator Strategies in Selenium

## What are Locators?
Locators are used to identify and locate web elements on a web page. Selenium provides various strategies to locate elements efficiently.

## Types of Locators

### 1. ID Locator
Most preferred and fastest locator. IDs should be unique on a page.

**HTML:**
```html
<input id="username" type="text" name="user">
```

**Java:**
```java
WebElement element = driver.findElement(By.id("username"));
```

**Python:**
```python
element = driver.find_element(By.ID, "username")
```

---

### 2. Name Locator
Locates element by the 'name' attribute.

**HTML:**
```html
<input type="text" name="email" id="userEmail">
```

**Java:**
```java
WebElement element = driver.findElement(By.name("email"));
```

**Python:**
```python
element = driver.find_element(By.NAME, "email")
```

---

### 3. Class Name Locator
Locates element by CSS class name.

**HTML:**
```html
<button class="btn-primary">Submit</button>
```

**Java:**
```java
WebElement element = driver.findElement(By.className("btn-primary"));
```

**Python:**
```python
element = driver.find_element(By.CLASS_NAME, "btn-primary")
```

⚠️ **Note**: Cannot use compound class names. For `class="btn btn-primary"`, use CSS selector instead.

---

### 4. Tag Name Locator
Locates element by HTML tag name.

**HTML:**
```html
<h1>Welcome to Selenium</h1>
```

**Java:**
```java
WebElement element = driver.findElement(By.tagName("h1"));
```

**Python:**
```python
element = driver.find_element(By.TAG_NAME, "h1")
```

---

### 5. Link Text Locator
For anchor tags (`<a>`) - exact text match.

**HTML:**
```html
<a href="/login">Login Here</a>
```

**Java:**
```java
WebElement element = driver.findElement(By.linkText("Login Here"));
```

**Python:**
```python
element = driver.find_element(By.LINK_TEXT, "Login Here")
```

---

### 6. Partial Link Text Locator
For anchor tags - partial text match.

**HTML:**
```html
<a href="/register">Click here to Register Now</a>
```

**Java:**
```java
WebElement element = driver.findElement(By.partialLinkText("Register"));
```

**Python:**
```python
element = driver.find_element(By.PARTIAL_LINK_TEXT, "Register")
```

---

### 7. CSS Selector
Powerful and faster than XPath. Uses CSS syntax.

**Basic Syntax:**
```css
tagname[attribute='value']
```

**Examples:**

**Java:**
```java
// ID
driver.findElement(By.cssSelector("#username"));
driver.findElement(By.cssSelector("input#username"));

// Class
driver.findElement(By.cssSelector(".btn-primary"));
driver.findElement(By.cssSelector("button.btn-primary"));

// Attribute
driver.findElement(By.cssSelector("input[name='email']"));
driver.findElement(By.cssSelector("input[type='password']"));

// Multiple attributes
driver.findElement(By.cssSelector("input[name='email'][type='text']"));

// Contains
driver.findElement(By.cssSelector("input[id*='user']")); // contains
driver.findElement(By.cssSelector("input[id^='user']")); // starts with
driver.findElement(By.cssSelector("input[id$='name']")); // ends with

// Child
driver.findElement(By.cssSelector("div > input"));
driver.findElement(By.cssSelector("form input"));

// nth-child
driver.findElement(By.cssSelector("li:nth-child(2)"));
driver.findElement(By.cssSelector("li:first-child"));
driver.findElement(By.cssSelector("li:last-child"));
```

**Python:**
```python
# ID
driver.find_element(By.CSS_SELECTOR, "#username")

# Class
driver.find_element(By.CSS_SELECTOR, ".btn-primary")

# Attribute
driver.find_element(By.CSS_SELECTOR, "input[name='email']")

# Contains
driver.find_element(By.CSS_SELECTOR, "input[id*='user']")
```

---

### 8. XPath
Most flexible but slower than CSS. Can traverse up and down the DOM.

**Basic Syntax:**
```xpath
//tagname[@attribute='value']
```

**See detailed XPath tutorial:** [XPath in Depth](02-XPath.md)

---

## Finding Multiple Elements

### Java
```java
// Find all links
List<WebElement> links = driver.findElements(By.tagName("a"));
System.out.println("Total links: " + links.size());

// Iterate through elements
for (WebElement link : links) {
    System.out.println(link.getText());
}

// Find all elements with specific class
List<WebElement> buttons = driver.findElements(By.className("btn"));
```

### Python
```python
# Find all links
links = driver.find_elements(By.TAG_NAME, "a")
print(f"Total links: {len(links)}")

# Iterate through elements
for link in links:
    print(link.text)

# Find all elements with specific class
buttons = driver.find_elements(By.CLASS_NAME, "btn")
```

---

## Locator Best Practices

### Priority Order (Recommended)
1. **ID** - Fastest and most reliable
2. **Name** - Good if unique
3. **CSS Selector** - Fast and flexible
4. **XPath** - Use when others don't work
5. **Link Text / Partial Link Text** - Only for links
6. **Class Name** - Use with caution
7. **Tag Name** - Last resort

### Guidelines
✅ **DO:**
- Use ID when available and unique
- Use CSS selectors for better performance
- Create reusable locator strategies
- Use relative locators (Selenium 4)
- Keep locators simple and maintainable

❌ **DON'T:**
- Rely on generated IDs (dynamic IDs)
- Use absolute XPath
- Use very long complex locators
- Use indexes unless necessary
- Hardcode locators in test scripts

---

## Handling Dynamic Elements

### 1. Dynamic IDs
**HTML:**
```html
<input id="user_12345" type="text">
```

**Solution - Partial match:**
```java
// CSS
driver.findElement(By.cssSelector("input[id^='user_']"));

// XPath
driver.findElement(By.xpath("//input[starts-with(@id, 'user_')]"));
```

### 2. Elements with Multiple Classes
**HTML:**
```html
<button class="btn btn-primary btn-large">Submit</button>
```

**Solution:**
```java
// CSS
driver.findElement(By.cssSelector("button.btn.btn-primary"));

// XPath
driver.findElement(By.xpath("//button[contains(@class, 'btn-primary')]"));
```

---

## Relative Locators (Selenium 4)

New feature in Selenium 4 to locate elements relative to other elements.

**Java:**
```java
import static org.openqa.selenium.support.locators.RelativeLocator.with;

// Above
WebElement element = driver.findElement(with(By.tagName("input"))
    .above(passwordField));

// Below
WebElement element = driver.findElement(with(By.tagName("button"))
    .below(submitButton));

// To left of
WebElement element = driver.findElement(with(By.tagName("label"))
    .toLeftOf(inputField));

// To right of
WebElement element = driver.findElement(with(By.tagName("span"))
    .toRightOf(labelField));

// Near (within 50 pixels)
WebElement element = driver.findElement(with(By.tagName("input"))
    .near(submitButton));
```

**Python:**
```python
from selenium.webdriver.support.relative_locator import locate_with

# Above
element = driver.find_element(locate_with(By.TAG_NAME, "input")
    .above(password_field))

# Below
element = driver.find_element(locate_with(By.TAG_NAME, "button")
    .below(submit_button))

# To left of
element = driver.find_element(locate_with(By.TAG_NAME, "label")
    .to_left_of(input_field))

# To right of
element = driver.find_element(locate_with(By.TAG_NAME, "span")
    .to_right_of(label_field))
```

---

## 📝 Interview Questions

### Q1: What are the different types of locators in Selenium?
**Answer**: Selenium provides 8 types of locators:
1. ID
2. Name
3. Class Name
4. Tag Name
5. Link Text
6. Partial Link Text
7. CSS Selector
8. XPath

### Q2: Which locator is fastest and why?
**Answer**: ID locator is the fastest because:
- Browsers have native support for getElementById()
- Direct DOM access
- No traversal required
- Unique identifier

### Q3: Difference between findElement() and findElements()?
**Answer**:
| findElement() | findElements() |
|---------------|----------------|
| Returns single WebElement | Returns List<WebElement> |
| Throws NoSuchElementException if not found | Returns empty list if not found |
| Finds first matching element | Finds all matching elements |

### Q4: What is the difference between CSS Selector and XPath?
**Answer**:
| Feature | CSS Selector | XPath |
|---------|-------------|-------|
| Performance | Faster | Slower |
| Direction | Forward only | Both directions |
| Text matching | Limited | Better support |
| Complexity | Simpler syntax | More complex |
| Browser support | Better | Good |

### Q5: How to handle dynamic elements?
**Answer**:
1. Use partial matching (contains, starts-with, ends-with)
2. Use relative locators
3. Use multiple attributes
4. Implement explicit waits
5. Use parent-child relationships

### Q6: What are Relative Locators in Selenium 4?
**Answer**: Relative locators (Friendly Locators) help locate elements based on their position relative to other elements:
- above()
- below()
- toLeftOf()
- toRightOf()
- near()

### Q7: How to locate an element with multiple classes?
**Answer**:
```java
// CSS - use dot notation
By.cssSelector(".class1.class2.class3")

// XPath - use contains
By.xpath("//div[contains(@class, 'class1') and contains(@class, 'class2')]")
```

### Q8: What happens when locator finds multiple elements?
**Answer**: 
- findElement() returns the first matching element
- findElements() returns all matching elements as a list
- Best practice: Make locators specific enough to find unique elements

---

## 🎯 Practice Exercise
1. Open a website and identify elements using all 8 locator types
2. Write a script to count all links on a page
3. Find all images and print their src attributes
4. Use relative locators to find elements
5. Create a utility method to handle dynamic locators

**Next**: [XPath in Depth](02-XPath.md)
