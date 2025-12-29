# Handling Frames and iFrames

## What are Frames?

Frames (and iFrames) are HTML elements that embed another HTML document within the current page. They create separate contexts within a web page.

### Types of Frames:
1. **iFrame** (`<iframe>`) - Inline Frame (most common)
2. **Frame** (`<frame>`) - Part of frameset (deprecated)

**HTML Example:**
```html
<iframe id="myFrame" name="frameName" src="page.html"></iframe>
```

---

## Why Handle Frames?

By default, Selenium operates on the **main page context**. To interact with elements inside a frame:
1. Switch to the frame
2. Perform actions
3. Switch back to main context

---

## Switching to Frames

### 1. Switch by Index

Frame index starts from **0**.

**Java:**
```java
// Switch to first frame
driver.switchTo().frame(0);

// Switch to second frame
driver.switchTo().frame(1);
```

**Python:**
```python
# Switch to first frame
driver.switch_to.frame(0)
```

**Note:** Index-based switching is fragile (breaks if frame order changes).

---

### 2. Switch by Name or ID

**HTML:**
```html
<iframe id="myFrame" name="frameName" src="content.html"></iframe>
```

**Java:**
```java
// By ID
driver.switchTo().frame("myFrame");

// By name
driver.switchTo().frame("frameName");
```

**Python:**
```python
driver.switch_to.frame("myFrame")
```

**Best Practice:** Use name or ID for more stable tests.

---

### 3. Switch by WebElement

Most robust approach.

**Java:**
```java
WebElement frameElement = driver.findElement(By.id("myFrame"));
driver.switchTo().frame(frameElement);

// Or using XPath
WebElement frame = driver.findElement(By.xpath("//iframe[@name='frameName']"));
driver.switchTo().frame(frame);
```

**Python:**
```python
frame_element = driver.find_element(By.ID, "myFrame")
driver.switch_to.frame(frame_element)
```

**Advantages:**
- More reliable
- Can use any locator strategy
- Waits can be applied

---

## Switching Back from Frame

### 1. Switch to Parent Frame
Returns to immediate parent frame.

**Java:**
```java
driver.switchTo().parentFrame();
```

**Python:**
```python
driver.switch_to.parent_frame()
```

---

### 2. Switch to Default Content
Returns to main page (top-level content).

**Java:**
```java
driver.switchTo().defaultContent();
```

**Python:**
```python
driver.switch_to.default_content()
```

**Difference:**
- `parentFrame()` - One level up
- `defaultContent()` - Back to main page

---

## Complete Frame Example

**HTML:**
```html
<!DOCTYPE html>
<html>
<body>
    <h1>Main Page</h1>
    <button id="mainButton">Main Button</button>
    
    <iframe id="frame1" src="frame1.html"></iframe>
</body>
</html>

<!-- frame1.html -->
<html>
<body>
    <h1>Frame 1</h1>
    <input id="frame1Input" type="text">
    <button id="frame1Button">Frame 1 Button</button>
</body>
</html>
```

**Java:**
```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.testng.Assert;
import org.testng.annotations.Test;

public class FrameTest {
    
    @Test
    public void testFrame() {
        driver.get("https://example.com/frames");
        
        // Click button on main page
        driver.findElement(By.id("mainButton")).click();
        System.out.println("Clicked main button");
        
        // Switch to frame
        driver.switchTo().frame("frame1");
        
        // Now we can interact with frame elements
        WebElement frameInput = driver.findElement(By.id("frame1Input"));
        frameInput.sendKeys("Hello from frame!");
        
        driver.findElement(By.id("frame1Button")).click();
        System.out.println("Clicked frame button");
        
        // Switch back to main content
        driver.switchTo().defaultContent();
        
        // Can interact with main page again
        driver.findElement(By.id("mainButton")).click();
    }
    
    @Test
    public void testFrameByWebElement() {
        driver.get("https://example.com/frames");
        
        // Find frame element
        WebElement frameElement = driver.findElement(By.id("frame1"));
        
        // Switch using WebElement
        driver.switchTo().frame(frameElement);
        
        // Interact with frame
        String frameTitle = driver.findElement(By.tagName("h1")).getText();
        Assert.assertEquals(frameTitle, "Frame 1");
        
        // Switch back
        driver.switchTo().defaultContent();
        
        // Verify we're on main page
        String mainTitle = driver.findElement(By.tagName("h1")).getText();
        Assert.assertEquals(mainTitle, "Main Page");
    }
}
```

---

## Nested Frames

Frames within frames require multiple switch operations.

**HTML:**
```html
<!-- Main Page -->
<iframe id="outerFrame" src="outer.html"></iframe>

<!-- outer.html -->
<iframe id="innerFrame" src="inner.html"></iframe>

<!-- inner.html -->
<input id="innerInput" type="text">
```

