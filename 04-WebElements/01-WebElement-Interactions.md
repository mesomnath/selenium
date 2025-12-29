# WebElement Interactions

## What is WebElement?
WebElement is an interface in Selenium that represents an HTML element on a web page. It provides methods to interact with elements like clicking, typing, getting text, etc.

---

## Common WebElement Methods

### 1. sendKeys()
Enters text into input fields.

**Java:**
```java
WebElement username = driver.findElement(By.id("username"));
username.sendKeys("testuser");
```

**Python:**
```python
username = driver.find_element(By.ID, "username")
username.send_keys("testuser")
```

**Use Cases:**
- Text fields
- Text areas
- Search boxes
- Email fields

---

### 2. click()
Clicks on an element.

**Java:**
```java
WebElement loginButton = driver.findElement(By.id("loginBtn"));
loginButton.click();
```

**Use Cases:**
- Buttons
- Links
- Checkboxes
- Radio buttons

---

### 3. clear()
Clears text from input fields.

**Java:**
```java
WebElement searchBox = driver.findElement(By.name("search"));
searchBox.clear();
searchBox.sendKeys("new text");
```

**Best Practice:**
```java
// Always clear before entering new text
element.clear();
element.sendKeys("text");
```

---

### 4. getText()
Returns visible text of an element.

**Java:**
```java
WebElement message = driver.findElement(By.id("welcomeMsg"));
String text = message.getText();
System.out.println("Message: " + text);
```

**HTML:**
```html
<div id="welcomeMsg">Welcome, User!</div>
```
**Output:** "Welcome, User!"

---

### 5. getAttribute()
Returns value of specified attribute.

**Java:**
```java
WebElement input = driver.findElement(By.id("email"));

// Get value
String value = input.getAttribute("value");

// Get placeholder
String placeholder = input.getAttribute("placeholder");

// Get class
String className = input.getAttribute("class");

// Get href from link
WebElement link = driver.findElement(By.tagName("a"));
String url = link.getAttribute("href");
```

**Common Attributes:**
- value
- class
- id
- name
- href
- src
- type
- placeholder

---

### 6. isDisplayed()
Checks if element is visible on page.

**Java:**
```java
WebElement element = driver.findElement(By.id("message"));
boolean isVisible = element.isDisplayed();

if (isVisible) {
    System.out.println("Element is visible");
} else {
    System.out.println("Element is hidden");
}
```

**Use Cases:**
- Verify element visibility
- Conditional actions
- Assertions

---

### 7. isEnabled()
Checks if element is enabled.

**Java:**
```java
WebElement submitBtn = driver.findElement(By.id("submit"));
boolean isEnabled = submitBtn.isEnabled();

if (isEnabled) {
    submitBtn.click();
} else {
    System.out.println("Button is disabled");
}
```

**Use Cases:**
- Check if button is clickable
- Verify form field is editable
- Conditional interactions

---

### 8. isSelected()
Checks if checkbox or radio button is selected.

**Java:**
```java
WebElement checkbox = driver.findElement(By.id("terms"));
boolean isChecked = checkbox.isSelected();

if (!isChecked) {
    checkbox.click();  // Select checkbox
}
```

**Use Cases:**
- Checkboxes
- Radio buttons
- Dropdown options

---

### 9. submit()
Submits a form.

**Java:**
```java
WebElement form = driver.findElement(By.tagName("form"));
form.submit();

// Or submit via input field
WebElement username = driver.findElement(By.id("username"));
username.sendKeys("test");
username.submit();  // Submits parent form
```

**Note:** Works only with `<form>` elements.

---

### 10. getTagName()
Returns HTML tag name.

**Java:**
```java
WebElement element = driver.findElement(By.id("myElement"));
String tagName = element.getTagName();
System.out.println("Tag: " + tagName);  // Output: div, input, button, etc.
```

---

### 11. getCssValue()
Returns CSS property value.

**Java:**
```java
WebElement element = driver.findElement(By.id("header"));

String color = element.getCssValue("color");
String fontSize = element.getCssValue("font-size");
String backgroundColor = element.getCssValue("background-color");

System.out.println("Color: " + color);
System.out.println("Font Size: " + fontSize);
```

