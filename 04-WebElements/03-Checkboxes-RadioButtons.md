# Checkboxes and Radio Buttons

## What are Checkboxes and Radio Buttons?

### Checkboxes
- Allow selecting **multiple** options
- Can be checked/unchecked independently
- HTML: `<input type="checkbox">`

### Radio Buttons
- Allow selecting **only one** option from a group
- Selecting one automatically deselects others in same group
- HTML: `<input type="radio">`

---

## Handling Checkboxes

### HTML Example
```html
<input type="checkbox" id="java" name="skills" value="java"> Java
<input type="checkbox" id="python" name="skills" value="python"> Python
<input type="checkbox" id="javascript" name="skills" value="javascript"> JavaScript
```

### 1. Select/Check a Checkbox

**Java:**
```java
WebElement javaCheckbox = driver.findElement(By.id("java"));

// Check if not already selected
if (!javaCheckbox.isSelected()) {
    javaCheckbox.click();
}
```

**Python:**
```python
java_checkbox = driver.find_element(By.ID, "java")

if not java_checkbox.is_selected():
    java_checkbox.click()
```

---

### 2. Uncheck a Checkbox

**Java:**
```java
WebElement checkbox = driver.findElement(By.id("java"));

// Uncheck if already selected
if (checkbox.isSelected()) {
    checkbox.click();
}
```

---

### 3. Check if Checkbox is Selected

**Java:**
```java
WebElement checkbox = driver.findElement(By.id("java"));
boolean isChecked = checkbox.isSelected();

if (isChecked) {
    System.out.println("Checkbox is checked");
} else {
    System.out.println("Checkbox is unchecked");
}
```

---

### 4. Toggle Checkbox

**Java:**
```java
WebElement checkbox = driver.findElement(By.id("java"));
checkbox.click();  // Toggles state (checked ↔ unchecked)
```

---

### 5. Select All Checkboxes

**Java:**
```java
List<WebElement> checkboxes = driver.findElements(By.name("skills"));

for (WebElement checkbox : checkboxes) {
    if (!checkbox.isSelected()) {
        checkbox.click();
    }
}
```

**Python:**
```python
checkboxes = driver.find_elements(By.NAME, "skills")

for checkbox in checkboxes:
    if not checkbox.is_selected():
        checkbox.click()
```

---

### 6. Select Specific Checkboxes

**Java:**
```java
List<WebElement> checkboxes = driver.findElements(By.name("skills"));
List<String> requiredSkills = Arrays.asList("Java", "Python");

for (WebElement checkbox : checkboxes) {
    String value = checkbox.getAttribute("value");
    
    if (requiredSkills.contains(value) && !checkbox.isSelected()) {
        checkbox.click();
    }
}
```

---

### Complete Checkbox Example

**Java:**
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.testng.Assert;
import org.testng.annotations.Test;
import java.util.List;

public class CheckboxTest {
    
    @Test
    public void testCheckbox() {
        driver.get("https://example.com/form");
        
        // Find checkbox
        WebElement termsCheckbox = driver.findElement(By.id("terms"));
        
        // Verify checkbox is displayed
        Assert.assertTrue(termsCheckbox.isDisplayed(), 
            "Terms checkbox should be visible");
        
        // Verify initially unchecked
        Assert.assertFalse(termsCheckbox.isSelected(), 
            "Checkbox should be unchecked initially");
        
        // Check the checkbox
        termsCheckbox.click();
        
        // Verify it's now checked
        Assert.assertTrue(termsCheckbox.isSelected(), 
            "Checkbox should be checked");
        
        // Uncheck it
        termsCheckbox.click();
        
        // Verify it's unchecked again
        Assert.assertFalse(termsCheckbox.isSelected(), 
            "Checkbox should be unchecked");
    }
    
    @Test
    public void testMultipleCheckboxes() {
        driver.get("https://example.com/form");
        
        // Find all skill checkboxes
        List<WebElement> skillCheckboxes = driver.findElements(
            By.name("skills"));
        
        System.out.println("Total checkboxes: " + skillCheckboxes.size());
        
        // Select Java and Python
        for (WebElement checkbox : skillCheckboxes) {
            String value = checkbox.getAttribute("value");
            
            if (value.equals("java") || value.equals("python")) {
                if (!checkbox.isSelected()) {
                    checkbox.click();
                }
            }
        }
        
        // Verify count of selected checkboxes
        int selectedCount = 0;
        for (WebElement checkbox : skillCheckboxes) {
            if (checkbox.isSelected()) {
                selectedCount++;
                System.out.println("Selected: " + 
                    checkbox.getAttribute("value"));
            }
        }
        
        Assert.assertEquals(selectedCount, 2, 
            "Should have 2 checkboxes selected");
    }
    