**Java:**
```java
@Test
public void testNestedFrames() {
    driver.get("https://example.com/nested-frames");
    
    // Switch to outer frame
    driver.switchTo().frame("outerFrame");
    System.out.println("Switched to outer frame");
    
    // Switch to inner frame (from outer frame)
    driver.switchTo().frame("innerFrame");
    System.out.println("Switched to inner frame");
    
    // Now interact with innermost frame
    driver.findElement(By.id("innerInput")).sendKeys("Nested frame text");
    
    // Go back to outer frame
    driver.switchTo().parentFrame();
    System.out.println("Back to outer frame");
    
    // Go back to main page
    driver.switchTo().parentFrame();
    // OR
    driver.switchTo().defaultContent();
    System.out.println("Back to main page");
}
```

---

## Counting Frames

**Java:**
```java
@Test
public void testCountFrames() {
    driver.get("https://example.com/frames");
    
    // Count iframes
    List<WebElement> iframes = driver.findElements(By.tagName("iframe"));
    System.out.println("Total iframes: " + iframes.size());
    
    // Print frame details
    for (int i = 0; i < iframes.size(); i++) {
        WebElement iframe = iframes.get(i);
        String id = iframe.getAttribute("id");
        String name = iframe.getAttribute("name");
        String src = iframe.getAttribute("src");
        
        System.out.println("Frame " + i + ":");
        System.out.println("  ID: " + id);
        System.out.println("  Name: " + name);
        System.out.println("  Src: " + src);
    }
}
```

---

## Waiting for Frame

**Java:**
```java
@Test
public void testWaitForFrame() {
    driver.get("https://example.com/dynamic-frame");
    
    // Wait for frame to be available and switch
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("myFrame"));
    
    // Now in frame context
    driver.findElement(By.id("frameElement")).click();
    
    // Switch back
    driver.switchTo().defaultContent();
}

@Test
public void testWaitForFrameByLocator() {
    driver.get("https://example.com/dynamic-frame");
    
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    
    // Wait and switch by locator
    wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(
        By.id("myFrame")));
    
    driver.findElement(By.id("frameElement")).sendKeys("text");
    
    driver.switchTo().defaultContent();
}
```

---

## Python Example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://example.com/frames")

# Switch by ID
driver.switch_to.frame("frame1")

# Interact with frame
driver.find_element(By.ID, "frameInput").send_keys("Hello")

# Switch back to main
driver.switch_to.default_content()

# Switch by index
driver.switch_to.frame(0)

# Switch by WebElement
frame_element = driver.find_element(By.ID, "frame1")
driver.switch_to.frame(frame_element)

# Wait for frame
wait = WebDriverWait(driver, 10)
wait.until(EC.frame_to_be_available_and_switch_to_it("myFrame"))

# Nested frames
driver.switch_to.frame("outerFrame")
driver.switch_to.frame("innerFrame")
driver.find_element(By.ID, "innerInput").send_keys("text")

# Back to parent
driver.switch_to.parent_frame()

# Back to main
driver.switch_to.default_content()

driver.quit()
```

---

## Real-World Scenarios

### 1. WYSIWYG Editor (TinyMCE, CKEditor)
```java
@Test
public void testWysiwygEditor() {
    driver.get("https://example.com/editor");
    
    // WYSIWYG editors often use iframes
    driver.switchTo().frame("editorFrame");
    
    // Find content editable area
    WebElement editor = driver.findElement(By.tagName("body"));
    editor.clear();
    editor.sendKeys("This is test content");
    
    // Switch back
    driver.switchTo().defaultContent();
    
    // Save content
    driver.findElement(By.id("saveButton")).click();
}
```

---

### 2. Advertisement iFrames
```java
@Test
public void testAdFrame() {
    driver.get("https://example.com/page-with-ads");
    
    // Find ad frame
    WebElement adFrame = driver.findElement(
        By.xpath("//iframe[contains(@src,'advertisement')]"));
    
    driver.switchTo().frame(adFrame);
    
    // Interact with ad (e.g., close button)
    try {
        WebElement closeBtn = driver.findElement(By.className("ad-close"));
        closeBtn.click();
    } catch (NoSuchElementException e) {
        System.out.println("No close button in ad");
    }
    
    driver.switchTo().defaultContent();
}
```

---

### 3. Payment Gateway iFrame
```java
@Test
public void testPaymentGateway() {
    driver.get("https://example.com/checkout");
    
    // Fill cart details
    driver.findElement(By.id("proceedToPayment")).click();
    
    // Wait for payment gateway iframe
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(
        By.id("paymentFrame")));
    
    // Enter card details in payment frame
    driver.findElement(By.id("cardNumber")).sendKeys("4111111111111111");
    driver.findElement(By.id("cvv")).sendKeys("123");
    driver.findElement(By.id("submitPayment")).click();
    
    // Switch back to main page
    driver.switchTo().defaultContent();
    
    // Verify order confirmation
    String confirmation = driver.findElement(By.id("orderStatus")).getText();
    Assert.assertTrue(confirmation.contains("Success"));
}
```

---

## Frame Utility Class

**Java:**
```java
public class FrameUtils {
    
