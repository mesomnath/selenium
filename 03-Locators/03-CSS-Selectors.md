# CSS Selectors in Selenium

## What are CSS Selectors?
CSS (Cascading Style Sheets) Selectors are patterns used to select and style HTML elements. In Selenium, CSS selectors provide a fast and powerful way to locate web elements.

## Why Use CSS Selectors?
✅ **Faster than XPath** (especially in older browsers)
✅ **Simpler syntax** than XPath
✅ **Better browser support**
✅ **More readable** for simple locators
❌ **Cannot traverse backwards** (parent/ancestor)
❌ **Limited text matching** compared to XPath

---

## Basic CSS Selector Syntax

### 1. By Tag Name
```css
tagname
```

**Example:**
```java
driver.findElement(By.cssSelector("input"));
driver.findElement(By.cssSelector("button"));
driver.findElement(By.cssSelector("div"));
```

---

### 2. By ID
```css
#id
tagname#id
```

**HTML:**
```html
<input id="username" type="text">
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("#username"));
driver.findElement(By.cssSelector("input#username"));
```

**Note:** `#` symbol represents ID

---

### 3. By Class Name
```css
.classname
tagname.classname
```

**HTML:**
```html
<button class="btn-primary">Submit</button>
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector(".btn-primary"));
driver.findElement(By.cssSelector("button.btn-primary"));
```

**Note:** `.` symbol represents class

---

### 4. Multiple Classes
```css
.class1.class2.class3
```

**HTML:**
```html
<div class="container main-content active">Text</div>
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector(".container.main-content.active"));
driver.findElement(By.cssSelector("div.container.main-content"));
```

**Note:** No spaces between class names

---

## Attribute Selectors

### 1. Exact Match
```css
tagname[attribute='value']
```

**Examples:**
```java
// By name attribute
driver.findElement(By.cssSelector("input[name='email']"));

// By type attribute
driver.findElement(By.cssSelector("input[type='password']"));

// By placeholder
driver.findElement(By.cssSelector("input[placeholder='Enter your name']"));
```

---

### 2. Multiple Attributes
```css
tagname[attr1='value1'][attr2='value2']
```

**Example:**
```java
driver.findElement(By.cssSelector("input[name='username'][type='text']"));
driver.findElement(By.cssSelector("button[type='submit'][class='btn']"));
```

---

### 3. Contains (*=)
Matches if attribute contains the specified value.

```css
tagname[attribute*='value']
```

**HTML:**
```html
<input id="user_12345" type="text">
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("input[id*='user']"));
driver.findElement(By.cssSelector("input[id*='123']"));
```

---

### 4. Starts With (^=)
Matches if attribute starts with the specified value.

```css
tagname[attribute^='value']
```

**HTML:**
```html
<div id="message_error">Error occurred</div>
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("div[id^='message']"));
driver.findElement(By.cssSelector("div[id^='message_']"));
```

---

### 5. Ends With ($=)
Matches if attribute ends with the specified value.

```css
tagname[attribute$='value']
```

**HTML:**
```html
<input id="email_input" type="email">
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("input[id$='input']"));
driver.findElement(By.cssSelector("input[type$='mail']"));
```

---

## Hierarchy and Combinators

### 1. Descendant (Space)
Selects all descendants.

```css
parent descendant
```

**HTML:**
```html
<div class="container">
    <form>
        <input id="username">
    </form>
</div>
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("div.container input"));
driver.findElement(By.cssSelector("form input"));
```

---

### 2. Direct Child (>)
Selects direct children only.

```css
parent > child
```

**HTML:**
```html
<div id="parent">
    <span>Child</span>
    <div>
        <span>Grandchild</span>
    </div>
</div>
```

**CSS Selector:**
```java
// Selects only direct child span
driver.findElement(By.cssSelector("div#parent > span"));

// Won't select grandchild
driver.findElement(By.cssSelector("form > input"));
```

---

### 3. Adjacent Sibling (+)
Selects immediate next sibling.

```css
element1 + element2
```

**HTML:**
```html
<label for="username">Username:</label>
<input id="username" type="text">
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("label + input"));
```

---

### 4. General Sibling (~)
Selects all siblings after the element.

```css
element1 ~ element2
```

**HTML:**
```html
<h2>Title</h2>
<p>Paragraph 1</p>
<p>Paragraph 2</p>
<p>Paragraph 3</p>
```