    @Test
    public void testSelectAllCheckboxes() {
        driver.get("https://example.com/form");
        
        List<WebElement> checkboxes = driver.findElements(By.name("skills"));
        
        // Select all
        for (WebElement checkbox : checkboxes) {
            if (!checkbox.isSelected()) {
                checkbox.click();
            }
        }
        
        // Verify all are selected
        for (WebElement checkbox : checkboxes) {
            Assert.assertTrue(checkbox.isSelected(), 
                "All checkboxes should be selected");
        }
    }
}
```

---

## Handling Radio Buttons

### HTML Example
```html
<input type="radio" id="male" name="gender" value="male"> Male
<input type="radio" id="female" name="gender" value="female"> Female
<input type="radio" id="other" name="gender" value="other"> Other
```

### 1. Select a Radio Button

**Java:**
```java
WebElement maleRadio = driver.findElement(By.id("male"));
maleRadio.click();
```

**Python:**
```python
male_radio = driver.find_element(By.ID, "male")
male_radio.click()
```

---

### 2. Check if Radio Button is Selected

**Java:**
```java
WebElement maleRadio = driver.findElement(By.id("male"));
boolean isSelected = maleRadio.isSelected();

if (isSelected) {
    System.out.println("Male is selected");
}
```

---

### 3. Select Radio Button if Not Selected

**Java:**
```java
WebElement maleRadio = driver.findElement(By.id("male"));

if (!maleRadio.isSelected()) {
    maleRadio.click();
}
```

---

### 4. Get All Radio Buttons in a Group

**Java:**
```java
List<WebElement> genderRadios = driver.findElements(By.name("gender"));

System.out.println("Total options: " + genderRadios.size());

for (WebElement radio : genderRadios) {
    System.out.println("Option: " + radio.getAttribute("value"));
}
```

---

### 5. Get Selected Radio Button

**Java:**
```java
List<WebElement> genderRadios = driver.findElements(By.name("gender"));

for (WebElement radio : genderRadios) {
    if (radio.isSelected()) {
        String selected = radio.getAttribute("value");
        System.out.println("Selected: " + selected);
        break;
    }
}
```

---

### 6. Select Radio by Value

**Java:**
```java
public void selectRadioByValue(String value) {
    List<WebElement> radios = driver.findElements(By.name("gender"));
    
    for (WebElement radio : radios) {
        if (radio.getAttribute("value").equals(value)) {
            radio.click();
            break;
        }
    }
}

// Usage
selectRadioByValue("female");
```

---

### Complete Radio Button Example

**Java:**
```java
public class RadioButtonTest {
    
    @Test
    public void testRadioButton() {
        driver.get("https://example.com/form");
        
        WebElement maleRadio = driver.findElement(By.id("male"));
        WebElement femaleRadio = driver.findElement(By.id("female"));
        
        // Verify radio buttons are displayed
        Assert.assertTrue(maleRadio.isDisplayed());
        Assert.assertTrue(femaleRadio.isDisplayed());
        
        // Initially, none should be selected
        Assert.assertFalse(maleRadio.isSelected(), 
            "Male should not be selected initially");
        Assert.assertFalse(femaleRadio.isSelected(), 
            "Female should not be selected initially");
        
        // Select male
        maleRadio.click();
        
        // Verify male is selected
        Assert.assertTrue(maleRadio.isSelected(), 
            "Male should be selected");
        Assert.assertFalse(femaleRadio.isSelected(), 
            "Female should not be selected");
        
        // Select female
        femaleRadio.click();
        
        // Verify only female is selected now
        Assert.assertFalse(maleRadio.isSelected(), 
            "Male should be deselected");
        Assert.assertTrue(femaleRadio.isSelected(), 
            "Female should be selected");
    }
    
    @Test
    public void testGetAllRadioButtons() {
        driver.get("https://example.com/form");
        
        List<WebElement> genderRadios = driver.findElements(
            By.name("gender"));
        
        System.out.println("Total gender options: " + genderRadios.size());
        
        // Print all options
        for (WebElement radio : genderRadios) {
            String value = radio.getAttribute("value");
            String id = radio.getAttribute("id");
            System.out.println("ID: " + id + ", Value: " + value);
        }
        
        // Select each option and verify
        for (WebElement radio : genderRadios) {
            radio.click();
            Assert.assertTrue(radio.isSelected(), 
                radio.getAttribute("value") + " should be selected");
            
            // Verify others are not selected
            for (WebElement otherRadio : genderRadios) {
                if (!otherRadio.equals(radio)) {
                    Assert.assertFalse(otherRadio.isSelected(), 
                        "Only one radio should be selected at a time");
                }
            }
        }
    }
    