    // Switch to frame with wait
    public static void switchToFrame(WebDriver driver, By frameLocator, 
                                    int timeout) {
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(timeout));
        wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(frameLocator));
    }
    
    // Check if frame exists
    public static boolean isFramePresent(WebDriver driver, By frameLocator) {
        try {
            driver.findElement(frameLocator);
            return true;
        } catch (NoSuchElementException e) {
            return false;
        }
    }
    
    // Get frame count
    public static int getFrameCount(WebDriver driver) {
        return driver.findElements(By.tagName("iframe")).size();
    }
    
    // Switch to frame by partial src
    public static void switchToFrameBySrc(WebDriver driver, String partialSrc) {
        List<WebElement> frames = driver.findElements(By.tagName("iframe"));
        
        for (WebElement frame : frames) {
            String src = frame.getAttribute("src");
            if (src != null && src.contains(partialSrc)) {
                driver.switchTo().frame(frame);
                return;
            }
        }
        throw new NoSuchElementException("Frame with src containing '" + 
            partialSrc + "' not found");
    }
}
```

---

## Common Errors

### 1. NoSuchFrameException
```java
// Error: Frame doesn't exist
driver.switchTo().frame("nonExistentFrame");

// Solution: Verify frame exists
if (FrameUtils.isFramePresent(driver, By.id("myFrame"))) {
    driver.switchTo().frame("myFrame");
}
```

### 2. NoSuchElementException
```java
// Error: Trying to access frame element without switching
driver.findElement(By.id("frameElement")).click();

// Solution: Switch to frame first
driver.switchTo().frame("myFrame");
driver.findElement(By.id("frameElement")).click();
driver.switchTo().defaultContent();
```

### 3. StaleElementReferenceException
```java
// Error: Frame reference becomes stale after page refresh
WebElement frame = driver.findElement(By.id("myFrame"));
driver.navigate().refresh();
driver.switchTo().frame(frame);  // Fails!

// Solution: Re-find frame after refresh
driver.navigate().refresh();
frame = driver.findElement(By.id("myFrame"));
driver.switchTo().frame(frame);
```

---

## 📝 Interview Questions

### Q1: How to switch to a frame in Selenium?
**Answer**: Three ways:
```java
driver.switchTo().frame(0);           // By index
driver.switchTo().frame("frameName"); // By name/ID
driver.switchTo().frame(frameElement);// By WebElement
```

### Q2: How to switch back from frame?
**Answer**:
```java
driver.switchTo().parentFrame();    // To parent frame
driver.switchTo().defaultContent(); // To main page
```

### Q3: Difference between parentFrame() and defaultContent()?
**Answer**:
- `parentFrame()`: Switches to immediate parent frame
- `defaultContent()`: Switches to main/top-level page

### Q4: How to handle nested frames?
**Answer**: Switch to each frame sequentially:
```java
driver.switchTo().frame("outer");
driver.switchTo().frame("inner");
// Interact with inner frame
driver.switchTo().parentFrame(); // Back to outer
driver.switchTo().defaultContent(); // Back to main
```

### Q5: How to count frames on a page?
**Answer**:
```java
int count = driver.findElements(By.tagName("iframe")).size();
```

### Q6: What exception occurs when frame is not found?
**Answer**: `NoSuchFrameException`

### Q7: Can we switch to frame by XPath?
**Answer**: Yes, using WebElement:
```java
WebElement frame = driver.findElement(By.xpath("//iframe[@id='myFrame']"));
driver.switchTo().frame(frame);
```

### Q8: How to wait for frame to load?
**Answer**:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt("frameName"));
```

### Q9: Can we interact with frame element without switching?
**Answer**: No, you must switch to frame context first.

### Q10: What happens if you don't switch back from frame?
**Answer**: You remain in frame context. Main page elements won't be accessible.

---

## 🎯 Practice Exercise
1. Switch to frame by different methods (index, name, WebElement)
2. Handle nested frames
3. Count all frames on a page
4. Handle WYSIWYG editor frame
5. Switch between multiple frames on same page

**Next**: [Handling Windows and Tabs](03-Windows-Tabs.md)
