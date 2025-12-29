# Handling Dropdowns in Selenium

## What are Dropdowns?
Dropdowns are HTML `<select>` elements that allow users to choose one or multiple options from a list.

## Types of Dropdowns

### 1. Standard Dropdown (`<select>`)
HTML select element with `<option>` tags.

### 2. Custom Dropdowns
Dropdowns created with divs, spans, and JavaScript (like Bootstrap, Material-UI).

---

## Select Class

Selenium provides the `Select` class to handle standard `<select>` dropdowns.

### Import Select Class

**Java:**
```java
import org.openqa.selenium.support.ui.Select;
```

**Python:**
```python
from selenium.webdriver.support.select import Select
```

---

## Select Methods

### 1. selectByVisibleText()
Selects option by its visible text.

**HTML:**
```html
<select id="country">
    <option value="us">United States</option>
    <option value="in">India</option>
    <option value="uk">United Kingdom</option>
</select>
```

**Java:**
```java
WebElement dropdown = driver.findElement(By.id("country"));
Select select = new Select(dropdown);

select.selectByVisibleText("India");
```

**Python:**
```python
dropdown = driver.find_element(By.ID, "country")
select = Select(dropdown)

select.select_by_visible_text("India")
```

---

### 2. selectByValue()
Selects option by its value attribute.

**Java:**
```java
Select select = new Select(driver.findElement(By.id("country")));
select.selectByValue("in");
```

**Python:**
```python
select = Select(driver.find_element(By.ID, "country"))
select.select_by_value("in")
```

---

### 3. selectByIndex()
Selects option by its index (starts from 0).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("country")));
select.selectByIndex(1);  // Selects second option (India)
```

**Python:**
```python
select = Select(driver.find_element(By.ID, "country"))
select.select_by_index(1)
```

⚠️ **Note:** Index starts from 0.

---

### 4. getOptions()
Returns all options in dropdown.

**Java:**
```java
Select select = new Select(driver.findElement(By.id("country")));
List<WebElement> allOptions = select.getOptions();

System.out.println("Total options: " + allOptions.size());

for (WebElement option : allOptions) {
    System.out.println(option.getText());
}
```

**Python:**
```python
select = Select(driver.find_element(By.ID, "country"))
all_options = select.options

print(f"Total options: {len(all_options)}")

for option in all_options:
    print(option.text)
```

---

### 5. getFirstSelectedOption()
Returns currently selected option.

**Java:**
```java
Select select = new Select(driver.findElement(By.id("country")));
WebElement selectedOption = select.getFirstSelectedOption();

String selectedText = selectedOption.getText();
System.out.println("Selected: " + selectedText);
```

**Python:**
```python
select = Select(driver.find_element(By.ID, "country"))
selected_option = select.first_selected_option

print(f"Selected: {selected_option.text}")
```

---

### 6. getAllSelectedOptions()
Returns all selected options (for multi-select).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("skills")));
List<WebElement> selectedOptions = select.getAllSelectedOptions();

for (WebElement option : selectedOptions) {
    System.out.println("Selected: " + option.getText());
}
```

---

### 7. isMultiple()
Checks if dropdown allows multiple selections.

**Java:**
```java
Select select = new Select(driver.findElement(By.id("country")));
boolean isMulti = select.isMultiple();

if (isMulti) {
    System.out.println("Multi-select dropdown");
} else {
    System.out.println("Single-select dropdown");
}
```

---

### 8. deselectAll()
Deselects all options (multi-select only).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("skills")));
select.deselectAll();
```

⚠️ **Only for multi-select dropdowns.**

---

### 9. deselectByVisibleText()
Deselects option by text (multi-select only).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("skills")));
select.deselectByVisibleText("Java");
```

---