    @Test
    public void testSelectSpecificRadio() {
        driver.get("https://example.com/form");
        
        String requiredGender = "female";
        
        List<WebElement> radios = driver.findElements(By.name("gender"));
        
        for (WebElement radio : radios) {
            if (radio.getAttribute("value").equals(requiredGender)) {
                if (!radio.isSelected()) {
                    radio.click();
                }
                break;
            }
        }
        
        // Verify correct radio is selected
        WebElement femaleRadio = driver.findElement(By.id("female"));
        Assert.assertTrue(femaleRadio.isSelected(), 
            "Female radio should be selected");
    }
}
```

---

## Python Examples

### Checkbox Example
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com/form")

# Select checkbox
checkbox = driver.find_element(By.ID, "terms")
if not checkbox.is_selected():
    checkbox.click()

# Verify selected
assert checkbox.is_selected(), "Checkbox should be selected"

# Select multiple checkboxes
checkboxes = driver.find_elements(By.NAME, "skills")
for checkbox in checkboxes:
    if checkbox.get_attribute("value") in ["java", "python"]:
        if not checkbox.is_selected():
            checkbox.click()

driver.quit()
```

### Radio Button Example
```python
# Select radio button
male_radio = driver.find_element(By.ID, "male")
male_radio.click()

# Verify selected
assert male_radio.is_selected(), "Male should be selected"

# Get all radio buttons
radios = driver.find_elements(By.NAME, "gender")
for radio in radios:
    print(f"Option: {radio.get_attribute('value')}")

# Find selected radio
for radio in radios:
    if radio.is_selected():
        print(f"Selected: {radio.get_attribute('value')}")
        break
```

---

## Utility Methods

**Java:**
```java
public class CheckboxRadioUtils {
    
    // Check/Uncheck checkbox
    public static void setCheckbox(WebElement checkbox, boolean check) {
        if (check) {
            if (!checkbox.isSelected()) {
                checkbox.click();
            }
        } else {
            if (checkbox.isSelected()) {
                checkbox.click();
            }
        }
    }
    
    // Select radio by value
    public static void selectRadioByValue(WebDriver driver, String name, 
                                          String value) {
        List<WebElement> radios = driver.findElements(By.name(name));
        
        for (WebElement radio : radios) {
            if (radio.getAttribute("value").equals(value)) {
                if (!radio.isSelected()) {
                    radio.click();
                }
                break;
            }
        }
    }
    
    // Get selected radio value
    public static String getSelectedRadioValue(WebDriver driver, String name) {
        List<WebElement> radios = driver.findElements(By.name(name));
        
        for (WebElement radio : radios) {
            if (radio.isSelected()) {
                return radio.getAttribute("value");
            }
        }
        return null;
    }
    
    // Select checkboxes by values
    public static void selectCheckboxes(WebDriver driver, String name, 
                                       List<String> values) {
        List<WebElement> checkboxes = driver.findElements(By.name(name));
        
        for (WebElement checkbox : checkboxes) {
            String value = checkbox.getAttribute("value");
            
            if (values.contains(value)) {
                if (!checkbox.isSelected()) {
                    checkbox.click();
                }
            }
        }
    }
    
    // Get all selected checkbox values
    public static List<String> getSelectedCheckboxValues(WebDriver driver, 
                                                         String name) {
        List<WebElement> checkboxes = driver.findElements(By.name(name));
        List<String> selected = new ArrayList<>();
        
        for (WebElement checkbox : checkboxes) {
            if (checkbox.isSelected()) {
                selected.add(checkbox.getAttribute("value"));
            }
        }
        return selected;
    }
}
```

**Usage:**
```java
// Checkbox
CheckboxRadioUtils.setCheckbox(termsCheckbox, true);  // Check
CheckboxRadioUtils.setCheckbox(termsCheckbox, false); // Uncheck

// Radio
CheckboxRadioUtils.selectRadioByValue(driver, "gender", "female");
String selected = CheckboxRadioUtils.getSelectedRadioValue(driver, "gender");

// Multiple checkboxes
List<String> skills = Arrays.asList("java", "python");
CheckboxRadioUtils.selectCheckboxes(driver, "skills", skills);

List<String> selected = CheckboxRadioUtils.getSelectedCheckboxValues(
    driver, "skills");
```

---

## Common Scenarios