**Use Cases:**
- Verify styling
- Check colors
- Validate responsive design

---

### 12. getSize()
Returns dimensions of element.

**Java:**
```java
import org.openqa.selenium.Dimension;

WebElement element = driver.findElement(By.id("banner"));
Dimension size = element.getSize();

int width = size.getWidth();
int height = size.getHeight();

System.out.println("Width: " + width + ", Height: " + height);
```

---

### 13. getLocation()
Returns position of element.

**Java:**
```java
import org.openqa.selenium.Point;

WebElement element = driver.findElement(By.id("logo"));
Point location = element.getLocation();

int x = location.getX();
int y = location.getY();

System.out.println("X: " + x + ", Y: " + y);
```

---

### 14. getRect()
Returns size and location (Selenium 3+).

**Java:**
```java
import org.openqa.selenium.Rectangle;

WebElement element = driver.findElement(By.id("button"));
Rectangle rect = element.getRect();

System.out.println("X: " + rect.getX());
System.out.println("Y: " + rect.getY());
System.out.println("Width: " + rect.getWidth());
System.out.println("Height: " + rect.getHeight());
```

---

## Complete Examples

### Login Form Example

**Java:**
```java
public class LoginTest {
    @Test
    public void testLogin() {
        driver.get("https://example.com/login");
        
        // Find elements
        WebElement username = driver.findElement(By.id("username"));
        WebElement password = driver.findElement(By.id("password"));
        WebElement loginBtn = driver.findElement(By.id("loginBtn"));
        
        // Check if elements are displayed
        Assert.assertTrue(username.isDisplayed(), "Username field not visible");
        Assert.assertTrue(password.isDisplayed(), "Password field not visible");
        
        // Clear and enter text
        username.clear();
        username.sendKeys("testuser");
        
        password.clear();
        password.sendKeys("testpass123");
        
        // Verify button is enabled
        Assert.assertTrue(loginBtn.isEnabled(), "Login button is disabled");
        
        // Click login
        loginBtn.click();
        
        // Verify success message
        WebElement successMsg = driver.findElement(By.className("success-message"));
        String message = successMsg.getText();
        Assert.assertEquals(message, "Login Successful");
    }
}
```

---

### Form Validation Example

**Java:**
```java
public class FormValidationTest {
    @Test
    public void testFormValidation() {
        driver.get("https://example.com/register");
        
        WebElement email = driver.findElement(By.id("email"));
        WebElement submit = driver.findElement(By.id("submit"));
        
        // Get placeholder text
        String placeholder = email.getAttribute("placeholder");
        System.out.println("Placeholder: " + placeholder);
        
        // Submit empty form
        submit.click();
        
        // Check for error message
        WebElement errorMsg = driver.findElement(By.className("error"));
        if (errorMsg.isDisplayed()) {
            String error = errorMsg.getText();
            System.out.println("Error: " + error);
            Assert.assertEquals(error, "Email is required");
        }
        
        // Enter invalid email
        email.sendKeys("invalid-email");
        submit.click();
        
        // Verify validation message
        String validationMsg = email.getAttribute("validationMessage");
        System.out.println("Validation: " + validationMsg);
    }
}
```

---

### Checkbox/Radio Button Example

**Java:**
```java
public class CheckboxRadioTest {
    @Test
    public void testCheckboxRadio() {
        driver.get("https://example.com/form");
        
        // Checkbox
        WebElement termsCheckbox = driver.findElement(By.id("terms"));
        
        // Check if already selected
        if (!termsCheckbox.isSelected()) {
            termsCheckbox.click();
        }
        
        // Verify selected
        Assert.assertTrue(termsCheckbox.isSelected(), "Checkbox not selected");
        
        // Radio button
        WebElement maleRadio = driver.findElement(By.id("male"));
        WebElement femaleRadio = driver.findElement(By.id("female"));
        
        // Select male
        maleRadio.click();
        Assert.assertTrue(maleRadio.isSelected());
        Assert.assertFalse(femaleRadio.isSelected());
        
        // Select female
        femaleRadio.click();
        Assert.assertFalse(maleRadio.isSelected());
        Assert.assertTrue(femaleRadio.isSelected());
    }
}
```