### 10. deselectByValue()
Deselects option by value (multi-select only).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("skills")));
select.deselectByValue("python");
```

---

### 11. deselectByIndex()
Deselects option by index (multi-select only).

**Java:**
```java
Select select = new Select(driver.findElement(By.id("skills")));
select.deselectByIndex(2);
```

---

## Complete Examples

### Single Select Dropdown

**Java:**
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.ui.Select;
import org.testng.Assert;
import org.testng.annotations.Test;

public class SingleSelectTest {
    @Test
    public void testSingleSelect() {
        driver.get("https://example.com/form");
        
        // Find dropdown element
        WebElement dropdownElement = driver.findElement(By.id("country"));
        
        // Create Select object
        Select countryDropdown = new Select(dropdownElement);
        
        // Verify it's not multi-select
        Assert.assertFalse(countryDropdown.isMultiple(), 
            "Should be single-select dropdown");
        
        // Select by visible text
        countryDropdown.selectByVisibleText("India");
        
        // Verify selection
        String selected = countryDropdown.getFirstSelectedOption().getText();
        Assert.assertEquals(selected, "India", "India should be selected");
        
        // Select by value
        countryDropdown.selectByValue("us");
        selected = countryDropdown.getFirstSelectedOption().getText();
        Assert.assertEquals(selected, "United States");
        
        // Select by index
        countryDropdown.selectByIndex(2);
        selected = countryDropdown.getFirstSelectedOption().getText();
        Assert.assertEquals(selected, "United Kingdom");
    }
    
    @Test
    public void testPrintAllOptions() {
        driver.get("https://example.com/form");
        
        Select dropdown = new Select(driver.findElement(By.id("country")));
        List<WebElement> options = dropdown.getOptions();
        
        System.out.println("Total countries: " + options.size());
        
        for (WebElement option : options) {
            String text = option.getText();
            String value = option.getAttribute("value");
            System.out.println(text + " = " + value);
        }
    }
}
```

---

### Multi-Select Dropdown

**HTML:**
```html
<select id="skills" multiple>
    <option value="java">Java</option>
    <option value="python">Python</option>
    <option value="javascript">JavaScript</option>
    <option value="csharp">C#</option>
</select>
```

**Java:**
```java
public class MultiSelectTest {
    @Test
    public void testMultiSelect() {
        driver.get("https://example.com/form");
        
        WebElement skillsElement = driver.findElement(By.id("skills"));
        Select skills = new Select(skillsElement);
        
        // Verify it's multi-select
        Assert.assertTrue(skills.isMultiple(), 
            "Should be multi-select dropdown");
        
        // Select multiple options
        skills.selectByVisibleText("Java");
        skills.selectByVisibleText("Python");
        skills.selectByValue("javascript");
        
        // Get all selected options
        List<WebElement> selectedOptions = skills.getAllSelectedOptions();
        System.out.println("Selected skills: " + selectedOptions.size());
        
        for (WebElement option : selectedOptions) {
            System.out.println("- " + option.getText());
        }
        
        // Verify count
        Assert.assertEquals(selectedOptions.size(), 3, 
            "Should have 3 skills selected");
        
        // Deselect one option
        skills.deselectByVisibleText("Python");
        
        // Verify after deselection
        selectedOptions = skills.getAllSelectedOptions();
        Assert.assertEquals(selectedOptions.size(), 2);
        
        // Deselect all
        skills.deselectAll();
        selectedOptions = skills.getAllSelectedOptions();
        Assert.assertEquals(selectedOptions.size(), 0, 
            "All options should be deselected");
    }
}
```

---

### Python Example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.select import Select

def test_dropdown():
    driver = webdriver.Chrome()
    driver.get("https://example.com/form")
    
    # Single select
    dropdown = driver.find_element(By.ID, "country")
    select = Select(dropdown)
    
    # Select by text
    select.select_by_visible_text("India")
    
    # Get selected option
    selected = select.first_selected_option
    print(f"Selected: {selected.text}")
    
    # Get all options
    all_options = select.options
    print(f"Total options: {len(all_options)}")
    
    for option in all_options:
        print(option.text)
    
    driver.quit()

def test_multi_select():
    driver = webdriver.Chrome()
    driver.get("https://example.com/form")
    
    # Multi-select
    skills_dropdown = driver.find_element(By.ID, "skills")
    skills = Select(skills_dropdown)
    
    # Check if multi-select
    if skills.is_multiple:
        # Select multiple
        skills.select_by_visible_text("Java")
        skills.select_by_visible_text("Python")
        skills.select_by_value("javascript")
        
        # Get all selected
        selected_options = skills.all_selected_options
        print(f"Selected: {len(selected_options)} skills")
        
        for option in selected_options:
            print(f"- {option.text}")
        
        # Deselect all
        skills.deselect_all()
    
    driver.quit()
```

---

## Handling Custom Dropdowns

Custom dropdowns (Bootstrap, Material-UI, etc.) don't use `<select>` tag. Handle them like regular elements.

### Bootstrap Dropdown Example

**HTML:**
```html
<div class="dropdown">
    <button class="btn dropdown-toggle" data-toggle="dropdown">
        Select Country
    </button>
    <ul class="dropdown-menu">
        <li><a href="#">United States</a></li>
        <li><a href="#">India</a></li>
        <li><a href="#">United Kingdom</a></li>
    </ul>
</div>
```

**Java:**
```java
// Click dropdown to expand
driver.findElement(By.className("dropdown-toggle")).click();