**CSS Selector:**
```java
driver.findElement(By.cssSelector("h2 ~ p"));  // All p after h2
```

---

## Pseudo-Classes

### 1. :first-child
Selects first child element.

```css
tagname:first-child
parent > tagname:first-child
```

**Example:**
```java
driver.findElement(By.cssSelector("li:first-child"));
driver.findElement(By.cssSelector("ul > li:first-child"));
```

---

### 2. :last-child
Selects last child element.

```css
tagname:last-child
```

**Example:**
```java
driver.findElement(By.cssSelector("li:last-child"));
driver.findElement(By.cssSelector("tr:last-child"));
```

---

### 3. :nth-child(n)
Selects nth child element.

```css
tagname:nth-child(n)
```

**Examples:**
```java
// 3rd child
driver.findElement(By.cssSelector("li:nth-child(3)"));

// 2nd row
driver.findElement(By.cssSelector("tr:nth-child(2)"));

// Even children
driver.findElement(By.cssSelector("tr:nth-child(even)"));

// Odd children
driver.findElement(By.cssSelector("tr:nth-child(odd)"));

// Every 3rd child
driver.findElement(By.cssSelector("li:nth-child(3n)"));
```

---

### 4. :nth-of-type(n)
Selects nth element of its type.

```css
tagname:nth-of-type(n)
```

**Example:**
```java
driver.findElement(By.cssSelector("p:nth-of-type(2)"));
driver.findElement(By.cssSelector("div:nth-of-type(3)"));
```

---

### 5. :not()
Selects elements that don't match the selector.

```css
tagname:not(selector)
```

**Example:**
```java
// All inputs except password
driver.findElement(By.cssSelector("input:not([type='password'])"));

// All divs except with class 'hidden'
driver.findElement(By.cssSelector("div:not(.hidden)"));
```

---

## Advanced CSS Selectors

### 1. Combining Multiple Conditions
```java
// ID and class
driver.findElement(By.cssSelector("#login.active"));

// Tag, ID, and attribute
driver.findElement(By.cssSelector("input#username[type='text']"));

// Class and attribute
driver.findElement(By.cssSelector(".form-control[name='email']"));
```

---

### 2. Complex Selectors
```java
// Descendant with multiple conditions
driver.findElement(By.cssSelector("div.container form input[type='text']"));

// Direct child with class and pseudo-class
driver.findElement(By.cssSelector("ul.menu > li:first-child"));

// Sibling with attribute
driver.findElement(By.cssSelector("label[for='email'] + input[type='email']"));
```

---

## CSS Selector Cheat Sheet

| Pattern | Description | Example |
|---------|-------------|---------|
| `tagname` | Tag name | `input`, `button`, `div` |
| `#id` | ID | `#username`, `input#login` |
| `.class` | Class | `.btn`, `button.btn-primary` |
| `[attr='value']` | Attribute | `input[name='email']` |
| `[attr*='value']` | Contains | `input[id*='user']` |
| `[attr^='value']` | Starts with | `div[id^='message']` |
| `[attr$='value']` | Ends with | `input[id$='name']` |
| `parent child` | Descendant | `div input` |
| `parent > child` | Direct child | `form > input` |
| `elem1 + elem2` | Adjacent sibling | `label + input` |
| `elem1 ~ elem2` | General sibling | `h2 ~ p` |
| `:first-child` | First child | `li:first-child` |
| `:last-child` | Last child | `li:last-child` |
| `:nth-child(n)` | Nth child | `tr:nth-child(2)` |
| `:not(selector)` | Negation | `input:not([type='hidden'])` |

---

## Complete Examples

### Java Example
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import java.util.List;

public class CssSelectorExamples {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        driver.get("https://example.com");
        
        // By ID
        WebElement usernameById = driver.findElement(By.cssSelector("#username"));
        
        // By class
        WebElement submitBtn = driver.findElement(By.cssSelector(".btn-submit"));
        
        // By attribute
        WebElement emailInput = driver.findElement(
            By.cssSelector("input[name='email']"));
        
        // Contains
        WebElement dynamicElement = driver.findElement(
            By.cssSelector("div[id*='dynamic']"));
        
        // Starts with
        WebElement messageDiv = driver.findElement(
            By.cssSelector("div[id^='message']"));
        
        // Ends with
        WebElement inputField = driver.findElement(
            By.cssSelector("input[id$='input']"));
        
        // Direct child
        WebElement firstInput = driver.findElement(
            By.cssSelector("form > input"));
        