### 1. Terms and Conditions
```java
@Test
public void testAcceptTerms() {
    driver.get("https://example.com/register");
    
    // Fill form fields
    driver.findElement(By.id("email")).sendKeys("test@example.com");
    
    // Accept terms
    WebElement termsCheckbox = driver.findElement(By.id("terms"));
    termsCheckbox.click();
    
    // Submit button should be enabled
    WebElement submitBtn = driver.findElement(By.id("submit"));
    Assert.assertTrue(submitBtn.isEnabled(), 
        "Submit should be enabled after accepting terms");
}
```

---

### 2. Newsletter Subscription
```java
@Test
public void testNewsletterSubscription() {
    driver.get("https://example.com/subscribe");
    
    WebElement subscribeCheckbox = driver.findElement(By.id("newsletter"));
    
    // Initially unchecked
    Assert.assertFalse(subscribeCheckbox.isSelected());
    
    // Subscribe
    subscribeCheckbox.click();
    Assert.assertTrue(subscribeCheckbox.isSelected());
    
    // Submit
    driver.findElement(By.id("submit")).click();
}
```

---

### 3. Filter Products (Multiple Checkboxes)
```java
@Test
public void testProductFilters() {
    driver.get("https://example.com/products");
    
    // Select brand filters
    driver.findElement(By.id("brand-nike")).click();
    driver.findElement(By.id("brand-adidas")).click();
    
    // Select price range
    driver.findElement(By.id("price-100-500")).click();
    
    // Apply filters
    driver.findElement(By.id("applyFilters")).click();
    
    // Verify filters are applied
    List<WebElement> products = driver.findElements(
        By.className("product-item"));
    Assert.assertTrue(products.size() > 0, "Products should be filtered");
}
```

---

### 4. Survey Form
```java
@Test
public void testSurveyForm() {
    driver.get("https://example.com/survey");
    
    // Select age group (radio)
    driver.findElement(By.id("age-25-34")).click();
    
    // Select interests (checkboxes)
    driver.findElement(By.id("interest-sports")).click();
    driver.findElement(By.id("interest-music")).click();
    driver.findElement(By.id("interest-travel")).click();
    
    // Select satisfaction level (radio)
    driver.findElement(By.id("satisfaction-satisfied")).click();
    
    // Submit survey
    driver.findElement(By.id("submit")).click();
    
    // Verify success message
    WebElement successMsg = driver.findElement(By.className("success"));
    Assert.assertTrue(successMsg.isDisplayed());
}
```

---

## 📝 Interview Questions

### Q1: How to select a checkbox in Selenium?
**Answer**:
```java
WebElement checkbox = driver.findElement(By.id("checkbox"));
if (!checkbox.isSelected()) {
    checkbox.click();
}
```

### Q2: How to check if checkbox is selected?
**Answer**: Use `isSelected()` method:
```java
boolean isChecked = checkbox.isSelected();
```

### Q3: Difference between checkbox and radio button?
**Answer**:
- **Checkbox**: Multiple selections allowed, independent
- **Radio Button**: Only one selection allowed in a group

### Q4: How to select a radio button?
**Answer**:
```java
WebElement radio = driver.findElement(By.id("male"));
radio.click();
```

### Q5: How to uncheck a checkbox?
**Answer**:
```java
if (checkbox.isSelected()) {
    checkbox.click();
}
```

### Q6: Can you uncheck a radio button in Selenium?
**Answer**: No, radio buttons can only be selected, not unselected programmatically. Only selecting another radio in the group will deselect the current one.

### Q7: How to select all checkboxes?
**Answer**:
```java
List<WebElement> checkboxes = driver.findElements(By.name("skills"));
for (WebElement checkbox : checkboxes) {
    if (!checkbox.isSelected()) {
        checkbox.click();
    }
}
```

### Q8: How to get selected radio button value?
**Answer**:
```java
List<WebElement> radios = driver.findElements(By.name("gender"));
for (WebElement radio : radios) {
    if (radio.isSelected()) {
        return radio.getAttribute("value");
    }
}
```

### Q9: What if radio button is already selected and we click again?
**Answer**: Nothing happens. Radio button remains selected. Unlike checkbox, it doesn't toggle.

### Q10: How to verify checkbox/radio is enabled?
**Answer**:
```java
boolean isEnabled = element.isEnabled();
```

---

## 🎯 Practice Exercise
1. Select/deselect checkboxes
2. Handle radio button groups
3. Verify checkbox/radio states
4. Select multiple checkboxes based on values
5. Get all selected options

**Next**: [Waits and Synchronization](../05-Synchronization/01-Waits.md)
