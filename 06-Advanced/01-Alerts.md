# Handling Alerts in Selenium

## What are Alerts?
Alerts are JavaScript pop-up boxes that appear on web pages for user interaction. They are different from regular HTML elements and require special handling in Selenium.

## Types of Alerts

### 1. Simple Alert
Displays a message with an OK button.

**JavaScript:**
```javascript
alert("This is a simple alert!");
```

**Screenshot:**
```
┌─────────────────────────────┐
│  This is a simple alert!    │
│                             │
│           [ OK ]            │
└─────────────────────────────┘
```

---

### 2. Confirmation Alert
Displays a message with OK and Cancel buttons.

**JavaScript:**
```javascript
confirm("Do you want to proceed?");
```

**Screenshot:**
```
┌─────────────────────────────┐
│  Do you want to proceed?    │
│                             │
│    [ OK ]    [ Cancel ]     │
└─────────────────────────────┘
```

---

### 3. Prompt Alert
Displays a message with text input field and OK/Cancel buttons.

**JavaScript:**
```javascript
prompt("Enter your name:");
```

**Screenshot:**
```
┌─────────────────────────────┐
│  Enter your name:           │
│  ┌───────────────────────┐  │
│  │                       │  │
│  └───────────────────────┘  │
│    [ OK ]    [ Cancel ]     │
└─────────────────────────────┘
```

---

## Alert Interface Methods

### 1. switchTo().alert()
Switches focus to alert.

```java
Alert alert = driver.switchTo().alert();
```

### 2. accept()
Clicks OK button.

```java
alert.accept();
```

### 3. dismiss()
Clicks Cancel button.

```java
alert.dismiss();
```

### 4. getText()
Gets alert text.

```java
String alertText = alert.getText();
```

### 5. sendKeys()
Enters text in prompt alert.

```java
alert.sendKeys("John Doe");
```

---

## Handling Different Alert Types

### 1. Simple Alert

**Java:**
```java
import org.openqa.selenium.Alert;

// Trigger alert
driver.findElement(By.id("alertBtn")).click();

// Switch to alert
Alert alert = driver.switchTo().alert();

// Get alert text
String alertText = alert.getText();
System.out.println("Alert Text: " + alertText);

// Accept alert (click OK)
alert.accept();
```

**Python:**
```python
from selenium.webdriver.common.alert import Alert

# Trigger alert
driver.find_element(By.ID, "alertBtn").click()

# Switch to alert
alert = Alert(driver)

# Get alert text
alert_text = alert.text
print(f"Alert Text: {alert_text}")

# Accept alert
alert.accept()
```

---

### 2. Confirmation Alert

**Java:**
```java
// Trigger confirmation
driver.findElement(By.id("confirmBtn")).click();

// Switch to alert
Alert alert = driver.switchTo().alert();

// Get confirmation text
String confirmText = alert.getText();
System.out.println("Confirmation: " + confirmText);

// Accept (OK)
alert.accept();

// OR Dismiss (Cancel)
// alert.dismiss();
```

**Example with both options:**
```java
@Test
public void testConfirmationAccept() {
    driver.findElement(By.id("confirmBtn")).click();
    Alert alert = driver.switchTo().alert();
    alert.accept();
    
    // Verify result
    String result = driver.findElement(By.id("result")).getText();
    Assert.assertEquals(result, "You clicked OK");
}

@Test
public void testConfirmationDismiss() {
    driver.findElement(By.id("confirmBtn")).click();
    Alert alert = driver.switchTo().alert();
    alert.dismiss();
    
    // Verify result
    String result = driver.findElement(By.id("result")).getText();
    Assert.assertEquals(result, "You clicked Cancel");
}
```

---

### 3. Prompt Alert

**Java:**
```java
// Trigger prompt
driver.findElement(By.id("promptBtn")).click();

// Switch to alert
Alert alert = driver.switchTo().alert();

// Get prompt text
String promptText = alert.getText();
System.out.println("Prompt: " + promptText);

// Enter text
alert.sendKeys("John Doe");

// Accept
alert.accept();

// Verify entered value
String result = driver.findElement(By.id("result")).getText();
System.out.println("Result: " + result);
```

**Python:**
```python
# Trigger prompt
driver.find_element(By.ID, "promptBtn").click()

# Switch to alert
alert = Alert(driver)

# Get prompt text
prompt_text = alert.text
print(f"Prompt: {prompt_text}")

# Enter text
alert.send_keys("John Doe")

# Accept
alert.accept()

# Verify
result = driver.find_element(By.ID, "result").text
print(f"Result: {result}")
```

---

## Waiting for Alerts

### Using Explicit Wait

**Java:**
```java
import org.openqa.selenium.support.ui.WebDriverWait;
import org.openqa.selenium.support.ui.ExpectedConditions;
import java.time.Duration;

// Click button that triggers alert
driver.findElement(By.id("alertBtn")).click();

// Wait for alert to be present
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
Alert alert = wait.until(ExpectedConditions.alertIsPresent());

// Handle alert
String alertText = alert.getText();
alert.accept();
```