        // Nth child
        WebElement thirdItem = driver.findElement(
            By.cssSelector("li:nth-child(3)"));
        
        // Multiple classes
        WebElement activeButton = driver.findElement(
            By.cssSelector(".btn.btn-primary.active"));
        
        // Complex selector
        WebElement complexElement = driver.findElement(
            By.cssSelector("div.container form input[type='text']:first-child"));
        
        // Find all links
        List<WebElement> allLinks = driver.findElements(
            By.cssSelector("a"));
        
        // Find all inputs in form
        List<WebElement> formInputs = driver.findElements(
            By.cssSelector("form input"));
        
        driver.quit();
    }
}
```

### Python Example
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com")

# By ID
username = driver.find_element(By.CSS_SELECTOR, "#username")

# By class
submit_btn = driver.find_element(By.CSS_SELECTOR, ".btn-submit")

# By attribute
email_input = driver.find_element(By.CSS_SELECTOR, "input[name='email']")

# Contains
dynamic_element = driver.find_element(By.CSS_SELECTOR, "div[id*='dynamic']")

# Starts with
message_div = driver.find_element(By.CSS_SELECTOR, "div[id^='message']")

# Ends with
input_field = driver.find_element(By.CSS_SELECTOR, "input[id$='input']")

# Direct child
first_input = driver.find_element(By.CSS_SELECTOR, "form > input")

# Nth child
third_item = driver.find_element(By.CSS_SELECTOR, "li:nth-child(3)")

# Multiple classes
active_button = driver.find_element(By.CSS_SELECTOR, ".btn.btn-primary.active")

# Find all links
all_links = driver.find_elements(By.CSS_SELECTOR, "a")

driver.quit()
```

---

## CSS vs XPath Comparison

| Feature | CSS Selector | XPath |
|---------|-------------|-------|
| Performance | Faster | Slower |
| Syntax | Simpler | More complex |
| Parent navigation | Not possible | Possible |
| Text matching | Limited | Excellent |
| Browser support | Better | Good |
| Learning curve | Easier | Steeper |

**When to use CSS:**
- Performance is critical
- Simple locators
- Forward navigation only

**When to use XPath:**
- Need to navigate to parent
- Complex text matching
- Sibling navigation

---

## 📝 Interview Questions

### Q1: What is CSS Selector?
**Answer**: CSS Selector is a pattern used to select HTML elements based on tag, ID, class, attributes, and hierarchy. Faster than XPath but cannot traverse backwards.

### Q2: CSS Selector vs XPath - Which is better?
**Answer**: 
- **CSS**: Faster, simpler syntax, better for forward navigation
- **XPath**: More flexible, can traverse both directions, better text support
- **Recommendation**: Use CSS when possible, XPath when needed

### Q3: How to select element by ID in CSS?
**Answer**: Use `#` symbol: `#elementId` or `tagname#elementId`

### Q4: How to select element with multiple classes?
**Answer**: Chain classes with dots: `.class1.class2.class3`

### Q5: What is the difference between space and > in CSS?
**Answer**:
- **Space** (descendant): Selects all descendants at any level
- **>** (child): Selects only direct children

### Q6: How to select nth element using CSS?
**Answer**: Use `:nth-child(n)` or `:nth-of-type(n)`
```css
li:nth-child(3)    /* 3rd child */
li:nth-child(2n)   /* Even children */
```

### Q7: How to handle dynamic IDs in CSS?
**Answer**: Use attribute matching:
```css
[id*='partial']    /* Contains */
[id^='start']      /* Starts with */
[id$='end']        /* Ends with */
```

### Q8: Can CSS Selector select parent element?
**Answer**: No, CSS Selectors cannot traverse backwards to select parent elements. Use XPath for parent navigation.

### Q9: How to select element by attribute in CSS?
**Answer**: `[attribute='value']`
```css
input[name='email']
button[type='submit']
```

### Q10: What is :not() pseudo-class?
**Answer**: Selects elements that don't match the selector:
```css
input:not([type='password'])  /* All inputs except password */
```

---

## 🎯 Practice Exercise
1. Create CSS selectors for 10 different elements on a webpage
2. Compare performance of CSS vs XPath for same element
3. Practice all attribute matchers (contains, starts-with, ends-with)
4. Use pseudo-classes to select specific children
5. Create complex selectors combining multiple conditions

**Next**: [WebElement Interactions](../04-WebElements/01-WebElement-Interactions.md)