// Wait for menu to appear
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOfElementLocated(
    By.className("dropdown-menu")));

// Click desired option
driver.findElement(By.linkText("India")).click();
```

---

### Auto-Suggest Dropdown

**Java:**
```java
public void selectFromAutoSuggest(String searchText, String optionToSelect) {
    // Type in search box
    WebElement searchBox = driver.findElement(By.id("search"));
    searchBox.sendKeys(searchText);
    
    // Wait for suggestions
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.visibilityOfElementLocated(
        By.className("suggestions")));
    
    // Get all suggestions
    List<WebElement> suggestions = driver.findElements(
        By.xpath("//div[@class='suggestions']//li"));
    
    // Select matching option
    for (WebElement suggestion : suggestions) {
        if (suggestion.getText().equals(optionToSelect)) {
            suggestion.click();
            break;
        }
    }
}

// Usage
selectFromAutoSuggest("Ind", "India");
```

---

## Utility Methods

**Java:**
```java
public class DropdownUtils {
    
    // Select dropdown by text
    public static void selectByText(WebDriver driver, By locator, String text) {
        Select select = new Select(driver.findElement(locator));
        select.selectByVisibleText(text);
    }
    
    // Get all options text
    public static List<String> getAllOptionsText(WebDriver driver, By locator) {
        Select select = new Select(driver.findElement(locator));
        List<WebElement> options = select.getOptions();
        List<String> optionsText = new ArrayList<>();
        
        for (WebElement option : options) {
            optionsText.add(option.getText());
        }
        return optionsText;
    }
    
    // Check if option exists
    public static boolean isOptionPresent(WebDriver driver, By locator, 
                                         String optionText) {
        Select select = new Select(driver.findElement(locator));
        List<WebElement> options = select.getOptions();
        
        for (WebElement option : options) {
            if (option.getText().equals(optionText)) {
                return true;
            }
        }
        return false;
    }
    
    // Select random option
    public static void selectRandomOption(WebDriver driver, By locator) {
        Select select = new Select(driver.findElement(locator));
        List<WebElement> options = select.getOptions();
        
        Random random = new Random();
        int index = random.nextInt(options.size());
        select.selectByIndex(index);
    }
}
```

---

## 📝 Interview Questions

### Q1: How to handle dropdowns in Selenium?
**Answer**: Use Select class for `<select>` dropdowns:
```java
Select select = new Select(driver.findElement(By.id("dropdown")));
select.selectByVisibleText("Option");
```

### Q2: What are different ways to select from dropdown?
**Answer**: Three methods:
1. `selectByVisibleText()` - By visible text
2. `selectByValue()` - By value attribute
3. `selectByIndex()` - By index position

### Q3: How to get all options from dropdown?
**Answer**:
```java
Select select = new Select(driver.findElement(By.id("dropdown")));
List<WebElement> options = select.getOptions();
```

### Q4: How to get selected option?
**Answer**:
```java
WebElement selected = select.getFirstSelectedOption();
String text = selected.getText();
```

### Q5: How to check if dropdown is multi-select?
**Answer**:
```java
boolean isMulti = select.isMultiple();
```

### Q6: How to deselect options in multi-select dropdown?
**Answer**:
```java
select.deselectAll();  // Deselect all
select.deselectByVisibleText("Option");  // Deselect specific
```

### Q7: How to handle custom dropdowns (non-select)?
**Answer**: Treat as regular elements:
```java
driver.findElement(By.className("dropdown")).click();
driver.findElement(By.linkText("Option")).click();
```

### Q8: What exception occurs if dropdown is not <select>?
**Answer**: `UnexpectedTagNameException` - Select class only works with `<select>` tags.

### Q9: How to verify dropdown options?
**Answer**:
```java
List<WebElement> options = select.getOptions();
List<String> expectedOptions = Arrays.asList("Option1", "Option2");

for (int i = 0; i < options.size(); i++) {
    Assert.assertEquals(options.get(i).getText(), expectedOptions.get(i));
}
```

### Q10: How to select option if text is dynamic?
**Answer**: Use contains or partial match:
```java
List<WebElement> options = select.getOptions();
for (WebElement option : options) {
    if (option.getText().contains("India")) {
        option.click();
        break;
    }
}
```

---

## 🎯 Practice Exercise
1. Select country from dropdown in 3 different ways
2. Print all dropdown options
3. Handle multi-select dropdown
4. Select random option from dropdown
5. Handle Bootstrap/custom dropdown

**Next**: [Checkboxes and Radio Buttons](03-Checkboxes-RadioButtons.md)