**Python:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Click button
driver.find_element(By.ID, "alertBtn").click()

# Wait for alert
wait = WebDriverWait(driver, 10)
alert = wait.until(EC.alert_is_present())

# Handle alert
alert_text = alert.text
alert.accept()
```

---

## Exception Handling

### Common Exceptions

**1. NoAlertPresentException**
```java
try {
    Alert alert = driver.switchTo().alert();
    alert.accept();
} catch (NoAlertPresentException e) {
    System.out.println("No alert present");
}
```

**2. UnhandledAlertException**
```java
// Occurs when alert is present but not handled
// Always handle alerts before proceeding
```

---

## Reusable Alert Handling Methods

### Java Utility Class
```java
public class AlertUtils {
    
    // Accept alert
    public static void acceptAlert(WebDriver driver) {
        try {
            Alert alert = driver.switchTo().alert();
            alert.accept();
        } catch (NoAlertPresentException e) {
            System.out.println("No alert to accept");
        }
    }
    
    // Dismiss alert
    public static void dismissAlert(WebDriver driver) {
        try {
            Alert alert = driver.switchTo().alert();
            alert.dismiss();
        } catch (NoAlertPresentException e) {
            System.out.println("No alert to dismiss");
        }
    }
    
    // Get alert text
    public static String getAlertText(WebDriver driver) {
        try {
            Alert alert = driver.switchTo().alert();
            return alert.getText();
        } catch (NoAlertPresentException e) {
            return null;
        }
    }
    
    // Accept alert and get text
    public static String acceptAlertAndGetText(WebDriver driver) {
        try {
            Alert alert = driver.switchTo().alert();
            String text = alert.getText();
            alert.accept();
            return text;
        } catch (NoAlertPresentException e) {
            return null;
        }
    }
    
    // Handle prompt alert
    public static void handlePromptAlert(WebDriver driver, String text) {
        try {
            Alert alert = driver.switchTo().alert();
            alert.sendKeys(text);
            alert.accept();
        } catch (NoAlertPresentException e) {
            System.out.println("No prompt alert present");
        }
    }
    
    // Wait and accept alert
    public static void waitAndAcceptAlert(WebDriver driver, int timeoutSeconds) {
        try {
            WebDriverWait wait = new WebDriverWait(driver, 
                Duration.ofSeconds(timeoutSeconds));
            Alert alert = wait.until(ExpectedConditions.alertIsPresent());
            alert.accept();
        } catch (TimeoutException e) {
            System.out.println("Alert did not appear within timeout");
        }
    }
    
    // Check if alert is present
    public static boolean isAlertPresent(WebDriver driver) {
        try {
            driver.switchTo().alert();
            return true;
        } catch (NoAlertPresentException e) {
            return false;
        }
    }
}
```

### Usage
```java
// Accept alert
AlertUtils.acceptAlert(driver);

// Get text and accept
String alertText = AlertUtils.acceptAlertAndGetText(driver);
System.out.println("Alert said: " + alertText);

// Handle prompt
AlertUtils.handlePromptAlert(driver, "My Name");

// Wait for alert
AlertUtils.waitAndAcceptAlert(driver, 10);

// Check if alert exists
if (AlertUtils.isAlertPresent(driver)) {
    AlertUtils.acceptAlert(driver);
}
```

---

## Complete Test Examples

### Java Example
```java
import org.testng.annotations.Test;
import org.testng.Assert;
import org.openqa.selenium.Alert;
import org.openqa.selenium.By;

public class AlertTests extends BaseTest {
    
    @Test
    public void testSimpleAlert() {
        driver.get("https://the-internet.herokuapp.com/javascript_alerts");
        
        // Click alert button
        driver.findElement(By.xpath("//button[text()='Click for JS Alert']")).click();
        
        // Handle alert
        Alert alert = driver.switchTo().alert();
        String alertText = alert.getText();
        
        Assert.assertEquals(alertText, "I am a JS Alert");
        alert.accept();
        
        // Verify result
        String result = driver.findElement(By.id("result")).getText();
        Assert.assertEquals(result, "You successfully clicked an alert");
    }
    
    @Test
    public void testConfirmationAlertAccept() {
        driver.get("https://the-internet.herokuapp.com/javascript_alerts");
        
        driver.findElement(By.xpath("//button[text()='Click for JS Confirm']")).click();
        
        Alert alert = driver.switchTo().alert();
        alert.accept();
        
        String result = driver.findElement(By.id("result")).getText();
        Assert.assertEquals(result, "You clicked: Ok");
    }
    
    @Test
    public void testConfirmationAlertDismiss() {
        driver.get("https://the-internet.herokuapp.com/javascript_alerts");
        
        driver.findElement(By.xpath("//button[text()='Click for JS Confirm']")).click();
        
        Alert alert = driver.switchTo().alert();
        alert.dismiss();
        
        String result = driver.findElement(By.id("result")).getText();
        Assert.assertEquals(result, "You clicked: Cancel");
    }
    
