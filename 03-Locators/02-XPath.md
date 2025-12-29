# XPath in Depth

## What is XPath?
XPath (XML Path Language) is a query language for selecting nodes from an XML/HTML document. It's the most flexible locator in Selenium.

## XPath Syntax

### Basic Structure
```xpath
//tagname[@attribute='value']
```

### Components
- `//` - Select nodes anywhere in the document
- `/` - Select direct child
- `tagname` - HTML tag name
- `@` - Select attribute
- `attribute` - Attribute name
- `value` - Attribute value

---

## Types of XPath

### 1. Absolute XPath
Starts from the root node (html). **NOT RECOMMENDED**.

```xpath
/html/body/div[1]/div[2]/form/input[1]
```

**Problems:**
- Breaks easily with HTML changes
- Long and difficult to maintain
- Performance issues

### 2. Relative XPath
Starts from any element. **RECOMMENDED**.

```xpath
//input[@id='username']
```

**Advantages:**
- Flexible and maintainable
- Shorter syntax
- Less prone to breakage

---

## XPath Axes

### 1. Basic XPath

#### By Attribute
```xpath
//input[@id='username']
//input[@name='email']
//button[@type='submit']
```

#### By Tag Name
```xpath
//input
//button
//div
```

#### By Text
```xpath
//a[text()='Login']
//button[text()='Submit']
//h1[text()='Welcome']
```

---

### 2. XPath with AND / OR

**AND Operator:**
```xpath
//input[@type='text' and @name='username']
//button[@class='btn' and @type='submit']
```

**OR Operator:**
```xpath
//input[@type='text' or @type='email']
//button[@id='submit' or @name='submitBtn']
```

**Combined:**
```xpath
//input[@type='text' and (@name='username' or @id='user')]
```

---

### 3. XPath Functions

#### contains()
Partial match of attribute value.

```xpath
// ID contains 'user'
//input[contains(@id, 'user')]

// Class contains 'btn'
//button[contains(@class, 'btn')]

// Text contains 'Login'
//a[contains(text(), 'Login')]

// Placeholder contains 'Enter'
//input[contains(@placeholder, 'Enter')]
```

**Example:**
```html
<input id="user_12345" type="text">
```
```xpath
//input[contains(@id, 'user_')]
```

---

#### starts-with()
Match elements where attribute starts with specific value.

```xpath
//input[starts-with(@id, 'user_')]
//div[starts-with(@class, 'container')]
//a[starts-with(text(), 'Click')]
```

**Example:**
```html
<div id="message_error_123">Error</div>
```
```xpath
//div[starts-with(@id, 'message_')]
```

---

#### ends-with() [XPath 2.0]
Not supported in all browsers. Use contains() alternative.

**Alternative:**
```xpath
// Instead of ends-with, use substring
//input[substring(@id, string-length(@id) - 3) = 'name']
```

---

#### text()
Exact text match.

```xpath
//a[text()='Login']
//button[text()='Submit Form']
//span[text()='Welcome']
```

**Partial text:**
```xpath
//a[contains(text(), 'Login')]
```

---

#### normalize-space()
Removes extra spaces from text.

```xpath
//button[normalize-space()='Submit']
//a[normalize-space(text())='Click Here']
```

**Example:**
```html
<button>  Submit  </button>
```
```xpath
//button[normalize-space()='Submit']
```

---

### 4. XPath Axes Methods

#### parent
Select parent of current node.

```xpath
//input[@id='username']/parent::div
//button[@id='submit']/parent::form
```

**Java Example:**
```java
WebElement parent = driver.findElement(
    By.xpath("//input[@id='username']/parent::div"));
```

---

#### child
Select children of current node.

```xpath
//div[@id='container']/child::input
//form/child::button
```

**All children:**
```xpath
//div[@id='container']/child::*
```

---

#### ancestor
Select all ancestors (parent, grandparent, etc.).