---

### Dynamic Element Example

**Java:**
```java
public class DynamicElementTest {
    @Test
    public void testDynamicElement() {
        driver.get("https://example.com");
        
        // Click button that loads dynamic content
        driver.findElement(By.id("loadBtn")).click();
        
        // Wait for element to appear
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        WebElement dynamicElement = wait.until(
            ExpectedConditions.visibilityOfElementLocated(By.id("dynamic"))
        );
        
        // Verify element is displayed
        Assert.assertTrue(dynamicElement.isDisplayed());
        
        // Get and verify text
        String text = dynamicElement.getText();
        System.out.println("Dynamic Text: " + text);
        
        // Get CSS properties
        String color = dynamicElement.getCssValue("color");
        String fontSize = dynamicElement.getCssValue("font-size");
        
        System.out.println("Color: " + color);
        System.out.println("Font Size: " + fontSize);
    }
}
```

---

## Best Practices

### ✅ DO:
1. **Store elements in variables**
```java
WebElement element = driver.findElement(By.id("btn"));
element.click();
element.getText();  // Reuse element
```

2. **Clear before typing**
```java
element.clear();
element.sendKeys("text");
```

3. **Check element state**
```java
if (element.isDisplayed() && element.isEnabled()) {
    element.click();
}
```

4. **Use explicit waits**
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement element = wait.until(
    ExpectedConditions.elementToBeClickable(By.id("btn"))
);
```

5. **Handle StaleElementReferenceException**
```java
try {
    element.click();
} catch (StaleElementReferenceException e) {
    element = driver.findElement(By.id("btn"));
    element.click();
}
```

---

### ❌ DON'T:
1. **Don't find element multiple times**
```java
// Bad
driver.findElement(By.id("btn")).click();
driver.findElement(By.id("btn")).getText();

// Good
WebElement btn = driver.findElement(By.id("btn"));
btn.click();
btn.getText();
```

2. **Don't use Thread.sleep()**
```java
// Bad
Thread.sleep(5000);

// Good
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("element")));
```

3. **Don't ignore element state**
```java
// Bad
element.click();  // May fail if not clickable

// Good
if (element.isEnabled()) {
    element.click();
}
```

---

## 📝 Interview Questions

### Q1: Difference between getText() and getAttribute("value")?
**Answer**:
- **getText()**: Returns visible text between tags
- **getAttribute("value")**: Returns value attribute of input field

### Q2: Difference between getText() and getAttribute("innerHTML")?
**Answer**:
- **getText()**: Only visible text, no HTML tags
- **getAttribute("innerHTML")**: HTML content including tags

### Q3: How to check if element is displayed?
**Answer**: `element.isDisplayed()` - Returns true if visible

### Q4: How to verify if button is enabled?
**Answer**: `element.isEnabled()` - Returns true if enabled

### Q5: Difference between isDisplayed() and isEnabled()?
**Answer**:
- **isDisplayed()**: Checks visibility (display: none, visibility: hidden)
- **isEnabled()**: Checks if element is enabled (disabled attribute)

### Q6: How to get attribute value?
**Answer**: `element.getAttribute("attributeName")`

### Q7: What is StaleElementReferenceException?
**Answer**: Thrown when element is no longer in DOM. Re-find the element to fix.

### Q8: How to submit a form?
**Answer**: 
```java
element.submit();  // On form or any form element
// OR
driver.findElement(By.id("submitBtn")).click();
```

### Q9: Difference between click() and submit()?
**Answer**:
- **click()**: Works on any clickable element
- **submit()**: Only works on form elements, submits entire form

### Q10: How to get CSS property value?
**Answer**: `element.getCssValue("property-name")`

---

## 🎯 Practice Exercise
1. Create a test to fill out a registration form
2. Verify all element states (displayed, enabled, selected)
3. Get and verify all attributes of an element
4. Test form validation messages
5. Handle dynamic elements with proper waits

**Next**: [Handling Dropdowns](02-Dropdowns.md)