    @Test
    public void testPromptAlert() {
        driver.get("https://the-internet.herokuapp.com/javascript_alerts");
        
        driver.findElement(By.xpath("//button[text()='Click for JS Prompt']")).click();
        
        Alert alert = driver.switchTo().alert();
        alert.sendKeys("Selenium WebDriver");
        alert.accept();
        
        String result = driver.findElement(By.id("result")).getText();
        Assert.assertEquals(result, "You entered: Selenium WebDriver");
    }
}
```

### Python Example
```python
import pytest
from selenium.webdriver.common.by import By
from selenium.webdriver.common.alert import Alert
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class TestAlerts:
    
    def test_simple_alert(self, driver):
        driver.get("https://the-internet.herokuapp.com/javascript_alerts")
        
        # Click alert button
        driver.find_element(By.XPATH, "//button[text()='Click for JS Alert']").click()
        
        # Handle alert
        alert = Alert(driver)
        alert_text = alert.text
        
        assert alert_text == "I am a JS Alert"
        alert.accept()
        
        # Verify result
        result = driver.find_element(By.ID, "result").text
        assert result == "You successfully clicked an alert"
    
    def test_confirmation_alert_accept(self, driver):
        driver.get("https://the-internet.herokuapp.com/javascript_alerts")
        
        driver.find_element(By.XPATH, "//button[text()='Click for JS Confirm']").click()
        
        alert = Alert(driver)
        alert.accept()
        
        result = driver.find_element(By.ID, "result").text
        assert result == "You clicked: Ok"
    
    def test_confirmation_alert_dismiss(self, driver):
        driver.get("https://the-internet.herokuapp.com/javascript_alerts")
        
        driver.find_element(By.XPATH, "//button[text()='Click for JS Confirm']").click()
        
        alert = Alert(driver)
        alert.dismiss()
        
        result = driver.find_element(By.ID, "result").text
        assert result == "You clicked: Cancel"
    
    def test_prompt_alert(self, driver):
        driver.get("https://the-internet.herokuapp.com/javascript_alerts")
        
        driver.find_element(By.XPATH, "//button[text()='Click for JS Prompt']").click()
        
        alert = Alert(driver)
        alert.send_keys("Selenium WebDriver")
        alert.accept()
        
        result = driver.find_element(By.ID, "result").text
        assert result == "You entered: Selenium WebDriver"
```

---

## Best Practices

### ✅ DO:
1. Always use explicit wait for alerts
2. Get alert text before accepting/dismissing
3. Handle NoAlertPresentException
4. Verify alert text in assertions
5. Create reusable utility methods

### ❌ DON'T:
1. Forget to handle alerts before proceeding
2. Use Thread.sleep() to wait for alerts
3. Assume alert will always appear
4. Leave alerts unhandled
5. Hard-code alert text in tests

---

## 📝 Interview Questions

### Q1: What are the types of alerts in Selenium?
**Answer**: Three types:
1. **Simple Alert**: Message with OK button
2. **Confirmation Alert**: Message with OK and Cancel
3. **Prompt Alert**: Message with input field and OK/Cancel

### Q2: How to handle alerts in Selenium?
**Answer**:
```java
Alert alert = driver.switchTo().alert();
alert.accept();  // or alert.dismiss()
```

### Q3: How to get text from alert?
**Answer**:
```java
Alert alert = driver.switchTo().alert();
String text = alert.getText();
```

### Q4: Difference between accept() and dismiss()?
**Answer**:
- **accept()**: Clicks OK button
- **dismiss()**: Clicks Cancel button

### Q5: How to enter text in prompt alert?
**Answer**:
```java
Alert alert = driver.switchTo().alert();
alert.sendKeys("Text to enter");
alert.accept();
```

### Q6: How to wait for alert to appear?
**Answer**:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
Alert alert = wait.until(ExpectedConditions.alertIsPresent());
```

### Q7: What exception is thrown when alert is not present?
**Answer**: `NoAlertPresentException`

### Q8: Can you handle Windows pop-ups with Alert interface?
**Answer**: No, Alert interface only handles JavaScript alerts. Windows pop-ups require AutoIT, Sikuli, or Robot class.

### Q9: How to check if alert is present?
**Answer**:
```java
try {
    driver.switchTo().alert();
    return true;
} catch (NoAlertPresentException e) {
    return false;
}
```

### Q10: What is UnhandledAlertException?
**Answer**: Exception thrown when you try to perform actions while an alert is present but not handled. Always handle alerts before proceeding.

---

## 🎯 Practice Exercise
1. Handle all three types of alerts on a test page
2. Create utility methods for alert handling
3. Implement explicit waits for alerts
4. Write tests to verify alert text
5. Handle alerts in try-catch blocks

**Next**: [Handling Frames](02-Frames.md)