```xpath
//input[@id='username']/ancestor::form
//button/ancestor::div[@class='container']
```

**Specific ancestor:**
```xpath
//input/ancestor::div[2]  // 2nd ancestor div
```

---

#### descendant
Select all descendants (children, grandchildren, etc.).

```xpath
//form[@id='loginForm']/descendant::input
//div[@class='container']/descendant::button
```

---

#### following
Select all nodes after current node.

```xpath
//label[@for='username']/following::input[1]
```

---

#### following-sibling
Select siblings after current node.

```xpath
//label[@for='username']/following-sibling::input
//div[@id='first']/following-sibling::div[1]
```

**Example:**
```html
<label for="username">Username:</label>
<input id="username" type="text">
```
```xpath
//label[@for='username']/following-sibling::input
```

---

#### preceding
Select all nodes before current node.

```xpath
//input[@id='submit']/preceding::input
```

---

#### preceding-sibling
Select siblings before current node.

```xpath
//input[@id='password']/preceding-sibling::input
```

---

### 5. XPath Indexing

#### Select by Index
```xpath
//input[1]                    // First input
//button[2]                   // Second button
(//input)[1]                  // First input in entire document
(//div[@class='item'])[3]    // Third div with class 'item'
```

**Last element:**
```xpath
//input[last()]
//button[last()]
(//div[@class='item'])[last()]
```

**Last - 1:**
```xpath
//input[last()-1]
```

---

### 6. Multiple Attributes

```xpath
//input[@type='text' and @name='username' and @class='form-control']
//button[@type='submit' and contains(@class, 'btn')]
```

---

## XPath for Complex Scenarios

### 1. Dynamic Elements

**Dynamic ID:**
```html
<input id="username_12345" type="text">
```
```xpath
//input[contains(@id, 'username')]
//input[starts-with(@id, 'username_')]
```

---

### 2. Elements with Same Attributes

```html
<input type="text" name="firstname">
<input type="text" name="lastname">
<input type="text" name="email">
```

```xpath
// Second text input
(//input[@type='text'])[2]

// By parent structure
//div[@id='personal']/input[@type='text']
```

---

### 3. Locating by Visible Text

```xpath
//button[text()='Login']
//a[contains(text(), 'Click here')]
//span[normalize-space()='Welcome']
```

---

### 4. Parent-Child Relationship

**Direct child:**
```xpath
//form/input
//div[@class='container']/button
```

**Any descendant:**
```xpath
//form//input
//div[@class='container']//button
```

---

### 5. Sibling Navigation

**Next sibling:**
```xpath
//label[@for='username']/following-sibling::input[1]
```

**Previous sibling:**
```xpath
//input[@id='password']/preceding-sibling::label[1]
```

---

## XPath Best Practices

### ✅ DO:
- Use relative XPath
- Use unique attributes
- Keep XPath simple and readable
- Use contains() for dynamic elements
- Use axes methods when needed
- Test XPath in browser console: `$x("//your/xpath")`

### ❌ DON'T:
- Use absolute XPath
- Rely solely on index
- Create very long complex XPath
- Use generated XPath from browser tools
- Ignore performance implications

---

## XPath Testing in Browser

### Chrome DevTools
```javascript
// Find elements
$x("//input[@type='text']")

// Count elements
$x("//input[@type='text']").length

// Get first element
$x("//input[@type='text']")[0]
```

### Firefox Console
```javascript
$x("//input[@type='text']")
```

---

## Complete Examples

### Java
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import java.util.List;

public class XPathExamples {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        driver.get("https://example.com/login");
        
        // Basic XPath
        WebElement username = driver.findElement(
            By.xpath("//input[@id='username']"));
        
        // XPath with contains
        WebElement email = driver.findElement(
            By.xpath("//input[contains(@name, 'email')]"));
        
        // XPath with text
        WebElement loginBtn = driver.findElement(
            By.xpath("//button[text()='Login']"));
        
        // XPath with AND
        WebElement password = driver.findElement(
            By.xpath("//input[@type='password' and @name='pwd']"));
        
        // XPath with index
        WebElement secondInput = driver.findElement(
            By.xpath("(//input[@type='text'])[2]"));
        
        // XPath with parent
        WebElement parentDiv = driver.findElement(
            By.xpath("//input[@id='username']/parent::div"));
        
        // XPath with following-sibling
        WebElement nextElement = driver.findElement(
            By.xpath("//label[@for='username']/following-sibling::input"));
        
        // Multiple elements
        List<WebElement> allInputs = driver.findElements(
            By.xpath("//input"));
        
        System.out.println("Total inputs: " + allInputs.size());
        
        driver.quit();
    }
}
```

### Python
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com/login")

# Basic XPath
username = driver.find_element(By.XPATH, "//input[@id='username']")

# XPath with contains
email = driver.find_element(By.XPATH, "//input[contains(@name, 'email')]")

# XPath with text
login_btn = driver.find_element(By.XPATH, "//button[text()='Login']")

# XPath with AND
password = driver.find_element(
    By.XPATH, "//input[@type='password' and @name='pwd']")

# XPath with index
second_input = driver.find_element(By.XPATH, "(//input[@type='text'])[2]")

# XPath with parent
parent_div = driver.find_element(
    By.XPATH, "//input[@id='username']/parent::div")

# Multiple elements
all_inputs = driver.find_elements(By.XPATH, "//input")
print(f"Total inputs: {len(all_inputs)}")

driver.quit()
```

---

## 📝 Interview Questions

### Q1: What is the difference between Absolute and Relative XPath?
**Answer**:
| Absolute XPath | Relative XPath |
|----------------|----------------|
| Starts with / | Starts with // |
| From root node | From anywhere |
| /html/body/div/input | //input[@id='user'] |
| Fragile | Robust |
| Long | Short |
| Not recommended | Recommended |

### Q2: How to handle dynamic IDs in XPath?
**Answer**: Use contains() or starts-with() functions:
```xpath
//input[contains(@id, 'username')]
//input[starts-with(@id, 'user_')]
```

### Q3: Difference between "/" and "//" in XPath?
**Answer**:
- `/` - Selects immediate child
- `//` - Selects descendants at any level

Example:
```xpath
//form/input        // Direct child input of form
//form//input       // Any descendant input of form
```

### Q4: How to locate an element by text using XPath?
**Answer**:
```xpath
//button[text()='Login']              // Exact match
//button[contains(text(), 'Login')]   // Partial match
//button[normalize-space()='Login']   // Ignoring spaces
```

### Q5: How to select parent element using XPath?
**Answer**:
```xpath
//input[@id='username']/parent::div
//button[@id='submit']/..              // .. also means parent
```

### Q6: What are XPath axes?
**Answer**: XPath axes are methods to locate elements relative to current node:
- parent - parent element
- child - children elements
- ancestor - all ancestors
- descendant - all descendants
- following - all following nodes
- preceding - all preceding nodes
- following-sibling - next siblings
- preceding-sibling - previous siblings

### Q7: How to select nth element using XPath?
**Answer**:
```xpath
(//input[@type='text'])[2]    // 2nd text input
//input[3]                      // 3rd input
//button[last()]                // Last button
//input[last()-1]               // Second to last
```

### Q8: How to use multiple conditions in XPath?
**Answer**:
```xpath
// AND
//input[@type='text' and @name='username']

// OR
//input[@type='text' or @type='email']

// Combined
//input[@type='text' and (@name='user' or @id='username')]
```

---

## 🎯 Practice Exercise
1. Write XPath for a username field using 5 different methods
2. Locate an element using parent and child axes
3. Find all links on a page using XPath
4. Write XPath to find the 3rd table row
5. Create XPath for dynamic elements with changing IDs
6. Use following-sibling to locate next element

**Next**: [CSS Selectors](03-CSS-Selectors.md)
